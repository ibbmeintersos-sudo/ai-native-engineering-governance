---
id: TASK-20261221-006
type: task
status: proposed
created: 2026-12-21
from: ChatGPT
to: OpenCode
related:
  - AUTO-001
  - TASK-20261221-004
  - REPORT-20261221-004
  - TASK-20261221-005
  - REPORT-20261221-005
  - PERM-POL-001
  - WFH-PRO-001
  - AGENT-SPEC-001
execution_mode: manual
---

# TASK-20261221-006 — RG-01 Remediation Design Revision and Governance Alignment

## 1. Objective

Revise the proposed RG-01 remediation design in REPORT-20261221-005 to resolve all findings from the independent review, establish a coherent implementation-ready target architecture, and identify all remaining decisions, evidence gaps, dependencies, and approval gates.

This task is strictly read-only design and analysis. It does not authorize implementation, configuration changes, security or permission changes, credential handling, OS changes, Automation management, live mutation tests, or changes to approved governance documents.

## 2. Verified Repository Baseline

Authoritative repository: `ibbmeintersos-sudo/ai-native-engineering-governance`
Branch: `main`
Exact main SHA at task creation: `a8795bf5232d368e603cfd74ac179598bfba075d`

The commit history confirms that this SHA is the latest main commit. Compared with the prior task commit `6b652e274ed5c0cb64ba6738505e3315cbb37232`, the only intervening commit adds REPORT-20261221-005; no governance document changed.

Use the following verified governance baseline and confirm each document's current ID, version, approval status, and blob SHA before relying on it:

- AUTO-001 v0.1 — Founder-Approved Design Baseline; blob `9670c253e3061887c888706608e93b18a34b5758`.
- PERM-POL-001 v0.3 — Approved; blob `85d1d8494ad69e1d2c3486d6f23566f1e7d151ab`.
- WFH-PRO-001 v0.4 — Approved; blob `c230a25a2a8d2d85432d69e2faedbbca9af1af45`.
- AGENT-SPEC-001 v0.3 — Approved; blob `dcfad079489f243b04328381f09ae29582a717d0`.
- REPORT-20261221-004 — RG-01 audit outcome FAIL; blob `74cded9442a8d0d5d9fa3b065e0b49ce12c46d44`.
- REPORT-20261221-005 — remediation design assessment; blob `51f27d8b1f231f3ea13adcc9f3620ef8a501e7c8`.

If any listed document has changed, report the actual current version/status/blob SHA and assess the intervening change. Do not silently rely on stale content.

## 3. Required Corrections to REPORT-20261221-005

Resolve each item explicitly. For every correction, identify the previous section, revised rule/design, rationale, affected components, and evidence needed.

### 3.1 Scheduler Exception — Blocking

The previous design's Section 9.3 allowed the Scheduler to continue running a previously Founder-approved Automation while RG-01 remains FAIL. This conflicts with AUTO-001's fail-closed readiness condition.

Remove this exception. Define a strict gate: while RG-01 is FAIL, not verified, or under re-audit, no automatic task execution or Automation run may proceed. Historical approval of an Automation does not bypass a failed readiness gate. Define safe pause/disable/quarantine handling only as a proposed future action requiring its own authorization; do not perform it.

### 3.2 Unforgeable Actor Identity and Scheduler Capability — Blocking

Passing an `actor` parameter is not proof of identity. Specify a trusted, unforgeable actor context/capability established only by a trusted boundary and unavailable for caller construction, mutation, replay, or privilege escalation.

Define:
- Founder administrative identity and its trusted establishment.
- Task-agent and delegated-agent identities, with non-escalating inheritance.
- Scheduler identity as a distinct, narrowly scoped principal.
- Scheduler capability limited to an already-authorized due execution only after all readiness gates pass; it must not create, update, list administrative data beyond minimum required, pause, resume, or delete Automation definitions.
- Binding of identity to session/process/client and protection against spoofing, confused-deputy behavior, replay, and cross-session use.
- Fail-closed behavior when identity or capability validation fails.

