# Contributing

## Sources of truth

`REQUIREMENTS.md`, `DESIGN.md`, and `TASKS.md` are authoritative for product intent, architecture, and implementation status. If implementation needs a material change to scope, behavior, architecture, data boundaries, controls, dependencies, or release gates, stop and return to the affected SDD approval gate.

Normative structured behavior will live in `contracts/`. Templates and examples must identify the contract version they demonstrate. Generated reports are projections and never override their authoritative inputs.

## Canonical workflow

1. Run `./scripts/dev help` to discover supported repository commands.
2. Execute only a dependency-ready task from `TASKS.md`.
3. Keep the change inside that task's ownership boundary.
4. Run the task-specific checks and the available repository-wide checks.
5. Report changed files, commands, results, requirement IDs, and residual risk.
6. The integration owner reviews evidence and is the only actor that updates task status.

## Change boundaries

- Preserve unrelated user and contributor changes.
- Do not edit `REQUIREMENTS.md`, `DESIGN.md`, or task scope to make an implementation pass.
- Treat package manifests, lockfiles, root configuration, schemas, generated artifacts, and central command routing as shared integration surfaces.
- Serialize changes to shared surfaces or submit them to the integration owner.
- Do not add organization-specific identities, approval authority, risk policy, retention, residency, or regulatory claims to the reference core.
- Never store secrets, prohibited sensitive data, or private reasoning in source, fixtures, logs, reports, prompts, or evidence.
- Required checks fail closed. A missing tool or unavailable required integration is a blocker, not a pass.

## Generated output

Reproducible reports belong under `.sdd/reports/` and are ignored by default. Future generated source must be clearly labeled with its generator and must not be edited by hand. Evidence manifests, approvals, and event records are authoritative records and must not be treated as disposable generated output.

## Verification evidence

Evidence should be concise and reproducible: name the command, result, and important artifact paths. Do not paste oversized logs or sensitive values. A task is complete only after its acceptance criteria and verification evidence are reviewed by the integration owner.
