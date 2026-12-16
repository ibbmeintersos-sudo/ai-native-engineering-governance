# Code Review, Integration, and Release Standard

| Field | Value |
|---|---|
| Document ID | REV-REL-001 |
| Version | 0.2 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Define independent review, controlled integration, release readiness, and authorization boundaries.

## 2. Review Principles and Independence
Review depth is proportional to risk. Review correctness, security, reliability, maintainability, performance, test quality, requirement conformance, and operational impact. Authors must not self-approve changes requiring independent review. The read-only GPT Local Code Reviewer cannot modify code or Git state.

## 3. Review Inputs
Provide complete diff, task/requirement IDs, approved architecture and ADRs, test evidence, migration/configuration impact, dependency changes, and known risks. Missing evidence results in Blocked, not implicit approval.

## 4. Finding Severity
- **Critical:** immediate severe risk to security, data integrity, or system integrity.
- **High:** major vulnerability or defect with significant likely impact.
- **Medium:** meaningful correctness, reliability, maintainability, or operational concern.
- **Low:** limited impact issue.
- **Informational:** observation or optional improvement.

Each finding states location, evidence, impact, severity rationale, and recommended remediation. Do not inflate severity to express preference.

## 5. Review Outcomes
Use: Approved (no blocking findings), Changes Requested (blocking findings remain), Approved with Accepted Risks (only when an authorized human explicitly accepts documented non-blocking risk), or Blocked (required evidence/context missing). A review outcome is a technical recommendation, not permission to merge or release.

## 6. Finding Disposition and Conflict
The author addresses findings or provides evidence-based responses. The reviewer verifies material fixes. If QA and review disagree, OpenCode records both positions and evidence, pauses the affected gate, and escalates to the Founder where risk or acceptance authority is reserved. No agent may silently waive another function's blocking finding.

## 7. Integration Controls
Use reviewable commits and protected branches. Require configured automated checks and appropriate independent review before integration. Resolve conflicts deliberately and rerun relevant checks against the final integrated commit. Protected-branch merge requires explicit authorization under PERM-POL-001. Record PR, approvals, checks, merge actor, and resulting commit.

## 8. Release Readiness
A candidate requires approved scope/requirements, accepted material ADRs, completed implementation, QA report, review disposition, resolved or explicitly accepted defects, security/dependency checks proportionate to risk, release notes/version, deployment and monitoring plan, backup/recovery and rollback/forward-fix plan, and named operational owner.

## 9. Release Authorization
Founder retains final release approval. QA, reviewers, and OpenCode provide evidence and recommendations only. Production deployment requires action-specific authorization and must record approver, approval reference, actor, environment, time, commit, version, outcome, and post-deployment validation.

## 10. Versioning and Post-Release
Use Semantic Versioning where compatible with the product's release model. Document breaking changes, capabilities, fixes, migrations, compatibility, and known issues. After release, record incidents, monitoring outcome, rollback/recovery actions, and follow-ups.

## 11. Approval
**Status: Draft – Under Review and Approval.**
