# Code Review, Integration, and Release Standard

| Field | Value |
|---|---|
| Document ID | REV-REL-001 |
| Version | 0.1 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Define independent review, controlled integration, release readiness, and release authorization.

## 2. Review Principles
Review depth must be proportional to risk. Reviewers should focus on correctness, security, reliability, maintainability, performance, test quality, and requirement conformance. Findings must be evidence-based and actionable.

## 3. Review Inputs
Provide the change diff, task and requirement references, architecture and ADR context, test evidence, migration details, configuration impact, and known risks.

## 4. Review Findings
Classify findings consistently:
- Critical: immediate severe security, data integrity, or system integrity risk.
- High: major defect or vulnerability likely to cause significant impact.
- Medium: meaningful correctness, maintainability, or reliability concern.
- Low: limited impact issue or minor improvement.
- Informational: observation or optional suggestion.

Each finding should state location, evidence, impact, and recommended action. A finding's severity should be justified.

## 5. Independent Review
The GPT Local Code Reviewer is read-only and may report findings but must not modify files or Git state. Other review mechanisms may be used, but review independence and evidence must be preserved. Authors should not self-approve changes that require independent review.

## 6. Review Outcomes
Possible outcomes:
- Approved: no blocking findings remain.
- Changes Requested: blocking findings require remediation.
- Approved with Accepted Risks: an authorized person explicitly accepts documented non-blocking residual risks.
- Blocked: required evidence or context is missing.

A reviewer recommendation is not a merge authorization.

## 7. Integration Controls
Use version control and reviewable changes. Protect important branches. Require appropriate automated checks and review before integration. Resolve conflicts deliberately and verify the final integrated result. GitHub is the source of truth for approved repository state.

## 8. Release Readiness
A release candidate should have:
- Approved scope and relevant requirements.
- Accepted architecture decisions.
- Completed implementation and review.
- Passing required tests or formally accepted exceptions.
- Resolved or accepted defects.
- Security and dependency checks appropriate to risk.
- Release notes and version identifier.
- Deployment, monitoring, backup, and rollback plans.
- Operational ownership and support readiness.

## 9. Versioning and Release Notes
Use Semantic Versioning where the product and release model support it. Document breaking changes, new capabilities, fixes, migrations, known issues, and compatibility requirements. Do not imply compatibility without evidence.

## 10. Deployment and Rollback
Production deployment requires explicit authorization. Use a controlled deployment plan, verify health after deployment, monitor relevant signals, and define rollback or recovery criteria. Data migrations may require forward-fix strategies rather than simple rollback; assess this in advance.

## 11. Release Approval
The Founder retains final release approval authority. QA, reviewers, and OpenCode may provide recommendations and evidence but cannot replace the required approval.

## 12. Post-Release
Record release identifier, commit, deployment environment, approver, deployment outcome, incidents, and follow-up actions. Feed lessons into maintenance and continuous improvement.

## 13. Approval
**Status: Draft – Under Review and Approval.**
