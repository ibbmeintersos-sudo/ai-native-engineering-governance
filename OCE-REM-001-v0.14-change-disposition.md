# OCE-REM-001 v0.14 — Change Disposition Report

```
Document ID: OCE-REM-001-DISP-014
Title: OCE-REM-001 v0.14 Change Disposition Report
Companion to: OCE-REM-001 v0.14 Independent Review Package (OCE-REM-001-v0.14-independent-review.md)
Version: 0.14
Status: Draft — Pending Independent Review
Execution Authorization: NOT GRANTED
Owner: Founder
Classification: Internal
Created: 2026-12-18
Effective Date: Not applicable — Draft, not approved
Approval Authority: Founder; approval not granted
Independent Technical Reviewer: Principal Engineering Advisor
Supersedes: OCE-REM-001-DISP-013 (v0.13 report; historical, published in PR #15 as part of the v0.13 package)
Related Documents: OCE-REM-001 (v0.14 package); OCE-REM-001-DISP-014 (this report); OCE-REM-001-DISP-013 (v0.13 report, historical; published in PR #15); OCE-REM-001-DISP-012 (v0.12 report, historical; published in PR #14); OCE-REM-001-DISP-011 (v0.11 report, historical; published in PR #11); OCE-REM-001-DISP-010 (v0.10 report, historical; published in PR #10); OCE-REM-001-DISP-009 (v0.9 report, historical; published in PR #9); OCE-REM-001-DISP-008 (v0.8 report, historical); PR #5; PR #6; PR #7; PR #8; PR #9; PR #10; PR #11; PR #14; PR #15; ENG-CHARTER-001 v0.4; WFH-PRO-001 v0.3; AGENT-SPEC-001 v0.2; PERM-POL-001 v0.2; REV-REL-001 v0.2; KMS-STD-001 v0.2; OPS-STD-001 v0.2; TST-STD-001 v0.2
Publication: the v0.13 report is published in PR #15 (Open, Draft, not merged, head c965d0656bec0849414e7fe800b31ec297825771); the v0.14 report had no PR at preparation; GitHub metadata is authoritative if one exists
```

This report is a separate deliverable from `OCE-REM-001-v0.14-independent-review.md`. It maps every carried finding and every v0.14 corrective action to its treatment in v0.14, with a disposition of **Corrected**, **Partially Corrected**, **Not Corrected**, or **Not Applicable**. It is a documentation disposition only. It does not certify that any proposed script, test, configuration, ACL, backup, drill, restore, plugin, or agent has been executed, validated at runtime, or approved.

---

## 1. Scope and Method

- **Inputs being dispositioned:** v0.7 findings carried forward (B-08, B-09, B-10, B-11; M-01 to M-05); v0.8 review findings (B-12, B-13, B-14, B-15; M-06 to M-11); v0.9 review findings (B-16, B-17, B-18; M-12, M-13, M-14); v0.10 review findings (M-15, M-16, M-17); v0.11 review findings (B-19; M-18 to M-25); v0.12 review findings (B-26, B-27; M-26); v0.13 review findings (B-28, B-29; M-27 to M-29); the PR #7 hygiene finding.
- **Deliverable under disposition:** `OCE-REM-001-v0.14-independent-review.md` (the "v0.14 package"; section numbers below refer to it).
- **Revising input:** `OCE-REM-001-v0.13-independent-review.md` and `OCE-REM-001-v0.13-change-disposition.md` as published in PR #15 (head `c965d0656bec0849414e7fe800b31ec297825771`); unmodified by this revision.
- **Disposition meaning:**
  - **Corrected** - the defect is addressed by concrete text, rules, designs, fixtures, or proposed code in v0.14 with traceable static evidence in the cited section. It never means executed, runtime-verified, or approved. It is used only where the specific defect is shown addressed, not merely because a code block or fixture exists.
  - **Partially Corrected** - addressed in part, with a named gap or residual limitation recorded. It is used where the only available evidence is static and the underlying finding is a runtime-behavior defect that cannot be executed under this task.
  - **Not Corrected** - not addressed.
  - **Not Applicable** - a constraint on repository or environment state that this documentation revision cannot change; the constraint was honored and recorded.
- **Governance baseline:** repository `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance`, branch `main`, commit `67331874fa2ad5d92efb9c9db29ae7775a8b8b60`; verified read-only again on 2026-12-18 together with PR #15 (Open, Draft, not merged, head `c965d0656bec0849414e7fe800b31ec297825771`). Neither was modified. The baseline is unchanged from v0.13.
- **Publication correction:** v0.9 is published in PR #9, v0.10 in PR #10, v0.11 in PR #11, v0.12 in PR #14, and v0.13 in PR #15. Statements in earlier documents that those versions were unpublished were accurate when written but are superseded; those documents were not modified. v0.14 had no PR at preparation, and if one exists its GitHub metadata is authoritative.
- **Method:** read-only inspection of the v0.13 documents and the eight approved governance documents at the baseline commit, plus a static reference/identifier audit of the v0.14 package. The proposed documentation checker was run read-only against the v0.14 package and against synthetic fixture documents as recorded in the v0.14 package §15.8 and §15.10. The proposed ACE validator, preflight, and comparison functions were exercised in memory on synthetic objects only, and every proposed PowerShell block was parsed with the PowerShell 5.1 parser. No operational script, backup, restore, ACL, or environment-changing test was executed.

### 1.1 Revision history

