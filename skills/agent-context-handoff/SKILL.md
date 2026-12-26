---
name: agent-context-handoff
description: Create or resume a compact evidence-based developer handoff between agent sessions; use after implementation, context reset or before resuming a dependent task.
---

# Preserve facts, not conversation history

- Record task/change ID, repository branch and commit, dirty paths, relevant files/interfaces, verified decisions with ADR/spec links, commands and exit codes, evidence locations, risks, open issues and next action. Mark data as measured, reported or not tested.
- Use project-specific handoff location/format; otherwise output a concise note of about 300 words. Never include full logs, secrets, private deliberation or unrelated history.
- On resume, reconcile HEAD, status and dependency evidence. Read the current change and directly affected contracts, then only changed sections. Reject stale notes on conflicts; inspect live source instead of rewriting existing code.
- Reuse context only for a contiguous, compatible task with valid evidence and intact invariants. Open a new session for independent review, new domain, unreconciled branch or lost context. Keep implementation intact across resets.
- Use precise Git queries and raw validation outputs. Compress inspection only when safe; do not claim token savings without measurement.

Return factual status, blockers and next action.
