# Development and Code Quality Standard

| Field | Value |
|---|---|
| Document ID | DEV-STD-001 |
| Version | 0.2 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Define implementation practices that produce secure, maintainable, testable, and reviewable software.

## 2. Implementation Authorization
Implement only tasks that meet WFH-PRO-001 readiness requirements and reference an approved requirement/architecture baseline, or carry explicit Founder authorization for provisional work. Respect task scope, exclusions, permission ceiling, and environment. Stop and escalate when the design or scope materially changes.

## 3. Code Quality
Follow repository conventions and supported language/framework guidance. Prefer readable, cohesive modules, explicit behavior, clear names, and simple abstractions. Control complexity, coupling, global state, hidden side effects, and duplicated logic. Apply formatters, linters, static analysis, and type checks where appropriate; record tool versions and relevant failures.

## 4. Secure Development
Use secure defaults, input validation, output encoding, safe error handling, appropriate authentication/authorization, least privilege, and protection of data in transit/at rest as applicable. Consider technology-relevant vulnerability classes and threat boundaries. Never suppress a security finding merely to make a check pass.

## 5. Dependencies and Supply Chain
Evaluate purpose, provenance, maintenance, license, compatibility, and known vulnerabilities. Prefer trusted sources, reproducible lockfiles, pinned or constrained versions, and minimal dependency sets. Review material upgrades and record them.

## 6. Data, Schema, and Migration
Treat schema and data migrations as high-risk. Document compatibility, sequencing, backup, validation, failure handling, and recovery/forward-fix strategy. Test migrations against representative non-production data. Production migration or destructive data change requires explicit Founder approval.

## 7. Configuration and Secrets
Separate configuration from code. Provide safe examples and templates without real credentials. Use approved secret storage/injection. Ensure secret files are excluded from version control and verify no secrets are present before commit.

## 8. Testing
Add or update unit, integration, contract, system, and end-to-end tests as appropriate to risk. Tests should be deterministic, isolated, and independent of uncontrolled production services/data. Report tests not run and why.

## 9. Change Report
Include task and requirement references, rationale, changed files/components, key decisions, commands actually run and results, tests, migration/configuration impact, known limitations, residual risks, and documentation updates.

## 10. Prohibited Practices
Do not commit secrets, conceal failures, disable controls to obtain green checks, falsify execution, introduce unrelated changes, rewrite shared history, or expand scope without authorization.

## 11. Review Readiness
Inspect the complete diff, remove temporary artifacts, run relevant checks, verify acceptance criteria, check dependency and secret changes, and ensure traceability and documentation are complete.

## 12. Approval
**Status: Draft – Under Review and Approval.**
