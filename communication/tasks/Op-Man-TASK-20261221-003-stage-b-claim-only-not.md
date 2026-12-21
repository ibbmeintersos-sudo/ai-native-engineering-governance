# Op-Man-TASK-20261221-003 — Stage B Claim-Only Validation

| Field | Value |
|---|---|
| Task ID | 20261221-003 |
| Type | Manual, Founder-authorized test task |
| Status | ready |
| Created | 2026-12-21 |
| From | Founder, via ChatGPT |
| To | OpenCode |
| Related design | AUTO-001, Version 0.1 |
| Related decision | DECISION-20261221-001 |
| Related procedure | WFH-PRO-001, Version 0.3; PERM-POL-001, Version 0.2; AGENT-SPEC-001, Version 0.2 |
| Target repository | `ibbmeintersos-sudo/ai-native-engineering-governance` |
| Target branch | `main` |
| Environment | GitHub repository metadata and communication channel only |
| Permission ceiling | Task-scoped GitHub read/write for the exact paths and ref operation listed below; no local configuration or agent-permission changes |
| Validity | From publication until this Stage B test and its single report are complete, or until Founder revocation |

## 1. Objective

Validate AUTO-001 Stage B claim mechanics against the authoritative `main` branch without dispatching or executing the fixture task's objective.

The test must demonstrate:
1. A claim prepared against a stale `main` SHA is rejected after branch movement.
2. Two competing claim attempts prepared against the same current `main` SHA cannot both succeed; exactly one conditional ref update succeeds.
3. The winning claim is read back and verified.
4. The rejected attempt performs no task execution or further state change.

This is a one-time manual test. It does not convert the Stage A discovery Automation into a claim worker.

## 2. Explicit Founder Authorization

The Founder approved this exact Stage B claim-only test in the ChatGPT conversation on 2026-12-21.

Authorized actor: OpenCode, acting as the local execution manager under the Founder-approved task.

Authorized actions:
- Read the current `main` head and the governing channel/design documents.
- Create the single inert fixture identified in Section 3.
- Create candidate Git commits for the stale-SHA and competing-claim tests.
- Perform conditional updates of `refs/heads/main` using the expected prior SHA, only where each candidate commit is a direct child of that exact expected SHA.
- Rename the fixture from `-not.md` to `-in-progress.md` and add only the claim metadata defined in AUTO-001.
- Publish exactly one report at the path in Section 7 and read it back.

This authorization is limited to this repository, branch, test fixture, report, and test sequence. It does not authorize any other task claim or state transition.

## 3. Exact Permitted Artifacts

The only task/fixture paths permitted to be read or changed during the test are:

- This instruction: `communication/tasks/Op-Man-TASK-20261221-003-stage-b-claim-only-not.md` (read-only during execution).
- Fixture, initial path (already created as the immediately following setup commit): `communication/tasks/Op-Auto-TASK-20261221-004-claim-protocol-fixture-not.md`.
- Fixture, claimed path: `communication/tasks/Op-Auto-TASK-20261221-004-claim-protocol-fixture-in-progress.md`.
- Single report: `communication/reports/Op-Man-REPORT-20261221-003-stage-b-claim-only.md`.

The fixture already exists at publication time. OpenCode must verify its contents and blob SHA; it must not create a duplicate. The fixture is inert and clearly states that it is a protocol test record, not an instruction to perform any business or engineering objective. Its contents prohibit dispatch and execution.

No other repository path may be created, modified, renamed, or deleted. Do not overwrite an existing path. If any exact path already exists, stop and report the conflict.

## 4. Required Execution Sequence

### 4.1 Preflight

1. Verify repository identity and fetch the current `main` SHA.
2. Read `communication/README.md`, `communication/OPENCODE-CHANNEL.md`, AUTO-001 v0.1, its approval decision, and the current approved governance documents relevant to permissions, workflow, and agents.
3. Confirm this task and fixture/report paths are unique and do not already exist.
4. Record a concise impact assessment and execution plan before state-changing operations.
5. Confirm the Stage A Automation remains unchanged and discovery-only. Do not invoke, pause, resume, edit, or otherwise operate it.

### 4.2 Stale-SHA / Branch-Movement Test

1. Verify from Git history that the fixture-creation commit is `267f09e6bfd278bc6832439ed120c647118adfae` and its direct parent is `953dbbdbc940667a017f54fb8b3283df3bef8234`. Treat the parent as `S0` and the fixture-creation commit as `S1`; verify both values rather than relying only on this instruction.
2. Fetch the current `main` head as `H`. Verify that `H` descends from `S1`, and that the fixture still exists at its `-not.md` path with the expected content. Do not assume `main` still points to `S1`.
3. Prepare a candidate claim commit whose parent is exactly `S0`, adding the fixture in its claimed form with the required claim metadata. This candidate represents the attempted claim prepared before the fixture-creation commit moved `main` from `S0` to `S1`.
4. Attempt the conditional `main` ref update with `expected_sha = S0`.
5. The update must be rejected because the current `main` head is no longer `S0`. Verify that `main` remains at `H`, the fixture remains `-not.md`, and no claim metadata was applied.
6. Do not retry that stale candidate. Re-read the current branch and prepare the competing-claim test from the new verified head.

