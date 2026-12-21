# AI-Native Engineering Company — Governance Documentation

**Package status:** Founder-approved governance baseline  
**Governance package revision:** Version 0.6  
**Approved document versions:** Engineering Operating Charter Version 0.5; Workflow and Handoff Protocol Version 0.4; AI Agent Specifications Version 0.3; Permission Matrix and Security Policy Version 0.3; eight other governance documents Version 0.2  
**Latest governance approval:** WFH-PRO-001 Version 0.4, AGENT-SPEC-001 Version 0.3, and PERM-POL-001 Version 0.3, explicitly approved by the Founder on 2026-12-21  
**Authoritative source:** `main` branch  
**Owner:** Founder  
**Language:** English

## Provenance and Change Notice

Version 0.2 is a structured revision of the Version 0.1 working drafts in this repository. The initial package was reconstructed from project context and summaries, not recovered verbatim from the original twelve Writing Blocks.

The Founder approved all twelve governance documents at Version 0.2 on 2026-12-16. The approval evidence is available in Pull Request #1 and its associated commit history. Pull Request #1 was merged into `main` with merge commit `8f8f2e4ba42f74e89f0b0df4837609729f9d3e1f`.

The Version 0.3 package corrections were approved on 2026-12-17 and recorded through Pull Requests #2 and #3. Pull Request #2 was merged with commit `e630c425ef61c39d9847d81581567e4861391707`; Pull Request #3 was merged with commit `93e957bae2c5b4e90cb7b61a07487695dc3cc8c6`.

The Engineering Operating Charter was revised to Version 0.4 and explicitly approved by the Founder on 2026-12-17. It was integrated through Pull Request #12 (merge commit `d8b568d7e7966671b114612493a311524f3eebe2`), and its approved status was recorded on `main` in commit `7a0d872f1ead622d6b8e757b446fb9aec9773f80`.

The Version 0.4 package revision added a pre-execution impact assessment and execution-plan alignment gate to WFH-PRO-001 Version 0.3. The Founder explicitly approved WFH-PRO-001 Version 0.3 on 2026-12-17. It supersedes Version 0.2.

The Engineering Operating Charter was subsequently revised to Version 0.5 to establish operating-scale and proportional-governance guidance for both an individual Founder and larger engineering organizations. The Founder explicitly approved Version 0.5 on 2026-12-20. It was integrated through Pull Request #17 with merge commit `a91b247fccb6266ad3560f8e0c0ab26df3748938`. Version 0.5 supersedes Charter Version 0.4.

The Version 0.6 package revision records the Founder-approved updates to WFH-PRO-001, AGENT-SPEC-001, and PERM-POL-001. It aligns the package index, approved baseline, approval evidence, and branch description with those revisions.

## Document Index

| # | Document ID | Title | File |
|---:|---|---|---|
| 1 | ENG-CHARTER-001 | Engineering Operating Charter | `engineering-operating-charter.md` |
| 2 | AGENT-SPEC-001 | AI Agent Specifications | `ai-agent-specifications.md` |
| 3 | PERM-POL-001 | Permission Matrix and Security Policy | `permission-matrix-security-policy.md` |
| 4 | WFH-PRO-001 | Workflow and Handoff Protocol | `workflow-handoff-protocol.md` |
| 5 | INT-STD-001 | Project Intake and Discovery Standard | `project-intake-discovery-standard.md` |
| 6 | REQ-STD-001 | Requirements Engineering Standard | `requirements-engineering-standard.md` |
| 7 | ARC-STD-001 | Architecture and ADR Standard | `architecture-adr-standard.md` |
| 8 | DEV-STD-001 | Development and Code Quality Standard | `development-code-quality-standard.md` |
| 9 | TST-STD-001 | Quality Assurance and Testing Standard | `quality-assurance-testing-standard.md` |
| 10 | REV-REL-001 | Code Review, Integration, and Release Standard | `code-review-integration-release-standard.md` |
| 11 | KMS-STD-001 | Engineering Knowledge and Documentation Standard | `engineering-knowledge-documentation-standard.md` |
| 12 | OPS-STD-001 | Engineering Operations Standard | `engineering-operations-standard.md` |

## Current Approved Baseline

The current approved document versions are:

- ENG-CHARTER-001 — Version 0.5, Approved by Founder on 2026-12-20.
- WFH-PRO-001 — Version 0.4, Approved by Founder on 2026-12-21.
- AGENT-SPEC-001 and PERM-POL-001 — Version 0.3, Approved by Founder on 2026-12-21.
- INT-STD-001, REQ-STD-001, ARC-STD-001, DEV-STD-001, TST-STD-001, REV-REL-001, KMS-STD-001, and OPS-STD-001 — Version 0.2, Approved by Founder on 2026-12-16.

The approved baseline establishes:
- Explicit, task-scoped authorization and least-privilege controls.
- Separation of execution, QA, independent review, integration, and release approval.
- Defined workflow states and evidence-based gates.
- Traceable Founder decisions, exceptions, and approvals.
- Proportionate governance that supports individual engineering practice and organizational growth without weakening mandatory controls.
- Consistent document status and change-control rules.

