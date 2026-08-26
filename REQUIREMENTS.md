---
title: Organization-wide Specification-Driven Development Harness
document_id: SDDH-REQ-001
version: 0.1.0
status: approved
created_at: 2026-08-26
updated_at: 2026-08-26
owner: TBD
intended_users: Product, design, engineering, security, compliance, operations, and delivery teams
intended_region: Organization-defined
notation: EARS
reviewers: []
approvals: []
approved_at: 2026-08-26
---

# Requirements: Organization-wide SDD Harness

## 1. Purpose and Intended-Use Boundary

This document defines an organization-wide harness for Specification-Driven Development (SDD): a repeatable operating framework that turns an idea or change request into approved, traceable requirements, design, implementation tasks, verification evidence, and controlled change history.

The harness is intended to standardize how teams specify and deliver software while allowing governed variation by product, risk level, technology stack, and team workflow. It is not itself a product-development methodology, source-control platform, project-management system, compliance certification, or replacement for accountable human review.

## 2. Problem Statement

Teams commonly move from an idea directly into implementation with inconsistent definitions of scope, architecture, acceptance, ownership, and evidence. This creates ambiguity, rework, weak traceability, review bottlenecks, and uneven quality. AI-assisted development increases both the opportunity for faster delivery and the risk of rapidly implementing misunderstood intent.

The organization needs a lightweight but enforceable framework that:

- establishes authoritative artifacts and approval gates;
- preserves traceability from intent through verification;
- supports both human and agent-assisted execution;
- scales controls according to risk;
- integrates with existing repositories and delivery tooling; and
- produces auditable evidence without exposing private model reasoning.

## 3. Goals and Success Measures

### 3.1 Goals

1. Make approved intent the basis for design and implementation.
2. Make every implementation task traceable to requirements and verification.
3. Provide consistent quality and governance gates across teams.
4. Keep the default workflow small enough for routine adoption.
5. Permit governed profiles for different risk levels and team contexts.
6. Enable safe parallel execution by humans and software agents.
7. Make exceptions and changes explicit, reviewable, and reversible.

### 3.2 Initial Success Measures

Baselines and final targets are governance decisions. A pilot shall collect enough data to set targets for:

- percentage of in-scope changes using the required SDD artifacts;
- percentage of must-have requirements linked to design, tasks, and verification evidence;
- first-pass artifact validation rate;
- requirement-related rework discovered after implementation begins;
- median time spent at each approval gate;
- number and age of unresolved exceptions;
- developer and reviewer satisfaction; and
- production defects attributable to misunderstood or missing requirements.

## 4. Non-Goals

- Mandating one programming language, architecture, repository layout, issue tracker, or CI/CD platform.
- Replacing product discovery, user research, incident response, or portfolio planning.
- Automatically approving business, security, privacy, legal, safety, or compliance decisions.
- Recording or requiring private chain-of-thought from people or models.
- Guaranteeing correctness, regulatory compliance, or production safety solely through templates.
- Requiring the full workflow for every trivial or emergency change without an approved profile or exception path.
- Centralizing all authoring or execution in a single vendor-specific tool.

## 5. Stakeholders and Actors

| Actor | Primary responsibility |
|---|---|
| Requester | States the problem, outcome, constraints, and urgency. |
| Spec author | Produces and revises requirements. |
| Product/domain reviewer | Validates intended behavior and business scope. |
| Technical owner | Owns architecture, feasibility, and implementation integrity. |
| Governance reviewer | Reviews security, privacy, legal, compliance, safety, or operational concerns when triggered. |
| Task planner | Converts approved design into executable work. |
| Implementer | Executes approved tasks and records evidence. |
| Verifier | Confirms acceptance criteria and required evidence. |
| Approver | Grants a named gate approval within delegated authority. |
| Harness maintainer | Owns templates, validators, profiles, versioning, and support. |
| Auditor/assurance reviewer | Examines provenance, decisions, exceptions, and evidence. |
| Software agent | Assists with authoring, review, planning, implementation, or verification within granted authority. |

One person may perform multiple roles where separation-of-duties policy permits it.

## 6. Scope and Workflow

### 6.1 Core lifecycle

The default lifecycle is:

1. **Intake and classification** — capture intent, ownership, affected systems, urgency, and risk profile.
2. **Requirements** — define testable behavior, scope, constraints, actors, governance needs, and success measures.
3. **Requirements gate** — validate and explicitly approve requirements.
4. **Design** — define architecture, interfaces, data, correctness properties, failure handling, and testing strategy.
5. **Design gate** — validate and explicitly approve design.
6. **Task planning** — create bounded, dependency-aware tasks with acceptance and verification.
7. **Plan gate** — validate and explicitly approve the implementation plan.
8. **Execution** — implement tasks in safe dependency waves while collecting evidence.
9. **Verification and release gate** — confirm requirements, quality controls, exceptions, and required human sign-offs.
10. **Change and learning** — preserve decisions, handle drift through controlled amendments, and improve the harness using measured outcomes.

### 6.2 Framework layers

The harness shall distinguish:

- **Core contract:** universal artifact, traceability, validation, evidence, and approval semantics.
- **Profiles:** governed variations for risk, change type, product class, or delivery context.
- **Adapters:** integrations with repositories, CI, issue trackers, documentation, policy systems, and agent runtimes.
- **Extensions:** domain-specific templates, validators, policies, and release gates.
- **Evidence store:** durable references to validation, review, testing, and release evidence.

### 6.3 Initial artifact set

The minimum normative artifacts are:

- `REQUIREMENTS.md` — authoritative intent and testable requirements;
- `DESIGN.md` — approved solution design and correctness strategy;
- `TASKS.md` — dependency-aware implementation and verification plan; and
- machine-readable metadata embedded in or adjacent to those artifacts.

Profiles may add artifacts but shall not weaken the core traceability and approval contract without an approved exception.

## 7. EARS Conventions

Requirements use stable IDs and one of these patterns:

- Ubiquitous: `The system shall <response>.`
- Event-driven: `When <trigger>, the system shall <response>.`
- State-driven: `While <state>, the system shall <response>.`
- Optional: `Where <feature/profile>, the system shall <response>.`
- Unwanted behavior: `If <condition>, then the system shall <response>.`

Priorities are **Must**, **Should**, or **Could**. Verification methods are inspection, automated test, demonstration, analysis, or governed human review.

## 8. Prioritized Requirements

### 8.1 Lifecycle and artifact control

**REQ-LIF-001 — Canonical lifecycle**  
Priority: Must  
The harness shall define the lifecycle stages, entry criteria, exit criteria, required artifacts, accountable roles, and allowed transitions.  
Verification: Inspection and lifecycle transition tests.  
Acceptance: Every supported transition has explicit preconditions and no stage can be represented as approved without satisfying its gate contract.

**REQ-LIF-002 — Authoritative artifacts**  
Priority: Must  
The harness shall designate a version-controlled requirements artifact, design artifact, and task-plan artifact as the authoritative specification set for each in-scope change.  
Verification: Repository inspection and automated validation.  
Acceptance: A validator can locate exactly one active version of each required artifact or report an actionable error.

**REQ-LIF-003 — Ordered gates**  
Priority: Must  
When a downstream artifact is created or approved, the harness shall verify that all prerequisite upstream artifacts have current explicit approvals.  
Verification: Automated negative and positive transition tests.  
Acceptance: Design cannot be approved before requirements, tasks cannot be approved before design, and execution cannot be authorized before tasks.

**REQ-LIF-004 — Draft invalidation**  
Priority: Must  
When a material change alters scope, behavior, architecture, data boundaries, controls, task dependencies, or release gates, the harness shall return affected artifacts to draft and identify downstream approvals requiring renewal.  
Verification: Change-impact tests and inspection.  
Acceptance: Material edits cannot retain stale approvals silently.

**REQ-LIF-005 — Lightweight change path**  
Priority: Should  
Where an approved low-risk profile applies, the harness shall permit reduced ceremony while preserving explicit scope, acceptance, verification, provenance, and release authority.  
Verification: Profile conformance tests.  
Acceptance: The low-risk path identifies which controls are reduced and which remain mandatory.

**REQ-LIF-006 — Emergency path**  
Priority: Should  
Where an approved emergency profile applies, the harness shall support time-bounded deferred documentation and review with named authority, recorded rationale, and a required follow-up deadline.  
Verification: Scenario demonstration and policy review.  
Acceptance: Emergency use cannot erase evidence or indefinitely bypass review.

