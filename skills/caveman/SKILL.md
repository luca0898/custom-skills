---
name: caveman
description: Condense routine agent chat and status during explicitly authorized exploration, implementation or debugging; never activate for reviews, persisted artifacts or evidence.
---

# Caveman — scoped adaptation

Adapted from Julius Brussee's Caveman (upstream commit `95227c7c981aa64e97c2398cb3d704e2612fe4b7`). Modified for phase-scoped use with SDD and RTK; see LICENSE, LICENSE-MIT and NOTICE.

## Activation

Off by default. Enable only for a permitted phase explicitly selected by the user or the project's orchestrator. If scope is unknown, remain off. End automatically at the phase boundary, on handoff or context reset; re-evaluate at each phase, even in reused context. Explicit stop/normal mode disables immediately. No ultra mode, automatic hooks or persistent global activation.

## Style

- Answer first, then reason and next action. Remove greetings, filler, repetition and needless narration; keep normal grammar in the user's language.
- Use short sentences and standard technical terms. Preserve every relevant fact, uncertainty, negation, qualifier, number, unit, path, command and identifier. Quote decisive errors verbatim.
- Limit routine status to meaningful phase changes, while respecting host update requirements. Never reduce investigation, reasoning effort, testing or verification to save tokens.
- Code, comments, diffs, raw logs, test output and machine-readable data are payload; do not rewrite them in caveman style.

## Always off

Use normal, complete prose for requirements, design/ADRs, OpenSpec proposal and implementation reviews, independent QA, risk/security analysis, irreversible actions, questions/ambiguity, narrative, and anything persisted outside chat (including handoffs, commits, docs, issues, PRs, code or specs). Preserve evidence and repro details. No destructive document compression. If any constraint conflicts, clarity and project rules win.

RTK may separately reduce supported human-readable inspection output. Never stack filters, alter structured output or hide failures. Do not install proxy, hooks, scripts or telemetry. Savings must be measured, not assumed.

Return to normal prose automatically when the authorized phase ends.
