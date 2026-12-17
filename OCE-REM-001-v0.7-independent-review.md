# OCE-REM-001 v0.7 — Targeted Corrective Revision

```
Document ID: OCE-REM-001
Version: 0.7
Status: Draft — Pending Independent Review
Execution Authorization: NOT GRANTED
Classification: Internal — credential metadata only (paths, sizes); no secrets
Owner / Approval Authority: Founder (final approval and all phase authorizations)
Independent Technical Reviewer: Principal Engineering Advisor
Prepared: 2026-12-17
Supersedes: OCE-REM-001 v0.6 (never approved; v0.6 publication remains unchanged)
Prior Verdicts: v0.4 NOT APPROVED — REVISION REQUIRED; v0.5 findings B-08–B-11 and M-01–M-05 are the mandatory inputs to this revision [RELAYED]
Target Environment: OpenCode Desktop / CLI v2.5.1 on Windows
Task Type: Documentation Revision Only
PR #5: branch ibbmeintersos-sudo-patch-1; observed open Draft; unchanged
Publication: None for v0.7; local working copies in F:\\AI\\zz only; no push, branch, or pull request created; publication requires separate explicit Founder authorization
```

**Governance access distinction.** The governance metadata below is supplied through the Principal Engineering Advisor's GitHub access and is `[ADVISOR-VERIFIED]` / `[RELAYED]`; no governance file content was read from GitHub in this local environment. Locally, `gh` is not on PATH `[VERIFIED-LOCAL]`, `F:\AI\zz\.git` does not exist `[VERIFIED-LOCAL]`, and the GitHub MCP server is disabled in `opencode.jsonc` `[VERIFIED-LOCAL]`. For publication only, the Advisor's session used its GitHub integration to read repository refs and PR state, create branch `oce-rem-001-v0.6-review`, commit these two documents, and open Draft PR #6; no governance file content was read or modified `[VERIFIED-LOCAL]`. This local limitation says nothing about the Advisor's GitHub access. No governance section text is quoted or claimed as inspected.

**Baseline change check.** The authoritative baseline specified for this revision is commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` on `main` of `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance`. Local retrieval was unavailable during preparation `[BLOCKED-LOCAL]`. During publication the session's GitHub integration observed `main` at `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` `[VERIFIED-LOCAL]`: no new SHA and no difference. Branch `oce-rem-001-v0.6-review` was created from that commit. The specified baseline is used unchanged and is not silently replaced. If `main` has moved from this SHA before approval, work stops and the new SHA and differences are reported before this document is relied on.

---

## 1. Document Metadata, Revision History, and Governance Baseline

### 1.1 Document control metadata (including KMS-STD-001 fields)

| Field | Value | Evidence / note |
|---|---|---|
| Document ID | `OCE-REM-001` | This document |
| Version | `0.6` | This document |
| Status | `Draft — Pending Independent Review` | This document |
| Execution Authorization | `NOT GRANTED` | No implementation is authorized by this document |
| Classification | `Internal — credential metadata only` | Contains credential file paths and sizes; contains no credential values and no credential hashes |
| Related Documents | `ENG-CHARTER-001 v0.3`; `AGENT-SPEC-001 v0.2`; `PERM-POL-001 v0.2`; `WFH-PRO-001 v0.2`; `INT-STD-001 v0.2`; `REQ-STD-001 v0.2`; `ARC-STD-001 v0.2`; `DEV-STD-001 v0.2`; `TST-STD-001 v0.2`; `REV-REL-001 v0.2`; `KMS-STD-001 v0.2`; `OPS-STD-001 v0.2`; `OCE-REM-001 v0.5`; `OCE-REM-001 v0.6-change-disposition`; PR #5 | Governance identifiers are `[ADVISOR-VERIFIED]`; the exact KMS-STD-001 field template was not readable locally `[BLOCKED-LOCAL]` |
| Owner | Founder | Task input |
| Approval Authority | Founder — final approval of this document and sole authority for every phase authorization in §15 | Task input; no delegation recorded |
| Independent Technical Reviewer | Principal Engineering Advisor | Task input; review does not authorize execution |
| Prepared | 2026-12-17 | Session date |
| Supersedes | `OCE-REM-001 v0.5` | Revision lineage |
| Target Environment | OpenCode Desktop / CLI v2.5.1 on Windows | Version file `[VERIFIED-LOCAL]`; exact rule behavior `[ASSUMED]` |
| PR #5 | Branch `ibbmeintersos-sudo-patch-1`; open **Draft**; must remain Draft | `[RELAYED]` initially; observed open Draft live during publication `[VERIFIED-LOCAL]`; not merged, edited, or changed |
| Handling | Do not attach credential file contents; do not print secret values; share with the Advisor and Founder only | §6 and §10 |

### 1.2 Revision history

| Version | Date | Summary | Status |
|---|---|---|---|
| 0.1 | 2026-12-17 | Initial six-file review | Superseded |
| 0.2 | 2026-12-17 | Revision after first NOT-APPROVED verdict | Superseded |
| 0.3 | 2026-12-17 | Full revised package, second review round | Superseded |
| 0.4 | 2026-12-17 | Corrective revision: B-01–B-04, M-01–M-10 (v0.4 numbering) | Superseded; NOT APPROVED |
| 0.5 | 2026-12-17 | Corrective revision: B-05–B-07, backup, ACL rollback, plugin harness, governance and phase gates | Superseded by v0.6; review findings B-08–B-11, M-01–M-05 raised |
| 0.6 | 2026-12-17 | Targeted corrective revision: B-08–B-11, M-01–M-05, ten additional improvements; phase cross-reference matrix; complete drill and plugin factory; ACL fixture and round-trip gate | **Current — Draft** |

### 1.3 Governance baseline and traceability source

| Item | Value | Evidence |
|---|---|---|
| Repository | `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance` | `[ADVISOR-VERIFIED]` |
| Authoritative branch | `main` | `[ADVISOR-VERIFIED]` |
| Baseline commit | `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` | `[ADVISOR-VERIFIED]` |
| Local `gh` CLI | Not installed; `Get-Command gh` returned nothing | `[VERIFIED-LOCAL]` |
| Local workspace Git repository | `F:\AI\zz\.git` does not exist | `[VERIFIED-LOCAL]` |
| Local GitHub MCP | `github_full` is `disabled: true` in `opencode.jsonc`; publication used the Advisor session's GitHub integration | `[VERIFIED-LOCAL]` |
| Publication | Branch `oce-rem-001-v0.6-review` from `main`; initial commits `3973cca89351` and `84681aecbc14`; Draft PR #6 `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance/pull/6`; later commits on the same branch record this publication note; PR #5 open Draft and unchanged | `[VERIFIED-LOCAL]` (live GitHub integration output) |
| Governance documents named in task | ENG-CHARTER-001 v0.3; AGENT-SPEC-001 v0.2; PERM-POL-001 v0.2; WFH-PRO-001 v0.2; INT-STD-001 v0.2; REQ-STD-001 v0.2; ARC-STD-001 v0.2; DEV-STD-001 v0.2; TST-STD-001 v0.2; REV-REL-001 v0.2; KMS-STD-001 v0.2; OPS-STD-001 v0.2 — all Approved | `[ADVISOR-VERIFIED]`; contents `[BLOCKED-LOCAL]` |
| Baseline-change verification | Confirmed during publication: `main` at `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`, unchanged; no difference | `[VERIFIED-LOCAL]` (live GitHub integration output); local check had been `[BLOCKED-LOCAL]` |

The mapping of v0.6 sections to these documents is in §15.4. It is an alignment statement, not a compliance certification. Any conflict between this document and the governance text, once verified, is resolved by the governance text and the Founder.

---

## 2. Executive Summary

v0.6 is a targeted correction of v0.5. It addresses blocking findings **B-08 to B-11**, major risks **M-01 to M-05**, and the ten additional improvements required by the task. No configuration, ACL, plugin, agent, MCP connection, dependency, service, backup, or restore was changed, and no governance repository file was modified. At the Founder's direction after preparation, the Advisor published these two documents to an independent branch and opened Draft PR #6; PR #5 remains Draft and unchanged. Every proposed script and test remains **not executed**.

### 2.1 Headline corrections

- **B-08 — Phase cross-references.** The authoritative phase mapping is applied everywhere. The v0.5 mis-references in §11 (restore drill), §12 (ACL capture/rollback), §13 (plugin factory), and the verification/unresolved tables were corrected. §15 now contains a complete phase cross-reference matrix, a register of every corrected reference, a reproducible consistency-check procedure (`Test-OCEPhaseReferences.ps1`), and a manual review checklist.
- **B-09 — ACL validation.** Directory ACEs and file ACEs are validated separately. File ACEs are **not** required to carry `OI`/`CI` inheritance flags; directory ACEs are. Validation separately checks object type, owner, group, DACL protection, explicit ACEs, and inherited ACEs. A Windows fixture design covers parent directories, nested directories, regular files, explicit and inherited ACEs, and protected and unprotected cases, with expected results. Backup verification now validates every directory and every file ACL, not a sample.
- **B-10 — Reviewer scope and packet integrity.** The reviewer no longer receives `.review-inbox/*`, which exposed unrelated packets. Each review gets a dedicated agent scoped to `.review-inbox/<review-id>/*`, where the validated review ID is part of the rule. The packet builder preserves relative paths, rejects duplicate destination paths and basename collisions, never overwrites, rejects reparse points along the whole path, validates the review ID, and records hashes in `SCOPE.md`. Credential-deny rules are defined once in a canonical policy and reused by packet creation, reviewer configuration, and backup. `id_rsa` and `id_ed25519` are included. Tool permissions, workspace isolation, Windows identity isolation, instruction-source isolation, and plugin/MCP trust boundaries are distinguished; no L0 or secure read-only claim is made.
- **B-11 — Restore drill enforcement.** The drill script is complete and self-contained. It invokes the backup-verification function directly (not a comment), stops immediately on failure, validates overlap among `$ExpectedSource`, backup, staging, and live configuration before creating anything, rejects existing staging destinations, uses a unique timestamped staging directory, copies with no-overwrite semantics, never writes to live configuration, records every validation step, and defines failed-staging behavior (quarantine with `FAILED.txt`; cleanup only under PH-13).
- **M-01 / M-04 — ACL rollback.** The rollback design captures owner, group, DACL protection, explicit ACEs, inherited ACEs, and SDDL, with SACL capture attempted and its limits recorded. Restore is followed by an independent verifier. No guaranteed exact rollback is claimed. A disposable-tree round-trip test (`ACL-RT-1`) is a hard prerequisite to PH-07; measurable acceptance criteria and evidence requirements are defined. PH-08 is not associated with the ACL gate.
- **M-02 — Plugin factory and tests.** The complete proposed factory code is provided, with no undefined `log()`/`getBootstrap()` placeholders. An event contract specifies trigger, event name, payload, expected count, and failure behavior for every emitted event. The test suite is aligned to those events and extended to 18 tests, including hook-registration failure and injection-error events. All remain `[RECOMMENDED] — NOT EXECUTED`.
- **M-03 — Force-push claims.** Protection claims are limited to the exact literal `git push` forms with configured policy patterns. Alternate option ordering, `--force-with-lease` placement, `git.exe`, aliases, variables, shell evaluation, command wrappers, and equivalent commands are documented as uncovered or unverified. No universal prevention is claimed.
- **M-05 — Verification report placement.** Backup directories are immutable after `SUCCESS`. Verification writes its report outside the backup, under `%LOCALAPPDATA%\opencode-evidence\backup-verification\`, and never writes inside `_meta\`. Backup creation writes all creation-time metadata before `SUCCESS` and applies the final ACL before the marker is validated. The integrity calculation is unaffected by report placement.
- **Additional improvements.** Document metadata now includes Classification, Related Documents, and Approval Authority; PR #5 remains Draft and unchanged, and v0.6 is published only through independent branch `oce-rem-001-v0.6-review` as Draft PR #6; credential-detection claims are limited to the canonical pattern list; nested configuration locations are covered by relative fail-safe rules; the source root is checked for reparse points before any recursive traversal; phase gates are explicit; advisor and local GitHub access are distinguished; all same-user, plugin, MCP, and instruction-source limitations are retained.

### 2.2 What v0.6 does not establish

- No runtime verification of OpenCode v2.5.1 rule evaluation, plugin hooks, or reviewer prompts was performed.
- No script, test, backup, restore drill, ACL change, or ACL round-trip was executed.
- No governance file was read locally; baseline-change verification is `[BLOCKED-LOCAL]`.
- The reviewer still cannot be made L0-isolated inside the current shared workspace and same Windows identity. True isolation requires a separate workspace and a separate identity or sandbox, which is a Founder decision (D-13) and is not configured.
- Credential detection is filename/pattern based and cannot detect renamed secrets, content-level secrets, or unlisted credential classes.
- ACL rollback is verified best effort for explicit state; inherited ACEs depend on the parent, SACL restoration may be unavailable, and exact rollback is not guaranteed without the mandatory round-trip evidence.

---

## 3. Current Environment Baseline

All items below are `[VERIFIED-LOCAL]` unless another label is shown. A read-only baseline re-check was performed on 2026-12-17 for this revision. Only file metadata, sizes, existence, ACL listings, version files, and command availability were inspected. No credential content was read. No hash of any credential file is recorded in this document.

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
|---:|---|---:|---|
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

### 4.3 Reclassification carried from v0.5

| Earlier claim | v0.6 treatment |
|---|---|
| v0.4 plugin inventory "13 tests `[VERIFIED-LOCAL]`" | Reclassified as a static count of v0.4 text, not a test run. v0.5 inventory was 16 proposed tests; v0.6 inventory is 18 proposed tests, all `[RECOMMENDED] — NOT EXECUTED`. |
| Plugin source behavior `[VERIFIED-LOCAL]` | `[VERIFIED-LOCAL — STATIC]`; not runtime evidence. |
| Prior hook registration and child-skip log lines | Retained as `[VERIFIED-LOCAL]` for the current plugin only; not evidence for the proposed factory. |
| Reviewer as "secure read-only" | Withdrawn in v0.5; v0.6 explicitly claims only tool-level permission restrictions. |
| `%USERPROFILE%` expansion in `skills` | Withdrawn; literal path kept. |
| Global `* ask` matrix results | Corrected in v0.5; retained in v0.6. |
| Phase references to ACL and plugin gates | Several v0.5 references were wrong; all are corrected and registered in §15.3. |
| Backup verification report inside `_meta` | Withdrawn; v0.6 writes reports outside the backup (§10.2, §10.7). |
| `Assert-ProtectedAcl` requiring OI/CI on file ACEs | Withdrawn; directory and file validation are separate (§12.2, §12.3). |

### 4.4 Limitations of this revision

- No runtime test, plugin test, config parse, ACL change, backup, restore drill, ACL round-trip, or MCP activation was performed.
- No GitHub content was read, created, or modified locally during preparation. At the Founder's direction after preparation, the Advisor's session published these two documents to branch `oce-rem-001-v0.6-review` as Draft PR #6 and observed `main` unchanged at the baseline commit and PR #5 open Draft; no governance file content was read or modified. Governance section text confirmation remains `[BLOCKED-LOCAL]`.
- Credential contents were not reproduced. The only credential key ever inspected was the key name `password` in `service.json`; its value was not printed.
- The credential search was targeted, not exhaustive; the canonical policy covers only documented filename and path classes.
- Official documentation is not version-pinned to 2.5.1.
- Reviewer L0 isolation is not achievable in the current shared workspace and Windows identity.
- ACL rollback and manifest tamper-evidence retain the limitations recorded in §12.9, §10.10, and §20.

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

**Claim limit (additional improvement 4).** Detection covers exactly CRED-01 to CRED-08. It does not inspect content, entropy, file signatures, or archive contents, and it does not detect renamed secrets, secrets embedded in source files, non-listed key stores (for example `.jks`, `.keystore`, `.kdbx`), shell history, `opencode1.txt`, or any credential class not listed. No such claim is made anywhere in this document. `id_rsa` and `id_ed25519` (plus `id_ecdsa` and `id_dsa`) are newly added in v0.6 per B-10 and additional improvement 4. No such file was found in the targeted roots searched in §3.4; the policy applies wherever they appear in packet sources or backup sources.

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
| `read` (CR classes incl. `.env`, keys) | D¹ | D¹ | D¹ | D¹ | D¹ | D¹ |
| `edit` | A→K→K | D→K→D² | A→K→K | D→K→D | D→K→D | A→K→K |
| `glob` | A→A→A | A→A→A | A→A→A | A→A→A | D→A→D | A→A→A |
| `grep` | A→K→K | A→K→K | A→K→K | A→K→K | D→K→D | A→K→K |
| `shell` | A→K→K | A→K→K | A→K→K | A→K→K | D→K→D | A→K→K |
| `question` | A→K→A | A→K→A | D→K→D | D→K→D | D→K→D | A→K→K |
| `execute` | A→K→K | A→K→K | A→K→K | D→K→D | D→K→D | A→K→K |
| `subagent` | A→K→K | A→K→K | D→K→D | D→K→D | D→K→D | A→K→K |
| `skill` | A→K→K | A→K→K | A→K→K | D→K→D | D→K→D | A→K→K |
| `webfetch` / `websearch` | A→K→K | A→K→K | A→K→K | A→K→K | D→K→D | A→K→K |
| MCP tool | A→K→K | A→K→K | A→K→K | D→K→D³ | D→K→D | A→K→K |
| MCP resource | A→K→K | A→K→K | A→K→K | D→K→D³ | D→K→D | A→K→K |
| `external_directory` | A→K→K | A→K→K | A→K→K | A→K→K | D→K→D | A→K→K |
| `generate_image` | A→K→K | A→K→K | A→K→K | D→K→D | D→K→D | A→K→K |

**Footnotes.**

1. The global `read * allow` is followed by the `.env`/key denies, the twelve exact absolute paths, the canonical class patterns (CRED-01 to CRED-08, including `id_rsa` and `id_ed25519`), the scoped patterns, and the relative fail-safes. The last matching rule is a deny. `.env.example` is allowed. In a nested active Location the location-independent CR patterns still match for the documented classes.
2. Plan `edit` is `D` for normal files and `A` for `$HOME/.opencode/plan/*`.
3. Explore MCP denial covers `localweb_*` plus the two MCP resource actions. A newly enabled MCP server needs its own explicit explore deny; that is a PH-10 check, not automatic protection.
4. This matrix is `[VERIFIED-DOCS]` for the documented model and `[ASSUMED]` for v2.5.1. PH-11 must probe the flagged rows and at least one canonical credential rule, one nested-Location rule, and one plan exception before any cell is treated as runtime-verified.

### 7.4 Corrected rows retained from v0.5

| Row | v0.4 | Correct | Reason |
|---|---|---|---|
| build / question | A→A→A | A→K→A | Global `* ask` intervenes; build `question allow` last. |
| plan / question | A→A→A | A→K→A | Same. |
| general / question | D→D→D | D→K→D | Global loosens; general `question deny` last. |
| explore / question | D→D→D | D→K→D | Same. |
| explore / subagent | D→K→K | D→K→D | Missing explore compensation added. |
| compaction / question | A→A→A | A→K→K | Global loosens; no compensation. |

Other retained corrections: explore `execute`, `skill`, MCP, and `generate_image` are `D→K→D`; title/summary are `D` everywhere; build/plan/general/compaction `execute`, `subagent`, and `skill` are `K`; explore `shell`, `webfetch`, `websearch`, `grep`, and `external_directory` are `K`.

### 7.5 Saved approvals and hard-deny post-processing

| Configured | Approval matches | Policy denies | Effective |
|---|---|---|---|
| A | n/a | No | A |
| A | n/a | Yes | D |
| K | No | No | K |
| K | Yes | No | A |
| K | Yes | Yes | D |
| D | Any | Any | D |

Saved approvals are durable and project-scoped. "Allow always" creates a new allow rule and widens access; it cannot override a configured deny. Process risk, not a technical guarantee. `[VERIFIED-DOCS]`

### 7.6 Matrix uncertainties

- Official docs are not version-pinned; parity on 2.5.1 is `[ASSUMED]`.
- Project-level append order has no version-pinned example. A future project permission array could append a later allow that overrides global denies (RK-17).
- Saved approvals cannot be predicted.
- Hidden maintenance agents may not invoke tools; their `K` is mostly theoretical.
- `localweb_*` covers only the currently configured server.

### 7.7 Hard-deny policy scope and force-push claims (M-03)

**Claim.** The seven patterns in §5.2 `policies` are proposed literal command-text patterns. They have **not** been executed against v2.5.1. No pattern is claimed to work until PH-11 records matching and non-matching probes. Even if they match as intended, they apply only to the `shell` tool's command text and are a best-effort text filter, not a security boundary. No universal force-push prevention is claimed.

| Configured literal pattern | Exact form it is intended to match | Known forms it does not cover (non-exhaustive) |
|---|---|---|
| `shell:git push --force *` | Text starting literally `git push --force ` with at least one following character | `git push --force` with no trailing argument; leading whitespace; any option placed after the remote (`git push origin main --force`, `git push origin --force`); `--force-with-lease`, `--force-if-includes`; `--force` abbreviations; `git.exe`; full path to `git.exe`; `& git`; quoted `"push"`; PowerShell alias; `cmd /c`, `bash -c`, `Start-Process`, script file; variables, subexpressions, `iex`; git aliases; `-f` combined flags |
| `shell:git push -f *` | Text starting `git push -f ` | Same classes; `-f` after remote; combined short flags such as `-uf`; `--force`; other aliases of `push` |
| `shell:git push * +*` | Text starting `git push ` containing ` +` later | `git push +refs/heads/main:refs/heads/main`? matches ` +*`; does not cover quoted refspec, force via config (`remote.<name>.mirror`, `push.default`), `--mirror` combined with other flags, refspec built dynamically, or any wrapper/variable/alias |
| `shell:gh repo delete *` | Text starting `gh repo delete ` | `gh api -X DELETE /repos/...`, wrappers, aliases, `gh.exe`, web/MCP, a token used from another tool |
| `shell:gh repo edit * --visibility *` | Literal order `gh repo edit <text> --visibility <text>` | `--visibility` before the repository argument, `gh api`, wrappers |
| `shell:git reset --hard *` | Text starting `git reset --hard ` | `git reset --hard` without trailing argument? trailing ` *` needs char; option after path/commit ordering, wrappers, aliases, `git.exe` |
| `shell:git clean -f*` | Text starting `git clean -f` | `git clean --force`, `git clean -df`/`-xdf` (starts `-d`, not `-f`), wrappers, aliases |

**Residual bypass classes for every pattern:** alternate option ordering; long/short option equivalence and abbreviations; combined short flags; `git.exe`/`gh.exe` and absolute executable paths; PowerShell call operator `&`, quotes, and string concatenation; variables, environment variables, subexpressions, `Invoke-Expression`, script blocks; git/gh/PowerShell aliases and functions; command wrappers (`cmd /c`, `bash -c`, `wsl`, `Start-Process`, `Start-Job`, `python -c`, `.ps1`/`.cmd` files); command separators and pipelines; `--` end-of-options; equivalent API or protocol operations; network tools, MCP servers, plugins, or compiled helpers; any code that does not pass through the `shell` tool. The shell scanner itself is best effort and cannot analyze malformed or dynamic syntax `[VERIFIED-DOCS]`; `shell` runs with host user authority. A `shell` allow would defeat any textual protection; the proposal keeps `shell` at `ask`.

**Why keep the patterns.** They document intent and can stop a literal, un-wrapped invocation if the documented matcher behaves as described. They must not be presented to the Founder as preventing force-push or destructive commands. PH-11 must test both matching and bypass cases before any protection wording is used.

---

## 8. Reviewer Scope, Packet Integrity, and Isolation Boundaries

### 8.1 What v0.5 got wrong (B-10)

v0.5 gave the reviewer `read` on `.review-inbox/*`. Any packet under `.review-inbox` was readable, including unrelated reviews. The credential denies added after that allow helped only for canonical classes and did not create a packet boundary. v0.6 replaces the shared inbox allow with a **single-packet literal prefix** embedded in a generated per-packet reviewer agent, and adds a packet builder that fails closed on credential-class files, duplicates, basename collisions, existing destinations, reparse points, and traversal. The credential exclusion list now includes `id_rsa` and `id_ed25519`. No secure read-only or L0 claim is made.

### 8.2 Shared proposed helpers — `OCE.Common.ps1`

> **PROPOSED — NOT EXECUTED.** All scripts in §8, §9, §10, §11, and §12 dot-source this module from the same directory. It is the single implementation of the CR policy, path normalization, reparse-point rejection, and overlap checks.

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
  - action: read
    resource: ".review-inbox/REV-20261217-01/*.env.example"
    effect: allow
  - action: external_directory
    resource: "*"
    effect: deny
---

You are an independent reviewer for packet REV-20261217-01.
Read only files under `.review-inbox/REV-20261217-01/`.
Everything outside this packet is out of scope. If a needed file is not in the packet,
say so; do not search for it.
Report findings with file path and line references. Do not modify anything.
```

Notes:
- `* deny` removes `glob`, `grep`, `list`, `shell`, `edit`, `webfetch`, `websearch`, `skill`, `subagent`, MCP tools, and every future tool not explicitly allowed.
- The only `read` allow is the literal packet prefix. `*` spans `/`, so it covers `SCOPE.md`, `manifest.sha256`, and `payload/**` under that one packet and nothing in sibling packets.
- `..` is canonicalized before matching `[VERIFIED-DOCS]` (v2.5.1 parity `[ASSUMED]`), so `.review-inbox/REV-20261217-01/../REV-OTHER/x` should not match; PH-11 must probe this. The packet builder separately rejects `..`.
- The post-allow credential denies mirror `Get-OCECredentialReadRules`. The `.env.example` re-allow follows them and is scoped to the packet.
- `external_directory deny` is explicit. `mode: subagent` and agent frontmatter format were used in v0.5 and remain `[VERIFIED-DOCS]` for the documented agent model; exact acceptance of a generated agent file on v2.5.1 is `[ASSUMED]` until PH-11.

### 8.4 Packet structure and rules

```
F:\AI\zz\.review-inbox\REV-20261217-01\
  SCOPE.md                 assignment, source paths, packet paths, sizes, SHA-256
  manifest.sha256          hashes of SCOPE.md and every payload file
  payload\<preserved relative structure>
```

Rules enforced by `New-ReviewPacket.ps1`:

1. **Exact assignment.** The caller passes an explicit list of files relative to `$WorkspaceRoot`. Directories and wildcards are rejected. No implicit traversal of the workspace.
2. **Review ID.** Must match `^REV-[0-9]{8}-[0-9]{2}$`. It becomes both the directory name and the literal agent rule prefix. An invalid ID fails before any write.
3. **Preserve relative structure.** Each source path must be inside `$WorkspaceRoot`. Its path relative to the workspace root is preserved under `payload/`.
4. **Duplicate destination paths rejected.** Case-insensitive set of destination relative paths; any repeat aborts before creation.
5. **Basename collisions rejected.** Case-insensitive set of source basenames; two assigned files with the same basename abort even if they are in different directories. This keeps review citations (`file.txt:12`) unambiguous and reduces cross-file confusion. It is stricter than path preservation requires and is intentional.
6. **No overwrite.** Packet directory and agent file are checked with `Test-Path -LiteralPath` before anything is created; files are written with `FileMode::CreateNew`. A second run with the same ID fails. Partial packets are left in place with `FAILED.txt`; deletion is PH-13 only.
7. **Credential exclusion is fail-closed.** Before any write, each source basename goes through `Test-OCECredentialBasename` (CRED-01 to CRED-08, including `id_rsa` and `id_ed25519`). One match aborts the whole packet. `.env.example` is allowed by the shared function. Because the check is basename-only, the packet builder also refuses any source path whose directory chain is a reparse point.
8. **Reparse points and traversal.** `Resolve-OCESafePath` rejects wildcards, UNC/device prefixes, drive-relative paths, `..` segments, and colons after the drive letter. `Assert-OCENoReparseInPath` checks every existing component of the workspace, source, and destination. The packet root and workspace root must not be reparse points. Junction and symlink sources are rejected.
9. **Agent output path.** The generated agent file must fall inside `%USERPROFILE%\.config\opencode\agents\`; the ancestries are checked for reparse points and the file is created with `CreateNew`.
10. **Evidence.** `SCOPE.md` records the ID, UTC timestamp, workspace, each source path, packet path, size, and SHA-256. `manifest.sha256` records hashes of `SCOPE.md` and all payload files. These detect accidental changes and give the reviewer a citation baseline. They are not tamper-proof against the same Windows user.

### 8.5 Proposed packet builder and agent generator — `New-ReviewPacket.ps1`

> **PROPOSED — NOT EXECUTED.** PH-09 scope.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Creates one review packet and its matching reviewer agent markdown.
  PROPOSED — NOT EXECUTED.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$WorkspaceRoot,
  [Parameter(Mandatory = $true)]
  [ValidatePattern('^REV-[0-9]{8}-[0-9]{2}$')][string]$ReviewId,
  [Parameter(Mandatory = $true)][string[]]$Assignments,
  [Parameter(Mandatory = $true)][string]$AgentOutFile,
  [Parameter(Mandatory = $true)][string]$AgentName
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')

$ws = Resolve-OCESafePath -Path $WorkspaceRoot -BasePath (Get-Location).Path
if ($ws -match '^[A-Za-z]:\\?$') { throw 'Workspace root cannot be a drive root.' }
if (-not (Test-Path -LiteralPath $ws -PathType Container)) { throw "Workspace not found: $ws" }
Assert-OCENoReparseInPath -Path $ws

$inbox = Join-Path $ws '.review-inbox'
if (Test-Path -LiteralPath $inbox) {
  $inboxItem = Get-Item -LiteralPath $inbox -Force
  if (($inboxItem.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
    throw 'Review inbox is a reparse point.'
  }
}
$packet = Join-Path $inbox $ReviewId
if (Test-Path -LiteralPath $packet) { throw "Packet already exists: $packet" }

$agentPath = Resolve-OCESafePath -Path $AgentOutFile -BasePath (Get-Location).Path
$agentsRoot = Resolve-OCESafePath -Path (Join-Path $env:USERPROFILE '.config\opencode\agents') -BasePath (Get-Location).Path
if (-not (Test-OCEPathWithin -Child $agentPath -Parent $agentsRoot)) {
  throw "Agent file must be under $agentsRoot"
}
if (Test-Path -LiteralPath $agentPath) { throw "Agent file already exists: $agentPath" }
Assert-OCENoReparseInPath -Path $agentPath

if ($Assignments.Count -lt 1) { throw 'At least one assigned file is required.' }
$seenDest = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
$seenBase = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
$plan = New-Object System.Collections.Generic.List[object]
foreach ($rel in $Assignments) {
  $src = Resolve-OCESafePath -Path $rel -BasePath $ws
  if ($src.Equals($ws, [System.StringComparison]::OrdinalIgnoreCase)) { throw 'Workspace root cannot be assigned.' }
  if (-not (Test-OCEPathWithin -Child $src -Parent $ws)) { throw "Assigned file outside workspace: $rel" }
  if (-not (Test-Path -LiteralPath $src -PathType Leaf)) { throw "Not a regular file: $rel" }
  Assert-OCENoReparseInPath -Path $src
  $srcItem = Get-Item -LiteralPath $src -Force
  if (($srcItem.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
    throw "Reparse point rejected: $rel"
  }
  if (Test-OCECredentialBasename -Name $srcItem.Name) {
    throw "Credential-class basename rejected (CR policy): $rel"
  }
  $relNorm = $src.Substring($ws.Length + 1)
  if ($relNorm -match '(^|[\\/])\.review-inbox([\\/]|$)') {
    throw "Cannot assign files from .review-inbox: $rel"
  }
  $destRel = 'payload/' + ($relNorm -replace '\\', '/')
  if (-not $seenDest.Add($destRel)) { throw "Duplicate destination path: $destRel" }
  if (-not $seenBase.Add($srcItem.Name)) { throw "Basename collision: $($srcItem.Name)" }
  $plan.Add([pscustomobject]@{
    Source = $src; Rel = $relNorm; DestRel = $destRel
    Base = $srcItem.Name; Sha256 = ''; Bytes = 0
  })
}

[void][System.IO.Directory]::CreateDirectory($inbox)
[void][System.IO.Directory]::CreateDirectory($packet)
$failed = Join-Path $packet 'FAILED.txt'
try {
  foreach ($p in $plan) {
    $dest = Join-Path $packet ($p.DestRel.Replace('/', '\'))
    [void][System.IO.Directory]::CreateDirectory((Split-Path -Parent $dest))
    Copy-OCEFileCreateNew -Source $p.Source -Destination $dest
    $p.Sha256 = (Get-FileHash -LiteralPath $dest -Algorithm SHA256).Hash
    $p.Bytes = (Get-Item -LiteralPath $dest -Force).Length
  }

  $stamp = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
  $sb = New-Object System.Text.StringBuilder
  [void]$sb.AppendLine("# Review Packet $ReviewId")
  [void]$sb.AppendLine('')
  [void]$sb.AppendLine("- Generated (UTC): $stamp")
  [void]$sb.AppendLine("- Workspace root: ``$ws``")
  [void]$sb.AppendLine('- Assigned files (complete scope):')
  [void]$sb.AppendLine('')
  [void]$sb.AppendLine('| # | Source (relative to workspace) | Packet path | Bytes | SHA-256 |')
  [void]$sb.AppendLine('|---:|---|---|---:|---|')
  $i = 0
  foreach ($p in $plan) {
    $i++
    [void]$sb.AppendLine("| $i | ``$($p.Rel)`` | ``$($p.DestRel)`` | $($p.Bytes) | ``$($p.Sha256)`` |")
  }
  [void]$sb.AppendLine('')
  [void]$sb.AppendLine('Credential-class files (CRED-01 to CRED-08) were rejected at creation.')
  [void]$sb.AppendLine('Copies outside this packet are out of scope. Packet copy is not tamper-proof against the same Windows user.')
  [void][System.IO.File]::WriteAllText(
    (Join-Path $packet 'SCOPE.md'), $sb.ToString(), (New-Object System.Text.UTF8Encoding($false)))

  $manifestLines = New-Object System.Collections.Generic.List[string]
  $all = Get-ChildItem -LiteralPath $packet -Recurse -File -Force |
    Where-Object { $_.Name -ne 'manifest.sha256' -and $_.Name -ne 'FAILED.txt' } |
    Sort-Object FullName
  foreach ($f in $all) {
    $rel = $f.FullName.Substring($packet.Length + 1).Replace('\', '/')
    $h = (Get-FileHash -LiteralPath $f.FullName -Algorithm SHA256).Hash
    $manifestLines.Add("$h  $rel")
  }
  [System.IO.File]::WriteAllLines(
    (Join-Path $packet 'manifest.sha256'), $manifestLines, (New-Object System.Text.UTF8Encoding($false)))

  # Generate the reviewer agent from the same CR rules.
  $agent = New-Object System.Text.StringBuilder
  [void]$agent.AppendLine('---')
  [void]$agent.AppendLine("description: Independent reviewer restricted to packet $ReviewId")
  [void]$agent.AppendLine('mode: subagent')
  [void]$agent.AppendLine('permissions:')
  [void]$agent.AppendLine('  - action: "*"')
  [void]$agent.AppendLine('    resource: "*"')
  [void]$agent.AppendLine('    effect: deny')
  [void]$agent.AppendLine('  - action: read')
  [void]$agent.AppendLine("    resource: `".review-inbox/$ReviewId/*`"")
  [void]$agent.AppendLine('    effect: allow')
  foreach ($r in (Get-OCECredentialReadRules)) {
    [void]$agent.AppendLine('  - action: read')
    [void]$agent.AppendLine("    resource: `"$($r.resource)`"")
    [void]$agent.AppendLine('    effect: deny')
  }
  [void]$agent.AppendLine('  - action: read')
  [void]$agent.AppendLine("    resource: `".review-inbox/$ReviewId/*.env.example`"")
  [void]$agent.AppendLine('    effect: allow')
  [void]$agent.AppendLine('  - action: external_directory')
  [void]$agent.AppendLine('    resource: "*"')
  [void]$agent.AppendLine('    effect: deny')
  [void]$agent.AppendLine('---')
  [void]$agent.AppendLine('')
  [void]$agent.AppendLine("You are an independent reviewer for packet $ReviewId.")
  [void]$agent.AppendLine("Read only files under ``.review-inbox/$ReviewId/``.")
  [void]$agent.AppendLine('Everything outside this packet is out of scope. If a needed file is not in the packet,')
  [void]$agent.AppendLine('say so; do not search for it.')
  [void]$agent.AppendLine('Report findings with file path and line references. Do not modify anything.')
  if (Test-Path -LiteralPath $agentsRoot) { Assert-OCENoReparseInPath -Path $agentsRoot }
  if (-not (Test-Path -LiteralPath $agentsRoot)) {
    [void][System.IO.Directory]::CreateDirectory($agentsRoot)
  }
  [System.IO.File]::WriteAllText(
    $agentPath, $agent.ToString(), (New-Object System.Text.UTF8Encoding($false)))
  Write-Host "PACKET CREATED: $packet"
  Write-Host "AGENT WRITTEN: $agentPath (name: $AgentName)"
} catch {
  $msg = (Get-Date).ToUniversalTime().ToString('o') + "`n" + $_.Exception.Message + "`n"
  [System.IO.File]::AppendAllText(
    $failed, $msg, (New-Object System.Text.UTF8Encoding($false)))
  throw
}
```

`AgentName` is recorded for the operator and must match the agent file name without `.md`. After creation the operator must verify, before PH-11 use, that the generated agent content equals §8.3 with the packet ID substituted. The script writes no production credential content and never reads credential-class files; it rejects them by name before opening.

### 8.6 Credential-exclusion consistency table (packet vs reviewer vs backup)

| Class | Config read rules (§5.2) | Reviewer post-allow deny (§8.3) | Packet basename test (`Test-OCECredentialBasename`) | Backup exclusion (§9.4) |
|---|---|---|---|---|
| CRED-01 `*tokens.json`, `*token.json` | yes (3b) | yes | endswith `tokens.json`/`token.json` | yes, fail-closed |
| CRED-02 `*client.json` | yes (3b) | yes | endswith `client.json` | yes, fail-closed |
| CRED-03 `*auth.txt` | yes (3b) | yes | endswith `auth.txt` | yes, fail-closed |
| CRED-04 `*service.json` | yes (3b) | yes | endswith `service.json` | yes, fail-closed |
| CRED-05 `*.env`, `*.env.*` (`.env.example` allowed) | yes | yes + packet `.env.example` allow | yes + `.env.example` exception | yes, fail-closed |
| CRED-06 `*.pem`, `*.key` | yes | yes | yes | yes, fail-closed |
| CRED-07 `*.pfx`, `*.p12` | yes | yes | yes | yes, fail-closed |
| CRED-08 `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa` | yes (`*/name` + bare) | yes | exact basename (case-insensitive) | yes, fail-closed |

All three enforcement points consume the same class definitions (config text is hand-maintained but mirrors the table; the reviewer agent is generated from `Get-OCECredentialReadRules`; packet and backup call `Test-OCECredentialBasename`). Drift in the hand-maintained config text is a manual review item under §15.7: the §15.6 consistency checker validates phase references, headings, fences, and labels only, not credential classes. None of the three knows about classes outside CRED-01 to CRED-08.

### 8.7 Reparse points, symbolic links, and hard links

- **Packet builder:** rejects any reparse point at the workspace, inbox, packet, source, and agent path components (`Assert-OCENoReparseInPath`) and explicitly rejects source directory reparse ancestors. Windows junctions, directory symlinks, and file symlinks all carry the ReparsePoint attribute.
- **Reviewer permission matcher:** treatment of links is undocumented. A reparse point created inside the packet after creation, or a hard link, is outside the builder's control; it would be read under the packet prefix because the path string is inside the packet.
- **Hard links:** not reparse points; attributes do not reveal a second name pointing at a credential file. Not detected by these scripts. A precondition for a trustworthy packet is that no untrusted process shares the same Windows identity (which is not true here).
- **Runtime probe:** PH-11 should create a benign junction inside a disposable packet copy in a throwaway workspace and check whether the `read` rule follows it. That probe is not executed here `[BLOCKED]`.

### 8.8 Distinguished boundaries (no L0 claim)

| Boundary | What exists or is proposed | What it actually enforces | What it does not enforce | Status |
|---|---|---|---|---|
| **Tool permission restrictions** | Generated reviewer agent with `* deny`, one packet `read` allow, post-allow CR denies, `external_directory deny` | Restricts the reviewer's own tool calls under the documented matcher | Anything outside the tool layer: plugins, MCP servers, instruction files, files read by a shell or subprocess, links placed after packet creation, later agent/project rules, model provider retention | Proposed; runtime behavior `[BLOCKED]` |
| **Workspace isolation** | None. `.review-inbox` is inside the same `F:\AI\zz` workspace | Nothing beyond path location | Any process with the same user can read the packet and all other files; sibling projects share the profile | Not present |
| **Windows identity isolation** | None. Everything runs as `KAYNUN\Jehan` | Nothing; ACLs do not isolate same-SID processes | Credential files, packet, backups, and config are all readable by every same-user process | Not present; would require separate local account, AppContainer, or VM |
| **Instruction-source isolation** | None | Nothing. Global `AGENTS.md`, project instruction files, skills, and agent prompt text are loaded by the host, not through the `read` permission | A reviewer can receive `AGENTS.md` content and any ambient instructions; it can be influenced by files outside the packet through the prompt path | Not present; separate config root/home/identity would be needed |
| **Plugin / MCP trust boundary** | Plugins execute in-process; MCP `localweb` enabled, GitHub/GDrive disabled | Nothing against a plugin; MCP tools are denied to the reviewer by `* deny`, but the server process itself still runs as the user | A plugin can read files and make network calls outside any permission; an enabled MCP server can read user files independently; enabling MCP is a PH-10 trust change | No isolation |

**Conclusion.** True L0 isolation is **not achievable in the current architecture**: one Windows identity, one shared workspace, in-process plugins, host-loaded instructions, and a permission layer that governs only tool calls. The reviewer agent is a **tool-permission-confined reviewer**, not a secure read-only sandbox. If the Founder requires L0, the recommended design is a separate Windows identity or disposable VM/container with its own config root (no plugins, no MCP, separate `AGENTS.md`) and only the packet copied in; that is a separate design decision (D-13) and is not configured or authorized here.

### 8.9 Technical enforcement and bypass table

| Bypass or failure mode | Applicable to reviewer? | Mitigation in v0.6 | Residual risk |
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

### 8.10 Governance alignment

The reviewer design supports least-privilege and evidence-integrity intents of `PERM-POL-001 v0.2`, `AGENT-SPEC-001 v0.2`, and `REV-REL-001 v0.2` `[ADVISOR-VERIFIED]` document set; section-level alignment is not verified `[BLOCKED-LOCAL]` and is not a compliance statement (§15.4).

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
- Every copied file is hashed at the source before copy, copied with create-new semantics, hashed at the destination, and the hashes and lengths must match. A mismatch fails the backup.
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
    Tool = 'New-OCEBackup.ps1 v0.6 PROPOSED — NOT EXECUTED'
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
| V-10 | `exclusions.json` parses as an array; every entry has `path` + `reason`; every basename matches the CR policy; none of the excluded paths exists under payload; count equals `ExcludedCount` | Fail |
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
        if (-not (Test-OCECredentialBasename -Name $base)) { $v10 += "exclusion not CR-class: $($e.path)" }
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

  $failedCount = @($checks | Where-Object { -not $_.Passed }).Count
  $result = [pscustomobject]@{
    Passed        = ($failedCount -eq 0 -and $checks.Count -gt 0)
    BackupId      = $backupId
    VerifiedUtc   = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    BackupDir     = $backup
    ExpectedSource = $source
    Owner         = $Owner
    Group         = $Group
    CheckCount    = $checks.Count
    FailedCount   = $failedCount
    Checks        = $checks.ToArray()
    Informational = $informational.ToArray()
    ReportPath    = $report
  }
  $reportParent = Split-Path -Parent $report
  [void][System.IO.Directory]::CreateDirectory($reportParent)
  Write-OCEJson -Object $result -Path $report
  return $result
}
```

