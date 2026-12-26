---
name: godot-scene-validation
description: Inspect or edit Godot 4 scenes and resources safely, including node ownership, references, imported assets and editor/runtime verification.
---

# Validate scene contracts

- Inspect current scene tree, inherited/instanced scenes, external and subresources, UIDs and script attachments. Prefer verified editor operations for complex edits or minimal text patches for simple ones; never rewrite an entire scene from a guess.
- Preserve ownership of saved nodes, node types, stable resource references, exported NodePaths, groups, signals, collision masks and transforms. Never edit generated .godot cache or imported output as the source.
- For editor/MCP writes, restrict to the assigned scene; use local undo or a Git checkpoint; inspect diff after save. Do not let an agent and editor overwrite the same file simultaneously.
- Import and load the scene with the pinned engine. Verify instantiation, tree ownership, dependencies and absence of orphan/duplicate nodes with targeted checks.
- Test runtime behavior and visual/collision alignment in actual scene. Reopen after save to catch unsaved edits. Headless does not prove visual appearance.