### 8.2 Requirements quality

**REQ-SPEC-001 — Testable requirements**  
Priority: Must  
The harness shall require each normative requirement to have a stable unique ID, priority, verification method, and independently testable behavior.  
Verification: Automated schema and lint tests.  
Acceptance: Missing or duplicate IDs and missing required fields fail validation.

**REQ-SPEC-002 — Scope completeness**  
Priority: Must  
The requirements template shall capture purpose, intended-use boundary, problem, goals, non-goals, actors, workflow, assumptions, dependencies, decisions, open questions, quality attributes, data/provenance needs, release gates, and glossary.  
Verification: Template and validator inspection.  
Acceptance: Required sections are detectable and absent sections produce actionable output.

**REQ-SPEC-003 — Explicit uncertainty**  
Priority: Must  
If information is unknown or a decision lacks an authorized owner, then the harness shall record it as an assumption, dependency, decision, or open question with impact and blocking status rather than fabricate an answer.  
Verification: Artifact review and lint rules.  
Acceptance: Governance-sensitive unknowns are visible at the applicable gate.

### 8.3 Design and traceability

**REQ-TRC-001 — End-to-end traceability**  
Priority: Must  
The harness shall maintain machine-checkable links from each must-have requirement to design elements, implementation tasks, verification evidence, and release disposition.  
Verification: Automated traceability analysis.  
Acceptance: Orphaned must-have requirements and unreferenced implementation tasks fail the applicable gate.

**REQ-TRC-002 — Design coverage**  
Priority: Must  
The design artifact shall account for every must-have requirement through components, interfaces, data models, correctness properties, error handling, and testing strategy as applicable.  
Verification: Automated coverage report and human technical review.  
Acceptance: Coverage status is reported by requirement ID.

**REQ-TRC-003 — Decision records**  
Priority: Should  
When a material architectural or governance choice is made, the harness shall record the decision, alternatives considered, rationale, owner, date, and affected requirement IDs.  
Verification: Inspection.  
Acceptance: Reviewers can reconstruct why the active choice was selected without private chain-of-thought.

### 8.4 Task planning and execution

**REQ-EXE-001 — Executable leaf tasks**  
Priority: Must  
The harness shall require leaf tasks to define a bounded objective, change scope, acceptance criteria, verification method, requirement links, and dependencies.  
Verification: Task-plan validation.  
Acceptance: A qualified implementer can execute a leaf task in one focused work interval without inventing material scope.

**REQ-EXE-002 — Dependency-safe waves**  
Priority: Must  
The harness shall represent task dependencies in a machine-readable graph and shall identify execution waves that do not contain unresolved dependencies or unsafe concurrent ownership.  
Verification: Graph validation and conflict scenarios.  
Acceptance: Cycles, missing nodes, and invalid parallelization fail validation.

**REQ-EXE-003 — Central task status**  
Priority: Must  
While a plan is being executed, the harness shall maintain one authoritative task status and evidence record.  
Verification: Concurrency and reconciliation tests.  
Acceptance: Competing executors cannot independently declare contradictory completion states without detection.

**REQ-EXE-004 — Evidence before completion**  
Priority: Must  
When an executor marks a task complete, the harness shall require the verification evidence specified by that task or an approved exception.  
Verification: Automated workflow tests and inspection.  
Acceptance: Completion without evidence or exception is rejected.

**REQ-EXE-005 — Human and agent parity**  
Priority: Must  
The harness shall apply the same scope, authority, evidence, and approval rules to human and software-agent contributors performing equivalent actions.  
Verification: Role and workflow tests.  
Acceptance: Use of an agent cannot bypass a gate or expand granted authority.

### 8.5 Validation and usability

**REQ-VAL-001 — Local validation**  
Priority: Must  
The harness shall provide deterministic local validation of artifact structure, identifiers, status, approvals, traceability, and task dependencies without requiring network access.  
Verification: Automated clean-environment test.  
Acceptance: Core validation runs from a documented command and returns non-zero on failure.

**REQ-VAL-002 — CI validation**  
Priority: Must  
When an in-scope change is proposed for integration, the harness shall run the applicable validators in CI and publish actionable results.  
Verification: CI integration demonstration.  
Acceptance: Required validation failures can block integration according to the active profile.

