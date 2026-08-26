# Implementation Plan: Organization-wide SDD Harness

> Status: Approved  
> Approved at: 2026-08-26

## Overview

This plan implements the approved requirements and design as a repository-native SDD framework with a portable `sddh` CLI, versioned contracts, deterministic validators, lifecycle and approval controls, traceability, dependency-safe execution, evidence, profiles, adapters, documentation, and pilot-readiness gates.

The plan deliberately separates organization-neutral core implementation from organization-owned governance decisions. V1 may provide example profiles, but it shall not encode invented approval authority, risk classifications, retention rules, or regulatory policy.

## Execution Contract

- `TASKS.md` is the sole authoritative task-status record. The root/integration owner updates checkbox state after accepting evidence; leaf executors shall not independently mark tasks complete.
- A task may start only when every task in its `depends_on` list is complete and every applicable governance gate is approved.
- Each leaf task is intended for one focused agent or human turn. If its scope expands materially, split it before implementation.
- Executors shall remain within the stated change scope, preserve unrelated work, and report changed files, commands run, test results, and unresolved risks.
- Completion requires the task's acceptance criteria and verification evidence. A claim of completion without evidence is rejected unless an active authorized exception covers the exact obligation.
- Tasks in the same dependency wave may run concurrently only when their declared ownership does not overlap. Shared contracts and integration files belong to the named integration owner.
- Any material change to approved requirements or design stops affected execution, returns the artifact to draft, and requires renewed approvals in order.
- Human governance checkpoints cannot be self-approved by an implementation agent. The recorded decision must identify the approving principal only when a stable identity is supplied.
- Required validations and adapters fail closed. Optional publication failures remain visible and do not rewrite core status.
- Never store secrets, prohibited sensitive data, or private chain-of-thought in artifacts, logs, evidence, or reports. Store structured rationale and references instead.
- Each completed task shall leave reproducible evidence in the repository, CI, or an approved evidence reference. Final integration shall produce a traceability and release-readiness report.

## Tasks

- [x] 1.1. Establish project layout and contributor guardrails
  - Create the implementation package, test, fixture, documentation, example, and `.sdd` contract directories; add contributor instructions defining authoritative files, generated outputs, formatting, and safe change boundaries.
  - Ownership: repository structure and root configuration; integration owner for subsequent shared-file changes.
  - Acceptance: a clean checkout exposes a documented project layout and one canonical developer entrypoint without requiring network access for core validation.
  - Verification: inspect the tree; run the documented bootstrap/help command in a clean environment.
  - Completion evidence: `./scripts/dev help`; `./scripts/dev doctor`; `git diff --check`; project guidance in `README.md`, `CONTRIBUTING.md`, and `AGENTS.md`; scoped directories documented by their local `README.md` files.
  - Depends on: none.
  - _Requirements: REQ-LIF-002, REQ-VAL-004, REQ-VAL-005_

- [ ] 1.2. Select and pin the reference implementation toolchain
  - Record the implementation language/runtime decision, supported versions, dependency policy, packaging method, lint/test commands, and replacement boundary promised by the stable CLI/file contracts.
  - Ownership: build and packaging configuration only; coordinate root configuration with task 1.1 integration owner.
  - Acceptance: the decision is documented with alternatives and requirement links; runtime and dependencies are reproducibly pinned.
  - Verification: install/build from the pinned configuration and run a minimal command.
  - Depends on: 1.1.
  - _Requirements: REQ-TRC-003, REQ-PRF-003, REQ-AUD-003_

- [ ] 1.3. Define the v1 contract registry and compatibility policy
  - Implement versioned schemas and vocabularies for manifests, artifacts, requirements, profiles, events, evidence, exceptions, diagnostics, and adapter declarations; document compatible and breaking changes.
  - Ownership: contract/schema directory; this task owns schema integration through wave 2.
  - Acceptance: every normative structured model in the design has a schema version; incompatible versions produce a defined disposition; no organization-specific policy is embedded.
  - Verification: validate positive and negative schema fixtures and compatibility matrices.
  - Depends on: 1.2.
  - _Requirements: REQ-SPEC-001, REQ-SPEC-002, REQ-PRF-003, REQ-PRF-004, REQ-AUD-001, REQ-AUD-003_