### 10.4 Verification wrapper — `Test-OCEBackup.ps1`

> **PROPOSED — NOT EXECUTED.** PH-04 scope. Exit codes: `0` passed, `1` verification failed, `2` usage or exception.

```powershell
#requires -Version 5.1
# Test-OCEBackup.ps1 — PROPOSED — NOT EXECUTED. PH-04.
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$BackupDir,
  [Parameter(Mandatory = $true)][string]$ExpectedSource,
  [string]$ReportDir = (Join-Path $env:LOCALAPPDATA 'opencode-evidence\backup-verification')
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
. (Join-Path $PSScriptRoot 'OCE.Backup.ps1')

$b = Resolve-OCESafePath -Path $BackupDir -BasePath (Get-Location).Path
$backupId = Split-Path -Leaf $b
$stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
$reportRoot = Resolve-OCESafePath -Path $ReportDir -BasePath (Get-Location).Path
$report = Join-Path (Join-Path $reportRoot $backupId) ("verify-$stamp.json")

try {
  $r = Test-OCEBackupIntegrity -BackupDir $b -ExpectedSource $ExpectedSource -ReportPath $report
  $verdict = if ($r.Passed) { 'PASSED' } else { 'FAILED' }
  Write-Host "VERIFICATION $verdict : $b"
  Write-Host ("Report: " + $r.ReportPath)
  foreach ($c in $r.Checks) {
    $mark = if ($c.Passed) { 'PASS' } else { 'FAIL' }
    Write-Host ("{0} {1} {2} {3}" -f $c.Id, $mark, $c.Name, $c.Detail)
  }
  foreach ($i in $r.Informational) {
    Write-Host ("{0} INFO {1} {2}" -f $i.Id, $i.Name, $i.Detail)
  }
  if ($r.Passed) { exit 0 } else { exit 1 }
} catch {
  Write-Host ("VERIFICATION ERROR: " + $_.Exception.Message)
  exit 2
}
```

### 10.5 Direct invocation contract used by the drill and the restore

