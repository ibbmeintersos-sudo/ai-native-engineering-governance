# EXCEPTION-20261221-001 — Temporary Automation Management Exception for TASK-20261221-007

| Field | Value |
|---|---|
| Exception ID | EXCEPTION-20261221-001 |
| Status | Founder-approved; time-limited |
| Approver | Founder |
| Related task | TASK-20261221-007 |
| Related controls | DECISION-20261221-001 §1; AUTO-001 §§13, 15, 16 (RG-01) |
| Approval timestamp | 2026-12-21T22:15:38+03:00 |
| Expiry timestamp | 2026-12-23T22:15:38+03:00 |
| Time zone | Asia/Aden (UTC+03:00) |

## 1. Approved Exception

The Founder explicitly authorizes a narrow, temporary exception to the Founder-only Automation-management restriction solely to permit the designated OpenCode execution actor to perform the Automation-management actions required by TASK-20261221-007, despite the current RG-01 FAIL result.

This exception covers only the following actions:
- Create one native OpenCode Automation for the GitHub task-discovery workflow defined in TASK-20261221-007.
- Configure that single Automation using the supported native trigger and the exact task-discovery behavior in the task.
- Enable that single Automation only if all non-waived task requirements and safety prerequisites are met.
- Perform the minimum verification and corrective configuration actions strictly necessary for that same Automation.
- Disable or remove that same Automation if the task is blocked, the exception expires, or the Founder directs it.

## 2. Authorized Actor

- OpenCode Execution Manager and the specifically assigned task-execution agent acting only under TASK-20261221-007.
- No other agent, task, automation, or person receives authority by implication.
- Delegation cannot expand this exception. Any delegated work must remain within the same scope and restrictions.

## 3. Resources and Environment

- Local OpenCode v2.6.6 Automation management interface and the single Automation created for TASK-20261221-007.
- GitHub repository: `ibbmeintersos-sudo/ai-native-engineering-governance`.
- Branch: `main`.
- Task path: `communication/tasks/`.
- Report path: `communication/reports/REPORT-20261221-007-github-task-discovery-automation.md`.
- Environment: the Founder-designated local, non-production OpenCode environment and the specified GitHub repository only.

## 4. Explicit Exclusions

This exception does not authorize:
- Managing, inspecting for modification, or changing any pre-existing or unrelated Automation.
- Creating more than the single Automation required by TASK-20261221-007.
- Changing OpenCode permissions, shared credentials, OS identities, security settings, repository protections, or governance policies.
- Accessing production systems, production data, or unrelated repositories.
- Replacing native OpenCode Automation with cron, GitHub Actions, a daemon, or another scheduler.
- Executing unrelated pending tasks.
- Waiving the task's safe-test prerequisite, concurrency/duplicate-execution requirements, report publication and verification requirements, or any other non-waived acceptance criterion.
- Treating this exception as a permanent role or permission change.

## 5. RG-01 Risk Acceptance and Safeguards

The Founder acknowledges the reported RG-01 failure and accepts, for this task and validity period only, the residual risk that the examined OpenCode environment does not demonstrate a technical Founder-only boundary for Automation-management operations, including the reported shared-credential and same-OS-identity exposure.

Compensating safeguards:
1. Limit all Automation-management actions to the single Automation for TASK-20261221-007.
2. Do not access or alter unrelated Automation objects or settings.
3. Do not expose credentials, tokens, or secrets in task files, prompts, logs, or reports.
4. Keep the Automation disabled if any non-waived safety or acceptance prerequisite is not met.
5. Stop and report immediately on scope expansion, unexpected access, suspected credential exposure, or inability to confine actions to the authorized Automation.
6. Preserve evidence of every management action and the resulting Automation configuration.
7. Disable the task-specific Automation no later than exception expiry unless the Founder separately approves its continued operation and management boundary.

This exception accepts the identified residual risk; it does not represent RG-01 as passed or technically remediated.

## 6. Validity, Expiry, and Revocation

This exception is effective from 2026-12-21T22:15:38+03:00 and expires automatically at 2026-12-23T22:15:38+03:00. It may be revoked earlier by the Founder or upon completion, cancellation, or blocking of TASK-20261221-007.

At expiry or earlier revocation:
- All authority granted by this exception ceases.
- The task-specific Automation must be disabled unless a separate Founder authorization is recorded.
- No further Automation-management action may be taken under this exception.
- OpenCode must publish an evidence-based closure report identifying the final Automation state and any remaining risks.

The exception record must be retained as an audit record. Expiry or revocation ends the authorization; it does not mean deleting the historical approval record.

## 7. Non-Waived Requirements

All other approved governance requirements, effective permission checks, security controls, task constraints, and acceptance criteria remain in force. In particular, this exception does not waive the safe end-to-end test prerequisite or prove duplicate-execution prevention.

## 8. Approval Evidence

The Founder explicitly approved this task-scoped, 48-hour exception in the project conversation on 2026-12-21. This record documents that approval and its limits. It does not create technical capabilities that are unavailable to the authorized actor.

**Approved by Founder.**