- [ ] 1.4. Create normative templates and representative fixtures
  - Create version-matched templates for requirements, design, tasks, change manifests, profiles, evidence, events, and exceptions plus minimal/complete/invalid fixtures.
  - Ownership: templates and test fixtures; schema changes remain owned by task 1.3 integration owner.
  - Acceptance: templates capture required scope, uncertainty, governance, provenance, and traceability fields and remain readable as plain text.
  - Verification: validate all positive fixtures and prove each invalid fixture fails its intended rule.
  - Depends on: 1.3.
  - _Requirements: REQ-SPEC-002, REQ-SPEC-003, REQ-VAL-004, REQ-VAL-005, REQ-AUD-001_

- [ ] 1.5. Implement canonical artifact parsing and digest calculation
  - Parse Markdown headings, YAML front matter, normative requirement fields, references, and fenced JSON; implement contract-versioned normalization and content digests that exclude mutable approval projections.
  - Ownership: parser and canonicalization modules.
  - Acceptance: ambiguous or duplicate normative fields are rejected; identical logical input produces stable cross-platform digests; prose is not heuristically promoted to normative state.
  - Verification: parser unit tests, golden digest vectors, Unicode/newline/property tests, malformed-input tests.
  - Depends on: 1.3, 1.4.
  - _Requirements: REQ-LIF-002, REQ-SPEC-001, REQ-VAL-001, REQ-VAL-005, REQ-AUD-001_

- [ ] 1.6. Implement structured diagnostics and safe reporting primitives
  - Implement stable rule IDs, severity, artifact/location, remediation, deterministic ordering, JSON output, human output, exit codes, and configured redaction.
  - Ownership: diagnostic and base reporter modules.
  - Acceptance: diagnostics are actionable and deterministic and never echo configured detected values.
  - Verification: golden-output, ordering, location, exit-code, and synthetic-secret redaction tests.
  - Depends on: 1.3.
  - _Requirements: REQ-VAL-003, REQ-GOV-003, REQ-GOV-004, REQ-GOV-006_

- [ ] 2.1. Implement the validation engine and rule-pack host
  - Execute syntax, schema, semantic, lifecycle, cross-artifact, profile, sensitive-content, and adapter rules in deterministic phases with offline core operation.
  - Ownership: validation engine and rule registration; individual rule packs may be added later through its interfaces.
  - Acceptance: identical inputs and versions yield identical diagnostics and status; validator failures never degrade to success.
  - Verification: phase-order tests, fault-injection tests, repeated-run determinism tests, and clean offline execution.
  - Depends on: 1.5, 1.6.
  - _Requirements: REQ-VAL-001, REQ-VAL-002, REQ-VAL-003, REQ-PRF-003_

- [ ] 2.2. Implement requirements artifact validation rules
  - Validate front matter, required sections, stable unique IDs, EARS statement shape, priority, verification, acceptance, decisions, questions, glossary, assumptions, and governance-sensitive unknowns.
  - Ownership: requirements rule pack only.
  - Acceptance: the approved requirements contract passes and targeted invalid fixtures fail with exact diagnostics.
  - Verification: fixture matrix covering missing fields, duplicates, ambiguous uncertainty, and malformed EARS entries.
  - Depends on: 2.1.
  - _Requirements: REQ-SPEC-001, REQ-SPEC-002, REQ-SPEC-003_

- [ ] 2.3. Implement design artifact validation rules
  - Validate required architecture/design sections, must-have coverage references, correctness-property structure, requirement citations, error handling, and testing strategy.
  - Ownership: design rule pack only.
  - Acceptance: missing must-have design coverage and unquantified/unlinked correctness properties fail validation.
  - Verification: positive design fixture and negative coverage/property fixtures.
  - Depends on: 2.1.
  - _Requirements: REQ-TRC-001, REQ-TRC-002, REQ-TRC-003_

