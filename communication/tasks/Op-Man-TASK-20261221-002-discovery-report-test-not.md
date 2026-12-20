# Op-Man-TASK-20261221-002 — Bounded Scheduled Discovery-Report Test

| Field | Value |
|---|---|
| Task ID | 20261221-002 |
| Type | Manual, one-time Automation test setup |
| Status | ready |
| Created | 2026-12-21 |
| From | Founder, via ChatGPT |
| To | OpenCode |
| Related | AUTO-001 v0.1; Op-Man-TASK-20261221-001 |
| Target | Existing OpenCode native Automation for AUTO-001 Stage A |
| Repository | `ibbmeintersos-sudo/ai-native-engineering-governance` |
| Branch | `main` |
| Permission ceiling | One narrowly scoped update to the existing Automation definition, creation of one test task, and one test-only report write |
| Validity | One test cycle only; expires when the specified report is published or the test is blocked |

## 1. Objective

Demonstrate that the existing five-minute scheduled Automation can discover one ordinary task, read its instructions without executing them, and publish exactly one discovery report.

This is a Founder-approved, one-time exception to the Stage A read-only/no-per-poll-report restrictions, limited strictly to the single test task and report identified below. It does not authorize Stage B, Stage C, task claiming, task execution, or general per-task reporting.

## 2. Founder Authorization

The Founder explicitly approved in the ChatGPT conversation on 2026-12-21:

- One simple `Op-Auto` test task.
- Automatic discovery by the existing five-minute schedule.
- Reading the test task only.
- Publishing exactly one report that confirms discovery and non-execution.
- No execution of the task's requested work.
- No task rename or task-state change.

This task records that bounded authorization. Do not interpret it as approval for any broader Automation behavior.

## 3. Exact Test Artifacts

Create exactly this test task:

`communication/tasks/Op-Auto-TASK-20261221-002-discovery-report-test-not.md`

Publish exactly this report after a genuine timer-driven scheduled run discovers the task:

`communication/reports/Op-Auto-REPORT-20261221-002-discovery-report-test.md`

Before creating either file, verify the current `main` head and confirm both paths do not already exist. If either path exists, stop and report the conflict; do not overwrite it.

## 4. Required Test-Task Content

The test task must contain a harmless ordinary objective, such as:

> Objective: Produce a short factual note stating that the scheduled discovery-report test was detected.  
> Execution instruction: Do not produce the note or perform any task work. This task is for discovery-only validation.

It must clearly state that the scheduled Automation is authorized only to read the task and publish the single discovery report described here. It must not request or authorize application, local-project, or external-system changes.

## 5. Permitted Automation Change

The existing Automation may be updated only as much as necessary to support this one-time test:

1. Preserve the existing native Automation identity, five-minute `every` trigger, and `code` action.
2. Preserve discovery scope: exact repository, `main` branch, and `communication/tasks/` directory.
3. Preserve selection rules: only `Op-Auto-TASK-*-not.md`; ignore all Manual tasks and every other state.
4. Add a test-only branch that recognizes only the exact test task path in Section 3.
5. For that exact task only, read its content and publish the exact report path in Section 3.
6. Before publishing, verify the report does not already exist. If it exists, do not overwrite or create another report.
7. The report must state that the task was discovered by a scheduled run, the task content was read, and no task work was executed.
8. Once the exact report exists and has been read back successfully, the test-only reporting branch must become inert. It must not publish another report on later polling cycles.
9. All other discovered tasks must remain discovery-only: no task-specific reports, claims, renames, state changes, dispatch, or execution.

Do not create another Automation. Do not change the trigger interval, Automation identity, global OpenCode configuration, agent permissions, MCP configuration, channel operating documents, governance policies, application repositories, or local project files.

If the existing Automation cannot safely perform the single bounded report write, stop and leave it in its prior safe state. Do not broaden permissions or use an alternate scheduler.

## 6. Scheduled Test Procedure

1. Record the Automation ID, name, trigger, action type, and current enabled/paused state.
2. Apply only the permitted test-only code change.
3. Create the exact test task file from Section 3.
4. Do not manually run the Automation as evidence of scheduling.
5. Wait for a genuine timer-driven run after the test task exists.
6. Capture evidence that the scheduled run occurred, including run timestamp and run counter/outcome where available.
7. Verify the exact report was created by that scheduled run and read it back from GitHub.
8. Verify the test task filename and content remain unchanged and still end in `-not.md`.
9. Verify the Automation remains active and retains its five-minute trigger and `code` action.
10. Verify no other task was claimed, renamed, modified, dispatched, executed, or given a report.

If a genuine scheduled run cannot be observed, do not substitute a manual run and do not claim the test passed.

## 7. Prohibited Actions

- Do not execute the harmless objective or any other task instruction.
- Do not claim, reserve, rename, move, edit, delete, or change the state of the test task.
- Do not create more than the one specified test task or report.
- Do not publish reports for any other task or on ordinary polling cycles.
- Do not change the Automation's identity, trigger, action type, repository, branch, or directory scope.
- Do not start Stage B or Stage C.
- Do not modify any governance policy or operating document.
- Do not change permissions, global configuration, MCP configuration, or unrelated Automation definitions.
- Do not claim scheduled success based on a manual run.

## 8. Required Report Evidence

The single test report must include:

- Task ID and exact task path.
- Report ID and exact report path.
- Automation ID/name, trigger, action type, and state.
- Scheduled run timestamp and run counter/outcome, where exposed by the runtime.
- Evidence distinguishing a scheduled run from a manual run.
- Evidence that the task content was read.
- Evidence that no task work was executed and no task state/name/content was changed.
- Evidence that exactly one report was created and read back.
- Confirmation that the test-only branch is inert after successful publication.
- Any unverified behavior, limitation, or blocker.
- GitHub publication commit SHA and read-back confirmation.

Do not fabricate runtime evidence. If the runtime does not expose enough evidence to attribute the report to a scheduled run, mark the test inconclusive.

## 9. Acceptance Criteria

The test passes only if all are demonstrated:

1. The existing five-minute Automation performs a genuine timer-driven run after the test task is present.
2. It recognizes and reads the exact test task.
3. It publishes exactly one specified report.
4. The report is read back successfully from GitHub.
5. The test task remains unchanged in the `not` state.
6. No task work is executed.
7. No other tasks are claimed, modified, dispatched, executed, or reported.
8. The Automation retains its original identity, five-minute schedule, and `code` action.
9. The test-only reporting branch becomes inert after the report is published.
10. No Stage B or Stage C activity occurs.

If any criterion is unmet or cannot be verified, report the test as failed or inconclusive; do not claim success.

## 10. Stop Conditions

Stop and report the exact blocker if:

- The current repository or `main` head cannot be verified.
- Either exact artifact path already exists.
- The runtime cannot safely restrict the report write to the exact test task and report path.
- A permission, global configuration, agent, MCP, policy, or unrelated document change is required.
- A scheduled run cannot be distinguished from a manual run.
- Any task execution, claim, rename, or state change would be required.
- The Automation cannot be left in its prior safe configuration if the test cannot proceed.

This task is a one-time Stage A validation exception only. It does not complete Stage A by itself and does not authorize any later implementation stage.