| Version | Date | Summary | Status |
|---|---|---|---|
| 0.8 | 2026-12-17 | Disposition report for v0.8 (`OCE-REM-001-DISP-008`) | Superseded; published in PR #8 |
| 0.9 | 2026-12-17 | Disposition report for v0.9 (`OCE-REM-001-DISP-009`); later review raised B-16–B-18 and M-12–M-14 | Superseded; published in PR #9 |
| 0.10 | 2026-12-17 | Disposition report for v0.10 (`OCE-REM-001-DISP-010`); later review raised M-15–M-17 | Superseded; published in PR #10 |
| 0.11 | 2026-12-17 | Disposition report for v0.11 (`OCE-REM-001-DISP-011`); later review raised B-19 and M-18 to M-25 | Superseded; published in PR #11 (historical) |
| 0.12 | 2026-12-18 | Disposition report for v0.12 (`OCE-REM-001-DISP-012`); later review raised B-26, B-27, and M-26 | Superseded; published in PR #14 (historical) |
| 0.13 | 2026-12-18 | Disposition report for v0.13 (`OCE-REM-001-DISP-013`); later review raised B-28, B-29, and M-27 to M-29 | Superseded; published in PR #15 (historical) |
| 0.14 | 2026-12-18 | This report: evidence-based dispositions for B-08–B-29 and M-01–M-29, constructability preflight, PowerShell 5.1 compatibility, collection shape, ordered comparison, PR #15 publication record, Founder decision traceability D-01 to D-40 | **Current — Draft** |


### 1.2 Pre-execution impact assessment (WFH-PRO-001 v0.3 §4.1)

| §4.1 element | Record |
|---|---|
| Intended change, objective, scope, exclusions, permitted artifacts | Documentation-only corrective revision of OCE-REM-001 v0.13 to v0.14. Permitted artifacts: `OCE-REM-001-v0.14-independent-review.md` and `OCE-REM-001-v0.14-change-disposition.md`. Excluded: every operational, environment, GitHub-write, and governance change (§22 of the main package). |
| Artifacts modified, inspected only, dependencies | Modified: the two deliverables. Inspected only: the eight approved governance documents at `67331874`, PR #15, and the v0.13 documents. Cross-document dependencies: main package §15.11. |
| Potential effects on requirements, architecture, interfaces, security, permissions, data, tests, operations, cost, schedule | Documentation and review records only. No requirement, architecture, interface, security, permission, data, test, or operational state is changed by this revision. The proposed ACL and checker changes affect future phases only. |
| Assumptions, uncertainties, gaps, risks, unresolved decisions | Baseline `67331874` is current at preparation; PR #15 state is external and time-varying; C-12 cannot prove GitHub currency; the ACL apply phase is not transactional even with complete preflight; B-10 remains blocking. D-13 and D-28 to D-40 are pending. |
| Acceptance criteria and evidence needed | Checker C-01 to C-14 PASS on the package; C-11 to C-14 PASS on this report; SV-01 to SV-53; complete version-reference audit; ACE schema/preflight/comparison harness with 0 mismatches; PowerShell 5.1 parse inspection of all proposed blocks; recorded in main package §15.8, §15.10, §15.11. |
| Rollback, recovery, containment | No operational state changes, so no operational rollback is required. Documents are local drafts and a wrong revision can be discarded. No GitHub write occurred. |
| Required approvals and prohibitions | Independent review by the Principal Engineering Advisor; Founder approval of the documents and of every decision. Execution Authorization NOT GRANTED; all prohibited actions in the task instructions were avoided. |

---

## 2. Evidence Labels

Same definitions as v0.14 package §4.1. Every script in the v0.14 package is `PROPOSED — NOT EXECUTED`; every test is `[RECOMMENDED] — NOT EXECUTED`. No label in this report claims runtime verification.

---

## 3. Disposition Summary