- [ ] 2.4. Implement task-plan and dependency-graph validation rules
  - Validate bounded leaf task fields, requirement links, evidence/verification, dependencies, unique nodes, acyclicity, sequential waves, and exclusive ownership conflicts.
  - Ownership: task-plan and graph rule packs plus graph algorithm.
  - Acceptance: cycles, missing nodes, invalid waves, unsafe conflicts, orphan tasks, and incomplete leaf tasks fail validation.
  - Verification: graph property tests and positive/negative plan fixtures.
  - Depends on: 2.1.
  - _Requirements: REQ-EXE-001, REQ-EXE-002_

- [ ] 2.5. Implement CLI foundation, configuration loading, and atomic mutation support
  - Add stable command routing, help, config discovery, JSON mode, `--no-network`, atomic file writes, locks or optimistic state checks, and correlation IDs.
  - Ownership: CLI shell and configuration I/O; feature commands register through this interface.
  - Acceptance: commands have documented exit codes; failed validation or stale state leaves authoritative files unchanged.
  - Verification: CLI contract tests, interrupted-write tests, concurrent-version tests, and offline-mode tests.
  - Depends on: 1.2, 1.6, 2.1.
  - _Requirements: REQ-VAL-001, REQ-VAL-003, REQ-VAL-005, REQ-EXE-003_

- [ ] 3.1. Implement lifecycle state machine and change-impact invalidation
  - Implement ordered stages, transition preconditions, artifact states, current/stale derivation, conservative material-change classification, and downstream invalidation chains.
  - Ownership: lifecycle domain module.
  - Acceptance: illegal transitions and stale prerequisites are denied; uncertain impact is material until governed disposition.
  - Verification: generated transition-sequence tests and mutation fixtures for every material-change class.
  - Depends on: 1.5, 2.1.
  - _Requirements: REQ-LIF-001, REQ-LIF-003, REQ-LIF-004_

- [ ] 3.2. Implement append-only event ledger and approval binding
  - Implement sequenced digest-linked events, artifact-bound approvals, invalidations, safe projection of status into artifacts, and reconciliation between projections and ledger state.
  - Ownership: event ledger and approval domain modules.
  - Acceptance: approval is valid only for the exact canonical digest and authority reference; tampering or projection disagreement fails closed.
  - Verification: approval freshness, ledger-chain tamper, replay, atomic append, and reconciliation tests.
  - Depends on: 1.5, 2.5, 3.1.
  - _Requirements: REQ-LIF-003, REQ-LIF-004, REQ-GOV-005, REQ-AUD-001_

- [ ] 3.3. Implement profile inheritance and governed exceptions
  - Resolve core, organization, repository, and change profiles; enforce non-weakening inheritance; validate exception scope, authority, compensating controls, status, and expiration.
  - Ownership: profile and exception modules.
  - Acceptance: child profiles can tighten controls; weakening requires an exact active exception; expired/incomplete exceptions fail gates.
  - Verification: generated inheritance trees, override matrices, expiration/time-bound tests, and malformed exception fixtures.
  - Depends on: 1.3, 2.1, 2.5.
  - _Requirements: REQ-PRF-001, REQ-PRF-002, REQ-PRF-004_

- [ ] 3.4. Implement principal, capability, and policy-decision interfaces
  - Implement common human/system principal models, scoped capabilities, least-authority checks, policy results, obligations, and safe denial recording without embedding an organization identity provider.
  - Ownership: authorization domain and policy interface.
  - Acceptance: equivalent humans and agents receive equivalent decisions; read, write, approve, execute, and release can be independently scoped.
  - Verification: authorization matrix, cross-scope denial, confused-deputy, unknown-principal, and human/agent parity tests.
  - Depends on: 1.3, 3.3.
  - _Requirements: REQ-EXE-005, REQ-GOV-002, REQ-GOV-005_

