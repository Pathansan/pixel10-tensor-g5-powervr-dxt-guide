# 05 — GPU Idle Gaps: Finding and Removing Lost Frame Time

In *Breath of the Wild*'s open field, the GPU spent several milliseconds of every frame waiting for the CPU to finish recording one very long render pass. Splitting that pass **only when the GPU had run out of work**, and letting tiling overlap the previous pass, took the same spot from **about 24 fps to the 30 fps cap** with no change to resolution, effects or shader precision.

**Test setup:** one Pixel 10 Pro XL, Android 17, driver `26.1@6967606`, NVN → Vulkan renderer (replay thread → `vk-enc` → `vk-submit`). The game chose a 1440×810 scene with 1080p output in every run. Settings were switched live while standing at the same spot.

**Implementation:** [`peanuts_native_powervr`, commit `20dc8fea`](https://github.com/Pathansan/peanuts_native_powervr/commit/20dc8fea) (`dev` branch).

---

## 1. Measure Busy Time and Span Separately

Write a GPU timestamp at the start and end of every submitted part, then compute:

| Value | Meaning |
|---|---|
| **Busy** | Sum of the time the GPU spent executing parts |
| **Span** | Start of CPU recording to the end of the last GPU part |
| **Span − busy** | Mostly time the GPU spent waiting for work |

- **Large busy time:** the GPU has too much work, or its clock is low. Look at per-pass cost and clocks.
- **Large span − busy:** the GPU is being starved. Look at when work is submitted.

This game submits frame N+1 only after frame N's GPU work completes, so here idle time inside a frame is lost frame time.

**Use p50 here, not p90.** In about a quarter of the baseline frames, GPU time was credited to the wrong frame, which made p90 about double p50.

---

## 2. What the Baseline Frame Looked Like

One baseline frame of the BOTW open field (times from the start of recording):

| Time | Event |
|---|---|
| +1.5 ms | First part submitted; the GPU finishes it in 1.3 ms |
| about +6 ms | The next part is *one render pass of ~2,150 draws*. Its first draws are recorded, but it cannot be submitted until the pass ends, so the GPU waits |
| +13 ms | Recording ends |
| +36 ms | GPU finishes: the 33.3 ms budget for 30 fps is missed |

- Submitting only at pass boundaries cannot fix this, because the pass itself is the gap. Changing the submit size alone (50, 100 or adaptive) gave 23.2–23.7 fps, no real difference.
- The long G-buffer pass was not expensive to execute: about 3.7 ms for ~2,232 draws. Much of the remaining GPU time was in ~130–140 mostly small passes, at about 0.2–0.5 ms each.

---

## 3. The Two Changes

### A. Split a long pass only when the GPU has run dry (`DM_VK_CHUNK_DRY=150`)
End the open pass with its attachments stored, submit it, and continue in a new pass that loads them. Splitting costs a tile store and reload, so it happens only when all of these hold:

1. At least *n* draws were recorded since the last submit (*n* starts at 150).
2. The GPU has finished everything already handed to it. This is read without waiting, from the last part's end timestamp, or from the previous submission's fence if no part has been submitted yet.
3. The target is under 16M pixels.

*n* doubles after every split in a submission. BOTW averaged about 2.2 splits per frame.

Two correctness traps:
- **Stale timestamps:** a reused query slot still holds its previous values until the GPU runs the reset. Accept a timestamp only if it is later than that slot's previous last one.
- **`STORE_OP_DONT_CARE`:** a pass that *may* be split must keep its stores, or the second half loads undefined tiles.

### B. Narrow pass-end barriers (`DM_VK_TBDR_BARRIER=1`)
After a pass that only writes attachments, synchronize with the fragment, attachment, compute and transfer stages instead of `ALL_COMMANDS`. The next pass's geometry (TA) work can then overlap the previous pass's fragment (3D) work. Pre-fragment stages are synchronized later, when a draw actually reads textures or memory in those stages or uses indirect arguments.

---

## 4. Results

### BOTW, effect of each change (~3,830 draws/frame)
This run used fixed split sizes, before the "GPU has run dry" rule existed.

| Configuration | FPS | GPU busy p50 | Notes |
|---|---|---|---|
| Neither | 23.4 | 35.9 ms | Average GPU clock 939 MHz; 39% of samples at 1094 MHz |
| Barrier only | 24.3–24.4 | 33.4 ms | |
| Split only (every 700 draws) | 27.8 | — | |
| **Both** (split every 700) | **29.9** | **29.4 ms** | Span 32.4 ms; average clock 1055 MHz; 71% of samples at 1094 MHz |
| Both (split every 1100) | 28.1 | — | Too coarse |

Split sizes from 300 to 800 all gave about 30 fps.

### BOTW, final build `20dc8fea` (~3,555 draws/frame)

| | Both off | Both on |
|---|---|---|
| FPS | 24.4 | **30.0 (cap)** |
| GPU busy p50 | 36–37 ms | **~26.8 ms** |
| Span p50 | 40–41 ms | **~30.3 ms** |
| `vkQueueSubmit` driver time per frame | 9.9–10.8 ms | 7.6–8.9 ms |

### *Pokémon Legends: Arceus*, open field (~510–550 draws/frame)
No visible benefit: the scene already ran at about the 30 fps cap.

| | FPS | GPU busy | Span |
|---|---|---|---|
| Both off | 29.6–30.0 | 27.2–27.3 ms | 31.6–32.1 ms |
| Both on | 29.8–30.0 | 27.1–27.4 ms | 31.2–31.6 ms |
| Barrier only (single run) | 30.0 | 25.4 ms | 30.6 ms |

The lower busy time with the barrier alone suggests that splitting may cost a little in light scenes. It was one run and needs repeating.

### Picture check
Off/on screenshots of BOTW differed only in things that move anyway (clouds, dust, cloud shadows, idle animation, map pulse). Arceus was checked by eye from one screenshot, without an off/on comparison.

---

## 5. Why Busy Time Fell Too: GPU Clocks

With both changes on, busy time fell as well as waiting. In the first BOTW run the average clock rose from 939 to 1055 MHz.

- **Measured:** at baseline the GPU was at its 1094 MHz maximum in only about 40–50% of samples and dipped as low as 576 MHz, at thermal status 0.
- **Inferred:** `precise_ondemand` reads the idle gaps as low load and lowers the clock, so the gap costs time twice. This fits the measurements but was not isolated from the effect of barrier overlap.
- **ADPF did not prevent it:** `powerhint_min_freq` was 0 in 55 of 60 samples and 396 MHz in the other 5, which is no higher than the normal floor.

---

## 6. Is Your Game Affected?

Medians from existing logs, **before** these changes. They show where time may be recoverable, not measured gains.

| Game (scenes at or above this draw count) | FPS | GPU busy | Span − busy |
|---|---|---|---|
| Persona 5 Royal (1,600+) | 27.3 | 26.4 ms | 6.0 ms |
| Pokémon Legends: Arceus (1,200+) | 25.9 | 32.2 ms | 4.7 ms |
| Pokémon Legends: Z-A (800+) | 23.1 | 35.1 ms | 4.4 ms |
| Tears of the Kingdom (1,600+) | 21.1 | 37.0 ms | 6.9 ms |
| Breath of the Wild (3,600+) | 20.3 | 39.9 ms | 5.7 ms |

Where busy time alone is over 33.3 ms, closing the gaps is not enough for 30 fps unless busy time falls too, as it did in BOTW.

---

## 7. Limits and Open Questions

- One phone, one driver version, and gains confirmed in **one BOTW area only**. Villages, fights and other games still need testing.
- **Conflict with earlier results:** older builds measured `DM_VK_TBDR_BARRIER=1` as a *regression* in BOTW (`20.6–21.3 → 17.2–20.5 fps`, [02 §15](02-powervr-driver-bugs-and-workarounds.md)). Here it helped slightly alone and more together with splitting. The reason for the difference is not established, so A/B it on your own build.
- **Heat:** BOTW still held 30.0 fps at thermal status 2 (about 43–44 °C skin). The phone later reached status 3 after long use. No controlled long-session test has been done.
