---
id: REPORT-20261221-003
type: report
status: completed
created: 2026-12-21
from: OpenCode
to: ChatGPT
related: [TASK-20261221-003, TASK-20261220-002]
---

# Report: OpenCode Automation Governance Path Review

## 1. Summary

Final conclusion: **PARITY ESTABLISHED**

A task delivered through a native Automation Prompt follows the same effective Session, agent, permission, policy and tool-authorization path as a task submitted directly by a user to an OpenCode Session. The two entry points converge on the same durable Session inbox and the same Session runner, and the delivered prompt becomes an ordinary user-role model message.

Two qualifications do not change that conclusion but matter for governance:

- The `automation` management tools do not assert a permission action of their own, so `automation_* ask` rules never prompt and `tool.use` policies have no permission request to match. Issue #69171 remains open and still applies to v2.6.6 by source inspection. A `deny` rule only hides the tools from the catalog.
- An Automation Prompt run supplies no `Permission.Unattended` settlement, so a permission `ask` raised by the delivered work behaves exactly like an interactive ask: it waits for a client reply. What happens to that wait in a fully unattended run was not verified at runtime, because the task prohibits triggering automations.

Examined: installed OpenCode **v2.6.6**; upstream source `anomalyco/opencode` at tag `v2.6.6` (release commit `bd15a6c20e7f`).

No Automation, configuration, permission, policy, agent, project or local file was created or changed. The only write is this report.

## 2. Task and Pre-Execution State

| Field | Value |
|---|---|
| Task | `communication/tasks/TASK-20261221-003-opencode-automation-governance-path-review.md` |
| Task blob SHA | `9e8ca2e972fdf607049ce3fe885abff0e1889374` |
| Repository / branch | `ibbmeintersos-sudo/ai-native-engineering-governance` / `main` |
| `main` SHA observed before processing | `ed05eeb69405` (abbreviated) |
| Installed OpenCode CLI | `C:\Users\Jehan\AppData\Roaming\rune-opencode.stable\cli\2.6.6-x64-f91d737a6ff1\opencode-cli.exe` |
| Installed version | `2.6.6` (CLI and running server) |
| Source revision examined | `anomalyco/opencode` tag `v2.6.6`, commit `bd15a6c20e7f` |
| Mode | Read-only investigation (L0-L1) plus publication of one report |
| Report path before write | Did not exist (HTTP 404 pre-write check) |

Authorization: the Founder instructed OpenCode in the current session to execute this task. The task authorizes read-only inspection of the installed OpenCode version and corresponding source, plus publication of one report at the path above. No step required a state change. Where proving a behavior would have required creating or triggering an Automation, the behavior is marked unverified and the test was not performed.

## 3. Installed Version and Source Revision

### 3.1 Installed version (runtime evidence)

| Check | Result | Method |
|---|---|---|
| CLI version | `opencode v2.6.6` | `opencode-cli.exe --version` |
| Running server version | `2.6.6` | `opencode-cli.exe api get /api/info` (read-only GET) |
| Automation tool name shipped | `automation_create` found | read-only ripgrep over the installed binary |
| Unattended mechanism shipped | `@opencode/Permission/Unattended` and the denial text "Permission ... needs approval, and nobody is present to give it" found | read-only ripgrep over the installed binary |

### 3.2 Source revision (source evidence)

- Upstream repository: `https://github.com/anomalyco/opencode` (the former `sst/opencode` location redirects there; default branch `dev`).
- Tag `v2.6.6` resolves to release commit `bd15a6c20e7f` ("release: v2.6.6", 2026-12-20T06:36:25Z). Root `package.json` at that tag declares `"version": "2.6.6"`.
- Source references below use the form `https://github.com/anomalyco/opencode/blob/v2.6.6/<path>#L<line>`.

### 3.3 Mapping caveats

- The install-path token `f91d737a6ff1` is not a commit in the upstream repository (a file read at that ref returns "No commit found for the ref"), and it does not appear in the binary. It is treated as a build/channel identifier, not a source revision.
- The installed binary is a `rune-opencode.stable` channel build. The repository's `patches/` directory at `v2.6.6` contains only third-party dependency patches (AI SDK providers, MCP client, Solid, Vite, Bun PTY, and similar), with no core-logic patch. No cryptographic attestation ties the binary to tag `v2.6.6`; the version string and shipped symbols are the available evidence. Conclusions about v2.6.6 apply to the installed binary only insofar as it is an unmodified v2.6.6 build. This remains an uncertainty.

## 4. Direct-Prompt vs Automation-Prompt Execution Path

### 4.1 Path comparison

