---
name: godot-api-validation
description: Verify Godot 4 APIs, renderer and platform availability before changing GDScript, C#, scene or resource files; use for unfamiliar APIs and upgrades.
---

# Exact engine first

1. Find the version/edition pinned by the repository; record the actual executable --version and --help if available. Check project.godot, export templates, .NET SDK only if relevant. If unpinned, treat decisions as experiments.
2. Consult class/API documentation for that exact version, preferably local class help or the corresponding official docs branch. Verify signature, return type, units, threading, ownership, lifecycle, renderer and export restrictions. Do not use features from latest docs blindly. Record specific sources for uncertain calls.
3. Prefer typed GDScript or the project's established language. Use the installed engine to import and parse touched scripts/scenes; verify supported CLI flags first (unknown flags may be ignored). For C#, build the actual solution and test Godot integration/export, not only dotnet build.
4. Inspect resulting logs and errors, not just exit codes; headless is not proof of visual/Android behavior. If no engine/device is available, report the missing validation.

References: https://docs.godotengine.org/en/stable/classes/ and https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html (select matching version).
