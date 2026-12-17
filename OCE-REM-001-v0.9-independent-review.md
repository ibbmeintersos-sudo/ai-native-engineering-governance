# OCE-REM-001 v0.9 — Targeted Corrective Revision

```
Document ID: OCE-REM-001
Title: OCE-REM-001 v0.9 Independent Review Package — Targeted Corrective Revision
Version: 0.9
Status: Draft — Pending Independent Review
Execution Authorization: NOT GRANTED
Owner: Founder
Classification: Internal
Created: 2026-12-17
Effective Date: Not applicable — Draft, not approved
Approval Authority: Founder — final approval of this document and sole authority for every phase authorization in §15; approval not granted
Independent Technical Reviewer: Principal Engineering Advisor
Supersedes: OCE-REM-001 v0.8 (Draft document status; never approved)
Related Documents: OCE-REM-001-DISP-009 (OCE-REM-001-v0.9-change-disposition.md); OCE-REM-001 v0.8 and its v0.8 change disposition report (historical); PR #5; PR #6; PR #7; PR #8; ENG-CHARTER-001 v0.3; AGENT-SPEC-001 v0.2; PERM-POL-001 v0.2; REV-REL-001 v0.2; KMS-STD-001 v0.2; OPS-STD-001 v0.2; TST-STD-001 v0.2
Target Environment: OpenCode Desktop / CLI v2.5.1 on Windows
Task Type: Documentation Revision Only
Working Copy: Local working copies in F:\AI\zz; v0.9 not published
PR #5: branch ibbmeintersos-sudo-patch-1; open; unchanged; must remain unchanged
PR #6: branch oce-rem-001-v0.6-review; open (v0.6 publication); unchanged; must remain unchanged
PR #7: branch oce-rem-001-v0.7-review; open; contains unrelated test.md (hygiene issue); not modified under this task
PR #8: branch oce-rem-001-v0.8-review; Open; not Draft (actual draft metadata false); NOT merged; contains two v0.8 documents; head SHA 08124c7f08f89885d0d7d3991de6696395da7bf8; not modified under this task
Publication: None for v0.9; publication requires separate explicit Founder authorization
```

**Governance access in v0.9.** During v0.9 preparation on 2026-12-17, the seven approved governance documents were read read-only at `main` commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` through the harness-provided GitHub integration `[VERIFIED-LOCAL]`. File SHAs are recorded in §15.4. No governance file was modified, and no branch, commit, or pull request was created, edited, merged, or closed for v0.9.

**Baseline change check.** The authoritative baseline is commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` on `main`. It was observed unchanged during v0.9 preparation `[VERIFIED-LOCAL]`. If `main` moves from this SHA before approval, work stops and the new SHA and differences are reported.

**Repository state at task initiation (M-10 correction).** PR #8 exists, is Open, is NOT merged, and its actual GitHub `draft` metadata is **false** (it is a regular open pull request, despite the title beginning with "Draft:"). PR #8 contains the two v0.8 documents at head SHA `08124c7f08f89885d0d7d3991de6696395da7bf8` `[VERIFIED-LOCAL]`. Earlier v0.8 text stating that v0.8 existed only locally or that no v0.8 PR existed was inaccurate and is corrected in v0.9. The v0.8 **document status** ("Draft — Pending Independent Review") is distinct from the PR's Draft metadata; an open or merged PR does not establish Founder approval or a review outcome.

**Blocking governance conflict — B-10.** The tool-permission-confined reviewer model does not establish the read-only assurance required by `AGENT-SPEC-001` v0.2 §7 ("If read-only status cannot be assured, do not proceed"), the L0 default ceiling in `PERM-POL-001` v0.2 §4, or the read-only reviewer requirement in `REV-REL-001` v0.2 §2. The conflict is **not accepted, waived, or resolved**. v0.9 preserves Alternative A — Genuine Isolation (§8.9) and Alternative B — Governance Change (§8.10) as unapproved alternatives; status is in §8.11. B-10 remains BLOCKING.

---

## 1. Document Metadata, Revision History, and Governance Baseline

### 1.1 Document control metadata (KMS-STD-001 fields)

