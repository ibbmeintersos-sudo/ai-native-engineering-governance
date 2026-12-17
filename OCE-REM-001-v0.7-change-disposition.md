# OCE-REM-001 v0.7 — Change Disposition Report

```
Document ID: OCE-REM-001-DISP-007
Companion to: OCE-REM-001 v0.7 Independent Review Package
Version: 0.7
Status: Draft — Pending Independent Review
Execution Authorization: NOT GRANTED
Owner: Founder
Independent Reviewer: Principal Engineering Advisor
Prepared: 2026-12-17
Supersedes: Change disposition section of OCE-REM-001 v0.5 (carried context only)
Task Type: Documentation Revision Only
Publication: branch oce-rem-001-v0.6-review; Draft PR #6; created by the Advisor at Founder direction after preparation
```

This report is a separate deliverable from `OCE-REM-001-v0.6-independent-review.md`. It maps every v0.5 review finding and every requested additional improvement to its treatment in v0.6, with a disposition of **Corrected**, **Partially Corrected**, **Not Corrected**, or **Not Applicable** and the rationale. It is a documentation disposition only. It does not certify that any proposed script, test, configuration, ACL, backup, drill, restore, plugin, or agent has been executed, validated at runtime, or approved.

---

## 1. Scope and Method

- **Inputs being dispositioned:** the v0.5 review findings B-08, B-09, B-10, B-11 (blocking); M-01, M-02, M-03, M-04, M-05 (major); and ten additional improvements requested for the v0.6 revision.
- **Deliverable under disposition:** `OCE-REM-001-v0.6-independent-review.md` (the "v0.6 document"; section numbers below refer to it).
- **Revising input:** `OCE-REM-001-v0.5-independent-review.md` (unmodified by this revision).
- **Disposition meaning:**
  - **Corrected** — the defect or requested improvement is addressed by concrete text, rules, designs, or proposed scripts in v0.6, and traceable evidence of the change exists in the section cited. For scripts and tests this means *specified*, not executed.
  - **Partially Corrected** — addressed in part, with a named gap or residual limitation recorded.
  - **Not Corrected** — not addressed.
  - **Not Applicable** — the item is a constraint on repository or environment state that the documentation revision cannot change; the constraint was honored and recorded.