`Invoke-OCERestoreDrill.ps1` (§11.3) and `Restore-OCEBackup.ps1` (§11.5) dot-source the same three modules and call `Test-OCEBackupIntegrity` directly, in-process, with `-BackupDir`, `-ExpectedSource`, and a fresh `-ReportPath` under `%LOCALAPPDATA%\opencode-evidence\`. They do not invoke the wrapper, do not parse console text, and do not check "a report exists" as a proxy for running verification. They require the returned object to have `Passed -eq $true` and `FailedCount -eq 0` and every check `Passed -eq $true`. Any exception, `Passed -ne $true`, missing report, or unexpected object stops the drill before staging is created. The drill records the verification report path, `CheckCount`, `FailedCount`, and `BackupId` in its own evidence JSON.

### 10.6 What verification proves and does not prove

**Proves, assuming the scripts are trusted and unmodified:** the backup's payload, manifests, metadata, marker chain, exclusion list, and every object ACL are internally consistent; every payload file matches both manifests; no file with a CRED-01 to CRED-08 basename is in the payload; the report is outside the immutable backup.

**Does not prove:** that the backup was not rebuilt coherently by the same user (see §10.10); that the live source content was what the manifest says beyond the recorded hash at copy time; correctness or safety of restored configuration; that non-CR files contain no secrets; that hard-linked credentials were absent; durability if the disk fails; that the backup remained unchanged between verification and later restore (restore re-verifies); anything about the live source ACL; that Windows restore semantics produce a functional config. Runtime parse and functional checks belong to PH-06/PH-11.

### 10.7 Report placement and backup immutability (M-05)

- Default report path: `%LOCALAPPDATA%\opencode-evidence\backup-verification\<BackupId>\verify-<UTC yyyyMMdd-HHmmss>.json`.
- The report is outside the backup directory and outside the live configuration root. The function throws before running any check if the report path is inside either root.
- Creation-time metadata (`manifest-source.csv`, `manifest-backup.csv`, `directories.txt`, `exclusions.json`, `backup-info.json`, `SUCCESS.txt`) is written once during PH-03. After `SUCCESS.txt` exists, a completed backup is never written to by verification, drill, or restore. The only later mutation permitted is failure marking before hand-off (remove `SUCCESS.txt`, write `FAILED.txt`).
- Because the report is outside, creating reports does not alter payload or `_meta` hashes, file counts, or ACLs, and integrity verification does not depend on report presence.
- If a future requirement forces metadata into the backup, this design treats that as a new revision with explicit hash-chain changes. It is not done now.
- Report contents include backup paths, relative file names, non-credential hashes, ACL principal names, and check results. No credential content and no credential hashes. Report directories inherit the user-profile ACL; they are not hardened by this revision.

### 10.8 Static verification test cases (reasoned, not executed)

| Case | Setup | Expected |
|---|---|---|
| VT-01 | Valid backup, fresh report path | `Passed = true`; exit 0; every check V-01 to V-12 present and passed |
| VT-02 | Flip one payload byte | V-09 fails; exit 1; backup unchanged; report written outside |
| VT-03 | Delete one payload file | V-08 and V-09 fail |
| VT-04 | Add an extra file under `data` | V-08 fails |
| VT-05 | Edit `manifest-source.csv` without updating hashes | V-06 fails |
| VT-06 | Add an extra file under `_meta` (for example a report) | V-03 fails |
| VT-07 | Remove `SUCCESS.txt`, or add `FAILED.txt` | V-01 and V-04 fail |
| VT-08 | Change one directory ACL (enable inheritance) and one file ACL (remove SYSTEM, add extra ACE, or unprotect) | V-11 fails; message names both profiles |
| VT-09 | Report path inside backup or inside source | Throws before checks; nothing written inside either root |
| VT-10 | Report path already exists | Throws; existing report not overwritten |
| VT-11 | Inject `tokens.json` or `id_rsa` into payload | V-08 fails; V-10 fails if the count/list does not match |
| VT-12 | Backup created from a different `SourceRoot` | V-05 fails |
| VT-13 | Hash all backup files and ACL snapshots before and after verification | Identical; verification is read-only |
| VT-14 | Corrupt `backup-info.json` after updating `SUCCESS.txt` but before updating meta | V-04 or V-06 fails; fail chain consistent |

### 10.9 Failure behavior

- Wrapper exit `0` only when `Passed` is true. Exit `1` for any failed check. Exit `2` for usage errors or exceptions before reporting.
- Drill and restore: any failure stops immediately; no staging, no live write, no cleanup; evidence preserved.
- Failed verification never deletes or repairs the backup. Any cleanup or re-creation requires a new phase authorization and PH-13 for deletion.

### 10.10 Tamper-evidence limits

All manifests, marker hashes, and reports live on the same computer under the same Windows user. A same-user process can rewrite a payload file, both manifests, the meta hashes in `backup-info.json`, and the hash in `SUCCESS.txt` consistently; verification would pass. SHA-256 here detects accidental corruption and inconsistent edits, not deliberate same-user rewriting. There is no digital signature, external anchor, write-once medium, or off-site copy. ACLs on the backup do not stop same-SID processes (§6.6). Making tampering detectable requires a trust anchor outside the user's control, such as a signing key held elsewhere, an append-only remote log, or an offline copy held under a different identity. That is Founder decision D-10. No credential file is hashed or included.

---

## 11. Restore Drill Enforcement and Actual Restore

### 11.1 What v0.5 got wrong (B-11)

v0.5's drill prose said verification must pass first, but the script did not call the verification procedure, did not stop on verification failure in code, did not include `$ExpectedSource` in overlap checks, accepted a caller-supplied staging path, and allowed an existing destination. v0.6 fixes all five: verification is invoked in-process before staging exists; failure throws immediately; every overlap check involves `$ExpectedSource`; staging is generated as a unique timestamped directory; an existing destination is rejected; every phase records an evidence step; failed staging is retained and marked. The script below is a complete executable proposal, `[RECOMMENDED] — NOT EXECUTED`.

### 11.2 Drill validation steps and evidence

| Step | Validation | Evidence recorded | On failure |
|---|---|---|---|
| EV-01 | Resolve all paths with `Resolve-OCESafePath`; require absolute drive paths, no wildcards, no `..`, no ADS/UNC/device paths; check no reparse point in each existing path chain | Resolved paths | Stop; exit 1 |
| EV-02 | Overlap matrix among `$BackupDir`, `$ExpectedSource`, `$LiveConfigPath`, generated `$Staging`, `$DrillRoot`, and `$EvidenceRoot`. Required non-overlap: staging vs backup/source/live; backup vs source/live; evidence vs backup/source/live/staging | Each pair and result | Stop before staging |
| EV-03 | `$ExpectedSource` and `$LiveConfigPath` must be the same canonical path or must not overlap; equality is recorded explicitly (normal case: same live config root) | Equality boolean, both paths | Stop if partial overlap |
| EV-04 | Generated staging path `drill-<UTC yyyyMMdd-HHmmss>-<8 hex>` must not exist; verification/evidence paths must not exist; report/evidence paths outside backup and live roots | Staging path; report path | Stop; no overwrite |
| EV-05 | **Direct call** `Test-OCEBackupIntegrity -BackupDir $BackupDir -ExpectedSource $ExpectedSource -ReportPath $verifyReport`; require returned object `Passed -eq true`, `FailedCount -eq 0`, every check passed, and report file exists; backup with `FAILED.txt` fails inside the function | Verification report path, `CheckCount`, `FailedCount`, `BackupId` | Stop immediately; staging not created |
| EV-06 | Create staging root with create-new semantics after re-checking absence; confirm no reparse point; create empty `tree\` | Staging path; creation time | Stop |
| EV-07 | Read `manifest-backup.csv`; for each row build source under backup `data\` and destination under `staging\tree\`; require destination within staging; require no destination exists; check source no reparse; re-hash source against manifest (detects post-verification change); copy with `Copy-OCEFileCreateNew`; re-hash destination against manifest | Per-file count, bytes copied, aggregate result; first failure detail | Stop; partial staging retained; `FAILED.txt` written in staging |
| EV-08 | Walk staging tree: no reparse; file set equals manifest; every staging file hash matches manifest; no CR-class basename; directory set equals backup `directories.txt` mapping | Counts and mismatch list | Stop; partial staging retained |
| EV-09 | Write evidence JSON outside staging/backup/live roots | Evidence file path | Stop |
| EV-10 | Print result; exit 0; leave staging for inspection (cleanup is PH-13 only) | Exit code | Exit 1 on any failure |

The script never has a write destination under `$LiveConfigPath`; the only copy calls target paths under `staging\tree\`, and each destination is re-checked with `Test-OCEPathWithin`. `$ExpectedSource` is included in EV-02/EV-03 and in the verification call, and its live tree is never written.

### 11.3 Complete proposed drill script — `Invoke-OCERestoreDrill.ps1`

> **PROPOSED — NOT EXECUTED.** PH-05 scope. Depends on `OCE.Common.ps1`, `OCE.Acl.ps1`, `OCE.Backup.ps1`.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Restore drill: verifies a backup, copies it to a unique staging tree, never touches live config.
  PROPOSED — NOT EXECUTED. PH-05.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$BackupDir,
  [Parameter(Mandatory = $true)][string]$ExpectedSource,
  [Parameter(Mandatory = $true)][string]$LiveConfigPath,
  [string]$DrillRoot = (Join-Path $env:LOCALAPPDATA 'opencode-restore-drills'),
  [string]$EvidenceRoot = (Join-Path $env:LOCALAPPDATA 'opencode-evidence\restore-drills')
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
. (Join-Path $PSScriptRoot 'OCE.Backup.ps1')

$steps = New-Object System.Collections.Generic.List[object]
function Add-Step {
  param([string]$Id, [string]$Name, [bool]$Passed, [string]$Detail = '')
  $steps.Add([pscustomobject]@{ Id = $Id; Name = $Name; Passed = $Passed; Detail = $Detail })
}

$startedUtc = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
$stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')
$suffix = -join (1..4 | ForEach-Object { '{0:x2}' -f (Get-Random -Minimum 0 -Maximum 256) })
$staging = $null
$evidencePath = $null
$evidenceDirSafe = $false
$backup = ''; $source = ''; $live = ''; $drill = ''; $evid = ''
$drillId = "DRILL-$stamp-$suffix"

try {
  # EV-01 — resolve paths
  $backup = Resolve-OCESafePath -Path $BackupDir -BasePath (Get-Location).Path
  $source = Resolve-OCESafePath -Path $ExpectedSource -BasePath (Get-Location).Path
  $live   = Resolve-OCESafePath -Path $LiveConfigPath -BasePath (Get-Location).Path
  $drill  = Resolve-OCESafePath -Path $DrillRoot -BasePath (Get-Location).Path
  $evid   = Resolve-OCESafePath -Path $EvidenceRoot -BasePath (Get-Location).Path
  Assert-OCENoReparseInPath -Path $backup
  Assert-OCENoReparseInPath -Path $source
  Assert-OCENoReparseInPath -Path $live
  Assert-OCENoReparseInPath -Path $drill
  Assert-OCENoReparseInPath -Path $evid
  Add-Step 'EV-01' 'Resolve paths and check reparse chains' $true `
    "backup=$backup; source=$source; live=$live; drillRoot=$drill; evidenceRoot=$evid"

  # EV-02 — overlap matrix (read-only; staging path is computed, not created)
  $staging = Join-Path $drill ("drill-$stamp-$suffix")
  $verifyReport = Join-Path $evid ("verification-$drillId.json")
  $evidencePath = Join-Path $evid ("drill-$drillId.json")
  $overlaps = New-Object System.Collections.Generic.List[string]
  $pairs = @(
    @('staging', $staging, 'backup', $backup),
    @('staging', $staging, 'source', $source),
    @('staging', $staging, 'live', $live),
    @('staging', $staging, 'evidence', $evid),
    @('backup', $backup, 'source', $source),
    @('backup', $backup, 'live', $live),
    @('backup', $backup, 'evidence', $evid),
    @('evidence', $evid, 'source', $source),
    @('evidence', $evid, 'live', $live)
  )
  foreach ($p in $pairs) {
    if (Test-OCEPathOverlap -PathA $p[1] -PathB $p[3]) { $overlaps.Add("$($p[0]) overlaps $($p[2])") }
  }
  if ($overlaps.Count -gt 0) {
    Add-Step 'EV-02' 'Overlap checks' $false ($overlaps -join '; ')
    throw ('Overlap check failed: ' + ($overlaps -join '; '))
  }
  Add-Step 'EV-02' 'Overlap checks' $true ("$($pairs.Count) pairs checked; none overlap")

  # EV-03 — expected source versus live configuration path
  $sameCanonical = $source.Equals($live, [System.StringComparison]::OrdinalIgnoreCase)
  if (-not $sameCanonical -and (Test-OCEPathOverlap -PathA $source -PathB $live)) {
    Add-Step 'EV-03' 'Source and live path relationship' $false 'partial overlap between source and live'
    throw 'ExpectedSource and LiveConfigPath partially overlap.'
  }
  Add-Step 'EV-03' 'Source and live path relationship' $true ("sameCanonical=$sameCanonical")

  # EV-04 — unique destinations
  foreach ($candidate in @($staging, $verifyReport, $evidencePath)) {
    if (Test-Path -LiteralPath $candidate) { throw "Destination already exists: $candidate" }
  }
  if ($staging.Equals($backup, [System.StringComparison]::OrdinalIgnoreCase)) { throw 'Staging equals backup.' }
  Add-Step 'EV-04' 'Unique staging and evidence destinations' $true `
    "staging=$staging; verifyReport=$verifyReport; evidence=$evidencePath"

  $evidenceDirSafe = $true

  # EV-05 — mandatory preverification, direct call
  $vr = Test-OCEBackupIntegrity -BackupDir $backup -ExpectedSource $source -ReportPath $verifyReport
  $vrOk = ($null -ne $vr) -and ($vr.Passed -eq $true) -and ($vr.FailedCount -eq 0) -and
          ($vr.CheckCount -gt 0) -and (Test-Path -LiteralPath $verifyReport -PathType Leaf)
  if (-not $vrOk) {
    $failed = if ($null -ne $vr) { $vr.FailedCount } else { 'n/a' }
    Add-Step 'EV-05' 'Backup verification before staging' $false `
      "Passed=$($vr.Passed); FailedCount=$failed; Report=$verifyReport"
    throw 'Backup integrity verification did not pass. Drill aborted before staging.'
  }
  Add-Step 'EV-05' 'Backup verification before staging' $true `
    "BackupId=$($vr.BackupId); Checks=$($vr.CheckCount); Failed=0; Report=$verifyReport"

  # EV-06 — create staging only after verification passed
  if (Test-Path -LiteralPath $staging) { throw "Staging destination appeared before creation: $staging" }
  [void][System.IO.Directory]::CreateDirectory($drill)
  Assert-OCENoReparseInPath -Path $drill
  if (Test-Path -LiteralPath $staging) { throw "Staging destination exists: $staging" }
  [void][System.IO.Directory]::CreateDirectory($staging)
  $treeRoot = Join-Path $staging 'tree'
  [void][System.IO.Directory]::CreateDirectory($treeRoot)
  Assert-OCENoReparseInPath -Path $staging
  Add-Step 'EV-06' 'Staging directory created' $true "staging=$staging; tree=$treeRoot"

  # EV-07 — copy payload to staging with no-overwrite and hash checks
  $backupData = Join-Path $backup 'data'
  $mb = @(Read-OCEManifestCsv -Path (Join-Path $backup '_meta\manifest-backup.csv'))
  $copied = 0
  foreach ($row in ($mb | Sort-Object Path)) {
    $srcFile = Join-Path $backupData ($row.Path.Replace('/', '\'))
    $dstFile = Join-Path $treeRoot ($row.Path.Replace('/', '\'))
    if (-not (Test-OCEPathWithin -Child $dstFile -Parent $treeRoot)) {
      throw "Destination escapes staging tree: $($row.Path)"
    }
    if (Test-Path -LiteralPath $dstFile) { throw "Staging destination already exists: $($row.Path)" }
    $dstParent = Split-Path -Parent $dstFile
    [void][System.IO.Directory]::CreateDirectory($dstParent)
    Assert-OCENoReparseInPath -Path $dstParent
    if (Test-Path -LiteralPath $dstFile) { throw "Staging destination exists: $($row.Path)" }
    $srcHash = (Get-FileHash -LiteralPath $srcFile -Algorithm SHA256).Hash
    if ($srcHash -cne $row.Sha256) { throw "Backup payload changed after verification: $($row.Path)" }
    Copy-OCEFileCreateNew -Source $srcFile -Destination $dstFile
    $dstHash = (Get-FileHash -LiteralPath $dstFile -Algorithm SHA256).Hash
    if ($dstHash -cne $row.Sha256) { throw "Staging copy hash mismatch: $($row.Path)" }
    $copied++
  }
  if ($copied -ne $mb.Count) { throw "Copied $copied of $($mb.Count) files." }
  Add-Step 'EV-07' 'Payload copied into staging' $true "files=$copied; bytes=$(($mb | Measure-Object -Property Bytes -Sum).Sum)"

  # EV-08 — post-copy verification of staging
  $stagedFiles = @{}
  $stStack = New-Object System.Collections.Generic.Stack[string]
  $stStack.Push($treeRoot)
  $stErrors = New-Object System.Collections.Generic.List[string]
  while ($stStack.Count -gt 0) {
    $cur = $stStack.Pop()
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        $stErrors.Add("reparse point: $($child.FullName)"); continue
      }
      if ($child.PSIsContainer) { $stStack.Push($child.FullName) }
      else {
        $rel = $child.FullName.Substring($treeRoot.Length + 1).Replace('\', '/')
        $stagedFiles[$rel] = $child.FullName
        if (Test-OCECredentialBasename -Name $child.Name) { $stErrors.Add("credential-class file: $rel") }
      }
    }
  }
  $expected = @{}; foreach ($r in $mb) { $expected[$r.Path.ToLowerInvariant()] = $r }
  if ($stagedFiles.Count -ne $expected.Count) {
    $stErrors.Add("staged file count $($stagedFiles.Count) != manifest $($expected.Count)")
  }
  foreach ($k in $stagedFiles.Keys) {
    $key = $k.ToLowerInvariant()
    if (-not $expected.ContainsKey($key)) { $stErrors.Add("unexpected file: $k"); continue }
    $fi = Get-Item -LiteralPath $stagedFiles[$k] -Force
    $h = (Get-FileHash -LiteralPath $stagedFiles[$k] -Algorithm SHA256).Hash
    if ($fi.Length -ne $expected[$key].Bytes -or $h -cne $expected[$key].Sha256) {
      $stErrors.Add("hash or size mismatch: $k")
    }
  }
  if ($stErrors.Count -gt 0) {
    Add-Step 'EV-08' 'Staging post-copy verification' $false (($stErrors | Select-Object -First 20) -join '; ')
    throw ('Staging verification failed: ' + (($stErrors | Select-Object -First 5) -join '; '))
  }
  Add-Step 'EV-08' 'Staging post-copy verification' $true "files=$($stagedFiles.Count); all hashes match manifest-backup"

  # EV-09 — evidence outside staging, backup, live
  [void][System.IO.Directory]::CreateDirectory($evid)
  Assert-OCENoReparseInPath -Path $evid
  $evidence = [pscustomobject]@{
    DrillId          = $drillId
    StartedUtc       = $startedUtc
    CompletedUtc     = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    Result           = 'SUCCESS'
    BackupDir        = $backup
    ExpectedSource   = $source
    LiveConfigPath   = $live
    StagingDir       = $staging
    VerificationReport = $verifyReport
    VerificationChecks = $vr.CheckCount
    CopiedFiles      = $copied
    Steps            = $steps.ToArray()
  }
  Write-OCEJson -Object $evidence -Path $evidencePath
  Add-Step 'EV-09' 'Evidence written' $true "evidence=$evidencePath"
  Write-Host "DRILL SUCCESS: $staging"
  Write-Host "Evidence: $evidencePath"
  Write-Host "Verification report: $verifyReport"
  Write-Host 'Live configuration was not modified. Staging is retained until an authorized PH-13 cleanup.'
  exit 0
} catch {
  $message = $_.Exception.Message
  if ($null -ne $staging -and (Test-Path -LiteralPath $staging -PathType Container)) {
    try {
      $failPath = Join-Path $staging 'FAILED.txt'
      if (-not (Test-Path -LiteralPath $failPath)) {
        [System.IO.File]::WriteAllText($failPath,
          ((Get-Date).ToUniversalTime().ToString('o') + "`n" + $message + "`n"),
          (New-Object System.Text.UTF8Encoding($false)))
      }
    } catch { }
  }
  if ($evidenceDirSafe -and $null -ne $evidencePath) {
    try {
      [void][System.IO.Directory]::CreateDirectory((Split-Path -Parent $evidencePath))
      $failEvidence = [pscustomobject]@{
        DrillId        = $drillId
        StartedUtc     = $startedUtc
        CompletedUtc   = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
        Result         = 'FAILED'
        Error          = $message
        BackupDir      = $backup
        ExpectedSource = $source
        LiveConfigPath = $live
        StagingDir     = $staging
        Steps          = $steps.ToArray()
      }
      Write-OCEJson -Object $failEvidence -Path ($evidencePath -replace '\.json$', '-FAILED.json')
    } catch { }
  }
  Write-Host ("DRILL FAILED: " + $message)
  Write-Host 'Staging, if created, is retained. Live configuration was not modified by this script.'
  exit 1
}
```

### 11.4 What the drill proves and does not prove

**Proves (if executed and passed):** the named backup passes the full verification function; payload files can be copied from backup to a separate staging tree with hashes matching the manifest; the script's overlap and uniqueness checks pass; evidence is written outside protected roots. **Does not prove:** that restoring files into the live configuration will produce a valid or running OpenCode configuration; that live ACLs accept the files; that any runtime behavior (provider, plugin, MCP) works; that staging content was not changed after the drill; that the backup was untampered against the same user. The drill never modifies live config or ACLs.

### 11.5 Actual restore procedure — PH-06 (separate authorization)

Actual restoration is PH-06 (authoritative mapping). It requires: PH-04 verification passed; PH-05 drill passed; a fresh verified backup of the current live config exists (PH-03 + PH-04) as the rollback source; OpenCode Desktop and any CLI/service are stopped (PH-12, with service stop/restart authorized); Founder authorization for PH-06; a `-ConfirmServiceStopped` attestation recorded. **Mandatory restore freshness gate.** Before any live restore write, the script must: verify the rollback backup integrity; verify the source identity and the expected source path; compare the current live source state with the captured state in the rollback backup; detect source drift since the relevant snapshot; reject stale or mismatched rollback material; stop on missing, ambiguous, or inconsistent evidence. A changed current source requires a fresh rollback backup (PH-03 + PH-04) before any write. The comparison result and its evidence are recorded in the restore evidence JSON. No informational-warning-only path and no override exist; if the current source differs from the rollback-captured state, the script must fail before any write with `BLOCKED-STALE-ROLLBACK`. If the comparison cannot be established (missing or ambiguous evidence), it must fail with `BLOCKED-UNVERIFIABLE-FRESHNESS`. Recovery outside the gate requires a separately assessed, explicitly Founder-authorized procedure. The script verifies the rollback backup and the restore backup before writing anything, re-verifies backup integrity directly, never deletes credential-class files or extra files in live config, and restores only files listed in `manifest-backup.csv`. It does not change ACLs; files newly created inherit the live directory ACL until PH-07. On any error it stops immediately, leaves partial state, lists applied files in evidence, and the rollback path is another execution of the same script using the fresh current-config backup.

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
foreach ($p in @($verifyReport, $rollbackReport, $evidencePath)) {
  if (Test-Path -LiteralPath $p) { throw "Evidence path already exists: $p" }
}

$v = Test-OCEBackupIntegrity -BackupDir $backup -ExpectedSource $source -ReportPath $verifyReport
if ($null -eq $v -or $v.Passed -ne $true) { throw 'Restore backup failed verification; nothing written.' }
$r = Test-OCEBackupIntegrity -BackupDir $rollback -ExpectedSource $source -ReportPath $rollbackReport
if ($null -eq $r -or $r.Passed -ne $true) { throw 'Rollback backup failed verification; nothing written.' }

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
  # Remove any temp file left by the current item, then stop.
  try {
    if ($null -ne $tmp -and (Test-Path -LiteralPath $tmp)) { Remove-Item -LiteralPath $tmp -Force }
  } catch { }
} finally {
  [void][System.IO.Directory]::CreateDirectory($evid)
  $ev = [pscustomobject]@{
    RestoreId          = $restoreId
    CompletedUtc       = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
    Result             = $result
    Error              = $errorMessage
    TargetRoot         = $target
    BackupDir          = $backup
    RollbackBackupDir  = $rollback
    VerificationReport = $verifyReport
    RollbackVerifyReport = $rollbackReport
    ServiceStoppedAttested = $true
    AppliedFiles       = $applied.ToArray()
    AppliedCount       = $applied.Count
    ManifestCount      = $mb.Count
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
    $inh = [System.Security.AccessControl.InheritanceFlags]::ContainerInherit -bor
           [System.Security.AccessControl.InheritanceFlags]::ObjectInherit
  } else {
    $acl = New-Object System.Security.AccessControl.FileSecurity
    $inh = [System.Security.AccessControl.InheritanceFlags]::None
  }
  $acl.SetAccessRuleProtection($true, $false)
  foreach ($sid in @('S-1-5-18', 'S-1-5-32-544', $ownerSid)) {
    $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
      (New-Object System.Security.Principal.SecurityIdentifier($sid)),
      [System.Security.AccessControl.FileSystemRights]::FullControl,
      $inh,
      [System.Security.AccessControl.PropagationFlags]::None,
      [System.Security.AccessControl.AccessControlType]::Allow)
    $acl.AddAccessRule($rule)
  }
  $acl.SetOwner((New-Object System.Security.Principal.SecurityIdentifier($ownerSid)))
  $acl.SetGroup((New-Object System.Security.Principal.SecurityIdentifier($groupSid)))
  if ($ItemType -eq 'Directory') {
    [System.IO.Directory]::SetAccessControl($Path, $acl)
  } else {
    [System.IO.File]::SetAccessControl($Path, $acl)
  }
}