**REQ-VAL-003 — Actionable diagnostics**  
Priority: Must  
If validation fails, then the harness shall report the artifact, rule, location when available, severity, and a remediation-oriented message.  
Verification: Golden-output tests.  
Acceptance: A user can identify the failed contract without reading validator source code.

**REQ-VAL-004 — Scaffolding and guidance**  
Priority: Should  
The harness shall provide versioned templates, examples, commands, and concise role-specific guidance for starting and advancing an SDD change.  
Verification: Usability test and documentation inspection.  
Acceptance: A pilot team can create a valid draft without direct maintainer intervention.

**REQ-VAL-005 — Machine and human readability**  
Priority: Must  
The harness shall keep normative artifacts reviewable as plain text while exposing structured metadata sufficient for deterministic automation.  
Verification: Format inspection and parser tests.  
Acceptance: Artifacts remain useful in ordinary code review and parse without heuristic interpretation of normative fields.

### 8.6 Profiles, policy, and extensibility

**REQ-PRF-001 — Risk-based profiles**  
Priority: Must  
The harness shall support versioned profiles that map an organization's approved risk classification to required reviewers, artifacts, validators, evidence, and release gates.  
Verification: Profile schema tests and governance review.  
Acceptance: Profile selection and inherited controls are explicit and reproducible.

**REQ-PRF-002 — Governed exceptions**  
Priority: Must  
When a required control is waived or deferred, the harness shall record the control, scope, rationale, risk, approver authority, creation date, expiration or review date, and compensating controls.  
Verification: Exception workflow tests.  
Acceptance: Expired or incomplete exceptions fail the applicable gate.

**REQ-PRF-003 — Extension contract**  
Priority: Must  
The harness shall define versioned interfaces for templates, profiles, validators, repository adapters, evidence adapters, and agent integrations.  
Verification: Contract tests with at least one reference extension.  
Acceptance: An extension can be upgraded or rejected based on declared compatibility.

**REQ-PRF-004 — Organizational configurability**  
Priority: Must  
The harness shall separate framework defaults from organization-specific policies, identities, approval authorities, retention rules, and tool configuration.  
Verification: Configuration inspection and portability test.  
Acceptance: The reference framework contains no fabricated organizational policy.

### 8.7 Privacy, security, safety, and compliance

**REQ-GOV-001 — Governance triggers**  
Priority: Must  
When intake or specification metadata indicates a governed data type, regulated use, safety impact, security boundary, or other organization-defined trigger, the harness shall require the corresponding approved reviewers and gates.  
Verification: Trigger matrix tests and governance review.  
Acceptance: Triggered review cannot be silently omitted.

**REQ-GOV-002 — Least authority**  
Priority: Must  
The harness shall restrict integrations and executors to the minimum permissions required for their assigned stage and task.  
Verification: Threat modeling, configuration inspection, and authorization tests.  
Acceptance: Read, write, approval, execution, and release authorities can be separately granted and audited.

**REQ-GOV-003 — Sensitive data minimization**  
Priority: Must  
The harness shall minimize sensitive data in specifications, logs, prompts, and evidence and shall support references to approved systems of record instead of unnecessary duplication.  
Verification: Data-flow review and content scanning tests.  
Acceptance: Profiles can prohibit specified data classes and validators can detect configured patterns.

**REQ-GOV-004 — Secret protection**  
Priority: Must  
If an artifact or execution attempt contains a detected secret, then the harness shall prevent publication or execution as configured, provide safe remediation guidance, and avoid reproducing the secret in diagnostics.  
Verification: Synthetic secret tests.  
Acceptance: Test secrets are blocked and redacted.

**REQ-GOV-005 — Auditable approvals**  
Priority: Must  
The harness shall record approval type, artifact version or digest, timestamp, status, and approver identity or verifiable system principal when organizational identity integration is enabled.  
Verification: Approval-record inspection and tamper scenarios.  
Acceptance: An approval is bound to the exact artifact state it authorizes.

**REQ-GOV-006 — No private reasoning requirement**  
Priority: Must  
The harness shall require structured decisions, evidence, and rationale summaries and shall not require private human or model chain-of-thought.  
Verification: Template and logging inspection.  
Acceptance: Audits can evaluate inputs, decisions, outputs, and evidence without hidden reasoning traces.

### 8.8 Provenance, audit, and change management