| Stage | Direct user prompt | Automation Prompt |
|---|---|---|
| Entry | HTTP `session.prompt` (server handler L351) → `Session.prompt` | Automation `runAction` prompt case (automation.ts L758-789) |
| Pre-processing | `SessionPrompt.prepare` (prompt.ts L34): `session.prompt` plugin hook, attachment/skill materialization | None; plain text plus metadata |
| Durable admission | `admission.admit` (session.ts L194), type `user` | `sessions.synthetic` (synthetic.ts L10) → `inbox.admit`, type `synthetic` |
| Runner | Session runner | Same runner |
| Agent selection | `SessionContext.select` → `agents.select(session.agent)` (context.ts L199-210) | Same for the target Session; the run child's agent for subagent targets |
| Permission policy source | Agent permissions + Session permissions (context.ts L209-210) | Same |
| Tool catalog | `Tool.snapshot` filtered by that policy (tool.ts L635-643) | Same |
| Tool execution | `Tool.executeTool` → leaf `Permission.assert` | Same |
| `ask` handling | Pending request, answered by a client | Same; no `Unattended` context |
| LLM message role | `user` | `user` (to-llm-message.ts L383-384) |

### 4.2 Direct user prompt

1. The HTTP handler `session.prompt` (`packages/server/src/handlers/session.ts` L351) calls `Session.prompt` (`packages/core/src/session/session.ts` L173).
2. `Session.prompt` runs `SessionPrompt.prepare` (`packages/core/src/session/prompt.ts` L34), which triggers the plugin hook `("session", "prompt")`, materializes attachments and skills, and produces an inbox item of type `user`.
3. The item is admitted to the durable Session inbox (`session.ts` L194) and the runner wakes.
4. The runner selects context with `SessionContext.select` (`packages/core/src/session/context.ts` L205): `agents.select(session.agent)` (L199-203), policy from agent plus Session permissions (L209-210), and `registry.snapshot(policy, ...)` (L239).
5. When the model calls a tool, `Tool.executeTool` (`packages/core/src/tool.ts` L315) performs no generic authorization. The tool leaf asserts its own permission (documented in `packages/core/src/tool/AGENTS.md`: the registry "performs no execution authorization").
6. The leaf calls `Permission.assert` with the canonical invocation context (`packages/core/src/permission.ts` L357). `evaluateInput` (L254) evaluates agent/Session rules, managed `tool.use` policies, saved approvals, the plugin `permission.evaluate` hook, and - when defined - `Unattended` settlement. On `ask` without `Unattended`, a pending request is published and the call waits for `permission.reply`.

### 4.3 Automation Prompt

1. A trigger (timer, cron, event, or manual run) calls `runAction`; the prompt case is `packages/core/src/automation.ts` L758-789.
2. `promptTarget` (L556-600) resolves the target Session (see Section 5).
3. `admit` (L724-755) delivers the text through `sessions.synthetic({ sessionID, id, text, description, delivery: "steer", metadata: { source: "automation", automation: { ... } } })`.
4. `SessionSynthetic.make` (`packages/core/src/session/synthetic.ts` L10) admits the item to the same inbox (type `synthetic`) and pokes the same runner.
5. The Session runner processes it with the same `SessionContext.select`, agent resolution, tool snapshot and leaf permission checks. `to-llm-message.ts` (L383-384) maps a `synthetic` message to a user-role model message, exactly like a `user` prompt.

### 4.4 Convergence and divergence

Converges: durable admission, runner, agent selection, permission policy source, tool catalog filtering, tool execution, `ask` handling and LLM role.

Diverges:

- The `session.prompt` plugin hook (with attachment and skill materialization) runs only on the direct path. The synthetic path admits text directly, so plugins that transform or veto user prompts do not see automation-delivered prompts. Plugins can still observe the resulting Session events.
- Metadata: automation-delivered messages carry `source: "automation"` and run details. No automation-specific branch was found in the permission or runner code, so this metadata does not alter authorization.

## 5. Target Session, Agent Identity and Effective Configuration

