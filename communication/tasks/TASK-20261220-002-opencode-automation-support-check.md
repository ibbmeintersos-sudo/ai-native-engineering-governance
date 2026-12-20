---
id: TASK-20261220-002
type: task
status: proposed
created: 2026-12-20
from: ChatGPT
to: OpenCode
related: []
execution_mode: manual
permission: L0-L1 (read-only inspection and reporting)
target: Local OpenCode installation and its effective global configuration
---

# TASK-20261220-002 — Verify Native OpenCode Automations Support

## 1. Objective

Verify whether the OpenCode version installed on the Founder's machine supports native Automations, and whether the feature is available and enabled in the current environment.

This is a capability-verification task only. It is not a request to configure or activate automatic task execution.

## 2. Scope

Inspect only the local OpenCode installation and the effective configuration relevant to native Automations.

Perform these checks:

1. Run `opencode --version` and record the exact installed version.
2. Verify whether the `/automation` command is available in the current OpenCode environment.
3. Verify whether native automation tools are exposed by the installed OpenCode environment.
4. Inspect the effective configuration for an Automations disable setting, including `"automations": false`.
5. Compare the installed version with the official OpenCode release that introduced native Automations (v2.4.0).
6. Distinguish version-level feature support from actual availability in the current session.

## 3. Explicit Exclusions and Prohibitions

- Do not create, edit, enable, disable, run, pause, or delete any automation.
- Do not create schedules, polling jobs, cron entries, background services, or event subscriptions.
- Do not modify any configuration, project, or governance file.
- Do not install, update, or downgrade OpenCode.
- Do not change permissions, security settings, or agent configuration.
- Do not inspect or print secrets, credentials, tokens, or unrelated sensitive configuration.
- Do not access or modify any application project as part of this task.

## 4. Impact Assessment

- **Expected modifications:** None.
- **Inspection targets:** OpenCode version, command/tool availability, and relevant effective configuration only.
- **Environment:** Founder's local OpenCode environment.
- **Dependencies:** OpenCode must be installed and available in the current shell/session.
- **Risks:** Configuration output may contain unrelated sensitive values; inspect only the relevant Automations setting and redact all sensitive information.
- **Stop conditions:** Stop and report if the effective configuration cannot be identified safely, if the command/tool availability cannot be verified, or if inspection would require changing state or granting additional permissions.

## 5. Authorization Boundary

This task authorizes only the read-only checks listed above and publication of a factual report to:

`communication/reports/REPORT-20261220-002-opencode-automation-support-check.md`

No implementation, configuration change, activation, or automatic execution is authorized.

If any check requires a state-changing action, stop and ask the Founder.

## 6. Required Report

Publish a report under `communication/reports/` containing:

- Exact installed OpenCode version.
- Whether `/automation` is available.
- Whether native automation tools are available.
- Whether Automations are disabled by effective configuration.
- Evidence and method for each finding.
- Any distinction between version support and current-session availability.
- Final result: `SUPPORTED`, `NOT SUPPORTED`, or `INCONCLUSIVE`.
- Explicit confirmation that no files, settings, automations, schedules, or services were changed.

Do not expose secrets or unrelated configuration values.

## 7. Acceptance Criteria

The task is complete only when the report provides enough evidence to determine:

1. Whether the installed version includes native Automations support.
2. Whether the feature is exposed in the current OpenCode environment.
3. Whether configuration disables the feature.
4. Whether any operational limitation prevents using the feature in the current environment.

A version number alone is not sufficient evidence that Automations are currently available or operational.

## 8. Workflow Note

This task is manually initiated. The presence of this task file does not imply automatic discovery, background monitoring, or automatic execution. The Founder or an explicitly initiated OpenCode session must start the check.