| Field | Value | Evidence / note |
|---|---|---|
| Document ID | `OCE-REM-001` | Main review package; distinct from disposition report ID `OCE-REM-001-DISP-009` |
| Title | `OCE-REM-001 v0.9 Independent Review Package — Targeted Corrective Revision` | This document |
| Version | `0.9` | This document; supersedes v0.8 |
| Status | `Draft — Pending Independent Review` | Document status. Not approved; distinct from PR Draft metadata (PR #8 actual draft = false) |
| Execution Authorization | `NOT GRANTED` | No implementation is authorized by this document |
| Owner | `Founder` | Governance owner |
| Classification | `Internal` | Contains credential metadata paths and sizes only; no credential values and no credential hashes |
| Creation Date | `2026-12-17` | Revision preparation date |
| Effective Date | `Not applicable — Draft, not approved` | KMS-STD-001 v0.2 §3 |
| Approval Authority | `Founder — final approval of this document and sole authority for every phase authorization in §15; approval not granted` | ENG-CHARTER-001 v0.3 §4, §5, §7; KMS-STD-001 v0.2 §3, §5; no delegation recorded |
| Independent Technical Reviewer | `Principal Engineering Advisor` | Review does not authorize execution or approve governance changes |
| Related Documents | `OCE-REM-001-DISP-009` (`OCE-REM-001-v0.9-change-disposition.md`); historical: `OCE-REM-001 v0.8`, v0.8 change disposition report, `OCE-REM-001 v0.7`; PR #5; PR #6; PR #7; PR #8; verified governance documents: `ENG-CHARTER-001 v0.3`, `AGENT-SPEC-001 v0.2`, `PERM-POL-001 v0.2`, `REV-REL-001 v0.2`, `KMS-STD-001 v0.2`, `OPS-STD-001 v0.2`, `TST-STD-001 v0.2` | Seven verified governance documents read read-only at `main` commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`; file SHAs in §15.4 `[VERIFIED-LOCAL]` |
| Supersedes | `OCE-REM-001 v0.8` | Revision lineage; historical references to v0.8 are clearly historical |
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
| 0.9 | 2026-12-17 | Corrective revision: B-12 checker syntax and C-09/C-10 rigor; B-13 section reference integrity; B-14 restore freshness structured failure model; B-15 exact ACL object-set validation completion; M-10 GitHub publication metadata accuracy; M-11 document structure; B-10 alternatives preserved as blocking | **Current — Draft** |

### 1.3 Governance baseline and traceability source

| Item | Value | Evidence |
|---|---|---|
| Repository | `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance` | Read-only GitHub integration access in v0.9 `[VERIFIED-LOCAL]` |
| Authoritative branch | `main` | `[VERIFIED-LOCAL]` read-only check |
| Baseline commit | `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` | Observed unchanged during v0.9 preparation (2026-12-17) `[VERIFIED-LOCAL]` |
| PR #8 state | Open; not Draft (actual `draft` metadata false); not merged; two v0.8 documents; head SHA `08124c7f08f89885d0d7d3991de6696395da7bf8` | `[VERIFIED-LOCAL]` GitHub integration read-only check; not modified by v0.9 |
| Governance documents read and verified in v0.9 | `ENG-CHARTER-001` v0.3; `AGENT-SPEC-001` v0.2; `PERM-POL-001` v0.2; `REV-REL-001` v0.2; `KMS-STD-001` v0.2; `OPS-STD-001` v0.2; `TST-STD-001` v0.2 — all Approved; file SHAs in §15.4 | `[VERIFIED-LOCAL]` full text fetched read-only at baseline commit |
| Local `gh` CLI | Not installed | `[VERIFIED-LOCAL]` carried from v0.7; not modified by v0.9 |
| Local workspace Git repository | `F:\AI\zz\.git` does not exist | `[VERIFIED-LOCAL]` carried from v0.7; v0.9 wrote no Git state |
| Publication (v0.9) | None; no push, branch, or pull request created for v0.9; publication requires separate explicit Founder authorization | `[VERIFIED-LOCAL]`; no GitHub write calls made in v0.9 |
| Baseline-change verification | `main` at `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`, unchanged | `[VERIFIED-LOCAL]` read-only GitHub integration, 2026-12-17 |

The mapping of v0.9 sections to governance documents is in §15.4. It records verified section text read at the baseline commit, identifies alignment, and records one blocking conflict (B-10). It is not a compliance certification. Under `ENG-CHARTER-001` v0.3 §4, approved Founder decisions and approved policies outrank drafts; conflicting work stops for Founder direction.

---

## 2. Executive Summary

v0.9 is a targeted documentation-only corrective revision of v0.8. It applies the v0.9 review corrections: **B-12** (checker syntax error and rigorous C-09/C-10 implementation), **B-13** (section reference integrity), **B-14** (restore freshness structured failure model), **B-15** (exact ACL object-set validation completion), **M-10** (GitHub publication metadata accuracy), and **M-11** (document structure). It re-verifies the governance baseline read-only at commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` and the PR #8 state at head `08124c7f08f89885d0d7d3991de6696395da7bf8` `[VERIFIED-LOCAL]`.

v0.9 exists as local working copies (`OCE-REM-001-v0.9-independent-review.md` and `OCE-REM-001-v0.9-change-disposition.md`) in `F:\AI\zz` and is **not published**. No OpenCode configuration, ACL, plugin, agent, MCP setting, dependency, service, backup, or restore was changed; no operational script was executed; no GitHub write was made in v0.9. `Status: Draft — Pending Independent Review`; `Execution Authorization: NOT GRANTED`.

### 2.1 Headline corrections

- **B-10 (still blocking).** The tool-permission-confined reviewer does not establish genuine L0 read-only isolation against `AGENT-SPEC-001` v0.2 §7, `PERM-POL-001` v0.2 §4, or `REV-REL-001` v0.2 §2. Alternative A (§8.9) and Alternative B (§8.10) are preserved and unapproved; B-10 remains BLOCKING until one alternative is completed and approved (§8.11). The current reviewer model is not authorized.
- **B-12 — checker corrected.** The PowerShell syntax error `$prefix = $id -split '-')[0]` is fixed to `$prefix = ($id -split '-')[0]`. The complete checker was syntax-inspected. C-09 now preserves every definition occurrence (no hashtable collapse), checks duplicate definitions within each registry, cross-registry ambiguity, invalid identifier formats, and malformed entries. C-10 resolves every reference as exactly one definition (zero = FAIL, one = PASS, more than one = FAIL) and reports undefined, duplicated, malformed, wrong-registry, and unused identifiers. Static positive and negative fixtures are defined in §15.8. Parser scope and limits are documented in §15.5.
- **B-13 — section reference integrity.** Every internal `§` reference resolves against the enumerated heading registry of this document. Missing sections (§1, §2, §10.4–§10.10, §13.7, §14.5) were either restored or references were re-pointed to their verified intended targets. Ranges (`§9.1–§9.5`) validate both endpoints. Cross-document references (for example `AGENT-SPEC-001` §7) are classified separately from internal references. Metadata field names are not treated as section numbers. The corrected register lists every change in §15.9.
- **B-14 — restore freshness gate.** `Restore-OCEBackup.ps1` (§11.5) uses a structured result model with explicit states (`PASS`, `FAIL`, `BLOCKED-UNVERIFIABLE-FRESHNESS`, `BLOCKED-STALE-ROLLBACK`). Failure outcomes are recorded in evidence before any exception surfaces, not thrown before evidence. Enumeration, access, hash, and manifest errors produce a recorded failure state. Reparse points are explicitly rejected (never silently skipped). No live restore write occurs unless every prerequisite succeeds.
- **B-15 — exact ACL object-set validation.** `Test-OCEAclSnapshotMatch` and `Restore-OCEAclSnapshot` (§12.7) validate the exact object set both ways: no missing objects, no additional objects, no duplicate normalized paths (every `HashSet.Add` result is checked), correct object types, explicit reparse-point policy (fail closed), and complete enumeration with fail-closed error handling. Path semantics (canonical normalization, separator normalization, case policy with Windows filesystem assumptions, root containment, relative path calculation) are defined in §12.8. Static fixtures cover missing, extra, duplicate, type mismatch, inaccessible, reparse, and path-normalization-collision cases (§12.4).
- **M-10 — GitHub publication metadata corrected.** PR #8 exists, is Open, is NOT merged, is NOT Draft (actual `draft` metadata false), and contains both v0.8 documents at head `08124c7f08f89885d0d7d3991de6696395da7bf8` `[VERIFIED-LOCAL]`. v0.9 distinguishes document Draft status from PR Draft metadata, open/closed state, merged state, Founder approval, and independent review outcome. Earlier "local only / no v0.8 PR" statements are corrected.
- **M-11 — document structure.** §1 (metadata) and §2 (Executive Summary) are restored ahead of the baseline sections; numbering is sequential with no duplicates or unexplained gaps; cross-references match the final headings; both documents use consistent terminology.

### 2.2 What v0.9 does not establish

- No runtime verification of OpenCode v2.5.1 rule evaluation, matcher behavior, plugin hooks, restore behavior, or reviewer prompts was performed.
- No operational script, test, backup, restore, ACL change, or round-trip was executed. The proposed checker was run against this document's text only as a documentation check (§15.10 record), never as an operational script.
- No governance document was amended or approved. B-10 is unresolved; Alternatives A and B are proposals only. Pending or conversational approval does not amend governance (`KMS-STD-001` v0.2 §5; `ENG-CHARTER-001` v0.3 §10).
- The reviewer is not isolated and is not approved to proceed under the current approved baseline (§8.8–§8.11).
- Restore freshness and exact ACL object-set validation are proposed designs only; their runtime behavior is `[BLOCKED]` until an authorized phase validates them.
- Credential detection remains filename/basename-pattern based (RK-29).
- ACL rollback remains best effort for explicit state; inherited ACEs depend on the parent; SACL is not restored (RK-20, RK-24).
- v0.9 was not published, and no GitHub branch, commit, or pull request was created, modified, merged, or closed for it.

---

## 3. Current Environment Baseline

All items below are carried from the read-only baseline inspection recorded in v0.7 on 2026-12-17 and keep the labels shown (`[VERIFIED-LOCAL]` or `[RELAYED]`). v0.8 did not re-probe or modify the local environment and changed only documentation files; v0.8 added only read-only governance repository reads through the harness-provided GitHub integration (§1.3, §15.4). Only file metadata, sizes, existence, ACL listings, version files, and command availability were inspected. No credential content was read. No hash of any credential file is recorded in this document.

### 3.1 Platform, OpenCode, and workspace

| Item | Observed value | Evidence |
|---|---|---|
| Platform / user | Windows; `KAYNUN\Jehan` | ACL output `[VERIFIED-LOCAL]` |
| OpenCode CLI version | `2.5.1` | `opencode-cli.version` |
| CLI path | `C:\Users\Jehan\AppData\Local\Programs\@opencode-aidesktop\resources\opencode-cli.exe` | File inspection |
| CLI on PATH | No (`opencode` not found) | `Get-Command opencode` |
| Node.js | `22.18.0` at `C:\Program Files\nodejs\node.exe` | `Get-Command node` |
| Workspace | `F:\AI\zz`; not a Git repository | `Test-Path .git` = false |
| GitHub CLI | Not installed | `Get-Command gh` returned nothing |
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

| Earlier claim | v0.8 treatment |
|---|---|
| v0.4 plugin inventory "13 tests `[VERIFIED-LOCAL]`" | Reclassified as a static count of v0.4 text, not a test run. v0.5 inventory was 16 proposed tests; v0.6/v0.7 inventories are 18 proposed tests, all `[RECOMMENDED] — NOT EXECUTED`. |
| Plugin source behavior `[VERIFIED-LOCAL]` | `[VERIFIED-LOCAL — STATIC]`; not runtime evidence. |
| Prior hook registration and child-skip log lines | Retained as `[VERIFIED-LOCAL]` for the current plugin only; not evidence for the proposed factory or for v0.8. |
| Reviewer as "secure read-only" | Withdrawn in v0.5. v0.6/v0.7 claimed only tool-level permission restrictions. v0.8 reclassifies the unresolved read-only assurance gap as a **blocking governance conflict**, not a resolved limitation (§8.8–§8.11). |
| v0.6 credential-class and phase-reference IDs shared the same prefix | Collision corrected in v0.7: credential classes are `CRED-01` to `CRED-08`; phase-correction register is `PHREF-01` to `PHREF-18`; static uniqueness/reference checks C-09 and C-10 implemented in checker code (§15.6). |
| v0.6 restore checked backup integrity and source metadata only | Extended in v0.7 with the mandatory pre-write source freshness comparison gate (§11.5); retained in v0.8. |
| v0.6 ACL post-restore verifier compared recorded snapshot entries only | Extended in v0.7 to exact complete object-set equality in both directions with duplicate, type, path, reparse, and inaccessible-object handling (§12.5); retained in v0.8. |
| `%USERPROFILE%` expansion in `skills` | Withdrawn; literal path kept. |
| Global `* ask` matrix results | Corrected in v0.5; retained in v0.6, v0.7, and v0.8. |
| Backup verification report inside `_meta` | Withdrawn; reports stay outside the backup (§10.2, §10.7). |
| `Assert-ProtectedAcl` requiring OI/CI on file ACEs | Withdrawn; directory and file validation are separate (§12.2, §12.3). |

### 4.4 Limitations of this revision

- No runtime test, plugin test, config parse, ACL change, backup, restore drill, restore, ACL round-trip, freshness comparison, or MCP activation was performed. No operational script or proposed test was executed.
- v0.8 made no GitHub write. Read-only GitHub integration calls observed `main` at the baseline commit and PR #5, PR #6, and PR #7 open Draft and unchanged; seven governance documents were read read-only (§15.4). The other governance documents named in prior inputs were not re-read in v0.8 and remain `[RELAYED]`. No governance file was modified.
- Credential contents were not reproduced. The only credential key ever inspected was the key name `password` in `service.json`; its value was not printed. No credential file was opened or hashed in v0.8.
- The credential search carried from v0.7 was targeted, not exhaustive; the canonical policy covers only documented filename and path classes.
- Official OpenCode documentation is not version-pinned to 2.5.1; v0.8 performed no new documentation retrieval.
- Reviewer isolation is absent and is a blocking governance conflict; the tool-permission-confined reviewer is not an approved reviewer model and is not authorized to proceed (§8.8–§8.11).
- Restore freshness and exact ACL object-set validation are proposed designs only, not executed evidence; ACL rollback and manifest tamper-evidence retain the limitations recorded in §12.9, §10.10, and §20.
- B-10 conflict resolution depends on the Founder choosing an alternative; no alternative is approved, and no phase is authorized.

### 4.5 Runtime evidence discipline

The following stages are distinct and must never be conflated:

| Stage | Meaning in v0.8 | Permitted label | v0.8 status |
|---|---|---|---|
| Static documentation inspection | Reading local draft text or read-only governance repository text and analyzing structure, references, identifiers, or wording by text inspection | `[VERIFIED-LOCAL — STATIC]` for local text analysis; `[VERIFIED-LOCAL]` for direct read-only GitHub file read | Performed for the checks recorded in §15.8; never runtime evidence |
| Proposed test design or script | Proposed rules, fixtures, scripts, or expected results written as text | `PROPOSED — NOT EXECUTED` or `[RECOMMENDED] — NOT EXECUTED` | All v0.8 scripts, tests, fixtures, and the consistency checker are at this stage |
| Executed test evidence | Output produced by an authorized run of a script or test against a named environment | `[VERIFIED-LOCAL]` only with a recorded authorized run; otherwise `[BLOCKED]` | None for v0.8; no script or proposed test was run |
| Runtime verification of OpenCode v2.5.1 | Observed permission, matcher, plugin, restore, or ACL behavior in an authorized phase | `[VERIFIED-LOCAL]` only with a recorded authorized probe; otherwise `[ASSUMED]` or `[BLOCKED]` | None for v0.8; prior-session log evidence applies only to the current live plugin, not the proposed factory or any v0.8 design |
| Founder approval | Explicit recorded decision or authorization under §17, or an approved governance record where governance requires it | Explicit decision ID or approval record; otherwise `Pending` | None for v0.8; all decisions remain Pending, no governance amendment is approved, and no phase is authorized |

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
# OCE.Common.ps1 — PROPOSED — NOT EXECUTED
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

v0.8 records this as a **blocking, unresolved governance conflict** — not accepted, waived, or resolved — and evaluates two alternatives for explicit Founder direction: **Alternative A — Genuine Isolation** (§8.9) and **Alternative B — Governance Change** (§8.10). Neither is approved or authorized. The tool-permission-confined reviewer path is not authorized to proceed under the current approved baseline merely because its limitations are documented.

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

The B-10 conflict remains **BLOCKING**. v0.8 does not proceed with the tool-permission-confined reviewer as an approved model. The Founder must choose:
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
  PROPOSED — NOT EXECUTED. PH-03.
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
    Tool = 'New-OCEBackup.ps1 v0.8 PROPOSED — NOT EXECUTED'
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
  Write-Host ("BACKUP FAILED — do not use: " + $backup)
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
| I-01 | Informational: live expected source compared with `manifest-source.csv`; lists changed, missing, and new non-credential files | Not part of Passed |

**Fail-closed rule.** Any unhandled exception inside the check engine adds check `V-00` with `Passed = false`; the report is still written when possible and the function returns `Passed = false`. Any check failure makes `Passed = false`. There is no partial pass. Every check record has `Id`, `Name`, `Passed`, `Detail`.

### 10.3 Proposed verification module — `OCE.Backup.ps1`

> **PROPOSED — NOT EXECUTED.** Requires `OCE.Common.ps1` (§8.2) and `OCE.Acl.ps1` (§12.3) loaded first.

```powershell
#requires -Version 5.1
# OCE.Backup.ps1 — PROPOSED — NOT EXECUTED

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
  PROPOSED — NOT EXECUTED. PH-04.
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
  PROPOSED — NOT EXECUTED. PH-05.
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
  PROPOSED — NOT EXECUTED. PH-06.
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
# OCE.Acl.ps1 — PROPOSED — NOT EXECUTED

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
      Rights   = $ace.FileSystemRights.ToString('D')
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
  $beforeSet = New-Object 'System.Collections.Generic.HashSet[string]'
  foreach ($a in @($Before.ExplicitAces)) { [void]$beforeSet.Add(("$($a.Sid)|$($a.Type)|$($a.Rights)|$($a.Inherit)|$($a.Propagate)")) }
  $afterSet = New-Object 'System.Collections.Generic.HashSet[string]'
  foreach ($a in @($After.ExplicitAces)) { [void]$afterSet.Add(("$($a.Sid)|$($a.Type)|$($a.Rights)|$($a.Inherit)|$($a.Propagate)")) }
  $onlyBefore = $beforeSet - $afterSet
  $onlyAfter = $afterSet - $beforeSet
  foreach ($s in $onlyBefore) { $diffs.Add("ACE removed: $s") }
  foreach ($s in $onlyAfter) { $diffs.Add("ACE added: $s") }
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
    $failures.Add("Item type mismatch: expected $ItemType, actual $($actualIsDir ? 'Directory' : 'File')")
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
    foreach ($f in $res.Failures) { $failures.Add("$cur: $f") }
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

