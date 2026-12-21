---
id: TASK-20261221-003
type: task
status: proposed
created: 2026-12-21
from: ChatGPT
to: OpenCode
related:
  - TASK-20261220-002
execution_mode: manual
---

# TASK-20261221-003 — Review OpenCode Automation Governance Path

## 1. Objective

Determine, using the installed OpenCode version and its corresponding source or runtime evidence, whether a task delivered through a native Automation Prompt follows the same effective agent, permission, policy, and tool-authorization path as a task submitted directly by a user to an OpenCode session.

This is a read-only investigation and evidence report. It does not authorize implementation or activation of automated task execution.

## 2. Scope

Inspect and report on:

1. The exact installed OpenCode version and the corresponding source revision, where identifiable.
2. The direct user-prompt path from session message submission through agent selection and tool execution.
3. The Automation Prompt path from trigger execution through target-session message delivery and tool execution.
4. Whether both paths converge on the same session processing and permission/policy enforcement mechanisms.
5. How the target session, agent identity, and effective configuration are selected for an Automation Prompt.
6. How permission decisions behave in unattended or non-interactive execution, especially rules that would ordinarily require an `ask` decision.
7. Whether Automation management operations (create, update, pause, resume, delete, run) are themselves subject to permission checks and applicable policies.
8. The relevance of the reported Automation permission issue (including issue #69171, if applicable) to the installed version. Verify its status and inspect the relevant source changes rather than assuming the issue remains open or fixed.
9. Which conclusions are established by source inspection, which are established by runtime evidence, and which remain uncertain.

Use the installed version's matching source code where possible. If source code is unavailable locally, use the official upstream source revision corresponding to the installed version. Clearly identify the source URL, tag/commit, and relevant files or symbols.

## 3. Explicit Exclusions

- Do not create, register, enable, run, pause, resume, update, or delete any Automation.
- Do not create schedules, polling jobs, cron entries, background services, or event subscriptions.
- Do not submit test prompts that could cause an agent to execute work.
- Do not modify OpenCode configuration, permissions, policies, agents, plugins, or global instructions.
- Do not install, update, downgrade, or rebuild OpenCode.
- Do not modify any repository, application project, governance document, or local file.
- Do not inspect, print, or expose secrets, credentials, tokens, or unrelated sensitive configuration.
- Do not treat a source-code inference as proof of runtime behavior.

## 4. Investigation Method

- Prefer static inspection of the installed version and matching source code.
- Trace both request paths end-to-end, identifying the actual shared and divergent functions.
- Inspect permission and policy resolution at the point where tools are authorized or invoked.
- Determine how pending `ask` decisions are handled when no interactive user is present.
- Record exact source paths, symbols, line references, version/tag/commit, and reproducible read-only commands where possible.
- If proving a behavior requires creating or executing an Automation, stop and mark that behavior as unverified. Do not perform the test.

## 5. Required Report

Publish one report at:

`communication/reports/REPORT-20261221-003-opencode-automation-governance-path-review.md`

The report must include:

- Installed OpenCode version and source revision examined.
- A concise comparison of the direct-prompt and Automation-Prompt execution paths.
- Agent/session/configuration selection behavior.
- Permission and policy enforcement findings, including unattended `ask` behavior.
- Automation-management authorization findings.
- Assessment of issue #69171 against the examined version.
- Evidence for each conclusion, with source references and runtime evidence clearly distinguished.
- Findings classified as Blocking Issues, Major Risks, Improvements, and Accepted.
- A final conclusion: `PARITY ESTABLISHED`, `PARITY NOT ESTABLISHED`, or `INCONCLUSIVE`.
- Explicit confirmation that no Automation, configuration, permission, policy, agent, project, or governance state was changed.

## 6. Stop Conditions

Stop and report the limitation if:
- The installed version or matching source revision cannot be established.
- Inspection requires changing state or executing a task.
- A conclusion requires creating or triggering an Automation.
- Sensitive information would need to be accessed or disclosed.
- The requested behavior cannot be established from available evidence.

Do not broaden the task. Any state-changing validation must be proposed separately and await explicit Founder authorization.
