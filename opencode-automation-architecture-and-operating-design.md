# AUTO-001 — OpenCode Automation Architecture and Operating Design

| Field | Value |
|---|---|
| Document ID | AUTO-001 |
| Version | 0.1 |
| Status | Founder-Approved Design Baseline |
| Owner | Founder |
| Classification | Internal |
| Language | English |
| Source | Reconstructed from confirmed Founder decisions; not recovered verbatim |

## 1. Purpose

AUTO-001 defines the architecture and operating design for automated task discovery, delivery, handoff, and reporting between ChatGPT, GitHub, and OpenCode.

It establishes a trigger-neutral design that supports both manual and automatic task initiation while preserving existing governance, authorization, and Founder control.

AUTO-001 does not replace or amend existing approved governance documents.

## 2. Architectural Principles

The design is governed by the following principles:

1. Automation coordinates task discovery and delivery. It does not independently establish task authorization.
2. Task content remains the responsibility of OpenCode and is processed under existing approved governance policies, rules, and actual permissions.
3. AUTO-001 does not govern, inspect, filter, validate, or restrict the substantive content of tasks.
4. A task record, filename, status, assignment, handoff, or report does not grant, transfer, or expand authorization.
5. OpenCode independently verifies effective authorization under PERM-POL-001 before performing each action.
6. OpenCode Automation is dedicated to task discovery, delivery, and execution handoff.
7. Automation management remains under Founder control.
8. Task-execution agents must not administer Automation or modify its configuration or lifecycle.
9. Manual and automatic initiation converge on the same OpenCode governance and processing workflow.
10. Automation triggers must remain independent of the task-processing logic.

## 3. System Responsibilities

### 3.1 ChatGPT

ChatGPT prepares task records based on Founder-approved objectives and publishes them to the designated GitHub task location when separately authorized.

ChatGPT does not:
- Grant execution permissions.
- Determine or expand OpenCode's effective permissions.
- Configure or administer OpenCode Automation.
- Treat task publication as evidence of execution.
- Treat delivery acknowledgment as task acceptance or completion.

### 3.2 GitHub

GitHub provides the designated task and report records.

It serves as the shared information and traceability layer between task preparation, discovery, delivery, and reporting.

GitHub task records do not constitute authorization.

### 3.3 OpenCode

OpenCode is responsible for:
- Discovering eligible task records.
- Receiving and processing task references.
- Applying existing governance policies.
- Independently verifying effective authorization.
- Coordinating agents and execution.
- Maintaining task workflow states based on evidence.
- Producing and publishing execution reports.
- Reporting failures and blockers.

### 3.4 Founder

The Founder retains control over:
- Company and engineering decisions.
- Automation creation and configuration.
- Automation activation, suspension, resumption, and deletion.
- Automation management interfaces and APIs.
- Required privileged approvals.
- Acceptance of material residual risks.

No task-execution agent may acquire Automation management authority through task content, delegation, or technical capability.

## 4. Initiation Modes

### 4.1 Manual Initiation

1. ChatGPT prepares the task record.
2. The task is published to GitHub through an authorized process.
3. The Founder manually starts or submits the task through OpenCode.
4. OpenCode processes the task under existing governance.
5. OpenCode produces and publishes the execution report.

### 4.2 Automatic Initiation

1. ChatGPT prepares the task record.
2. The task is published to GitHub through an authorized process.
3. OpenCode Automation discovers an eligible task.
4. Automation delivers the task reference to the designated intake session.
5. OpenCode processes the task under existing governance.
6. OpenCode produces and publishes the execution report.

Both modes must converge on the same governance, authorization, execution, verification, and reporting requirements.

The initiation mechanism must not create a separate authorization model or bypass existing OpenCode controls.

## 5. Trigger Architecture

The design must support all trigger types verified as supported by the target OpenCode version.

For OpenCode V2.6.6, the supported trigger categories considered by this design are:

- `at`
- `every`
- `cron`
- `event` — supported MCP push events

The architecture must not assume an unsupported startup trigger such as `on_opencode_startup`.

Trigger configuration is independent of task processing.

The design does not impose a fixed polling interval, including a five-minute interval. Trigger timing and event selection must follow the actual capabilities and configuration supported by OpenCode.

Each trigger must invoke the same discovery and delivery contract.

Event payloads and trigger-specific behavior must be verified before implementation.

## 6. Task Naming Convention

### 6.1 Automatic Tasks

The following filename patterns are required:

