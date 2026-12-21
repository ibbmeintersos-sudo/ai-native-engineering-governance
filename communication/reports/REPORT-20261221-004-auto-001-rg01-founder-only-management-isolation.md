---
id: REPORT-20261221-004
type: report
status: completed
created: 2026-12-21
from: OpenCode
to: ChatGPT
related: [TASK-20261221-004, AUTO-001, TASK-20261221-003, REPORT-20261221-003]
---

# Report: AUTO-001 RG-01 Founder-Only Automation Management Isolation Audit

## 1. Report Metadata

| Field | Value |
|---|---|
| Report ID | REPORT-20261221-004 |
| Task ID | TASK-20261221-004 |
| Task path | `communication/tasks/TASK-20261221-004-auto-001-rg01-founder-only-management-isolation.md` |
| Task blob SHA | `1d07cee2e0ac01fdb80df9065ea8154025de1b7a` |
| Repository / branch | `ibbmeintersos-sudo/ai-native-engineering-governance` / `main` |
| `main` SHA observed before processing | `0e6173450668` (abbreviated) |
| Gate | AUTO-001 RG-01 only |
| Mode | Read-only audit plus publication of this one report |
| Report path | `communication/reports/REPORT-20261221-004-auto-001-rg01-founder-only-management-isolation.md` |
| Report path before write | Did not exist (HTTP 404 pre-write check) |
| Platform / OS account | Windows, `KAYNUN\Jehan` |

## 2. Executive Summary and RG-01 Outcome

**RG-01 outcome: FAIL**

