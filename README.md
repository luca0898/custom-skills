# Custom Skills

Reusable, version-controlled agent skills for software engineering and
Spec-Driven Development (SDD). Keep shared workflows in one repository and
reuse them across projects without duplicating instructions.

## Available skills

| Skill | Purpose |
| --- | --- |
| [caveman](skills/caveman/SKILL.md) | Optional phase-scoped concise agent chat; off during reviews, persisted artifacts, QA and ambiguity. Complements RTK without filtering evidence. |
| [openspec-review](skills/openspec-review/SKILL.md) | Read-only review of OpenSpec proposals before implementation, including structural validation, requirements, design, task coverage and a readiness verdict. |
| [openspec-implementation-review](skills/openspec-implementation-review/SKILL.md) | Read-only review of an implemented OpenSpec change against its requirements, tasks, tests and evidence; use before archive or merge. |
| [agent-context-handoff](skills/agent-context-handoff/SKILL.md) | Create or resume a compact evidence-based developer handoff between agent sessions; use after implementation, context reset or before resuming a dependent task. |
| [godot-api-validation](skills/godot-api-validation/SKILL.md) | Verify Godot 4 APIs, renderer and platform availability before changing GDScript, C#, scene or resource files; use for unfamiliar APIs and upgrades. |
| [godot-architecture](skills/godot-architecture/SKILL.md) | Design or review modular Godot 4 game architecture, node composition, typed scripts, scene ownership, resource lifetimes and state boundaries. |
| [godot-testing](skills/godot-testing/SKILL.md) | Build and validate deterministic Godot 4 unit, integration, scene and headless tests; use before declaring a gameplay or engine change complete. |
| [godot-debugging](skills/godot-debugging/SKILL.md) | Investigate Godot runtime, script, scene, import, physics or build failures using reproduction, logs and regression tests. |
| [godot-scene-validation](skills/godot-scene-validation/SKILL.md) | Inspect or edit Godot 4 scenes and resources safely, including node ownership, references, imported assets and editor/runtime verification. |
| [godot-mobile-optimization](skills/godot-mobile-optimization/SKILL.md) | Review Godot 4 mobile rendering, CPU physics and memory budgets or optimize bottlenecks; use with measured Android target workloads. |
| [android-performance-profiling](skills/android-performance-profiling/SKILL.md) | Collect and interpret Android game performance, frame pacing, memory, thermal and battery evidence using a physical target, ADB and profiling tools. |
| [godot-world-streaming](skills/godot-world-streaming/SKILL.md) | Design or verify bounded Godot 3D world streaming, async loading, sector residency, collision safety and stable mutable state across unload/reload. |
| [game-save-system](skills/game-save-system/SKILL.md) | Design and review offline game persistence, save schemas, checkpoints, idempotent effects and recovery from interrupted or corrupt writes. |
| [godot-gamepad-first](skills/godot-gamepad-first/SKILL.md) | Design and test controller-first Godot 4 input, focus navigation, analog dead zones, device connection changes and pause/resume behavior. |
| [godot-character-vehicle-physics](skills/godot-character-vehicle-physics/SKILL.md) | Implement or review third-person movement, camera collision and vehicle/motorcycle control in a Godot 4 game; focus on stability, feel and verification. |
| [godot-npc-simulation](skills/godot-npc-simulation/SKILL.md) | Design or optimize Godot 4 NPC states, perception, navigation and simulation budgets in games. |
| [blender-game-asset-pipeline](skills/blender-game-asset-pipeline/SKILL.md) | Create or audit optimized original/licensed game-ready Blender and glTF assets, including scale, mesh topology, materials, LOD, collisions and reproducible imports. |
| [game-audio-design](skills/game-audio-design/SKILL.md) | Design and validate game sound effects, spatial audio, voice prioritization, bus mixing and device routing under mobile performance constraints. |
| [game-content-consistency](skills/game-content-consistency/SKILL.md) | Review or design original game missions, narrative progression, world states and player-facing rules against existing design and acceptance criteria. |
| [game-qa-playtest](skills/game-qa-playtest/SKILL.md) | Verify playable game changes with reproducible scenario tests, visual inspection and actual controller or platform behavior; use for independent QA. |
| [game-asset-license-audit](skills/game-asset-license-audit/SKILL.md) | Audit provenance and licenses of game assets, dependencies, fonts, audio, shaders and generated content before integration or distribution. |
| [godot-3d-prop-integration](skills/godot-3d-prop-integration/SKILL.md) | Import or replace Blender/GLB props in Godot 4 while preserving scale, pivots, material ownership, collision openings and existing interactions. Use for authored furniture, fixtures and hero props. |
| [godot-performance-workflows](skills/godot-performance-workflows/SKILL.md) | Diagnose and improve Godot 4 frame hitches, procedural construction, resource loading, navigation and rendering costs with comparable measurements and behavior-preserving checks. Use for measured performance work; do not lower visual settings without user intent or evidence. |

The OpenSpec review and handoff skills are language- and framework-independent; Godot and game-specific workflows are opt-in. See [third-party provenance](THIRD_PARTY.md) for the two MIT imports and the adapted Apache-2.0 Caveman skill.

The review skill is language- and framework-independent. It adapts to the
target project's conventions, whether it is an Android app, .NET API, Java
service or another software project.

