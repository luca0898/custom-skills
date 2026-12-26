---
name: godot-testing
description: Build and validate deterministic Godot 4 unit, integration, scene and headless tests; use before declaring a gameplay or engine change complete.
---

# Layer tests by evidence

- Read project test commands and installed framework versions. Use existing runner (GUT, GdUnit4, native harness or .NET runner); do not add another without justification.
- Cover domain transitions with fixed fixtures/seed and relevant negative cases. Use scene tests for node wiring, signals, physics boundaries, lifecycle, repeated instantiate/free and input actions. Avoid sleep-based assertions; advance controlled frames/ticks with a timeout.
- Import resources in the pinned engine; execute syntax checks for touched scripts and scoped project smoke tests. Confirm flags via --help and inspect errors/warnings. C# tests must also verify the Godot runtime boundary.
- Run each command once with raw logs, exit status, timeout and positive test-count/assertion evidence. Zero tests discovered, timeouts, missing tools and script errors are not success. Inject a failure if runner correctness is uncertain.
- For rendered effects inspect screenshots/motion in a real renderer; for devices run actual hardware tests. Never substitute headless for GPU, input hardware, audio routing or Android lifecycle.
- Report test IDs/scenarios, commands, status, failure location and unverified behavior. Do not fabricate or silently skip acceptance checks.
