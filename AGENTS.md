# AGENTS.md — Pixel 10 Pro XL (Tensor G5 + PowerVR DXT-48-1536) Agent Playbook

Read this file first before profiling, debugging, or optimizing Vulkan/graphics workloads on **Google Pixel 10 / 10 Pro / 10 Pro XL (`mustang`, Tensor G5, PowerVR D-Series DXT-48-1536 MC1, `driverID = 7`)**.

## 1. Golden Rules (Check These First!)

1. **Check Occlusion Queries IMMEDIATELY if `vkQueueSubmit` takes > 8 ms/frame.**
   - On PowerVR `26.1@6967606`, Vulkan occlusion queries invoke `KickEmptyTileRenderWithOcclusionQuery → ZeusKickTA → RGXKickTA → BridgeEventObjectWait`, blocking `vkQueueSubmit` synchronously in kernel wait (`~20–27 ms/frame` in heavy scenes) and starving the GPU into `396 MHz`.
   - **Rule:** Default occlusion queries OFF on `VK_DRIVER_ID_IMAGINATION_PROPRIETARY` (`driverID == 7`), or strictly guard them so no query spans unrelated/empty passes.
2. **Never use monolithic 1-submit-per-frame command buffers on PowerVR / Tensor G5.**
   - Tensor G5's GPU governor (`precise_ondemand`, 20 ms polling) drops straight to `396 MHz` if the CPU spends 10+ ms recording before the first `vkQueueSubmit`.
   - **Rule:** Use a dedicated async `vk-submit` thread + chunk submits every ~50 draws (`CHUNK_PASS=0` — no fixed-size mid-pass splits).
   - **Exception, long passes:** if one very long pass (BOTW: ~2,150 draws) keeps the GPU idle while it is recorded, split it, but only when the GPU has finished everything handed to it (`DM_VK_CHUNK_DRY=150`). With `DM_VK_TBDR_BARRIER=1` this took BOTW's open field from `24.4` to `30.0 fps`. See [docs/05-gpu-idle-gaps-and-frame-time.md](docs/05-gpu-idle-gaps-and-frame-time.md).
3. **Never assume `DM_VK_ADPF` / `APerformanceHint` is boosting clocks without checking `/proc/<pid>/task/<tid>/sched` (`uclamp.min`) and `/sys/class/devfreq/34f00000.gpu0/trans_stat`.**
   - Tensor G5 caps `GraphicsPipeline` ADPF sessions at **5 TIDs** (`APerformanceHint_getMaxGraphicsPipelineThreadsCount() == 5`). Always place host Vulkan threads (`present`, `replay`, `encoder`, `submit`) in slots 0–3 ahead of secondary worker threads.
   - `reportActualWorkDuration2` with `actualCpu < target` will decay `uclamp.min` to `0` or cap it at `480` even while `actualTotal > target`! Sum CPU across all pipeline threads, enforce `actualTotal >= max(actualCpu, actualGpu)`, and elevate `actualCpu` / call `APerformanceHint_notifyWorkloadIncrease` when near/over deadline.
   - On Android 17 (`CP4A`), `ASessionCreationConfig_setNativeSurfaces` can return non-zero pointer-like garbage (`0x7641xxxx`); fall back to `APerformanceHint_setNativeSurfaces(session, ...)`.
4. **Always account for PowerVR's 4 known SPIR-V / TPU hazards (`driverID == 7`, `26.1@6967606`):**
   - `OpBitcast int32 → float32 → int32` canonicalizes NaN-shaped bitmasks (`0xFFFFFFFF → 0x7FC00000`). Bypass the float round-trip.
   - `gl_FrontFacing` is unreliable under negative viewport height + `VK_FRONT_FACE_CLOCKWISE`.
   - **TPU reduced-precision (~FP16) UNORM/SRGB unpack underflows `Trunc(texel * 255.0f)`:** 131/256 byte values (including every power of two: `1, 2, 4, 8, 16, 32, 64, 128`) multiply by `255.0f` slightly below the integer (e.g., `64/255 → 0.2509765625 * 255.0 = 63.99902344 → Trunc = 63 = 0b00111111` instead of `64 = 0b01000000`, flipping all 6 low flag bits on — causing BOTW cel-shaded clothes/hair to glow 100% full-sun). Rewrite `GLSL.std.450 Trunc(3)` in place to `RoundEven(2)` on `texel * 255.0f` / `* 65535.0f` (0/256 error, zero overhead).
   - Never apply blanket `RelaxedPrecision` (FP16) to fragment shaders (corrupts UV/coordinate math with diagonal/horizontal line artifacts).
