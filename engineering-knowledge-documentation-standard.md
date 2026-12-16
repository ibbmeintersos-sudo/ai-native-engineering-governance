# Engineering Knowledge and Documentation Standard

| Field | Value |
|---|---|
| Document ID | KMS-STD-001 |
| Version | 0.1 |
| Status | Draft – Under Review and Approval |
| Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Purpose
Establish documentation practices that preserve organizational knowledge, decision history, and traceability across projects and over time.

## 2. Source of Truth
GitHub is the version-controlled source of truth for approved project code, documentation, and decisions. Chat discussions, agent outputs, local notes, and generated drafts are working materials unless explicitly adopted into the repository through the approved process.

## 3. Document Metadata
Formal documents should include:
- Document ID.
- Title.
- Version.
- Status.
- Owner.
- Creation or effective date where relevant.
- Classification.
- Related documents and references.

Use consistent statuses such as Draft, Under Review, Approved, Deprecated, and Superseded. Only authorized approval changes a document to Approved.

## 4. Document Lifecycle
1. Create a draft with an owner and purpose.
2. Review for accuracy, consistency, and completeness.
3. Resolve comments or record accepted issues.
4. Obtain required approval.
5. Publish the approved version to the designated repository.
6. Maintain change history and links.
7. Deprecate or supersede obsolete documents without losing historical traceability.

## 5. Documentation Types
Maintain documentation appropriate to project scale:
- Project brief and discovery records.
- Requirements and acceptance criteria.
- Architecture views and ADRs.
- API and data contracts.
- Development and operational instructions.
- Test plans and reports.
- Code review and release records.
- Incident reports and postmortems.
- Maintenance and technical debt records.

## 6. Repository Organization
A suggested baseline structure:

```text
repository/
  README.md
  docs/
    governance/
    project/
    requirements/
    architecture/
      adr/
    design/
    testing/
    security/
    operations/
    releases/
    decisions/
  src/
  tests/
```

Adapt the structure to the project without creating unnecessary folders. Keep company-level policies distinct from project-specific artifacts.

## 7. Naming and Versioning
Use stable IDs for controlled documents and ADRs. Use descriptive, consistent filenames. Version documents deliberately and record material changes. Do not overwrite approved history without preserving traceability.

## 8. Writing Quality
Documentation should be accurate, concise, actionable, and understandable by its intended audience. Define specialized terms. Prefer diagrams when they clarify structure or flow, and keep diagrams synchronized with the implementation.

## 9. Traceability
Link related requirements, ADRs, tasks, pull requests, tests, defects, releases, and incidents. References should be stable and useful for impact analysis.

## 10. Knowledge Capture
Capture important decisions and lessons when they occur, not only at project completion. Record rationale and rejected alternatives where they may prevent repeated analysis.

## 11. Access and Sensitive Information
Do not store secrets, credentials, private keys, or unnecessary personal data in documentation. Apply repository access controls and classification rules.

## 12. Review
Review documentation when related systems or policies change and periodically for accuracy. Assign an owner for critical operational documents.

## 13. Approval
**Status: Draft – Under Review and Approval.**
