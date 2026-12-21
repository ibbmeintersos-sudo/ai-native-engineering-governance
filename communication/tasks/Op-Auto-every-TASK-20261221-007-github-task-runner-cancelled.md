---
id: TASK-20261221-007
type: task
status: cancelled
created: 2026-12-21
from: ChatGPT
to: OpenCode
execution_mode: manual
founder_exception: communication/decisions/EXCEPTION-20261221-001-task-20261221-007-temporary-automation-management.md
---

# TASK-20261221-007 — Create GitHub Task Discovery Automation

## Founder Authorization

A task-scoped, 48-hour Founder exception is recorded in `communication/decisions/EXCEPTION-20261221-001-task-20261221-007-temporary-automation-management.md`. It permits only the designated OpenCode execution actor to create, configure, and conditionally enable the single Automation required by this task despite the current RG-01 FAIL result. The exception does not waive the safe end-to-end test prerequisite, concurrency controls, report verification, or any other task requirement. OpenCode must read and comply with the complete exception record before taking any Automation-management action.

## Objective

Create and configure an OpenCode Automation that checks the authoritative GitHub repository every minute for pending task files in `communication/tasks/`, claims each eligible task, executes its instructions, publishes an execution report in `communication/reports/`, and marks the task as done only after the report has been successfully published.

This is a temporary operational communication mechanism. It is independent of governance policies and governance-document design. Do not modify governance policies or documents as part of this task.

## Repository

- Repository: `ibbmeintersos-sudo/ai-native-engineering-governance`
- Branch: `main`
- Tasks directory: `communication/tasks/`
- Reports directory: `communication/reports/`

## Required Automation Behavior

1. Configure an OpenCode Automation using the supported recurring `every` trigger with a one-minute interval. Use the exact trigger syntax and capabilities supported by the installed OpenCode version; do not guess. If the installed version cannot support this trigger or required GitHub operations, report the limitation and do not claim completion.
2. On each trigger, inspect the repository's `communication/tasks/` directory on `main`.
3. Discover eligible task files whose names end in `-not.md` and match the agreed naming convention:
   `Op-Auto-every-TASK-[ID]-[Name]-not.md`
4. Exclude this bootstrap task ID `TASK-20261221-007` from discovery. It is the one-time setup instruction and must not be recursively picked up by the Automation.
5. For every eligible task, claim it before executing it by renaming the file suffix from `-not.md` to `-InProgress.md` in the same tasks directory. Execute only after the claim succeeds.
6. Prevent duplicate execution. Before claiming, re-check the current repository state. If another run has already renamed or claimed the task, do not execute it. Ensure overlapping trigger invocations cannot execute the same task concurrently; use a reliable serialization/locking mechanism supported by the available environment. If this cannot be guaranteed, do not run concurrent workers and document the limitation.
7. Read the complete claimed task file and execute its instructions within the task's stated scope and the capabilities/permissions actually available to OpenCode. Do not silently broaden task scope.
8. Generate one English-language execution report per task, with a unique report filename containing the task ID, and publish it to `communication/reports/` on `main`.
9. Verify that the report is readable from the authoritative repository branch after publication.
10. Only after successful report publication and verification, rename the claimed task from `-InProgress.md` to `-done.md` in `communication/tasks/`.
11. If execution fails, is blocked, or report publication/verification fails, do not mark the task done. Preserve an accurate non-done state (for example `-failed.md` or `-blocked.md`) and record the reason in the report if it can be published. Never mark a task done merely because execution started or a local report was created.
12. Process each eligible task independently. A failure on one task must not falsely mark other tasks complete.

## Naming and State Convention

- Pending: `Op-Auto-every-TASK-[ID]-[Name]-not.md`
- Claimed/running: `Op-Auto-every-TASK-[ID]-[Name]-InProgress.md`
- Completed: `Op-Auto-every-TASK-[ID]-[Name]-done.md`
- Failed or blocked: use an explicit `failed` or `blocked` suffix when appropriate.

The status transition to `done` must happen strictly after the report has been published and verified on GitHub.

## Implementation Requirements

- First inspect the installed OpenCode version and its official/local documentation for Automation triggers, recurring intervals, execution lifecycle, concurrency behavior, and supported GitHub integration.
- Use the native supported Automation mechanism. Do not substitute an external cron job, GitHub Actions workflow, background daemon, or another scheduler unless the native mechanism is demonstrably unavailable; in that case, stop and report the limitation rather than selecting an alternative without approval.
- Configure only the minimum required Automation and GitHub access.
- Do not expose credentials, tokens, or secrets in prompts, logs, reports, or task files.
- Ensure GitHub operations target the specified repository and `main` branch.
- Do not modify existing task/report contents except for the required task-file renames described above.
- The Automation must not process its own configuration/setup artifacts as task files unless they independently match the task convention and are intended for execution.
- Keep the Automation's behavior limited to task discovery, claim, task execution, report publication, and final task-state update.

## Verification

Verify and report evidence for:

1. The Automation exists and is enabled.
2. Its trigger is the native `every` trigger with a one-minute interval.
3. It reads the correct repository and tasks directory.
4. It matches only the required pending filename pattern and excludes this bootstrap task ID.
5. It successfully claims a test task by renaming it to `InProgress` before execution.
6. It prevents duplicate execution under overlapping triggers, or clearly documents why this guarantee cannot be established.
7. It publishes the execution report to `communication/reports/` and verifies the report on GitHub.
8. It changes the task suffix to `done` only after report publication is verified.
9. Failure and blocked paths do not result in a `done` status.
10. No governance policy or governance document was modified.

Use a safe, clearly identified test task for end-to-end verification. Do not execute unrelated pending tasks as test data. If no safe test task exists, do not invent or alter an existing task; report the missing test prerequisite and verify only what can be safely verified.

## Required Report

Publish the implementation and verification report to:

`communication/reports/REPORT-20261221-007-github-task-discovery-automation.md`

The report must include:

- Task ID and repository baseline commit SHA used.
- OpenCode version and documentation references inspected.
- Automation name/identifier, enabled state, exact trigger configuration, and relevant configuration location.
- GitHub repository/path matching and state-transition behavior.
- Concurrency/duplicate-execution control and evidence.
- End-to-end test details and evidence, or an explicit explanation of why the test was not performed.
- Report publication verification and final task-state verification.
- Files/configuration changed, with paths.
- Any limitations, unresolved risks, and remaining manual steps.
- Confirmation that governance policies/documents were not modified.

Do not claim a test passed without observable evidence. Do not claim the Automation is operational if it was only configured but not verified.

## Completion Criteria

This task is complete only when the native one-minute OpenCode Automation is configured, enabled, and verified to perform the required GitHub task lifecycle, including report-first completion and duplicate-execution protection, or when a precise implementation blocker is documented with evidence.

After publishing and verifying the report, rename this task file from its current `-not.md` suffix to `-done.md`. Do not mark it done before the report is verified on GitHub.
