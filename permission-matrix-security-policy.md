# Permission Matrix and Security Policy

| Field | Value |
|---|---|
| Document ID | PERM-POL-001 |
| Version | 0.1 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Establish least-privilege access, security controls, and approval boundaries for humans, OpenCode, and specialized agents.

## 2. Core Security Principles
- Least privilege and need-to-know access.
- Explicit authorization for consequential actions.
- Separation of implementation, verification, review, and approval.
- Secret minimization and secure handling.
- Auditability of changes and privileged actions.
- Default deny when permission is unclear.

## 3. Permission Levels
The following levels are a proposed baseline and require Founder approval.

| Level | Name | General capability |
|---|---|---|
| L0 | Observe | Read assigned context and produce analysis; no modifications. |
| L1 | Propose | Prepare proposed changes or plans; no persistent execution. |
| L2 | Modify | Modify authorized working files within a defined task. |
| L3 | Execute | Run approved commands, tests, builds, and controlled integrations. |
| L4 | Privileged | Perform high-impact operations only with explicit, action-specific human authorization. |

A level does not automatically grant every capability in that category. Scope, environment, resource, and task authorization still apply.

## 4. Proposed Role Matrix

| Role | Default level | Allowed scope | Prohibited without explicit authorization |
|---|---:|---|---|
| Founder | L4 | All company decisions and approvals | Subject to applicable law and platform controls |
| Principal Engineering Advisor | L0–L1 | Shared artifacts, analysis, recommendations | Local execution, repository mutation, merge, release |
| OpenCode Manager | L2–L3 | Orchestration and authorized local workflow | Bypassing approval gates or granting itself privileges |
| Requirements Analyst | L0–L1 | Requirements and discovery artifacts | Product decisions reserved for Founder |
| Solution Architect | L0–L1 | Architecture proposals and ADR drafts | Approving material architecture decisions |
| Developer | L2–L3 | Assigned working-tree changes and approved commands | Production changes, unapproved destructive actions |
| QA Engineer | L2–L3 | Test artifacts and approved test execution | Falsifying results or changing production data |
| Local Code Reviewer | L0 | Read-only source and diff inspection | Any file modification or Git write action |

## 5. Environment Boundaries
Separate development, test, staging, and production environments. Production credentials and data must not be exposed to agents by default. Use synthetic or sanitized data where practical. Production access must be individually authorized, time-bounded, and logged.

## 6. Shell and Command Execution
Commands must be scoped to the task and understood before execution. Review commands that delete, overwrite, change permissions, access external systems, install packages, or alter Git history. Destructive or privileged commands require explicit approval. Avoid broad shell commands when a narrower operation is available.

## 7. File System and Git
Agents may access only authorized workspaces. The Local Code Reviewer is strictly read-only. Developers may modify assigned working-tree files but must not merge or push protected branches unless separately authorized. Do not rewrite shared history or delete branches without approval.

## 8. Network and External Services
Network access should be disabled by default where unnecessary. External requests, downloads, package registries, APIs, and uploads must be limited to approved purposes. Do not transmit proprietary code, personal data, or secrets to unapproved services.

## 9. Secrets and Sensitive Data
Never commit secrets. Use approved secret managers or environment injection. Do not print secrets in logs, prompts, reports, screenshots, or test output. If a secret is exposed, stop use, notify the Founder, rotate or revoke it, and assess exposure.

## 10. Dependencies and Supply Chain
Use trusted sources, pin or constrain versions where appropriate, review licenses and known vulnerabilities, and record material dependency changes. Do not install unreviewed packages into production environments.

## 11. Approval Gates
Explicit Founder approval is required for:
- Production deployment or production data changes.
- Destructive data or infrastructure operations.
- Permission escalation and access to sensitive resources.
- Security-control changes or exceptions.
- Material architecture or scope changes.
- Protected-branch merge or release where company policy requires it.

Approval must identify the action and scope; vague or historical approval is not sufficient for a materially different action.

## 12. Incident Response
On suspected unauthorized access, secret exposure, data loss, or harmful agent action: stop the affected activity, preserve evidence, restrict access where safe, notify the Founder, and follow the incident process in OPS-STD-001.

## 13. Exceptions
Document the requested exception, business need, scope, risks, compensating controls, expiry, and Founder approval. Temporary exceptions must expire automatically where technically feasible.

## 14. Approval
**Status: Draft – Under Review and Approval.** This policy and its proposed permission matrix are not active until explicitly approved by the Founder.
