# Design Document: Organization-wide SDD Harness

> Status: Approved  
> Approved at: 2026-08-26

## Overview

The SDD Harness is a repository-native framework that governs a change from intake through release using three authoritative human-readable artifacts, deterministic validation, explicit approvals, machine-checkable traceability, and durable evidence. The reference implementation is a portable command-line tool and contract package that can run locally and in CI. Organization-specific policy, identities, risk classifications, and external tools enter through versioned profiles and adapters rather than changes to the core lifecycle.

The v1 design optimizes for a small trusted core:

- Markdown remains the primary review format.
- YAML front matter and fenced JSON provide deterministic machine-readable fields.
- Git-compatible files are the default system of record for specifications and local evidence manifests.
- Content digests bind approvals and evidence to exact artifact revisions.
- A single CLI, `sddh`, scaffolds, validates, reports, approves, invalidates, plans execution waves, and verifies release readiness.
- External systems are optional adapters; core validation works offline.

This design implements the approved [requirements](./REQUIREMENTS.md) and does not define organization-specific approval authority or policy. Those remain blocking configuration inputs before an organization-wide production rollout.

### Key Design Decisions

| ID | Decision | Rationale and tradeoff | Requirements |
|---|---|---|---|
| DD-001 | Use a repository-local `.sdd/` control directory plus three top-level normative Markdown artifacts per change workspace. | Keeps review and change history near code. A central portal can index repositories later, but is not required for v1. | REQ-LIF-002, REQ-VAL-005, REQ-AUD-001 |
| DD-002 | Implement the core as a deterministic CLI and versioned contract package. | One interface works for people, agents, hooks, and CI. A web UI is deferred. | REQ-VAL-001, REQ-VAL-002, REQ-VAL-004 |
| DD-003 | Separate core lifecycle rules from organization profiles and external adapters. | Prevents policy fabrication and vendor lock-in while allowing governed controls. | REQ-PRF-001, REQ-PRF-003, REQ-PRF-004 |
| DD-004 | Bind approvals to canonical artifact digests and append approval/invalidation records to an event ledger. | Prevents silent reuse after material changes. Git history alone does not express approval authority. | REQ-LIF-003, REQ-LIF-004, REQ-GOV-005 |
| DD-005 | Derive traceability from explicit IDs and links, then emit a computed coverage report. | Keeps artifacts readable and makes orphan detection deterministic. | REQ-TRC-001, REQ-TRC-002 |
| DD-006 | Store task dependencies as a fenced JSON graph in `TASKS.md`. | Supports review and deterministic wave computation without a second task source of truth. | REQ-EXE-001, REQ-EXE-002, REQ-EXE-003 |
| DD-007 | Represent evidence as immutable metadata records pointing to local or external payloads. | Avoids copying sensitive or large data while preserving provenance and integrity. | REQ-GOV-003, REQ-AUD-002 |
| DD-008 | Use one authorization path for human and agent principals. | Capability is determined by role and scope, not actor type. | REQ-EXE-005, REQ-GOV-002 |
| DD-009 | Treat schemas and validators as the normative executable contract; templates are version-matched guidance. | Avoids ambiguous enforcement. Schema migrations are required for breaking contract changes. | REQ-AUD-003, REQ-VAL-003, REQ-SPEC-002, REQ-SPEC-003 |
| DD-010 | Make the local CLI implementation-language choice replaceable behind a stable command and file contract. | Enables early delivery without making an organization-wide language mandate. | REQ-PRF-003, REQ-PRF-004 |

## Architecture

```mermaid
flowchart TB
    U[Human or agent contributor] --> CLI[sddh CLI]
    CI[CI / repository checks] --> CLI
    CLI --> LE[Lifecycle engine]
    CLI --> VE[Validation engine]
    CLI --> TE[Traceability engine]
    CLI --> EE[Evidence engine]
    CLI --> XE[Execution planner]
    LE --> PS[Profile resolver]
    VE --> CR[Versioned core contracts]
    PS --> OP[Organization profile]
    OP --> EX[Domain extensions]
    LE --> AR[Approval and event ledger]
    TE --> ART[REQUIREMENTS.md / DESIGN.md / TASKS.md]
    XE --> ART
    EE --> EM[Evidence manifest]
    AR --> RP[Repository state]
    EM --> RP
    ART --> RP
    OP --> AD[Adapters]
    AD --> EXT[Identity / CI / issue tracker / policy / evidence stores]
    CLI --> REP[Human + JSON reports]
```