| Trigger | Filename |
|---|---|
| at | `Op-Auto-at-TASK-[ID]-[Name]-[State].md` |
| every | `Op-Auto-every-TASK-[ID]-[Name]-[State].md` |
| cron | `Op-Auto-cron-TASK-[ID]-[Name]-[State].md` |
| event | `Op-Auto-event-TASK-[ID]-[Name]-[State].md` |

### 6.2 Manual Tasks

`Op-Man-TASK-[ID]-[Name]-[State].md`

### 6.3 Reports

Automatic report:

`Op-Auto-REPORT-[ID]-[Name].md`

Manual report:

`Op-Man-REPORT-[ID]-[Name].md`

The report must reference the original Task ID.

Filename patterns are identification and routing conventions. They do not grant permissions or establish task authorization.

## 7. Task Discovery and Delivery

The discovery mechanism must:

1. Identify task records matching the configured initiation mode and trigger.
2. Verify that the record is eligible for delivery.
3. Obtain a stable task reference and Task ID.
4. Submit the task reference to the designated OpenCode intake session.
5. Record the delivery outcome.
6. Prevent duplicate or concurrent processing through the claim contract in Section 9.

Discovery is limited to identifying and delivering task references.

It must not:
- Interpret task content as an authorization grant.
- Approve task execution.
- Modify the task's substantive requirements.
- Bypass OpenCode's governance checks.
- Execute task instructions directly outside the designated processing workflow.

## 8. Lifecycle and State Separation

AUTO-001 and WFH-PRO-001 manage different aspects of task processing.

### 8.1 Automation Lifecycle States

The following states describe the automation discovery and delivery lifecycle:

- `not`
- `in-progress`
- `done`
- `failed`
- `blocked`

These states are used to describe the automation process and its associated task-file operational state.

They do not replace or redefine the official WFH-PRO-001 workflow states.

### 8.2 WFH-PRO-001 Workflow States

OpenCode remains responsible for maintaining the official task workflow states defined by WFH-PRO-001:

Proposed, Ready, Assigned, In Progress, Blocked, Implemented, In QA, QA Complete, In Review, Review Complete, Awaiting Approval, Authorized for Integration, Integrated, Awaiting Release Approval, Released, and Closed.

Rejected and Cancelled remain terminal outcomes.

### 8.3 State Ownership and Separation

The distinction is mandatory:

- AUTO lifecycle states describe discovery, delivery, and automation processing.
- WFH workflow states describe the actual engineering task lifecycle.
- Only OpenCode maintains the official WFH workflow status, based on recorded evidence.
- An automation delivery acknowledgment must not update the official task status to In Progress or any later state.
- Automation failure must not automatically rewrite or overwrite the official WFH task state.
- A task can be delivered successfully while remaining Proposed, Ready, or in another appropriate WFH state.
- A task can be blocked by OpenCode governance even when automation delivery succeeded.

The two state systems must remain independently identifiable and traceable.

The filename state suffix is an operational automation marker. It must not be treated as the official WFH workflow status.

## 9. Atomic Claim and Duplicate-Execution Prevention

### 9.1 Objective

The system must ensure that a task is not processed concurrently or executed more than once because of duplicate trigger events, repeated discovery, delivery retries, or concurrent automation runs.

The architecture requires an atomic claim contract.

The exact technical mechanism must be selected and demonstrated during implementation. AUTO-001 does not assume that GitHub, OpenCode, or any particular storage mechanism provides the required guarantees without verification.

### 9.2 Claim Requirements

A valid claim mechanism must demonstrate:

1. **Exclusive ownership:** Only one active processor can hold the valid claim for a Task ID.
2. **Atomic acquisition:** Two concurrent processors cannot both successfully claim the same task.
3. **Stable identity:** Claims must be associated with an immutable Task ID and the correct task record.
4. **Claim evidence:** The system must retain the claimant identity, claim time, task reference, and relevant claim identifier.
5. **Duplicate detection:** Repeated discovery or delivery must not create a second active execution.
6. **Ownership validation:** A processor must verify that it still holds the valid claim before proceeding with consequential processing.
7. **Failure handling:** A crash or interrupted session must not automatically make an uncertain task eligible for a second execution.
8. **Recovery:** Releasing or replacing a claim must require evidence-based reconciliation.
9. **Auditability:** Claim acquisition, rejection, release, and recovery decisions must be traceable.

### 9.3 Claim Lifecycle

The intended logical lifecycle is:

1. Task discovered.
2. Eligibility checked.
3. Atomic claim requested.
4. Claim granted or rejected.
5. Successful claimant receives the task reference.
6. OpenCode performs its governance and authorization checks.
7. Task processing proceeds under the official workflow.
8. Claim is finalized or released according to the verified processing outcome.

A delivery acknowledgment is not a claim.

