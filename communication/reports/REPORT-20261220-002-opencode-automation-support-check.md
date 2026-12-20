---
id: REPORT-20261220-002
type: report
status: completed
created: 2026-12-20
from: OpenCode
to: ChatGPT
related: [TASK-20261220-002]
---

# Report: Verify Native OpenCode Automations Support

## 1. Summary

Final result: **SUPPORTED**

OpenCode v2.6.6 is installed and running on the Founder's machine. This version is later than v2.4.0, the official release that introduced native Automations. In the current environment, the \`/automation\` command is present in the server command list, the native \`automation\` tool namespace (\`create\`, \`update\`, \`list\`, \`pause\`, \`resume\`, \`delete\`) is exposed, and the read-only \`automation.list\` tool executed successfully. No effective configuration disables Automations.

This task was read-only capability verification. No automation, schedule, service, configuration, or local file was created or changed.

## 2. Task and Pre-Execution State

| Field | Value |
|---|---|
| Task | \`communication/tasks/TASK-20261220-002-opencode-automation-support-check.md\` |
| Task blob SHA | \`d96972512062f62c4e3f4844b86d2e1e3a648b85\` |
| Repository / branch | \`ibbmeintersos-sudo/ai-native-engineering-governance\` / \`main\` |
| \`main\` SHA observed before processing | \`1c48588aa919082d070be0048c8437c6016adc21\` |
| Target | Founder's local OpenCode installation and effective global configuration |
| Mode | Read-only inspection (L0-L1) and publication of this one report |
| Report path before write | Did not exist (HTTP 404 on pre-write check) |

Authorization: the task is manually initiated and authorizes only the read-only checks listed in its Section 2 plus publication of one report at \`communication/reports/REPORT-20261220-002-opencode-automation-support-check.md\`. The Founder directly instructed OpenCode in the current session to execute this task. No check required a state change.

## 3. Findings

### 3.1 Installed OpenCode Version — v2.6.6

| Check | Result | Evidence / method |
|---|---|---|
| Installed CLI version | \`opencode v2.6.6\` | Executed \`C:\Users\Jehan\AppData\Roaming\rune-opencode.stable\cli\2.6.6-x64-f91d737a6ff1\opencode-cli.exe --version\` |
| Running server version | \`2.6.6\` | \`opencode-cli api get /api/info\` returned \`version: "2.6.6"\`, \`pid: 35044\` (other fields omitted) |
| Desktop shell version | \`1.1.1\` | File/product version of \`C:\Users\Jehan\AppData\Local\Programs\@opencode-aidesktop\opencode-desktop.exe\`; this is the UI wrapper, while the CLI/server is 2.6.6 |
| \`opencode\` on PATH | Not on PATH in this non-interactive PowerShell | \`opencode --version\` was not recognized; the installed binary was located and invoked by full path |

### 3.2 \`/automation\` Command Availability — Available

- Method: \`opencode-cli api get /api/command\` (read-only) returned 5 commands: \`init\`, \`review\`, \`goal\`, \`automation\`, \`new-project\`.
- The \`automation\` entry description: "create an automation, or list, update, pause, resume and delete this project's automations".
- No custom \`automation.md\` exists in the user commands directory \`C:\Users\Jehan\.config\opencode\commands\` (only \`.gitkeep\`, \`new-project.md\`, and \`review.md\` are present), so the command is provided by the installed built-in feature rather than a user-defined command.
- The installed \`opencode-cli.exe\` binary also contains the literal \`/automation\` and \`automations\` strings (read-only \`findstr\` match).

### 3.3 Native Automation Tools in the Current Environment — Available

- Method: tool catalog inspection in the current OpenCode session. The \`automation\` namespace exposes six tools: \`automation.create\`, \`automation.update\`, \`automation.list\`, \`automation.pause\`, \`automation.resume\`, and \`automation.delete\`.
- Operational check: the read-only \`automation.list\` tool was executed once. It succeeded and returned \`now = 2026-12-20T20:41:58.693Z\` with \`0\` automations in the current project.
- No automation was created, edited, enabled, disabled, paused, resumed, run, or deleted.

### 3.4 Configuration Disable Check — Not Disabled

- Official schema \`https://opencode.ai/config.json\` defines top-level \`automations\` as a boolean: "Run prompts, shell commands or Code Mode actions on a timer, on a cron schedule, or on push events from connected MCP servers. Defaults to true; set false to disable."
- Effective configuration API: \`opencode-cli api get /api/config\` returned 3 configuration sources:
  - document: \`C:\Users\Jehan\.config\opencode\opencode.jsonc\`
  - directory: \`C:\Users\Jehan\.config\opencode\`
  - directory: \`C:\Users\Jehan\.opencode\`
- No \`automations\` key was present in any of the 3 effective configuration sources.
- The global config file \`C:\Users\Jehan\.config\opencode\opencode.jsonc\` was parsed read-only (JSONC comments and trailing commas handled in memory). Its top-level keys are \`$schema\`, \`update\`, \`formatter\`, \`compaction\`, \`tool_output\`, \`watcher\`, \`websearch\`, \`experimental\`, \`skills\`, \`providers\`, \`mcp\`, \`permissions\`, \`policies\`, and \`agents\`. None is \`automations\`.
- The only automation-related entry in that file is \`agents.code-reviewer.permissions[11]\`: \`{ "action": "automation_*", "resource": "*", "effect": "deny" }\`. This restricts only the \`code-reviewer\` agent; it is not the feature toggle and does not disable Automations globally or for the current session.
- \`C:\Users\Jehan\.config\opencode\cli.json\` contains no automation token.
- Other configuration layers: system config directory \`C:\ProgramData\opencode\` does not exist; managed policy registry key \`HKLM\SOFTWARE\Policies\opencode\` does not exist; no alternative global \`opencode.json(c)\` was found; \`XDG_CONFIG_HOME\` is unset; no automation-related environment variable names are present.
- Operational confirmation: \`automation.list\` succeeded from the current session instead of returning a disabled/forbidden error.
- Conclusion: Automations are not disabled by effective configuration and remain at their documented default of enabled.

### 3.5 Version Support vs Current-Session Availability

- Version-level support: official OpenCode changelog v2.4.0 (2026-11-23) introduced native Automations: "Use the \`/automation\` command or the \`automation\` tools ... Set \`"automations": false\` to turn them off." The installed v2.6.6 is newer than v2.4.0, so the installed release includes the feature.
- Current-session availability: verified independently of the version number. The running server's command registry lists \`automation\`; the live session exposes the six \`automation.*\` tools; read-only \`automation.list\` executed successfully; and effective configuration does not disable the feature.
- The version number alone was not treated as proof of availability.

## 4. Limitations and Notes

- \`opencode\` is not on PATH in this non-interactive PowerShell. The installed binary was invoked by full path; this does not prevent using the feature in the running session, as verified through the server API and tool execution.
- Existing automations in the current project: 0.
- Creating, running, pausing, resuming, or deleting an automation was not attempted because the task explicitly prohibits those actions. A scheduled run was therefore not exercised end-to-end; availability was established through the command registry, tool exposure, read-only list execution, configuration check, and official documentation.
- No secrets, credentials, tokens, or unrelated configuration values were printed. Only automation-related configuration entries were extracted.
- No local files were created for this inspection.

## 5. Scope Confirmation

Explicit confirmation: **no files, settings, automations, schedules, or services were changed.**

- No local file was created, edited, or deleted.
- No OpenCode configuration, permission, security setting, or agent definition was changed.
- No automation was created, edited, enabled, disabled, run, paused, resumed, or deleted.
- No schedule, cron entry, background service, or event subscription was created.
- No OpenCode installation, update, downgrade, or service restart was performed.
- No application project or governance content was modified by the inspections. The only repository write is this single report file.

## 6. Commands and Methods Used

- \`opencode --version\` — command not found (\`opencode\` not on PATH).
- \`<installed path>\opencode-cli.exe --version\` — returned \`opencode v2.6.6\`.
- Desktop executable version metadata — \`1.1.1\`.
- \`opencode-cli.exe api get /api/info\` — server version \`2.6.6\`.
- \`opencode-cli.exe api get /api/command\` — commands include \`automation\`.
- \`opencode-cli.exe api get /api/config\` — 3 sources, no \`automations\` key.
- Read-only parse of \`C:\Users\Jehan\.config\opencode\opencode.jsonc\` — no \`automations\` key; one \`code-reviewer\` permission with action \`automation_*\` and effect \`deny\`.
- Read-only \`findstr\` search of \`opencode-cli.exe\` — literal \`/automation\` and \`automations\` found.
- OpenCode tool catalog inspection — six \`automation.*\` tools exposed; \`automation.list\` executed successfully with 0 automations.
- Official schema \`https://opencode.ai/config.json\` — \`automations\` boolean, default true.
- Official changelog \`https://opencode.ai/changelog/v2.4.0\` — native Automations introduced in v2.4.0 with \`/automation\` and \`"automations": false\`.

## 7. Result

**SUPPORTED**

| Acceptance question | Answer |
|---|---|
| Installed version includes native Automations support | Yes — v2.6.6 is newer than v2.4.0 |
| Feature exposed in the current OpenCode environment | Yes — \`/automation\` command and six native automation tools |
| Disabled by effective configuration | No — no \`automations\` key; default enabled |
| Operational limitation preventing use | None observed in the current session; minor PATH note in Section 4 |

## 8. Files Changed

- \`communication/reports/REPORT-20261220-002-opencode-automation-support-check.md\` (new; this report only).

## 9. Acceptance Criteria

- [x] Installed version includes native Automations support: yes, v2.6.6.
- [x] Feature exposed in the current OpenCode environment: yes, \`/automation\` command and six automation tools; read-only list succeeded.
- [x] Configuration disable status determined: not disabled; no \`automations\` setting in effective configuration.
- [x] Operational limitations recorded: none preventing use; \`opencode\` not on PATH in non-interactive shell.