## Version 0.6 Package Changes

- WFH-PRO-001 Version 0.4 clarifies that task records and handoffs describe requested work but do not grant, transfer, or expand authorization; OpenCode independently verifies effective authorization under PERM-POL-001.
- AGENT-SPEC-001 Version 0.3 aligns agent responsibilities, delegation, and handoffs with independently verified effective authorization.
- PERM-POL-001 Version 0.3 clarifies the authorization model and confirms that task content, assignments, and handoffs are not sources of authorization.
- All three revisions were explicitly approved by the Founder on 2026-12-21 and supersede their prior approved versions.

## Version 0.5 Package Changes

- ENG-CHARTER-001 Version 0.5 adds Section 2.1, **Operating Scale and Proportional Governance**, clarifying that governance roles represent responsibilities rather than necessarily separate employees or departments.
- The Charter requires governance depth to be proportionate to task complexity, impact, and risk, while retaining mandatory approval, permission, security, traceability, and verification controls.
- README.md is aligned with the approved Charter Version 0.5 baseline.
- No other governance document was changed or re-approved as part of this package revision.

**Charter Version 0.5 approval status:** Explicitly approved by the Founder on 2026-12-20.

**WFH-PRO-001 Version 0.4, AGENT-SPEC-001 Version 0.3, and PERM-POL-001 Version 0.3 approval status:** Explicitly approved by the Founder on 2026-12-21.

## Approval Evidence

- **Version 0.2 approval:** Founder approval on 2026-12-16 for all twelve governance documents; recorded in Pull Request #1 and its associated commit history.
- **Version 0.2 integration:** Pull Request #1 was merged into `main` with merge commit `8f8f2e4ba42f74e89f0b0df4837609729f9d3e1f`.
- **Version 0.3 documentation corrections:** Pull Request #2, merged with commit `e630c425ef61c39d9847d81581567e4861391707`; Founder approval and approval-metadata finalization recorded through Pull Request #3, merged with commit `93e957bae2c5b4e90cb7b61a07487695dc3cc8c6`.
- **ENG-CHARTER-001 Version 0.4 approval:** Explicit Founder approval on 2026-12-17; integrated through Pull Request #12 with merge commit `d8b568d7e7966671b114612493a311524f3eebe2`. Approved status recorded on `main` in commit `7a0d872f1ead622d6b8e757b446fb9aec9773f80`.
- **WFH-PRO-001 Version 0.3 approval:** Explicit Founder approval on 2026-12-17; integrated through Pull Request #13 with merge commit `d1287b0b099dc89254c60f08d9723d3609f8d22a`. Approved status recorded on `main` in commit `3ad9dc7c6c4f3bf294da0d3d64e1d40e7a96d8e2`.
- **ENG-CHARTER-001 Version 0.5 approval:** Explicit Founder approval on 2026-12-20; integrated through Pull Request #17 with merge commit `a91b247fccb6266ad3560f8e0c0ab26df3748938`.
- **WFH-PRO-001 Version 0.4, AGENT-SPEC-001 Version 0.3, and PERM-POL-001 Version 0.3 approval:** Explicit Founder approval on 2026-12-21; published through Pull Request #18.

A commit, pull request, review, or merge records repository activity; none independently substitutes for the explicit Founder approval required for governance changes.

## Governance Change-Control Path

1. Propose a scoped change and identify affected documents.
2. Review the change for accuracy, risk, dependencies, and cross-document consistency.
3. Resolve review findings and prepare the final proposed revision.
4. Obtain explicit Founder approval for the exact governance revision.
5. Publish the approved revision to the authoritative repository branch and preserve prior history.

A commit, pull request, review, or merge does not independently grant policy approval. Governance changes require explicit Founder approval.

## Repository Branches

- `main` is the authoritative branch containing the current approved governance baseline.
- Pull Requests #1–#17 remain available as historical records. Pull Request #18 contains the approved revisions to WFH-PRO-001, AGENT-SPEC-001, and PERM-POL-001.

The Founder may explicitly designate a different authoritative branch or repository. Until then, `main` remains authoritative.


## Approved Architecture Baselines and Decisions

- **AUTO-001 — OpenCode Automation Architecture and Operating Design, Version 0.1:** [Founder-approved design baseline](opencode-automation-architecture-and-operating-design.md). This is a separate architecture baseline and does not amend the twelve-document governance package.
- **DECISION-20261221-001 — OpenCode Automation Management Boundary:** [Approved decision record](communication/decisions/DECISION-20261221-001-opencode-automation-management-boundary.md).

- **DECISION-20261221-002 — Universal Governance Enforcement and Explicit Founder Exceptions:** [Approved decision record](communication/decisions/DECISION-20261221-002-universal-governance-enforcement-and-founder-exceptions.md).