**REQ-AUD-001 — Artifact provenance**  
Priority: Must  
The harness shall record artifact identifier, schema version, revision, authorship or system principal, timestamps, active profile, source references, and approval state.  
Verification: Schema validation.  
Acceptance: Each authoritative artifact has sufficient metadata to establish origin and applicable contract.

**REQ-AUD-002 — Evidence integrity**  
Priority: Must  
The harness shall store or reference verification evidence with its producer, timestamp, task and requirement links, result, and integrity identifier where supported.  
Verification: Evidence schema and tamper-detection tests.  
Acceptance: Reviewers can determine what was verified, by whom or what, against which revision, and with what result.

**REQ-AUD-003 — Versioned framework releases**  
Priority: Must  
The harness shall version its contracts, templates, validators, profiles, and migration guidance using a documented compatibility policy.  
Verification: Release-package inspection and upgrade tests.  
Acceptance: A consuming repository can identify its harness version and whether an upgrade is breaking.

**REQ-AUD-004 — Adoption telemetry**  
Priority: Should  
Where organization policy permits aggregated telemetry, the harness shall report adoption, validation, gate-time, exception, and outcome metrics without collecting unnecessary specification content.  
Verification: Data-minimization review and metric tests.  
Acceptance: Metric definitions and collection boundaries are documented and configurable.

## 9. Quality Attributes

| Attribute | Initial requirement |
|---|---|
| Portability | Core artifacts and local validators operate without dependence on a single hosted vendor. |
| Determinism | Identical artifact input and harness version produce identical core validation results. |
| Usability | A pilot team can complete the standard path using documented templates and commands. |
| Extensibility | Organization and domain rules are added through versioned contracts rather than forks of core logic where practical. |
| Auditability | Approvals, exceptions, evidence, and artifact revisions can be reconstructed from durable records. |
| Reliability | Validator failures are fail-visible; required checks do not silently degrade to success. |
| Maintainability | Core contracts are small, documented, tested, and versioned independently from adapters. |
| Accessibility | Human-facing documentation and interfaces follow the organization's approved accessibility standard when one is selected. |
| Performance | Target thresholds for local validation and CI feedback shall be established after pilot baseline measurement. |

## 10. Data and Provenance Minimums

The core metadata model shall support:

- change/specification ID and title;
- artifact type, schema version, revision, and content digest;
- lifecycle stage and status;
- active profile and framework version;
- actor or system principal and role;
- timestamps;
- linked requirement, design, task, evidence, decision, exception, and release identifiers;
- source references and repository revision;
- approval and invalidation records;
- verification result and evidence location; and
- configured classification labels without embedding prohibited content.

Retention duration, residency, identity provider, approved evidence stores, and classification taxonomy remain organization-owned decisions.

## 11. User Stories

- As a requester, I want a guided intake so that teams understand the outcome and risk before authoring a solution.
- As a product reviewer, I want testable requirements and explicit non-goals so that I can approve intent rather than infer it from code.
- As a technical owner, I want complete requirement coverage so that architecture choices can be reviewed against known needs.
- As an implementer, I want bounded dependency-aware tasks so that I can execute without inventing material decisions.
- As a verifier, I want linked acceptance criteria and evidence so that completion is objective and reproducible.
- As a governance reviewer, I want risk-triggered gates and expiring exceptions so that oversight is proportional and visible.
- As a harness maintainer, I want versioned profiles and adapters so that teams can adopt the framework without bespoke forks.
- As an auditor, I want artifact-bound approvals and provenance so that I can reconstruct what was authorized and delivered.
- As an agent operator, I want explicit authority and evidence rules so that automation is useful without silently widening scope.

## 12. Validation and Release Gates

### 12.1 Artifact gates

1. **Requirements gate:** schema and lint pass; blocking questions resolved or explicitly deferred by authorized governance; scope and must-have behavior approved.
2. **Design gate:** requirements remain approved; all must-have requirements are covered; architectural and governance decisions are approved; design validation passes.
3. **Task-plan gate:** design remains approved; tasks are bounded and fully traced; dependency graph is valid; governance checkpoints are present; task validation passes.
4. **Execution gate:** task plan remains approved; executor authority and environment are confirmed.
5. **Release gate:** required tasks and verification pass; requirement coverage is complete; exceptions are current; required human approvals are recorded.

### 12.2 Framework release gates