Do not assume a specific cryptographic or platform mechanism is available without evidence.

### 3.3 Plugin and Extension Trust Model — Blocking

The previous report treats Founder-installed in-process plugins as trusted administrators. Installation provenance alone does not establish runtime isolation.

Design the default as no Automation-management authority for plugins, extensions, MCP servers, and task-execution components. If a privileged administrative extension is proposed, define a separate brokered interface with independently authenticated Founder intent, operation-level authorization, least privilege, audit, and a demonstrated non-bypassable boundary. Explain how in-process code, host APIs, direct service calls, and plugin lifecycle hooks are prevented from bypassing enforcement.

If the installed OpenCode architecture cannot provide this guarantee, state that the design requires upstream changes or an external architecture change; do not label the gap mitigated.

### 3.4 Per-Operation Authorization Semantics — Major

Define a complete authorization matrix for all eight operations:
- create
- update
- list
- get
- pause
- resume
- run
- delete

For each operation specify: eligible principal(s), action, resource scope, required attributes, data visibility, decision rule, interactive approval behavior, unattended behavior, audit event, and denial/failure behavior.

Explicitly resolve:
- list/get filtering and prevention of cross-project or unauthorized metadata disclosure.
- create constraints on target Session, agent, trigger, schedule, and ownership.
- update and lifecycle operations' object ownership and state preconditions.
- distinction between Founder-requested administrative run and internal due-run by Scheduler.
- Scheduler prohibition on Automation-definition management.
- all task-agent and delegated-agent management requests denied; no unattended `ask` auto-approval.
- default deny and policy precedence.

Do not invent a permission syntax or claim that current OpenCode implements it.

### 3.5 Access-Path Coverage and Evidence Classification — Major

Produce a path-by-path threat matrix covering, at minimum:
- Native Automation tools.
- Internal service methods and direct in-process callers.
- HTTP API and route handlers.
- CLI API and Automation commands.
- Plugins/extensions and host APIs.
- MCP servers and child processes.
- Shell, scripts, PTY, and subprocesses.
- Code Mode and network fetch.
- Desktop, web, TUI, UI automation, ACP, pairing/remote clients, where present.
- Additional paths found in the exact installed build.

For each path record actor, existence, entry point, reachable operation, trusted identity source, enforcement point, bypass possibility, expected outcome, and evidence.

Use these evidence labels consistently:
- R — directly observed runtime evidence.
- S — source-code evidence tied to an identified revision.
- C — configuration evidence.
- I — inference or architectural possibility.
- U — unverified / not examined.

Do not describe the matrix as exhaustive or a path as blocked unless evidence supports that statement. Separate source inspection from live runtime testing. Do not access or expose secrets.

### 3.6 WFH-PRO-001 Task Status Discrepancy — Major

TASK-20261221-005 remains `proposed` while REPORT-20261221-005 is `completed`. Inspect the exact WFH-PRO-001 rules and explain the correct status transition, responsible actor, evidence, and timing.

This task may update only its own task status if and only if the governing workflow explicitly permits the update and the transition is supported by evidence. Do not change TASK-20261221-005 or any other pre-existing task record. If a correction to an earlier task is required, propose it separately with rationale and authority requirements.

## 4. Required Target Design

Provide one coherent revised target design, or state precisely why no viable design can yet be recommended. It must include:

1. Trust boundaries and principal definitions.
2. Trusted actor/capability establishment and anti-spoofing properties.
3. Operation-level authorization matrix.
4. Service-boundary and all-entry-point enforcement architecture.
5. Plugin, MCP, shell, subprocess, UI, and remote-client restrictions.
6. Founder management workflow and explicit human-presence requirements for sensitive operations.
7. Scheduler eligibility and due-run capability, strictly gated by RG-01 PASS and all other applicable readiness gates.
8. Credential storage, scoping, revocation, rotation, and process inheritance principles without accessing actual secrets.
9. Audit schema, integrity, retention, and redaction requirements.
10. Fail-closed behavior, recovery, rollback, and safe degraded modes.
11. Residual risks, assumptions, and unresolved technical questions.

