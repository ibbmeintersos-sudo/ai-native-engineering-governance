# Workflow and Handoff Protocol

| Field | Value |
|---|---|
| Document ID | WFH-PRO-001 |
| Version | 0.1 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Define the standard workflow for assigning, executing, reviewing, and handing off engineering tasks across OpenCode and specialized agents.

## 2. Task Lifecycle
A task follows these states:
1. Proposed
2. Ready
3. Assigned
4. In Progress
5. Blocked (when applicable)
6. Implemented
7. In QA
8. In Review
9. Accepted or Rejected
10. Integrated
11. Closed

A task must not skip required approval or verification gates. State changes must reflect evidence, not optimism.

## 3. Task Definition
Every task should include:
- Unique task ID and concise title.
- Objective and business context.
- Scope and explicit exclusions.
- Linked requirement and architecture references.
- Assigned agent and permission boundary.
- Inputs, dependencies, and constraints.
- Expected deliverables.
- Acceptance criteria and verification method.
- Required approvals and risk classification.

## 4. Definition of Ready
A task is Ready when its objective, scope, owner, inputs, acceptance criteria, and permission boundary are clear enough to begin safely. Material ambiguities and blocking dependencies must be resolved or explicitly accepted by the Founder.

## 5. Definition of Done
A task is Done only when:
- Acceptance criteria are met with evidence.
- Relevant tests have been executed and results recorded.
- Review findings are resolved or explicitly accepted by an authorized person.
- Documentation and traceability are updated.
- No unauthorized scope or permission expansion occurred.
- Required approvals are recorded.

## 6. Standard Handoffs
### Requirements Analyst to Solution Architect
Provide approved or clearly provisional requirements, priorities, constraints, assumptions, acceptance criteria, and unresolved questions.

### Solution Architect to Developer
Provide architecture context, relevant ADRs, component boundaries, interface contracts, data considerations, security requirements, and implementation constraints.

### Developer to QA Engineer
Provide change summary, requirement links, affected components, test instructions, known limitations, migrations, and build/test evidence.

### QA Engineer to Reviewer and Founder
Provide test coverage, execution results, defect status, residual risks, and release recommendation.

### Local Code Reviewer to OpenCode Manager
Provide read-only findings with evidence, severity, impact, and recommended remediation. The reviewer does not modify the code.

## 7. Parallel Work
Parallel tasks require clear file and component ownership, interface agreements, dependency ordering, and integration responsibility. Avoid concurrent edits to the same files unless a coordination plan exists. OpenCode must reconcile conflicts and preserve traceability.

## 8. Blockers and Escalation
Mark a task Blocked when progress depends on missing decisions, access, inputs, external systems, or unresolved defects. Report the blocker, impact, options, owner, and decision needed. Escalate security, data-loss, production, and permission concerns immediately.

## 9. Status Reporting
Reports must distinguish:
- Completed work, supported by evidence.
- Work in progress.
- Tests actually executed and their results.
- Work not performed.
- Assumptions and unresolved questions.
- Risks and required decisions.

## 10. Change Control
A scope change requires impact analysis covering requirements, architecture, cost, schedule, security, tests, and dependencies. Material changes require Founder approval before implementation.

## 11. Approval
**Status: Draft – Under Review and Approval.**
