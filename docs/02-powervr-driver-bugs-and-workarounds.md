# 02 — PowerVR D-Series Vulkan Driver Bugs, Traps & Workarounds

All issues below were reproduced on **PowerVR D-Series DXT-48-1536 MC1**, driver **`26.1@6967606`** (`driverID = 7`, Vulkan `1.4.344`).

---

## 1. CRITICAL: Occlusion Queries Stall `vkQueueSubmit` via `KickEmptyTileRenderWithOcclusionQuery`

### How PowerVR Reacts
When a command buffer contains Vulkan occlusion queries (`vkCmdBeginQuery` / `vkCmdEndQuery` with `VK_QUERY_TYPE_OCCLUSION`), PowerVR's Zeus Vulkan driver (`vulkan.powervr.so`) invokes **`KickEmptyTileRenderWithOcclusionQuery`** inside `vkQueueSubmit`:

```text
simpleperf --trace-offcpu on vk-submit (with 90 occlusion queries/frame):
99.62% QueueSubmit (vulkan.powervr.so)
  |-- 67.26% KickEmptyTileRenderWithOcclusionQuery
  |     |-- 99.85% ZeusKickTA
  |           |-- 99.96% RGXKickTA
  |                 |-- 96.53% BridgeEventObjectWait   <-- SYNCHRONOUS KERNEL IOCTL BLOCK!
  |-- 18.46% RGXKickTA
        |-- 90.40% BridgeEventObjectWait               <-- TA RING BACKPRESSURE!
```

### Why It Destroys Performance
- PowerVR tracks occlusion visibility counters in the 3D/ISP pass. When queries span passes with empty tiles or run across many passes per frame (e.g., cumulative NVN `SAMPLES_PASSED` counters opening queries on every pass after `ResetCounter`), Zeus synchronously kicks empty tile renders and blocks in `BridgeEventObjectWait`.
- **Observed impact in Pokémon Legends: Arceus:**
  - `vkQueueSubmit` driver wall time exploded to **26.8–31.0 ms/frame** (completely stalling the submit pipeline).
  - Because submissions stalled on the CPU/kernel wait, the GPU sat idle between kicks and `precise_ondemand` dropped the GPU to **396 MHz for 51% of the time**.
  - **Deceptive symptom:** Lowering resolution from 1080p to 720p or `0.75×` did **not** raise FPS (stuck at ~19.5 fps in both 720p and 1080p!), making it look CPU-bound or governor-bound until `simpleperf --trace-offcpu` exposed `KickEmptyTileRenderWithOcclusionQuery`.

### Proven Workaround
- **Default Vulkan occlusion queries OFF on `driverID == 7` (`VK_DRIVER_ID_IMAGINATION_PROPRIETARY`)** (returning a constant `1` / visible for samples-passed queries), while keeping an opt-in override (`DM_VK_OCCLUSION=1`) for edge cases.
- **Measured Result (same scene, zero graphical artifacts):**
  - `vkQueueSubmit` driver time: **`26.8 ms → 4.3–5.0 ms`** (**−82% / −22 ms/frame**)
  - `vk-submit` thread state: **`99.62%` blocked in `QueueSubmit` → `91.68%` idle, `0%` `KickEmptyTileRenderWithOcclusionQuery`, `0%` `BridgeEventObjectWait`**
  - GPU `396 MHz` residency: **`51% → 1.3–3.3%`**
  - Handheld 720p FPS: **`19.5 fps → 30.1 fps`** (locked at 30 fps cap with GPU at only `784 MHz`!)
  - Docked 1080p FPS: **`19.5 fps → 29.7–30.2 fps`**

---

## 2. Synchronous `vkQueueSubmit` Cost & Optimal Chunking (`DM_VK_SUBMIT_TH=1`, `DM_VK_CHUNK=50`, `DM_VK_CHUNK_PASS=0`)

