# 01 — Hardware, OS & Vulkan Driver Profile (Pixel 10 Pro XL / Tensor G5)

## 1. Platform Identification

- **Device:** Google Pixel 10 Pro XL (`ro.product.device = mustang`, `ro.hardware = mustang`)
- **SoC:** Google Tensor G5 (`ro.soc.model = Tensor G5`)
- **OS:** Android 17 (SDK 37), build `google/mustang/mustang:17/CP4A.261205.008.B3/16940461:user/release-keys`
- **Kernel:** `Linux 6.12.81-android16-6-ge0dafbce8d5c-ab16588451-4k #1 SMP PREEMPT aarch64`
- **RAM:** 15.2 GiB (`vm.max_map_count = 65530`, 4 KiB pages)
- **Display:** 120.00 Hz LTPO panel (supports display timing)

---

## 2. CPU Cluster Topology (`sched_pixel`)

All 4 cpufreq policies use Google's `sched_pixel` governor (driven by EAS + `uclamp.min` from PowerHAL ADPF):

| Policy | CPUs | Min Freq | Max Freq | Role |
|---|---|---|---|---|
| `policy0` | 0, 1 | 268 MHz | 2246 MHz | Efficiency (little) cores |
| `policy2` | 2, 3, 4 | 177 MHz | 3052 MHz | Performance (mid) cores A |
| `policy5` | 5, 6 | 177 MHz | 3052 MHz | Performance (mid) cores B |
| `policy7` | 7 | 266 MHz | 3782 MHz | Prime (big) core |

> **Key behavioral note:** Without active `uclamp.min` boosting from ADPF, `sched_pixel` aggressively drops mid/prime cores down to `533–921 MHz` during GPU-paced 30 fps rendering, doubling CPU draw-recording and command-encoding latency (`~5 ms → ~10 ms`).

---

## 3. GPU Hardware & Devfreq (`34f00000.gpu0`)

- **GPU:** Imagination PowerVR D-Series **DXT-48-1536 MC1** (Tile-Based Deferred Renderer — TBDR)
- **Architecture note:** PowerVR executes geometry in a **TA (Tiling Accelerator / Geometry)** phase writing per-tile parameter buffers, followed by a **3D (ISP / USC / Pixel)** phase shading tiles in on-chip tile memory, plus **TDM** (2D/Transfer Data Master) for copies/clears and **CDM** (Compute Data Master) for compute dispatches.
- **Devfreq path:** `/sys/class/devfreq/34f00000.gpu0/`
  - **Governor:** `precise_ondemand`
  - **Polling interval:** `20 ms`
  - **Available frequencies (15 OPPs, MHz):**
    `198, 253, 300, 396, 448, 512, 576, 633, 691, 748, 806, 864, 921, 998, 1094`
  - **Active range:** `min_freq = 396000000` (396 MHz), `max_freq = 1094000000` (1094 MHz)
  - **Vote manager files** (`/sys/class/devfreq/34f00000.gpu0/vote_manager/`):
    - `soft_min_freq` (`396000000`), `soft_max_freq` (`1094000000`)
    - `powerhint_min_freq` (`0` unless PowerHAL explicitly votes a GPU floor), `powerhint_max_freq` (`9999999000`)
    - `thermal_max_freq` (`9999999000` when cool)
    - `debug_min_freq`, `debug_max_freq`
- **SELinux boundary:** `untrusted_app` processes are **denied** read access to `/sys/class/devfreq/34f00000.gpu0/*` (and `/proc/pressure/memory`). `adb shell` can read all devfreq files without root.

---

## 4. Vulkan Driver Capabilities (`26.1@6967606`)