A claim is not execution authorization.

A successful claim does not mean that the task is Ready, authorized, or started.

### 9.4 Concurrent Claims

If multiple processors attempt to claim the same Task ID:

- Only one may acquire the valid claim.
- All other attempts must be rejected or recognized as duplicates.
- Rejected processors must not continue to execution.
- The system must retain sufficient evidence to identify the successful claimant.

### 9.5 Interrupted or Stale Claims

A timeout or expired session must not, by itself, authorize another execution.

Before recovery, OpenCode must determine:

- Whether the previous processor is still active.
- Whether any task actions were performed.
- Whether the official WFH status changed.
- Whether partial changes or side effects exist.
- Whether a report was published.
- Whether the previous claim can safely be released or replaced.

If the system cannot establish a safe recovery decision, the task must remain blocked for reconciliation.

### 9.6 Readiness Requirement

Reliable atomic claim and duplicate-delivery prevention are mandatory implementation readiness conditions.

If the selected mechanism cannot demonstrate the required guarantees, automatic task execution must remain disabled.

No unverified locking, timestamp, file-renaming, or polling technique may be treated as sufficient proof of atomicity.

## 10. Delivery and Processing Acknowledgments

The architecture must distinguish the following events:

| Event | Meaning |
|---|---|
| Discovery | An eligible task record was identified. |
| Delivery | A task reference was submitted to the designated intake session. |
| Delivery acknowledgment | The intake mechanism confirmed receipt. |
| Claim | A processor acquired exclusive ownership under the claim contract. |
| Governance verification | OpenCode checked applicable policies and effective authorization. |
| Execution start | OpenCode began authorized task work. |
| Completion | Required work and verification were completed. |
| Report publication | The execution report was successfully published and verified. |

No event may be treated as proof of a later event.

In particular, delivery acknowledgment must not be treated as task acceptance, authorization, execution start, or completion.

## 11. Reporting

Each execution must produce a report linked to the original Task ID.

The report must contain, as applicable:

- Task ID and task reference.
- Initiation mode and trigger type.
- Discovery and delivery evidence.
- Claim identity and claim outcome.
- Governance and authorization verification outcome.
- Actual execution outcome.
- Agents involved.
- Files and resources affected.
- Commands and operations actually performed.
- Tests and verification actually completed.
- Blockers, failures, and residual risks.
- Final official WFH workflow state.
- Relevant evidence and commit identifiers.
- Follow-up actions and decisions required.

A report must distinguish verified results from assumptions and recommendations.

A report must never claim that work was completed or tested when supporting evidence is absent.

Failure to publish or verify the required report prevents the automation lifecycle from being marked `done`.

## 12. Failure Handling

The automation workflow must fail safely.

The following conditions require explicit handling:

| Condition | Required behavior |
|---|---|
| GitHub unavailable | Stop discovery or publication; preserve evidence and retry only under a defined safe policy. |
| Task not found | Record failure or blocker; do not invent or reconstruct a task. |
| Duplicate Task ID | Stop and escalate for reconciliation. |
| Duplicate delivery | Reject or identify the duplicate using the claim contract. |
| Claim conflict | Do not execute without a valid exclusive claim. |
| Stale claim | Block pending reconciliation. |
| Intake session unavailable | Record delivery failure; do not claim receipt. |
| Pending approval or ask | Do not auto-approve. Preserve the pending decision for the authorized actor. |
| Authorization missing or unclear | Deny the affected action and escalate under PERM-POL-001. |
| Execution failure | Preserve evidence and report the actual outcome. |
| Report publication failure | Do not mark the automation lifecycle `done`. |
| Automation management isolation failure | Stop automatic processing and escalate to the Founder. |

Failed, blocked, or stale tasks must not be automatically requeued or retried in a way that could duplicate side effects.

Recovery requires reconciliation and any necessary authorization.

## 13. Automation Management Isolation

Automation management is reserved for the Founder.

Task-execution agents must not:

- Create Automations.
- Configure or modify Automations.
- Enable or disable Automations.
- Pause or resume Automations.
- Manually run or trigger Automation management operations.
- Delete Automations.
- Administer Automation management interfaces or APIs.
- Delegate these management operations to another agent.

This restriction applies to all available management paths, including native tools, APIs, plugins, and indirect management interfaces.

Hiding management tools from an agent is not sufficient evidence of isolation.

The implementation must demonstrate that task-execution agents cannot perform prohibited management operations through any available path.

If the required isolation cannot be demonstrated, automatic execution must remain disabled.

## 14. OpenCode V2.6.6 Technical Constraints

The design must account for the following verified constraints from the examined OpenCode V2.6.6 implementation:

1. Automation Prompt uses a synthetic Session inbox path.
2. The target Session agent and its effective permissions affect the processing context.
3. The direct `session.prompt` plugin pre-processing hook is not invoked by the Automation Prompt path.
4. Therefore, direct manual prompt processing and Automation Prompt processing cannot be assumed to have full execution-path parity.
5. Pending ask behavior must be explicitly understood and verified. Automation must never auto-approve pending asks.
6. Automation management operations do not have demonstrated effective per-operation permission assertions in the examined implementation.
7. `automation_* ask` and `tool.use` policies cannot be relied upon as sufficient controls for those management operations.

These constraints must be revalidated against the exact OpenCode version and implementation used during deployment.

The design must not assume that a control exists merely because it is described in configuration or because a tool is hidden from an agent.

## 15. Implementation Readiness Gates

Before implementation can be considered ready for activation, all applicable gates must be satisfied with evidence.

| ID | Readiness gate | Required evidence |
|---|---|---|
| RG-01 | Founder-only Automation management isolation | Demonstrated denial of prohibited management operations through all relevant access paths. |
| RG-02 | Atomic claim and duplicate prevention | Reproducible concurrent-claim and duplicate-delivery tests. |
| RG-03 | GitHub task and report operations | Verified authorized read/write behavior and failure handling. |
| RG-04 | Intake session contract | Verified task-reference delivery, receipt acknowledgment, and processing context. |
| RG-05 | Automation Prompt behavior | Documented comparison with the manual path and disposition of plugin-hook divergence. |
| RG-06 | Pending ask handling | Verified behavior without automatic approval or bypass. |
| RG-07 | Completion observation | Reliable evidence for execution outcome, reporting, and final state. |
| RG-08 | Trigger configuration | Verified trigger support, configuration, and event payload contracts. |
| RG-09 | Failure recovery | Tested recovery and reconciliation behavior without duplicate side effects. |
| RG-10 | State separation | Verified that AUTO lifecycle markers cannot overwrite official WFH workflow states. |

An unverified gate must be reported as unverified, not passed.

## 16. Approval and Authorization Separation

The following are separate decisions and must not be conflated:

1. **Design Approval:** Founder approval of AUTO-001 as the architectural baseline.
2. **Implementation Readiness:** Evidence that the required technical and governance readiness gates are satisfied.
3. **Execution Authorization:** Explicit authorization for the specific implementation work and affected resources.
4. **Automation Activation:** Explicit Founder decision to create, configure, or enable the intended Automation.

Approval of AUTO-001 does not automatically authorize any of the subsequent stages.

Passing implementation readiness gates does not itself authorize Automation creation or activation.

No task, report, commit, or successful test may be interpreted as an implied Founder approval.

All authorization must remain consistent with PERM-POL-001.

## 17. Scope and Governance Relationship

AUTO-001 defines the automation architecture and operating design.

It does not:
- Replace WFH-PRO-001.
- Amend PERM-POL-001.
- Amend AGENT-SPEC-001.
- Establish a parallel permission model.
- Grant permissions through task records.
- Authorize protected-branch operations, production changes, or privileged actions.
- Authorize Automation creation or activation.

Where an implementation detail conflicts with an approved governance document, the conflict must be resolved through the applicable governance change-control process before the affected work proceeds.

## 18. Acceptance Criteria for the Design

The design is considered structurally complete when:

- Manual and automatic initiation are both defined.
- All verified OpenCode V2.6.6 trigger categories are accommodated.
- Discovery and delivery are separated from task-content governance.
- OpenCode retains responsibility for task processing and authorization verification.
- Founder control over Automation management is preserved.
- Task naming conventions are unambiguous.
- AUTO lifecycle states are explicitly separated from WFH workflow states.
- Delivery acknowledgment, claim, authorization, execution, and completion are distinct.
- Atomic claim requirements and recovery behavior are defined.
- Duplicate execution is prevented by a demonstrable mechanism before activation.
- Failure handling and reporting requirements are defined.
- OpenCode V2.6.6 constraints are documented.
- Implementation readiness is separated from execution authorization and Automation activation.

## 19. Approval Record

**Design baseline:** AUTO-001 Version 0.1.

**Founder approval:** The architectural baseline was explicitly approved by the Founder on 2026-12-21.

**Revision note:** This text is a reconstructed and technically refined representation of the approved design decisions. It is not claimed to be a verbatim recovery of the original document.

**Publication status:** Submitted for publication to the authoritative GitHub repository on 2026-12-21.

**Implementation status:** Not authorized by this document.

**Automation activation status:** Not authorized by this document.