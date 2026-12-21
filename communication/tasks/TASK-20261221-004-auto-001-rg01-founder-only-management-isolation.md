---
id: TASK-20261221-004
type: task
status: proposed
created: 2026-12-21
from: ChatGPT
to: OpenCode
related:
  - AUTO-001
  - TASK-20261221-003
  - REPORT-20261221-003
execution_mode: manual
---

# TASK-20261221-004 — AUTO-001 RG-01 Founder-Only Automation Management Isolation Audit

## 1. Objective

Audit the installed OpenCode environment and its matching implementation to determine whether Automation management is technically restricted to the Founder and inaccessible to task-execution agents through every relevant access path.

This task addresses AUTO-001 Implementation Readiness Gate RG-01 only. It is an evidence-gathering audit, not an implementation or remediation task.

The prior report REPORT-20261221-003 identified that the examined OpenCode v2.6.6 automation management tools and HTTP routes did not visibly enforce per-operation permission assertions. Revalidate that finding against the currently installed environment and identify any independently enforced controls that may or may not close the gap.

## 2. Governing References

Use the following authoritative repository baseline as the task's governance context:

- AUTO-001 v0.1 — Founder-Approved Design Baseline.
- WFH-PRO-001 v0.4 — Approved.
- PERM-POL-001 v0.3 — Approved.
- AGENT-SPEC-001 v0.3 — Approved.
- Prior evidence: TASK-20261221-003 and REPORT-20261221-003.

A task record does not grant, transfer, or expand authorization. Independently verify the effective permissions and access actually available to the inspecting actor before every operation. If authorization is unclear, stop and report the limitation.

## 3. Audit Questions and Scope

Perform a read-only inspection of the exact installed OpenCode version, its corresponding source/build where identifiable, and the effective local configuration relevant to Automation management.

Determine:

1. The installed CLI and running server versions, build/channel identifiers, and the best-supported mapping to upstream source revision.
2. Which identities, sessions, agents, plugins, MCP servers, extensions, and local services can access Automation management capabilities.
3. Whether each management operation has an effective authorization check at the point of execution:
   - create
   - update
   - list/get
   - pause
   - resume
   - run
   - delete
4. Whether native tools, HTTP API routes, CLI commands, plugins, MCP tools, extension interfaces, or indirect invocation paths expose these operations.
5. Whether HTTP authentication is enabled and what identity boundary it enforces. Do not assume server authentication is equivalent to Founder-only authorization.
6. Whether local network binding, remote access, process boundaries, OS account permissions, credentials, or other controls provide a demonstrable Founder-only boundary.
7. Whether task-execution agents can reach management operations through shell, scripts, delegated agents, MCP, plugins, or direct HTTP requests using credentials available to them. Inspect capability and configuration metadata without exposing credentials.
8. Whether configuration such as `automations: false` is enabled, and what its actual scope and operational consequences are. Do not change it.
9. Whether any control merely hides a tool from the catalog versus enforcing denial at the operation boundary.
10. Which controls are technically enforced, which are only procedural or advisory, and which cannot be verified.

Inspect all relevant paths, not only the native automation tool catalog. Compare findings with REPORT-20261221-003 and explain any differences.

## 4. Strict Read-Only Boundary

This task authorizes only read-only inspection and publication of the required report.

Do NOT:

- Create, update, configure, enable, disable, pause, resume, run, trigger, or delete any Automation.
- Invoke any state-changing Automation management endpoint or tool, even as a test intended to observe a denial.
- Create schedules, polling jobs, cron entries, background services, event subscriptions, or test automations.
- Modify OpenCode configuration, permissions, policies, agents, plugins, MCP configuration, extensions, credentials, environment variables, firewall/network settings, or OS permissions.
- Install, update, downgrade, rebuild, or restart OpenCode or related services.
- Modify application projects, repositories, governance documents, or any local project file.
- Create test agents, test sessions, or prompts that could execute work.
- Read, print, copy, or disclose secrets, tokens, credentials, private keys, or unrelated sensitive configuration.
- Attempt privilege escalation, bypass testing, or unauthorized access.
- Treat tool hiding, prompt instructions, or an agent's stated intention not to use a tool as proof of technical isolation.

Do not perform live mutation tests. If a definitive conclusion would require a state-changing test, mark that conclusion UNVERIFIED and explain the exact evidence gap. Do not broaden the task or request additional permissions.

