---
id: TASK-20261220-001
type: task
status: ready
created: 2026-12-20
from: ChatGPT
to: OpenCode
related: []
---

# Task: Verify ChatGPT–OpenCode GitHub Communication Channel

## 1. Objective

Perform a one-time end-to-end smoke test of the existing asynchronous communication channel. Confirm that OpenCode can retrieve this task from GitHub and publish a response that ChatGPT can retrieve.

## 2. Target and Environment

- Repository: `ibbmeintersos-sudo/ai-native-engineering-governance`
- Branch: `main`
- Environment: GitHub repository communication only.
- Source task path: `communication/tasks/TASK-20261220-001-channel-smoke-test.md`
- Required response path: `communication/reports/REPORT-20261220-001-channel-smoke-test.md`

## 3. Scope

Permitted:
1. Read the current `main` commit SHA.
2. Read `communication/README.md`, `communication/OPENCODE-CHANNEL.md`, and this task.
3. Create exactly one response report at the required response path.
4. Read the published report back from GitHub and record its commit SHA.

Not permitted:
- Modify application source code or any local project.
- Modify governance policies, standards, architecture, or operating instructions.
- Modify OpenCode configuration, global instructions, permissions, secrets, or repository settings.
- Create branches, pull requests, releases, or additional files.
- Perform unrelated cleanup or other work.

## 4. Explicit Founder Authorization

The Founder authorizes OpenCode, for this task only, to read the specified channel material and create the single report at the exact response path above on `main`.

- Actor: OpenCode.
- Actions: Read the specified channel files; create and read back one report.
- Resource: The repository and exact paths listed in this task.
- Environment: GitHub repository communication only.
- Permission ceiling: L2, limited to the single report file.
- Validity: One-time authorization for this task; expires on 2026-12-21 or upon completion/revocation, whichever occurs first.
- Exclusions: All other repository and local-machine changes.

This authorization does not approve any policy change, application change, merge, release, or privileged operation.

## 5. Required Report Evidence

The report must state:
- Whether OpenCode successfully fetched this exact task from `main`.
- The `main` SHA observed before processing.
- Whether the README and operating procedure were read.
- The exact report path and resulting commit SHA.
- Whether the report was read back successfully from GitHub.
- Any failure, limitation, or step not performed.

Do not claim success for an action without evidence. If a required step cannot be completed within this scope, do not improvise; report the blocker through the available permitted channel or ask the Founder.

## 6. Acceptance Criteria

- [ ] Exact task retrieved from the specified repository and branch.
- [ ] Required channel instructions read.
- [ ] One report created at the exact response path.
- [ ] Report read back from GitHub.
- [ ] Evidence and resulting commit SHA recorded.

## 7. Stop Conditions

Stop if the repository, branch, task content, or required path differs from this instruction; if authorization cannot be verified; or if completion would require any excluded action.