- **Driver Name:** `PowerVR D-Series Vulkan Driver (26.1@6967606)`
- **Driver ID:** `7` (`VK_DRIVER_ID_IMAGINATION_PROPRIETARY`)
- **API Version:** Vulkan `1.4.344` (conformance `1.4.5.0`, `driverVersion = 0x6a5136`)
- **Supported Features:**
  - `bufferDeviceAddress = 1`
  - `descriptorBindingUpdateAfterBind = 1`
  - `imagelessFramebuffer = 1`
  - `VK_EXT_transform_feedback = 1` (4 buffers, max size 2 GiB, max stride 2048, 32 vertex output locations)
  - `sparseBinding = 1`, `sparseResidencyImage2D = 1`
  - `subgroups = 128` (`0x6ff`, quad operations supported in all shader stages)
  - `textureCompressionASTC_LDR = 1`, `textureCompressionETC2 = 1`
  - `memory.fdAlias = 1` (zero-copy `OPAQUE_FD` guest memory aliasing works and is coherent both ways between CPU alias and GPU; guest memory uses type `1`, flags `0x7` — `DEVICE_LOCAL | HOST_VISIBLE | HOST_COHERENT`, **not** `HOST_CACHED`, max allocation 8192 MiB)
  - **Vulkan Memory Types (5 types verified on-device):**
    - `type 0` (`0x1`): `DEVICE_LOCAL`
    - `type 1` (`0x7`): `DEVICE_LOCAL | HOST_VISIBLE | HOST_COHERENT` — **uncached** CPU mapping (~`1.29 GB/s` CPU read bandwidth measured on `64 KiB` guest UBO shadow reads)
    - `type 2` (`0xb`): `DEVICE_LOCAL | HOST_VISIBLE | HOST_CACHED` — **host-cached, non-coherent** (usable for CPU write-heavy scratch buffers when flushed with `vkFlushMappedMemoryRanges` before `vkQueueSubmit`)
    - `type 3` (`0x11`): `DEVICE_LOCAL | LAZILY_ALLOCATED`
    - `type 4` (`0x21`): `DEVICE_LOCAL | PROTECTED`
  - > **Critical optimization note (`0x7` vs `0xb`):** Because `HOST_CACHED` (`0xb`) lacks `HOST_COHERENT` and `HOST_COHERENT` (`0x7`) is uncached on PowerVR, CPU reads from `fd_alias` guest RAM (`0x7`) stall at `~1.29 GB/s` (~`50 µs` per `64 KiB`, totaling `~11.1 ms/frame` for 220 `64 KiB` BOTW shadows) even when writing into a `0xb` cached scratch buffer. Avoiding unnecessary CPU reads from `0x7` (e.g., bounding copies by actual shader usage or caching CPU copies) matters much more than destination memory type alone.
  - `minUniformBufferOffsetAlignment = 4` (`maxUniformBufferRange = 134,217,728`), `minStorageBufferOffsetAlignment = 4`
  - Depth/stencil blits supported for `D16`, `X8D24`, `D32F`, `S8`, `D24S8`, `D32FS8`
  - `display_timing = 1`
- **Unsupported / Missing Features:**
  - `textureCompressionBC = 0` — Hardware reports `BC1–BC5` via `vkGetPhysicalDeviceFormatProperties` (e.g., `VK_FORMAT_BC1_RGBA_UNORM_BLOCK = 133` runs natively on PowerVR in BOTW), but **`BC6H` and `BC7` are absent** (must decode on GPU compute or transcode `BC7 → ASTC 4×4`).
  - **Empirical BOTW note (`BC1–BC5` native paths):** Switching between GPU fallback mode (`DM_VK_BC_TRANSCODE=1`) and Hybrid ASTC mode (`DM_VK_BC_TRANSCODE=2`) leaves supported BCn images (`vk 133`) in native BC format and yields nearly identical GPU busy time (`p50 38.8–41.1 / p90 72.5–74.3 ms` vs `38.3–44.7 / 75.2–79.3 ms`), confirming BOTW's `~40 ms` GPU cost is dominated by pass count (`~143–144` render passes, `~285–293` barriers) and fragment work rather than BC texture decompression.
  - `VK_EXT_map_memory_placed` (`placed maps`) — **Not advertised and does not work** (`vkMapMemory2` ignores requested address, e.g., asked `0x7e2dff0000`, got `0x7e2df21000`).
  - No `VK_QCOM_queue_perf_hint` or `/dev/kgsl-3d0` (GPU clock floor must rely on ADPF and steady queue submission).
- **Non-needed vendor workarounds:** Mali-specific workarounds (`DM_VK_MALI_STAGING`, `READBACK_OPT`, single-lane subgroup workarounds) are **not** required on PowerVR DXT.
