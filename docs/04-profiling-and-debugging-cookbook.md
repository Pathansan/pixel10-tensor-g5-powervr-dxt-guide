# 04 — Profiling & Debugging Cookbook (Pixel 10 Pro XL, Non-Root ADB)

All commands below work out-of-the-box over USB ADB on a **non-rooted** Pixel 10 Pro XL running Android 17 (SDK 37).

---

## 1. GPU Frequency Residency (`34f00000.gpu0/trans_stat`)

> **Note:** Unprivileged Android apps get `EACCES` (SELinux) on `/sys/class/devfreq/*`, but `adb shell` can read all devfreq counters directly.

```bash
python3 - <<'PY'
import subprocess, time
def sh(cmd): return subprocess.check_output(["adb", "shell", cmd], text=True)
def read_freq():
    res = {}
    for line in sh("cat /sys/class/devfreq/34f00000.gpu0/trans_stat").splitlines():
        if ":" in line and line.strip()[0].isdigit():
            parts = line.split()
            res[int(parts[0].rstrip(":")) // 1000000] = int(parts[-1])
    return res

f0 = read_freq(); time.sleep(5); f1 = read_freq()
keys = sorted(set(f0) & set(f1))
tot = sum(f1[k] - f0[k] for k in keys)
wavg = sum(k * (f1[k] - f0[k]) / tot for k in keys) if tot else 0
print(f"GPU freq residency (5s, active={tot} ms, weighted avg={wavg:.0f} MHz):")
for k in keys:
    d = f1[k] - f0[k]
    if d > 0:
        print(f"  {k:4d} MHz: {d:5d} ms ({100.0 * d / tot:5.1f}%)")
PY
```

Check GPU vote manager (thermal throttling vs PowerHAL floor):
```bash
adb shell 'head -n 5 /sys/class/devfreq/34f00000.gpu0/vote_manager/*'
```

---

## 2. ADPF Session & Per-Thread `uclamp.min` Inspection

Verify which TIDs are actually accepted into the 5-thread `GraphicsPipeline` ADPF session:
```bash
PID=$(adb shell pidof <PACKAGE:PROCESS> | tr -d '\r')
adb shell dumpsys performance_hint | grep -A 15 -B 2 "PID: $PID"
adb shell ps -T -p "$PID" -o TID,CMD
```

Check whether PowerHAL is actually raising `uclamp.min` on those threads (`0` = ignored/decayed, `240–480` = mid boost, `700–1024` = big/prime boost):
```bash
adb shell "grep -E 'uclamp\.min|prio' /proc/$PID/task/<TID>/sched"
```

---

## 3. Off-CPU + On-CPU `simpleperf` Profiling (Exposing Driver Stalls)

> **Critical:** On Android 17 non-root, running `simpleperf record -t <TID>` without `--app <PACKAGE>` fails with `Permission denied` on `cpu-clock:u`. Pass `--app <PACKAGE>` (works on `DEBUGGABLE` APKs). On non-debuggable release-signed APKs, `simpleperf` fails with `Permission denied` (`cpu-cycles:u` / `cpu-clock:u`); use in-process `cntvct_el0` sub-timers and live runtime control hooks (`DM_CTL` / `ctl.txt`) instead, alongside `adb shell` `devfreq` reads.

```bash
PID=$(adb shell pidof <PACKAGE:PROCESS> | tr -d '\r')
SUBTID=$(adb shell "ps -T -p $PID -o TID,CMD" | grep vk-submit | awk '{print $1}' | head -1 | tr -d '\r')

# Off-CPU + On-CPU trace (reveals kernel ioctl waits like BridgeEventObjectWait!)
adb shell "/system/bin/simpleperf record --app <PACKAGE> -t $SUBTID --duration 3 -g --trace-offcpu -e cpu-clock:u -o /data/local/tmp/sp.data"
adb shell "/system/bin/simpleperf report -i /data/local/tmp/sp.data -g --sort symbol --percent-limit 2"
```

---

## 4. Measured Optimization Progression (Pokémon Legends: Arceus, Jubilife Village)

| Stage / Fix | Mode | FPS | `vkQueueSubmit` Driver ms | Replay Recording ms | GPU `396 MHz` Idle % | Key Driver/Hardware Discovery |
|---|---|---|---|---|---|---|
| Baseline (no PowerVR fixes) | 1080p | ~15–19 fps | 26–31 ms | 40.5 ms | 51–62% | Missing BC6H/7 (30s stall), cyan normals, TF 44 passes, sync submits |
| + BC7→ASTC / GPU BC + `FF_FIX=2` + `BC_FIX=1` + `TF_BATCH`/`TF_DIRECT` + `CLASSIC_RP=1` | 1080p | ~19.5 fps | 26–31 ms | 40.5 ms | 51% | Visuals 100% clean, load stall eliminated |
| + Async `vk-submit` (`DM_VK_SUBMIT_TH=1`) | 1080p | ~19.5 fps | 26–31 ms | 12.2 ms | 51% | Recording 40.5 → 12.2 ms, commit 31 → 2.8 ms |
| + ADPF 5-thread priority slots + multi-thread CPU sum + `SpecId=1` `LOAD_OP_DONT_CARE` | 720p / 0.75× | ~20.3 fps | 26.8 ms | 6.5–7.4 ms | 51% | `vk-submit` inside ADPF cap; recording 12.6 → 6.9 ms; still capped by `vkQueueSubmit`! |
| **+ `DM_VK_OCCLUSION=0` (eliminated `KickEmptyTileRenderWithOcclusionQuery`)** | **Handheld 720p (1×)** | **30.0–30.1 fps** | **4.3–5.0 ms** | **6.5–7.4 ms** | **3.3%** | **`vkQueueSubmit` −82%, GPU runs effortlessly at 784 MHz avg (0% at 1094 MHz!)** |
| **+ `DM_VK_OCCLUSION=0`** | **Docked 1080p (1×)** | **28.7–30.2 fps** | **4.7–5.3 ms** | **7.0–8.8 ms** | **1.3%** | **GPU busy 27–28 ms at 849 MHz avg (0% at 1094 MHz); CPU `uclamp.min` capped at 480** |
| **+ Auto `DM_VK_OCCLUSION=0`, attachment-less `1×1` TF passes, `APerformanceHint_setNativeSurfaces` + `notifyWorkloadIncrease` + ADPF critical-path CPU floor (`8f76563`, empty `env.txt`)** | **Docked 1080p (1×, out-of-the-box)** | **30.0–30.1 fps (locked!)** | **3.9–4.2 ms** | **6.0–6.4 ms** | **0.0%** | **Total GPU pass time `25.13 ms` (down from `48.11 ms`); GPU `893 MHz` avg (`998 MHz 40.5%`, `0%` at `396 MHz` and `0%` at `1094 MHz`); `thermal 0`, `headroom 0.71`** |