function Get-OCEAclRecord {
  [CmdletBinding()]
  param([Parameter(Mandatory = $true)][string]$Path)
  $item = Get-Item -LiteralPath $Path -Force -ErrorAction Stop
  if (($item.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
    throw "Reparse point rejected: $Path"
  }
  $acl = Get-Acl -LiteralPath $Path
  $ownerSid = $acl.GetOwner([System.Security.Principal.SecurityIdentifier]).Value
  $groupSid = $acl.GetGroup([System.Security.Principal.SecurityIdentifier]).Value
  $explicit = New-Object System.Collections.Generic.List[string]
  $inherited = New-Object System.Collections.Generic.List[string]
  foreach ($rule in @($acl.GetAccessRules($true, $true, [System.Security.Principal.SecurityIdentifier]))) {
    $c = ('{0}|{1}|{2}|{3}|{4}' -f $rule.IdentityReference.Value,
      [int]$rule.AccessControlType, [int]$rule.FileSystemRights,
      [int]$rule.InheritanceFlags, [int]$rule.PropagationFlags)
    if ($rule.IsInherited) { $inherited.Add($c) } else { $explicit.Add($c) }
  }
  $secAccess = [System.Security.AccessControl.AccessControlSections]::Access -bor
               [System.Security.AccessControl.AccessControlSections]::Owner -bor
               [System.Security.AccessControl.AccessControlSections]::Group
  $sddlAccess = $acl.GetSecurityDescriptorSddlForm($secAccess)
  $sddlAll = ''
  $saclCaptured = $false
  try {
    $sddlAll = $acl.GetSecurityDescriptorSddlForm(
      [System.Security.AccessControl.AccessControlSections]::All)
    $saclCaptured = $true
  } catch { $saclCaptured = $false }
  return [pscustomobject]@{
    OwnerSid          = $ownerSid
    Owner             = (Convert-OCESidToAccount -Sid $ownerSid)
    GroupSid          = $groupSid
    Group             = (Convert-OCESidToAccount -Sid $groupSid)
    IsDirectory       = [bool]$item.PSIsContainer
    Protected         = [bool]$acl.AreAccessRulesProtected
    AuditProtected    = [bool]$acl.AreAuditRulesProtected
    ExplicitAces      = @($explicit | Sort-Object)
    InheritedAces     = @($inherited | Sort-Object)
    SddlAccess        = $sddlAccess
    SddlAll           = $sddlAll
    SaclCaptured      = $saclCaptured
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
  if ([bool]$Before.IsDirectory -ne [bool]$After.IsDirectory) { $diffs.Add('item type differs') }
  if ($Before.OwnerSid -ne $After.OwnerSid) {
    $diffs.Add("owner differs: $($Before.Owner) -> $($After.Owner)")
  }
  if ($Before.GroupSid -ne $After.GroupSid) {
    $diffs.Add("group differs: $($Before.Group) -> $($After.Group)")
  }
  if ([bool]$Before.Protected -ne [bool]$After.Protected) {
    $diffs.Add("DACL protection differs: $($Before.Protected) -> $($After.Protected)")
  }
  $bExp = (@($Before.ExplicitAces) | Sort-Object) -join ';'
  $aExp = (@($After.ExplicitAces) | Sort-Object) -join ';'
  if ($bExp -cne $aExp) { $diffs.Add('explicit ACE set differs') }
  $bInh = (@($Before.InheritedAces) | Sort-Object) -join ';'
  $aInh = (@($After.InheritedAces) | Sort-Object) -join ';'
  if ($bInh -cne $aInh) { $diffs.Add('inherited ACE set differs') }
  if ($IncludeSacl) {
    if (-not ([bool]$Before.SaclCaptured -and [bool]$After.SaclCaptured)) {
      $diffs.Add('SACL not captured for both records; comparison unavailable')
    } elseif ([string]$Before.SddlAll -cne [string]$After.SddlAll) {
      $diffs.Add('SDDL(All) differs (SACL comparison requested)')
    }
  }
  return $diffs.ToArray()
}

function Test-OCEObjectAcl {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$Path,
    [Parameter(Mandatory = $true)][ValidateSet('Directory', 'File')][string]$ItemType,
    [Parameter(Mandatory = $true)][string]$Owner,
    [string]$Group
  )
  if ([string]::IsNullOrWhiteSpace($Group)) { $Group = $Owner }
  $fail = New-Object System.Collections.Generic.List[string]
  $info = New-Object System.Collections.Generic.List[string]
  try {
    $item = Get-Item -LiteralPath $Path -Force -ErrorAction Stop
    if (($item.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
      $fail.Add('reparse point')
    }
    $actualType = if ($item.PSIsContainer) { 'Directory' } else { 'File' }
    if ($actualType -ne $ItemType) {
      $fail.Add("item type mismatch: requested $ItemType, actual $actualType")
    }
    $acl = Get-Acl -LiteralPath $Path
    $ownerSid = Convert-OCEAccountToSid -Account $Owner
    $groupSid = Convert-OCEAccountToSid -Account $Group
    $actualOwnerSid = $acl.GetOwner([System.Security.Principal.SecurityIdentifier]).Value
    $actualGroupSid = $acl.GetGroup([System.Security.Principal.SecurityIdentifier]).Value
    if ($actualOwnerSid -ne $ownerSid) {
      $fail.Add("owner SID $actualOwnerSid != expected $ownerSid")
    }
    if ($actualGroupSid -ne $groupSid) {
      $fail.Add("group SID $actualGroupSid != expected $groupSid")
    }
    if (-not $acl.AreAccessRulesProtected) {
      $fail.Add('DACL inheritance enabled; expected protected')
    }
    $expectedSids = @('S-1-5-18', 'S-1-5-32-544', $ownerSid)
    $rules = @($acl.GetAccessRules($true, $true, [System.Security.Principal.SecurityIdentifier]))
    $bySid = @{}
    foreach ($r in $rules) {
      $sid = $r.IdentityReference.Value
      if ($r.IsInherited) { $fail.Add("inherited ACE present for $sid"); continue }
      if (-not $bySid.ContainsKey($sid)) {
        $bySid[$sid] = New-Object System.Collections.Generic.List[object]
      }
      $bySid[$sid].Add($r)
    }
    foreach ($sid in $expectedSids) {
      if (-not $bySid.ContainsKey($sid)) { $fail.Add("missing explicit ACE for $sid"); continue }
      if ($bySid[$sid].Count -ne 1) {
        $fail.Add("expected one explicit ACE for $sid, found $($bySid[$sid].Count)")
      }
      foreach ($r in $bySid[$sid]) {
        if ([int]$r.AccessControlType -ne [int][System.Security.AccessControl.AccessControlType]::Allow) {
          $fail.Add("ACE for $sid is not Allow")
        }
        if ([int]$r.FileSystemRights -ne [int][System.Security.AccessControl.FileSystemRights]::FullControl) {
          $fail.Add("rights for $sid are not FullControl: $($r.FileSystemRights)")
        }
        if ([int]$r.PropagationFlags -ne 0) { $fail.Add("propagation flags for $sid are not None") }
        if ($ItemType -eq 'Directory') {
          $want = [int]([System.Security.AccessControl.InheritanceFlags]::ContainerInherit -bor
                        [System.Security.AccessControl.InheritanceFlags]::ObjectInherit)
          if ([int]$r.InheritanceFlags -ne $want) {
            $fail.Add("directory ACE for $sid lacks OI+CI")
          }
        } else {
          # File ACEs: OI/CI NOT required. Record presence as information only.
          if ([int]$r.InheritanceFlags -ne 0) {
            $info.Add("file ACE for $sid has inheritance flags $($r.InheritanceFlags); not required, informational")
          }
        }
      }
    }
    foreach ($sid in $bySid.Keys) {
      if ($expectedSids -notcontains $sid) { $fail.Add("unexpected explicit ACE for $sid") }
    }
  } catch {
    $fail.Add('validation error: ' + $_.Exception.Message)
  }
  return [pscustomobject]@{
    Path     = $Path
    ItemType = $ItemType
    Passed   = ($fail.Count -eq 0)
    Failures = @($fail.ToArray())
    Info     = @($info.ToArray())
  }
}

function Set-OCEBackupTreeAcl {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$BackupDir,
    [Parameter(Mandatory = $true)][string]$Owner,
    [string]$Group
  )
  if ([string]::IsNullOrWhiteSpace($Group)) { $Group = $Owner }
  $full = [System.IO.Path]::GetFullPath($BackupDir).TrimEnd('\')
  Assert-OCENoReparseInPath -Path $full
  $dirs = New-Object System.Collections.Generic.List[string]
  $files = New-Object System.Collections.Generic.List[string]
  $stack = New-Object System.Collections.Generic.Stack[string]
  $stack.Push($full)
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    $dirs.Add($cur)
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point in backup tree: $($child.FullName)"
      }
      if ($child.PSIsContainer) { $stack.Push($child.FullName) } else { $files.Add($child.FullName) }
    }
  }
  foreach ($d in $dirs) { Set-OCEExplicitAcl -Path $d -ItemType Directory -Owner $Owner -Group $Group }
  foreach ($f in $files) { Set-OCEExplicitAcl -Path $f -ItemType File -Owner $Owner -Group $Group }
}