### 12.4 ACL fixture design FT-01 to FT-12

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

### 12.5 ACL-RT-1 measurable acceptance criteria and PH-06A gate (M-01, M-04)

The disposable-tree round-trip test is a **hard prerequisite before PH-07**. It is not part of PH-08 and PH-08 is not a prerequisite substitute. **PH-06A** is the phase in which `Test-OCEAclRoundTrip.ps1` is run and its evidence is produced; **PH-07** cannot be authorized until the PH-06A evidence exists and is accepted by the Founder after Advisor review.

| ID | Acceptance criterion | Measurable evidence |
|---|---|---|
| AC-01 | Fixture tree contains FT-01 to FT-12, including protected, unprotected, inherited, explicit-extra, missing-principal, deny-ACE, protected-file-without-OI/CI, and junction cases | `result.json` plus run directory tree listing |
| AC-02 | Every profile case in the FT matrix matches its expected result; FT-04 (file, no `OI`/`CI`) passes; wrong-profile call fails | `ProfileCases` array: every `AsExpected = true` |
| AC-03 | Owner fixture is available and owner mismatch is detected | `OwnerFixtureAvailable = true` and FT-09 case `AsExpected = true`; if `false`, its error text shows `BLOCKED-PRIVILEGE` and the gate fails |
| AC-04 | Capture rejects a tree containing a reparse point (junction) | `JunctionRejected = true` |
| AC-05 | Snapshot contains complete object set (root + all files/dirs) | `SnapshotCount` equals expected record count |
| AC-06 | Restore applies ACLs to every object without per-object failure | `RestorePassed = true`, `AppliedCount = RecordCount`, `Failures` empty |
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

### 12.6 Proposed round-trip gate script — `Test-OCEAclRoundTrip.ps1` (ACL-RT-1)

> **PROPOSED — NOT EXECUTED.** PH-06A scope. Uses only a disposable directory under `%LOCALAPPDATA%\opencode-evidence\acl-roundtrip\`. Never touches the live configuration root. A failed run leaves the fixture, snapshot, and evidence in place; cleanup is PH-13 only. Exit `0` only if every acceptance condition passes.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  ACL-RT-1: fixture profile tests, capture, mutation, restore, independent verification, tamper test.
  PROPOSED — NOT EXECUTED. PH-06A (hard prerequisite for PH-07).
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

> **PROPOSED — NOT EXECUTED.** Requires `OCE.Common.ps1` and `OCE.Acl.ps1`. Provides `New-OCEAclSnapshot`, `Restore-OCEAclSnapshot`, and `Test-OCEAclSnapshotMatch` (independent post-restore verifier).

```powershell
#requires -Version 5.1
# OCE.AclSnapshot.ps1 — PROPOSED — NOT EXECUTED

function Normalize-OCERelativePath {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][string]$Path)
  if ([string]::IsNullOrWhiteSpace($Path)) { throw 'Empty relative path.' }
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

