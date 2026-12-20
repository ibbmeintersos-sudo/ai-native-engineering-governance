# Op-Man-TASK-20261221-001 — Configure Stage A Discovery-Only Automation

| Field | Value |
|---|---|
| Task ID | 20261221-001 |
| Type | Manual setup task |
| Status | ready |
| Created | 2026-12-21 |
| From | Founder, via ChatGPT |
| To | OpenCode |
| Related design | AUTO-001, Version 0.1 |
| Related decision | DECISION-20261221-001 |
| Target | OpenCode native Automation and `ibbmeintersos-sudo/ai-native-engineering-governance` |
| Target branch | `main` |
| Permission ceiling | Task-scoped setup/configuration and one bounded GitHub report write; recurring discovery action is read-only |
| Validity | From publication until Stage A completion or Founder revocation; the scheduled discovery remains active until explicitly paused or revoked by the Founder |

## 1. Objective

Create and enable exactly one native OpenCode Automation for Stage A of AUTO-001. The Automation must poll the authoritative governance repository every five minutes and perform discovery only. It must not claim, modify, dispatch, or execute any task.

This task carries the Founder's explicit authorization to create and enable that single five-minute discovery-only Automation. It is a task-scoped exception to the general fetch-on-demand instruction in `opencode/AGENTS.md`; do not modify that global file.

## 2. Explicit Authorization

The Founder has explicitly authorized:

1. Create and enable one OpenCode native Automation.
2. Use the native `every` trigger with a five-minute interval and a `code` action.
3. Configure the action to read the exact repository and branch stated below, and inspect only the specified task directory and filename pattern.
4. Perform one bounded validation of the discovery behavior.
5. Publish exactly one Stage A setup/validation report at the report path specified below, then read it back to verify publication.

The authorization does not extend to any other automation, repository, branch, task class, or action.

## 3. Discovery Scope

Read-only target:

- Repository: `ibbmeintersos-sudo/ai-native-engineering-governance`
- Branch: `main`
- Directory: `communication/tasks/`
- Eligible filename pattern: `Op-Auto-TASK-*-not.md`

For each scheduled run, the Automation may:

- Read the current `main` head and enumerate the specified directory.
- Identify and report the names and IDs of files matching the eligible pattern.
- Ignore all other files and states.

It must ignore:

- Every `Op-Man-*` task.
- Every task whose filename does not end in `-not.md`, including `in-progress`, `done`, `failed`, and `blocked`.
- Files outside `communication/tasks/`.

## 4. Prohibited Actions

The Automation and its recurring action must never:

- Claim or reserve a task.
- Rename, move, create, delete, or modify any task file.
- Write claim metadata or change any task state.
- Dispatch a task to an agent, session, or worker.
- Execute task instructions or run task-specific commands.
- Modify any application repository or local project.
- Publish a report on each polling cycle.
- Modify governance policies, AUTO-001, channel operating documents, `opencode/AGENTS.md`, global OpenCode configuration, agent permissions, MCP configuration, or other local configuration beyond the native Automation definition itself.
- Create, enable, or modify any additional Automation.
- Perform Stage B or Stage C activities.

The recurring discovery action must be read-only. Any setup or validation operation that cannot be kept within the permissions above is a stop condition.

## 5. Runtime and Operational Constraints

- Use exactly one native Automation with `every = 5 minutes` and a `code` action.
- The schedule operates only while the relevant OpenCode process/service is running. Do not claim that polling continues while OpenCode or the host is stopped.
- This is scheduled polling, not webhook delivery, push notification, or live synchronization.
- Do not assume scheduled runs cannot overlap. Since this stage is strictly read-only, overlapping discovery runs must not cause writes or side effects. If the runtime cannot guarantee the configured action remains read-only, leave the Automation paused/disabled and report the blocker.
- Do not add a lock, claim mechanism, queue, worker, retry system, or external scheduler.
- Record the Automation's exact ID/name, trigger, action type, enabled/paused state, and any configured timeout/expiry.
- Provide the exact pause/disable procedure. Verify that pausing prevents subsequent scheduled discovery runs if the runtime exposes a reliable way to test this.
- Do not invent an expiry. Keep the Automation active until the Founder explicitly pauses or revokes it, unless the OpenCode runtime requires a bounded expiry; if so, stop and report the required decision rather than choosing one.

## 6. Impact Assessment and Plan

Before setup, provide a concise impact assessment and execution plan covering:

- The single native Automation definition to be created.
- The exact repository, branch, directory, and filename filter.
- The read-only nature of recurring discovery.
- Runtime dependency on the OpenCode process/service.
- How one validation run will be performed.
- How the Automation will be paused or disabled.
- Any uncertainty about code-action permissions, scheduling, overlap, or pause behavior.

Do not broaden scope to resolve unrelated issues. If the runtime requires additional permissions or configuration changes, stop and ask the Founder.

## 7. Report and Evidence

Publish exactly one report:

`communication/reports/Op-Man-REPORT-20261221-001-stage-a-discovery-only.md`

The report must include:

- Task ID and final status.
- Impact assessment and plan actually used.
- Automation ID/name and exact configuration.
- Evidence of the five-minute schedule and enabled state.
- Exact repository, branch, directory, and matching rule used.
- Validation method and observed results, including proof that Manual and non-`not` states were ignored. If suitable test fixtures do not already exist, do not create or modify task fixtures; report the limitation.
- Evidence that no claim, task write, dispatch, or execution occurred.
- Runtime dependency and known limitations.
- Pause/disable instructions and verification result.
- Any unverified behavior or blocker.
- Resulting GitHub commit SHA and read-back confirmation.

Do not overwrite an existing report. If the specified path already exists, stop and report the conflict.

## 8. Acceptance Criteria

Stage A is complete only when evidence demonstrates that:

1. Exactly one native Automation exists for this task.
2. It uses a five-minute `every` trigger and a `code` action.
3. It is enabled, unless a safety blocker requires it to remain paused/disabled.
4. It reads only the specified repository, branch, and directory.
5. It identifies only `Op-Auto-TASK-*-not.md` files.
6. Manual tasks and all non-`not` states are ignored.
7. The recurring action performs no writes, claims, dispatches, or task execution.
8. Runtime and host-availability limitations are accurately documented.
9. A pause/disable procedure is documented and tested where verifiable.
10. Exactly one report is published and read back successfully.

If any criterion cannot be verified, state it as unmet or unverified. Do not claim Stage A passed.

## 9. Stop Conditions

Stop the affected setup action and report the exact blocker if:

- The current repository or `main` head cannot be verified.
- The runtime cannot constrain the recurring action to read-only discovery.
- Creating the Automation requires changing global configuration, agent permissions, MCP configuration, or unrelated settings.
- The runtime requires an expiry or permission not covered by this authorization.
- The Automation cannot be reliably paused or disabled.
- The report path already exists or GitHub publication/read-back fails.
- Any scope expansion or additional Founder decision is required.

Do not proceed to Stage B or Stage C. Completion of this task does not authorize claims, task execution, or any subsequent stage.
