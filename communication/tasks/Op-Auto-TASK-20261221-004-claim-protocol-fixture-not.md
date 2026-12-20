# Op-Auto-TASK-20261221-004 — Inert Claim Protocol Test Fixture

| Field | Value |
|---|---|
| Task ID | 20261221-004 |
| Type | Automatic-discovery test fixture only |
| Status | ready |
| Created | 2026-12-21 |
| Related test authorization | Op-Man-TASK-20261221-003-stage-b-claim-only |
| Target | Governance communication channel |
| Execution authority | None |

## Purpose

This is an inert test record used only to validate the AUTO-001 Stage B conditional claim protocol under the separately authorized manual test task.

## No-Execution Notice

This fixture has no business or engineering objective. It must never be dispatched, assigned, executed, or treated as authorization to perform work. Its `Op-Auto` filename prefix exists only to exercise the claim protocol.

## Claim Test

The only permitted state transition is the one-time protocol-test claim from `not` to `in-progress`, performed by OpenCode strictly under Op-Man-TASK-20261221-003 and its exact scope.

A successful claim may add only:
- Claimant.
- Claim timestamp.
- Unique claim/run identifier.
- Reference to the Stage B manual test task.

No other content or state changes are permitted.

## Prohibitions

- Do not dispatch or execute this fixture.
- Do not invoke agents or workers for its contents.
- Do not retry or reset its claim.
- Do not rename it back, delete it, or clean it up.
- Do not treat this fixture as authorization for Stage C or recurring automation.

This record exists solely as test data.