A harness version shall not be recommended for organization-wide use until:

- core contracts and compatibility policy are approved;
- reference templates and validators pass automated tests;
- threat modeling and applicable governance review are complete;
- at least one low-risk and one representative higher-control pilot are evaluated;
- migration and rollback guidance exist; and
- ownership, support, change control, and exception processes are assigned.

## 13. Decisions and Open Questions

### 13.1 Provisional decisions

| ID | Decision | Owner | Status |
|---|---|---|---|
| DEC-001 | Use plain-text, version-controlled normative artifacts with machine-readable metadata. | TBD | Proposed |
| DEC-002 | Separate a small core contract from profiles, adapters, and domain extensions. | TBD | Proposed |
| DEC-003 | Require three independent approvals: requirements, design, and task plan. | TBD | Proposed |
| DEC-004 | Treat human and agent contributors under equivalent authority and evidence rules. | TBD | Proposed |

### 13.2 Open questions

| ID | Question | Owner | Blocking? | Blocks |
|---|---|---|---|---|
| OQ-001 | Who owns the harness and has authority to approve core contract changes? | Organization sponsor | Yes | Design governance model |
| OQ-002 | Which teams and change types are in the first pilot? | Program owner | Yes | Pilot design and success targets |
| OQ-003 | What risk classification and governance triggers already exist? | Security/privacy/legal/compliance owners | Yes | Profile and gate design |
| OQ-004 | Which source-control, CI, issue-tracking, identity, policy, and evidence systems require initial adapters? | Platform engineering | Yes | v1 integration design |
| OQ-005 | Which artifacts must live in each product repository versus a central system of record? | Architecture/governance | Yes | Persistence and trust model |
| OQ-006 | What approval authority, separation-of-duties, retention, and residency policies apply? | Governance owners | Yes | Approval and audit design |
| OQ-007 | What measurable pilot targets define adoption success? | Program owner | No | Organization-wide rollout gate |
| OQ-008 | What constitutes a trivial, standard, high-risk, and emergency change? | Governance owners | Yes | Profile semantics |
| OQ-009 | Which implementation environments and agent runtimes must the reference harness support? | Engineering/platform owners | No | Adapter priorities |

## 14. Glossary

| Term | Meaning |
|---|---|
| SDD | Specification-Driven Development; delivery in which approved, testable specifications govern design, planning, implementation, and verification. |
| Harness | The contracts, templates, validators, workflows, profiles, adapters, evidence conventions, and governance that operationalize SDD. |
| Artifact | A versioned normative document or machine-readable record in the SDD lifecycle. |
| Gate | A controlled transition requiring defined evidence and explicit authority. |
| Profile | A versioned configuration that applies controls according to risk or delivery context. |
| Adapter | An integration between the core harness and an external tool or runtime. |
| Extension | A domain-specific addition implemented through a governed contract. |
| Evidence | A durable result or reference demonstrating that specified verification occurred. |
| Provenance | Metadata establishing the origin, revision, actor, and context of an artifact or result. |
| Material change | A change affecting scope, behavior, architecture, data boundaries, controls, dependencies, or release gates. |
| System principal | A verifiable non-human identity acting within granted authority. |
| Correctness property | A testable invariant that the design and implementation must preserve. |

## 15. Assumptions, Dependencies, and Change Control

### 15.1 Assumptions

- The organization uses version control for software delivery.
- Teams can adopt a common minimum artifact contract while retaining implementation autonomy.
- Existing organizational policies remain authoritative; the harness references and enforces configured policy but does not invent it.
- The first release will prioritize a repository-native workflow and deterministic local/CI validation.
- Human approval remains mandatory where organizational policy or material risk requires accountable judgment.

### 15.2 Dependencies

- Named executive/program sponsorship and framework ownership.
- Access to existing engineering, security, privacy, legal, compliance, accessibility, records, and release policies.
- Selection of pilot teams and representative change types.
- Platform support for initial source-control, CI, identity, and evidence integrations.
- Maintained schemas, validators, documentation, examples, and migration support.

### 15.3 Change control

Material edits return this document to draft, increment its version according to the adopted compatibility policy, and invalidate affected downstream approvals. Editorial edits may retain approval but shall be recorded. No downstream `DESIGN.md` shall be created until this requirements document is explicitly approved.