### 4.3 Competing-Claims Test

1. Fetch and record the exact current `main` SHA as `H`. If it changed since the stale-SHA test, document the change and reassess before proceeding.
2. Prepare two distinct candidate claim commits, both direct children of the same `H`, each attempting the same single transition of the exact fixture from `not` to `in-progress`. Each candidate must contain a distinct claim/run identifier and claimant metadata.
3. Submit the two conditional ref updates as competing requests, each with `expected_sha = H`. Use the GitHub compare-and-swap / force-with-lease semantics described by AUTO-001. Never rewrite history or discard commits.
4. Exactly one update must succeed. The other must be rejected because the expected branch head no longer matches.
5. Read `main` and the fixture back from GitHub. Verify that the branch points to the winning direct-child commit, the fixture exists only at the `-in-progress.md` path, and its content contains exactly the winning claim metadata.
6. Confirm the losing candidate did not change `main`, create a second state file, overwrite the winner, or dispatch/execute anything.

If the GitHub integration cannot provide a verifiable conditional ref update against an expected SHA, stop. Do not substitute an unconditional Contents API update, delete-plus-create, local-only lock, or other unapproved mechanism.

## 5. Strict Prohibitions

OpenCode must not:
- Dispatch the fixture or this task to any agent, session, worker, or executor.
- Execute the fixture's objective or any application/business task.
- Claim any task other than the exact fixture in Section 3.
- Change the Stage A Automation, its schedule, code, status, or configuration.
- Create or enable another Automation or recurring claim process.
- Perform Stage C or any task execution.
- Modify global OpenCode configuration, agent permissions, MCP configuration, local files outside this task's working notes, governance policies, approved standards, application repositories, or production resources.
- Create a temporary branch or change any ref other than `refs/heads/main`.
- Force-push, rewrite history, delete commits, or overwrite existing files.
- Retry failed, blocked, or uncertain claims automatically.
- Claim success without GitHub read-back evidence.

The fixture remaining in `in-progress` is intentional for this test. Do not reset, rename back, delete, or otherwise clean it up without a separate Founder instruction.

## 6. Impact Assessment, Risks, and Stop Conditions

Expected impact:
- One inert fixture file is created and then renamed/updated once through a successful conditional claim.
- The GitHub `main` history receives narrow, auditable test commits.
- No application code, runtime automation, permissions, or production environment is affected.

Risks and controls:
- Concurrent branch changes: stop, re-read `main`, and reassess; do not reuse stale candidates.
- Ambiguous ref-update outcome: read the branch head and fixture before any further action; never assume success or retry blindly.
- Competing claims both appear successful: stop immediately; do not dispatch anything; preserve evidence and report a blocking failure.
- Any unrelated file/path change required: stop and request Founder approval.
- Any conflict with current approved governance or inability to establish expected-SHA semantics: stop and report.

No rollback is authorized. Preserve the winning claim and all resulting Git history as test evidence.

## 7. Reporting

Publish exactly one report:

`communication/reports/Op-Man-REPORT-20261221-003-stage-b-claim-only.md`

The report must include:
- Task ID, source `main` SHA, resulting `main` SHA, and all relevant commit SHAs.
- Current governing document IDs, versions, approval statuses, and source SHAs.
- Impact assessment and actual execution plan.
- Fixture initial and final paths, blob SHAs, and read-back evidence.
- Stale-SHA test: `S0`, `S1`, attempted expected SHA, API outcome, and proof no claim occurred.
- Competing claims: common expected SHA, both candidate commit SHAs, both ref-update outcomes, and proof exactly one succeeded.
- Verification that the winning fixture metadata matches the successful claim only.
- Explicit confirmation that no task objective was dispatched or executed and that Stage A Automation was not modified or operated.
- Acceptance criteria met/not met, limitations, residual risks, and any required decision.
- Report commit SHA and successful read-back confirmation.

Do not overwrite an existing report. If publication or read-back fails, report failure and do not claim Stage B complete.

## 8. Acceptance Criteria

Stage B passes only if evidence demonstrates all of the following:
1. The stale-SHA claim attempt is rejected after the fixture-creation commit moves `main`.
2. The stale attempt leaves the fixture unchanged in `not` state.
3. Two competing claims use the same verified expected SHA and both candidate commits are direct children of it.
4. Exactly one conditional ref update succeeds.
5. The losing attempt does not change the branch or fixture.
6. The winning claim is verified by reading the current branch and fixture back from GitHub.
7. No task objective is dispatched or executed.
8. The Stage A Automation remains unchanged and discovery-only.
9. Exactly one report is published and read back successfully.

If any criterion is not met or cannot be verified, report Stage B as failed or blocked; do not infer a pass.

## 9. Stop and Escalation

Stop the affected action and notify the Founder if repository identity, current `main`, authorization, exact paths, expected-SHA behavior, or write outcomes are uncertain; if an unrelated change is needed; if both claims appear to succeed; or if any scope expansion is required.

Do not proceed to Stage C. Stage B completion does not authorize recurring claims, task dispatch, task execution, or any subsequent stage.
