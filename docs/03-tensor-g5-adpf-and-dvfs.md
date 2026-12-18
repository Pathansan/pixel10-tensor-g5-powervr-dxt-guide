# 03 — Tensor G5 ADPF, `sched_pixel`, `uclamp.min` & GPU DVFS

This document details how **Google Pixel 10 Pro XL (`mustang`, Tensor G5, Android 17 / SDK 37)** responds to ADPF (`APerformanceHint_*`) and GPU workloads.

---

## 1. ADPF Capabilities Reported by Pixel 10 Pro XL (API 37)

Queried via `APerformanceHint_isFeatureSupported` and `APerformanceHint_getMaxGraphicsPipelineThreadsCount`:

- `sessions`: **1**
- `power efficiency`: **0**
- `surface binding`: **1**
- `graphics pipeline`: **1**
- `auto CPU`: **1**
- `auto GPU`: **1**
- `MaxGraphicsPipelineThreadsCount`: **5**
- `HintSessionPreferredRate`: **83,333,330 ns** (~83.3 ms)
- `CPU Headroom Supported`: **false** (`dumpsys performance_hint`)
- `GPU Headroom Supported`: **false** (`dumpsys performance_hint`)
- `reportActualWorkDuration2` (`AWorkDuration` with CPU + GPU): **yes**

---

## 2. The 5-Thread Graphics-Pipeline Cap

Tensor G5 enforces a strict **5-thread maximum** on `GraphicsPipeline: true` ADPF sessions (`APerformanceHint_getMaxGraphicsPipelineThreadsCount() == 5`).

### Failure Mode
If a multi-threaded renderer/emulator registers guest worker threads into the ADPF session before all host Vulkan threads spawn, critical threads (`vk-submit`, `vk-enc`) end up at index 5+ and are **silently truncated** when capping the TID list to 5.

### Proven Workaround
- Assign priority tiers when inserting TIDs into the ADPF thread array:
  - **Priority 2 (slots 0–3):** Host Vulkan pipeline threads (`vk-present`, `vk-replay`, `vk-enc`, `vk-submit`)
  - **Priority 1 (slot 4):** Primary guest render/main thread
  - **Excluded (runs at `nice -8` / `THREAD_PRIORITY_URGENT_DISPLAY`):** Fence completion thread (`vk-complete`), which is lightweight and I/O-wait bound.
- **Measured impact of moving `vk-submit` into the 5-thread cap:**
  - Replay recording: **`12.6 ms → 6.9 ms`** (CPU `9.8 → 5.2 ms`)
  - Encoder time: **`11.2 ms → 6.3 ms`**
  - Per-draw cost: **`7.56 µs → 4.31 µs`**

### Separate Plain CPU ADPF Session for Guest Threads
Because the `GraphicsPipeline: true` session only holds **5 threads** cleanly reserved for host Vulkan pipeline workers (`present`, `replay`, `enc`, `submit`), adding guest simulation/worker threads there either overflows the cap or dilutes per-thread attribution.
- **Proven pattern:** Open a **second, plain `CPU` ADPF session** (`GraphicsPipeline: false`, target `16.67 ms`) dedicated to the main guest thread and active guest worker threads (e.g., `prio <= 44`), while retaining `last_gpu` fallback in `reportActualWorkDuration2` so GPU/frame pacing continuity is preserved across idle/transition frames.
- **Verified impact on Pixel 10 Pro XL (`PowerVR DXT-48-1536`, Docked 1080p):**
  - *Persona 5 Royal* (`~1,656–1,736` draws/frame, `7` guest threads + `0x1001 main thread`): **`23.5–24.8 fps → 27.4–29.0 fps`**; `GPU busy p50/p90` **`26.9–28.5 / 35.0–36.5 ms → 25.5–26.3 / 31.1–32.9 ms`**.
  - *The Legend of Zelda: Breath of the Wild* (`~3,891–4,325` draws/frame, `14` guest threads + `0x1001 main thread`): **`19.3–19.5 fps → 20.6–21.3 fps`**; `GPU p95` **`100.2 ms → 88.1–89.9 ms`**, recording-start-to-GPU-end span `p90` down `12–22 ms`.

---

## 3. Why Tensor G5 PowerHAL Drops CPU Clocks to 533–883 MHz (`uclamp.min` Traps)

Verified live via `/proc/<pid>/task/<tid>/sched` (`uclamp.min` / `effective uclamp.min`):

### Trap A: Reporting Only the Presenting Thread's CPU Time
If `vka_perf_frame()` runs on `vk-present` and reports only `CLOCK_THREAD_CPUTIME_ID` of `vk-present` (`~1–2 ms`), PowerHAL believes the entire pipeline is <10% loaded and drops CPU cores to `533–921 MHz` while `vk-replay`, `vk-enc`, and `vk-submit` execute.
- **Fix:** Sum per-thread CPU deltas across `vk-present + vk-replay + vk-enc + vk-submit` and enforce `actualTotal >= max(actualCpu, actualGpu)`.

