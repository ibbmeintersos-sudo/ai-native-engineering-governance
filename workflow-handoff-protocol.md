# Workflow and Handoff Protocol

| Field | Value |
|---|---|
| Document ID | WFH-PRO-001 |
| Version | 0.4 |
| Status | Proposed |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Define task states, entry/exit criteria, handoffs, and evidence requirements for work coordinated by OpenCode.

## 2. Task States
Use these states: Proposed, Ready, Assigned, In Progress, Blocked, Implemented, In QA, QA Complete, In Review, Review Complete, Awaiting Approval, Authorized for Integration, Integrated, Awaiting Release Approval, Released, and Closed. Rejected and Cancelled are terminal outcomes with a recorded reason.

A state is a report of verified condition, not a forecast. Only OpenCode may maintain workflow status, and it must do so from recorded evidence. Reserved approvals remain with the Founder.

## 3. Required Task Record
Every task must identify task ID, objective/business context, source requirements and versions, scope and exclusions, owner, assigned agent, dependencies, relevant resources and affected environments, expected outputs, acceptance criteria, verification method, risk classification, required approvals, and current status.

The task record describes the requested work and its intended scope. It does not grant, transfer, or expand authorization to access or modify any resource or environment. Authorization must be established independently under PERM-POL-001 and applicable Founder approvals.

## 4. Definition of Ready
A task is Ready only when objective, scope, owner, inputs, acceptance criteria, and dependencies are sufficiently clear. Material ambiguity must be resolved or explicitly recorded with an authorized decision to proceed under uncertainty. Ready status does not constitute authorization to execute.

OpenCode must independently verify the effective authorization required for each proposed action before execution, in accordance with PERM-POL-001 and applicable Founder approvals.

### 4.1 Pre-Execution Impact Assessment and Plan Alignment
Before a task moves to Ready or execution begins, its task record must contain a proportionate impact assessment. OpenCode is responsible for ensuring that the assessment is recorded and sufficiently complete; the technical analysis may be prepared by the designated advisor or task owner.

The assessment must identify, as applicable:

- The intended change, its objective, scope, exclusions, and affected files, components, systems, and environments.
- Artifacts expected to be modified, artifacts requiring inspection only, and relevant upstream/downstream dependencies or cross-document references.
- Potential effects on requirements, architecture, interfaces, security, permissions, data, tests, operations, cost, and schedule.
- Material assumptions, uncertainties, known gaps, risks, and unresolved decisions.
- Acceptance criteria and the evidence or verification needed to demonstrate completion.
- A rollback, recovery, or containment approach where the change could cause material disruption or data/configuration impact.
- Required approvals and any conditions that prohibit or pause execution.

The depth of assessment must be proportionate to the task's risk and scope. A small, isolated, low-risk task may use a concise assessment; a change affecting shared interfaces, security, data, infrastructure, production, or multiple governed artifacts requires explicit dependency and impact analysis. This protocol does not require a separate reviewer or additional agent for every task.

Before execution, OpenCode must compare the proposed execution plan and assigned work against the recorded assessment. The plan must preserve the approved objective, task scope, exclusions, dependencies, acceptance criteria, and required approvals. The task scope and affected-resource descriptions do not grant access or modification authority. OpenCode must verify applicable authorization independently under PERM-POL-001 before each action. Any newly identified affected artifact, material dependency, risk, scope expansion, or changed assumption must be recorded and assessed before the relevant work proceeds. Where the change is material, obtain the required approval before implementation. Do not silently expand scope or treat an execution plan as authorization.

If the assessment is materially incomplete, contradictory, or cannot establish a sufficiently clear scope and identify the applicable authorization requirements, the task must remain Proposed or be marked Blocked until the deficiency is resolved or an authorized decision to proceed under explicitly recorded uncertainty is obtained. This assessment does not replace OpenCode's independent authorization checks.

The assessment and plan-alignment record must be retained with the task evidence so that QA and independent review can verify what was considered before execution and whether the delivered change stayed within that boundary.

## 5. Definition of Implemented
Implementation is complete when the Developer reports the change, affected files, requirement links, commands actually run, test results, migrations/configuration impact, known limitations, and evidence. Implemented does not mean tested, reviewed, integrated, or released.

## 6. QA and Review Gates
QA Complete requires a recorded test report with build/commit, environment, tests executed and not executed, outcomes, defects, coverage gaps, and residual risks. Review Complete requires an independent review outcome and disposition of blocking findings. A QA recommendation or reviewer outcome is not merge authorization.

## 7. Approval and Integration
After QA and review, mark Awaiting Approval where Founder approval is required. Only after the required approval is recorded may OpenCode mark Authorized for Integration and perform or coordinate the specifically authorized integration. Protected-branch merge must follow PERM-POL-001. Verify the resulting commit and integrated tests before marking Integrated.

## 8. Release Gate
Awaiting Release Approval requires release scope, version, commit, QA report, review disposition, defect/risk status, security checks, release notes, deployment plan, monitoring, backup/recovery, rollback or forward-fix plan, and operational owner. Production release occurs only after explicit Founder approval. Record approver, approval reference, deployment actor, environment, time, outcome, and release identifier.

## 9. Handoff Contract
Each handoff includes task ID, sender/receiver, objective, source versions, scope, constraints, deliverables, acceptance criteria, evidence, status, blockers, and next decision. A handoff communicates task information; it does not grant, transfer, or expand authorization. The receiver must independently verify the effective authorization applicable to its actions and acknowledge missing or inconsistent inputs before proceeding.

## 10. Parallel Work
Define file/component ownership, interface contracts, dependencies, integration owner, and conflict strategy before parallel execution. Avoid concurrent edits to the same resource without an explicit coordination plan.

## 11. Blockers and Escalation
Mark Blocked with cause, impact, evidence, options, owner, and decision required. Immediately escalate security concerns, suspected secret exposure, data loss, production impact, authorization mismatch, conflicting authority, or an action requiring Founder approval.

## 12. Change Control and Closure
Assess changes for requirement, architecture, cost, schedule, security, data, test, and dependency impact. Obtain required approval before implementing material scope changes. Close only after acceptance evidence, required approvals, traceability, documentation, and follow-up ownership are recorded.

## 13. Approval
**Status: Proposed revision; pending explicit Founder approval of Version 0.4.**

This proposal does not supersede the currently approved WFH-PRO-001 Version 0.3 until the Founder explicitly approves the exact revision and it is published through the governance change-control process.
