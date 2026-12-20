# AUTO-001 — OpenCode GitHub Task Automation Design

| Field | Value |
|---|---|
| Document ID | AUTO-001 |
| Version | 0.1 |
| Status | Approved — Founder-approved implementation baseline |
| Owner | Founder |
| Prepared by | ChatGPT |
| Target | OpenCode Automation and the existing governance repository communication channel |
| Source baseline | `main` at `632b5117e77c0732e9dbf61a92941bcd79e99399` |
| Approval record | `communication/decisions/DECISION-20261221-001-approve-auto-001.md` |
| Classification | Internal |
| Language | English |

## 1. Purpose

Define a small, auditable polling-based mechanism for OpenCode to discover, claim, execute, and report explicitly authorized automatic tasks stored in the existing GitHub communication channel.

This document is a design proposal. It does not create an automation, grant execution permission, authorize a task, or amend approved governance policy.

## 2. Goals

- Discover eligible automatic tasks from the authoritative `main` branch.
- Never automatically pick up manual tasks.
- Validate authorization and task completeness before execution.
- Prevent two workers from successfully claiming the same task.
- Keep task state and execution evidence in GitHub.
- Publish a report and verify it before marking a task complete.
- Fail closed when authority, state, or repository consistency is uncertain.

## 3. Non-Goals

- No second repository, external scheduler, webhook service, or MCP Push dependency.
- No live synchronization guarantee.
- No automatic approval of Founder-reserved actions.
- No automatic retry of failed or blocked tasks.
- No automatic recovery or re-execution of stale in-progress tasks.
- No production, destructive, permission, security-control, protected-branch, merge, or release actions without the required task-specific Founder approval.
- No changes to application repositories unless the individual task explicitly identifies and authorizes them.

## 4. Components and Responsibilities

### 4.1 GitHub communication channel

The existing repository remains the source of truth:

`ibbmeintersos-sudo/ai-native-engineering-governance`, branch `main`.

- Tasks are stored under `communication/tasks/`.
- Reports are stored under `communication/reports/`.
- Git commit history is the audit trail.
- OpenCode must fetch the current branch head before every state-changing operation.

### 4.2 OpenCode Automation

One scheduled Automation is proposed, using the `every` trigger and a `code` action.

- Proposed initial interval: 5 minutes; this is a configuration proposal, not an approved operational setting.
- It must run only while the relevant OpenCode service/process is available.
- It must inspect the channel and process no more than one eligible task per cycle.
- It must not assume that scheduled runs cannot overlap. Runtime overlap behavior must be verified; if overlap is possible, a repository-backed worker lock or equivalent single-worker guard is required before execution is enabled.

### 4.3 Task executor

The Automation is responsible for discovery and orchestration. Actual task work must be handed to the appropriate OpenCode session/agent using the task's explicit scope and permission ceiling. The automation must not widen permissions or treat its technical capability as authorization.

## 5. File Naming Convention

### 5.1 Task files

`Op-Auto-TASK-[ID]-[Name]-[State].md`

`Op-Man-TASK-[ID]-[Name]-[State].md`

Allowed states:

- `not`
- `in-progress`
- `done`
- `failed`
- `blocked`

Examples:

- `Op-Auto-TASK-20261221-001-discovery-test-not.md`
- `Op-Man-TASK-20261221-002-manual-review-not.md`

The ID is globally unique within the channel and must never be reused. The descriptive name uses lowercase kebab-case.

### 5.2 Report files

`Op-Auto-REPORT-[ID]-[Name].md`

`Op-Man-REPORT-[ID]-[Name].md`

The report retains the task type, ID, and descriptive name. It does not include a state suffix.

### 5.3 Selection rules

- Automation may select only files matching `Op-Auto-TASK-*-not.md`.
- Files beginning `Op-Man-TASK-` are never selected by the scheduled Automation.
- Files in any state other than `not` are never selected as new work.
- Existing task IDs and report paths must be checked before processing.
- A duplicate ID, conflicting state file, or pre-existing report path is a blocker; do not overwrite or guess.

