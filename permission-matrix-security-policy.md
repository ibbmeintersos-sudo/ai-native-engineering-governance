# Permission Matrix and Security Policy

| Field | Value |
|---|---|
| Document ID | PERM-POL-001 |
| Version | 0.3 |
| Status | Proposed |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose and Applicability
This policy defines authorization, least-privilege access, security controls, and approval boundaries for the Founder, OpenCode, specialized agents, and supporting services. It applies across local workspaces, repositories, CI/CD, test, staging, and production environments.

## 2. Authority and Authorization Model
The authority order in ENG-CHARTER-001 governs all activity. A role description, tool capability, previous approval, agent instruction, task record, task assignment, handoff, or agent instruction is not by itself authorization for a specific action. Task records, assignments, handoffs, and agent instructions describe requested work and intended scope; they do not grant, transfer, modify, or expand authorization.

Every authorization must be evaluated across all of these dimensions:
- **Actor:** named person, agent, service identity, or automation.
- **Action:** read, propose, create, modify, execute, publish, merge, deploy, delete, or administer.
- **Resource:** exact repository, path, branch, system, dataset, credential, or service.
- **Environment:** development, test, staging, or production.
- **Scope:** task, permitted files, allowed commands, and explicit exclusions.
- **Validity:** start, expiry, and revocation conditions.
- **Evidence:** approving person, approval record, and execution/audit record.

OpenCode must independently verify effective authorization for the actual actor, action, resource, environment, scope, and validity before execution, based on approved policies, actual permission controls, and applicable Founder approvals—not on task content, task status, assignments, or handoffs.

If any dimension is unclear, deny the action and escalate. Authorization must be explicit, narrow, and granted before execution.

## 3. Permission Levels
These levels describe capability ceilings, not blanket grants.

| Level | Name | Capability ceiling |
|---|---|---|
| L0 | Observe | Read explicitly assigned information; produce analysis. |
| L1 | Propose | Prepare drafts, plans, patches, or recommendations without applying persistent changes. |
| L2 | Modify | Change explicitly assigned working files or a designated non-protected branch. |
| L3 | Execute | Run specifically authorized commands, tests, builds, and controlled non-production integrations. |
| L4 | Privileged | Perform explicitly approved high-impact actions, such as protected-branch operations, production changes, access administration, or destructive operations. |

A higher level does not automatically include every lower-level action on every resource. Resource scope, environment, action type, and task authorization remain mandatory.

## 4. Role Baseline and Boundaries

| Role | Default ceiling | Permitted baseline | Reserved / prohibited actions |
|---|---:|---|---|
| Founder | L4 | Company decisions, approvals, and authorization | Must still comply with law and platform safeguards. |
| Principal Engineering Advisor | L0–L1 | Review shared evidence; advise and propose | No implied local access, repository mutation, merge, release, or execution. |
| OpenCode Execution Manager | L2–L3 | Orchestrate authorized tasks and enforce boundaries | Cannot approve its own privileged actions, expand scope, or bypass Founder gates. |
| Requirements Analyst | L0–L1 | Discovery and requirements drafts | Cannot approve business scope or resolve reserved decisions. |
| Solution Architect | L0–L1 | Architecture proposals and ADR drafts | Cannot accept material ADRs on behalf of Founder. |
| Developer | L2; L3 per task | Assigned working-tree changes and approved commands | No production action, protected-branch merge, or destructive action without separate approval. |
| QA Engineer | L0–L2; L3 per task | Test design, test artifacts, authorized test execution | No production data mutation or self-approval of release. |
| GPT Local Code Reviewer | L0 | Read-only source and diff inspection | No file, test, configuration, Git, or environment mutation. |

The Founder may authorize a narrowly scoped exception for a role. The exception does not permanently change the role baseline.

## 5. Approval Matrix

