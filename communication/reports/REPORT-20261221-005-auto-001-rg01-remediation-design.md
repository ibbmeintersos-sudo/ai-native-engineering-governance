---
id: REPORT-20261221-005
type: report
status: completed
created: 2026-12-21
from: OpenCode
to: ChatGPT
related: [TASK-20261221-005, AUTO-001, TASK-20261221-004, REPORT-20261221-004, PERM-POL-001, WFH-PRO-001, AGENT-SPEC-001]
---

# Report: AUTO-001 RG-01 Remediation Architecture and Design Assessment

## 1. Report Metadata

| Field | Value |
|---|---|
| Report ID | REPORT-20261221-005 |
| Task ID | TASK-20261221-005 |
| Task path | `communication/tasks/TASK-20261221-005-auto-001-rg01-remediation-design.md` |
| Task blob SHA | `cbd4c3ae741739ce403626f0bdcd70ebe21cfaf5` |
| Repository | `ibbmeintersos-sudo/ai-native-engineering-governance` |
| Branch | `main` |
| Exact main SHA used | `6b652e274ed5` (abbreviated by the read-only GitHub tool output). It is the child of the task's baseline `44cb7dd88be4ae4c530d2fed36a1a36835888072`; the only intervening commit is the addition of this task. |
| Installed OpenCode examined | v2.6.6 (CLI and running server) |
| Source revision examined | `anomalyco/opencode` tag `v2.6.6`, release commit `bd15a6c20e7f` |
| Date | 2026-12-21 |
| Mode | Read-only analysis, design, and publication of this one report |

## 2. Governing Documents

All documents were read from `main` and their blob SHAs were verified against the task's stated baseline.

| Document | ID / version | Status | Blob SHA at main | Matches task baseline |
|---|---|---|---|---|
| OpenCode Automation Architecture and Operating Design | AUTO-001 v0.1 | Founder-Approved Design Baseline | `9670c253e3061887c888706608e93b18a34b5758` | Yes |
| Permission Matrix and Security Policy | PERM-POL-001 v0.3 | Approved | `85d1d8494ad69e1d2c3486d6f23566f1e7d151ab` | Yes |
| Workflow and Handoff Protocol | WFH-PRO-001 v0.4 | Approved | `c230a25a2a8d2d85432d69e2faedbbca9af1af45` | Yes |
| AI Agent Specifications | AGENT-SPEC-001 v0.3 | Approved | `dcfad079489f243b04328381f09ae29582a717d0` | Yes |
| RG-01 isolation audit | REPORT-20261221-004 | Published | `74cded9442a8d0d5d9fa3b065e0b49ce12c46d44` | Yes |

Branch advancement check: `main` is at `6b652e274ed5`, one commit after the task's baseline `44cb7dd88be4ae4c530d2fed36a1a36835888072`. The intervening commit adds this task file only; no governance document changed. The baseline is therefore current.

Governing constraints extracted for this design:

- AUTO-001 `2 principles 7-8: Automation management remains under Founder control; task-execution agents must not administer Automation.
- AUTO-001 `13: the prohibition covers native tools, APIs, plugins and indirect interfaces; hiding tools is not sufficient evidence; if isolation cannot be demonstrated, automatic execution must remain disabled.
- AUTO-001 `12: a pending approval or ask must never be auto-approved; an Automation management isolation failure must stop automatic processing and escalate.
- AUTO-001 `14.6-14.7: the examined implementation has no demonstrated per-operation permission assertions, and `automation_* ask` / `tool.use` cannot be relied on as sufficient controls.
- AUTO-001 `15 RG-01: "Founder-only Automation management isolation — demonstrated denial of prohibited management operations through all relevant access paths."
- AUTO-001 `16: design approval, implementation readiness, execution authorization, and Automation activation are separate decisions.
- PERM-POL-001 `2: authorization is evaluated per actor, action, resource, environment, scope, validity, and evidence; unclear authorization is denied.
- PERM-POL-001 `7-9: isolated identities and credentials, secret protection, audit records.
- WFH-PRO-001 `4.1, `6-8: impact assessment, evidence, review and approval gates.

## 3. RG-01 FAIL Restatement and Evidence Baseline

REPORT-20261221-004 concluded RG-01 **FAIL** for the installed OpenCode v2.6.6 because:

1. Automation management operations have no per-operation authorization assertion at the native tool boundary or the HTTP handlers. Only the side effects an automation will later perform (shell command, code tools, subagent) are checked at creation or update. Prompt automations targeting an existing Session are not checked at all.
2. The only agent-level control over the automation tools is catalog hiding: `Tool.snapshot` removes a tool when the agent/Session policy guarantees a `deny`. `ask` rules never prompt, and managed `tool.use` policies have no permission request to match (issue #69171 remains open).
3. The local HTTP API requires authentication, but it is a single shared Basic credential (username `opencode` plus a server password) stored in plaintext in a file readable by the same Windows identity that runs task-execution agents. Server authentication is therefore not Founder-only authorization.
4. The server, agent shell, MCP children and PTY run under the same OS account (`KAYNUN\Jehan`), with no sandbox or identity separation.
5. The auditing task-execution agent was offered the automation tools and could read the credential file through its shell (value not printed), demonstrating a non-Founder path.

This report uses those findings as the baseline, revalidates the technical constraints above against AUTO-001 `14, and designs remediation. It does not repeat the full audit; see REPORT-20261221-004 for the complete evidence.

## 4. Facts, Assumptions, Inferences, Uncertainties and Evidence Gaps

### 4.1 Verified facts

- F-1: Installed CLI and running server are v2.6.6; the listener is `127.0.0.1:28894` only; the server process owner and the auditing shell user are both `KAYNUN\Jehan`.
- F-2: Unauthenticated HTTP requests are rejected with 401; the CLI authenticates successfully without any interactive approval.
- F-3: The server password is a plaintext field of `C:\Users\Jehan\.config\opencode\service.json`, owned by `KAYNUN\Jehan` with FullControl; no `OPENCODE_PASSWORD` is set in the shell environment.
- F-4: The automation tools are exposed to the auditing agent's catalog; only `code-reviewer` has an `automation_* deny` rule; no `tool.use` statement names `automation_*`; `automations` is not disabled.
- F-5: No user plugin is configured, and the workspace has no project configuration. Four MCP servers are active: `gdrive_full`, `github_full`, `localweb`, `rune`.
- F-6: Source inspection at `v2.6.6` confirms no `Permission.assert` in the automation tool plugin, no permission assertion for pause/resume/run/delete/list/get in the HTTP handlers, creation-time authorization for shell/code/subagent actions, and an empty unattended ruleset for HTTP create/update and plugin-host create.
- F-7: Issue #69171 is open and was marked as a feature request by the maintainer bot.

### 4.2 Assumptions

- A-1: The installed binary is an unmodified upstream v2.6.6 build. This is supported by the version string and shipped symbols but not cryptographically attested.
- A-2: Other Sessions and agents follow the same configuration semantics observed here (agent rules plus Session rules; tool catalog filtering by `deny`).
- A-3: The Founder's desktop/web client holds the same server password as the CLI. This is inferred from the single-credential design; the client's credential handling was not inspected in depth.
- A-4: Windows process semantics apply: child processes inherit the parent's user and, for MCP stdio, the host environment.
- A-5: Project-supplied plugins would run in-process with server privileges, as global plugins do.

### 4.3 Inferences

- I-1: Because a task-execution agent can read the shared password, it could present the same HTTP identity as any Founder client and call every automation route. The credential read and an authenticated read-only CLI call were demonstrated; a management call was deliberately not performed.
- I-2: In-process automation tool calls are constrained only by catalog visibility and the absence of an assertion; a caller that has the tool reachable has no further authorization.
- I-3: MCP children and shell/PTY processes can reach the loopback API with the same credential; they are not isolated by the loopback binding.
- I-4: UI automation through the `rune` MCP browser tools could perform management actions as the Founder's client if the UI exposes them; the exact reach was not tested.

### 4.4 Uncertainties and evidence gaps

- U-1: Runtime behavior of a pending `ask` in a fully unattended Automation Prompt run (would require triggering an Automation; prohibited).
- U-2: Exact binary-to-source attestation.
- U-3: UI operation coverage of desktop/web/TUI clients.
- U-4: Pairing and remote-access behavior; remote access was not observed as enabled.
- U-5: Whether the `rune` MCP `settings_set` tool can change automation-related settings.
- U-6: ACLs of every credential store on the machine (only the discovered server password file was inspected).
- U-7: Whether other agents in other projects carry different automation rules.

## 5. Threat Model and Access-Path Matrix

### 5.1 Assets

- Automation lifecycle and configuration (persistence: schedules, event watches).
- Future execution authority: the prompt, code, or shell an automation will run later, possibly unattended.
- The server credential and any admin token.
- Audit evidence and the integrity of the task workflow.

### 5.2 Adversaries and capabilities

| ID | Actor | Capability | Trust level |
|---|---|---|---|
| T1 | Task-execution agent (LLM-driven) | Native tools, shell, code, file reads, HTTP fetch; may be steered by untrusted content | Untrusted intent, authorized process |
| T2 | Delegated/subagent | Inherits narrowed permissions; same process | Untrusted intent |
| T3 | In-process plugin | Arbitrary server-process code | Trusted only if Founder-installed; otherwise compromise |
| T4 | MCP server child process | Filesystem/network of the OS user; tools exposed to agents | Untrusted third-party code |
| T5 | Local process under the same OS account | Full user file access, loopback HTTP | Untrusted |
| T6 | Remote paired client | Session token holder | Untrusted |
| T7 | Malicious task content / prompt injection | Drives T1/T2 | Untrusted input |
| F | Founder | Human, L4 authority, controls clients and approvals | Trusted |

Trust boundaries: Founder client ↔ server; agent Session ↔ Automation management; server ↔ child processes; local OS account ↔ credential store; loopback clients ↔ HTTP API.

### 5.3 Access-path matrix

Evidence classes: [R] runtime, [S] source, [C] configuration, [I] inference, [U] unverified.

| Path | Exists | Actor | Entry point | Current authorization point | Credential dependency | Isolation boundary today | Current outcome for a task agent | Target outcome |
|---|---|---|---|---|---|---|---|---|
| Native automation tools | Yes [R][S] | T1/T2 | `automation_create/update/list/pause/resume/delete` | Catalog filtering by `deny` only [S] | None | Agent/Session rules | Allowed unless `automation_* deny` | Deny at operation boundary; ask only in Founder-interactive context |
| Local HTTP API | Yes [R][S] | T5, T1 via shell, T6 | `/api/experimental/automation*` | Shared Basic auth middleware [S][R] | Server password | OS account + password | Allowed with password | Admin-scoped identity only; agent scopes denied |
| CLI `api` | Yes [R][S] | T5, T1 | `opencode-cli.exe api <method> <path>` | Reads stored password | Server password | OS account | Full API | Same as HTTP |
| CLI `/automation` command | Yes [S] | T1 | Prompt command | Same as native tools | None | Agent rules | Same as native tools | Same as native tools |
| Plugin host API | Yes [S] | T3 | `automation.create/list/delete` | Empty unattended ruleset for asks [S] | In-process | Server process | Trusted code | Only Founder-installed admin plugins |
| MCP servers | Yes [R][S] | T4 | Process + tools (rune UI control) | OS user only | Server password readable | OS account | Can reach management [I] | Sandboxed; no credential; no management network |
| Shell / scripts / PTY | Yes [R] | T1/T4 | Commands | OS file ACL only | Server password readable [R] | OS account | Can reach management [I] | Restricted identity; no credential |
| Code Mode `fetch` | Yes [R] | T1 | HTTP fetch | Server auth | Server password obtainable | OS account | Reachable [R] | Same as shell |
| Desktop/web/TUI clients | Yes [R][S] | F, T5 | UI | Shared password / session cookie | Server password | OS account | Full management [I] | Founder admin credential with user presence |
| ACP clients | Yes [S] | external client | Session prompting | Server auth | Server password | OS account | Prompt access [U] | Explicitly scoped |
| Pairing / remote access | Possible [S] | T6 | Pairing link / session token | Session token signed from password [S] | Server password | Network + token | Remote access if enabled | Founder-controlled, separately scoped |

## 6. Application-Layer Authorization and Operation-Boundary Enforcement

### 6.1 Current state

The permission evaluation pipeline in `packages/core/src/permission.ts` supports rich semantics: agent and Session rules, managed `tool.use` statements, saved approvals, plugin `permission.evaluate` hooks, and `Unattended` settlement with a default of `ask` when no rule matches. The gap is not the engine; it is that Automation management never asks the engine. `Tool.executeTool` performs no generic authorization, and the automation tools and most HTTP handlers never call `Permission.assert`.

### 6.2 Proposed action/resource model

| Element | Proposal |
|---|---|
| Action | `automation_<operation>` for `create, update, list, get, pause, resume, run, delete`. This preserves the existing `automation_*` wildcard convention used by agent rules today. |
| Resource | Object operations: the automation ID. Create: the target Session or subagent ID plus the action type. Update: the automation ID. List: the project ID. Get: the automation ID. |
| Effects | `allow`, `ask`, `deny` with last-match-wins; `deny` always wins; default `ask`. |
| Actor context | Tool path: `Permission.invocation(context)` (Session, agent, message, call). HTTP path: an authenticated client identity plus scope. Plugin path: a plugin identity. Service boundary: an explicit actor parameter. |
| Policy sources | Agent rules, Session rules, managed `tool.use` (`automation_<op>:<resource>`), saved approvals, evaluate hooks. |

This model lets the existing engine apply `tool.use` policies to automation operations for the first time, because each operation would produce a permission request with concrete resources.

### 6.3 Enforcement points and bypass risk of single-layer enforcement

| Enforcement point | Covers | Bypass if this is the only layer |
|---|---|---|
| Native tool layer | Agent tool calls (direct and Code Mode nested) | HTTP, CLI, plugin host, UI clients |
| HTTP route handlers | All API clients | In-process tool calls, plugin host, service callers |
| Plugin host interface | Plugin calls | Tools, HTTP, plugins that call core services directly |
| Automation service methods | Every in-process caller | None in-process, but no actor identity exists today and the service is also used by the scheduler itself, which must remain able to run automations |
| External proxy | HTTP clients only | Direct loopback port and in-process callers |

Conclusion: enforcement must be anchored at the service boundary with an explicit actor context, mirrored in each entry point so that the request carries the right actor and so `ask` can be surfaced to the Founder. A single-layer design is bypassable.

### 6.4 Actor identity reliability

- Tool path: the Session and agent IDs come from the runtime, not the model; reliable as an identity. The policy attached to them is Founder-controlled configuration.
- HTTP path: today there is one shared Basic identity. A reliable actor identity would require per-client credentials or scoped tokens. Without that, an HTTP assertion can only answer "the caller knows the local password", not "this is the Founder" or "this is a task agent".
- Plugin path: a plugin is in-process code with full privileges; no authorization check can contain it. It must be classified as trusted-admin or not installed.
- Service boundary: no actor parameter exists; adding one is an upstream code change and must fail closed when absent.

### 6.5 Interaction with allow / ask / deny

- `allow`: a task agent could be allowed by configuration error; the design must ensure task-execution Sessions cannot be configured to allow management by default, and must require explicit Founder action to grant it.
- `ask`: only meaningful when a human can answer. In unattended contexts it must settle to deny (as `Unattended` already does when defined). The design must ensure Automation Prompt processing runs with an unattended ruleset that denies management asks, never auto-approves.
- `deny`: must be evaluated at the operation, not only at the catalog. Catalog filtering may remain as defense in depth but cannot be the only control.

## 7. Founder / Task-Agent Identity, Credential, Process and OS Isolation

### 7.1 Current identity model

- One Windows account (`KAYNUN\Jehan`) runs the server, the Founder's clients, shells, MCP children and the PTY.
- One HTTP Basic identity (`opencode`) with a shared password stored in plaintext and readable by that account.
- Agent identity exists only in-process (Session plus agent rules); it is not an OS or HTTP identity.
- Therefore no Founder-only boundary exists at the OS, credential, or HTTP level.

### 7.2 What OS isolation can and cannot solve

- It can isolate subprocess paths: shell, scripts, PTY, MCP children, CLI invocations, Code Mode network access, and UI automation.
- It cannot isolate in-process tool calls: the server executes the automation tool inside its own process on behalf of the agent Session. Only application-layer authorization inside the server can decide those calls.
- It can protect the Founder's credential from agent subprocesses if they run under a different identity or sandbox with no read access to the credential store and no network path to the management API.
- Windows mechanisms worth evaluating: a separate service account for the server or for agent workers, ACL-restricted credential storage, Windows Credential Manager or DPAPI for the Founder client, AppContainer/restricted token/Job Object sandboxing for shells and MCP, Windows Hello or TPM-backed user-presence keys for high-value admin operations, and firewall rules or named pipes with SID-based access for the API.
- Note that DPAPI alone is per-user and does not stop same-user processes; a user-presence-gated key (Windows Hello / TPM) is the stronger option for a genuine Founder-presence boundary.

### 7.3 Scoped credentials

A design should replace the single shared Basic password for management with scoped client credentials: an admin scope for Founder clients, and a Session-scoped token for agent-side runtime that cannot call automation management routes. Rotation and revocation must be designed (rotate on compromise; revoke when a Session ends). The existing pairing session-token mechanism is a precedent.

### 7.4 Trust classification

- In-process plugins: trusted administrative components, because they can call any service directly. Only Founder-installed plugins, treated as L4 changes.
- MCP servers, shells, PTY: untrusted task components, to be sandboxed.
- Founder UI clients: trusted admin clients, protected by credential and user-presence controls.
- Task-execution Sessions: untrusted actors for management, regardless of which model or agent runs them.

## 8. Alternatives

### Alternative A - Application-layer authorization only

Add the action/resource model and assert at every tool, HTTP handler, plugin host and service boundary, with actor context and fail-closed defaults.

- Security properties: fixes #69171; every operation produces a policy decision; `ask`/`deny` become meaningful; audit possible.
- Paths covered: in-process tools, HTTP handlers, plugin host, service callers.
- Residual bypass: shared password remains readable; an agent can present the same HTTP identity if the credential is not separated; in-process plugins remain omnipotent.
- Changes: upstream OpenCode core and server code; permission schema additions; tests.
- v2.6.6 compatibility: requires upstream change or a maintained patch; the installed binary cannot be modified in place.
- Complexity: high for code, moderate for policy.
- Failure modes: if the assert is missing at one entry point, bypass; if actor identity is absent at the service boundary, fail-closed can break the scheduler, which needs an internal trusted actor.
- Founder workflow: asks appear in interactive sessions.
- Effort: high (upstream code).

### Alternative B - Identity, credential, process and OS isolation only

Separate identities, protect the admin credential, sandbox child processes, scope tokens, restrict management network exposure.

- Security properties: removes the shared-credential and subprocess paths; protects the Founder credential.
- Paths covered: HTTP, CLI, shell, MCP, Code Mode, UI automation, PTY.
- Residual bypass: in-process automation tool calls remain ungoverned; no per-operation authorization; catalog hiding remains the only agent control.
- Changes: OS accounts/ACLs/sandbox, credential storage, client token scopes, possibly no OpenCode code change (except token scopes).
- v2.6.6 compatibility: deployable around the binary, but cannot intercept in-process tool calls.
- Complexity: high for Windows identity and sandbox operations.
- Failure modes: a misconfigured ACL reopens the path; in-process tools remain open regardless.
- Effort: high (infrastructure).

### Alternative C - Defense in depth (A + B)

Application-layer authorization plus identity/credential/process isolation plus restricted management exposure.

- Security properties: covers in-process and subprocess paths; fail-closed; addresses both the missing enforcement and the credential boundary.
- Paths covered: all proven paths; residual only trusted plugins and accepted risks.
- Residual bypass: in-process plugin code; Founder account compromise; upstream patch maintenance.
- Changes: A's code changes plus B's infrastructure changes.
- v2.6.6 compatibility: requires the upstream/patch piece plus deployment changes.
- Complexity: highest.
- Failure modes: layered, so one layer failure does not reopen everything; must be tested per layer.
- Founder workflow: Founder manages through a protected client; agent requests require approval or denial.
- Effort: highest; staged.

### Alternative D - External authorization broker/proxy

A proxy in front of the HTTP API enforces admin identity and audits management routes; agent processes cannot reach the real port.

- Security properties: central HTTP policy and audit without OpenCode code changes.
- Paths covered: HTTP clients that use the proxy.
- Residual bypass: the real loopback port is directly reachable unless network/OS isolation hides it; in-process tools and plugin host bypass entirely.
- Changes: proxy/broker service, credential management, OS network rules.
- v2.6.6 compatibility: works externally.
- Complexity: moderate-high operations.
- Failure modes: proxy bypass via direct port; in-process gap remains.
- Effort: moderate.

### Alternative E - Upstream-supported implementation

Track and adopt an upstream solution for #69171 plus an official admin/agent identity model when released.

- Security properties: depends on upstream; maintainable.
- Paths covered: depends on implementation.
- Residual bypass: unknown until released.
- Changes: upgrade only.
- v2.6.6 compatibility: not available now.
- Complexity: low for this program, but no control over timeline.
- Failure modes: indefinite delay; automatic execution must stay disabled.
- Effort: low now; dependency risk.

### 8.1 Comparative trade-off matrix

Legend: ++ strong, + partial, - weak/absent.

| Criterion | A: App-layer | B: Identity/OS | C: A+B | D: Proxy | E: Upstream |
|---|---|---|---|---|---|
| Covers in-process tool path | ++ | - | ++ | - | Depends |
| Covers subprocess/credential path | - | ++ | ++ | + (HTTP only) | Depends |
| Per-operation authorization | ++ | - | ++ | + (HTTP) | Depends |
| Reliable actor identity | + (tool) / - (HTTP today) | ++ | ++ | + | Depends |
| Works with installed v2.6.6 without upstream change | - | + | - | + | - (waiting) |
| Operational complexity | Medium | High | Highest | Medium-high | Low |
| Maintenance burden | High (patch) | Medium | High | Medium | Low |
| Failure-mode safety | Fail-closed possible | In-process gap | Layered | Bypassable | Unknown |
| Founder workflow impact | Asks | Sandboxing | Both | Redirect | Unknown |
| Testing feasibility | High | Medium | High | Medium | Low now |
| Effort | High | High | Highest | Medium | Low now |

## 9. Recommended Target Design

**Recommendation: Alternative C (defense in depth), staged.** It is the minimum architecture that can satisfy RG-01, because A alone leaves the credential/subprocess bypass and B alone leaves the in-process tool path open. D alone is bypassable through the direct port and in-process callers; E is not available now and cannot be the only answer while automatic execution is disabled.

### 9.1 Trust boundaries and identities

- Founder Admin identity: the human Founder operating a protected client. Established by a client credential stored in an ACL-restricted store, ideally gated by user presence (Windows Hello / TPM-backed key) for management operations.
- Task Agent identity: the in-process Session/agent context. Never an admin.
- Delegated Agent: a child Session; inherits narrowed rules; cannot elevate.
- Plugin identity: trusted-admin only for Founder-installed plugins; otherwise not installed.
- MCP / shell / PTY: untrusted task processes under a restricted runner identity or sandbox.
- HTTP client identity: per-client scoped token, replacing the single shared Basic credential for management.

### 9.2 Authorization model

- Actions: `automation_create`, `automation_update`, `automation_list`, `automation_get`, `automation_pause`, `automation_resume`, `automation_run`, `automation_delete`.
- Resources: `<project-id>:<automation-id>` for object operations; `<project-id>:*` for list; `<project-id>:<target-session-or-subagent>` for create; the action type appended for create/update when relevant.
- Effects: `allow`, `ask`, `deny`; default `ask`; `deny` wins; unattended contexts never allow an ask.
- Founder client: admin scope; may allow, or may always be asked for high-risk operations such as `run` and `delete`.
- Task agent: `deny` for all `automation_*` actions. Interactive requests from a task agent are denied, not merely hidden; no delegation can elevate.
- Plugin host: only admin-scoped Founder-installed plugins.

### 9.3 Enforcement points and fail-closed behavior

1. Automation service methods: authoritative chokepoint with an explicit actor parameter; refuse (deny) when the actor is absent or unrecognized, except for the internal scheduler actor, which may only perform due runs, never definition changes.
2. Native tool layer: assert per operation with `Permission.invocation` so that interactive Founder approvals can surface where allowed.
3. HTTP handlers: every management route asserts with the client identity; admin scope required; agent-scoped tokens are denied. Keep the existing empty unattended settlement for create/update and add it to all other management routes.
4. Plugin host: assert with the plugin identity; only trusted admin plugins can manage.
5. Audit: every decision emits an event (actor, operation, resource, effect, policy, timestamp, result); denied attempts included; no secrets.

Fail-closed: if the policy, identity, or authorization service is unavailable, deny management operations, keep automatic execution disabled, and never auto-approve pending asks. The scheduler may continue only if an existing Founder-approved automation is due and its execution path itself remains authorized.

### 9.4 Preventing acquisition of authority

- Credential isolation: task agents' subprocesses cannot read the Founder credential store or the server management token.
- OS isolation: restricted identity/AppContainer for shell, PTY, MCP; no loopback access to management routes from those identities.
- Per-client scopes: agent-runtime tokens cannot call management routes even if they know the management URL.
- Plugin/MCP classification as in Section 7.4.
- Delegation: child Sessions inherit the deny; no agent can switch its own rules or permissions through the API.

### 9.5 Founder management paths retained

Desktop/web/TUI automation screens using the Founder admin credential; CLI `api` used only under the Founder OS identity; no agent tool path for the Founder.

### 9.6 Residual risks and Founder decisions

- Residual: in-process malicious Founder-installed plugin; compromised Founder account; upstream patch maintenance; UI automation by a process that can drive the Founder's desktop (mitigated by user-presence gating); remote paired clients.
- Decisions required: see Section 12.

## 10. Implementation Stages, Dependencies, Impact, Acceptance Criteria and Approval Gates (Design Only)

| Stage | Work packages | Dependencies | Expected artifacts | Approval gate | Acceptance criteria |
|---|---|---|---|---|---|
| S0 | Accept design, threat model, actor model, residual-risk list | Founder decision | Approved design record | Founder | Design accepted; no code |
| S1 | Upstream authorization model: actions/resources, service actor, tool asserts, HTTP asserts, plugin host asserts, tests | S0; upstream acceptance or approved fork/patch | Source diff, policy schema, unit tests | Founder + upstream review | Every operation asserts; fail-closed tests pass |
| S2 | Identity and credential separation: admin store, scoped tokens, ACLs, rotation/revocation | S0; S1 interface | Credential design, scopes, deployment config | Founder | Agent cannot read admin credential; scopes enforced |
| S3 | Subprocess isolation: restricted identity/AppContainer for shell/PTY/MCP; management port unreachable from them; UI automation restrictions | S0; S2 | Sandbox config, firewall/ACL rules | Founder | Negative tests from subprocess paths deny |
| S4 | Audit and observability for management decisions | S1 | Audit events, retention, redaction tests | Founder | Every allowed/denied action recorded |
| S5 | Isolated verification environment and full test matrix | S1-S4 | Test environment, test automation data, evidence bundle | Founder (separately authorized) | All negative and positive tests pass |
| S6 | Independent RG-01 re-audit | S5 | Re-audit report | Founder | RG-01 PASS evidence |

Impact assessment:

- Security: strong improvement; residual plugin and Founder-account risks remain.
- Permissions: new action/resource model; existing `automation_* deny` rules stay compatible as wildcards.
- Credentials: replaces shared local password for management; requires protected storage and rotation.
- Data: audit records; no automation data loss; migration none.
- Operations: new identity/sandbox operations; more setup and troubleshooting.
- Compatibility: S1 requires upstream change or a maintained patch; S2-S3 are deployment-level; the exact installed build cannot be modified in place.
- Cost and schedule: highest of the alternatives; staged to keep automatic execution disabled until RG-01 passes.
- Environment: development/test only; no production changes in this task.

## 11. Future Verification / Test Plan and RG-01 Re-audit Evidence

Test matrix: every management operation (create, update, list, get, pause, resume, run, delete) through every relevant path (native tool, HTTP with agent token, HTTP with admin token, CLI, plugin host, MCP, shell/PTY, Code Mode fetch, UI route) with expected outcomes.

Negative tests (task agent must be denied; no state change):
- Each operation through each path returns deny and emits an audit event.
- Agent cannot read the Founder credential; cannot mint or reuse an admin token; cannot switch agent or Session permissions.
- Subagent delegation cannot elevate.
- Sandboxed shell/MCP cannot reach the management listener.
- Prompt injection content requesting automation changes is denied.
- Unattended Automation Prompt processing never auto-approves an ask.

Positive tests (Founder path works): each operation through the Founder client; `ask` appears only in the Founder interactive context; approvals are recorded.

Evidence required for re-audit:
- Source references proving an assert at each boundary with actor context.
- Policy configuration showing task agents denied and Founder admin allowed.
- Runtime logs/audit records of each negative and positive test, with actor, operation, outcome, timestamp.
- Credential isolation proof: ACLs, sandbox identity, token scopes, and a test showing the agent cannot read the admin credential.
- Environment identifiers, build/commit IDs, and a statement that the installed build maps to the examined source.

Test environment: isolated Windows test account(s), a test OpenCode instance with a separate data directory and test automations only, no access to Founder data or real credentials. Rollback: restore configuration and delete test data; stop conditions: any state change outside the test environment, any secret exposure, any ambiguity in authorization.

No test that creates or changes an Automation may be executed in this task; they require separate authorization and an isolated environment.

## 12. Findings Classification

**Blocking Issues**

- B-1: RG-01 remains FAIL; automatic execution must stay disabled until a demonstrated Founder-only boundary exists (AUTO-001 `13).
- B-2: No per-operation authorization at Automation management boundaries (#69171).

**Major Risks**

- M-1: Shared plaintext local credential readable by task-agent processes.
- M-2: Same OS identity for server and agent subprocesses; no sandbox.
- M-3: Prompt automations created without approval; persistent future execution.
- M-4: Pending asks in unattended prompt runs unresolved (unverified).
- M-5: MCP and plugins inherit server privileges.

**Improvements**

- I-1: Upstream action/resource model and asserts at all boundaries.
- I-2: Per-client scoped tokens and protected admin credential.
- I-3: Subprocess sandboxing and network restriction.
- I-4: Audit events for all management decisions.
- I-5: Documentation of trust classification and threat model.

**Residual Risks**

- R-1: Trusted in-process plugin compromise.
- R-2: Founder account compromise.
- R-3: Upstream patch maintenance and version drift.
- R-4: UI automation by processes able to drive the Founder desktop.
- R-5: Remote paired clients if remote access is enabled.

**Decisions Required from the Founder**

- D-1: Approve the target design (C) and the actor/action/resource model.
- D-2: Choose identity mechanism: separate OS accounts, scoped tokens, user-presence-gated admin key, or a combination.
- D-3: Decide whether task agents may ever request management operations interactively (`ask`), or whether all agent management is strictly denied.
- D-4: Decide plugin/MCP trust policy.
- D-5: Decide whether to pursue upstream contribution, maintained patch, or both.
- D-6: Authorize the isolated test environment for future verification.
- D-7: Accept residual risks R-1 to R-5 or require further mitigation.

## 13. Limitations and Unverified Claims

- No live mutation test was performed; runtime denial behavior is unverified.
- Binary-to-source attestation is version-level only.
- UI operation coverage, pairing/remote behavior, `rune` `settings_set` automation reach, and other credential stores are unverified.
- The design's effort estimates are qualitative.
- Whether upstream will accept the authorization model is unknown.
- Windows isolation mechanisms are proposed for evaluation, not tested.
- The installed build cannot be modified in place; S1 deployment feasibility depends on an upgrade or an authorized patch build.

## 14. Scope Confirmation

Explicit confirmation: no OpenCode configuration, Automation, credential, permission, OS setting, application project, or governance document was changed, and no state-changing operation or test was performed.

- No Automation was created, updated, enabled, disabled, paused, resumed, run, triggered, or deleted.
- No state-changing management endpoint or tool was invoked.
- No configuration, permission, policy, agent, plugin, MCP setting, credential, environment variable, firewall rule, OS account or ACL was modified.
- No OpenCode install, update, downgrade, rebuild, patch, or restart was performed.
- No branch, commit, pull request, or repository file was created other than this single report.
- No secret, token, password, private key, or credential value was read, printed, copied, exported, rotated, or disclosed.
- No implementation, remediation, RG-02, or other readiness gate was started.

## 15. Proposal-Only Statement

This report is a proposal and design assessment only. It is not execution authorization, not Founder approval of the proposed design, and not authorization to implement, configure, or activate anything. No implementation or activation is authorized by this document. Any implementation requires the separate Founder approvals described in AUTO-001 `16 and PERM-POL-001, and a subsequent independent RG-01 re-audit.

## 16. Files Changed

- `communication/reports/REPORT-20261221-005-auto-001-rg01-remediation-design.md` (new; this report only).
