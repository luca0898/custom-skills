---
name: blender-game-asset-pipeline
description: Create or audit optimized original/licensed game-ready Blender and glTF assets, including scale, mesh topology, materials, LOD, collisions and reproducible imports.
---

# Author once, export reproducibly

- Record source/license/author and intended game use; check restrictions per asset/texture/animation. Keep editable source distinct from generated GLB and runtime imported scenes.
- Use verified meter scale, consistent front axis/pivot, transforms, naming, and expected mesh/material slots. Check invalid/degenerate geometry, normals, UVs and texture sizes/formats; avoid gratuitous materials and variants.
- Derive triangle/LOD/material/texture budgets from actual asset category and platform contract; preserve silhouette and gameplay-relevant geometry. Reuse atlas/resources where measurable, but avoid excessive atlas residency.
- Design simple collision proxies and openings matching actual movement. Verify rigs/skin weights/animation clip names and import compatibility if animated; avoid editing imported output as source.
- Export glTF/GLB with pinned tooling/settings. Import on target engine; record counts and asset provenance. Verify isolated and in-context real renders and collision/animation/interaction. Load godot-3d-prop-integration for prop replacements.
- No external asset generation/download/service without approved policy and recorded license. Any MCP/Python editor execution should be limited to project inputs and reviewed output.