The trusted core comprises canonical parsing, schema validation, lifecycle transition rules, digest calculation, traceability analysis, dependency-graph validation, and report generation. Adapters cannot change a core validation result; they can supply identity, policy decisions, evidence references, or publication targets that the active profile requires.

### Component Interaction Flow

#### Standard change flow

1. `sddh init --profile <profile>` resolves the organization configuration and scaffolds a draft `REQUIREMENTS.md` plus `.sdd/change.yaml`.
2. `sddh validate requirements` parses the artifact, validates its schema and EARS fields, evaluates profile rules, and emits human and JSON diagnostics.
3. `sddh approve requirements` authenticates or accepts a configured local principal, checks authority, validates the artifact, calculates its canonical digest, and appends an approval event.
4. `sddh advance design` verifies the current requirements approval and scaffolds `DESIGN.md`.
5. Equivalent validation and approval flows occur for design and tasks.
6. `sddh waves` validates the dependency graph and emits safe sequential execution waves with ownership constraints.
7. An executor claims a leaf task through the authoritative task-state service (repository ledger in standalone mode, adapter-backed service where configured), performs only its assigned scope, and records evidence.
8. `sddh complete <task-id> --evidence <id>` rejects completion unless required evidence exists and matches the active revision or an authorized exception applies.
9. `sddh release-check` recomputes artifact digests, traceability, task state, verification results, exceptions, and required approvals before returning a release disposition.

#### Material-change flow

1. Validation recomputes canonical digests and classifies changed fields/sections using explicit impact metadata plus conservative rules.
2. If a previously approved artifact differs materially, the lifecycle engine appends an invalidation event and marks affected downstream stages stale.
3. The coverage report identifies design, tasks, evidence, and approvals needing review.
4. Advancement and release checks fail until the artifacts are revalidated and explicitly reapproved in order.
5. If automated classification is uncertain, the change is treated as material until an authorized reviewer records a non-material disposition.

#### Emergency flow

1. The requester selects an approved emergency profile and supplies incident/change reference, scope, authority, rationale, and follow-up deadline.
2. The profile resolver permits only the explicitly deferred controls and records an exception for each one.
3. Mandatory controls—provenance, authority, scope, evidence, secret protection, expiration, and follow-up—remain enforced.
4. Expiration causes release/readiness checks to fail for further changes until follow-up obligations are resolved or reauthorized.

The lightweight and emergency flows preserve the invariant core while varying only profile-authorized ceremony and deferral behavior.  
_Implements: REQ-LIF-005, REQ-LIF-006_

## Components and Interfaces

### 1. `sddh` CLI

The CLI is the stable interaction boundary for local users, agents, hooks, and CI.

Primary command groups:

```text
sddh init|status|advance
sddh validate [requirements|design|tasks|all]
sddh approve|invalidate|exception
sddh trace|waves|claim|complete
sddh evidence add|verify|list
sddh release-check
sddh migrate|doctor|version
```

Every non-interactive command supports structured JSON output, stable exit codes, and `--no-network`. Mutating commands use atomic file replacement and append an event only after validation succeeds.

### 2. Contract registry

Contains versioned schemas, template contracts, field vocabularies, compatibility metadata, and migration definitions. It exposes:

```text
load_contract(artifact_type, schema_version)
check_compatibility(harness_version, contract_version)
resolve_migration(from_version, to_version)
```

Breaking changes require a new major contract version and an explicit migration. Repositories pin a compatible harness range.

### 3. Canonical artifact parser

