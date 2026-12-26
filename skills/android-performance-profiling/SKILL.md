---
name: android-performance-profiling
description: Collect and interpret Android game performance, frame pacing, memory, thermal and battery evidence using a physical target, ADB and profiling tools.
---

# Measure sustained Android behavior

1. Identify exactly one authorized device (adb devices -l; select serial internally with -s if needed), build/package, Android/driver/renderer/preset, display mode, battery/thermal conditions and route. Do not include serial or personal logs in reports.
2. Use repeatable warmed and cold scenarios, separate diagnostic instrumentation from release-like measurements, avoid charging/screen recording during baseline if project requires. Record missing device/tool as blocked.
3. Use authorized package-scoped diagnostics: adb shell dumpsys meminfo PACKAGE for PSS; thermalservice when accessible; app/engine logs; Godot monitors and Perfetto/FrameTimeline where supported. FrameTimeline coverage may depend on surface/Android version; verify actual app frames and timestamp units before computing percentiles. GPU counters unavailable is not zero.
4. Compare same route, build settings, load and conditions; capture p50/95/99 with defined percentile method, slow frames, mean sustained FPS, memory peaks/residuals, thermal state and battery delta. Record run count and duration. Do not use CPU/GPU workload sum as presentation time.
5. Keep raw traces outside Git, summarize per run. Never disable thermal protection, alter device settings silently or reboot/clear app data without explicit authorization. Device results apply only to tested build/profile/conditions.

Return approved/rejected/inconclusive per project's gate. References: https://perfetto.dev/docs/data-sources/frametimeline and https://developer.android.com/topic/performance.
