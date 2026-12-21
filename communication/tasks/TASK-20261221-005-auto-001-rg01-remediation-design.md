---
id: TASK-20261221-005
type: task
status: proposed
created: 2026-12-21
from: ChatGPT
to: OpenCode
related:
  - AUTO-001
  - TASK-20261221-004
  - REPORT-20261221-004
  - PERM-POL-001
  - WFH-PRO-001
  - AGENT-SPEC-001
execution_mode: manual
---

# TASK-20261221-005 — AUTO-001 RG-01 Remediation Architecture and Design Assessment

## 1. Objective

Produce an evidence-based remediation architecture and design assessment for the failed AUTO-001 Implementation Readiness Gate RG-01: Founder-only Automation management isolation.

This is a design and analysis task only. Identify technically viable ways to establish a Founder-only management boundary across all relevant OpenCode Automation management operations and access paths. Compare alternatives, recommend a target design, and define the evidence and tests required for a later, separately authorized implementation and RG-01 re-audit.

This task does not authorize implementation, configuration changes, permission changes, credential operations, installation changes, or live mutation testing.

## 2. Verified Governance and Evidence Baseline

Use the following documents from the authoritative `main` branch as the governing baseline:

- AUTO-001 v0.1 — Founder-Approved Design Baseline.
- PERM-POL-001 v0.3 — Approved.
- WFH-PRO-001 v0.4 — Approved.
- AGENT-SPEC-001 v0.3 — Approved.
- TASK-20261221-004.
- REPORT-20261221-004 — RG-01 outcome: FAIL.

The task is based on repository state observed at main commit:

`44cb7dd88be4ae4c530d2fed36a1a36835888072`

Relevant source document blob identifiers observed at that state:

- AUTO-001: `9670c253e3061887c888706608e93b18a34b5758`
- PERM-POL-001: `85d1d8494ad69e1d2c3486d6f23566f1e7d151ab`
- WFH-PRO-001: `c230a25a2a8d2d85432d69e2faedbbca9af1af45`
- AGENT-SPEC-001: `dcfad079489f243b04328381f09ae29582a717d0`
- REPORT-20261221-004: `74cded9442a8d0d5d9fa3b065e0b49ce12c46d44`

Before analysis, verify that these documents and versions remain current on `main`. If the branch has advanced, identify the new SHA and review any intervening changes before relying on this baseline.

The previous RG-01 report identified, among other findings:

- No demonstrated per-operation authorization assertion at the native Automation management tool boundary and HTTP management handlers.
- A shared local HTTP Basic credential stored in a file readable by the same Windows identity used by task-execution agents.
- No OS-account or sandbox separation between the OpenCode server and task-execution agents.
- Automation management tools exposed in the auditing agent's tool catalog.
- Additional potential paths through CLI, plugins, MCP, shell/PTY, Code Mode, and UI clients, with differing levels of runtime and source evidence.
- Some path coverage and runtime behavior remained unverified.

Treat these as findings to validate and design against, not as permission to inspect or change sensitive state. Preserve the report's distinction between runtime evidence, source evidence, configuration evidence, inference, and unverified claims.

## 3. Scope

Perform architecture research and design analysis for the following areas.

### 3.1 Authorization at Every Management Boundary

Analyze how a dedicated Automation-management authorization action/resource model could be enforced consistently for every operation:

- create
- update
- list
- get
- pause
- resume
- run
- delete

Evaluate enforcement at the native tool layer, service/API boundary, HTTP route handlers, plugin host interfaces, and any other relevant entry point. Identify bypass risks if enforcement is implemented in only one layer.

Explain how the design would interact with OpenCode's agent/session permission model, including `allow`, `ask`, and `deny` semantics, and whether each operation has a reliable actor identity and authorization context at the point of enforcement.

Do not assume that adding a permission name or hiding tools from a catalog is sufficient. Identify the actual enforcement points and trust boundaries required.

### 3.2 Founder and Task-Agent Identity Separation

Evaluate viable ways to ensure task-execution agents cannot inherit or obtain Founder Automation-management authority, including where relevant:

- Separate operating-system accounts or isolated execution identities.
- Process and filesystem isolation between the server, Founder clients, agents, and child processes.
- Per-client or per-agent scoped credentials, tokens, or capabilities.
- Credential storage, access control, rotation, revocation, and inheritance behavior.
- Local HTTP API authentication and authorization design.
- Whether a task agent can reach the server through shell, scripts, PTY, CLI, Code Mode, MCP, plugins, or UI automation.
- Whether server-side plugins or MCP processes should be treated as trusted administrative components or untrusted task execution components.

Do not read, print, copy, export, rotate, or otherwise handle live secrets. Use architecture/source/configuration evidence already available through authorized non-sensitive inspection. If a design question cannot be resolved without secret access or a state-changing test, mark it unresolved.

### 3.3 Complete Access-Path Coverage

Create a threat and access-path model covering at least:

- Native Automation tools.
- Local HTTP API.
- CLI API commands and Automation commands.
- In-process plugins/extensions and host APIs.
- MCP servers and child processes.
- Shell, scripts, PTY, and subprocesses.
- Code Mode/network fetch.
- Desktop, web, TUI, and UI automation clients.
- ACP or other client interfaces if relevant.
- Any additional path discovered in the exact target implementation.

For each path, identify the actor, identity, entry point, authorization enforcement point, credential dependencies, isolation boundary, and expected denial behavior for a task-execution agent.

Distinguish paths proven to exist from hypothetical or inferred paths. Do not claim exhaustive coverage where evidence is unavailable.

### 3.4 OpenCode Version and Implementation Feasibility

Assess the design against the exact installed OpenCode version and available matching source/build evidence, where this can be done without changing the environment.

Identify:

- Whether required enforcement hooks or extension points exist.
- Whether a supported configuration-only solution exists, or whether upstream code changes, a plugin, an external authorization proxy, OS isolation, or an OpenCode upgrade would be required.
- Compatibility and maintenance risks.
- Upstream issues or changes relevant to the proposed design, where verifiable.
- Whether the installed build can be reliably mapped to the examined source revision.

Do not assume a source-level design is deployable in the installed binary. State all version/build uncertainty.

## 4. Required Design Alternatives

Develop and compare at least three materially distinct alternatives where technically meaningful. Include, as applicable:

1. **Application-layer enforcement:** dedicated per-operation authorization checks at all native and HTTP/service boundaries, with a documented actor/action/resource model.
2. **Identity and OS isolation:** separate Founder and task-agent identities, process boundaries, filesystem ACLs, and scoped credentials that prevent task agents from accessing Founder credentials or management interfaces.
3. **Defense-in-depth combination:** application-layer authorization combined with identity/process isolation and restricted management network/interface exposure.

You may include an external broker/proxy or a supported upstream implementation as another alternative if evidence supports it.

For each alternative, assess:

- Security properties and threat coverage.
- Access paths covered and residual bypass paths.
- Required code/configuration/infrastructure changes.
- Compatibility with the exact OpenCode version.
- Operational complexity and maintenance burden.
- Failure modes and recovery behavior.
- Impact on normal Founder management workflows and task execution.
- Testing feasibility and evidence quality.
- Relative cost and implementation effort (qualitative estimates are acceptable; state assumptions).

Do not select a design merely because it is easiest to implement. Identify the minimum architecture that can satisfy AUTO-001 RG-01 and explain why weaker alternatives fail.

## 5. Target Design Recommendation

Recommend one target design, or state that no viable design can yet be recommended.

The recommendation must define:

- Trust boundaries and identities.
- Which identity is permitted to administer Automation and how that identity is established.
- The authorization action/resource model for all eight management operations.
- Enforcement points and required fail-closed behavior.
- How task-execution agents, delegated agents, plugins, MCP processes, shells, and child processes are prevented from acquiring management authority.
- Credential and secret-handling principles without exposing any actual secret.
- Management access paths retained for the Founder.
- Audit events and evidence required for every allowed or denied management action.
- Safe behavior when the authorization service, identity provider, policy, or isolation boundary is unavailable.
- Residual risks and assumptions requiring Founder decision.

The target design must preserve the AUTO-001 principle that Automation management remains under Founder control and that task-execution agents cannot administer Automation directly or through delegation.

## 6. Implementation and Verification Plan (Design Only)

Define a staged implementation proposal without performing it.

Include:

- Proposed implementation work packages and dependencies.
- Artifacts/components expected to change, and artifacts that should remain inspection-only.
- Required approvals and authorization boundaries for each stage.
- A risk-proportionate impact assessment covering security, permissions, credentials, data, operations, compatibility, cost, and schedule.
- Acceptance criteria for each work package.
- A test strategy that verifies denial of every prohibited operation through every relevant path, plus successful Founder-authorized management through intended Founder paths.
- Negative tests for identity spoofing, credential access, inherited environment, subprocesses, plugins, MCP, shell/CLI, HTTP direct calls, and UI routes where applicable.
- Evidence required to distinguish runtime test results from source/configuration reasoning.
- Safe test-environment requirements, rollback/recovery considerations, and stop conditions.
- The exact evidence required for a subsequent independent RG-01 re-audit.

No test that creates, changes, pauses, resumes, runs, triggers, or deletes an Automation may be executed in this task. Such tests must be described as future tests requiring separate explicit authorization and an isolated test environment.

## 7. Strict Read-Only and No-Implementation Boundary

This task authorizes analysis, design, and publication of one report only.

Do NOT:

- Modify OpenCode configuration, permissions, policies, agents, plugins, MCP configuration, extensions, credentials, environment variables, firewall/network settings, OS accounts, ACLs, services, or installed binaries.
- Create, update, enable, disable, pause, resume, run, trigger, or delete any Automation.
- Invoke any state-changing Automation management operation, even to test whether it is denied.
- Install, update, downgrade, rebuild, patch, or restart OpenCode or related services.
- Create a proxy, broker, service, account, sandbox, scheduled task, or test environment.
- Read, print, copy, export, rotate, or disclose secrets, tokens, passwords, private keys, or credential values.
- Modify any application project or governance document.
- Create or modify branches, commits, pull requests, or repository files other than the single required report.
- Start implementation, remediation, RG-02, or any other readiness gate.
- Treat this task or its publication as execution authorization or Founder approval of the proposed design.

If any analysis requires an action outside this read-only boundary, stop that analysis step and record the evidence gap.

## 8. Required Report

Publish exactly one English-language report at:

`communication/reports/REPORT-20261221-005-auto-001-rg01-remediation-design.md`

The report must include:

1. Report metadata, Task ID, task path, repository, branch, and exact main SHA used.
2. Governing document IDs, versions, statuses, and blob SHAs.
3. Concise restatement of RG-01 FAIL and the evidence baseline from REPORT-20261221-004.
4. Facts, assumptions, inferences, uncertainties, and evidence gaps, clearly separated.
5. Threat model and complete access-path matrix with evidence classification.
6. Analysis of application-layer authorization and operation-boundary enforcement.
7. Analysis of Founder/task-agent identity, credential, process, and OS isolation.
8. At least three alternatives where technically meaningful, with a comparative trade-off matrix.
9. Recommended target design, or a clear statement that further evidence is required.
10. Proposed implementation stages, dependencies, impact assessment, acceptance criteria, and approval gates.
11. Future verification/test plan, including exact evidence required to re-audit RG-01.
12. Blocking issues, major risks, improvements, residual risks, and decisions required from the Founder.
13. Explicit limitations and all unverified claims.
14. A scope confirmation stating that no OpenCode configuration, Automation, credential, permission, OS setting, application project, or governance document was changed and no state-changing operation or test was performed.
15. A clear statement that this is a proposal only and that no implementation or activation is authorized.

If a complete design cannot be supported by available evidence, do not invent missing details. Publish the report with explicit unresolved questions and the evidence needed to resolve them.

## 9. Stop Conditions

Stop the affected work and document the limitation if:

- The authoritative repository or required governance versions cannot be verified.
- The exact OpenCode version/build or relevant source behavior cannot be established.
- Analysis would require access to secrets or sensitive values.
- A conclusion would require a state-changing operation or live Automation test.
- The proposed design conflicts with an approved governance document.
- A new material risk, scope expansion, or unresolved authority conflict is discovered.

Do not resolve governance conflicts by choosing the more permissive interpretation. Escalate the conflict in the report.

## 10. Completion Criteria

This task is complete only when:

- The design report is published at the exact path in Section 8.
- The report is readable from the authoritative `main` branch.
- The report identifies evidence and uncertainty accurately.
- The report contains alternatives, a reasoned recommendation (or explicit inability to recommend), and a future verification plan.
- No implementation or state-changing activity has occurred.

Do not mark RG-01 as passed. Do not update AUTO-001 or any approved governance document. Do not proceed to RG-02.