Parses Markdown structure, YAML front matter, requirement blocks, trace links, and fenced JSON without attempting to interpret prose as normative state. It rejects ambiguous or duplicate normative fields.

Canonical digests are calculated from normalized UTF-8 content with the mutable approval display fields excluded; the precise normalization algorithm is contract-versioned. The digest, algorithm, artifact ID, and schema version are recorded together.

### 4. Lifecycle engine

Implements a finite-state machine for each stage:

```text
absent → draft → valid → approved → stale
                    ↘ rejected
```

Allowed transitions are evaluated against the active profile, artifact digest, prerequisites, principal capabilities, blocking questions, and exceptions. `approved` is derived from a valid current approval event, not trusted solely from front matter.

### 5. Validation engine

Runs validation rule packs in a deterministic order:

1. file and syntax checks;
2. schema and identifier checks;
3. artifact semantic checks;
4. lifecycle and approval checks;
5. cross-artifact traceability checks;
6. profile and extension checks;
7. secret and configured content-policy checks; and
8. adapter-backed checks only when the profile requires them.

Diagnostics use the interface:

```json
{
  "rule_id": "SDDH-TRC-001",
  "severity": "error",
  "artifact": "DESIGN.md",
  "location": {"line": 42, "path": "correctness_properties[0]"},
  "message": "Must-have requirement REQ-X-001 has no design coverage.",
  "remediation": "Link the requirement from a component, property, or explicit governed disposition."
}
```

### 6. Profile resolver and policy interface

Configuration precedence is explicit and inspectable:

```text
core defaults < organization profile < repository profile < change profile
```

Lower layers may tighten controls. Relaxation requires a governed exception unless the parent profile explicitly marks a setting as overridable.

The policy interface returns structured decisions:

```text
evaluate(action, principal, resource, context)
→ allow | deny | require_review, obligations[], policy_refs[]
```

The reference core supplies no organization identities or risk policy.

### 7. Traceability engine

Builds a graph with nodes for requirements, design elements, correctness properties, tasks, tests/evidence, decisions, exceptions, and release dispositions. It reports:

- uncovered must-have requirements;
- design or tasks with no requirement justification;
- missing verification evidence;
- stale links caused by revision changes;
- governance gates without disposition; and
- coverage by requirement and lifecycle stage.

The report is emitted as JSON and a compact Markdown table. Derived reports are not authoritative inputs.

### 8. Task graph and execution coordinator

Validates unique task IDs, dependency existence, acyclicity, wave order, explicit integration ownership, and file/schema conflict declarations. Standalone mode uses an append-only local task-event ledger with optimistic concurrency on the current ledger digest. An adapter can provide transactional claims for larger teams.

Interface:

```text
compute_waves(task_graph) → waves[], diagnostics[]
claim(task_id, principal, expected_state_version) → claim
complete(task_id, evidence_ids[], expected_state_version) → result
```

Only the coordinator mutates authoritative task status. Executors propose completion with evidence.

### 9. Approval and event ledger

An append-only JSON Lines ledger records lifecycle, approval, invalidation, exception, claim, completion, and release events. Each event includes the previous event digest, allowing tamper detection. Git signing or an external immutable ledger can strengthen identity assurance through an adapter.

Front-matter status is a readable projection. `sddh status` reconciles it against the ledger and fails closed on disagreement.

### 10. Evidence engine

Creates and validates evidence metadata. Evidence payloads can be local files, CI artifacts, test reports, review records, or approved external references. The engine never fetches remote payloads during core offline validation; it verifies stored metadata and local digests, while adapters perform external availability and identity checks where required.

### 11. Adapter host

Adapters are separately versioned and invoked through narrow interfaces:

- `IdentityAdapter.resolve_principal()`
- `PolicyAdapter.evaluate()`
- `EvidenceAdapter.publish()` / `verify_reference()`
- `WorkAdapter.link()` / `update()`
- `CIAdapter.describe_run()`
- `TelemetryAdapter.emit_aggregate()`

Adapters declare capabilities, permissions, network use, supported contract versions, and failure behavior. A required adapter failure is fail-closed; optional publication failures are reported without changing core validity.