| Group | Count | Corrected | Partially Corrected | Not Corrected | Not Applicable |
|---|---:|---:|---:|---:|---:|
| Blocking findings (B-08 to B-29) | 16 | 14 | 2 | 0 | 0 |
| Major findings (M-01 to M-29) | 29 | 28 | 1 | 0 | 0 |
| Repository hygiene (PR #7 `test.md`) | 1 | 0 | 0 | 0 | 1 |
| **Total** | **46** | **42** | **3** | **0** | **1** |

All "Corrected" dispositions are documentation dispositions backed by static evidence; none proves runtime behavior. The three "Partially Corrected" findings are:

- **B-10** - governance conflict preserved as blocking; neither alternative approved.
- **B-16** - the ACL restore design is corrected, but the finding is a runtime-behavior defect and no ACL execution is authorized; the disposition cannot be better than partially corrected without runtime evidence.
- **M-25** - schema and ACE validation are complete in the proposed design, but a partial ACL restore after an apply failure remains possible and no runtime evidence exists.

The "Not Applicable" item is the PR #7 hygiene issue: it cannot be changed by this task and PR #7 must not be modified without separate Founder authorization.

---

## 4. Blocking Findings (B-08 to B-29)

| ID | Original defect | v0.14 corrective action | Exact section | Code / rule location | Static evidence | Remaining limitation | Runtime verification | Founder approval | Disposition |
|---|---|---|---|---|---|---|---|---|---|
| B-08 | Identifier namespace collision between credential classes and phase references; missing automated uniqueness/reference checks | Namespaces preserved (`CRED-01..08`, `PHREF-01..18`); generic identifier model separated from registry definitions; C-09/C-10 detect duplicates, cross-registry, unknown prefixes, malformed forms, and exact zero/one/many resolution | §6.2, §15.3.2, §15.6, §15.8 | `Test-OCEPhaseReferences.ps1` C-09/C-10 | Checker run C-09/C-10 PASS on the package (§15.10); fixture runs (§15.8) | Line-based regex parser, not a full Markdown parser (§15.5) | No (documentation check executed) | No | **Corrected** |
| B-09 | ACL validator treated files like containers | Separate directory/file profiles; file ACEs never require OI/CI | §12.2, §12.3, §12.4 | `OCE.Acl.ps1` profiles | Proposed profiles in §12.3 | Round-trip not executed | `Test-OCEAclRoundTrip.ps1` (PH-06A) | D-06 | **Corrected** |
| B-10 | Reviewer isolation does not satisfy L0 read-only assurance required by AGENT-SPEC-001 §7 / PERM-POL-001 §4 / REV-REL-001 §2 | Conflict preserved as BLOCKING; Alternative A (§8.9) and Alternative B (§8.10) evaluated; neither approved; status §8.11; no waiver implied | §8.8–§8.11, §2.1 | Governance text; proposed reviewer design §8.3 | Governance documents read at baseline (§15.4) | Genuine isolation absent; no governance amendment; PH-09 NOT GRANTED | Not possible until isolation is resolved | **D-13 required** | **Partially Corrected** |
| B-11 | Restore drill not self-contained | Complete drill with direct in-process verification call, overlap checks, unique staging, no live writes, failed-staging retention | §11.1–§11.4 | `Invoke-OCERestoreDrill.ps1` | Proposed script text | Drill not executed | `Invoke-OCERestoreDrill.ps1` (PH-05) | D-14 | **Corrected** |
| B-12 | Checker had a PowerShell syntax error; C-09/C-10 too weak (hashtable collapse, whitelist-based discovery) | Expression corrected; complete checker syntax-inspected; occurrence-preserving List model; generic syntax detection with unknown-prefix reporting; exact resolution; fixtures with actual outcomes | §15.5, §15.6, §15.8, §15.10 | `Test-OCEPhaseReferences.ps1` | Parse check 0 errors; checker run recorded (§15.10); fixtures (§15.8) | Regex scope limits documented (§15.5) | No (documentation check executed) | No | **Corrected** |
| B-13 | Invalid internal section references and unreliable external classification | Missing sections restored or references re-pointed; explicit external association only; external registry validation; metadata/historical classification; range endpoints and ordering; correction register | §15.5, §15.6, §15.9 | `Test-OCEPhaseReferences.ps1` C-04 | Checker run C-04 PASS: `unresolved=` and `externalInvalid=` empty (§15.10); fixtures (§15.8) | External registry is static data (D-25) | No (documentation check executed) | No | **Corrected** |
| B-14 | Restore freshness gate threw before recording failure; no structured states; reparse silently skipped | Structured result model (`PASS`, `FAIL`, `BLOCKED-STALE-ROLLBACK`, `BLOCKED-UNVERIFIABLE-FRESHNESS`) recorded before exit; enumeration/access/hash/manifest errors recorded; explicit reparse rejection; no writes before PASS | §11.5, §12.8 | `Restore-OCEBackup.ps1` | Proposed code path | Gate not executed | `Restore-OCEBackup.ps1` freshness (PH-06) | D-14 | **Corrected** |
| B-15 | ACL object-set validation incomplete (expected-side iteration only, unchecked HashSet insertions, no type comparison, partial enumeration accepted) | Complete both-direction comparison; every insertion checked; type comparison; reparse policy; enumeration errors fail closed; canonical normalization defined; FT-13 to FT-30; AC-11 to AC-26 | §12.4, §12.5, §12.7, §12.8 | `OCE.AclSnapshot.ps1` | Proposed code and fixtures | Runtime not executed; restore residual is tracked under B-16 | `Test-OCEAclSnapshotMatch` (PH-06A/PH-07) | D-06, D-15 | **Corrected** |
| B-16 | ACL restore could register a directory twice (discovery and traversal), collapse snapshot duplicates via set equality, and apply ACL changes without complete pre-write validation | Exactly-once registration with every `HashSet.Add` checked; record schema/root/path validation; type comparison; bidirectional set equality; identity-environment check; validation evidence written before any ACL write; failure stops the restore | §12.4, §12.5, §12.7, §12.8 | `Restore-OCEAclSnapshot`, `Get-OCEObjectMap`, `Assert-OCESnapshotRecord` | Proposed code; fixtures FT-20 to FT-30; AC-19 to AC-26 | Not executed; no ACL run authorized; only static inspection | `Restore-OCEAclSnapshot` under PH-06A/PH-07 (VM-45 to VM-49) | D-06, D-15, D-24 | **Partially Corrected** |
| B-17 | C-10 used a known-prefix whitelist; an unknown prefix such as the ID-N4 fixture escaped validation | Generic identifier syntax detection separated from registry definitions; unknown prefixes classified and failed; malformed suffix, missing separator, duplicates, cross-registry, zero/one/many resolution, occurrence preservation | §15.5, §15.6, §15.8 | `Test-OCEPhaseReferences.ps1` C-09/C-10 | Fixture ID-N4: C-10 FAIL `unknownRegistry`; all 10 required identifier fixtures with actual outcomes (§15.8) | Line-based parser | No (documentation check executed) | No | **Corrected** |
| B-18 | C-04 used document-ID proximity to classify external references, so an invalid internal reference could be silently accepted | Explicit association only (adjacent ID, list continuation, `of`/`in` form); governance section registry validation; metadata and historical classification; range endpoint and ordering checks; malformed reporting | §15.5, §15.6, §15.8 | `Test-OCEPhaseReferences.ps1` C-04 | Fixture SEC-N3 (`AGENT-SPEC-001` then unrelated missing internal section) FAILs as internal; fixtures SEC-P2/SEC-N2 validate external association and existence (§15.8) | External registry is static data (D-25) | No (documentation check executed) | No | **Corrected** |
| B-19 | Governance baseline outdated: ENG-CHARTER-001 v0.3 instead of v0.4, WFH-PRO-001 v0.3 absent, and baseline `0c4bfe40` instead of `67331874` | Baseline re-verified; ENG-CHARTER-001 v0.4 §5.2 responsibilities and WFH-PRO-001 v0.3 §4.1 impact gate analyzed; external registry and every baseline reference corrected; no remediation design changed to bypass governance | §1.3, §2.1, §15.4 | Governance documents at `main` | Read-only fetch at `67331874`; blob SHAs in §15.4; `main` confirmed unchanged during preparation | Baseline can move again; re-check before approval | None (read-only check `[VERIFIED-LOCAL]`) | No | **Corrected** |
| B-26 | Snapshot ACE representation mismatch: capture produced structured objects (`Sid`, `Type`, `Rights`, `Inherit`, `Propagate`) while validation and restore parsed pipe-delimited strings, so a captured snapshot could fail validation | One canonical structured ACE schema with explicit field types, used by capture, snapshot, serialization, deserialization, validation, restore, and match; `SchemaVersion` 3; no implicit object-to-string conversion | §12.3, §12.4, §12.5, §12.7, §12.8 | `Get-OCEAclRecord`, `Assert-OCESnapshotRecord`, `Restore-OCEAclSnapshot` | 63 in-memory assertions on the extracted proposed functions, 0 mismatches (FT-37 to FT-44; JSON round trip); §15.8 SV-37 to SV-39 | Static fixtures only; no real ACL captured or restored | PH-06A/PH-07 (VM-61) | D-33 | **Corrected** |
| B-27 | Invalid enum allowlist (inheritance 5, 6, 7 accepted) and an over-broad access mask (`0x1FFFFFFF`) | Inheritance accepts only 0 to 3; propagation only 0 to 3, rejected when inheritance is None; mask derived from the verified `FileSystemRights` single-bit union `0x001F01FF`; undefined bits, negatives, out-of-range, and wrong types rejected | §12.7, §12.8 | `Assert-OCESnapshotRecord` | 63 in-memory assertions (FT-45 to FT-56): 0 to 3 accepted, 4 to 7 rejected, undefined bits/negative/range rejected, boundaries correct; §15.8 SV-40 to SV-43 | Static fixtures only; enum policy is a pending Founder decision | PH-06A/PH-07 (VM-62) | D-34, D-35 | **Corrected** |
| B-28 | Incomplete pre-write validation of ACL record constructability: SIDs were regex-checked, but `SecurityIdentifier`, `FileSystemAccessRule`, and security descriptors were constructed only in the apply loop, after earlier objects could be modified | Complete preflight `New-OCEPreparedAclSet`: every owner, group, and ACE SID constructed; every rule and descriptor prepared and validated for all records as one unit; errors aggregated; entire snapshot rejected on any failure; apply consumes prepared descriptors only | §12.4, §12.5, §12.7, §12.8 | `Assert-OCEAclConstructable`, `New-OCEPreparedAclSet`, `Restore-OCEAclSnapshot` | In-memory harness FT-78 to FT-83: valid ACCEPT; invalid SID/ACE REJECT; late invalid record rejects the whole set | Static only; no ACL execution; not transactional | PH-06A/PH-07 (VM-66) | D-37 | **Corrected** |
| B-29 | PowerShell 5.1 parser incompatibility: ternary `? :` in `Test-OCEObjectAcl`, ambiguous `"$cur:"` variable reference, and non-ASCII em dashes in proposed code | All PowerShell 7-only syntax replaced with 5.1 constructs; all proposed code ASCII-only; every block parsed with the 5.1 parser; minimum version remains 5.1 | §12.3, all `powershell` blocks | `Test-OCEObjectAcl`, `Invoke-OCEAclHardening` | 10/10 blocks parse with 0 errors; 0 non-ASCII bytes (§15.8 SV-47) | Static parse only; runtime behavior unverified | PH-06A/PH-07 (VM-65) | D-38 | **Corrected** |

---

## 5. Major Findings (M-01 to M-29)

| ID | Original defect | v0.14 corrective action | Exact section | Code / rule location | Static evidence | Remaining limitation | Runtime verification | Founder approval | Disposition |
|---|---|---|---|---|---|---|---|---|---|
| M-01 | ACL rollback capture/restore incomplete | Full capture/restore of owner, group, protection, ACEs; SACL limits stated; restore schema validated | §12.2, §12.7 | `OCE.AclSnapshot.ps1` | Proposed code | SACL not restored; inherited ACEs depend on parent; no exact-rollback claim | `Restore-OCEAclSnapshot.ps1` (PH-07) | D-06, D-20 | **Corrected** |
| M-02 | Plugin factory/tests incomplete | Complete factory code, event contract, 18 tests | §13.2–§13.5 | `superpowers-bootstrap` factory proposal | Proposed code and tests | Tests not executed | `node --test` (PH-08) | D-11 | **Corrected** |
| M-03 | Force-push claims overstated | Claims limited to literal patterns; bypass classes listed | §7.6, §7.7 | Permission matrix | Text inspection | Variants bypass | VM-09/VM-10 (PH-11) | D-01 | **Corrected** |
| M-04 | Round-trip gate wrongly tied to PH-08 | PH-06A hard prerequisite for PH-07 only | §15.2 | Phase table | Text inspection | Not executed | PH-06A run | D-15 | **Corrected** |
| M-05 | Verification report placement inside `_meta` | Report outside backup; V-12 check | §10.1, §10.2 | `OCE.Backup.ps1`, V-12 | Proposed rule | Not executed | PH-04 run | D-16 | **Corrected** |
| M-06 | Restore freshness not enforced in code | Structured freshness gate in the code path | §11.5 | `Restore-OCEBackup.ps1` | Proposed code | Not executed | PH-06 run | D-14 | **Corrected** |
| M-07 | ACL post-restore validation only expected-side | Complete object-set validation in both directions in match and restore | §12.7 | `Test-OCEAclSnapshotMatch`, `Restore-OCEAclSnapshot` | Proposed code; fixtures FT-13 to FT-30 | Not executed | PH-06A/PH-07 run | D-06 | **Corrected** |
| M-08 | Document metadata integrity incomplete | Complete metadata in both documents with independent IDs | §1.1; this report | Metadata blocks | Text inspection | Not approved | None | Founder document approval | **Corrected** |
| M-09 | Disposition report incomplete | This v0.11-specific report covering every carried and new finding | This report | N/A | This document | Documentation only | None | No | **Corrected** |
| M-10 | Publication metadata inaccurate | PR #8 and PR #9 states verified; document status, PR state, Draft metadata, merged state, review outcome, and Founder approval distinguished; v0.9 publication corrected | Header, §1.3, §19.3 | N/A | Read-only GitHub checks (§1.3, §19.3) | PR state can change externally; recheck before relying | None (read-only check `[VERIFIED-LOCAL]`) | No | **Corrected** |
| M-11 | Document structure defects (duplicate §2, missing §1, duplicate tables, unbalanced fence) | §1 restored, single §2, duplicate table replaced, fences balanced, numbering sequential; checker C-01 to C-10 PASS | §1, §2, §12.6, §15.10 | N/A | Checker run (§15.10); heading check (§15.11) | Structure verified by text analysis only | No (documentation check executed) | No | **Corrected** |
| M-12 | v0.9 documents stated v0.9 was never published, contradicting the actual GitHub state | Corrected record: v0.9 is PR #9 (Open, Draft, not merged, head `80330f70...`); v0.10 is PR #10 (later status, see M-15); both documents reconciled | Header, §1.3, §19.3, §22 | N/A | Read-only GitHub check (§1.3, §19.3) | External PR state can change | None (read-only check `[VERIFIED-LOCAL]`) | No | **Corrected** |
| M-13 | v0.9 dispositions labeled findings Corrected despite later-contradicted defects | Evidence-based dispositions; v0.9 overclaims explicitly corrected (B-12, B-13, B-15, M-07, M-10); B-16 marked Partially Corrected because only static evidence exists | This report §7 | N/A | This document; §15.8 fixture outcomes | Documentation only; cannot substitute for runtime evidence | None | No | **Corrected** |
| M-14 | `OrdinalIgnoreCase` identity may be wrong on case-sensitive directories; exactness claimed without environment scope | Supported identity environment defined and narrowed; case-sensitivity queried per directory; collision/normalization/short-name/hard-link risks documented; unsupported environment refuses | §12.8, §12.9 | `Assert-OCEDirectoryCaseInsensitive`, `Get-OCEObjectMap` | Proposed code; fixtures FT-21, FT-22, FT-30 | Exact identity is environment-scoped, not universal; detection failure is conservative | PH-06A (VM-49) | D-24 | **Corrected** |
| M-15 | v0.10 documents stated v0.10 was unpublished and local-only, contradicting the actual PR #10 | Every obsolete statement identified and superseded; PR #10 metadata recorded (branch, Open, Draft, not merged, head `c0f74172...`); current `main` SHA recorded independently; document status, PR state, Draft metadata, merged state, review outcome, and Founder approval distinguished; historical records preserved, not rewritten | Header, §1.2, §1.3, §2, §15.8, §19.3, §22; this report header/§1/§5/§11 | C-12 publication rules (§15.6) | Read-only GitHub check; C-12 PASS on both v0.11 documents (historical evidence); PUB fixtures (§15.8) | PR state can change externally; a document cannot prove its own future PR state | None (read-only check `[VERIFIED-LOCAL]`) | No | **Corrected** |
| M-16 | The v0.10 main package began with the primary title duplicated | Duplicate removed; exactly one H1 per document; C-11 added and run on both documents | Header; §15.6; §15.8 | Checker C-11 | C-11 PASS on both v0.11 documents (historical evidence); PUB-06 FAILs as expected (§15.8) | Line-based H1 detection only | No (documentation check executed) | No | **Corrected** |
| M-17 | Publication metadata corrected in one place only; companion version/ID drift possible | Full audit of all publication sites; C-12 added (contradictions, companion version, DISP ID derivation, PR line completeness); cross-document record §15.11 | Header, §1.2, §1.3, §2, §15.6, §15.11, §19.3, §22; this report | Checker C-12 | C-12 PASS on both v0.11 documents (historical evidence); PUB-01/PUB-07 FAIL as expected; PUB-02–05/PUB-08 PASS (§15.8) | C-12 checks internal consistency only, not GitHub currency | No (documentation check executed) | No | **Corrected** |
| M-18 | v0.11 publication metadata was stale (historical record): v0.11 said it had no PR while PR #11 exists | v0.11 recorded as published in PR #11 (Open, Draft, not merged, head `d0932660...`); the historical statement preserved; document, PR, Draft, merge, review, and approval states kept distinct | Header, §1.3, §19.3, §22 | C-12 publication rules (§15.6) | Read-only GitHub check; C-12 PASS on both v0.12 documents; PUB-14/PUB-15 negatives (§15.8) | PR state changes externally; C-12 cannot prove currency | None (read-only check `[VERIFIED-LOCAL]`) | No | **Corrected** |
| M-19 | C-12 validated optional fields only when present and did not validate the actual documents against mandatory metadata | Mandatory metadata enforced (including Publication); companion file/version and DISP ID checked; PR records require branch, state, Draft, merge, and 40-hex head; Publication must cite every PR recorded for the current version | §15.5, §15.6, §15.8 | `Test-OCEPhaseReferences.ps1` C-12 | C-12 PASS on both real v0.12 documents; negatives PUB-09 to PUB-16 with actual outcomes (§15.8) | Textual only; cannot verify GitHub currency | No (documentation check executed) | No | **Corrected** |
| M-20 | SV-16 asserted version `0.10` for the v0.11 document | SV-16 asserts `0.12` for both documents; complete version-reference audit; C-14 added | §15.8, §15.11 | Checker C-14 | C-14 PASS on the package; audit in §15.11 | C-14 inspects SV Version rows and D rows only; the full audit is scripted | No (documentation check executed) | No | **Corrected** |
| M-21 | D-19 recorded the checker run against v0.10 text; D-22 named v0.10 as the review target | Both corrected to v0.12 with actual evidence; all decisions remain Pending; C-14 detects the class | §17 | Checker C-14 | C-14 PASS after correction | Decision evidence is textual | No (documentation check executed) | No | **Corrected** |
| M-22 | RK-11 said `gh` was not installed while the v0.11 report recorded `gh` 2.106.1 | Contradictory historical records kept distinct from the current read-only observation; neither assumed; no local configuration accessed or modified | §16 | Risk register | Read-only `gh api` calls succeeded in the v0.12 session; the exact version was not re-queried | The environment can change; no install or upgrade performed | None (read-only) | No | **Corrected** |
| M-23 | C-04 external registry omitted WFH-PRO-001 v0.3 (and nested sections) | WFH-PRO-001 v0.3 added with verified sections including §4.1; ENG-CHARTER-001 gains §5.2; valid and invalid references tested | §15.4, §15.6, §15.8 | Checker C-04 registry | SEC-P8 PASS `external=1`; SEC-N9 FAIL as expected; C-04 PASS on the package | Registry is manual data | No (documentation check executed) | No | **Corrected** |
| M-24 | Companion header said D-01 to D-25 while the table included D-27 | Main package defines D-01 to D-32 contiguously; companion heading and summary reconciled; C-13 added | §17; this report §8 | Checker C-13 | C-13 PASS on the package (the companion partial table is skipped); range audit in §15.11 | C-13 checks sequence within a document, not cross-document ranges | No (documentation check executed) | No | **Corrected** |
| M-25 | ACL restore did not validate SchemaVersion, ACE field types, access type, mask, inheritance/propagation flags, or ACE combinations before writing; apply continued after failures | SchemaVersion validated before records; complete ACE validation with aggregated errors; all records validated before writes; fail-fast apply with pre-restore snapshot and partial-restore evidence; FT-31 to FT-36, AC-27 to AC-29 | §12.4, §12.5, §12.7, §12.8 | `Assert-OCESnapshotSchema`, `Assert-OCESnapshotRecord`, `Restore-OCEAclSnapshot` | Proposed code and static fixtures | Not executed; no ACL run authorized; a partial restore after an apply failure remains possible | PH-06A/PH-07 (VM-60) | D-31 | **Partially Corrected** |
| M-26 | v0.12 publication metadata was missing (historical record): the documents said v0.12 had no PR, but PR #14 exists | PR #14 recorded (branch, Open, Draft, not merged, head `3f9e80bd...`, base `main` at `67331874...`) in both documents; the historical statement preserved; every publication site reconciled | Header, §1.3, §19.3, §22; this report header/§1/§5/§11 | C-12 publication rules (§15.6) | Read-only GitHub check; C-12 PASS on both v0.13 documents; SV-46 | PR state is external and time-varying; C-12 cannot prove currency | None (read-only check `[VERIFIED-LOCAL]`) | No | **Corrected** |
| M-27 | Stale access-mask fixtures still used the obsolete `0x1FFFFFFF` limit | FT-33 corrected to `0x001F01FF`; boundary fixtures FT-57 to FT-64 added and executed in memory: zero, maximum, individual right, undefined bit, value between the new and old limits, negative, out of range, wrong type | §12.4, §15.8 | `Assert-OCESnapshotRecord` | Harness: 2 ACCEPT, 6 REJECT as expected | Static fixtures only | PH-06A/PH-07 | D-35 | **Corrected** |
| M-28 | `ExplicitAces` collection shape not strictly enforced; a single ACE object was accepted | One-dimensional `System.Array` required before enumeration; single object, string, null, and other collections rejected; members validated against the canonical schema | §12.7, §12.8 | `Assert-OCESnapshotRecord` | Harness FT-65 to FT-70: 4 REJECT, 2 ACCEPT | Static fixtures only | PH-06A/PH-07 | D-39 | **Corrected** |
| M-29 | ACE comparison used a `HashSet`, losing ordering and multiplicity | Ordered index-by-index comparison of canonical ACE keys; reordering, one-sided duplicates, different duplicate counts, field changes, and null members are differences; empty and identical sequences are equal | §12.3, §12.8 | `Compare-OCEAceSequence`, `Compare-OCEAclRecord` | Harness FT-71 to FT-77: identical/empty no difference; all others reported | Static fixtures only; comparison covers captured explicit ACEs, not inherited ACEs or SACL | PH-06A/PH-07 | D-40 | **Corrected** |

---

## 6. Repository Hygiene

| Item | Description | Disposition | Action required |
|---|---|---|---|
| Unrelated `test.md` in PR #7 (`oce-rem-001-v0.7-review`) | An unrelated `test.md` file containing test content is present in PR #7. | **Not Applicable** to this documentation task; recorded as a repository hygiene issue | Do not modify PR #7 or remove the file under this task. Separate Founder authorization is required before any GitHub change. |

---

## 7. Disposition History Corrections (M-13)

The v0.9 to v0.12 reports are historical. The rows below record where a disposition was later contradicted, and what the current revision records instead. They are not silently rewritten in earlier PRs; those documents were not modified.

| ID | Earlier disposition | Later evidence | Current disposition | Reason |
|---|---|---|---|---|
| B-12 | Corrected | B-17: known-prefix whitelist blind spot | Corrected | v0.10 replaces whitelist discovery with generic syntax detection and records actual fixture outcomes |
| B-13 | Corrected | B-18: proximity-based external classification | Corrected | v0.10 requires explicit association and validates external sections |
| B-15 | Corrected | B-16: restore traversal, duplicate collapse, missing pre-write validation | Corrected | The match-side defect is addressed; the restore-side runtime residual is tracked under B-16 |
| M-07 | Corrected | B-16 | Corrected | Both sides now validate bidirectionally; runtime remains unverified |
| M-10 | Corrected | v0.9 was later published in PR #9, contradicting the "not published" statements | Corrected | v0.10 records the actual PR #9 state and marks the v0.9 statements superseded |
| M-12 | Corrected | v0.10 was later published in PR #10, contradicting the v0.10 "not published" statements | Corrected | v0.11 records the actual PR #10 state (M-15) and marks the v0.10 statements superseded |
| M-16 | (new) | - | Corrected | Duplicate title removed; C-11 enforces it |
| M-17 | (new) | - | Corrected | Cross-document audit and C-12 |
| B-16 | (new) | - | Partially Corrected | Only static design evidence is possible; no ACL execution is authorized |
| M-20 | Corrected (v0.11) | SV-16 named v0.10 in a v0.11 document | Corrected | Version evidence corrected and audited |
| M-21 | Corrected (v0.11) | D-19 and D-22 still named v0.10 | Corrected | Decision evidence corrected to v0.12 |
| M-22 | Corrected (v0.11) | RK-11 held contradictory `gh` records | Corrected | Historical and current observations separated |
| M-24 | Corrected (v0.11) | Companion range said D-01 to D-25 while the table had D-27 | Corrected | Range reconciled to D-01 to D-36 |
| M-26 | Corrected (v0.12) | v0.12 said no PR existed, but PR #14 was created | Corrected | Current PR record added; historical statement preserved |
| B-29 | Corrected (v0.13) | The ternary and `"$cur:"` do not parse under the declared PowerShell 5.1 minimum | Corrected | 5.1-compatible constructs; all blocks parsed with the 5.1 parser |
| M-27 | Corrected (v0.13) | FT-33 still used the obsolete mask limit | Corrected | Fixtures aligned with `0x001F01FF` and extended |

---

## 8. Founder Decision Traceability (D-01 to D-40)

All decisions are **Pending**; none is approved by this report.

| Decision | Status | Note |
|---|---|---|
| D-01 to D-40 | Pending | As recorded in the v0.14 package §17. D-13 (reviewer isolation approach) remains the blocking decision for B-10. D-26 to D-40 cover structural checks, publication-record policy, registry maintenance, ACL validation, the WFH-PRO-001 §4.1 gate, the ACE schema, enum policy, mask maintenance, PR record reconciliation, preflight, 5.1 compatibility, collection shape, and ordered comparison. |
| D-24 | Pending | Supported ACL identity environment and case-sensitive directory policy (M-14). |
| D-25 | Pending | Maintenance policy for the checker's external section registry (B-18). |
| D-26 | Pending | Adopt C-11/C-12 as part of the documentation gate (M-16, M-17). |
| D-27 | Pending | Policy for updating a document's own publication statements after PR creation (M-15, M-18). |
| D-28 | Pending | Adopt the strengthened C-12 mandatory publication-metadata checks (M-19). |
| D-29 | Pending | Adopt C-13/C-14 as part of the documentation gate (M-20, M-24). |
| D-30 | Pending | Adopt WFH-PRO-001 v0.3 in the external registry, including nested sections (M-23). |
| D-31 | Pending | ACL snapshot SchemaVersion/ACE validation and fail-fast apply policy (M-25). |
| D-32 | Pending | Require a WFH-PRO-001 §4.1 impact assessment for every future phase authorization (B-19). |
| D-33 | Pending | Adopt the canonical structured ACE schema and `SchemaVersion` 3 (B-26). |
| D-34 | Pending | Accept only inheritance values 0 to 3 for explicit object ACEs (B-27). |
| D-35 | Pending | Maintain the `FileSystemRights` mask from the verified enum union (B-27). |
| D-36 | Pending | Reconcile a document's publication record with GitHub in the next revision (M-26). |
| D-37 | Pending | Adopt the constructability preflight as a mandatory pre-write step (B-28). |
| D-38 | Pending | Require ASCII-only, 5.1-parseable proposed PowerShell code (B-29). |
| D-39 | Pending | Adopt the strict one-dimensional array contract for `ExplicitAces` (M-28). |
| D-40 | Pending | Adopt ordered ACE comparison with multiplicity preserved (M-29). |

---

## 9. Runtime Evidence Still Required

| Finding | Runtime evidence required | Authorized phase |
|---|---|---|
| B-09, B-15, B-16, M-01, M-07, M-14 | `Test-OCEAclRoundTrip.ps1`, `Restore-OCEAclSnapshot`, `Test-OCEAclSnapshotMatch` execution (VM-45 to VM-49) | PH-06A / PH-07 |
| B-10 | Founder direction (Alternative A or B) | None (governance decision) |
| B-11 | `Invoke-OCERestoreDrill.ps1` execution | PH-05 |
| B-14, M-06 | `Restore-OCEBackup.ps1` freshness gate execution | PH-06 |
| M-02 | `node --test` execution (18 tests) | PH-08 |
| M-03 | VM-09/VM-10 probe execution | PH-11 |
| M-05 | `Test-OCEBackupIntegrity` execution | PH-04 |
| Any permission behavior | VM-01 to VM-55 probe execution | PH-11 |
| M-25 | Invalid snapshot records rejected before any write; apply failure leaves recoverable evidence | PH-06A / PH-07 |
| B-26, B-27 | Real capture/restore evidence; the ACE fixtures are static only | PH-06A / PH-07 |
| B-28, B-29 | Preflight and PowerShell 5.1 runtime behavior under an authorized phase | PH-06A / PH-07 |
| M-15 to M-29 | None: static documentation checks (C-11 to C-14, cross-document audit, in-memory harness, 5.1 parse inspection) | N/A |

The checker fixtures (B-12, B-13, B-17, B-18) already have static checker-run evidence (§15.8, §15.10); they do not require runtime evidence of OpenCode.

---

## 10. Findings Not Corrected or Partially Corrected

| ID | Disposition | Reason |
|---|---|---|
| B-10 | **Partially Corrected** | The governance conflict is documented and both alternatives evaluated, but neither is approved; the reviewer is not isolated; PH-09 is not authorized. Founder direction is required. |
| B-16 | **Partially Corrected** | The restore logic is corrected statically, but it is a runtime-behavior defect and no ACL execution is authorized; only an authorized PH-06A/PH-07 run can close it. |
| M-25 | **Partially Corrected** | Schema and ACE validation plus fail-fast apply are static design only; a partial restore after an apply failure remains possible until an authorized PH-06A/PH-07 run provides runtime evidence. |
| PR #7 `test.md` | **Not Applicable** | Requires separate Founder authorization; not modifiable under this task. |

No finding is "Not Corrected" solely by omission. B-16 remains open at runtime by design of this documentation-only task.

---

## 11. Confirmation

- No operational configuration, ACL, plugin, agent, MCP setting, dependency, service, backup, or restore was changed.
- No operational PowerShell script or environment-changing test was executed. The only scripts executed were the proposed documentation checker and an in-memory ACE fixture harness on the proposed functions; both ran read-only against document text and synthetic in-memory objects as recorded in the v0.14 package §15.8 and §15.10. Every proposed PowerShell block was parsed with the PowerShell 5.1 parser. No ACL was read or written.
- No GitHub content was modified: PR #5, PR #6, PR #7, PR #8, PR #9, PR #10, PR #11, PR #14, and PR #15 were not changed; no branch or PR was created for v0.14 during preparation.
- The publication record is corrected: v0.9 is PR #9, v0.10 is PR #10, v0.11 is PR #11, v0.12 is PR #14, and v0.13 is PR #15 (all historical predecessor records; Open, Draft, not merged; heads `80330f70944b89b5db07b9f1e919b900620fb115`, `c0f741721114ca6bcd321caccb80664e85383bb2`, `d09326604c54ef6b764304922a3157e7b3a5ec40`, `3f9e80bdd6f4e26174c3f443d2cc7a36daf1254e`, and `c965d0656bec0849414e7fe800b31ec297825771`). v0.14 had no PR at preparation; if one exists, GitHub metadata is authoritative.
- `Execution Authorization: NOT GRANTED`.
- **Document Status:** `DRAFT — PENDING INDEPENDENT REVIEW`
- **Execution Authorization:** `NOT GRANTED`
- **Founder Approval:** `NOT GRANTED`
- **Implementation Authorization:** `NOT GRANTED`