## 5. Investigation Method

- Establish the installed CLI and running server version using read-only commands.
- Identify the matching source tag/commit and inspect the relevant implementation. Clearly distinguish installed-runtime evidence, source-code evidence, configuration evidence, and inference.
- Trace each management operation from every discovered entry point to its final execution handler and identify the exact authorization enforcement point, if any.
- Inspect effective configuration and process/network exposure using read-only methods. Redact sensitive values; report only whether a relevant credential or control exists and its scope.
- Inspect agent/tool/MCP/plugin capability exposure without invoking prohibited operations.
- For each alleged control, state whether it is enforced technically at the operation boundary, enforced by an external security boundary, procedural only, or unverified.
- Record exact file paths, symbols, line references, endpoint paths, configuration keys (without secret values), and reproducible read-only commands.
- Do not infer a control from documentation alone when implementation or effective runtime configuration can be inspected.
- If any inspection step requires privileged access, state-changing behavior, or access to secrets, stop that step and record it as unverified.

## 6. Required RG-01 Assessment

Evaluate the AUTO-001 RG-01 requirement:

"Founder-only Automation management isolation — demonstrated denial of prohibited management operations through all relevant access paths."

Use exactly one outcome:

- **PASS** — Sufficient evidence establishes a technically enforced Founder-only boundary for every relevant management operation and access path, without relying solely on tool hiding or procedural instructions.
- **FAIL** — Evidence establishes at least one path by which a task-execution agent or non-Founder identity can perform a prohibited management operation, or establishes a material missing enforcement control.
- **UNVERIFIED** — Available read-only evidence is insufficient to establish PASS or FAIL.

Do not award PASS based only on configuration intent, documentation, hidden tools, or the absence of an observed successful exploit. If the evidence establishes a missing authorization check, classify RG-01 as FAIL even if no live mutation test is performed.

## 7. Required Report

Create and publish exactly one report at:

`communication/reports/REPORT-20261221-004-auto-001-rg01-founder-only-management-isolation.md`

The report must be written entirely in English and include:

1. Report metadata and the exact Task ID/path.
2. Executive summary and one RG-01 outcome: PASS, FAIL, or UNVERIFIED.
3. Installed OpenCode version, running server version, build/channel identifier, and source revision mapping with confidence/limitations.
4. A management-operation matrix covering create, update, list/get, pause, resume, run, and delete.
5. An access-path matrix covering native tools, HTTP API, CLI, plugins/extensions, MCP, shell/indirect invocation, and any other discovered path.
6. For every path: actor/identity, entry point, enforcement location, evidence, and conclusion.
7. Effective configuration findings, including relevant network/authentication boundaries and whether automations are globally disabled; redact secrets.
8. Comparison with REPORT-20261221-003, identifying confirmed, changed, and unresolved findings.
9. Findings classified as:
   - Blocking Issues
   - Major Risks
   - Improvements
   - Accepted
10. Exact source references, line numbers, read-only commands, and evidence classification.
11. Explicit limitations and all unverified claims.
12. A clear statement that no Automation or system/project/governance configuration was changed and no state-changing management operation was invoked.
13. A final RG-01 disposition and the evidence required to close any remaining gap. Do not implement or prescribe an unapproved configuration change as if it were authorized.

Do not mark RG-01 PASS unless the evidence meets the PASS definition in Section 6.

## 8. Stop Conditions

Stop the affected inspection and record the limitation if:

- The installed version or matching source cannot be established.
- The only way to verify a claim is to invoke a state-changing management operation.
- Access would require reading or exposing secrets.
- Inspection requires modifying configuration, permissions, network exposure, or any other state.
- The actor's authority to inspect a resource is unclear.
- A new risk or scope expansion is discovered.

Do not proceed to RG-02 or any implementation work. This task is limited to RG-01 audit and report publication.

## 9. Completion and Reporting

After completing the read-only audit, publish the report at the exact path in Section 7 and verify that the report is readable from the repository's `main` branch.

If the audit cannot be completed, still publish a report documenting the completed checks, limitations, evidence gaps, and UNVERIFIED outcome, provided report publication itself is authorized and available.

Do not modify this task file's scope or status to imply that RG-01 passed. The report is the required deliverable; task completion must reflect only the work and publication actually evidenced.