### 12. Reporter

Produces human-readable status, diagnostics, traceability, wave, exception, and release reports plus stable JSON equivalents. It redacts configured sensitive values and never prints detected secret contents.

## Data Models

### Change manifest: `.sdd/change.yaml`

```yaml
schema_version: "1.0"
change_id: "CHANGE-1234"
title: "Example change"
harness_version: "1.x"
profile: "org/standard@1"
repository_revision: "<vcs-revision>"
artifacts:
  requirements: "REQUIREMENTS.md"
  design: "DESIGN.md"
  tasks: "TASKS.md"
classification_labels: []
owners: []
```

### Artifact descriptor

```json
{
  "artifact_id": "SDDH-REQ-001",
  "artifact_type": "requirements",
  "schema_version": "1.0",
  "revision": "0.1.0",
  "digest": {"algorithm": "sha256", "value": "..."},
  "status": "approved",
  "profile": "org/standard@1",
  "source_revision": "...",
  "updated_at": "2026-08-26T18:00:00Z"
}
```

### Requirement

```json
{
  "id": "REQ-EXE-004",
  "priority": "must",
  "pattern": "event-driven",
  "statement": "When an executor marks a task complete, ...",
  "verification_methods": ["automated_test", "inspection"],
  "acceptance": ["Completion without evidence is rejected."],
  "governance_tags": []
}
```

### Trace edge

```json
{
  "from": "REQ-EXE-004",
  "relation": "verified_by",
  "to": "EVID-0091",
  "source_artifact": "TASKS.md",
  "source_revision": "..."
}
```

### Lifecycle event

```json
{
  "event_id": "EVT-...",
  "schema_version": "1.0",
  "sequence": 18,
  "event_type": "artifact.approved",
  "occurred_at": "2026-08-26T18:00:00Z",
  "principal": {"id": "principal-ref", "type": "human", "role": "requirements_approver"},
  "artifact": {"id": "SDDH-REQ-001", "revision": "0.1.0", "digest": "sha256:..."},
  "profile": "org/standard@1",
  "authority_ref": "policy-or-delegation-ref",
  "previous_event_digest": "sha256:...",
  "event_digest": "sha256:..."
}
```

### Evidence record

```json
{
  "evidence_id": "EVID-0091",
  "schema_version": "1.0",
  "kind": "test_report",
  "producer": {"id": "ci-principal", "type": "system"},
  "produced_at": "2026-08-26T18:05:00Z",
  "subject_revision": "...",
  "requirements": ["REQ-EXE-004"],
  "tasks": ["TASK-7.2"],
  "result": "pass",
  "location": {"adapter": "local", "reference": ".sdd/evidence/test-report.xml"},
  "integrity": {"algorithm": "sha256", "value": "..."},
  "classification": "internal"
}
```

### Exception record

```json
{
  "exception_id": "EXC-0021",
  "control_ids": ["ORG-SEC-017"],
  "scope": ["CHANGE-1234"],
  "rationale": "...",
  "risk": "...",
  "compensating_controls": ["..."],
  "approved_by": "principal-ref",
  "authority_ref": "delegation-ref",
  "created_at": "...",
  "expires_at": "...",
  "status": "active"
}
```

### Profile

```yaml
profile_id: org/standard
version: 1
extends: core/standard@1
classification_match: {}
required_roles: []
required_rules: []
required_evidence: []
required_adapters: []
release_gates: []
overrides_allowed: []
```

### Database Schema

The reference v1 has no required database. Repository state is organized as:

```text
REQUIREMENTS.md
DESIGN.md
TASKS.md
.sdd/
  change.yaml
  config.yaml
  events.jsonl
  evidence/
    manifest.jsonl
  reports/            # derived, reproducible output
  exceptions/         # exception records or approved references
```

Organizations needing cross-repository dashboards or transactional task claims may deploy an index service. Its store is a projection of repository events and references; it shall not silently become the authoritative specification source. If an organization elects a central system of record, that is a future profile/adapter decision requiring explicit trust, availability, migration, and disaster-recovery design.

