# Pixel 10 Pro XL (Tensor G5 + PowerVR DXT-48-1536) Vulkan & ADPF Field Guide

> **Purpose:** An empirically verified hardware, driver, shader-compiler, and PowerHAL/ADPF reference for **Google Pixel 10 Pro XL (`mustang`, Tensor G5, PowerVR D-Series DXT-48-1536 MC1, Android 17 / SDK 37)** — written so developers and AI agents do not have to re-discover these device quirks from scratch.

Every finding, bug, and workaround in this repository was reproduced, profiled (`simpleperf --trace-offcpu`, `/sys/class/devfreq/34f00000.gpu0/trans_stat`, `dumpsys performance_hint`, `/proc/<pid>/task/<tid>/sched`, per-pass GPU timestamps), and validated directly on a retail **Google Pixel 10 Pro XL** running Vulkan workloads (specifically NVN → Vulkan Switch emulation in *Pokémon Legends: Arceus*, ~900 draws / 66–142 render passes per frame).

---

## Verified Device & Driver Snapshot

| Component | Exact Value |
|---|---|
| Device / Codename | Google Pixel 10 Pro XL (`mustang`) |
| SoC | Google Tensor G5 (`sched_pixel`) |
| CPU Topology | `policy0`: CPU 0–1 (268–2246 MHz), `policy2`: CPU 2–4 (177–3052 MHz), `policy5`: CPU 5–6 (177–3052 MHz), `policy7`: CPU 7 (266–3782 MHz) |
| GPU | PowerVR D-Series DXT-48-1536 MC1 (TBDR) |
| Vulkan API / Driver | Vulkan `1.4.344`, PowerVR D-Series Vulkan Driver `26.1@6967606`, conformance `1.4.5.0`, `driverID = 7` (`VK_DRIVER_ID_IMAGINATION_PROPRIETARY`), `driverVersion = 0x6a5136` |
| GPU Devfreq | `/sys/class/devfreq/34f00000.gpu0/` (`precise_ondemand`, 20 ms polling, 15 OPPs `198–1094 MHz`, active floor `396 MHz`) |
| OS / Kernel | Android 17 (SDK 37, `CP4A.261205.008.B3`), Linux `6.12.81-android16-6-...-4k`, 15.2 GiB RAM |
| ADPF Features | `sessions=1`, `power efficiency=0`, `surface binding=1`, `graphics pipeline=1`, `auto CPU=1`, `auto GPU=1`, `MaxGraphicsPipelineThreadsCount=5` |

---

## Quick-Reference Summary of Critical Issues & Workarounds

