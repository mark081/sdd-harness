# Agent Instructions

These instructions apply to the entire repository.

## Before editing

- Read `REQUIREMENTS.md`, `DESIGN.md`, and the assigned leaf task in `TASKS.md`.
- Inspect the current worktree and preserve unrelated changes.
- Confirm all task dependencies are complete.
- Follow the ownership and verification clauses in the assigned task.

## While editing

- Implement only the assigned task; do not start downstream work.
- Do not edit `TASKS.md`. Task status is owned by the root integration owner.
- Do not make unresolved product, legal, privacy, security, compliance, safety, accessibility, retention, residency, or approval-policy decisions.
- Keep normative contracts in `contracts/`, templates in `templates/`, implementation in `src/`, tests in `tests/`, and generated reports in `.sdd/reports/`.
- Avoid organization-specific defaults in the reference core.
- Do not expose secrets, sensitive content, or private chain-of-thought.

## Handoff

Return a summary, changed files, exact commands and results, covered requirement IDs, and residual risks. Passing narrow checks does not replace integration verification.