## Correctness Properties

### CP-001 — Ordered authorization

For every lifecycle transition to stage `n`, all required artifacts and approvals for stages `< n` are present, current, valid, and bound to their current digests. No transition skips a required stage.  
_Validates: REQ-LIF-001, REQ-LIF-003, REQ-GOV-005_

### CP-002 — Approval freshness

For every approved artifact, its recorded approval digest equals its current canonical digest. Any material divergence results in `stale` before downstream advancement or release.  
_Validates: REQ-LIF-004, REQ-GOV-005, REQ-AUD-001_

### CP-003 — Must-have coverage

For every must-have requirement in the active revision, at every applicable downstream gate there is at least one valid edge to the required design element, executable task, and verification disposition; no edge targets an absent or stale node.  
_Validates: REQ-TRC-001, REQ-TRC-002, REQ-AUD-002_

### CP-004 — Identifier integrity

Within one change workspace, every normative requirement, task, decision, exception, event, and evidence identifier is unique and every reference resolves to exactly one compatible node.  
_Validates: REQ-SPEC-001, REQ-TRC-001, REQ-EXE-001_

### CP-005 — Dependency safety

For every task graph, the graph is acyclic; every dependency precedes its dependent task; and no two tasks in one wave have an undeclared exclusive ownership conflict.  
_Validates: REQ-EXE-002, REQ-EXE-003_

### CP-006 — Evidence-backed completion

For every task in `complete` state, all evidence required by the task and active profile exists, passes integrity checks, matches the applicable subject revision, and has a passing disposition, or an active authorized exception covers the exact obligation.  
_Validates: REQ-EXE-004, REQ-AUD-002, REQ-PRF-002_

### CP-007 — Monotonic event history

For every event ledger, sequence numbers are strictly increasing and each event's `previous_event_digest` equals the digest of the preceding event. Appending an event cannot mutate prior events.  
_Validates: REQ-EXE-003, REQ-AUD-001, REQ-AUD-002_

### CP-008 — Profile monotonicity

For every resolved profile, a child configuration does not weaken a non-overridable parent control. Every permitted weakening is covered by an active exception with authority and expiration.  
_Validates: REQ-PRF-001, REQ-PRF-002, REQ-PRF-004, REQ-GOV-001_

### CP-009 — Authority equivalence

For every action and equivalent capability set, authorization depends on verified principal, role, scope, profile, and obligations—not on whether the principal is human or an agent.  
_Validates: REQ-EXE-005, REQ-GOV-002_

### CP-010 — Deterministic core validation

For every identical set of artifact bytes, configuration, contract version, and declared local context, repeated offline validation yields identical ordered diagnostics, coverage, exit status, and derived reports.  
_Validates: REQ-VAL-001, REQ-VAL-003, REQ-VAL-005_

### CP-011 — Fail-closed required controls

For every required validator, policy decision, identity check, governance review, or adapter obligation, unavailable, malformed, expired, or indeterminate state cannot produce a passing gate result.  
_Validates: REQ-VAL-002, REQ-GOV-001, REQ-GOV-002, REQ-PRF-002_

### CP-012 — Sensitive diagnostic safety

For every detected configured secret or prohibited value, no diagnostic, report, ledger event, or telemetry payload contains the detected value; the configured action is enforced.  
_Validates: REQ-GOV-003, REQ-GOV-004, REQ-AUD-004_

### CP-013 — Contract compatibility

For every artifact, profile, extension, and adapter loaded by a harness release, declared contract ranges overlap; otherwise validation fails with a migration or compatibility diagnostic.  
_Validates: REQ-PRF-003, REQ-AUD-003_

### CP-014 — Structured auditability

For every approval, exception, completion, and release disposition, a reviewer can resolve the principal, authority reference, timestamp, subject revision, decision, and evidence references without requiring private reasoning.  
_Validates: REQ-TRC-003, REQ-GOV-006, REQ-AUD-001, REQ-AUD-002_

## Error Handling

### Categories