- [ ] 3.5. Implement lifecycle CLI commands
  - Add `init`, `status`, `advance`, `validate`, `approve`, `invalidate`, and `exception` using the lifecycle, validation, profile, authorization, and ledger services.
  - Ownership: lifecycle CLI command modules; shared CLI shell stays owned by task 2.5 integration interface.
  - Acceptance: the requirements→design→tasks path enforces distinct approvals and leaves no mutation after a denied command.
  - Verification: end-to-end command scenarios including stale approvals, unauthorized actions, and exception expiry.
  - Depends on: 2.2, 2.3, 2.4, 3.2, 3.3, 3.4.
  - _Requirements: REQ-LIF-001, REQ-LIF-003, REQ-LIF-004, REQ-VAL-004_

- [ ] 3.6. Define standard, lightweight, and emergency reference profiles
  - Create organization-neutral reference profiles showing invariant controls, configurable placeholders, reduced low-risk ceremony, and time-bounded emergency deferrals.
  - Ownership: reference profile examples only; no organization policy claims.
  - Acceptance: lightweight and emergency paths preserve scope, acceptance, provenance, authority, evidence, secret protection, expiration, and follow-up obligations.
  - Verification: profile conformance scenarios and inspection confirming all organization-specific values remain explicit placeholders.
  - Depends on: 3.3, 3.4.
  - _Requirements: REQ-LIF-005, REQ-LIF-006, REQ-PRF-001, REQ-GOV-001_

- [ ] 4.1. Implement traceability graph and coverage reports
  - Build typed nodes and edges across requirements, design, correctness properties, tasks, evidence, decisions, exceptions, and release dispositions; report coverage and stale/dangling links.
  - Ownership: traceability engine and coverage reporter.
  - Acceptance: every must-have requirement has a deterministic stage-specific disposition; orphan implementation work and stale evidence are visible.
  - Verification: graph property tests and full/partial/stale coverage fixtures with Markdown and JSON golden reports.
  - Depends on: 2.2, 2.3, 2.4, 3.1.
  - _Requirements: REQ-TRC-001, REQ-TRC-002, REQ-TRC-003_

- [ ] 4.2. Implement execution-wave computation and authoritative task coordination
  - Compute dependency-safe waves; implement task claims and completion proposals with optimistic state versions and central status ownership.
  - Ownership: execution coordinator and `waves`/`claim` state interfaces.
  - Acceptance: dependent or conflicting tasks cannot run in the same wave; competing claims and contradictory completion state are detected.
  - Verification: generated DAG tests, ownership-conflict fixtures, and concurrent claim/version tests.
  - Depends on: 2.4, 2.5, 3.2.
  - _Requirements: REQ-EXE-002, REQ-EXE-003_

- [ ] 4.3. Implement evidence manifests and integrity verification
  - Add immutable evidence metadata, local/external reference types, subject revision and trace links, digest verification, result handling, and safe payload boundaries.
  - Ownership: evidence domain, manifest, and local evidence adapter.
  - Acceptance: reviewers can resolve producer, time, subject, requirement/task links, result, location, and integrity; payloads need not be copied into the repository.
  - Verification: local digest tests, stale-subject tests, tamper tests, external-reference fixtures, and data-minimization inspection.
  - Depends on: 1.3, 1.6, 3.2, 4.1.
  - _Requirements: REQ-GOV-003, REQ-AUD-002_

- [ ] 4.4. Enforce evidence-backed task completion
  - Connect task completion to active-profile evidence obligations, subject revision, integrity, passing disposition, and exact authorized exceptions.
  - Ownership: completion workflow integration between coordinator and evidence engine.
  - Acceptance: completion without valid required evidence or exact exception is rejected; successful completion appends one authoritative event.
  - Verification: positive completion, missing/stale/failed/tampered evidence, expired exception, and concurrent completion tests.
  - Depends on: 3.3, 4.2, 4.3.
  - _Requirements: REQ-EXE-004, REQ-PRF-002, REQ-AUD-002_

