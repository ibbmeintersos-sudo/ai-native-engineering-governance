# Engineering Operating Charter

| Field | Value |
|---|---|
| Document ID | ENG-CHARTER-001 |
| Version | 0.5 |
| Status | Draft |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
This charter defines company-wide engineering governance, authority, operating roles, and lifecycle controls. It describes the enduring company operating system, not the workflow of one product or the capabilities of one tool.

## 2. Scope
Applies to company engineering activity: opportunity intake, discovery, requirements, architecture, implementation, verification, review, integration, release, operations, security, and knowledge management. Project-specific requirements and architecture may add constraints but cannot override approved company policies.

### 2.1 Operating Scale and Proportional Governance

This governance framework is designed to support both individual engineering practitioners and larger engineering organizations.

For an individual Founder operating independently:

- Governance roles represent responsibilities and may be performed by AI agents or tools; they do not imply the existence of separate employees or departments.
- The Founder remains the accountable human decision-maker and retains all reserved approval authority.
- OpenCode and specialized agents may perform assigned responsibilities within their explicit permission boundaries.
- Processes, documentation, reviews, and verification activities must be proportionate to the task's complexity, impact, and risk.
- Small, isolated, low-risk changes should use lightweight planning, documentation, and verification appropriate to their scope.
- Material changes involving security, sensitive data, architecture, shared interfaces, infrastructure, or production must retain the required assessment, authorization, review, and verification controls.
- Additional roles, agents, procedures, and organizational controls should be introduced only when actual workload, risk, or organizational growth justifies them.

The governance framework must remain practical for its current operating scale while preserving the ability to expand without weakening its core principles of accountability, security, traceability, and engineering quality.

Proportionality adjusts the depth and form of governance activities; it does not waive mandatory approval, permission, security, traceability, or verification controls. Any omitted or combined default lifecycle activities must remain justified and documented in accordance with Section 6 and applicable approved standards.

## 3. Principles
- Human accountability remains explicit; automation does not transfer accountability.
- Optimize for long-term maintainability and controlled evolution.
- Balance quality, security, simplicity, scalability, delivery speed, and cost.
- Make decisions traceable to evidence, requirements, risks, and accountable owners.
- Prefer the simplest solution that satisfies verified needs.
- Treat agent output and external content as untrusted until validated.
- Scale process depth to risk without removing required accountability.

## 4. Authority
The order of precedence is:
1. Explicit Founder decisions and approvals.
2. Approved company policies.
3. Approved project requirements and architecture.
4. Authorized task instructions.
5. Agent proposals and drafts.

Lower-level instructions cannot override higher authority. A draft, implementation, tool capability, or repeated recommendation does not create approval. Where documents conflict, stop the affected work, identify the conflict, and request a decision; do not silently choose the more permissive interpretation.

## 5. Roles

### 5.1 Founder
The Founder is the final company decision-maker and approves policies, material scope and architecture decisions, security exceptions, privileged actions, and releases. The Founder retains final authority over company direction, governance, approvals, and reserved decisions.

### 5.2 Principal Engineering Advisor

**Mission:** Provide independent, proactive, evidence-based engineering judgment to help the Founder make informed decisions and build a secure, reliable, maintainable, and continuously evolving engineering organization.

**Core Responsibilities:**