| # | Subsystem | Symptom / Trap | Root Cause on Pixel 10 / PowerVR | Proven Workaround |
|---|---|---|---|---|
| 1 | **PowerVR Driver (`vkQueueSubmit`)** | `vkQueueSubmit` blocks 26–31 ms/frame; GPU drops to 396 MHz; FPS stuck at ~19 fps regardless of resolution (720p vs 1080p) | Vulkan occlusion queries trigger `KickEmptyTileRenderWithOcclusionQuery → ZeusKickTA → RGXKickTA → BridgeEventObjectWait` (67.3% of submit wall time!) | Disable/avoid Vulkan occlusion queries on PowerVR (`driverID == 7`) or never leave queries open across unrelated passes. **Impact:** `vkQueueSubmit` `26.8 ms → 4.3 ms`, FPS `19.5 → 30.1 fps` |
| 2 | **PowerVR Driver (`vkQueueSubmit`)** | Recording/main thread stalls 20–30 ms inside `vkQueueSubmit` | Synchronous TA/3D/TDM kernel bridge ioctls (`RGXKickTA`, `RGXTQSubmitTDM`, `RGXKickCDMInternal`) | Dedicated async `vk-submit` thread + small chunked submits (`~50` draws/chunk, `CHUNK_PASS=0` so chunks only split between passes; for very long passes see #14). **Impact:** Monolithic 1-submit/frame drops 30.1 → 23.8 fps; 50-draw chunking keeps GPU fed and cuts 396 MHz idle from `51% → 1–3%` |
| 3 | **PowerVR TBDR / FBCDC** | Extra CPU/GPU overhead on `vkCmdBeginRendering`; excessive DRAM traffic; black 3D scene on duplicate color slots (BOTW); terrain/atlas corruption on false-positive `LOAD_OP_DONT_CARE`; `16×16`/`32×32` single-frame black/colored tile pops while idle | PowerVR dynamic rendering is slower than classic `VkRenderPass`; duplicate color slots (`c1=c2`) overwrite each other with black; `LOAD_OP_DONT_CARE` without NDC coverage proof wipes sub-tile atlases; **FBCDC tile compression desyncs under `VK_IMAGE_LAYOUT_GENERAL`** | Use classic `VkRenderPass` + imageless FB; deduplicate aliased color slots (`VK_ATTACHMENT_UNUSED`); use `STORE_OP_DONT_CARE` (never heuristic `LOAD_OP_DONT_CARE`); **disable FBCDC via bare `MUTABLE_FORMAT` without format list (`DM_VK_UBWC=0`)** (`64 → 0` tile pops/5s, 0 FPS loss) |
| 4 | **PowerVR SPIR-V Compiler** | Corrupted normals / broken bitmasks (`0xFFFFFFFF` turned into garbage) | `OpBitcast %int32 (OpBitcast %float32 %src_int32)` canonicalizes IEEE-754 NaN-shaped integers (`0xFFFFFFFF → 0x7FC00000`) | Rewrite SPIR-V to bypass `int→float→int` bitcast round-trips directly to `%src_int32` |
| 5 | **PowerVR Rasterizer / SPIR-V** | Inverted surface normals / cyan Fresnel rim lighting | `gl_FrontFacing` evaluates inverted/wrong under negative viewport height (`-H`) + `VK_FRONT_FACE_CLOCKWISE` | Patch `gl_FrontFacing` in fragment shaders (or handle orientation without relying on PowerVR's negative-VP `gl_FrontFacing`) |
| 6 | **PowerVR TPU UNORM Precision** | Glowing cel-shaded clothes/hair (`sun_factor=1.0` everywhere) or corrupted packed G-buffer bitfields (BOTW) | TPU unpacks 8-bit UNORM/SRGB texels at ~FP16 precision, so 131/256 values (incl. all powers of two) underflow `Trunc(texel * 255.0f)` by 1 (`64 → 63 = 0b00111111`, flipping all 6 low bits on) | Rewrite `GLSL.std.450 Trunc(3)` in place to `RoundEven(2)` when the operand is a sampled/fetched texel `* 255.0f` or `* 65535.0f` (0/256 error, zero overhead) |
| 7 | **PowerVR SPIR-V FP16** | Horizontal / diagonal texture line corruption | Blanket `RelaxedPrecision` on fragment float ops corrupts UV / coordinate / bitcast arithmetic | Do **not** apply blanket `RelaxedPrecision` on PowerVR; restrict FP16 strictly to taint-verified pure color math |
| 8 | **PowerVR Texture Formats** | `textureCompressionBC = 0` (BC6H & BC7 unsupported); 30-second streaming hitches on CPU decode | PowerVR DXT supports `ASTC_LDR` & `ETC2` (and `BC1–BC5` via format properties), **not** `BC6H`/`BC7` | Transcode `BC7 → ASTC 4×4` on a multi-thread worker pool (4× smaller than RGBA8) or decode BC1–BC7 via Vulkan compute shaders (eliminated 30.1 s load freeze → <0.5 s) |
| 9 | **PowerVR Transform Feedback** | 19–44 separate `64×64` 6-MRT passes taking `25+ ms` | Splitting passes on every `EndTransformFeedback` + staging buffer copies | Batch TF control writes until pass end, bind guest buffers directly with `VK_BUFFER_USAGE_TRANSFORM_FEEDBACK_BUFFER_BIT_EXT`, and use 0-attachment `1×1` passes when `rasterizerDiscardEnable` has no clears |
| 10 | **Tensor G5 ADPF (`MaxGraphicsPipelineThreadsCount`)** | Critical `vk-submit` thread silently evicted from ADPF session | Tensor G5 caps graphics-pipeline ADPF sessions at **5 threads**; adding guest threads first pushes `vk-submit` past slot 5 | Prioritize host Vulkan pipeline threads (`vk-present`, `vk-replay`, `vk-enc`, `vk-submit`) in slots 0–3; keep completion threads outside at `nice -8` |
| 11 | **Tensor G5 ADPF (`uclamp.min` & `reportActualWorkDuration2`)** | CPU cores idle at `533–883 MHz` while missing 30 fps; `uclamp.min` drops to `0` or caps at `480` | (a) Reporting only the present thread's CPU time under-reports work; (b) `reportActualWorkDuration2` with `actualCpu < target` decays CPU `uclamp.min` even when `actualTotal > target` | Sum CPU time across all pipeline threads (`present + replay + enc + submit`), enforce `actualTotal >= max(actualCpu, actualGpu)`, elevate `actualCpu` to `actualTotal` when near/over frame deadline, and call `APerformanceHint_notifyWorkloadIncrease` |
| 12 | **Android 17 ADPF `setNativeSurfaces`** | `ASessionCreationConfig_setNativeSurfaces` returns non-zero pointer-like garbage (`0x7641xxxx`) | ABI/implementation quirk on Android 17 (`CP4A`) | Treat config-level failure gracefully and fall back to `APerformanceHint_setNativeSurfaces(session, ...)` on the live session |
| 13 | **Tensor G5 SELinux / Profiling** | App cannot read `/sys/class/devfreq/34f00000.gpu0/*`; plain `simpleperf` fails with `Permission denied` | SELinux blocks `untrusted_app` from devfreq sysfs; non-root `simpleperf` requires `--app <debuggable_pkg>` | Read devfreq via `adb shell`; profile with `simpleperf record --app <pkg> -t <tid> --duration 3 -g --trace-offcpu -e cpu-clock:u` |
| 14 | **PowerVR TBDR / GPU idle gaps** | BOTW open field stuck at ~24 fps; GPU span 40–41 ms but busy only 36–37 ms; clock dips below 1094 MHz | One ~2,150-draw render pass cannot be submitted until it is fully recorded, so the GPU waits | Split an open pass only when the GPU has finished all submitted work (`DM_VK_CHUNK_DRY=150`) and narrow pass-end barriers (`DM_VK_TBDR_BARRIER=1`). **Impact (one BOTW area):** `24.4 → 30.0 fps`, no graphics reduction. [Details](docs/05-gpu-idle-gaps-and-frame-time.md) |

---

## Documentation Index

- **[AGENTS.md](AGENTS.md)** — Fast, structured playbook for AI agents working on Pixel 10 / Tensor G5 / PowerVR DXT.
- **[docs/01-hardware-and-driver-profile.md](docs/01-hardware-and-driver-profile.md)** — Hardware topology, Vulkan capabilities, memory/mapping quirks, and devfreq tables.
- **[docs/02-powervr-driver-bugs-and-workarounds.md](docs/02-powervr-driver-bugs-and-workarounds.md)** — Deep technical breakdown of all PowerVR Zeus Vulkan driver & compiler quirks with proof and fixes.
- **[docs/03-tensor-g5-adpf-and-dvfs.md](docs/03-tensor-g5-adpf-and-dvfs.md)** — Tensor G5 PowerHAL, `sched_pixel`, ADPF API 36/37, `uclamp.min`, and GPU `precise_ondemand` behavior.
- **[docs/04-profiling-and-debugging-cookbook.md](docs/04-profiling-and-debugging-cookbook.md)** — Verified ADB profiling recipes, sysfs metrics, and measured before/after benchmarks.
- **[docs/05-gpu-idle-gaps-and-frame-time.md](docs/05-gpu-idle-gaps-and-frame-time.md)** — Finding GPU idle gaps with busy time vs span, splitting long passes only when the GPU runs dry, and before/after results.