- [ ] 4.5. Implement governance triggers and release-readiness evaluation
  - Resolve configured classification triggers to reviewers, validations, evidence, exceptions, and release gates; compute one structured release disposition.
  - Ownership: release evaluator and governance rule integration.
  - Acceptance: missing, expired, unavailable, or indeterminate required controls cannot produce a pass; no governance taxonomy is fabricated.
  - Verification: trigger-matrix fixtures, fail-closed fault injection, exception coverage tests, and release-report golden tests.
  - Depends on: 3.3, 3.4, 3.5, 4.1, 4.4.
  - _Requirements: REQ-GOV-001, REQ-GOV-002, REQ-PRF-002, REQ-PRF-004_

- [ ] 4.6. Complete execution and evidence CLI commands
  - Add `trace`, `waves`, `claim`, `complete`, `evidence add|verify|list`, and `release-check` commands with stable human/JSON results.
  - Ownership: execution/evidence CLI modules; task 2.5 owns final CLI registration conflict resolution.
  - Acceptance: a non-interactive executor can perform the approved workflow using explicit inputs and receive actionable status at each boundary.
  - Verification: CLI end-to-end tests for standard, failed, stale, unauthorized, and offline scenarios.
  - Depends on: 3.5, 4.1, 4.2, 4.3, 4.4, 4.5.
  - _Requirements: REQ-EXE-001, REQ-EXE-003, REQ-EXE-004, REQ-VAL-003_

- [ ] 5.1. Implement adapter SDK and isolated adapter host
  - Define identity, policy, evidence, work-item, CI, and telemetry interfaces with capability manifests, permissions, network declaration, compatibility ranges, timeouts, and required/optional failure semantics.
  - Ownership: adapter contracts, SDK, and host; external adapter implementations remain separate packages.
  - Acceptance: an incompatible or over-privileged adapter is rejected; required failure closes the gate while optional publication failure is visible.
  - Verification: reference fake adapters, contract tests, timeout/fault tests, compatibility tests, and permission inspection.
  - Depends on: 1.3, 2.1, 3.4, 4.3.
  - _Requirements: REQ-PRF-003, REQ-GOV-002, REQ-AUD-003_

- [ ] 5.2. Implement CI-neutral integration and one local reference pipeline
  - Provide documented CI commands, stable exit behavior, machine-readable artifacts, and a repository-local reference workflow that runs core validators and release checks.
  - Ownership: CI integration examples and packaging; do not select an organization vendor before gate 6.2.
  - Acceptance: required failures block the reference pipeline and publish actionable results; local and CI core outputs agree.
  - Verification: run the reference pipeline fixtures for passing, failing, stale, and offline cases.
  - Depends on: 4.6, 5.1.
  - _Requirements: REQ-VAL-002, REQ-VAL-003, REQ-VAL-005_

- [ ] 5.3. Implement secret/content scanning integration points
  - Add configured local scanning rules, safe detector interfaces, pre-publication/pre-execution enforcement hooks, redacted findings, and remediation guidance.
  - Ownership: sensitive-content rule pack and scanner adapter boundary.
  - Acceptance: synthetic secrets across artifacts, config, evidence, logs, and adapter data are blocked according to profile and never echoed.
  - Verification: synthetic corpus, encoding variants, false-positive allowlist/exception tests, and captured-output inspection.
  - Depends on: 1.6, 2.1, 3.3, 5.1.
  - _Requirements: REQ-GOV-003, REQ-GOV-004_

- [ ] 5.4. Implement privacy-preserving adoption telemetry interface
  - Define aggregate metric events for adoption, validation, gate time, exceptions, and outcomes with opt-in configuration and no specification content by default.
  - Ownership: telemetry event contracts and no-op/local reference adapter.
  - Acceptance: collection boundaries and metric definitions are documented; disabled mode emits nothing; payload schemas reject content fields.
  - Verification: disabled-mode tests, schema tests, captured-payload inspection, and data-minimization review.
  - Depends on: 1.3, 5.1.
  - _Requirements: REQ-AUD-004, REQ-GOV-003_