## 6. Task Record and Authorization Gate

Every automatic task must include, at minimum:

- Unique task ID, objective, sender, recipient, creation date, and related records.
- Exact target repository, branch, and environment.
- Scope, exclusions, and exact artifacts/resources permitted to change.
- Allowed and prohibited actions and commands.
- Permission ceiling.
- Explicit authorization identifying actor, action, resource, environment, scope, validity/expiry, conditions, and traceable Founder approval evidence where required by PERM-POL-001.
- Dependencies, assumptions, uncertainties, and material risks.
- Acceptance criteria and required verification evidence.
- Stop conditions and escalation route.

The `Op-Auto` prefix means eligible for automatic discovery only. It is not an authorization grant. A ChatGPT-authored task, task status, commit, or tool capability cannot substitute for Founder approval.

If any required field or approval is absent, ambiguous, expired, or inconsistent, do not execute. Mark the task `blocked` only if the state transition can be safely committed; otherwise report the blocker without changing the task.

## 7. Discovery and Claim Protocol

For each polling cycle:

1. Read the current `main` head SHA.
2. Read the channel operating instructions and enumerate task files from that exact repository state.
3. Select at most one eligible `Op-Auto-TASK-*-not.md` file using a deterministic ordering, such as oldest creation date then task ID.
4. Read and validate the complete task record and authorization.
5. Check that no conflicting task state file or report already exists for the ID.
6. Prepare a new Git commit whose parent is the exact `main` SHA read in step 1. The commit changes the task filename from `not` to `in-progress` and records claim metadata in the task content: claimant, claim timestamp, and a unique run/claim identifier.
7. Update `refs/heads/main` using a compare-and-swap/force-with-lease operation with the previously read SHA as `expected_sha`. The new commit must be a direct child of that expected SHA; force must never be used to rewrite or discard unrelated history.
8. If the conditional ref update is rejected, do not execute. Re-read `main` and reassess from the new state.
9. Execute only after the successful claim commit is confirmed by reading the current branch and claimed task back from GitHub.

The claim operation must be tested against concurrent attempts. A simple delete-plus-create or an unconditional Contents API update is not an acceptable claim lock.

If GitHub's conditional update behavior cannot be demonstrated in the actual integration, execution must remain disabled.

## 8. Execution Protocol

After a successful claim:

1. Reconfirm the task's authorization and target before dispatching work.
2. Perform a proportionate impact assessment and execution plan as required by WFH-PRO-001.
3. Compare the plan with the task's scope, exclusions, permissions, and acceptance criteria.
4. Stop and mark `blocked` if a required approval is missing or a material scope/risk change is found.
5. Execute only within the task's explicit authorization.
6. Record actual commands, changed files, tests, results, deviations, limitations, and evidence.
7. Do not claim success for unexecuted tests or unverified outcomes.

The automation must not automatically retry a task marked `failed` or `blocked`. A new attempt requires an explicit, traceable decision and a controlled state reset/reissue.

## 9. Completion and Reporting

A task may move to `done` only after all of the following are true:

- Authorized work has completed.
- Required verification has been performed and evidence recorded.
- The corresponding report has been committed under `communication/reports/`.
- The report has been read back from GitHub and its contents/path verified.
- The task state update has been committed and verified.

The report must include task ID, automation/manual type, target, source and result commit identifiers, scope performed/not performed, files changed, commands and tests actually run, evidence, blockers, limitations, residual risks, acceptance results, and approvals still required.

If execution fails, publish an evidence-based report where possible and transition to `failed`. If approval or information is required, transition to `blocked`. Never mark `done` merely because a command returned success or a report write was attempted.

## 10. Failure, Interruption, and Recovery

