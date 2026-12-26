---
name: game-qa-playtest
description: Verify playable game changes with reproducible scenario tests, visual inspection and actual controller or platform behavior; use for independent QA.
---

# Evidence-based playtest

- Resolve build/commit, scene/start state, input device, quality and expected acceptance scenarios. Use disposable saves/fixtures; do not modify production user data.
- Execute normal path and important failure/retry/lifecycle paths. For each: setup, actions, expectation, observation, result, evidence and repro steps. Distinguish observed from not run; report blockers instead of assuming success.
- Use engine/MCP runtime inspection, input injection and screenshots when available and authorized. Inspect actual frames rather than claiming visual QA from scripts; preserve raw logs. Automated input cannot judge subjective feel or physical controller/audio.
- Check regression on affected prior capabilities, camera/controls, legibility/focus, collision, mission states and offline behavior as relevant. Check performance gates only with comparable measured evidence.
- Return compact severity-sorted defects with environment and repro, scenario coverage, untested items and verdict. During independent QA do not edit code, specs or tasks.