- [ ] 5.5. Implement migration and framework release tooling
  - Add version reporting, compatibility checks, dry-run migrations, backups/rollback guidance, release manifest generation, and contract/template/profile migration fixtures.
  - Ownership: release and migration modules plus release packaging.
  - Acceptance: compatible upgrades preserve meaning; breaking upgrades require an explicit migration and never overwrite without recoverable preparation.
  - Verification: upgrade/downgrade fixtures, dry-run golden output, rollback rehearsal, and package provenance inspection.
  - Depends on: 1.2, 1.3, 2.5, 5.1.
  - _Requirements: REQ-AUD-003, REQ-PRF-003_

- [ ] 5.6. Produce operator, contributor, reviewer, and adopter documentation
  - Document lifecycle, roles, commands, artifact authoring, profiles, exceptions, adapters, evidence, troubleshooting, migrations, governance boundaries, and concise quick starts.
  - Ownership: documentation and examples; code examples must use tested fixtures.
  - Acceptance: documentation makes assumptions and unresolved organization policy explicit and provides role-specific paths without requiring maintainer intervention.
  - Verification: link/code-example checks, documentation lint, and scenario walkthroughs by pilot-role proxies.
  - Depends on: 3.6, 4.6, 5.1, 5.2, 5.3, 5.5.
  - _Requirements: REQ-VAL-004, REQ-LIF-005, REQ-LIF-006, REQ-GOV-006_

- [ ] 6.1. Integrate the v1 reference harness and run full-system verification
  - Resolve shared-file changes under the root integration owner; assemble package, contracts, profiles, commands, reports, fixtures, and docs; run the complete test and release-check matrix.
  - Ownership: root integration owner; no parallel edits to shared configuration during this task.
  - Acceptance: standard, lightweight, and emergency examples complete their intended flows; all must-have requirements have design, task, and verification coverage; no known required check is bypassed.
  - Verification: clean install, unit/property/integration/security/smoke suites, offline parity, coverage report, and release-readiness report.
  - Depends on: 5.2, 5.3, 5.4, 5.5, 5.6.
  - _Requirements: REQ-LIF-001, REQ-TRC-001, REQ-EXE-005, REQ-VAL-001, REQ-GOV-001, REQ-AUD-002_

- [ ] 6.2. Governance checkpoint: approve ownership, pilot scope, policies, and initial integrations
  - Obtain and record accountable human decisions for harness ownership, contract-change authority, pilot teams/change types, risk taxonomy, governance triggers, initial tool adapters, system-of-record boundary, approval/separation-of-duty rules, retention, residency, support, and exception authority.
  - Ownership: organization sponsor and named governance/platform owners; implementation agents may prepare evidence but may not approve.
  - Acceptance: every DQ-001 through DQ-006 has an approved disposition or an explicitly blocking status; no placeholder is silently converted into policy.
  - Verification: inspect decision records for principal, authority, date, scope, rationale summary, affected requirements, and artifact/profile revisions.
  - Depends on: 6.1.
  - _Requirements: REQ-SPEC-003, REQ-PRF-001, REQ-PRF-004, REQ-GOV-001, REQ-GOV-005, REQ-AUD-001_

- [ ] 6.3. Configure the governed pilot package
  - Instantiate approved organization profiles and selected adapters, map roles and gates, establish evidence/retention references, define success baselines/targets, and prepare rollback/support procedures for the named pilot only.
  - Ownership: integration owner with governance and platform reviewers; organization configuration remains separate from core defaults.
  - Acceptance: pilot configuration validates, contains no unresolved blocking placeholder, and grants only approved scoped authority.
  - Verification: configuration validation, authorization/trigger matrix tests, adapter connectivity tests, data-flow review, and rollback tabletop.
  - Depends on: 6.2.
  - _Requirements: REQ-PRF-001, REQ-PRF-004, REQ-GOV-001, REQ-GOV-002, REQ-AUD-004_

