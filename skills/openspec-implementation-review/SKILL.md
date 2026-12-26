---
name: openspec-implementation-review
description: Read-only review of an implemented OpenSpec change against its requirements, tasks, tests and evidence; use before archive or merge.
---

# Verify a delivered change

1. Resolve the exact change and base/HEAD; read only its proposal, design, delta specs, tasks, current affected specs, and project rules. Obtain the actual diff, including relevant untracked files. Do not implement fixes.
2. Map each requirement and scenario to the implementation and a reproducible check. Include negative paths, compatibility, lifecycle and rollback as applicable. Check completed tasks against evidence; check scope creep and conflicts. Do not accept a green exit status as proof of behavior.
3. Run the installed OpenSpec validation using its documented flags. Run safe relevant verification commands only if authorized; preserve raw output and exit codes. Never run archive, deploy or destructive operations in review. Distinguish executed, reported, unavailable and failed checks.
4. Review high-risk code paths in detail. Report severity (CRITICAL, MAJOR, MINOR), file/line, requirement, impact, evidence, and a suggested correction. Separate proven defects from hypotheses. Avoid speculative redesign.
5. Verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or CHANGES REQUIRED. Block for critical/major findings, failed required checks or missing essential evidence. Archive is a separate phase; approval is not an instruction to archive or change files.

Return compact requirement coverage, findings, validation evidence, and verdict in the user's language.
