---
id: TASK-20261221-008
type: task
status: not
created: 2026-12-21
from: ChatGPT
to: OpenCode
execution_mode: manual
---

# TASK-20261221-008 — Establish Governance Consistency Across All Execution Paths

## Founder-Approved Principle

The Founder has explicitly approved the following principle for formal governance incorporation:

"Approved governance requirements and effective permission boundaries apply consistently to every execution path, regardless of how execution is initiated or handed off. This includes direct Founder instructions, Automation-triggered execution, received tasks, agent handoffs, and other supported execution mechanisms. No execution path may bypass or weaken applicable governance controls merely because of its trigger, origin, or automation status."

## Explicit Founder Exception

An exception is permitted only when the Founder explicitly approves that specific exception. The exception record must identify, at minimum:

- The exact requirement or control being excepted.
- The specific action, task, resource, system, and environment in scope.
- The permitted actor and permission boundary.
- The reason and applicable conditions.
- The validity period or expiry/revocation condition.
- Required safeguards, evidence, and rollback or recovery conditions where applicable.

No standing, implied, blanket, or self-approved exception is permitted. An exception does not create permissions that the actor or system does not technically possess. It does not override applicable legal, contractual, security, or higher-authority constraints. Any exception involving permissions, security controls, or reserved Founder-only actions must follow the applicable approval and change-control requirements.

## Objective

Review the current authoritative governance documents and establish the approved principle above in the correct governance location, without creating conflicting or duplicate rules.

## Required Assessment

1. Verify the current `main` HEAD SHA before work and use that exact repository state as the baseline.
2. Inspect the current approved versions and statuses of relevant documents, including at least:
   - `DECISION-20261221-001` — OpenCode Automation Management Boundary.
   - `PERM-POL-001` — permission policy.
   - `WFH-PRO-001` — workflow process.
   - `AGENT-SPEC-001` — agent specification.
   - `AUTO-001` and its current status/version, if present.
   - The applicable governance change-control and decision-record requirements.
3. Identify the most appropriate authoritative document for the principle. Avoid duplicating the same rule across multiple documents unless the existing document structure requires cross-references.
4. Analyze conflicts, dependencies, and downstream effects. In particular, preserve the existing Founder control over Automation lifecycle management in `DECISION-20261221-001`. Do not interpret the general exception clause as silently transferring Automation-management authority to task-execution agents.
5. Define how an explicit Founder exception is recorded, bounded, validated, expired/revoked, and audited under existing governance.
6. Check whether the principle can be incorporated without amending other approved decisions or policies. If a conflict or required reserved approval is found, stop the affected change and explain it.

## Scope and Restrictions

- Governance-document review and the minimum necessary governance change only.
- Do not create, modify, enable, disable, or delete any OpenCode Automation.
- Do not change permissions, credentials, security settings, production systems, or runtime configuration.
- Do not modify `DECISION-20261221-001` or weaken its Founder-only Automation-management boundary as part of this task.
- Do not treat this task itself as permission to bypass existing approval requirements.
- Do not mark a governance document approved unless the repository's required Founder approval evidence is present.
- If the approved principle can be recorded through a new decision record, follow the repository's required format and approval process. Do not invent document IDs or approval evidence.

## Required Report

Publish an English-language report to `communication/reports/` that includes:

- Baseline `main` commit SHA.
- Documents inspected, including IDs, versions, statuses, and paths.
- The recommended authoritative location and rationale.
- Exact proposed wording and a precise change summary.
- Conflict/dependency analysis, especially against `DECISION-20261221-001`.
- Whether the required Founder approval is already sufficient under the repository's documented process, or what additional approval evidence is required.
- Files changed, if any, and verification evidence.
- Any unresolved issues and explicit stop conditions.

## Completion Criteria

The task is complete when the principle is incorporated in the correct governance location in accordance with the repository's change-control process, its status and approval evidence are accurate, relevant consistency checks are completed, and the report is published and verified.

If the existing approval is insufficient for a formal governance amendment, do not represent the change as approved or silently proceed. Publish the exact proposed wording and identify the precise approval still required.

After the report is successfully published and verified on GitHub, rename this task file from its current `-not.md` suffix to `-done.md` if completed, or to `-blocked.md` if blocked. Never mark it done before report verification.
