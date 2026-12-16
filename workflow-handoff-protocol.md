# Workflow and Handoff Protocol

| Field | Value |
|---|---|
| Document ID | WFH-PRO-001 |
| Version | 0.2 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Define task states, entry/exit criteria, handoffs, and evidence requirements for work coordinated by OpenCode.

## 2. Task States
Use these states: Proposed, Ready, Assigned, In Progress, Blocked, Implemented, In QA, QA Complete, In Review, Review Complete, Awaiting Approval, Authorized for Integration, Integrated, Awaiting Release Approval, Released, and Closed. Rejected and Cancelled are terminal outcomes with a recorded reason.

A state is a report of verified condition, not a forecast. Only OpenCode may maintain workflow status, and it must do so from recorded evidence. Reserved approvals remain with the Founder.

## 3. Required Task Record
Every task must identify task ID, objective/business context, source requirements and versions, scope and exclusions, owner, assigned agent, dependencies, allowed resources and environments, permission ceiling, expected outputs, acceptance criteria, verification method, risk classification, required approvals, and current status.

## 4. Definition of Ready
A task is Ready only when objective, scope, owner, inputs, acceptance criteria, dependencies, and permission boundary are sufficiently clear. Material ambiguity must be resolved or explicitly recorded with an authorized decision to proceed under uncertainty.

## 5. Definition of Implemented
Implementation is complete when the Developer reports the change, affected files, requirement links, commands actually run, test results, migrations/configuration impact, known limitations, and evidence. Implemented does not mean tested, reviewed, integrated, or released.

## 6. QA and Review Gates
QA Complete requires a recorded test report with build/commit, environment, tests executed and not executed, outcomes, defects, coverage gaps, and residual risks. Review Complete requires an independent review outcome and disposition of blocking findings. A QA recommendation or reviewer outcome is not merge authorization.

## 7. Approval and Integration
After QA and review, mark Awaiting Approval where Founder approval is required. Only after the required approval is recorded may OpenCode mark Authorized for Integration and perform or coordinate the specifically authorized integration. Protected-branch merge must follow PERM-POL-001. Verify the resulting commit and integrated tests before marking Integrated.

## 8. Release Gate
Awaiting Release Approval requires release scope, version, commit, QA report, review disposition, defect/risk status, security checks, release notes, deployment plan, monitoring, backup/recovery, rollback or forward-fix plan, and operational owner. Production release occurs only after explicit Founder approval. Record approver, approval reference, deployment actor, environment, time, outcome, and release identifier.

## 9. Handoff Contract
Each handoff includes task ID, sender/receiver, objective, source versions, scope, constraints, permission boundary, deliverables, acceptance criteria, evidence, status, blockers, and next decision. The receiver acknowledges missing or inconsistent inputs before proceeding.

## 10. Parallel Work
Define file/component ownership, interface contracts, dependencies, integration owner, and conflict strategy before parallel execution. Avoid concurrent edits to the same resource without an explicit coordination plan.

## 11. Blockers and Escalation
Mark Blocked with cause, impact, evidence, options, owner, and decision required. Immediately escalate security concerns, suspected secret exposure, data loss, production impact, permission mismatch, conflicting authority, or an action requiring Founder approval.

## 12. Change Control and Closure
Assess changes for requirement, architecture, cost, schedule, security, data, test, and dependency impact. Obtain required approval before implementing material scope changes. Close only after acceptance evidence, required approvals, traceability, documentation, and follow-up ownership are recorded.

## 13. Approval
**Status: Draft – Under Review and Approval.**
