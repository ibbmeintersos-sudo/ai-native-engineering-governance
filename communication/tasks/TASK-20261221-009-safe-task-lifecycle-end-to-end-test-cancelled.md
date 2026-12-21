---
id: TASK-20261221-009
type: task
status: cancelled
created: 2026-12-21
from: ChatGPT
to: OpenCode
execution_mode: manual
---

# TASK-20261221-009 — Safe Task Lifecycle End-to-End Test Before Automation Activation

## Objective

Prepare and execute a controlled, non-production end-to-end test of the GitHub task discovery, claim, OpenCode intake, governance-check, execution, report-publication, and final task-state workflow before any OpenCode Automation is created, enabled, resumed, or triggered.

The test must be independent of TASK-20261221-007. It must use disposable synthetic test data and must not process, modify, or claim any unrelated pending task.

This task is a test and evidence-gathering activity only. It does not authorize Automation creation, configuration, activation, manual triggering, suspension, resumption, or deletion. It does not extend, amend, or rely on EXCEPTION-20261221-001, which is scoped exclusively to TASK-20261221-007.

## Authoritative Baseline and Governing Documents

Use the current `main` branch of:

- Repository: `ibbmeintersos-sudo/ai-native-engineering-governance`
- Task directory: `communication/tasks/`
- Report directory: `communication/reports/`

Read and apply, at minimum:

- `AUTO-001` — `opencode-automation-architecture-and-operating-design.md`, Version 0.1, Founder-Approved Design Baseline.
- `PERM-POL-001` — `permission-matrix-security-policy.md`, Version 0.3, Approved.
- `DECISION-20261221-001` — OpenCode Automation Management Boundary, Founder-Approved.
- `DECISION-20261221-002` — Universal Governance Enforcement and Founder Exceptions, Founder-Approved.
- `EXCEPTION-20261221-001` — read for boundary awareness only; it grants no authority under this task.

Record the exact baseline `main` commit SHA and the document versions/statuses in the report. If the governing baseline has materially changed, reassess scope and stop if authority or requirements conflict.

## Authorization Boundary

1. This task record is not an execution permission grant. OpenCode must verify a separate, explicit Founder instruction to execute this task before performing any write, test execution, or state-changing operation.
2. The permitted test environment is the Founder-designated local, non-production OpenCode environment and the specified GitHub repository only.
3. Permitted repository writes, after the separate execution instruction is verified, are limited to:
   - Creating one uniquely identified synthetic test fixture task in `communication/tasks/`.
   - Applying only the fixture's test lifecycle state transitions.
   - Publishing the single report specified below.
   - Removing the fixture only if cleanup is safe, explicitly covered by the verified Founder instruction, and the complete evidence has already been preserved. Prefer retaining a clearly marked terminal test fixture for auditability.
4. Do not modify TASK-20261221-007, any existing task, any existing report, governance document, policy, decision, exception, permission, credential, repository setting, or branch protection.
5. Do not access production systems, production data, unrelated repositories, or unrelated local files.
6. Do not create or modify any OpenCode Automation object or configuration. Do not call Automation create/update/enable/disable/pause/resume/delete/manual-run operations or equivalent APIs.
7. Do not use cron, GitHub Actions, a daemon, or another scheduler as a substitute.
8. Do not expose credentials, tokens, secrets, or sensitive environment values in logs or the report.
9. If any action requires broader permissions, a new exception, or an unapproved resource, stop and report the blocker.

## Safe Test Design

Before execution, provide a short test plan identifying the exact synthetic fixture name, unique Task ID, test-only side effects, cleanup/retention approach, and how the test avoids matching or executing any real pending task.

Use a unique fixture whose contents are harmless and deterministic. It must perform no external side effects and must not modify application code, infrastructure, security settings, user data, or production resources. The fixture should request only a harmless verification action and the publication of its own test report.

The fixture must be distinguishable from real work by an explicit test marker in its content and report. It must not reuse TASK-20261221-007 or any existing task ID.

## Required Test Stages and Evidence

Test the same task-processing contract intended for the future Automation workflow, using a non-activation one-shot harness only if OpenCode can demonstrate that it invokes the same discovery, claim, intake, and processing components. Do not assume that a manual prompt path is equivalent to the Automation Prompt path.

Verify the following stages independently:

1. **Discovery:** The harness identifies only the synthetic eligible fixture from the authoritative `main` branch and records its exact path, Task ID, and content revision.
2. **Eligibility:** Non-matching files, terminal-state files, and unrelated pending tasks are not selected or executed.
3. **Exclusive claim:** The fixture is claimed before processing. Record the claim identifier, actor, timestamp, and resulting repository revision.
4. **Duplicate/concurrency protection:** Reproduce concurrent or repeated discovery/claim attempts against the same fixture. Demonstrate that at most one processor obtains a valid claim and that rejected attempts do not proceed. Do not infer atomicity from file renaming, timestamps, or sequential tests alone.
5. **Intake:** Demonstrate receipt by the designated OpenCode processing context. Record the session/intake evidence and distinguish delivery acknowledgment from claim, authorization, and execution start.
6. **Governance and authorization:** Demonstrate that the actual actor independently checks applicable governance and effective permissions before acting. No task text or handoff may grant permissions. Do not approve pending asks automatically.
7. **Harmless execution:** Execute only the fixture's deterministic, no-external-side-effect verification action. Record actual commands/actions and results.
8. **Report publication:** Publish the fixture's report to the designated reports directory and verify it is readable from the authoritative `main` branch.
9. **Report-first completion:** Demonstrate that the fixture cannot reach its terminal `done` marker before the report is published and verified.
10. **Failure path:** Exercise a safe, controlled failure condition (for example, a test harness validation failure before any consequential action). Demonstrate that the fixture remains non-done and that failure/blocker evidence is retained. Do not induce GitHub outages, corrupt data, or disrupt shared services.
11. **Recovery behavior:** Assess interrupted/stale claim handling. Do not release or reassign a claim unless reconciliation proves no duplicate side effects can occur. If this cannot be safely demonstrated, mark the relevant gate unverified and leave the fixture blocked.
12. **State separation:** Verify that the operational filename marker does not overwrite or impersonate the official WFH-PRO-001 workflow state.
13. **Trigger-path parity:** Determine whether the one-shot harness exercises the exact native Automation Prompt intake path without creating, enabling, or manually triggering an Automation. If it does not, explicitly record the Automation trigger/intake path as untested. A manual-path success must not be represented as proof of Automation-path success.

## Mandatory Stop Conditions

Stop immediately and leave the test fixture in a safe non-done state if:

- The separate Founder execution instruction cannot be verified.
- The exact native processing path cannot be exercised safely without Automation activation.
- Exclusive claim or duplicate prevention cannot be demonstrated.
- The processing actor's effective permissions or governance checks are unclear.
- The test would require Automation management, production access, credential/security changes, governance changes, or scope expansion.
- A report cannot be published and verified.
- Any unexpected side effect or unrelated task selection occurs.

Do not activate or enable any Automation under any circumstances during this task, even if every test stage passes.

## Required Report

Publish an English-language report to:

`communication/reports/REPORT-20261221-009-safe-task-lifecycle-end-to-end-test.md`

The report must include:

- Task ID, separate Founder execution authorization evidence, and baseline `main` SHA.
- Governing document IDs, versions, and approval statuses checked.
- OpenCode version and exact test harness/intake path used.
- Synthetic fixture identity, content revision, and all state transitions.
- Evidence for each test stage, including concurrent-claim attempts and outcomes.
- Commands/actions actually performed and their results.
- GitHub commit SHAs proving fixture claim, report publication, report readability, and terminal state (if achieved).
- Failure-path and recovery evidence.
- Explicit distinction between verified, failed, blocked, and unverified gates.
- Whether the exact native Automation Prompt path was exercised; if not, state that it remains unverified.
- All files/resources changed and confirmation that no Automation object/configuration was created or changed.
- Remaining risks, blockers, and required Founder decisions.

Do not claim success without reproducible evidence. Do not mark the fixture done unless its own report is published and verified on `main`.

## Completion Criteria

This task is complete only when the report is published and verified on `main`, and every stage is classified with evidence. If any mandatory gate cannot be demonstrated safely, report the task as BLOCKED or PARTIALLY VERIFIED and identify the exact missing evidence.

A successful manual harness test does not by itself prove native Automation trigger behavior, close RG-01, satisfy all AUTO-001 readiness gates, authorize TASK-20261221-007, or authorize Automation activation.

No Automation may be created, enabled, resumed, or triggered as part of this task.

## Task Status

Pending separate Founder instruction to execute. Publication of this task does not authorize execution.
