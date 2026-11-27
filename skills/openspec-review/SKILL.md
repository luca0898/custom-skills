---
name: openspec-review
description: >
  Perform a read-only technical review of an OpenSpec change before implementation.
  Validate requirements, acceptance scenarios, technical design, task coverage,
  feasibility, and consistency. Use after proposing or updating a change and
  before applying it.
---

# OpenSpec Proposal Review

## Objective

Determine whether an OpenSpec change is sufficiently complete, consistent,
and technically feasible to proceed with implementation.

## Constraints

- Do not implement application code or modify project files.
- Do not introduce new requirements or invent findings.
- Do not approve a change with unresolved blockers.
- Respond in the user's language.

## Workflow

### 1. Identify the change

- Use the change explicitly requested by the user.
- Otherwise, identify the active change using `openspec list` or the project structure.
- If multiple active changes exist, ask the user which to review.
- If none exists, report the blocker and stop.

### 2. Load relevant context

Read applicable AGENTS.md instructions, OpenSpec project configuration (if present),
the selected change's proposal.md, design.md, tasks.md, all associated change
specifications, and existing specifications affected by the change.

Respect the project's configured OpenSpec schema. Identify missing required
artifacts without assuming that every schema requires the same files.

Inspect source code only when necessary to validate compatibility or technical
feasibility. Do not scan unrelated files or archived changes unless required
to resolve a specific finding.

### 3. Structural validation

Run the read-only validation command:

```sh
openspec validate <change-name> --strict
```

Replace the placeholder with the selected change name. If the installed version
does not support this syntax, inspect CLI help and use the equivalent read-only
validation. Report validation failures or unavailable validations; never claim
that a check passed without evidence.

### 4. Functional review

Evaluate:

- Requirement completeness and clarity.
- Contradictory or ambiguous requirements.
- Missing acceptance scenarios.
- Business rules and edge cases.
- Scope consistency.
- Compatibility with existing behavior.
- Traceability between requirements and tasks.

### 5. Technical review

Adapt the review to the project's actual technology stack. Evaluate:

- Architecture feasibility and separation of responsibilities.
- Performance and resource consumption.
- State management and lifecycle.
- Security and data integrity, when applicable.
- Error handling and resilience.
- Testability.
- Dependency justification.
- Unnecessary complexity and overengineering.

Do not impose architectural patterns without a concrete project requirement.
Distinguish genuinely missing decisions from implementation details that can
safely be deferred.

### 6. Task coverage

Verify that:

- Every requirement has implementation coverage.
- Acceptance scenarios have a verification strategy.
- Tasks are actionable and appropriately scoped.
- Task ordering respects dependencies.
- No task introduces unapproved functionality.
- Relevant testing and validation tasks are included.

### 7. Classify findings

- **CRITICAL:** A contradiction, missing prerequisite, or technical blocker that
  prevents correct implementation.
- **MAJOR:** A significant issue that should be resolved before implementation
  to avoid defects or rework.
- **MINOR:** A non-blocking improvement or clarification.

Every finding must include an ID, severity, file and affected section or
requirement (line numbers when available), description, expected impact, and
suggested correction.

Consolidate duplicate findings. Distinguish confirmed problems from assumptions
and unverified risks. Do not manufacture findings to fill the report.

### 8. Final verdict

Return one of:

- **APPROVED**
- **APPROVED WITH MINOR FINDINGS**
- **CHANGES REQUIRED**

Any unresolved CRITICAL or MAJOR finding, failed required structural validation,
or missing evidence essential to judging readiness results in CHANGES REQUIRED.
Report unavailable nonessential checks explicitly.

Approval means the proposal is ready for implementation review by the user;
it is not permission to start implementing.

## Output format

### Review summary

- Change:
- Structural validation: passed / failed / not run (with reason)
- Verdict:

### Findings

| ID | Severity | Location | Issue and impact | Suggested correction |
|----|----------|----------|------------------|----------------------|

If no issues are identified, say so explicitly.

### Statistics

- Critical:
- Major:
- Minor:

### Conclusion

Provide a concise assessment, recommended next action, and anything that could
not be verified. Do not modify files or start implementation.