## Installation

Requires Git, OpenCode or Codex, and OpenSpec for reviewing OpenSpec changes.

### OpenCode — global installation (Linux/macOS)

Clone once and link the skill into your global skills directory:

```bash
mkdir -p "$HOME/sources/repos"
git clone https://github.com/luca0898/custom-skills.git "$HOME/sources/repos/custom-skills"
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills"
ln -s "$HOME/sources/repos/custom-skills/skills/openspec-review" \
  "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills/openspec-review"
```

If your agent does not discover symlinked skills, copy the skill directory
instead and repeat the copy after updates. Do not overwrite an existing skill
without checking its contents.

### OpenCode — project installation (pinned version)

From the target project's root:

```bash
git submodule add https://github.com/luca0898/custom-skills.git .custom-skills
mkdir -p .opencode/skills
ln -s ../../.custom-skills/skills/openspec-review .opencode/skills/openspec-review
git add .gitmodules .custom-skills .opencode/skills/openspec-review
git commit -m "chore: add shared review skill"
```

Team members cloning the project should use `git clone --recurse-submodules`
or run `git submodule update --init --recursive`. The parent repository pins
the shared skill repository to a specific commit.

### Codex — global installation (Linux/macOS)

After cloning the repository:

```bash
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/sources/repos/custom-skills/skills/openspec-review" \
  "$HOME/.agents/skills/openspec-review"
```

For a project-scoped Codex installation, use `.agents/skills/` at the project
root instead. Restart the agent session if newly installed skills are not
discovered.

## Usage

Open the target project (not this repository). In OpenCode, preferably in a
fresh Plan session, send:

> Load and execute the openspec-review skill for the active OpenSpec change.

To select a particular change:

> Load openspec-review and review add-user-pagination.

In Codex, explicitly invoke the skill using `$openspec-review`.

The skill reads relevant artifacts, runs the available OpenSpec validation,
and reports findings without editing the project or implementing code.
Findings are classified as CRITICAL, MAJOR or MINOR; the final verdict is
APPROVED, APPROVED WITH MINOR FINDINGS or CHANGES REQUIRED. Reports follow
the user's language.

## SDD workflow

```mermaid
flowchart TD
  A[Explore] --> B[Propose]
  B --> C[Review proposal]
  C --> D{Ready?}
  D -- No --> E[Update change]
  E --> C
  D -- Yes --> F[Human approval]
  F --> G[Apply]
  G --> H[Verify implementation]
  H --> I[Archive]
```

The custom review step complements OpenSpec; it is not a replacement for
OpenSpec's own workflows or post-implementation verification.

## Updates

For a global symlink installation:

```bash
git -C "$HOME/sources/repos/custom-skills" pull --ff-only
```

For a submodule installation, explicitly select the desired commit or release
in the submodule, then commit the updated submodule pointer in the project.
Review changes before updating shared instructions.

## Design principles

- Keep each skill focused on one reusable workflow.
- Load instructions and references only when relevant.
- Keep project-specific rules in the target project's AGENTS.md.
- Keep product requirements and changes in the target project's OpenSpec artifacts.
- Prefer evidence-based findings, concise reports and explicit human approval gates.
- Do not include secrets, customer data or proprietary project context in shared skills.

## Contributing

Add each new skill under `skills/<skill-name>/SKILL.md`, with matching
frontmatter name, a clear description, constraints, workflow and output format.
Use optional references or scripts only when necessary. Update the skill catalog
in this README, test the skill in a representative project, and submit changes
via a pull request.

## References

- [OpenCode skills](https://opencode.ai/docs/skills/)
- [Codex skills](https://developers.openai.com/codex/skills/)
- [OpenSpec](https://github.com/Fission-AI/OpenSpec)

This repository contains custom community workflows, not official OpenSpec,
OpenCode or OpenAI extensions.

## Install additional skills

Select only the workflows you need. On Linux/macOS after cloning, symlink individual complete skill folders into the client's skill directory. For a project used by both clients, current OpenCode and Codex discover `.agents/skills/`. Keep the checkout at a reviewed commit and avoid duplicate IDs. For example, from the target project:

```bash
mkdir -p .agents/skills
src="$HOME/sources/repos/custom-skills/skills"
for name in openspec-review openspec-implementation-review agent-context-handoff; do
  test -f "$src/$name/SKILL.md" || exit 1
  test ! -e ".agents/skills/$name" && test ! -L ".agents/skills/$name" || continue
  ln -s "$src/$name" ".agents/skills/$name"
done
```

For a portable team repo, vendor the chosen folders at a recorded commit or use a pinned submodule instead of absolute symlinks. Do not load all skills into every prompt.

## Optional Caveman

Install the complete `skills/caveman/` directory alongside selected skills in `.agents/skills/` (OpenCode and Codex). Explicitly load it for a permitted phase only; it stays off by default and ends at the phase boundary. Keep specifications, code, documentation, independent reviews and evidence in normal prose. No installer or proxy is needed. Compare normal versus Caveman on matched tasks, model/effort, context, RTK configuration and acceptance criteria; record input/output/cached/reasoning tokens when the provider exposes them, duration, retries and pass/fail. Report total savings only after measuring end-to-end and checking equivalent quality.