| Category | Examples | Behavior |
|---|---|---|
| Usage | Unknown command, missing argument | Exit with usage diagnostic; no mutation. |
| Syntax/schema | Invalid front matter, malformed JSON graph | Report exact artifact/location; gate fails. |
| Semantic | Duplicate ID, unresolved link, uncovered requirement | Emit stable rule IDs and remediation; gate fails according to severity/profile. |
| Lifecycle | Missing approval, stale digest, illegal transition | Deny transition; show prerequisite or invalidation chain. |
| Authorization | Unknown principal, insufficient scope | Deny action; record safe denial metadata where configured. |
| Concurrency | Stale task-state version, competing claim | Reject mutation and require refresh/retry; never overwrite. |
| Integrity | Evidence or ledger digest mismatch | Quarantine result, fail closed, and require governed investigation. |
| Adapter | Network failure, expired token, remote unavailable | Required adapter fails closed; optional adapter reports degraded publication. |
| Sensitive content | Secret or prohibited data detected | Block configured operation, redact value, provide rotation/remediation guidance. |
| Compatibility | Unsupported contract/profile/adapter version | Refuse processing and identify supported migration path. |
| Internal | Unhandled validator or parser failure | Non-zero exit, correlation ID, safe diagnostic; never report success. |

### Error Flow

```mermaid
flowchart LR
    I[Input/action] --> P[Parse and normalize]
    P -->|invalid| D[Structured diagnostic]
    P --> V[Validate core contracts]
    V -->|fail| D
    V --> G[Evaluate profile and authority]
    G -->|deny/indeterminate| D
    G --> M[Prepare atomic mutation]
    M --> C{State version current?}
    C -->|no| D
    C -->|yes| W[Write artifact/event atomically]
    W --> R[Revalidate and report]
    D --> N[No authoritative mutation]
```

### Principles

- Validation and authorization occur before mutation.
- Required checks fail closed; optional integrations fail visibly.
- Diagnostics are stable, actionable, redacted, and available as JSON.
- File mutations are atomic and use optimistic concurrency.
- Partial external publication never changes the core lifecycle state.
- Recovery instructions preserve evidence and avoid destructive repair.
- Unknown governance facts remain unresolved gates rather than inferred defaults.

## Testing Strategy

### Property tests

- Generate lifecycle sequences and verify CP-001 and CP-002 reject skipped stages and stale approvals.
- Generate requirement/trace graphs and verify CP-003 and CP-004 detect all orphan, duplicate, and dangling cases.
- Generate directed task graphs and verify CP-005 accepts only acyclic, correctly waved, conflict-safe plans.
- Generate profile inheritance trees and verify CP-008 prevents unauthorized weakening.
- Generate event ledgers and evidence records with mutations to verify CP-006 and CP-007.
- Repeat randomized equivalent inputs to verify CP-010 deterministic ordering and output.

### Unit tests

- Front-matter, Markdown block, EARS field, and fenced-JSON parsing.
- Canonical normalization and digest vectors across platforms.
- Schema version and compatibility resolution.
- Lifecycle transition tables and change-impact rules.
- Diagnostic construction, location mapping, redaction, and exit codes.
- Profile merge precedence and non-overridable controls.
- Trace-edge resolution and coverage computation.
- Dependency wave calculation and conflict detection.
- Evidence integrity and exception expiration.

### Integration tests

- Scaffold, validate, approve, advance, execute, evidence, and release-check a complete standard change.
- Modify each class of approved material content and confirm downstream invalidation.
- Exercise a low-risk profile and prove mandatory core controls remain.
- Exercise an emergency profile and confirm deferred obligations expire.
- Run equivalent human and agent principals through the same authorization matrix.
- Run local and CI validation against the same fixture and compare outputs.
- Test required and optional adapter outages.
- Test concurrent task claims and stale state versions.
- Test migration between compatible and breaking contract releases.

### Security and governance tests