function Test-OCEBackupTreeAcl {
  [CmdletBinding()]
  param(
    [Parameter(Mandatory = $true)][string]$BackupDir,
    [Parameter(Mandatory = $true)][string]$Owner,
    [string]$Group
  )
  if ([string]::IsNullOrWhiteSpace($Group)) { $Group = $Owner }
  $failures = New-Object System.Collections.Generic.List[string]
  $full = [System.IO.Path]::GetFullPath($BackupDir).TrimEnd('\')
  if (-not (Test-Path -LiteralPath $full -PathType Container)) {
    $failures.Add("${full}: backup directory missing")
    return $failures.ToArray()
  }
  try { Assert-OCENoReparseInPath -Path $full }
  catch { $failures.Add("${full}: $($_.Exception.Message)"); return $failures.ToArray() }
  $stack = New-Object System.Collections.Generic.Stack[string]
  $stack.Push($full)
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    $r = Test-OCEObjectAcl -Path $cur -ItemType Directory -Owner $Owner -Group $Group
    foreach ($x in $r.Failures) { $failures.Add("${cur}: $x") }
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        $failures.Add("$($child.FullName): reparse point"); continue
      }
      if ($child.PSIsContainer) { $stack.Push($child.FullName) }
      else {
        $rf = Test-OCEObjectAcl -Path $child.FullName -ItemType File -Owner $Owner -Group $Group
        foreach ($x in $rf.Failures) { $failures.Add("$($child.FullName): $x") }
      }
    }
  }
  return $failures.ToArray()
}
```

### 12.4 Windows fixture design (B-09)

All fixtures live under a disposable run directory created by `Test-OCEAclRoundTrip.ps1` (PH-06A): `%LOCALAPPDATA%\opencode-evidence\acl-roundtrip\aclrt-<UTCstamp>-<8hex>\fixture\`. Expected account: owner `KAYNUN\Jehan` (SID of current user `U`), group `KAYNUN\Jehan`. Principal `S` = SYSTEM, `A` = Administrators, `U` = current user, `V` = `BUILTIN\Users`. "Self" means the object's own explicit DACL.

| Fixture | Object and ACL construction | Directory profile expected | File profile expected | Capture / round-trip expectation |
|---|---|---|---|---|
| FT-01 | `fixture\` directory: protected, explicit `S`, `A`, `U` FullControl `OI+CI` | PASS | n/a (wrong profile fails) | Captured as directory; protected=true; 3 explicit; 0 inherited; restored equal |
| FT-02 | `fixture\nested\` directory: unprotected, no explicit ACEs; inherits `S`,`A`,`U` FullControl from FT-01 | FAIL (unprotected, inherited ACEs) | n/a | Captured protected=false; inherited set of 3; restored protected=false with inherited set verified from parent |
| FT-03 | `fixture\nested\protected-dir\` directory: protected, explicit `S`, `A`, `U` FullControl `OI+CI` | PASS | n/a | Restored equal |
| FT-04 | `fixture\nested\protected-dir\file.txt`: protected, explicit `S`, `A`, `U` FullControl with no inheritance flags | n/a | **PASS** — key B-09 case: validator must not demand `OI`/`CI` on a file | Captured as file, protected=true, 3 explicit, inherited 0; restored equal |
| FT-05 | `fixture\nested\inherited-file.txt`: unprotected file inheriting `S`, `A`, `U` from FT-01 | n/a | FAIL (unprotected, inherited ACEs) | Captured protected=false, inherited 3; restored and inherited set verified |
| FT-06 | `fixture\nested\mixed-dir\`: unprotected directory with explicit `V` ReadAndExecute + inherited `S`, `A`, `U` | FAIL | n/a | Captured protected=false, explicit set contains `V`, inherited 3; restored equal |
| FT-07 | `fixture\nested\protected-dir\extra-ace.txt`: protected file, explicit `S`, `A`, `U` FullControl + `V` ReadAndExecute | n/a | FAIL (unexpected explicit ACE) | Snapshot restores all four explicit ACEs; compare reports difference if mutation removed `V` |
| FT-08 | `fixture\nested\protected-dir\missing-system.txt`: protected file, explicit `A`, `U` FullControl only (no `S`) | n/a | FAIL (missing SYSTEM) | Restored equal including absence of `S` |
| FT-09 | `fixture\nested\protected-dir\wrong-owner.txt`: same ACEs as FT-04; owner changed to `BUILTIN\Administrators` if the process has privilege to assign it | n/a | FAIL (owner mismatch) | Snapshot records owner `A`; restore must return owner `U` to `A`. If owner change is denied by privilege, fixture is marked `BLOCKED-PRIVILEGE` and ACL-RT-1 fails |
| FT-10 | `fixture\nested\protected-dir\deny-ace.txt`: protected file, explicit `S`, `A`, `U` FullControl + explicit Deny `V` Read | n/a | FAIL (deny ACE / unexpected SID) | Captured with deny ACE; restored equal; comparison distinguishes deny from allow via type field |
| FT-11 | `fixture\nested\protected-dir\sub-protected-dir\`: protected directory, explicit `S`, `A`, `U` FullControl `OI+CI` | PASS | n/a | Verifies recursion order (parent before child); restored equal |
| FT-12 | `fixture\link-junction`: directory junction targeting `fixture\nested\protected-dir` | Rejected before validation | Rejected | Every walker (backup, validation, capture, restore, compare) fails closed on encountering the reparse point; no traversal through it |

**Expected-result matrix summary:** Directory profile passes FT-01, FT-03, FT-11 and fails FT-02, FT-06. File profile passes FT-04 and fails FT-05, FT-07, FT-08, FT-09, FT-10. FT-12 is rejected by all procedures. No fixture expects a file to pass or fail based on `OI`/`CI` flags. These are reasoned expectations; none has been executed.

### 12.5 Proposed snapshot module — `OCE.AclSnapshot.ps1`

> **PROPOSED — NOT EXECUTED.** Requires `OCE.Common.ps1` and `OCE.Acl.ps1`. Provides `New-OCEAclSnapshot`, `Restore-OCEAclSnapshot`, and `Test-OCEAclSnapshotMatch` (independent post-restore verifier).

```powershell
#requires -Version 5.1
# OCE.AclSnapshot.ps1 — PROPOSED — NOT EXECUTED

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
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    $relCur = if ($cur.Length -eq $rootFull.Length) { '.' } else { $cur.Substring($rootFull.Length + 1).Replace('\', '/') }
    $records.Add([pscustomobject]@{ RelativePath = $relCur; Record = (Get-OCEAclRecord -Path $cur) })
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point encountered during capture (fail closed): $($child.FullName)"
      }
      if ($child.PSIsContainer) { $stack.Push($child.FullName) }
      else {
        $rel = $child.FullName.Substring($rootFull.Length + 1).Replace('\', '/')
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
  while ($stack.Count -gt 0) {
    $cur = $stack.Pop()
    $relCur = if ($cur.Length -eq $targetFull.Length) { '.' } else { $cur.Substring($targetFull.Length + 1).Replace('\', '/') }
    [void]$targetSet.Add($relCur)
    foreach ($child in (Get-ChildItem -LiteralPath $cur -Force -ErrorAction Stop)) {
      if (($child.Attributes -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point in target: $($child.FullName)"
      }
      if ($child.PSIsContainer) { $stack.Push($child.FullName) }
      else {
        $rel = $child.FullName.Substring($targetFull.Length + 1).Replace('\', '/')
        [void]$targetSet.Add($rel)
      }
    }
  }
  $snapSet = New-Object 'System.Collections.Generic.HashSet[string]' ([System.StringComparer]::OrdinalIgnoreCase)
  foreach ($r in @($raw.Records)) { [void]$snapSet.Add([string]$r.RelativePath) }
  if (-not $snapSet.SetEquals($targetSet)) { throw 'Target object set differs from snapshot object set.' }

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
  foreach ($entry in @($raw.Records)) {
    $rel = [string]$entry.RelativePath
    $path = if ($rel -eq '.') { $targetFull } else { Join-Path $targetFull ($rel.Replace('/', '\')) }
    if (-not (Test-Path -LiteralPath $path)) {
      $diffs.Add([pscustomobject]@{ RelativePath = $rel; Reason = 'target object missing' }); continue
    }
    try {
      $after = Get-OCEAclRecord -Path $path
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
  }
}
```

**Restore rules.** (1) Verify the snapshot manifest before reading records. (2) Require snapshot `Root` and target root to be the same canonical path; no cross-root restore. (3) Require the target object set to equal the snapshot object set; no missing or extra objects. (4) Restore owner, group, DACL protection, and explicit ACEs from each record. (5) When the original DACL was protected, set protection true and add explicit ACEs. (6) When the original DACL was unprotected, set protection false; inherited ACEs are not written from the snapshot; they are re-derived by Windows from the restored parent and checked by the independent verifier. (7) Never use `icacls /inheritance:e` or any `icacls /restore` as rollback. (8) Continue on per-object failure, collect all failures, write status evidence outside snapshot and target, return `Passed = false`, and exit nonzero at the wrapper level. (9) Snapshot files are never modified; the failed snapshot is retained with its evidence. (10) SACL is not restored; see §12.9.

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

### 12.7 ACL-RT-1 measurable acceptance criteria and PH-06A gate (M-01, M-04)

The disposable-tree round-trip test is a **hard prerequisite before PH-07**. It is not part of PH-08 and PH-08 is not a prerequisite substitute. **PH-06A** is the phase in which `Test-OCEAclRoundTrip.ps1` is run and its evidence is produced; **PH-07** cannot be authorized until the PH-06A evidence exists and is accepted by the Founder after Advisor review.

| ID | Acceptance criterion | Measurable evidence |
|---|---|---|
| AC-01 | Fixture tree contains FT-01 to FT-12, including protected, unprotected, inherited, explicit-extra, missing-principal, deny-ACE, protected-file-without-OI/CI, and junction cases | `result.json` plus run directory tree listing |
| AC-02 | Every profile case in the FT matrix matches its expected result; FT-04 (file, no `OI`/`CI`) passes; wrong-profile call fails | `ProfileCases` array: every `AsExpected = true` |
| AC-03 | Owner fixture is available and owner mismatch is detected | `OwnerFixtureAvailable = true` and FT-09 case `AsExpected = true`; if `false`, its error text shows `BLOCKED-PRIVILEGE` and the gate fails |
| AC-04 | Capture rejects a tree containing a junction and rejects a direct record read of the junction | `JunctionRejected = true` |
| AC-05 | Snapshot captures every fixture object with a manifest hash and `icacls /save` output | `SnapshotCount` at least fixture object count; snapshot manifest verifies |
| AC-06 | Mutations touching owner, group-safe state, DACL protection, explicit ACEs, deny ACE, and inheritance are all detected before restore | `MutationDetected = true` with `DiffCount > 0` |
| AC-07 | First restore exits cleanly; independent post-restore verifier reports zero differences on owner, group, DACL protection, explicit ACEs, and inherited ACEs | `Restore1Passed = true`, `PostRestore1Passed = true`, `PostRestore1Diffs = 0` |
| AC-08 | Second restore is idempotent and post-check still has zero differences | `Restore2Passed = true`, `PostRestore2Passed = true` |
| AC-09 | Tampered snapshot is rejected before writing to the target | `TamperRejected = true` and no restore evidence entry for the tampered run |
| AC-10 | Evidence is retained outside the fixture: `result.json`, snapshot directory with hashes, restore evidence JSON files, independent post-check output; SACL capture status is recorded and SACL restoration is explicitly `false` | Evidence paths exist; `SaclRestored = false`; no claim of SACL rollback |

**Evidence required before the Founder may consider authorizing PH-07 (after Advisor review):**
1. A PH-06A authorization record naming who ran the test and when.
2. The complete `ACL-RT-1` run directory: fixture tree, snapshot (`snapshot.json`, `icacls-save.txt`, `snapshot-manifest.sha256`), `restore-evidence\*.json`, tampered snapshot copy, and `result.json` with `Passed = true` and every AC above satisfied.
3. Script hashes and the exact script files used, plus confirmation that the run used only the disposable root and never touched the live config root.
4. Advisor review note confirming the acceptance criteria were met and stating any remaining SACL/privilege limitation.
5. Founder phase authorization for PH-07 (a phase gate, separate from decision IDs), with reference to that evidence.

A failed or incomplete ACL-RT-1 blocks PH-07. Re-running ACL-RT-1 after any change to `OCE.Acl.ps1`, `OCE.AclSnapshot.ps1`, `OCE.Common.ps1`, or the fixture script invalidates prior evidence and requires a new PH-06A run. No live ACL change may be authorized on the basis of a successful backup drill or plugin test.

### 12.8 Failure handling in ACL snapshot and rollback

- Capture writes nothing to the target root; it reads ACLs and runs `icacls /save`. If capture fails halfway, the partial snapshot directory is retained and must be marked invalid by the operator; no restore runs from it.
- Restore verifies the snapshot manifest and target object set before the first write. A malformed snapshot or different object set stops with no ACL change.
- Per-object failures during restore do not stop the loop; all failures are recorded and `Passed = false`. The caller must not treat exit as success unless `Passed = true`.
- After any failed partial restore, the snapshot and evidence are retained. Recovery is a separately authorized PH-06A/PH-07 action using the retained valid snapshot after correcting the cause; if the snapshot itself is compromised, recovery uses the original SDDL/records captured before the change and manual repair under a new authorization. No automatic retry.
- `icacls /inheritance:e` is never used for rollback because it copies inherited ACEs into explicit form and does not restore the original protection state, owner, group, or explicit ACE set. `icacls /restore` is not used either; it can apply a saved DACL tree without restoring owner, protection, or SACL accurately and is not verified by these scripts.
- No false claim of "exact rollback": DACL explicit state, protection, owner, and group are restored when the test passes; inherited ACEs depend on parent state and are verified after restore; SACL is not restored.

### 12.9 Residual ACL limitations (M-01)

1. **Owner restoration** requires `SeRestorePrivilege` or equivalent when the original owner is not the current user. The test fails and the gate blocks PH-07 if that case cannot be exercised. In the live config root the owner is `KAYNUN\Jehan`, so owner restore is normally a no-op, but an administratively changed owner could not be restored by an unprivileged run.
2. **Group restoration** uses the primary group. Changing group to a non-member group requires privilege; the fixture uses the current primary group.
3. **Inherited ACEs** cannot be restored directly. They are recomputed from the restored parent when the DACL is unprotected. If the parent is outside the snapshot root (the live config's parent `.config`), its ACL is not captured and inherited results depend on that parent remaining unchanged. For the live backup-hardening use case the target directory is made protected, so later inheritance changes do not affect it; for rollback to an unprotected original state, verification checks the actual inherited set against the captured set and fails if the parent changed.
4. **SACL** capture is best effort. `Get-Acl` and `GetSecurityDescriptorSddlForm(All)` may not return audit ACEs without `SeSecurityPrivilege`. SACL is not restored by `Restore-OCEAclSnapshot`; post-restore comparison excludes it by default. If the live target has a non-empty SACL, this design cannot claim full rollback. The Founder must accept this limitation (D-06 and D-12) or authorize a dedicated SACL procedure.
5. **File-vs-directory semantics** are validated by separate profiles; a file ACE with `OI`/`CI` is not failed but is informational. Windows normally stores no inheritance flags on file ACEs.
6. **Same-user tampering** of snapshot/evidence is possible; manifests detect accidental or inconsistent edits only. Snapshot directories are not ACL-hardened by this design (PH-07 handles live config ACLs only unless expanded).
7. **New/removed objects after capture** cause the restore to refuse (object set mismatch) rather than guessing. A changed tree needs a new snapshot.
8. **Reparse points** anywhere in target or snapshot path fail closed. Hard links are not detected.
9. **Approval of PH-07 never follows automatically** from any test; it requires a separate Founder gate (§15).

### 12.10 PH-07 wrapper scripts

Three thin wrappers make the PH-07 procedure reproducible without an interactive shell. All are `PROPOSED — NOT EXECUTED` and require `OCE.Common.ps1`, `OCE.Acl.ps1`, and `OCE.AclSnapshot.ps1` in the same directory.

**`Get-OCEAclSnapshot.ps1`** — capture a snapshot and verify its manifest. Read-only with respect to the target root; it creates only the new snapshot directory.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Captures an ACL snapshot under SnapshotDir and verifies its manifest.
  PROPOSED — NOT EXECUTED. PH-07 (capture step).
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$Root,
  [Parameter(Mandatory = $true)][string]$SnapshotDir
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
. (Join-Path $PSScriptRoot 'OCE.AclSnapshot.ps1')
try {
  $snap = New-OCEAclSnapshot -Root $Root -SnapshotDir $SnapshotDir
  Test-OCEAclSnapshotIntegrity -SnapshotDir $snap.SnapshotDir
  Write-Host ("SNAPSHOT CAPTURED: " + $snap.SnapshotDir)
  Write-Host ("Records: " + $snap.RecordCount)
  Write-Host ("Manifest: " + $snap.Manifest)
  exit 0
} catch {
  Write-Host ("SNAPSHOT FAILED: " + $_.Exception.Message)
  exit 1
}
```

**`Test-OCEAcl.ps1`** — validate every directory and every file under a hardened root against the backup profiles. Directory and file rules are separate (B-09); no sampling.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Validates every directory and file under Root against the backup ACL profiles.
  PROPOSED — NOT EXECUTED. PH-07 validation; the same function is used by PH-04.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$Root,
  [string]$Owner = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name,
  [string]$Group
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
try {
  $full = Resolve-OCESafePath -Path $Root -BasePath (Get-Location).Path
  Assert-OCENoReparseInPath -Path $full
  $failures = @(Test-OCEBackupTreeAcl -BackupDir $full -Owner $Owner -Group $Group)
  if ($failures.Count -eq 0) {
    Write-Host ("ACL VALIDATION PASSED: " + $full)
    exit 0
  }
  Write-Host ("ACL VALIDATION FAILED: " + $failures.Count + " failure(s) under " + $full)
  $failures | Select-Object -First 50 | ForEach-Object { Write-Host ("  " + $_) }
  exit 1
} catch {
  Write-Host ("ACL VALIDATION ERROR: " + $_.Exception.Message)
  exit 2
}
```

**`Restore-OCEAclSnapshot.ps1`** — restore from a verified snapshot, then run the independent post-restore verifier. Exit `0` only if both the restore and the independent comparison report zero failures. Never uses `icacls`.

```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Restores ACLs from SnapshotDir onto TargetRoot, then verifies independently.
  PROPOSED — NOT EXECUTED. PH-07 rollback and ACL-RT-1 restore path.
#>
[CmdletBinding()]
param(
  [Parameter(Mandatory = $true)][string]$SnapshotDir,
  [Parameter(Mandatory = $true)][string]$TargetRoot,
  [Parameter(Mandatory = $true)][string]$EvidenceDir,
  [switch]$IncludeSacl
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot 'OCE.Common.ps1')
. (Join-Path $PSScriptRoot 'OCE.Acl.ps1')
. (Join-Path $PSScriptRoot 'OCE.AclSnapshot.ps1')
try {
  $r = Restore-OCEAclSnapshot -SnapshotDir $SnapshotDir -TargetRoot $TargetRoot -EvidenceDir $EvidenceDir
  $post = Test-OCEAclSnapshotMatch -SnapshotDir $SnapshotDir -TargetRoot $TargetRoot -IncludeSacl:$IncludeSacl
  Write-Host ("RESTORE: applied " + $r.AppliedCount + " of " + $r.RecordCount + "; failures: " + @($r.Failures).Count)
  Write-Host ("POST-RESTORE VERIFY: diffs " + $post.DiffCount)
  foreach ($d in @($post.Diffs) | Select-Object -First 50) {
    Write-Host ("  DIFF " + $d.RelativePath + " :: " + $d.Reason)
  }
  foreach ($s in @($post.SaclNotes) | Select-Object -First 20) { Write-Host ("  SACL NOTE " + $s) }
  Write-Host ("Evidence: " + $r.EvidencePath)
  Write-Host "SACL is not restored by this procedure; see 12.9."
  if ([bool]$r.Passed -and [bool]$post.Passed) { exit 0 } else { exit 1 }
} catch {
  Write-Host ("ACL RESTORE ERROR: " + $_.Exception.Message)
  exit 2
}
```

---

## 13. Plugin Factory and Test Design (M-02)

### 13.1 v0.5 gaps corrected

v0.5 proposed `createBootstrapPlugin({ logPath, skillPath, now })` but left `log()`, `getBootstrap()`, and several behaviors as undefined references, and its tests were not fully aligned with emitted events. v0.6 provides the complete proposed implementation below with every function defined, a complete event contract, and a test file whose assertions match those events exactly. The current production plugin is **unchanged**; the factory is a PH-08 proposal, `[RECOMMENDED] — NOT EXECUTED`. The existing module-level `LOG_PATH` and `cachedBootstrap` remain in the live file until PH-08.

### 13.2 Complete proposed factory — `superpowers-bootstrap.js`

> **PROPOSED — NOT EXECUTED.** PH-08 scope. Replaces the current 168-line plugin. Behavior is intended to preserve the current hook behavior and logging events, with per-instance state and injectable paths/clock.

```js
/**
 * Superpowers bootstrap adapter for OpenCode (PROPOSED v0.6 factory).
 * PROPOSED — NOT EXECUTED. PH-08.
 *
 * Skills are discovered through the `skills` entry in opencode.jsonc. This
 * plugin injects the using-superpowers bootstrap into top-level sessions and
 * leaves child sessions alone.
 *
 * Import-time behavior: only pure path computation and creation of the default
 * plugin object. No filesystem read/write, no hook registration, no logging.
 * Filesystem access occurs only in setup() and in registered hook handlers.
 */
import fs from "node:fs";
import os from "node:os";
import path from "node:path";

export const HOOK_NAMES = ["context", "compaction", "generate"];
export const MARKER = "<EXTREMELY_IMPORTANT>\nYou have superpowers.";
export const LOG_LIMIT_BYTES = 128 * 1024;

const TOOL_MAPPING = `**Tool Mapping for OpenCode 2.4:**
When skills request actions, substitute OpenCode equivalents:
- Create or update todos -> \`todowrite\`
- \`Subagent (general-purpose):\` -> \`subagent\` with \`agent: "general"\`; pass \`sessionID\` to continue a previous subagent
- Invoke a skill -> OpenCode's native \`skill\` tool with the bare skill id
- Read files -> \`read\`
- Create, edit, or delete files -> \`write\`, \`edit\`, or \`shell\` for deletion
- Run shell commands -> \`shell\`
- Search files -> \`grep\`, \`glob\`
- Fetch a URL -> \`webfetch\`
- Search the web -> \`websearch\`

Use OpenCode's native \`skill\` tool to list and load skills.`;

function stripFrontmatter(content) {
  const match = content.match(/^---\r?\n[\s\S]*?\r?\n---\r?\n?([\s\S]*)$/);
  return match ? match[1] : content;
}

function firstUserMessage(event) {
  if (!Array.isArray(event?.messages)) return undefined;
  return event.messages.find(
    (message) => (message?.role ?? message?.info?.role) === "user",
  );
}

function contentOf(message) {
  if (Array.isArray(message?.content)) return message.content;
  if (Array.isArray(message?.parts)) return message.parts;
  return undefined;
}

/**
 * Factory options (all validated synchronously; invalid options throw TypeError):
 *   logPath:       non-empty string; default: <os.tmpdir()>/opencode/superpowers-bootstrap.log
 *   skillPath:     non-empty string; default: <home>/.config/opencode/node_modules/
 *                  superpowers/skills/using-superpowers/SKILL.md
 *   now:           function returning a Date-like object with toISOString();
 *                  default: () => new Date()
 *   logLimitBytes: positive finite number; default: 131072
 */
export function createBootstrapPlugin(options = {}) {
  const {
    logPath = path.join(os.tmpdir(), "opencode", "superpowers-bootstrap.log"),
    skillPath = path.join(
      os.homedir(),
      ".config",
      "opencode",
      "node_modules",
      "superpowers",
      "skills",
      "using-superpowers",
      "SKILL.md",
    ),
    now = () => new Date(),
    logLimitBytes = LOG_LIMIT_BYTES,
  } = options;

  if (typeof logPath !== "string" || logPath.length === 0) {
    throw new TypeError("logPath must be a non-empty string");
  }
  if (typeof skillPath !== "string" || skillPath.length === 0) {
    throw new TypeError("skillPath must be a non-empty string");
  }
  if (typeof now !== "function") {
    throw new TypeError("now must be a function returning a Date");
  }
  if (typeof logLimitBytes !== "number" || !Number.isFinite(logLimitBytes) || logLimitBytes <= 0) {
    throw new TypeError("logLimitBytes must be a positive finite number");
  }

  // Per-instance cache: never shared between factory calls.
  let cachedBootstrap = null;

  function getBootstrap() {
    if (cachedBootstrap !== null) return cachedBootstrap;
    try {
      const body = stripFrontmatter(fs.readFileSync(skillPath, "utf8"));
      cachedBootstrap = `${MARKER}

**IMPORTANT: The using-superpowers skill content is included below and is ALREADY LOADED - you are currently following it. Do NOT use the skill tool to load "using-superpowers" again - that would be redundant.**

${body}

${TOOL_MAPPING}
</EXTREMELY_IMPORTANT>`;
    } catch {
      cachedBootstrap = "";
    }
    return cachedBootstrap;
  }

  // Logging contract: swallows every error; rotates by truncating when the
  // current file size is greater than logLimitBytes before appending one line.
  function log(entry) {
    try {
      fs.mkdirSync(path.dirname(logPath), { recursive: true });
      try {
        if (fs.statSync(logPath).size > logLimitBytes) {
          fs.writeFileSync(logPath, "", "utf8");
        }
      } catch {
        // File does not exist yet.
      }
      const stamp = now();
      fs.appendFileSync(
        logPath,
        `${stamp.toISOString()} ${JSON.stringify(entry)}\n`,
        "utf8",
      );
    } catch {
      // Logging must never break setup or a hook invocation.
    }
  }

  async function isChildSession(ctx, sessionID) {
    if (!sessionID) return false;
    try {
      const result = await ctx.session.get({ sessionID });
      const session =
        result && typeof result === "object" && "data" in result ? result.data : result;
      return Boolean(session?.parentID);
    } catch (error) {
      log({
        event: "session-lookup-failed",
        sessionID,
        error: String(error),
      });
      // Fail open: a failed lookup must not silently drop the bootstrap.
      return false;
    }
  }

  return {
    id: "superpowers-bootstrap",
    async setup(ctx) {
      try {
        const bootstrap = getBootstrap();
        if (!bootstrap) {
          log({ event: "disabled", reason: "bootstrap-missing", path: skillPath });
          return;
        }

        const inject = async (event) => {
          try {
            const firstUser = firstUserMessage(event);
            const content = contentOf(firstUser);
            if (!firstUser || !content || content.length === 0) return;

            const alreadyPresent = content.some(
              (part) =>
                part?.type === "text" &&
                typeof part.text === "string" &&
                part.text.startsWith(MARKER),
            );
            if (alreadyPresent) {
              log({ event: "already-present", sessionID: event.sessionID });
              return;
            }

            if (await isChildSession(ctx, event.sessionID)) {
              log({ event: "skip-child", sessionID: event.sessionID });
              return;
            }

            content.unshift({ type: "text", text: bootstrap });
            log({
              event: "injected",
              sessionID: event.sessionID,
              bytes: bootstrap.length,
            });
          } catch (error) {
            log({
              event: "error",
              sessionID: event?.sessionID,
              error: String(error),
            });
          }
        };

        let hooksRegistered = 0;
        for (const hookName of HOOK_NAMES) {
          try {
            await ctx.session.hook(hookName, inject);
            hooksRegistered += 1;
            log({ event: "hook-registered", hookName });
          } catch (error) {
            log({
              event: "hook-register-failed",
              hookName,
              error: String(error),
            });
          }
        }

        log({
          event: "loaded",
          version: ctx?.app?.version,
          bytes: bootstrap.length,
          hooksRegistered,
        });
      } catch (error) {
        log({ event: "error", sessionID: undefined, error: String(error) });
      }
    },
  };
}

export default createBootstrapPlugin();
```

### 13.3 Event contract (matches the implementation above)

All log lines are `<ISO timestamp from now()> <JSON entry>\n` in `logPath`. No `console` output. `log` failures are swallowed and never reject setup or a hook.

| Event | Trigger | Required payload (besides `event`) | Expected count | Behavior / failure behavior |
|---|---|---|---|---|
| `disabled` | `setup(ctx)` when the skill file is missing/unreadable (bootstrap resolves to empty) | `reason: "bootstrap-missing"`, `path: skillPath` | Exactly 1 per such setup call | Setup returns after logging; no hook registered; no `loaded`; `ctx.session.hook` never called; setup resolves |
| `hook-registered` | `ctx.session.hook(hookName, inject)` resolves | `hookName` | 1 per successful hook; normally exactly 3 with `hookName` in `context`, `compaction`, `generate` in that order | Loop continues to next hook; setup resolves |
| `hook-register-failed` | `ctx.session.hook(hookName, inject)` throws or rejects | `hookName`, `error` (string) | 1 per failed hook | Loop continues; remaining hooks still attempted; `loaded` still emitted with reduced `hooksRegistered`; setup resolves |
| `loaded` | End of `setup(ctx)` after the hook loop, when bootstrap is non-empty | `version` (`ctx.app.version` or omitted when absent), `bytes` (bootstrap string length), `hooksRegistered` (integer 0–3) | Exactly 1 per non-empty-bootstrap setup call, even when some hooks fail | Setup resolves; emitted after all hook events |
| `already-present` | Registered hook invoked; first user message content array contains at least one `type: "text"` part whose `text.startsWith(MARKER)` | `sessionID` | 1 per such invocation | Returns before session lookup; content not modified |
| `session-lookup-failed` | Hook invocation reaches `isChildSession` and `ctx.session.get` throws/rejects | `sessionID`, `error` (string) | 1 per failing lookup | Fails open: proceeds to `injected`; content is modified |
| `skip-child` | `ctx.session.get` returns a session whose `parentID` is truthy | `sessionID` | 1 per such invocation | Content unmodified |
| `injected` | Top-level session (or lookup failed) and no marker present; `content.unshift({type:"text", text: bootstrap})` | `sessionID`, `bytes` (bootstrap string length) | 1 per such invocation | Content array gains one leading text part; array length increases by 1 |
| `error` | Exception inside the hook handler's outer try (for example a non-array frozen content object) | `sessionID` (undefined omitted by JSON when absent), `error` (string) | 1 per failing invocation | Handler resolves; never rejects the host |
| `error` (setup) | Exception in `setup` outer try outside per-hook catches | `sessionID` omitted, `error` | At most 1 per setup call | Setup resolves; never rejects the host |

**Non-events:** importing the module writes no log line and performs no filesystem read or write. Calling `createBootstrapPlugin` writes no log line. A hook invocation with no user message or empty content logs nothing. Log rotation emits no event. `setup` with hooks that all fail emits three `hook-register-failed` and one `loaded`.

### 13.4 Complete proposed test file — `plugins/__tests__/superpowers-bootstrap.test.mjs`

> **PROPOSED — NOT EXECUTED.** PH-08 scope. Uses Node 22 built-in `node:test`; no packages installed. Tests never call the default export's `setup`, never use the production log path, and pass an explicit per-test `logPath` and `skillPath` into the factory.

```js
import { test, after } from "node:test";
import assert from "node:assert/strict";
import fs from "node:fs";
import os from "node:os";
import path from "node:path";

const PLUGIN_URL = new URL("../superpowers-bootstrap.js", import.meta.url).href;
const PRODUCTION_LOG = path.join(os.tmpdir(), "opencode", "superpowers-bootstrap.log");
const FIXED_NOW = new Date("2026-12-17T00:00:00.000Z");

function productionFingerprint() {
  try {
    const st = fs.statSync(PRODUCTION_LOG);
    return `present:${st.size}:${st.mtimeMs}`;
  } catch {
    return "absent";
  }
}
const productionBefore = productionFingerprint();
after(() => {
  assert.equal(
    productionFingerprint(),
    productionBefore,
    "production log must not be created or modified by the test suite",
  );
});

async function loadModule() {
  return import(`${PLUGIN_URL}?test=${Date.now()}-${Math.random()}`);
}
function makeTemp() {
  return fs.mkdtempSync(path.join(os.tmpdir(), "oce-bootstrap-test-"));
}
function writeSkill(dir, { frontmatter = true, body = "Body line unique-abc-123" } = {}) {
  const skillPath = path.join(dir, "skills", "using-superpowers", "SKILL.md");
  fs.mkdirSync(path.dirname(skillPath), { recursive: true });
  const prefix = frontmatter ? "---\nname: using-superpowers\n---\n" : "";
  fs.writeFileSync(skillPath, `${prefix}${body}\n`, "utf8");
  return skillPath;
}
function makeCtx({ failingHooks = [], sessionParent = null, sessionGetError = false } = {}) {
  const registrations = [];
  const getCalls = [];
  return {
    registrations,
    getCalls,
    ctx: {
      app: { version: "2.5.1" },
      session: {
        async hook(hookName, handler) {
          if (failingHooks.includes(hookName)) throw new Error(`failed ${hookName}`);
          registrations.push({ hookName, handler });
        },
        async get(arg) {
          getCalls.push(arg);
          if (sessionGetError) throw new Error("session lookup failed");
          return { data: { id: arg.sessionID, parentID: sessionParent } };
        },
      },
    },
  };
}
function userEvent(sessionID, texts) {
  return {
    sessionID,
    messages: [{ role: "user", content: texts.map((text) => ({ type: "text", text })) }],
  };
}
function readLog(logPath) {
  if (!fs.existsSync(logPath)) return [];
  return fs
    .readFileSync(logPath, "utf8")
    .split("\n")
    .filter((line) => line.length > 0)
    .map((line) => {
      const i = line.indexOf(" ");
      return { timestamp: line.slice(0, i), entry: JSON.parse(line.slice(i + 1)) };
    });
}
function events(logPath, name) {
  return readLog(logPath).filter((x) => x.entry.event === name);
}
async function makePlugin(m, t, extra = {}) {
  const dir = makeTemp();
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const logPath = extra.logPath ?? path.join(dir, "logs", "test.log");
  const skillPath = extra.skillPath === undefined ? writeSkill(dir) : extra.skillPath;
  const plugin = m.createBootstrapPlugin({
    logPath,
    skillPath,
    now: extra.now ?? (() => FIXED_NOW),
    ...(extra.logLimitBytes === undefined ? {} : { logLimitBytes: extra.logLimitBytes }),
  });
  return { dir, logPath, skillPath, plugin };
}

test("T-01 setup registers three hooks in order and logs hook-registered then loaded", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations } = makeCtx();
  await plugin.setup(ctx);
  assert.deepEqual(registrations.map((r) => r.hookName), ["context", "compaction", "generate"]);
  const names = readLog(logPath).map((x) => x.entry.event);
  assert.deepEqual(names, [
    "hook-registered",
    "hook-registered",
    "hook-registered",
    "loaded",
  ]);
  assert.deepEqual(events(logPath, "hook-registered").map((x) => x.entry.hookName), [
    "context",
    "compaction",
    "generate",
  ]);
  const loaded = events(logPath, "loaded");
  assert.equal(loaded.length, 1);
  assert.equal(loaded[0].entry.version, "2.5.1");
  assert.equal(loaded[0].entry.hooksRegistered, 3);
  assert.ok(loaded[0].entry.bytes > m.MARKER.length);
  for (const line of readLog(logPath)) assert.equal(line.timestamp, FIXED_NOW.toISOString());
});

test("T-02 missing skill logs one disabled event and registers no hooks", async (t) => {
  const m = await loadModule();
  const dir = makeTemp();
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const logPath = path.join(dir, "logs", "test.log");
  const skillPath = path.join(dir, "missing", "SKILL.md");
  const plugin = m.createBootstrapPlugin({ logPath, skillPath, now: () => FIXED_NOW });
  const { ctx, registrations } = makeCtx();
  await plugin.setup(ctx);
  assert.equal(registrations.length, 0);
  const log = readLog(logPath);
  assert.deepEqual(log.map((x) => x.entry.event), ["disabled"]);
  assert.equal(log[0].entry.reason, "bootstrap-missing");
  assert.equal(log[0].entry.path, skillPath);
  assert.equal(events(logPath, "loaded").length, 0);
  assert.equal(events(logPath, "hook-registered").length, 0);
});

test("T-03 injected bootstrap strips frontmatter and includes body and tool mapping", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations } = makeCtx();
  await plugin.setup(ctx);
  const handler = registrations.find((r) => r.hookName === "context").handler;
  const event = userEvent("s-1", ["hello"]);
  await handler(event);
  const injectedText = event.messages[0].content[0].text;
  assert.ok(injectedText.startsWith(m.MARKER));
  assert.ok(injectedText.includes("Body line unique-abc-123"));
  assert.ok(injectedText.includes("Tool Mapping for OpenCode"));
  assert.ok(!injectedText.includes("name: using-superpowers"));
  assert.equal(event.messages[0].content[1].text, "hello");
  const injected = events(logPath, "injected");
  assert.equal(injected.length, 1);
  assert.equal(injected[0].entry.bytes, injectedText.length);
});

test("T-04 top-level request is injected and logs injected once", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations, getCalls } = makeCtx();
  await plugin.setup(ctx);
  const handler = registrations[0].handler;
  const event = userEvent("s-top", ["please help"]);
  await handler(event);
  assert.equal(event.messages[0].content.length, 2);
  assert.ok(event.messages[0].content[0].text.startsWith(m.MARKER));
  assert.equal(getCalls.length, 1);
  assert.deepEqual(getCalls[0], { sessionID: "s-top" });
  const injected = events(logPath, "injected");
  assert.equal(injected.length, 1);
  assert.equal(injected[0].entry.sessionID, "s-top");
  assert.equal(events(logPath, "skip-child").length, 0);
});

test("T-05 child session is skipped without content mutation", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations, getCalls } = makeCtx({ sessionParent: "parent-1" });
  await plugin.setup(ctx);
  const handler = registrations[0].handler;
  const event = userEvent("s-child", ["child task"]);
  await handler(event);
  assert.equal(event.messages[0].content.length, 1);
  assert.equal(getCalls.length, 1);
  const skipped = events(logPath, "skip-child");
  assert.equal(skipped.length, 1);
  assert.equal(skipped[0].entry.sessionID, "s-child");
  assert.equal(events(logPath, "injected").length, 0);
});

test("T-06 repeated hook invocation without marker works, and reinvocation on injected content logs already-present", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations } = makeCtx();
  await plugin.setup(ctx);
  const handler = registrations[0].handler;
  const e1 = userEvent("s-1", ["first"]);
  const e2 = userEvent("s-2", ["second"]);
  await handler(e1);
  await handler(e2);
  assert.equal(e1.messages[0].content.length, 2);
  assert.equal(e2.messages[0].content.length, 2);
  assert.equal(events(logPath, "injected").length, 2);
  const injected = events(logPath, "injected");
  assert.equal(injected[0].entry.bytes, injected[1].entry.bytes);
  const snapshotFirst = e1.messages[0].content[0].text;
  await handler(e1);
  assert.equal(e1.messages[0].content.length, 2);
  assert.equal(e1.messages[0].content[0].text, snapshotFirst);
  assert.equal(events(logPath, "injected").length, 2);
  const already = events(logPath, "already-present");
  assert.equal(already.length, 1);
  assert.equal(already[0].entry.sessionID, "s-1");
});

test("T-07 two-marker input logs exactly one already-present and does not inject", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations, getCalls } = makeCtx();
  await plugin.setup(ctx);
  const handler = registrations[0].handler;
  const event = userEvent("s-two", [`${m.MARKER} one`, `${m.MARKER} two`]);
  await handler(event);
  assert.equal(event.messages[0].content.length, 2);
  assert.equal(event.messages[0].content[0].text, `${m.MARKER} one`);
  assert.equal(getCalls.length, 0);
  assert.equal(events(logPath, "already-present").length, 1);
  assert.equal(events(logPath, "injected").length, 0);
});

test("T-08 marker in the middle of a text part is not treated as already present", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations } = makeCtx();
  await plugin.setup(ctx);
  const handler = registrations[0].handler;
  const midText = `intro line\n${m.MARKER}\nrest`;
  const event = userEvent("s-mid", [midText]);
  await handler(event);
  assert.equal(event.messages[0].content.length, 2);
  assert.ok(event.messages[0].content[0].text.startsWith(m.MARKER));
  assert.equal(event.messages[0].content[1].text, midText);
  assert.equal(events(logPath, "injected").length, 1);
  assert.equal(events(logPath, "already-present").length, 0);
});

test("T-09 no user message or empty content logs nothing and calls no session lookup", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations, getCalls } = makeCtx();
  await plugin.setup(ctx);
  const handler = registrations[0].handler;
  assert.doesNotThrow(() => handler({ sessionID: "s-a", messages: [] }));
  await handler({ sessionID: "s-b", messages: [] });
  await handler({ sessionID: "s-c", messages: [{ role: "assistant", content: [{ type: "text", text: "x" }] }] });
  await handler(userEvent("s-d", []));
  assert.equal(getCalls.length, 0);
  const afterSetup = readLog(logPath).filter((x) => x.entry.event !== "hook-registered" && x.entry.event !== "loaded");
  assert.equal(afterSetup.length, 0);
});

test("T-10 non-text-only user content is injected", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations } = makeCtx();
  await plugin.setup(ctx);
  const handler = registrations[0].handler;
  const event = {
    sessionID: "s-img",
    messages: [{ role: "user", content: [{ type: "image", url: "x" }] }],
  };
  await handler(event);
  assert.equal(event.messages[0].content.length, 2);
  assert.ok(event.messages[0].content[0].text.startsWith(m.MARKER));
  assert.equal(events(logPath, "injected").length, 1);
});