### How PowerVR Reacts
Even without occlusion queries, `IMG_vkQueueSubmit` performs non-trivial driver work (`RGXKickTA`, `RGXTQSubmitTDM`, `RGXKickCDMInternal`, sync-fd `dup`/`close`) totaling `4.3–5.9 ms/frame`.
- Calling `vkQueueSubmit` inline on the command-recording thread blocks recording and serializes CPU + GPU work.
- Submitting the entire frame in **1 monolithic `vkQueueSubmit`** (`DM_VK_CHUNK=0`) lets the GPU sit idle while the CPU records all 900 draws (`~10 ms`), causing `precise_ondemand` to downclock and serializing `CPU recording + driver submit + GPU busy` (`40.2 ms` span → **23.8 fps**).
- Splitting a chunk **mid-render-pass** (`DM_VK_CHUNK_PASS > 0`) on a TBDR GPU forces PowerVR to store all on-chip tile attachments to DRAM and reload them in the next chunk.

### Proven Workaround
1. **Dedicated async `vk-submit` thread** (`DM_VK_SUBMIT_TH=1` auto on PowerVR) so recording and submission overlap completely (`commit` wait drops `31 ms → <2 ms`).
2. **Small pass-boundary chunking (`DM_VK_CHUNK=50`, `DM_VK_CHUNK_PASS=0`):** Submit completed render passes every ~50 draws (~8 submits/frame), without fixed-size mid-pass splits.
   - Measured Docked/Handheld comparison (with occlusion queries off):
     - `DM_VK_CHUNK=0` (1 submit/frame): `23.8 fps`, span `40.2/45.9 ms`
     - `DM_VK_CHUNK=150` (3 submits/frame): `27.8 fps`, span `35.3/44.3 ms`
     - `DM_VK_CHUNK=50` (8 submits/frame): **`30.0–30.1 fps`**, span `30.1/35.1 ms`
3. **Exception for very long passes (`DM_VK_CHUNK_DRY=150`):** pass-boundary chunking cannot help when a single pass holds ~2,150 draws (BOTW). Split such a pass only when the GPU has finished all submitted work, so the store + reload replaces idle time. BOTW open field: `24.4 → 30.0 fps` together with `DM_VK_TBDR_BARRIER=1`. See [05](05-gpu-idle-gaps-and-frame-time.md).

---

## 3. Classic `VkRenderPass` + Imageless Framebuffers vs Dynamic Rendering (`DM_VK_CLASSIC_RP=1`)

### How PowerVR Reacts
PowerVR's `VK_KHR_dynamic_rendering` (`vkCmdBeginRendering`) carries higher driver overhead per render pass than classic `VkRenderPass` + `VK_KHR_imageless_framebuffer` when frames contain 60–140 passes.

### Proven Workaround
- Default **`DM_VK_CLASSIC_RP=1`** on PowerVR (`driverID == 7`) when `imagelessFramebuffer` is supported.
- Cache `VkRenderPass` objects by `(color formats, depth/stencil format, sample count, clear/load_dc/store_dc masks)` and imageless `VkFramebuffer` objects by attachment shape.
- **Note for 0-attachment passes:** When `attachmentCount == 0`, pass `.pNext = NULL` and `.flags = 0` (do **not** set `VK_FRAMEBUFFER_CREATE_IMAGELESS_BIT` with 0 attachments) and `.pAttachments = NULL` / `.pColorAttachments = NULL`.

---

## 4. TBDR Tile Memory Optimization (`LOAD_OP_DONT_CARE`, `STORE_OP_DONT_CARE`, Attachment-less TF Passes)

### How PowerVR Reacts
As a TBDR GPU, every `VK_ATTACHMENT_LOAD_OP_LOAD` reads the entire render target from system DRAM into on-chip tile memory, and every `VK_ATTACHMENT_STORE_OP_STORE` flushes the entire tile back to DRAM. On 66+ passes per frame at 1080p, unnecessary loads/stores burn massive memory bandwidth and tile-kick latency.

