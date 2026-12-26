---
name: godot-world-streaming
description: Design or verify bounded Godot 3D world streaming, async loading, sector residency, collision safety and stable mutable state across unload/reload.
---

# Streaming contracts

- Identify sector keys, stable IDs, dependencies, scene ownership, memory limits, load/unload hysteresis and movement horizon. Separate authored facts from mutable world/session state and resident node instances.
- Use explicit sector lifecycle (requested, loading, ready, integrating, resident, retiring, failed). Request before needed, poll load status; avoid blocking threaded_get on unfinished loads. Background resource loading does not make live scene/physics mutation thread-safe. Bound integration work on the main thread, measure individual expensive steps.
- Maintain collision/navigation for the player and required actors before visual/interaction retirement. Loading failure/cancellation must leave old required cells intact; teleport/moto travel must not outrun collision. Avoid unbounded prefetch/resident cache.
- Stable semantic IDs survive load order, scene rebuild and save migration. Persist mutations separate from procedural seed; never use instance IDs or node order as save IDs. If procedural, derive independent seeded streams and canonical shared edges; test reversed load order and negative coordinates.
- Test repeated crossing, fast movement, reversal, canceled load, failed resource, return after interaction, NPCs spanning boundaries, suspend/resume and memory after repeated cycles. Compare hitches and memory with equivalent route.
- Do not introduce streaming before a working small-world baseline if roadmap defers it.