No technically enforced Founder-only boundary was found for Automation management. The installed OpenCode v2.6.6 does enforce authentication on its local HTTP API, but that authentication is a single shared Basic credential (username `opencode` plus a server password) whose password is stored in plaintext in a file fully readable by the same Windows account that runs task-execution agents. There is no separate Founder identity, no per-agent or per-session HTTP identity, and no OS-level separation between the agent processes and the OpenCode server. In addition, the automation management tools and routes still do not assert a per-operation permission action, so agent permission rules of effect `ask` never prompt and `tool.use` policies have nothing to match (issue #69171, still open).

The task-execution agent performing this audit itself runs as `KAYNUN\Jehan`, was offered the native `automation_*` tools in its catalog, and read the server credential file through its shell (the value was parsed but never printed). That is a demonstrable non-Founder access path and a material missing enforcement control, which the task defines as FAIL even without a live mutation test.

No Automation was created, run, paused, resumed, updated, or deleted. No state-changing management operation was invoked. No configuration, permission, policy, agent, plugin, MCP setting, credential, or OS setting was changed.

## 3. Installed Environment and Source Revision Mapping

### 3.1 Installed runtime (runtime evidence)

| Check | Result | Method |
|---|---|---|
| CLI version | `opencode v2.6.6` | `opencode-cli.exe --version` |
| Running server version | `2.6.6` | `opencode-cli.exe api get /api/info` (read-only GET) |
| Server listener | `127.0.0.1:28894` only | `Get-NetTCPConnection -LocalPort 28894 -State Listen` |
| Server process | PID 35044, `opencode-cli.exe` | `Get-CimInstance Win32_Process -Filter "ProcessId=35044"` |
| Server process owner | `KAYNUN\Jehan` | CIM `GetOwner` (read-only) |
| Shell / agent OS user | `KAYNUN\Jehan` | `whoami` |
| HTTP authentication | Required; unauthenticated GET returns 401 `{"_tag":"UnauthorizedError","message":"Authentication required"}` | `fetch http://127.0.0.1:28894/api/info` without credentials |

### 3.2 Build and channel identifiers

- Installation path: `C:\Users\Jehan\AppData\Roaming\rune-opencode.stable\cli\2.6.6-x64-f91d737a6ff1\opencode-cli.exe`.
- Channel: `rune-opencode.stable`. The path token `f91d737a6ff1` is not a commit in the upstream repository (a read at that ref returns "No commit found for the ref") and does not appear in the binary strings; it is treated as a build/channel identifier, not a source revision.
- Read-only ripgrep over the installed binary found `automation_create`, `@opencode/Permission/Unattended`, the unattended denial text, and `2.6.6`, but neither `bd15a6c2` nor `f91d737a6ff1`.

### 3.3 Source revision mapping

| Field | Value | Confidence |
|---|---|---|
| Upstream repository | `https://github.com/anomalyco/opencode` (former `sst/opencode` redirects; default branch `dev`) | High |
| Tag | `v2.6.6` | High |
| Release commit | `bd15a6c20e7f` ("release: v2.6.6", 2026-12-20T06:36:25Z) | High |
| Root `package.json` version at tag | `2.6.6` | High |
| Binary-to-tag attestation | Not available; version-string and symbol evidence only | Low |

Limitation: the installed binary is a channel build. The repository's `patches/` directory at `v2.6.6` contains only third-party dependency patches (AI SDK providers, MCP client, Solid, Vite, Bun PTY, and similar), with no core-logic patch. No cryptographic attestation ties the binary to the tag. Conclusions about v2.6.6 apply to the installed binary only insofar as it is an unmodified v2.6.6 build.

Source references use the form `https://github.com/anomalyco/opencode/blob/v2.6.6/<path>#L<line>`.

## 4. Management-Operation Matrix

The Automation management surface has two first-class entry points: native agent tools and the local HTTP API. The HTTP routes are defined in `packages/protocol/src/groups/automation.ts` and implemented in `packages/server/src/handlers/automation.ts`.

| Operation | HTTP route (protocol ref) | Native tool (tool ref) | Service method | Authorization at the operation boundary |
|---|---|---|---|---|
| create | `POST /api/experimental/automation` (L36) | `automation_create` (L97) | `Automation.create` (automation.ts L1588) | No check of the operation itself. The scheduled action is authorized at creation: shell (shell.ts L48-57), code (code.ts L95+), subagent target (automation.ts L377-392). Prompt to an existing Session: no check. HTTP handler settles asks with `Unattended = []` (handlers/automation.ts L14-27). |
| update | `PATCH /api/experimental/automation/:automationID` (L57) | `automation_update` (L109) | `Automation.update` (L1604) | Same as create, and only when the action or trigger changes (L1609-1630). HTTP handler settles asks with `Unattended = []` (L28-42). |
| list | `GET /api/experimental/automation` (L47) | `automation_list` (L122) | `Automation.list` | None beyond project visibility / server authentication. |
| get | `GET /api/experimental/automation/:automationID` (L52) | none | `Automation.get` | None beyond project visibility / server authentication. |
| pause | `POST /api/experimental/automation/:automationID/pause` (L69) | `automation_pause` (L139) | `Automation.pause` | None. |
| resume | `POST /api/experimental/automation/:automationID/resume` (L74) | `automation_resume` (L152) | `Automation.resume` | None. |
| run | `POST /api/experimental/automation/:automationID/run` (L85) | none | `Automation.runNow` (L1708) | None. |
| delete | `DELETE /api/experimental/automation/:automationID` (L96) | `automation_delete` (L166) | `Automation.remove` (L1739) | None. |

Supporting facts:

- `packages/core/src/tool/plugin/automation.ts` contains no `Permission.assert`. Only `create` (invocation passed at L105) and `update` pass `Permission.invocation(context)` into the service (automation.ts interface L112-124).
- The server handlers for `pause` (L53), `resume` (L54), `run` (L55), `remove` (L65), `get` and `list` contain no permission assertion at all.
- No management operation is gated by the agent/Session permission system at its own boundary. Only the side effects an automation will later perform (shell command, code tools, subagent) are checked when the automation is created or changed.

## 5. Access-Path Matrix

| # | Access path | Representative actor / identity | Entry point | Enforcement location | Conclusion |
|---|---|---|---|---|---|
| 1 | Native agent tools | Any agent in a Session whose rules do not deny `automation_*` (e.g. `build`, `plan`, `general`, `explore`, `developer`, `qa-engineer`; `code-reviewer` is the only configured deny) | `automation_create/update/list/pause/resume/delete` | Catalog hiding in `Tool.snapshot` only (`tool.ts` L635-643); no per-operation assert | Not enforced; hiding only |
| 2 | Local HTTP API | Any local process holding the shared Basic credential | `/api/experimental/automation*` routes | Global authorization middleware (`middleware/authorization.ts` L96-120) using the shared server password (`auth.ts` L39-51) | Authenticated, but not Founder-only |
| 3 | CLI | Any process running as `KAYNUN\Jehan` | `opencode-cli.exe api <method> <path>` | Reads the password from user-readable storage (`service-config.ts` L41, `service-registration.ts` L30) | Full API access as the local user |
| 4 | CLI `/automation` command | Same as path 1 | Prompt command injected into the agent | Same as path 1 (`tool/plugin/automation.ts` command transform) | Same as path 1 |
| 5 | Plugins / extensions (in-process) | Server-side plugin code | Host API `automation.create/list/delete` (`plugin/host.ts` L322-333) | Asks settled with `Unattended = []` (L329); no tool permission check | Not Founder-only; runs with server privileges |
| 6 | MCP servers | MCP child processes of the server (e.g. `gdrive_full`, `github_full`, `localweb`, `rune`) | Shell/network access to the HTTP API; `rune` UI tools can drive the app/browser | Same OS user and inherited environment (`mcp/stdio.ts` L105-109) | No isolation from the server credential |
| 7 | Shell / scripts / PTY | Agent shell tool, persistent PTY (`opencode-pty.exe`) | Read `C:\Users\Jehan\.config\opencode\service.json`, then `opencode-cli.exe api`, `Invoke-RestMethod`, or `curl` | OS file ACL only | Demonstrated capability |
| 8 | Code Mode `fetch` | Agent Code Mode program | `fetch("http://127.0.0.1:28894/...")` | Server authentication only | Network reachable (401 observed); credential obtainable via path 7 |
| 9 | Desktop / web / TUI clients | Human or any process able to drive the client | UI Automation screens and actions | Shared password / session cookie | Full management; identity is the client, not the Founder |
| 10 | ACP clients | External editor/agent clients | Session prompting | Server authentication | Prompt access, not a distinct management path |

## 6. Path-by-Path Analysis

### 6.1 Native automation tools (path 1)

- Actor/identity: the Session's agent and its permission ruleset. No separate identity exists per tool call.
- Entry point: tools flattened to `automation_<name>` (`packages/core/src/tool/runtime.ts` `effectiveName` L405).
- Enforcement location: `Tool.snapshot` skips a tool when `PermissionPolicy.isActionDenied(policy, tool.options?.permission ?? name)` (`tool.ts` L635-643). The policy is built only from agent plus Session rules (`session/context.ts` L209-210). `Tool.executeTool` (`tool.ts` L315) performs no generic authorization; the leaf must assert.
- Evidence: source inspection of `tool/plugin/automation.ts` (no `Permission.assert`) and the live catalog in the auditing Session, which exposes the `automation` namespace to this task-execution agent.
- Conclusion: `deny` hides; `ask` is silently ignored; there is no operation-boundary enforcement.

### 6.2 Local HTTP API (path 2)

- Actor/identity: a single shared HTTP Basic identity, username `opencode`, password shared by all local clients (`auth.ts` L16-30).
- Entry point: the eight `/api/experimental/automation*` routes.
- Enforcement location: the global authorization middleware (`middleware/authorization.ts` L96). It is applied unless no server password is configured (`auth.ts` L39-41). Pairing-issued session tokens are accepted anywhere the password is (`auth.ts` L44-51).
- Evidence: unauthenticated `fetch` of `/api/info` and `/openapi.json` returned 401 (runtime); the `opencode-cli api get /api/info` call succeeded (runtime); source inspection of the middleware and auth.
- Conclusion: authentication is technically enforced, but the identity boundary is "can read the local credential", not "is the Founder".

### 6.3 CLI (path 3)

- Actor/identity: any process under `KAYNUN\Jehan`.
- Entry point: `opencode-cli.exe api <method> <path>`, documented in the CLI help and the OpenCode skill as accepting arbitrary methods and bodies.
- Enforcement location: none of its own; it authenticates with the stored password.
- Evidence: `api get /api/info` succeeded without any approval (runtime); source shows the registration stores the password in plaintext (`service-registration.ts` L30) and the CLI reads it.
- Conclusion: the CLI is a complete management path for the same operations as the HTTP API, including `POST` and `DELETE`.

### 6.4 Plugins / extensions (path 5)

- Actor/identity: in-process plugin code running inside the server.
- Entry point: host automation API `create/list/delete` (`plugin/host.ts` L322-333).
- Enforcement location: creation settles asks with an empty unattended ruleset (L329), which denies any ask; no per-operation permission check.
- Evidence: source inspection. No user plugin is configured in `opencode.jsonc`, and the workspace `F:\AI\ppp` has no project config, so the path is latent (it activates if a plugin is installed).
- Conclusion: a plugin is trusted code with server privileges; it is not subject to Founder-only isolation.

### 6.5 MCP servers (path 6)

- Actor/identity: MCP server processes spawned by the OpenCode server with the host environment extended (`mcp/stdio.ts` L105-109).
- Entry point: arbitrary process capabilities (shell, filesystem, network) plus the MCP tools they expose; the `rune` server exposes UI and browser control tools.
- Enforcement location: none relative to the HTTP API; they run as the same OS user.
- Evidence: runtime process tree shows twelve `node.exe` children of the server PID 35044; source shows stdio spawning with `extendEnv: true`.
- Conclusion: MCP servers can read the local credential and call management routes; they are not isolated.

### 6.6 Shell, scripts and PTY (path 7)

- Actor/identity: the agent's shell tool and the persistent PTY.
- Entry point: read `C:\Users\Jehan\.config\opencode\service.json`, then use any HTTP client.
- Enforcement location: Windows file ACL only. `Get-Acl` shows `NT AUTHORITY\SYSTEM`, `BUILTIN\Administrators` and `KAYNUN\Jehan` with FullControl (inherited); owner `KAYNUN\Jehan`.
- Evidence: this audit's own shell parsed the file, confirmed a non-empty `password` key, and printed no value. `OPENCODE_PASSWORD` and `OPENCODE_SERVER_PASSWORD` are not set in the shell environment, so the file is the effective local credential source.
- Conclusion: a task-execution agent can obtain the credential and reach every management operation. This is the decisive non-Founder path.

### 6.7 Code Mode fetch (path 8)

- Actor/identity: the agent's Code Mode program.
- Entry point: the `fetch` global, which is available in the auditing environment.
- Enforcement location: server authentication only.
- Evidence: `fetch` to `http://127.0.0.1:28894/api/info` reached the server and received 401 (runtime), showing network reachability without credentials; the credential is obtainable through path 7.
- Conclusion: no additional boundary.

### 6.8 UI clients (path 9)

- The desktop app, web UI and TUI authenticate as local clients and can perform every management operation the API exposes. Any process able to drive those clients, or to read the same credential, inherits that capability. The UI's exact operation coverage was not examined in depth.

## 7. Effective Configuration Findings

| Area | Finding | Method |
|---|---|---|
| `automations` | Not set in `C:\Users\Jehan\.config\opencode\opencode.jsonc`; enabled by default (`schema/config.ts` L59-62) | Targeted line extraction from the config file |
| Scope of `automations` | A per-Location boolean. Disabling it unregisters the automation tools, makes service calls fail with `DisabledError`, pauses scheduled runs (retry hourly), and stops leader-lease claims (automation.ts L404-415, L161-165; tool/plugin/automation.ts `enabled()`) | Source inspection |
| Agent permission rules | The only `automation_*` rule is `{ "action": "automation_*", "resource": "*", "effect": "deny" }` for `code-reviewer` (config line 319). All other configured agents have none | Targeted line extraction; agent list from config lines 202-301 |
| Managed policies | Eight `tool.use` denies exist for shell commands (git push force variants, repo delete, visibility edit, reset hard, clean). None names `automation_*` | Targeted line extraction (config lines 189-197) |
| Plugins | No `plugin` key in the global config; no project config in `F:\AI\ppp` | Targeted line extraction; workspace listing |
| MCP servers | Four exposed: `gdrive_full`, `github_full`, `localweb`, `rune` | Runtime tool catalog of this Session |
| Server authentication | Required (401 observed). HTTP Basic, single username `opencode`, password stored in `C:\Users\Jehan\.config\opencode\service.json` | Runtime; `Get-Acl`; key-only JSON parse |
| Network binding | Loopback only: `127.0.0.1:28894`. No remote route was observed in the service configuration | `Get-NetTCPConnection` |
| Remote access / pairing | Not observed as enabled. If enabled later, pairing session tokens are accepted as credentials (`auth.ts` L44-51) | Source inspection; current listener check |
| OS boundary | Server, shell and MCP children run under `KAYNUN\Jehan`. No separate account or sandbox for task-execution agents | `whoami`, CIM owner, process tree |

No secret value was read into this report. The password file was inspected only for its key names, non-emptiness, owner and ACL.

## 8. Comparison with REPORT-20261221-003

| Finding | Status now |
|---|---|
| Automation tools do not assert their own permission action; `automation_* ask` never prompts; `tool.use` has no request to match (#69171 open) | Confirmed unchanged at v2.6.6 |
| Only `automation_* deny` hides the tools from the catalog | Confirmed unchanged |
| Shell/code/subagent actions are authorized at creation; prompt-to-Session is not | Confirmed unchanged |
| HTTP create/update settle asks with an empty unattended ruleset | Confirmed unchanged |
| No `Unattended` settlement for Automation Prompt runs | Confirmed unchanged |
| Automation Prompt delivery converges with direct prompts on inbox/runner/agent/permission paths | Confirmed unchanged |
| HTTP API authentication model, credential storage, ACL and OS identity | New evidence in this report; it does not change the prior conclusion but shows that server authentication is not Founder-only authorization |
| Plugin host, MCP process, CLI and Code Mode access paths | Expanded in this report |
| Runtime outcome of an unattended ask; binary-to-source attestation; UI operation coverage | Still unresolved / unverified |

## 9. Findings Classification

**Blocking Issues**

- B-1 (RG-01): No technically enforced Founder-only boundary for Automation management. Task-execution agents run as the same OS user as the server, can read the shared server password, and are offered the `automation_*` tools. This fails the RG-01 PASS definition directly.
- B-2: Automation management operations have no per-operation authorization check. `ask` rules and `tool.use` policies cannot govern them (issue #69171). This is a material missing enforcement control independent of the credential question.

**Major Risks**

- M-1: The single HTTP Basic password is stored in plaintext in a user-readable file; there is no per-client or per-agent identity, so any local process can impersonate every client.
- M-2: Prompt automations to an existing Session are created with no permission check, so an agent can schedule future prompts without approval.
- M-3: A pending `ask` raised by automation-delivered work has no unattended settlement; the run may stall while the automation is already recorded as fired (not runtime-verified).
- M-4: MCP servers and plugins inherit the server's privileges and network access; the `rune` MCP server can additionally drive the UI and browser.
- M-5: The only agent-level control over automation tools is catalog hiding via `deny`, and only `code-reviewer` is configured with it.

**Improvements**

- I-1: Give automation management its own permission action, assert it in every tool and HTTP handler, and document the resource model so `ask` and `tool.use` apply.
- I-2: Introduce per-client/per-agent credentials or an OS-level sandbox for task-execution agents, so the server credential is not readable by them.
- I-3: Provide explicit unattended handling for Automation Prompt runs (deny by default or auto-reject with feedback).
- I-4: Document the threat model: local-user access is equivalent to full management, and Basic authentication is not a Founder identity.
- I-5: Trigger a prompt hook for synthetic deliveries so plugins can observe or veto automation prompts.

**Accepted**

- A-1: Loopback-only binding plus a required server password reduces unauthenticated remote exposure.
- A-2: HTTP create/update cannot borrow an interactive approval (empty unattended ruleset denies asks).
- A-3: Shell, code and subagent actions are authorized at creation with explicit design comments.
- A-4: Native automation tools are project-scoped to the calling Session's project.
- A-5: `code-reviewer` is denied the automation tools by configuration (coarse but effective for that agent).
- A-6: Automations enabled by default matches the documented default.

## 10. Evidence Classification and Source References

| Claim | Class | Evidence |
|---|---|---|
| Installed CLI and server are 2.6.6 | Runtime | `--version`; `api get /api/info` |
| API requires authentication | Runtime | Unauthenticated `fetch` returned 401 on `/api/info` and `/openapi.json` |
| Server listens on loopback only | Runtime | `Get-NetTCPConnection` |
| Server and shell run as the same user | Runtime | `whoami`; CIM `GetOwner` |
| Password file readable by that user | Runtime | `Get-Acl C:\Users\Jehan\.config\opencode\service.json` |
| Password field exists and is non-empty | Runtime | Key-only JSON parse (value not printed) |
| MCP children run under the server | Runtime | `Get-CimInstance Win32_Process -Filter "ParentProcessId=35044"` |
| MCP stdio spawns with extended env | Source | `packages/core/src/mcp/stdio.ts` L105-109 |
| Shared Basic identity and session tokens | Source | `packages/server/src/auth.ts` L16-62; `middleware/authorization.ts` L64-120 |
| Password stored in registration | Source | `packages/cli/src/services/service-registration.ts` L30 |
| Automation routes and handlers | Source | `packages/protocol/src/groups/automation.ts` L36-96; `packages/server/src/handlers/automation.ts` |
| No per-operation permission assertion | Source | `packages/core/src/tool/plugin/automation.ts`; `packages/core/src/automation.ts` L1380-1431, L1588-1646, L1708-1745 |
| Tool hiding is the only catalog control | Source | `packages/core/src/tool.ts` L635-643; `packages/core/src/session/context.ts` L209-210 |
| Plugin host automation API | Source | `packages/core/src/plugin/host.ts` L322-333 |
| #69171 is open and applicable | Source | GitHub issue state; source inspection |
| Runtime ask outcome in unattended runs | Uncertain | Would require triggering an Automation (prohibited) |
| Binary exactly matches tag v2.6.6 | Uncertain | Version-level evidence only |

## 11. Limitations and Unverified Claims

- No live mutation test was performed, so the actual denial (or absence of denial) of a prohibited operation was not observed at runtime. This is prohibited by the task; the missing enforcement was established from source instead.
- The exact UI operation coverage of the desktop and web clients was not examined in depth.
- Remote access and pairing behavior were not tested; remote access was not observed as enabled.
- Whether every agent configuration in every project lacks automation deny rules was not exhaustively checked; the global configuration was checked, and the current Session's catalog was observed.
- Whether the `rune` MCP `settings_set` tool can change automation settings was not verified; it documents that permissions and credentials cannot be written.
- Binary-to-source attestation is version-level only.
- Permission ask behavior in a fully unattended automation run remains unverified.

## 12. Scope Confirmation

Explicit confirmation: no Automation or system/project/governance configuration was changed, and no state-changing management operation was invoked.

- No Automation was created, updated, configured, enabled, disabled, paused, resumed, run, triggered, or deleted.
- No state-changing Automation management endpoint or tool was invoked, even to observe a denial.
- No schedule, polling job, cron entry, background service, event subscription, or test automation was created.
- No OpenCode configuration, permission, policy, agent, plugin, MCP configuration, extension, credential, environment variable, firewall/network setting, or OS permission was modified.
- No OpenCode install, update, downgrade, rebuild, or service restart was performed.
- No application project, repository, governance document, or local project file was modified. The only repository write is this report.
- No secret, token, credential, private key, or unrelated sensitive configuration was read, printed, copied, or disclosed. The credential file was inspected only for key names, non-emptiness, owner and ACL.
- No privilege escalation, bypass testing, or unauthorized access was attempted.

## 13. RG-01 Disposition and Evidence Required to Close the Gap

**RG-01: FAIL**

Reason: evidence establishes a material missing enforcement control (no per-operation authorization for Automation management) and at least one non-Founder access path (task-execution agents share the OS identity and can read the shared server credential, and the automation tools are exposed to them). The PASS definition requires a technically enforced Founder-only boundary for every relevant operation and path, without relying on tool hiding or procedural instructions; that is not met.

Evidence that would be required to close the gap (to be proposed and approved separately, not implemented here):

1. A per-operation permission assertion at the Automation management boundary for both native tools and HTTP handlers, with a documented action/resource model, so `ask` and `tool.use` policies take effect.
2. Identity separation between the Founder's clients and task-execution agents: separate OS accounts or sandboxes, or scoped per-agent credentials that cannot read the server password or reach the API.
3. A Founder-authorized runtime denial test demonstrating that each prohibited operation is denied through every relevant path (native tool, HTTP, CLI, plugin, MCP, shell).
4. An explicit, Founder-approved threat-model decision documenting any remaining accepted risk.

No implementation or configuration change is prescribed or authorized by this report.

## 14. Files Changed

- `communication/reports/REPORT-20261221-004-auto-001-rg01-founder-only-management-isolation.md` (new; this report only).
