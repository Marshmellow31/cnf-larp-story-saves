# CNF-Larp Series S gameplay capture

The latest completed run was recorded on December 7, 2026, from
23:10:45 to 23:31:21 IST (20 min
35 sec), using CNF-Larp v1.2.3 in Series S mode
on an Intel Core i9-14900HX, RTX 4070 Laptop GPU, and 16 GB system RAM.

[Performance log](performance.log) contains 1063 recorded performance
lines from the latest run, including frame pacing, FPS, GPU utilization,
graphics and process memory, Reflex, and pipeline worker diagnostics.
The 241 recorded FPS intervals ranged from 1.0 to
60.4 FPS, with a median of 28.6 FPS per interval.
These are interval statistics for the full session, which includes startup and
menu time. The run began with DLSS Native and 2x frame generation, then switched
to DLSS Performance and disabled frame generation, so the figures span both.

## Current settings

- 1920 × 1080, borderless, with a 60 FPS launcher cap.
- DLSS Performance, sharpening 0.5, frame generation off, motion blur off.
- Automatic streaming budget, mini performance overlay, default controls.
- Six pipeline workers, confirmed in the latest run's log.
- NVIDIA shader heap currently set to 2048 MiB.

The [settings folder](settings/) contains the launcher options, controls,
per-title settings, menu style, and game settings XML copied from disk.
The layer and launcher files record the effective overrides where they differ
from the game's settings XML. The saved binary settings profile matches the
profile already in the repository's laptop handoff byte for byte.
