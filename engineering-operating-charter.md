# Engineering Operating Charter

| Field | Value |
|---|---|
| Document ID | ENG-CHARTER-001 |
| Version | 0.3 |
| Status | Under Review |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
This charter defines company-wide engineering governance, authority, operating roles, and lifecycle controls. It describes the enduring company operating system, not the workflow of one product or the capabilities of one tool.

## 2. Scope
Applies to company engineering activity: opportunity intake, discovery, requirements, architecture, implementation, verification, review, integration, release, operations, security, and knowledge management. Project-specific requirements and architecture may add constraints but cannot override approved company policies.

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
**Founder:** Final company decision-maker; approves policies, material scope and architecture decisions, security exceptions, privileged actions, and releases.

**Principal Engineering Advisor:** Provides independent analysis, research, challenge, and review of evidence actually shared or accessible. Does not claim local access or perform Founder approvals.

**OpenCode Engineering Execution Manager:** Coordinates local execution, task planning, agent delegation, handoffs, and evidence collection within approved scope. It is not an independent governance authority.

**Specialized agents:** Requirements Analyst, Solution Architect, Developer, QA Engineer, and GPT Local Code Reviewer operate within assigned task and permission boundaries.

**GitHub:** The authoritative, version-controlled source of truth for approved company code, policies, standards, project documentation, and recorded decisions. The `main` branch of the designated repository is authoritative unless the Founder explicitly designates another branch or repository. Changes do not become approved merely through commits, pull requests, or merges. Explicit Founder approval is required for governance changes.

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

**Status: Under Review.**

The Version 0.2 baseline of this charter was approved by the Founder on 2026-12-16. This proposed Version 0.3 revision remains non-binding unless and until the Founder explicitly approves this exact revision through the authorized governance change-control process. The prior approved Version 0.2 remains the governing baseline until superseded or explicitly revoked.
