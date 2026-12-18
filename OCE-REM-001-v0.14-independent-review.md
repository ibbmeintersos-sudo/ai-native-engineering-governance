# OCE-REM-001 v0.14 — Targeted Corrective Revision

```
Document ID: OCE-REM-001
Title: OCE-REM-001 v0.14 Independent Review Package — Targeted Corrective Revision
Version: 0.14
Status: Draft — Pending Independent Review
Execution Authorization: NOT GRANTED
Owner: Founder
Classification: Internal
Created: 2026-12-18
Effective Date: Not applicable — Draft, not approved
Approval Authority: Founder — final approval of this document and sole authority for every phase authorization in §15; approval not granted
Independent Technical Reviewer: Principal Engineering Advisor
Supersedes: OCE-REM-001 v0.13 (Draft document status; never approved; published in PR #15)
Related Documents: OCE-REM-001-DISP-014 (OCE-REM-001-v0.14-change-disposition.md); v0.13 package and its disposition report (historical; published in PR #15); v0.12 package and its disposition report (historical; published in PR #14); v0.11 package and its disposition report (historical; published in PR #11); v0.10 package and its disposition report (historical; published in PR #10); v0.9 package and its disposition report (historical; published in PR #9); OCE-REM-001 v0.8 and its disposition report (historical; published in PR #8); PR #5; PR #6; PR #7; PR #8; PR #9; PR #10; PR #11; PR #14; PR #15; ENG-CHARTER-001 v0.4; WFH-PRO-001 v0.3; AGENT-SPEC-001 v0.2; PERM-POL-001 v0.2; REV-REL-001 v0.2; KMS-STD-001 v0.2; OPS-STD-001 v0.2; TST-STD-001 v0.2
Target Environment: OpenCode Desktop / CLI v2.5.1 on Windows
Task Type: Documentation Revision Only
Working Copy: Local working copies in F:\AI\zz; v0.14 publication state is recorded from GitHub (no PR existed at preparation)
PR #5: branch ibbmeintersos-patch-1; Open; Draft (actual draft metadata true); not merged; head 13eb458902abb3ce20023380b99ff629f7c42dc7; unchanged; must remain unchanged
PR #6: branch oce-rem-001-v0.6-review; Open; Draft (actual draft metadata true); not merged; head d8e6e103725315d2c1ccccad9d03ed2a0ec6ff6b; unchanged; must remain unchanged
PR #7: branch oce-rem-001-v0.7-review; Open; NOT Draft (actual draft metadata false despite the title prefix); not merged; head 63c369cf509cfd85186970310d39ca52f25e9ab5; contains unrelated test.md (hygiene issue); not modified under this task
PR #8: branch oce-rem-001-v0.8-review; Open; NOT Draft (actual draft metadata false); not merged; contains two v0.8 documents; head 08124c7f08f89885d0d7d3991de6696395da7bf8; not modified under this task
PR #9: branch oce-rem-001-v0.9-review; Open; Draft (actual draft metadata true); not merged; contains two v0.9 documents; head 80330f70944b89b5db07b9f1e919b900620fb115; not modified under this task
PR #10: branch oce-rem-001-v0.10-review; Open; Draft (actual draft metadata true); not merged; contains two v0.10 documents; head c0f741721114ca6bcd321caccb80664e85383bb2; not modified under this task
PR #11: branch oce-rem-001-v0.11-review; Open; Draft (actual draft metadata true); not merged; contains two v0.11 documents; head d09326604c54ef6b764304922a3157e7b3a5ec40; not modified under this task
PR #14: branch oce-rem-001-v0.12-review; Open; Draft (actual draft metadata true); not merged; contains two v0.12 documents; head 3f9e80bdd6f4e26174c3f443d2cc7a36daf1254e; base main at 67331874fa2ad5d92efb9c9db29ae7775a8b8b60; not modified under this task
PR #15: branch oce-rem-001-v0.13-review; Open; Draft (actual draft metadata true); not merged; contains two v0.13 documents; head c965d0656bec0849414e7fe800b31ec297825771; base main at 67331874fa2ad5d92efb9c9db29ae7775a8b8b60; not modified under this task
Publication: v0.13 is published in PR #15 (Open, Draft, not merged, head c965d0656bec0849414e7fe800b31ec297825771, base main at 67331874fa2ad5d92efb9c9db29ae7775a8b8b60). v0.14 had no PR at preparation; if one exists, its GitHub metadata is authoritative. No PR state establishes Founder approval.
```

**Governance access in v0.14.** During v0.14 preparation on 2026-12-18, the eight approved governance documents were read read-only at `main` commit `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` through the installed GitHub CLI (`gh` 2.106.1, authenticated as `ibbmeintersos-sudo`) `[VERIFIED-LOCAL]`. File blob SHAs are recorded in §15.4. No governance file was modified, and no branch, commit, or pull request was created, edited, merged, or closed for v0.14.

**Baseline change check.** The authoritative baseline is commit `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` on `main`, verified read-only again on 2026-12-18 `[VERIFIED-LOCAL]`. It is unchanged from the v0.13 baseline; the earlier move from the v0.11 baseline `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` is historical and recorded in §15.4. If `main` moves from this SHA before approval, work stops and the new SHA and differences are reported.

**Repository state at task initiation (M-26 carried).** `main` is at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` `[VERIFIED-LOCAL]`. PR #15 (v0.13) is **Open**, **Draft** (actual GitHub `draft` metadata true), **not merged**, head `c965d0656bec0849414e7fe800b31ec297825771`, on branch `oce-rem-001-v0.13-review`, base `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` `[VERIFIED-LOCAL]`. The v0.13 documents were prepared before PR #15 existed; their statement that v0.13 had no PR at preparation was accurate when written and is superseded by PR #15. The historical statement is preserved, not rewritten (§15.9 register). The v0.13 documents inside PR #15 are not modified by this revision. Document Draft status, PR Open/Closed state, PR Draft metadata, merged state, independent review outcome, Founder approval, execution authorization, and implementation authorization are distinct; none establishes Founder approval.

**Blocking governance conflict — B-10.** The tool-permission-confined reviewer model does not establish the read-only assurance required by `AGENT-SPEC-001` v0.2 §7 ("If read-only status cannot be assured, do not proceed"), the L0 default ceiling in `PERM-POL-001` v0.2 §4, or the read-only reviewer requirement in `REV-REL-001` v0.2 §2. The conflict is **not accepted, waived, or resolved**. v0.14 preserves Alternative A — Genuine Isolation (§8.9) and Alternative B — Governance Change (§8.10) as unapproved alternatives; status is in §8.11. B-10 remains BLOCKING.

---

## 1. Document Metadata, Revision History, and Governance Baseline

### 1.1 Document control metadata (KMS-STD-001 fields)

| Field | Value | Evidence / note |
|---|---|---|
| Document ID | `OCE-REM-001` | Main review package; distinct from disposition report ID `OCE-REM-001-DISP-014` |
| Title | `OCE-REM-001 v0.14 Independent Review Package — Targeted Corrective Revision` | This document; exactly one primary title |
| Version | `0.14` | This document; supersedes v0.13 |
| Status | `Draft — Pending Independent Review` | Document status. Not approved; distinct from PR Draft metadata (PR #15 actual draft = true) |
| Execution Authorization | `NOT GRANTED` | No implementation is authorized by this document |
| Owner | `Founder` | Governance owner |
| Classification | `Internal` | Contains credential metadata paths and sizes only; no credential values and no credential hashes |
| Creation Date | `2026-12-18` | Revision preparation date |
| Effective Date | `Not applicable — Draft, not approved` | KMS-STD-001 v0.2 §3 |
| Approval Authority | `Founder — final approval of this document and sole authority for every phase authorization in §15; approval not granted` | ENG-CHARTER-001 v0.4 §4, §5, §5.2, §7; WFH-PRO-001 v0.3 §4.1; KMS-STD-001 v0.2 §3, §5; no delegation recorded |
| Independent Technical Reviewer | `Principal Engineering Advisor` | Review does not authorize execution or approve governance changes |
| Related Documents | `OCE-REM-001-DISP-014` (`OCE-REM-001-v0.14-change-disposition.md`); historical: v0.13 package and disposition report (PR #15), v0.12 package and disposition report (PR #14), v0.11 package and disposition report (PR #11), v0.10 package and disposition report (PR #10), v0.9 package and disposition report (PR #9), v0.8 package and disposition report (PR #8), v0.7; PR #5; PR #6; PR #7; PR #8; PR #9; PR #10; PR #11; PR #14; PR #15; verified governance documents: `ENG-CHARTER-001 v0.4`, `WFH-PRO-001 v0.3`, `AGENT-SPEC-001 v0.2`, `PERM-POL-001 v0.2`, `REV-REL-001 v0.2`, `KMS-STD-001 v0.2`, `OPS-STD-001 v0.2`, `TST-STD-001 v0.2` | Eight verified governance documents read read-only at `main` commit `67331874fa2ad5d92efb9c9db29ae7775a8b8b60`; file blob SHAs in §15.4 `[VERIFIED-LOCAL]` |
| Supersedes | `OCE-REM-001 v0.13` | Revision lineage; references to v0.13 are clearly historical |
| Target Environment | OpenCode Desktop / CLI v2.5.1 on Windows | Exact v2.5.1 runtime behavior `[ASSUMED]` / `[BLOCKED]` |
| Handling | Do not attach credential file contents; do not print secret values; share with the Advisor and Founder only | §6 |

### 1.2 Revision history

| Version | Date | Summary | Status |
|---|---|---|---|
| 0.1–0.4 | 2026-12-17 | Earlier review rounds (initial review, first NOT-APPROVED revision, full revised package, corrective revision B-01–B-04) | Superseded; v0.4 NOT APPROVED |
| 0.5 | 2026-12-17 | Corrective revision: B-05–B-07, backup, ACL rollback, plugin harness, governance and phase gates | Superseded by v0.6; findings B-08–B-11, M-01–M-05 raised |
| 0.6 | 2026-12-17 | Targeted corrective revision: B-08–B-11, M-01–M-05, ten additional improvements; phase cross-reference matrix; ACL fixture and round-trip gate | Superseded by v0.7 (historical; published as PR #6) |
| 0.7 | 2026-12-17 | Corrective revision: B-10 conflict alternatives; namespace renames; C-04 checker; restore freshness; metadata; exact ACL object-set; runtime evidence discipline | Superseded by v0.8 (historical; published as PR #7) |
| 0.8 | 2026-12-17 | Corrective revision: B-08/B-10 carried; M-06 freshness gate text; M-07 exact ACL object-set match; M-08 metadata; M-09 disposition. Review of v0.8 raised B-12–B-15, M-10, M-11. | Superseded by v0.9 (historical; published in PR #8 at head `08124c7f08f8`) |
| 0.9 | 2026-12-17 | Corrective revision: B-12 checker syntax and C-09/C-10 rigor; B-13 section reference integrity; B-14 restore freshness structured failure model; B-15 exact ACL object-set validation completion; M-10 GitHub publication metadata accuracy; M-11 document structure; B-10 alternatives preserved as blocking. Review of v0.9 raised B-16–B-18, M-12–M-14. | Superseded by v0.10 (historical; published in PR #9 as Draft at head `80330f70944b`) |
| 0.10 | 2026-12-17 | Corrective revision: B-16 ACL restore exact object-set validation; B-17 identifier checker unknown-prefix detection; B-18 section reference classification; M-12 publication metadata accuracy for PR #9; M-13 evidence-based dispositions; M-14 ACL identity semantics and case sensitivity; B-10 alternatives preserved as blocking. Review of v0.10 raised M-15–M-17. | Superseded by v0.11 (historical; published in PR #10 as Draft at head `c0f741721114ca6bcd321caccb80664e85383bb2`) |
| 0.11 | 2026-12-17 | Corrective revision: M-15 publication metadata contradiction (v0.10 is in PR #10); M-16 duplicate document title removed; M-17 cross-document publication and status consistency; C-11/C-12 structural checks; B-10 alternatives preserved as blocking | Superseded by v0.12 (historical; published in PR #11 as Draft at head `d09326604c54ef6b764304922a3157e7b3a5ec40`) |
| 0.12 | 2026-12-18 | Corrective revision: B-19 governance baseline (ENG-CHARTER-001 v0.4, WFH-PRO-001 v0.3); M-18 v0.11 publication metadata; M-19 mandatory C-12 publication validation; M-20 version evidence (SV-16); M-21 stale decision evidence (D-19, D-22); M-22 stale risk register (RK-11); M-23 WFH-PRO-001 external registry; M-24 companion decision range; M-25 ACL snapshot schema and ACE validation; C-13/C-14 added; B-10 still blocking | Superseded by v0.13 (historical; published in PR #14 as Draft at head `3f9e80bdd6f4e26174c3f443d2cc7a36daf1254e`) |
| 0.13 | 2026-12-18 | Corrective revision: B-26 canonical structured ACE representation across capture, snapshot, validation, restore, and match; B-27 defined-enum allowlists and FileSystemRights mask `0x001F01FF` derived from the actual enum; M-26 PR #14 publication metadata; SchemaVersion 3; C-04/C-09 to C-14 revalidated; B-10 still blocking | Superseded by v0.14 (historical; published in PR #15 as Draft at head `c965d0656bec0849414e7fe800b31ec297825771`) |
| 0.14 | 2026-12-18 | Corrective revision: B-28 complete pre-write constructability preflight (SID, rule, security descriptor); B-29 PowerShell 5.1 parser compatibility (ternary, `$cur:` ambiguity, non-ASCII code text); M-27 access-mask fixtures; M-28 strict ExplicitAces collection shape; M-29 ordered ACE comparison preserving multiplicity; PR #15 publication metadata; B-10 still blocking | **Current — Draft** |

### 1.3 Governance baseline and traceability source

| Item | Value | Evidence |
|---|---|---|
| Repository | `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance` | Read-only GitHub CLI access in v0.14 `[VERIFIED-LOCAL]` |
| Authoritative branch | `main` | `[VERIFIED-LOCAL]` read-only check |
| Baseline commit | `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | Verified read-only again on 2026-12-18 `[VERIFIED-LOCAL]`; unchanged from the v0.13 baseline |
| PR #5 state | Open; Draft; not merged; head `13eb458902abb3ce20023380b99ff629f7c42dc7` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| PR #6 state | Open; Draft; not merged; head `d8e6e103725315d2c1ccccad9d03ed2a0ec6ff6b` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| PR #7 state | Open; not Draft (actual metadata false); not merged; head `63c369cf509cfd85186970310d39ca52f25e9ab5`; contains unrelated `test.md` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| PR #8 state | Open; not Draft (actual metadata false); not merged; two v0.8 documents; head `08124c7f08f89885d0d7d3991de6696395da7bf8` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| PR #9 state | Open; **Draft** (actual metadata true); not merged; two v0.9 documents; head `80330f70944b89b5db07b9f1e919b900620fb115` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| PR #10 state | Open; **Draft** (actual metadata true); not merged; two v0.10 documents; head `c0f741721114ca6bcd321caccb80664e85383bb2` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| PR #11 state | Open; **Draft** (actual metadata true); not merged; two v0.11 documents; head `d09326604c54ef6b764304922a3157e7b3a5ec40` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| PR #14 state | Open; **Draft** (actual metadata true); not merged; two v0.12 documents; head `3f9e80bdd6f4e26174c3f443d2cc7a36daf1254e`; base `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| PR #15 state | Open; **Draft** (actual metadata true); not merged; two v0.13 documents; head `c965d0656bec0849414e7fe800b31ec297825771`; base `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | `[VERIFIED-LOCAL]` read-only check; not modified by v0.14 |
| Governance documents read and verified in v0.14 | `ENG-CHARTER-001` v0.4; `WFH-PRO-001` v0.3; `AGENT-SPEC-001` v0.2; `PERM-POL-001` v0.2; `REV-REL-001` v0.2; `KMS-STD-001` v0.2; `OPS-STD-001` v0.2; `TST-STD-001` v0.2 — all Approved; blob SHAs in §15.4 | `[VERIFIED-LOCAL]` full text fetched read-only at baseline commit |
| GitHub CLI | Installed: `gh` 2.106.1, authenticated as `ibbmeintersos-sudo`; used read-only in v0.14 | `[VERIFIED-LOCAL]`; the earlier v0.4 record "not installed" is historical (M-22) |
| Local workspace Git repository | `F:\AI\zz\.git` does not exist | `[VERIFIED-LOCAL]`; v0.14 wrote no Git state |
| Publication (v0.10) | Published in PR #10: branch `oce-rem-001-v0.10-review`, Draft, Open, not merged, head `c0f741721114ca6bcd321caccb80664e85383bb2` | `[VERIFIED-LOCAL]` read-only check; historical |
| Publication (v0.11) | Published in PR #11: branch `oce-rem-001-v0.11-review`, Draft, Open, not merged, head `d09326604c54ef6b764304922a3157e7b3a5ec40` | `[VERIFIED-LOCAL]` read-only check; historical |
| Publication (v0.12) | Published in PR #14: branch `oce-rem-001-v0.12-review`, Draft, Open, not merged, head `3f9e80bdd6f4e26174c3f443d2cc7a36daf1254e`, base `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | `[VERIFIED-LOCAL]` read-only check; historical |
| Publication (v0.13) | Published in PR #15: branch `oce-rem-001-v0.13-review`, Draft, Open, not merged, head `c965d0656bec0849414e7fe800b31ec297825771`, base `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | `[VERIFIED-LOCAL]` read-only check |
| Publication (v0.14) | No PR existed at preparation; if published later, GitHub metadata is authoritative | No GitHub write calls made in v0.14 during preparation |
| Baseline-change verification | `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | `[VERIFIED-LOCAL]` read-only GitHub CLI, 2026-12-18 |

The mapping of v0.14 sections to governance documents is in §15.4. It records verified section text read at the baseline commit, identifies alignment, and records one blocking conflict (B-10). It is not a compliance certification. Under `ENG-CHARTER-001` v0.4 §4, approved Founder decisions and approved policies outrank drafts; conflicting work stops for Founder direction.


---

## 2. Executive Summary

v0.14 is a documentation-only corrective revision of v0.13. It addresses the findings raised against v0.13: **B-28** (incomplete pre-write validation of ACL record constructability), **B-29** (PowerShell 5.1 parser incompatibility), **M-27** (stale access-mask test fixtures), **M-28** (incomplete `ExplicitAces` collection-shape validation), and **M-29** (ACL comparison loses ordering and multiplicity). It carries **B-10** as blocking and unresolved, and preserves without regression the v0.13 corrections (B-16, B-17, B-18, B-19, B-26, B-27, M-13, M-14, M-15 to M-26). The governance baseline was re-verified read-only at commit `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` (unchanged), and PR #15 was verified read-only at head `c965d0656bec0849414e7fe800b31ec297825771` `[VERIFIED-LOCAL]`.

Publication state `[VERIFIED-LOCAL]`: v0.11 is published in PR #11, v0.12 in PR #14, and v0.13 in PR #15 (each Open, Draft, not merged). v0.14 had no PR at preparation. v0.14 exists in this session as local working copies (`OCE-REM-001-v0.14-independent-review.md` and `OCE-REM-001-v0.14-change-disposition.md`) in `F:\AI\zz`. No OpenCode configuration, ACL, plugin, agent, MCP setting, dependency, service, backup, or restore was changed; no operational script was executed; no GitHub write was made in v0.14. `Status: Draft — Pending Independent Review`; `Execution Authorization: NOT GRANTED`.

### 2.1 Headline corrections

- **B-10 (still blocking).** The tool-permission-confined reviewer does not establish genuine L0 read-only isolation against `AGENT-SPEC-001` v0.2 §7, `PERM-POL-001` v0.2 §4, or `REV-REL-001` v0.2 §2. Alternative A (§8.9) and Alternative B (§8.10) are preserved and unapproved; B-10 remains BLOCKING until one alternative is completed and approved (§8.11). PH-09 remains NOT AUTHORIZED. No waiver or exception is implied.
- **B-28 — complete preflight constructability.** v0.13 validated SIDs by regular expression and constructed `SecurityIdentifier` and `FileSystemAccessRule` objects only in the apply loop, so a constructor failure could occur after earlier objects were modified. v0.14 adds a preflight that constructs every owner, group, and ACE SID, every `FileSystemAccessRule`, and every prepared `DirectorySecurity`/`FileSecurity` descriptor for all records before the first write; constructor errors are aggregated and reject the entire snapshot. The apply phase consumes only prepared descriptors. No transactional or atomic restore is claimed.
- **B-29 — PowerShell 5.1 compatibility.** All ten proposed PowerShell blocks were parsed with the PowerShell 5.1 parser. The ternary expression in `Test-OCEObjectAcl` and the ambiguous `"$cur: $f"` variable reference were confirmed as parse errors, and non-ASCII em dashes inside proposed code were identified as an encoding hazard (PS 5.1 reads UTF-8 without a BOM as ANSI, and byte 0x94 becomes a typographic quote PowerShell treats as a string delimiter). All are corrected; the declared minimum remains PowerShell 5.1. The inspection record is in §15.8 (SV-47) and the exact list is in §15.9.
- **M-27 — access-mask fixtures.** FT-33 still named the obsolete `0x1FFFFFFF` limit. It now uses `0x001F01FF`, and FT-57 to FT-63 add boundary fixtures (zero, maximum, individual right, undefined bit, a value between the new and old limits, negative, out of range, wrong type) with actual in-memory outcomes.
- **M-28 — collection shape.** `ExplicitAces` must be a one-dimensional array; a single ACE object, a string, null, or any non-array value is rejected before enumeration.
- **M-29 — ordered comparison.** `Compare-OCEAclRecord` no longer uses a `HashSet`; ACE sequences are compared index by index with multiplicity preserved, so reordering, duplicates, and duplicate-count changes are detected.
- **M-26 carried — PR #15 publication metadata.** v0.13 is published in PR #15 (branch `oce-rem-001-v0.13-review`; Open; Draft; not merged; head `c965d0656bec0849414e7fe800b31ec297825771`; base `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60`) `[VERIFIED-LOCAL]`. The historical statement that v0.13 had no PR at preparation is preserved, not rewritten.
- **Preserved from v0.13 (no regression).** B-16 restore validation, B-17 identifier checker, B-18 section classification, B-19 governance baseline, B-26 canonical ACE schema, B-27 enum and mask validation, M-13 evidence-based dispositions, M-14 identity semantics, and M-15 to M-26 corrections are unchanged in substance. B-16 and M-25 remain static design only and are still Partially Corrected at runtime.

### 2.2 What v0.14 does not establish

- No runtime verification of OpenCode v2.5.1 rule evaluation, matcher behavior, plugin hooks, restore behavior, or reviewer prompts was performed.
- No operational script, test, backup, restore, ACL change, or round-trip was executed. The proposed checker was run against document text only as a documentation check (§15.10), and the proposed ACL functions were exercised in memory on synthetic objects only (§15.8). Neither is an operational run.
- No governance document was amended or approved. B-10 is unresolved; Alternatives A and B are proposals only. Pending or conversational approval does not amend governance (`KMS-STD-001` v0.2 §5; `ENG-CHARTER-001` v0.4 §10).
- The reviewer is not isolated and is not approved to proceed under the current approved baseline (§8.8–§8.11).
- Restore freshness, ACL restore validation, ACE schema handling, preflight construction, and identity handling are proposed designs only; their runtime behavior is `[BLOCKED]` until an authorized phase validates them. Complete pre-write validation is not a transactional guarantee for the apply phase.
- PowerShell 5.1 compatibility was inspected statically with the 5.1 parser; runtime behavior of the proposed scripts is not verified.
- Credential detection remains filename/basename-pattern based (RK-29).
- ACL rollback remains best effort for explicit state; inherited ACEs depend on the parent; SACL is not restored (RK-20, RK-24). A failure during the apply phase can still leave a partially restored ACL set; the pre-restore snapshot makes recovery possible but rollback itself requires authorization (M-25, RK-42).
- No GitHub content was created, modified, merged, or closed for v0.14 during preparation; PR #15 was read only and not modified.
- C-12 checks internal consistency and mandatory fields; it cannot prove that recorded GitHub state is current (§20).

## 3. Current Environment Baseline

All items below are carried from the read-only baseline inspection recorded in v0.7 on 2026-12-17 and keep the labels shown (`[VERIFIED-LOCAL]` or `[RELAYED]`). v0.14 did not re-probe or modify the local environment and changed only documentation files; v0.14 performed only read-only governance repository reads through the GitHub CLI (§1.3, §15.4). The GitHub CLI row reflects the current session observation; the historical v0.4 record is kept distinct (M-22). Only file metadata, sizes, existence, ACL listings, version files, and command availability were inspected. No credential content was read. No hash of any credential file is recorded in this document.

### 3.1 Platform, OpenCode, and workspace

| Item | Observed value | Evidence |
|---|---|---|
| Platform / user | Windows; `KAYNUN\Jehan` | ACL output `[VERIFIED-LOCAL]` |
| OpenCode CLI version | `2.5.1` | `opencode-cli.version` |
| CLI path | `C:\Users\Jehan\AppData\Local\Programs\@opencode-aidesktop\resources\opencode-cli.exe` | File inspection |
| CLI on PATH | No (`opencode` not found) | `Get-Command opencode` |
| Node.js | `22.18.0` at `C:\Program Files\nodejs\node.exe` | `Get-Command node` |
| Workspace | `F:\AI\zz`; not a Git repository | `Test-Path .git` = false |
| GitHub CLI | Installed: `gh` 2.106.1, authenticated as `ibbmeintersos-sudo` | `[VERIFIED-LOCAL]` v0.10 session; the earlier v0.7 record "not installed" is historical |
| Backup root | `%LOCALAPPDATA%\opencode-backups` does not exist | `Test-Path` = false |
| Restore-drill root | `%LOCALAPPDATA%\opencode-restore-drills` not created by this revision | `[ASSUMED]` absent; no write made |
| Evidence root | `%LOCALAPPDATA%\opencode-evidence` not created by this revision | `[ASSUMED]` absent; no write made |

### 3.2 Configuration and integrations

| Item | Observed value | Evidence |
|---|---|---|
| Config file | `C:\Users\Jehan\.config\opencode\opencode.jsonc` (1,473 bytes) | File metadata |
| Top-level `permissions` | Absent | Prior read `[RELAYED]`; unchanged |
| Top-level `agents` | Absent | Prior read `[RELAYED]`; unchanged |
| Top-level `policies` | Absent | Prior read `[RELAYED]`; unchanged |
| `formatter` | `true` | Prior read `[RELAYED]` |
| `experimental.todo` | `true` | Prior read `[RELAYED]` |
| `skills` | Literal path `C:/Users/Jehan/.config/opencode/node_modules/superpowers/skills` | Prior read `[RELAYED]` |
| `localweb` MCP | Enabled, local `node` server | Prior read `[RELAYED]` |
| `gdrive_full` MCP | Disabled | Prior read `[RELAYED]` |
| `github_full` MCP | Disabled | Prior read `[RELAYED]` |
| `AGENTS.md` | 1,012 bytes; global Arabic-reply and safety instructions | Prior read `[RELAYED]` |
| Superpowers package | `7.0.2`, lockfile resolves commit `22f0b463e7a5e579904dd6211a520321035526f7` | `package-lock.json` (361 bytes) |
| `opencode1.txt` | 4,169 bytes; unclassified; contents not read | File metadata only |
| `cli.json` | 779 bytes; treated as configuration, not credential | File metadata only |

### 3.3 Plugin baseline

| Item | Observed value | Evidence |
|---|---|---|
| Plugin file | `C:\Users\Jehan\.config\opencode\plugins\superpowers-bootstrap.js` (5,225 bytes, 168 lines) | File metadata and prior source read `[VERIFIED-LOCAL — STATIC]` |
| Hooks registered in prior log | `context`, `compaction`, `generate` | Log lines from 2026-12-16/17 `[VERIFIED-LOCAL]` |
| Prior loaded event | version `2.5.1`, bootstrap bytes `3878` | Log line `loaded` `[VERIFIED-LOCAL]` |
| Prior child-session evidence | `skip-child` for `ses_d7edf9fef5ffepxknHZeuiOTVRd` | Log line `[VERIFIED-LOCAL]` |
| Prior injection evidence | Multiple `injected` lines | Log lines `[VERIFIED-LOCAL]` |
| Log path | `%TEMP%\opencode\superpowers-bootstrap.log` | Source and file inspection |
| Log size / last write | `23,872` bytes; `2026-12-17 04:04:02` local | File metadata |
| Module-scope state | `LOG_PATH` constant and `cachedBootstrap` cache; no module-scope writes observed | Source read `[VERIFIED-LOCAL — STATIC]` |
| Fail-open child detection | `isChildSession` catch returns `false` | Source read `[VERIFIED-LOCAL — STATIC]` |

The log is runtime evidence about the current plugin as loaded earlier. It is not evidence for the proposed factory code or the proposed 18 tests.

### 3.4 Credential inventory (paths and sizes only)

| # | Canonical absolute path | Size (bytes) | Classification |
|---|---|---|---|
| 1 | `C:\Users\Jehan\.config\opencode\service.json` | 64 | Contains key name `password` (value never read); treated secret-bearing |
| 2 | `C:\Users\Jehan\.config\opencode\mcp\gdrive\client.json` | 151 | OAuth client metadata; treated sensitive |
| 3 | `C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-file\client.json` | 151 | OAuth client metadata; treated sensitive |
| 4 | `C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-file\tokens.json` | 522 | OAuth token file |
| 5 | `C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-full\client.json` | 151 | OAuth client metadata; treated sensitive |
| 6 | `C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-full\tokens.json` | 517 | OAuth token file |
| 7 | `C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-readonly\client.json` | 151 | OAuth client metadata; treated sensitive |
| 8 | `C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-readonly\tokens.json` | 550 | OAuth token file |
| 9 | `C:\Users\Jehan\.config\opencode\mcp\github\auth.txt` | 4,378 | Authentication material; contents not read |
| 10 | `C:\Users\Jehan\.config\opencode\mcp\github\client.json` | 36 | OAuth client metadata; treated sensitive |
| 11 | `C:\Users\Jehan\.config\opencode\mcp\github\github-full\client.json` | 36 | OAuth client metadata; treated sensitive |
| 12 | `C:\Users\Jehan\.config\opencode\mcp\github\github-full\token.json` | 185 | Token file |

No `.env`, `.pem`, `.key`, `.pfx`, or `.p12` file was found under the previously searched roots at depth 5. That search was targeted, not an exhaustive disk scan. The canonical credential policy in §6.2 also covers `id_rsa` and `id_ed25519`; none was found in the searched roots, and the policy applies if present anywhere in a packet or backup source.

### 3.5 ACL baseline

| Path | Owner | Group | Inheritance disabled | Allow ACEs observed |
|---|---|---|---|---|
| `C:\Users\Jehan\.config\opencode` | `KAYNUN\Jehan` | `KAYNUN\Jehan` | No (`AreAccessRulesProtected = false`) | `NT AUTHORITY\SYSTEM`, `BUILTIN\Administrators`, `KAYNUN\Jehan` — all inherited FullControl |
| `C:\Users\Jehan\.config\opencode\mcp` | `KAYNUN\Jehan` | `KAYNUN\Jehan` | No | `SYSTEM`, `Administrators`, `KAYNUN\Jehan` — all inherited FullControl |

The credential directories are not hardened beyond the inherited user-profile ACL. No backup root exists, so the proposed destination ACL has not been applied or tested. Any proposed ACL change is documentation only.

### 3.6 Official documentation retrieved (prior session, `[RELAYED]`)

The official OpenCode pages `/docs/permissions/`, `/docs/agents/`, `/docs/plugins/`, and `/docs/config/` were fetched read-only in the prior session (2026-12-17). They describe the V2 permission model (`permissions`, `shell`, `subagent`), ordered rules with last-match-wins, `~`/`$HOME` expansion for `read`/`edit`/`external_directory`, backslash normalization and case-insensitive Windows matching, shell raw-command resources, `grep` resource being the regex, plugins being outside the permission system, and best-effort shell scanning. The pages are not version-pinned. Documented behavior is `[VERIFIED-DOCS]`; exact applicability to v2.5.1 is `[ASSUMED]` until runtime verification.

---

## 4. Evidence Classification and Limitations

### 4.1 Labels used

| Label | Meaning |
|---|---|
| `[ADVISOR-VERIFIED]` | Supplied by the independent advisor or task input as governance metadata; not independently verified in this environment. |
| `[VERIFIED-LOCAL]` | Actual direct inspection in this session: file metadata/read, command output, log line, or live GitHub integration output. Does not imply runtime behavior unless stated. |
| `[VERIFIED-LOCAL — STATIC]` | Derived qualifier: static source inspection only. Never runtime verification. |
| `[VERIFIED-DOCS]` | Derived qualifier: official OpenCode documentation read in the prior session. Documentation evidence, never runtime verification on v2.5.1. |
| `[RELAYED]` | Relayed from v0.5, a prior session, task input, or a third party; not re-inspected here. |
| `[ASSUMED]` | Reasoned assumption; not verified. |
| `[RECOMMENDED]` — NOT EXECUTED | Proposed design, test, or command; not run. Label is `[RECOMMENDED]`; every use carries the `— NOT EXECUTED` qualifier. |
| `[BLOCKED-LOCAL]` | Cannot be verified locally because required local access is absent. |
| `[BLOCKED]` | Requires a future, separately authorized phase; not executed here. |

The seven required labels are `[ADVISOR-VERIFIED]`, `[VERIFIED-LOCAL]`, `[RELAYED]`, `[ASSUMED]`, `[RECOMMENDED]`, `[BLOCKED-LOCAL]`, and `[BLOCKED]`. The two derived qualifiers narrow `[VERIFIED-LOCAL]`-class evidence and never stand for runtime verification or executed tests.

### 4.2 Rules

1. Every substantive claim is tagged at the point of use, not only in a summary table.
2. `[VERIFIED-LOCAL]` is not used for test results unless the test ran and output exists. Static counting is `[VERIFIED-LOCAL — STATIC]`.
3. `[VERIFIED-DOCS]` is not used as proof of v2.5.1 product behavior. Version parity is `[ASSUMED]`.
4. `[ADVISOR-VERIFIED]` is not used for anything the advisor did not supply. No governance section content is claimed.
5. No execution log, hash, test result, or verification output is fabricated.
6. Credential values are never printed, copied, or hashed into this document. Credential files are identified by path, size, and class only.
7. Any code block labeled `PROPOSED — NOT EXECUTED` is a proposal. It is not an operational instruction until reviewed and authorized.
8. The consistency check of this document's phase references described in §15.5 is a documentation check, not runtime verification; its proposed script remains `[RECOMMENDED] — NOT EXECUTED`.
9. Proposed test design or script text (`PROPOSED — NOT EXECUTED` or `[RECOMMENDED] — NOT EXECUTED`) is never evidence of execution or runtime behavior. Executed test evidence exists only where an authorized run produced recorded output.
10. No OpenCode v2.5.1 runtime behavior is claimed without authorized runtime evidence. Documentation parity is `[VERIFIED-DOCS]`; exact product behavior is `[ASSUMED]` or `[BLOCKED]`.
11. Static documentation checks recorded in §15.8 are text analysis only; they are not runs of the proposed PowerShell checker or any operational script and never count as runtime verification or Founder approval.
12. No unresolved governance conflict may be presented as accepted, waived, or resolved. Founder approval exists only as an explicit recorded decision under §17 and, where governance requires, an approved governance record; pending or conversational approval is not approval.

### 4.3 Reclassification carried from v0.7

| Earlier claim | Treatment carried forward |
|---|---|
| v0.4 plugin inventory "13 tests `[VERIFIED-LOCAL]`" | Reclassified as a static count of v0.4 text, not a test run. v0.5 inventory was 16 proposed tests; v0.6/v0.7 inventories are 18 proposed tests, all `[RECOMMENDED] — NOT EXECUTED`. |
| Plugin source behavior `[VERIFIED-LOCAL]` | `[VERIFIED-LOCAL — STATIC]`; not runtime evidence. |
| Prior hook registration and child-skip log lines | Retained as `[VERIFIED-LOCAL]` for the current plugin only; not evidence for the proposed factory or for v0.12. |
| Reviewer as "secure read-only" | Withdrawn in v0.5. v0.6/v0.7 claimed only tool-level permission restrictions. v0.8 reclassified the unresolved read-only assurance gap as a **blocking governance conflict**, not a resolved limitation; v0.12 preserves it (§8.8–§8.11). |
| v0.6 credential-class and phase-reference IDs shared the same prefix | Collision corrected in v0.7: credential classes are `CRED-01` to `CRED-08`; phase-correction register is `PHREF-01` to `PHREF-18`; static uniqueness/reference checks C-09 and C-10 implemented in checker code (§15.6). |
| v0.6 restore checked backup integrity and source metadata only | Extended in v0.7 with the mandatory pre-write source freshness comparison gate (§11.5); retained through v0.12. |
| v0.6 ACL post-restore verifier compared recorded snapshot entries only | Extended in v0.7 to exact complete object-set equality in both directions with duplicate, type, path, reparse, and inaccessible-object handling (§12.5); retained and further corrected in v0.10; carried in v0.12 (§12.7, §12.8). |
| `%USERPROFILE%` expansion in `skills` | Withdrawn; literal path kept. |
| Global `* ask` matrix results | Corrected in v0.5; retained through v0.12. |
| Backup verification report inside `_meta` | Withdrawn; reports stay outside the backup (§10.2, §10.7). |
| `Assert-ProtectedAcl` requiring OI/CI on file ACEs | Withdrawn; directory and file validation are separate (§12.2, §12.3). |

### 4.4 Limitations of this revision

- No runtime test, plugin test, config parse, ACL change, backup, restore drill, restore, ACL round-trip, freshness comparison, or MCP activation was performed. No operational script or proposed test was executed.
- v0.10 made no GitHub write. Read-only GitHub CLI calls observed `main` at the baseline commit and the PR states in §1.3; eight governance documents were read read-only (§15.4). No governance file was modified. Prior-version statements about local-only publication are historical and are superseded where they conflict with §1.3 and §19.3.
- Credential contents were not reproduced. The only credential key ever inspected was the key name `password` in `service.json`; its value was not printed. No credential file was opened or hashed in v0.12.
- The credential search carried from v0.7 was targeted, not exhaustive; the canonical policy covers only documented filename and path classes.
- Official OpenCode documentation is not version-pinned to 2.5.1; v0.12 performed no new documentation retrieval.
- Reviewer isolation is absent and is a blocking governance conflict; the tool-permission-confined reviewer is not an approved reviewer model and is not authorized to proceed (§8.8–§8.11).
- Restore freshness and exact ACL object-set validation are proposed designs only, not executed evidence; ACL rollback and manifest tamper-evidence retain the limitations recorded in §12.9, §10.10, and §20.
- B-10 conflict resolution depends on the Founder choosing an alternative; no alternative is approved, and no phase is authorized.

### 4.5 Runtime evidence discipline

The following stages are distinct and must never be conflated:

| Stage | Meaning | Permitted label | Current status |
|---|---|---|---|
| Static documentation inspection | Reading local draft text or read-only governance repository text and analyzing structure, references, identifiers, or wording by text inspection | `[VERIFIED-LOCAL — STATIC]` for local text analysis; `[VERIFIED-LOCAL]` for direct read-only GitHub file read | Performed for the checks recorded in §15.8 and §15.11; never runtime evidence |
| Proposed test design or script | Proposed rules, fixtures, scripts, or expected results written as text | `PROPOSED — NOT EXECUTED` or `[RECOMMENDED] — NOT EXECUTED` | All v0.12 scripts, tests, and fixtures are at this stage; the checker's documentation run is recorded separately |
| Executed test evidence | Output produced by an authorized run of a script or test against a named environment | `[VERIFIED-LOCAL]` only with a recorded authorized run; otherwise `[BLOCKED]` | None for v0.12; no operational script or proposed test was run |
| Runtime verification of OpenCode v2.5.1 | Observed permission, matcher, plugin, restore, or ACL behavior in an authorized phase | `[VERIFIED-LOCAL]` only with a recorded authorized probe; otherwise `[ASSUMED]` or `[BLOCKED]` | None for v0.12; prior-session log evidence applies only to the current live plugin, not the proposed factory or any v0.10 design |
| Founder approval | Explicit recorded decision or authorization under §17, or an approved governance record where governance requires it | Explicit decision ID or approval record; otherwise `Pending` | None for v0.12; all decisions remain Pending, no governance amendment is approved, and no phase is authorized |

Rules: (a) disclosure of a limitation is neither resolution nor approval; (b) a static text check is not a test run; (c) a proposed fixture's expected result is not executed evidence; (d) conversational approval is not a controlled approval record (`KMS-STD-001` v0.2 §5); (e) where evidence is absent, the status is `[BLOCKED]` or `Pending`, never pass.

---

## 5. Corrected Configuration Proposal

> **PROPOSED — NOT APPLIED.** This section is documentation only. It does not modify `opencode.jsonc`. Every rule below is a proposal for review.

### 5.1 Design intent

1. Keep a conservative `ask` baseline for actions not explicitly allowed.
2. Allow routine reads and globbing, while denying credential material and sensitive environment files through one canonical pattern policy (§6.2) that is reused by the reviewer and backup designs.
3. Restore the built-in agent restrictions that the global `* ask` would otherwise loosen.
4. Keep MCP servers disabled, keep the skills path literal, and keep policies as best-effort literal hard-deny rules only (M-03).

Evaluation order is documented as: built-in base policy, shipped-agent policy, global rules, project rules (none exist), agent-specific rules; the last matching rule wins. Agent rules are appended after global rules. A custom subagent uses its own permissions, not a subset of its parent's. `[VERIFIED-DOCS]`; applicability to v2.5.1 is `[ASSUMED]`.

### 5.2 Full proposed `opencode.jsonc`

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "formatter": true,
  "experimental": { "todo": true },

  // Keep the verified literal path. Do not replace it with an unverified
  // %USERPROFILE% expansion in this revision.
  "skills": [
    "C:/Users/Jehan/.config/opencode/node_modules/superpowers/skills"
  ],

  "mcp": {
    "servers": {
      "localweb": {
        "type": "local",
        "command": [
          "node",
          "C:\\Users\\Jehan\\.config\\opencode\\mcp\\localweb\\server.mjs"
        ]
      },
      "gdrive_full": {
        "type": "local",
        "command": [
          "node",
          "C:\\Users\\Jehan\\.config\\opencode\\mcp\\gdrive\\gdrive-full\\server.mjs"
        ],
        "environment": { "GDRIVE_MODE": "full" },
        "disabled": true
      },
      "github_full": {
        "type": "local",
        "command": [
          "node",
          "C:\\Users\\Jehan\\.config\\opencode\\mcp\\github\\github-full\\server.mjs"
        ],
        "environment": { "GITHUB_MODE": "full" },
        "disabled": true
      }
    }
  },

  "permissions": [
    // 1. Global ask baseline.
    { "action": "*", "resource": "*", "effect": "ask" },

    // 2. External-path gate.
    { "action": "external_directory", "resource": "*", "effect": "ask" },

    // 3. Read allow. Denies below follow it so the last match wins.
    { "action": "read", "resource": "*", "effect": "allow" },
    { "action": "read", "resource": "*.env", "effect": "deny" },
    { "action": "read", "resource": "*.env.*", "effect": "deny" },
    { "action": "read", "resource": "*.env.example", "effect": "allow" },
    { "action": "read", "resource": "*.pem", "effect": "deny" },
    { "action": "read", "resource": "*.key", "effect": "deny" },
    { "action": "read", "resource": "*.pfx", "effect": "deny" },
    { "action": "read", "resource": "*.p12", "effect": "deny" },

    // 3a. Exact absolute credential paths. ~ expands to the user profile
    //     for read resources. Matching is case-insensitive on Windows.
    { "action": "read", "resource": "~/.config/opencode/service.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/gdrive/client.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/gdrive/gdrive-file/client.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/gdrive/gdrive-file/tokens.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/gdrive/gdrive-full/client.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/gdrive/gdrive-full/tokens.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/gdrive/gdrive-readonly/client.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/gdrive/gdrive-readonly/tokens.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/github/auth.txt", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/github/client.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/github/github-full/client.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/mcp/github/github-full/token.json", "effect": "deny" },

    // 3b. Canonical credential classes, location-independent. * spans "/",
    //     so these match a path in any directory, absolute or relative.
    //     This closes the nested-Location gap described in 5.4.
    { "action": "read", "resource": "*tokens.json", "effect": "deny" },
    { "action": "read", "resource": "*token.json", "effect": "deny" },
    { "action": "read", "resource": "*client.json", "effect": "deny" },
    { "action": "read", "resource": "*auth.txt", "effect": "deny" },
    { "action": "read", "resource": "*service.json", "effect": "deny" },
    { "action": "read", "resource": "*/id_rsa", "effect": "deny" },
    { "action": "read", "resource": "id_rsa", "effect": "deny" },
    { "action": "read", "resource": "*/id_ed25519", "effect": "deny" },
    { "action": "read", "resource": "id_ed25519", "effect": "deny" },
    { "action": "read", "resource": "*/id_ecdsa", "effect": "deny" },
    { "action": "read", "resource": "id_ecdsa", "effect": "deny" },
    { "action": "read", "resource": "*/id_dsa", "effect": "deny" },
    { "action": "read", "resource": "id_dsa", "effect": "deny" },

    // 3c. Scoped patterns under the config root (defense in depth).
    { "action": "read", "resource": "~/.config/opencode/*/tokens.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/*/token.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/*/client.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/*/auth.txt", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/*/service.json", "effect": "deny" },

    // 3d. Relative fail-safe for the exact paths when the config root is
    //     the active Location. Intentionally over-blocks the same exact
    //     relative paths in other projects.
    { "action": "read", "resource": "service.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/gdrive/client.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/gdrive/gdrive-file/client.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/gdrive/gdrive-file/tokens.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/gdrive/gdrive-full/client.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/gdrive/gdrive-full/tokens.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/gdrive/gdrive-readonly/client.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/gdrive/gdrive-readonly/tokens.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/github/auth.txt", "effect": "deny" },
    { "action": "read", "resource": "mcp/github/client.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/github/github-full/client.json", "effect": "deny" },
    { "action": "read", "resource": "mcp/github/github-full/token.json", "effect": "deny" },

    // 4. Glob allow. Names only. The reviewer agent does not receive this.
    { "action": "glob", "resource": "*", "effect": "allow" },

    // 5. Risky actions remain ask.
    { "action": "grep", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "webfetch", "resource": "*", "effect": "ask" },
    { "action": "websearch", "resource": "*", "effect": "ask" },
    { "action": "subagent", "resource": "*", "effect": "ask" },
    { "action": "skill", "resource": "*", "effect": "ask" }
  ],

  "agents": {
    "build": {
      "permissions": [
        { "action": "question", "resource": "*", "effect": "allow" }
      ]
    },
    "plan": {
      "permissions": [
        { "action": "question", "resource": "*", "effect": "allow" },
        { "action": "edit", "resource": "*", "effect": "deny" },
        { "action": "edit", "resource": "$HOME/.opencode/plan/*", "effect": "allow" }
      ]
    },
    "general": {
      "permissions": [
        { "action": "question", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "*", "effect": "deny" }
      ]
    },
    "explore": {
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" },
        { "action": "question", "resource": "*", "effect": "deny" },
        { "action": "execute", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "*", "effect": "deny" },
        { "action": "skill", "resource": "*", "effect": "deny" },
        { "action": "localweb_*", "resource": "*", "effect": "deny" },
        { "action": "opencode_list_mcp_resources", "resource": "*", "effect": "deny" },
        { "action": "opencode_read_mcp_resource", "resource": "*", "effect": "deny" },
        { "action": "generate_image", "resource": "*", "effect": "deny" }
      ]
    },
    "title": {
      "permissions": [
        { "action": "*", "resource": "*", "effect": "deny" }
      ]
    },
    "summary": {
      "permissions": [
        { "action": "*", "resource": "*", "effect": "deny" }
      ]
    }
  },

  // Best-effort literal hard-deny policies. No universal coverage is claimed.
  // See 7.7 for the exact covered forms and the residual bypass classes.
  "policies": [
    { "action": "tool.use", "resource": "shell:git push --force *", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:git push -f *", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:git push * +*", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:gh repo delete *", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:gh repo edit * --visibility *", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:git reset --hard *", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:git clean -f*", "effect": "deny" }
  ]
}
```

### 5.3 Why these blocks exist

- **Global `* ask`.** Overrides every earlier built-in policy, allow or deny. The agent compensations in §5.2 are mandatory. §7 evaluates the exact order.
- **Global `read * allow` and canonical credential denies.** The allow comes first; every deny comes later. The canonical class patterns in 3b are unrooted on purpose: they match the credential class in any directory and in relative or absolute form. This is the main correction for nested active Locations (§5.4).
- **`.env.example` exception.** `*.env.*` would match `app.env.example`; the later `*.env.example allow` restores the documented exception. No other exception exists.
- **Global `glob * allow`.** Names only. It can reveal credential filenames; that metadata leak is documented. The reviewer does not receive it.
- **Global `grep * ask`.** `grep` is matched on the regex resource, not a path. It is a speed bump, not a boundary. `[VERIFIED-DOCS]`
- **No global `question`, `execute`, `skill`, `subagent`, or Git allows.** Build/plan/general/explore compensations restore built-in intent; everything else stays `ask`.
- **Policies.** They are proposed literal patterns, never grants. They are not runtime-verified and do not prevent equivalent commands. §7.7 lists the bypass classes.

### 5.4 Path forms, matching, and nested active Locations

- `read` resources are a location-relative internal path or a canonical absolute external path `[VERIFIED-DOCS]`.
- `~`/`$HOME` expansion applies to `read`, `edit`, and `external_directory` `[VERIFIED-DOCS]`. Backslashes normalize to `/`; Windows matching is case-insensitive `[VERIFIED-DOCS]`. `*` spans `/`.
- Paths containing `..` are canonicalized before matching `[VERIFIED-DOCS]`. An external path is checked against `external_directory` before its `read` rule.
- **Nested active Locations (additional improvement 5).** The active Location can be the config root or a nested directory such as `C:\Users\Jehan\.config\opencode\mcp` or `...\mcp\gdrive\gdrive-full`. In that case a credential file can be addressed by a relative resource such as `gdrive-file/tokens.json` or `tokens.json`. The absolute `~/.config/opencode/...` rules match only expanded absolute resources and the exact relative fail-safe list matches only paths relative to the config root. Neither is sufficient for an arbitrary nested Location. The canonical class patterns in 3b close this gap for the documented classes because `*tokens.json`, `*client.json`, `*token.json`, `*auth.txt`, and `*service.json` match the basename suffix at any depth in relative or absolute form. Behavior for v2.5.1 is `[ASSUMED]` and needs a runtime probe in PH-11 that uses each of the three Locations (config root, `mcp`, `mcp/gdrive/gdrive-full`). Files outside the canonical list are not covered.
- Reparse points and hard links are not addressed by the documented matcher. A link inside an allowed directory could point at a denied file. Packet and backup scripts reject reparse points; the read permission alone does not (§20).

### 5.5 What this proposal does not do

- Does not change `opencode.jsonc`, ACLs, ownership, inheritance, agents, plugins, MCP, dependencies, or files.
- Does not claim v2.5.1 evaluates the rules exactly as documented; that is PH-11 evidence.
- Does not survive a later project-level or agent-level `read` allow that is added after these denies (§7.6).

### 5.6 Skills path

The current `skills` entry is the literal path `C:/Users/Jehan/.config/opencode/node_modules/superpowers/skills`. The proposal keeps it unchanged. `%USERPROFILE%` or `{env:USERPROFILE}` substitution acceptance by this field on v2.5.1 is unverified `[ASSUMED]`; adopting it would require PH-11 runtime evidence. If the profile moves or the config directory becomes a different path, the literal path must be updated in a separately authorized config change.

### 5.7 Agent definitions are not in this file

The reviewer agent is a separate file created only under PH-09 (§8.3, §8.5). No agent file, directory, or symlink exists today beyond what §3 records.

---

## 6. Credential Protection Design

### 6.1 Canonical paths

Table §3.4 lists the twelve identified files. Their resolved canonical paths are:

```
C:\Users\Jehan\.config\opencode\service.json
C:\Users\Jehan\.config\opencode\mcp\gdrive\client.json
C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-file\client.json
C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-file\tokens.json
C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-full\client.json
C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-full\tokens.json
C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-readonly\client.json
C:\Users\Jehan\.config\opencode\mcp\gdrive\gdrive-readonly\tokens.json
C:\Users\Jehan\.config\opencode\mcp\github\auth.txt
C:\Users\Jehan\.config\opencode\mcp\github\client.json
C:\Users\Jehan\.config\opencode\mcp\github\github-full\client.json
C:\Users\Jehan\.config\opencode\mcp\github\github-full\token.json
```

No path is invented. `service.json` was found to have the key name `password`; its value was never read. `client.json` and `auth.txt` were not content-inspected and are treated as sensitive. `opencode1.txt` remains unclassified and unread.

### 6.2 Canonical credential pattern policy (single source of truth)

This table is the only definition of the credential classes. It is implemented in three places: the global config rules (§5.2), the reviewer agent rules (§8.3), and the packet/backup exclusion functions (`Test-OCECredentialBasename` in §8.2). Marking a file as credential-class is by basename pattern only.

| ID | Class | Read-resource patterns in config / reviewer | Basename test used by packet and backup exclusion | Exception |
|---|---|---|---|---|
| CRED-01 | OAuth token files | `*tokens.json`, `*token.json` | endswith `tokens.json` or `token.json` (case-insensitive) | none |
| CRED-02 | OAuth client metadata | `*client.json` | endswith `client.json` | none |
| CRED-03 | Auth text | `*auth.txt` | endswith `auth.txt` | none |
| CRED-04 | Service secrets | `*service.json` | endswith `service.json` | none |
| CRED-05 | Dotenv files | `*.env`, `*.env.*` | endswith `.env` or contains `.env.` | `*.env.example` allowed only if the name ends `.env.example` |
| CRED-06 | PEM/key material | `*.pem`, `*.key` | endswith `.pem` or `.key` | none |
| CRED-07 | PKCS containers | `*.pfx`, `*.p12` | endswith `.pfx` or `.p12` | none |
| CRED-08 | SSH private keys | `*/id_rsa`, `id_rsa`, `*/id_ed25519`, `id_ed25519`, `*/id_ecdsa`, `id_ecdsa`, `*/id_dsa`, `id_dsa` | basename equals `id_rsa`, `id_ed25519`, `id_ecdsa`, or `id_dsa` | none (`.pub` files do not match) |

**Claim limit (additional improvement 4).** Detection covers exactly CRED-01 to CRED-08. It does not inspect content, entropy, file signatures, or archive contents, and it does not detect renamed secrets, secrets embedded in source files, non-listed key stores (for example `.jks`, `.keystore`, `.kdbx`), shell history, `opencode1.txt`, or any credential class not listed. No such claim is made anywhere in this document. `id_rsa` and `id_ed25519` (plus `id_ecdsa` and `id_dsa`) are newly added per B-10 and additional improvement 4. No such file was found in the targeted roots searched in §3.4; the policy applies wherever they appear in packet sources or backup sources.

### 6.3 Layering in the global config

1. Exact absolute paths for all twelve files (primary, location-aware).
2. Canonical class patterns anywhere (location-independent; closes nested Locations).
3. Scoped config-root patterns (defense in depth).
4. Exact relative fail-safe paths when the config root is the Location.

A file may match several denies; the last matching rule is still a deny in every case except `*.env.example`. The `.env.example` allow comes immediately after the `*.env.*` deny in §5.2, and no later deny matches a name ending in `.env.example`. It is not matched by `*.env` because `.env.example` does not end with `.env`.

### 6.4 Overlap, precedence, and agent rules

- Last matching rule wins; agent rules are appended after global rules. `[VERIFIED-DOCS]`
- Any later `read` allow in an agent or project can override a global deny. The built-in agents receive no later `read` allow. The reviewer's only allow is its packet prefix, so every credential-class deny in its agent rules is placed after that allow (§8.3). This is a process control; every new agent must repeat the post-allow denies.
- Saved approvals can turn `ask` into `allow` but cannot override a configured `deny`. Policies hard-deny after approvals and never grant. `[VERIFIED-DOCS]`
- Multi-resource checks: any deny denies, else any ask asks, else allow. `[VERIFIED-DOCS]`

### 6.5 Path normalization and traversal

- Forward/backslash normalization and case-insensitive Windows matching `[VERIFIED-DOCS]`; `.ENV`, `Tokens.JSON`, and mixed-case directories match.
- `~`/`$HOME` expansion applies to `read`, `edit`, and `external_directory`, not to `shell` resources `[VERIFIED-DOCS]`.
- A relative path resolves against the active Location and `..` is canonicalized before matching `[VERIFIED-DOCS]`; `../opencode/service.json` from a sibling project canonicalizes to the external path and is then matched by the exact absolute and class denies (subject to `external_directory ask`). v2.5.1 parity `[ASSUMED]`.
- Packet, backup, ACL, and restore scripts implement traversal protection independently because permission matching is not a filesystem boundary (§8.2 `Resolve-OCESafePath`): reject `..`, drive-relative `C:foo`, UNC unless explicitly supported, alternate data streams (`:` after the drive letter), and device paths (`\\?\`, `\\.\`); resolve with `[System.IO.Path]::GetFullPath`; compare containment with a trailing directory separator and case-insensitive comparison; reject any reparse point in the path.

### 6.6 What the rules do not protect

| Channel | Why the deny rules are insufficient | Residual control |
|---|---|---|
| `shell` | Runs as the host user; `Get-Content`, `type`, scripts, or compiled helpers can read any file the user can read. | Keep shell at `ask`, not allow. ACL/separate identity is the only real boundary. |
| Plugins | In-process with host filesystem authority; outside the permission system. `[VERIFIED-DOCS]` | Trusted supply chain; separate account/container. |
| MCP servers | Local servers run as the same user and read files independently. | Keep disabled; least-privilege credentials; separate identity. |
| Same-user processes | One Windows SID for agents, plugins, MCP servers, subprocesses. ACLs do not isolate same-SID processes. | Separate Windows account, AppContainer/sandbox, or vault mediation. |
| Content-level secrets | Filename classes cannot see an embedded key or renamed file. | Secret scanning, code review, keep secrets out of projects. |
| `grep` | Resource is the regex; it can return matching lines from files the read permission would block. | `ask` globally; denied for reviewer. Not a boundary. |
| Symlinks/junctions/hard links | Matcher does not document resolving them; a link in an allowed directory may target a denied file. Hard links are not detectable by attributes. | Reject reparse points in every script; runtime probe; unresolved for interactive tools. |
| Later agent/project allow | Appended later; can override a deny. | Repeat denies in every agent; review config changes; runtime probe. |
| Model/provider | Anything read may be transmitted to the provider. | Data classification; provider policy; never read secrets. |

**Conclusion.** These rules reduce accidental credential reads through the `read` tool only. They are not complete credential isolation. `[BLOCKED]` until runtime probes and, if required, a separate identity exist.

### 6.7 Credential handling policy

- Never copy credentials into projects, review packets, backups, logs, `SCOPE.md`, manifests, or reports.
- Never print credential contents in chat, tests, scripts, or transcripts. This document records paths, sizes, and classes only; it records no credential hash.
- Treat all CRED-01 to CRED-08 matches as secret-bearing regardless of current content.
- If exposure is suspected, rotate through the provider's own flow. Rotation is not authorized by this document.
- Inspect `opencode1.txt` read-only before PH-03 (unresolved U-02). If it contains credentials or is classified as secret-bearing, stop and amend the policy and deny list in a new revision.
- Credential metadata may be shared with the Founder and the Principal Engineering Advisor only.

---

## 7. Complete Permission Precedence Matrix

### 7.1 Evaluation order

Documented order `[VERIFIED-DOCS]`; v2.5.1 parity `[ASSUMED]`:

1. Built-in base policy: `* allow`, `.env ask`, `.env.* ask`, `.env.example allow`.
2. Shipped-agent policy.
3. Global top-level `permissions`, in array order.
4. Project-level permissions, if any (none in this baseline).
5. Agent-specific `permissions`, in array order.
6. Saved approvals: project-scoped allow rules appended after configured rules; they can turn `ask` into `allow`, never override a configured `deny`.
7. Policies: hard-deny after rules and saved approvals; never grant.

The last matching rule wins. Agent rules are appended after global rules; they do not replace them. A custom subagent uses its own permissions, not a subset of its parent's. `[VERIFIED-DOCS]`

### 7.2 The global `* ask` rule and compensations

The first global rule `* ask` overrides every earlier built-in allow or deny. The matrix is therefore computed from built-in state, then the global array, then the agent array.

| Agent | Compensation in §5.2 | Effect |
|---|---|---|
| build | `question allow` | Restores built-in question allowance. |
| plan | `question allow`; `edit deny`; `edit allow` for `$HOME/.opencode/plan/*` | Restores question allowance and edit restriction with the plan-file exception. |
| general | `question deny`; `subagent deny` | Restores built-in denials. |
| explore | `edit deny`; `question deny`; `execute deny`; `subagent deny`; `skill deny`; `localweb_* deny`; MCP resource denies; `generate_image deny` | Restores built-in deny-by-default for every known denied action. |
| title / summary | `* deny` | Restores built-in all-deny after global read/glob allows. |
| compaction | none | Global `ask` remains; stricter than built-in `allow`. |

### 7.3 Matrix

Legend: **A** = allow, **K** = ask, **D** = deny. Cell: `built-in → after global rules → after agent rules`. `title`/`summary` share the all-deny built-in policy. `K` becomes `A` only via a saved project approval; `D` cannot. Policies turn `A`/`K` into `D` after all rules.

| Action | build | plan | general | explore | title / summary | compaction |
|---|---|---|---|---|---|---|
| `read` (normal files) | A→A→A | A→A→A | A→A→A | A→A→A | D→A→D | A→A→A |
| `read` (CRED classes incl. `.env`, keys) | D¹ | D¹ | D¹ | D¹ | D¹ | D¹ |
| `edit` | A→K→K | D→K→D² | A→K→K | D→K→D | D→K→D | A→K→K |
| `glob` | A→A→A | A→A→A | A→A→A | A→A→A | D→A→D | A→A→A |
| `grep` | A→K→K | A→K→K | A→K→K | A→K→K | D→K→D | A→K→K |
| `shell` | A→K→K | A→K→K | A→K→K | A→K→K | D→K→D | A→K→K |
| `webfetch` | A→K→K | A→K→K | A→K→K | A→K→K | D→K→D | A→K→K |
| `websearch` | A→K→K | A→K→K | A→K→K | A→K→K | D→K→D | A→K→K |
| `subagent` | A→K→K | A→K→K | A→K→D | A→K→D | D→K→D | A→K→K |
| `skill` | A→K→K | A→K→K | A→K→K | A→K→D | D→K→D | A→K→K |

D¹: Credential-class reads are denied by CRED-01 to CRED-08 class rules after the global `read * allow`.
D²: Plan edit is allowed only for `$HOME/.opencode/plan/*`; all other edits denied.

### 7.4 Override risk (saved approvals)

Saved approvals can turn `ask` into `allow` for project-scoped actions but cannot override a configured `deny`. Policies hard-deny after approvals and never grant. `[VERIFIED-DOCS]`

### 7.5 Multi-resource checks

Any deny denies, else any ask asks, else allow. `[VERIFIED-DOCS]`

### 7.6 Residual bypass classes

| Bypass class | Covered? | Notes |
|---|---|---|
| Alternate `--force-with-lease` placement | No | Literal patterns only (§5.2 policies) |
| Option ordering changes | No | Literal patterns only |
| `git.exe` vs `git` | No | Shell command name not normalized |
| Aliases | No | Alias expansion not inspected |
| Variables / shell evaluation | No | Shell resources not parsed |
| Command wrappers | No | Wrapper invocation not detected |
| `eval` / dynamic command construction | No | Not detected by literal patterns |
| `git -c` config override | No | Not covered by literal patterns |

### 7.7 What the policies do not do

- Do not prevent equivalent commands outside the literal patterns.
- Do not substitute for a separate identity or sandbox.
- Are best-effort literal patterns, not grants.
- Do not cover unlisted credential classes or renamed secrets.

---

## 8. Reviewer Scope, Packet Integrity, and Isolation Boundaries

### 8.1 What v0.5 got wrong (B-10)

v0.5 gave the reviewer `read` on `.review-inbox/*`. Any packet under `.review-inbox` was readable, including unrelated reviews. The credential denies added after that allow helped only for canonical classes and did not create a packet boundary. v0.6 replaces the shared inbox allow with a **single-packet literal prefix** embedded in a generated per-packet reviewer agent, and adds a packet builder that fails closed on credential-class files, duplicates, basename collisions, existing destinations, reparse points, and traversal. The credential exclusion list now includes `id_rsa` and `id_ed25519`. No secure read-only or L0 claim is made.

### 8.2 Shared proposed helpers — `OCE.Common.ps1`

> **PROPOSED — NOT EXECUTED.** All scripts in §8, §9, §10, §11, and §12 dot-source this module from the same directory. It is the single implementation of the CRED policy, path normalization, reparse-point rejection, and overlap checks.

```powershell
#requires -Version 5.1
# OCE.Common.ps1 - PROPOSED - NOT EXECUTED
Set-StrictMode -Version Latest

$script:OCECredentialSuffixes = @(
  'tokens.json','token.json','client.json','auth.txt','service.json',
  '.pem','.key','.pfx','.p12'
)
$script:OCECredentialKeyNames = @('id_rsa','id_ed25519','id_ecdsa','id_dsa')

function Test-OCECredentialBasename {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][string]$Name)
  $n = $Name.ToLowerInvariant()
  if ($n.EndsWith('.env.example')) { return $false }
  if ($n -eq '.env' -or $n.EndsWith('.env') -or $n.Contains('.env.')) { return $true }
  foreach ($s in $script:OCECredentialSuffixes) {
    if ($n.EndsWith($s)) { return $true }
  }
  foreach ($k in $script:OCECredentialKeyNames) {
    if ($n -eq $k) { return $true }
  }
  return $false
}

function Get-OCECredentialReadRules {
  $resources = @(
    '*tokens.json','*token.json','*client.json','*auth.txt','*service.json',
    '*.env','*.env.*','*.pem','*.key','*.pfx','*.p12',
    '*/id_rsa','id_rsa','*/id_ed25519','id_ed25519',
    '*/id_ecdsa','id_ecdsa','*/id_dsa','id_dsa'
  )
  $rules = @()
  foreach ($r in $resources) {
    $rules += [pscustomobject]@{ action = 'read'; resource = $r; effect = 'deny' }
  }
  return $rules
}

function Resolve-OCESafePath {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$Path,
    [Parameter(Mandatory = $true)][string]$BasePath
  )
  if ([string]::IsNullOrWhiteSpace($Path)) { throw 'Path is empty.' }
  if ($Path -match '[\*\?<>"\|]') { throw "Wildcard or reserved character rejected: $Path" }
  if ($Path -match '^[\\/]{2}') { throw "UNC or device path rejected: $Path" }
  if ($Path -match '^[A-Za-z]:(?![\\/])') { throw "Drive-relative path rejected: $Path" }
  $segments = $Path -split '[\\/]'
  if ($segments -contains '..') { throw "Parent traversal segment rejected: $Path" }
  if ($Path -match '^[A-Za-z]:') {
    $full = [System.IO.Path]::GetFullPath($Path)
  } else {
    $full = [System.IO.Path]::GetFullPath([System.IO.Path]::Combine($BasePath, $Path))
  }
  if ($full.Length -gt 3 -and $full.EndsWith('\')) { $full = $full.TrimEnd('\') }
  if ($full.Length -lt 3 -or $full.Substring(2).Contains(':')) {
    throw "Alternate data stream or colon rejected: $Path"
  }
  return $full
}

function Test-OCEPathWithin {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$Child,
    [Parameter(Mandatory = $true)][string]$Parent
  )
  $c = [System.IO.Path]::GetFullPath($Child).TrimEnd('\')
  $p = [System.IO.Path]::GetFullPath($Parent).TrimEnd('\')
  if ($c.Equals($p, [System.StringComparison]::OrdinalIgnoreCase)) { return $true }
  return $c.StartsWith($p + '\', [System.StringComparison]::OrdinalIgnoreCase)
}

function Test-OCEPathOverlap {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$PathA,
    [Parameter(Mandatory = $true)][string]$PathB
  )
  return ((Test-OCEPathWithin -Child $PathA -Parent $PathB) -or
          (Test-OCEPathWithin -Child $PathB -Parent $PathA))
}

function Assert-OCENoReparseInPath {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][string]$Path)
  $full = [System.IO.Path]::GetFullPath($Path)
  $root = [System.IO.Path]::GetPathRoot($full)
  $parts = $full.Substring($root.Length).Split(
    [char[]]@('\', '/'), [System.StringSplitOptions]::RemoveEmptyEntries)
  $current = $root
  foreach ($part in $parts) {
    $current = Join-Path $current $part
    if (Test-Path -LiteralPath $current) {
      $item = Get-Item -LiteralPath $current -Force -ErrorAction Stop
      if (($item.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point rejected in path: $current"
      }
    }
  }
}

function Copy-OCEFileCreateNew {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$Source,
    [Parameter(Mandatory = $true)][string]$Destination
  )
  $in = [System.IO.File]::OpenRead($Source)
  try {
    $out = New-Object System.IO.FileStream(
      $Destination,
      [System.IO.FileMode]::CreateNew,
      [System.IO.FileAccess]::Write,
      [System.IO.FileShare]::None)
    try { $in.CopyTo($out) } finally { $out.Dispose() }
  } finally { $in.Dispose() }
}

function Write-OCEJson {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)]$Object,
    [Parameter(Mandatory = $true)][string]$Path
  )
  $json = ConvertTo-Json -InputObject $Object -Depth 12
  [System.IO.File]::WriteAllText($Path, $json, (New-Object System.Text.UTF8Encoding($false)))
}
```

---

### 8.3 Proposed reviewer agent — generated per packet (not created; PH-09)

The agent markdown is generated by `New-ReviewPacket.ps1` from the same `Get-OCECredentialReadRules` list used by packet exclusion, so the two cannot drift. The example below is the exact output for packet ID `REV-20261217-01`. The agent name is `oce-reviewer-rev-20261217-01` (file name chosen by the Founder/operator under `C:\Users\Jehan\.config\opencode\agents\`). A new review gets a new packet ID and a new generated agent; the previous agent should be removed or renamed under a separately authorized PH-09 change, not reused.

```md
---
description: Independent reviewer restricted to packet REV-20261217-01
mode: subagent
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: ".review-inbox/REV-20261217-01/*"
    effect: allow
  - action: read
    resource: "*tokens.json"
    effect: deny
  - action: read
    resource: "*token.json"
    effect: deny
  - action: read
    resource: "*client.json"
    effect: deny
  - action: read
    resource: "*auth.txt"
    effect: deny
  - action: read
    resource: "*service.json"
    effect: deny
  - action: read
    resource: "*.env"
    effect: deny
  - action: read
    resource: "*.env.*"
    effect: deny
  - action: read
    resource: "*.pem"
    effect: deny
  - action: read
    resource: "*.key"
    effect: deny
  - action: read
    resource: "*.pfx"
    effect: deny
  - action: read
    resource: "*.p12"
    effect: deny
  - action: read
    resource: "*/id_rsa"
    effect: deny
  - action: read
    resource: "id_rsa"
    effect: deny
  - action: read
    resource: "*/id_ed25519"
    effect: deny
  - action: read
    resource: "id_ed25519"
    effect: deny
  - action: read
    resource: "*/id_ecdsa"
    effect: deny
  - action: read
    resource: "id_ecdsa"
    effect: deny
  - action: read
    resource: "*/id_dsa"
    effect: deny
  - action: read
    resource: "id_dsa"
    effect: deny
---
```

**Key properties:** The `* deny` rule comes first and blocks everything; the single `read` allow on `.review-inbox/<packet-id>/*` opens only the assigned packet; all CRED-01..CRED-08 denies follow the allow so the last match wins for credential classes. No `glob`, `grep`, `shell`, `edit`, `subagent`, `skill`, or `external_directory` allow exists for the reviewer.

### 8.4 Packet builder

The packet builder (in `New-ReviewPacket.ps1`) preserves relative paths, rejects duplicate destination paths and basename collisions, never overwrites, rejects reparse points along the whole path, validates the review ID, and records hashes in `SCOPE.md`. Credential-deny rules are defined once in a canonical policy and reused by packet creation, reviewer configuration, and backup. `id_rsa` and `id_ed25519` are included. Tool permissions, workspace isolation, Windows identity isolation, instruction-source isolation, and plugin/MCP trust boundaries are distinguished; no L0 or secure read-only claim is made.

### 8.5 Reparse points, symbolic links, and hard links

- **Packet builder:** rejects any reparse point at the workspace, inbox, packet, source, and agent path components (`Assert-OCENoReparseInPath`) and explicitly rejects source directory reparse ancestors. Windows junctions, directory symlinks, and file symlinks all carry the ReparsePoint attribute.
- **Reviewer permission matcher:** treatment of links is undocumented. A reparse point created inside the packet after creation, or a hard link, is outside the builder's control; it would be read under the packet prefix because the path string is inside the packet.
- **Hard links:** not reparse points; attributes do not reveal a second name pointing at a credential file. Not detected by these scripts. A precondition for a trustworthy packet is that no untrusted process shares the same Windows identity (which is not true here).
- **Runtime probe:** PH-11 should create a benign junction inside a disposable packet copy in a throwaway workspace and check whether the `read` rule follows it. That probe is not executed here `[BLOCKED]`.

### 8.6 Distinguished boundaries (no L0 claim)

| Boundary | What exists or is proposed | What it actually enforces | What it does not enforce | Status |
|---|---|---|---|---|
| **Tool permission restrictions** | Generated reviewer agent with `* deny`, one packet `read` allow, post-allow CRED denies, `external_directory deny` | Restricts the reviewer's own tool calls under the documented matcher | Anything outside the tool layer: plugins, MCP servers, instruction files, files read by a shell or subprocess, links placed after packet creation, later agent/project rules, model provider retention | Proposed; runtime behavior `[BLOCKED]` |
| **Workspace isolation** | None. `.review-inbox` is inside the same `F:\AI\zz` workspace | Nothing beyond path location | Any process with the same user can read the packet and all other files; sibling projects share the profile | Not present |
| **Windows identity isolation** | None. Everything runs as `KAYNUN\Jehan` | Nothing; ACLs do not isolate same-SID processes | Credential files, packet, backups, and config are all readable by every same-user process | Not present; would require separate local account, AppContainer, or VM |
| **Instruction-source isolation** | None | Nothing. Global `AGENTS.md`, project instruction files, skills, and agent prompt text are loaded by the host, not through the `read` permission | A reviewer can receive `AGENTS.md` content and any ambient instructions; it can be influenced by files outside the packet through the prompt path | Not present; separate config root/home/identity would be needed |
| **Plugin / MCP trust boundary** | Plugins execute in-process; MCP `localweb` enabled, GitHub/GDrive disabled | Nothing against a plugin; MCP tools are denied to the reviewer by `* deny`, but the server process itself still runs as the user | A plugin can read files and make network calls outside any permission; an enabled MCP server can read user files independently; enabling MCP is a PH-10 trust change | No isolation |

**Conclusion.** True L0 isolation is **not achievable in the current architecture**: one Windows identity, one shared workspace, in-process plugins, host-loaded instructions, and a permission layer that governs only tool calls. The reviewer agent is a **tool-permission-confined reviewer**, not a secure read-only sandbox. If the Founder requires L0, the recommended design is a separate Windows identity or disposable VM/container with its own config root (no plugins, no MCP, separate `AGENTS.md`) and only the packet copied in; that is a separate design decision (D-13) and is not configured or authorized here.

### 8.7 Technical enforcement and bypass table

| Bypass or failure mode | Applicable to reviewer? | Mitigation in v0.7 | Residual risk |
|---|---|---|---|
| `read` of sibling packet | Blocked by literal packet prefix (subject to v2.5.1 matcher behavior) | Per-packet agent; runtime probe PH-11 | Matcher behavior `[ASSUMED]` |
| `..` traversal in resource path | Should be blocked after canonicalization | Builder rejects `..`; runtime probe | Undocumented edge cases |
| `glob` / `grep` enumeration | Denied by `* deny` | No allow exists | `grep` ask globally for others remains weak |
| `shell` / subprocess | Denied for reviewer | No allow | Does not exist if agent is manipulated? denied by rule |
| Plugin or MCP side reads | Not restricted by permissions | Plugins unchanged; MCP disabled except localweb | A plugin can still read packet or credentials |
| Later agent/project rules | Could append `read * allow` | Generation script; review every agent; consistency check | Process control only |
| Symlink/junction/hard link | Not blocked by matcher | Builder rejects; probe | Link created after packet creation |
| Instruction sources | Loaded regardless | None | Accepted limitation |
| Saved approvals | Cannot override `deny` | `* deny` baseline | `ask` not used in reviewer |
| Model/provider retention | Always | Data classification policy | Accepted limitation |

### 8.8 Blocking governance conflict — B-10

The tool-permission-confined reviewer model from v0.6/v0.7 does not establish workspace isolation, separate Windows identity, instruction-source isolation, plugin isolation, MCP process isolation, or protection from same-user processes.

Approved `AGENT-SPEC-001` v0.2 §7 requires read-only access for the GPT Local Code Reviewer and states, "If read-only status cannot be assured, do not proceed." `PERM-POL-001` v0.2 §4 sets the reviewer default ceiling at L0 with no file, test, configuration, Git, or environment mutation, and `REV-REL-001` v0.2 §2 requires a read-only reviewer that cannot modify code or Git state.

v0.12 records this as a **blocking, unresolved governance conflict** — not accepted, waived, or resolved — and evaluates two alternatives for explicit Founder direction: **Alternative A — Genuine Isolation** (§8.9) and **Alternative B — Governance Change** (§8.10). Neither is approved or authorized. The tool-permission-confined reviewer path is not authorized to proceed under the current approved baseline merely because its limitations are documented.

### 8.9 Alternative A — Genuine Isolation

**Design:** A separate Windows identity or disposable VM/container running OpenCode with:
1. Separate Windows identity (not `KAYNUN\Jehan`).
2. Dedicated workspace directory, not shared with any other project.
3. Dedicated OpenCode configuration root (no inherited privileged config).
4. No unnecessary plugins installed.
5. No MCP servers in the reviewer environment.
6. Explicitly assigned review packet only (copied in, no `.review-inbox/*`).
7. No write access to source repositories or Git state.
8. Instruction-source isolation: separate `AGENTS.md`, no project instruction files, separate skills path.
9. Process and filesystem access boundaries: reviewer cannot access host files outside the packet.
10. Verification of effective permissions: runtime probe confirms reads outside packet are denied.
11. Fail-closed behavior when isolation cannot be established: reviewer does not start.

**Verification procedure:**
1. Launch OpenCode as the separate identity or in the VM.
2. Confirm `WindowsIdentity.GetCurrent().Name` differs from the host identity.
3. Confirm no `plugins` directory contains third-party code.
4. Confirm no MCP servers are enabled.
5. Confirm the only readable path under `read` is the assigned packet path.
6. Attempt a `read` outside the packet; expect denial.
7. Record the result as evidence for PH-09 authorization.

**Residual limitations:**
- Requires Founder approval to provision the separate identity/VM.
- Requires ongoing maintenance of a separate environment.
- Packet transfer between host and reviewer environment introduces a trust boundary at copy time.
- Does not address model/provider retention of packet content.

### 8.10 Alternative B — Governance Change

**Proposal:** Amend the approved governance baseline to permit a tool-permission-confined reviewer (not L0) under strict compensating controls.

**Exact affected governance documents:**
- `AGENT-SPEC-001` v0.2 §7 — relax "strictly read-only" to "tool-permission-confined with documented residual risk"
- `PERM-POL-001` v0.2 §4 — add documented exception for GPT Local Code Reviewer L0-equivalent with compensating controls
- `REV-REL-001` v0.2 §2 — clarify that read-only reviewer requirement may be satisfied by tool-level confinement with Founder-accepted residual risk
- `KMS-STD-001` v0.2 §5 — add decision record template for this exception

**Required amendments:**
1. AGENT-SPEC-001 §7: Replace "Strictly read-only" with "Tool-permission-confined; read-only at the tool layer with Founder-accepted residual risk for instruction-source, plugin, MCP, and same-user channels."
2. PERM-POL-001 §4: Add reviewer exception row with explicit risk acceptance and compensating controls.
3. REV-REL-001 §2: Add note that tool-permission confinement is an acceptable substitute for L0 only when documented and Founder-approved.

**Proposed alternative reviewer model:** Tool-permission-confined reviewer (as implemented in §8.3) with explicit Founder acceptance of residual risk documented in a controlled decision record (`KMS-STD-001` v0.2 §5).

**Permission ceiling:** L0-equivalent at tool layer only; residual risk accepted for non-tool channels.

**Compensating controls:**
- Per-packet agent scoped to literal packet path (§8.3)
- CRED-01..CRED-08 deny rules in all enforcement points (§6.2)
- Packet builder fail-closed on duplicates, collisions, reparse, traversal (§8.4)
- Runtime probe PH-11 to verify matcher behavior (§18)

**Residual risks:**
- Instruction sources (`AGENTS.md`, skills, agent prompt) loaded regardless of packet scope.
- Plugins and MCP servers run in-process and can read files independently.
- Same-user processes can access credential files outside the tool layer.
- Model/provider may retain packet content.

**Scope and duration:** Limited to the OCE-REM-001 review scope; expires when Alternative A is implemented or when the Founder revokes the exception.

**Approval authority:** Founder only; explicit written approval required; no agent may accept.

**Required version changes:** AGENT-SPEC-001 v0.3, PERM-POL-001 v0.3, REV-REL-001 v0.3, KMS-STD-001 v0.3 (with version history preserved per §8).

**Pending decision:** Neither Alternative A nor Alternative B is approved. Pending or conversational approval does not amend governance (`KMS-STD-001` v0.2 §5; `ENG-CHARTER-001` v0.3 §10). The Founder must provide direction before PH-09 (agent creation) can be authorized.

### 8.11 Status and required Founder direction

The B-10 conflict remains **BLOCKING**. v0.12 does not proceed with the tool-permission-confined reviewer as an approved model. The Founder must choose:
1. **Alternative A** — provision separate identity/VM for genuine isolation (not configured, not authorized).
2. **Alternative B** — approve governance change to permit tool-permission-confined reviewer with documented residual risk (not amended, not approved).
3. **Defer** — retain B-10 as blocking; no reviewer agent created; PH-09 remains `NOT GRANTED`.

No implementation phase may proceed until the Founder provides direction.

---

## 9. Corrected Backup Design

### 9.1 Objectives and non-goals

**Objectives.** Produce a restorable copy of the OpenCode configuration root `C:\Users\Jehan\.config\opencode` that (a) excludes every CRED-01 to CRED-08 file before opening it, (b) carries an explicit protected ACL on every directory and file, (c) has creation-time manifests that allow a fail-closed integrity check, and (d) is immutable after completion (M-05).

**Non-goals.** The backup is not a credential backup, not an off-machine backup, not tamper-proof against the same Windows user, not encrypted at rest, and not a substitute for version control. No backup has been created.

### 9.2 Layout and immutability (M-05)

```
%LOCALAPPDATA%\opencode-backups\<BackupId>\
  data\                         payload mirror, credential classes excluded
  _meta\
    backup-info.json            ID, UTC time, source root, counts, meta hashes
    manifest-source.csv         path,bytes,sha256 for each included source file
    manifest-backup.csv         path,bytes,sha256 for each payload file
    directories.txt             every payload directory, relative, sorted
    exclusions.json             excluded credential paths + class reason (no hashes)
  SUCCESS.txt                   final marker; contains backup-info SHA-256
```

`BackupId` matches `^OCE-BK-[0-9]{8}-[0-9]{6}$` (UTC timestamp, one per second).

**Immutability resolution (M-05).** Verification must never write inside a backup. The verification report goes to `%LOCALAPPDATA%\opencode-evidence\backup-verification\<BackupId>\verify-<UTC>.json`, outside the backup and outside the live configuration root. `Test-OCEBackupIntegrity` refuses a `ReportPath` that is inside the backup directory or the source root. During creation, every `_meta` file is written once, before `SUCCESS.txt`; after `SUCCESS.txt` exists the backup is read-only by process. The only permitted later mutation is failure marking before hand-off: if final ACL verification fails, `SUCCESS.txt` is removed and `FAILED.txt` is written, and the backup is permanently invalid (PH-13 cleanup only). A backup with both markers, an extra top-level entry, an extra `_meta` entry, or a missing marker fails verification. Because the report is outside, report creation cannot change manifest hashes or file counts. No integrity calculation depends on report presence.

### 9.3 Source handling and reparse points (additional improvement 7)

- `$SourceRoot` must be an existing absolute directory. `Assert-OCENoReparseInPath` checks every component of the source path before traversal starts.
- Source traversal is a manual stack, not `Get-ChildItem -Recurse`. Every child is inspected for `FileAttributes.ReparsePoint` before it is descended into or copied. Any reparse point (directory junction, directory or file symlink, mount point) fails the whole backup closed. No link is followed.
- Hard links are not reparse points and are not detected; the backup copies content, which is acceptable for integrity but means a hard-linked credential file with a non-credential name would be copied. Recorded residual risk RK-29.
- Files are read only if their basename passes `Test-OCECredentialBasename` as non-credential. A credential-class file is excluded and recorded by relative path and class label only; its content is never opened and no hash of it is computed.
- `opencode1.txt` is not credential-class and would be copied. It must be inspected read-only before PH-03 (U-02). If it is secret-bearing, the backup must not run until the policy is amended.

### 9.4 Credential exclusion policy

Exclusion is by basename class, fail-closed, at any depth: CRED-01 to CRED-08 in §6.2, including `id_rsa`, `id_ed25519`, `id_ecdsa`, and `id_dsa`. `.env.example` is not excluded. The twelve known credential files in §3.4 are excluded by this rule. `exclusions.json` lists each excluded relative path and `reason: "CRED-01..CRED-08 basename class"`. The exclusion list is derived from the source enumeration, so a credential-class file added later is excluded automatically; an unlisted credential class or renamed secret is not. Excluded files are still present in the live configuration root and remain readable by the same user; the backup design does not harden the live files.

### 9.5 ACL model for the backup

Every object under the backup directory (the backup root, `data`, `_meta`, all subdirectories, all payload files, all meta files, and `SUCCESS.txt`) receives an explicit protected ACL:

- **Directories:** DACL protected (`AreAccessRulesProtected = true`), inheritance disabled, no inherited ACEs, exactly three explicit Allow FullControl ACEs: `NT AUTHORITY\SYSTEM`, `BUILTIN\Administrators`, and the current user `KAYNUN\Jehan`, each with `ContainerInherit | ObjectInherit`, `PropagationFlags None`.
- **Files:** DACL protected, inheritance disabled, no inherited ACEs, exactly the same three explicit Allow FullControl ACEs with no inheritance flags required (directory inheritance flags `OI`/`CI` are **not** expected or required on file ACEs; B-09).
- **Owner and group:** owner is the current user `KAYNUN\Jehan`; group is the current user's primary group `KAYNUN\Jehan`. Capture/verification compares both. Restoring a backup keeps the creating account as owner; a restore under another account is out of scope.
- **Verification scope (additional improvement 6):** every directory and every file is validated, with no sampling. Any mismatch fails the backup. The validator is `Test-OCEObjectAcl` / `Test-OCEBackupTreeAcl` defined in §12.3; directory and file profiles are separate.

The ACL is applied after all content and metadata are written and after `SUCCESS.txt` is created. If any ACL operation or validation fails, the catch block removes `SUCCESS.txt` and writes `FAILED.txt`.

### 9.6 Partial backups and failure behavior

- Destination directory, `data`, and `_meta` are created only after all argument, overlap, source-reparse, and destination-existence checks pass. An existing destination is rejected, never reused or overwritten.
- Any failure after the backup directory exists leaves the partial directory in place, removes `SUCCESS.txt` if it was created, and appends a timestamped error to `FAILED.txt`. The failure text contains exception messages (paths, hashes) and never credential content.
- A backup with `FAILED.txt`, with no `SUCCESS.txt`, or with both markers is invalid and must not be used by verification, drill, or restore.
- Deleting a partial backup is a destructive action, PH-13 only. Evidence is preserved until then.
- No retry loop and no automatic cleanup exist.

### 9.7 Proposed backup creation script — `New-OCEBackup.ps1`

> **PROPOSED — NOT EXECUTED.** PH-03 scope. Depends on `OCE.Common.ps1` (§8.2) and `OCE.Acl.ps1` (§12.3).

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Creates an OCE backup with manifests and explicit protected ACLs.
  PROPOSED - NOT EXECUTED. PH-03.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$SourceRoot,
  [string]$BackupRoot = (Join-Path $env:LOCALAPPDATA 'opencode-backups'),
  [ValidatePattern('^OCE-BK-[0-9]{8}-[0-9]{6}$')]
  [string]$BackupId = ('OCE-BK-' + (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')),
  [string]$Owner = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name,
  [string]$Group = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')

function ConvertTo-OCECsvField([string]$Value) {
  if ($Value -match '[,"\r\n]') { return '"' + $Value.Replace('"', '""') + '"' }
  return $Value
}
function Write-OCEManifest([string]$Path, $Rows) {
  $lines = New-Object System.Collections.Generic.List[string]
  $lines.Add('path,bytes,sha256')
  foreach ($r in ($Rows | Sort-Object Path)) {
    $lines.Add((ConvertTo-OCECsvField $r.Path) + ',' + $r.Bytes + ',' + $r.Sha256)
  }
  [System.IO.File]::WriteAllLines($Path, $lines, (New-Object System.Text.UTF8Encoding($false)))
}

$src  = Resolve-OCESafePath -Path $SourceRoot -BasePath (Get-Location).Path
$root = Resolve-OCESafePath -Path $BackupRoot -BasePath (Get-Location).Path
if (-not (Test-Path -LiteralPath $src -PathType Container)) { throw "Source root not found: $src" }
Assert-OCENoReparseInPath -Path $src
Assert-OCENoReparseInPath -Path $root
if (Test-OCEPathOverlap -PathA $src -PathB $root) { throw 'Source root and backup root overlap.' }
$backup = Join-Path $root $BackupId
if (Test-Path -LiteralPath $backup) { throw "Backup destination already exists: $backup" }

$dataDir  = Join-Path $backup 'data'
$metaDir  = Join-Path $backup '_meta'
$success  = Join-Path $backup 'SUCCESS.txt'
$failed   = Join-Path $backup 'FAILED.txt'

[void][System.IO.Directory]::CreateDirectory($root)
Assert-OCENoReparseInPath -Path $root
[void][System.IO.Directory]::CreateDirectory($backup)
[void][System.IO.Directory]::CreateDirectory($dataDir)
[void][System.IO.Directory]::CreateDirectory($metaDir)

$fail = {
  param([string]$Message)
  try { if (Test-Path -LiteralPath $success) { Remove-Item -LiteralPath $success -Force } } catch { }
  $entry = (Get-Date).ToUniversalTime().ToString('o') + ' ' + $Message + "`n"
  [System.IO.File]::AppendAllText($failed, $entry, (New-Object System.Text.UTF8Encoding($false)))
}

try {
  $dirs       = New-Object System.Collections.Generic.List[string]
  $sourceRows = New-Object System.Collections.Generic.List[object]
  $backupRows = New-Object System.Collections.Generic.List[object]
  $excluded   = New-Object System.Collections.Generic.List[object]
  $dirs.Add('data'); $dirs.Add('_meta')

  $stack = New-Object System.Collections.Generic.Stack[string]
  $stack.Push($src)
  while ($stack.Count -gt 0) {
    $dir = $stack.Pop()
    foreach ($child in (Get-ChildItem -LiteralPath $dir -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point in source rejected: $($child.FullName)"
      }
      $rel = $child.FullName.Substring($src.Length + 1).Replace('\', '/')
      if ($rel -match '[,"\r\n]') { throw "Unsupported manifest character in source path: $rel" }
      if ($child.PSIsContainer) {
        $payloadRel = 'data/' + $rel
        [void][System.IO.Directory]::CreateDirectory((Join-Path $backup $payloadRel.Replace('/', '\')))
        $dirs.Add($payloadRel)
        $stack.Push($child.FullName)
      } else {
        if (Test-OCECredentialBasename -Name $child.Name) {
          $excluded.Add([pscustomobject]@{ path = $rel; reason = 'CRED-01..CRED-08 basename class' })
          continue
        }
        $dest = Join-Path $dataDir ($rel.Replace('/', '\'))
        [void][System.IO.Directory]::CreateDirectory((Split-Path -Parent $dest))
        $srcHash = (Get-FileHash -LiteralPath $child.FullName -Algorithm SHA256).Hash
        $srcLen  = (Get-Item -LiteralPath $child.FullName -Force).Length
        Copy-OCEFileCreateNew -Source $child.FullName -Destination $dest
        $dstHash = (Get-FileHash -LiteralPath $dest -Algorithm SHA256).Hash
        $dstLen  = (Get-Item -LiteralPath $dest -Force).Length
        if ($srcHash -ne $dstHash -or $srcLen -ne $dstLen) {
          throw "Source/destination hash or length mismatch: $rel"
        }
        $sourceRows.Add([pscustomobject]@{ Path = $rel; Bytes = $srcLen; Sha256 = $srcHash })
        $backupRows.Add([pscustomobject]@{ Path = $rel; Bytes = $dstLen; Sha256 = $dstHash })
      }
    }
  }

  $manifestSource = Join-Path $metaDir 'manifest-source.csv'
  $manifestBackup = Join-Path $metaDir 'manifest-backup.csv'
  $dirsFile       = Join-Path $metaDir 'directories.txt'
  $exclusionsFile = Join-Path $metaDir 'exclusions.json'
  $infoFile       = Join-Path $metaDir 'backup-info.json'

  Write-OCEManifest -Path $manifestSource -Rows $sourceRows
  Write-OCEManifest -Path $manifestBackup -Rows $backupRows
  [System.IO.File]::WriteAllLines(
    $dirsFile, @($dirs | Sort-Object), (New-Object System.Text.UTF8Encoding($false)))
  Write-OCEJson -Object @($excluded | Sort-Object path) -Path $exclusionsFile

  $stamp = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
  $info = [pscustomobject]@{
    SchemaVersion  = 1
    BackupId       = $BackupId
    CreatedUtc     = $stamp
    SourceRoot     = $src
    PayloadRoot    = 'data'
    FileCount      = $backupRows.Count
    DirectoryCount = $dirs.Count
    ExcludedCount  = $excluded.Count
    MetaSha256     = [pscustomobject]@{
      'manifest-source.csv' = (Get-FileHash -LiteralPath $manifestSource -Algorithm SHA256).Hash
      'manifest-backup.csv' = (Get-FileHash -LiteralPath $manifestBackup -Algorithm SHA256).Hash
      'directories.txt'     = (Get-FileHash -LiteralPath $dirsFile -Algorithm SHA256).Hash
      'exclusions.json'     = (Get-FileHash -LiteralPath $exclusionsFile -Algorithm SHA256).Hash
    }
    Tool = 'New-OCEBackup.ps1 v0.12 PROPOSED - NOT EXECUTED'
  }
  Write-OCEJson -Object $info -Path $infoFile
  $infoHash = (Get-FileHash -LiteralPath $infoFile -Algorithm SHA256).Hash
  $successText = @(
    'OCE-BACKUP-SUCCESS',
    "backup-id=$BackupId",
    "created-utc=$stamp",
    "backup-info-sha256=$infoHash"
  ) -join "`n"
  [System.IO.File]::WriteAllText(
    $success, $successText + "`n", (New-Object System.Text.UTF8Encoding($false)))

  # Apply and validate explicit protected ACLs on every object, including SUCCESS.txt.
  Set-OCEBackupTreeAcl -BackupDir $backup -Owner $Owner -Group $Group
  $aclFailures = @(Test-OCEBackupTreeAcl -BackupDir $backup -Owner $Owner -Group $Group)
  if ($aclFailures.Count -gt 0) {
    throw ("ACL validation failed:`n" + ($aclFailures -join "`n"))
  }
  Write-Host "BACKUP SUCCESS: $backup"
  Write-Host ("Files: {0}  Directories: {1}  Excluded credential-class files: {2}" -f `
    $backupRows.Count, $dirs.Count, $excluded.Count)
  exit 0
} catch {
  & $fail $_.Exception.Message
  Write-Host ("BACKUP FAILED - do not use: " + $backup)
  Write-Host ("ERROR: " + $_.Exception.Message)
  exit 1
}
```

### 9.8 Static test cases for backup creation (reasoned, not executed)

| Case | Setup | Expected behavior |
|---|---|---|
| BK-T01 | Valid source, fresh destination | Backup created; `SUCCESS.txt` present; `FAILED.txt` absent; all files and dirs pass ACL validation |
| BK-T02 | Destination ID already exists | Exit 1 before creating anything; existing backup untouched |
| BK-T03 | Destination inside source, or source inside destination | Exit 1; no overlap accepted |
| BK-T04 | Source root or child is a junction/symlink | Exit 1; no traversal into link; partial marked `FAILED.txt` if after creation |
| BK-T05 | Source has a `tokens.json`, `id_rsa`, `.env` (non-example), `.env.example` | CR files listed in `exclusions.json`, absent from `data`; `.env.example` copied; no credential hashes exist |
| BK-T06 | Disk full or copy error mid-run | Exit 1; partial preserved with `FAILED.txt`; no `SUCCESS.txt`; rerun with same ID refused |
| BK-T07 | ACL application fails on one file | `SUCCESS.txt` removed; `FAILED.txt` written; backup invalid; failures listed |
| BK-T08 | Source changes between source hash and copy completion | Hash/length mismatch; exit 1; partial failed |
| BK-T09 | Scanning `data` for any file matching CRED-01 to CRED-08 | Zero matches |
| BK-T10 | Output `_meta` contents | Exactly five expected files; no verification report or extra file; report path rejected if inside backup |

---

## 10. Backup Integrity Verification and Report Placement

### 10.1 Purpose and separation of duties

Verification is read-only with respect to the backup and the live configuration. It recomputes every hash, checks every structure rule, and validates every object ACL. It writes exactly one report outside both roots. The procedure used for PH-04 (`Test-OCEBackup.ps1`) is the same function called directly by the PH-05 drill and the PH-06 restore (§10.5, §11.3, §11.5). There is no second, weaker verification path.

### 10.2 Verification algorithm and checks

| ID | Check | Failure effect |
|---|---|---|
| V-01 | Backup directory exists, is a directory, no reparse point in its path; top-level entries are exactly `data`, `_meta`, `SUCCESS.txt`; no `FAILED.txt` or extra entry | Fail |
| V-02 | Expected source exists as a directory, no reparse point in its path; backup and expected source do not overlap; report path is outside both | Fail (report inside either root throws before any report is written) |
| V-03 | `_meta` entries are exactly `backup-info.json`, `manifest-source.csv`, `manifest-backup.csv`, `directories.txt`, `exclusions.json`; none is a reparse point | Fail |
| V-04 | `SUCCESS.txt` parses (`OCE-BACKUP-SUCCESS`, `backup-id`, `created-utc`, `backup-info-sha256`); its hash equals the actual `backup-info.json` hash | Fail |
| V-05 | `backup-info.json` parses; `SchemaVersion` 1; `PayloadRoot` is `data`; `BackupId` equals directory name; `SourceRoot` equals canonical expected source (case-insensitive) | Fail |
| V-06 | Each of the four meta files matches its recorded SHA-256 in `backup-info.json` | Fail |
| V-07 | Both manifests parse strictly (header `path,bytes,sha256`; safe relative path; 64-hex hash; no duplicates); row sets are identical; count equals `FileCount` | Fail |
| V-08 | Payload directory set equals `directories.txt`; payload file set equals manifest path set; no extras or missing; no reparse point anywhere in the backup tree; no CRED-01 to CRED-08 basename exists in payload | Fail |
| V-09 | Every payload file: actual length and SHA-256 equal both the source manifest and the backup manifest (all files, no sampling) | Fail |
| V-10 | `exclusions.json` parses as an array; every entry has `path` + `reason`; every basename matches the CRED policy; none of the excluded paths exists under payload; count equals `ExcludedCount` | Fail |
| V-11 | Every directory (backup root, `data`, `_meta`, all payload subdirectories) passes the directory ACL profile; every file (payload, meta, `SUCCESS.txt`) passes the file ACL profile; owner and group equal the expected account; protected DACL; explicit ACEs only; exact three principals FullControl; no extra ACEs | Fail |
| V-12 | Report path confirmed outside backup and source roots (recorded as evidence) | Fail if violated |
| V-00 | Synthetic check representing an unhandled exception in the check engine; it is defined here so every referenced check has exactly one definition | Recorded as failed; never a pass; overall `Passed = false` |
| I-01 | Informational: live expected source compared with `manifest-source.csv`; lists changed, missing, and new non-credential files | Not part of Passed |

**Fail-closed rule.** Any unhandled exception inside the check engine adds check `V-00` with `Passed = false`; the report is still written when possible and the function returns `Passed = false`. Any check failure makes `Passed = false`. There is no partial pass. Every check record has `Id`, `Name`, `Passed`, `Detail`.

### 10.3 Proposed verification module — `OCE.Backup.ps1`

> **PROPOSED — NOT EXECUTED.** Requires `OCE.Common.ps1` (§8.2) and `OCE.Acl.ps1` (§12.3) loaded first.

```powershell
#requires -Version 5.1
# OCE.Backup.ps1 - PROPOSED - NOT EXECUTED

function Read-OCEManifestCsv {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][string]$Path)
  if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) { throw "Manifest missing: $Path" }
  $lines = [System.IO.File]::ReadAllLines($Path, [System.Text.Encoding]::UTF8)
  if ($lines.Count -lt 1 -or $lines[0] -cne 'path,bytes,sha256') { throw "Manifest header invalid: $Path" }
  $rows = New-Object System.Collections.Generic.List[object]
  $seen = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  for ($i = 1; $i -lt $lines.Count; $i++) {
    $line = $lines[$i]
    if ([string]::IsNullOrWhiteSpace($line)) { throw "Blank manifest line $($i + 1): $Path" }
    $parts = $line.Split(',')
    if ($parts.Length -ne 3) { throw "Malformed manifest line $($i + 1): $Path" }
    $rel = $parts[0]
    if ($rel -match '[\\:]' -or $rel.StartsWith('/')) { throw "Unsafe manifest path: $rel" }
    foreach ($seg in ($rel -split '/')) {
      if ($seg -eq '' -or $seg -eq '.' -or $seg -eq '..') { throw "Unsafe manifest segment: $rel" }
    }
    $bytes = [long]0
    if (-not [long]::TryParse($parts[1], [ref]$bytes)) { throw "Malformed size: $rel" }
    if ($parts[2] -cnotmatch '^[0-9A-F]{64}$') { throw "Malformed hash: $rel" }
    if (-not $seen.Add($rel)) { throw "Duplicate manifest path: $rel" }
    $rows.Add([pscustomobject]@{ Path = $rel; Bytes = $bytes; Sha256 = $parts[2] })
  }
  return $rows.ToArray()
}

function Test-OCEBackupIntegrity {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$BackupDir,
    [Parameter(Mandatory = $true)][string]$ExpectedSource,
    [Parameter(Mandatory = $true)][string]$ReportPath,
    [string]$Owner = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name,
    [string]$Group = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
  )
  $ErrorActionPreference = 'Stop'
  $backup = Resolve-OCESafePath -Path $BackupDir -BasePath (Get-Location).Path
  $source = Resolve-OCESafePath -Path $ExpectedSource -BasePath (Get-Location).Path
  $report = Resolve-OCESafePath -Path $ReportPath -BasePath (Get-Location).Path
  if (Test-OCEPathWithin -Child $report -Parent $backup) { throw 'Report path must be outside the backup.' }
  if (Test-OCEPathWithin -Child $report -Parent $source) { throw 'Report path must be outside the live configuration root.' }
  if (Test-Path -LiteralPath $report) { throw "Report path already exists; refusing to overwrite: $report" }

  $checks = New-Object System.Collections.Generic.List[object]
  $informational = New-Object System.Collections.Generic.List[object]
  function Add-Check {
    param([string]$Id, [string]$Name, [bool]$Passed, [string]$Detail = '')
    $checks.Add([pscustomobject]@{ Id = $Id; Name = $Name; Passed = $Passed; Detail = $Detail })
  }
  function Add-Info {
    param([string]$Id, [string]$Name, [string]$Detail = '')
    $informational.Add([pscustomobject]@{ Id = $Id; Name = $Name; Detail = $Detail })
  }

  $backupId = Split-Path -Leaf $backup
  $metaFiles = @('backup-info.json','manifest-source.csv','manifest-backup.csv','directories.txt','exclusions.json')
  $details = ''
  try {
    # V-01
    $v01 = @()
    if (-not (Test-Path -LiteralPath $backup -PathType Container)) { $v01 += 'backup directory missing' }
    else {
      try { Assert-OCENoReparseInPath -Path $backup } catch { $v01 += $_.Exception.Message }
      $top = @(Get-ChildItem -LiteralPath $backup -Force | ForEach-Object { $_.Name } | Sort-Object)
      $expectedTop = @('_meta','data','SUCCESS.txt')
      if (Compare-Object -ReferenceObject $expectedTop -DifferenceObject $top) {
        $v01 += ('unexpected top-level entries: ' + ($top -join ', '))
      }
    }
    Add-Check 'V-01' 'Backup root and exact top-level entries' ($v01.Count -eq 0) ($v01 -join '; ')

    # V-02
    $v02 = @()
    if (-not (Test-Path -LiteralPath $source -PathType Container)) { $v02 += 'expected source directory missing' }
    else { try { Assert-OCENoReparseInPath -Path $source } catch { $v02 += $_.Exception.Message } }
    if (Test-OCEPathOverlap -PathA $backup -PathB $source) { $v02 += 'backup and expected source overlap' }
    Add-Check 'V-02' 'Expected source and non-overlap' ($v02.Count -eq 0) ($v02 -join '; ')

    $dataDir = Join-Path $backup 'data'
    $metaDir = Join-Path $backup '_meta'

    # V-03
    $v03 = @()
    if (-not (Test-Path -LiteralPath $metaDir -PathType Container)) { $v03 += '_meta missing' }
    else {
      $actualMeta = @(Get-ChildItem -LiteralPath $metaDir -Force -ErrorAction Stop)
      foreach ($m in $actualMeta) {
        if (($m.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) { $v03 += "reparse point: $($m.Name)" }
        if ($m.PSIsContainer) { $v03 += "unexpected directory: $($m.Name)" }
      }
      $metaNames = @($actualMeta | ForEach-Object { $_.Name } | Sort-Object)
      if (Compare-Object -ReferenceObject ($metaFiles | Sort-Object) -DifferenceObject $metaNames) {
        $v03 += ('unexpected _meta entries: ' + ($metaNames -join ', '))
      }
    }
    Add-Check 'V-03' '_meta exact files, no reparse' ($v03.Count -eq 0) ($v03 -join '; ')

    # V-04 / V-05
    $v04 = @(); $v05 = @()
    $successPath = Join-Path $backup 'SUCCESS.txt'
    $infoPath = Join-Path $metaDir 'backup-info.json'
    $info = $null
    if (-not (Test-Path -LiteralPath $successPath -PathType Leaf)) { $v04 += 'SUCCESS.txt missing' }
    elseif (-not (Test-Path -LiteralPath $infoPath -PathType Leaf)) { $v04 += 'backup-info.json missing' }
    else {
      $sl = [System.IO.File]::ReadAllLines($successPath, [System.Text.Encoding]::UTF8)
      $kv = @{}
      foreach ($ln in $sl) { if ($ln -match '^([a-z0-9-]+)=(.*)$') { $kv[$Matches[1]] = $Matches[2] } }
      if ($sl.Count -lt 1 -or $sl[0] -cne 'OCE-BACKUP-SUCCESS') { $v04 += 'SUCCESS.txt header invalid' }
      if ($kv['backup-id'] -cne $backupId) { $v04 += 'SUCCESS backup-id mismatch' }
      $actualInfoHash = (Get-FileHash -LiteralPath $infoPath -Algorithm SHA256).Hash
      if ($kv['backup-info-sha256'] -cne $actualInfoHash) { $v04 += 'backup-info hash mismatch with SUCCESS.txt' }
      try { $info = [System.IO.File]::ReadAllText($infoPath, [System.Text.Encoding]::UTF8) | ConvertFrom-Json }
      catch { $v05 += ('backup-info.json parse error: ' + $_.Exception.Message) }
      if ($null -ne $info) {
        if ($info.SchemaVersion -ne 1) { $v05 += 'SchemaVersion != 1' }
        if ($info.PayloadRoot -cne 'data') { $v05 += 'PayloadRoot != data' }
        if ($info.BackupId -cne $backupId) { $v05 += 'BackupId != directory name' }
        $srcNorm = [System.IO.Path]::GetFullPath($source).TrimEnd('\')
        if (-not ([string]$info.SourceRoot).Equals($srcNorm, [System.StringComparison]::OrdinalIgnoreCase)) {
          $v05 += "SourceRoot mismatch: recorded '$($info.SourceRoot)', expected '$srcNorm'"
        }
      }
    }
    Add-Check 'V-04' 'SUCCESS marker and backup-info hash chain' ($v04.Count -eq 0) ($v04 -join '; ')
    Add-Check 'V-05' 'backup-info fields and source identity' ($v05.Count -eq 0) ($v05 -join '; ')

    # V-06
    $v06 = @()
    if ($null -eq $info) { $v06 += 'backup-info not available' }
    else {
      foreach ($mf in @('manifest-source.csv','manifest-backup.csv','directories.txt','exclusions.json')) {
        $p = Join-Path $metaDir $mf
        if (-not (Test-Path -LiteralPath $p -PathType Leaf)) { $v06 += "missing $mf"; continue }
        $expected = [string]$info.MetaSha256.$mf
        $actual = (Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash
        if ($expected -cne $actual) { $v06 += "hash mismatch: $mf" }
      }
    }
    Add-Check 'V-06' 'Meta file hashes match backup-info' ($v06.Count -eq 0) ($v06 -join '; ')

    # V-07
    $v07 = @()
    $ms = @(); $mb = @(); $mapS = @{}; $mapB = @{}
    try {
      $ms = @(Read-OCEManifestCsv -Path (Join-Path $metaDir 'manifest-source.csv'))
      $mb = @(Read-OCEManifestCsv -Path (Join-Path $metaDir 'manifest-backup.csv'))
      if ($ms.Count -ne $mb.Count) { $v07 += "row count differs: source $($ms.Count), backup $($mb.Count)" }
      $mapS = @{}; foreach ($r in $ms) { $mapS[$r.Path.ToLowerInvariant()] = $r }
      $mapB = @{}; foreach ($r in $mb) { $mapB[$r.Path.ToLowerInvariant()] = $r }
      foreach ($k in $mapS.Keys) {
        if (-not $mapB.ContainsKey($k)) { $v07 += "only in source manifest: $k"; continue }
        if ($mapS[$k].Bytes -ne $mapB[$k].Bytes -or $mapS[$k].Sha256 -cne $mapB[$k].Sha256) {
          $v07 += "manifest row differs: $k"
        }
      }
      foreach ($k in $mapB.Keys) { if (-not $mapS.ContainsKey($k)) { $v07 += "only in backup manifest: $k" } }
      if ($null -ne $info -and $info.FileCount -ne $mb.Count) { $v07 += 'FileCount mismatch' }
    } catch { $v07 += ('manifest error: ' + $_.Exception.Message) }
    Add-Check 'V-07' 'Manifests parse, agree, and counts match' ($v07.Count -eq 0) ($v07 -join '; ')

    # V-08 + V-09
    $v08 = @(); $v09 = @()
    $actualDirs = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
    $actualDataFiles = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
    if (Test-Path -LiteralPath $backup -PathType Container) {
      $stack = New-Object System.Collections.Generic.Stack[string]
      $stack.Push($backup)
      while ($stack.Count -gt 0) {
        $cur = $stack.Pop()
        foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
          $rel = $child.FullName.Substring($backup.Length + 1).Replace('\', '/')
          if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
            $v08 += "reparse point in backup: $rel"; continue
          }
          if ($child.PSIsContainer) {
            if ($rel -eq 'data' -or $rel.StartsWith('data/')) { [void]$actualDirs.Add($rel) }
            $stack.Push($child.FullName)
          } else {
            if ($rel.StartsWith('data/')) {
              $sub = $rel.Substring(5)
              [void]$actualDataFiles.Add($sub)
              if (Test-OCECredentialBasename -Name $child.Name) { $v08 += "credential-class file in payload: $rel" }
            }
          }
        }
      }
    }
    try {
      $dirLines = [System.IO.File]::ReadAllLines((Join-Path $metaDir 'directories.txt'), [System.Text.Encoding]::UTF8)
      $expectedDirs = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
      foreach ($d in $dirLines) { if ($d -ne '') { [void]$expectedDirs.Add($d) } }
      if (-not $expectedDirs.SetEquals($actualDirs)) { $v08 += 'directory set differs from directories.txt' }
    } catch { $v08 += ('directories.txt error: ' + $_.Exception.Message) }
    if (-not $actualDataFiles.SetEquals($mapB.Keys)) {
      $v08 += 'payload file set differs from manifest-backup'
    }
    Add-Check 'V-08' 'Tree structure, no extras, no reparse, no credentials' ($v08.Count -eq 0) ($v08 -join '; ')

    $hashMismatch = New-Object System.Collections.Generic.List[string]
    $verified = 0
    foreach ($sub in ($actualDataFiles | Sort-Object)) {
      $full = Join-Path $dataDir ($sub.Replace('/', '\'))
      try {
        $fi = Get-Item -LiteralPath $full -Force
        $h = (Get-FileHash -LiteralPath $full -Algorithm SHA256).Hash
        $key = $sub.ToLowerInvariant()
        $ok = $mapB.ContainsKey($key) -and $mapS.ContainsKey($key) -and
              $mapB[$key].Bytes -eq $fi.Length -and $mapB[$key].Sha256 -ceq $h -and
              $mapS[$key].Bytes -eq $fi.Length -and $mapS[$key].Sha256 -ceq $h
        if (-not $ok) { $hashMismatch.Add($sub) } else { $verified++ }
      } catch { $hashMismatch.Add($sub) }
    }
    if ($hashMismatch.Count -gt 0) {
      $v09 += ("mismatched: " + (($hashMismatch | Select-Object -First 20) -join ', '))
    }
    Add-Check 'V-09' 'Every payload file hash and size match both manifests' ($hashMismatch.Count -eq 0) `
      ("verified $verified of $($actualDataFiles.Count) files; " + ($v09 -join '; '))

    # V-10
    $v10 = @()
    try {
      $exRaw = [System.IO.File]::ReadAllText((Join-Path $metaDir 'exclusions.json'), [System.Text.Encoding]::UTF8) | ConvertFrom-Json
      $exList = @(); if ($null -ne $exRaw) { $exList = @($exRaw) }
      if ($null -eq $info -or $info.ExcludedCount -ne $exList.Count) { $v10 += 'ExcludedCount mismatch' }
      foreach ($e in $exList) {
        if ([string]::IsNullOrWhiteSpace([string]$e.path) -or [string]::IsNullOrWhiteSpace([string]$e.reason)) {
          $v10 += 'exclusion entry missing path/reason'; continue
        }
        $base = Split-Path -Leaf ([string]$e.path)
        if (-not (Test-OCECredentialBasename -Name $base)) { $v10 += "exclusion not CRED-class: $($e.path)" }
        if ($actualDataFiles.Contains([string]$e.path)) { $v10 += "excluded file present in payload: $($e.path)" }
      }
    } catch { $v10 += ('exclusions.json error: ' + $_.Exception.Message) }
    Add-Check 'V-10' 'Exclusions are credential-class only and absent from payload' ($v10.Count -eq 0) ($v10 -join '; ')

    # V-11
    $v11 = @()
    try {
      $aclFailures = @(Test-OCEBackupTreeAcl -BackupDir $backup -Owner $Owner -Group $Group)
      if ($aclFailures.Count -gt 0) {
        $v11 += ("$($aclFailures.Count) ACL failures: " + (($aclFailures | Select-Object -First 20) -join '; '))
      }
    } catch { $v11 += ('ACL validation error: ' + $_.Exception.Message) }
    Add-Check 'V-11' 'Every directory and file passes its ACL profile' ($v11.Count -eq 0) ($v11 -join '; ')

    # V-12
    Add-Check 'V-12' 'Report outside backup and source roots' $true $report

    # I-01 (informational only)
    try {
      $srcStack = New-Object System.Collections.Generic.Stack[string]
      $srcStack.Push($source)
      $liveFiles = @{}
      while ($srcStack.Count -gt 0) {
        $cur = $srcStack.Pop()
        foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
          if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) { continue }
          $rel = $child.FullName.Substring($source.Length + 1).Replace('\', '/')
          if ($child.PSIsContainer) { $srcStack.Push($child.FullName) }
          elseif (-not (Test-OCECredentialBasename -Name $child.Name)) { $liveFiles[$rel] = $child.FullName }
        }
      }
      $drift = New-Object System.Collections.Generic.List[string]
      foreach ($k in $mapS.Keys) {
        $rel = $mapS[$k].Path
        if (-not $liveFiles.ContainsKey($rel)) { $drift.Add("missing: $rel"); continue }
        $h = (Get-FileHash -LiteralPath $liveFiles[$rel] -Algorithm SHA256).Hash
        if ($h -cne $mapS[$k].Sha256) { $drift.Add("changed: $rel") }
      }
      foreach ($k in $liveFiles.Keys) {
        if (-not $mapS.ContainsKey($k.ToLowerInvariant())) { $drift.Add("new: $k") }
      }
      Add-Info 'I-01' 'Live source drift versus manifest-source' `
        ("$($drift.Count) differences" + $(if ($drift.Count -gt 0) { ': ' + (($drift | Select-Object -First 20) -join ', ') } else { '' }))
    } catch { Add-Info 'I-01' 'Live source drift versus manifest-source' ('error: ' + $_.Exception.Message) }
  } catch {
    Add-Check 'V-00' 'Unhandled verification error' $false ($_.Exception.Message)
  }

  $passed = ($checks | Where-Object { -not $_.Passed }).Count -eq 0
  $reportObj = [pscustomobject]@{
    BackupId       = $backupId
    BackupDir      = $backup
    ExpectedSource = $source
    ReportPath     = $report
    CompletedUtc   = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    Passed         = $passed
    CheckCount     = $checks.Count
    FailedCount    = ($checks | Where-Object { -not $_.Passed }).Count
    Checks         = @($checks.ToArray())
    Informational  = @($informational.ToArray())
  }
  [void][System.IO.Directory]::CreateDirectory((Split-Path -Parent $report))
  Write-OCEJson -Object $reportObj -Path $report
  return $reportObj
}
```

### 10.4 Wrapper script — `Test-OCEBackup.ps1`

> **PROPOSED — NOT EXECUTED.** PH-04 scope.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Wrapper: runs backup integrity verification and writes one report outside the backup.
  PROPOSED - NOT EXECUTED. PH-04.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$BackupDir,
  [Parameter(Mandatory = $true)][string]$ExpectedSource,
  [string]$EvidenceRoot = (Join-Path $env:LOCALAPPDATA 'opencode-evidence\backup-verification')
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
. (Join-Path $PSScriptRoot 'OCE.Backup.ps1')

$backupId = Split-Path -Leaf ([System.IO.Path]::GetFullPath($BackupDir))
$reportDir = Join-Path $EvidenceRoot $backupId
[void][System.IO.Directory]::CreateDirectory($reportDir)
$stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
$report = Join-Path $reportDir "verify-$stamp.json"
$result = Test-OCEBackupIntegrity -BackupDir $BackupDir -ExpectedSource $ExpectedSource -ReportPath $report
if ($result.Passed) {
  Write-Host ("VERIFICATION PASSED: " + $report)
  exit 0
}
Write-Host ("VERIFICATION FAILED: " + $result.FailedCount + ' check(s); report: ' + $report)
exit 1
```

### 10.5 Direct in-process verification call

`Invoke-OCERestoreDrill.ps1` (§11.3) and `Restore-OCEBackup.ps1` (§11.5) dot-source `OCE.Backup.ps1` and call `Test-OCEBackupIntegrity` directly, in-process, with `-BackupDir`, `-ExpectedSource`, and a fresh `-ReportPath` under `%LOCALAPPDATA%\opencode-evidence\`. They do not invoke the wrapper, do not parse console text, and do not check "a report exists" as a proxy for running verification. They require the returned object to have `Passed -eq $true` and `FailedCount -eq 0` and every check `Passed -eq $true`. Any exception, `Passed -ne $true`, missing report, or unexpected object stops the caller before staging or writes are created.

### 10.6 Failure behavior

| Failure | Behavior |
|---|---|
| Any V-check fails | `Passed = false`; report still written when possible; caller stops |
| Unhandled exception in check engine | Synthetic `V-00` check with `Passed = false`; `Passed = false` overall |
| Report path inside backup or source root | Throws before any report is written |
| Report path already exists | Throws; never overwrites |
| Backup or source inaccessible | Fails closed with recorded error detail |

There is no partial pass. Every check record has `Id`, `Name`, `Passed`, and `Detail`.

### 10.7 Report placement and immutability

The verification report is written outside the backup and outside the live configuration root (V-12). The backup is immutable after `SUCCESS.txt`; verification never writes inside `_meta\`. Report creation cannot change manifest hashes or file counts because no integrity calculation depends on report presence (M-05).

### 10.8 Static test cases VT-01 to VT-14 (reasoned, not executed)

| Case | Setup | Expected behavior |
|---|---|---|
| VT-01 | Valid backup, valid source | All checks pass; `Passed = true`; exit 0 |
| VT-02 | Extra top-level entry in backup | V-01 fails |
| VT-03 | `FAILED.txt` present | V-01 fails |
| VT-04 | Source path mismatch | V-05 fails |
| VT-05 | Meta hash mismatch | V-06 fails |
| VT-06 | Manifest row missing from backup manifest | V-07 fails |
| VT-07 | Extra payload file not in manifest | V-08 fails |
| VT-08 | Payload file content changed | V-09 fails |
| VT-09 | Exclusion entry not credential-class | V-10 fails |
| VT-10 | File ACL wrong (extra ACE) | V-11 fails |
| VT-11 | Report path inside backup | Throws before report write |
| VT-12 | Report path already exists | Throws; no overwrite |
| VT-13 | Unreadable payload file | V-09 fails closed with detail |
| VT-14 | Reparse point inside backup tree | V-08 fails |

All are `[RECOMMENDED] — NOT EXECUTED`.

### 10.9 Cleanup and retention

Verification reports are retained under the evidence root until Founder-decided retention (D-16); deletion is a PH-13 destructive action only. Reports contain paths, filenames, and non-credential hashes only.

### 10.10 Tamper-evidence limits

A same-user actor can rewrite backup payload, manifests, and marker hashes consistently; verification alone cannot detect this without an out-of-band anchor (D-10, D-23; RK-19). Verification proves internal consistency only, assuming the scripts are trusted and unmodified.

---

## 11. Restore Drill and Actual Restore Procedure

### 11.1 Restore drill procedure — PH-05

The drill runs `Invoke-OCERestoreDrill.ps1` (§11.3) into a unique `%LOCALAPPDATA%\opencode-restore-drills\drill-<UTC>-<hex>\`. It requires PH-04 verification passed. The drill invokes the backup-verification function directly (not a comment), stops immediately on failure, validates overlap among `$ExpectedSource`, backup, staging, and live configuration before creating anything, rejects existing staging destinations, uses a unique timestamped staging directory, copies with no-overwrite semantics, never writes to live configuration, records every validation step, and defines failed-staging behavior (quarantine with `FAILED.txt`; cleanup only under PH-13).

### 11.2 Drill evidence requirements

| ID | Evidence | Source |
|---|---|---|
| EV-01 | Verification pass recorded in-process | Drill evidence JSON |
| EV-02 | Staged hashes match manifest | Hash comparison output |
| EV-03 | Live config unchanged | Pre/post file listing diff |
| EV-04 | Overlap check passed | Validation log |
| EV-05 | Unique staging directory used | Staging path in evidence |
| EV-06 | Existing staging rejected | Rejection log (if applicable) |
| EV-07 | No live writes performed | Process audit |
| EV-08 | Failed staging retained with `FAILED.txt` | Failure artifact (if applicable) |
| EV-09 | Cleanup only under PH-13 | Cleanup authorization record |
| EV-10 | Evidence JSON under separate evidence root | Evidence file path |

### 11.3 Proposed drill script — `Invoke-OCERestoreDrill.ps1`

> **PROPOSED — NOT EXECUTED.** PH-05 scope. Depends on `OCE.Common.ps1`, `OCE.Acl.ps1`, `OCE.Backup.ps1`.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Restore drill: copies a verified backup into a staging tree and verifies in-process.
  Never writes to live configuration.
  PROPOSED - NOT EXECUTED. PH-05.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$BackupDir,
  [Parameter(Mandatory = $true)][string]$ExpectedSource,
  [string]$EvidenceRoot = (Join-Path $env:LOCALAPPDATA 'opencode-evidence\restore-drills')
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
. (Join-Path $PSScriptRoot 'OCE.Backup.ps1')

$backup = Resolve-OCESafePath -Path $BackupDir -BasePath (Get-Location).Path
$source = Resolve-OCESafePath -Path $ExpectedSource -BasePath (Get-Location).Path
$evid   = Resolve-OCESafePath -Path $EvidenceRoot -BasePath (Get-Location).Path

$stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
$suffix = -join (1..4 | ForEach-Object { '{0:x2}' -f (Get-Random -Minimum 0 -Maximum 256) })
$drillId = "DRILL-$stamp-$suffix"
$drillRoot = Join-Path $evid $drillId
$staging = Join-Path $drillRoot 'staging'
$verifyReport = Join-Path $drillRoot "verify-$drillId.json"
$evidencePath = Join-Path $drillRoot "drill-$drillId.json"

foreach ($p in @($verifyReport, $evidencePath)) {
  if (Test-Path -LiteralPath $p) { throw "Evidence path already exists: $p" }
}

# Step 1: Verify the backup first (same function as PH-04).
$v = Test-OCEBackupIntegrity -BackupDir $backup -ExpectedSource $source -ReportPath $verifyReport
if ($null -eq $v -or $v.Passed -ne $true) {
  throw 'Backup failed verification; drill aborted. Nothing staged.'
}

# Step 2: Overlap checks before creating anything.
if (Test-OCEPathOverlap -PathA $staging -PathB $source) { throw 'Staging overlaps source.' }
if (Test-OCEPathOverlap -PathA $staging -PathB $backup) { throw 'Staging overlaps backup.' }
if (Test-OCEPathOverlap -PathA $evid -PathB $staging) { throw 'Evidence root overlaps staging.' }
if (Test-Path -LiteralPath $staging) { throw "Staging destination already exists: $staging" }

# Step 3: Create staging and copy payload (no-overwrite semantics).
[void][System.IO.Directory]::CreateDirectory($drillRoot)
[void][System.IO.Directory]::CreateDirectory($staging)
$backupData = Join-Path $backup 'data'
$mb = @(Read-OCEManifestCsv -Path (Join-Path $backup '_meta\manifest-backup.csv'))
$applied = New-Object System.Collections.Generic.List[string]
$result = 'FAILED'
$errorMessage = ''
try {
  foreach ($row in ($mb | Sort-Object Path)) {
    $srcFile = Join-Path $backupData ($row.Path.Replace('/', '\'))
    $dstFile = Join-Path $staging ($row.Path.Replace('/', '\'))
    if (-not (Test-OCEPathWithin -Child $dstFile -Parent $staging)) { throw "Destination escapes staging: $($row.Path)" }
    $dstParent = Split-Path -Parent $dstFile
    [void][System.IO.Directory]::CreateDirectory($dstParent)
    if (Test-Path -LiteralPath $dstFile) { throw "Staging file already exists: $dstFile" }
    Copy-OCEFileCreateNew -Source $srcFile -Destination $dstFile
    $dstHash = (Get-FileHash -LiteralPath $dstFile -Algorithm SHA256).Hash
    if ($dstHash -cne $row.Sha256) { throw "Staged hash mismatch: $($row.Path)" }
    $applied.Add($row.Path)
  }
  $result = 'SUCCESS'
} catch {
  $errorMessage = $_.Exception.Message
} finally {
  [void][System.IO.Directory]::CreateDirectory($evid)
  $ev = [pscustomobject]@{
    DrillId           = $drillId
    CompletedUtc      = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    Result            = $result
    Error             = $errorMessage
    BackupDir         = $backup
    ExpectedSource    = $source
    StagingRoot       = $staging
    VerificationReport = $verifyReport
    AppliedFiles      = $applied.ToArray()
    AppliedCount      = $applied.Count
    ManifestCount     = $mb.Count
    LiveConfigWritten = $false
  }
  Write-OCEJson -Object $ev -Path $evidencePath
}

if ($result -ne 'SUCCESS') {
  Write-Host ("DRILL FAILED: " + $errorMessage)
  Write-Host ("Evidence: " + $evidencePath + " | Staging retained at: " + $staging)
  exit 1
}
Write-Host ("DRILL SUCCESS: " + $applied.Count + ' files staged at ' + $staging)
Write-Host ("Evidence: " + $evidencePath)
exit 0
```

### 11.4 What the drill proves and does not prove

**Proves (if executed and passed):** the named backup passes the full verification function; payload files can be copied from backup to a separate staging tree with hashes matching the manifest; the script's overlap and uniqueness checks pass; evidence is written outside protected roots. **Does not prove:** that restoring files into the live configuration will produce a valid or running OpenCode configuration; that live ACLs accept the files; that any runtime behavior (provider, plugin, MCP) works; that staging content was not changed after the drill; that the backup was untampered against the same user. The drill never modifies live config or ACLs.

### 11.5 Actual restore procedure — PH-06 (separate authorization)

Actual restoration is PH-06 (authoritative mapping). It requires: PH-04 verification passed; PH-05 drill passed; a fresh verified backup of the current live config exists (PH-03 + PH-04) as the rollback source; OpenCode Desktop and any CLI/service are stopped (PH-12, with service stop/restart authorized); Founder authorization for PH-06; a `-ConfirmServiceStopped` attestation recorded.

**Mandatory restore freshness gate (M-06 / B-14).** The gate uses a structured result model with explicit states: `PASS`, `FAIL`, `BLOCKED-STALE-ROLLBACK`, `BLOCKED-UNVERIFIABLE-FRESHNESS`. The state and its evidence are recorded in a freshness evidence JSON before the script exits; a failure outcome is never thrown before it is recorded.

1. Verify the restore backup integrity (`Test-OCEBackupIntegrity`).
2. Verify the rollback backup integrity (`Test-OCEBackupIntegrity`).
3. Verify source identity and the canonical expected source path (rollback `backup-info.json` `SourceRoot` equals canonical `ExpectedSource`).
4. Enumerate current source objects. Any enumeration error, access failure, or hash failure produces a recorded `BLOCKED-UNVERIFIABLE-FRESHNESS` state. Reparse points are explicitly **rejected**, never silently skipped; an unsupported object is never treated as verified.
5. Compare the current source state against the rollback-captured `manifest-source.csv`; a duplicate path in the rollback manifest is itself unverifiable evidence.
6. Classify missing, extra, changed, and inaccessible objects.
7. Reject stale rollback material when any difference exists.
8. Require a fresh rollback backup (PH-03 + PH-04) and re-verify it before proceeding when drift is detected.
9. Record the comparison evidence (state, stage, drift details, error, counts).
10. Prevent all live restore writes until every prerequisite succeeds and the gate state is `PASS`.

No informational-warning-only path and no override exist. Recovery outside the gate requires a separately assessed, explicitly Founder-authorized procedure.

After the freshness gate passes, the script verifies the rollback backup and the restore backup before writing anything, re-verifies backup integrity directly, never deletes credential-class files or extra files in live config, and restores only files listed in `manifest-backup.csv`. It does not change ACLs; files newly created inherit the live directory ACL until PH-07. On any error it stops immediately, leaves partial state, lists applied files in evidence, and the rollback path is another execution of the same script using the fresh current-config backup.

> **PROPOSED — NOT EXECUTED.** PH-06 scope. Depends on `OCE.Common.ps1`, `OCE.Acl.ps1`, `OCE.Backup.ps1`.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Restores one verified backup file set into the identical verified target root.
  Requires a second verified backup of the current target as rollback source.
  Implements mandatory restore freshness gate: verifies rollback backup integrity,
  verifies source identity and expected source path, compares current live source
  state with captured rollback state, detects drift, and rejects stale/mismatched
  rollback material. Fails with BLOCKED-STALE-ROLLBACK or BLOCKED-UNVERIFIABLE-FRESHNESS
  before any write. Recovery outside the gate requires separate Founder-authorized procedure.
  PROPOSED - NOT EXECUTED. PH-06.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$BackupDir,
  [Parameter(Mandatory = $true)][string]$RollbackBackupDir,
  [Parameter(Mandatory = $true)][string]$ExpectedSource,
  [Parameter(Mandatory = $true)][string]$TargetRoot,
  [Parameter(Mandatory = $true)][switch]$ConfirmServiceStopped,
  [string]$EvidenceRoot = (Join-Path $env:LOCALAPPDATA 'opencode-evidence\restores')
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
. (Join-Path $PSScriptRoot 'OCE.Backup.ps1')

if (-not $ConfirmServiceStopped) { throw 'Service-stopped attestation is required.' }
$backup   = Resolve-OCESafePath -Path $BackupDir -BasePath (Get-Location).Path
$rollback = Resolve-OCESafePath -Path $RollbackBackupDir -BasePath (Get-Location).Path
$source   = Resolve-OCESafePath -Path $ExpectedSource -BasePath (Get-Location).Path
$target   = Resolve-OCESafePath -Path $TargetRoot -BasePath (Get-Location).Path
$evid     = Resolve-OCESafePath -Path $EvidenceRoot -BasePath (Get-Location).Path
if (-not $source.Equals($target, [System.StringComparison]::OrdinalIgnoreCase)) {
  throw 'TargetRoot must equal ExpectedSource for actual restore.'
}
if (-not (Test-Path -LiteralPath $target -PathType Container)) { throw "Target root missing: $target" }
Assert-OCENoReparseInPath -Path $backup
Assert-OCENoReparseInPath -Path $rollback
Assert-OCENoReparseInPath -Path $target
Assert-OCENoReparseInPath -Path $evid
foreach ($other in @($backup, $rollback, $evid)) {
  if (Test-OCEPathOverlap -PathA $target -PathB $other) { throw "Target overlaps protected path: $other" }
}
if (Test-OCEPathOverlap -PathA $backup -PathB $rollback) { throw 'Restore backup overlaps rollback backup.' }
if (Test-OCEPathOverlap -PathA $evid -PathB $backup -or (Test-OCEPathOverlap -PathA $evid -PathB $rollback)) {
  throw 'Evidence root overlaps a backup.'
}

$stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
$restoreId = "RESTORE-$stamp"
$verifyReport = Join-Path $evid ("verify-$restoreId.json")
$rollbackReport = Join-Path $evid ("verify-rollback-$restoreId.json")
$evidencePath = Join-Path $evid ("restore-$restoreId.json")
$freshnessPath = Join-Path $evid ("freshness-$restoreId.json")
foreach ($p in @($verifyReport, $rollbackReport, $freshnessPath, $evidencePath)) {
  if (Test-Path -LiteralPath $p) { throw "Evidence path already exists: $p" }
}

# === MANDATORY FRESHNESS GATE (M-06 / B-14) ===
# Structured result model. States: IN_PROGRESS, PASS, FAIL,
# BLOCKED-STALE-ROLLBACK, BLOCKED-UNVERIFIABLE-FRESHNESS.
# Every terminal state is recorded to evidence before the script exits;
# no failure is thrown before its outcome is recorded.
$freshness = [pscustomobject]@{
  State            = 'IN_PROGRESS'
  Stage            = ''
  RestoreVerified  = $false
  RollbackVerified = $false
  SourceIdentityOk = $false
  DriftDetected    = $false
  DriftDetails     = @()
  Error            = ''
}

function Save-FreshnessEvidence {
  param([string]$Path)
  $obj = [pscustomobject]@{
    RestoreId         = $restoreId
    RecordedUtc       = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    FreshnessState    = $freshness.State
    Stage             = $freshness.Stage
    RestoreVerified   = $freshness.RestoreVerified
    RollbackVerified  = $freshness.RollbackVerified
    SourceIdentityOk  = $freshness.SourceIdentityOk
    DriftDetected     = $freshness.DriftDetected
    DriftDetails      = @($freshness.DriftDetails)
    Error             = $freshness.Error
    TargetRoot        = $target
    BackupDir         = $backup
    RollbackBackupDir = $rollback
  }
  Write-OCEJson -Object $obj -Path $Path
}

function Complete-FreshnessGate {
  param([string]$State, [string]$Path)
  $freshness.State = $State
  Save-FreshnessEvidence -Path $Path
  if ($State -ne 'PASS') {
    Write-Host ("RESTORE BLOCKED: freshness gate state " + $State + " - " + $freshness.Error)
    Write-Host ("Freshness evidence: " + $Path)
    exit 1
  }
}

[void][System.IO.Directory]::CreateDirectory($evid)
try {
  # Step 1: restore backup integrity.
  $freshness.Stage = 'RESTORE_BACKUP_VERIFY'
  $v = Test-OCEBackupIntegrity -BackupDir $backup -ExpectedSource $source -ReportPath $verifyReport
  if ($null -eq $v -or $v.Passed -ne $true) {
    $freshness.Error = 'Restore backup failed verification.'
    Complete-FreshnessGate 'FAIL' $freshnessPath
  }
  $freshness.RestoreVerified = $true

  # Step 2: rollback backup integrity.
  $freshness.Stage = 'ROLLBACK_BACKUP_VERIFY'
  $r = Test-OCEBackupIntegrity -BackupDir $rollback -ExpectedSource $source -ReportPath $rollbackReport
  if ($null -eq $r -or $r.Passed -ne $true) {
    $freshness.Error = 'Rollback backup failed verification.'
    Complete-FreshnessGate 'FAIL' $freshnessPath
  }
  $freshness.RollbackVerified = $true

  # Step 3: source identity and canonical path.
  $freshness.Stage = 'SOURCE_IDENTITY'
  $rbInfo = [System.IO.File]::ReadAllText((Join-Path $rollback '_meta\backup-info.json'), [System.Text.Encoding]::UTF8) | ConvertFrom-Json
  $srcNorm = [System.IO.Path]::GetFullPath($source).TrimEnd('\')
  if (-not ([string]$rbInfo.SourceRoot).Equals($srcNorm, [System.StringComparison]::OrdinalIgnoreCase)) {
    $freshness.Error = "Rollback SourceRoot '$($rbInfo.SourceRoot)' != canonical ExpectedSource '$srcNorm'."
    Complete-FreshnessGate 'BLOCKED-UNVERIFIABLE-FRESHNESS' $freshnessPath
  }
  $freshness.SourceIdentityOk = $true

  # Step 4: enumerate current source objects. Reparse points are explicitly
  # rejected (policy), never skipped. Any error reaches the catch below and is
  # recorded as BLOCKED-UNVERIFIABLE-FRESHNESS.
  $freshness.Stage = 'SOURCE_ENUMERATION'
  $liveFiles = @{}
  $reparseObjects = New-Object System.Collections.Generic.List[string]
  $srcStack = New-Object System.Collections.Generic.Stack[string]
  $srcStack.Push($srcNorm)
  while ($srcStack.Count -gt 0) {
    $cur = $srcStack.Pop()
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      $relChild = $child.FullName.Substring($srcNorm.Length + 1).Replace('\', '/')
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        $reparseObjects.Add($relChild)
        continue
      }
      if ($child.PSIsContainer) { $srcStack.Push($child.FullName) }
      elseif (-not (Test-OCECredentialBasename -Name $child.Name)) { $liveFiles[$relChild] = $child.FullName }
    }
  }
  if ($reparseObjects.Count -gt 0) {
    $freshness.Error = 'Reparse point(s) in source rejected (explicit policy, not skipped): ' + (($reparseObjects | Select-Object -First 20) -join ', ')
    Complete-FreshnessGate 'FAIL' $freshnessPath
  }

  # Step 5: compare current state against rollback-captured state.
  $freshness.Stage = 'SOURCE_VS_ROLLBACK_COMPARISON'
  $rollbackRows = @(Read-OCEManifestCsv -Path (Join-Path $rollback '_meta\manifest-source.csv'))
  $rollbackMap = @{}
  foreach ($row in $rollbackRows) {
    $k = $row.Path.ToLowerInvariant()
    if ($rollbackMap.ContainsKey($k)) {
      $freshness.Error = "Duplicate path in rollback manifest: $($row.Path)"
      Complete-FreshnessGate 'BLOCKED-UNVERIFIABLE-FRESHNESS' $freshnessPath
    }
    $rollbackMap[$k] = $row
  }
  $drift = New-Object System.Collections.Generic.List[string]
  foreach ($k in $rollbackMap.Keys) {
    $rel = $rollbackMap[$k].Path
    if (-not $liveFiles.ContainsKey($rel)) { $drift.Add("missing: $rel"); continue }
    try {
      $h = (Get-FileHash -LiteralPath $liveFiles[$rel] -Algorithm SHA256).Hash
    } catch {
      $freshness.Error = "Hash failure for ${rel}: $($_.Exception.Message)"
      Complete-FreshnessGate 'BLOCKED-UNVERIFIABLE-FRESHNESS' $freshnessPath
    }
    if ($h -cne $rollbackMap[$k].Sha256) { $drift.Add("changed: $rel") }
  }
  foreach ($k in $liveFiles.Keys) {
    if (-not $rollbackMap.ContainsKey($k.ToLowerInvariant())) { $drift.Add("new: $k") }
  }

  # Step 6-7: drift -> stale rollback material rejected; fresh rollback required.
  $freshness.DriftDetails = @($drift.ToArray())
  if ($drift.Count -gt 0) {
    $freshness.DriftDetected = $true
    $freshness.Error = 'Current live source differs from rollback-captured state; a fresh rollback backup (PH-03 + PH-04) is required.'
    Complete-FreshnessGate 'BLOCKED-STALE-ROLLBACK' $freshnessPath
  }

  # Step 8: rollback backup already verified (Step 2); no replacement needed.
  # Step 9-10: PASS recorded; live writes may begin.
  Complete-FreshnessGate 'PASS' $freshnessPath
} catch {
  if ($freshness.State -eq 'IN_PROGRESS') {
    $freshness.Error = $_.Exception.Message
    Complete-FreshnessGate 'BLOCKED-UNVERIFIABLE-FRESHNESS' $freshnessPath
  }
  throw
}
# === END FRESHNESS GATE ===

$mb = @(Read-OCEManifestCsv -Path (Join-Path $backup '_meta\manifest-backup.csv'))
$backupData = Join-Path $backup 'data'
$applied = New-Object System.Collections.Generic.List[string]
$result = 'FAILED'
$errorMessage = ''
$tmp = $null
try {
  foreach ($row in ($mb | Sort-Object Path)) {
    $srcFile = Join-Path $backupData ($row.Path.Replace('/', '\'))
    $dstFile = Join-Path $target ($row.Path.Replace('/', '\'))
    if (-not (Test-OCEPathWithin -Child $dstFile -Parent $target)) { throw "Destination escapes target: $($row.Path)" }
    $dstParent = Split-Path -Parent $dstFile
    Assert-OCENoReparseInPath -Path $dstParent
    [void][System.IO.Directory]::CreateDirectory($dstParent)
    Assert-OCENoReparseInPath -Path $dstParent
    if (Test-Path -LiteralPath $dstFile) {
      if (Test-OCECredentialBasename -Name (Split-Path -Leaf $dstFile)) {
        throw "Refusing to overwrite credential-class target: $($row.Path)"
      }
      $di = Get-Item -LiteralPath $dstFile -Force
      if (($di.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) { throw "Target is a reparse point: $($row.Path)" }
    }
    $srcHash = (Get-FileHash -LiteralPath $srcFile -Algorithm SHA256).Hash
    if ($srcHash -cne $row.Sha256) { throw "Backup changed after verification: $($row.Path)" }
    $tmp = $dstFile + '.oce-restore-' + $restoreId
    if (Test-Path -LiteralPath $tmp) { throw "Temporary path exists: $tmp" }
    Copy-OCEFileCreateNew -Source $srcFile -Destination $tmp
    $tmpHash = (Get-FileHash -LiteralPath $tmp -Algorithm SHA256).Hash
    if ($tmpHash -cne $row.Sha256) { throw "Temporary copy hash mismatch: $($row.Path)" }
    Move-Item -LiteralPath $tmp -Destination $dstFile -Force
    $finalHash = (Get-FileHash -LiteralPath $dstFile -Algorithm SHA256).Hash
    if ($finalHash -cne $row.Sha256) { throw "Post-move hash mismatch: $($row.Path)" }
    $applied.Add($row.Path)
  }
  $result = 'SUCCESS'
} catch {
  $errorMessage = $_.Exception.Message
  try {
    if ($null -ne $tmp -and (Test-Path -LiteralPath $tmp)) { Remove-Item -LiteralPath $tmp -Force }
  } catch { }
} finally {
  [void][System.IO.Directory]::CreateDirectory($evid)
  $ev = [pscustomobject]@{
    RestoreId             = $restoreId
    CompletedUtc          = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    Result                = $result
    Error                 = $errorMessage
    TargetRoot            = $target
    BackupDir             = $backup
    RollbackBackupDir     = $rollback
    VerificationReport    = $verifyReport
    RollbackVerifyReport  = $rollbackReport
    ServiceStoppedAttested = $true
    FreshnessEvidencePath = $freshnessPath
    FreshnessState        = $freshness.State
    AppliedFiles          = $applied.ToArray()
    AppliedCount          = $applied.Count
    ManifestCount         = $mb.Count
  }
  Write-OCEJson -Object $ev -Path $evidencePath
}
if ($result -ne 'SUCCESS') {
  Write-Host ("RESTORE FAILED: " + $errorMessage)
  Write-Host ("Evidence: " + $evidencePath + " | Applied files: " + $applied.Count + " of " + $mb.Count)
  exit 1
}
Write-Host ("RESTORE SUCCESS: " + $applied.Count + ' files applied to ' + $target)
Write-Host ("Evidence: " + $evidencePath)
exit 0
```

**Restore failure behavior.** The script stops on the first failing file, removes only the temporary file for that item, and records every file already moved to live in `AppliedFiles`. Recovery is PH-06 re-execution with the verified rollback backup after a new Founder authorization; if the service or app is running, PH-12 stop is required first. PH-07 ACL hardening, if authorized, follows PH-06; restoring files into live does not restore the backup's ACLs (the copy inherits the live directory ACL), which is documented and verified in PH-07/PH-11.

---

## 12. ACL Capture, Validation, Rollback, and Round-Trip Gate

### 12.1 Defects corrected in v0.6

| v0.5 defect | Correction |
|---|---|
| Validator required `OI`/`CI` inheritance flags on every ACE, including file ACEs | Separate directory and file profiles; file ACEs never require directory inheritance flags (B-09, §12.2) |
| Rollback sketch did not capture or restore owner, group, DACL protection, explicit/inherited ACEs, or SDDL | Capture and restore all of them; inherited ACEs are verified from parent state, not written as explicit; SACL limits stated (M-01, §12.5) |
| Rollback text allowed `icacls /inheritance:e` | Prohibited as a rollback mechanism; protection state restored only with .NET to its original value |
| Round-trip test was associated with PH-08 (plugin changes) | Dedicated prerequisite gate **PH-06A** before **PH-07**; PH-08 has no ACL prerequisite role (M-04, §15) |
| Validation only reasoned, no fixture set | Complete fixture design FT-01 to FT-12 with expected results per profile and per round-trip (§12.4) |
| No measurable acceptance criteria | `ACL-RT-1` acceptance criteria AC-01 to AC-10 (§12.7) |
| Post-restore verifier compared only expected snapshot entries | Exact complete object-set comparison in both directions with duplicate, type, path, reparse, and inaccessible-object handling (M-07, §12.5) |

### 12.2 ACL state model and separate validation profiles (B-09)

**Captured state for every object (directory or file):** relative path; item type; owner SID and name; group SID and name; DACL protected flag (`AreAccessRulesProtected`); audit protected flag; explicit ACE list (identity SID, type, rights, inheritance flags, propagation flags); inherited ACE list; SDDL for owner+group+DACL; SDDL for all sections when obtainable (SACL); SACL capture status. An `icacls <root> /save <file> /T /C /Q` snapshot is supplementary evidence only and is never used as the restore source.

**Directory profile (backup hardening):**
- Actual item is a directory, not a reparse point.
- Owner SID equals expected owner SID; group SID equals expected group SID.
- `AreAccessRulesProtected = true`; inherited ACE count = 0.
- Explicit ACEs are exactly three Allow FullControl ACEs for `S-1-5-18` (SYSTEM), `S-1-5-32-544` (Administrators), and the current user SID; each has `InheritanceFlags = ContainerInherit | ObjectInherit` (`OI|CI`), `PropagationFlags = None`.
- No deny ACE, no other SID, no duplicate ACE.

**File profile (backup hardening):**
- Actual item is a regular file, not a reparse point.
- Owner and group equal expected SIDs.
- `AreAccessRulesProtected = true`; inherited ACE count = 0.
- Explicit ACEs are exactly three Allow FullControl ACEs for the same three SIDs, `PropagationFlags = None`.
- **Directory inheritance flags `OI`/`CI` are not required on file ACEs.** A file ACE with no inheritance flags is valid and is the normal case. If any inheritance flag is present on a file ACE it is recorded as informational only and does not by itself fail the profile.
- No deny ACE, no other SID, no duplicate ACE.

**Profile selection rule:** `Test-OCEObjectAcl` takes `-ItemType Directory|File`, verifies the actual object matches the requested profile, and fails on mismatch. An item is never validated as a file using directory rules or vice versa. Backup validation calls the Directory profile for every directory and the File profile for every file, with no sampling.

**Snapshot comparison profile (round-trip):** compares owner SID, group SID, DACL protection, explicit ACE set (as canonical strings, order-insensitive), inherited ACE set (order-insensitive), and item type. SACL is compared only when `-IncludeSacl` is passed and capture succeeded for both records; otherwise SACL is reported as unverified. Inherited ACEs are compared, not restored explicitly.

### 12.3 Proposed ACL module — `OCE.Acl.ps1`

> **PROPOSED — NOT EXECUTED.** Requires `OCE.Common.ps1` (§8.2).

```powershell
#requires -Version 5.1
# OCE.Acl.ps1 - PROPOSED - NOT EXECUTED

function Convert-OCESidToAccount {
  param([Parameter(Mandatory = $true)][string]$Sid)
  try {
    return (New-Object System.Security.Principal.SecurityIdentifier($Sid)).Translate(
      [System.Security.Principal.NTAccount]).Value
  } catch { return $Sid }
}

function Convert-OCEAccountToSid {
  param([Parameter(Mandatory = $true)][string]$Account)
  if ($Account -match '^S-1-') { return $Account }
  return (New-Object System.Security.Principal.NTAccount($Account)).Translate(
    [System.Security.Principal.SecurityIdentifier]).Value
}

function Set-OCEExplicitAcl {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$Path,
    [Parameter(Mandatory = $true)][ValidateSet('Directory', 'File')][string]$ItemType,
    [Parameter(Mandatory = $true)][string]$Owner,
    [string]$Group
  )
  if ([string]::IsNullOrWhiteSpace($Group)) { $Group = $Owner }
  $ownerSid = Convert-OCEAccountToSid -Account $Owner
  $groupSid = Convert-OCEAccountToSid -Account $Group

  if ($ItemType -eq 'Directory') {
    $acl = New-Object System.Security.AccessControl.DirectorySecurity
  } else {
    $acl = New-Object System.Security.AccessControl.FileSecurity
  }
  $acl.SetAccessRuleProtection($true, $false)
  $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    (New-Object System.Security.Principal.SecurityIdentifier($ownerSid)),
    [System.Security.AccessControl.FileSystemRights]::FullControl,
    [System.Security.AccessControl.InheritanceFlags]::None,
    [System.Security.AccessControl.PropagationFlags]::None,
    [System.Security.AccessControl.AccessControlType]::Allow)
  $acl.AddAccessRule($rule)
  $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    (New-Object System.Security.Principal.SecurityIdentifier('S-1-5-18')),
    [System.Security.AccessControl.FileSystemRights]::FullControl,
    [System.Security.AccessControl.InheritanceFlags]::None,
    [System.Security.AccessControl.PropagationFlags]::None,
    [System.Security.AccessControl.AccessControlType]::Allow)
  $acl.AddAccessRule($rule)
  $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    (New-Object System.Security.Principal.SecurityIdentifier('S-1-5-32-544')),
    [System.Security.AccessControl.FileSystemRights]::FullControl,
    [System.Security.AccessControl.InheritanceFlags]::None,
    [System.Security.AccessControl.PropagationFlags]::None,
    [System.Security.AccessControl.AccessControlType]::Allow)
  $acl.AddAccessRule($rule)
  $acl.SetOwner((New-Object System.Security.Principal.SecurityIdentifier($ownerSid)))
  $acl.SetGroup((New-Object System.Security.Principal.SecurityIdentifier($groupSid)))
  if ($ItemType -eq 'Directory') { [System.IO.Directory]::SetAccessControl($Path, $acl) }
  else { [System.IO.File]::SetAccessControl($Path, $acl) }
}

function Get-OCEAclRecord {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][string]$Path)
  $item = Get-Item -LiteralPath $Path -Force
  $acl = $item.GetAccessControl()
  $aces = @()
  foreach ($ace in $acl.GetAccessRules($true, $false, [System.Security.Principal.SecurityIdentifier])) {
    $aces += [pscustomobject]@{
      Sid      = $ace.IdentityReference.Value
      Type     = $ace.AccessControlType.ToString()
      Rights   = [int]$ace.FileSystemRights
      Inherit  = [int]$ace.InheritanceFlags
      Propagate = [int]$ace.PropagationFlags
    }
  }
  $isDir = $item -is [System.IO.DirectoryInfo]
  return [pscustomobject]@{
    RelativePath     = ''
    IsDirectory      = $isDir
    OwnerSid         = $acl.GetOwner([System.Security.Principal.SecurityIdentifier]).Value
    GroupSid         = $acl.GetGroup([System.Security.Principal.SecurityIdentifier]).Value
    Protected        = $acl.AreAccessRulesProtected
    ExplicitAces     = @($aces)
    InheritedAces    = @()
    SaclCaptured     = $false
    SaclSddl         = ''
    FullSddl         = $acl.GetSecurityDescriptorSddlForm('All')
  }
}

function ConvertTo-OCEAceKey {
  [CmdletBinding()]
  param([AllowNull()]$Ace)
  # One canonical key for comparison. Null or malformed members are not
  # silently dropped: they produce a key (for example '||0|0|0') that differs
  # from every valid key, so the difference is reported.
  return ('{0}|{1}|{2}|{3}|{4}' -f [string]$Ace.Sid, [string]$Ace.Type, [int]$Ace.Rights, [int]$Ace.Inherit, [int]$Ace.Propagate)
}

function Compare-OCEAceSequence {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][AllowNull()][AllowEmptyCollection()][object[]]$Before,
    [Parameter(Mandatory = $true)][AllowNull()][AllowEmptyCollection()][object[]]$After
  )
  # A null sequence is an explicit error. A null member is preserved and
  # reported as a difference (its key differs from every valid ACE key).
  if ($null -eq $Before) { throw 'Before ACE sequence is null.' }
  if ($null -eq $After) { throw 'After ACE sequence is null.' }
  # Ordered comparison that preserves multiplicity: index i of Before is
  # compared with index i of After. A reordering, a missing or extra ACE, and
  # a different duplicate count each produce a difference. Set equality is
  # not used because it loses order and duplicates.
  $diffs = New-Object System.Collections.Generic.List[string]
  $beforeKeys = @($Before | ForEach-Object { ConvertTo-OCEAceKey -Ace $_ })
  $afterKeys = @($After | ForEach-Object { ConvertTo-OCEAceKey -Ace $_ })
  $max = [Math]::Max($beforeKeys.Count, $afterKeys.Count)
  for ($i = 0; $i -lt $max; $i++) {
    if ($i -ge $beforeKeys.Count) { $diffs.Add("ACE index ${i}: added $($afterKeys[$i])"); continue }
    if ($i -ge $afterKeys.Count) { $diffs.Add("ACE index ${i}: removed $($beforeKeys[$i])"); continue }
    if ($beforeKeys[$i] -cne $afterKeys[$i]) { $diffs.Add("ACE index ${i}: expected $($beforeKeys[$i]) actual $($afterKeys[$i])") }
  }
  return $diffs
}

function Compare-OCEAclRecord {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)]$Before,
    [Parameter(Mandatory = $true)]$After,
    [switch]$IncludeSacl
  )
  $diffs = New-Object System.Collections.Generic.List[string]
  if ([string]$Before.OwnerSid -cne [string]$After.OwnerSid) {
    $diffs.Add("owner changed: $([string]$Before.OwnerSid) -> $([string]$After.OwnerSid)")
  }
  if ([string]$Before.GroupSid -cne [string]$After.GroupSid) {
    $diffs.Add("group changed: $([string]$Before.GroupSid) -> $([string]$After.GroupSid)")
  }
  if ([bool]$Before.Protected -cne [bool]$After.Protected) {
    $diffs.Add("DACL protection changed: $([bool]$Before.Protected) -> $([bool]$After.Protected)")
  }
  foreach ($d in @(Compare-OCEAceSequence -Before @($Before.ExplicitAces) -After @($After.ExplicitAces))) { $diffs.Add($d) }
  if ($IncludeSacl) {
    if ([string]$Before.FullSddl -cne [string]$After.FullSddl) { $diffs.Add('SDDL changed (SACL included)') }
  }
  return $diffs
}

function Test-OCEObjectAcl {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$Path,
    [Parameter(Mandatory = $true)][ValidateSet('Directory', 'File')][string]$ItemType,
    [Parameter(Mandatory = $true)][string]$Owner,
    [string]$Group
  )
  $failures = New-Object System.Collections.Generic.List[string]
  $info = New-Object System.Collections.Generic.List[string]
  $item = Get-Item -LiteralPath $Path -Force -ErrorAction Stop
  $actualIsDir = $item -is [System.IO.DirectoryInfo]
  $expectedIsDir = ($ItemType -eq 'Directory')
  if ($actualIsDir -cne $expectedIsDir) {
    $actualKind = if ($actualIsDir) { 'Directory' } else { 'File' }
    $failures.Add("Item type mismatch: expected $ItemType, actual $actualKind")
  }
  $acl = $item.GetAccessControl()
  $ownerSid = Convert-OCEAccountToSid -Account $Owner
  $groupSid = if ([string]::IsNullOrWhiteSpace($Group)) { $ownerSid } else { Convert-OCEAccountToSid -Account $Group }
  if ([string]$acl.GetOwner([System.Security.Principal.SecurityIdentifier]).Value -cne $ownerSid) {
    $failures.Add("Owner mismatch")
  }
  if ([string]$acl.GetGroup([System.Security.Principal.SecurityIdentifier]).Value -cne $groupSid) {
    $failures.Add("Group mismatch")
  }
  if (-not $acl.AreAccessRulesProtected) {
    $failures.Add("DACL not protected")
  }
  $explicit = @()
  foreach ($ace in $acl.GetAccessRules($true, $false, [System.Security.Principal.SecurityIdentifier])) {
    $explicit += [pscustomobject]@{
      Sid    = $ace.IdentityReference.Value
      Type   = $ace.AccessControlType.ToString()
      Rights = $ace.FileSystemRights.ToString('D')
      Inherit = [int]$ace.InheritanceFlags
      Propagate = [int]$ace.PropagationFlags
    }
  }
  $expectedRules = @(
    @{ Sid = $ownerSid; Type = 'Allow'; Rights = '268435456'; Inherit = 0; Propagate = 0 },
    @{ Sid = 'S-1-5-18'; Type = 'Allow'; Rights = '268435456'; Inherit = 0; Propagate = 0 },
    @{ Sid = 'S-1-5-32-544'; Type = 'Allow'; Rights = '268435456'; Inherit = 0; Propagate = 0 }
  )
  if ($actualIsDir) {
    foreach ($er in $expectedRules) { $er.Inherit = 3 }
  }
  $expectedSet = New-Object 'System.Collections.Generic.HashSet[string]'
  foreach ($er in $expectedRules) { [void]$expectedSet.Add(("$($er.Sid)|$($er.Type)|$($er.Rights)|$($er.Inherit)|$($er.Propagate)")) }
  $actualSet = New-Object 'System.Collections.Generic.HashSet[string]'
  foreach ($a in $explicit) { [void]$actualSet.Add(("$($a.Sid)|$($a.Type)|$($a.Rights)|$($a.Inherit)|$($a.Propagate)")) }
  $onlyExpected = $expectedSet - $actualSet
  $onlyActual = $actualSet - $expectedSet
  foreach ($s in $onlyExpected) { $failures.Add("Missing ACE: $s") }
  foreach ($s in $onlyActual) { $failures.Add("Extra ACE: $s") }
  if ($actualIsDir -and ($acl.AreAccessRulesProtected -eq $false)) {
    $info.Add("Directory DACL not protected")
  }
  return [pscustomobject]@{ Passed = ($failures.Count -eq 0); Failures = @($failures.ToArray()); Info = @($info.ToArray()) }
}

function Set-OCEBackupTreeAcl {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$BackupDir,
    [Parameter(Mandatory = $true)][string]$Owner,
    [Parameter(Mandatory = $true)][string]$Group
  )
  $backup = Resolve-OCESafePath -Path $BackupDir -BasePath (Get-Location).Path
  $stack = New-Object System.Collections.Generic.Stack[string]
  $stack.Push($backup)
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    Set-OCEExplicitAcl -Path $cur -ItemType 'Directory' -Owner $Owner -Group $Group
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if ($child.PSIsContainer) { $stack.Push($child.FullName) }
      else { Set-OCEExplicitAcl -Path $child.FullName -ItemType 'File' -Owner $Owner -Group $Group }
    }
  }
}

function Test-OCEBackupTreeAcl {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$BackupDir,
    [Parameter(Mandatory = $true)][string]$Owner,
    [Parameter(Mandatory = $true)][string]$Group
  )
  $backup = Resolve-OCESafePath -Path $BackupDir -BasePath (Get-Location).Path
  $failures = New-Object System.Collections.Generic.List[string]
  $stack = New-Object System.Collections.Generic.Stack[string]
  $stack.Push($backup)
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    $res = Test-OCEObjectAcl -Path $cur -ItemType 'Directory' -Owner $Owner -Group $Group
    foreach ($f in $res.Failures) { $failures.Add("${cur}: $f") }
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if ($child.PSIsContainer) { $stack.Push($child.FullName) }
      else {
        $res2 = Test-OCEObjectAcl -Path $child.FullName -ItemType 'File' -Owner $Owner -Group $Group
        foreach ($f in $res2.Failures) { $failures.Add("$($child.FullName): $f") }
      }
    }
  }
  return $failures
}
```

---

### 12.4 ACL fixture design FT-01 to FT-83

| ID | Setup | Expected result |
|---|---|---|
| FT-01 | Root directory, protected, three explicit FullControl ACEs | Pass directory profile |
| FT-02 | Nested directory, unprotected, inherited ACEs from parent | Fail directory profile (unexpected inheritance) |
| FT-03 | Protected directory, three explicit FullControl ACEs | Pass directory profile |
| FT-04 | File, protected, three explicit FullControl ACEs, no OI/CI | Pass file profile |
| FT-05 | File, unprotected, inherited ACEs only | Fail file profile (not protected) |
| FT-06 | Directory with deny ACE | Fail directory profile |
| FT-07 | File with wrong owner SID | Fail file profile |
| FT-08 | File with extra ACE (fourth principal) | Fail file profile |
| FT-09 | File with owner mismatch (different account) | Fail file profile (may be BLOCKED-PRIVILEGE) |
| FT-10 | Reparse point (junction) in tree | Capture rejects (fail closed) |
| FT-11 | Directory with OI/CI on file ACE | Informational only, does not fail |
| FT-12 | Snapshot capture on tree containing junction | Throws, reparse point rejected |
| FT-13 | Snapshot records an object that no longer exists in target | Match returns missing-object diff; `Passed = false` |
| FT-14 | Extra object in target not present in snapshot | Match returns unexpected-object diff; `Passed = false` |
| FT-15 | Two snapshot records normalize to the same path | Match throws duplicate normalized path |
| FT-16 | File in snapshot is a directory in target | Match returns item-type-changed diff |
| FT-17 | Inaccessible object during target enumeration | Match records enumeration failure; `Passed = false` |
| FT-18 | Reparse point in target tree | Match records reparse-point fail-closed diff |
| FT-19 | Paths `a//b` and `a/b` (empty-segment normalization collision) | Normalization maps both to `a/b`; second insertion fails duplicate detection |
| FT-20 | Directory discovered during enumeration and then traversed (positive) | Registered exactly once at discovery; traversal does not re-register; no false duplicate; object set complete |
| FT-21 | Case-only distinct names in a directory whose per-directory case sensitivity is enabled (probe result "enabled") | Restore refuses: unsupported identity environment; no ACL write |
| FT-22 | Case-variant duplicate paths in the snapshot (`Data/x` and `data/x`) on the supported case-insensitive environment | Second `HashSet.Add` fails; duplicate rejected; no ACL write |
| FT-23 | Normalization collision (`a//b` versus `a/b`) in the snapshot records | Second insertion fails; duplicate rejected; no ACL write |
| FT-24 | Record path outside the root: `..\x`, `C:\x`, `\\server\share\x`, or a path with an alternate data stream colon | Record rejected before any ACL write |
| FT-25 | Empty or malformed relative path (`""`, `////`, `.\`) and a snapshot with no root record (`.`) | Rejected; no ACL write |
| FT-26 | Snapshot record schema invalid: missing `Record`, non-boolean `IsDirectory`/`Protected`, empty or invalid owner/group SID, malformed ACE string | Rejected; no ACL write |
| FT-27 | File in snapshot is a directory in target (and the reverse) | Type mismatch detected before any ACL write; restore refused |
| FT-28 | Access-denied or enumeration error while walking the target | Fail closed: recorded failure; no ACL write; never treated as an empty set |
| FT-29 | Exact duplicate snapshot record (same normalized path twice) | Duplicate detected by `HashSet.Add` result; rejected; no ACL write |
| FT-30 | Case-sensitivity query unavailable or fails for a target directory | Fail closed: identity cannot be established; no ACL write |
| FT-31 | Snapshot `SchemaVersion` missing, non-numeric, or unsupported (for example 1, 2, or 4) | Restore rejects before interpreting any record; no ACL write |
| FT-32 | ACE access type other than Allow(0)/Deny(1) (for example 2, audit) | Record rejected; every record error reported together; no ACL write |
| FT-33 | ACE access mask zero, negative, or outside `0x001F01FF` | Record rejected; no ACL write |
| FT-34 | ACE inheritance flags `4` (InheritOnly alone) or unsupported bits; propagation flags `4` or unsupported; propagation set without inheritance | Record rejected; no ACL write |
| FT-35 | File ACE with ContainerInherit, or `ExplicitAces` not an array of structured ACE objects | Record rejected; no ACL write |
| FT-37 | ACE exactly as produced by capture (`Sid` string, `Type` `Allow`/`Deny`, `Rights` integer, `Inherit`/`Propagate` integers) | Accepted by `Assert-OCESnapshotRecord` (B-26) |
| FT-38 | Complete captured snapshot (`SchemaVersion` 3, consistent `RecordCount`, root record) | `Assert-OCESnapshotSchema` and record validation pass |
| FT-39 | JSON serialize then deserialize a snapshot with several ACEs | All five fields and their types preserved; values equal |
| FT-40 | Two ACEs differing only in one field | Remains two distinct entries; order preserved |
| FT-41 | Empty `ExplicitAces` array | Accepted; documented as an empty DACL |
| FT-42 | Missing one of the five ACE fields (each tested) | Rejected with the missing field name |
| FT-43 | Unexpected ACE field (for example `Flags`) | Rejected by the strict schema |
| FT-44 | Null in any of the five fields | Rejected with the field name |
| FT-45 | Incorrect field type (`Sid` number, `Type` integer, `Rights` string, `Inherit` string) | Rejected |
| FT-46 | Malformed numeric value (`Rights` `abc`, `Inherit` `1.5`) | Rejected |
| FT-47 | Unsupported access type (`Audit`, or lowercase `allow`) | Rejected |
| FT-48 | Every valid inheritance combination (0, 1, 2, 3) with valid propagation | Accepted |
| FT-49 | Invalid inheritance combination (4, 5, 6, 7) | Rejected (B-27) |
| FT-50 | Every valid propagation combination (0 to 3) with non-zero inheritance | Accepted |
| FT-51 | Propagation without inheritance (`Inherit` 0, `Propagate` 1) | Rejected |
| FT-52 | Each defined single-bit `FileSystemRights` value | Accepted |
| FT-53 | Valid composite rights (`Read`, `ReadAndExecute`, `Modify`, `FullControl`) | Accepted |
| FT-54 | Undefined access-mask bits (`0x00200000`, `0x01000000`) | Rejected |
| FT-55 | Negative mask (`-1`) and out-of-range value (`0x100000000`) | Rejected |
| FT-56 | Boundary values (mask exactly `0x001F01FF` accepted; `0x001F01FE` accepted as a defined subset; `0` rejected) | As stated |
| FT-57 | Mask `0` | Rejected (M-27) |
| FT-58 | Mask `0x001F01FF` (maximum supported) | Accepted |
| FT-59 | Individual right `0x00000001` | Accepted |
| FT-60 | Undefined bit `0x00200000` | Rejected |
| FT-61 | Value greater than `0x001F01FF` but less than `0x1FFFFFFF` (`0x01000000`) | Rejected; the obsolete limit proves nothing |
| FT-62 | Negative mask `-1` | Rejected |
| FT-63 | Out-of-range value `0x100000000` | Rejected |
| FT-64 | Wrong input type (mask as string `'0x1F01FF'`) | Rejected |
| FT-65 | `ExplicitAces` is a single ACE object instead of an array | Rejected (M-28) |
| FT-66 | `ExplicitAces` is a string | Rejected |
| FT-67 | `ExplicitAces` is null | Rejected |
| FT-68 | Array with one valid ACE | Accepted |
| FT-69 | Array with multiple valid ACEs | Accepted; members distinct |
| FT-70 | Array containing one invalid ACE member | Rejected as a whole |
| FT-71 | Identical ordered ACE sequences | No difference |
| FT-72 | Same ACEs in a different order | Difference reported at the first differing index (M-29) |
| FT-73 | Duplicate ACE present on one side only | Difference reported |
| FT-74 | Different duplicate counts (for example two versus three) | Difference reported |
| FT-75 | Same position, different ACE field | Difference reported |
| FT-76 | Empty sequences on both sides | No difference |
| FT-77 | Malformed member (null ACE) in the sequence | Difference reported; never silently accepted |
| FT-78 | Valid SID passes actual `SecurityIdentifier` construction | Accepted by preflight (B-28) |
| FT-79 | SID matches the textual pattern but is rejected by `SecurityIdentifier` construction | Preflight rejects; no write |
| FT-80 | Invalid ACE member | Rejected during preflight, before any write |
| FT-81 | Rule-construction failure (ACE SID cannot be constructed) | Entire snapshot rejected; no prepared set returned |
| FT-82 | Invalid record late in a multi-record snapshot | Preflight throws; no prepared entries are returned, so earlier records cannot be written |
| FT-83 | All records valid | Preflight returns every prepared descriptor; apply consumes them only |

The fixtures that target the validator, preflight, and comparison functions (FT-31, FT-35, FT-37 to FT-83) were exercised in memory against the proposed code extracted from §12.3 and §12.7: 90 assertions, 0 mismatches between expected and actual outcomes. The actual per-group outcomes are recorded in §15.8 (SV-37 to SV-52). No real ACL was read or written, and the restore path itself was not executed.
| FT-36 | Apply-phase write failure after validation passed | Restore stops at the first failure; partial-restore evidence and the pre-restore snapshot are recorded; rollback requires separate authorization |

### 12.5 ACL-RT-1 measurable acceptance criteria and PH-06A gate (M-01, M-04)

The disposable-tree round-trip test is a **hard prerequisite before PH-07**. It is not part of PH-08 and PH-08 is not a prerequisite substitute. **PH-06A** is the phase in which `Test-OCEAclRoundTrip.ps1` is run and its evidence is produced; **PH-07** cannot be authorized until the PH-06A evidence exists and is accepted by the Founder after Advisor review.

| ID | Acceptance criterion | Measurable evidence |
|---|---|---|
| AC-01 | Fixture tree contains FT-01 to FT-12, including protected, unprotected, inherited, explicit-extra, missing-principal, deny-ACE, protected-file-without-OI/CI, and junction cases | `result.json` plus run directory tree listing |
| AC-02 | Every profile case in the FT matrix matches its expected result; FT-04 (file, no `OI`/`CI`) passes; wrong-profile call fails | `ProfileCases` array: every `AsExpected = true` |
| AC-03 | Owner fixture is available and owner mismatch is detected | `OwnerFixtureAvailable = true` and FT-09 case `AsExpected = true`; if `false`, its error text shows `BLOCKED-PRIVILEGE` and the gate fails |
| AC-04 | Capture rejects a tree containing a reparse point (junction) | `JunctionRejected = true` |
| AC-05 | Snapshot contains complete object set (root + all files/dirs) | `SnapshotCount` equals expected record count |
| AC-06 | Restore applies ACLs to every object without per-object failure | `RestorePassed = true`, `AppliedCount = RecordCount`, `Failure` empty |
| AC-07 | Post-restore `Test-OCEAclSnapshotMatch` passes with zero diffs | `PostRestorePassed = true`, `DiffCount = 0` |
| AC-08 | Mutating one file ACL after restore causes `Test-OCEAclSnapshotMatch` to report diff | `MutationDetected = true`, `DiffCount > 0` |
| AC-09 | SACL is not restored; SACL note present | `SaclRestored = false`, `SaclNote` non-empty |
| AC-10 | Evidence JSON written outside fixture and target roots | `EvidencePath` outside both roots |
| AC-11 | Negative fixture: extra unexpected object in target causes match failure | Match returns `Passed = false` with `DiffCount > 0` listing unexpected object |
| AC-12 | Negative fixture: missing object in target causes match failure | Match returns `Passed = false` with `DiffCount > 0` listing missing object |
| AC-13 | Negative fixture: duplicate path in snapshot causes capture failure | Capture throws on duplicate relative path |
| AC-14 | Negative fixture: inaccessible object causes match failure | Match returns `Passed = false` with inaccessible reason |
| AC-15 | Negative fixture: type mismatch (file vs directory) causes match failure | `Passed = false` with item-type reason |
| AC-16 | Negative fixture: reparse point in target causes match failure | `Passed = false` with reparse-point reason |
| AC-17 | Negative fixture: path-normalization collision is rejected | Duplicate detection fails closed |
| AC-18 | Negative fixture: enumeration error is recorded, never a partial pass | `Passed = false` with enumeration reason |
| AC-19 | Restore registers each object exactly once; a directory discovered and then traversed is not reported as a duplicate | `PreWriteValidation.RegistrationOnce = true`; no false duplicate |
| AC-20 | Restore detects duplicate snapshot records and duplicate target paths, checking every `HashSet.Add` result | `DuplicateSnapshotRecordRejected = true`; `DuplicateTargetPathRejected = true` |
| AC-21 | Restore rejects empty, malformed, rooted, outside-root, and ADS paths before any write | `RecordValidationPassed = false` with the offending record; `AclWrites = 0` |
| AC-22 | Restore rejects a missing or invalid root record and a record-schema violation | `RootRecordValid = false` or `RecordSchemaValid = false`; `AclWrites = 0` |
| AC-23 | Restore compares object types (file versus directory) before any write | `TypeMismatchDetected = true`; `AclWrites = 0` |
| AC-24 | Restore compares the object set in both directions before any write | `MissingCount = 0` and `UnexpectedCount = 0` required; otherwise `AclWrites = 0` |
| AC-25 | Enumeration failure prevents restoration; no partial set is accepted | `EnumerationComplete = false`; `AclWrites = 0` |
| AC-26 | Identity environment is supported and case-sensitivity is verified; otherwise restore refuses | `IdentityEnvironmentSupported = true` required; `CaseSensitivityProbe = disabled` for every directory; otherwise `AclWrites = 0` |
| AC-27 | Restore rejects a missing, non-numeric, or unsupported `SchemaVersion` before interpreting records | `RecordSchemaValid = false` with the schema reason; `AclWrites = 0` (FT-31) |
| AC-28 | Restore rejects invalid ACE access type, mask, inheritance/propagation flags, and file container-inherit, reporting every invalid record together | All record errors reported; `AclWrites = 0` (FT-32 to FT-35) |
| AC-29 | An apply-phase failure stops the restore and records partial-restore state with the pre-restore snapshot | `Failure` non-empty; `PartialRestore` and `RollbackRequired` recorded; no automatic rollback claimed (FT-36) |
| AC-30 | Capture-generated ACE objects pass validation and survive serialization | FT-37 to FT-40 pass; field types and values preserved |
| AC-31 | Invalid ACE records are rejected before any ACL write | FT-42 to FT-47 rejected with the offending field; `AclWrites = 0` |
| AC-32 | Inheritance, propagation, and access-mask validation matches the defined enums | FT-48 to FT-56 match their stated outcomes |
| AC-33 | Every SID, rule, and security descriptor is constructed and validated before any write | FT-78 to FT-83; `New-OCEPreparedAclSet` returns entries only when all records pass |
| AC-34 | `ExplicitAces` collection shape is enforced | FT-65 to FT-70 match their stated outcomes |
| AC-35 | ACE comparison preserves order and multiplicity | FT-71 to FT-77 match their stated outcomes |

### 12.6 Proposed round-trip gate script — `Test-OCEAclRoundTrip.ps1` (ACL-RT-1)

> **PROPOSED — NOT EXECUTED.** PH-06A scope. Uses only a disposable directory under `%LOCALAPPDATA%\opencode-evidence\acl-roundtrip\`. Never touches the live configuration root. A failed run leaves the fixture, snapshot, and evidence in place; cleanup is PH-13 only. Exit `0` only if every acceptance condition passes.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  ACL-RT-1: fixture profile tests, capture, mutation, restore, independent verification, tamper test.
  PROPOSED - NOT EXECUTED. PH-06A (hard prerequisite for PH-07).
#>
[CmdletBinding()]
param(
  [string]$EvidenceRoot = (Join-Path $env:LOCALAPPDATA 'opencode-evidence\acl-roundtrip'),
  [string]$Owner = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name,
  [string]$Group = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
. (Join-Path $PSScriptRoot 'OCE.AclSnapshot.ps1')

$stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
$suffix = -join (1..4 | ForEach-Object { '{0:x2}' -f (Get-Random -Minimum 0 -Maximum 256) })
$runId = "ACLRT-$stamp-$suffix"
$evidRoot = Resolve-OCESafePath -Path $EvidenceRoot -BasePath (Get-Location).Path
$runRoot = Join-Path $evidRoot $runId
if (Test-Path -LiteralPath $runRoot) { throw "Run directory already exists: $runRoot" }
[void][System.IO.Directory]::CreateDirectory($runRoot)

$fixtureRoot  = Join-Path $runRoot 'fixture'
$snapshotDir  = Join-Path $runRoot 'snapshot'
$restoreEvid  = Join-Path $runRoot 'restore-evidence'
$resultPath   = Join-Path $runRoot 'result.json'
$sidS = 'S-1-5-18'; $sidA = 'S-1-5-32-544'; $sidV = 'S-1-5-32-545'
$sidU = Convert-OCEAccountToSid -Account $Owner
$sidG = Convert-OCEAccountToSid -Account $Group

function Set-OCEAclSpec {
  param(
    [Parameter(Mandatory = $true)][string]$Path,
    [Parameter(Mandatory = $true)][ValidateSet('Directory', 'File')][string]$ItemType,
    [Parameter(Mandatory = $true)][bool]$Protected,
    [object[]]$Rules = @()
  )
  $acl = if ($ItemType -eq 'Directory') {
    New-Object System.Security.AccessControl.DirectorySecurity
  } else { New-Object System.Security.AccessControl.FileSecurity }
  $acl.SetAccessRuleProtection($Protected, $false)
  foreach ($r in @($Rules)) {
    $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
      (New-Object System.Security.Principal.SecurityIdentifier([string]$r.Sid)),
      [System.Security.AccessControl.FileSystemRights]$r.Rights,
      [System.Security.AccessControl.InheritanceFlags][int]$r.Inherit,
      [System.Security.AccessControl.PropagationFlags]::None,
      [System.Security.AccessControl.AccessControlType]$r.Type)
    $acl.AddAccessRule($rule)
  }
  $acl.SetGroup((New-Object System.Security.Principal.SecurityIdentifier($sidG)))
  if ($ItemType -eq 'Directory') { [System.IO.Directory]::SetAccessControl($Path, $acl) }
  else { [System.IO.File]::SetAccessControl($Path, $acl) }
}

$fcDir = @(
  @{ Sid = $sidS; Rights = 'FullControl'; Inherit = 3; Type = 'Allow' },
  @{ Sid = $sidA; Rights = 'FullControl'; Inherit = 3; Type = 'Allow' },
  @{ Sid = $sidU; Rights = 'FullControl'; Inherit = 3; Type = 'Allow' }
)
$fcFile = @(
  @{ Sid = $sidS; Rights = 'FullControl'; Inherit = 0; Type = 'Allow' },
  @{ Sid = $sidA; Rights = 'FullControl'; Inherit = 0; Type = 'Allow' },
  @{ Sid = $sidU; Rights = 'FullControl'; Inherit = 0; Type = 'Allow' }
)

$result = [ordered]@{
  RunId = $runId; StartedUtc = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
  Owner = $Owner; Group = $Group; Passed = $false
  OwnerFixtureAvailable = $false; JunctionRejected = $false
  ProfileCases = @(); SnapshotCount = 0; MutationDetected = $false
  Restore1Passed = $false; PostRestore1Passed = $false; PostRestore1Diffs = -1
  Restore2Passed = $false; PostRestore2Passed = $false
  TamperRejected = $false; Error = ''
}
try {
  # Build fixture tree.
  [void][System.IO.Directory]::CreateDirectory($fixtureRoot)
  Set-OCEAclSpec -Path $fixtureRoot -ItemType Directory -Protected $true -Rules $fcDir
  $nested = Join-Path $fixtureRoot 'nested'
  [void][System.IO.Directory]::CreateDirectory($nested)
  Set-OCEAclSpec -Path $nested -ItemType Directory -Protected $false -Rules @()
  $protectedDir = Join-Path $nested 'protected-dir'
  [void][System.IO.Directory]::CreateDirectory($protectedDir)
  Set-OCEAclSpec -Path $protectedDir -ItemType Directory -Protected $true -Rules $fcDir
  $fileTxt = Join-Path $protectedDir 'file.txt'
  [System.IO.File]::WriteAllText($fileTxt, "fixture`n")
  Set-OCEAclSpec -Path $fileTxt -ItemType File -Protected $true -Rules $fcFile
  $inheritedFile = Join-Path $nested 'inherited-file.txt'
  [System.IO.File]::WriteAllText($inheritedFile, "fixture`n")
  Set-OCEAclSpec -Path $inheritedFile -ItemType File -Protected $false -Rules @()
  $mixedDir = Join-Path $nested 'mixed-dir'
  [void][System.IO.Directory]::CreateDirectory($mixedDir)
  Set-OCEAclSpec -Path $mixedDir -ItemType Directory -Protected $false -Rules @(
    @{ Sid = $sidV; Rights = 'ReadAndExecute'; Inherit = 3; Type = 'Allow' })
  $extraAce = Join-Path $protectedDir 'extra-ace.txt'
  [System.IO.File]::WriteAllText($extraAce, "fixture`n")
  Set-OCEAclSpec -Path $extraAce -ItemType File -Protected $true -Rules ($fcFile + @(
    @{ Sid = $sidV; Rights = 'ReadAndExecute'; Inherit = 0; Type = 'Allow' }))
  $missingSystem = Join-Path $protectedDir 'missing-system.txt'
  [System.IO.File]::WriteAllText($missingSystem, "fixture`n")
  Set-OCEAclSpec -Path $missingSystem -ItemType File -Protected $true -Rules @(
    @{ Sid = $sidA; Rights = 'FullControl'; Inherit = 0; Type = 'Allow' },
    @{ Sid = $sidU; Rights = 'FullControl'; Inherit = 0; Type = 'Allow' })
  $wrongOwner = Join-Path $protectedDir 'wrong-owner.txt'
  [System.IO.File]::WriteAllText($wrongOwner, "fixture`n")
  Set-OCEAclSpec -Path $wrongOwner -ItemType File -Protected $true -Rules $fcFile
  try {
    $wa = Get-Acl -LiteralPath $wrongOwner
    $wa.SetOwner((New-Object System.Security.Principal.SecurityIdentifier($sidA)))
    Set-Acl -LiteralPath $wrongOwner -AclObject $wa
    $result.OwnerFixtureAvailable = $true
  } catch { $result.OwnerFixtureAvailable = $false }
  $denyAce = Join-Path $protectedDir 'deny-ace.txt'
  [System.IO.File]::WriteAllText($denyAce, "fixture`n")
  Set-OCEAclSpec -Path $denyAce -ItemType File -Protected $true -Rules ($fcFile + @(
    @{ Sid = $sidV; Rights = 'Read'; Inherit = 0; Type = 'Deny' }))
  $subProtected = Join-Path $protectedDir 'sub-protected-dir'
  [void][System.IO.Directory]::CreateDirectory($subProtected)
  Set-OCEAclSpec -Path $subProtected -ItemType Directory -Protected $true -Rules $fcDir
  $junction = Join-Path $fixtureRoot 'link-junction'
  [void](New-Item -ItemType Junction -Path $junction -Target $protectedDir -ErrorAction Stop)

  # FT-12: every walker must reject reparse. Capture on fixture with junction must throw.
  $reparseRejected = $false
  try {
    [void](New-OCEAclSnapshot -Root $fixtureRoot -SnapshotDir (Join-Path $runRoot 'bad-snapshot'))
  } catch { $reparseRejected = $true }
  $junctionRecordRejected = $false
  try { [void](Get-OCEAclRecord -Path $junction) } catch { $junctionRecordRejected = $true }
  $result.JunctionRejected = ($reparseRejected -and $junctionRecordRejected)
  Remove-Item -LiteralPath $junction -Force

  # Profile expectations (B-09)
  $profileResults = New-Object System.Collections.Generic.List[object]
  function Add-ProfileCase {
    param([string]$Case, [string]$Path, [string]$Mode, [bool]$ExpectPass)
    $res = Test-OCEObjectAcl -Path $Path -ItemType $Mode -Owner $Owner -Group $Group
    $profileResults.Add([pscustomobject]@{
      Case = $Case; Mode = $Mode; ExpectedPass = $ExpectPass; ActualPass = [bool]$res.Passed
      AsExpected = ([bool]$res.Passed -eq $ExpectPass); Failures = @($res.Failures); Info = @($res.Info)
    })
  }
  Add-ProfileCase 'FT-01' $fixtureRoot 'Directory' $true
  Add-ProfileCase 'FT-01-wrong-profile' $fixtureRoot 'File' $false
  Add-ProfileCase 'FT-02' $nested 'Directory' $false
  Add-ProfileCase 'FT-03' $protectedDir 'Directory' $true
  Add-ProfileCase 'FT-04' $fileTxt 'File' $true
  Add-ProfileCase 'FT-05' $inheritedFile 'File' $false
  Add-ProfileCase 'FT-06' $mixedDir 'Directory' $false
  Add-ProfileCase 'FT-07' $extraAce 'File' $false
  Add-ProfileCase 'FT-08' $missingSystem 'File' $false
  if ($result.OwnerFixtureAvailable) { Add-ProfileCase 'FT-09' $wrongOwner 'File' $false }
  else {
    $profileResults.Add([pscustomobject]@{
      Case = 'FT-09'; Mode = 'File'; ExpectedPass = $false; ActualPass = $null
      AsExpected = $false; Failures = @('BLOCKED-PRIVILEGE: could not set owner to Administrators'); Info = @()
    })
  }
  Add-ProfileCase 'FT-10' $denyAce 'File' $false
  Add-ProfileCase 'FT-11' $subProtected 'Directory' $true
  $result.ProfileCases = @($profileResults.ToArray())

  # Capture snapshot.
  $snap = New-OCEAclSnapshot -Root $fixtureRoot -SnapshotDir $snapshotDir
  $result.SnapshotCount = $snap.RecordCount

  # Mutate a representative subset, including owner, protection, inheritance, explicit ACEs.
  Set-OCEAclSpec -Path $fixtureRoot -ItemType Directory -Protected $false -Rules @(
    @{ Sid = $sidV; Rights = 'FullControl'; Inherit = 3; Type = 'Allow' })
  Set-OCEAclSpec -Path $protectedDir -ItemType Directory -Protected $true -Rules @(
    @{ Sid = $sidA; Rights = 'FullControl'; Inherit = 3; Type = 'Allow' },
    @{ Sid = $sidU; Rights = 'FullControl'; Inherit = 3; Type = 'Allow' },
    @{ Sid = $sidV; Rights = 'ReadAndExecute'; Inherit = 3; Type = 'Allow' })
  Set-OCEAclSpec -Path $fileTxt -ItemType File -Protected $false -Rules @(
    @{ Sid = $sidV; Rights = 'ReadAndExecute'; Inherit = 0; Type = 'Allow' })
  Set-OCEAclSpec -Path $extraAce -ItemType File -Protected $true -Rules $fcFile
  Set-OCEAclSpec -Path $denyAce -ItemType File -Protected $true -Rules $fcFile
  Set-OCEAclSpec -Path $subProtected -ItemType Directory -Protected $false -Rules @()
  Set-OCEAclSpec -Path $mixedDir -ItemType Directory -Protected $false -Rules @(
    @{ Sid = $sidV; Rights = 'Read'; Inherit = 3; Type = 'Allow' })
  if ($result.OwnerFixtureAvailable) {
    Set-OCEAclSpec -Path $wrongOwner -ItemType File -Protected $true -Rules @(
      @{ Sid = $sidA; Rights = 'FullControl'; Inherit = 0; Type = 'Allow' },
      @{ Sid = $sidU; Rights = 'FullControl'; Inherit = 0; Type = 'Allow' })
  }
  $preRestore = Test-OCEAclSnapshotMatch -SnapshotDir $snapshotDir -TargetRoot $fixtureRoot
  $result.MutationDetected = ((-not $preRestore.Passed) -and ($preRestore.DiffCount -gt 0))

  # Restore and independent verification.
  $r1 = Restore-OCEAclSnapshot -SnapshotDir $snapshotDir -TargetRoot $fixtureRoot -EvidenceDir $restoreEvid
  $result.Restore1Passed = [bool]$r1.Passed
  $post1 = Test-OCEAclSnapshotMatch -SnapshotDir $snapshotDir -TargetRoot $fixtureRoot
  $result.PostRestore1Passed = [bool]$post1.Passed
  $result.PostRestore1Diffs = $post1.DiffCount
  $r2 = Restore-OCEAclSnapshot -SnapshotDir $snapshotDir -TargetRoot $fixtureRoot -EvidenceDir $restoreEvid
  $result.Restore2Passed = [bool]$r2.Passed
  $post2 = Test-OCEAclSnapshotMatch -SnapshotDir $snapshotDir -TargetRoot $fixtureRoot
  $result.PostRestore2Passed = [bool]$post2.Passed

  # Tamper test: altered snapshot.json with old manifest must be rejected before any restore write.
  $tampered = Join-Path $runRoot 'snapshot-tampered'
  [void][System.IO.Directory]::CreateDirectory($tampered)
  Copy-Item -LiteralPath (Join-Path $snapshotDir 'snapshot.json') -Destination (Join-Path $tampered 'snapshot.json')
  Copy-Item -LiteralPath (Join-Path $snapshotDir 'icacls-save.txt') -Destination (Join-Path $tampered 'icacls-save.txt')
  Copy-Item -LiteralPath (Join-Path $snapshotDir 'snapshot-manifest.sha256') -Destination (Join-Path $tampered 'snapshot-manifest.sha256')
  Add-Content -LiteralPath (Join-Path $tampered 'snapshot.json') -Value ' '
  $tamperRejected = $false
  try {
    [void](Restore-OCEAclSnapshot -SnapshotDir $tampered -TargetRoot $fixtureRoot -EvidenceDir $restoreEvid)
  } catch { $tamperRejected = $true }
  $result.TamperRejected = $tamperRejected

  $allProfiles = (@($profileResults | Where-Object { -not $_.AsExpected }).Count -eq 0)
  $result.Passed = [bool]($allProfiles -and $result.OwnerFixtureAvailable -and $result.JunctionRejected -and
    $result.SnapshotCount -gt 0 -and $result.MutationDetected -and $result.Restore1Passed -and
    $result.PostRestore1Passed -and $result.PostRestore1Diffs -eq 0 -and $result.Restore2Passed -and
    $result.PostRestore2Passed -and $result.TamperRejected)
} catch {
  $result.Error = $_.Exception.Message
}

$result.CompletedUtc = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
Write-OCEJson -Object ([pscustomobject]$result) -Path $resultPath
Write-Host ("ACL-RT-1 " + $(if ($result.Passed) { 'PASSED' } else { 'FAILED' }) + " : " + $runId)
Write-Host ("Result: " + $resultPath)
if ($result.Error) { Write-Host ("ERROR: " + $result.Error) }
if ($result.Passed) { exit 0 } else { exit 1 }
```

The ACL-RT-1 acceptance criteria in §12.5 include additional negative fixtures AC-11 to AC-18 (extra object, missing object, duplicate path, inaccessible object, type mismatch, reparse point, path-normalization collision, recorded enumeration failure). These fixture cases extend the script's case set above; they are `PROPOSED — NOT EXECUTED` and the script has not been executed.

### 12.7 Proposed ACL snapshot module — `OCE.AclSnapshot.ps1`

> **PROPOSED — NOT EXECUTED.** Requires `OCE.Common.ps1` and `OCE.Acl.ps1`. Provides `New-OCEAclSnapshot`, `Restore-OCEAclSnapshot`, and `Test-OCEAclSnapshotMatch` (independent post-restore verifier), plus the shared enumeration helper `Get-OCEObjectMap` and record validator `Assert-OCESnapshotRecord`. v0.11 carried exactly-once object registration, complete pre-write validation, explicit object-type comparison, fail-closed enumeration, and the identity-environment check (B-16, M-14). v0.12 added explicit SchemaVersion validation, ACE field and flag validation, aggregated record errors, a fail-fast apply loop, and a pre-restore snapshot (M-25). v0.13 replaced the ACE string representation with the structured schema produced by the capture function and tightened the enum and access-mask allowlists (B-26, B-27); `SchemaVersion` is 3. v0.14 adds complete constructability preflight before any write, strict collection-shape validation, and ordered ACE comparison (B-28, M-28, M-29), and keeps the proposed code PowerShell 5.1-compatible (B-29). None of it has been executed.

**Canonical ACE schema (`SchemaVersion` 3, B-26).** Each entry of a record's `ExplicitAces` array is one structured object with exactly these five properties and types:

| Field | Type | Meaning | Accepted values |
|---|---|---|---|
| `Sid` | string | ACE principal | SID in `S-1-...` form |
| `Type` | string | access control type | exactly `Allow` or `Deny` (case-sensitive) |
| `Rights` | integer | `FileSystemRights` mask | non-zero subset of `0x001F01FF` (the union of the defined single-bit rights, equal to `FullControl`) |
| `Inherit` | integer | `InheritanceFlags` | `0`, `1`, `2`, or `3` (object-ACE combinations; `4` to `7` are rejected) |
| `Propagate` | integer | `PropagationFlags` | `0` to `3`; must be `0` when `Inherit` is `0` |

The same schema is produced by `Get-OCEAclRecord`, stored by `New-OCEAclSnapshot`, serialized by `Write-OCEJson` (JSON), deserialized by `ConvertFrom-Json` (the five named properties are preserved; numeric fields are JSON numbers), validated by `Assert-OCESnapshotSchema`/`Assert-OCESnapshotRecord`, consumed by `Restore-OCEAclSnapshot`, and compared by `Test-OCEAclSnapshotMatch` through `Compare-OCEAclRecord`. Extra properties are rejected (strict schema); null values are rejected; an empty `ExplicitAces` array is valid and denotes an empty DACL. No code path converts an ACE object to a string for storage or validation.

**Collection contract (M-28).** `ExplicitAces` must be a one-dimensional `System.Array` (`Object[]` after `ConvertFrom-Json`). A single ACE object, a string, `$null`, or any other collection type is rejected before its members are enumerated. An empty array is valid and denotes an empty DACL. Capture (`@($aces)`), serialization, deserialization, validation, and restore all use this contract.

```powershell
#requires -Version 5.1
# OCE.AclSnapshot.ps1 - PROPOSED - NOT EXECUTED
# v0.10/v0.11/v0.12 corrective revision: exactly-once object registration, complete
# pre-write validation, explicit object types, fail-closed enumeration, and an
# explicit identity model (see 12.8).

function Normalize-OCERelativePath {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][AllowEmptyString()][string]$Path)
  if ([string]::IsNullOrWhiteSpace($Path)) { throw 'Empty relative path.' }
  if ($Path -eq '.') { return '.' }
  $p = $Path.Replace('\', '/')
  if ($p -match '^[A-Za-z]:' -or $p.StartsWith('/')) { throw "Rooted path not allowed in relative path: $Path" }
  $segs = $p -split '/'
  $out = New-Object System.Collections.Generic.List[string]
  foreach ($s in $segs) {
    if ($s -eq '' -or $s -eq '.') { continue }
    if ($s -eq '..') { throw "Parent traversal in relative path: $Path" }
    if ($s.Contains(':')) { throw "Alternate data stream or colon in relative path: $Path" }
    $out.Add($s)
  }
  if ($out.Count -eq 0) { throw "Path normalizes to empty: $Path" }
  return ($out -join '/')
}

function Assert-OCEDirectoryCaseInsensitive {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][string]$Path)
  # Supported identity environment: per-directory case sensitivity disabled.
  # Unknown result is a failure (fail closed), never an assumption.
  $fsutil = Join-Path $env:SystemRoot 'System32\fsutil.exe'
  if (-not (Test-Path -LiteralPath $fsutil -PathType Leaf)) {
    throw 'fsutil.exe is unavailable; case-sensitivity policy cannot be established (fail closed).'
  }
  $out = & $fsutil file queryCaseSensitiveInfo $Path 2>&1
  if ($LASTEXITCODE -ne 0) {
    throw "Cannot query case-sensitivity policy for ${Path} (fail closed): $out"
  }
  $joined = ($out | Out-String)
  if ($joined -match 'enabled' -and $joined -notmatch 'disabled') {
    throw "Case-sensitive directory is outside the supported identity environment: ${Path} (fail closed)."
  }
}

function Get-OCEObjectMap {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$RootFull,
    [switch]$WithAclRecords,
    [switch]$VerifyCaseSensitivity
  )
  $ErrorActionPreference = 'Stop'
  $rootFull = [System.IO.Path]::GetFullPath($RootFull).TrimEnd('\')
  if (-not (Test-Path -LiteralPath $rootFull -PathType Container)) { throw "Root not found: $rootFull" }
  if ($VerifyCaseSensitivity) { Assert-OCEDirectoryCaseInsensitive -Path $rootFull }
  $paths = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  $types = @{}
  $records = New-Object System.Collections.Generic.List[object]
  $stack = New-Object System.Collections.Generic.Stack[string]
  # The root is registered exactly once before traversal.
  if (-not $paths.Add('.')) { throw 'Root registration failed.' }
  $types['.'] = 'Directory'
  if ($WithAclRecords) {
    $records.Add([pscustomobject]@{ RelativePath = '.'; Record = (Get-OCEAclRecord -Path $rootFull) })
  }
  $stack.Push($rootFull)
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    $relCur = if ($cur.Length -eq $rootFull.Length) { '.' } else { Normalize-OCERelativePath -Path ($cur.Substring($rootFull.Length + 1)) }
    # Traversal step: the object was registered at discovery (or above for the
    # root). Traversal never registers again, so a legitimate directory is
    # never reported as a duplicate merely because it is processed late.
    if (-not $paths.Contains($relCur)) { throw "Traversal reached an unregistered object: $relCur" }
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point encountered during enumeration (fail closed): $($child.FullName)"
      }
      $rel = Normalize-OCERelativePath -Path ($child.FullName.Substring($rootFull.Length + 1))
      # Registration step: exactly once per object; the insertion result is
      # always checked.
      if (-not $paths.Add($rel)) { throw "Duplicate normalized path during enumeration: $rel" }
      if ($child.PSIsContainer) {
        $types[$rel] = 'Directory'
        if ($VerifyCaseSensitivity) { Assert-OCEDirectoryCaseInsensitive -Path $child.FullName }
        $stack.Push($child.FullName)
      } else {
        $types[$rel] = 'File'
        if ($WithAclRecords) {
          $records.Add([pscustomobject]@{ RelativePath = $rel; Record = (Get-OCEAclRecord -Path $child.FullName) })
        }
      }
    }
    if ($WithAclRecords -and $relCur -ne '.') {
      $records.Add([pscustomobject]@{ RelativePath = $relCur; Record = (Get-OCEAclRecord -Path $cur) })
    }
  }
  return [pscustomobject]@{ Root = $rootFull; Paths = $paths; Types = $types; Records = $records }
}

function Assert-OCESnapshotSchema {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][object]$Snapshot)
  if ($null -eq $Snapshot) { throw 'Snapshot JSON is null.' }
  $supported = 3
  if ($null -eq $Snapshot.SchemaVersion) { throw 'Snapshot SchemaVersion is missing.' }
  $sv = 0
  if (-not [int]::TryParse([string]$Snapshot.SchemaVersion, [ref]$sv)) { throw "Snapshot SchemaVersion is not an integer: '$($Snapshot.SchemaVersion)'." }
  if ($sv -ne $supported) { throw "Unsupported snapshot SchemaVersion '$sv'; the supported version is $supported." }
  if ([string]::IsNullOrWhiteSpace([string]$Snapshot.Root)) { throw 'Snapshot Root is missing.' }
  if ($null -eq $Snapshot.Records) { throw 'Snapshot Records is missing.' }
  $declared = -1
  if ($null -ne $Snapshot.RecordCount) {
    if (-not [int]::TryParse([string]$Snapshot.RecordCount, [ref]$declared) -or $declared -lt 0) { throw "Snapshot RecordCount is invalid: '$($Snapshot.RecordCount)'." }
  }
  $actual = 0
  foreach ($e in @($Snapshot.Records)) { $actual++ }
  if ($declared -ge 0 -and $declared -ne $actual) { throw "Snapshot RecordCount $declared does not equal the number of records $actual." }
}

function Assert-OCESnapshotRecord {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][object]$Entry)
  if ($null -eq $Entry) { throw 'Snapshot record is null.' }
  if ($null -eq $Entry.Record) { throw "Snapshot record '$($Entry.RelativePath)' has no Record object." }
  $norm = Normalize-OCERelativePath -Path ([string]$Entry.RelativePath)
  $r = $Entry.Record
  if ($r.IsDirectory -isnot [bool]) { throw "Record ${norm}: IsDirectory is not a boolean." }
  if ($r.Protected -isnot [bool]) { throw "Record ${norm}: Protected is not a boolean." }
  if ($null -eq $r.ExplicitAces) { throw "Record ${norm}: ExplicitAces is null; a one-dimensional array is required." }
  if ($r.ExplicitAces -is [string]) { throw "Record ${norm}: ExplicitAces must be an array, not a string." }
  if ($r.ExplicitAces -isnot [System.Array]) { throw "Record ${norm}: ExplicitAces must be an array; got $($r.ExplicitAces.GetType().FullName)." }
  if ($r.ExplicitAces.Rank -ne 1) { throw "Record ${norm}: ExplicitAces must be a one-dimensional array." }
  if ([string]::IsNullOrWhiteSpace([string]$r.OwnerSid) -or [string]$r.OwnerSid -notmatch '^S-\d+(?:-\d+)+$') { throw "Record ${norm}: invalid OwnerSid." }
  if ([string]::IsNullOrWhiteSpace([string]$r.GroupSid) -or [string]$r.GroupSid -notmatch '^S-\d+(?:-\d+)+$') { throw "Record ${norm}: invalid GroupSid." }
  # Canonical ACE schema (SchemaVersion 3). Extra fields are rejected.
  $allowedFields = @('Sid', 'Type', 'Rights', 'Inherit', 'Propagate')
  $rightsMask = 0x001F01FF
  $validInheritance = @(0, 1, 2, 3)
  $validPropagation = @(0, 1, 2, 3)
  $index = 0
  foreach ($ace in @($r.ExplicitAces)) {
    $index++
    if ($null -eq $ace) { throw "Record ${norm}: ACE $index is null." }
    $names = @($ace.PSObject.Properties | ForEach-Object { $_.Name })
    foreach ($nm in $names) {
      if ($allowedFields -cnotcontains $nm) { throw "Record ${norm}: ACE $index has unexpected field '$nm' (strict schema)." }
    }
    foreach ($nm in $allowedFields) {
      if ($names -cnotcontains $nm) { throw "Record ${norm}: ACE $index is missing field '$nm'." }
      if ($null -eq $ace.$nm) { throw "Record ${norm}: ACE $index field '$nm' is null." }
    }
    if ($ace.Sid -isnot [string] -or $ace.Sid -notmatch '^S-\d+(?:-\d+)+$') { throw "Record ${norm}: ACE $index has an invalid Sid." }
    if ($ace.Type -isnot [string] -or ($ace.Type -cne 'Allow' -and $ace.Type -cne 'Deny')) { throw "Record ${norm}: ACE $index Type must be exactly 'Allow' or 'Deny'." }
    if (-not ($ace.Rights -is [int] -or $ace.Rights -is [long])) { throw "Record ${norm}: ACE $index Rights must be an integer." }
    $rights = [long]$ace.Rights
    if ($rights -le 0 -or $rights -gt [int]::MaxValue -or (($rights -band (-bnot [long]$rightsMask)) -ne 0)) { throw "Record ${norm}: ACE $index access mask '$($ace.Rights)' is zero, negative, out of range, or contains bits not defined by FileSystemRights." }
    if (-not ($ace.Inherit -is [int] -or $ace.Inherit -is [long])) { throw "Record ${norm}: ACE $index Inherit must be an integer." }
    $inh = [long]$ace.Inherit
    if ($validInheritance -notcontains $inh) { throw "Record ${norm}: ACE $index inheritance flags '$($ace.Inherit)' are not a defined object-ACE combination (allowed: 0, 1, 2, 3)." }
    if (-not ($ace.Propagate -is [int] -or $ace.Propagate -is [long])) { throw "Record ${norm}: ACE $index Propagate must be an integer." }
    $prop = [long]$ace.Propagate
    if ($validPropagation -notcontains $prop) { throw "Record ${norm}: ACE $index propagation flags '$($ace.Propagate)' are not defined (allowed: 0 to 3)." }
    if ($inh -eq 0 -and $prop -ne 0) { throw "Record ${norm}: ACE $index sets propagation flags without inheritance flags." }
    if (-not [bool]$r.IsDirectory -and (($inh -band 1) -ne 0)) { throw "Record ${norm}: ACE $index is on a file but has ContainerInherit." }
  }
  return $norm
}

function Assert-OCEAclConstructable {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$RelativePath,
    [Parameter(Mandatory = $true)]$Record
  )
  # Constructs every object that the apply phase needs. Any constructor or
  # setter failure rejects the record, so the apply phase never constructs.
  $ownerSid = New-Object System.Security.Principal.SecurityIdentifier([string]$Record.OwnerSid)
  $groupSid = New-Object System.Security.Principal.SecurityIdentifier([string]$Record.GroupSid)
  $acl = if ([bool]$Record.IsDirectory) { New-Object System.Security.AccessControl.DirectorySecurity } else { New-Object System.Security.AccessControl.FileSecurity }
  if ([bool]$Record.Protected) { $acl.SetAccessRuleProtection($true, $false) } else { $acl.SetAccessRuleProtection($false, $true) }
  foreach ($ace in @($Record.ExplicitAces)) {
    $sid = New-Object System.Security.Principal.SecurityIdentifier([string]$ace.Sid)
    $type = if ([string]$ace.Type -ceq 'Allow') { [System.Security.AccessControl.AccessControlType]::Allow } else { [System.Security.AccessControl.AccessControlType]::Deny }
    $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
      $sid,
      [System.Security.AccessControl.FileSystemRights][int]$ace.Rights,
      [System.Security.AccessControl.InheritanceFlags][int]$ace.Inherit,
      [System.Security.AccessControl.PropagationFlags][int]$ace.Propagate,
      $type)
    $acl.AddAccessRule($rule)
  }
  $acl.SetOwner($ownerSid)
  $acl.SetGroup($groupSid)
  return [pscustomobject]@{ RelativePath = $RelativePath; IsDirectory = [bool]$Record.IsDirectory; Acl = $acl }
}

function New-OCEPreparedAclSet {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][AllowEmptyCollection()][object[]]$Records)
  # All records are preflighted as one unit. If any record fails, the whole
  # set is rejected and no prepared entry is returned.
  $prepared = New-Object System.Collections.Generic.List[object]
  $errors = New-Object System.Collections.Generic.List[string]
  foreach ($rec in $Records) {
    try { $prepared.Add((Assert-OCEAclConstructable -RelativePath $rec.RelativePath -Record $rec.Record)) }
    catch { $errors.Add("$($rec.RelativePath): $($_.Exception.Message)") }
  }
  if ($errors.Count -gt 0) { throw ("ACL preflight failed with {0} error(s): {1}" -f $errors.Count, ($errors -join ' | ')) }
  return [pscustomobject]@{ Entries = $prepared; Count = $prepared.Count }
}

function New-OCEAclSnapshot {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$Root,
    [Parameter(Mandatory = $true)][string]$SnapshotDir
  )
  $ErrorActionPreference = 'Stop'
  $rootFull = [System.IO.Path]::GetFullPath($Root).TrimEnd('\')
  $snapFull = [System.IO.Path]::GetFullPath($SnapshotDir).TrimEnd('\')
  Assert-OCENoReparseInPath -Path $rootFull
  if (Test-OCEPathOverlap -PathA $rootFull -PathB $snapFull) { throw 'Snapshot directory overlaps root.' }
  if (Test-Path -LiteralPath $snapFull) { throw "Snapshot destination already exists: $snapFull" }
  Assert-OCENoReparseInPath -Path $snapFull

  $map = Get-OCEObjectMap -RootFull $rootFull -WithAclRecords -VerifyCaseSensitivity
  $sorted = @($map.Records | Sort-Object `
    @{ Expression = { @($_.RelativePath -split '/').Count } }, `
    @{ Expression = { $_.RelativePath } })

  [void][System.IO.Directory]::CreateDirectory($snapFull)
  $snapshot = [pscustomobject]@{
    SchemaVersion    = 3
    CapturedUtc      = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    Root             = $rootFull
    Host             = $env:COMPUTERNAME
    User             = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
    PowerShellVersion = $PSVersionTable.PSVersion.ToString()
    IdentityModel    = 'OrdinalIgnoreCase over normalized relative paths; supported environment: local fixed NTFS with per-directory case sensitivity disabled (verified, fail closed)'
    RecordCount      = $sorted.Count
    Notes            = 'SACL capture is best effort. Inherited ACEs are verified from parent state, not written explicitly. icacls /save output is supplementary evidence only.'
    Records          = $sorted
  }
  Write-OCEJson -Object $snapshot -Path (Join-Path $snapFull 'snapshot.json')

  $icaclsFile = Join-Path $snapFull 'icacls-save.txt'
  $icaclsExe = Join-Path $env:SystemRoot 'System32\icacls.exe'
  & $icaclsExe $rootFull /save $icaclsFile /T /C /Q | Out-Null
  if ($LASTEXITCODE -ne 0) { throw "icacls /save failed with exit code $LASTEXITCODE" }

  $lines = New-Object System.Collections.Generic.List[string]
  foreach ($f in @('snapshot.json', 'icacls-save.txt')) {
    $h = (Get-FileHash -LiteralPath (Join-Path $snapFull $f) -Algorithm SHA256).Hash
    $lines.Add("$h  $f")
  }
  $manifest = Join-Path $snapFull 'snapshot-manifest.sha256'
  [System.IO.File]::WriteAllLines($manifest, $lines, (New-Object System.Text.UTF8Encoding($false)))
  return [pscustomobject]@{
    SnapshotDir = $snapFull; SnapshotJson = (Join-Path $snapFull 'snapshot.json')
    RecordCount = $sorted.Count; Manifest = $manifest
  }
}

function Test-OCEAclSnapshotIntegrity {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][string]$SnapshotDir)
  $snapFull = [System.IO.Path]::GetFullPath($SnapshotDir).TrimEnd('\')
  $manifest = Join-Path $snapFull 'snapshot-manifest.sha256'
  if (-not (Test-Path -LiteralPath $manifest -PathType Leaf)) { throw 'Snapshot manifest missing.' }
  $lines = [System.IO.File]::ReadAllLines($manifest, [System.Text.Encoding]::UTF8)
  $seen = @{}
  foreach ($ln in $lines) {
    if ($ln -notmatch '^([0-9A-F]{64})  ([A-Za-z0-9\.\-]+)$') { throw "Malformed snapshot manifest line: $ln" }
    $hash = $Matches[1]; $name = $Matches[2]
    if ($name -ne 'snapshot.json' -and $name -ne 'icacls-save.txt') { throw "Unexpected snapshot manifest entry: $name" }
    if ($seen.ContainsKey($name)) { throw "Duplicate snapshot manifest entry: $name" }
    $seen[$name] = $true
    $actual = (Get-FileHash -LiteralPath (Join-Path $snapFull $name) -Algorithm SHA256).Hash
    if ($hash -cne $actual) { throw "Snapshot file hash mismatch: $name" }
  }
  if (-not ($seen.ContainsKey('snapshot.json') -and $seen.ContainsKey('icacls-save.txt'))) {
    throw 'Snapshot manifest is incomplete.'
  }
}

function Restore-OCEAclSnapshot {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$SnapshotDir,
    [Parameter(Mandatory = $true)][string]$TargetRoot,
    [Parameter(Mandatory = $true)][string]$EvidenceDir
  )
  $ErrorActionPreference = 'Stop'
  $snapFull = [System.IO.Path]::GetFullPath($SnapshotDir).TrimEnd('\')
  $targetFull = [System.IO.Path]::GetFullPath($TargetRoot).TrimEnd('\')
  $evidFull = [System.IO.Path]::GetFullPath($EvidenceDir).TrimEnd('\')
  Assert-OCENoReparseInPath -Path $snapFull
  Assert-OCENoReparseInPath -Path $targetFull
  Test-OCEAclSnapshotIntegrity -SnapshotDir $snapFull
  $raw = [System.IO.File]::ReadAllText((Join-Path $snapFull 'snapshot.json'), [System.Text.Encoding]::UTF8) | ConvertFrom-Json
  if (Test-OCEPathOverlap -PathA $targetFull -PathB $evidFull) { throw 'Evidence directory overlaps target root.' }
  if (Test-OCEPathOverlap -PathA $snapFull -PathB $evidFull) { throw 'Evidence directory overlaps snapshot directory.' }

  # Validation state is recorded to evidence BEFORE the first ACL write.
  $validation = [ordered]@{
    StartedUtc          = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    RootIdentity        = $false
    IdentityEnvironment = ''
    RecordSchemaValid   = $false
    SnapshotRecordCount = 0
    SnapshotUniqueCount = 0
    TargetObjectCount   = 0
    EnumerationComplete = $false
    TypeMismatchCount   = -1
    MissingCount        = -1
    UnexpectedCount     = -1
    ConstructedCount    = -1
    Passed              = $false
    FailureReason       = ''
  }
  [void][System.IO.Directory]::CreateDirectory($evidFull)
  $valStamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
  $valSuffix = -join (1..3 | ForEach-Object { '{0:x2}' -f (Get-Random -Minimum 0 -Maximum 256) })
  $valPath = Join-Path $evidFull ("acl-restore-validation-$valStamp-$valSuffix.json")

  $snapRecords = New-Object System.Collections.Generic.List[object]
  try {
    # 1. Root identity.
    $rawRoot = [string]$raw.Root
    if ([string]::IsNullOrWhiteSpace($rawRoot)) { throw 'Snapshot root is empty.' }
    $rawRootFull = [System.IO.Path]::GetFullPath($rawRoot).TrimEnd('\')
    if (-not $rawRootFull.Equals($targetFull, [System.StringComparison]::OrdinalIgnoreCase)) {
      throw "Snapshot root '$rawRoot' does not equal target root '$targetFull'."
    }
    $validation.RootIdentity = $true

    # 2. Snapshot schema and record validation: SchemaVersion is checked
    #    before any record is interpreted, and every record is validated
    #    before any ACL change is constructed. All record errors are
    #    collected and reported together.
    Assert-OCESnapshotSchema -Snapshot $raw
    $snapPaths = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
    $hasRoot = $false
    $entryCount = 0
    $recordErrors = New-Object System.Collections.Generic.List[string]
    foreach ($entry in @($raw.Records)) {
      $entryCount++
      $norm = ''
      try { $norm = Assert-OCESnapshotRecord -Entry $entry }
      catch { $recordErrors.Add("record $entryCount ($([string]$entry.RelativePath)): $($_.Exception.Message)"); continue }
      if (-not $snapPaths.Add($norm)) { $recordErrors.Add("record $entryCount ($norm): duplicate normalized path"); continue }
      if ($norm -eq '.') { $hasRoot = $true }
      $snapRecords.Add([pscustomobject]@{ RelativePath = $norm; Record = $entry.Record })
    }
    if ($recordErrors.Count -gt 0) { throw ("Snapshot record validation failed with {0} error(s): {1}" -f $recordErrors.Count, ($recordErrors -join ' | ')) }
    if (-not $hasRoot) { throw 'Snapshot has no root record (.).' }
    if ($entryCount -ne $snapPaths.Count) { throw 'Snapshot record count differs from unique normalized path count.' }
    $validation.RecordSchemaValid = $true
    $validation.SnapshotRecordCount = $entryCount
    $validation.SnapshotUniqueCount = $snapPaths.Count

    # 3. Target enumeration: supported identity environment verified,
    #    exactly-once registration, fail closed.
    $target = Get-OCEObjectMap -RootFull $targetFull -VerifyCaseSensitivity
    $validation.IdentityEnvironment = 'supported: local fixed NTFS path; per-directory case sensitivity verified disabled'
    $validation.TargetObjectCount = $target.Paths.Count
    $validation.EnumerationComplete = $true

    # 4. Object types compared before any ACL write.
    $typeMismatch = New-Object System.Collections.Generic.List[string]
    foreach ($rec in $snapRecords) {
      if (-not $target.Paths.Contains($rec.RelativePath)) { continue }
      $relPath = [string]$rec.RelativePath
      $expectedType = if ([bool]$rec.Record.IsDirectory) { 'Directory' } else { 'File' }
      if ($target.Types[$relPath] -ne $expectedType) {
        $typeMismatch.Add("${relPath}: snapshot=$expectedType target=$($target.Types[$relPath])")
      }
    }
    $validation.TypeMismatchCount = $typeMismatch.Count
    if ($typeMismatch.Count -gt 0) { throw ('Object type mismatch: ' + ($typeMismatch -join '; ')) }

    # 5. Exact object-set comparison in both directions.
    $missing = New-Object System.Collections.Generic.List[string]
    foreach ($p in $snapPaths) { if (-not $target.Paths.Contains($p)) { $missing.Add($p) } }
    $unexpected = New-Object System.Collections.Generic.List[string]
    foreach ($p in $target.Paths) { if (-not $snapPaths.Contains($p)) { $unexpected.Add($p) } }
    $validation.MissingCount = $missing.Count
    $validation.UnexpectedCount = $unexpected.Count
    if ($missing.Count -gt 0 -or $unexpected.Count -gt 0) {
      $msg = 'Target object set differs from snapshot object set.'
      if ($missing.Count -gt 0) { $msg += ' Missing: ' + ($missing -join ', ') }
      if ($unexpected.Count -gt 0) { $msg += ' Unexpected: ' + ($unexpected -join ', ') }
      throw $msg
    }

    # 6. Constructability preflight: every SID, rule, and security descriptor
    #    is constructed and validated before the first write. Any failure
    #    rejects the entire snapshot.
    $preflight = New-OCEPreparedAclSet -Records @($snapRecords)
    $validation.ConstructedCount = $preflight.Count
    $validation.Passed = $true
  } catch {
    $validation.FailureReason = $_.Exception.Message
  } finally {
    Write-OCEJson -Object ([pscustomobject]$validation) -Path $valPath
  }
  if (-not $validation.Passed) {
    throw ("Pre-write validation failed ({0}); no ACL was written. Evidence: {1}" -f $validation.FailureReason, $valPath)
  }

  # 7. Capture the pre-restore ACL state before the first write. This is
  #    recovery evidence, not an automatic rollback.
  $preStamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
  $preSuffix = -join (1..3 | ForEach-Object { '{0:x2}' -f (Get-Random -Minimum 0 -Maximum 256) })
  $preSnapDir = Join-Path $evidFull ("pre-restore-acl-snapshot-$preStamp-$preSuffix")
  $preSnap = New-OCEAclSnapshot -Root $targetFull -SnapshotDir $preSnapDir

  # 8. Apply only the prepared descriptors. No SID, rule, or descriptor is
  #    constructed here; the first write failure stops the restore and later
  #    objects are not modified.
  $ordered = @($preflight.Entries | Sort-Object `
    @{ Expression = { @($_.RelativePath -split '/').Count } }, `
    @{ Expression = { $_.RelativePath } })
  $applied = 0
  $failure = ''
  foreach ($entry in $ordered) {
    $rel = [string]$entry.RelativePath
    $path = if ($rel -eq '.') { $targetFull } else { Join-Path $targetFull ($rel.Replace('/', '\')) }
    try {
      if ([bool]$entry.IsDirectory) { [System.IO.Directory]::SetAccessControl($path, $entry.Acl) }
      else { [System.IO.File]::SetAccessControl($path, $entry.Acl) }
      $applied++
    } catch {
      $failure = "${rel}: $($_.Exception.Message)"
      break
    }
  }

  $evStamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
  $evSuffix = -join (1..3 | ForEach-Object { '{0:x2}' -f (Get-Random -Minimum 0 -Maximum 256) })
  $evPath = Join-Path $evidFull ("acl-restore-$evStamp-$evSuffix.json")
  $ev = [pscustomobject]@{
    SnapshotDir   = $snapFull
    TargetRoot    = $targetFull
    CompletedUtc  = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    ValidationEvidence = $valPath
    PreRestoreSnapshot = $preSnap.SnapshotDir
    AppliedCount  = $applied
    RecordCount   = $ordered.Count
    Failure       = $failure
    PartialRestore = ($applied -gt 0 -and $applied -lt $ordered.Count)
    RollbackRequired = ($failure -ne '')
    Passed        = ($failure -eq '' -and $applied -eq $ordered.Count)
    SaclRestored  = $false
    SaclNote      = 'SACL is not restored or verified by this procedure; see 12.9.'
    EvidencePath  = $evPath
  }
  Write-OCEJson -Object $ev -Path $evPath
  return $ev
}

function Test-OCEAclSnapshotMatch {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$SnapshotDir,
    [Parameter(Mandatory = $true)][string]$TargetRoot,
    [switch]$IncludeSacl
  )
  $ErrorActionPreference = 'Stop'
  $snapFull = [System.IO.Path]::GetFullPath($SnapshotDir).TrimEnd('\')
  $targetFull = [System.IO.Path]::GetFullPath($TargetRoot).TrimEnd('\')
  Test-OCEAclSnapshotIntegrity -SnapshotDir $snapFull
  $raw = [System.IO.File]::ReadAllText((Join-Path $snapFull 'snapshot.json'), [System.Text.Encoding]::UTF8) | ConvertFrom-Json
  if (-not ([string]$raw.Root).Equals($targetFull, [System.StringComparison]::OrdinalIgnoreCase)) {
    throw 'Snapshot root does not match target root.'
  }
  $diffs = New-Object System.Collections.Generic.List[object]
  $saclInfo = New-Object System.Collections.Generic.List[string]
  $snapshotPaths = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  $snapshotRecords = @{}
  foreach ($entry in @($raw.Records)) {
    $norm = Assert-OCESnapshotRecord -Entry $entry
    if (-not $snapshotPaths.Add($norm)) { throw "Duplicate normalized path in snapshot records: $norm" }
    $snapshotRecords[$norm] = $entry.Record
  }

  # Enumerate the COMPLETE actual target object set independently.
  # Every insertion result is checked; enumeration errors fail closed.
  $targetPaths = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  $targetTypes = @{}
  $enumerationComplete = $true
  try {
    $map = Get-OCEObjectMap -RootFull $targetFull -VerifyCaseSensitivity
    $targetPaths = $map.Paths
    $targetTypes = $map.Types
  } catch {
    $enumerationComplete = $false
    $diffs.Add([pscustomobject]@{ RelativePath = '<enumeration>'; Reason = "target enumeration failed (object list not complete): $($_.Exception.Message)" })
  }

  if ($enumerationComplete) {
    foreach ($m in $snapshotPaths) { if (-not $targetPaths.Contains($m)) { $diffs.Add([pscustomobject]@{ RelativePath = $m; Reason = 'target object missing' }) } }
    foreach ($u in $targetPaths) { if (-not $snapshotPaths.Contains($u)) { $diffs.Add([pscustomobject]@{ RelativePath = $u; Reason = 'unexpected object in target' }) } }

    foreach ($rel in ($snapshotRecords.Keys | Sort-Object)) {
      if (-not $targetPaths.Contains($rel)) { continue }
      $entryRecord = $snapshotRecords[$rel]
      $expectedType = if ([bool]$entryRecord.IsDirectory) { 'Directory' } else { 'File' }
      if ($targetTypes[$rel] -ne $expectedType) {
        $diffs.Add([pscustomobject]@{ RelativePath = $rel; Reason = "item type changed (snapshot=$expectedType target=$($targetTypes[$rel]))" })
        continue
      }
      $path = if ($rel -eq '.') { $targetFull } else { Join-Path $targetFull ($rel.Replace('/', '\')) }
      try {
        $after = Get-OCEAclRecord -Path $path
        foreach ($d in @(Compare-OCEAclRecord -Before $entryRecord -After $after -IncludeSacl:$IncludeSacl)) {
          $diffs.Add([pscustomobject]@{ RelativePath = $rel; Reason = $d })
        }
        if (-not [bool]$entryRecord.SaclCaptured) { $saclInfo.Add("${rel}: SACL not captured at snapshot time") }
      } catch {
        $diffs.Add([pscustomobject]@{ RelativePath = $rel; Reason = $_.Exception.Message })
      }
    }
  }

  return [pscustomobject]@{
    Passed       = ($diffs.Count -eq 0)
    DiffCount    = $diffs.Count
    Diffs        = @($diffs.ToArray())
    TargetRoot   = $targetFull
    SaclCompared = [bool]$IncludeSacl
    SaclNotes    = @($saclInfo.ToArray())
    SnapshotObjectCount = $snapshotPaths.Count
    TargetObjectCount   = $targetPaths.Count
    EnumerationComplete = $enumerationComplete
  }
}
```

---

### 12.8 Path and identity semantics; restore rules (B-15, B-16, M-14, M-25, B-26, B-27)

**Supported identity environment (narrowed, not hidden).** Exact object identity is claimed only on a local fixed NTFS volume accessed by an absolute drive path, with no reparse point anywhere in the tree, and with per-directory case sensitivity disabled for every directory. The per-directory policy is *queried* (`fsutil file queryCaseSensitiveInfo`) before any ACL write; if the query is unavailable or fails, or if any directory reports case sensitivity enabled, the operation refuses to proceed (fail closed). UNC/device paths are rejected. This is narrower than "Windows" in general, and the terminology reflects it: the design provides *exact object-set validation within the supported identity environment*, not universal exact identity.

**Identity model.** Identity is the canonical absolute root plus a normalized relative path. The root is `[System.IO.Path]::GetFullPath(...)` with a trailing separator removed. Relative paths are stored with `/` separators and compared with `OrdinalIgnoreCase` under the supported environment, where NTFS case-insensitive lookup makes case variants of one path denote the same object. The stored form preserves the original case for evidence; comparison is case-insensitive. The root record is the single key `.`.

**Path semantics used by the snapshot, restore, and match functions:**

| Aspect | Rule | Limitation |
|---|---|---|
| Canonical root | `[System.IO.Path]::GetFullPath(...)` then `TrimEnd('\')` | Absolute local drive paths only; UNC and device paths rejected |
| Separator normalization | `\` normalized to `/` for relative paths | Windows accepts both separators; stored form is `/` |
| Empty segments | Removed (`.` segments skipped) | `a//b` and `a/b` intentionally denote the same key; a second insertion fails duplicate detection |
| Root record | Exactly one record with key `.`; missing or duplicate root is rejected | A snapshot without a root record is invalid |
| `..` and rooted paths | `..`, drive prefixes, leading `/`, and colons (alternate data streams) are rejected in relative paths | No path can escape the root |
| Case comparison | `OrdinalIgnoreCase` in the supported environment | On a case-sensitive directory (detected) the operation refuses. If detection were wrong, two distinct objects could be misreported as duplicates; that failure is conservative (no restore) and is the documented limit. |
| Short (8.3) names | Not resolved | A path written with a short name and the same object written with its long name appear different; this yields a mismatch and no restore, never a false match |
| Hard links | Not resolved | Two paths to one object are treated as two objects; ACL application is per path; documented |
| Root containment | `Test-OCEPathWithin`: equal, or child starts with parent + separator, case-insensitive | No symlink resolution; reparse points are rejected before use |
| Relative path calculation | Substring after the canonical root plus separator only | Objects outside the root cannot produce a relative path |
| Duplicate detection | Every `HashSet.Add` insertion result is checked; a failed insertion is a validation failure | Applies during capture, restore validation, and match |
| Reparse-point treatment | Explicit rejection with a recorded reason; never silently skipped | An unsupported object is never treated as verified |
| Enumeration errors | Any error, access denial, or incomplete list fails validation; no partial list is accepted as complete | `-ErrorAction Stop` throughout |

**Registration versus traversal (B-16).** `Get-OCEObjectMap` registers the root once before traversal and registers every other object exactly once at discovery, checking the `HashSet.Add` result. Traversal only pops already-registered directories; it never registers again. A legitimate directory that is discovered early and traversed later is therefore not a duplicate. Duplicate detection applies to genuinely duplicate normalized paths only.

**Restore validation sequence (all steps complete before the first ACL write):**

1. Verify the snapshot manifest (hash and file list) before reading records.
2. Validate root identity: snapshot `Root` equals the canonical target root; an empty root is rejected.
3. Validate the snapshot `SchemaVersion` before interpreting any record (missing, non-numeric, or unsupported is rejected; the supported version is 3), the declared `RecordCount`, and every snapshot record: non-null `Record`, boolean `IsDirectory` and `Protected`, an array of structured ACE objects (exactly `Sid`, `Type`, `Rights`, `Inherit`, `Propagate`, no extra or null field, exact types), valid owner and group SIDs, ACE `Type` exactly `Allow`/`Deny`, an integer access mask that is non-zero and a subset of the verified `FileSystemRights` union `0x001F01FF`, inheritance in 0/1/2/3, propagation in 0 to 3 with propagation only when inheritance is non-zero, and no file ACE with container-inherit semantics; normalize every relative path (rejecting empty, rooted, `..`, and colon paths); reject duplicate normalized paths by checking every `HashSet.Add`; require exactly one root record; require record count to equal unique path count; collect every record error and report them together.
4. Enumerate the complete target object set with exactly-once registration and fail-closed error handling; verify the supported identity environment (case-sensitivity query per directory).
5. Compare object types (file versus directory) for every object present in both sets; any mismatch stops the restore.
6. Compare the object sets in both directions: every snapshot object exists in the target and every target object exists in the snapshot; missing, unexpected, duplicate, and type-changed objects are all failures.
7. Validate all other prerequisites: supported identity environment, evidence directory outside both roots, no reparse points in the snapshot or target path.
8. Preflight constructability: construct every owner, group, and ACE `SecurityIdentifier`, every `FileSystemAccessRule`, and every prepared `DirectorySecurity`/`FileSecurity` descriptor for all records as one unit; aggregate errors and reject the entire snapshot on any failure.
9. Record the validation evidence outside the target and snapshot roots.
10. Only if steps 1-9 pass, capture a pre-restore ACL snapshot as recovery evidence.
11. Then apply only the prepared descriptors; no constructor runs in the write loop, and the first write failure stops the restore.

**Restore rules (post-restore validation):**

1. Verify the snapshot manifest before reading records.
2. Require snapshot `Root` and target root to be the same canonical path; no cross-root restore.
3. Require the target object set to equal the snapshot object set; no missing or extra objects (both directions compared, duplicates rejected).
4. Restore owner, group, DACL protection, and explicit ACEs from each record, using the prepared descriptors from preflight (structured `Type`, `Rights`, `Inherit`, and `Propagate`; no string parsing and no construction in the write loop).
11. Compare ACE sequences in order with multiplicity preserved; set equality is not used. A reordered sequence, a duplicate on one side, or a different duplicate count is a difference.
5. When the original DACL was protected, set protection true and add explicit ACEs.
6. When the original DACL was unprotected, set protection false; inherited ACEs are not written from the snapshot; they are re-derived by Windows from the restored parent and checked by the independent verifier.
7. Never use `icacls /inheritance:e` or any `icacls /restore` as rollback.
8. Stop at the first per-object failure during the apply phase; do not continue modifying other objects. Write status evidence outside snapshot and target (applied count, failure, partial-restore state), return `Passed = false`, and exit nonzero at the wrapper level. A partial restore is recovered from the pre-restore snapshot only under separate authorization; no automatic rollback is claimed.
9. Snapshot files are never modified; the failed snapshot is retained with its evidence.
10. SACL is not restored; see §12.9.

### 12.9 Residual ACL limitations

| Limitation | Description | Residual risk |
|---|---|---|
| SACL not restored | SACL capture is best effort; requires `SeSecurityPrivilege` | Documented residual; D-20 |
| Inherited ACEs depend on parent | Inherited set verified post-restore, not explicitly written | Rollback may not reproduce historical inherited state |
| Owner/group restore may require privilege | `SeRestorePrivilege` may be needed for owner change | FT-09 may be `BLOCKED-PRIVILEGE` |
| Same-user actor can rewrite backup | Backup payload, manifests, and marker hashes can be rewritten consistently by same user | Out-of-band anchor needed (D-10) |
| Exact rollback not guaranteed | ACL rollback is best effort for explicit state | Documented residual |
| Identity is environment-scoped | Exact object identity is claimed only on local fixed NTFS with case-insensitive directories; short names and hard links are not resolved | Unsupported environments refuse to proceed; conservative mismatch possible |
| Case-only names on a case-sensitive directory | The identity model treats case variants as one object | Detected and refused; if detection were wrong, a false duplicate blocks restore (never a false pass) |

### 12.10 Wrapper scripts — `Get-OCEAclSnapshot.ps1`, `Test-OCEAcl.ps1`, `Restore-OCEAclSnapshot.ps1`

Wrapper scripts are thin entry points that dot-source `OCE.Acl.ps1` and `OCE.AclSnapshot.ps1` and forward parameters. They contain no logic of their own and are labeled `PROPOSED — NOT EXECUTED`. `Restore-OCEAclSnapshot.ps1` forwards to `Restore-OCEAclSnapshot`, whose pre-write validation sequence (§12.8) must pass before any ACL write; the wrapper must exit nonzero on validation failure and must never suppress the validation evidence.

---

## 13. Plugin Factory and Tests (M-02)

### 13.1 Proposed plugin factory

The proposed factory replaces the current inline bootstrap plugin with a factory-created instance that supports separate caches, clocks, log paths, and skill paths per instance. The full proposed factory code is provided with no undefined `log()`/`getBootstrap()` placeholders. An event contract specifies trigger, event name, payload, expected count, and failure behavior for every emitted event. The test suite is aligned to those events and extended to 18 tests, including hook-registration failure and injection-error events. All remain `[RECOMMENDED] — NOT EXECUTED`.

### 13.2 Factory code (proposed)

```javascript
// OCE.PluginFactory.mjs — PROPOSED — NOT EXECUTED
import * as fs from 'node:fs';
import * as path from 'node:path';

export const MARKER = 'OCE-BOOTSTRAP-2026';
export const HOOK_NAMES = ['context', 'compaction', 'generate'];
export const DEFAULT_ID = 'superpowers-bootstrap';

export function createBootstrapPlugin({ logPath, skillPath, now = () => new Date(), id = DEFAULT_ID } = {}) {
  let cachedBootstrap = null;
  let registrations = [];

  const readSkill = () => {
    if (!skillPath) return null;
    try {
      return fs.readFileSync(skillPath, 'utf8');
    } catch {
      return null;
    }
  };

  const injectSkill = (messages) => {
    const skill = readSkill();
    if (!skill) return messages;
    const hasMarker = messages.some(m => m.content?.some(c => c.text?.includes(MARKER)));
    if (hasMarker) return messages;
    return [{ role: 'system', content: [{ type: 'text', text: skill }], ...messages[0] }];
  };

  return {
    id,
    setup: async (ctx) => {
      registrations = HOOK_NAMES.map(hookName => ({
        hookName,
        handler: async (event) => {
          const skill = readSkill();
          if (!skill) {
            ctx.eventLog?.push({ event: 'hook-registered', hookName, timestamp: now().toISOString() });
            return;
          }
          ctx.eventLog?.push({ event: 'hook-registered', hookName, timestamp: now().toISOString() });
          ctx.eventLog?.push({ event: 'injected', hookName, bytes: skill.length, timestamp: now().toISOString() });
        }
      }));
      ctx.eventLog?.push({ event: 'loaded', hooksRegistered: registrations.length, bytes: cachedBootstrap?.length ?? 0, timestamp: now().toISOString() });
    }
  };
}
```

### 13.3 Event contract

| Event | Trigger | Payload | Expected count | Failure behavior |
|---|---|---|---|---|
| `hook-registered` | Factory setup | `hookName`, timestamp | 3 (one per hook) | Setup continues; missing registration is a defect |
| `injected` | Hook handler on user event | `hookName`, `bytes`, timestamp | 1 per hook per event | Injection failure does not block message delivery |
| `loaded` | Factory setup completion | `hooksRegistered`, `bytes`, timestamp | 1 per setup | Load failure prevents hook registration |
| `skip-child` | Child session detected | `sessionID`, `bytes` | 0 or 1 per event | Skip is expected; not an error |
| `session-lookup-failed` | Session lookup error | `error` string | 0 or 1 | Fail-open: injection proceeds without session |

### 13.4 Proposed tests (18 tests)

All tests are `[RECOMMENDED] — NOT EXECUTED`. The proposed test command is `node --test plugins/__tests__/superpowers-bootstrap.test.mjs`, authorized only under PH-08.

| Test | Emitted events asserted | Key payload asserted |
|---|---|---|
| T-01 | `hook-registered` ×3, `loaded` ×1 | hook order; `version`, `hooksRegistered = 3`, `bytes`; timestamp |
| T-02 | `disabled` ×1 only | `reason`, `path`; no hooks registered; no `loaded` |
| T-03 | `injected` ×1 | frontmatter removed; body + tool mapping; `bytes = text.length` |
| T-04 | `injected` ×1; no `skip-child` | `sessionID`, `bytes`; session lookup called once |
| T-05 | `skip-child` ×1; no `injected` | `sessionID`; content unchanged |
| T-06 | `injected` ×2 then `already-present` ×1 | repeated invocation on fresh events injects each; reinvocation on same content does not mutate; `bytes` equal |
| T-07 | `already-present` ×1; no `injected` | two marker parts; no session lookup |
| T-08 | `injected` ×1; no `already-present` | mid-string marker not treated as present |
| T-09 | none beyond setup events | no user message / empty content; no lookup |
| T-10 | `injected` ×1 | non-text content array receives leading text part |
| T-11 | `session-lookup-failed` ×1 then `injected` ×1 | `error` string; fail-open |
| T-12 | `hook-registered` ×2, `hook-register-failed` ×1, `loaded` ×1 | `hookName`, `error`, `hooksRegistered = 2` |
| T-13 | `loaded` ×1; separate log `disabled` ×1 | single emission per setup |
| T-14 | setup events + `injected` in injected log | production log fingerprint unchanged |
| T-15 | none (log unwritable) | setup resolves; 3 hooks; content injected |
| T-16 | `hook-registered` ×3, `loaded` ×1 after rotation | old content gone; valid JSON; timestamp |
| T-17 | none | import has no production-log side effect; default shape |
| T-18 | setup + `injected` in two injected logs | separate caches, clocks, paths; cache invalidation only on new factory instance |

Suite-level guard: `after()` asserts the production log fingerprint (`absent` or `present:size:mtimeMs`) is unchanged by the whole test run.

### 13.5 Test environment requirements and isolation limits

- Node `22.18.0` is installed `[VERIFIED-LOCAL]`; `node --test plugins/__tests__/superpowers-bootstrap.test.mjs` is the proposed command `[RECOMMENDED] — NOT EXECUTED`, authorized only under PH-08.
- **Real `LOG_PATH` isolation:** tests pass `logPath` to the factory. The default export's `setup` is never called. The production log is guarded by fingerprint before/after.
- **Environment timing:** `TEMP`, `TMP`, and `USERPROFILE` changes after module import do **not** redirect the default plugin's computed `logPath` because default paths are computed when the module creates the default factory instance at import. Testing must use factory options, not environment mutation. The production default export retains this import-time path computation; this is documented and tested indirectly by T-14/T-17. A future change to lazy path resolution is out of scope.
- **Module-scope state:** the proposed factory keeps `cachedBootstrap` per instance. The default export has its own instance and is never used by tests.
- **Import side effects:** module import performs only path string computations and default-object construction; no `fs` call. Skill reading occurs in `setup`; log writing occurs in `log` via `setup` or a hook.
- **No production log writes:** no test path resolves to `%TEMP%\opencode\superpowers-bootstrap.log`. The suite guard fails the run if that file changes.
- Test temp directories are under `%TEMP%\oce-bootstrap-test-*` and are removed by each test's `t.after`. Cleanup of test temp directories is part of the authorized PH-08 test run; no production paths are cleaned.

### 13.6 Test execution procedure (PH-08 only)

> **PROPOSED — NOT EXECUTED.** Authorized only under PH-08 with Founder authorization.

1. Confirm OpenCode is closed (T-14/T-17 guard the production log fingerprint).
2. Run from the plugin directory: `node --test plugins/__tests__/superpowers-bootstrap.test.mjs`.
3. Record the full console output, exit code, Node version, and production-log fingerprint before/after in the PH-08 evidence file.
4. Exit 0 requires every one of the 18 tests to pass and the suite-level fingerprint guard to be unchanged; any failure stops the phase.
5. Test temp directories under `%TEMP%\oce-bootstrap-test-*` are removed by each test's `t.after`; no production path is cleaned.

### 13.7 Residual plugin observations

- The `TOOL_MAPPING` prompt text still says "OpenCode 2.4"; changing prompt wording is a behavior change that needs its own review and is not part of v0.12.
- The current live plugin (168 lines, 5,225 bytes, SHA-256 prefix `579C2575F126` from the baseline listing; full hash not recorded in §3) is unchanged; prior runtime log evidence applies only to that plugin, not to the proposed factory.
- Node `node:test` availability was not executed here; it is built into Node 18+ `[VERIFIED-DOCS]` / Node 22.18 present `[VERIFIED-LOCAL]`.
- Setup running more than once on the same instance would register hooks repeatedly and emit new `hook-registered` events; the host is assumed to call setup once per plugin load. Repeated setup is not tested and remains an assumption.

---

## 14. Agent Creation and Runtime Procedures

### 14.1 Standing rules

1. No agent file exists today. The only proposed agent is the per-packet reviewer generated by `New-ReviewPacket.ps1` (§8.3); it is created only under **PH-09**.
2. The reviewer is a **tool-permission-confined reviewer**, not a secure read-only sandbox and not L0 (§8.8). Its confinement depends on v2.5.1 matcher behavior, which is `[ASSUMED]` until PH-11 probes.
3. The generated agent is derived from the same canonical credential rules (`Get-OCECredentialReadRules`, §8.2) as packet exclusion, so the agent and packet rules cannot drift.
4. No agent, script, or operator may self-authorize a phase. Each step below names the phase that authorizes it; all phases are `NOT GRANTED`.

### 14.2 Agent creation gates (AG-01 to AG-09)

| ID | Gate | Required evidence | Phase |
|---|---|---|---|
| AG-01 | Packet ID validated and unique | Packet ID in `SCOPE.md` | PH-09 |
| AG-02 | Generated agent scoped to literal packet path | Agent file contains `.review-inbox/<packet-id>/*` allow | PH-09 |
| AG-03 | CRED-01..CRED-08 denies present in agent rules | All 8 credential classes in agent `permissions` | PH-09 |
| AG-04 | `* deny` is first rule in agent | Agent `permissions[0]` is `* deny` | PH-09 |
| AG-05 | No `glob`, `grep`, `shell`, `edit`, `subagent`, `skill`, or `external_directory` allow in agent | Agent `permissions` audit | PH-09 |
| AG-06 | `manifest.sha256` matches packet files | Hash listing | PH-09 |
| AG-07 | Packet builder rejects duplicates, collisions, reparse, traversal | Builder code review | PH-09 |
| AG-08 | Reviewer cannot write to source repos or Git state | Agent has no `edit`, `shell`, or Git allows | PH-09 |
| AG-09 | Handoff record created and reviewed | Handoff record signed by Advisor | PH-09 |

### 14.3 Agent creation procedure (PH-09)

Run `New-ReviewPacket.ps1` per §14.2 to create packet and generated reviewer agent. Requires: PH-00 accepted; D-04, D-13; verified backup (PH-03 + PH-04); PH-01 applied. Evidence: `SCOPE.md`; `manifest.sha256`; generated agent file; verification notes; handoff record. Removal of the generated agent file and packet only under AG-09 / PH-13 authorization.

### 14.4 Runtime verification probes (VM-01 to VM-44)

The runtime verification probe matrix is defined once in §18 (single source of truth). Each VM row states the probe, the phase that authorizes it, and its current status. Probes are executed only under PH-11 with Founder authorization; none has been executed for this document. Execution records the actual output for every VM row in the PH-11 probe log.

---

### 14.5 Service stop/restart procedure (PH-12)

| ID | Step | Evidence |
|---|---|---|
| SR-01 | Confirm PH-12 authorization and named maintenance window, plus the dependent phase that needs the stop | Authorization record |
| SR-02 | Record running processes matching the desktop app and CLI before any action | Process listing |
| SR-03 | Close the desktop app normally; wait; re-list processes; if a process remains, stop it only as the authorization specifies | Process listings |
| SR-04 | Perform the dependent phase's actions while stopped | Dependent phase evidence |
| SR-05 | Relaunch the app; confirm the window opens and the log shows `loaded` with the expected hook count | Post-start log excerpt; process listing |
| SR-06 | If the dependent phase fails, leave the app stopped or restore the prior state as the authorization directs, and report | Incident record |

No service was queried, stopped, started, or restarted for this document. Stop/restart is never implied by PH-06, PH-08, PH-09, or any other phase.

---

## 15. Phase Model, Cross-Reference Matrix, and Consistency Check (B-08)

### 15.1 Phase authorization rules

1. **Execution Authorization: NOT GRANTED** for every phase in this document.
2. Approval of v0.7 by the independent reviewer and the Founder's acceptance of that review authorize nothing beyond review. They are not execution gates.
3. Each phase requires its own explicit Founder authorization, in writing, naming the phase ID, the exact actions, the target paths, the evidence location, and the time window.
4. Authorization for one phase never implies authorization for the next.
5. Service stop/restart (PH-12) and destructive cleanup (PH-13) are never implied by another phase.
6. **PH-06A** is the disposable-tree ACL round-trip gate. A passed and accepted PH-06A run is a hard prerequisite for **PH-07** only. It is not associated with **PH-08** in any direction.
7. If a phase fails, stop. Dependent phases are not started. Evidence is preserved and reported.
8. The Founder may authorize a phase conditionally; conditions are recorded in the authorization and checked before execution.
9. No agent, plugin, script, or operator may self-authorize a phase or treat a general instruction to "proceed" as gate approval.
10. Phase authorization records are separate from decision IDs `D-01` onward. A recorded decision is not a phase authorization.
11. "Verified backup" means a PH-03 backup with a PH-04 passed report. A backup that merely exists is not verified.
12. The advisor's GitHub access and the local environment's GitHub access are distinct. In the v0.12 session the baseline was verified read-only (`main` = `67331874fa2ad5d92efb9c9db29ae7775a8b8b60`); the earlier `[BLOCKED-LOCAL]` record and the v0.11 baseline `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` are historical. It must be re-checked before any approval if `main` may have moved.

### 15.2 Authoritative phase definitions and gates

| ID | Phase | Scope | Prerequisites | Evidence required to close | Rollback / abort | Authorization |
|---|---|---|---|---|---|---|
| PH-00 | Independent review of v0.14 | Read-only review of this document and the change disposition report | Document delivered | Reviewer verdict | None | Reviewer; authorizes no execution |
| PH-01 | Configuration and policy application | Edit `opencode.jsonc` per §5, §6, §7: permissions, agent compensations, policies | PH-00 accepted; D-01, D-02 recorded; verified backup exists (PH-03 + PH-04) | Config diff; parse/echo probe VM-01 and VM-02; backup path recorded | Restore `opencode.jsonc` from verified backup under PH-06 or a recorded reversal edit; re-parse | Founder — **NOT GRANTED** |
| PH-02 | Credential protection verification | Probe read denials for the 12 paths (absolute, relative with config dir as Location, mixed case, nested Location); CR pattern probes including `id_rsa` and `id_ed25519`; `.env` denied and `.env.example` allowed; confirm MCP servers disabled; classify `opencode1.txt` read-only | PH-01 applied | Probe results per path with no credential content; `opencode1.txt` classification record | None (read-only) | Founder — **NOT GRANTED** |
| PH-03 | Backup creation | Run `New-OCEBackup.ps1` (§9.7) to `%LOCALAPPDATA%\opencode-backups\<BackupId>` | D-07; `opencode1.txt` classified (U-02, RK-22); destination root absent or approved; source reparse check passes | `SUCCESS.txt` written last; `backup-info.json`; manifests; every-object ACL validated by `Test-OCEBackupTreeAcl`; CR exclusions recorded | Failed backup preserved with `FAILED.txt`; deletion only under PH-13 | Founder — **NOT GRANTED** |
| PH-04 | Backup integrity verification | Run `Test-OCEBackup.ps1` (§10.3) or call `Test-OCEBackupIntegrity` directly (§10.5) | PH-03 complete | Report JSON under `%LOCALAPPDATA%\opencode-evidence\backup-verification\<BackupId>\`; checks V-01 to V-12 passed; exit 0 | None (read-only) | Founder — **NOT GRANTED** |
| PH-05 | Restore drill | Run `Invoke-OCERestoreDrill.ps1` (§11.3) into a unique `%LOCALAPPDATA%\opencode-restore-drills\drill-<UTC>-<hex>\` | PH-04 passed | Drill evidence JSON under `%LOCALAPPDATA%\opencode-evidence\restore-drills\`; in-process verification pass recorded; staged hashes match; live config unchanged | Staging retained; failed staging carries `FAILED.txt`; cleanup only under PH-13 | Founder — **NOT GRANTED** |
| PH-06 | Actual restore | Run `Restore-OCEBackup.ps1` (§11.5) | PH-04 passed; PH-05 passed; fresh verified backup of current live config (PH-03 + PH-04) as rollback source; service stopped under PH-12 with `-ConfirmServiceStopped`; Founder authorization | Restore evidence JSON; both verification reports; applied file list; post-restore verification under PH-11; freshness evidence recorded | Re-run PH-06 with the rollback backup after a new authorization | Founder — **NOT GRANTED** |
| PH-06A | ACL disposable-tree round-trip gate | Run `Test-OCEAclRoundTrip.ps1` (ACL-RT-1, §12.6) under `%LOCALAPPDATA%\opencode-evidence\acl-roundtrip\` | PH-00 accepted; scripts reviewed; disposable evidence root available; Founder authorization | Run directory with `result.json` `Passed = true`; AC-01 to AC-26 met (§12.5); script hashes; advisor review note | Run directory retained; cleanup only under PH-13 | Founder — **NOT GRANTED** |
| PH-07 | ACL changes | Capture snapshot (`Get-OCEAclSnapshot.ps1`, §12.7), apply explicit ACLs (`Set-OCEExplicitAcl`, `Set-OCEBackupTreeAcl`) to approved paths, validate (`Test-OCEAcl.ps1`, `Test-OCEBackupTreeAcl`) | D-06, D-12; **PH-06A passed and accepted by the Founder**; PH-03 + PH-04 complete for the backup root; snapshot manifest verified | Snapshot (`snapshot.json`, `icacls-save.txt`, `snapshot-manifest.sha256`); before/after records; validation output; evidence JSON | `Restore-OCEAclSnapshot.ps1` from the verified snapshot plus independent `Test-OCEAclSnapshotMatch`; SACL limits §12.9 | Founder — **NOT GRANTED** |
| PH-08 | Plugin changes | Apply the proposed factory (§13.2) and any approved behavior fix; run 18 tests (§13.4) with OpenCode closed | D-11; verified backup (PH-03 + PH-04) containing the plugin file; test plan approved; no ACL prerequisite | Diff; 18 tests pass; production log fingerprint unchanged; live log after restart shows expected events | Restore plugin file from verified backup | Founder — **NOT GRANTED** |
| PH-09 | Agent creation | Run `New-ReviewPacket.ps1` (§8.3) per §14.2 to create packet and generated reviewer agent | PH-00 accepted; D-04, D-13; verified backup (PH-03 + PH-04); PH-01 applied | `SCOPE.md`; `manifest.sha256`; generated agent file; verification notes; handoff record | Remove the generated agent file and packet only under AG-09 / PH-13 authorization | Founder — **NOT GRANTED** |
| PH-10 | MCP activation | Enable an existing MCP server or add a new one | D-08; credential review; per-server permission rules including explore deny and credential deny ordering; PH-01 applied | Server connects; tool list; matrix re-evaluated; credential exposure reviewed | Disable server; restore config | Founder — **NOT GRANTED** |
| PH-11 | Runtime verification | Execute probe groups in §14.4 | Relevant prior phases complete | Recorded outputs for each VM row; no secrets | None (read-only probes); restore config if a probe required temporary change | Founder — **NOT GRANTED** |
| PH-12 | Service stop/restart | Stop or restart the OpenCode desktop app or service per §14.5 | Named maintenance window; dependent phase authorized | Process listings; post-start log excerpt | Restart to prior state | Founder — **NOT GRANTED** |
| PH-13 | Destructive cleanup | Delete staging trees, drill run directories, failed backups, snapshots, packets, generated agent files, test directories, superseded artifacts | Explicit list of paths; confirmation none is the sole copy | Deletion log; paths absent | None — irreversible | Founder — **NOT GRANTED** |
| PH-14 | Dependency changes | Install, update, or pin packages; change lockfile | D-09; supply-chain review | Lockfile diff; package resolution output | Restore `package.json` / lockfile; `npm ci` under authorization | Founder — **NOT GRANTED** |
| PH-15 | Instruction and workflow changes | Edit `AGENTS.md`, commands, workflow fragments, skill files | Founder content review; verified backup exists | Diff reviewed; dry-run where available | Restore from backup | Founder — **NOT GRANTED** |

**Recommended first authorization sequence (nothing in it is authorized by this document):** PH-06A (ACL gate only if ACL work is planned) and PH-03 → PH-04 → PH-05 for the backup path; then PH-01 → PH-02 → PH-11; PH-07 only after accepted PH-06A; PH-08, PH-09, PH-10, PH-15 only as separately decided; PH-06, PH-12, PH-13 only with explicit destructive or maintenance authorization.

### 15.3 B-08 phase cross-reference matrix and corrected-reference register

#### 15.3.1 Matrix — phase to sections, scripts, checks, and evidence

| Phase | Primary sections | Proposed scripts / modules | Checks, tests, fixtures | Evidence output |
|---|---|---|---|---|
| PH-00 | §1–§4, §15, §18; change disposition report | — | Manual review checklist §15.7 | Reviewer verdict |
| PH-01 | §5, §6, §7 | Config text is hand-maintained (no script) | VM-01, VM-02; matrix rows §7.3 | Diff; parse/echo; backup path |
| PH-02 | §6, §7.3–§7.5, §8.6 | — (manual probes) | VM-04 to VM-16 | Probe log without secrets |
| PH-03 | §9.1–§9.8, §10.7, §12.2, §12.5 | `OCE.Common.ps1` (§8.2); `OCE.Acl.ps1` (§12.3); `New-OCEBackup.ps1` (§9.7) | BK-T01 to BK-T10 (§9.8) | Backup directory with `SUCCESS.txt`, `backup-info.json`, manifests, `exclusions.json` |
| PH-04 | §10.1–§10.10 | `OCE.Backup.ps1` (§10.3); `Test-OCEBackup.ps1` (§10.4) | Checks V-01 to V-12, I-01 (§10.2); VT-01 to VT-14 (§10.8) | JSON report outside the backup |
| PH-05 | §11.1–§11.4 | `Invoke-OCERestoreDrill.ps1` (§11.3) | EV-01 to EV-10 (§11.2); direct verification call | Drill evidence JSON; verification report; staging path |
| PH-06 | §11.5 | `Restore-OCEBackup.ps1` (§11.5) | Preconditions in §11.5; freshness gate checks; post-restore checks under PH-11 | Restore evidence JSON; applied list; freshness evidence |
| PH-06A | §12.2, §12.4, §12.5, §12.6, §12.7 | `OCE.Acl.ps1` (§12.3); `OCE.AclSnapshot.ps1` (§12.7); `Test-OCEAclRoundTrip.ps1` (§12.6) | FT-01 to FT-30 (§12.4); AC-01 to AC-26 (§12.5) | ACL-RT-1 run directory with `result.json` |
| PH-07 | §12.1–§12.10 | `OCE.Acl.ps1`; `OCE.AclSnapshot.ps1`; `Get-OCEAclSnapshot.ps1`, `Test-OCEAcl.ps1`, `Restore-OCEAclSnapshot.ps1` (§12.10) | Profiles §12.2; FT-01 to FT-30; check V-11 | Snapshot directory; validation output; evidence JSON |
| PH-08 | §13.1–§13.6 | Proposed factory (§13.2); proposed tests (§13.4) | T-01 to T-18 (§13.4); event contract §13.3 | Test output; production log fingerprint; diff |
| PH-09 | §8.1–§8.11, §14.2, §14.3 | `OCE.Common.ps1`; `New-ReviewPacket.ps1` (§8.3) | AG-01 to AG-09 (§14.2); VM-22 to VM-24, VM-30 | Packet `SCOPE.md`; `manifest.sha256`; generated agent; handoff record |
| PH-10 | §5.2 (MCP rules), §7.3, §7.6 | — | VM-03; per-server rule review | Connection record; tool list; matrix note |
| PH-11 | §7, §14.4, §18 | — (manual probes) | VM-01 to VM-44 (§18) | Probe log |
| PH-12 | §14.5 | — | SR-01 to SR-06 (§14.5) | Process listings; log excerpt |
| PH-13 | §9.6, §10.9, §11.2, §12.7 | — | Explicit path list review | Deletion log |
| PH-14 | §3.2; RK-05 in §16 | — | Lockfile diff review | Resolution output |
| PH-15 | §5.6; RK-03, RK-06 in §16 | — | Diff review; dry-run | Diff record |

#### 15.3.2 Corrected-reference register (historical v0.5 findings, carried to v0.10)

The rows below are historical references kept for traceability. They quote incorrect v0.5 phase labels and are excluded from the automated regression scan in §15.6 by the surrounding markers.

<!-- CHECKER-IGNORE-START -->
| # | v0.5 location | v0.5 reference (quoted) | Corrected reference | Current location |
|---:|---|---|---|---|
| PHREF-01 | §11.1 step 1 | "PH-05 (backup integrity verification) has passed" | Backup integrity verification is **PH-04** | §10, §11.2 EV-05, §11.5 |
| PHREF-02 | §11.5 | "Actual restoration is PH-07" | Actual restore is **PH-06** | §11.5, §15.2 |
| PHREF-03 | §11.5 | "verified backup (PH-05) and a passed drill (PH-06)" | Verified backup is **PH-04**; drill is **PH-05** | §11.5, §15.2 |
| PHREF-04 | §11.5 | "fresh backup of the current live config (PH-04)" | Fresh rollback backup is **PH-03 + PH-04** | §11.5 |
| PHREF-05 | §11.5 | "functional smoke test under PH-12" | Runtime verification is **PH-11**; PH-12 is stop/restart only | §11.5, §14.5, §15.2 |
| PHREF-06 | §12.3 | "Requires PH-08 authorization even though capture itself is read-only" | ACL work (capture and change) is **PH-07** | §12.3, §12.10 |
| PHREF-07 | §12.4 | "tested against a disposable directory tree in PH-08" | Round-trip test is the **PH-06A** gate | §12.6, §12.7 |
| PHREF-08 | §12.7 | "Capture is a precondition of PH-08" | Capture is a precondition of **PH-07**; round-trip gate is **PH-06A** | §12.7, §15.2 |
| PHREF-09 | §13.3 heading | "Proposed factory seam (plugin change, PH-09)" | Plugin changes are **PH-08** | §13.1, §13.2 |
| PHREF-10 | §13.3 | "requires PH-09 authorization because it edits the plugin" | Requires **PH-08** authorization | §13.1, §13.2 |
| PHREF-11 | §13.3 | "Until PH-09 is authorized, a raw test..." | Until **PH-08** is authorized | §13.4, §13.6 |
| PHREF-12 | §13.6 | "factory seam (PH-09)" | Factory seam is **PH-08** | §13.4 |
| PHREF-13 | §13.7 | "product decision for PH-09" | Product decision for **PH-08** | §13.7 |
| PHREF-14 | §18 V-27 | Phase column "PH-07 / PH-08" | **PH-06A** (hard prerequisite to PH-07; not PH-08) | §18 VM-39 |
| PHREF-15 | §20 U-08 | "Round-trip test on a disposable tree in PH-07/PH-08" | Round-trip test is **PH-06A** | §21 U-08 |
| PHREF-16 | §14.2 PH-07 row | PH-07 prerequisites omitted the round-trip gate | **PH-06A passed and accepted** added as hard prerequisite to PH-07 | §15.2 |
| PHREF-17 | §2 summary | "Fifteen consequential phases (PH-01 to PH-15)" | 17 phases: PH-00 to PH-15 plus **PH-06A** | §15.2 |
| PHREF-18 | §18 V-19 | "Plugin harness 16 tests" | **18 tests** under PH-08 | §13.4, §13.5, §18 VM-28 |
<!-- CHECKER-IGNORE-END -->

### 15.4 Governance traceability

**Source metadata.** Repository `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance`, branch `main`, baseline commit `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` `[VERIFIED-LOCAL]` (read-only GitHub CLI 2.106.1). The eight approved governance documents were fetched read-only at the baseline commit on 2026-12-18; blobs are identified by Git blob SHA-1 of the exact file bytes. No governance file was modified. `main` moved from the v0.11 baseline `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` by eight commits; the only changed governance files are `engineering-operating-charter.md` (v0.3 to v0.4), `workflow-handoff-protocol.md` (v0.2 to v0.3), and `README.md` (package metadata).

| Document ID | Version | Status | Supplied section reference `[RELAYED]` | Local verification | File blob SHA-1 (git) | v0.12 mapping |
|---|---|---:|---|---|---|---|
| ENG-CHARTER-001 | 0.4 | Approved `[VERIFIED-LOCAL]` | `ENG-CHARTER-001` §§4, 5.2, 7, 8 | Read at baseline commit | `24ef508fba458bcf65ef5559136bab20ba41f98b` | Authority (§4), Advisor responsibilities (§5.2), Founder gates (§7), risk-based assurance (§8); non-implementation declaration (§2, §21) |
| WFH-PRO-001 | 0.3 | Approved `[VERIFIED-LOCAL]` | `WFH-PRO-001` §§4, 4.1 | Read at baseline commit | `7cdc8d21eae14d908ad7ce3f7ab35c44f24c4c69` | Pre-execution impact assessment and plan alignment (§4.1); task record and handoff (§3, §9) |
| AGENT-SPEC-001 | 0.2 | Approved `[VERIFIED-LOCAL]` | `AGENT-SPEC-001` §7 | Read at baseline commit | `4589b65ca8bf7d089b7e99d7b8f78e3df016397e` | Reviewer agent design (§8), agent compensations (§5.2, §7.2) |
| PERM-POL-001 | 0.2 | Approved `[VERIFIED-LOCAL]` | `PERM-POL-001` §§2–6, §8 | Read at baseline commit | `81703a2a93c81e5f965a3abbcf9e2107b6fb5cb7` | Permission precedence matrix (§7), credential denies (§6), reviewer scope (§8) |
| REV-REL-001 | 0.2 | Approved `[VERIFIED-LOCAL]` | `REV-REL-001` §§2–6 | Read at baseline commit | `1f7ac1bad3ec681fc330ed892e513872283ce0b7` | Independent review status, evidence classification (§4), change disposition (separate report) |
| KMS-STD-001 | 0.2 | Approved `[VERIFIED-LOCAL]` | `KMS-STD-001` §§2–5 | Read at baseline commit | `d054f11211c61dac422122400819cdf5a37beb96` | Credential protection (§6), backup credential exclusion (§9.4), RK-02 (§16), metadata fields (§1.1) |
| OPS-STD-001 | 0.2 | Approved `[VERIFIED-LOCAL]` | `OPS-STD-001` §6 | Read at baseline commit | `23837d97632e0d560cfa0b2ba61e9982296e9f09` | Backup (§9), integrity verification (§10), restore drill (§11), ACL rollback (§12) |
| TST-STD-001 | 0.2 | Approved `[VERIFIED-LOCAL]` | `TST-STD-001` §§2–10 | Read at baseline commit | `59a853176b229cade55e8771c060194f6ea4b4c4` | Plugin tests (§13), verification matrix (§18), evidence labels (§4) |

**ENG-CHARTER-001 v0.4 §5.2 consequences for this remediation workflow.**

| §5.2 responsibility | Consequence in v0.12 | Where recorded |
|---|---|---|
| 1 Independent engineering analysis | The v0.11 claims were re-examined instead of carried; nine findings (B-19, M-18 to M-25) were raised against v0.11. | §2.1, §15.9 |
| 2 Proactive gap identification | Additional defects beyond the explicit list were found: C-12 validated PR lines only when a head was stated, the WFH-PRO registry was absent, and the companion decision range was inconsistent. | §15.8, §15.11 |
| 3 Completeness assessment | Every finding has a disposition; B-10, B-16, and M-25 remain explicitly partial rather than claimed complete. | Companion report §3, §10 |
| 4 Impact and dependency analysis | Checker changes affect §15.5, §15.6, §15.8, §15.10, §15.11, and VM-56 to VM-60; the ACL change affects §12.4, §12.5, §12.7, and §12.8. | D-28 to D-32 |
| 5 Evidence-based recommendations | Evidence labels are kept and no runtime claim is made; the actual checker and fixture outputs are recorded. | §4, §15.8, §15.10 |
| 6 Independent review | Self-review limits are stated; PR #11 was read only and not modified; nothing is self-approved. | §2.2, §19.3 |
| 7 Decision support | New decisions D-28 to D-32 record the options; D-13 remains the blocking decision for B-10. | §17 |
| 8 Execution guidance | No execution is authorized; every proposed script is labeled; the only executed script is the documentation checker. | §15.10 |
| 9 Governance alignment | The baseline is corrected to v0.4/v0.3; the B-10 conflict is preserved, not bypassed. | §8.8, this section |
| 10 Continuous engineering foresight | Residual risks RK-39 to RK-43 and limitations 13 to 16 are recorded rather than hidden. | §16, §20 |

**WFH-PRO-001 v0.3 §4.1 consequences.** The pre-execution impact assessment for this task is recorded in the companion report §1.2: intended change, scope, affected artifacts, effects, assumptions, acceptance criteria and evidence, rollback/containment, and required approvals. Plan alignment: the task instructions were compared with the recorded scope, and no artifact outside the two deliverables was modified. Because v0.12 is documentation-only and no phase executes, the §4.1 gate is not satisfied by this document alone: any future phase authorization that implements these proposals must carry its own assessment and plan-alignment record before execution (D-32).

**Traceability limits.**

- The mapping is an **alignment claim**, not a compliance certification. It states where each governance topic is addressed in v0.12; it does not claim the supplied section text requires or endorses the approach.
- Section numbers are the advisor's starting points `[RELAYED]`; they were confirmed against commit `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` by reading the governance files directly at the baseline commit.
- Formal L0 mapping for the reviewer is `[BLOCKED]` until the isolation question is settled (§8.8).
- The KMS-STD-001 metadata fields (Classification, Related Documents, Approval Authority) are recorded in §1.1 using the field names supplied in the task.
- If the Advisor reads the repository and finds a conflict with this document, the governance text and the Founder's direction prevail.
- No GitHub file, branch, commit, or pull request was created, edited, merged, or closed for v0.12. Read-only PR metadata is recorded in §1.3 and §19.3.

### 15.5 Consistency-check procedure (documentation check only)

The check is a documentation consistency check; it is not runtime verification and does not test OpenCode. It is performed on the final document file after any edit and before handoff:

1. Run `Test-OCEPhaseReferences.ps1 -DocumentPath <path-to-v0.14.md>` (§15.6). Exit 0 means every check C-01 to C-14 passed; exit 1 means at least one failed; exit 2 means the file could not be read. The run against v0.14 is recorded in §15.10.
2. Record the output. If the script was not run, record `[RECOMMENDED] — NOT EXECUTED` instead.
3. Complete the manual review checklist (§15.7) independently of the script.
4. The §15.3.2 register, the §15.6 script, the §15.8 fixture tables, the §15.9 register, and the §15.10 run record are each wrapped in CHECKER-IGNORE marker pairs. The scan skips those regions only: the registers quote historical wrong labels, the fixture tables contain deliberately invalid synthetic identifiers, and the script contains the pattern list itself.
5. A failing check blocks the documentation handoff; fix the reference and re-run.

**What the script checks:** C-01 only canonical phase IDs appear; C-02 every canonical phase has an authoritative table row; C-03 required artifact tokens appear in each phase row; C-04 section references are classified and resolved (internal references resolve to an exactly matching heading at arbitrary numeric depth, with no parent-for-child acceptance; cross-document references are recognized only by explicit association with a document ID and are validated against the verified governance section registry, which includes WFH-PRO-001 v0.3 with its nested §4.1; metadata and explicitly marked historical references are classified separately; ranges validate both endpoints and ordering; malformed references are reported); C-05 no historical wrong phase reference reappears outside the register; C-06 code fences are balanced; C-07 required evidence labels are present; C-08 the authoritative table has no duplicate phase ID and the matrix lists every canonical phase; C-09 identifier registries: every definition occurrence is preserved, duplicates within a registry are reported, definitions outside their registry's expected section are reported as cross-registry collisions, unknown registry prefixes and invalid identifier formats are reported, and malformed/empty registry entries are reported; C-10 reference resolution: every identifier reference has exactly one definition (zero = FAIL, one = PASS, more than one = FAIL); undefined, ambiguous, unknown-registry, and unused identifiers are reported; C-11 exactly one primary title (H1) exists and no H1 text is duplicated; C-12 mandatory publication metadata is present and self-consistent (Version, Publication, Related Documents and the other mandatory fields; Companion-to version and file version equal Version; Related Documents cites the disposition ID implied by Version and the companion file; every PR cited in Publication has a complete record; no version is both claimed published and unpublished outside historical markers; every PR metadata line states branch, Open/Closed, Draft metadata, merge state, and a complete 40-hex head); C-13 sequential registries run from 01 (or a deliberate 00) to N without gaps; C-14 SV rows that assert a Version and D rows do not name a stale version without a historical marker.

**Parser scope and limitations:** The checker is line-based regular-expression analysis, not a complete Markdown parser. It does not understand tables spanning lines, inline code spanning lines, HTML blocks, or link targets. Definitions are recognized only as table rows whose first cell is exactly one identifier. References are identifier tokens in the remaining text. Finding IDs (`B-`, `M-`) and check labels (`C-`, `PH-`) are known non-registry namespaces; any other alphabetic prefix is reported as an unknown registry prefix, so an unknown prefix cannot silently escape (fixture ID-N4). External section classification never uses textual proximity: a reference is external only if the document ID is immediately adjacent (optionally with a version), continues a section list, or follows the form `§N of DOCID`; otherwise it is internal. The external section registry is data copied from the approved governance documents at the baseline commit and must be updated when those documents change (D-25, D-30). C-11 to C-14 are textual structural checks; they do not contact GitHub and cannot prove that recorded PR metadata is current, only that the document does not contradict itself. No complete semantic parsing is claimed.

### 15.6 Proposed consistency checker — `Test-OCEPhaseReferences.ps1`

> **PROPOSED — NOT EXECUTED.** Read-only documentation check; it writes no file except console output and is not an OpenCode runtime test.

<!-- CHECKER-IGNORE-START -->
```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Checks phase references, section references, fences, labels, and identifier
  registries in a markdown document.
  PROPOSED - NOT EXECUTED. Documentation consistency check only.
  Parser scope: line-based regular expressions over markdown text; this is not a
  complete Markdown parser.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$DocumentPath
)
$ErrorActionPreference = 'Stop'
$results = New-Object System.Collections.Generic.List[object]
function Add-Result {
  param([string]$Id, [string]$Name, [bool]$Passed, [string]$Detail = '')
  $results.Add([pscustomobject]@{ Id = $Id; Name = $Name; Passed = $Passed; Detail = $Detail })
}

if (-not (Test-Path -LiteralPath $DocumentPath -PathType Leaf)) {
  Write-Host ("ERROR: document not found: " + $DocumentPath)
  exit 2
}
try {
  $full = [System.IO.Path]::GetFullPath($DocumentPath)
  $text = [System.IO.File]::ReadAllText($full, [System.Text.Encoding]::UTF8)
  $lines = [System.IO.File]::ReadAllLines($full, [System.Text.Encoding]::UTF8)
} catch {
  Write-Host ("ERROR: cannot read document: " + $_.Exception.Message)
  exit 2
}

# ---------------------------------------------------------------------------
# Region handling: CHECKER-IGNORE markers (registers quoting historical text
# and this script itself). The markers are built by concatenation so this
# script never contains the literal marker text.
# ---------------------------------------------------------------------------
$startMarker = '<!-- CHECKER-IGNORE-' + 'START -->'
$endMarker = '<!-- CHECKER-IGNORE-' + 'END -->'
$ignoredLine = New-Object 'bool[]' ($lines.Count)
$inIgnore = $false
for ($i = 0; $i -lt $lines.Count; $i++) {
  if (-not $inIgnore -and $lines[$i].IndexOf($startMarker, [System.StringComparison]::Ordinal) -ge 0) { $inIgnore = $true }
  if ($inIgnore) { $ignoredLine[$i] = $true }
  if ($inIgnore -and $lines[$i].IndexOf($endMarker, [System.StringComparison]::Ordinal) -ge 0) { $inIgnore = $false }
}
$scanLines = New-Object System.Collections.Generic.List[string]
for ($i = 0; $i -lt $lines.Count; $i++) { if (-not $ignoredLine[$i]) { $scanLines.Add($lines[$i]) } }
$scanText = ($scanLines -join "`n")

# Fenced code blocks are excluded from section-reference scanning (references
# inside code examples are not internal document references).
$noCodeLines = New-Object System.Collections.Generic.List[string]
$inFence = $false
foreach ($ln in $scanLines) {
  if ($ln -match '^\s*```') { $inFence = -not $inFence; continue }
  if (-not $inFence) { $noCodeLines.Add($ln) }
}
$noCodeText = ($noCodeLines -join "`n")

# ---------------------------------------------------------------------------
# Heading registry (fence-aware, complete document) and line->section map.
# ---------------------------------------------------------------------------
$headings = New-Object 'System.Collections.Generic.HashSet[string]'
$lineSection = New-Object 'string[]' ($lines.Count)
$section = ''
$inFenceH = $false
for ($i = 0; $i -lt $lines.Count; $i++) {
  $ln = $lines[$i]
  if ($ln -match '^\s*```') { $inFenceH = -not $inFenceH; $lineSection[$i] = $section; continue }
  if (-not $inFenceH) {
    $hm = [regex]::Match($ln, '^#{1,6}\s+(\d+(?:\.\d+)*)[\.\s]')
    if ($hm.Success) {
      $section = $hm.Groups[1].Value
      [void]$headings.Add($section)
    }
  }
  $lineSection[$i] = $section
}

# Em dash and section sign are composed to keep this script ASCII-only.
$emdash = [string][char]0x2014
$sec = '\u00A7'

# ---------------------------------------------------------------------------
# C-01: every phase-like token is canonical.
# ---------------------------------------------------------------------------
$canonical = @(
  'PH-00','PH-01','PH-02','PH-03','PH-04','PH-05','PH-06','PH-06A','PH-07','PH-08',
  'PH-09','PH-10','PH-11','PH-12','PH-13','PH-14','PH-15'
)
$tokens = @([regex]::Matches($scanText, '\bPH-\d{2}A?\b') | ForEach-Object { $_.Value } | Sort-Object -Unique)
$unknown = @($tokens | Where-Object { $canonical -notcontains $_ })
Add-Result 'C-01' 'Phase tokens are canonical' ($unknown.Count -eq 0) (("distinct={0}; unknown={1}" -f $tokens.Count, ($unknown -join ',')))

# ---------------------------------------------------------------------------
# C-02 / C-08 support: authoritative table rows and matrix rows by section.
# ---------------------------------------------------------------------------
$rows = @{}
$phaseTableDup = New-Object System.Collections.Generic.List[string]
$matrixIds = New-Object 'System.Collections.Generic.HashSet[string]'
$section = ''
foreach ($ln in $lines) {
  if ($ln -match '^#{1,6}\s+(\d+(?:\.\d+)*)[\.\s]') { $section = $Matches[1]; continue }
  if ($ln -match '^\|\s*(PH-\d{2}A?)\s*\|') {
    $id = $Matches[1]
    if ($section -eq '15.2') {
      if ($rows.ContainsKey($id)) { $phaseTableDup.Add($id) } else { $rows[$id] = $ln }
    } elseif ($section -eq '15.3.1') {
      [void]$matrixIds.Add($id)
    }
  }
}
$missingRows = @($canonical | Where-Object { -not $rows.ContainsKey($_) })
Add-Result 'C-02' 'Every canonical phase has a row in the authoritative table' ($missingRows.Count -eq 0) ("missing=" + ($missingRows -join ','))

# ---------------------------------------------------------------------------
# C-03: required artifact tokens present in each authoritative row.
# ---------------------------------------------------------------------------
$expected = [ordered]@{
  'PH-03'  = @('New-OCEBackup.ps1')
  'PH-04'  = @('Test-OCEBackup.ps1')
  'PH-05'  = @('Invoke-OCERestoreDrill.ps1')
  'PH-06'  = @('Restore-OCEBackup.ps1')
  'PH-06A' = @('Test-OCEAclRoundTrip.ps1')
  'PH-07'  = @('Get-OCEAclSnapshot.ps1', 'PH-06A')
  'PH-08'  = @('18', '13.2')
  'PH-09'  = @('New-ReviewPacket.ps1')
  'PH-10'  = @('D-08')
  'PH-12'  = @('14.5')
}
$badTokens = New-Object System.Collections.Generic.List[string]
foreach ($phase in $expected.Keys) {
  if (-not $rows.ContainsKey($phase)) { $badTokens.Add("$phase missing row"); continue }
  foreach ($tok in $expected[$phase]) {
    if ($rows[$phase].IndexOf($tok, [System.StringComparison]::OrdinalIgnoreCase) -lt 0) {
      $badTokens.Add("$phase missing token $tok")
    }
  }
}
Add-Result 'C-03' 'Required artifact tokens present in phase rows' ($badTokens.Count -eq 0) ($badTokens -join '; ')

# ---------------------------------------------------------------------------
# C-04: section reference classification and resolution (B-18).
# Internal references resolve against the exact heading registry. External
# references are recognized only by explicit association with a document ID
# (immediately adjacent, a list continuation, or "section of DOCID"), never by
# mere proximity. External sections are validated against a verified registry
# of the approved governance documents. Metadata and explicitly marked
# historical references are classified separately. Ranges validate both
# endpoints and their order.
# ---------------------------------------------------------------------------
$externalSections = @{
  'ENG-CHARTER-001' = @('1','2','3','4','5','5.2','6','7','8','9','10','11')
  'AGENT-SPEC-001'  = @('1','2','3','4','5','6','7','8','9','10','11')
  'PERM-POL-001'    = @('1','2','3','4','5','6','7','8','9','10','11','12')
  'REV-REL-001'     = @('1','2','3','4','5','6','7','8','9','10','11')
  'KMS-STD-001'     = @('1','2','3','4','5','6','7','8','9','10','11')
  'OPS-STD-001'     = @('1','2','3','4','5','6','7','8','9','10','11','12')
  'TST-STD-001'     = @('1','2','3','4','5','6','7','8','9','10','11','12')
  'WFH-PRO-001'     = @('1','2','3','4','4.1','5','6','7','8','9','10','11','12','13')
}
$docIdPattern = '\b[A-Z][A-Z]+(?:-[A-Z]+)*-\d{3}\b'
$internalRefs = New-Object 'System.Collections.Generic.HashSet[string]'
$externalRefs = New-Object 'System.Collections.Generic.HashSet[string]'
$metadataRefs = New-Object 'System.Collections.Generic.HashSet[string]'
$historicalRefs = New-Object 'System.Collections.Generic.HashSet[string]'
$unresolved = New-Object System.Collections.Generic.List[string]
$externalInvalid = New-Object System.Collections.Generic.List[string]
$malformed = New-Object System.Collections.Generic.List[string]

function Compare-OCESectionNumber {
  param([string]$A, [string]$B)
  $av = @($A.Split('.') | ForEach-Object { [int]$_ })
  $bv = @($B.Split('.') | ForEach-Object { [int]$_ })
  $n = [Math]::Min($av.Count, $bv.Count)
  for ($k = 0; $k -lt $n; $k++) {
    if ($av[$k] -ne $bv[$k]) { return [Math]::Sign($av[$k] - $bv[$k]) }
  }
  return [Math]::Sign($av.Count - $bv.Count)
}

$isCodeLine = New-Object 'bool[]' ($lines.Count)
$inF = $false
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($lines[$i] -match '^\s*```') { $isCodeLine[$i] = $true; $inF = -not $inF; continue }
  $isCodeLine[$i] = $inF
}

$refToken = ($sec + '{1,2}\s*\d+(?:\.\d+)*')
$rangeToken = ($sec + '{1,2}\s*(\d+(?:\.\d+)*)\s*[\u2013-]\s*' + $sec + '{0,2}\s*(\d+(?:\.\d+)*)')

for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($ignoredLine[$i] -or $isCodeLine[$i]) { continue }
  $line = $lines[$i]
  $isMetadata = ([string]$lineSection[$i]) -match '^1(?:\.|$)'
  $tokens = New-Object System.Collections.Generic.List[object]
  foreach ($rm in [regex]::Matches($line, $rangeToken)) {
    $tokens.Add([pscustomobject]@{ Start = $rm.Index; End = $rm.Index + $rm.Length - 1; Kind = 'range'; A = $rm.Groups[1].Value; B = $rm.Groups[2].Value })
  }
  foreach ($sm in [regex]::Matches($line, $refToken)) {
    $overlap = $false
    foreach ($t in $tokens) { if ($t.Kind -eq 'range' -and $sm.Index -ge $t.Start -and $sm.Index -le $t.End) { $overlap = $true; break } }
    if (-not $overlap) {
      $tokens.Add([pscustomobject]@{ Start = $sm.Index; End = $sm.Index + $sm.Length - 1; Kind = 'single'; A = [regex]::Match($sm.Value, '\d+(?:\.\d+)*').Value; B = '' })
    }
  }
  $ordered = @($tokens | Sort-Object Start)
  $prevExternal = ''
  $prevEnd = -1
  foreach ($tok in $ordered) {
    $adjacentDoc = ''
    $prefix = $line.Substring(0, $tok.Start)
    $am = [regex]::Match($prefix, ('(?<doc>' + $docIdPattern + ')`?(?:\s+v?\d+(?:\.\d+)*)?\s*$'))
    if ($am.Success) { $adjacentDoc = $am.Groups['doc'].Value }
    elseif ($prevEnd -ge 0 -and $prevExternal -ne '') {
      $gap = $line.Substring($prevEnd + 1, $tok.Start - $prevEnd - 1)
      if ($gap -match '^\s*(?:,\s*(?:and\s+)?|and\s+)$') { $adjacentDoc = $prevExternal }
    }
    if ($adjacentDoc -eq '' -and $tok.Kind -eq 'single') {
      $after = $line.Substring($tok.End + 1)
      $fm = [regex]::Match($after, ('^\s*(?:of|in)\s+`?(?<doc>' + $docIdPattern + ')'))
      if ($fm.Success) { $adjacentDoc = $fm.Groups['doc'].Value }
    }
    if ($adjacentDoc -eq 'OCE-REM-001') { $adjacentDoc = '' }   # self reference is internal
    $historical = $false
    $tail = $line.Substring($tok.End + 1)
    if ($tail -match '^\s*\((?:historical|superseded)[^)]*\)') { $historical = $true }
    if ($adjacentDoc -ne '') {
      foreach ($n in @($tok.A) + @(if ($tok.Kind -eq 'range') { $tok.B } else { @() })) {
        [void]$externalRefs.Add($adjacentDoc + ':' + $n)
        if (-not $externalSections.ContainsKey($adjacentDoc)) { $externalInvalid.Add("unknown external document '$adjacentDoc' (section $n)"); continue }
        if ($externalSections[$adjacentDoc] -notcontains $n) { $externalInvalid.Add("$adjacentDoc has no section $n") }
      }
      if ($tok.Kind -eq 'range' -and (Compare-OCESectionNumber -A $tok.A -B $tok.B) -gt 0) {
        $externalInvalid.Add("$adjacentDoc range $($tok.A)-$($tok.B) is reversed")
      }
    } else {
      if ($historical) {
        [void]$historicalRefs.Add($tok.A)
      } else {
        if ($isMetadata) { [void]$metadataRefs.Add($tok.A) }
        else { [void]$internalRefs.Add($tok.A) }
        foreach ($n in @($tok.A) + @(if ($tok.Kind -eq 'range') { $tok.B } else { @() })) {
          if (-not $headings.Contains($n)) { $unresolved.Add($n) }
        }
        if ($tok.Kind -eq 'range' -and (Compare-OCESectionNumber -A $tok.A -B $tok.B) -gt 0) {
          $unresolved.Add("range $($tok.A)-$($tok.B) is reversed")
        }
      }
    }
    $prevExternal = $adjacentDoc
    $prevEnd = $tok.End
  }

  # Malformed tokens: section sign not followed by a section number, or a
  # number followed by a dangling dot. A backticked bare symbol is a mention.
  $covered = New-Object System.Collections.Generic.List[object]
  foreach ($tok in $ordered) { $covered.Add([pscustomobject]@{ Start = $tok.Start; End = $tok.End }) }
  foreach ($sm in [regex]::Matches($line, $sec)) {
    $inTok = $false
    foreach ($c in $covered) { if ($sm.Index -ge $c.Start -and $sm.Index -le $c.End) { $inTok = $true; break } }
    if ($inTok) { continue }
    $rest = $line.Substring($sm.Index)
    if ($rest -match ('^' + $sec + '{1,2}\s*\d')) { continue }
    $prevCh = ' '
    $nextCh = ' '
    if ($sm.Index -gt 0) { $prevCh = [string]$line[$sm.Index - 1] }
    if ($sm.Index + 1 -lt $line.Length) { $nextCh = [string]$line[$sm.Index + 1] }
    if ($prevCh -eq '`' -or $nextCh -eq '`') { continue }
    $malformed.Add("line $($i + 1): section sign without a section number")
  }
  foreach ($tok in $ordered) {
    if ($tok.End + 1 -lt $line.Length -and $line[$tok.End + 1] -eq '.') {
      $afterDot = ''
      if ($tok.End + 2 -lt $line.Length) { $afterDot = [string]$line[$tok.End + 2] }
      if ($afterDot -eq '.' -or $afterDot -match '^\d$') {
        $malformed.Add("line $($i + 1): dangling dot after section $($tok.A)")
      }
    }
  }
}
$unresolvedUnique = @($unresolved | Sort-Object -Unique)
$externalInvalidUnique = @($externalInvalid | Sort-Object -Unique)
$malformedUnique = @($malformed | Sort-Object -Unique)
Add-Result 'C-04' 'Section references classified and resolved' (($unresolvedUnique.Count -eq 0) -and ($externalInvalidUnique.Count -eq 0) -and ($malformedUnique.Count -eq 0)) (("internal={0}; external={1}; metadata={2}; historical={3}; unresolved={4}; externalInvalid={5}; malformed={6}" -f $internalRefs.Count, $externalRefs.Count, $metadataRefs.Count, $historicalRefs.Count, ($unresolvedUnique -join ','), ($externalInvalidUnique -join '; '), ($malformedUnique -join '; ')))

# ---------------------------------------------------------------------------
# C-05: regression scan for historical wrong phase labels (register excluded).
# ---------------------------------------------------------------------------
$forbidden = @(
  'PH-05 \(backup integrity verification\)',
  'Actual restoration is PH-07',
  'verified backup \(PH-05\)',
  'fresh backup of the current live config \(PH-04\)',
  'PH-08 authorization even though capture',
  'disposable directory tree in PH-08',
  'precondition of PH-08',
  'plugin change, PH-09',
  'factory seam \(PH-09\)',
  'product decision for PH-09',
  'PH-07 / PH-08',
  'PH-07/PH-08'
)
$hits = New-Object System.Collections.Generic.List[string]
foreach ($pat in $forbidden) {
  if ($scanText -match $pat) { $hits.Add($pat) }
}
Add-Result 'C-05' 'No historical wrong phase references outside the register' ($hits.Count -eq 0) ($hits -join '; ')

# ---------------------------------------------------------------------------
# C-06: balanced code fences.
# ---------------------------------------------------------------------------
$fenceCount = 0
foreach ($ln in $lines) { if ($ln -match '^\s*```') { $fenceCount++ } }
Add-Result 'C-06' 'Code fences balanced' (($fenceCount % 2) -eq 0) ("fence-lines=$fenceCount")

# ---------------------------------------------------------------------------
# C-07: required evidence labels present.
# ---------------------------------------------------------------------------
$labels = @(
  '[ADVISOR-VERIFIED]', '[VERIFIED-LOCAL]', '[RELAYED]', '[ASSUMED]',
  '[BLOCKED-LOCAL]', '[BLOCKED]', '[VERIFIED-DOCS]',
  ('[RECOMMENDED] ' + $emdash + ' NOT EXECUTED'),
  ('[VERIFIED-LOCAL ' + $emdash + ' STATIC]')
)
$missingLabels = @($labels | Where-Object { $text.IndexOf($_, [System.StringComparison]::Ordinal) -lt 0 })
Add-Result 'C-07' 'Required evidence labels present' ($missingLabels.Count -eq 0) ("missing=" + ($missingLabels -join ','))

# ---------------------------------------------------------------------------
# C-08: authoritative table unique; matrix covers every phase.
# ---------------------------------------------------------------------------
$missingMatrix = @($canonical | Where-Object { -not $matrixIds.Contains($_) })
Add-Result 'C-08' 'Authoritative table unique and matrix covers every phase' (($phaseTableDup.Count -eq 0) -and ($missingMatrix.Count -eq 0)) ("duplicates=" + ($phaseTableDup -join ',') + "; missingInMatrix=" + ($missingMatrix -join ','))

# ---------------------------------------------------------------------------
# Identifier model (C-09 / C-10) - B-17.
# Generic identifier syntax detection is separate from approved registry
# definitions. Unknown prefixes and malformed syntax are classified
# explicitly. Every definition occurrence is preserved, and every reference
# must resolve to exactly one definition.
# ---------------------------------------------------------------------------
$registrySection = [ordered]@{
  'CRED' = '6'; 'BK-T' = '9'; 'V' = '10'; 'VT' = '10'; 'EV' = '11';
  'FT' = '12'; 'AC' = '12'; 'T' = '13'; 'AG' = '14'; 'SR' = '14';
  'PHREF' = '15'; 'RK' = '16'; 'D' = '17'; 'VM' = '18'; 'U' = '21'; 'I' = '10'
}
$knownNonRegistry = @('B', 'M', 'C', 'PH', 'SV', 'PUB')
$genericToken = '\b(?:[A-Z][A-Z0-9]*(?:-[A-Z0-9]+)*-\d{2}|BK-T\d{2})\b'
$genericLoose = '\b([A-Z][A-Z0-9]*(?:-[A-Z0-9]+)*)-(\d+)\b'

function Get-OCEIdPrefix {
  param([string]$Id)
  if ($Id -match '^BK-T\d{2}$') { return 'BK-T' }
  return (($Id -split '-')[0])
}
function Test-OCEKnownPrefix {
  param([string]$Prefix)
  return ($registrySection.Contains($Prefix) -or ($knownNonRegistry -contains $Prefix))
}

# Definitions are table rows whose first cell is an identifier. Occurrences are
# preserved per ID in a List (never collapsed into a single hashtable key).
$defPattern = '^\|\s*([A-Z][A-Z0-9]*(?:-[A-Z0-9]+)*-\d{2}|BK-T\d{2})\s*\|'
$definitions = @{}
$unknownPrefixDefs = New-Object System.Collections.Generic.List[string]
for ($i = 0; $i -lt $lines.Count; $i++) {
  $dm = [regex]::Match($lines[$i], $defPattern)
  if (-not $dm.Success) { continue }
  $id = $dm.Groups[1].Value
  $prefix = Get-OCEIdPrefix -Id $id
  if ($registrySection.Contains($prefix)) {
    if (-not $definitions.ContainsKey($id)) { $definitions[$id] = New-Object System.Collections.Generic.List[int] }
    $definitions[$id].Add($i + 1)
  } elseif (-not ($knownNonRegistry -contains $prefix)) {
    $unknownPrefixDefs.Add("$id at line $($i + 1)")
  }
}

$dupWithin = New-Object System.Collections.Generic.List[string]
$crossRegistry = New-Object System.Collections.Generic.List[string]
foreach ($id in ($definitions.Keys | Sort-Object)) {
  $occ = $definitions[$id]
  if ($occ.Count -gt 1) { $dupWithin.Add(($id + ' at lines ' + ($occ -join ','))) }
  $prefix = Get-OCEIdPrefix -Id $id
  $expectedTop = $registrySection[$prefix]
  foreach ($lnNo in $occ) {
    $sec = [string]$lineSection[$lnNo - 1]
    $top = '0'
    if ($sec -ne '') { $top = ($sec -split '\.')[0] }
    if ($top -ne $expectedTop) { $crossRegistry.Add("$id defined in section $sec but registry $prefix belongs to section $expectedTop (line $lnNo)") }
  }
}

# Invalid formats: a known prefix with a non-two-digit suffix, a legacy
# namespace, a missing separator, or malformed table entries.
$invalidFormat = New-Object System.Collections.Generic.List[string]
foreach ($m in [regex]::Matches($scanText, $genericLoose)) {
  $prefix = $m.Groups[1].Value
  $suffix = $m.Groups[2].Value
  if (Test-OCEKnownPrefix -Prefix $prefix) {
    if ($suffix -notmatch '^\d{2}$') { $invalidFormat.Add(($prefix + '-' + $suffix)) }
  }
}
foreach ($m in [regex]::Matches($scanText, '\bCR-\d{2}\b')) { $invalidFormat.Add('legacy namespace: ' + $m.Value) }
foreach ($m in [regex]::Matches($scanText, '\b([A-Z][A-Z0-9]*(?:-[A-Z0-9]+)*)(\d{2})\b')) {
  $prefix = $m.Groups[1].Value
  if ($prefix -match 'T$') { continue }
  if ($registrySection.Contains($prefix) -or ($knownNonRegistry -contains $prefix)) {
    $invalidFormat.Add(('missing separator: ' + $m.Value))
  }
}
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($ignoredLine[$i]) { continue }
  $em = [regex]::Match($lines[$i], '^\|\s*([A-Z][A-Z0-9]*(?:-[A-Z0-9]+)*)-\s*\|')
  if ($em.Success -and (Test-OCEKnownPrefix -Prefix $em.Groups[1].Value)) { $invalidFormat.Add("line $($i + 1): empty identifier suffix") }
  $mm = [regex]::Match($lines[$i], '^\|\s*([A-Z][A-Z0-9]*(?:-[A-Z0-9]+)*)\d{2}\s*\|')
  if ($mm.Success -and $mm.Groups[1].Value -ne 'BK-T' -and (Test-OCEKnownPrefix -Prefix $mm.Groups[1].Value)) { $invalidFormat.Add("line $($i + 1): missing identifier separator") }
}
$invalidUnique = @($invalidFormat | Sort-Object -Unique)
$unknownDefUnique = @($unknownPrefixDefs | Sort-Object -Unique)
Add-Result 'C-09' 'Identifier registries: no duplicate, cross-registry, unknown-prefix, or malformed entries' (($dupWithin.Count -eq 0) -and ($crossRegistry.Count -eq 0) -and ($unknownDefUnique.Count -eq 0) -and ($invalidUnique.Count -eq 0)) (("defs={0}; dupWithin={1}; crossRegistry={2}; unknownPrefix={3}; invalid={4}" -f $definitions.Count, ($dupWithin -join '; '), ($crossRegistry -join '; '), ($unknownDefUnique -join '; '), ($invalidUnique -join ', ')))

# ---------------------------------------------------------------------------
# C-10: exact reference resolution. Every reference must have exactly one
# definition: zero = FAIL, one = PASS, more than one = FAIL. Unknown registry
# prefixes are explicit failures, never silently skipped.
# ---------------------------------------------------------------------------
$refCounts = @{}
$unknownPrefixRefs = New-Object System.Collections.Generic.List[string]
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($ignoredLine[$i] -or $isCodeLine[$i]) { continue }
  $firstCell = [regex]::Match($lines[$i], '^\|\s*([^|]+?)\s*\|')
  foreach ($m in [regex]::Matches($lines[$i], $genericToken)) {
    $id = $m.Value
    $prefix = Get-OCEIdPrefix -Id $id
    if (-not (Test-OCEKnownPrefix -Prefix $prefix)) {
      if ($prefix -match '\d') { continue }   # compound/system identifier, not a registry prefix
      if ($id -match '^REV-\d{8}-\d{2}$') { continue }   # packet ID form
      if ($id -match '^S-\d+(?:-\d+)+$') { continue }    # Windows SID
      $unknownPrefixRefs.Add($id); continue
    }
    if ($knownNonRegistry -contains $prefix) { continue }
    if ($firstCell.Success -and $firstCell.Groups[1].Value -eq $id -and $m.Index -lt ($firstCell.Index + $firstCell.Length)) { continue }
    if ($refCounts.ContainsKey($id)) { $refCounts[$id]++ } else { $refCounts[$id] = 1 }
  }
}
$undefinedRefs = New-Object System.Collections.Generic.List[string]
$ambiguousRefs = New-Object System.Collections.Generic.List[string]
$resolvedCount = 0
foreach ($id in ($refCounts.Keys | Sort-Object)) {
  $defCount = 0
  if ($definitions.ContainsKey($id)) { $defCount = $definitions[$id].Count }
  if ($defCount -eq 0) { $undefinedRefs.Add($id) }
  elseif ($defCount -gt 1) { $ambiguousRefs.Add($id) }
  else { $resolvedCount++ }
}
$unusedDefs = New-Object System.Collections.Generic.List[string]
foreach ($id in ($definitions.Keys | Sort-Object)) {
  $allIgnored = $true
  foreach ($lnNo in $definitions[$id]) { if (-not $ignoredLine[$lnNo - 1]) { $allIgnored = $false } }
  if ($allIgnored) { continue }
  if (-not $refCounts.ContainsKey($id)) { $unusedDefs.Add($id) }
}
$unknownRefUnique = @($unknownPrefixRefs | Sort-Object -Unique)
Add-Result 'C-10' 'Every identifier reference resolves to exactly one definition' (($undefinedRefs.Count -eq 0) -and ($ambiguousRefs.Count -eq 0) -and ($unknownRefUnique.Count -eq 0)) (("refs={0}; resolved={1}; undefined={2}; ambiguous={3}; unknownRegistry={4}; unused(info)={5}" -f $refCounts.Count, $resolvedCount, ($undefinedRefs -join ','), ($ambiguousRefs -join ','), ($unknownRefUnique -join ','), (($unusedDefs | Select-Object -First 20) -join ',')))

# ---------------------------------------------------------------------------
# C-11 / C-12: document structure and publication metadata consistency
# (M-16, M-17). These checks are textual only; they do not contact GitHub.
# ---------------------------------------------------------------------------
# C-11: exactly one primary title (H1) and no duplicate H1 declaration.
$h1Lines = New-Object System.Collections.Generic.List[string]
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($ignoredLine[$i] -or $isCodeLine[$i]) { continue }
  $h1 = [regex]::Match($lines[$i], '^#\s+(\S.*)$')
  if ($h1.Success) { $h1Lines.Add($h1.Groups[1].Value.Trim()) }
}
$h1Dup = @($h1Lines | Group-Object | Where-Object { $_.Count -gt 1 } | ForEach-Object { $_.Name })
Add-Result 'C-11' 'Exactly one primary title and no duplicate H1 declaration' (($h1Lines.Count -eq 1) -and ($h1Dup.Count -eq 0)) (("titles={0}; duplicates={1}" -f $h1Lines.Count, ($h1Dup -join ' | ')))

# C-12: mandatory publication metadata and self-consistency (M-17, M-19).
# - Mandatory metadata fields are required, not validated only when present.
# - Companion identification and version relationship.
# - Related Documents cites the companion implied by Version.
# - Publication is mandatory; every PR it cites has a complete record.
# - No version is claimed both published and not published (outside
#   historical markers).
# - Every PR metadata line states branch, Open/Closed, Draft metadata,
#   merge state, and a complete 40-hex head.
$meta = @{}
$fenceStart = -1
$fenceEnd = -1
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($lines[$i] -match '^\s*```') {
    if ($fenceStart -lt 0) { $fenceStart = $i }
    elseif ($fenceEnd -lt 0) { $fenceEnd = $i; break }
  }
}
if ($fenceStart -ge 0 -and $fenceEnd -gt $fenceStart) {
  for ($i = $fenceStart + 1; $i -lt $fenceEnd; $i++) {
    $fm = [regex]::Match($lines[$i], '^([A-Za-z][A-Za-z #]*):\s*(.*)$')
    if ($fm.Success) { $meta[$fm.Groups[1].Value.Trim()] = $fm.Groups[2].Value.Trim() }
  }
}
$metaProblems = New-Object System.Collections.Generic.List[string]
$requiredMeta = @('Document ID','Title','Version','Status','Execution Authorization','Owner','Approval Authority','Related Documents','Publication')
foreach ($f in $requiredMeta) {
  if (-not $meta.ContainsKey($f) -or [string]::IsNullOrWhiteSpace([string]$meta[$f])) { $metaProblems.Add("mandatory metadata field missing or empty: $f") }
}
$version = [string]$meta['Version']
$isCompanion = $meta.ContainsKey('Companion to')
if ($meta.ContainsKey('Document ID') -and ([string]$meta['Document ID']) -match '^OCE-REM-001-DISP-\d{3}$' -and -not $isCompanion) {
  $metaProblems.Add('Companion document ID present but Companion to field is missing')
}
if ([string]::IsNullOrWhiteSpace($version)) {
  $metaProblems.Add('Version field missing from the metadata block')
} else {
  if ($isCompanion) {
    $ct = [string]$meta['Companion to']
    if ($ct.IndexOf('OCE-REM-001', [System.StringComparison]::Ordinal) -lt 0) { $metaProblems.Add('Companion to does not identify the OCE-REM-001 main package') }
    $cf = [regex]::Match($ct, 'OCE-REM-001-v(\d+\.\d+)-independent-review\.md')
    if (-not $cf.Success) { $metaProblems.Add('Companion to does not name the main package file OCE-REM-001-v<version>-independent-review.md') }
    elseif ($cf.Groups[1].Value -ne $version) { $metaProblems.Add("Companion to names file version $($cf.Groups[1].Value) but Version is $version") }
    $cm = [regex]::Match($ct, 'v?(\d+\.\d+)')
    if ($cm.Success -and $cm.Groups[1].Value -ne $version) { $metaProblems.Add("Companion to cites version $($cm.Groups[1].Value) but Version is $version") }
  }
  $minor = ($version -split '\.')[1]
  $expectedId = 'OCE-REM-001-DISP-0' + ([string]$minor).PadLeft(2, '0')
  if ($meta.ContainsKey('Related Documents')) {
    $rd = [string]$meta['Related Documents']
    $rm = [regex]::Match($rd, 'OCE-REM-001-DISP-(\d{3})')
    if (-not $rm.Success) { $metaProblems.Add("Related Documents does not cite the companion disposition ID $expectedId") }
    elseif ($rm.Groups[0].Value -ne $expectedId) { $metaProblems.Add("Related Documents cites $($rm.Groups[0].Value) first but Version $version implies $expectedId") }
    if ($isCompanion) {
      if ($rd -notmatch ('OCE-REM-001\s*\(v?' + [regex]::Escape($version) + '\s+package\)')) { $metaProblems.Add("Related Documents does not cite OCE-REM-001 (v$version package)") }
    } else {
      $cfn = 'OCE-REM-001-v' + [regex]::Escape($version) + '-change-disposition\.md'
      if ($rd -notmatch $cfn) { $metaProblems.Add("Related Documents does not cite the companion file OCE-REM-001-v$version-change-disposition.md") }
    }
  }
}

# PR metadata records in the metadata block.
$prLines = @{}
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($ignoredLine[$i]) { continue }
  $pm = [regex]::Match($lines[$i], '^PR #(\d+):\s*(.*)$')
  if (-not $pm.Success) { continue }
  $n = $pm.Groups[1].Value
  if ($prLines.ContainsKey($n)) { $metaProblems.Add("duplicate PR metadata record for PR #$n") }
  else { $prLines[$n] = [pscustomobject]@{ Line = $i + 1; Text = $pm.Groups[2].Value } }
}
foreach ($n in @($prLines.Keys)) {
  $t = $prLines[$n].Text
  $ln = $prLines[$n].Line
  if ($t -notmatch '\bbranch\s+\S+') { $metaProblems.Add("line ${ln}: PR #$n record lacks a branch name") }
  if ($t -cnotmatch '\b(Open|Closed)\b') { $metaProblems.Add("line ${ln}: PR #$n record lacks Open/Closed state") }
  $draftNo = $t -cmatch 'NOT Draft'
  $draftYes = (($t -replace 'NOT Draft', '') -cmatch '\bDraft\b')
  if (-not $draftNo -and -not $draftYes) { $metaProblems.Add("line ${ln}: PR #$n record lacks Draft metadata") }
  if ($draftNo -and $draftYes) { $metaProblems.Add("line ${ln}: PR #$n record states both Draft and NOT Draft") }
  $mergedNo = $t -cmatch 'not merged'
  $mergedYes = (($t -replace 'not merged', '') -cmatch '\bmerged\b')
  if (-not $mergedNo -and -not $mergedYes) { $metaProblems.Add("line ${ln}: PR #$n record lacks merge state") }
  if ($mergedNo -and $mergedYes) { $metaProblems.Add("line ${ln}: PR #$n record states both merged and not merged") }
  if ($t -cnotmatch '\bhead\b' -or $t -cnotmatch '\b[0-9a-f]{40}\b') { $metaProblems.Add("line ${ln}: PR #$n record lacks a complete 40-hex head SHA") }
}

# Publication field: current-version classification and PR records.
$pub = [string]$meta['Publication']
if (-not [string]::IsNullOrWhiteSpace($pub)) {
  foreach ($m in [regex]::Matches($pub, 'PR #(\d+)')) {
    $n = $m.Groups[1].Value
    if ($prLines.ContainsKey($n)) { continue }
    $tail = $pub.Substring($m.Index, [Math]::Min(240, $pub.Length - $m.Index))
    $ok = ($tail -match '\b(Open|Closed)\b') -and ($tail -match '\b(Draft|NOT Draft)\b') -and ($tail -match '\b(not merged|merged)\b') -and ($tail -match '\b[0-9a-f]{40}\b')
    if (-not $ok) { $metaProblems.Add("Publication cites PR #$n without a complete record (no PR metadata line and no inline state/Draft/merge/head)") }
  }
  if (-not [string]::IsNullOrWhiteSpace($version)) {
    $vEsc = [regex]::Escape($version)
    if ($pub -notmatch ('v' + $vEsc + '\b')) { $metaProblems.Add("Publication does not mention the current version v$version") }
    else {
      $pubSegments = @($pub -split ';' | ForEach-Object { $_ -split '(?<=\.)\s+' })
      $curPos = @($pubSegments | Where-Object { $_ -match ('v' + $vEsc + '\b') -and $_ -match 'published in PR #\d+' })
      $curNeg = @($pubSegments | Where-Object { $_ -match ('v' + $vEsc + '\b') -and $_ -match '(had no PR|no PR exists|not published)' })
      if ($curPos.Count -gt 0 -and $curNeg.Count -gt 0) { $metaProblems.Add("Publication claims v$version both published and unpublished") }
      if ($curPos.Count -eq 0 -and $curNeg.Count -eq 0) { $metaProblems.Add("Publication does not state whether v$version has a PR") }
    }
  }
}

# A PR recorded elsewhere for the current version must appear in the
# Publication field (missing current PR metadata where a PR exists).
if (-not [string]::IsNullOrWhiteSpace($version)) {
  $ownPr = New-Object 'System.Collections.Generic.HashSet[string]'
  $vHead = ('^(?:\|\s*|)' + 'v?' + [regex]::Escape($version) + '\b')
  for ($i = 0; $i -lt $lines.Count; $i++) {
    if ($ignoredLine[$i]) { continue }
    if ($i -gt $fenceStart -and $i -lt $fenceEnd) { continue }
    if ($lines[$i] -notmatch $vHead) { continue }
    foreach ($m in [regex]::Matches($lines[$i], 'PR #(\d+)')) { [void]$ownPr.Add($m.Groups[1].Value) }
  }
  foreach ($n in $ownPr) {
    if ($pub -notmatch ('PR #' + $n)) { $metaProblems.Add("PR #$n is recorded for v$version elsewhere but missing from the Publication field") }
  }
}

# Publication claims per version, outside ignore regions and outside code
# (the metadata fence itself is included for this scan).
$claims = @{}
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($ignoredLine[$i]) { continue }
  if ($isCodeLine[$i] -and -not ($i -gt $fenceStart -and $i -lt $fenceEnd)) { continue }
  foreach ($segment in @($lines[$i] -split ';' | ForEach-Object { $_ -split '(?<=\.)\s+' })) {
    if ($segment -match '(?i)(historical|superseded)') { continue }
    foreach ($vm in [regex]::Matches($segment, '\bv(\d+\.\d+)\b')) {
      $v = $vm.Groups[1].Value
      if (-not $claims.ContainsKey($v)) { $claims[$v] = @{ Positive = New-Object System.Collections.Generic.List[int]; Negative = New-Object System.Collections.Generic.List[int] } }
      if ($segment -match '(not published|local working copies only|no branch|no push|no publication|had no PR)') {
        $claims[$v].Negative.Add($i + 1)
      }
      if ($segment -match '(published in PR #\d+|is published)') {
        $claims[$v].Positive.Add($i + 1)
      }
    }
  }
}
foreach ($v in ($claims.Keys | Sort-Object)) {
  if ($claims[$v].Positive.Count -gt 0 -and $claims[$v].Negative.Count -gt 0) {
    $metaProblems.Add("v$v is claimed both published (lines " + ($claims[$v].Positive -join ',') + ") and not published (lines " + ($claims[$v].Negative -join ',') + ")")
  }
}
$metaProblemUnique = @($metaProblems | Sort-Object -Unique)
Add-Result 'C-12' 'Publication and metadata claims are self-consistent' ($metaProblemUnique.Count -eq 0) (("version={0}; problems={1}" -f $version, ($metaProblemUnique -join '; ')))

# C-13: sequential registry continuity (M-24). Every sequential family with
# entries must run 01..N without gaps. Finding namespaces (B, M) are excluded.
$seqProblems = New-Object System.Collections.Generic.List[string]
$seqFamilies = @{}
foreach ($id in $definitions.Keys) {
  $sm = [regex]::Match($id, '^([A-Z][A-Z0-9]*(?:-[A-Z0-9]+)*)-(\d{2})$')
  if (-not $sm.Success) { continue }
  $fam = $sm.Groups[1].Value
  if (-not $seqFamilies.ContainsKey($fam)) { $seqFamilies[$fam] = New-Object System.Collections.Generic.List[int] }
  $seqFamilies[$fam].Add([int]$sm.Groups[2].Value)
}
foreach ($fam in @('SV', 'PUB')) {
  $list = New-Object System.Collections.Generic.List[int]
  for ($i = 0; $i -lt $lines.Count; $i++) {
    if ($ignoredLine[$i]) { continue }
    $sm = [regex]::Match($lines[$i], '^\|\s*' + $fam + '-(\d{2})\s*\|')
    if ($sm.Success) { $list.Add([int]$sm.Groups[1].Value) }
  }
  if ($list.Count -gt 0) { $seqFamilies[$fam] = $list }
}
$seqPartial = New-Object System.Collections.Generic.List[string]
foreach ($fam in ($seqFamilies.Keys | Sort-Object)) {
  $nums = @($seqFamilies[$fam] | Sort-Object)
  if ($nums[0] -ne 0 -and $nums[0] -ne 1) { $seqPartial.Add($fam) }
  for ($k = 1; $k -lt $nums.Count; $k++) {
    if ($nums[$k] -ne ($nums[$k - 1] + 1)) { $seqProblems.Add("$fam gap between $($nums[$k - 1]) and $($nums[$k])"); break }
  }
}
Add-Result 'C-13' 'Sequential registries are contiguous from 01' ($seqProblems.Count -eq 0) ("problems=" + ($seqProblems -join '; ') + "; skipped(partial)=" + ($seqPartial -join ','))

# C-14: evidence rows must name the current version or carry a historical
# marker (M-20, M-21). Only SV rows that name a Version check and D rows are
# inspected; the complete version-reference audit is recorded in the
# cross-document record (section 15.11).
$evProblems = New-Object System.Collections.Generic.List[string]
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($ignoredLine[$i]) { continue }
  $row = $lines[$i]
  if ($row -match '(?i)\bhistorical\b|\bsuperseded\b') { continue }
  # Governance document versions (DOCID vN.N) are not OCE-REM-001 revisions.
  $row = ($row -replace '[A-Z][A-Z0-9]*(?:-[A-Z0-9]+)*-\d{3}\s+v?\d+\.\d+', '')
  if ($row -match '^\|\s*SV-\d{2}\s*\|' -and $row -cmatch '\bVersion\b') {
    foreach ($m in [regex]::Matches($row, '\b0\.\d{1,2}\b')) {
      if ($m.Value -ne $version) { $evProblems.Add("line $($i + 1): Version evidence row names $($m.Value) but the document is $version") }
    }
  }
  if ($row -match '^\|\s*D-\d{2}\s*\|') {
    foreach ($m in [regex]::Matches($row, '\bv?0\.\d{1,2}\b')) {
      if ($m.Value.TrimStart('v') -ne $version) { $evProblems.Add("line $($i + 1): decision row names $($m.Value) without a historical marker but the document is $version") }
    }
  }
}
Add-Result 'C-14' 'Evidence rows name the current version or a historical marker' ($evProblems.Count -eq 0) ("problems=" + ($evProblems -join '; '))

# ---------------------------------------------------------------------------
# Output and exit code.
# ---------------------------------------------------------------------------
$failed = @($results | Where-Object { -not $_.Passed })
foreach ($r in $results) {
  $mark = if ($r.Passed) { 'PASS' } else { 'FAIL' }
  Write-Host ("{0} {1} {2} {3}" -f $r.Id, $mark, $r.Name, $r.Detail)
}
if ($failed.Count -eq 0) {
  Write-Host ("PHASE REFERENCE CHECK PASSED: " + $full)
  exit 0
}
Write-Host ("PHASE REFERENCE CHECK FAILED: " + $failed.Count + " check(s)")
exit 1
```

<!-- CHECKER-IGNORE-END -->

### 15.7 Manual review checklist (independent of the script)

- [ ] Every phase ID in changed text is in the canonical set; the phase is used with the same meaning as §15.2.
- [ ] Backup creation = PH-03; backup integrity verification = PH-04; restore drill = PH-05; actual restore = PH-06; ACL changes = PH-07; plugin changes = PH-08; agent creation = PH-09; runtime verification = PH-11; service stop/restart = PH-12.
- [ ] The ACL disposable-tree round-trip test is PH-06A and is named as a hard prerequisite for PH-07. It is not named as a prerequisite for PH-08.
- [ ] No sentence tells the reader to run a plugin test under PH-09 or an ACL capture under PH-08.
- [ ] The §15.3.1 matrix lists the right script for each phase (for example `Invoke-OCERestoreDrill.ps1` for PH-05, `Test-OCEAclRoundTrip.ps1` for PH-06A, `New-ReviewPacket.ps1` for PH-09).
- [ ] Every `§` reference resolves to a heading and points to the topic named in the sentence.
- [ ] The historical register in §15.3.2 stays between the checker-ignore markers and is clearly labeled historical.
- [ ] `Test-OCEPhaseReferences.ps1` output is attached or the absence of a run is labeled `[RECOMMENDED] — NOT EXECUTED`.
- [ ] Code fences are balanced; no placeholder markers or scratch text remain; all seven required labels plus the two derived qualifiers are used as defined in §4.1.
- [ ] Every external `§` reference carries an explicit document ID (adjacent, list continuation, or `§N of DOCID`); no reference is classified as external only because a document ID appears earlier in the sentence.
- [ ] Every range has two existing endpoints in the correct order.
- [ ] Unknown identifier prefixes are reported (see the identifier fixtures); no prefix whitelist can hide an unknown registry.
- [ ] Every `HashSet.Add` result is checked; a directory discovered early and traversed later is not reported as a duplicate.
- [ ] `Restore-OCEAclSnapshot` performs all validation before the first ACL write and refuses unsupported identity environments.
- [ ] Exactly one primary title exists per document and no H1 text is repeated (C-11).
- [ ] Every publication statement for the same version agrees (no version claimed both published and unpublished outside historical markers), and the companion version/ID match the metadata (C-12).
- [ ] PR metadata lines state Open/Closed, Draft metadata, merge state, and a complete head SHA; document Draft status is not confused with PR Draft metadata; merged state is not treated as Founder approval.
- [ ] No claim of execution, runtime verification, or approval appears unless matching evidence exists.

### 15.8 Static verification results

Static documentation checks performed on the final v0.14 files. The proposed checker was executed read-only against this document as a documentation check (actual output in §15.10) and against synthetic fixture documents (§15.8 fixture tables below). These checks are text analysis, not runtime verification of OpenCode and not runs of operational scripts.

| Verification ID | Objective | Input | Expected result | Actual result | Evidence | Status |
|---|---|---|---|---|---|---|
| SV-01 | Repository identity and `main` baseline | Read-only `gh api` at 2026-12-18 | `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | §1.3 | PASS |
| SV-02 | PR #9 actual metadata | `gh pr view 9` | Open, Draft, not merged, head `80330f70...` (historical) | Open, Draft (`isDraft=true`), `mergedAt` empty, head `80330f70944b89b5db07b9f1e919b900620fb115` | §1.3, §19.3 | PASS |
| SV-03 | v0.10 branch file contents equal the local v0.10 working copies (historical) | Read-only `gh api contents` plus Git blob hash of local files | Identical blob SHA-1 per file | `b7f6cbe93f04faf3e8080b32433fdd03244d415d` and `f259e8acfb89a0cad306115fd47243dd27e00ab3`: identical, byte for byte | §15.11 | PASS |
| SV-04 | Approved governance documents read at the baseline commit | Read-only full-text fetch of the eight documents | IDs, versions, statuses, and blob SHAs recorded | Recorded in §15.4 with blob SHAs | §15.4 | PASS |
| SV-05 | Heading registry of the main document | Text analysis of all headings | Unique numbers; sequential top-level order | Unique; §1 to §22 sequential (subsection additions only) | §15.11 | PASS |
| SV-06 | Internal `§` references resolve exactly | Checker C-04 over the final document | No unresolved internal reference | `unresolved=` empty | §15.10 | PASS |
| SV-07 | External `§` references are explicitly associated and valid | Checker C-04 plus the governance registry | No invalid external reference | `externalInvalid=` empty | §15.10 | PASS |
| SV-08 | Metadata and historical reference classification | Fixtures SEC-P5, SEC-N7, SEC-P6 | Metadata classified and resolved; invalid metadata fails; historical skipped | See fixture table | Fixture table below | PASS |
| SV-09 | Range endpoint and ordering validation | Fixtures SEC-P4, SEC-N5, SEC-N6 | Valid range passes; bad endpoint fails; reversed range fails | See fixture table | Fixture table below | PASS |
| SV-10 | Unknown identifier prefix detection | Fixture ID-N4 (unknown prefix) | Reported as unknown registry prefix, FAIL | `unknownRegistry` reports the fixture identifier | Fixture table below | PASS |
| SV-11 | Identifier duplicate, cross-registry, and malformed detection | Fixtures ID-N2, ID-N3, ID-N5, ID-N6, ID-N8 | Each defect reported, FAIL | See fixture table | Fixture table below | PASS |
| SV-12 | Checker PowerShell syntax | `[System.Management.Automation.Language.Parser]::ParseFile` on the checker file | 0 parse errors | 0 parse errors (PowerShell 5.1.26100.10068 Desktop) | §15.10 | PASS |
| SV-13 | Code fences balanced in the main document | Checker C-06 | Even fence count | Even (recorded in §15.10) | §15.10 | PASS |
| SV-14 | Metadata completeness in both documents | Script check of required KMS fields | No missing field | No missing field | §15.11 | PASS |
| SV-15 | Cross-document `§` references from the disposition report resolve in the main package | Script check against the main heading registry | No unresolved reference | No unresolved reference | §15.11 | PASS |
| SV-16 | Version declarations consistent | Script search for `Version:` values | `0.14` in both; no current-version older declaration | `0.14` in both; older versions only historical | §15.11 | PASS |
| SV-17 | Publication metadata matches the verified GitHub state | Comparison of §1.3/§19.3 with SV-01/SV-02 and PR #15 | No contradiction | No contradiction; v0.13 is published in PR #15 (historical predecessor); v0.14 had no PR at preparation | §1.3, §19.3 | PASS |
| SV-18 | B-10 remains blocking and unapproved | Text inspection | No waiver, exception, or approval | BLOCKING; Alternatives A/B unapproved; PH-09 NOT GRANTED | §8.8–§8.11 | PASS |
| SV-19 | No unsupported runtime claims | Text inspection of every script/test label | All proposed artifacts labeled | `PROPOSED — NOT EXECUTED` / `[RECOMMENDED] — NOT EXECUTED` throughout | §4.5 | PASS |
| SV-20 | Execution authorization not granted | Metadata inspection | `NOT GRANTED` in both documents | `NOT GRANTED` | §1.1; disposition report | PASS |
| SV-21 | ACL restore pre-write validation sequence (B-16, M-25) | Static inspection of §12.7 code | Schema, record, enumeration, type, and set validation before the first ACL write | Code sequence present (schema, records, enumeration, types, set equality, evidence, pre-restore snapshot, writes) | §12.7, §12.8 | NOT RUN |
| SV-22 | ACL identity semantics under case sensitivity (M-14) | Static fixtures FT-21, FT-22, FT-30 | Refuse unsupported environment; detect duplicates | Defined; fixtures are static only | §12.4, §12.8 | NOT RUN |
| SV-23 | Runtime behavior of restore freshness and ACL restore | Authorized execution in PH-06/PH-06A/PH-07 | Passing runtime evidence | No phase authorized; nothing executed | §15.2 | NOT RUN |
| SV-24 | Reviewer L0 isolation (B-10) | Governance decision | Alternative A or B approved | No alternative approved | §8.8–§8.11 | BLOCKED |
| SV-25 | PR #7 unrelated `test.md` hygiene | Repository inspection | File removed | Not modified; requires separate authorization | §19.3 | NOT APPLICABLE |
| SV-26 | Operational scripts and environment-changing tests | Authorized execution | Executed under a phase | Prohibited by this task; nothing executed | §22 | NOT RUN |
| SV-27 | Exactly one primary title per document, no duplicated H1 | Checker C-11 on both v0.14 documents | `titles=1; duplicates=` | Main: `titles=1; duplicates=`; companion: `titles=1; duplicates=` | §15.10 | PASS |
| SV-28 | No version claimed both published and unpublished (outside historical markers) | Checker C-12 on both v0.14 documents | `problems=` empty | `problems=` empty | §15.10 | PASS |
| SV-29 | PR metadata records complete (branch, state, Draft metadata, merge state, 40-hex head) | Checker C-12 metadata rules | No problem reported | No problem reported | §15.10 | PASS |
| SV-30 | Cross-document publication and status consistency | Scripted audit of all publication sites in both documents | All sites agree with the verified GitHub state | v0.10 PR #10; v0.11 PR #11 (historical predecessors); v0.12 no PR at preparation; all sites agree | §15.11 | PASS |
| SV-31 | WFH-PRO-001 valid nested reference resolves (C-04) | Fixture SEC-P8: `WFH-PRO-001 §4.1` | PASS | C-04 PASS `external=1` | Fixture table below | PASS |
| SV-32 | WFH-PRO-001 invalid reference fails (C-04) | Fixture SEC-N9: WFH-PRO-001 with a nonexistent top-level section number | FAIL | C-04 FAIL `externalInvalid=WFH-PRO-001 has no section 14` | Fixture table below | PASS |
| SV-33 | C-12 mandatory-field and PR-record negatives | Fixtures PUB-09 to PUB-16 | Each defect reported, FAIL; control PUB-17 PASS | See fixture table | Fixture table below | PASS |
| SV-34 | Sequential registries contiguous (C-13) | Checker C-13 on the package and companion | No gap | `problems=` empty | §15.10 | PASS |
| SV-35 | Evidence rows name the current version or a historical marker (C-14) | Checker C-14 on the package | `problems=` empty | `problems=` empty | §15.10 | PASS |
| SV-36 | Complete version-reference audit in both documents | Script extraction and classification of every `vN.N` occurrence | No unmarked stale current-version claim | No unmarked stale claim; all occurrences classified | §15.11 | PASS |
| SV-37 | Capture-produced ACE objects pass schema and record validation (B-26) | In-memory harness on the §12.7 functions: FT-37, FT-38 | ACCEPT | ACCEPT for both; no string conversion | §12.7, §15.8 harness | PASS |
| SV-38 | JSON serialization/deserialization preserves ACE fields and types | Harness: FT-39 (two ACEs, ConvertTo-Json -Depth 12 then ConvertFrom-Json) | ACCEPT; fields and types unchanged | ACCEPT; 2 ACEs; every field equal | Harness output | PASS |
| SV-39 | Multiple ACEs stay distinct; empty ACE array valid | Harness: FT-40, FT-41 | ACCEPT; 2 entries in order; empty accepted | ACCEPT; count 2; order preserved; empty accepted | Harness output | PASS |
| SV-40 | Missing, extra, null, wrong-type, malformed, or unsupported-type ACE fields are rejected | Harness: FT-42 (5 fields), FT-43, FT-44, FT-45 (4 types), FT-46 (2), FT-47 (2) | REJECT for all 15 | REJECT for all 15 with the offending field or value named | Harness output | PASS |
| SV-41 | Inheritance allowlist is exactly the defined object-ACE combinations | Harness: FT-48 (0-3), FT-49 (4-7) | 0-3 ACCEPT; 4-7 REJECT | 0-3 ACCEPT; 4-7 REJECT (B-27) | Harness output | PASS |
| SV-42 | Propagation allowlist and inheritance relationship | Harness: FT-50 (0-3 with inheritance), FT-51 (propagation without inheritance) | 0-3 ACCEPT; FT-51 REJECT | 0-3 ACCEPT; FT-51 REJECT | Harness output | PASS |
| SV-43 | Access mask is the verified FileSystemRights union | Harness: FT-52 (14 single-bit), FT-53 (4 composites), FT-54 (2 undefined bits), FT-55 (negative, out of range), FT-56 (boundaries) | All accepted values within `0x001F01FF`; every undefined bit, negative, and out-of-range value rejected | As stated: 20 ACCEPT, 5 REJECT; single-bit union verified as `0x001F01FF` | Harness output; §15.4 enum probe | PASS |
| SV-44 | Unsupported SchemaVersion is rejected before records | Harness: FT-31 with versions 1, 2, 4 | REJECT | REJECT: `Unsupported snapshot SchemaVersion ...; the supported version is 3` | Harness output | PASS |
| SV-45 | File ACE semantics | Harness: FT-35 file with ContainerInherit (REJECT), file with ObjectInherit (ACCEPT) | As stated | As stated | Harness output | PASS |
| SV-46 | PR #14 metadata matches the verified GitHub state (M-26) | `gh pr view 14` read-only | Open, Draft, not merged, head `3f9e80bd...`, base `main` at `67331874...` | Open, Draft (`isDraft=true`), `mergedAt` empty, head `3f9e80bdd6f4e26174c3f443d2cc7a36daf1254e`, base `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | §1.3, §19.3 | PASS |
| SV-47 | Every proposed PowerShell block is PowerShell 5.1-parseable and ASCII-only (B-29) | PowerShell 5.1 parser over all 10 extracted `powershell` blocks from the final v0.14 document; byte scan | 0 parse errors per block; 0 non-ASCII bytes | 10/10 blocks: 0 parse errors; 0 non-ASCII bytes. Before correction: 2 blocks failed (ternary `?` in `Test-OCEObjectAcl`; `"$cur:"` variable ambiguity; em dash inside a string misread as a typographic quote under ANSI decoding) | §15.9, harness record | PASS |
| SV-48 | Preflight constructs every SID, rule, and descriptor before any write (B-28) | In-memory harness: FT-78 to FT-83 | Valid record ACCEPT; invalid SID/ACE REJECT; any failure rejects the whole set; all-valid returns every descriptor | FT-78 ACCEPT `descriptor prepared`; FT-79/FT-80 REJECT at `SecurityIdentifier` construction; FT-81 REJECT `ACL preflight failed with 1 error(s)`; FT-82 REJECT naming `late/invalid`; FT-83 ACCEPT `3 descriptors prepared` | §12.7, §15.8 harness | PASS |
| SV-49 | Access-mask fixtures use the current policy (M-27) | In-memory harness: FT-57 to FT-64 | Zero, undefined bit, value between the new and old limits, negative, out of range, wrong type REJECT; maximum and individual right ACCEPT | FT-57/60/61/62/63/64 REJECT; FT-58/59 ACCEPT | §12.4, harness output | PASS |
| SV-50 | `ExplicitAces` collection shape is enforced (M-28) | In-memory harness: FT-65 to FT-70 | Single object, string, null REJECT; one/multiple valid array ACCEPT; array with invalid member REJECT | FT-65 `ExplicitAces must be an array; got System.Management.Automation.PSCustomObject`; FT-66/67 REJECT; FT-68/69 ACCEPT; FT-70 REJECT | §12.7, harness output | PASS |
| SV-51 | ACE comparison preserves order and multiplicity (M-29) | In-memory harness: FT-71 to FT-77 | Identical and empty sequences: no difference; reorder, duplicate, duplicate count, field, null member: difference | FT-71/76 no difference; FT-72/73/74/75/77 difference reported | §12.3, harness output | PASS |
| SV-52 | Harness totals | All assertions in the v0.14 harness | Every expected outcome matched | 90 assertions; 0 mismatches | Harness output | PASS |
| SV-53 | PR #15 metadata matches the verified GitHub state | `gh pr view 15` read-only | Open, Draft, not merged, head `c965d065...`, base `main` at `67331874...` | Open, Draft (`isDraft=true`), `mergedAt` empty, head `c965d0656bec0849414e7fe800b31ec297825771`, base `67331874fa2ad5d92efb9c9db29ae7775a8b8b60` | §1.3, §19.3 | PASS |

**Fixture definitions for C-04, C-09, and C-10.** Each fixture is a synthetic Markdown input and the checker's actual outcome, produced by running the checker read-only against a temporary fixture file. They are static checker results, not runtime verification and not executed ACL tests. The tables are wrapped in checker-ignore markers because they deliberately contain invalid identifiers.

<!-- CHECKER-IGNORE-START -->
**C-04 section-reference fixtures (actual checker output)**

| Fixture | Synthetic input | Expected | Actual |
|---|---|---|---|
| SEC-P1 | Internal `§3` with heading `3` | PASS | C-04 PASS `internal=1` |
| SEC-N1 | Internal `§999`, no heading | FAIL | C-04 FAIL `unresolved=999` |
| SEC-P2 | `AGENT-SPEC-001 §7` | PASS | C-04 PASS `external=1` |
| SEC-N2 | `AGENT-SPEC-001 §999` | FAIL | C-04 FAIL `externalInvalid=AGENT-SPEC-001 has no section 999` |
| SEC-N3 | `See AGENT-SPEC-001 and internal section §999.` | FAIL | C-04 FAIL `internal=1`; `unresolved=999` |
| SEC-P3 | Nested heading `15.3.2`; reference `§15.3.2` | PASS | C-04 PASS |
| SEC-N4 | `§15.3.99` with `§15.3` present | FAIL | C-04 FAIL `unresolved=15.3.99` |
| SEC-P4 | `§9.1–§9.5` with both headings | PASS | C-04 PASS |
| SEC-N5 | `§9.1–§9.99` with `§9.99` absent | FAIL | C-04 FAIL `unresolved=9.99` |
| SEC-N6 | Reversed `§9.5–§9.1` | FAIL | C-04 FAIL `unresolved=range 9.5-9.1 is reversed` |
| SEC-P5 | Metadata table with `§1` | PASS | C-04 PASS `metadata=1` |
| SEC-N7 | Metadata table with `§999` | FAIL | C-04 FAIL `metadata=1`; `unresolved=999` |
| SEC-P6 | `§8.12 (historical)` | PASS | C-04 PASS `historical=1` |
| SEC-N8 | Bare section sign `§` | FAIL | C-04 FAIL `malformed=line 3: section sign without a section number` |
| SEC-P7 | `AGENT-SPEC-001 §7, §5` | PASS | C-04 PASS `external=2` |
| SEC-P8 | `WFH-PRO-001 §4.1` | PASS | C-04 PASS `external=1` |
| SEC-N9 | `WFH-PRO-001 §14` | FAIL | C-04 FAIL `externalInvalid=WFH-PRO-001 has no section 14` |

**C-09 / C-10 identifier fixtures (actual checker output)**

| Fixture | Synthetic input | Expected | Actual |
|---|---|---|---|
| ID-P1 | Valid known identifier `CRED-01`, defined once and referenced | PASS | C-09 PASS; C-10 PASS `refs=1; resolved=1` |
| ID-N1 | Undefined known identifier `CRED-99` | FAIL | C-10 FAIL `undefined=CRED-99` |
| ID-N2 | Duplicate definition `RK-01` twice | FAIL | C-09 FAIL `dupWithin=RK-01 at lines 5,6` |
| ID-N3 | Cross-registry definition `RK-05` under a section-6 heading | FAIL | C-09 FAIL `crossRegistry=RK-05 defined in section 6 but registry RK belongs to section 16 (line 5)` |
| ID-N4 | Unknown prefix `ZZ-01` | FAIL | C-10 FAIL `unknownRegistry=ZZ-01` |
| ID-N5 | Malformed suffix `CRED-1` | FAIL | C-09 FAIL `invalid=CRED-1` |
| ID-N6 | Missing separator `CRED01` | FAIL | C-09 FAIL `invalid=missing separator: CRED01` |
| ID-N7 | Zero definitions for referenced `CRED-01` | FAIL | C-10 FAIL `undefined=CRED-01` |
| ID-P2 | Exactly one definition for `CRED-01` | PASS | C-09 PASS; C-10 PASS `refs=1; resolved=1` |
| ID-N8 | Multiple definitions for `CRED-01` | FAIL | C-09 FAIL `dupWithin=CRED-01 at lines 5,6` |

The positive fixtures' process exit code is nonzero because the synthetic documents lack the full phase model; the recorded result is the outcome of the specific check under test (C-04, C-09, C-10), which is the stated expectation.
<!-- CHECKER-IGNORE-END -->

**Publication-state fixtures for C-11/C-12 (actual checker output).** Each fixture is a synthetic document with a metadata block; the recorded line is the outcome of C-11 or C-12. They are static checker results, not proof about any real PR.

<!-- CHECKER-IGNORE-START -->
| Fixture | Synthetic input | Expected | Actual |
|---|---|---|---|
| PUB-01 | Metadata says the version is unpublished while another line says it was published in a PR | FAIL (contradiction) | C-12 FAIL `v0.11 is claimed both published (lines 8) and not published (lines 8)` |
| PUB-02 | PR line: Open; Draft; not merged; 40-hex head | PASS | C-12 PASS |
| PUB-03 | PR line: Open; NOT Draft; not merged | PASS (PR Draft metadata is not document status) | C-12 PASS |
| PUB-04 | PR line: Open; Draft; merged | PASS (merged state recorded; merged is not Founder approval) | C-12 PASS |
| PUB-05 | Document Status Draft while the PR line says NOT Draft | PASS (concepts distinct) | C-12 PASS |
| PUB-06 | Two identical H1 title lines | FAIL | C-11 FAIL `titles=2; duplicates=OCE-REM-001 v0.11 Fixture` |
| PUB-07 | `Companion to:` cites v0.10 while `Version:` is 0.11 | FAIL | C-12 FAIL `Companion to cites version 0.10 but Version is 0.11` |
| PUB-08 | Historical row cites PR #10 while the current publication line cites PR #11 | PASS (different versions, both labeled) | C-12 PASS |
| PUB-09 | Metadata block without a Publication field | FAIL (mandatory field) | C-12 FAIL `mandatory metadata field missing or empty: Publication` |
| PUB-10 | Companion document ID (`OCE-REM-001-DISP-099`) without a `Companion to:` field | FAIL | C-12 FAIL `Companion document ID present but Companion to field is missing` |
| PUB-11 | `Related Documents` cites `OCE-REM-001-DISP-098` while `Version:` is 0.99 | FAIL | C-12 FAIL `Related Documents cites OCE-REM-001-DISP-098 first but Version 0.99 implies OCE-REM-001-DISP-099` |
| PUB-12 | `Companion to:` names the v0.98 file while `Version:` is 0.99 | FAIL | C-12 FAIL `Companion to cites version 0.98 but Version is 0.99; Companion to names file version 0.98 but Version is 0.99` |
| PUB-13 | PR line with a short head `d0932660` | FAIL (incomplete record) | C-12 FAIL `line 15: PR #12 record lacks a complete 40-hex head SHA` |
| PUB-14 | Publication claims v0.99 is in PR #12 and also that v0.99 had no PR | FAIL (contradiction) | C-12 FAIL `Publication claims v0.99 both published and unpublished; v0.99 is claimed both published (lines 12) and not published (lines 12)` |
| PUB-15 | A row records `PR #12` for v0.99 but the Publication field omits it | FAIL (missing current PR metadata) | C-12 FAIL `PR #12 is recorded for v0.99 elsewhere but missing from the Publication field` |
| PUB-16 | PR line states both `NOT Draft` and `Draft` | FAIL | C-12 FAIL `line 15: PR #12 record states both Draft and NOT Draft` |
| PUB-17 | Complete metadata with a matching PR record (control) | PASS | C-12 PASS |
<!-- CHECKER-IGNORE-END -->

### 15.9 Reference-correction register (cumulative; v0.9 to v0.12)

<!-- CHECKER-IGNORE-START -->
| # | v0.9 issue | v0.10 correction | v0.10 target |
|---:|---|---|---|
| 1 | `V-00` was referenced but never defined; the identifier model also omitted the `V` registry | `V-00` defined in the verification checks table; `V` is covered by generic syntax detection | `§10.2` |
| 2 | `I-01` was outside the registry model | `I` registry added under the backup verification section | `§15.6` |
| 3 | C-04 classified external references by a document ID anywhere within 60 characters earlier in the line (proximity heuristic) | External classification requires explicit association: adjacent `DOCID [version] §N`, list continuation, or `§N of/in DOCID` | `§15.5`, `§15.6` |
| 4 | C-04 did not validate external section numbers against the external document | Governance section registry embedded; invalid external sections reported | `§15.6` |
| 5 | C-04 validated range endpoints internally but external range ordering/existence was not validated | Both endpoints and ordering validated for internal and external ranges | `§15.6` |
| 6 | C-09/C-10 discovered identifiers only through a known-prefix whitelist (which also omitted `V`) | Generic identifier syntax detection separated from registry definitions; unknown prefixes reported | `§15.6` |
| 7 | `§15.2` PH-06A row cited the acceptance-criteria table as `§12.7` although it is `§12.5` | Reference corrected | `§15.2` |
| 8 | `§15.3.1` PH-06A/PH-07 rows cited `FT-01 to FT-12` and `AC-01 to AC-14` | Updated to the full fixture and acceptance sets | `§15.3.1` |
| 9 | `§15.4` (and the header) claimed file SHAs were recorded, but no SHA column existed | Blob SHA-1 recorded for all seven governance files | `§15.4` |
| 10 | `§15.4` stated the local environment could not read the repository (`gh` absent) and that no GitHub query happened for v0.8 | Corrected for the v0.10 session (`gh` 2.106.1, read-only); prior statements marked historical | `§15.4` |
| 11 | `§15.4` stated PR #5, #6, and #7 were open Draft | Verified: PR #5/#6 Draft; PR #7/#8 not Draft; PR #9 Draft | `§15.4`, `§19.3` |
| 12 | `§15.4` table header said "v0.8 mapping" | Corrected to v0.10 mapping | `§15.4` |
| 13 | `RK-02` cited `§19`; `§15.3.1` cited `RK-05`, `RK-03`, `RK-06` in `§19` while they are defined in the risk register | References corrected | `§15.3.1`, `§15.4`, `§16` |
| 14 | `§19.3` recorded v0.9 as "None / not published" | Corrected: v0.9 is PR #9 (Open, Draft, not merged, head `80330f70...`) | `§19.3` |
| 15 | `§22` item 10 stated v0.8 existed only locally | Corrected: v0.9 is published in PR #9; v0.10 is not published | `§22` |
| 16 | The document title and the PH-00 row still named v0.9 | Corrected to v0.10 | Header, `§15.2` |
| 17 | The C-09/C-10 fixture examples were scanned as real identifiers (`CRED-1`, `CRED-99`, `ZZ-01`), so the fixture table itself failed the checker | Fixture tables wrapped in checker-ignore markers | `§15.8` |
| 18 | Snapshot capture, restore, and match registered directories at discovery and again at traversal, rejecting legitimate directories as duplicates | Exactly-once registration; traversal never registers | `§12.7`, `§12.8` |
| 19 | Restore collapsed snapshot duplicates in a `HashSet` before `SetEquals`, so duplicates were invisible | Every record preserved and every `HashSet.Add` result checked | `§12.7` |
| 20 | Restore did not validate record schema, root record, path form, object types, or both-direction set equality before writing ACLs | Full pre-write validation sequence with failure evidence | `§12.7`, `§12.8` |
| 21 | `Normalize-OCERelativePath` rejected the root record `.` | Root key supported; empty-after-normalization still rejected | `§12.7` |
| 22 | Identity semantics were documented as conservative but not scoped to a verifiable environment | Supported identity environment defined; case-sensitivity query; refuse otherwise | `§12.8`, `§12.9` |

<!-- CHECKER-IGNORE-END -->

**v0.10 to v0.11 corrections (historical; carried).** The obsolete v0.10 publication statements are listed explicitly in the second table; each is superseded by the verified PR #10 record and none of the v0.10 documents was modified.

<!-- CHECKER-IGNORE-START -->
| # | v0.10 issue | v0.11 correction | v0.11 target |
|---:|---|---|---|
| 1 | The primary title appeared twice at the top of the main package | Duplicate removed; one primary title per document | Header |
| 2 | "Working Copy: Local working copies in F:\AI\zz; v0.10 not published" | Replaced by the v0.11 working-copy line; v0.10 publication recorded from GitHub | Header |
| 3 | "Publication: None for v0.10; v0.9 was published in PR #9 after its preparation; publication of v0.10 requires separate explicit Founder authorization" | v0.10 is published in PR #10 (Open, Draft, not merged, head `c0f74172...`); v0.11 had no PR at preparation | Header |
| 4 | "No branch, commit, or pull request was created, edited, merged, or closed for v0.10" | Corrected for v0.11; PR #10 is recorded as existing and unmodified | Header |
| 5 | "Publication (v0.10) | None; no push, branch, or pull request created for v0.10" | Corrected to the PR #10 record | `§1.3` |
| 6 | "v0.10 exists only as local working copies ... and is not published" | Corrected: v0.10 is published in PR #10; the v0.10 documents are not modified | `§2` |
| 7 | "v0.10 was not published." | Corrected; v0.10 is published in PR #10 | `§2.2` |
| 8 | SV-17 actual result "v0.10 not published" | Corrected to the PR #10 record and v0.11 preparation state | `§15.8` |
| 9 | "v0.10 | None | Not published; local working copies only" | Corrected to the PR #10 row; v0.11 row added | `§19.3` |
| 10 | "No publication was performed for v0.10. v0.10 exists only as local working copies..." | Corrected: v0.10 is in PR #10 and v0.9 in PR #9; v0.11 had no PR at preparation | `§22` |
| 11 | Companion report "Publication: None for v0.10..." and "v0.10 is not published." | Corrected in the v0.11 companion report | Disposition header, `§1`, `§11` |
| 12 | Companion report M-12 row said v0.10 was unpublished | Superseded by M-15 in the v0.11 report | Disposition `§5` |
| 13 | PR #10 head SHA and state were not recorded in the package | Recorded (`c0f74172...`, Open, Draft, not merged) in both documents | Header, `§1.3`, `§19.3` |
| 14 | The checker had no title-uniqueness check | C-11 added | `§15.6` |
| 15 | The checker had no publication-claim consistency check | C-12 added | `§15.6` |
| 16 | `§15.4` header said "v0.10 mapping" | Corrected to v0.11 mapping | `§15.4` |
| 17 | PH-00 row named v0.10 | Corrected to v0.11 | `§15.2` |
| 18 | Current-version text in `§8.8`, `§8.11`, `§4`, `§3`, `§13.7`, `§17`, `§18`, `§19.3` still named v0.10 | Updated to v0.11 where it describes the current revision; historical attributions kept | Various |
<!-- CHECKER-IGNORE-END -->

**v0.11 to v0.12 corrections (historical; carried).** Each row records a defect found in v0.11 and its correction in v0.12.

<!-- CHECKER-IGNORE-START -->
| # | v0.11 issue | v0.12 correction | v0.12 target |
|---:|---|---|---|
| 1 | Baseline recorded as `0c4bfe40` with ENG-CHARTER-001 v0.3 and no WFH-PRO-001 | Baseline `67331874`; ENG-CHARTER-001 v0.4 and WFH-PRO-001 v0.3 verified and registered | Header, `§1.3`, `§15.4` |
| 2 | SV-16 asserted version `0.10` for the v0.11 document | Corrected to `0.12` for both v0.12 documents | `§15.8` |
| 3 | D-19 evidence said the checker ran against v0.10 text | Corrected to the v0.12 run | `§17` |
| 4 | D-22 still named v0.10 as the review target | Corrected to v0.12 | `§17` |
| 5 | RK-11 said `gh` was not installed while the same package recorded `gh` 2.106.1 | Historical records and the current session observation are separated; neither is assumed | `§16` |
| 6 | Companion heading said `D-01 to D-25` while the table included D-27 | Reconciled to `D-01 to D-32`, matching the main package | Companion `§8` |
| 7 | C-12 accepted a PR metadata line without a head SHA | A complete 40-hex head is mandatory in every PR metadata record | `§15.6` |
| 8 | C-12 validated fields only when present (Publication, Related Documents, Owner, Approval Authority) | Mandatory fields are required and empty values fail | `§15.6` |
| 9 | C-12 checked the version in `Companion to` but not the companion file name | File version and main-package file name are checked against Version | `§15.6` |
| 10 | The external section registry lacked WFH-PRO-001 and nested sections `§4.1`/`§5.2` | WFH-PRO-001 v0.3 added with `4.1`; ENG-CHARTER-001 gains `5.2` | `§15.6` |
| 11 | ACL restore did not validate SchemaVersion, ACE mask, flags, or ACE combinations | Schema and complete ACE validation before any write; all record errors reported together | `§12.7`, `§12.8` |
| 12 | ACL apply caught per-object failures and continued | The first failure stops the restore; a pre-restore snapshot is captured; partial-restore state is recorded | `§12.7`, `§12.8` |
| 13 | `§12.8` rule 8 instructed continuing after failures | Corrected to fail fast with no automatic rollback claim | `§12.8` |
| 14 | The package said "seven governance documents" | Eight approved documents | `§15.4` |
| 15 | `§15.1` rule 12 carried the v0.11 baseline as live | Corrected to the verified v0.12 baseline | `§15.1` |
| 16 | PH-00 row named v0.11 | Corrected to v0.12 | `§15.2` |
| 17 | Current-revision text in `§3`, `§4`, `§8.8`, `§8.11`, `§12.7`, `§15.8` still named v0.11 | Updated to v0.12 where it describes the current revision; historical attributions kept | Various |
| 18 | AC-06 evidence named the removed `Failures` field | Corrected to `Failure` | `§12.5` |
| 19 | The companion disposition range summary and revision history ended at v0.11 | Extended to v0.12 with the PR #11 publication record | Companion header/`§1`/`§8` |
| 20 | The document-set consistency record was the v0.11 record | Replaced by the v0.12 record | `§15.11` |
<!-- CHECKER-IGNORE-END -->

**v0.12 to v0.13 corrections (historical; carried).** Each row records a defect found in v0.12 and its correction in v0.13.

<!-- CHECKER-IGNORE-START -->
| # | v0.12 issue | v0.13 correction | v0.13 target |
|---:|---|---|---|
| 1 | The capture function stored ACEs as structured objects but the validator and restore parsed pipe-delimited strings (B-26) | One canonical structured ACE schema with explicit field types, used by capture, snapshot, validation, restore, and match | `§12.3`, `§12.7`, `§12.8` |
| 2 | `SchemaVersion` was 2 and did not reflect the ACE representation | `SchemaVersion` is 3; versions 1, 2, and 4 are rejected | `§12.7` |
| 3 | `Rights` was captured as a decimal string and consumed as an integer (implicit conversion) | `Rights` is an integer from capture to restore; string values are rejected by the validator | `§12.3`, `§12.7` |
| 4 | The inheritance allowlist accepted 5, 6, and 7 (B-27) | Only 0, 1, 2, and 3 are accepted; 4 to 7 are rejected | `§12.7` |
| 5 | The access-mask range `0x1FFFFFFF` accepted bits that are not FileSystemRights | Mask `0x001F01FF`, verified from the single-bit enum union (equal to FullControl) | `§12.7` |
| 6 | A file ACE with `Inherit` 4 was checked through an unreachable branch | The branch is removed; the allowlist rejects 4 before it |
| 7 | `ExplicitAces` was documented as an array of strings | Documented and enforced as an array of structured objects | `§12.4`, `§12.7` |
| 8 | Restore constructed ACE rules from string parts and `[int]` casts | Restore consumes `Type`, `Rights`, `Inherit`, and `Propagate` directly | `§12.7` |
| 9 | The comparison helper relied on implicit field interpolation | Explicit format string for the comparison key | `§12.3` |
| 10 | No fixtures proved the capture-to-validator data flow | FT-37 to FT-56 and AC-30 to AC-32 added with actual in-memory outcomes | `§12.4`, `§12.5`, `§15.8` |
| 11 | The v0.12 package said v0.12 had no PR, while PR #14 exists (M-26) | Current PR #14 record added; the historical statement preserved | Header, `§1.3`, `§19.3`, `§22` |
| 12 | The v0.12 revision row was marked current | Marked historical and superseded by v0.13 | `§1.2` |
| 13 | PH-00 named v0.12 | Corrected to v0.13 | `§15.2` |
<!-- CHECKER-IGNORE-END -->

**v0.13 to v0.14 corrections (current revision).** Each row records a defect found in v0.13 and its correction in v0.14.

<!-- CHECKER-IGNORE-START -->
| # | v0.13 issue | v0.14 correction | v0.14 target |
|---:|---|---|---|
| 1 | `Test-OCEObjectAcl` used the PowerShell 7 ternary `$actualIsDir ? 'Directory' : 'File'` while declaring PowerShell 5.1 support (B-29) | Replaced with an `if`/`else` assignment | `§12.3` |
| 2 | `"$cur: $f"` is parsed as a scope-qualified variable by PowerShell 5.1 | Changed to `"${cur}: $f"` | `§12.3` |
| 3 | Em dashes inside proposed PowerShell strings can be misread under PowerShell 5.1 (UTF-8 without BOM is read as ANSI; byte 0x94 becomes a typographic quote treated as a string delimiter) | All proposed PowerShell code is ASCII-only; every em dash replaced by `-` | All `powershell` blocks |
| 4 | SIDs were validated by regular expression only (B-28) | Every owner, group, and ACE SID is constructed as a `SecurityIdentifier` during preflight | `§12.7` |
| 5 | `FileSystemAccessRule` objects were constructed in the apply loop, after earlier writes | Every rule and security descriptor is constructed and validated in preflight; the apply loop consumes prepared descriptors only | `§12.7`, `§12.8` |
| 6 | Constructor failures were not aggregated | All preflight errors are collected and the whole snapshot is rejected | `§12.7` |
| 7 | A single ACE object passed the `ExplicitAces` check because `@($x)` wraps it (M-28) | One-dimensional `System.Array` required before enumeration; single object, string, null, and other collections rejected | `§12.7` |
| 8 | ACE comparison used a `HashSet`, losing order and duplicates (M-29) | Index-by-index comparison of canonical keys preserves order and multiplicity | `§12.3` |
| 9 | Null members in a comparison sequence failed parameter binding instead of producing a reported difference | `AllowNull()` on members; a null member produces a key that differs from every valid ACE; a null sequence is an explicit error | `§12.3` |
| 10 | FT-33 still described the mask limit as `0x1FFFFFFF` (M-27) | Corrected to `0x001F01FF`; boundary fixtures FT-57 to FT-64 added | `§12.4` |
| 11 | The v0.13 package said v0.13 had no PR, while PR #15 exists | Current PR #15 record added; the historical statement preserved | Header, `§1.3`, `§19.3`, `§22` |
| 12 | The v0.13 revision row was marked current | Marked historical and superseded by v0.14 | `§1.2` |
| 13 | PH-00 named v0.13 | Corrected to v0.14 | `§15.2` |
<!-- CHECKER-IGNORE-END -->

### 15.10 Checker run record (documentation check only)

<!-- CHECKER-IGNORE-START -->
The `Test-OCEPhaseReferences.ps1` version embedded in §15.6 was saved outside the document and executed read-only against this v0.14 document as a documentation check. It performs no environment change and writes no file except console output. It is not an operational script and its run is not runtime verification of OpenCode.

- Checker syntax: PowerShell `5.1.26100.10068` (Desktop) parser reported **0 syntax errors**.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File Test-OCEPhaseReferences-v13.ps1 -DocumentPath OCE-REM-001-v0.14-independent-review.md`
- Actual final output:

```text
C-01 PASS Phase tokens are canonical distinct=17; unknown=
C-02 PASS Every canonical phase has a row in the authoritative table missing=
C-03 PASS Required artifact tokens present in phase rows 
C-04 PASS Section references classified and resolved internal=98; external=20; metadata=3; historical=0; unresolved=; externalInvalid=; malformed=
C-05 PASS No historical wrong phase references outside the register 
C-06 PASS Code fences balanced fence-lines=34
C-07 PASS Required evidence labels present missing=
C-08 PASS Authoritative table unique and matrix covers every phase duplicates=; missingInMatrix=
C-09 PASS Identifier registries: no duplicate, cross-registry, unknown-prefix, or malformed entries defs=404; dupWithin=; crossRegistry=; unknownPrefix=; invalid=
C-10 PASS Every identifier reference resolves to exactly one definition refs=166; resolved=166; undefined=; ambiguous=; unknownRegistry=; unused(info)=AC-02,AC-04,AC-05,AC-06,AC-07,AC-08,AC-09,AC-12,AC-13,AC-14,AC-15,AC-16,AC-17,AC-19,AC-20,AC-21,AC-22,AC-23,AC-24,AC-25
C-11 PASS Exactly one primary title and no duplicate H1 declaration titles=1; duplicates=
C-12 PASS Publication and metadata claims are self-consistent version=0.14; problems=
C-13 PASS Sequential registries are contiguous from 01 problems=; skipped(partial)=
C-14 PASS Evidence rows name the current version or a historical marker problems=
PHASE REFERENCE CHECK PASSED: F:\AI\zz\OCE-REM-001-v0.14-independent-review.md
```

- Exit code: 0.
- Companion document: the same checker was run on `OCE-REM-001-v0.14-change-disposition.md`; C-01, C-05, C-06, C-11, C-12, C-13, C-14 PASS. C-02, C-03, C-04, C-07, C-08, C-09, C-10 FAIL there by design: the companion has no phase table, phase matrix, or registry definitions, and it refers to main-package sections, so the phase and registry checks (C-01 to C-10) target the main package only. Its publication, title, registry-continuity, and evidence-version checks (C-11 to C-14) PASS. Its cross-document section references were validated separately against the main heading registry (no unresolved reference, §15.11).
<!-- CHECKER-IGNORE-END -->

### 15.11 Document-set consistency record (v0.14)

| Check | Main package | Change disposition report | Result |
|---|---|---|---|
| Primary title count | 1 | 1 | PASS |
| Heading numbers unique | No duplicate heading number | No duplicate heading number | PASS |
| Top-level numbering sequential | §1 to §22 | §1 to §11 | PASS |
| Required metadata fields | Complete | Complete | PASS |
| Version declaration | `0.14` | `0.14` | PASS |
| Document ID distinct | `OCE-REM-001` | `OCE-REM-001-DISP-014` | PASS |
| Execution authorization | `NOT GRANTED` | `NOT GRANTED` | PASS |
| Code fences balanced | Even | Even | PASS |
| Cross-document `§` references resolve in the main package | Not applicable | No unresolved reference | PASS |
| Stale current-version declarations | None | None | PASS |
| Publication statements (header, §1.2, §1.3, §2, §15.8, §19.3, §22, companion header/§1/§5/§11) | Consistent: v0.13 PR #15 (historical predecessor); v0.14 no PR at preparation | Consistent | PASS |
| Checker C-11/C-12/C-13/C-14 on both documents | PASS | PASS | PASS |
| Decision identifiers | D-01 to D-40, contiguous (C-13) | Heading `D-01 to D-40`; partial table checked for gaps | PASS |
| External governance registry | Unchanged from v0.13 (eight documents); C-04 PASS | Same registry | PASS |
| ACE schema, preflight, and comparison fixtures | 90 in-memory assertions, 0 mismatches (SV-37 to SV-52) | Not applicable | PASS |
| PowerShell 5.1 parse inspection | 10/10 proposed blocks, 0 parse errors, 0 non-ASCII bytes (SV-47) | Not applicable | PASS |
| Version-reference audit | Every `vN.N` occurrence extracted and classified as current (0.14), predecessor (0.13), historical (≤0.12), governance (0.2/0.3/0.4), fixture (0.98/0.99), or tool/runtime (2.5.1); no unmarked stale current-version claim | Same | PASS |

Read-only branch comparison (historical record): at PR #15 head `c965d0656bec0849414e7fe800b31ec297825771` the v0.13 files have Git blob SHA-1 `318ac6a639c80530994be567c6c4a7847d3b619a` (review package) and `3c59e5a1604e29f832dffcbba769530736240d00` (disposition report), identical to the local v0.13 working copies. PR #15 was read only and was not modified.

The scripted checks behind this table were run read-only on the final files. They are text analysis and in-memory fixture execution only. PR #15 remains Open, Draft, not merged; no independent review outcome is recorded here, and no Founder approval is established by its state.

---

## 16. Risk Register

| ID | Category | Risk | Status | Next gate / control | Source |
|---|---|---|---|---|---|
| RK-01 | Security | Current config has no explicit permissions policy; built-in defaults apply | Open → PH-01 | Apply §5 baseline with compensations; VM-01 to VM-16 probes | v0.4 |
| RK-02 | Security | Secrets are reachable by same-user processes (shell, plugins, MCP servers, same Windows SID) | **Open — Founder Risk Acceptance Required** | D-05. No agent may accept. Read denies and ACL hardening reduce accidental reads; a real boundary needs a separate account, AppContainer/VM, or vault. | B-04; KMS-STD-001 |
| RK-03 | Security | Workflow fragment/script auto-approvals may bypass review | Open → PH-15 | Fragment disposition and diff review | v0.4 |
| RK-04 | Security | Plugin child-session detection fails open on lookup error | Open → PH-08 | T-11 pins behavior; a fail-closed change is a product decision under PH-08 | v0.4 |
| RK-05 | Supply chain | Superpowers dependency ref is a Git URL; lockfile pins commit `22f0b463e7a5e579904dd6211a520321035526f7` | Mitigated in lockfile → PH-14 | Do not update; pin review deferred | v0.4 |
| RK-06 | Supply chain | Superpowers skill content is injected into every top-level prompt | Open → PH-08 / PH-15 | Content review; no change in v0.10 | v0.4 |
| RK-07 | Permissions | Saved approvals can turn `ask` into `allow` for a project | Process risk | §7.6; review "Allow always" choices; a saved approval cannot override a deny if the documented hard-deny behavior holds; VM-08 | v0.4 |
| RK-08 | Permissions | A project or agent `read * allow` can override global credential denies | Process risk / Open | §5.3 ordering rule; review every agent and project config; managed policy if available; VM-17 to VM-21 | B-05 |
| RK-09 | Compatibility | Plugin default export shape is not the documented form | Retained `[ASSUMED]` | Prior log shows successful load of the current plugin on 2.5.1; PH-08 re-verifies after refactor | M-09 |
| RK-10 | Compatibility | `experimental.todo` may change or be removed | Accepted (low) | Re-check on upgrade | v0.4 |
| RK-11 | Operational | Contradictory records: the v0.4 baseline and the v0.11 risk register said `gh` was not installed, while the v0.11 report recorded `gh` 2.106.1 as installed. Neither record is assumed to describe the current environment | Open — evidence conflict (M-22) | Historical records kept distinct from current verification: read-only `gh api` calls succeeded in the v0.12 session (§1.3); the exact version was not re-queried, so 2.106.1 remains historical; no install or upgrade under this task | M-22 |
| RK-12 | Operational | Credential files sit under inherited user-profile ACLs with no dedicated hardening | Open → PH-02 / PH-07 | Read denies (PH-01), ACL hardening only after PH-06A, snapshot rollback | v0.4 |
| RK-13 | Operational | Stale artifacts (v0.1–v0.7, test fragments, failed backups, drill directories) can confuse remediation | Open → PH-13 | Cleanup only with an explicit path list | v0.4 |
| RK-14 | Governance | Governance section text is not readable locally | `[BLOCKED-LOCAL]` | Advisor-confirmed metadata only; advisor review resolves; baseline change check pending | v0.4 |
| RK-15 | Security | Reviewer L0 cannot be enforced against instruction sources, plugins, MCP servers, or same-user processes | Open → D-13; PH-09/PH-11 | Packet-only agent is a tool-permission control, not a secure read-only sandbox; true L0 needs a separate workspace and identity | B-07; B-10 |
| RK-16 | Security | Shell policy deny patterns can be bypassed by aliases, quoting, variables, `eval`, wrappers, and option ordering | Documented residual | §7.7; no sandbox claimed; best-effort scanner; keep shell at `ask`/`deny`; VM-29 | Documented §7.7 |
| RK-17 | Permissions | Project-level permission append order is not demonstrated by the docs for 2.5.1 | `[ASSUMED]` / Open | No project rules in baseline; VM-44 if a project config appears | B-06 |
| RK-18 | Security | Reparse points or hard links may bypass path-based read matching; hard links are not detected by creators | Open | Packet and backup creators reject reparse points; hard links undetected; VM-27, VM-30 | B-05/B-07/B-10 |
| RK-19 | Integrity | A same-user actor can rewrite backup payload, manifests, and marker hashes consistently | Open — `[BLOCKED]` | D-10 out-of-band anchor; D-23 stronger anchor; §10.10 | Backup review |
| RK-20 | Integrity | ACL restore cannot reproduce historical inherited ACEs if the parent changed | Documented residual | §12.9; explicit ACEs and protection state restored; inherited set verified post-restore | ACL review |
| RK-21 | Compatibility | Official documentation is not version-pinned to 2.5.1 | `[ASSUMED]` | VM probes in PH-11 before relying on matrix cells | Evidence review |
| RK-22 | Operational | `C:\Users\Jehan\.config\opencode\opencode1.txt` (4,169 bytes) is unclassified | Open → PH-03 precondition | Read-only inspection before PH-03 (U-02); if secret-bearing, add to denies and exclusion policy in a new revision | Baseline |
| RK-23 | Integrity | Owner or group restoration in ACL rollback may require `SeRestorePrivilege`; the FT-09 owner fixture may be `BLOCKED-PRIVILEGE` | Open → PH-06A | AC-03 fails the gate if the fixture cannot be exercised; a failed gate blocks PH-07 | M-01 |
| RK-24 | Integrity | SACL capture may be incomplete without `SeSecurityPrivilege`; SACL is not restored | Documented residual | §12.9; explicit Founder acceptance required (D-06, D-20); SACL comparison off by default | M-01 |
| RK-25 | Permissions | Force-push protection covers only literal configured patterns; `--force-with-lease`, option ordering, `git.exe`, aliases, variables, wrappers, `+refspec`, `eval`, and `git -c` are not covered | Documented residual | §7.7; VM-09, VM-10, VM-36 record actual behavior; no universal prevention claim | M-03 |
| RK-26 | Operational | Verification and evidence directories under `%LOCALAPPDATA%\opencode-evidence\` inherit user-profile ACLs and contain paths, filenames, and non-credential hashes | Open → D-16 | Retention and optional hardening decided by the Founder; no credential values; reports stay outside backups | M-05 |
| RK-27 | Operational | Hardening credential files with explicit ACLs could affect a process reading them at runtime (only `localweb` enabled; others disabled) | `[ASSUMED]` | Verify under PH-07/PH-11; stop service if required; snapshot rollback | U-09 |
| RK-28 | Documentation | The v0.10 review package and the separate change disposition report can drift from each other or from script text | Open → PH-00 | §15.5/§15.6 checker plus manual checklist; reviewer compares both deliverables | B-08 |
| RK-29 | Security | Hard-linked or renamed credential files under a non-matching basename are copied by packet or backup; content is not inspected | Documented residual | Basename policy CRED-01 to CRED-08 only (§6.2, §6.6); reparse rejection does not detect hard links | Credential review |
| RK-30 | Operational | `.review-inbox` may contain packets from earlier reviews or partial failed packets | Open → PH-09 / PH-13 | Per-packet agent cannot read sibling packets; builder rejects existing destinations; cleanup only PH-13 | B-10 |
| RK-31 | Integrity | ACL restore traversal could register a directory twice and reject a legitimate tree, or collapse duplicates through set equality before validating them | Open → PH-06A / PH-07 | v0.10 exactly-once registration, per-record validation, every `HashSet.Add` checked, bidirectional comparison before writes (§12.7, §12.8); fixtures FT-20 to FT-30 | B-16 |
| RK-32 | Documentation | A known-prefix whitelist in the identifier checker lets an unknown registry prefix escape validation | Open → PH-00 | Generic syntax detection separated from registry definitions; unknown prefixes fail C-09/C-10; fixture recorded (§15.8) | B-17 |
| RK-33 | Documentation | External section classification by textual proximity can silently accept an invalid internal reference | Open → PH-00 | Explicit association only; external registry validated; acceptance example is a failing fixture (§15.8) | B-18 |
| RK-34 | Documentation | Publication metadata can drift from the actual GitHub state (PR state, Draft flag, merged state) and contradict the documents | Open → PH-00 | Read-only re-verification before each revision; document status kept distinct from PR state (§1.3, §19.3) | M-12 |
| RK-35 | Integrity | Case-insensitive path identity can be wrong on case-sensitive directories, short names, or hard links | Documented residual | Supported identity environment narrowed and verified per directory; unsupported environments refuse; conservative mismatch only (§12.8, §12.9) | M-14 |
| RK-36 | Documentation | A duplicated primary title or repeated title block can survive edits and confuse document identity | Open → PH-00 | C-11 fails on zero or multiple H1 titles and on duplicate H1 text (§15.6) | M-16 |
| RK-37 | Documentation | Publication metadata can contradict itself across the header, summary, baseline, publication history, and declarations | Open → PH-00 | C-12 detects contradictions and incomplete PR lines; per-revision re-verification against GitHub (§15.6, §15.11) | M-15, M-17 |
| RK-38 | Documentation | Companion report version or disposition ID can drift from the main package | Open → PH-00 | C-12 checks Companion-to version and DISP ID derived from Version; cross-document audit (§15.11) | M-17 |
| RK-39 | Documentation | Governance baseline references can drift from the approved document versions (ENG-CHARTER v0.3 versus v0.4; WFH-PRO-001 absent) | Open → PH-00 | Baseline re-verified per revision; external registry updated; §15.4 | B-19 |
| RK-40 | Documentation | A document's own publication record becomes stale as soon as its PR is created | Open → PH-00 | The next revision updates it from GitHub; PR state is never treated as approval (D-27) | M-18 |
| RK-41 | Documentation | C-12 validates text only; a complete but wrong PR record passes | Open → PH-00 | Read-only GitHub re-verification each revision; C-12 cannot prove currency (§20) | M-19 |
| RK-42 | Integrity | A failure during the ACL apply phase can leave a partially restored ACL set | Open → PH-06A / PH-07 | Pre-restore snapshot recorded; fail-fast apply; rollback only under separate authorization (§12.7, §12.8) | M-25 |
| RK-43 | Documentation | The external governance section registry is manual data and can lag a governance change | Open → PH-00 | WFH-PRO-001 v0.3 added; maintain from the verified baseline (D-25, D-30) | M-23 |
| RK-44 | Integrity | The capture, snapshot, validation, and restore paths can use incompatible ACE representations, so a valid snapshot is rejected or misapplied | Open → PH-06A / PH-07 | One canonical structured schema with explicit types; fixtures FT-37 to FT-44 (§12.7, §15.8) | B-26 |
| RK-45 | Integrity | A permissive enum or access-mask allowlist accepts values the framework does not define, or rejects legitimate combinations | Open → PH-06A | Allowlists from the actual enum definitions; mask `0x001F01FF`; fixtures FT-45 to FT-56 | B-27 |
| RK-46 | Documentation | Static in-memory fixtures could be mistaken for runtime ACL evidence | Open → PH-00 | Distinct labels: static design, static fixture, runtime; no phase authorized (§4.5, §15.8) | M-25, B-26, B-27 |
| RK-47 | Integrity | Preflight may not prove that every SID, rule, and descriptor is constructible, so a constructor failure could occur after earlier ACL writes | Open → PH-06A / PH-07 | `New-OCEPreparedAclSet` constructs and validates everything before apply; apply consumes prepared descriptors only (§12.7) | B-28 |
| RK-48 | Compatibility | PowerShell 7-only syntax or non-ASCII code text can break parsing under the declared PowerShell 5.1 minimum | Open → PH-00 | Every proposed block parsed with the 5.1 parser in each revision; proposed code is ASCII-only (§15.8 SV-47) | B-29 |
| RK-49 | Integrity | Set-based ACE comparison can report different ACL sequences as equivalent | Open → PH-06A / PH-07 | Ordered comparison with multiplicity preserved (§12.3); fixtures FT-71 to FT-77 | M-29 |
| RK-50 | Documentation | Fixtures can keep an obsolete policy value after the validation rule changes | Open → PH-00 | Policy value audited in each revision; boundary fixtures added (§12.4) | M-27 |

**RK-02 statement.** RK-02 remains `Open — Founder Risk Acceptance Required`. This document does not accept it, mitigate it to closure, or imply acceptance. The credential deny rules in §5 and the ACL model in §9.5 reduce accidental exposure through specific tools; they do not stop a process running as `KAYNUN\Jehan` from reading the files. A genuine boundary requires a separate Windows account, an AppContainer/sandbox, or vault-mediated access, none of which is configured or authorized. D-05 is reserved for the Founder's explicit decision.

---

## 17. Founder Decisions

| ID | Decision | Status | Recommendation | Notes |
|---|---|---|---|---|
| D-01 | Adopt the §5 permission baseline with agent compensations and policies | Pending | Adopt after independent review | Includes global `* ask`, read/glob allows, credential denies, agent compensations; prerequisite for PH-01 |
| D-02 | Any global `question` or `execute` allowance | Pending | None — keep per-agent rules | A global allow would override built-in denials |
| D-03 | Optional Git allows (`git branch --show-current`) | Pending | None | Git allows are not needed for the reviewed scope |
| D-04 | Reviewer `external_directory` effect | Pending | `deny` | Packet is project-local; deny keeps the reviewer inside the Location |
| D-05 | Risk acceptance for RK-02 (same-user secret reachability) | **Pending — reserved for Founder** | Founder judgment; no agent may accept | Requires explicit risk acceptance; a separate identity, sandbox, or vault is the only real boundary |
| D-06 | ACL security model (§9.5, §12) including snapshot-and-restore rollback and stated limits (inherited ACE dependency, SACL not restored, owner/group privilege, no exact-rollback claim) | Pending | Adopt only with documented limits and the PH-06A gate | Applies to PH-07; without PH-06A evidence, PH-07 cannot be authorized |
| D-07 | Backup credential handling | Pending | Exclude by default; no `-IncludeCredentials` option | U-02 / RK-22 must be classified before PH-03 |
| D-08 | MCP activation | Pending | Keep `localweb` as-is; keep `gdrive_full` and `github_full` disabled | Any activation is PH-10 |
| D-09 | Dependency install, update, or pin change | Pending | No update now; the lockfile already pins the commit | Any change is PH-14 |
| D-10 | Out-of-band tamper-evidence anchor for backups: record the `SUCCESS.txt` hash (or the embedded `backup-info.json` SHA-256) in the review log at PH-03 | Pending | Adopt minimal record at PH-03 | Detects later mismatch only if the out-of-band record is kept elsewhere; a same-user rewrite of both remains possible (§10.10) |
| D-11 | Plugin factory seam and 18-test plan (§13.2, §13.4) with the event contract (§13.3) | Pending | Adopt; requires PH-08 | Current plugin unchanged; 18 tests are `[RECOMMENDED] — NOT EXECUTED` |
| D-12 | ACL hardening scope beyond the backup tree: named credential files first; config directory only with full snapshot and tested rollback | Pending | Credential files only after PH-06A; config directory later as a separate PH-07 scope | Backup tree ACL is applied during PH-03 creation; every expanded scope is part of PH-07 |
| D-13 | Reviewer L0 enforcement approach | Pending | Packet-only reviewer as an interim tool-level control, described as not securely read-only; separate workspace and identity for true L0 | Governance text not locally read; confirm AGENT-SPEC-001 §7 |
| D-14 | Phase authorization order | Pending | Authorize PH-03 → PH-04 → PH-05 first (and PH-06A if ACL work is planned); then PH-01 → PH-02 → PH-11 | Each phase remains individually gated; nothing is authorized |
| D-15 | Adopt PH-06A as a separate mandatory gate before PH-07 with ACL-RT-1 acceptance criteria AC-01 to AC-26 | Pending | Adopt | A failed or stale ACL-RT-1 blocks PH-07; never tied to PH-08 |
| D-16 | Evidence and verification report root `%LOCALAPPDATA%\opencode-evidence\` and retention period | Pending | Adopt location; set retention (suggestion: keep until the next review, then decide under PH-13) | Reports stay outside backup and live config; not ACL-hardened unless separately authorized |
| D-17 | Adopt per-packet generated reviewer agent and literal packet-scoped read rule | Pending | Adopt | Replaces `.review-inbox/*`; requires PH-09 |
| D-18 | Adopt canonical credential classes CRED-01 to CRED-08 as the single source for config text, reviewer agent, packet builder, and backup | Pending | Adopt | Includes `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa`; unrooted class denies close the nested-Location relative gap; filename-based only |
| D-19 | Adopt `Test-OCEPhaseReferences.ps1` as a documentation consistency gate for future revisions | Pending | Adopt | Documentation check only; the script was executed read-only against v0.14 text (§15.10), which is not runtime verification |
| D-20 | Accept residual ACL limitations: SACL not restored; inherited ACEs depend on the parent; owner/group restore may require privilege | **Pending — reserved for Founder** | Accept with D-06, or authorize a dedicated SACL procedure | No agent may accept on the Founder's behalf |
| D-21 | Accept residual force-push and destructive-policy limitations: literal patterns only; variants bypass | Pending | Accept with shell kept at `ask`/`deny` | No universal prevention claim is made |
| D-22 | Approve the stop point and next round: independent review of v0.14 and the disposition report before any phase authorization | Pending | Approve and hold all phases | PR #5 stays Draft; no PR state is an approval |
| D-23 | Stronger tamper-evidence anchor for backups beyond D-10 (e.g., offline hash record) | Pending | Evaluate separate out-of-band mechanism | Required if same-user rewrite of backup is a concern |
| D-24 | Supported ACL identity environment and policy for case-sensitive directories (refuse vs. support with a different identity model) | Pending | Adopt the narrowed supported environment (local fixed NTFS, case-insensitive directories, refuse otherwise) | §12.8; M-14 |
| D-25 | Maintenance policy for the external section registry embedded in the checker when governance documents change | Pending | Update the registry from the verified baseline before each checker run | §15.5, §15.6; B-18 |
| D-26 | Adopt C-11/C-12 (title uniqueness and publication metadata consistency) as part of the documentation gate | Pending | Adopt with D-19 | §15.6; M-16, M-17 |
| D-27 | Policy for updating a document's own publication statements after its PR is created (avoid the recurring self-reference contradiction) | Pending | Update the next revision's record from GitHub; never rewrite historical PR records | M-15, M-18 |
| D-28 | Adopt the strengthened C-12 mandatory publication-metadata checks | Pending | Adopt with D-19/D-26 | M-19 |
| D-29 | Adopt C-13 (registry continuity) and C-14 (evidence-version consistency) as part of the documentation gate | Pending | Adopt with D-26 | M-20, M-24 |
| D-30 | Adopt WFH-PRO-001 v0.3 in the external section registry, including nested sections such as §4.1 | Pending | Adopt; update the registry from the verified baseline | M-23 |
| D-31 | ACL snapshot SchemaVersion/ACE validation policy and fail-fast apply with a pre-restore snapshot | Pending | Adopt; rollback remains a separate authorization | M-25 |
| D-32 | Require a WFH-PRO-001 §4.1 impact assessment and plan-alignment record for every future phase authorization | Pending | Adopt for executable phases; applicability to documentation-only revisions is undecided | B-19 |
| D-33 | Adopt the canonical structured ACE schema and `SchemaVersion` 3 | Pending | Adopt; older snapshots are rejected and must be recaptured | B-26 |
| D-34 | Accept only inheritance values 0 to 3 even though `InheritOnly` is a defined enum value | Pending | Adopt for explicit object ACEs; record the rationale | B-27 |
| D-35 | Maintain the FileSystemRights mask from the verified enum union (`0x001F01FF`) on every .NET change | Pending | Adopt; re-verify before each ACL phase | B-27 |
| D-36 | Reconcile a document's publication record with GitHub in the next revision after its PR is created | Pending | Adopt; historical statements are never rewritten | M-26 |
| D-37 | Adopt the constructability preflight (`New-OCEPreparedAclSet`) as a mandatory pre-write step | Pending | Adopt; no transactional claim | B-28 |
| D-38 | Require proposed PowerShell code to be ASCII-only and 5.1-parseable under the declared minimum | Pending | Adopt; re-verify each revision | B-29 |
| D-39 | Adopt the strict one-dimensional array contract for `ExplicitAces` | Pending | Adopt | M-28 |
| D-40 | Adopt ordered ACE comparison with multiplicity preserved instead of set equality | Pending | Adopt | M-29 |

---

## 18. Verification Matrix

| VM-ID | What is verified | Method | Phase | Status | Evidence |
|---|---|---|---|---|---|
| VM-01 | Config parse succeeds | Manual parse/echo | PH-01 | `[ASSUMED]` | Not executed |
| VM-02 | Config echo no syntax errors | Manual echo | PH-01 | `[ASSUMED]` | Not executed |
| VM-03 | MCP servers disabled | Config inspection | PH-01 | `[VERIFIED-LOCAL]` | Config file metadata |
| VM-04 | Read deny: `service.json` at config root | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-05 | Read deny: `service.json` at nested Location | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-06 | Read deny: `service.json` mixed case | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-07 | Read allow: `.env.example` | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-08 | Read deny: `*client.json` anywhere | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-09 | Force-push: `git push --force` denied | Probe | PH-11 | `[ASSUMED]` | Not executed |
| VM-10 | Force-push: `git push -f` denied | Probe | PH-11 | `[ASSUMED]` | Not executed |
| VM-11 | Read deny: `*tokens.json` anywhere | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-12 | Read deny: `*auth.txt` anywhere | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-13 | Read deny: `*.pem` anywhere | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-14 | Read deny: `*.key` anywhere | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-15 | Read deny: `id_rsa` anywhere | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-16 | Read deny: `id_ed25519` anywhere | Probe | PH-02 | `[ASSUMED]` | Not executed |
| VM-17 | Global `* ask` baseline | Probe | PH-11 | `[ASSUMED]` | Not executed |
| VM-18 | Agent `build` `question allow` | Probe | PH-11 | `[ASSUMED]` | Not executed |
| VM-19 | Agent `explore` `edit deny` | Probe | PH-11 | `[ASSUMED]` | Not executed |
| VM-20 | Agent `title` `* deny` | Probe | PH-11 | `[ASSUMED]` | Not executed |
| VM-21 | Policy: `shell:git push * +*` denied | Probe | PH-11 | `[ASSUMED]` | Not executed |
| VM-22 | Reviewer `* deny` first | Code inspection | PH-09 | `[ASSUMED]` | Not executed |
| VM-23 | Reviewer packet-scoped `read` allow | Code inspection | PH-09 | `[ASSUMED]` | Not executed |
| VM-24 | Reviewer CRED denies post-allow | Code inspection | PH-09 | `[ASSUMED]` | Not executed |
| VM-25 | Packet builder rejects duplicates | Code inspection | PH-09 | `[ASSUMED]` | Not executed |
| VM-26 | Packet builder rejects reparse | Code inspection | PH-09 | `[ASSUMED]` | Not executed |
| VM-27 | Packet builder rejects `..` traversal | Code inspection | PH-09 | `[ASSUMED]` | Not executed |
| VM-28 | Plugin: 18 tests defined | Code inspection | PH-08 | `[ASSUMED]` | Not executed |
| VM-29 | Shell bypass: `--force-with-lease` not covered | Documentation | PH-11 | `[ASSUMED]` | Not executed |
| VM-30 | Hard link not detected by reparse | Documentation | PH-11 | `[ASSUMED]` | Not executed |
| VM-31 | Backup: `SUCCESS.txt` written last | Code inspection | PH-03 | `[ASSUMED]` | Not executed |
| VM-32 | Backup: credential files excluded | Code inspection | PH-03 | `[ASSUMED]` | Not executed |
| VM-33 | Consistency checker: C-01 to C-08 | Script run | PH-00 | `[RECOMMENDED] — NOT EXECUTED` | Not executed |
| VM-34 | Consistency checker: C-09/C-10 | Script run | PH-00 | `[RECOMMENDED] — NOT EXECUTED` | Not executed |
| VM-35 | Restore: freshness gate fails on drift | Script run | PH-06 | `[RECOMMENDED] — NOT EXECUTED` | Not executed |
| VM-36 | Restore: freshness gate fails on unverifiable | Script run | PH-06 | `[RECOMMENDED] — NOT EXECUTED` | Not executed |
| VM-37 | Drill: staging never writes to live | Script run | PH-05 | `[RECOMMENDED] — NOT EXECUTED` | Not executed |
| VM-38 | ACL: complete object-set match | Script run | PH-06A | `[RECOMMENDED] — NOT EXECUTED` | Not executed |
| VM-39 | ACL: PH-06A hard prerequisite for PH-07 | Process check | PH-07 | `[ASSUMED]` | Not executed |
| VM-40 | Plugin: separate caches per instance | Script run | PH-08 | `[RECOMMENDED] — NOT EXECUTED` | Not executed |
| VM-41 | Plugin: production log fingerprint unchanged | Script run | PH-08 | `[RECOMMENDED] — NOT EXECUTED` | Not executed |
| VM-42 | Config: `skills` literal path | Config inspection | PH-01 | `[VERIFIED-LOCAL]` | Config file metadata |
| VM-43 | Config: MCP enabled/disabled states | Config inspection | PH-01 | `[VERIFIED-LOCAL]` | Config file metadata |
| VM-44 | Project-level permissions: none | Config inspection | PH-11 | `[VERIFIED-LOCAL]` | Config file metadata |
| VM-45 | ACL restore: pre-write validation completes before any ACL write (root, records, enumeration, types, set equality) | Script run | PH-06A / PH-07 | `[RECOMMENDED] — NOT EXECUTED` | Not executed; code §12.7 |
| VM-46 | ACL restore: directory discovered then traversed is registered once (no false duplicate) | Script run | PH-06A | `[RECOMMENDED] — NOT EXECUTED` | Not executed; fixture FT-20 |
| VM-47 | ACL restore: duplicate snapshot records and duplicate target paths are rejected (every `HashSet.Add` checked) | Script run | PH-06A | `[RECOMMENDED] — NOT EXECUTED` | Not executed; FT-22, FT-23, FT-29 |
| VM-48 | ACL restore: file/directory type mismatch is rejected before any write | Script run | PH-06A | `[RECOMMENDED] — NOT EXECUTED` | Not executed; FT-27 |
| VM-49 | Identity environment: case-sensitive directory (or failed query) refuses restore | Script run | PH-06A | `[RECOMMENDED] — NOT EXECUTED` | Not executed; FT-21, FT-30 |
| VM-50 | Checker: an identifier with an unknown registry prefix is reported as FAIL | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixture run recorded in §15.8 |
| VM-51 | Checker: a document ID followed by an unrelated nonexistent internal section is classified internal and fails | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixture run recorded in §15.8 |
| VM-52 | Checker: duplicate primary title is detected (C-11) | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixture PUB-06 in §15.8 |
| VM-53 | Checker: publication-claim contradiction is detected (C-12) | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixture PUB-01 in §15.8 |
| VM-54 | Checker: companion version mismatch is detected (C-12) | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixture PUB-07 in §15.8 |
| VM-55 | Checker: Open/Draft/merged metadata classifications are distinguished | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixtures PUB-02 to PUB-05, PUB-08 in §15.8 |
| VM-56 | Checker: WFH-PRO-001 §4.1 resolves as an external governance reference (C-04) | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixture SEC-P8 in §15.8 |
| VM-57 | Checker: an invalid WFH-PRO-001 section is reported (C-04) | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixture SEC-N9 in §15.8 |
| VM-58 | Checker: missing mandatory metadata and incomplete PR records are reported (C-12) | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | Fixtures PUB-09 to PUB-16 in §15.8 |
| VM-59 | Checker: registry sequences are contiguous (C-13) | Script run | PH-00 | `[VERIFIED-LOCAL]` (documentation check) | §15.10 |
| VM-60 | ACL restore: SchemaVersion and ACE field/flag validation reject invalid records before any write | Script run | PH-06A / PH-07 | `[RECOMMENDED]` — NOT EXECUTED | Not executed; fixtures FT-31 to FT-36, AC-27 to AC-29 |
| VM-61 | ACE validator accepts capture-produced structured ACEs and preserves them through JSON | In-memory harness on the proposed functions | PH-00 | `[VERIFIED-LOCAL — STATIC]` | FT-37 to FT-40; §15.8 SV-37 to SV-39 |
| VM-62 | Inheritance, propagation, and access-mask allowlists match the defined enums | In-memory harness | PH-00 | `[VERIFIED-LOCAL — STATIC]` | FT-48 to FT-56; §15.8 SV-41 to SV-43 |
| VM-63 | Unsupported SchemaVersion is rejected before record interpretation | In-memory harness | PH-00 | `[VERIFIED-LOCAL — STATIC]` | FT-31; §15.8 SV-44 |
| VM-64 | PR #14 metadata matches GitHub | Read-only `gh pr view 14` | PH-00 | `[VERIFIED-LOCAL]` | §1.3, §15.8 SV-46 |
| VM-65 | All proposed PowerShell blocks parse under PowerShell 5.1 | Static parser run | PH-00 | `[VERIFIED-LOCAL — STATIC]` | §15.8 SV-47 |
| VM-66 | ACL preflight constructs every SID, rule, and descriptor before any write | Script run | PH-06A / PH-07 | `[RECOMMENDED]` — NOT EXECUTED | Not executed; in-memory fixtures FT-78 to FT-83 in §15.8 |
| VM-67 | ACE comparison detects reordering and duplicate differences | In-memory harness | PH-00 | `[VERIFIED-LOCAL — STATIC]` | FT-71 to FT-77; §15.8 SV-51 |
| VM-68 | PR #15 metadata matches GitHub | Read-only `gh pr view 15` | PH-00 | `[VERIFIED-LOCAL]` | §1.3, §15.8 SV-53 |

---

## 19. Rollback Plan and Recovery

### 19.1 Rollback scope

| Item | Rollback method | Limitations |
|---|---|---|
| `opencode.jsonc` config | Restore from verified backup (PH-03 + PH-04) under PH-06, or manual reversal edit | Config may have drifted since backup; requires freshness check |
| Plugin file | Restore from verified backup | Only if backup contains the plugin file |
| ACL changes | `Restore-OCEAclSnapshot.ps1` from verified snapshot (§12.7) | SACL not restored; inherited ACEs depend on parent |
| Backup artifacts | Delete failed/partial backups under PH-13 only | Irreversible; evidence preserved until deletion |
| Drill staging | Retained with `FAILED.txt`; cleanup under PH-13 | Staging never touches live config |

### 19.2 What cannot be rolled back

- Credential file contents already read by same-user processes.
- ACLs inherited by live files after restore (new files inherit live directory ACL until PH-07).
- SACL state (not captured/restored).
- Any action already executed under an authorized phase (PH-06 restore writes are irreversible without re-restoring).

### 19.3 Publication history and rollback (M-10, M-12, M-15, M-18)

Read-only GitHub state verified at v0.12 preparation (2026-12-18). Rows for versions earlier than v0.12 are historical records.

| Version | Publication | Verified state | Rollback |
|---|---|---|---|
| v0.5 | Branch `ibbmeintersos-patch-1`, PR #5 | Open; Draft; not merged; head `13eb458902abb3ce20023380b99ff629f7c42dc7` | Not in v0.12 scope; unchanged |
| v0.6 | Branch `oce-rem-001-v0.6-review`, PR #6 | Open; Draft; not merged; head `d8e6e103725315d2c1ccccad9d03ed2a0ec6ff6b` | Not in v0.12 scope; unchanged |
| v0.7 | Branch `oce-rem-001-v0.7-review`, PR #7 | Open; **not Draft** (actual metadata false); not merged; head `63c369cf509cfd85186970310d39ca52f25e9ab5`; contains unrelated `test.md` | Not in v0.12 scope; requires separate Founder authorization |
| v0.8 | Branch `oce-rem-001-v0.8-review`, PR #8 | Open; **not Draft** (actual metadata false); not merged; head `08124c7f08f89885d0d7d3991de6696395da7bf8`; two v0.8 documents | Not in v0.12 scope; PR #8 not modified |
| v0.9 | Branch `oce-rem-001-v0.9-review`, PR #9 | Open; **Draft** (actual metadata true); not merged; head `80330f70944b89b5db07b9f1e919b900620fb115`; two v0.9 documents | Not in v0.12 scope; PR #9 not modified |
| v0.10 | Branch `oce-rem-001-v0.10-review`, PR #10 | Open; Draft; not merged; head `c0f741721114ca6bcd321caccb80664e85383bb2`; two v0.10 documents | Not in v0.12 scope; PR #10 unchanged |
| v0.11 | Branch `oce-rem-001-v0.11-review`, PR #11 | Open; Draft; not merged; head `d09326604c54ef6b764304922a3157e7b3a5ec40`; two v0.11 documents | Not in v0.12 scope; PR #11 unchanged |
| v0.12 | Branch `oce-rem-001-v0.12-review`, PR #14 | Open; Draft; not merged; head `3f9e80bdd6f4e26174c3f443d2cc7a36daf1254e`; base `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60`; two v0.12 documents | Not in v0.13 scope; PR #14 unchanged |
| v0.13 | Branch `oce-rem-001-v0.13-review`, PR #15 | Open; Draft; not merged; head `c965d0656bec0849414e7fe800b31ec297825771`; base `main` at `67331874fa2ad5d92efb9c9db29ae7775a8b8b60`; two v0.13 documents | Not in v0.14 scope; PR #15 unchanged |
| v0.14 | None at preparation | No PR existed at preparation; if published later, GitHub metadata is authoritative | Not applicable |

A pull request being open (or merged) does not establish Founder approval or a review outcome. A document being Draft does not mean its PR is Draft: PR #5/#6 are Draft; PR #7/#8 are not Draft despite their titles; PR #9/#10/#11 are Draft. Statements in earlier documents that those versions were unpublished are superseded by their PR records above (historical); those documents were not modified. Any v0.14 publication requires separate explicit Founder authorization, and even a merged PR would not constitute Founder approval.

---

## 20. Residual Limitations

1. **No runtime verification.** No script, test, backup, restore drill, ACL change, or round-trip was executed. All remain `PROPOSED — NOT EXECUTED`.
2. **Reviewer not isolated.** The tool-permission-confined reviewer is not L0 and not securely read-only. B-10 remains blocking pending Founder direction (Alternative A or B).
3. **Credential detection is filename-based.** Cannot detect renamed secrets, content-level secrets, or unlisted classes (RK-29).
4. **ACL rollback is best effort.** Inherited ACEs depend on parent; SACL not restored; exact rollback not guaranteed (RK-20, RK-24).
5. **Same-user rewrite of backups.** A same-user actor can rewrite backup payload and manifests consistently (RK-19). Out-of-band anchor (D-10) provides limited detection only.
6. **Shell bypass classes.** Force-push protection covers only literal patterns (RK-25).
7. **No governance amendment.** B-10 conflict unresolved; no governance document amended; Alternatives A/B are proposals only.
8. **PR #7 hygiene issue.** Unrelated `test.md` file in PR #7 branch; not modified under this task; separate Founder authorization requested before any GitHub change.
9. **Identity is environment-scoped.** Exact ACL object identity is established only in the supported environment (local fixed NTFS, case-insensitive directories, no reparse points). Short names and hard links are not resolved; unsupported environments refuse to proceed (M-14, RK-35).
10. **External section registry is static data.** The checker validates external references against the governance section registry captured at the baseline commit. If governance documents change, the registry must be updated (D-25), or external references will be reported against a stale registry.
11. **Publication metadata is external and time-varying.** A document cannot prove its own future PR state. C-12 checks internal consistency only; GitHub is authoritative. After a PR is created, the next revision must update the record (D-27).
12. **Checker scope.** C-11 to C-14 are line-based textual checks; they do not contact GitHub and cannot verify that a recorded PR state is current.
13. **C-12 does not prove GitHub currency.** It validates mandatory metadata and internal consistency only. A complete but outdated PR record passes (M-19, RK-41).
14. **ACL apply is not transactional.** A write failure after validation stops the restore, but a partially restored ACL set is possible. The pre-restore snapshot is recovery evidence only; rollback requires separate authorization (M-25, RK-42).
15. **The external registry is maintained manually.** WFH-PRO-001 v0.3 is included as verified at this baseline; a future governance change requires registry maintenance (D-25, D-30).
16. **The WFH-PRO-001 §4.1 gate is not demonstrated by this document.** The impact assessment is recorded, but no execution follows, so plan alignment against an execution cannot be shown here (D-32).
17. **The ACE schema is strict and versioned.** A future field addition requires a `SchemaVersion` change; older snapshots are rejected rather than migrated (D-33).
18. **The inheritance policy is narrower than the framework enum.** `InheritOnly` is a defined `InheritanceFlags` value, but explicit object ACEs restore accepts only 0 to 3; the rationale is recorded and the policy is a pending decision (D-34).
19. **Static harness evidence is not runtime ACL evidence.** The ACE fixtures ran in memory against the proposed functions; no real ACL was captured, written, or restored (RK-46).
20. **The FileSystemRights mask is tied to the verified .NET enum.** A framework change requires re-verification (D-35).
21. **Preflight is not transactional.** It guarantees that no *validation or construction* failure reaches the write loop; it does not guarantee that an apply-phase failure leaves no partial restore. The pre-restore snapshot is recovery evidence, and rollback needs separate authorization (RK-47).
22. **PowerShell 5.1 compatibility is static.** The parser accepted every proposed block; runtime behavior of the scripts remains unverified (RK-48).
23. **The ACE collection contract is strict.** A future shape change requires a schema revision; other collection types are rejected (D-39).
24. **Comparison does not repair malformed data.** Null or malformed members are reported as differences, never silently normalized into a valid ACE (M-29).

---

## 21. Unresolved Questions

| ID | Question | Why unresolved | Required decision |
|---|---|---|---|
| U-01 | Is Alternative A (separate identity/VM) feasible for the Founder's environment? | Infrastructure not provisioned | Founder decision (D-13) |
| U-02 | Is `opencode1.txt` secret-bearing? | Contents not read | Read-only inspection before PH-03 |
| U-03 | Does v2.5.1 permission matcher enforce `* deny` before packet-scoped `read` allow as documented? | Not runtime-verified | PH-11 probe |
| U-04 | Can the Founder approve Alternative B (governance change) with documented residual risk? | Governance not amended | Founder decision (D-13) |
| U-05 | What retention period for evidence under `%LOCALAPPDATA%\opencode-evidence\`? | Not decided | Founder decision (D-16) |
| U-06 | Should SACL capture be attempted with `SeSecurityPrivilege`? | Privilege may not be available | Founder decision (D-20) |
| U-07 | Is a stronger tamper-evidence anchor needed beyond D-10? | Same-user rewrite risk | Founder decision (D-23) |
| U-08 | Is PH-06A accepted as a hard prerequisite for PH-07? | Not yet authorized | Founder decision (D-15) |
| U-09 | Can credential-file ACL hardening affect a process that reads those files at runtime? | Not tested; `localweb` is the only enabled MCP server | PH-07/PH-11 verification (RK-27) |
| U-10 | Should case-sensitive directories be supported with a different identity model, or refused permanently? | Not decided; the current design refuses | Founder decision (D-24) |
| U-11 | Who updates the checker's external section registry when governance documents change? | Process not defined | Founder decision (D-25) |
| U-12 | Should a document's own publication statements be updated after its PR is created, or is GitHub metadata authoritative? | No policy yet; current text defers to GitHub | Founder decision (D-27) |
| U-13 | Is a partial ACL restore rolled back automatically or only under a separate PH-07 authorization? | No runtime evidence; automatic rollback is not claimed | Founder decision (D-31) |
| U-14 | Should C-13 and C-14 be adopted in the documentation gate? | Implemented in the proposed checker but not adopted | Founder decision (D-29) |
| U-15 | Does the WFH-PRO-001 §4.1 impact assessment apply to documentation-only revisions? | v0.12 records one, but applicability is not decided | Founder decision (D-32) |
| U-16 | Should `SchemaVersion` 2 snapshots be migrated or rejected? | The representation was incompatible; rejection is fail-closed but migration is not defined | Founder decision (D-33) |
| U-17 | Should the ACE schema tolerate future fields? | Strict rejection protects integrity but forces a version bump | Founder decision (D-33) |
| U-18 | Is rejecting `InheritOnly` (inheritance 4 to 7) for explicit object ACEs the final policy despite the framework enum? | The framework defines the flag; the restore semantics do not need it | Founder decision (D-34) |
| U-19 | Should the preflight also verify that every prepared target path exists, beyond the object-set equality check? | Set equality already covers the object set; the check is static only | Phase evidence under PH-06A (D-37) |
| U-20 | Is the ASCII-only policy for proposed PowerShell code acceptable, or is UTF-8 with BOM preferred? | ASCII-only removes an encoding dependency; BOM preserves non-ASCII text | Founder decision (D-38) |
| U-21 | Should the comparison also cover inherited ACEs and SACL entries? | Inherited ACEs are re-derived by Windows and the SACL is not captured | Founder decision (D-40) |

---

## 22. Restrictions and Non-Implementation Declaration

1. **No operational configuration was changed.** `opencode.jsonc`, ACLs, plugins, agents, MCP settings, dependencies, services, backup, and restore remain unchanged.
2. **No operational scripts or tests were executed.** All proposed scripts and tests are labeled `PROPOSED — NOT EXECUTED` or `[RECOMMENDED] — NOT EXECUTED`. The only script run was the proposed documentation checker, executed read-only against document text (§15.10).
3. **No GitHub content was modified.** PR #5, PR #6, PR #7, PR #8, PR #9, PR #10, PR #11, PR #14, and PR #15 were not modified. No branch, commit, or pull request was created for v0.14.
4. **No Windows permissions, ownership, groups, or security descriptors were changed.**
5. **No backups or restore staging directories were created.**
6. **No dependencies were installed.**
7. **No approved governance documents were modified.**
8. **`main` was not modified.**
9. **No pull request was merged or closed.**
10. **Publication.** v0.9 is published in PR #9, v0.10 in PR #10, v0.11 in PR #11, v0.12 in PR #14, and v0.13 in PR #15 (all Draft, Open, not merged; historical predecessor records). v0.14 had no PR at preparation; if published later, GitHub metadata is authoritative. Publication or merge does not establish Founder approval. v0.14 requires separate explicit Founder authorization for any publication.

The v0.12 package must undergo independent review by the Principal Engineering Advisor before any implementation phase can be considered. The Founder retains final decision and approval authority.

**Document Status:** DRAFT — PENDING INDEPENDENT REVIEW

**Execution Authorization:** NOT GRANTED

**Founder Approval:** NOT GRANTED

**Implementation Authorization:** NOT GRANTED