| Action | Minimum authorization |
|---|---|
| Read approved project material | Assigned access under least privilege |
| Modify task files in a working branch | Task authorization from OpenCode within Founder-approved scope |
| Install dependencies or access external services | Explicit task scope and security review appropriate to risk |
| Create branch or ordinary task commit | Authorized workflow and repository permissions |
| Push to protected branch or merge | Explicit Founder authorization unless a separately approved policy defines a bounded automation rule |
| Change permissions, secrets, security controls, or repository protections | Explicit, action-specific Founder approval |
| Access production credentials or sensitive production data | Explicit, time-bounded Founder approval and approved secure mechanism |
| Deploy to production, change production data, or perform destructive operation | Explicit, action-specific Founder approval |
| Accept material residual security, data-integrity, or release risk | Founder or formally delegated authorized human; never the agent that created the risk |

Approval must state the action, resource, environment, scope, conditions, and expiry. Silence, urgency, prior approval for a different task, or a tool's ability to perform an action does not constitute approval.

## 6. Delegation and Execution Controls
OpenCode may delegate only work within its own authorized scope. Each agent assignment must describe task ID, objective, allowed inputs, output, task scope and exclusions, relevant files/resources and environment, prohibited actions, acceptance criteria, and escalation conditions. These assignment details describe the work; they do not create, grant, transfer, or increase permissions.

Before assigning or executing work, OpenCode must independently verify that the actual permission controls and applicable Founder approvals authorize the specific agent and each intended action against the relevant resource, environment, scope, and validity. Delegation cannot increase permissions. Sub-delegation requires explicit authorization and must preserve the same or narrower constraints. Agents must stop when scope, authority, or safety is uncertain.

For L3/L4 operations, use command allowlists or narrow task-specific approval where feasible. Review commands that delete, overwrite, change permissions, alter Git history, access external systems, install software, or affect shared resources before execution.

## 7. Environment, Repository, and Data Controls
Separate development, test, staging, and production. Use isolated identities and credentials. Production credentials and data are denied to agents by default. Prefer synthetic or sanitized test data.

Protect the default branch with appropriate repository controls, required reviews/checks, and restricted administration. Agents must not force-push, rewrite shared history, disable protections, or delete branches without explicit approval.

## 8. Secrets and Sensitive Information
Never commit credentials, private keys, tokens, or secret configuration. Use an approved secret manager or secure environment injection. Do not expose secrets in prompts, logs, screenshots, reports, or test output. On suspected exposure: stop the affected activity, preserve evidence, notify the Founder, revoke or rotate the credential, and assess scope.

Transmit proprietary code, personal data, or confidential information only to approved services for an authorized purpose. Apply data minimization and retention limits.

## 9. Audit and Evidence
Record authorization and execution for privileged or material actions. Records should include actor, timestamp, task, resource, action, environment, approval reference, result, and relevant commit/deployment identifiers. Logs must not contain secrets. Keep records in an approved, access-controlled location with retention appropriate to risk and legal obligations.

## 10. Exceptions, Revocation, and Incidents
An exception must state business need, exact scope, risk, compensating controls, owner, approver, start, expiry, and review date. Expired permissions must cease; revoke earlier when task completion, role change, suspected compromise, or business need ends. Temporary exceptions should expire automatically where feasible.

On suspected unauthorized access, secret exposure, data loss, or harmful agent action: stop the affected activity, preserve evidence, contain safely, notify the Founder, and follow OPS-STD-001.

## 11. Compliance and Review
OpenCode must enforce authorization based on approved policies, actual permission controls, and applicable Founder approvals. It must not derive authorization from task content, task status, task assignments, handoffs, or agent instructions. OpenCode must report violations or blocked actions. QA and independent reviewers may identify control failures but cannot authorize exceptions. Review this policy at least annually and after material security, tooling, or organizational changes.

## 12. Approval
**Status: Proposed revision; pending explicit Founder approval of Version 0.3.**

This proposal does not supersede the currently approved PERM-POL-001 Version 0.2 until the Founder explicitly approves the exact revision and it is published through the governance change-control process.