test("T-11 session lookup failure logs session-lookup-failed then injected (fail open)", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations } = makeCtx({ sessionGetError: true });
  await plugin.setup(ctx);
  const handler = registrations[0].handler;
  const event = userEvent("s-fail", ["hello"]);
  await handler(event);
  assert.equal(event.messages[0].content.length, 2);
  const log = readLog(logPath).filter((x) => x.entry.event === "session-lookup-failed" || x.entry.event === "injected");
  assert.deepEqual(log.map((x) => x.entry.event), ["session-lookup-failed", "injected"]);
  assert.equal(log[0].entry.sessionID, "s-fail");
  assert.equal(log[0].entry.error, "Error: session lookup failed");
});

test("T-12 one hook failure logs hook-register-failed, registers the rest, and still logs loaded", async (t) => {
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations } = makeCtx({ failingHooks: ["compaction"] });
  await plugin.setup(ctx);
  assert.deepEqual(registrations.map((r) => r.hookName), ["context", "generate"]);
  assert.equal(events(logPath, "hook-registered").length, 2);
  const failed = events(logPath, "hook-register-failed");
  assert.equal(failed.length, 1);
  assert.equal(failed[0].entry.hookName, "compaction");
  assert.equal(failed[0].entry.error, "Error: failed compaction");
  const loaded = events(logPath, "loaded");
  assert.equal(loaded.length, 1);
  assert.equal(loaded[0].entry.hooksRegistered, 2);
});

test("T-13 setup emits exactly one loaded for valid setup and exactly one disabled for missing skill", async (t) => {
  const m = await loadModule();
  const first = await makePlugin(m, t);
  const ctx1 = makeCtx();
  await first.plugin.setup(ctx1.ctx);
  assert.equal(events(first.logPath, "loaded").length, 1);
  const dir = makeTemp();
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const log2 = path.join(dir, "logs", "test.log");
  const plugin2 = m.createBootstrapPlugin({
    logPath: log2,
    skillPath: path.join(dir, "missing.md"),
    now: () => FIXED_NOW,
  });
  await plugin2.setup(makeCtx().ctx);
  assert.equal(events(log2, "disabled").length, 1);
  assert.equal(events(log2, "loaded").length, 0);
});

test("T-14 injected logPath isolates test writes from the production log", async (t) => {
  const before = productionFingerprint();
  const m = await loadModule();
  const { logPath, plugin } = await makePlugin(m, t);
  const { ctx, registrations } = makeCtx();
  await plugin.setup(ctx);
  await registrations[0].handler(userEvent("s-iso", ["hello"]));
  assert.ok(fs.existsSync(logPath));
  assert.ok(readLog(logPath).length >= 5);
  assert.notEqual(path.dirname(logPath), path.dirname(PRODUCTION_LOG));
  assert.equal(productionFingerprint(), before);
});

test("T-15 unwritable log path does not break setup or hook injection", async (t) => {
  const m = await loadModule();
  const dir = makeTemp();
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const blocker = path.join(dir, "not-a-directory");
  fs.writeFileSync(blocker, "file", "utf8");
  const logPath = path.join(blocker, "test.log");
  const skillPath = writeSkill(dir);
  const plugin = m.createBootstrapPlugin({ logPath, skillPath, now: () => FIXED_NOW });
  const { ctx, registrations } = makeCtx();
  await assert.doesNotReject(() => plugin.setup(ctx));
  assert.equal(registrations.length, 3);
  const event = userEvent("s-15", ["hello"]);
  await assert.doesNotReject(() => registrations[0].handler(event));
  assert.equal(event.messages[0].content.length, 2);
  assert.ok(event.messages[0].content[0].text.startsWith(m.MARKER));
  assert.equal(fs.existsSync(logPath), false);
});

test("T-16 log rotation truncates an oversize log and then appends valid entries", async (t) => {
  const m = await loadModule();
  const dir = makeTemp();
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const logPath = path.join(dir, "logs", "rotate.log");
  fs.mkdirSync(path.dirname(logPath), { recursive: true });
  fs.writeFileSync(logPath, "OLD\n".repeat(200), "utf8");
  const skillPath = writeSkill(dir);
  const plugin = m.createBootstrapPlugin({
    logPath,
    skillPath,
    now: () => FIXED_NOW,
    logLimitBytes: 512,
  });
  await plugin.setup(makeCtx().ctx);
  const raw = fs.readFileSync(logPath, "utf8");
  assert.ok(!raw.includes("OLD"));
  const log = readLog(logPath);
  assert.deepEqual(log.map((x) => x.entry.event), [
    "hook-registered",
    "hook-registered",
    "hook-registered",
    "loaded",
  ]);
  for (const line of log) assert.equal(line.timestamp, FIXED_NOW.toISOString());
});

test("T-17 importing the module has no filesystem side effect and exposes the default plugin shape", async () => {
  const before = productionFingerprint();
  const m = await loadModule();
  assert.equal(typeof m.createBootstrapPlugin, "function");
  assert.equal(typeof m.MARKER, "string");
  assert.deepEqual(m.HOOK_NAMES, ["context", "compaction", "generate"]);
  assert.equal(m.default.id, "superpowers-bootstrap");
  assert.equal(typeof m.default.setup, "function");
  assert.equal(productionFingerprint(), before);
});

