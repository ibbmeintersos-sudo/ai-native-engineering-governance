# DECISION-20261221-001 — OpenCode Automation Management Boundary

| Field | Value |
|---|---|
| Decision ID | DECISION-20261221-001 |
| Date | 2026-12-21 |
| Status | Approved by Founder |
| Decision Owner | Founder |
| Classification | Internal |
| Language | English |

## 1. Decision

OpenCode Automation is dedicated to task discovery, delivery, and execution handoff. Automation management remains under Founder control. No task-execution agent may create, modify, enable, disable, or delete automations.

## 2. Intent

This decision separates automation management from automated task delivery:

- The Founder retains control over the automation configuration and lifecycle.
- The task-discovery and delivery mechanism is limited to discovering eligible tasks and handing them off for processing.
- Task-execution agents must not administer automations.
- Discovering or handing off a task does not grant additional permissions or constitute approval for actions that require separate authorization.

## 3. Relationship to Existing Governance

This decision does not replace or amend ENG-CHARTER-001, WFH-PRO-001, AGENT-SPEC-001, or PERM-POL-001.

OpenCode remains responsible for applying its existing governance policies and actual permissions when processing a received task. This decision does not grant execution authority, waive required Founder approvals, or create a separate permission model.

Any required changes to existing governance documents must follow the repository's governance change-control process and receive explicit Founder approval.

## 4. Implementation Status

This is an approved architectural decision. Recording it does not implement technical isolation or change any OpenCode configuration or automation.

The technical design must determine and verify how automation-management operations are restricted to Founder control, including any applicable management interfaces or APIs, before automated task execution is enabled.

## 5. Approval

**Approved by the Founder on 2026-12-21.**

The approval applies to the decision stated in Section 1. This record documents the decision; it does not authorize implementation, configuration changes, or automation activation.