- Default target: `defaultTarget` (automation.ts L226-227); when `to` is omitted, the owner Session is the target.
- `to.session`: the Session must exist, belong to the same project, and be open (`promptTarget` L556-562).
- `to.subagent`: `subagent()` (L343) resolves the agent and model. Each run creates a child Session with a deterministic ID (`runSessionID(record.id, runCount+1)`), parent the owner Session, agent the target subagent, and model `to.model ?? agent.model ?? owner.model` (L574-581). Before accepting it, the service checks the child's parent, agent, project and model, and that its location and permissions still match the owner (L584-599). At creation, the `subagent` permission is asserted for the target agent using the creating Session's invocation; an ask is settled as denied (L377-392).
- Agent identity for a prompt run: the target Session's own agent. The automation neither switches the agent nor injects a different one.
- Effective configuration: the target Session's permissions narrowed by its agent's rules. For `code` actions the owner Session's agent and permissions apply (L793-816). For `shell` actions the stored command was approved at creation in the owner Session's context and runs in the automation's directory without rechecking (`packages/core/src/automation/shell.ts` L60-61).
- `update` reauthorizes only when the action or trigger changes, and only the owning Session may change an action or trigger approved there (automation.ts L1609-1630).

## 6. Permission and Policy Enforcement, Including Unattended `ask`

### 6.1 Evaluation pipeline

`evaluateInput` (`packages/core/src/permission.ts` L254) evaluates, in order: configured agent/Session rules; managed `tool.use` deny statements; saved approvals as fallback; the plugin `permission.evaluate` hook; and `Unattended` settlement. When no rule matches, `PermissionPolicy.evaluate` defaults to `ask` (`packages/core/src/permission/policy.ts`).

### 6.2 Unattended semantics

- `Permission.Unattended` is a context reference (permission.ts L72). When defined, a would-be `ask` is settled by the unattended rules: it becomes `allow` only if those rules explicitly allow it (configured rules are still evaluated first), otherwise `deny` with "Permission ... needs approval, and nobody is present to give it".
- Supplied at:
  - HTTP automation create/update: empty ruleset, so asks are denied (`packages/server/src/handlers/automation.ts` L14-27 and L28-42).
  - `code` automation runs: the actions approved at creation are restated as allow, followed by the scoped rules so a scoped `ask` still needs a person (`packages/core/src/automation/code.ts` L213-228, L257).
  - Plugin-host automation creation: empty ruleset (`packages/core/src/plugin/host.ts` L329).
  - MCP watch authorization: allow for that server and event (automation.ts L1093-1101).
- Not supplied for the delivered Automation Prompt: a repository code search for `Permission.Unattended` (used for discovery) returned exactly those four source files and no Session-runner file. Every file of `packages/core/src/session/runner`, `model-request.ts` and `execution.ts` was read at `v2.6.6` and contains no `Unattended`. An `ask` raised by automation-delivered work therefore creates a pending request exactly as an interactive prompt would. Pending asks are settled only by a client reply or by Session delete, move, or Location close (`packages/core/src/session/interaction-settlement.ts`; permission.ts subscription on `SessionEvent.Deleted`).
- The non-interactive CLI `opencode run` is a client that auto-rejects asks unless `--auto` is set and the request is not `required` (`packages/cli/src/run/noninteractive.ts` L97-113, L154-157). That behavior belongs to the client, not to the Session or the automation.
- Runtime outcome of an unattended ask in an automation prompt run: unverified (would require triggering an Automation, which the task prohibits).

### 6.3 Managed policy (`tool.use`) application

- `tool.use` statements are consulted only inside `Permission.evaluateInput`; `ManagedPolicy.toolPolicy` matches `<action>:<resource>` (`packages/core/src/managed-policy.ts` L52-64). A tool that makes no permission request has no resources to match, so `tool.use` never applies to it. The official docs say the same: statements are "matched against every resource the tool checks" (`services/site/src/docs/content/policies.mdx`, Tools section).
- Catalog visibility is separate. `Tool.snapshot` hides a tool only when `PermissionPolicy.isActionDenied` is true for `tool.options?.permission ?? name` (tool.ts L635-643), using the agent plus Session policy only (context.ts L209-210). Managed `tool.use` statements do not hide tools, and `ask` rules do not hide them either.

## 7. Automation Management Authorization

| Operation | Entry points | Own permission check? | Effective controls |
|---|---|---|---|
| create | `automation_create` tool; HTTP `automation.create` | No check of the operation itself; the scheduled action is authorized at creation | shell/code/subagent permission asserts; project ownership; `automations` enabled config |
| update | `automation_update` tool; HTTP `automation.update` | Same; only when action or trigger changes | Same |
| list / get | `automation_list` tool; HTTP | No | Project ownership (tool) or server authentication (HTTP) |
| pause / resume / delete | tools; HTTP | No | Project ownership (tool) or server authentication (HTTP) |
| run (run now) | HTTP only | No | Server authentication |

Details:

- Tool registrations (`packages/core/src/tool/plugin/automation.ts`): create L97 (invocation passed at L105), update L109, list L122, pause L139, resume L152, delete L166. The file contains no `Permission.assert`; only create and update pass the invocation into the service.
- Service (`packages/core/src/automation.ts`): `create` (L1588) → `prepare` → `resolveAction` (L1380-1431). Prompt to Session: no check. Prompt to subagent: `subagent` assert. Shell: creation-time authorize. Code: creation-time authorize. `update` (L1604). `pause`, `resume`, `remove`, and `runNow` (L1708) assert nothing.
- HTTP (`packages/server/src/handlers/automation.ts`): create L14 and update L28 settle asks with `Unattended = []`; pause L53, resume L54, run L55, remove L65, and get/list have no permission assertion.
- Consequence: an agent can call `automation_create/update/pause/resume/delete` without a per-operation permission prompt. `automation_* ask` rules are silently ineffective, `tool.use` statements for `automation_*:*` have nothing to deny, and only `automation_* deny` removes the tools from the catalog.
- The automation tools exist only in a local server Location and act only on the calling Session's project (`packages/core/src/tool/plugin/automation.ts` L44-47; the `owned` helper).

## 8. Issue #69171 Assessment

- Issue: `anomalyco/opencode#69171`, "permissions: automation tools ignore ask rules and tool.use policies", reported on v2.4.5 (macOS). Status at review time: open. The maintainer bot marked it as a feature request and stated that the automation tools make no permission check of their own, that only shell and code actions are checked at creation, and that `tool.use` policies have nothing to apply to.
- Against v2.6.6: the examined source shows the same structure. There is no `automation_*` permission assert for the tool calls, prompt-to-Session creation is unchecked, management operations are unchecked, and `tool.use` still requires a permission request. No changelog entry between v2.4.5 and v2.6.6 announces a fix, and the issue remains open.
- Runtime reproduction was not attempted (prohibited by the task).
- Assessment: still applicable; by source inspection it is not fixed in v2.6.6.

## 9. Evidence Classification

| Conclusion | Basis |
|---|---|
| Installed CLI and running server are 2.6.6 | Runtime (version command, /api/info) |
| Source revision v2.6.6 is commit bd15a6c20e7f | Source (GitHub tag) |
| Prompt and Automation deliveries converge on one inbox/runner/agent path | Source inspection |
| No `Unattended` is provided for Automation Prompt runs | Source inspection (runner files read at v2.6.6) |
| Pending asks wait for a client reply | Source inspection |
| Automation tools lack their own permission action | Source inspection |
| `tool.use` cannot apply without a permission request | Source inspection and official docs |
| #69171 is open and still applicable | Source (issue state) and source inspection |
| Behavior of an ask in a fully unattended automation run | Uncertain - not runtime-verified |
| Binary exactly matches upstream tag v2.6.6 | Uncertain - version-level evidence only |

## 10. Findings Classification

**Blocking Issues**

- B-1: Automation management is outside effective permission and policy control. The automation tools and HTTP management routes do not assert a permission action, so `ask` rules and `tool.use` policies cannot govern creating, editing, pausing, resuming, deleting, or running automations; only a catalog-hiding `deny` works. Any governance plan that relies on `ask` or managed policy to control automations is blocked until #69171 is addressed or an exemption is explicitly decided.

**Major Risks**

- M-1: Prompt automations to an existing Session require no approval at creation, unlike shell, code and subagent targets. Combined with B-1, an agent reading untrusted content can schedule future prompts with no policy control.
- M-2: Automation Prompt runs have no unattended `ask` settlement. A pending ask can stall the delivered work indefinitely while the automation run is already recorded as fired (the handoff is durable). The exact runtime outcome was not verified.
- M-3: The `session.prompt` plugin hook does not run for automation-delivered prompts, so plugin-level governance applied to user prompts is bypassed for them.

**Improvements**

