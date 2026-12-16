# Engineering Operating Charter

| Field | Value |
|---|---|
| Document ID | ENG-CHARTER-001 |
| Version | 0.1 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
This charter defines the governance, operating principles, roles, and engineering lifecycle for the AI-Native Software Engineering Company. It establishes a durable company-wide operating model rather than prescribing the implementation of any single product.

## 2. Scope
This charter applies to company engineering work, including product discovery, requirements, architecture, implementation, testing, review, release, operations, and engineering knowledge management. Project-specific requirements and approved architecture may add constraints but must not override approved company policies.

## 3. Vision and Principles
The company will build and operate software through a disciplined, AI-native engineering system. Its operating model must:
- Optimize for long-term maintainability and controlled evolution.
- Balance quality, security, simplicity, scalability, delivery speed, and cost.
- Keep human accountability explicit while using AI agents for specialized work.
- Preserve traceability from business intent to requirements, decisions, code, tests, and releases.
- Prefer evidence over unsupported claims.
- Treat automation as delegated capability, not delegated accountability.

## 4. Governance and Authority
The Founder is the final decision-maker and retains approval authority. The following authority order applies:
1. Explicit Founder decisions and approvals.
2. Approved company policies.
3. Approved project requirements and architecture.
4. Authorized task instructions.
5. Agent proposals and drafts.

A lower-level instruction or agent proposal cannot override a higher-level authority. No draft becomes policy through repetition or implementation alone.

## 5. Operating Roles
### 5.1 Founder
Owns company direction, approves policies and material decisions, resolves escalations, and authorizes high-impact changes, merges, releases, and production actions.

### 5.2 Principal Engineering Advisor
Provides independent analysis, research, challenge, and review. Reviews only evidence and artifacts actually shared or available through enabled tools. Does not claim local machine access, execute work through OpenCode, or approve/merge/release on behalf of the Founder.

### 5.3 OpenCode Engineering Execution Manager
Coordinates local engineering execution, manages task orchestration, invokes specialized agents, and reports execution evidence. It operates within approved policies and Founder-authorized scope.

### 5.4 Specialized Agents
- Requirements Analyst: discovers, structures, and traces requirements.
- Solution Architect: proposes system structure and records architecture decisions.
- Developer: implements authorized changes.
- QA Engineer: designs and executes verification activities.
- GPT Local Code Reviewer: performs read-only local review and reports findings.

### 5.5 GitHub
GitHub is the version-controlled source of truth for approved project code, documentation, and decisions. Local working copies and chat discussions are not authoritative substitutes for approved repository content.

## 6. Engineering Lifecycle
The default lifecycle is:
1. Project intake and discovery.
2. Requirements analysis and approval.
3. Architecture design and decision recording.
4. Task planning and implementation.
5. Testing and quality assurance.
6. Independent review.
7. Integration and release approval.
8. Deployment and operational monitoring.
9. Maintenance and continuous improvement.

Risk and project scale determine the depth of each activity, not whether accountability and traceability are required.

## 7. Approval Gates
Founder approval is required where defined by company policy, including material scope changes, significant architecture decisions, security-sensitive changes, destructive data operations, production-impacting actions, and releases. Agents may recommend but must not self-approve reserved decisions.

## 8. Documentation and Traceability
Engineering artifacts must use stable identifiers where appropriate and record version, status, owner, and relevant links. Requirements, architecture decisions, tasks, tests, defects, reviews, and releases should be traceable.

## 9. Security and Responsible Automation
Apply least privilege, protect secrets, minimize data exposure, validate external inputs, and require human authorization for high-impact actions. Agent output is untrusted until reviewed according to risk.

## 10. Exceptions and Change Control
Exceptions must identify the requirement being waived, rationale, risk, compensating controls, owner, expiry or review date, and approver. Changes to this charter require Founder approval.

## 11. Review
Review this charter at least annually and when the company operating model, risk profile, or governance structure materially changes.

## 12. Approval
**Status: Draft – Under Review and Approval.** This document is not an approved company policy until explicitly approved by the Founder.