- **Governance baseline `[ADVISOR-VERIFIED]`:** repository `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance`, branch `main`, commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`. Local repository access was unavailable during preparation (`gh` absent, workspace not a Git repository, GitHub MCP server disabled in config) `[VERIFIED-LOCAL]`, so the baseline change check was `[BLOCKED-LOCAL]` then. During publication the session's GitHub integration observed `main` at this same commit, unchanged, and PR #5 open Draft `[VERIFIED-LOCAL]`; branch `oce-rem-001-v0.6-review` was created from that commit and Draft PR #6 opened. No governance file content was read or modified.
- **Method:** read-only inspection of the v0.5 and v0.6 documents and a static cross-reference audit of identifiers, section references, and required sections. No script, test, configuration, or runtime command from either document was executed.

---

## 2. Evidence Labels Used in This Report

Same definitions as v0.6 §4.1.

| Label | Meaning |
|---|---|
| `[ADVISOR-VERIFIED]` | Supplied by the advisor; not independently readable in this environment. |
| `[VERIFIED-LOCAL]` | Observed directly in this session, including command output and live GitHub integration output. |
| `[VERIFIED-LOCAL — STATIC]` | Derived from static inspection of local files or documents only; never runtime evidence. |
| `[VERIFIED-DOCS]` | Matches retrieved official documentation; version parity with 2.5.1 is `[ASSUMED]`. |
| `[RELAYED]` | Reported by another party or prior session; not re-verified here. |
| `[ASSUMED]` | Working assumption that needs later verification. |
| `[RECOMMENDED] — NOT EXECUTED` | Proposed test or check; not run. |
| `[BLOCKED-LOCAL]` | Cannot be done from this environment. |
| `[BLOCKED]` | Not yet performed or not yet verifiable; requires an authorized phase. |

Every script in v0.6 is labeled **PROPOSED — NOT EXECUTED**. Every test is labeled **`[RECOMMENDED] — NOT EXECUTED`**. No label in this report claims runtime verification.

---

## 3. Disposition Summary

| Group | Count | Corrected | Partially Corrected | Not Corrected | Not Applicable |
|---|---:|---:|---:|---:|---:|
| Blocking findings (B-08 to B-11) | 4 | 4 | 0 | 0 | 0 |
| Major findings (M-01 to M-05) | 5 | 5 | 0 | 0 | 0 |
| Additional improvements | 10 | 9 | 0 | 0 | 1 |
| **Total** | **19** | **18** | **0** | **0** | **1** |

All "Corrected" dispositions are **documentation dispositions**. They mean the v0.6 text, rules, fixtures, or proposed scripts address the finding; they do not mean any behavior has been proven. The one "Not Applicable" item is the state of PR #5 and the repository: the documentation revision did not alter PR #5, and during publication PR #5 was observed open Draft and unchanged; the only GitHub changes were the Founder-directed publication branch and Draft PR #6.

The only defect category that remains partially open at the level of proof is the one inherent to a documentation-only revision: no proposed script, test, or runtime claim has been executed (v0.6 §20.1, §20.9; U-24; VM-28, VM-33). That is not an unaddressed finding; it is the required evidence posture of the revision.

---

## 4. Blocking Findings (B-08 to B-11)

| ID | v0.5 finding (summary) | v0.6 treatment (summary) | v0.6 sections | Disposition |
|---|---|---|---|---|
| B-08 | Phase labels, prerequisites, and cross-references were inconsistent; phases did not carry a traceable matrix or reproducible consistency check. | Canonical phase set fixed (PH-00 to PH-15 plus PH-06A); authoritative table; phase-to-section/script/check/evidence matrix; corrected-reference register CR-01 to CR-18; reproducible checker script; manual checklist. | §15.1–§15.7; §14.4; §18 VM-33; §16 RK-28 | **Corrected** |
| B-09 | ACL validator required OI/CI on file ACEs, treating files like containers and validating too coarsely. | Separate validation profiles for directory, file, owner, group, DACL protection, explicit ACEs, inherited ACEs; file profile does not require OI/CI on file ACEs; Windows fixture design FT-01 to FT-12 with expected results; negative fixture tests. | §12.1, §12.2, §12.3, §12.4, §12.6, §12.7 AC-01/AC-02; §10.2 V-11; VM-30, VM-39 | **Corrected** |
| B-10 | Reviewer rule `read .review-inbox/*` exposed every packet and was not tied to the assigned packet; packet construction, collisions, overwrite, credential-deny consistency, link/traversal handling, and boundary claims were missing or unsafe. | Per-packet generated agent scoped to the literal assigned packet; relative structure preserved; duplicate and basename-collision rejection; no-overwrite writes; single canonical credential-rule source across config, agent, packet builder, and backup; `id_rsa`/`id_ed25519` added; reparse/symlink/traversal rejection; hard-link residual stated; five boundary types distinguished; no L0 or secure-read-only claim. | §8.1–§8.10; §6.2; §5.4; §14.2–§14.3; VM-22 to VM-27, VM-30 | **Corrected** |
| B-11 | Drill was not self-contained: verification was not invoked directly and failure handling, overlap checks (including `$ExpectedSource`), unique staging, existing-staging rejection, live-write prohibition, failed-staging cleanup, and evidence recording were incomplete or pseudocode. | EV-01 to EV-10 drill steps; direct in-process call to `Test-OCEBackupIntegrity`; stop on any failure; overlap check includes source, backup, live config, staging root; unique timestamped plus random-suffix staging; existing staging rejected; live config never written; failed staging retained with `FAILED.txt`; evidence JSON under a separate evidence root; complete PowerShell script. | §11.1–§11.4; §10.5; VM-37 | **Corrected** |

### 4.1 B-08 — Phase reference consistency

- **v0.5 defect.** Phase references conflicted across sections (integrity verification called PH-05 in one place and PH-04 in another; actual restore labeled PH-07 or PH-06; ACL capture and plugin work attributed to the wrong phases). The phase table lacked a per-phase cross-reference and acceptance mapping, and there was no repeatable check.
- **v0.6 treatment.**
  - Canonical phase set and authorization rules: §15.1.
  - Authoritative definitions and gates for PH-00 to PH-15 plus **PH-06A**: §15.2. Every authorization cell is **NOT GRANTED**.
  - Phase cross-reference matrix (phase to primary sections, proposed scripts/modules, checks/tests/fixtures, evidence output): §15.3.1.
  - Corrected-reference register quoting each v0.5 wrong label and its corrected v0.6 reference: §15.3.2 (CR-01 to CR-18), clearly marked historical.
  - Governance traceability with alignment-not-compliance limits: §15.4.
  - Consistency-check procedure: §15.5.
  - Proposed read-only checker `Test-OCEPhaseReferences.ps1` with checks C-01 to C-08: §15.6, labeled `PROPOSED — NOT EXECUTED`. It validates canonical phase tokens, authoritative table completeness, required artifact tokens, section-reference resolution, absence of the historical wrong labels outside the register, code-fence balance, required evidence labels, and authoritative-table uniqueness plus matrix coverage.
  - Manual review checklist that the script cannot replace: §15.7.
  - Runtime-verification procedure now cites the `VM-` IDs of §18: §14.4.
- **Disposition:** **Corrected** (documentation). Rationale: every mislabeled reference identified in v0.5 has a register row, the canonical model is stated once and referenced everywhere, and a reproducible check plus manual checklist exist.
- **Residual / honest limits.** The checker has not been executed through an authorized phase; it is a text check and cannot judge whether prose describes a phase correctly (RK-28; §15.6 "What it does not check"; U-24). The static audit performed for this revision checked heading alignment, tokens, references, fences, and label presence by read-only text inspection, not by running the proposed script against OpenCode.

### 4.2 B-09 — ACL validation profiles and fixtures

- **v0.5 defect.** The ACL validator required `ContainerInherit` and `ObjectInherit` (OI/CI) on every ACE, including file ACEs, so a correctly protected file without OI/CI failed and file validation was not distinct from directory validation.
- **v0.6 treatment.**
  - Separate state model and validation profiles: §12.2 (directory profile requires OI/CI; file profile does not; owner, group, DACL protection, explicit ACEs, and inherited ACEs validated separately).
  - `OCE.Acl.ps1` module with per-object validation and tree-wide helpers: §12.3, including `Test-OCEObjectAcl`, `Test-OCEBackupTreeAcl`, `Set-OCEExplicitAcl`, `Set-OCEBackupTreeAcl`.
  - Windows fixture design FT-01 to FT-12 with expected results, including a protected file without OI/CI, wrong-protocol negatives, deny ACE, missing principal, and junction cases: §12.4.
  - Round-trip script exercises the fixture matrix and records `ProfileCases` with `AsExpected`: §12.6; acceptance criteria AC-01 and AC-02: §12.7.
  - Backup verification check V-11 requires every directory to pass the directory profile and every file to pass the file profile: §10.2; tamper fixture VT-08: §10.8.
- **Disposition:** **Corrected** (design and proposed validator). Rationale: the invalid OI/CI requirement on files is removed and replaced by explicit per-object profiles with fixtures that assert the file case passes and wrong-profile calls fail.
- **Residual.** All PowerShell is `PROPOSED — NOT EXECUTED`; confirmation requires PH-06A (VM-39) and PH-07 (VM-40).

### 4.3 B-10 — Packet-scoped reviewer, builder, and boundaries

- **v0.5 defect.** The reviewer agent received `read .review-inbox/* allow`, which permits reading every packet, not only the assigned packet. Packet construction lacked rules for relative structure, duplicate destinations, basename collisions, overwrites, and consistency between reviewer credential denies and packet contents. Symlink/reparse and traversal handling were not enforced. The text blurred tool-permission, workspace, Windows identity, instruction-source, and plugin/MCP boundaries, and could be read as claiming L0 or a secure read-only reviewer.
- **v0.6 treatment.**
  - Explicit defect statement: §8.1.
  - Shared helpers `OCE.Common.ps1`: §8.2, including `Test-OCECredentialBasename`, `Get-OCECredentialReadRules`, `Resolve-OCESafePath`, `Test-OCEPathWithin`, `Test-OCEPathOverlap`, `Assert-OCENoReparseInPath`, `Copy-OCEFileCreateNew`, `Write-OCEJson`.
  - Per-packet generated reviewer agent: §8.3. Rules: `* deny`; literal `read .review-inbox/<ReviewId>/* allow` with ReviewId constrained by `^REV-[0-9]{8}-[0-9]{2}$`; post-allow canonical credential-class denies; packet-scoped `.env.example` allow; `external_directory deny`. The agent is generated from the same `Get-OCECredentialReadRules` list used by the packet builder, so reviewer denies and packet exclusions cannot drift (§8.6).
  - Credential classes CR-01 to CR-08 as a single source of truth, with `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa` added and unrooted class denies closing the nested-Location relative-path gap: §6.2, §8.3, §8.6.
  - Packet structure and rules: §8.4 — only assigned files are copied with relative structure preserved; duplicate destinations and basename collisions are rejected; existing destinations are rejected; files are created with create-new semantics; credential-class basenames are excluded and re-checked against the reviewer deny list.
  - Packet builder and agent generator `New-ReviewPacket.ps1`: §8.5 — `PROPOSED — NOT EXECUTED`; no overwrite; path containment; reparse rejection; agent emitted only under the agents directory; handoff metadata.
  - Consistency table across packet, reviewer agent, and backup: §8.6.
  - Reparse points, symbolic links, junctions, and hard links: §8.7 — creators and walkers reject reparse points; hard links are an explicitly stated residual (not detected).
  - Distinguished boundaries: §8.8 — tool-permission confinement, workspace/Location boundary, Windows identity boundary, instruction-source boundary (global instructions, skills), and plugin/MCP trust boundary are described separately; no L0 or "secure read-only" claim is made; the reviewer is named a **tool-permission-confined reviewer**.
  - Enforcement and bypass table: §8.9.
  - Operator procedures: §14.2 (PH-09, AG-01 to AG-09) and §14.3 (reviewer session).
  - Verification rows: VM-22 to VM-27, VM-30; risk RK-15, RK-29, RK-30; decisions D-04, D-13, D-17, D-18.
- **Disposition:** **Corrected**. Rationale: every sub-point of B-10 has a corresponding rule, script section, or explicit boundary statement, and the `.review-inbox/*` rule is removed in favor of a per-packet literal rule.
- **Residual.** The confinement is still enforced only at the OpenCode tool-permission layer; host-loaded instructions, skills, plugins, MCP servers, and same-user processes remain outside it (v0.6 §8.8, §20.3–§20.4; D-13). Hard links under benign names are not detected (RK-29). Runtime matcher behavior, including `..` canonicalization and junction following, is `[ASSUMED]` and left to PH-11 probes (VM-27, VM-30).

### 4.4 B-11 — Restore drill enforcement

- **v0.5 defect.** The drill did not reliably verify integrity by invoking the verification logic directly, could continue after partial failures, did not include `$ExpectedSource` in the overlap check, used a non-unique or loosely defined staging path, did not clearly reject an existing staging directory, did not define cleanup for failed staging, and left evidence or live-write guarantees unclear. The script was partly pseudocode.
- **v0.6 treatment.**
  - Defect statement: §11.1.
  - Drill steps EV-01 to EV-10: §11.2 — resolve paths; reject existing staging; unique staging name `drill-<UTC stamp>-<8hex>` under `%LOCALAPPDATA%\opencode-restore-drills`; overlap check against `$ExpectedSource`, backup directory, live config, and staging root; direct in-process invocation of `Test-OCEBackupIntegrity` against the backup with an explicit expected source; stop on any verification failure; materialize only into staging; re-verify staged objects and hashes; write evidence JSON under `%LOCALAPPDATA%\opencode-evidence\restore-drills`; never write the live configuration; on failure write `FAILED.txt` in staging, keep staging for inspection, emit failure evidence.
  - Complete PowerShell drill script `Invoke-OCERestoreDrill.ps1`: §11.3 — `PROPOSED — NOT EXECUTED`.
  - Direct verification invocation contract used by both drill and restore: §10.5.
  - What the drill proves and does not prove: §11.4.
  - Actual restore procedure is separate (PH-06): §11.5.
  - Verification row VM-37: §18.
- **Disposition:** **Corrected**. Rationale: the integrity check is invoked directly through the contract, failure stops the drill, overlap includes `$ExpectedSource`, staging is unique and non-existing, live config is never written, failed staging is retained and marked, and evidence is recorded outside the backup.
- **Residual.** Script not executed; failure-path behavior (for example disk full mid-staging) is reasoned, not observed. Staging cleanup and retention remain under PH-13.

---

## 5. Major Findings (M-01 to M-05)

| ID | v0.5 finding (summary) | v0.6 treatment (summary) | v0.6 sections | Disposition |
|---|---|---|---|---|
| M-01 | ACL rollback did not define complete capture and independent restore verification; exact-rollback limits were not stated. | Snapshot captures owner, group, SDDL, DACL protection, explicit and inherited ACEs, `icacls /save` output, and SACL capture status; restore reapplies explicit state and protection; independent post-restore comparison; inherited ACE and SACL limits stated; no exact-rollback guarantee. | §12.3, §12.5, §12.8, §12.9, §12.10; VM-40; RK-20, RK-23, RK-24, RK-27; D-06, D-20 | **Corrected** |
| M-02 | Proposed plugin factory referenced undefined `log()` and `getBootstrap()`, left the event contract implicit, and the tests did not align with a complete implementation. | Complete factory source with constants and both helpers defined; event contract table (trigger, name, payload, count, failure behavior); 18 aligned tests (T-01 to T-18); inventory mapping each test to a contract clause; environment and isolation notes. | §13.1–§13.7; VM-28, VM-31, VM-32; D-11 | **Corrected** |
| M-03 | Force-push protection claims were broader than the literal configured patterns could support. | Claims limited to the exact literal patterns; per-pattern table of intended match and uncovered forms (`--force` variants, `--force-with-lease`, option ordering, aliases, variables, wrappers, `git.exe`, `+refspec`, `eval`, `git -c`); probe rows added; risk and decision recorded. | §7.7; §5.2; §7.6; VM-09, VM-10, VM-29, VM-36; RK-16, RK-25; D-21 | **Corrected** |
| M-04 | The disposable-tree ACL round-trip test was not a measurable prerequisite and was associated with PH-08 (plugin changes) instead of an ACL gate. | Dedicated **PH-06A** gate; hard prerequisite before PH-07 only; not tied to PH-08; ACL-RT-1 acceptance criteria AC-01 to AC-10 with measurable evidence fields; required evidence list before PH-07 authorization; re-run rule on script changes. | §12.6, §12.7, §12.8, §12.9, §12.10; §14.2; §15.2–§15.3; §18 VM-39; §21 U-08; D-15 | **Corrected** |
| M-05 | Verification reports could be written inside the backup, and the effect of metadata mutation on integrity and manifests was not defined. | Reports moved to `%LOCALAPPDATA%\opencode-evidence\backup-verification\<BackupId>\verify-<UTC>.json`; backup `_meta` fixed to exactly five files; integrity check rejects extra or changed objects; drill and ACL-RT-1 evidence outside their protected roots; mutation effects defined. | §9.2, §9.4, §10.2, §10.7, §10.10, §11.2, §12.6; §18 VM-34, VM-35; RK-26; D-16 | **Corrected** |

### 5.1 M-01 — ACL capture, restore, verification, and limits

- **v0.5 defect.** Rollback design named snapshot fields but did not provide a complete restore-and-verify contract, did not make the post-restore check independent of the restore code path, and did not state plainly that exact rollback is not guaranteed.
- **v0.6 treatment.**
  - `OCE.Acl.ps1`: §12.3 — explicit state model, validation, application, and tree helpers.
  - `OCE.AclSnapshot.ps1`: §12.5 — snapshot records owner, group, SDDL, DACL protection, explicit ACEs, inherited ACEs, `icacls /save` output, SACL capture status/notes, environment, and manifest hashes. Restore verifies the snapshot manifest before writing, reapplies captured state per object, restores owner and group (with privilege errors surfaced, not hidden), and returns structured results including `EvidencePath`.
  - Round-trip gate script `Test-OCEAclRoundTrip.ps1`: §12.6 — performs capture, mutation, detection, restore, independent post-restore check, idempotent second restore, tampered-snapshot rejection, and evidence recording on a disposable tree.
  - Acceptance criteria AC-01 to AC-10: §12.7 — include AC-06 (mutations detected before restore), AC-07 (independent post-restore verifier reports zero differences on owner, group, DACL protection, explicit ACEs, and inherited ACEs), AC-08 (idempotent second restore), AC-09 (tampered snapshot rejected before write), AC-10 (evidence retained; SACL status recorded and SACL restoration `false`).
  - Wrapper scripts for PH-07: §12.10 — `Get-OCEAclSnapshot.ps1`, `Test-OCEAcl.ps1`, `Restore-OCEAclSnapshot.ps1`.
  - Failure handling: §12.8. Limits: §12.9 — owner restoration may require `SeRestorePrivilege` (gate fails if fixture unavailable); inherited ACEs depend on the parent outside the snapshot root; SACL capture may be incomplete without `SeSecurityPrivilege` and SACL is not restored; snapshot/evidence share the user's identity. No guaranteed exact rollback claim is made.
  - Risks RK-20, RK-23, RK-24, RK-27; decisions D-06, D-15, D-20.
- **Disposition:** **Corrected**. Rationale: capture, restore, independent verification, failure behavior, and limitations are specified, with measurable criteria and a gate that blocks PH-07 on failure.
- **Residual.** Not executed; inherited-ACE dependency and SACL non-restoration are accepted-risk items reserved for the Founder (D-06, D-20). Owner fixture may be `BLOCKED-PRIVILEGE` and would fail the gate (RK-23).

### 5.2 M-02 — Complete plugin factory, event contract, and tests

- **v0.5 defect.** The proposed factory contained placeholder comments where `log()` and `getBootstrap()` should be, so the proposal could not run as written; hook names, payloads, log format, and failure behavior were not captured as a contract; tests were not fully aligned with the proposal.
- **v0.6 treatment.**
  - Gap statement: §13.1.
  - Complete factory source in §13.2: constants `HOOK_NAMES`, `MARKER`, `LOG_LIMIT_BYTES`; `createBootstrapPlugin({ logPath, skillPath, now, logLimitBytes })`; closure-scoped `cachedBootstrap`; fully defined `log()` (append, truncate at the limit, swallow errors) and `getBootstrap()` (sync read, cache including empty on failure); hook handlers for `context`, `compaction`, and `generate` with idempotent marker insertion and child-session skip; default export preserves current production behavior.
  - Event contract: §13.3 — trigger, event/hook name, payload shape, expected count, and failure behavior for each hook and for setup/load; log event names `loaded`, `injected`, `already-present`, `skip-child`, and error handling.
  - Complete proposed test file in §13.4: 18 tests T-01 to T-18 using only built-in `node:test`/`node:assert/strict`, fresh factory instance per test, temp log and fixture skill paths, production-log fingerprint guard.
  - Test inventory and assertion alignment: §13.5. Environment requirements and isolation limits: §13.6. Residual plugin observations: §13.7.
  - Verification rows VM-28, VM-31, VM-32; decision D-11; risk RK-04, RK-09; unresolved U-11, U-12, U-25.
- **Disposition:** **Corrected**. Rationale: the factory is complete as written, the contract is explicit, and the 18 tests map to it. The v0.5 reference to "16 tests" was corrected to 18 in the corrected-reference register (CR-18).
- **Residual.** The factory and all 18 tests are `[RECOMMENDED] — NOT EXECUTED`; the live plugin remains the current 168-line file; import/export shape parity with the documented `Plugin.define` form remains `[ASSUMED]` until PH-08 (VM-28). Prior live-log evidence (VM-31, VM-32) applies only to the current plugin.

### 5.3 M-03 — Force-push claim scope

- **v0.5 defect.** Statements about policies stopping force-push could be read as covering more forms than the literal configured patterns can match.
- **v0.6 treatment.**
  - §7.7 "Hard-deny policy scope and force-push claims (M-03)": the claim is limited to the seven literal command-text patterns in §5.2; a table maps each literal pattern to the exact form it is intended to match and lists forms it does not cover. Uncovered forms include `--force` without a trailing argument, leading whitespace, options after the remote, `--force-with-lease`, `-f` variants not matching a literal pattern, option reordering, `git.exe`, quoted forms, aliases, variables, wrappers, `+refspec`, `eval`, and `git -c`.
  - §5.2 policy comments and §7.6 uncertainties align with that limitation; no universal prevention claim is made.
  - Probe rows: VM-09 (literal), VM-10 (variants and equivalents recorded, expected uncovered), VM-29 (shell obfuscation), VM-36 (literal after saved approval; variants repeated).
  - Risk RK-16 and RK-25; decision D-21 (Founder acceptance of residual); U-15, U-22.
- **Disposition:** **Corrected**. Rationale: the claim now stops at the exact literal forms, and every known bypass class is named as uncovered.
- **Residual.** Policy patterns remain best-effort text matching; defensive value depends on shell staying at `ask`/`deny`.

### 5.4 M-04 — PH-06A ACL round-trip gate

- **v0.5 defect.** The ACL round-trip test on a disposable tree was attached to PH-07/PH-08, had no acceptance criteria, and was not a hard prerequisite for live ACL changes.
- **v0.6 treatment.**
  - `Test-OCEAclRoundTrip.ps1` (ACL-RT-1): §12.6 — uses only a disposable directory under `%LOCALAPPDATA%\opencode-evidence\acl-roundtrip\`; never touches the live configuration root; creates the FT-01 to FT-12 fixture tree; captures, mutates, detects, restores, independently verifies, repeats restore, rejects a tampered snapshot, and writes `result.json` plus evidence.
  - Acceptance criteria AC-01 to AC-10: §12.7 — each has an explicit measurable evidence field in `result.json`. Evidence list required before the Founder may consider authorizing PH-07: authorization record, complete ACL-RT-1 run directory with `Passed = true`, script hashes and confirmation the live config was untouched, advisor review note, and a separate Founder phase authorization for PH-07.
  - Gate: **PH-06A** is a hard prerequisite for **PH-07 only** and is not associated with **PH-08** (v0.6 §12.7, §15.2, §15.3, CR-07, CR-08, CR-14, CR-15, CR-16). Any change to the relevant scripts invalidates prior ACL-RT-1 evidence.
  - Failure of AC-03 (owner fixture unavailable) fails the gate and blocks PH-07 (RK-23).
  - Risk RK-20; decision D-15; unresolved U-08; verification row VM-39.
- **Disposition:** **Corrected**. Rationale: the test is executable in design, measurable, separated from plugin work, and made a hard prerequisite with a defined evidence set.
- **Residual.** Not executed; it becomes evidence only under an authorized PH-06A run. A run cannot fix a `BLOCKED-PRIVILEGE` owner fixture; the gate then stays closed.

### 5.5 M-05 — Verification report placement and immutability

- **v0.5 defect.** The verification report was written to `_meta\verify-<timestamp>.json` inside the backup, so verification mutated the artifact it was verifying; the effect of metadata mutation on integrity checks and manifests was undefined.
- **v0.6 treatment.**
  - Backup layout and immutability: §9.2 — payload `data\`; `_meta` is fixed to exactly five files (`backup-info.json`, `manifest-source.csv`, `manifest-backup.csv`, `directories.txt`, `exclusions.json`); `SUCCESS.txt` is written last at the backup root. No verification report is written inside the backup.
  - Report placement: §10.7 — reports go to `%LOCALAPPDATA%\opencode-evidence\backup-verification\<BackupId>\verify-<UTC>.json`, outside the backup and outside the live config.
  - Integrity checks: §10.2 — V-01 to V-12 plus fail-closed I-01; unexpected objects under `_meta`, missing required metadata, any metadata hash mismatch, or extra files fail verification. The `backup-info.json` embedded hashes and the `SUCCESS.txt` marker hash bind the metadata; mutation is detected unless an actor rewrites the whole set consistently (tamper limit §10.10).
  - `Test-OCEBackupIntegrity` accepts `-ReportPath` and writes only there (§10.3); the wrapper §10.4 and direct invocation contract §10.5 keep reports external; the function returns a result object and never repairs, deletes, or rewrites a backup.
  - Drill evidence goes to `%LOCALAPPDATA%\opencode-evidence\restore-drills\` (§11.2); ACL-RT-1 evidence stays outside its fixture and snapshots (§12.6, AC-10).
  - Risks RK-19, RK-26; decisions D-10, D-16, D-23; tamper limits §10.10; static test VT rows §10.8; VM-34, VM-35.
- **Disposition:** **Corrected**. Rationale: verification is read-only with respect to the backup, reports live outside it, and any mutation inside the backup is defined as a verification failure subject to the stated same-user tamper limit.
- **Residual.** Hash chains cannot stop a same-user coherent rewrite (RK-19); an out-of-band anchor (D-10) or stronger anchor (D-23) is a pending Founder decision. Evidence directories inherit user-profile ACLs (RK-26).

---

## 6. Additional Improvements (1 to 10)

| # | Requested improvement | v0.6 treatment | v0.6 sections | Disposition | Rationale |
|---:|---|---|---|---|---|
| 1 | Keep PR #5 Draft; no GitHub action. | During preparation no GitHub repository, branch, commit, issue, or pull request was read, edited, or changed; PR #5 Draft status was recorded as `[RELAYED]`. After preparation, at Founder direction, the Advisor published v0.6 to separate branch `oce-rem-001-v0.6-review` and opened Draft PR #6; PR #5 was observed open Draft and unchanged. | §1.1, §4.4, §15.4, §20.14, §22, §22 declaration; U-26 | **Not Applicable** | Repository state is outside what the documentation revision itself changes. The revision left PR #5 untouched, and the Founder-directed publication created only a separate branch and Draft PR #6. |
| 2 | Document status stays Draft. | Metadata shows `Status: Draft — Pending Independent Review` and `Execution Authorization: NOT GRANTED`; restrictions repeat that approval of the document authorizes no execution. | §1.1, §2, §15.1, §22, declaration | **Corrected** | Status is explicit in the metadata block and enforced by the phase rules and closing declaration. |
| 3 | Add KMS-STD-001 metadata: Classification, Related Documents, Approval Authority. | Document control metadata includes Classification, Related Documents, and Approval Authority alongside the existing fields. | §1.1; §15.4 KMS-STD-001 row | **Corrected** | Fields are present. The limitation that the exact KMS-STD-001 template was not readable locally is recorded (`[BLOCKED-LOCAL]`); names are taken from the task, not claimed verbatim from the template. |
| 4 | Limit credential-detection claims. | Detection is stated as filename/basename-pattern based only; file contents are never inspected; renamed files, embedded secrets, hard-linked copies under benign names, and unlisted classes are not detected; CR-01 to CR-08 are the single source. | §4.2, §6.2, §6.6, §6.7, §20.2; RK-29; VM-20, VM-21 | **Corrected** | The text no longer implies content-based secret detection; CR patterns, rename cases, and hard-link limits are stated. |
| 5 | Close the nested-Location relative-path gap. | Nested active Locations (for example the config root's `mcp` or `mcp\gdrive\gdrive-full` subdirectories) are analyzed; unrooted credential-class denies plus exact and scoped layers cover relative paths resolved against a nested Location; reviewer agent uses the same unrooted class denies. | §5.4, §6.2, §6.3, §6.4, §8.3, §8.6; VM-19; D-18 | **Corrected** | Relative-path exposure under nested Locations is covered in the rule design and has a dedicated probe row. Runtime parity remains `[BLOCKED]` until PH-11. |
| 6 | Verify every backup file ACL; no sampling. | Backup tree ACL validation checks every directory and every file, with no sampling: backup root, `data`, `_meta`, payload subdirectories, payload files, meta files, and `SUCCESS.txt`. Any mismatch fails. | §9.5, §9.7 (`Test-OCEBackupTreeAcl`), §10.2 V-11, §10.8 VT-08, §12.3, §12.4; §15.2 PH-03/PH-07; §15.3.1 | **Corrected** | Sampling was removed; per-object profile validation is part of backup creation, backup verification, and ACL validation. |
| 7 | Check the source root for reparse points before recursion. | Source-root and every-ancestor reparse checks precede recursion in backup creation; reparse points anywhere in the source or destination tree are rejected; the same helper is used by packet and drill code; junction capture is rejected in ACL tests. | §8.2 (`Assert-OCENoReparseInPath`), §8.7, §9.3, §9.7, §11.2–§11.3, §12.4, §12.6; VM-27, VM-30; RK-18 | **Corrected** | The source root and ancestor chain are checked before traversal, and walkers reject reparse points during recursion. Hard links remain undetected and are stated (RK-29). |
| 8 | Make Founder gates phase-specific. | Authoritative table defines a separate Founder authorization for every phase, each marked **NOT GRANTED**; PH-06A is its own gate; PH-07 requires accepted PH-06A evidence plus a separate Founder phase authorization; decision IDs are explicitly separate from phase authorizations. | §12.7 evidence item 5; §15.1–§15.2; §14.1, §14.2 AG-01; §17 decision-handling note; D-14, D-15, D-22 | **Corrected** | Each phase has its own scope, prerequisites, evidence, rollback, and authorization, and no gate implies another. |
| 9 | Distinguish advisor GitHub access from local GitHub access. | Stated that the advisor has GitHub connector access while this local environment does not (`gh` absent, no `.git`, GitHub MCP disabled); governance metadata is `[ADVISOR-VERIFIED]`, local retrieval `[BLOCKED-LOCAL]`, and local absence is not evidence about the advisor. | §1.3, §15.1 rule 12, §15.4; U-01, U-10, U-26 | **Corrected** | The two access facts are separate in the metadata, traceability section, phase rules, and unresolved list. Baseline change check was `[BLOCKED-LOCAL]` during preparation and was confirmed unchanged live during publication. |
| 10 | Retain same-user, plugin, MCP, and instruction-source limitations. | Same-user SID reachability, plugin in-process trust, MCP server same-user execution, host-loaded instruction and skill sources, and L0 limits are retained and repeated; the reviewer is not described as L0 or secure read-only; ACL, backup tamper, and shell limits are stated. | §4.4, §6.6, §8.8, §8.9, §12.9, §13.6, §16 RK-02/RK-15, §20.3–§20.4, §20.7, §20.12; D-05, D-13; U-05, U-06 | **Corrected** | Limitations are retained without softening; D-05 remains `Pending — reserved for Founder` and a genuine boundary still requires a separate identity, workspace, or vault. |

### 6.1 Notes on specific improvements

- **Improvement 1 (PR #5).** The "Not Applicable" disposition records that PR #5 was not altered by this documentation revision. During publication PR #5 was observed open Draft and unchanged; U-26 is closed at publication. The only GitHub changes were the Founder-directed publication branch and Draft PR #6.
- **Improvement 3 (KMS-STD-001 fields).** The KMS-STD-001 section reference is `[RELAYED]`; the local environment cannot read the repository, so the exact field layout of the template is `[BLOCKED-LOCAL]`. The three requested fields are present under §1.1 with the limitation stated in §15.4.
- **Improvement 5 (nested Location).** The nested-Location cases are analyzed at the rule level and added to the verification matrix (VM-19). The actual matcher behavior on 2.5.1 remains `[ASSUMED]`/`[BLOCKED]` until PH-11; the document does not claim the rule engine has been observed.
- **Improvement 7 (reparse checks).** The check is placed before enumeration so a junction at the source root cannot redirect the recursive walk. The Matcher's handling of links for read rules is still undocumented and is left to VM-27/VM-30.
- **Improvement 10 (retained limitations).** The distinction between the five boundaries (tool permission, workspace, Windows identity, instruction source, plugin/MCP) is carried in §8.8 and summarized in §20; this directly satisfies the requirement not to overstate reviewer isolation.

---

## 7. Prior Findings Carried Forward

The v0.5 package recorded that v0.4 findings B-01 to B-04 and the earlier major items were addressed in the draft. v0.6 does not re-open settled items; the table records only where v0.6 extends or supersedes v0.5 treatments.

| Prior item | v0.5 treatment | v0.6 effect | v0.6 sections |
|---|---|---|---|
| B-05 credential protection | Twelve canonical absolute denies, scoped patterns, exact-relative rules. | Extended: canonical classes CR-01 to CR-08 as single source; unrooted class denies for nested Locations; `id_rsa`/`id_ed25519`/`id_ecdsa`/`id_dsa` added; reviewer, packet builder, and backup consume the same list; filename-only limit stated explicitly. | §5.4, §6.2–§6.4, §8.6, §9.4, §20.2 |
| B-06 permission precedence matrix | Recalculated matrix with agent compensations. | Retained; rows for nested Locations and the `VM-` reference mapping added; uncertainties unchanged. | §7.1–§7.6, §14.4 |
| B-07 reviewer scope | `* deny` plus `read .review-inbox/* allow`. | Superseded: per-packet literal read rule; canonical credential denies recomputed after the allow; `.env.example` allowed only inside the assigned packet; no L0 claim. | §8.1, §8.3–§8.4, §8.6, §8.8 |
| v0.4 phase consistency (disposition item 11/13) | 16 phases with per-phase gates. | Extended: PH-06A added; 17 phases total (PH-00 to PH-15 plus PH-06A); authoritative table, matrix, register, checker, checklist. | §15 |
| v0.4 ACL rollback (disposition item 10) | Snapshot-and-restore replaces `icacls /inheritance:e`. | Extended: separate profiles, round-trip gate PH-06A, measurable acceptance criteria, SACL and privilege limits, wrappers. | §12 |
| v0.4 evidence classification (disposition item 9) | Labels formalized. | Retained; derived qualifiers `[VERIFIED-LOCAL — STATIC]` and `[VERIFIED-DOCS]` used consistently; every new script and test labeled not executed. | §4, throughout |

Items B-01 to B-04 and earlier M-items are not restated here; their v0.5 dispositions stand as carried context. This report does not reopen or certify them.

---

## 8. Cross-Deliverable Consistency

- **Companion documents.** `OCE-REM-001-v0.6-independent-review.md` is the revision package; this report is the disposition record. Both carry the same status and `Execution Authorization: NOT GRANTED`.
- **Phase naming.** This report uses the canonical v0.6 phase IDs from §15.2. Where a v0.5 reference is quoted in this report (for example "PH-07/PH-08" for the old ACL round-trip placement), the corrected mapping is PH-06A; the full corrected-reference register is §15.3.2 of the v0.6 document.
- **Verification rows.** This report cites the `VM-` verification IDs of §18; the backup integrity checks `V-01` to `V-12` and `I-01` of §10.2 remain a separate series. The earlier draft confusion between probe rows and backup checks was removed by renaming the probe series to `VM-`.
- **Static self-check performed for this revision.** A read-only text audit of the v0.6 document and this report was performed to confirm: headings for §§1–22 exist; code fences are balanced; all phase tokens are in the canonical set; the §15.2 table and §15.3.1 matrix each contain every canonical phase; the historical register is bounded by the checker-ignore markers; every `§` reference resolves to an existing heading; every referenced `D-`, `RK-`, `U-`, `VM-`, `FT-`, `AC-`, `VT-`, `EV-`, `SR-`, `AG-`, and `CR-` identifier is defined; and the required evidence labels appear. This audit is static documentation inspection only. It is not a run of `Test-OCEPhaseReferences.ps1` and not runtime verification.
- **What remains to be checked by the reviewer.** Semantic correctness of each stage mapping and design, the script text itself, and the governance alignment against the repository baseline commit. The proposed checker does not replace that review.

---

## 9. Remaining Blocked Items and Founder Decisions

- **Blocked locally.** Governance file content and section-number confirmation (U-01) remain `[BLOCKED-LOCAL]`. Resolved during publication by live GitHub integration output: baseline `main` = `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`, unchanged (U-10); PR #5 open Draft, unchanged (U-26). Nothing was fetched into the local workspace; the only push was the Founder-directed publication branch with the two documents.
- **Blocked pending authorized phases.** All runtime, permission, credential-deny, plugin, backup, verification, drill, restore, ACL, and consistency-check execution evidence (VM-01 to VM-44; U-03, U-08, U-11, U-24). No script or test was run.
- **Founder decisions still pending.** All decisions D-01 to D-23 in v0.6 §17 remain pending unless the Founder records them explicitly. In particular:
  - D-05 — risk acceptance for RK-02 (same-user secret reachability); no agent may accept.
  - D-06 and D-20 — ACL security model and residual SACL/inheritance/privilege limits.
  - D-07 — backup credential handling and classification of `opencode1.txt` (U-02, RK-22).
  - D-14 and D-22 — recommended authorization order and approval of the stop point before any phase authorization.
  - D-16 — evidence root and retention.
  - D-23 — whether a stronger tamper-evidence anchor is needed beyond the D-10 minimal record.
- **Recommendation.** Hold all phases. Send v0.6 and this disposition report for independent review, then resume at PH-00 with a Founder direction that either accepts, rejects, or requests another revision. PR #5 and PR #6 stay Draft.

---

## 10. Explicit Non-Implementation Declaration

No OpenCode configuration, permission, policy, agent, plugin, hook, MCP server, dependency, or service setting was modified. No agent file, plugin test file, packet, review directory, backup, snapshot, verification report, drill staging tree, restore target, or ACL round-trip directory was created or executed. No ACL, owner, group, inheritance, or SACL was changed. No governance repository file was read or modified. During preparation no GitHub branch, commit, issue, or pull request was accessed, created, or modified. At the Founder's direction after preparation, the Advisor's session created branch `oce-rem-001-v0.6-review` from `main` (observed unchanged at `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`), committed these two documentation files, and opened Draft PR #6; PR #5 was observed open Draft and unchanged. No MCP server setting was changed; the harness-provided `github_full` integration was used only for those publication steps. No credential content was read, printed, copied, hashed, or shared.

Only documentation files in `F:\AI\zz` were written or edited for this revision: `OCE-REM-001-v0.6-independent-review.md` and `OCE-REM-001-v0.6-change-disposition.md`. At the Founder's direction after preparation, those two files were published to branch `oce-rem-001-v0.6-review` as Draft PR #6.

**Execution Authorization: NOT GRANTED.** Awaiting independent review of v0.6 and the Founder's direction.
