---
name: godot-mobile-optimization
description: Review Godot 4 mobile rendering, CPU physics and memory budgets or optimize bottlenecks; use with measured Android target workloads.
---

# Optimize against the target renderer

Read project budgets and load godot-performance-workflows when available for baseline methodology. Identify CPU/GPU/IO/thermal bottleneck before coding. Keep quality and gameplay invariants unchanged unless a spec explicitly allows a change.

| Bottleneck | Candidate interventions |
|---|---|
| GPU fill/shader | internal render scale, MSAA, transparent overdraw, particles, simpler materials, fewer expensive passes |
| Submission/geometry | spatial MultiMesh groups, mesh LOD/HLOD, material reuse, occlusion where useful, simplified far props |
| Lighting | baked/static where supported, conservative shadow atlas/distance, limit local shadowed lights |
| CPU | budget perception/nav/animation ticks, bounded update queues, simple collision shapes/layers, avoid recurring allocations/search |
| Memory/IO | texture formats and mipmaps, bounded cache, shared resources, async load with readiness polling, staged scene integration |
| Thermal | sustainable frame cap, quality tier or explicit degradation policy, pause background work |

Validate each feature on the pinned renderer/version: Forward+ automatic instancing is not a Mobile guarantee; MultiMesh trades per-instance culling for grouped submits. Baked GI and compression support must be tested. Do not sum overlapping CPU/GPU workload times as displayed frame time.

Compare equivalent runs (resolution, route, actor count, warm/cold, temperature, build). Track p50/p95/p99, hitches, memory, thermal, fidelity and behavior. Report unavailable GPU counters honestly. Keep raw evidence local. Never equate workstation FPS or headless benchmarks with phone performance.

See https://docs.godotengine.org/en/stable/tutorials/performance/optimizing_3d_performance.html (matching version).
