# Engineering Knowledge and Documentation Standard

| Field | Value |
|---|---|
| Document ID | KMS-STD-001 |
| Version | 0.2 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Preserve organizational knowledge, decision history, and traceability across projects and over time.

## 2. Source of Truth
GitHub is the version-controlled source of truth for approved code, policies, standards, project documentation, and recorded decisions. Chat, local notes, and agent output are working materials until reviewed and adopted through the authorized process. Draft status must remain visible.

## 3. Document Metadata
Controlled documents include ID, title, version, status, owner, classification, creation/effective date where relevant, approval authority/reference, and related documents. Use consistent statuses: Draft, Under Review, Approved, Deprecated, Superseded. Only the authorized approver may change status to Approved.

## 4. Lifecycle and Change Control
Create a draft; review accuracy, consistency, security, and completeness; resolve or record comments; obtain approval; publish the approved version; maintain history; and deprecate/supersede without erasing traceability. Material changes require a new version and approval appropriate to the document's authority.

## 5. Decision and Approval Records
Record material Founder decisions and approvals in a controlled decision log. Each record includes unique ID, date/time, decision-maker, context, exact decision, scope, conditions, expiry/review date if applicable, affected artifacts, and links to evidence. Link approvals to requirements, ADRs, exceptions, privileged actions, and releases. A chat statement is not an approval record unless explicitly captured and confirmed through the approved process.

## 6. Documentation Types
Maintain proportionate project briefs, requirements, ADRs, API/data contracts, development and operations instructions, test plans/reports, review records, release records, incident reports, postmortems, and technical-debt records.

## 7. Repository Organization
Keep company governance separate from project-specific artifacts. A suggested project structure is:

```text
repository/
  README.md
  docs/
    project/
    requirements/
    architecture/adr/
    design/
    testing/
    security/
    operations/
    releases/
    decisions/
  src/
  tests/
```

Adapt to project scale without unnecessary folders. Company-level governance remains in the designated governance repository.

## 8. Naming, Versioning, and History
Use stable IDs and descriptive filenames. Preserve approved history. Do not overwrite or force-rewrite approved records. Link superseding documents and identify the effective version. Record changes that affect obligations, interfaces, or decisions.

## 9. Traceability and Knowledge Capture
Link outcomes, requirements, ADRs, tasks, PRs, tests, defects, approvals, releases, and incidents. Capture rationale and rejected alternatives when useful to prevent repeated analysis. Keep diagrams and operational instructions synchronized with reality.

## 10. Security and Access
Do not store secrets, private keys, credentials, or unnecessary personal data in documentation. Apply repository access controls and classification. Review externally shared content for confidential information.

## 11. Review
Assign an owner and review critical documentation when its subject changes and periodically based on risk. **Status: Draft – Under Review and Approval.**