5. **Respect TBDR & Memory Capabilities:**
   - Prefer **classic `VkRenderPass` + imageless framebuffers** over dynamic rendering (`vkCmdBeginRendering`).
   - Use **`STORE_OP_DONT_CARE`** on dead intermediates, and ONLY use **`LOAD_OP_DONT_CARE`** when the vertex shader + vertex buffer are mathematically **proven** to cover full NDC `[-1, 1]`! Never use a heuristic like `vertex_count in 3..6` + full-target viewport/scissor — games that stream 4-vertex sub-tile quads into persistent texture atlases (e.g. BOTW's `1024×1024×8` terrain heightmap & `512×512×8` albedo atlases) get `LOAD_OP_DONT_CARE` on every tile update, wiping the entire layer to tile-memory garbage (giant vertical terrain walls, messy textures, popping).
   - **Deduplicate identical color attachment slots** (`c1 == c2`, `c3 == c4` in BOTW's G-buffer) before opening a render pass: on PowerVR TBDR, an unwritten duplicate slot with color write mask `0` still loads/stores its own tile buffer and overwrites the first slot's writes with stale black!
   - **Disable PowerVR FBCDC (`DM_VK_UBWC=0`) on images kept in `VK_IMAGE_LAYOUT_GENERAL`:** When optimal color targets are created without bare `VK_IMAGE_CREATE_MUTABLE_FORMAT_BIT` (or with a narrow `VkImageFormatListCreateInfo`), PowerVR enables lossless FBCDC tile compression (`16×16`/`32×32` tiles). Under `VK_IMAGE_LAYOUT_GENERAL` across passes/submits, FBCDC tile headers intermittently desync and produce single-frame `16×16`/`32×32` black, shadowed, neon-green, or magenta tile pops even while idle (`64` hits/5s → `0` hits/5s with `DM_VK_UBWC=0`, zero FPS loss).
   - Use **0-attachment `1×1` render passes** for `rasterizerDiscardEnable` Transform Feedback passes.
   - `textureCompressionBC = 0` (no hardware BC6H/BC7); transcode `BC7 → ASTC 4×4` or decode on GPU compute.
   - `placed maps` (`VK_EXT_map_memory_placed`) are **not** supported; `memory.fdAlias = 1` works; `subgroups = 128` (64-lane shader libraries work cleanly).
   - Mali workarounds (`single_lane`, `MALI_STAGING`, `READBACK_OPT`) are **not** needed on PowerVR DXT.

## 2. Fast Diagnostic Commands (Non-Root ADB)

```bash
# 1. GPU clock residency (delta over 5s; SELinux blocks apps from reading this, adb shell works!)
adb shell cat /sys/class/devfreq/34f00000.gpu0/trans_stat
adb shell head -n 5 /sys/class/devfreq/34f00000.gpu0/vote_manager/*

# 2. Verify ADPF session & which TIDs made the 5-thread cap
adb shell dumpsys performance_hint | grep -A 15 "PID: <GAME_PID>"

# 3. Verify PowerHAL is actually raising uclamp.min on your Vulkan threads (0 = ignored!)
adb shell grep -E 'uclamp\.min|prio' /proc/<GAME_PID>/task/<TID>/sched

# 4. Off-CPU + On-CPU flamegraph of vk-submit / vk-replay (MUST pass --app on debuggable builds!)
adb shell /system/bin/simpleperf record --app <PACKAGE> -t <TID> --duration 3 -g --trace-offcpu -e cpu-clock:u -o /data/local/tmp/sp.data
adb shell /system/bin/simpleperf report -i /data/local/tmp/sp.data -g --sort symbol --percent-limit 2
```

## 3. Do-Not-Waste-Time Anti-Patterns

- **Do NOT guess "it's GPU fill-rate limited" if 720p and 1080p run at the exact same FPS.** Immediately run `simpleperf --trace-offcpu` on the thread calling `vkQueueSubmit` and check `trans_stat` for `396 MHz` residency.
- **Do NOT optimize from GPU busy time alone.** Compare it with the span from recording start to GPU end: a large `span − busy` means the GPU is waiting for work ([05 §1](docs/05-gpu-idle-gaps-and-frame-time.md)).
- **Do NOT assume `/sys/class/devfreq/*` is readable from inside an Android app process** — SELinux `untrusted_app` denies it; read it over `adb shell` during diagnostics.
- **Do NOT use `DM_VK_CHUNK=0` (1 giant submit per frame)** on PowerVR TBDR, and do not split passes mid-pass while the GPU is still busy: each split costs a tile store + reload. Split only when the GPU has run dry ([05](docs/05-gpu-idle-gaps-and-frame-time.md)).
- **Do NOT emit deferred pre-fragment barriers (`DM_VK_TBDR_BARRIER`) that close an already-open render pass mid-pass** — every mid-pass split forces a full TBDR tile store + reload. Results for this switch conflict between builds (a regression on older ones, a gain on newer ones), so A/B it ([05 §7](docs/05-gpu-idle-gaps-and-frame-time.md)).
