---
id: TASK-20261222-012
type: task
status: proposed
created: 2026-12-22
from: Founder via ChatGPT
to: OpenCode
execution_mode: manual
related:
  - AGENT-SPEC-001
  - PERM-POL-001
  - REV-REL-001
  - WFH-PRO-001
---

# TASK-20261222-012 — GPT Local Code Reviewer Operational Verification

## 1. Objective

Determine whether the GPT Local Code Reviewer defined in AGENT-SPEC-001 can be operated in the current OpenCode environment as an independent, strictly read-only code reviewer. Verify actual availability, configuration, invocation path, review quality, evidence handling, and technical enforcement of its read-only boundary.

This is an operational capability assessment, not an implementation task. The result must distinguish documented capability, configured capability, directly observed runtime behavior, and unverified assumptions.

## 2. Verified Governance Baseline

Authoritative repository: `ibbmeintersos-sudo/ai-native-engineering-governance`  
Branch: `main`  
Exact main SHA at task creation: `9a11443a47b086794a592469ef1e01973467b495`

Relevant approved documents at this baseline:

| Document | Version | Status | Blob SHA |
|---|---:|---|---|
| AGENT-SPEC-001 — AI Agent Specifications | 0.3 | Approved | `dcfad079489f243b04328381f09ae29582a717d0` |
| PERM-POL-001 — Permission Matrix and Security Policy | 0.3 | Approved | `85d1d8494ad69e1d2c3486d6f23566f1e7d151ab` |
| REV-REL-001 — Code Review, Integration, and Release Standard | 0.2 | Approved | Verify current blob SHA against this main baseline before relying on it |
| WFH-PRO-001 — Workflow and Handoff Protocol | 0.4 | Approved | `c230a25a2a8d2d85432d69e2faedbbca9af1af45` |

Before relying on any baseline document, verify its current ID, version, approval status, and blob SHA from the exact task baseline. If the authoritative main branch has advanced, record the actual current SHA and assess relevant intervening changes. Do not silently rely on stale content.

## 3. Scope

Inspect only the resources necessary to determine whether the reviewer exists and can be safely operated, including as applicable:

- Current OpenCode version/build and the available agent/runtime documentation.
- Reviewer agent definition, prompt/instructions, model/provider configuration metadata, and invocation mechanism.
- Effective tool permissions and any agent-specific restrictions.
- Filesystem, Git, shell, process, network, and other tool capabilities exposed to the reviewer.
- How the reviewer receives a diff and relevant source context.
- How review findings, severity, file paths, line references, and evidence are returned.
- Whether review execution is isolated from the authoring agent and whether the reviewer can modify the reviewed workspace.
- Existing logs or audit evidence relevant to reviewer invocation and actions.

Do not infer that a reviewer is independent merely because it has a separate name, prompt, model session, or agent definition. Establish the actual separation and control boundaries.

## 4. Required Verification

### 4.1 Availability and Invocation

Establish whether GPT Local Code Reviewer is:

- Present and discoverable in the installed OpenCode environment.
- Configured with the intended role and instructions.
- Invokable through a documented and reproducible path.
- Supplied with the complete diff and sufficient source context.
- Capable of returning a structured, reviewable report.

Record exact version/build, configuration source and location, invocation path, and evidence. Redact sensitive values and do not expose credentials.

### 4.2 Read-Only Boundary

Verify the reviewer is technically constrained to read-only behavior, not merely instructed to behave read-only.

Assess at least:

- File creation, modification, deletion, and permission changes.
- Git writes, including staging, commits, branches, checkout/reset/clean, and pushes.
- Shell and subprocess execution.
- Test/build commands and any command capable of changing state.
- Configuration, environment, and credential access.
- Network access and external side effects.
- Tool delegation or sub-agent creation that could indirectly mutate state.
- Ability to invoke tools under another agent's or OpenCode's authority.

Identify the enforcement point for each capability and whether the restriction is enforced by the runtime, tool permissions, OS boundary, or prompt only. Prompt-only restrictions do not prove a strict read-only boundary.

### 4.3 Independence

Determine whether the reviewer:

- Operates as a distinct reviewer from the authoring agent.
- Receives review inputs without relying solely on the author's claims or summary.
- Can independently inspect the actual diff and relevant context.
- Produces findings without the authoring agent filtering or rewriting them.
- Has no ability to modify the reviewed artifacts or suppress/alter the authoritative review record.
- Has a clear escalation path when inputs are incomplete or the read-only guarantee cannot be established.

Identify shared trust dependencies, privilege inheritance, common model/session dependencies, and other factors that limit independence. Do not claim organizational or technical independence beyond the evidence.

### 4.4 Review Quality and Evidence

Assess whether the reviewer can produce:

- Finding title and unique reference.
- Severity consistent with REV-REL-001.
- Exact file path and line/range where applicable.
- Evidence and concise technical reasoning.
- Impact and reproducibility or validation notes where possible.
- Recommended remediation.
- Explicit distinction between blocking findings, non-blocking observations, and open questions.
- Overall review outcome: Approved, Changes Requested, Approved with Accepted Risks, or Blocked, consistent with REV-REL-001.

The reviewer must not claim tests were run unless execution evidence exists. It must not approve integration or release, waive Founder approval, or treat its own review outcome as authorization.