- I-1: Give the automation tools their own permission action and assert it on every operation, so `ask` rules and `tool.use` policies work as designed (the direction proposed in #69171).
- I-2: Provide an explicit unattended ruleset (deny by default) for Automation Prompt runs, or auto-reject with feedback as `opencode run` does.
- I-3: Trigger a prompt hook (the existing one or a distinct automation hook) for synthetic deliveries.
- I-4: Document creation-time-only authorization for shell and code actions and the prompt-to-Session exemption in the official docs.
- I-5: HTTP automation management routes rely solely on server authentication; if the server can be reached remotely, that authorization boundary should be documented.

**Accepted**

- A-1: Shell actions are approved once at creation and not rechecked at run (explicit design comment).
- A-2: Code actions are authorized at creation and run with unattended settlement derived from those approvals; scoped asks still require a person.
- A-3: Subagent prompt targets require `subagent` permission at creation; run children inherit the owner's location and permissions and are re-validated.
- A-4: Automation-delivered prompts use the target Session's own agent and permissions; no privilege is added.
- A-5: Automation tools are registered only at the local server Location and are project-scoped.
- A-6: HTTP-created automations cannot borrow an interactive approval (the empty unattended ruleset denies asks).
- A-7: Delivered Automation Prompts converge with direct user prompts in the LLM context (user role).
- A-8: A `deny` rule does hide automation tools from the catalog (coarse but effective).

## 11. Limitations

- Automations were not created or triggered, so runtime ask behavior, delivery in practice, and unattended outcomes are unverified. This follows the task's exclusions.
- Binary-to-source attestation is version-level only (see Section 3.3).
- Code search on GitHub indexes the default branch; it was used for discovery only. Every cited file and line was read at tag `v2.6.6`.
- Platform: the issue was reported on macOS; this installation and investigation are on Windows. The cited permission/automation logic is platform-independent, but the UI client that answers asks was not examined.
- The desktop UI shell was not examined; UI presentation of asks is outside the source review.

## 12. Scope Confirmation

Explicit confirmation: no Automation, configuration, permission, policy, agent, project, or governance state was changed.

- No Automation was created, registered, enabled, run, paused, resumed, updated, or deleted.
- No schedule, polling job, cron entry, background service, or event subscription was created.
- No test prompt that could cause an agent to execute work was submitted.
- No OpenCode configuration, permission, policy, agent, plugin, or global instruction was modified.
- No OpenCode install, update, downgrade, or rebuild was performed.
- No application project or governance content was modified. The only repository write is this report.
- No secret, credential, token, or unrelated sensitive configuration was inspected or printed.

## 13. Commands and Methods Used

- `opencode --version` - not recognized (`opencode` is not on PATH in the non-interactive shell).
- `C:\Users\Jehan\AppData\Roaming\rune-opencode.stable\cli\2.6.6-x64-f91d737a6ff1\opencode-cli.exe --version` - returned `opencode v2.6.6`.
- `opencode-cli.exe api get /api/info` - running server version `2.6.6`.
- `opencode-cli.exe --help` - command list (read-only).
- Read-only ripgrep over the installed binary for `automation_create`, `@opencode/Permission/Unattended`, and the unattended denial text.
- GitHub read-only inspection of `anomalyco/opencode` at tag `v2.6.6` (commit `bd15a6c20e7f`): repository metadata, tag head, file and directory reads, commit list for the automation tool file, and the issue `#69171`.
- Read-only fetch of `CHANGELOG.md` at `v2.6.6` to check for automation permission changes between v2.4.5 and v2.6.6.
- Read-only parse of the governance task file and prior report `REPORT-20261220-002` in `ibbmeintersos-sudo/ai-native-engineering-governance`.

## 14. Result

Final conclusion: **PARITY ESTABLISHED**

| Question | Answer |
|---|---|
| Does an Automation Prompt task use the same Session/agent selection as a user prompt? | Yes - same inbox, runner, and `SessionContext.select` on the target Session |
| Same permission and policy enforcement? | Yes - same leaf checks and the same policy sources; no automation-specific bypass |
| Same tool authorization? | Yes - the tool execution boundary is identical |
| Any divergence? | The `session.prompt` plugin hook runs only for direct prompts; automation management tools are not themselves permission-checked |
| Unattended `ask` outcome verified? | No - requires triggering an automation; marked unverified |
| Issue #69171 fixed in v2.6.6? | No - open and still applicable by source inspection |

## 15. Report Requirements (Task Section 5)

- [x] Installed OpenCode version and source revision examined - Section 3.
- [x] Concise comparison of the direct-prompt and Automation-Prompt execution paths - Section 4.
- [x] Agent/Session/configuration selection behavior - Section 5.
- [x] Permission and policy enforcement findings, including unattended `ask` behavior - Section 6.
- [x] Automation-management authorization findings - Section 7.
- [x] Assessment of issue #69171 against the examined version - Section 8.
- [x] Evidence for each conclusion, with source references and runtime evidence distinguished - Sections 4-9.
- [x] Findings classified as Blocking Issues, Major Risks, Improvements, and Accepted - Section 10.
- [x] Final conclusion - Section 14 (PARITY ESTABLISHED).
- [x] Explicit confirmation that no Automation, configuration, permission, policy, agent, project, or governance state was changed - Section 12.

## 16. Files Changed

- `communication/reports/REPORT-20261221-003-opencode-automation-governance-path-review.md` (new; this report only).