- [ ] 6.4. Run pilot acceptance and collect governed outcomes
  - Execute representative low-risk and higher-control changes with human and agent contributors; collect approved aggregate adoption, quality, gate-time, exception, usability, and outcome evidence.
  - Ownership: pilot program owner and participating teams; root integration owner triages harness defects.
  - Acceptance: each pilot change reaches an explicit disposition; defects and policy gaps are separated from user-training issues; sensitive content is excluded from telemetry.
  - Verification: pilot traceability/release reports, survey/usability results, incident/exception review, and metric-quality audit.
  - Depends on: 6.3.
  - _Requirements: REQ-VAL-004, REQ-AUD-004, REQ-EXE-005, REQ-GOV-003_

- [ ] 6.5. Governance checkpoint: organization-wide release decision
  - Review pilot evidence, threat model, governance dispositions, accessibility findings, migration/rollback readiness, support ownership, unresolved risks, and compatibility guarantees; approve, conditionally approve, or reject organization-wide release.
  - Ownership: authorized organization sponsor and required governance reviewers; implementation agents cannot self-approve.
  - Acceptance: the decision is bound to exact framework and profile revisions and records conditions, exceptions, owners, dates, and follow-ups.
  - Verification: final release-check report, complete must-have traceability, current exceptions, approval authority validation, and signed/verified release manifest where configured.
  - Depends on: 6.4.
  - _Requirements: REQ-GOV-005, REQ-AUD-001, REQ-AUD-002, REQ-AUD-003_

## Notes

- All tasks are required for the organization-wide v1 outcome. A profile-specific adapter not selected at governance checkpoint 6.2 is outside v1 rather than an incomplete optional task.
- A checkbox means accepted completion, not merely code written. The root integration owner records status only after reviewing the stated verification evidence.
- Governance checkpoints 6.2 and 6.5 require accountable human approval. Task 6.3 may proceed only for the explicitly approved pilot scope.
- Generated reports may be reproduced or discarded; authoritative artifacts, event/evidence manifests, approvals, and organization configuration must follow the approved retention policy.
- If implementation discovers a material requirements or design change, stop affected tasks and return to the appropriate SDD approval gate.
- Tasks in a wave are dependency-independent, but file-ownership notes remain binding. Where a shared file must change, submit the change to the named integration owner rather than editing concurrently.

## Task Dependency Graph

```json
{
  "schema_version": "1.0",
  "integration_owner": "root",
  "waves": [
    {
      "id": 0,
      "tasks": ["1.1"]
    },
    {
      "id": 1,
      "tasks": ["1.2"]
    },
    {
      "id": 2,
      "tasks": ["1.3"]
    },
    {
      "id": 3,
      "tasks": ["1.4", "1.6"]
    },
    {
      "id": 4,
      "tasks": ["1.5"]
    },
    {
      "id": 5,
      "tasks": ["2.1"]
    },
    {
      "id": 6,
      "tasks": ["2.2", "2.3", "2.4", "2.5"]
    },
    {
      "id": 7,
      "tasks": ["3.1"]
    },
    {
      "id": 8,
      "tasks": ["3.2", "3.3", "4.1"]
    },
    {
      "id": 9,
      "tasks": ["3.4", "4.2", "4.3"]
    },
    {
      "id": 10,
      "tasks": ["3.5", "3.6", "4.4", "5.1"]
    },
    {
      "id": 11,
      "tasks": ["4.5", "5.3", "5.4", "5.5"]
    },
    {
      "id": 12,
      "tasks": ["4.6"]
    },
    {
      "id": 13,
      "tasks": ["5.2"]
    },
    {
      "id": 14,
      "tasks": ["5.6"]
    },
    {
      "id": 15,
      "tasks": ["6.1"]
    },
    {
      "id": 16,
      "tasks": ["6.2"]
    },
    {
      "id": 17,
      "tasks": ["6.3"]
    },
    {
      "id": 18,
      "tasks": ["6.4"]
    },
    {
      "id": 19,
      "tasks": ["6.5"]
    }
  ]
}
```