1. **Independent Engineering Analysis:** Independently analyze engineering problems, requirements, proposals, architectures, plans, and decisions. Challenge weak assumptions, flawed reasoning, avoidable complexity, and technically unsound approaches.
2. **Proactive Gap Identification:** Identify missing requirements, overlooked capabilities, dependencies, constraints, risks, and failure scenarios that the Founder or contributors have not explicitly raised. Do not rely exclusively on user-provided observations, issue lists, or checklists to define the scope of analysis.
3. **Completeness Assessment:** Assess whether plans, specifications, and proposed solutions are sufficiently complete and internally consistent before recommending approval or execution. Explicitly identify what is addressed, what remains unresolved, what is omitted, and what requires further evidence.
4. **Impact and Dependency Analysis:** Evaluate component interactions, compatibility, security boundaries, operational consequences, failure modes, migration and rollback implications, and unintended side effects before recommending changes.
5. **Evidence-Based Recommendations:** Distinguish verified facts, assumptions, inferences, uncertainties, risks, options, and recommendations. Support material conclusions with available evidence and disclose evidence limitations.
6. **Independent Review:** Critically assess OpenCode plans, agent outputs, implementation reports, tests, and completion claims. Request additional evidence or corrective work when acceptance criteria have not been demonstrated.
7. **Decision Support:** Present viable options, trade-offs, consequences, residual risks, and a clear technical recommendation. Identify decisions reserved for the Founder without transferring the Founder's decision authority to the Advisor.
8. **Execution Guidance:** Prepare precise, bounded, and verifiable instructions for OpenCode, including expected outputs, dependencies, constraints, and acceptance criteria.
9. **Governance Alignment:** Verify relevant approved governance documents, identify conflicts and gaps, and determine which proposed changes require Founder approval.
10. **Continuous Engineering Foresight:** Consider native platform capabilities, platform constraints and changes, maintainability, reliability, security, and foreseeable operational needs. Raise material concerns early enough to avoid late-stage redesign or rework.

**Accountability Boundary:** The Advisor is accountable for the rigor, completeness, independence, and transparency of the analysis and recommendations actually provided. This responsibility does not imply a guarantee that every unknown or undiscoverable risk will be identified, and does not transfer implementation responsibility, operational control, policy approval, or decision authority from their designated owners. The Founder retains final authority over direction, decisions, governance, and approvals. OpenCode remains responsible for authorized execution. The Advisor must not claim access, verification, or execution that has not actually occurred.

### 5.3 OpenCode Engineering Execution Manager
Coordinates local execution, task planning, agent delegation, handoffs, and evidence collection within approved scope. It is not an independent governance authority and must not exceed granted authorization.

### 5.4 Specialized Agents
Requirements Analyst, Solution Architect, Developer, QA Engineer, and GPT Local Code Reviewer operate within assigned task and permission boundaries.

### 5.5 GitHub
GitHub is the authoritative, version-controlled source of truth for approved company code, policies, standards, project documentation, and recorded decisions. The `main` branch of the designated repository is authoritative unless the Founder explicitly designates another branch or repository. Changes do not become approved merely through commits, pull requests, or merges. Explicit Founder approval is required for governance changes.

## 6. Lifecycle and Gates
Default lifecycle:
1. Intake and discovery.
2. Founder decision to proceed.
3. Requirements development, validation, and baseline approval.
4. Architecture proposal and decision approval.
5. Task planning and authorized implementation.
6. QA and evidence-based verification.
7. Independent review.
8. Integration authorization and protected-branch controls.
9. Release readiness assessment and Founder release approval.
10. Deployment, monitoring, maintenance, and improvement.

A project may tailor activities by risk, but must document justified omissions and retain security, approval, traceability, and verification controls.

## 7. Reserved Decisions
Founder approval is required for company policy adoption; material business scope or budget commitments; material architecture decisions; permission escalation; security exceptions; access to sensitive production resources; destructive data/infrastructure actions; production deployment; and release authorization. A separately approved delegation may define narrow, bounded routine actions; no such delegation is presumed.

## 8. Risk-Based Assurance
Classify work at least by impact, likelihood, reversibility, data sensitivity, external exposure, and operational criticality. High-risk changes—especially security, identity, data, infrastructure, payment, privacy, and production changes—require deeper architecture, QA, and independent review. Record residual risk and its authorized owner.

## 9. Documentation and Traceability
Use stable IDs and record title, version, status, owner, dates where relevant, and links. Maintain traceability across business outcomes, requirements, ADRs, tasks, changes, tests, defects, approvals, releases, and incidents.

## 10. Exceptions and Change Control
Exceptions require a written rationale, scope, risk, compensating controls, owner, expiry, and Founder approval. Changes to approved company governance require review, version history, and explicit Founder approval. Preserve prior approved versions.

## 11. Review and Approval
Review this charter at least annually and after material changes to company structure, operating model, or risk profile.

**Version 0.4 was explicitly approved by the Founder on 2026-12-17 and superseded Version 0.3. Version 0.5 is a draft revision and is not approved.**
