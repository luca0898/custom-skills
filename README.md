# Custom Skills

Reusable, version-controlled agent skills for software engineering and
Spec-Driven Development (SDD). Keep shared workflows in one repository and
reuse them across projects without duplicating instructions.

## Available skills

| Skill | Purpose |
| --- | --- |
| [openspec-review](skills/openspec-review/SKILL.md) | Read-only review of OpenSpec proposals before implementation, including structural validation, requirements, design, task coverage and a readiness verdict. |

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