### Trap B: `reportActualWorkDuration2` Decays `uclamp.min` When `actualCpu < target`
Even after summing all 4 host Vulkan threads (`~13–15 ms` total CPU), on a 16.67 ms target (or 33.33 ms target), **`actualCpu < target`**.
- **Empirical observation on Pixel 10 Pro XL:**
  - When calling `reportActualWorkDuration2` with `actualTotal = 34–38 ms`, `actualGpu = 28 ms`, `actualCpu = 14 ms` against `target = 16.67 ms`:
    - Tensor G5 PowerHAL's CPU PID controller capped **`uclamp.min = 480`** (and dropped it to **`0`** when `target = 33.33 ms`), keeping mid cores at `921–2092 MHz` and prime core at `883 MHz`!
    - As a result, `replay recording` stretched from `4.5–5.5 ms` to `8.8–10.8 ms`, pushing `recording start to GPU end` from `30 ms → 36 ms` and dropping Docked 1080p from `30.0 fps → 26.9 fps`!
  - Switching to `reportActualWorkDuration(session, cpu_work)` immediately lifted `uclamp.min` from `0 → 240`, and switching back to `target = 16.67 ms` lifted it to `480`.
- **Fix:**
  1. When `actualTotal > target` AND `actualTotal > 85%` of the active frame period (e.g., `> 28.3 ms` for a 30 fps frame), CPU recording/encoding/submitting is directly on the critical path of missed vsyncs. Elevate `actualCpu` to `actualTotal` (`DM_VK_ADPF_CPU_FLOOR=1`) so PowerHAL lifts `uclamp.min` above `480` onto the 3.05–3.78 GHz cores. When frames are comfortably under budget (`< 85%`), report raw `cpu_work` to save power.
  2. Call **`APerformanceHint_notifyWorkloadIncrease(session, true, true, "frame")`** (API 36, rate-limited to ≥500 ms intervals to avoid `EBUSY`) while near/over deadline (`DM_VK_ADPF_BOOST=1`).

---

## 4. API 36/37 `ASessionCreationConfig_setNativeSurfaces` Quirk

- On Pixel 10 Pro XL running Android 17 (`CP4A.261205.008.B3`), calling `ASessionCreationConfig_setNativeSurfaces(cfg, &win, 1, NULL, 0)` returned a non-zero 32-bit pointer-like value (`1983973872` / `0x76419CF0`, `1983980032` / `0x7641B500` — varying across runs), instead of `0` / `EINVAL` / `ENOTSUP`.
- **Workaround:** Do not treat a non-zero return from `ASessionCreationConfig_setNativeSurfaces` as fatal; fall back to `APerformanceHint_setNativeSurfaces(session, &win, 1, NULL, 0)` after session creation, and keep `DM_VK_ADPF_SURFACE=0` available as an escape hatch.

---

## 5. Tensor G5 GPU DVFS (`34f00000.gpu0`, `precise_ondemand`)

- **Behavior:** `precise_ondemand` samples GPU busy utilization every **20 ms** across 15 OPPs (`198–1094 MHz`, floor `396 MHz`).
- **`vote_manager/powerhint_min_freq`:** Remains `0` under standard `reportActualWorkDuration2` sessions (even with `GraphicsPipeline: true` and `actualGpu > 2× target`). A later 60-sample BOTW run read `0` in 55 samples and `396 MHz` in 5, so it never rose above the normal floor.
- **Critical insight:** Because `precise_ondemand` reacts to **20 ms busy windows**:
  - Any 15–25 ms CPU or driver stall (like `KickEmptyTileRenderWithOcclusionQuery` or `DM_VK_CHUNK=0`) creates an idle bubble that collapses the GPU straight down to **396 MHz** (`51–62%` of total runtime!), causing a vicious cycle where the next frame runs 2.7× slower.
  - Conversely, once `vkQueueSubmit` stalls are eliminated and `DM_VK_CHUNK=50` feeds the GPU steadily every ~1–2 ms, `396 MHz` residency plunges to **`1.3–3.3%`** and `precise_ondemand` naturally scales to **`748–998 MHz`** on its own — hitting 30 fps at native resolution with thermal status `0` and `0.61–0.72` headroom!
  - **Caveat on CPU-recording-bound heavy frames (e.g., BOTW):** When a frame has `~3,900` draws / `~143` passes / `~285` barriers and CPU replay recording still takes `~22–24 ms`, long CPU gaps between submissions still cause `precise_ondemand` to oscillate between OPPs (observed live in `cur_freq`: `512 / 691 / 864 / 1094 MHz`) even with `DM_VK_CHUNK=50`. Keeping per-draw CPU cost down (`descriptor writes`, `ubo_desc` shadows/cache) is necessary for sustained GPU clocks too.
  - **Measured large-chunk regression (`DM_VK_CHUNK=800` A/B test on BOTW, ~3,922 draws/frame):** Increasing chunk size to `800` draws dropped frame rate from **`19.8 fps → 15.4 fps`** and stretched `recording start to GPU end p50/p90` from **`46.5 / 64.1 ms → 61.6 / 81.4 ms`**, proving that smaller initial chunks (`50` draws followed by `200` on `≥1,500`-draw frames) are essential to keep PowerVR's front-end busy while the CPU records heavy frames.
  - **Idle gaps inside one long pass (BOTW):** splitting the pass and narrowing its barriers raised the average GPU clock from `939` to `1055 MHz` and samples at `1094 MHz` from `39%` to `71%`. See [05](05-gpu-idle-gaps-and-frame-time.md).
