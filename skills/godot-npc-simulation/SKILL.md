---
name: godot-npc-simulation
description: Design or optimize Godot 4 NPC states, perception, navigation and simulation budgets in games.
---

# Bound simulation without changing rules

- Separate semantic behavior/state transitions from sensors, navigation, animation and representation. Define update frequencies, priority tiers, visibility/distance and essential actor invariants.
- Perception: filter candidates cheaply, bound sensor work per tick, line-of-sight and hearing queries with clear layers/cooldowns, deterministic tie-breaking where required. Keep false positive/negative cases explicit.
- Navigation: throttle path requests, stagger work, preserve a safe valid route while pending, handle unreachable/changed destinations and blocked paths. Don't recompute every frame or cancel continuously.
- Use low-cost representations offscreen only when equivalent outcomes are allowed; never remove essential mission actors or ignore persistent state. Set caps and fairness so low-priority entities eventually update.
- Test multiple actors, boundaries, pause, movement, unreachable goals, despawn/reload, and stress workload. Measure CPU tick cost and tail latency at agreed actor count; do not infer quality solely from FPS.