- Synthetic secrets in every artifact, config, evidence field, and adapter response are blocked and redacted.
- Privilege-escalation tests cover role, repository, stage, task, approval, and release boundaries.
- Tamper tests modify ledger events, artifact digests, approval bindings, and evidence payloads.
- Data-flow tests confirm telemetry excludes specification content by default.
- Governance trigger fixtures prove configured reviewers and gates cannot be omitted.
- Threat modeling is repeated for core releases and new privileged adapters.

### Usability and accessibility tests

- Pilot users complete standard and low-risk flows from documentation without maintainer intervention.
- Reviewers locate scope, open questions, coverage gaps, and release blockers from generated reports.
- Human-facing interfaces are evaluated against the organization's selected accessibility standard once configured.

### Smoke and release tests

- Install in a clean supported environment and run core validation without network access.
- Validate the reference example repositories for every supported profile.
- Verify machine-readable output compatibility and documented exit codes.
- Verify reproducible package provenance, version display, and rollback/migration guidance.
- Confirm organization-wide release gates: ownership, policy configuration, pilot outcomes, support, security review, and migration readiness.

### Requirement Coverage Summary

All must-have requirements are covered as follows:

- Lifecycle and artifact control: lifecycle engine, parser, approval ledger, CP-001–CP-002.
- Specification quality: contract registry, validation engine, parser, CP-004 and CP-010.
- Traceability and design: traceability engine, decision records, CP-003 and CP-014.
- Planning and execution: task coordinator, evidence engine, CP-005–CP-007 and CP-009.
- Validation and usability: CLI, validator, reporter, contract registry, CP-010–CP-011.
- Profiles and extensibility: profile resolver, policy interface, adapter host, CP-008 and CP-013.
- Privacy, security, safety, and compliance: policy interface, authorization, redaction, exceptions, CP-009 and CP-011–CP-012.
- Provenance, audit, and change management: artifact descriptors, event ledger, evidence records, compatibility model, CP-007 and CP-013–CP-014.

## V1 Boundary and Future Seams

### V1 reference implementation

- Repository-native artifacts and `.sdd/` control directory.
- Portable CLI with offline parsing, scaffolding, validation, traceability, lifecycle gates, task waves, evidence manifests, and release checks.
- Core standard, low-risk example, and emergency example profiles that contain placeholders rather than invented organizational policy.
- Local principal mode for pilots plus one pluggable identity adapter contract.
- CI-neutral command contract and one reference CI integration selected during planning.
- Local evidence references and adapter interfaces.
- Example repositories, contract fixtures, migration tooling, and operator documentation.

### Future seams

- Cross-repository indexing and portfolio dashboards.
- Transactional task coordination service for high-concurrency execution.
- Hosted approval workflows and cryptographic enterprise identity assertions.
- Issue-tracker, policy-as-code, evidence-store, developer-portal, and observability adapters.
- Domain packs for regulated or safety-sensitive systems.
- IDE and conversational interfaces built on the same CLI/contracts.

These seams shall not weaken the repository contract or silently introduce a second source of truth.

## Unresolved Design Questions and Release Gates

The architecture is technically complete enough for task planning, but the following organization-owned choices must be resolved before production rollout and will become explicit governance checkpoints in `TASKS.md`:

| ID | Decision required | Design impact | Gate |
|---|---|---|---|
| DQ-001 | Harness owner and contract-change authority | CODEOWNERS, release signing, exception ownership | Before pilot distribution |
| DQ-002 | Pilot teams and representative change types | Example profiles, integrations, success measurement | Before pilot execution |
| DQ-003 | Existing risk taxonomy and governance triggers | Profile schema instances, reviewer matrix, fail-closed rules | Before governed pilot |
| DQ-004 | Initial source control, CI, issue, identity, policy, and evidence systems | Reference adapters and acceptance environments | Before v1 adapter implementation |
| DQ-005 | Repository versus central system-of-record policy | Trust boundary, availability, audit, recovery | Before any central service |
| DQ-006 | Approval authority, separation of duties, retention, and residency | Authorization policies and ledger/evidence lifecycle | Before production use |

No implementation shall encode answers to these questions without explicit organizational decisions.