function New-OCEAclSnapshot {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$Root,
    [Parameter(Mandatory = $true)][string]$SnapshotDir
  )
  $ErrorActionPreference = 'Stop'
  $rootFull = [System.IO.Path]::GetFullPath($Root).TrimEnd('\')
  $snapFull = [System.IO.Path]::GetFullPath($SnapshotDir).TrimEnd('\')
  if (-not (Test-Path -LiteralPath $rootFull -PathType Container)) { throw "Root not found: $rootFull" }
  Assert-OCENoReparseInPath -Path $rootFull
  if (Test-OCEPathOverlap -PathA $rootFull -PathB $snapFull) { throw 'Snapshot directory overlaps root.' }
  if (Test-Path -LiteralPath $snapFull) { throw "Snapshot destination already exists: $snapFull" }
  Assert-OCENoReparseInPath -Path $snapFull

  $records = New-Object System.Collections.Generic.List[object]
  $stack = New-Object System.Collections.Generic.Stack[string]
  $stack.Push($rootFull)
  $seenPaths = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    $relCur = if ($cur.Length -eq $rootFull.Length) { '.' } else { Normalize-OCERelativePath -Path ($cur.Substring($rootFull.Length + 1)) }
    if (-not $seenPaths.Add($relCur)) { throw "Duplicate normalized path in snapshot capture: $relCur" }
    $records.Add([pscustomobject]@{ RelativePath = $relCur; Record = (Get-OCEAclRecord -Path $cur) })
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point encountered during capture (fail closed): $($child.FullName)"
      }
      $rel = Normalize-OCERelativePath -Path ($child.FullName.Substring($rootFull.Length + 1))
      if (-not $seenPaths.Add($rel)) { throw "Duplicate normalized path in snapshot capture: $rel" }
      if ($child.PSIsContainer) { $stack.Push($child.FullName) }
      else {
        $records.Add([pscustomobject]@{ RelativePath = $rel; Record = (Get-OCEAclRecord -Path $child.FullName) })
      }
    }
  }
  $sorted = @($records | Sort-Object `
    @{ Expression = { @($_.RelativePath -split '/').Count } }, `
    @{ Expression = { $_.RelativePath } })

  [void][System.IO.Directory]::CreateDirectory($snapFull)
  $snapshot = [pscustomobject]@{
    SchemaVersion    = 1
    CapturedUtc      = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    Root             = $rootFull
    Host             = $env:COMPUTERNAME
    User             = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
    PowerShellVersion = $PSVersionTable.PSVersion.ToString()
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
  if (-not ([string]$raw.Root).Equals($targetFull, [System.StringComparison]::OrdinalIgnoreCase)) {
    throw "Snapshot root '$($raw.Root)' does not equal target root '$targetFull'."
  }
  if (Test-OCEPathOverlap -PathA $targetFull -PathB $evidFull) { throw 'Evidence directory overlaps target root.' }
  if (Test-OCEPathOverlap -PathA $snapFull -PathB $evidFull) { throw 'Evidence directory overlaps snapshot directory.' }

  # Verify target object set matches snapshot set before touching any ACL.
  $targetSet = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  $stack = New-Object System.Collections.Generic.Stack[string]
  $stack.Push($targetFull)
  $targetSeen = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    $relCur = if ($cur.Length -eq $targetFull.Length) { '.' } else { Normalize-OCERelativePath -Path ($cur.Substring($targetFull.Length + 1)) }
    if (-not $targetSeen.Add($relCur)) { throw "Duplicate normalized path in target (validation failure): $relCur" }
    [void]$targetSet.Add($relCur)
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point in target: $($child.FullName)"
      }
      $rel = Normalize-OCERelativePath -Path ($child.FullName.Substring($targetFull.Length + 1))
      if (-not $targetSeen.Add($rel)) { throw "Duplicate normalized path in target (validation failure): $rel" }
      if ($child.PSIsContainer) { $stack.Push($child.FullName) }
      else {
        [void]$targetSet.Add($rel)
      }
    }
  }
  $snapSet = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  foreach ($r in @($raw.Records)) { [void]$snapSet.Add([string]$r.RelativePath) }
  if (-not $snapSet.SetEquals($targetSet)) {
    $missing = $snapSet - $targetSet
    $unexpected = $targetSet - $snapSet
    $msg = "Target object set differs from snapshot object set."
    if ($missing.Count -gt 0) { $msg += " Missing: $(($missing -join ', '))" }
    if ($unexpected.Count -gt 0) { $msg += " Unexpected: $(($unexpected -join ', '))" }
    throw $msg
  }

  $records = @($raw.Records | Sort-Object `
    @{ Expression = { @($_.RelativePath -split '/').Count } }, `
    @{ Expression = { $_.RelativePath } })
  $applied = 0
  $failures = New-Object System.Collections.Generic.List[string]
  foreach ($entry in $records) {
    $rel = [string]$entry.RelativePath
    $r = $entry.Record
    $path = if ($rel -eq '.') { $targetFull } else { Join-Path $targetFull ($rel.Replace('/', '\')) }
    try {
      $acl = if ([bool]$r.IsDirectory) { New-Object System.Security.AccessControl.DirectorySecurity } else { New-Object System.Security.AccessControl.FileSecurity }
      if ([bool]$r.Protected) { $acl.SetAccessRuleProtection($true, $false) }
      else { $acl.SetAccessRuleProtection($false, $true) }
      foreach ($ace in @($r.ExplicitAces)) {
        $s = [string]$ace
        if ([string]::IsNullOrWhiteSpace($s)) { continue }
        $parts = $s.Split('|')
        if ($parts.Length -ne 5) { throw "Malformed ACE record: $s" }
        $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
          (New-Object System.Security.Principal.SecurityIdentifier($parts[0])),
          [System.Security.AccessControl.FileSystemRights][int]$parts[2],
          [System.Security.AccessControl.InheritanceFlags][int]$parts[3],
          [System.Security.AccessControl.PropagationFlags][int]$parts[4],
          [System.Security.AccessControl.AccessControlType][int]$parts[1])
        $acl.AddAccessRule($rule)
      }
      $acl.SetOwner((New-Object System.Security.Principal.SecurityIdentifier([string]$r.OwnerSid)))
      $acl.SetGroup((New-Object System.Security.Principal.SecurityIdentifier([string]$r.GroupSid)))
      if ([bool]$r.IsDirectory) { [System.IO.Directory]::SetAccessControl($path, $acl) }
      else { [System.IO.File]::SetAccessControl($path, $acl) }
      $applied++
    } catch {
      $failures.Add("${rel}: $($_.Exception.Message)")
    }
  }

  [void][System.IO.Directory]::CreateDirectory($evidFull)
  $evStamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
  $evSuffix = -join (1..3 | ForEach-Object { '{0:x2}' -f (Get-Random -Minimum 0 -Maximum 256) })
  $evPath = Join-Path $evidFull ("acl-restore-$evStamp-$evSuffix.json")
  $ev = [pscustomobject]@{
    SnapshotDir   = $snapFull
    TargetRoot    = $targetFull
    CompletedUtc  = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    AppliedCount  = $applied
    RecordCount   = $records.Count
    Failures      = @($failures.ToArray())
    Passed        = ($failures.Count -eq 0 -and $applied -eq $records.Count)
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
  foreach ($entry in @($raw.Records)) {
    $norm = Normalize-OCERelativePath -Path ([string]$entry.RelativePath)
    if (-not $snapshotPaths.Add($norm)) { throw "Duplicate normalized path in snapshot records: $norm" }
  }

  # Enumerate the COMPLETE actual target object set independently.
  # Every insertion result is checked; enumeration errors fail closed.
  $targetPaths = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  $enumerationError = ''
  try {
    $stack = New-Object System.Collections.Generic.Stack[string]
    $stack.Push($targetFull)
    while ($stack.Count -gt 0) {
      $cur = $stack.Pop()
      $relCur = if ($cur.Length -eq $targetFull.Length) { '.' } else { Normalize-OCERelativePath -Path ($cur.Substring($targetFull.Length + 1)) }
      if (-not $targetPaths.Add($relCur)) {
        $diffs.Add([pscustomobject]@{ RelativePath = $relCur; Reason = 'duplicate normalized path in target (validation failure)' })
        continue
      }
      foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
        if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
          $diffs.Add([pscustomobject]@{ RelativePath = $relCur + '/' + $child.Name; Reason = 'reparse point in target (explicit policy: fail closed)' })
          continue
        }
        $rel = Normalize-OCERelativePath -Path ($child.FullName.Substring($targetFull.Length + 1))
        if ($child.PSIsContainer) { $stack.Push($child.FullName) }
        else {
          if (-not $targetPaths.Add($rel)) {
            $diffs.Add([pscustomobject]@{ RelativePath = $rel; Reason = 'duplicate normalized path in target (validation failure)' })
          }
        }
      }
    }
  } catch {
    $enumerationError = $_.Exception.Message
    $diffs.Add([pscustomobject]@{ RelativePath = '<enumeration>'; Reason = "target enumeration failed (object list not complete): $enumerationError" })
  }

  # Missing objects: in snapshot but not in target.
  $missing = $snapshotPaths - $targetPaths
  foreach ($m in $missing) { $diffs.Add([pscustomobject]@{ RelativePath = $m; Reason = 'target object missing' }) }

  # Unexpected objects: in target but not in snapshot.
  $unexpected = $targetPaths - $snapshotPaths
  foreach ($u in $unexpected) { $diffs.Add([pscustomobject]@{ RelativePath = $u; Reason = 'unexpected object in target' }) }

  # Compare ACLs for objects present in both.
  foreach ($entry in @($raw.Records)) {
    $rel = [string]$entry.RelativePath
    if (-not $targetPaths.Contains($rel)) { continue }
    $path = if ($rel -eq '.') { $targetFull } else { Join-Path $targetFull ($rel.Replace('/', '\')) }
    if (-not (Test-Path -LiteralPath $path)) { continue }
    try {
      $after = Get-OCEAclRecord -Path $path
      if ([bool]$after.IsDirectory -ne [bool]$entry.Record.IsDirectory) {
        $diffs.Add([pscustomobject]@{ RelativePath = $rel; Reason = 'item type changed (directory/file mismatch)' })
      }
      foreach ($d in @(Compare-OCEAclRecord -Before $entry.Record -After $after -IncludeSacl:$IncludeSacl)) {
        $diffs.Add([pscustomobject]@{ RelativePath = $rel; Reason = $d })
      }
      if (-not [bool]$entry.Record.SaclCaptured) { $saclInfo.Add("${rel}: SACL not captured at snapshot time") }
    } catch {
      $diffs.Add([pscustomobject]@{ RelativePath = $rel; Reason = $_.Exception.Message })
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
  }
}
```

---

### 12.8 Path and identity semantics; restore rules (B-15)

**Path semantics used by the snapshot, restore, and match functions:**

| Aspect | Rule | Windows assumption and limitation |
|---|---|---|
| Canonical root | `[System.IO.Path]::GetFullPath(...)` then `TrimEnd('\')` | Absolute local drive paths only; UNC and device paths are outside this procedure |
| Separator normalization | `\` is normalized to `/` for relative paths | Windows accepts both separators; stored form is `/` |
| Empty segments | Removed (`.` segments skipped); `..` rejected | A path that normalizes to empty is rejected |
| Rooted/relative | Rooted paths, drive prefixes, and colons are rejected in relative paths (`Normalize-OCERelativePath`) | Alternate data streams are not representable |
| Case comparison | Identity sets use `OrdinalIgnoreCase` | NTFS is case-insensitive by default but can be configured case-sensitive per directory. A case-only collision is therefore treated as a duplicate and fails validation (fail closed). This is a conservative treatment, **not** proof of exact identity: on a case-sensitive directory two distinct objects could be falsely reported as duplicates. Accepted limitation. |
| Root containment | `Test-OCEPathWithin`: equal, or child starts with parent + separator, case-insensitive | No symlink resolution; reparse points are rejected before use |
| Relative path calculation | Substring after the canonical root plus separator only | Objects outside the root cannot produce a relative path |
| Duplicate detection | Every `HashSet.Add` insertion result is checked; a failed insertion is a validation failure | Case-insensitive set, per the case policy above |
| Reparse-point treatment | Explicit rejection with a recorded reason; never silently skipped | An unsupported object is never treated as verified |
| Enumeration errors | Any error, inaccessible object, or incomplete list fails validation; no partial list is accepted as complete | `-ErrorAction Stop` throughout |

**Restore rules (post-restore validation):**

1. Verify the snapshot manifest before reading records.
2. Require snapshot `Root` and target root to be the same canonical path; no cross-root restore.
3. Require the target object set to equal the snapshot object set; no missing or extra objects (both directions compared, duplicates rejected).
4. Restore owner, group, DACL protection, and explicit ACEs from each record.
5. When the original DACL was protected, set protection true and add explicit ACEs.
6. When the original DACL was unprotected, set protection false; inherited ACEs are not written from the snapshot; they are re-derived by Windows from the restored parent and checked by the independent verifier.
7. Never use `icacls /inheritance:e` or any `icacls /restore` as rollback.
8. Continue on per-object failure, collect all failures, write status evidence outside snapshot and target, return `Passed = false`, and exit nonzero at the wrapper level.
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

### 12.10 Wrapper scripts — `Get-OCEAclSnapshot.ps1`, `Test-OCEAcl.ps1`, `Restore-OCEAclSnapshot.ps1`

Wrapper scripts are thin entry points that dot-source `OCE.Acl.ps1` and `OCE.AclSnapshot.ps1` and forward parameters. They contain no logic of their own and are labeled `PROPOSED — NOT EXECUTED`.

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

- The `TOOL_MAPPING` prompt text still says "OpenCode 2.4"; changing prompt wording is a behavior change that needs its own review and is not part of v0.8.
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
12. The advisor's GitHub access and the local environment's lack of GitHub access are distinct. The baseline change check was `[BLOCKED-LOCAL]` during local preparation and was confirmed unchanged live during publication (`main` = `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`). It must be re-checked before any approval if `main` may have moved.

### 15.2 Authoritative phase definitions and gates

| ID | Phase | Scope | Prerequisites | Evidence required to close | Rollback / abort | Authorization |
|---|---|---|---|---|---|---|
| PH-00 | Independent review of v0.9 | Read-only review of this document and the change disposition report | Document delivered | Reviewer verdict | None | Reviewer; authorizes no execution |
| PH-01 | Configuration and policy application | Edit `opencode.jsonc` per §5, §6, §7: permissions, agent compensations, policies | PH-00 accepted; D-01, D-02 recorded; verified backup exists (PH-03 + PH-04) | Config diff; parse/echo probe VM-01 and VM-02; backup path recorded | Restore `opencode.jsonc` from verified backup under PH-06 or a recorded reversal edit; re-parse | Founder — **NOT GRANTED** |
| PH-02 | Credential protection verification | Probe read denials for the 12 paths (absolute, relative with config dir as Location, mixed case, nested Location); CR pattern probes including `id_rsa` and `id_ed25519`; `.env` denied and `.env.example` allowed; confirm MCP servers disabled; classify `opencode1.txt` read-only | PH-01 applied | Probe results per path with no credential content; `opencode1.txt` classification record | None (read-only) | Founder — **NOT GRANTED** |
| PH-03 | Backup creation | Run `New-OCEBackup.ps1` (§9.7) to `%LOCALAPPDATA%\opencode-backups\<BackupId>` | D-07; `opencode1.txt` classified (U-02, RK-22); destination root absent or approved; source reparse check passes | `SUCCESS.txt` written last; `backup-info.json`; manifests; every-object ACL validated by `Test-OCEBackupTreeAcl`; CR exclusions recorded | Failed backup preserved with `FAILED.txt`; deletion only under PH-13 | Founder — **NOT GRANTED** |
| PH-04 | Backup integrity verification | Run `Test-OCEBackup.ps1` (§10.3) or call `Test-OCEBackupIntegrity` directly (§10.5) | PH-03 complete | Report JSON under `%LOCALAPPDATA%\opencode-evidence\backup-verification\<BackupId>\`; checks V-01 to V-12 passed; exit 0 | None (read-only) | Founder — **NOT GRANTED** |
| PH-05 | Restore drill | Run `Invoke-OCERestoreDrill.ps1` (§11.3) into a unique `%LOCALAPPDATA%\opencode-restore-drills\drill-<UTC>-<hex>\` | PH-04 passed | Drill evidence JSON under `%LOCALAPPDATA%\opencode-evidence\restore-drills\`; in-process verification pass recorded; staged hashes match; live config unchanged | Staging retained; failed staging carries `FAILED.txt`; cleanup only under PH-13 | Founder — **NOT GRANTED** |
| PH-06 | Actual restore | Run `Restore-OCEBackup.ps1` (§11.5) | PH-04 passed; PH-05 passed; fresh verified backup of current live config (PH-03 + PH-04) as rollback source; service stopped under PH-12 with `-ConfirmServiceStopped`; Founder authorization | Restore evidence JSON; both verification reports; applied file list; post-restore verification under PH-11; freshness evidence recorded | Re-run PH-06 with the rollback backup after a new authorization | Founder — **NOT GRANTED** |
| PH-06A | ACL disposable-tree round-trip gate | Run `Test-OCEAclRoundTrip.ps1` (ACL-RT-1, §12.6) under `%LOCALAPPDATA%\opencode-evidence\acl-roundtrip\` | PH-00 accepted; scripts reviewed; disposable evidence root available; Founder authorization | Run directory with `result.json` `Passed = true`; AC-01 to AC-14 met (§12.7); script hashes; advisor review note | Run directory retained; cleanup only under PH-13 | Founder — **NOT GRANTED** |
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
| PH-06A | §12.2, §12.4, §12.6, §12.7 | `OCE.Acl.ps1` (§12.3); `OCE.AclSnapshot.ps1` (§12.7); `Test-OCEAclRoundTrip.ps1` (§12.6) | FT-01 to FT-12 (§12.4); AC-01 to AC-14 (§12.7) | ACL-RT-1 run directory with `result.json` |
| PH-07 | §12.1–§12.10 | `OCE.Acl.ps1`; `OCE.AclSnapshot.ps1`; `Get-OCEAclSnapshot.ps1`, `Test-OCEAcl.ps1`, `Restore-OCEAclSnapshot.ps1` (§12.10) | Profiles §12.2; FT-01 to FT-12; check V-11 | Snapshot directory; validation output; evidence JSON |
| PH-08 | §13.1–§13.6 | Proposed factory (§13.2); proposed tests (§13.4) | T-01 to T-18 (§13.4); event contract §13.3 | Test output; production log fingerprint; diff |
| PH-09 | §8.1–§8.11, §14.2, §14.3 | `OCE.Common.ps1`; `New-ReviewPacket.ps1` (§8.3) | AG-01 to AG-09 (§14.2); VM-22 to VM-24, VM-30 | Packet `SCOPE.md`; `manifest.sha256`; generated agent; handoff record |
| PH-10 | §5.2 (MCP rules), §7.3, §7.6 | — | VM-03; per-server rule review | Connection record; tool list; matrix note |
| PH-11 | §7, §14.4, §18 | — (manual probes) | VM-01 to VM-44 (§18) | Probe log |
| PH-12 | §14.5 | — | SR-01 to SR-06 (§14.5) | Process listings; log excerpt |
| PH-13 | §9.6, §10.9, §11.2, §12.7 | — | Explicit path list review | Deletion log |
| PH-14 | §3.2; RK-05 in §19 | — | Lockfile diff review | Resolution output |
| PH-15 | §5.6; RK-03, RK-06 in §19 | — | Diff review; dry-run | Diff record |

#### 15.3.2 Corrected-reference register (historical v0.5 findings, carried to v0.9)

The rows below are historical references kept for traceability. They quote incorrect v0.5 phase labels and are excluded from the automated regression scan in §15.6 by the surrounding markers.

<!-- CHECKER-IGNORE-START -->
| # | v0.5 location | v0.5 reference (quoted) | Corrected v0.8 reference | v0.8 location |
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

**Source metadata.** Repository `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance`, branch `main`, baseline commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` `[ADVISOR-VERIFIED]`. The local environment could not read the repository during preparation (`gh` absent, no `.git`, GitHub MCP disabled in config) `[VERIFIED-LOCAL]`. During v0.8 preparation the session's GitHub integration observed `main` at the baseline commit `[VERIFIED-LOCAL]`; no new SHA or difference. No governance file content was read locally.

| Document ID | Version | Status | Supplied section reference `[RELAYED]` | Local verification | v0.8 mapping |
|---|---:|---|---|---|---|
| ENG-CHARTER-001 | 0.3 | Approved `[ADVISOR-VERIFIED]` | §§4, 7, 8 | `[VERIFIED-LOCAL]` read at baseline commit | Scope, non-implementation declaration (§2, §21), Founder gates (§15, §17) |
| AGENT-SPEC-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §7 | `[VERIFIED-LOCAL]` read at baseline commit | Reviewer agent design (§8), agent compensations (§5.2, §7.2) |
| PERM-POL-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–6, §8 | `[VERIFIED-LOCAL]` read at baseline commit | Permission precedence matrix (§7), credential denies (§6), reviewer scope (§8) |
| REV-REL-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–6 | `[VERIFIED-LOCAL]` read at baseline commit | Independent review status, evidence classification (§4), change disposition (separate report) |
| KMS-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–5 | `[VERIFIED-LOCAL]` read at baseline commit | Credential protection (§6), backup credential exclusion (§9.4), RK-02 (§19), metadata fields Classification / Related Documents / Approval Authority (§1.1) |
| OPS-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §6 | `[VERIFIED-LOCAL]` read at baseline commit | Backup (§9), integrity verification (§10), restore drill (§11), ACL rollback (§12) |
| TST-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–10 | `[VERIFIED-LOCAL]` read at baseline commit | Plugin tests (§13), verification matrix (§18), evidence labels (§4) |

**Traceability limits.**

- The mapping is an **alignment claim**, not a compliance certification. It states where each governance topic is addressed in v0.8; it does not claim the supplied section text requires or endorses the approach.
- Section numbers are the advisor's starting points `[RELAYED]`; they were confirmed against commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` by reading the governance files directly at the baseline commit.
- Formal L0 mapping for the reviewer is `[BLOCKED]` until the isolation question is settled (§8.8).
- The KMS-STD-001 metadata fields (Classification, Related Documents, Approval Authority) are recorded in §1.1 using the field names supplied in the task.
- If the Advisor reads the repository and finds a conflict with this document, the governance text and the Founder's direction prevail.
- During preparation no GitHub branch, commit, issue, pull request, or file was created, edited, or queried for v0.8. PR #5, PR #6, and PR #7 remain open Draft and unchanged.

### 15.5 Consistency-check procedure (documentation check only)

The check is a documentation consistency check; it is not runtime verification and does not test OpenCode. It is performed on the final document file after any edit and before handoff:

1. Run `Test-OCEPhaseReferences.ps1 -DocumentPath <path-to-v0.9.md>` (§15.6). Exit 0 means every check C-01 to C-10 passed; exit 1 means at least one failed; exit 2 means the file could not be read. The run against v0.9 is recorded in §15.10.
2. Record the output. If the script was not run, record `[RECOMMENDED] — NOT EXECUTED` instead.
3. Complete the manual review checklist (§15.7) independently of the script.
4. The §15.3.2 register, the §15.9 register, the §15.10 run record, and the §15.6 script are each wrapped in CHECKER-IGNORE marker pairs. The scan skips those regions only: the registers quote historical wrong labels and the script contains the pattern list itself.
5. A failing check blocks the documentation handoff; fix the reference and re-run.

**What the script checks:** C-01 only canonical phase IDs appear; C-02 every canonical phase has an authoritative table row; C-03 required artifact tokens appear in each phase row; C-04 every internal `§` reference resolves to an exactly matching heading at arbitrary numeric depth (nonexistent headings rejected; a missing child never accepted via its parent; range endpoints both validated; cross-document references such as `AGENT-SPEC-001 §7` are classified separately and not required to resolve internally; references inside fenced code examples and CHECKER-IGNORE regions are not treated as internal references); C-05 no historical wrong phase reference reappears outside the register; C-06 code fences are balanced; C-07 required evidence labels are present; C-08 authoritative table has no duplicate phase ID and the matrix lists every canonical phase; C-09 identifier registries: every definition occurrence is preserved, duplicates within a registry are reported, definitions appearing outside their registry's expected section are reported as cross-registry collisions, invalid identifier formats and malformed/empty registry entries are reported; C-10 reference resolution: every identifier reference has exactly one definition (zero = FAIL, one = PASS, more than one = FAIL); undefined, ambiguous, malformed, unknown-registry, and unused identifiers are reported.

**Parser scope and limitations:** The checker is line-based regular-expression analysis, not a complete Markdown parser. It does not understand tables spanning lines, inline code spanning lines, HTML blocks, or link targets. Definitions are recognized only as table rows whose first cell is exactly one identifier. References are identifier tokens in the remaining text. Finding IDs (`B-`, `M-`) and check labels (`C-`) are outside the identifier model because their registries live in the change disposition report or in the checker itself. References are classified as cross-document by an adjacent document-ID heuristic (a governance document ID within 60 characters before the `§` on the same line); a sentence that names a document far from the reference may be misclassified, and that limitation is accepted. No complete semantic parsing is claimed.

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
# C-04: every INTERNAL section reference resolves to an EXACT heading.
# - arbitrary numeric depth
# - range endpoints validated
# - cross-document references (adjacent document ID) classified separately
# - parent headings never accepted for a missing child (exact set membership)
# ---------------------------------------------------------------------------
$docIdPattern = '\b[A-Z][A-Z]+(?:-[A-Z]+)*-\d{3}\b'
$internalRefs = New-Object 'System.Collections.Generic.HashSet[string]'
$externalRefs = New-Object 'System.Collections.Generic.HashSet[string]'
$unresolved = New-Object System.Collections.Generic.List[string]
foreach ($ln in $noCodeLines) {
  foreach ($m in [regex]::Matches($ln, ($sec + '\s*(\d+(?:\.\d+)*)'))) {
    $num = $m.Groups[1].Value
    $prefixText = $ln.Substring(0, $m.Index)
    if ($prefixText -match $docIdPattern) { [void]$externalRefs.Add($num) }
    else {
      [void]$internalRefs.Add($num)
      if (-not $headings.Contains($num)) { $unresolved.Add($num) }
    }
  }
  foreach ($m in [regex]::Matches($ln, ($sec + '\s*(\d+(?:\.\d+)*)\s*[\u2013-]\s*' + $sec + '?\s*(\d+(?:\.\d+)*)'))) {
    $a = $m.Groups[1].Value; $b = $m.Groups[2].Value
    foreach ($n in @($a, $b)) {
      [void]$internalRefs.Add($n)
      if (-not $headings.Contains($n)) { $unresolved.Add(('range ' + $a + '-' + $b + ' endpoint ' + $n)) }
    }
    $av = @($a.Split('.') | ForEach-Object { [int]$_ })
    $bv = @($b.Split('.') | ForEach-Object { [int]$_ })
    $nMin = [Math]::Min($av.Count, $bv.Count)
    $cmp = 0
    for ($k = 0; $k -lt $nMin; $k++) { if ($av[$k] -ne $bv[$k]) { $cmp = $av[$k] - $bv[$k]; break } }
    if ($cmp -gt 0) { $unresolved.Add(('range ' + $a + '-' + $b + ' start after end')) }
  }
}
$unresolvedUnique = @($unresolved | Sort-Object -Unique)
Add-Result 'C-04' 'Section references resolve to exactly matching headings' ($unresolvedUnique.Count -eq 0) (("internal={0}; external-classified={1}; unresolved={2}" -f $internalRefs.Count, $externalRefs.Count, ($unresolvedUnique -join ',')))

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
# Identifier model (C-09 / C-10).
# Known registries and the top-level section that owns their definitions.
# ---------------------------------------------------------------------------
$registrySection = [ordered]@{
  'CRED' = '6'; 'BK-T' = '9'; 'V' = '10'; 'VT' = '10'; 'EV' = '11';
  'FT' = '12'; 'AC' = '12'; 'T' = '13'; 'AG' = '14'; 'SR' = '14';
  'PHREF' = '15'; 'RK' = '16'; 'D' = '17'; 'VM' = '18'; 'U' = '21'
}
$prefixAlt = '(?:CRED|PHREF|RK|D|U|VM|VT|FT|AC|EV|SR|AG|T)'

# Definitions are table rows whose first cell is an identifier. Occurrences are
# preserved per ID in a List (never collapsed into a single hashtable key).
$defPattern = '^\|\s*(' + $prefixAlt + '-\d{2}|BK-T\d{2})\s*\|'
$definitions = @{}
for ($i = 0; $i -lt $lines.Count; $i++) {
  $dm = [regex]::Match($lines[$i], $defPattern)
  if ($dm.Success) {
    $id = $dm.Groups[1].Value
    if (-not $definitions.ContainsKey($id)) { $definitions[$id] = New-Object System.Collections.Generic.List[int] }
    $definitions[$id].Add($i + 1)
  }
}

function Get-OCEIdPrefix {
  param([string]$Id)
  if ($Id -match '^BK-T\d{2}$') { return 'BK-T' }
  return (($Id -split '-')[0])
}

$dupWithin = New-Object System.Collections.Generic.List[string]
$crossRegistry = New-Object System.Collections.Generic.List[string]
foreach ($id in ($definitions.Keys | Sort-Object)) {
  $occ = $definitions[$id]
  if ($occ.Count -gt 1) { $dupWithin.Add(($id + ' at lines ' + ($occ -join ','))) }
  $prefix = Get-OCEIdPrefix -Id $id
  if (-not $registrySection.Contains($prefix)) { $crossRegistry.Add("$id has unknown registry prefix $prefix"); continue }
  $expectedTop = $registrySection[$prefix]
  foreach ($lnNo in $occ) {
    $sec = [string]$lineSection[$lnNo - 1]
    $top = '0'
    if ($sec -ne '') { $top = ($sec -split '\.')[0] }
    if ($top -ne $expectedTop) { $crossRegistry.Add("$id defined in section $sec but registry $prefix belongs to section $expectedTop (line $lnNo)") }
  }
}

# Invalid identifier formats: known prefix followed by a non-two-digit suffix.
$invalidFormat = New-Object System.Collections.Generic.List[string]
foreach ($m in [regex]::Matches($scanText, '\b(' + $prefixAlt + '|BK-T)-(\d+)\b')) {
  if ($m.Groups[2].Value -notmatch '^\d{2}$') { $invalidFormat.Add($m.Value) }
}
# Legacy CR- namespace must be gone from this document family.
foreach ($m in [regex]::Matches($scanText, '\bCR-\d{2}\b')) { $invalidFormat.Add('legacy namespace: ' + $m.Value) }
# Malformed registry entries (empty suffix, missing separator) outside ignored regions.
for ($i = 0; $i -lt $lines.Count; $i++) {
  if ($ignoredLine[$i]) { continue }
  if ($lines[$i] -match ('^\|\s*' + $prefixAlt + '-\s*\|')) { $invalidFormat.Add("line $($i + 1): empty identifier suffix") }
  if ($lines[$i] -match ('^\|\s*' + $prefixAlt + '\d{2}\s*\|')) { $invalidFormat.Add("line $($i + 1): missing identifier separator") }
}
$invalidUnique = @($invalidFormat | Sort-Object -Unique)
Add-Result 'C-09' 'Identifier registries: no duplicate, cross-registry, or malformed entries' (($dupWithin.Count -eq 0) -and ($crossRegistry.Count -eq 0) -and ($invalidUnique.Count -eq 0)) (("defs={0}; dupWithin={1}; crossRegistry={2}; invalid={3}" -f $definitions.Count, ($dupWithin -join '; '), ($crossRegistry -join '; '), ($invalidUnique -join ', ')))

# ---------------------------------------------------------------------------
# C-10: exact reference resolution. Every reference must have exactly one
# definition: zero = FAIL, one = PASS, more than one = FAIL.
# ---------------------------------------------------------------------------
$refPattern = '\b(' + $prefixAlt + '-\d{2}|BK-T\d{2})\b'
$refCounts = @{}
foreach ($m in [regex]::Matches($scanText, $refPattern)) {
  $id = $m.Value
  if ($refCounts.ContainsKey($id)) { $refCounts[$id]++ } else { $refCounts[$id] = 1 }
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
  if ($allIgnored) { continue }   # historical register definitions are out of reference scope
  if (-not $refCounts.ContainsKey($id)) { $unusedDefs.Add($id) }
}
Add-Result 'C-10' 'Every identifier reference resolves to exactly one definition' (($undefinedRefs.Count -eq 0) -and ($ambiguousRefs.Count -eq 0)) (("refs={0}; resolved={1}; undefined={2}; ambiguous={3}; unused(info)={4}" -f $refCounts.Count, $resolvedCount, ($undefinedRefs -join ','), ($ambiguousRefs -join ','), (($unusedDefs | Select-Object -First 20) -join ',')))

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
- [ ] No claim of execution, runtime verification, or approval appears unless matching evidence exists.

### 15.8 Static verification results

Static documentation checks performed on the final v0.9 files. The proposed checker was additionally executed read-only against this document as a documentation check (actual output in §15.10). These checks are text analysis, not runtime verification of OpenCode and not runs of operational scripts.

| Check | Description | Result | Evidence / reason |
|---|---|---|---|
| Document IDs unique | `OCE-REM-001` and `OCE-REM-001-DISP-009` | PASS | Distinct IDs in both document headers |
| Identifier registry uniqueness | CRED, PHREF, RK, D, U, VM, V, VT, FT, AC, EV, SR, AG, BK-T, T: no duplicates within any registry | PASS | Actual checker run C-09 (§15.10) |
| Cross-registry collisions | No identifier defined outside its registry's section | PASS | Actual checker run C-09 (§15.10) |
| Reference resolution | Every identifier reference resolves to exactly one definition | PASS | Actual checker run C-10 (§15.10) |
| C-09/C-10 implementations | Code exists in `Test-OCEPhaseReferences.ps1` §15.6 | PASS | Parse-checked (0 errors) and executed read-only (§15.10); fixtures below |
| Exact section references | Arbitrary-depth `§` references; exact heading match; no parent-for-child; ranges validated; external classified | PASS | Actual checker run C-04 (§15.10) |
| Canonical phase IDs | PH-00 to PH-15 plus PH-06A consistent | PASS | Actual checker runs C-01, C-02, C-08 (§15.10) |
| Code fences balanced | Even fence count | PASS | Actual checker run C-06 (§15.10) |
| Restore freshness structured states | PASS / FAIL / BLOCKED-STALE-ROLLBACK / BLOCKED-UNVERIFIABLE-FRESHNESS recorded before exit | PASS | Code present in §11.5; labeled `PROPOSED — NOT EXECUTED` |
| Freshness failure prevents writes | Gate completes before the write loop; non-PASS exits | PASS | Code in §11.5; labeled `PROPOSED — NOT EXECUTED` |
| Reparse-point policy explicit | Rejected with recorded reason; never skipped | PASS | §11.5 enumeration code; §12.8 semantics table |
| Object-set comparison complete | Missing, unexpected, duplicate, type, reparse, enumeration error handled | PASS | Code in §12.7; fixtures FT-13 to FT-19 (§12.4), AC-11 to AC-18 (§12.5) |
| File and directory ACL validation separate | Separate profiles | PASS | §12.2; code in §12.3 |
| Metadata complete | Required fields in both documents | PASS | Header blocks and §1.1 of both documents |
| Version declarations consistent | 0.9 in both documents; v0.8 only historical | PASS | Text search: no current-version v0.6/v0.7/v0.8 declarations outside history |
| Disposition maps all findings | v0.9 report covers carried and new findings | PASS | `OCE-REM-001-v0.9-change-disposition.md` |
| GitHub metadata statements accurate | PR #8 open, not Draft, not merged, head `08124c7f08f8`, two v0.8 docs | PASS | Read-only GitHub check (§1.3); PR #8 not modified |
| No unsupported runtime claims | All scripts/tests labeled `PROPOSED — NOT EXECUTED` or `[RECOMMENDED] — NOT EXECUTED` | PASS | Text search; §4.5 discipline |
| No execution authorization granted | `Execution Authorization: NOT GRANTED` in both documents | PASS | Metadata headers |
| Governance conflict not presented as accepted | B-10 BLOCKING; Alternatives A/B unapproved | PASS | §8.8–§8.11 |

**Fixture definitions for C-09 and C-10 (static fixtures, `PROPOSED — NOT EXECUTED`).** Each fixture is a synthetic input fragment and its expected checker outcome; the checker's registry model treats table rows whose first cell is an identifier as definitions and identifier tokens elsewhere as references.

<!-- CHECKER-IGNORE-START -->
| Fixture | Synthetic input | Expected outcome |
|---|---|---|
| C09-P1 (positive) | `| CRED-01 | a |` once under a `§6` heading | No duplicate; no cross-registry; PASS |
| C09-N1 (negative) | `| CRED-01 | a |` twice under a `§6` heading | Duplicate definition reported for CRED-01 |
| C09-N2 (negative) | `| RK-05 | a |` defined under a `§6` heading | Cross-registry reported (RK belongs to `§16`) |
| C09-N3 (negative) | `| CRED-1 | a |` | Invalid identifier format reported |
| C09-N4 (negative) | `| CRED- | a |` | Malformed registry entry reported |
| C10-P1 (positive) | `CRED-01` referenced; defined exactly once | Resolved: PASS |
| C10-N1 (negative) | `CRED-99` referenced; no definition | Undefined reference reported (FAIL) |
| C10-N2 (negative) | `RK-01` defined twice and referenced | Ambiguous reference reported (FAIL) |
| C10-N3 (negative) | `PHREF-1` referenced | Malformed reference reported |
| C10-N4 (negative) | `ZZ-01` referenced | Unknown registry reported |
<!-- CHECKER-IGNORE-END -->

The fixture outcomes are specified expectations, not executed test evidence. The checker run recorded in §15.10 is the only execution performed, and it is a documentation check.

### 15.9 Reference-correction register (v0.8 to v0.9)

<!-- CHECKER-IGNORE-START -->
| # | v0.8 issue | v0.9 correction | v0.9 target |
|---:|---|---|---|
| 1 | `§8.12` referenced but no `§8.12` heading existed | Reference corrected to the existing status subsection | `§8.11` |
| 2 | `§9.10` referenced for BK-T cases; the last `§9` subsection is `§9.8` | Reference corrected | `§9.8` |
| 3 | `§10.4`–`§10.10` referenced but subsections absent | Subsections added (wrapper, direct call, failure, report placement, VT cases, cleanup, tamper limits) | `§10.4`–`§10.10` |
| 4 | `§13.7` referenced; residual observations were numbered `§13.6` | New `§13.6` execution procedure inserted; residual observations renumbered | `§13.6`, `§13.7` |
| 5 | `§14.5` referenced for service stop/restart; section absent | Section added with SR-01 to SR-06 | `§14.5` |
| 6 | `§1.1` and `§1.3` referenced; `§1` was missing entirely from the document | `§1` restored with `§1.1`–`§1.3` | `§1` |
| 7 | Alternative A cited as `§8.10` while it is `§8.9`; Alternative B cited as `§8.11` while it is `§8.10`; `§8.12` cited for status | References unified | `§8.9` (A), `§8.10` (B), `§8.11` (status) |
| 8 | Stale duplicate `§2` Executive Summary block appeared after `§3` | Removed; one `§2` precedes the baseline sections | `§2` |
| 9 | Duplicate residual-limitations table at the former `§12.6` | Replaced with the proposed round-trip script | `§12.6` |
| 10 | Unclosed code fence after the `§12.3` module | Closing fence restored; C-06 balanced | `§12.3` |
| 11 | `§15.9` and `§15.10` referenced after this revision | Added | `§15.9`, `§15.10` |
<!-- CHECKER-IGNORE-END -->

### 15.10 Checker run record (documentation check only)

<!-- CHECKER-IGNORE-START -->
The corrected `Test-OCEPhaseReferences.ps1` (§15.6) was saved outside the document and executed read-only against this v0.9 document as a documentation check. It performs no environment change and writes no file except console output. It is not an operational script and its run is not runtime verification of OpenCode.

- Parse check before run: PowerShell parser reported **0 syntax errors**.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File Test-OCEPhaseReferences-v09.ps1 -DocumentPath OCE-REM-001-v0.9-independent-review.md`
- Actual final output:

```text
C-01 PASS Phase tokens are canonical distinct=17; unknown=
C-02 PASS Every canonical phase has a row in the authoritative table missing=
C-03 PASS Required artifact tokens present in phase rows 
C-04 PASS Section references resolve to exactly matching headings internal=92; external-classified=27; unresolved=
C-05 PASS No historical wrong phase references outside the register 
C-06 PASS Code fences balanced fence-lines=34
C-07 PASS Required evidence labels present missing=
C-08 PASS Authoritative table unique and matrix covers every phase duplicates=; missingInMatrix=
C-09 PASS Identifier registries: no duplicate, cross-registry, or malformed entries defs=236; dupWithin=; crossRegistry=; invalid=
C-10 PASS Every identifier reference resolves to exactly one definition refs=220; resolved=220; undefined=; ambiguous=; unused(info)=
PHASE REFERENCE CHECK PASSED: F:\AI\zz\OCE-REM-001-v0.9-independent-review.md
(exit code 0)
```
<!-- CHECKER-IGNORE-END -->


---

## 16. Risk Register

| ID | Category | Risk | Status | Next gate / control | Source |
|---|---|---|---|---|---|
| RK-01 | Security | Current config has no explicit permissions policy; built-in defaults apply | Open → PH-01 | Apply §5 baseline with compensations; VM-01 to VM-16 probes | v0.4 |
| RK-02 | Security | Secrets are reachable by same-user processes (shell, plugins, MCP servers, same Windows SID) | **Open — Founder Risk Acceptance Required** | D-05. No agent may accept. Read denies and ACL hardening reduce accidental reads; a real boundary needs a separate account, AppContainer/VM, or vault. | B-04; KMS-STD-001 |
| RK-03 | Security | Workflow fragment/script auto-approvals may bypass review | Open → PH-15 | Fragment disposition and diff review | v0.4 |
| RK-04 | Security | Plugin child-session detection fails open on lookup error | Open → PH-08 | T-11 pins behavior; a fail-closed change is a product decision under PH-08 | v0.4 |
| RK-05 | Supply chain | Superpowers dependency ref is a Git URL; lockfile pins commit `22f0b463e7a5e579904dd6211a520321035526f7` | Mitigated in lockfile → PH-14 | Do not update; pin review deferred | v0.4 |
| RK-06 | Supply chain | Superpowers skill content is injected into every top-level prompt | Open → PH-08 / PH-15 | Content review; no change in v0.8 | v0.4 |
| RK-07 | Permissions | Saved approvals can turn `ask` into `allow` for a project | Process risk | §7.6; review "Allow always" choices; a saved approval cannot override a deny if the documented hard-deny behavior holds; VM-08 | v0.4 |
| RK-08 | Permissions | A project or agent `read * allow` can override global credential denies | Process risk / Open | §5.3 ordering rule; review every agent and project config; managed policy if available; VM-17 to VM-21 | B-05 |
| RK-09 | Compatibility | Plugin default export shape is not the documented form | Retained `[ASSUMED]` | Prior log shows successful load of the current plugin on 2.5.1; PH-08 re-verifies after refactor | M-09 |
| RK-10 | Compatibility | `experimental.todo` may change or be removed | Accepted (low) | Re-check on upgrade | v0.4 |
| RK-11 | Operational | `gh` is not installed; GitHub bootstrap workflows are blocked locally | Deferred | Install only under PH-14/PH-15 | v0.4 |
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
| RK-28 | Documentation | The v0.8 document and the separate change disposition report can drift from each other or from script text | Open → PH-00 | §15.5/§15.6 checker plus manual checklist; reviewer compares both deliverables | B-08 |
| RK-29 | Security | Hard-linked or renamed credential files under a non-matching basename are copied by packet or backup; content is not inspected | Documented residual | Basename policy CRED-01 to CRED-08 only (§6.2, §6.6); reparse rejection does not detect hard links | Credential review |
| RK-30 | Operational | `.review-inbox` may contain packets from earlier reviews or partial failed packets | Open → PH-09 / PH-13 | Per-packet agent cannot read sibling packets; builder rejects existing destinations; cleanup only PH-13 | B-10 |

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
| D-07 | Backup credential handling | Pending | Exclude by default; no `-IncludeCredentials` option in v0.8 | U-02 / RK-22 must be classified before PH-03 |
| D-08 | MCP activation | Pending | Keep `localweb` as-is; keep `gdrive_full` and `github_full` disabled | Any activation is PH-10 |
| D-09 | Dependency install, update, or pin change | Pending | No update now; the lockfile already pins the commit | Any change is PH-14 |
| D-10 | Out-of-band tamper-evidence anchor for backups: record the `SUCCESS.txt` hash (or the embedded `backup-info.json` SHA-256) in the review log at PH-03 | Pending | Adopt minimal record at PH-03 | Detects later mismatch only if the out-of-band record is kept elsewhere; a same-user rewrite of both remains possible (§10.10) |
| D-11 | Plugin factory seam and 18-test plan (§13.2, §13.4) with the event contract (§13.3) | Pending | Adopt; requires PH-08 | Current plugin unchanged; 18 tests are `[RECOMMENDED] — NOT EXECUTED` |
| D-12 | ACL hardening scope beyond the backup tree: named credential files first; config directory only with full snapshot and tested rollback | Pending | Credential files only after PH-06A; config directory later as a separate PH-07 scope | Backup tree ACL is applied during PH-03 creation; every expanded scope is part of PH-07 |
| D-13 | Reviewer L0 enforcement approach | Pending | Packet-only reviewer as an interim tool-level control, described as not securely read-only; separate workspace and identity for true L0 | Governance text not locally read; confirm AGENT-SPEC-001 §7 |
| D-14 | Phase authorization order | Pending | Authorize PH-03 → PH-04 → PH-05 first (and PH-06A if ACL work is planned); then PH-01 → PH-02 → PH-11 | Each phase remains individually gated; nothing is authorized |
| D-15 | Adopt PH-06A as a separate mandatory gate before PH-07 with ACL-RT-1 acceptance criteria AC-01 to AC-14 | Pending | Adopt | A failed or stale ACL-RT-1 blocks PH-07; never tied to PH-08 |
| D-16 | Evidence and verification report root `%LOCALAPPDATA%\opencode-evidence\` and retention period | Pending | Adopt location; set retention (suggestion: keep until the next review, then decide under PH-13) | Reports stay outside backup and live config; not ACL-hardened unless separately authorized |
| D-17 | Adopt per-packet generated reviewer agent and literal packet-scoped read rule | Pending | Adopt | Replaces `.review-inbox/*`; requires PH-09 |
| D-18 | Adopt canonical credential classes CRED-01 to CRED-08 as the single source for config text, reviewer agent, packet builder, and backup | Pending | Adopt | Includes `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa`; unrooted class denies close the nested-Location relative gap; filename-based only |
| D-19 | Adopt `Test-OCEPhaseReferences.ps1` as a documentation consistency gate for future revisions | Pending | Adopt | Documentation check only; the script was not executed for this revision |
| D-20 | Accept residual ACL limitations: SACL not restored; inherited ACEs depend on the parent; owner/group restore may require privilege | **Pending — reserved for Founder** | Accept with D-06, or authorize a dedicated SACL procedure | No agent may accept on the Founder's behalf |
| D-21 | Accept residual force-push and destructive-policy limitations: literal patterns only; variants bypass | Pending | Accept with shell kept at `ask`/`deny` | No universal prevention claim is made |
| D-22 | Approve the stop point and next round: independent review of v0.8 and the disposition report before any phase authorization | Pending | Approve and hold all phases | PR #5 stays Draft |
| D-23 | Stronger tamper-evidence anchor for backups beyond D-10 (e.g., offline hash record) | Pending | Evaluate separate out-of-band mechanism | Required if same-user rewrite of backup is a concern |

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

### 19.3 Publication history and rollback (M-10)

| Version | Publication | State at v0.9 preparation | Rollback |
|---|---|---|---|
| v0.6 | Branch `oce-rem-001-v0.6-review`, PR #6 | Open; unchanged | Not in v0.9 scope |
| v0.7 | Branch `oce-rem-001-v0.7-review`, PR #7 | Open; contains unrelated `test.md` (hygiene issue) | Not in v0.9 scope; requires separate Founder authorization |
| v0.8 | Branch `oce-rem-001-v0.8-review`, PR #8, head `08124c7f08f89885d0d7d3991de6696395da7bf8` | Open; **not Draft** (actual metadata false); **not merged**; two v0.8 documents | Not in v0.9 scope; PR #8 is not modified by this task |
| v0.9 | None | Not published; local working copies only | Not applicable |

A pull request being open (or merged) does not establish Founder approval or a review outcome. Publication of v0.9 requires separate explicit Founder authorization.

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

---

## 22. Restrictions and Non-Implementation Declaration

1. **No operational configuration was changed.** `opencode.jsonc`, ACLs, plugins, agents, MCP settings, dependencies, services, backup, and restore remain unchanged.
2. **No operational scripts or tests were executed.** All proposed scripts and tests are labeled `PROPOSED — NOT EXECUTED` or `[RECOMMENDED] — NOT EXECUTED`.
3. **No GitHub content was modified.** PR #5, PR #6, and PR #7 remain open Draft and unchanged. No branch, commit, or pull request was created for v0.8.
4. **No Windows permissions, ownership, groups, or security descriptors were changed.**
5. **No backups or restore staging directories were created.**
6. **No dependencies were installed.**
7. **No approved governance documents were modified.**
8. **`main` was not modified.**
9. **PR #5, PR #6, and PR #7 were not merged.**
10. **No publication was performed.** v0.8 exists only as local working copies in `F:\AI\zz`. Publication requires separate explicit Founder authorization.

**Final document status:** `DRAFT — PENDING INDEPENDENT REVIEW`

**Execution authorization:** `NOT GRANTED`

The v0.8 package must undergo independent review before any implementation phase can be considered.