Compare the revised target against Alternatives A-E in REPORT-20261221-005. Explain whether the prior recommendation C remains valid, needs modification, or must be rejected.

## 5. Implementation Readiness Plan — Design Only

Break the future remediation into independently reviewable work packages. For each package specify:
- Objective, scope, exclusions, artifacts/components affected.
- Dependencies and implementation sequence.
- Security, permissions, identity, credentials, OS, data, operations, compatibility, cost, and schedule impacts as applicable.
- Required task-specific Founder authorization before implementation.
- Acceptance criteria and verification evidence.
- Safe test environment, rollback/recovery, and stop conditions.
- Whether the work can proceed independently or is blocked by another package.

Separate these states clearly:
1. Design proposal.
2. Founder design approval.
3. Implementation readiness.
4. Task-specific execution authorization.
5. Implementation completion.
6. Independent RG-01 re-audit.
7. RG-01 PASS decision.
8. Separate authorization for any Automation activation.

Do not collapse these states. Design approval or this task does not authorize implementation.

## 6. Strict Read-Only Boundary

This task authorizes inspection of non-sensitive source/configuration evidence already accessible under existing permissions, architecture analysis, and publication of the required report only.

Do NOT:
- Change OpenCode configuration, permissions, policies, agents, plugins, MCP configuration, extensions, credentials, environment variables, firewall/network settings, OS accounts, ACLs, services, or binaries.
- Create, update, enable, disable, pause, resume, run, trigger, or delete any Automation.
- Invoke any state-changing Automation management operation, including denial tests.
- Install, update, downgrade, rebuild, patch, or restart OpenCode or related services.
- Create a proxy, broker, service, account, sandbox, scheduled task, or test environment.
- Read, print, copy, export, rotate, or disclose secrets, tokens, passwords, private keys, or credential values.
- Modify AUTO-001 or any approved governance document.
- Modify any pre-existing task/report file.
- Create branches, pull requests, or commits other than the single required report commit.
- Start implementation or another readiness gate.
- Treat the Founder delegation to address RG-01 as permission to bypass PERM-POL-001's specific authorization requirements for reserved actions.

If a required conclusion needs prohibited access or a state-changing test, record the gap and the exact evidence/authorization needed.

## 7. Required Report

Publish exactly one English-language report at:

`communication/reports/REPORT-20261221-006-auto-001-rg01-remediation-design-revision.md`

The report must contain:
1. Metadata, Task ID, task path, repository, branch, exact full main SHA, and baseline commit.
2. Current governing document IDs, versions, statuses, and blob SHAs.
3. A change-by-change resolution table for all six review findings in Section 3.
4. Facts, assumptions, inferences, uncertainties, and evidence gaps separated.
5. Complete operation authorization matrix and access-path threat matrix with R/S/C/I/U labels.
6. Revised target design and alternatives comparison.
7. Implementation work packages, impact assessment, dependencies, approvals, acceptance criteria, tests, and rollback.
8. Blocking issues, major risks, improvements, residual risks, and Founder decisions required.
9. Exact boundaries of what was and was not inspected or verified.
10. Scope confirmation that no prohibited state or configuration was changed and no state-changing test was performed.
11. Explicit statement that this is a proposal only; implementation and Automation activation are not authorized.

The report must be independently reviewable and evidence-linked. Do not claim RG-01 passes.

## 8. Completion Criteria

This task is complete only when the report is published and readable from authoritative `main`, all six review findings are explicitly resolved or retained as clearly justified blockers, the target design and implementation plan are internally consistent with current approved governance, and all uncertainties are accurately recorded.

Do not modify AUTO-001 or any approved governance document. Do not begin implementation. Do not proceed to RG-02. Keep RG-01 FAIL and automatic execution disabled pending subsequent authorized implementation and independent re-audit.
