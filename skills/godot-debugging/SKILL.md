---
name: godot-debugging
description: Investigate Godot runtime, script, scene, import, physics or build failures using reproduction, logs and regression tests.
---

# Diagnose before patching

1. Reproduce the smallest failing case with exact engine/build, scene, input, seed and platform. Preserve original error, stack, timing and expected/actual behavior.
2. Inspect only implicated scripts/resources and recent diff. Classify parser/import/scene wiring/lifecycle/physics/data/race/renderer/device issue. Use debugger, remote tree or targeted logs; avoid logging in every frame.
3. Establish one falsifiable hypothesis and test it. Check resource sharing, signal reconnects, valid-instance lifetime, deferred free, node readiness, thread affinity and physics layer masks if pertinent.
4. Patch root cause minimally, preserving contracts and save compatibility. Add a regression check that fails before/fixes after if possible. Remove temporary instrumentation.
5. Repeat the original reproduction and nearby regression tests in equivalent conditions. Record remaining uncertainty; if cannot reproduce, do not guess a fix or label resolved.
