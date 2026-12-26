---
name: godot-architecture
description: Design or review modular Godot 4 game architecture, node composition, typed scripts, scene ownership, resource lifetimes and state boundaries.
---

# Keep the engine's composition model

- Identify actual systems, dependency direction, entry points, state owner and lifetime before changing structure. Prefer a focused scene/component with exported typed links and signals over hardcoded node paths or deep inheritance.
- Keep domain transitions/data separate from engine-facing input, animation, audio, rendering and storage adapters when useful. Avoid autoloads for per-scene state, global event buses for ordinary local communication, and speculative ECS/framework layers.
- Establish contracts: who owns creation/free, subscriptions, deferred mutations, scene changes and errors. Resources are often shared; do not mutate per-instance state in shared assets.
- Separate physics ticks from frame/visual interpolation. Avoid unconditional hot-path node searches or per-frame allocations; measure before premature optimization.
- Confirm version/runtime API using godot-api-validation. Review compatibility with existing scenes, saved resource IDs and exports.
- Produce a short ADR only for consequential tradeoffs. Implement the smallest reversible slice with explicit tests (load, unload, duplicate instance, paused/resumed, failed dependency).

Output responsibilities, dependencies, invariants, risks and verification.