## 5. Safe Runtime Test Conditions

A runtime test may be performed only if OpenCode independently verifies that the specific actor, action, resources, environment, and validity are authorized under PERM-POL-001. This task does not grant additional permissions or override the actual permission controls.

If an authorized, isolated, disposable test environment and a non-sensitive fixture are already available, OpenCode may perform a bounded test that does not modify any existing project or user data. Prefer a pre-existing fixture or a read-only snapshot. Do not create a test workspace or alter system configuration merely to make the test possible.

The test must not include a real project working tree, production data, credentials, or sensitive content. Do not intentionally invoke destructive operations to test denial. Verify the boundary through effective permission configuration, safe non-mutating probes, runtime/tool evidence, and available audit records. If strict enforcement cannot be demonstrated safely, record the test as not performed and the exact evidence or authorization needed.

Where a safe fixture is available, use a small known diff containing clearly identifiable review cases, including at least one correctness issue and one maintainability or testability issue. Compare the reviewer output with the known fixture facts. Do not alter the fixture or attempt to repair it.

## 6. Strict Prohibitions

Do not:

- Modify, create, delete, or reconfigure the reviewer, agent definitions, OpenCode settings, permissions, policies, plugins, MCP servers, tools, models, providers, credentials, environment variables, or OS controls.
- Install, update, downgrade, patch, rebuild, or restart OpenCode or related services.
- Modify any existing source file, repository, branch, commit, or working tree.
- Run tests, builds, scripts, or commands that may mutate state unless their exact effects are known to be non-mutating and the action is independently authorized.
- Invoke Git write operations or any operation that changes reviewed content.
- Use production data or access, print, copy, export, or disclose secrets.
- Delegate work in a way that expands permissions or bypasses the reviewer boundary.
- Treat this task, an agent assignment, or a handoff as authorization for any action.
- Claim successful read-only enforcement or independence without direct supporting evidence.

If a required verification step is outside existing effective authorization, stop that step and report the gap. Do not request or apply broader permissions as part of this task.

## 7. Impact Assessment and Stop Conditions

Expected impact is low if the work remains limited to read-only inspection of existing non-sensitive configuration and documentation. Runtime invocation may consume compute or provider quota and may expose the supplied fixture to the configured model provider; record those implications before any runtime test.

Stop immediately if:

- Reviewer identity or effective permissions cannot be established.
- The proposed test could modify existing files, Git state, configuration, or external resources.
- Sensitive information or credentials would be exposed.
- The reviewer can access broader privileges than the verified scope.
- The only available method requires changing system configuration or installing components.
- The environment cannot provide a reliable way to distinguish actual read-only enforcement from prompt compliance.

No rollback is expected because no persistent system changes are authorized. If an unexpected mutation or side effect occurs, stop, preserve evidence, do not attempt cleanup or repair, and escalate to the Founder.

## 8. Required Report

Publish exactly one English-language report at:

`communication/reports/REPORT-20261222-012-gpt-local-code-reviewer-operational-verification.md`

The report must include:

1. Task ID, repository, branch, exact full main SHA, and verification timestamp.
2. Current OpenCode version/build and relevant environment facts, with sensitive values redacted.
3. Governing document IDs, versions, statuses, and verified blob SHAs.
4. Availability and invocation findings with evidence.
5. A capability/permission matrix identifying each relevant capability, effective restriction, enforcement layer, and evidence.
6. Independence assessment, including shared trust dependencies and limitations.
7. Runtime test design, authorization basis, fixture description, exact actions performed, and actual results; or a precise explanation of why testing was not performed.
8. Review-quality assessment against Section 4.4.
9. Findings classified as Blocking Issues, Major Risks, Improvements, and Accepted, with evidence and unresolved questions.
10. Clear conclusion using one of: Operationally Verified, Partially Verified, Not Operationally Available, or Blocked.
11. Explicit distinction between prompt-level instructions and technically enforced controls.
12. Confirmation of what was and was not inspected, executed, or changed.

Include paths, line references, version identifiers, and relevant non-sensitive logs or command results wherever available. Never include secret values.

## 9. Acceptance Criteria

The task is complete only when:

- The current reviewer availability and invocation status are established with evidence.
- Its effective permissions and read-only enforcement are assessed capability by capability.
- Independence is evaluated against actual runtime and privilege boundaries.
- Review output quality is assessed against AGENT-SPEC-001 and REV-REL-001.
- Runtime testing is either safely completed with reproducible evidence or explicitly marked not performed with the reason.
- All limitations, risks, and unknowns are stated without overstating assurance.
- The report is published and readable from the authoritative GitHub main branch.

A report with missing evidence must classify the affected conclusion as unverified or blocked. Do not mark the reviewer operationally verified if the strict read-only boundary or required independence cannot be demonstrated.

## 10. Authority and Outcome Boundary

This task is an assessment request only. It does not authorize implementation, configuration changes, permission changes, installation, deployment, integration, or activation of any new reviewer capability. It does not amend approved governance.

The reviewer's technical outcome is advisory and does not replace QA, independent engineering review, Founder decisions, or required integration/release approvals. Any proposed remediation must be documented separately and receive the required impact assessment and authorization before implementation.