- GitHub unavailable or authentication failure: stop; do not execute from stale state.
- Conditional claim rejected: re-read and reassess; do not execute the unclaimed task.
- Report publication/read-back failure: do not mark `done`.
- Conflicting state or duplicate ID: stop and report.
- Automation interruption after claim: leave the task `in-progress`; do not automatically requeue it.
- Stale `in-progress` task: require Founder-directed/manual reconciliation after checking GitHub history and execution evidence. Do not assume no work occurred.
- Unexpected scope, permission, security, or data-integrity issue: stop the affected action and escalate.

## 11. Operational Controls

- One Automation definition is preferred for the initial implementation.
- Process at most one task per cycle.
- Verify runtime scheduling and overlap semantics before enabling execution.
- Use a bounded execution timeout and record run outcomes.
- Do not log tokens or secrets.
- Keep commits narrow, preserve history, and never force-push.
- Do not change global OpenCode configuration or agent permissions as part of this design unless separately authorized.
- Provide a simple pause/disable procedure and verify that pausing prevents new task claims.

## 12. Implementation and Test Stages

### Stage A — Discovery-only

- Configure the scheduled Automation in a non-executing discovery mode.
- Confirm it reads the expected repository and branch.
- Confirm it selects only Auto tasks in `not` state.
- Confirm Manual, in-progress, done, failed, and blocked tasks are ignored.
- Publish a discovery report.
- Do not claim or execute tasks.

### Stage B — Claim-only

- Test conditional claim creation without dispatching task execution.
- Test two concurrent claim attempts against the same task.
- Demonstrate that exactly one claim succeeds and the rejected attempt does not execute.
- Test branch movement during claim and verify safe retry behavior.
- Test duplicate IDs, existing reports, and conflicting state files.

### Stage C — Controlled end-to-end execution

- Use a dedicated, low-risk test task with explicit Founder authorization.
- Verify discovery, claim, execution, report publication/read-back, and final state transition.
- Verify a subsequent polling cycle does not reprocess the completed task.
- Test failure, blocked, and interruption behavior.
- Do not broaden the automation's task scope based on this test.

Each stage requires an evidence-based report. Passing one stage does not automatically authorize the next stage.

## 13. Acceptance Criteria

The design is implementable only when:

1. Manual tasks are never selected by Automation.
2. Only Auto tasks in `not` state are eligible.
3. Missing, ambiguous, or expired authorization blocks execution.
4. Concurrent claim attempts cannot both claim the same task.
5. Execution cannot start before a verified successful claim.
6. A task is never marked `done` before report publication and read-back verification.
7. Failed, blocked, and stale in-progress tasks are not automatically retried.
8. All state transitions and outcomes are traceable to GitHub commits and reports.
9. Pausing/disabling Automation prevents new claims.
10. No permission, governance, application, or environment scope is silently expanded.

## 14. Dependencies and Governing References

This design must be implemented consistently with the current approved versions of:

- `PERM-POL-001` — Permission Matrix and Security Policy, Version 0.2.
- `WFH-PRO-001` — Workflow and Handoff Protocol, Version 0.3.
- `AGENT-SPEC-001` — AI Agent Specifications, Version 0.2.
- `communication/README.md`.
- `communication/OPENCODE-CHANNEL.md`.
- `opencode/AGENTS.md`.

The channel operating documents currently describe an asynchronous fetch-on-demand workflow and do not authorize background polling. They must be reconciled and explicitly updated before a scheduled polling Automation is enabled. Any changes to approved governance policies require the separate governance approval process.

## 15. Decisions Required Before Implementation

Founder decisions/approvals are required for:

1. Acceptance of this design as the implementation baseline.
2. Approval of the initial polling interval and operating window.
3. Approval of the exact task classes/actions that may be executed automatically.
4. Approval of any required change to channel operating instructions.
5. Authorization for the discovery-only, claim-only, and controlled execution stages, each within its stated scope.

Until those decisions are recorded, this document remains a proposal and no Automation should be created or enabled on its basis.