### Proven Workarounds
1. **Fullscreen `LOAD_OP_DONT_CARE` (`DM_VK_TBDR_LOAD_DC` — MUST prove full NDC coverage; keep opt-in `0` if heuristic!):** Downgrading `LOAD_OP_LOAD` → `LOAD_OP_DONT_CARE` saves tile DRAM reads **only** when the first draw is mathematically proven to cover full NDC `[-1, 1]` (evaluating vertex-shader pass-through + actual vertex buffer positions, as in Metal's `first_draw_covers`).
   - **CRITICAL TRAP (BOTW Persistent Terrain Atlas Corruption):** Checking only `vertex_count in 3..6` + full-target viewport/scissor is **unsound**! Games that stream sub-tile patches into persistent multi-layer atlases — such as *Breath of the Wild*'s `1024×1024×8` `R16_UNORM` terrain heightmap (`serial 28692`), `512×512×8` `RGBA8` albedo/splat maps, and `256×256×8` `RGBA16` normal maps — draw 4-vertex sub-tile quads (`count == 4`) with full-atlas viewport/scissor. A count-only heuristic sets `LOAD_OP_DONT_CARE` on the entire atlas layer, wiping previously streamed terrain tiles to PowerVR tile-memory garbage (giant vertical extruded terrain walls, scrambled/messy terrain textures, and repetitive popping). Furthermore, live-toggling it off mid-session cannot heal already-corrupted persistent atlases until a clean restart. Keep `DM_VK_TBDR_LOAD_DC=0` by default unless backed by a true NDC coverage proof!
   - **Gotcha with translated shaders (when NDC coverage IS proven):** Emulators that append a `SpecId`-guarded alpha-test epilogue (`OpDecorate %id SpecId 1` → `OpKill`) look like they contain `OpKill`; inspect SPIR-V so shaders whose only `OpKill` is the `SpecId`-guarded epilogue qualify when alpha-test is disabled (`NVN_ALPHA_FUNC_ALWAYS` / `0`).
2. **Lookahead `STORE_OP_DONT_CARE` (`DM_VK_TBDR_STORE_DC=1`):** Scan ahead in the command stream for attachments that are overwritten/cleared before being sampled, and downgrade their `storeOp` to `VK_ATTACHMENT_STORE_OP_DONT_CARE`.
3. **Attachment-less `1×1` render passes for `rasterizerDiscardEnable`:** When a pass opens with `rasterizerDiscardEnable = VK_TRUE` and no pending clears (`!PC.n`) — e.g. Transform Feedback vertex skinning — bind **0 color attachments and 0 depth attachments** (`renderArea = 1×1`), rather than binding dummy 6-MRT `RGBA16F` color attachments with `DONT_CARE`. PowerVR skips tile-buffer allocation and 3D render kicks completely.
4. **Caution with `DM_VK_TBDR_BARRIER` (deferred pre-fragment barriers):** Tightening pass-end barriers from `ALL_COMMANDS_BIT` to fragment/transfer stages can allow TA↔3D overlap, **but** if a deferred flush triggers mid-pass when a later draw in the same pass samples a texture from the vertex stage, it forces an extra `vka_rp_end()` mid-pass split (+2 full TBDR store/reload splits/frame). Only flush pre-fragment barriers outside open passes, or keep `ALL_COMMANDS_BIT` if mid-pass splits occur. A later build gained from this switch; see [05](05-gpu-idle-gaps-and-frame-time.md).

---

## 5. SPIR-V Compiler Bug: `OpBitcast int32 → float32 → int32` NaN Canonicalization

### Symptom & Root Cause
Shader translators (e.g., Maxwell → SPIR-V) frequently move 32-bit integer bitmasks (`-1` = `0xFFFFFFFF`, `0` = `0x00000000`) through float virtual registers:

```spirv
%mask = OpSelect %int %cond %int_n1 %int_0   ; 0xFFFFFFFF or 0x00000000
%freg = OpBitcast %float %mask
...
%iret = OpBitcast %int %freg                 ; PowerVR canonicalizes 0xFFFFFFFF -> 0x7FC00000!
%fval = OpConvertSToF %float %iret           ; Produces +2.14e9 instead of -1.0!
```

On PowerVR `26.1@6967606`, `0xFFFFFFFF` is an IEEE-754 signaling/quiet NaN bit pattern that gets canonicalized inside the float register (`0x7FC00000`), destroying normal flips and boolean masks.

### Proven Workaround
- Run a SPIR-V rewrite pass (`DM_VK_PVR_BC_FIX=1` auto on PowerVR) that detects `OpBitcast %int32 (OpBitcast %float32 %src_int32)` and bypasses the round-trip directly to `%src_int32`.

---

## 6. Rasterizer / SPIR-V Bug: `gl_FrontFacing` Under Negative Viewport Height

### Symptom & Root Cause
When rendering with Vulkan Y-flip (`viewport.height < 0`, e.g., `1920 × -1080`) combined with `VK_FRONT_FACE_CLOCKWISE`, `gl_FrontFacing` in fragment shaders evaluated incorrectly on PowerVR `26.1@6967606`, flipping G-buffer normals (`N.z < 0`), saturating Fresnel rim-fog `(1 - max(dot(N, V), 0))^p` to 1.0, and rendering huts/trees/rocks bright cyan/teal.

### Proven Workaround
- Patch fragment shader loads of `gl_FrontFacing` on PowerVR (`DM_VK_PVR_FF_FIX=2` auto on PowerVR, forcing front-facing `raw || !raw` for single-sided/corrected geometry, with modes `0/1/2/3` available for testing).

---

## 7. SPIR-V Blanket `RelaxedPrecision` (FP16) Corruption

### Symptom & Root Cause
Decorating all fragment `float32`/vector ops with `RelaxedPrecision` (`DM_VK_PVR_FP16=1` or `2`) on PowerVR DXT caused visible horizontal and diagonal line artifacts across textured surfaces because UV coordinates, matrix transforms, and bitcast-derived values lost precision.

### Proven Workaround
- **Keep blanket FP16 disabled (`0`) by default on PowerVR.** Any future FP16 optimization must perform strict data-flow taint analysis to exclude UVs, derivatives, positions, depths, and bitcasts.

---

## 8. Missing Hardware `BC6H` / `BC7` Texture Compression

### Symptom & Root Cause
PowerVR DXT reports `textureCompressionBC = 0` (`textureCompressionASTC_LDR = 1`, `textureCompressionETC2 = 1`). Decoding BC6H/BC7 synchronously on a single CPU thread causes **30-second streaming freezes** when entering complex areas.

### Proven Workaround
- **CPU multi-threaded `BC7 → ASTC 4×4` transcoding** (4× less RAM/VRAM bandwidth than `RGBA8`, using a persistent worker pool) and/or **GPU compute shader BC1–BC7 decode** (reduced village load freeze from **`30.1 s → <0.5 s`**).

---

## 9. Transform Feedback (`VK_EXT_transform_feedback`) Batching & Direct Capture

### Symptom & Root Cause
Ending a render pass and copying from staging buffers after every `EndTransformFeedback` split character skinning into **19–44 separate `64×64` 6-MRT render passes (`25.2 ms` + `6.6 ms` copies)**.

### Proven Workaround
- Batch control-buffer updates until the pass ends (`DM_VK_TF_BATCH=1`), and add `VK_BUFFER_USAGE_TRANSFORM_FEEDBACK_BUFFER_BIT_EXT` to guest memory pools to bind guest buffers directly (`DM_VK_TF_DIRECT=1`) with zero staging copies.

---

## 10. Push Descriptor Partial Updates & Compute Warm-Up

- **`DM_VK_PUSH_DELTA=1` (auto on PowerVR):** Only push changed descriptor bindings (~59% fewer descriptor writes per frame).
- **`DM_VK_CS_WARM=1` (auto on PowerVR):** Pre-compile compute shaders at startup (`~80` compute PSOs in `0.1 s`), eliminating runtime compute compilation hitches.

---

## 11. TBDR Hazard: Same Texture Attached at Two Color Attachment Slots (BOTW Black 3D Scene)

### Symptom & Root Cause
In *The Legend of Zelda: Breath of the Wild*, the G-buffer render pass attaches the exact same albedo texture at both `c1` and `c2` (e.g. `c1 = c2 = serial 36703`, `VkFormat 43` sRGB) and another G-buffer target at both `c3` and `c4` (`c3 = c4 = serial 36705`, `VkFormat 37`), with color write mask `0` on the duplicate slots `c2` and `c4`.
- On immediate-mode GPUs, masked-off slots do not write back to DRAM.
- **On PowerVR TBDR** (just like Apple TBDR), each color attachment allocates its own on-chip tile buffer, loads the initial (clear/black) DRAM contents, and stores the full tile back to DRAM at pass end. The unwritten duplicate slots (`c2` and `c4`) overwrite `c1` and `c3`'s writes with stale black `(0, 0, 0, 0)` values — turning all 3D terrain, grass, trees, and Link pitch black while sky, fog, shadows, and UI remain normal.

### Proven Workaround
- Deduplicate repeated color attachment slots (`rt_dup_slot` by `(serial, base_level, min_layer)` and resolved `(vka_img, lv, l0)`): leave duplicate slots unattached (`VK_FORMAT_UNDEFINED` / `VK_ATTACHMENT_UNUSED` in classic render passes, `VK_NULL_HANDLE` in dynamic rendering) and redirect any clears targeting a duplicate slot to the first attached slot. This both fixes the black 3D scene and saves 2 full-resolution MRT tile buffers + DRAM load/stores on every G-buffer pass.

---

## 12. TPU Precision Hazard: Reduced-Precision (~FP16) UNORM/SRGB Unpack vs `Trunc(texel * 255.0)` (BOTW Glowing Clothes/Hair)

### Symptom & Root Cause
In *The Legend of Zelda: Breath of the Wild*, Link's cel-shaded clothes, trousers, hair, and axe handle rendered as flat blazing sunlit cream/yellow (`HDR = (2.000, 1.812, 0.781)` even on his shadowed back and inside cloud shadows), with zero fold shading in both outdoor gameplay and the Inventory preview.

- BOTW packs 8-bit integer material flags into the alpha channel of G-buffer `c1` (`VK_FORMAT_R8G8B8A8_SRGB`), writing **`64/255` (`0b01000000`)** for Link's cloth/hair/trousers.
- Its deferred cel-lighting shaders (`eb8c0d744a1b24eb`, `01e73d88c9a0fc7a`, etc.) unpack that byte with **`int(trunc(c1.a * 255.0))`** (`OpFMul %a %float_255` → `OpExtInst GLSL.std.450 Trunc` → `OpConvertFToS`) without adding `0.5`.
- On NVIDIA Tegra X1 (full FP32 UNORM unpack), `float32(n / 255.0) * 255.0f` never rounds below `n` (**0/256** underflows).
- **On PowerVR DXT-48-1536 (`26.1@6967606`)**, the TPU unpacks 8-bit UNORM/SRGB texels at reduced (~FP16) precision, where **131/256** byte values (including every power of two: `1, 2, 4, 8, 16, 32, 64, 128`) multiply by `255.0f` slightly below `n`:
  - `64 / 255 → f16(0.2509765625) * 255.0 = 63.99902344 → Trunc = 63 = 0b00111111` (instead of `64 = 0b01000000`)!
  - Flipping all 6 low bits from `0` to `1` turns on both the self-illuminated override flag (`& 2`) and max override strength (`& 28` = `7/7`), forcing `sun_factor = 1.0` on 100% of pixels regardless of surface normals or cast shadows.

### Proven Workaround
- Rewrite **`GLSL.std.450 Trunc` (`3`)** in place to **`GLSL.std.450 RoundEven` (`2`)** (`DM_VK_PVR_UNORM_TRUNC=1`, auto-enabled on PowerVR) whenever its operand is an `OpFMul` of `255.0f` (`0x437f0000`) or `65535.0f` (`0x477fff00`) with a value tainted by an image sample/fetch/gather/read (`OpImageSample*`, `OpImageFetch`, `OpImageGather`, `OpImageRead`, propagated through `OpVectorShuffle`, `OpCompositeExtract/Insert/Construct`, `OpCopyObject`, `OpSelect`, `OpPhi`, GLSL `Min/Max/Clamp`, and local `OpStore`/`OpLoad`).
- Zero SPIR-V size change (single-word in-place opcode patch), zero GPU ALU overhead, and **0/256** (0/65536) error across both FP32 and FP16/10-bit TPU unpacks. Verified on Pixel 10 Pro XL: restores crisp cel-shaded cloth/hair/trouser shadows outdoors and in Inventory.

---

## 13. PowerVR FBCDC Tile Compression Hazard Under `VK_IMAGE_LAYOUT_GENERAL` (Single-Frame `16×16` / `32×32` Tile Pops)

### Symptom & Root Cause
Even while standing completely idle in *Breath of the Wild*, razor-sharp grid-aligned `16×16`, `32×16`, `16×32`, and `32×32` tiles (in `1280×720`) popped in for a single frame as solid black, shadowed, neon green, or magenta (`64` corrupted tile hits per 5 seconds at default settings).

- When optimal color `VkImage`s are created without bare `VK_IMAGE_CREATE_MUTABLE_FORMAT_BIT` (or with a narrow `VkImageFormatListCreateInfo` — `DM_VK_UBWC=1`, designed to preserve Adreno UBWC), PowerVR Zeus (`26.1@6967606`) enables **FBCDC (Frame Buffer Compression)** on those render targets (`16×16` / `32×32` compression tiles).
- Because `vk_android` keeps all images in **`VK_IMAGE_LAYOUT_GENERAL`** across render passes, transfers, and shader reads without explicit layout transitions, PowerVR's FBCDC compression metadata/tile headers intermittently desynchronize across passes/submits, causing individual tiles to decode as black or stale/corrupted data for 1 frame.

### Proven Workaround
- Default **`DM_VK_UBWC=0`** on `VK_DRIVER_ID_IMAGINATION_PROPRIETARY` (`driverID == 7`), creating color images with bare `VK_IMAGE_CREATE_MUTABLE_FORMAT_BIT` and no `VkImageFormatListCreateInfo` (`vka_tex.c`, `vka_tbuf.c`), which disables FBCDC cleanly.
- Verified on Pixel 10 Pro XL with all PowerVR performance defaults (`CLASSIC_RP=1`, `SUBMIT_TH=1`, `CHUNK=50`, `TBDR_STORE_DC=1`, `OCCLUSION=0`) active: solid tile pops dropped from **`64 → 0`** over 166 frames at full `22 fps` (no GPU regression).

---

## 14. CPU/UBO Replay Bottlenecks on PowerVR + Tensor G5 (`0x7` Guest RAM Reads, `DM_VK_WRITE_MEMO`, `pvr_lean`)

### Empirical Findings on Pixel 10 Pro XL (BOTW Open World, ~3,800–3,900 Draws/Frame)
1. **Uncached `0x7` Guest RAM Read Bottleneck & Submission-Scoped `0xb` Shadow Caching (`DM_VK_UB_SUB_CACHE=1`):**
   - Placed guest memory on PowerVR uses uncached write-combined memory type `1` (`0x7`, CPU read ~`1.29 GB/s`). Reconstructing ~`220 × 64 KiB` deferred UBO shadows (`14.4 MB/frame`) from `0x7` keeps `shad` at `~2.86 µs/draw` even when writing into `0xb` (`HOST_CACHED`) scratch buffers.
   - Pairing a submission-scoped `0xb` shadow cache (`g_ubsub[64]`, invalidated only by non-update GPU writes or overlapping inline updates on flush) with cross-stage `draw_ub_max` (keeping paired VS/FS UBO sizes consistent so pass memoization is never broken) and `ub_hazard` unique-address deduplication delivered:
     - `sub` shadow cache hits: **`217–221 / 220–224` shadows/frame** (**~99%** hit rate)
     - `vka_tex_gw_overlay` scans: **`63,513 → 1,255–1,489` entries/frame** (**45× reduction**)
     - Timed `shad` cost: **`2.86 → 0.24 µs/draw`** (**12× speedup**)
2. **Per-Binding Descriptor Write Memoization Active With Deferred UBOs (`DM_VK_WRITE_MEMO=1`):**
   - By keying per-binding descriptor reuse (`vka_draw.c` `g_wm`) on `g_ub_epoch` (and `g_rp_epoch`, `vka_tex_epoch`, `g_sub_n`, `vka_mem_gen`, `vka_env_gen`, frame, fence, cb) instead of requiring `UB.n == 0`, safe in-place UBOs, `c1`, samplers, and memoized sampled images still reuse descriptors even when deferred UBO shadows are active (`220/frame`).
   - Verified A/B on Pixel 10 Pro XL in BOTW open world: **`66%` set-write reuse** across `13.5M` lookups, **`75%` fewer in-place UBO cache probes** (`18,800 → 4,754/frame`), **`86%` fewer image lookups**, cutting descriptor write time **`1.41 → 1.11 µs/draw`**.
3. **PowerVR SPIR-V Float Helper Stripping (`DM_VK_PVR_LEAN=1`) & Async PSO Stealing (`DM_VK_PSO_STEAL=1`):**
   - PowerVR DXT reports `shaderDenormFlushToZeroFloat32=0` and `shaderDenormPreserveFloat32=0`; Switch-exact Metal-oriented float selects/compares (`FPRoundDirected`, `FPFlushSigned`, `FlushDenormal`, `FPMinMax`) inflate ALU length and register pressure. Stripping them offline (`vk_android_pvr.py`) and at runtime (`vka_spv_pvr_lean`, auto-on for PowerVR) keeps pre-translated libraries lean without rebuilding, while `DM_VK_PSO_STEAL=1` avoids sleeping on `busy_wait` when a background pipeline job is still queued.

---

## 15. Lossless Shader Fetch Coalescing (`DM_VK_PVR_VEC4`), TBDR Pass-End Barriers, and Chunking (`DM_VK_CHUNK`)

### Empirical Findings on Pixel 10 Pro XL (BOTW Open World, ~3,900–4,100 Draws/Frame)
1. **Why `DM_VK_TBDR_BARRIER=1` Regresses on PowerVR (`20.6–21.3 → 17.2–20.5 fps`):**
   - Deferring pre-fragment synchronization from `vka_rp_end` until a draw whose `VS`/`TCS`/`TES`/`GS`/`MS` has `reads_tex_or_mem` (or indirect args) causes mid-pass splits whenever such a draw arrives after an open pass has already started (`+14` render passes/frame observed via `DM_VK_TBDR_LOG=1`, `end(br)` up to `608 / 60 frames`).
   - On PowerVR TBDR (`DM_VK_CLASSIC_RP=1`), each split forces extra tile store + reload (`GPU busy p50/p90: 36.9–39.2 / 67.6–73.0 ms → 37.7–50.8 / 66.1–93.4 ms`). On these builds, **`DM_VK_TBDR_BARRIER=0`** was the better setting.
   - **Update (later build, live A/B):** the same switch was a gain in BOTW's open field, small alone (`23.4 → 24.3–24.4 fps`) and larger combined with long-pass splitting (`27.8 → 29.9 fps`). Why the builds differ is not established, so A/B it. See [05](05-gpu-idle-gaps-and-frame-time.md).
2. **`DM_VK_CHUNK` Adaptive `50 → 200` vs Larger Batches (`400`):**
   - With recording down to `~17–18 ms/frame`, testing `DM_VK_CHUNK=400` (`~12` parts/frame) regressed BOTW to **`18.1–20.0 fps`** (`GPU busy p50 39.5–42.2 ms`, `recording start to GPU end p50 46.4–50.2 ms`) vs **`20.6–21.3 fps`** (`GPU busy p50 36.9–39.2 ms`, `44.5–45.2 ms`) at adaptive `50 → 200`. Early first-part submission keeps PowerVR fed and avoids idle governor drop-downs.
3. **Constant-Row + Dynamic UBO `vec4` Coalescing (`DM_VK_PVR_VEC4=1`):**
   - Translated Switch shaders read `{vec4 [N]}` uniform blocks as individual 4-byte scalar `OpLoad`s, emitting up to 4× more `dma.ld` instructions on PowerVR DXT-48-1536.
   - Extending `pvr_ubo_vec4` beyond dynamic `(idx >> 2, idx & 3)` indexing to **constant-row** `(c0[row].x..w)` loads within a basic block multiplied matches by **>5×** on BOTW (`botw_dmsh_vk.lib` 10% sample: `36,129` constant-row groups saving `75,919` scalar loads vs `13,868` dynamic).
   - At runtime (`vka_spv_pvr_ubo_vec4` before `vka_spv_ub_bounds`, auto `1` on `driver_id=7`), BOTW Great Plateau coalesced **`108,962` scalar UBO loads across 1,024+ shaders** with zero visual regression. Combined with lock-free storage-pending memoization (`g_st_memo`) and per-submission cached `VKA_ENV` flags, `images+pass+key` dropped **`1.43–1.51 → 1.25–1.37 µs/draw`** (`20.8–21.5 fps`), confirming BOTW open world remains bottlenecked on PowerVR GPU shading/rasterization (`37.9–39.1 ms` p50) rather than replay CPU.