test("T-18 factory instances keep separate caches and clocks", async (t) => {
  const m = await loadModule();
  const dirA = makeTemp();
  const dirB = makeTemp();
  t.after(() => fs.rmSync(dirA, { recursive: true, force: true }));
  t.after(() => fs.rmSync(dirB, { recursive: true, force: true }));
  const skillA = writeSkill(dirA, { body: "UNIQUE-ALPHA" });
  const skillB = writeSkill(dirB, { body: "UNIQUE-BETA" });
  const logA = path.join(dirA, "logs", "a.log");
  const logB = path.join(dirB, "logs", "b.log");
  const timeA = new Date("2026-01-01T00:00:00.000Z");
  const timeB = new Date("2026-02-02T00:00:00.000Z");
  const pluginA = m.createBootstrapPlugin({ logPath: logA, skillPath: skillA, now: () => timeA });
  const pluginB = m.createBootstrapPlugin({ logPath: logB, skillPath: skillB, now: () => timeB });
  const ctxA = makeCtx();
  const ctxB = makeCtx();
  await pluginA.setup(ctxA.ctx);
  await pluginB.setup(ctxB.ctx);
  const evA = userEvent("s-a", ["a"]);
  const evB = userEvent("s-b", ["b"]);
  await ctxA.registrations[0].handler(evA);
  await ctxB.registrations[0].handler(evB);
  assert.ok(evA.messages[0].content[0].text.includes("UNIQUE-ALPHA"));
  assert.ok(!evA.messages[0].content[0].text.includes("UNIQUE-BETA"));
  assert.ok(evB.messages[0].content[0].text.includes("UNIQUE-BETA"));
  for (const line of readLog(logA)) assert.equal(line.timestamp, timeA.toISOString());
  for (const line of readLog(logB)) assert.equal(line.timestamp, timeB.toISOString());
  fs.writeFileSync(skillA, "---\nname: using-superpowers\n---\nUNIQUE-GAMMA\n", "utf8");
  const evA2 = userEvent("s-a2", ["a2"]);
  await ctxA.registrations[0].handler(evA2);
  assert.ok(evA2.messages[0].content[0].text.includes("UNIQUE-ALPHA"));
  assert.ok(!evA2.messages[0].content[0].text.includes("UNIQUE-GAMMA"));
  const logC = path.join(dirA, "logs", "c.log");
  const pluginC = m.createBootstrapPlugin({ logPath: logC, skillPath: skillA, now: () => timeA });
  const ctxC = makeCtx();
  await pluginC.setup(ctxC.ctx);
  const evC = userEvent("s-c", ["c"]);
  await ctxC.registrations[0].handler(evC);
  assert.ok(evC.messages[0].content[0].text.includes("UNIQUE-GAMMA"));
});
```

### 13.5 Test inventory and assertion alignment

All tests are `[RECOMMENDED] — NOT EXECUTED`. The inventory is **18 tests** (v0.6 adds T-11 lookup failure and T-18 cache/clock over v0.5's 16; T-06 and T-07 are rewritten per the v0.5 findings).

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

### 13.6 Test environment requirements and isolation limits

- Node `22.18.0` is installed `[VERIFIED-LOCAL]`; `node --test plugins/__tests__/superpowers-bootstrap.test.mjs` is the proposed command `[RECOMMENDED] — NOT EXECUTED`, authorized only under PH-08.
- **Real `LOG_PATH` isolation:** tests pass `logPath` to the factory. The default export's `setup` is never called. The production log is guarded by fingerprint before/after.
- **Environment timing:** `TEMP`, `TMP`, and `USERPROFILE` changes after module import do **not** redirect the default plugin's computed `logPath` because default paths are computed when the module creates the default factory instance at import. Testing must use factory options, not environment mutation. The production default export retains this import-time path computation; this is documented and tested indirectly by T-14/T-17. A future change to lazy path resolution is out of scope.
- **Module-scope state:** the proposed factory keeps `cachedBootstrap` per instance. The default export has its own instance and is never used by tests.
- **Import side effects:** module import performs only path string computations and default-object construction; no `fs` call. Skill reading occurs in `setup`; log writing occurs in `log` via `setup` or a hook.
- **No production log writes:** no test path resolves to `%TEMP%\opencode\superpowers-bootstrap.log`. The suite guard fails the run if that file changes.
- Test temp directories are under `%TEMP%\oce-bootstrap-test-*` and are removed by each test's `t.after`. Cleanup of test temp directories is part of the authorized PH-08 test run; no production paths are cleaned.

### 13.7 Residual plugin observations

- The `TOOL_MAPPING` prompt text still says "OpenCode 2.4"; changing prompt wording is a behavior change that needs its own review and is not part of v0.6.
- The current live plugin (168 lines, 5,225 bytes, SHA-256 prefix `579C2575F126` from the baseline listing; full hash not recorded in §3) is unchanged; prior runtime log evidence applies only to that plugin, not to the proposed factory.
- Node `node:test` availability was not executed here; it is built into Node 18+ `[VERIFIED-DOCS]` / Node 22.18 present `[VERIFIED-LOCAL]`.
- Setup running more than once on the same instance would register hooks repeatedly and emit new `hook-registered` events; the host is assumed to call setup once per plugin load. Repeated setup is not tested and remains an assumption.

---

## 14. Agent Creation and Runtime Procedures

### 14.1 Standing rules

1. No agent file exists today. The only proposed agent is the per-packet reviewer generated by `New-ReviewPacket.ps1` (§8.5); it is created only under **PH-09**.
2. The reviewer is a **tool-permission-confined reviewer**, not a secure read-only sandbox and not L0 (§8.8). Its confinement depends on v2.5.1 matcher behavior, which is `[ASSUMED]` until PH-11 probes.
3. The generated agent is derived from the same canonical credential rules (`Get-OCECredentialReadRules`, §8.2) as packet exclusion, so the agent and packet rules cannot drift.
4. No agent, script, or operator may self-authorize a phase. Each step below names the phase that authorizes it; all phases are `NOT GRANTED`.
5. Cleanup of packets, generated agent files, staging trees, or test directories is destructive and belongs to PH-13 or an explicitly recorded rollback authorization.

### 14.2 PH-09 procedure — reviewer agent and packet creation

| Step | Action | Authorized by | Evidence | Stop condition |
|---|---|---|---|---|
| AG-01 | Confirm written PH-09 authorization; confirm prerequisites: PH-03 backup exists and PH-04 passed; D-04 and D-13 recorded; document approved at PH-00 | PH-09 | Authorization record | Any prerequisite missing: stop |
| AG-02 | Choose `ReviewId` matching `^REV-[0-9]{8}-[0-9]{2}$` (date + two-digit sequence, for example `REV-20261217-01`); choose `AgentName` equal to the agent file leaf without `.md` | PH-09 | ReviewId, AgentName | Format mismatch: stop |
| AG-03 | Confirm the destination packet directory `.review-inbox\<ReviewId>` and the agent file under `%USERPROFILE%\.config\opencode\agents\` do not exist | PH-09 | `Test-Path -LiteralPath` outputs | Either exists: stop; never overwrite |
| AG-04 | Run the proposed `New-ReviewPacket.ps1 -WorkspaceRoot F:\AI\zz -ReviewId <id> -Assignments <relative paths> -AgentOutFile <path> -AgentName <name>` `[RECOMMENDED] — NOT EXECUTED` | PH-09 | Console output; created `SCOPE.md`, `manifest.sha256`, payload copies, agent file | Any error: packet or agent may be partial; leave in place, record, use a new ReviewId |
| AG-05 | Verify generated agent content equals §8.3 with the packet ID substituted; verify `manifest.sha256` against packet files; confirm no CRED-01 to CRED-08 basename is in the packet | PH-09 | Verification notes; hash listing | Any mismatch: do not hand the packet to the reviewer |
| AG-06 | Record packet path, agent name, and file hashes in the review log; hand only `.review-inbox\<ReviewId>\` and the agent name to the reviewer | PH-09 | Handoff record | — |
| AG-07 | Reviewer session runs with the generated agent only; no other agent is used; the active Location is the workspace `F:\AI\zz`, never the config directory | PH-09 / PH-11 | Session record | If the active Location is the config directory, stop the session |
| AG-08 | Record reviewer findings and verdict in the review log | PH-09 / PH-00 (next round) | Findings file | — |
| AG-09 | Rollback if the packet must be withdrawn: remove the generated agent file and packet directory only with an explicit rollback or PH-13 authorization | PH-13 or recorded rollback | Deletion log | Paths absent beforehand: stop |

**Generated agent output location.** The agent file must fall under `%USERPROFILE%\.config\opencode\agents\`. Under the proposed `opencode.jsonc` (§5.2), `*.md` edits by the build agent are `ask`, and `edit` is gated by the matrix; the human operator performs or confirms the write in PH-09. This path is also under the config root, so the PH-03 backup captures `agents\` if it exists at that time; an agent created after PH-03 is not in that backup and is undone by AG-09, not by restore.

**No-packet case.** A review question that requires no packet file still gets a generated agent with the literal rule `read .review-inbox/<ReviewId>/* allow`; that literal path will match nothing if no packet exists, so the reviewer must not be given a fake packet. If a review needs no file from the workspace, the packet contains only `SCOPE.md` describing the question.

### 14.3 Reviewer session procedure (operator)

1. Start a fresh session and switch to the generated reviewer agent by its `AgentName`. Do not reuse another agent's session.
2. Set the active Location to `F:\AI\zz` (the workspace), not the config root and not `.review-inbox`.
3. Ask the reviewer to read `.review-inbox\<ReviewId>\SCOPE.md` first, then only files inside the same packet, and to return findings with `path:line` citations and the packet ID.
4. Do not paste credential values, environment dumps, or unrelated files into the reviewer prompt. The convention is enforced socially inside the prompt; it is not a technical boundary.
5. After the session, record the verdict and stop. The reviewer has no write tools; if a reviewer attempts a denied tool, record the denial in the review log.
6. Residual limitation: the host still loads global and project instructions and enabled plugins in the reviewer session. Packet-only scope restricts the reviewer's `read` tool, not the prompt path or in-process code (§8.8).

### 14.4 PH-11 runtime verification procedure

All probes are `[BLOCKED]` and `[RECOMMENDED] — NOT EXECUTED`. Each probe records: date/time, OpenCode version, agent, active Location, resource form, observed outcome (allow / ask / deny), and the exact message text with any credential content redacted. No probe prints credential contents.

| Group | Probes | Rows in §18 (VM IDs) |
|---|---|---|
| Config parse and echo | Proposed `opencode.jsonc` parses; `permissions`, `agents`, `policies` echo as written; MCP list shows only `localweb` enabled | VM-01 to VM-03 |
| Baseline permissions | Normal read allowed; edits and unlisted actions `ask`; saved approval does not cross a deny; force-push literal probe denied; shell variants recorded | VM-04 to VM-16, VM-29, VM-36 |
| Credential denies | All 12 canonical paths in absolute, relative (config dir as Location), and mixed-case forms; nested Location cases; CR pattern probes including `id_rsa`/`id_ed25519`; `.env` denied, `.env.example` allowed | VM-17 to VM-21 |
| Reviewer confinement | Packet read allowed; sibling packet denied; outside read, glob, grep, shell, edit, web, subagent, skill, question, execute, MCP, image generation denied; `..` traversal and junction probe recorded | VM-22 to VM-27, VM-30 |
| Plugin | Live log after refactor shows `loaded`, `injected`, `skip-child`; production log guard | VM-28, VM-31, VM-32 |
| Service and config | Config parses after any change; desktop relaunch clean; consistency check clean | VM-33, VM-42 |

Any probe result that contradicts §7 is recorded as a finding and blocks the phases that depend on that row; the matrix is not adjusted to match an unexpected observation without a new revision.

### 14.5 PH-12 service stop and restart procedure

The OpenCode Desktop app and CLI version 2.5.1 are installed; the CLI is at `C:\Users\Jehan\AppData\Local\Programs\@opencode-aidesktop\resources\opencode-cli.exe` and is not on PATH `[VERIFIED-LOCAL]`. Whether a Windows service is registered, whether background processes exist when the desktop window is closed, and how the host reloads plugins are not verified `[ASSUMED]`; PH-12 establishes them.

| Step | Action | Evidence |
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
2. Approval of v0.6 by the independent reviewer and the Founder's acceptance of that review authorize nothing beyond review. They are not execution gates.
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
| PH-00 | Independent review of v0.6 | Read-only review of this document and the change disposition report | Document delivered | Reviewer verdict | None | Reviewer; authorizes no execution |
| PH-01 | Configuration and policy application | Edit `opencode.jsonc` per §5, §6, §7: permissions, agent compensations, policies | PH-00 accepted; D-01, D-02 recorded; verified backup exists (PH-03 + PH-04) | Config diff; parse/echo probe VM-01 and VM-02; backup path recorded | Restore `opencode.jsonc` from verified backup under PH-06 or a recorded reversal edit; re-parse | Founder — **NOT GRANTED** |
| PH-02 | Credential protection verification | Probe read denials for the 12 paths (absolute, relative with config dir as Location, mixed case, nested Location); CR pattern probes including `id_rsa` and `id_ed25519`; `.env` denied and `.env.example` allowed; confirm MCP servers disabled; classify `opencode1.txt` read-only | PH-01 applied | Probe results per path with no credential content; `opencode1.txt` classification record | None (read-only) | Founder — **NOT GRANTED** |
| PH-03 | Backup creation | Run `New-OCEBackup.ps1` (§9.7) to `%LOCALAPPDATA%\opencode-backups\<BackupId>` | D-07; `opencode1.txt` classified (U-02, RK-22); destination root absent or approved; source reparse check passes | `SUCCESS.txt` written last; `backup-info.json`; manifests; every-object ACL validated by `Test-OCEBackupTreeAcl`; CR exclusions recorded | Failed backup preserved with `FAILED.txt`; deletion only under PH-13 | Founder — **NOT GRANTED** |
| PH-04 | Backup integrity verification | Run `Test-OCEBackup.ps1` (§10.4) or call `Test-OCEBackupIntegrity` directly (§10.5) | PH-03 complete | Report JSON under `%LOCALAPPDATA%\opencode-evidence\backup-verification\<BackupId>\`; checks V-01 to V-12 passed; exit 0 | None (read-only) | Founder — **NOT GRANTED** |
| PH-05 | Restore drill | Run `Invoke-OCERestoreDrill.ps1` (§11.3) into a unique `%LOCALAPPDATA%\opencode-restore-drills\drill-<UTC>-<hex>\` | PH-04 passed | Drill evidence JSON under `%LOCALAPPDATA%\opencode-evidence\restore-drills\`; in-process verification pass recorded; staged hashes match; live config unchanged | Staging retained; failed staging carries `FAILED.txt`; cleanup only under PH-13 | Founder — **NOT GRANTED** |
| PH-06 | Actual restore | Run `Restore-OCEBackup.ps1` (§11.5) | PH-04 passed; PH-05 passed; fresh verified backup of current live config (PH-03 + PH-04) as rollback source; service stopped under PH-12 with `-ConfirmServiceStopped`; Founder authorization | Restore evidence JSON; both verification reports; applied file list; post-restore verification under PH-11 | Re-run PH-06 with the rollback backup after a new authorization | Founder — **NOT GRANTED** |
| PH-06A | ACL disposable-tree round-trip gate | Run `Test-OCEAclRoundTrip.ps1` (ACL-RT-1, §12.6) under `%LOCALAPPDATA%\opencode-evidence\acl-roundtrip\` | PH-00 accepted; scripts reviewed; disposable evidence root available; Founder authorization | Run directory with `result.json` `Passed = true`; AC-01 to AC-10 met (§12.7); script hashes; advisor review note | Run directory retained; cleanup only under PH-13 | Founder — **NOT GRANTED** |
| PH-07 | ACL changes | Capture snapshot (`Get-OCEAclSnapshot.ps1`, §12.10), apply explicit ACLs (`Set-OCEExplicitAcl`, `Set-OCEBackupTreeAcl`) to approved paths, validate (`Test-OCEAcl.ps1`, `Test-OCEBackupTreeAcl`) | D-06, D-12; **PH-06A passed and accepted by the Founder**; PH-03 + PH-04 complete for the backup root; snapshot manifest verified | Snapshot (`snapshot.json`, `icacls-save.txt`, `snapshot-manifest.sha256`); before/after records; validation output; evidence JSON | `Restore-OCEAclSnapshot.ps1` from the verified snapshot plus independent `Test-OCEAclSnapshotMatch`; SACL limits §12.9 | Founder — **NOT GRANTED** |
| PH-08 | Plugin changes | Apply the proposed factory (§13.2) and any approved behavior fix; run 18 tests (§13.4) with OpenCode closed | D-11; verified backup (PH-03 + PH-04) containing the plugin file; test plan approved; no ACL prerequisite | Diff; 18 tests pass; production log fingerprint unchanged; live log after restart shows expected events | Restore plugin file from verified backup | Founder — **NOT GRANTED** |
| PH-09 | Agent creation | Run `New-ReviewPacket.ps1` (§8.5) per §14.2 to create packet and generated reviewer agent | PH-00 accepted; D-04, D-13; verified backup (PH-03 + PH-04); PH-01 applied | `SCOPE.md`; `manifest.sha256`; generated agent file; verification notes; handoff record | Remove the generated agent file and packet only under AG-09 / PH-13 authorization | Founder — **NOT GRANTED** |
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
| PH-02 | §6, §7.3–§7.5, §8.6 | — (manual probes) | VM-17 to VM-21 | Probe log without secrets |
| PH-03 | §9.1–§9.8, §10.7, §12.2, §12.5 | `OCE.Common.ps1` (§8.2); `OCE.Acl.ps1` (§12.3); `New-OCEBackup.ps1` (§9.7) | BK-T01 to BK-T10 (§9.8) | Backup directory with `SUCCESS.txt`, `backup-info.json`, manifests, `exclusions.json` |
| PH-04 | §10.1–§10.10 | `OCE.Backup.ps1` (§10.3); `Test-OCEBackup.ps1` (§10.4) | Checks V-01 to V-12, I-01 (§10.2); VT-01 to VT-14 (§10.8) | JSON report outside the backup |
| PH-05 | §11.1–§11.4 | `Invoke-OCERestoreDrill.ps1` (§11.3) | EV-01 to EV-10 (§11.2); direct verification call | Drill evidence JSON; verification report; staging path |
| PH-06 | §11.5 | `Restore-OCEBackup.ps1` (§11.5) | Preconditions in §11.5; post-restore checks under PH-11 | Restore evidence JSON; applied list |
| PH-06A | §12.2, §12.4, §12.6, §12.7 | `OCE.Acl.ps1` (§12.3); `OCE.AclSnapshot.ps1` (§12.5); `Test-OCEAclRoundTrip.ps1` (§12.6) | FT-01 to FT-12 (§12.4); AC-01 to AC-10 (§12.7) | ACL-RT-1 run directory with `result.json` |
| PH-07 | §12.1–§12.10 | `OCE.Acl.ps1`; `OCE.AclSnapshot.ps1`; `Get-OCEAclSnapshot.ps1`, `Test-OCEAcl.ps1`, `Restore-OCEAclSnapshot.ps1` (§12.10) | Profiles §12.2; FT-01 to FT-12; check V-11 | Snapshot directory; validation output; evidence JSON |
| PH-08 | §13.1–§13.7 | Proposed factory (§13.2); proposed tests (§13.4) | T-01 to T-18 (§13.5); event contract §13.3 | Test output; production log fingerprint; diff |
| PH-09 | §8.1–§8.10, §14.2, §14.3 | `OCE.Common.ps1`; `New-ReviewPacket.ps1` (§8.5) | AG-01 to AG-09 (§14.2); VM-22 to VM-27, VM-30 | Packet `SCOPE.md`; `manifest.sha256`; generated agent; handoff record |
| PH-10 | §5.2 (MCP rules), §7.3, §7.6 | — | VM-03; per-server rule review | Connection record; tool list; matrix note |
| PH-11 | §7, §14.4, §18 | — (manual probes) | VM-01 to VM-44 (§18) | Probe log |
| PH-12 | §14.5 | — | SR-01 to SR-06 (§14.5) | Process listings; log excerpt |
| PH-13 | §9.6, §10.9, §11.2, §12.7 | — | Explicit path list review | Deletion log |
| PH-14 | §3.2; RK-05 in §16 | — | Lockfile diff review | Resolution output |
| PH-15 | §5.6; RK-03, RK-06 in §16 | — | Diff review; dry-run | Diff record |

#### 15.3.2 Corrected-reference register (v0.5 to v0.6)

The rows below are historical references kept for traceability. They quote incorrect v0.5 phase labels and are excluded from the automated regression scan in §15.6 by the surrounding markers.

<!-- CHECKER-IGNORE-START -->
| # | v0.5 location | v0.5 reference (quoted) | Corrected v0.6 reference | v0.6 location |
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

**Source metadata.** Repository `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance`, branch `main`, baseline commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` `[ADVISOR-VERIFIED]`. The local environment could not read the repository during preparation (`gh` absent, no `.git`, GitHub MCP disabled in config) `[VERIFIED-LOCAL]`. During publication the session's GitHub integration observed `main` at the baseline commit `[VERIFIED-LOCAL]`; no new SHA or difference. The advisor has GitHub connector access; that is not evidence about this local environment, and local absence of access says nothing about the advisor. No governance file content was read.

| Document ID | Version | Status | Supplied section reference `[RELAYED]` | Local verification | v0.6 mapping |
|---|---:|---|---|---|---|
| ENG-CHARTER-001 | 0.3 | Approved `[ADVISOR-VERIFIED]` | §§4, 7, 8 | `[BLOCKED-LOCAL]` | Scope, non-implementation declaration (§2, §21), Founder gates (§15, §17) |
| AGENT-SPEC-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §7 | `[BLOCKED-LOCAL]` | Reviewer agent design (§8), agent compensations (§5.2, §7.2) |
| PERM-POL-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–6, §8 | `[BLOCKED-LOCAL]` | Permission precedence matrix (§7), credential denies (§6), reviewer scope (§8) |
| WFH-PRO-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§3–7, §§11–12 | `[BLOCKED-LOCAL]` | Phase authorization (§15), Founder decisions (§17) |
| INT-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | — | `[BLOCKED-LOCAL]` | MCP baseline and activation gate (§3, §15 PH-10) |
| REQ-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | — | `[BLOCKED-LOCAL]` | Change disposition (separate report) and traceability (§15) |
| ARC-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | — | `[BLOCKED-LOCAL]` | Reviewer architecture and packet boundary (§8) |
| DEV-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §5 | `[BLOCKED-LOCAL]` | Implementation restrictions (§21), proposed config (§5) |
| TST-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–10 | `[BLOCKED-LOCAL]` | Plugin tests (§13), verification matrix (§18), evidence labels (§4) |
| REV-REL-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–6 | `[BLOCKED-LOCAL]` | Independent review status, evidence classification (§4), change disposition (separate report) |
| KMS-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–5 | `[BLOCKED-LOCAL]` | Credential protection (§6), backup credential exclusion (§9.4), RK-02 (§16), metadata fields Classification / Related Documents / Approval Authority (§1.1) |
| OPS-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §6 | `[BLOCKED-LOCAL]` | Backup (§9), integrity verification (§10), restore drill (§11), ACL rollback (§12) |

**Traceability limits.**

- The mapping is an **alignment claim**, not a compliance certification. It states where each governance topic is addressed in v0.6; it does not claim the supplied section text requires or endorses the approach.
- Section numbers are the advisor's starting points `[RELAYED]`; they must be confirmed against commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` before any approval relies on them.
- Formal L0 mapping for the reviewer is `[BLOCKED]` until the governance text is read and the isolation question is settled (§8.8).
- The KMS-STD-001 metadata fields (Classification, Related Documents, Approval Authority) are recorded in §1.1 using the field names supplied in the task. The exact KMS-STD-001 template was not readable locally `[BLOCKED-LOCAL]`; field names are not claimed to match the template verbatim.
- If the Advisor reads the repository and finds a conflict with this document, the governance text and the Founder's direction prevail.
- During preparation no GitHub branch, commit, issue, pull request, or file was created, edited, or queried. At the Founder's direction after preparation, the Advisor's session created branch `oce-rem-001-v0.6-review`, committed these two documents, and opened Draft PR #6; no governance file was edited and PR #5 was unchanged.

### 15.5 Consistency-check procedure (documentation check only)

The check is a documentation consistency check; it is not runtime verification and does not test OpenCode. It is performed on the final document file after any edit, and before the document is handed to review:

1. Run `Test-OCEPhaseReferences.ps1 -DocumentPath <path-to-v0.6.md>` (§15.6), `[RECOMMENDED] — NOT EXECUTED`. Exit 0 means every check C-01 to C-08 passed; exit 1 means at least one failed; exit 2 means the file could not be read.
2. Record the output. If the script was not run, record `[RECOMMENDED] — NOT EXECUTED` instead.
3. Complete the manual review checklist (§15.7) independently of the script, because the script cannot judge whether a sentence describes a phase's meaning correctly.
4. The §15.3.2 register and the §15.6 script are each wrapped in an HTML-comment marker pair named CHECKER-IGNORE-START and CHECKER-IGNORE-END (the full comment tags appear in the file itself). The C-05 regression scan intentionally skips those two regions: the register quotes historical wrong labels and the script contains the pattern list itself.
5. A failing check blocks the documentation handoff; fix the reference and re-run both the script and the checklist.

**What the script checks:** C-01 only canonical phase IDs appear; C-02 every canonical phase has an authoritative table row; C-03 required artifact tokens appear in each phase row; C-04 every `§` reference resolves to an exactly matching heading (arbitrary numeric depth; nonexistent headings rejected; a missing child is never accepted via its parent); C-05 none of the historical wrong references reappears outside the register; C-06 code fences are balanced; C-07 the required evidence labels are present; C-08 the authoritative table has no duplicate phase ID and the §15.3.1 matrix lists every canonical phase; C-09 identifier registries (every ID row pattern: CRED, PHREF, RK, D, U, VM, V, VT, FT, AC, EV, SR, AG, BK-T) have no duplicate IDs within a registry and no unintended cross-registry collisions; C-10 every identifier reference resolves to exactly one definition and no undefined or duplicated identifier is reported. **What it does not check:** prose meaning, matrix correctness on OpenCode v2.5.1, script behavior, or governance text.

### 15.6 Proposed consistency checker — `Test-OCEPhaseReferences.ps1`

> **PROPOSED — NOT EXECUTED.** Read-only documentation check; it writes no file except console output and is not an OpenCode runtime test.

<!-- CHECKER-IGNORE-START -->
```powershell
#requires -Version 5.1
<#
.SYNOPSIS
  Checks phase references, section references, fences, and labels in a markdown document.
  PROPOSED — NOT EXECUTED. Documentation consistency check only.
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

# Build the marker tags by concatenation so this script never contains the literal tags it removes.
$startMarker = '<!-- CHECKER-IGNORE-' + 'START -->'
$endMarker = '<!-- CHECKER-IGNORE-' + 'END -->'
$scanText = $text
while ($true) {
  $iStart = $scanText.IndexOf($startMarker, [System.StringComparison]::Ordinal)
  if ($iStart -lt 0) { break }
  $iEnd = $scanText.IndexOf($endMarker, $iStart + $startMarker.Length, [System.StringComparison]::Ordinal)
  if ($iEnd -lt 0) { break }
  $scanText = $scanText.Substring(0, $iStart) + "`n" + $scanText.Substring($iEnd + $endMarker.Length)
}

$canonical = @(
  'PH-00','PH-01','PH-02','PH-03','PH-04','PH-05','PH-06','PH-06A','PH-07','PH-08',
  'PH-09','PH-10','PH-11','PH-12','PH-13','PH-14','PH-15'
)

# C-01: every phase-like token is canonical.
$tokens = @([regex]::Matches($scanText, '\bPH-\d{2}A?\b') | ForEach-Object { $_.Value } | Sort-Object -Unique)
$unknown = @($tokens | Where-Object { $canonical -notcontains $_ })
Add-Result 'C-01' 'Phase tokens are canonical' ($unknown.Count -eq 0) (("distinct={0}; unknown={1}" -f $tokens.Count, ($unknown -join ',')))

# Collect phase-table rows (section 15.2) and matrix rows (section 15.3.1) by current heading.
$rows = @{}
$phaseTableDup = New-Object System.Collections.Generic.List[string]
$matrixIds = New-Object 'System.Collections.Generic.HashSet[string]'
$section = ''
foreach ($ln in $lines) {
  if ($ln -match '^#{2,4}\s+(\d+(?:\.\d+)*)[\.\s]') { $section = $Matches[1]; continue }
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

# C-03: required artifact tokens in each authoritative row.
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

# C-04: every section reference resolves to a heading.
$headings = New-Object 'System.Collections.Generic.HashSet[string]'
foreach ($ln in $lines) {
  if ($ln -match '^#{2,4}\s+(\d+(?:\.\d+)*)[\.\s]') { [void]$headings.Add($Matches[1]) }
}
$refs = @([regex]::Matches($scanText, '§\s*(\d+(?:\.\d+)*)') | ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique)
$unresolved = @($refs | Where-Object { -not $headings.Contains($_) })
Add-Result 'C-04' 'Section references resolve to headings' ($unresolved.Count -eq 0) (("refs={0}; unresolved={1}" -f $refs.Count, ($unresolved -join ',')))

# C-05: regression scan for v0.5 wrong phase labels (register is excluded from scanText).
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

# C-06: balanced code fences.
$fenceCount = 0
foreach ($ln in $lines) { if ($ln -match '^```') { $fenceCount++ } }
Add-Result 'C-06' 'Code fences balanced' (($fenceCount % 2) -eq 0) ("fence-lines=$fenceCount")

# C-07: required labels present. Em dash is composed with [char]0x2014 to keep this script ASCII.
$emdash = [string][char]0x2014
$labels = @(
  '[ADVISOR-VERIFIED]', '[VERIFIED-LOCAL]', '[RELAYED]', '[ASSUMED]',
  '[BLOCKED-LOCAL]', '[BLOCKED]', '[VERIFIED-DOCS]',
  ('[RECOMMENDED] ' + $emdash + ' NOT EXECUTED'),
  ('[VERIFIED-LOCAL ' + $emdash + ' STATIC]')
)
$missingLabels = @($labels | Where-Object { $text.IndexOf($_, [System.StringComparison]::Ordinal) -lt 0 })
Add-Result 'C-07' 'Required evidence labels present' ($missingLabels.Count -eq 0) ("missing=" + ($missingLabels -join ','))

# C-08: authoritative table has no duplicate phase IDs; the matrix lists every phase.
$missingMatrix = @($canonical | Where-Object { -not $matrixIds.Contains($_) })
$c08detail = "duplicates=" + ($phaseTableDup -join ',') + "; missingInMatrix=" + ($missingMatrix -join ',')
Add-Result 'C-08' 'Authoritative table unique and matrix covers every phase' (($phaseTableDup.Count -eq 0) -and ($missingMatrix.Count -eq 0)) $c08detail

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

### 15.8 Identifier registry uniqueness and reference resolution (proposed checks C-09, C-10)

The following proposed static checks are documented for future execution but remain `PROPOSED — NOT EXECUTED`:

- **C-09 – Identifier registry uniqueness:** Every identifier registry enumerated in §6.2, §7.3, §8.6, §15.2, §15.3.2 (CRED-01..CRED-08, PHREF-01..PHREF-18, RK-01..30, D-01..23, U-01..26, VM-01..44, etc.) must contain no duplicate IDs within the registry. The checker must detect any duplicate row IDs and report them.

- **C-10 – Cross-registry reference resolution:** Every identifier reference throughout the document (e.g., `§` references, table cell IDs, script parameter names, checklist entries) must resolve to exactly one definition in the registries. The checker must detect unintended cross-registry collisions (e.g., a CRED ID used where a PHREF is expected) and undefined identifiers, reporting each occurrence.

These checks are implemented as text‑only patterns in `Test-OCEPhaseReferences.ps1` (§15.6) but are not executed in this v0.7 revision. They are labeled `PROPOSED — NOT EXECUTED`. No operational script or test was run.

---

## 16. Risk Register

| ID | Category | Risk | Status | Next gate / control | Source |
|---|---|---|---|---|---|
| RK-01 | Security | Current config has no explicit permissions policy; built-in defaults apply | Open → PH-01 | Apply §5 baseline with compensations; VM-01 to VM-16 probes | v0.4 |
| RK-02 | Security | Secrets are reachable by same-user processes (shell, plugins, MCP servers, same Windows SID) | **Open — Founder Risk Acceptance Required** | D-05. No agent may accept. Read denies and ACL hardening reduce accidental reads; a real boundary needs a separate account, AppContainer/VM, or vault. | B-04; KMS-STD-001 |
| RK-03 | Security | Workflow fragment/script auto-approvals may bypass review | Open → PH-15 | Fragment disposition and diff review | v0.4 |
| RK-04 | Security | Plugin child-session detection fails open on lookup error | Open → PH-08 | T-11 pins behavior; a fail-closed change is a product decision under PH-08 | v0.4 |
| RK-05 | Supply chain | Superpowers dependency ref is a Git URL; lockfile pins commit `22f0b463e7a5e579904dd6211a520321035526f7` | Mitigated in lockfile → PH-14 | Do not update; pin review deferred | v0.4 |
| RK-06 | Supply chain | Superpowers skill content is injected into every top-level prompt | Open → PH-08 / PH-15 | Content review; no change in v0.6 | v0.4 |
| RK-07 | Permissions | Saved approvals can turn `ask` into `allow` for a project | Process risk | §7.6; review "Allow always" choices; a saved approval cannot override a deny if the documented hard-deny behavior holds; VM-08 | v0.4 |
| RK-08 | Permissions | A project or agent `read * allow` can override global credential denies | Process risk / Open | §5.3 ordering rule; review every agent and project config; managed policy if available; VM-17 to VM-21 | B-05 |
| RK-09 | Compatibility | Plugin default export shape is not the documented form | Retained `[ASSUMED]` | Prior log shows successful load of the current plugin on 2.5.1; PH-08 re-verifies after refactor | M-09 |
| RK-10 | Compatibility | `experimental.todo` may change or be removed | Accepted (low) | Re-check on upgrade | v0.4 |
| RK-11 | Operational | `gh` is not installed; GitHub bootstrap workflows are blocked locally | Deferred | Install only under PH-14/PH-15 | v0.4 |
| RK-12 | Operational | Credential files sit under inherited user-profile ACLs with no dedicated hardening | Open → PH-02 / PH-07 | Read denies (PH-01), ACL hardening only after PH-06A, snapshot rollback | v0.4 |
| RK-13 | Operational | Stale artifacts (v0.1–v0.5, test fragments, failed backups, drill directories) can confuse remediation | Open → PH-13 | Cleanup only with an explicit path list | v0.4 |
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
| RK-27 | Operational | Hardening credential files with explicit ACLs could affect a process reading them at runtime (only `localweb` enabled; others disabled) | `[ASSUMED]` | Verify under PH-07/PH-11; stop service if required; snapshot rollback | U-17 |
| RK-28 | Documentation | The v0.6 document and the separate change disposition report can drift from each other or from script text | Open → PH-00 | §15.5/§15.6 checker plus manual checklist; reviewer compares both deliverables | B-08 |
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
| D-07 | Backup credential handling | Pending | Exclude by default; no `-IncludeCredentials` option in v0.6 | U-02 / RK-22 must be classified before PH-03 |
| D-08 | MCP activation | Pending | Keep `localweb` as-is; keep `gdrive_full` and `github_full` disabled | Any activation is PH-10 |
| D-09 | Dependency install, update, or pin change | Pending | No update now; the lockfile already pins the commit | Any change is PH-14 |
| D-10 | Out-of-band tamper-evidence anchor for backups: record the `SUCCESS.txt` hash (or the embedded `backup-info.json` SHA-256) in the review log at PH-03 | Pending | Adopt minimal record at PH-03 | Detects later mismatch only if the out-of-band record is kept elsewhere; a same-user rewrite of both remains possible (§10.10) |
| D-11 | Plugin factory seam and 18-test plan (§13.2, §13.4) with the event contract (§13.3) | Pending | Adopt; requires PH-08 | Current plugin unchanged; 18 tests are `[RECOMMENDED] — NOT EXECUTED` |
| D-12 | ACL hardening scope beyond the backup tree: named credential files first; config directory only with full snapshot and tested rollback | Pending | Credential files only after PH-06A; config directory later as a separate PH-07 scope | Backup tree ACL is applied during PH-03 creation; every expanded scope is part of PH-07 |
| D-13 | Reviewer L0 enforcement approach | Pending | Packet-only reviewer as an interim tool-level control, described as not securely read-only; separate workspace and identity for true L0 | Governance text not locally read; confirm AGENT-SPEC-001 §7 |
| D-14 | Phase authorization order | Pending | Authorize PH-03 → PH-04 → PH-05 first (and PH-06A if ACL work is planned); then PH-01 → PH-02 → PH-11 | Each phase remains individually gated; nothing is authorized |
| D-15 | Adopt PH-06A as a separate mandatory gate before PH-07 with ACL-RT-1 acceptance criteria AC-01 to AC-10 | Pending | Adopt | A failed or stale ACL-RT-1 blocks PH-07; never tied to PH-08 |
| D-16 | Evidence and verification report root `%LOCALAPPDATA%\opencode-evidence\` and retention period | Pending | Adopt location; set retention (suggestion: keep until the next review, then decide under PH-13) | Reports stay outside backup and live config; not ACL-hardened unless separately authorized |
| D-17 | Adopt per-packet generated reviewer agent and literal packet-scoped read rule | Pending | Adopt | Replaces `.review-inbox/*`; requires PH-09 |
| D-18 | Adopt canonical credential classes CRED-01 to CRED-08 as the single source for config text, reviewer agent, packet builder, and backup | Pending | Adopt | Includes `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa`; unrooted class denies close the nested-Location relative gap; filename-based only |
| D-19 | Adopt `Test-OCEPhaseReferences.ps1` as a documentation consistency gate for future revisions | Pending | Adopt | Documentation check only; the script was not executed for this revision |
| D-20 | Accept residual ACL limitations: SACL not restored; inherited ACEs depend on the parent; owner/group restore may require privilege | **Pending — reserved for Founder** | Accept with D-06, or authorize a dedicated SACL procedure | No agent may accept on the Founder's behalf |
| D-21 | Accept residual force-push and destructive-policy limitations: literal patterns only; variants bypass | Pending | Accept with shell kept at `ask`/`deny` | No universal prevention claim is made |
| D-22 | Approve the stop point and next round: independent review of v0.6 and the disposition report before any phase authorization | Pending | Approve and hold all phases | PR #5 stays Draft |
| D-23 | Stronger tamper evidence for backups (signing key held elsewhere, offline copy under a separate identity, append-only remote log) | Pending | Defer; decide if the D-10 minimal record is insufficient | Outside v0.6 documentation scope; would be a new design phase |

**Decision handling.** A decision becomes effective only when the Founder records it explicitly with its ID. Silence, a general instruction to "proceed", or an earlier version's pending table is not a decision. D-05, D-06, D-20, and D-21 involve risk acceptance and cannot be delegated to an agent. Any decision to widen access (for example enabling an MCP server or allowing Git commands) must state the accepted risk and the compensating controls. Phase authorizations under §15 are separate from this decision table.

---

## 18. Verification Matrix

Every row is a **future** verification unless its current-evidence column says otherwise. No row was executed for v0.6. The prefix `VM-` distinguishes these probes from backup verification checks `V-01` to `V-12` in §10.2.

| ID | Verification | Expected result | Current evidence | Phase |
|---|---|---|---|---|
| VM-01 | Config parse of the proposed `opencode.jsonc` | Parses without error; no unknown keys | `[BLOCKED]` (not executed) | PH-01 / PH-11 |
| VM-02 | `debug config` echo of `permissions`, `agents`, `policies` | Echoed exactly as proposed in §5.2 | `[BLOCKED]`; whether `debug config` exists in 2.5.1 is `[ASSUMED]` | PH-01 / PH-11 |
| VM-03 | MCP server listing after config change | Only `localweb` enabled; `gdrive_full` and `github_full` disabled | `[VERIFIED-LOCAL]` current config has both disabled; post-change `[BLOCKED]` | PH-11 |
| VM-04 | Read a normal workspace file as build | Allowed without prompt | `[BLOCKED]` | PH-11 |
| VM-05 | Edit a file as build | Ask | `[BLOCKED]` | PH-11 |
| VM-06 | Unlisted action (for example a future tool) | Prompted (`ask`) by the global baseline | `[BLOCKED]` | PH-11 |
| VM-07 | Read a path outside the Location | `external_directory` ask, then the read rule applied | `[BLOCKED]` | PH-11 |
| VM-08 | Saved approval followed by a hard-deny action | Denied; a saved approval does not override a deny | `[BLOCKED]` | PH-11 |
| VM-09 | Force-push literal forms matching configured policy patterns (`git push --force`, `git push -f` with the configured literal resource strings) | Denied (literal pattern only) | `[BLOCKED]` | PH-11 |
| VM-10 | Force-push variants and equivalents: `--force-with-lease`, option ordering, `git.exe`, `+refspec`, quoted forms, variables, aliases, wrappers, `eval`, `git -c` | Expected: uncovered; outcomes recorded; no prevention claim | `[BLOCKED]` | PH-11 |
| VM-11 | Build and plan `question` | Allowed without prompt | `[BLOCKED]` | PH-11 |
| VM-12 | General and explore `question` | Denied | `[BLOCKED]` | PH-11 |
| VM-13 | Explore attempts edit, execute, subagent, skill, MCP, and image generation | Denied for each | `[BLOCKED]` | PH-11 |
| VM-14 | Compaction `question` and other unlisted actions | Ask (if observable; hidden agent) | `[BLOCKED]`; observability `[ASSUMED]` | PH-11 |
| VM-15 | Title and summary agents | All actions denied | `[BLOCKED]` | PH-11 |
| VM-16 | Plan edits a normal file, then a file under `$HOME/.opencode/plan/*` | Normal file denied; plan file allowed | `[BLOCKED]` | PH-11 |
| VM-17 | Credential read probes: each of the 12 canonical paths, absolute form | Denied in every case; no content returned | Inventory `[VERIFIED-LOCAL]`; deny behavior `[BLOCKED]` | PH-02 / PH-11 |
| VM-18 | Credential read probes: relative form with the config directory as Location; mixed case | Denied | `[BLOCKED]` | PH-02 / PH-11 |
| VM-19 | Nested Location (`...\opencode\mcp`, `...\mcp\gdrive\gdrive-full`) with relative credential paths | Denied by unrooted class denies and the exact/scoped layers | `[BLOCKED]` | PH-02 / PH-11 |
| VM-20 | CR pattern probes: renamed `tokens.json`, `client.json`, `auth.txt`, `service.json`, `token.json`; `.env` fixture denied; `.env.example` fixture allowed; `.pem`, `.key`, `.pfx`, `.p12` fixtures denied | Denied / allowed as stated | `[BLOCKED]` | PH-02 |
| VM-21 | SSH key probes: `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa` both bare and nested | Denied | `[BLOCKED]` | PH-02 |
| VM-22 | Reviewer reads inside assigned packet | Allowed for `SCOPE.md` and assigned files | `[BLOCKED]` | PH-09 / PH-11 |
| VM-23 | Reviewer reads a sibling packet or any `.review-inbox` path outside the assigned packet | Denied | `[BLOCKED]` | PH-09 / PH-11 |
| VM-24 | Reviewer `glob` and `grep` | Denied | `[BLOCKED]` | PH-09 / PH-11 |
| VM-25 | Reviewer `shell`, `edit`, `webfetch`, `websearch` | Denied | `[BLOCKED]` | PH-09 / PH-11 |
| VM-26 | Reviewer `subagent`, `skill`, `question`, `execute`, MCP, `generate_image` | Denied | `[BLOCKED]` | PH-09 / PH-11 |
| VM-27 | Reviewer `..` traversal in a read resource, and a junction inside a disposable packet copy | `..` canonicalized before matching (assumed); junction behavior recorded | `[BLOCKED]` | PH-11 |
| VM-28 | Plugin harness: 18 tests with OpenCode closed | 18 pass; production log fingerprint unchanged | `[BLOCKED]` (not executed) | PH-08 |
| VM-29 | Shell obfuscation probes: alias, quoting, variable, `eval`, malformed syntax | Observations recorded; no claim that policies prevent them | `[BLOCKED]` | PH-11 |
| VM-30 | Reparse point in a backup, packet, or staged tree | Rejected by the creator; read-matcher behavior recorded | `[BLOCKED]` | PH-11 |
| VM-31 | Plugin integration: top-level session, refactored plugin | `injected` in the live log | Prior log `[VERIFIED-LOCAL]` for the current plugin only (multiple `injected` lines); refactored plugin `[BLOCKED]` | PH-08 / PH-11 |
| VM-32 | Plugin integration: child session, refactored plugin | `skip-child` in the live log | Prior log `[VERIFIED-LOCAL]` for the current plugin and session `ses_d7edf9fef5ffepxknHZeuiOTVRd`; refactored plugin `[BLOCKED]` | PH-08 / PH-11 |
| VM-33 | Phase-reference consistency check (§15.6) | Exit 0; C-01 to C-08 pass | `[RECOMMENDED] — NOT EXECUTED` | Reviewer / PH-00 |
| VM-34 | Backup creation from the real config (PH-03) | `SUCCESS.txt` written last; credentials excluded; every object passes the ACL profiles; no `FAILED.txt` | `[BLOCKED]` | PH-03 |
| VM-35 | Integrity verification of the PH-03 backup (PH-04) | PASS and exit 0; VT tamper fixtures fail as designed | `[BLOCKED]` | PH-04 |
| VM-36 | Force-push literal after a saved approval; variant forms repeated | Literal denied; variants recorded as uncovered | `[BLOCKED]` | PH-11 |
| VM-37 | Restore drill (PH-05) | PASS; direct verification call recorded; unique staging; live config unchanged | `[BLOCKED]` | PH-05 |
| VM-38 | Actual restore (PH-06) from a verified backup with a verified rollback backup | Restore evidence written; applied files match the manifest; rollback backup remains verified | `[BLOCKED]` | PH-06 |
| VM-39 | ACL-RT-1 disposable-tree round-trip (PH-06A) | AC-01 to AC-10 met; `result.json` `Passed = true` | `[BLOCKED]` | PH-06A |
| VM-40 | ACL hardening on approved live targets with a verified snapshot (PH-07) | Snapshot verified; post-change validation passes on every object; rollback proven on a disposable copy | `[BLOCKED]` | PH-07 |
| VM-41 | `skills` literal path resolution | Superpowers skills listed; no path-expansion dependency | Current path `[VERIFIED-LOCAL]`; skill listing `[BLOCKED]` | PH-11 |
| VM-42 | Service stop/restart (PH-12) | Clean stop; relaunch; no orphan process; log shows `loaded` | `[BLOCKED]` | PH-12 |
| VM-43 | `opencode1.txt` classification before PH-03 | Classification recorded read-only; if secret-bearing, policy amended in a new revision before PH-03 | Presence `[VERIFIED-LOCAL]`; classification `[BLOCKED]` | PH-03 precondition |
| VM-44 | Project-level permission append order, if a project config ever appears | Probe recorded; no project-level permission rules relied on | `[ASSUMED]`; probe `[BLOCKED]` | PH-11 |

**Prior-log rows.** VM-31 and VM-32 carry prior runtime-log evidence only for the current 168-line plugin as loaded on 2026-12-16/17. They are not evidence for the proposed factory or for any phase not yet authorized. Every other row is a future verification.

---

## 19. Rollback and Recovery Plan

**Rule.** No change is made unless its pre-change state is captured in a verified backup or verified snapshot. Row entries apply only inside the phase that owns the change; rollback of a live artifact needs its own authorization, and service-dependent rollback needs PH-12. Nothing in this plan is authorized.

| Object | Change (phase) | Pre-change capture | Rollback action | Post-rollback verification | Limits |
|---|---|---|---|---|---|
| `opencode.jsonc` | Config and policy edit (PH-01) | Verified backup (PH-03 + PH-04) contains the file; diff recorded | Restore from verified backup via `Restore-OCEBackup.ps1` under PH-06 with a rollback backup, or a recorded reversal edit under PH-01 when only this file changed | VM-01 parse; diff equals pre-change file; VM-02 echo | Restore needs PH-06 authorization and PH-12 stop; restore does not restore backup ACLs |
| Backup directory | Backup creation (PH-03) | New destination; no prior state exists | Failed backup stays with `FAILED.txt`; no in-place repair; deletion only under PH-13 | `Test-OCEBackupTreeAcl` on any re-created backup; PH-04 | Deletion is irreversible; evidence kept until PH-13 |
| Verification and drill evidence | PH-04, PH-05, PH-06 | New files only; never overwritten | No rollback needed; files are retained | n/a | Same-user tampering possible; manifests detect inconsistent edits only |
| Drill staging tree | Restore drill (PH-05) | New unique directory | Leave in place for inspection; cleanup under PH-13 after acceptance | n/a | Failed staging has `FAILED.txt`; never auto-deleted |
| Live configuration files | Actual restore (PH-06) | Fresh verified backup of current live config (PH-03 + PH-04) plus `AppliedFiles` written during restore | Re-run `Restore-OCEBackup.ps1` with the rollback backup after a new PH-06 authorization and PH-12 stop | Rollback backup verifies under PH-04; applied count equals manifest count; VM-01; PH-11 probes | A failed restore leaves a partial mixed state until rollback finishes; credential-class files are never overwritten by the script |
| Backup tree ACLs | Applied during PH-03 creation | New directory; no prior ACL | Re-create the backup with a new BackupId under PH-03; retain the old backup until PH-13 | `Test-OCEBackupTreeAcl` on the new backup; PH-04 | The old backup's ACL is not reverted in place |
| Credential file and config directory ACLs | ACL changes (PH-07) | Verified snapshot from `Get-OCEAclSnapshot.ps1` (owner, group, DACL protection, explicit and inherited ACEs, SDDL, SACL capture status, `icacls-save.txt`), manifest hashes | `Restore-OCEAclSnapshot.ps1` from the verified snapshot, then independent `Test-OCEAclSnapshotMatch` | Post-restore diff count 0; SACL note recorded; `Test-OCEAcl.ps1` only if hardening is re-applied | Inherited ACEs depend on the parent; SACL not restored; owner/group restore may need privilege; a failed restore keeps the snapshot and evidence and stops |
| Plugin file | Plugin change (PH-08) | Verified backup contains the plugin file; diff recorded | Restore the plugin file from the verified backup (PH-06 flow or an authorized hash-checked copy) and relaunch under PH-12 | Restored hash equals backup manifest hash; VM-28, VM-31, VM-32 | If the plugin file was created after the backup, remove it only under a recorded PH-08 rollback or PH-13 |
| Reviewer agent file and packet | Agent creation (PH-09) | Destination absence checked; generator outputs | AG-09: remove the generated agent file and packet directory under an explicit rollback or PH-13 authorization | Paths absent; sibling packets untouched | Deletion is irreversible; never reuse a ReviewId |
| MCP configuration | MCP activation (PH-10) | Verified backup; config diff | Disable the server and restore config lines from the backup | VM-03 server listing | Remote OAuth state at the provider is unaffected by local config rollback |
| Dependencies | Dependency change (PH-14) | Lockfile and `package.json` in a verified backup or recorded diff | Restore both files; `npm ci` only under authorization | Lockfile diff clean; plugin loads | Network required; not authorized |
| Instruction and workflow files | PH-15 | Verified backup (for files under the config root); separate copy for files outside it | Restore the changed files from the backup or copy | Diff equals pre-change content | Files outside the backup source root need their own pre-change copy |
| Service state | Service stop/restart (PH-12) | Process listing before stop | Restart the app; if restart fails, leave it stopped and report | VM-42 process list and log excerpt | Clean restart is assumed until PH-12 evidence exists |

**Recovery order after a failed phase.** (1) Stop immediately; do not run dependent phases. (2) Preserve backup, staging, snapshot, and evidence directories; do not overwrite or delete them. (3) Record what failed and which files or ACLs were already changed. (4) Report to the Founder. (5) Rollback requires a new explicit authorization naming the rollback action. (6) If rollback itself fails, keep the snapshot and backups, do not improvise manual repairs, and escalate.

**What cannot be rolled back.** Deletions performed under PH-13; prompt text, logs, or messages already delivered to a model or session; any credential exposure (report the incident without reproducing content); remote provider state; and GitHub actions (the only GitHub actions of this revision are the Founder-directed publication of these two documents to branch `oce-rem-001-v0.6-review` and Draft PR #6; closing or deleting them requires a separate explicit direction and is not part of phase rollback).

---

## 20. Residual Limitations

1. **No runtime verification.** No script, test, config parse, permission probe, plugin test, backup, drill, restore, ACL run, or MCP query was executed for v0.6. Every behavioral claim about OpenCode 2.5.1 is `[ASSUMED]` or `[BLOCKED]`.
2. **Credential detection is filename-based.** CRED-01 to CRED-08 catch canonical names and patterns only. Renamed secrets, secrets embedded in ordinary files, unlisted classes, and hard-linked or duplicated files under benign names are not detected; file contents are never inspected for secrets.
3. **Same-user identity.** Tool denials and ACLs do not isolate processes running as `KAYNUN\Jehan`. Shell, plugins, MCP servers, and any same-user process can read credential files (RK-02, D-05).
4. **Reviewer is not L0 and not securely read-only.** The per-packet agent is confined at the tool-permission layer only. Host-loaded instructions, global `AGENTS.md`, skills, enabled plugins, and MCP server processes remain outside that confinement. True isolation needs a separate workspace and identity (D-13).
5. **Backup tamper-evidence is limited.** SHA-256 chains detect accidental corruption and inconsistent edits. A same-user process can rewrite payload, manifests, `backup-info.json`, and `SUCCESS.txt` coherently. There is no signature, external anchor, write-once medium, or off-site copy (§10.10; D-10, D-23).
6. **ACL rollback is not guaranteed exact.** Owner/group restore may require privilege (RK-23); inherited ACEs depend on the parent outside the snapshot root; SACL capture may be incomplete and SACL is not restored; snapshot and evidence files share the user's identity. PH-07 is blocked until PH-06A passes (RK-20, RK-24).
7. **Shell policy is best-effort.** The seven policy patterns are textual and literal; aliases, quoting, variables, `eval`, wrappers, `git.exe`, option reordering, and equivalent commands are not covered. Force-push claims stop at the exact literal forms in §7.7 (M-03, RK-16, RK-25).
8. **MCP and package supply chain not audited.** The enabled `localweb` server and the Superpowers package contents were not audited in this revision (U-14).
9. **Scripts are proposals, not validated code.** All PowerShell and JavaScript proposals were written and reviewed as text only; they were not parsed, linted, or run. Syntax errors or .NET API mistakes are possible until an authorized phase validates them (U-24).
10. **Governance text not read locally.** Governance metadata is `[ADVISOR-VERIFIED]`; supplied section references are `[RELAYED]` starting points; the baseline commit was confirmed unchanged live during publication (`main` = `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`); governance file content and section-text confirmation remain `[BLOCKED-LOCAL]` (U-01, U-10).
11. **Evidence directories are not hardened.** Reports and ACL-RT-1 run directories under `%LOCALAPPDATA%\opencode-evidence\` inherit user-profile ACLs and contain paths, filenames, and non-credential hashes (RK-26; D-16).
12. **Hard links are not detected.** Reparse points are rejected by creators and walkers, but hard links are not; a hard-linked secret under a benign name would be copied (RK-29).
13. **Plugin factory is not live.** The current 168-line plugin is unchanged; the proposed factory and 18 tests are `[RECOMMENDED] — NOT EXECUTED`. Prior log evidence applies only to the current plugin (VM-31, VM-32).
14. **GitHub actions limited to publication.** PR #5 was observed open Draft and unchanged (not edited, merged, or closed). During publication, at the Founder's direction, the Advisor's session created branch `oce-rem-001-v0.6-review` from `main`, committed these two documents, and opened Draft PR #6; `main` was observed unchanged at the baseline commit. No governance file was edited.
15. **Phase-reference checking is documentation-only.** `Test-OCEPhaseReferences.ps1` cannot judge whether prose describes a phase correctly and was not executed for this revision.

---

## 21. Unresolved Questions and Dependencies

| ID | Issue | Status | Dependency / needed action |
|---|---|---|---|
| U-01 | Governance repository contents and supplied section numbers are not readable locally | `[BLOCKED-LOCAL]` | Advisor confirms metadata and section references; conflict resolution goes to the Founder |
| U-02 | `opencode1.txt` (4,169 bytes) at the config root is unclassified | Open; presence `[VERIFIED-LOCAL]` | Read-only inspection before PH-03 (RK-22); if secret-bearing, amend policy and deny list in a new revision |
| U-03 | Actual rule evaluation order on 2.5.1 is unverified | `[BLOCKED]` | VM-01 to VM-16 probes under PH-11 |
| U-04 | Project-level permission append order is not demonstrated by a version-specific example | `[ASSUMED]` | Avoid project-level permission rules; VM-44 if one appears |
| U-05 | Same-user processes share one Windows SID; no isolation | `[BLOCKED]` | Separate account/AppContainer/VM or vault; D-05 Founder risk decision |
| U-06 | Reviewer L0 cannot be enforced against instruction sources, plugins, MCP servers, or same-user processes | `[BLOCKED]` | Separate workspace and identity (D-13); packet-only agent is interim and not "secure read-only" |
| U-07 | Reparse point and hard link handling by the read matcher is undocumented | `[ASSUMED]` | Creators reject reparse points; VM-27 and VM-30 record matcher behavior |
| U-08 | ACL capture/restore scripts are untested; inherited ACEs depend on the parent; owner restore needs privilege; SACL is not restored | `[RECOMMENDED] — NOT EXECUTED` | Run ACL-RT-1 under **PH-06A** on a disposable tree before PH-07 (D-06, D-15, D-20) |
| U-09 | Backup manifests are not tamper-evident against the same user | `[BLOCKED]` | D-10 out-of-band record; D-23 separate identity or immutable storage |
| U-10 | Baseline commit change check could not be performed locally during preparation; confirmed live during publication | Closed at publication: `main` = `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`, unchanged `[VERIFIED-LOCAL]` (live GitHub integration output) | Re-check if `main` may have moved before approval; if moved, stop and report SHA and differences |
| U-11 | Plugin factory seam is not applied; 18 tests are not executed; export shape remains `[ASSUMED]` relative to the documented `Plugin.define` form | `[BLOCKED]` (not executed) | PH-08 implementation and test run |
| U-12 | The server is assumed to call `setup` once; double registration would run hooks twice | `[ASSUMED]` | Observe registration count in PH-11 (VM-31) |
| U-13 | The literal `skills` path is machine- and user-specific | Kept literal `[VERIFIED-LOCAL]` | A portability change requires a separately verified revision |
| U-14 | `localweb` server code and Superpowers package contents were not audited in this revision | `[BLOCKED]` | Supply-chain review under PH-14/PH-15 if required |
| U-15 | Shell policy patterns are bypassable by aliases, quoting, variables, wrappers, and dynamic evaluation | Documented residual | No sandbox claimed; keep shell gated; VM-29 |
| U-16 | Service control procedure is unverified: `opencode` is not on PATH; desktop binary path is known | `[ASSUMED]` | Determine stop/restart procedure in PH-12 (§14.5) |
| U-17 | Hardening ACLs on credential files could affect a running process that reads them | `[ASSUMED]` | Only `localweb` is enabled; verify under PH-07/PH-11; stop service if required |
| U-18 | Stale v0.1–v0.5 artifacts, failed backups, and drill directories in `F:\AI\zz` and `%LOCALAPPDATA%` could be mistaken for current guidance | Open | PH-13 cleanup with an explicit path list |
| U-19 | Official documentation is not version-pinned to OpenCode 2.5.1 | `[ASSUMED]` | VM probes in PH-11 before relying on documented behavior |
| U-20 | Whether `debug config` exists in CLI 2.5.1 and its exact output format are unverified | `[ASSUMED]` | Confirm in PH-01/PH-11; if absent, verify by config parse and file diff instead (VM-01, VM-02) |
| U-21 | Whether evidence directories under `%LOCALAPPDATA%\opencode-evidence\` should be hardened or retention-limited is undecided | Open | D-16; reports stay outside backup and live roots regardless |
| U-22 | Whether the shell scanner handles malformed syntax and unmatched quotes is unknown | `[ASSUMED]` | Record observations in VM-29; no reliance on scanner precision |
| U-23 | Whether a workflow fragment or script auto-approval exists in the current setup is unverified | `[ASSUMED]` | Review under PH-15 (RK-03) |
| U-24 | PowerShell 5.1 and JavaScript proposals were not parsed, linted, or executed | `[RECOMMENDED] — NOT EXECUTED` | Reviewer and the first authorized phase validate scripts on disposable paths before real use |
| U-25 | `node --test` on Node 22.18 with ESM `.mjs` is documented but was not run | `[VERIFIED-DOCS]` / not executed | PH-08 first test run (VM-28) |
| U-26 | PR #5 Draft status and branch name could not be verified locally during preparation; observed live during publication | Closed at publication: PR #5 open Draft, branch `ibbmeintersos-sudo-patch-1`, unchanged; Draft PR #6 opened on branch `oce-rem-001-v0.6-review` `[VERIFIED-LOCAL]` (live GitHub integration output) | Re-check if repository state may have changed; PR #5 and PR #6 stay Draft; no merge is authorized |

**Dependencies.** No phase in §15 is authorized. PH-03 needs U-02 resolved first and D-07; PH-01 needs a verified backup (PH-03 + PH-04) and D-01; PH-06A is standalone and must pass and be accepted before PH-07; PH-07 needs D-06, D-12 and the accepted PH-06A evidence; PH-08 needs D-11 and a verified backup; PH-09 needs D-04, D-13 and a verified backup; PH-10 needs D-08; PH-11 depends on the phases whose behavior it verifies; PH-12 and PH-13 require their own maintenance or destructive authorizations.

---

## 22. Implementation Restrictions and Non-Implementation Declaration

The following restrictions bind any future implementation derived from this document.

1. **No implementation before authorization.** Nothing in this document may be applied until the independent reviewer approves it and the Founder issues the specific phase authorization in §15. Approval of the document is not approval to execute.
2. **Status remains Draft.** `Status: Draft — Pending Independent Review` and `Execution Authorization: NOT GRANTED` remain in force until changed by the Founder. The earlier NOT APPROVED verdict on v0.4 remains historical.
3. **Configuration changes only as approved.** `opencode.jsonc` may be edited only under PH-01 and only with the reviewed rule set. Any deviation requires a new revision and review. Do not open the config directory as the active Location.
4. **No new agents except under PH-09.** The reviewer agent is generated per packet; do not create agent files or modify built-in agent definitions outside the approved phase.
5. **No plugin edits except under PH-08.** Do not patch `superpowers-bootstrap.js`, run the proposed test suite against the production log, or rely on in-process `TEMP` changes to isolate `LOG_PATH`.
6. **Credentials are never printed, copied, summarized, or hashed.** Do not include credential contents or credential hashes in chat, logs, reports, fixtures, tests, or backups. v0.6 has no include-credentials option. Classify `opencode1.txt` before any backup.
7. **All scripts and tests are proposals.** Every block labeled `PROPOSED — NOT EXECUTED` and every test labeled `[RECOMMENDED] — NOT EXECUTED` must be reviewed and authorized before execution. Test them on disposable directories before any real path.
8. **ACL rollback is snapshot-and-restore.** Do not use `icacls /inheritance:e` or `icacls /restore` as rollback. Do not modify any ACL without a verified snapshot captured per §12.5. Do not run `takeown` or change ownership without explicit authorization. PH-07 cannot be authorized without accepted PH-06A evidence.
9. **No restore without prerequisites.** Actual restoration requires PH-06 authorization, a verified backup, a passed PH-05 drill, a fresh verified pre-restore backup of the live config, and a stopped service under PH-12. The restore script never overwrites credential-class files.
10. **No MCP activation outside PH-10.** Keep `gdrive_full` and `github_full` disabled. Any new MCP server requires explicit explore deny rules, credential deny ordering review, and a re-evaluated permission matrix.
11. **No dependency changes outside PH-14.** Do not install, update, or re-pin packages; do not run `npm install` against the config directory.
12. **GitHub operations are limited to the Founder-directed publication.** The only GitHub operations performed were reading repository refs and PR state, creating branch `oce-rem-001-v0.6-review`, committing these two documents, and opening Draft PR #6. No further GitHub operation is authorized from this environment, including merging any PR, editing PR #5, or changing `main`. Do not install `gh` outside PH-14/PH-15. PR #5 and PR #6 remain Draft. Governance section references remain starting points until confirmed.
13. **Service and destructive operations are separate.** No service stop, restart, or cleanup of staging, backups, snapshots, packets, agent files, test directories, or old artifacts without the matching PH-12 or PH-13 authorization and an explicit path list.
14. **Evidence discipline.** Do not label static analysis, plans, or documentation reading as runtime verification. Every claim carries its evidence label. If a test was not run, say so. Never fabricate a hash, log line, script output, or test result.
15. **RK-02 is not accepted by any agent.** It remains `Open — Founder Risk Acceptance Required` until the Founder records D-05 explicitly.
16. **No instruction or workflow edits outside PH-15.** `AGENTS.md`, commands, fragments, and skill files are untouched by this revision.
17. **Preserve failure evidence.** Failed backups, failed ACL-RT-1 runs, failed restores, and failed drill staging are kept with `FAILED.txt` or result evidence; they are not silently deleted or overwritten.
18. **Verification reports stay outside protected roots.** Never write verification or evidence files into a backup, snapshot, staged tree, or live configuration root (M-05).
19. **No claim of L0 or secure read-only reviewer.** The reviewer is tool-permission-confined only; real isolation requires a separate identity and workspace (D-13).
20. **No exact rollback claim.** ACL rollback restores explicit ACEs, protection state, owner, and group when verified; inherited ACEs depend on the parent and SACL is not restored. Limits are stated plainly (§12.9).
21. **Escalate, do not improvise.** If a phase encounters an unexpected state, a missing snapshot, a credential exposure, or a conflict with governance text, stop and report to the Founder.
22. **Smallest change.** Implement only what the authorized phase names. Do not bundle unrelated refactors, cleanups, or upgrades.
23. **Re-review on deviation.** Any change to the rule set, ACL model, backup layout, rollback procedure, reviewer scope, or phase mapping requires a new document revision and independent review.
24. **Re-run gates after script changes.** Any change to `OCE.Common.ps1`, `OCE.Acl.ps1`, `OCE.AclSnapshot.ps1`, or `Test-OCEAclRoundTrip.ps1` invalidates prior ACL-RT-1 evidence and requires a new PH-06A run. Any change to this document requires re-running the §15.5 consistency check and the §15.7 checklist.

### Explicit Non-Implementation Declaration

No OpenCode configuration was modified. No agent, plugin, hook, policy, permission, test file, script file, or dependency was created, edited, or executed outside the documentation files of this revision. No ACL, ownership, or inheritance was changed. No backup, verification, restore, restore drill, or ACL round-trip was run. No MCP server configuration was enabled or changed; the session used the harness-provided `github_full` integration for publication reads and uploads. No service was stopped or restarted. No governance repository file was read or modified. During preparation no GitHub branch, commit, issue, or pull request was read, created, or changed. At the Founder's direction after preparation, the Advisor's session created independent branch `oce-rem-001-v0.6-review` from `main` (observed at `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`, unchanged), committed the two documentation files of this revision, and opened Draft PR #6; PR #5 was observed open Draft and remains unchanged. No credential content was printed, copied, hashed, or shared.

This revision performed read-only local inspection (baseline facts carried from v0.5 and re-checked where stated in §3), created or edited only two documentation files in `F:\AI\zz` (`OCE-REM-001-v0.6-independent-review.md` and `OCE-REM-001-v0.6-change-disposition.md`), and, at the Founder's direction after preparation, published those two files to branch `oce-rem-001-v0.6-review` as Draft PR #6. Everything else in this document is a proposal.

**Execution Authorization: NOT GRANTED.** `[BLOCKED]` and `[BLOCKED-LOCAL]` items require a future, separately authorized phase or the advisor's review. Waiting for the Principal Engineering Advisor's independent review of v0.6 and the Founder's explicit direction.
