# OCE-REM-001 v0.5 — Corrective Revision Package

```
Document ID: OCE-REM-001
Version: 0.5
Status: Draft — Pending Independent Review
Execution Authorization: NOT GRANTED
Owner: Founder
Independent Reviewer: Principal Engineering Advisor
Prepared: 2026-12-17
Supersedes: OCE-REM-001 v0.4
Previous Review Verdict: NOT APPROVED — REVISION REQUIRED
Target Environment: OpenCode Desktop/CLI v2.5.1 on Windows
Task Type: Documentation Revision Only
```

**Governance access distinction.** The advisor has GitHub connector access. This local environment does not: `gh` is not installed `[VERIFIED-LOCAL]`, the workspace is not a Git repository `[VERIFIED-LOCAL]`, and the GitHub MCP server is disabled in `opencode.jsonc` `[VERIFIED-LOCAL]`. The governance commit and document metadata below are therefore `[ADVISOR-VERIFIED]`; their contents were not read locally. This local limitation is not evidence that the advisor cannot access GitHub. No governance section text is claimed as inspected.

---

## 1. Document Metadata and Revision History

| Version | Date | Summary | Status |
|---|---|---:|---|
| 0.1 | 2026-12-17 | Initial six-file review | Superseded |
| 0.2 | 2026-12-17 | Revision after first NOT-APPROVED verdict | Superseded |
| 0.3 | 2026-12-17 | Full revised package, second review round | Superseded |
| 0.4 | 2026-12-17 | Corrective revision: B-01…B-04, M-01…M-10 | Superseded |
| 0.5 | 2026-12-17 | Corrective revision: B-05…B-07 and all v0.4 findings | **Current — Draft** |

**Revision history notes.**

- v0.5 is a targeted corrective revision. It does not re-open settled items unless a v0.4 defect requires it.
- The v0.4 verdict `NOT APPROVED — REVISION REQUIRED` remains the operative review verdict.
- Approval of this document would authorize review, not implementation. Every consequential phase has its own Founder gate in §14.
- The document uses the evidence labels defined in §4. No label is used to imply runtime verification unless actual execution evidence exists.

**Governance baseline `[ADVISOR-VERIFIED]`:** repository `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance`, authoritative branch `main`, latest advisor-verified commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d`.

---

## 2. Executive Summary

v0.5 addresses the three new blocking findings (B-05 credential protection, B-06 permission precedence matrix, B-07 reviewer scope) and the complete set of v0.4 findings. No remediation was implemented. No configuration, ACL, plugin, agent, MCP integration, dependency, or GitHub repository was changed.

**Headline corrections.**

- **B-05:** Twelve credential files were located by read-only inspection. v0.5 proposes explicit deny rules for each absolute path, scoped patterns for renamed or copied credentials, and a relative-path fail-safe for the case where the config directory itself is the active Location. It explains path normalization, last-match precedence, agent/project override risk, and the limits of permission rules against shell, plugins, MCP servers, and same-user processes. It does not claim complete credential isolation.
- **B-06:** The v0.4 matrix was recalculated from the documented rule order and the exact proposed rules. The global `* ask` rule overrides every built-in policy; explicit agent compensations restore the intended built-in denials and the build/plan question allowance. The previously incorrect rows are corrected: build/plan question become `A→K→A`; general/explore question become `D→K→D`; explore subagent becomes `D→K→D`; compaction question becomes `A→K→K`.
- **B-07:** The reviewer no longer receives `read * allow` or `glob * allow`. It receives a `* deny` baseline, one path-scoped read allow for an assigned review packet, and later credential-class denies. `grep`, `glob`, `shell`, `edit`, `subagent`, `skill`, MCP, Code Mode, web access, and question are denied. The document states plainly that the permission model can enforce a file-read allowlist, but cannot enforce L0 information scope against instruction sources, plugins, MCP servers, or same-user processes.
- **Backup:** The backup payload is isolated under `data/`; manifests, logs, and markers live under `_meta/` and are never enumerated as payload. This replaces filename-based `manifest.csv` exclusion with exact artifact separation. Source and destination manifests are compared by relative path, length, and SHA-256; source drift during the backup is detected; any failure marks the backup invalid and leaves it quarantined.
- **ACL:** The backup DACL grants SYSTEM, Administrators, and the designated user, with inheritance disabled and ownership checked. The rollback design captures the prior SDDL, owner, group, protection state, explicit ACEs, and a recursive `icacls /save` snapshot; it restores and verifies the prior state instead of using `icacls /inheritance:e` as a substitute.
- **Plugin harness:** The duplicate test invokes the same hook twice on marker-free content and asserts exactly one marker; a second case starts with two markers and asserts no third. The harness uses a factory-injected log path and a fixture skill file, so it does not depend on environment-variable timing or write to the production log. All tests are `[RECOMMENDED] — NOT EXECUTED`.
- **Governance and phases:** Governance metadata is `[ADVISOR-VERIFIED]`; local retrieval is `[BLOCKED-LOCAL]`. Fifteen consequential phases (PH-01 to PH-15) each have a separate Founder gate. RK-02 remains `Open — Founder Risk Acceptance Required`.

**Residual limitations that prevent an approval claim.** Same-user processes share one Windows identity; permission rules do not isolate them. The reviewer's L0 scope cannot be fully enforced in the current architecture. ACL rollback of inherited ACEs is not proven. Manifest integrity is not tamper-proof against the same user. The official documentation describes V2 behavior but is not version-pinned to 2.5.1. These are documented in §20, not hidden.

---

## 3. Current Environment Baseline

All items in this section are `[VERIFIED-LOCAL]` unless another label is shown. No credential contents are reproduced. The only content-level inspection of a credential file was reading the key name `password` from `service.json`; its value was not printed.

### 3.1 Platform and OpenCode

| Item | Observed value | Evidence |
|---|---|---|
| Platform | Windows, user `KAYNUN\Jehan` | ACL output `[VERIFIED-LOCAL]` |
| OpenCode CLI version | `2.5.1` | `opencode-cli.version` |
| CLI path | `C:\Users\Jehan\AppData\Local\Programs\@opencode-aidesktop\resources\opencode-cli.exe` | File inspection |
| CLI on PATH | No | `Get-Command opencode` returned nothing |
| Node.js | `22.18.0` at `C:\Program Files\nodejs\node.exe` | `Get-Command node` |
| Workspace | `F:\AI\zz`, not a Git repository | `Test-Path .git` = false |
| GitHub CLI | Not installed | `Get-Command gh` returned nothing |
| Backup root | `%LOCALAPPDATA%\opencode-backups` does not exist | `Test-Path` = false |

### 3.2 Configuration and integrations

| Item | Observed value | Evidence |
|---|---|---|
| Config file | `C:\Users\Jehan\.config\opencode\opencode.jsonc` | File read |
| Top-level `permissions` | Absent | File read |
| Top-level `agents` | Absent | File read |
| Top-level `policies` | Absent | File read |
| `formatter` | `true` | File read |
| `experimental.todo` | `true` | File read |
| `skills` | Literal path `C:/Users/Jehan/.config/opencode/node_modules/superpowers/skills` | File read |
| `localweb` MCP | Enabled, local `node` server | File read |
| `gdrive_full` MCP | Disabled | File read |
| `github_full` MCP | Disabled | File read |
| `AGENTS.md` | Present; global Arabic-reply and safety instructions | File read |
| Superpowers package | `7.0.2`, resolved to commit `22f0b463e7a5e579904dd6211a520321035526f7` | `package-lock.json` |

### 3.3 Plugin baseline

| Item | Observed value | Evidence |
|---|---|---|
| Plugin file | `C:\Users\Jehan\.config\opencode\plugins\superpowers-bootstrap.js` | File read |
| Hooks registered | `context`, `compaction`, `generate` | Log lines at `2026-12-16T21:09:58Z` and later |
| Loaded version | `2.5.1`, bootstrap bytes `3878` | Log line `loaded` |
| Child-session evidence | `skip-child` for `ses_d7ed9fef5ffepxknHZeuiOTVRd` | Log line |
| Injection evidence | Multiple `injected` lines, including session `ses_d7f4e0385ffeEwd0gcp3LxHFFC` | Log lines |
| Log path | `%TEMP%\opencode\superpowers-bootstrap.log` | Source and file inspection |
| Log size / last write | `17,112` bytes; `2026-12-17 03:25:15` local | File inspection |
| Fail-open behavior | `isChildSession` catch returns `false` | Source read `[VERIFIED-LOCAL — STATIC]` |
| Module-scope writes | None observed in source; paths and constants only | Source read `[VERIFIED-LOCAL — STATIC]` |

The log is local runtime evidence of prior plugin loading and injection. It is not evidence that the proposed corrected harness has been executed.

### 3.4 Credential inventory (paths and sizes only)

The following files were located under the OpenCode config root. No file contents are reproduced.

| # | Canonical absolute path | Size (bytes) | Classification |
|---:|---|---:|---|
| 1 | `C:\Users\Jehan\.config\opencode\service.json` | 64 | Contains key `password` (value not read) |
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

**Additional files considered.** `C:\Users\Jehan\.config\opencode\opencode1.txt` (4,169 bytes) is not classified as a credential by filename or location. It was not read and is marked **unresolved**: inspect before any backup. `cli.json` (779 bytes) is treated as configuration, not a credential. No `.env`, `.pem`, `.key`, `.pfx`, or `.p12` files were found under the searched roots. The search covered `%USERPROFILE%\.config\opencode`, `%APPDATA%\opencode`, `%LOCALAPPDATA%\opencode`, and `%TEMP%\opencode` to depth 5. It was not an exhaustive search of the entire user profile.

### 3.5 ACL baseline

| Path | Owner | Inheritance disabled | Allow ACEs observed |
|---|---|---|---|
| `C:\Users\Jehan\.config\opencode` | `KAYNUN\Jehan` | No | `SYSTEM`, `Administrators`, `KAYNUN\Jehan` (all inherited) |
| `C:\Users\Jehan\.config\opencode\mcp` | `KAYNUN\Jehan` | No | `SYSTEM`, `Administrators`, `KAYNUN\Jehan` (all inherited) |

The credential directories are not ACL-hardened beyond the inherited user-profile ACL. The backup root does not exist, so its proposed DACL has not been applied or tested.

### 3.6 Official documentation retrieved

The following official pages were fetched read-only on 2026-12-17: `/docs/permissions/`, `/docs/agents/`, `/docs/plugins/`, and `/docs/config/`. They describe the V2 permission model (`permissions`, `shell`, `subagent`). The pages do not state a version number. The documented behavior is `[VERIFIED-DOCS]`; exact applicability to v2.5.1 is `[ASSUMED]`. No runtime probe was executed to close that gap.

---

## 4. Evidence Classification and Limitations

### 4.1 Labels used

| Label | Meaning |
|---|---|
| `[ADVISOR-VERIFIED]` | Supplied by the independent advisor; not independently verified in this environment. Used for the governance commit and document metadata. |
| `[VERIFIED-LOCAL]` | Actual local inspection in this environment: file read, command output, or log line. It does not imply runtime behavior unless stated. |
| `[VERIFIED-LOCAL — STATIC]` | Derived qualifier: static source inspection only. It is never runtime verification. |
| `[VERIFIED-DOCS]` | Derived qualifier: directly read from the official OpenCode documentation on 2026-12-17. Documentation evidence, never runtime verification on v2.5.1. |
| `[RELAYED]` | Relayed from v0.4, a prior session, or a third party; not re-inspected here. |
| `[ASSUMED]` | Reasoned assumption; not verified. |
| `[RECOMMENDED]` — NOT EXECUTED | Proposed design, test, or command; not run. The label is `[RECOMMENDED]`; every use in this document carries the `— NOT EXECUTED` qualifier. |
| `[BLOCKED-LOCAL]` | Cannot be verified locally because the required local access is absent. |
| `[BLOCKED]` | Requires a future, separately authorized phase; not executed here. |

The seven labels required for this revision are `[ADVISOR-VERIFIED]`, `[VERIFIED-LOCAL]`, `[RELAYED]`, `[ASSUMED]`, `[RECOMMENDED]`, `[BLOCKED-LOCAL]`, and `[BLOCKED]`. The two derived qualifiers (`[VERIFIED-LOCAL — STATIC]` and `[VERIFIED-DOCS]`) only narrow `[VERIFIED-LOCAL]`-class evidence; they never stand for runtime verification or for an executed test.

### 4.2 Rules

1. A statement is tagged at the point of use, not only in a summary table.
2. `[VERIFIED-LOCAL]` is not used for a test result unless the test actually ran and its output is available. Counting tests in source is `[VERIFIED-LOCAL — STATIC]`, not a passing test run.
3. `[VERIFIED-DOCS]` is not used for product behavior on v2.5.1 when the documentation is not version-pinned. The version-parity statement is `[ASSUMED]`.
4. `[ADVISOR-VERIFIED]` is not used for anything the advisor did not explicitly supply. Governance section contents are not claimed.
5. No execution log, hash, test result, or verification output is fabricated.
6. Secrets are not printed. Credential files are identified by path, size, and filename class; contents are not reproduced.

### 4.3 Reclassification of v0.4 claims

| v0.4 claim | v0.5 treatment |
|---|---|
| Plugin unit inventory is 13 tests `[VERIFIED-LOCAL]` | Reclassified as a `[VERIFIED-LOCAL]` static count of the v0.4 code. No suite was executed. The corrected v0.5 inventory is 16 proposed tests, all `[RECOMMENDED] — NOT EXECUTED`. |
| Plugin source behavior (marker detection, wrapper handling) `[VERIFIED-LOCAL]` | Reclassified as `[VERIFIED-LOCAL — STATIC]`. It is source inspection, not runtime evidence. |
| Hook registration and child-skip log lines `[VERIFIED-LOCAL]` | Retained as `[VERIFIED-LOCAL]` because the log lines are present and inspectable. They evidence prior loading, not the corrected harness. |
| `Plugin.define` is the documented form `[ASSUMED]` | Retained as `[ASSUMED]`. The installed package source was not available for inspection. |
| Reviewer is "secure read-only" | Withdrawn. The reviewer is not described as secure read-only. Runtime evidence is `[BLOCKED]`. |
| `%USERPROFILE%` expansion in permission resources | Withdrawn as an assumption. The proposed rules use `~`/`$HOME`, which the documentation explicitly expands for `read`, `edit`, and `external_directory` `[VERIFIED-DOCS]`. The `skills` field keeps the verified literal absolute path. |
| Global `* ask` matrix results | Corrected in §7. Several v0.4 cells did not apply the global rule. |

### 4.4 Limitations of this revision

- No runtime test, plugin execution test, configuration parse, ACL change, backup, restore, or MCP activation was performed.
- No GitHub repository was read locally; governance contents are not verified.
- No credential contents were reproduced. `service.json` key names were read; values were not.
- The credential search was targeted, not an exhaustive disk scan.
- The official documentation is not version-pinned to 2.5.1.
- The reviewer's L0 scope cannot be fully proven in the current architecture.
- ACL rollback and manifest integrity have unresolved Windows and same-user limitations.

---

## 5. Corrected Configuration Proposal

> **PROPOSED — NOT APPLIED.** This section is documentation only. It does not modify `opencode.jsonc`. Every rule below is a proposal for review.

### 5.1 Design intent

The proposal has four goals:

1. Keep a conservative `ask` baseline for actions that are not explicitly allowed.
2. Allow routine reads and globbing without prompting, while denying credential material and sensitive environment files.
3. Restore the built-in agent restrictions that the global `* ask` would otherwise loosen.
4. Keep MCP servers disabled and keep the existing skills path literal, avoiding an unverified path-expansion dependency.

The documented evaluation order is: built-in base policy, shipped-agent policy, global rules, then agent-specific rules. The last matching rule wins. Agent rules are appended after global rules; they do not replace the global array. A custom subagent uses its own permissions, not a subset of its parent's permissions. `[VERIFIED-DOCS]`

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
    // 1. Global ask baseline. This overrides every built-in policy that
    //    precedes it. Later rules and agent compensations restore intent.
    { "action": "*", "resource": "*", "effect": "ask" },

    // 2. External-path gate. Applies before read/edit for paths outside
    //    the active Location and worktree.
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

    // 3b. Scoped patterns for renamed or copied credential files under the
    //     config root. * matches zero or more characters, including /.
    { "action": "read", "resource": "~/.config/opencode/*/tokens.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/*/token.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/*/client.json", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/*/auth.txt", "effect": "deny" },
    { "action": "read", "resource": "~/.config/opencode/*/service.json", "effect": "deny" },

    // 3c. Relative fail-safe. If the config directory itself is the active
    //     Location, read resources are location-relative and the absolute
    //     denies above may not match. These exact relative paths close that
    //     gap. They intentionally over-block the same paths in other projects.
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

    // 4. Glob allow. Names only; it does not read contents. The reviewer
    //    agent in §8 does not receive this allow.
    { "action": "glob", "resource": "*", "effect": "allow" },

    // 5. Risky actions remain ask. These explicit rules document intent;
    //    the global baseline already makes them ask.
    { "action": "grep", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "webfetch", "resource": "*", "effect": "ask" },
    { "action": "websearch", "resource": "*", "effect": "ask" },
    { "action": "subagent", "resource": "*", "effect": "ask" },
    { "action": "skill", "resource": "*", "effect": "ask" }
  ],

  "agents": {
    // Restore the built-in question allowance for the two primary agents.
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
    // Restore the built-in denials loosened by the global ask baseline.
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
    // Restore the built-in all-deny policy after the global read/glob allows.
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

- **Global `* ask`.** It catches every action not explicitly allowed later, including future tools. It also overrides all built-in policies, including built-in denials. That is why the agent compensations in §5.2 are mandatory, not optional. The matrix in §7 evaluates the exact order.
- **Global `read * allow`.** Routine reads are allowed. The credential denies and environment-file denies come after it. The last match wins, so the denies prevail.
- **Global `glob * allow`.** Globbing returns names, not contents. It is allowed for usability. The reviewer does not receive it. A glob of the config root can still reveal credential filenames; this is a metadata leak, not a content leak, and is documented in §6.6.
- **Global `grep * ask`.** `grep` is matched on the regular expression, not the search path. It cannot be path-scoped reliably. Making it `ask` is a speed bump, not a boundary. The reviewer denies it entirely. `[VERIFIED-DOCS]`
- **No global `question` or `execute` allow.** The build and plan agents receive a scoped `question allow`; the general and explore agents receive `question deny`; compaction remains at the global `ask`. Code Mode (`execute`) remains `ask` for build/plan/general/compaction and `deny` for explore/title/summary. This avoids the v0.4 error of a global allow overriding built-in denials.
- **No global Git allows.** `git status` is not allowed; it can execute repository-configured `core.fsmonitor` and may write the index. `git branch --show-current` is also not allowed. Any Git allow remains a Founder decision after evidence.
- **Policies.** The policies hard-deny force-push, repository deletion, visibility changes, `reset --hard`, and `clean -f*` after rules and saved approvals. They never grant access. The scanner is best effort; see §7.7.

### 5.4 Path forms and matching

- `read` resources are a location-relative internal path or a canonical absolute external path `[VERIFIED-DOCS]`.
- For `read`, `edit`, and `external_directory`, a leading `~`, `~/`, `$HOME`, or `$HOME/` is expanded at configuration load `[VERIFIED-DOCS]`. The proposed rules use `~` for absolute credential paths and `$HOME` for the plan directory.
- Backslashes are normalized to forward slashes; matching is case-insensitive on Windows `[VERIFIED-DOCS]`. `C:\Users\Jehan\...`, `C:/Users/Jehan/...`, and `~/.config/opencode/...` resolve to the same normalized path.
- `*` matches zero or more characters, including `/`; `?` matches exactly one character; other characters are literal `[VERIFIED-DOCS]`.
- A path that leaves the active Location through `..` is canonicalized before matching; an external path is checked against `external_directory` before its `read` rule `[VERIFIED-DOCS]`.
- The config directory can itself be the active Location. In that case the credential files are internal and the `read` resource is location-relative. The relative fail-safe rules in §5.2 close that gap. They intentionally block the same exact relative paths in any project; this is a documented over-block, not a claim of perfect scoping.
- Symlinks, junctions, and hard links are not documented as resolved by the matcher. A link inside an allowed directory could point at a credential file. The backup and review-packet procedures reject reparse points; the read permission alone does not. This remains unresolved (§20).

### 5.5 What this proposal does not do

- It does not change `opencode.jsonc`.
- It does not change ACLs, ownership, or inheritance.
- It does not create the reviewer agent.
- It does not patch the plugin.
- It does not enable MCP servers.
- It does not install or update dependencies.
- It does not prove that v2.5.1 evaluates the rules exactly as the documentation describes. That requires runtime verification in an authorized phase.

### 5.6 Skills path

The current `skills` entry is the literal path `C:/Users/Jehan/.config/opencode/node_modules/superpowers/skills`. The proposal keeps it unchanged. This removes the v0.4 `%USERPROFILE%` expansion uncertainty. If a future revision uses `{env:USERPROFILE}` or `~`, that substitution must be runtime-verified before adoption; `{env:...}` substitution is documented for config strings `[VERIFIED-DOCS]`, but acceptance by the `skills` field on 2.5.1 is `[ASSUMED]`.

---

## 6. Credential Protection Design

### 6.1 Canonical paths

Table 3.4 lists the twelve identified files and their canonical absolute paths. The proposed rules use the `~/.config/opencode/...` form, which expands to `C:/Users/Jehan/.config/opencode/...` `[VERIFIED-DOCS]`. The resolved absolute paths are:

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

No path was invented. Each path was observed by read-only enumeration. `service.json` was found to contain the key name `password`; its value was not read. `client.json` files were not content-inspected; they are treated as sensitive because they sit beside token files and carry OAuth client metadata. `auth.txt` was not content-inspected; it is treated as authentication material.

### 6.2 Deny strategy

The proposed configuration uses three layers:

1. **Exact absolute paths** for all twelve files. This is the primary control.
2. **Scoped patterns** under `~/.config/opencode/*/` for `tokens.json`, `token.json`, `client.json`, `auth.txt`, and `service.json`. This catches renamed or copied credentials under the config root without matching unrelated files outside it.
3. **Exact relative paths** for the same twelve files. This covers the case where the config directory is the active Location and `read` resources are location-relative. It intentionally over-blocks those exact relative paths in other projects.

The global `read * allow` precedes all denies; the last matching rule wins, so the denies prevail for matching paths. `[VERIFIED-DOCS]`

### 6.3 Overlapping rules and precedence

- Rules are evaluated in order; the last matching rule wins `[VERIFIED-DOCS]`.
- Built-in base and shipped-agent rules come first; global rules next; agent rules last `[VERIFIED-DOCS]`.
- A later agent rule or project rule can override a global deny. The baseline avoids this for the built-in agents by not giving them a later `read` allow. The reviewer uses a `* deny` baseline and a single packet read allow, so its global deny is not overridden. Any future agent that adds a later `read` allow must repeat the credential denies after that allow. This is a process control, not a technical guarantee.
- Saved approvals are project-scoped allow rules appended after configured rules. They can turn an `ask` into an `allow`; they never override a configured `deny` `[VERIFIED-DOCS]`.
- Policies hard-deny after rules and saved approvals. They never grant access `[VERIFIED-DOCS]`.
- When an operation checks several resources, any `deny` denies the operation; otherwise any `ask` asks; otherwise it is allowed `[VERIFIED-DOCS]`.

### 6.4 Path normalization and Windows matching

- Forward and backward slashes are normalized; matching is case-insensitive on Windows `[VERIFIED-DOCS]`. `TOKENS.JSON`, `Tokens.Json`, and `tokens.json` under a differently cased directory all match.
- `~`/`$HOME` expansion applies to `read`, `edit`, and `external_directory` resources `[VERIFIED-DOCS]`. It does not apply to `shell` resources, which remain raw command text.
- `*` spans `/`, so `~/.config/opencode/*/tokens.json` matches any depth under the config root, not only one directory level.
- A relative path is resolved against the active Location, not the config file directory. A path outside the Location is canonicalized and checked against `external_directory` first.
- The relative fail-safe rules are exact path matches, not basename wildcards. They do not block every `client.json` in every project; they block the specific relative paths observed under the config root.
- Reparse points and hard links are not addressed by the documented matcher. This is an unresolved bypass class.

### 6.5 What the rules do not protect

| Channel | Why the deny rules are insufficient | Required control |
|---|---|---|
| `shell` | Runs with the host user's filesystem authority; `Get-Content`, `type`, or a script can read any file the user can read. | Do not allow shell; ACL/separate identity. The proposal keeps shell at `ask`, not `allow`. |
| Plugins | Run in the server process with host filesystem authority; permission rules do not sandbox them. | Trusted plugin supply chain; separate account/container. |
| MCP servers | Local servers run as the same user and can read files independently of the tool permission check. | Keep servers disabled; least-privilege credentials; separate identity. |
| Same-user processes | All agents, plugins, MCP servers, and subprocesses share one Windows SID. ACLs do not isolate them. | Separate Windows account, AppContainer/sandbox, or vault-mediated access. |
| Content-level secrets | A permitted read of a project file containing an embedded key or token is not blocked by filename rules. | Secret scanning, code review, keep secrets out of projects. |
| Config directory as Location | Internal paths are location-relative; absolute denies may not match. | Relative fail-safe rules; do not open the config directory as a project. |
| Later agent/project allow | A later `read * allow` can override a global deny. | Repeat denies in the later agent; managed/system policy; review every agent. |
| Symlinks/junctions/hard links | The matcher's treatment is undocumented; a link can point at a denied file. | Reject reparse points in packet/backup creation; runtime test. |
| Model/provider | Anything an allowed read returns can be sent to the model provider. | Data classification; provider policy; do not read secrets. |

**Conclusion.** The proposed permission rules reduce accidental credential reads through the `read` tool. They do not provide complete credential isolation. The only genuine boundary against same-user processes is a separate security identity or a sandbox, neither of which is configured or authorized here. `[BLOCKED]`

### 6.6 Credential handling policy

- Do not copy credentials into projects, review packets, backups, or logs by default.
- Do not print credential contents in chat, test output, or reports.
- If exposure is suspected, rotate the affected credentials through the provider's own flow. Rotation is not authorized by this document.
- `service.json`, `client.json`, `tokens.json`, `token.json`, and `auth.txt` are treated as secret-bearing regardless of whether a particular file currently contains a live secret.
- `opencode1.txt` is unclassified. Inspect it read-only before backup; if it contains credentials, add it to the deny and exclusion policy.

---

## 7. Complete Permission Precedence Matrix

### 7.1 Evaluation order

The documented order is `[VERIFIED-DOCS]`:

1. Built-in base policy: `* allow`, `.env ask`, `.env.* ask`, `.env.example allow`.
2. Shipped-agent policy.
3. Global top-level `permissions`, in array order.
4. Project-level permissions, if any. None exist in this baseline.
5. Agent-specific `permissions`, in array order.
6. Saved approvals: project-scoped allow rules appended after configured rules. They can turn `ask` into `allow`; they never override a configured `deny`.
7. Policies: hard-deny after rules and saved approvals. They can turn `allow` or `ask` into `deny`; they never grant.

The last matching rule wins. Agent rules are appended after global rules; they do not replace the global array. A custom subagent uses its own permissions, not a subset of its parent's. `[VERIFIED-DOCS]`

**Project-level uncertainty.** The documentation states that lower-priority configuration is loaded first, global rules are appended next, and agent rules last, but it does not provide a version-pinned example for a project-level `permissions` array. The matrix below evaluates the proposed global + agent rules only. A project-level rule that appends a later `read` allow could override a global credential deny. That is a residual risk, not a solved problem. `[ASSUMED]`

### 7.2 The global `* ask` rule

The global `* ask` is the first global rule. It overrides every built-in policy that precedes it:

- Built-in `allow` becomes `ask` unless a later global or agent rule allows it.
- Built-in `deny` becomes `ask` unless a later global or agent rule re-denies it.

This is why the matrix cannot be copied from v0.4. The v0.4 matrix left several question rows at `A→A→A` or `D→D→D`, as if the global rule did not apply. It also left `explore` subagent at `D→K→K` without a compensation. Those cells were wrong.

The compensations in §5.2 are:

| Agent | Compensation | Effect |
|---|---|---|
| build | `question allow` | Restores the built-in question allowance. |
| plan | `question allow`; `edit deny`; `edit allow` for `$HOME/.opencode/plan/*` | Restores the built-in question allowance and edit restriction, including the plan-file exception. |
| general | `question deny`; `subagent deny` | Restores the built-in denials. |
| explore | `edit deny`; `question deny`; `execute deny`; `subagent deny`; `skill deny`; `localweb_* deny`; MCP resource denies; `generate_image deny` | Restores the built-in "deny everything except shell, reads, globs, grep, web fetches, web searches, and external directories" policy for every known denied action. |
| title / summary | `* deny` | Restores the built-in all-deny policy after the global read/glob allows. |
| compaction | none | The global `ask` remains. This is stricter than the built-in base allow and is acceptable for a hidden maintenance agent. |

### 7.3 Matrix

Legend: **A** = allow, **K** = ask, **D** = deny. Cell format: `built-in → after global rules → after agent rules`. `title` and `summary` are combined because they share the built-in all-deny policy. `K` may become `A` only through a saved project approval; `D` cannot be overridden by a saved approval. Policies can turn `A` or `K` into `D` after all rules.

| Action | build | plan | general | explore | title / summary | compaction |
|---|---|---|---|---|---|---|
| `read` (normal files) | A→A→A | A→A→A | A→A→A | A→A→A | D→A→D | A→A→A |
| `read` (.env, .pem, .key, credentials) | D¹ | D¹ | D¹ | D¹ | D¹ | D¹ |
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

1. The global `read * allow` would allow these paths, but the later `.env`, `.pem`, `.key`, `.pfx`, `.p12`, and credential denies win. `.env.example` is allowed because its allow follows the `.env.*` deny. The 12 credential paths are denied in absolute, scoped-pattern, and relative forms.
2. Plan's `edit` is `D` for normal files and `A` for files under `$HOME/.opencode/plan/*`, because the plan-specific allow is the last matching rule.
3. Explore's MCP denial covers the currently enabled `localweb` tools via `localweb_*`, plus `opencode_list_mcp_resources` and `opencode_read_mcp_resource`. If a new MCP server is enabled, it needs its own explore deny rule; this is a phase gate, not an automatic protection.

### 7.4 Row-by-row correction of the flagged v0.4 rows

| Row | v0.4 result | Correct result | Why |
|---|---|---|---|
| build / question | A→A→A | **A→K→A** | Built-in build allows questions. The global `* ask` matches next and changes it to `ask`. The build agent's `question allow` is last and restores `allow`. v0.4 ignored the global rule. |
| plan / question | A→A→A | **A→K→A** | Same as build. Plan's `question allow` is last. |
| general / question | D→D→D | **D→K→D** | Built-in general denies questions. The global `* ask` loosens it to `ask`. The general agent's `question deny` is last and restores `deny`. v0.4 ignored the loosening step. |
| explore / question | D→D→D | **D→K→D** | Same as general. Explore's `question deny` is last. |
| explore / subagent | D→K→K | **D→K→D** | Built-in explore denies subagents. The global `* ask` loosens it to `ask`. v0.4 did not add an explore subagent compensation. v0.5 does. |
| compaction / question | A→A→A | **A→K→K** | Built-in compaction keeps the base allow. The global `* ask` changes it to `ask`. There is no compaction compensation, so it remains `ask`. v0.4 ignored the global rule. |

### 7.5 Other corrections in the matrix

- **Explore `execute`:** Built-in explore denies everything except its allowed set, so `execute` is `D`. The global `* ask` would loosen it to `K`; v0.5 adds `execute deny`, giving `D→K→D`. v0.4 showed `A→K→K`, which was wrong.
- **Explore `skill`:** Built-in `D`; global `K`; v0.5 `skill deny` gives `D→K→D`. v0.4 showed `A→K→K`, which was wrong.
- **Explore MCP:** Built-in `D`; global `K`; v0.5 denies `localweb_*` and the MCP resource actions, giving `D→K→D`. v0.4 showed `A→K→K`, which was wrong.
- **Explore `generate_image`:** Built-in `D`; global `K`; v0.5 denies it, giving `D→K→D`. The v0.4 matrix omitted the row.
- **Title/summary:** Built-in `D` for all actions. The global `* ask` and the global read/glob allows would loosen read/glob to `A` and the rest to `K`. The `* deny` compensation is last and restores `D` for every row.
- **Build/plan/general/compaction `execute`:** Built-in `A`; global `K`; no compensation. The result is `K`, which is stricter than built-in. This is intentional. Code Mode remains permission-gated.
- **Build/plan/compaction `subagent`:** Built-in `A`; global `K`; no compensation. The result is `K`, stricter than built-in. General and explore are re-denied.
- **Build/plan/general/compaction `skill`:** Built-in `A`; global `K`; no compensation. The result is `K`, stricter than built-in. Explore is re-denied.
- **Explore `shell`, `webfetch`, `websearch`, `external_directory`:** Built-in `A`; global `K`; no compensation. The result is `K`, stricter than built-in. This is deliberate: explore's shell and web access remain gated.
- **Explore `grep`:** Built-in `A`; global `K`; no compensation. The result is `K`. This is deliberate because `grep` can read any file the process can read and its resource is the regex, not the path. `[VERIFIED-DOCS]`

### 7.6 Saved approvals and hard-deny post-processing

The matrix shows configured evaluation. The effective result can change after saved approvals and policies:

| Configured result | Saved approval matches? | Policy denies? | Effective result |
|---|---|---|---|
| A | n/a | No | A |
| A | n/a | Yes | D |
| K | No | No | K |
| K | Yes (allow pattern) | No | A |
| K | Yes (allow pattern) | Yes | D |
| D | Any | Any | D |

Saved approvals are project-scoped and durable. They can widen access within a project; they cannot override a configured deny. A user who chooses "Allow always" for a shell prefix or a read pattern is creating a new allow rule. This is a process risk (RK-07), not a technical guarantee. `[VERIFIED-DOCS]`

### 7.7 Shell permission and scanner limitations

- `shell` runs with the host user's filesystem, process, and network authority `[VERIFIED-DOCS]`. A `read` deny does not stop `Get-Content`, `type`, a script, or a compiled helper from reading a credential file.
- The shell scanner is best effort. Malformed syntax and dynamic evaluation such as `eval` cannot be safely analyzed; if a `shell` deny applies, the command fails with a scanner error. Otherwise it needs approval as one `shell` resource and for `external_directory *` `[VERIFIED-DOCS]`.
- Deny patterns are textual. The following bypasses are not covered by a simple pattern: executable aliases (`git.exe`), quoting or concatenation, variables, shell functions, PowerShell aliases, option order after the remote, `+refspec` forms, and dynamically constructed commands.
- Directory inference from command text is best effort. A command can reach a directory the scanner did not infer.
- `git status` can execute repository-configured `core.fsmonitor` and may refresh/write the index. `git branch --show-current` is not inherently safe in an untrusted repository. The proposal allows neither.
- Policies hard-deny known destructive commands after approvals, but they are not a comprehensive sandbox. The residual bypass risk is documented, not eliminated.

### 7.8 Matrix uncertainties

- The official documentation is not version-pinned to 2.5.1. The matrix is `[VERIFIED-DOCS]` for the documented V2 model and `[ASSUMED]` for exact 2.5.1 parity.
- Project-level permission append order is not demonstrated with a version-specific example. No project rules are present in the baseline, but a future project config could change the result.
- Saved approvals can change `K` cells to `A`; the matrix cannot predict which approvals a user will save.
- The hidden maintenance agents may not invoke tools at all; the matrix still evaluates their configured policies. The practical effect of `K` on compaction is `[ASSUMED]` to be minimal.
- The `localweb_*` deny covers the currently enabled server only. Future MCP servers require explicit rules.

---

## 8. Reviewer Scope and Isolation Design

### 8.1 Why v0.4 failed

The v0.4 reviewer received:

```yaml
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: "*"
    effect: allow
  - action: glob
    resource: "*"
    effect: allow
  - action: external_directory
    resource: "*"
    effect: deny
```

`read * allow` defeats the `* deny` for every path. `glob * allow` lets the reviewer enumerate the workspace. The rules do not define an assigned-information boundary. The v0.4 text acknowledged that `grep` cannot be path-scoped, but it still described the agent as a read-only reviewer. That characterization is withdrawn.

### 8.2 Proposed reviewer agent (not created)

```md
---
description: Independent reviewer restricted to an assigned review packet
mode: subagent
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: ".review-inbox/*"
    effect: allow
  # Defense in depth: the packet allow precedes these denies and would otherwise
  # match a credential copied into the packet. The last matching rule wins.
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
    resource: ".review-inbox/*.env.example"
    effect: allow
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
  - action: external_directory
    resource: "*"
    effect: deny
---

You are an independent reviewer. Read only the files inside the assigned
review packet. Do not read any other path. Do not run commands. Do not edit
files. Do not launch subagents. Do not use MCP tools. Report findings in
severity order with file paths and line references. If a finding depends on
information outside the packet, state that the information is unavailable
rather than guessing.
```

The `* deny` baseline denies every action, including `read`, `glob`, `grep`, `shell`, `edit`, `webfetch`, `websearch`, `subagent`, `skill`, `question`, `execute`, MCP tools, MCP resources, and `generate_image`. The single `read` allow is path-scoped to `.review-inbox/*`. Because that allow is later than the global credential denies and `*` spans `/`, a credential file copied into the packet would match it; the credential-class denies after the allow close that ordering gap, and the packet creator still excludes credential-class files. `.env.example` stays allowed inside the packet. `external_directory deny` prevents the packet from being outside the active Location. The agent file is not created by this document.

### 8.3 Review packet design

The reviewer receives a **review packet**:

```
<workspace>\.review-inbox\<review-id>\
  SCOPE.md
  files\...
```

- The parent/orchestrator copies only the files explicitly assigned for the review. It preserves relative paths under `files\`.
- `SCOPE.md` lists each assigned relative path, its SHA-256, the review ID, the assigning authority, and the exclusion policy. The reviewer can read it.
- The packet creator refuses credential files using the same policy as §9.3, refuses reparse points, and copies bytes rather than creating hard links.
- The packet is project-local, so `external_directory` is not needed. The reviewer's `read` allow matches `.review-inbox/*`.
- The packet is read-only for the reviewer by permission (`edit deny` via `* deny`). The OS ACL is not changed; the reviewer runs as the same user, so this is a tool-level control, not an OS-level one.
- The packet creator records hashes before and after copying. The reviewer cannot compute hashes without shell; it can report a missing or unreadable file.

A packet-creation sketch (proposed, not executed):

```powershell
# PROPOSED — NOT EXECUTED
param(
  [Parameter(Mandatory)][string]$Workspace,
  [Parameter(Mandatory)][string[]]$AssignedFiles,
  [Parameter(Mandatory)][string]$ReviewId
)
$packet = Join-Path (Join-Path $Workspace '.review-inbox') $ReviewId
New-Item -ItemType Directory -Path $packet -ErrorAction Stop | Out-Null
foreach ($file in $AssignedFiles) {
  $src = Get-Item -LiteralPath $file -ErrorAction Stop
  if ($src.Attributes -band [System.IO.FileAttributes]::ReparsePoint) { throw "Reparse point not allowed: $file" }
  $dest = Join-Path $packet ([System.IO.Path]::GetFileName($file))
  Copy-Item -LiteralPath $src.FullName -Destination $dest -Force -ErrorAction Stop
}
# Write SCOPE.md with relative paths, SHA-256, review ID, and exclusions.
```

The sketch does not implement credential exclusion or hash generation; those must be added before use. It is illustrative, not runnable as written.

### 8.4 Exact permitted information scope

| Information | Permitted? | Mechanism |
|---|---|---|
| Files under `.review-inbox/<id>/` | Yes | `read .review-inbox/* allow` |
| `SCOPE.md` in the packet | Yes | Same allow |
| Workspace source files outside the packet | No | `* deny`; no read allow |
| Absolute paths outside the Location | No | `external_directory deny`; `* deny` |
| `.env`, credentials, keys | No | `* deny`; packet creator excludes them |
| File names outside the packet via `glob` | No | `glob` denied |
| Content search outside the packet via `grep` | No | `grep` denied; resource is regex, not path |
| Shell commands | No | `shell` denied |
| Edits | No | `edit` denied |
| Web access | No | `webfetch`/`websearch` denied |
| MCP tools/resources | No | `* deny`; no MCP allow |
| Subagents | No | `subagent` denied |
| Skills | No | `skill` denied |
| Code Mode | No | `execute` denied |
| Question tool | No | `question` denied |
| Image generation | No | `generate_image` denied |

### 8.5 Technical enforcement and bypass table

| Tool / channel | Can it exceed the packet? | Boundary |
|---|---|---|
| `read` | Only if a path matches `.review-inbox/*` and not a later credential deny. `..` and absolute paths are canonicalized and do not match the packet allow. | Path rules `[VERIFIED-DOCS]` |
| `glob` | Would enumerate names; denied. | `* deny` |
| `grep` | Would search contents by regex; denied. It cannot be path-scoped reliably. | `* deny`; `[VERIFIED-DOCS]` |
| `shell` | Would read anything; denied. | `* deny` |
| `edit` | Would modify; denied. | `* deny` |
| `subagent` | Could launch a child with broader rules; denied. Child permissions are independent of the parent. | `* deny`; `[VERIFIED-DOCS]` |
| `skill` | Could load instructions that expand scope; denied. | `* deny` |
| `question` | Could ask the user for outside information; denied. | `* deny` |
| `execute` | Code Mode could call nested tools; denied. Nested tools enforce their own rules. | `* deny`; `[VERIFIED-DOCS]` |
| MCP tools/resources | Server-side file access; denied. The server process still runs as the user. | `* deny`; process trust boundary |
| Plugins | Run in the server process with host filesystem authority; permissions do not sandbox them. | Trust boundary, not a permission rule |
| Instruction sources | `AGENTS.md`, skills, references, and project instructions can be added to the agent context outside `read`. | Architectural limitation |
| Symlinks / junctions / hard links | A link inside the packet could point outside it. | Packet creator rejects reparse points and copies bytes; matcher behavior undocumented |
| Model provider | Any permitted read is sent to the provider. | Data classification; provider policy |

### 8.6 Can the permission model enforce L0?

Partially. It can enforce a **file-read allowlist** for the `read` tool if:

- the agent has a `* deny` baseline;
- the only read allow is the packet path, followed by the credential-class denies;
- `glob`, `grep`, `shell`, `edit`, `subagent`, `skill`, `execute`, MCP, web, and question are denied;
- the packet is inside the active Location;
- the packet creator excludes credentials and reparse points;
- no later agent or project rule adds a broader read allow;
- no saved approval overrides the deny (saved approvals cannot override a configured deny).

It cannot enforce **information scope** against:

- instruction sources added to the agent context outside `read`;
- plugins running in the server process;
- MCP servers running as the same user;
- same-user processes that can read the packet or credentials directly;
- a malicious or compromised model provider;
- OS-level access by the same SID.

Therefore the reviewer is **not** described as secure read-only. The current architecture cannot prove L0. A genuine L0 implementation would require a separate workspace containing only the packet, no project instructions or skills, no plugins, no MCP, and ideally a separate Windows account or sandbox. None of that is configured or authorized here. `[BLOCKED]`

### 8.7 Governance mapping

The content of `PERM-POL-001` and `AGENT-SPEC-001 §7` was not inspected locally. The formal L0 mapping is `[BLOCKED]`. The assessment above is against least-privilege principles and the documented permission model, not against verified governance text. The section references are starting points supplied by the advisor and require confirmation. `[RELAYED]`

---

## 9. Corrected Backup Design

### 9.1 Objectives and non-goals

**Objectives.**

- Produce a local, integrity-verifiable snapshot of the OpenCode config tree.
- Exclude credentials by default.
- Apply a consistent DACL to the backup: SYSTEM, Administrators, and the designated user.
- Fail closed on any copy, manifest, hash, or ACL error.
- Preserve a failed backup for diagnosis instead of presenting it as valid.

**Non-goals.**

- No restore in this phase.
- No credential rotation.
- No service stop or restart.
- No off-site copy or cloud upload.
- No claim that the backup is tamper-proof against the same user.

### 9.2 Layout and exact artifact exclusion

```
%LOCALAPPDATA%\opencode-backups\
  <timestamp>\
    data\                     <- payload only; enumerated for the destination manifest
    _meta\
      manifest-source.csv
      manifest-destination.csv
      manifest-hashes.csv
      backup.json
      SUCCESS                 <- written only after every check passes
      FAILED.txt              <- written only on failure
```

The destination manifest enumerates `data\` only. Manifests, logs, markers, and metadata live in `_meta\` and are never part of the payload comparison. This replaces the v0.4 approach of excluding files named `manifest.csv` by filename. A legitimate source file named `manifest.csv` is copied and hashed like any other file.

### 9.3 Credential exclusion policy

Default: exclude credential and secret-bearing files from `data\`.

Excluded by exact relative path: the twelve paths in Table 3.4, expressed relative to the source root (`service.json`, `mcp/gdrive/...`, `mcp/github/...`).

Excluded by filename class: `tokens.json`, `token.json`, `client.json`, `auth.txt`, `service.json`, `id_rsa`, `id_ed25519`, `*.pem`, `*.key`, `*.pfx`, `*.p12`, `*.env`, `.env.*`.

The filename class is intentionally fail-safe. It can exclude a legitimate source file named `client.json` or `.env.example`. That is acceptable for a credential-preserving default; an operator who needs those files must use a separately authorized exception.

`-IncludeCredentials` is the only override. It prints a warning and records `IncludeCredentials: true` in `backup.json`. A credential-bearing backup requires a separate Founder decision, a retention plan, and the same protected DACL. The script never silently copies credentials.

Exceptional recovery requirement: if a credential must be recovered and the source is unavailable, prefer the provider's rotation/re-issuance flow over restoring a credential backup. If a credential backup is unavoidable, treat it as a secret-bearing artifact and document the authorization.

### 9.4 ACL model

The backup destination DACL is:

| Principal | SID | Rights | Inheritance | Rationale |
|---|---|---|---|---|
| `NT AUTHORITY\SYSTEM` | `S-1-5-18` | FullControl | OI, CI | OS services and backup tooling |
| `BUILTIN\Administrators` | `S-1-5-32-544` | FullControl | OI, CI | Administrative recovery |
| Designated user | current user SID | FullControl | OI, CI | Daily use and restore |

- Inheritance is disabled on the backup root (`/inheritance:r`). Inherited `Users`/`Authenticated Users` ACEs are removed.
- The destination owner is the current user. The script fails if the owner is not the current user; it does not silently change ownership.
- SYSTEM and Administrators are retained so that OS backup and administrative recovery remain possible. Removing them would make the backup harder to recover and is not part of the approved model.
- Child files and directories inherit the three ACEs. The script re-applies the ACL recursively after copying because `Copy-Item` can preserve source DACLs.
- The ACL protects against other Windows accounts, not against processes running as the same user SID. This is the same limitation as §6.5.
- The backup root, if it already exists, must already pass the approved ACL check. The script fails closed rather than silently changing an existing backup root that may contain other backups.

### 9.5 Proposed backup script

> **PROPOSED — NOT EXECUTED.** Do not run this script without a separate Founder authorization, a reviewed destination, and a test plan.

```powershell
# PROPOSED — NOT EXECUTED
[CmdletBinding()]
param(
  [string]$Source = (Join-Path $env:USERPROFILE '.config\opencode'),
  [string]$Root   = (Join-Path $env:LOCALAPPDATA 'opencode-backups'),
  [switch]$IncludeCredentials
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$currentUser    = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
$currentUserSid = [System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value
$systemSid      = 'S-1-5-18'
$adminsSid      = 'S-1-5-32-544'

function Get-NormalizedFullPath {
  param([Parameter(Mandatory)][string]$Path)
  $full = [System.IO.Path]::GetFullPath($Path)
  return $full.TrimEnd([char[]]@('\','/'))
}

function Get-RelativeSlashPath {
  param(
    [Parameter(Mandatory)][string]$RootPath,
    [Parameter(Mandatory)][string]$FullPath
  )
  $root = Get-NormalizedFullPath -Path $RootPath
  $full = Get-NormalizedFullPath -Path $FullPath
  $prefix = $root + [System.IO.Path]::DirectorySeparatorChar
  if (-not $full.StartsWith($prefix, [System.StringComparison]::OrdinalIgnoreCase)) {
    throw "Path is outside the root: $full"
  }
  return $full.Substring($prefix.Length).Replace('\','/')
}

function Get-RegularFiles {
  param([Parameter(Mandatory)][string]$RootPath)
  $root = Get-NormalizedFullPath -Path $RootPath
  $stack = New-Object System.Collections.Stack
  $stack.Push($root)
  while ($stack.Count -gt 0) {
    $dir = [string]$stack.Pop()
    foreach ($entry in [System.IO.Directory]::EnumerateFileSystemEntries($dir)) {
      $attrs = [System.IO.File]::GetAttributes($entry)
      if (($attrs -band [System.IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw "Reparse point not allowed: $entry"
      }
      if (($attrs -band [System.IO.FileAttributes]::Directory) -ne 0) {
        $stack.Push($entry)
      } else {
        Get-Item -LiteralPath $entry -Force -ErrorAction Stop
      }
    }
  }
}

function Test-IsCredentialFile {
  param([Parameter(Mandatory)][string]$RelativePath)
  $rel = $RelativePath.Replace('\','/')
  $name = [System.IO.Path]::GetFileName($rel)
  $exact = @(
    'service.json',
    'mcp/gdrive/client.json',
    'mcp/gdrive/gdrive-file/client.json',
    'mcp/gdrive/gdrive-file/tokens.json',
    'mcp/gdrive/gdrive-full/client.json',
    'mcp/gdrive/gdrive-full/tokens.json',
    'mcp/gdrive/gdrive-readonly/client.json',
    'mcp/gdrive/gdrive-readonly/tokens.json',
    'mcp/github/auth.txt',
    'mcp/github/client.json',
    'mcp/github/github-full/client.json',
    'mcp/github/github-full/token.json'
  )
  foreach ($e in $exact) { if ($rel -ieq $e) { return $true } }
  $names = @('tokens.json','token.json','client.json','auth.txt','service.json','id_rsa','id_ed25519')
  foreach ($n in $names) { if ($name -ieq $n) { return $true } }
  $patterns = @('*.pem','*.key','*.pfx','*.p12','*.env','.env.*')
  foreach ($p in $patterns) { if ($name -like $p) { return $true } }
  return $false
}

function Get-EligibleSourceFiles {
  param(
    [Parameter(Mandatory)][string]$RootPath,
    [Parameter(Mandatory)][bool]$IncludeCredentials
  )
  foreach ($file in (Get-RegularFiles -RootPath $RootPath)) {
    if ($IncludeCredentials) { $file; continue }
    $rel = Get-RelativeSlashPath -RootPath $RootPath -FullPath $file.FullName
    if (-not (Test-IsCredentialFile -RelativePath $rel)) { $file }
  }
}

function Get-ManifestFromFiles {
  param(
    [Parameter(Mandatory)][AllowEmptyCollection()][object[]]$Files,
    [Parameter(Mandatory)][string]$RootPath
  )
  foreach ($file in $Files) {
    $rel = Get-RelativeSlashPath -RootPath $RootPath -FullPath $file.FullName
    $hash = (Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256 -ErrorAction Stop).Hash
    [pscustomobject]@{
      RelativePath     = $rel
      Length           = [long]$file.Length
      Sha256           = $hash
      LastWriteTimeUtc = $file.LastWriteTimeUtc.ToString('o')
    }
  }
}

function Get-Manifest {
  param([Parameter(Mandatory)][string]$RootPath)
  $files = @(Get-RegularFiles -RootPath $RootPath)
  Get-ManifestFromFiles -Files $files -RootPath $RootPath
}

function Assert-ManifestEqual {
  param(
    [Parameter(Mandatory)][AllowEmptyCollection()][object[]]$Expected,
    [Parameter(Mandatory)][AllowEmptyCollection()][object[]]$Actual,
    [Parameter(Mandatory)][string]$Label
  )
  $e = @{}
  foreach ($item in $Expected) {
    $key = [string]$item.RelativePath
    if ($e.ContainsKey($key)) { throw "$Label duplicate path: $key" }
    $e[$key] = $item
  }
  $a = @{}
  foreach ($item in $Actual) {
    $key = [string]$item.RelativePath
    if ($a.ContainsKey($key)) { throw "$Label duplicate path: $key" }
    $a[$key] = $item
  }
  foreach ($key in $e.Keys) {
    if (-not $a.ContainsKey($key)) { throw "$Label missing file: $key" }
    if ([string]$e[$key].Sha256 -ne [string]$a[$key].Sha256) { throw "$Label hash mismatch: $key" }
    if ([long]$e[$key].Length -ne [long]$a[$key].Length) { throw "$Label length mismatch: $key" }
  }
  foreach ($key in $a.Keys) {
    if (-not $e.ContainsKey($key)) { throw "$Label unexpected file: $key" }
  }
}

function Assert-ProtectedAcl {
  param([Parameter(Mandatory)][string]$Path)
  $acl = Get-Acl -LiteralPath $Path -ErrorAction Stop
  if (-not $acl.AreAccessRulesProtected) { throw "ACL inheritance is not disabled: $Path" }
  $ownerSid = (New-Object System.Security.Principal.NTAccount($acl.Owner)).Translate(
    [System.Security.Principal.SecurityIdentifier]).Value
  if ($ownerSid -ne $currentUserSid) { throw "Unexpected owner on ${Path}: $($acl.Owner)" }
  $expected = @($systemSid, $adminsSid, $currentUserSid)
  $actual = @()
  foreach ($rule in $acl.Access) {
    if ($rule.AccessControlType -ne 'Allow') { throw "Non-allow ACE on ${Path}" }
    $sid = $rule.IdentityReference.Translate([System.Security.Principal.SecurityIdentifier]).Value
    $actual += $sid
    if ($rule.FileSystemRights -ne 'FullControl') { throw "ACE is not FullControl on ${Path}: $sid" }
    $hasContainer = (($rule.InheritanceFlags -band [System.Security.AccessControl.InheritanceFlags]::ContainerInherit) -ne 0)
    $hasObject    = (($rule.InheritanceFlags -band [System.Security.AccessControl.InheritanceFlags]::ObjectInherit) -ne 0)
    if (-not $hasContainer -or -not $hasObject) { throw "ACE lacks OI/CI on ${Path}: $sid" }
  }
  foreach ($sid in $expected) { if ($actual -notcontains $sid) { throw "Missing ACE on ${Path}: $sid" } }
  foreach ($sid in $actual)   { if ($expected -notcontains $sid) { throw "Unexpected ACE on ${Path}: $sid" } }
}

function Set-BackupAcl {
  param(
    [Parameter(Mandatory)][string]$Path,
    [switch]$Recurse
  )
  $icaclsArgs = @(
    $Path,
    '/inheritance:r',
    '/grant:r',
    "*${systemSid}:(OI)(CI)F",
    "*${adminsSid}:(OI)(CI)F",
    "*${currentUserSid}:(OI)(CI)F"
  )
  if ($Recurse) { $icaclsArgs += '/T' }
  & icacls.exe @icaclsArgs | Out-Null
  if ($LASTEXITCODE -ne 0) { throw "icacls failed on $Path (exit $LASTEXITCODE)" }
  Assert-ProtectedAcl -Path $Path
}

$Source = Get-NormalizedFullPath -Path $Source
$Root   = Get-NormalizedFullPath -Path $Root

if (-not (Test-Path -LiteralPath $Source -PathType Container)) { throw "Source directory not found: $Source" }
if ($Root -ieq $Source) { throw "Source and backup root must differ" }
$sep = [System.IO.Path]::DirectorySeparatorChar
if ($Root.StartsWith($Source + $sep, [System.StringComparison]::OrdinalIgnoreCase) -or
    $Source.StartsWith($Root + $sep, [System.StringComparison]::OrdinalIgnoreCase)) {
  throw "Source and backup root must not overlap"
}
if ($IncludeCredentials) {
  Write-Warning "Credential inclusion requested. The backup will contain secrets. Separate Founder approval and a retention plan are required."
}

$ts  = Get-Date -Format 'yyyyMMdd-HHmmss'
$dst = Join-Path $Root $ts
if (Test-Path -LiteralPath $dst) { throw "Backup destination already exists: $dst" }

try {
  $rootExisted = Test-Path -LiteralPath $Root
  if (-not $rootExisted) {
    New-Item -ItemType Directory -Path $Root -ErrorAction Stop | Out-Null
    Set-BackupAcl -Path $Root
  } else {
    if (-not (Test-Path -LiteralPath $Root -PathType Container)) { throw "Backup root is not a directory: $Root" }
    Assert-ProtectedAcl -Path $Root
  }

  New-Item -ItemType Directory -Path $dst -ErrorAction Stop | Out-Null
  $data = Join-Path $dst 'data'
  $meta = Join-Path $dst '_meta'
  New-Item -ItemType Directory -Path $data -ErrorAction Stop | Out-Null
  New-Item -ItemType Directory -Path $meta -ErrorAction Stop | Out-Null
  Set-BackupAcl -Path $dst

  $sourceFilesBefore = @(Get-EligibleSourceFiles -RootPath $Source -IncludeCredentials ([bool]$IncludeCredentials))
  $srcBefore = @(Get-ManifestFromFiles -Files $sourceFilesBefore -RootPath $Source)

  foreach ($file in $sourceFilesBefore) {
    $rel = Get-RelativeSlashPath -RootPath $Source -FullPath $file.FullName
    $dest = Join-Path $data ($rel.Replace('/','\'))
    $parent = Split-Path -Parent $dest
    if (-not (Test-Path -LiteralPath $parent)) {
      New-Item -ItemType Directory -Path $parent -Force -ErrorAction Stop | Out-Null
    }
    Copy-Item -LiteralPath $file.FullName -Destination $dest -Force -ErrorAction Stop
  }

  Set-BackupAcl -Path $dst -Recurse

  $dstManifest = @(Get-Manifest -RootPath $data)
  $sourceFilesAfter = @(Get-EligibleSourceFiles -RootPath $Source -IncludeCredentials ([bool]$IncludeCredentials))
  $srcAfter = @(Get-ManifestFromFiles -Files $sourceFilesAfter -RootPath $Source)

  Assert-ManifestEqual -Expected $srcBefore -Actual $srcAfter -Label 'Source changed during backup'
  Assert-ManifestEqual -Expected $srcAfter -Actual $dstManifest -Label 'Backup verification'

  $srcAfter | Sort-Object RelativePath |
    Export-Csv -LiteralPath (Join-Path $meta 'manifest-source.csv') -NoTypeInformation -Encoding UTF8
  $dstManifest | Sort-Object RelativePath |
    Export-Csv -LiteralPath (Join-Path $meta 'manifest-destination.csv') -NoTypeInformation -Encoding UTF8

  $manifestHashes = @(
    foreach ($name in @('manifest-source.csv','manifest-destination.csv')) {
      $p = Join-Path $meta $name
      [pscustomobject]@{
        File   = $name
        Sha256 = (Get-FileHash -LiteralPath $p -Algorithm SHA256 -ErrorAction Stop).Hash
      }
    }
  )
  $manifestHashes | Export-Csv -LiteralPath (Join-Path $meta 'manifest-hashes.csv') -NoTypeInformation -Encoding UTF8

  [pscustomobject]@{
    Document           = 'OCE-REM-001'
    Version            = '0.5'
    CreatedUtc         = (Get-Date).ToUniversalTime().ToString('o')
    Source             = $Source
    IncludeCredentials = [bool]$IncludeCredentials
    FileCount          = $srcAfter.Count
  } | ConvertTo-Json | Set-Content -LiteralPath (Join-Path $meta 'backup.json') -Encoding UTF8

  Set-Content -LiteralPath (Join-Path $meta 'SUCCESS') `
    -Value ("Backup completed: " + (Get-Date).ToUniversalTime().ToString('o')) -Encoding UTF8

  Write-Host ("Backup OK: {0} (files={1}, credentialsIncluded={2})" -f $dst, $srcAfter.Count, [bool]$IncludeCredentials)
  exit 0
}
catch {
  $message = $_.Exception.Message
  try {
    if (Test-Path -LiteralPath $dst) {
      $failureMeta = Join-Path $dst '_meta'
      if (-not (Test-Path -LiteralPath $failureMeta)) {
        New-Item -ItemType Directory -Path $failureMeta -Force -ErrorAction Stop | Out-Null
      }
      Set-Content -LiteralPath (Join-Path $failureMeta 'FAILED.txt') `
        -Value ((Get-Date).ToUniversalTime().ToString('o') + ' ' + $message) -Encoding UTF8
    }
  } catch { }
  Write-Host ("ERROR: " + $message)
  Write-Host "Backup FAILED - do not use $dst"
  exit 1
}
```

### 9.6 Error handling and partial backups

- Every critical operation uses `-ErrorAction Stop` or an explicit `$LASTEXITCODE` check: root creation, destination creation, subdirectory creation, ACL application, file enumeration, copy, hash, manifest write, and success-marker write.
- The destination collision check runs before any directory is created. A second backup in the same second fails rather than merging.
- Source and backup root overlap is rejected. A backup inside the source would be recursively copied.
- Reparse points are rejected during enumeration. This prevents a junction from pulling an unrelated tree into the backup.
- A copy failure, hash failure, source drift, missing file, unexpected file, or ACL failure throws and is caught. The catch writes `_meta\FAILED.txt` and exits `1`. It never writes `SUCCESS`.
- A partial backup is preserved and marked failed. It is not silently deleted. Cleanup is a separate authorized action; preserving the directory supports diagnosis and avoids destroying evidence.
- The success marker is written last, after manifests, hashes, and `backup.json`. A directory with `SUCCESS` but no manifests is invalid; the verification procedure checks both.

### 9.7 Static test cases (reasoned, not executed)

| Case | Input | Expected |
|---|---|---|
| TC-01 | Normal config tree, credentials present | Credentials excluded; backup valid |
| TC-02 | `-IncludeCredentials` | Credentials copied; warning; `backup.json` records true |
| TC-03 | Source contains a legitimate `manifest.csv` | Copied and hashed; not excluded by filename |
| TC-04 | Destination timestamp already exists | Abort before any copy |
| TC-05 | One file locked during copy | Exception; `FAILED.txt`; exit 1 |
| TC-06 | Source file changes between pre- and post-manifest | Source-drift failure; exit 1 |
| TC-07 | Destination file hash differs | Hash mismatch; exit 1 |
| TC-08 | Destination has an extra file | Unexpected-file failure; exit 1 |
| TC-09 | `icacls` returns non-zero | ACL failure; exit 1 |
| TC-10 | `TOKENS.JSON` uppercase | Excluded; Windows matching is case-insensitive |
| TC-11 | Source contains a junction | Reparse-point failure; exit 1 |
| TC-12 | Backup root exists without the approved ACL | Fail closed before creating a backup |

All twelve cases are `[RECOMMENDED] — NOT EXECUTED`. They are acceptance criteria for a future authorized phase, not results.

---

## 10. Backup Integrity Verification

> **PROPOSED — NOT EXECUTED.** Verification is a separate activity from backup creation. It must be performed by a process that does not trust the `SUCCESS` marker alone.

### 10.1 Purpose and separation of duties

The backup script in §9 writes its own manifests and success marker. A compromised or buggy creation run could write a consistent but wrong set. Verification therefore re-derives every fact from the bytes on disk:

- the backup completed;
- the manifests are internally consistent;
- the payload matches the manifests;
- the source and destination manifests agree;
- credential policy was applied;
- the destination ACL is the approved ACL.

Verification never repairs, deletes, or rewrites a backup. It reports and exits non-zero on the first failure. Repair is a separate authorized action.

### 10.2 Verification algorithm

1. Confirm the backup directory exists and contains `data\` and `_meta\`.
2. Confirm `_meta\SUCCESS` exists and `_meta\FAILED.txt` does not.
3. Parse `_meta\backup.json`; require `Document = OCE-REM-001`, `Version = 0.5`, a `Source` equal to the expected source, and an `IncludeCredentials` value equal to the expected policy.
4. Recompute SHA-256 for `manifest-source.csv` and `manifest-destination.csv`; compare each with its row in `manifest-hashes.csv`.
5. Load both manifests; require identical sets of `RelativePath`, `Length`, and `Sha256` values. Any duplicate path is a failure.
6. Enumerate `data\` without following reparse points. Re-hash every file and compare with the destination manifest. Any missing file, extra file, length mismatch, or hash mismatch is a failure.
7. If `IncludeCredentials` is false, run the credential classifier from §9.5 over every payload relative path. Any credential-class match is a failure, because the backup contradicts its declared policy.
8. Check the ACL on the backup root and on at least one file and one subdirectory per depth level: inheritance disabled, owner is the current user, and exactly SYSTEM, Administrators, and the current user have FullControl with OI/CI.
9. Emit a verification report to the console and to `_meta\verify-<timestamp>.json`. Exit `0` only if every check passed; otherwise exit `1`.

### 10.3 Verification procedure

The procedure below reuses the helper functions defined in §9.5 (`Get-NormalizedFullPath`, `Get-RelativeSlashPath`, `Get-RegularFiles`, `Test-IsCredentialFile`, `Assert-ManifestEqual`, `Assert-ProtectedAcl`). It is shown as a verification body, not as a standalone copy-paste script; the shared helpers must be present in scope.

```powershell
# PROPOSED — NOT EXECUTED
[CmdletBinding()]
param(
  [Parameter(Mandatory)][string]$Backup,
  [Parameter(Mandatory)][string]$ExpectedSource,
  [Parameter(Mandatory)][bool]$ExpectedIncludeCredentials
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$Backup = Get-NormalizedFullPath -Path $Backup
$data   = Join-Path $Backup 'data'
$meta   = Join-Path $Backup '_meta'

if (-not (Test-Path -LiteralPath $Backup -PathType Container)) { throw "Backup not found: $Backup" }
if (-not (Test-Path -LiteralPath $data -PathType Container))   { throw "Missing data directory: $data" }
if (-not (Test-Path -LiteralPath $meta -PathType Container))   { throw "Missing _meta directory: $meta" }
if (-not (Test-Path -LiteralPath (Join-Path $meta 'SUCCESS') -PathType Leaf)) { throw "Missing SUCCESS marker" }
if (Test-Path -LiteralPath (Join-Path $meta 'FAILED.txt') -PathType Leaf)     { throw "Backup is marked FAILED" }

$info = Get-Content -LiteralPath (Join-Path $meta 'backup.json') -Raw -ErrorAction Stop | ConvertFrom-Json
if ($info.Document -ne 'OCE-REM-001') { throw "Unexpected document id: $($info.Document)" }
if ($info.Version -ne '0.5')          { throw "Unexpected version: $($info.Version)" }
if ((Get-NormalizedFullPath -Path $info.Source) -ine (Get-NormalizedFullPath -Path $ExpectedSource)) {
  throw "Source mismatch: $($info.Source)"
}
if ([bool]$info.IncludeCredentials -ne $ExpectedIncludeCredentials) {
  throw "IncludeCredentials mismatch: $($info.IncludeCredentials)"
}

# 4. Manifest hashes.
$hashRows = @{}
foreach ($row in (Import-Csv -LiteralPath (Join-Path $meta 'manifest-hashes.csv') -ErrorAction Stop)) {
  $hashRows[[string]$row.File] = [string]$row.Sha256
}
foreach ($name in @('manifest-source.csv','manifest-destination.csv')) {
  if (-not $hashRows.ContainsKey($name)) { throw "Missing manifest hash row: $name" }
  $actual = (Get-FileHash -LiteralPath (Join-Path $meta $name) -Algorithm SHA256 -ErrorAction Stop).Hash
  if ($actual -ne $hashRows[$name]) { throw "Manifest hash mismatch: $name" }
}

# 5. Manifest equality.
$srcManifest = @(Import-Csv -LiteralPath (Join-Path $meta 'manifest-source.csv') -ErrorAction Stop)
$dstManifest = @(Import-Csv -LiteralPath (Join-Path $meta 'manifest-destination.csv') -ErrorAction Stop)
Assert-ManifestEqual -Expected $srcManifest -Actual $dstManifest -Label 'Manifest comparison'

# 6. Payload re-hash.
$liveFiles = @(Get-RegularFiles -RootPath $data)
$liveManifest = @(Get-ManifestFromFiles -Files $liveFiles -RootPath $data)
Assert-ManifestEqual -Expected $dstManifest -Actual $liveManifest -Label 'Payload verification'

# 7. Credential policy.
if (-not $ExpectedIncludeCredentials) {
  foreach ($item in $liveManifest) {
    if (Test-IsCredentialFile -RelativePath ([string]$item.RelativePath)) {
      throw "Credential-class file present in a non-credential backup: $($item.RelativePath)"
    }
  }
}

# 8. ACL spot check.
Assert-ProtectedAcl -Path $Backup
$sampleDirs = @($data) + @(
  Get-ChildItem -LiteralPath $data -Directory -Recurse -Force -ErrorAction Stop |
    Select-Object -ExpandProperty FullName
)
$sampleFiles = Get-ChildItem -LiteralPath $data -File -Recurse -Force -ErrorAction Stop |
  Select-Object -First 5 -ExpandProperty FullName
foreach ($p in @($sampleDirs) + @($sampleFiles)) { Assert-ProtectedAcl -Path $p }

# 9. Report.
$report = [pscustomobject]@{
  Document        = 'OCE-REM-001'
  Version         = '0.5'
  Backup          = $Backup
  VerifiedUtc     = (Get-Date).ToUniversalTime().ToString('o')
  FileCount       = $liveManifest.Count
  Result          = 'PASS'
}
$report | ConvertTo-Json | Set-Content -LiteralPath (Join-Path $meta ('verify-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.json')) -Encoding UTF8
Write-Host ("Backup verification PASS: {0} files" -f $liveManifest.Count)
exit 0
```

On any thrown error the procedure prints the error and exits non-zero. It does not write a `PASS` report.

### 10.4 What verification proves and does not prove

| Property | Proven by this procedure? | Notes |
|---|---|---|
| The backup directory is complete and self-consistent | Yes, relative to its own manifests | Depends on the creation run being honest. |
| The payload bytes match the declared hashes | Yes | Re-derived from disk. |
| The source and destination agree | Yes, for the state at creation time | The source may have changed since. |
| Credentials were excluded | Yes, for the filename and exact-path classes | Content-level secrets in other files are not detected. |
| The destination ACL is the approved ACL | Yes, at the sampled paths | Every path is not checked unless the sample is widened. |
| The backup is tamper-proof against the same user | **No** | The same SID can rewrite payload, manifests, and hashes. |
| The backup is recoverable on another machine | **No** | Not tested; SID and path assumptions differ. |

### 10.5 Tamper-evidence limitation

An actor running as the same Windows user can rewrite `data\`, both manifests, `manifest-hashes.csv`, `backup.json`, and `SUCCESS` consistently. The procedure detects accidental corruption, partial copies, and policy violations; it does not detect a determined same-user rewrite. Real tamper evidence requires one of:

- recording the `manifest-hashes.csv` hash out of band at creation time and comparing it at verification;
- signing the manifests with a key the user cannot access;
- storing the backup under a different security identity;
- writing the backup to immutable/WORM storage.

None of these is implemented or authorized. The out-of-band hash option is the cheapest; it is a Founder decision (D-10), not a claim in this document. `[BLOCKED]`

### 10.6 Static verification test cases

| Case | Setup | Expected |
|---|---|---|
| TV-01 | Valid backup | PASS, exit 0, report written |
| TV-02 | `SUCCESS` missing | FAIL before payload checks |
| TV-03 | `FAILED.txt` present | FAIL |
| TV-04 | One payload byte changed | Hash mismatch, FAIL |
| TV-05 | Extra file under `data\` | Unexpected file, FAIL |
| TV-06 | Manifest row edited and manifest hash recomputed | Manifest equality fails against source manifest |
| TV-07 | `manifest-hashes.csv` edited | Manifest hash check fails |
| TV-08 | Credential file present with `IncludeCredentials=false` | Credential policy FAIL |
| TV-09 | `data\` contains a junction | Reparse-point rejection, FAIL |
| TV-10 | Backup root ACL widened | ACL check FAIL |

All ten cases are `[RECOMMENDED] — NOT EXECUTED`.

---

## 11. Restore Drill

> **PROPOSED — NOT EXECUTED.** A drill materializes the backup in a staging directory. It does not restore production, does not stop the service, and does not overwrite the live configuration.

### 11.1 Preconditions

- PH-05 (backup integrity verification) has passed with a recorded report.
- The backup is not marked `FAILED`.
- A staging root is chosen under `%LOCALAPPDATA%\opencode-restore-drills\<timestamp>`; it must not exist.
- The staging root must not overlap the source, the backup root, or the live config directory.
- No OpenCode process is started against the staging tree.

### 11.2 Drill steps

1. Re-run the §10 verification against the selected backup. Abort on failure.
2. Create the staging root and apply the same protected ACL as §9.4: SYSTEM, Administrators, and the current user, inheritance removed.
3. Copy `data\` to `<staging>\config\` with `Copy-Item -Recurse`. Reject reparse points before and after the copy.
4. Re-apply the protected ACL recursively to `<staging>\config`.
5. Re-hash every staged file and compare with `manifest-destination.csv`. Any mismatch aborts the drill.
6. Compare the staged file count and total bytes with the manifest.
7. Write `DRILL-REPORT.json` at the staging root with the backup path, verification report hash, staged file count, ACL check result, and timestamp.
8. Leave the staging tree in place for inspection. Cleanup is a separate authorized action (PH-13); the drill does not delete evidence.
9. Report `PASS` only if steps 1-7 all succeeded. Otherwise report `FAIL` and keep the partial staging tree.

### 11.3 Drill script

```powershell
# PROPOSED — NOT EXECUTED
[CmdletBinding()]
param(
  [Parameter(Mandatory)][string]$Backup,
  [Parameter(Mandatory)][string]$ExpectedSource,
  [string]$StagingRoot = (Join-Path $env:LOCALAPPDATA 'opencode-restore-drills')
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$Backup      = Get-NormalizedFullPath -Path $Backup
$StagingRoot = Get-NormalizedFullPath -Path $StagingRoot
$liveConfig  = Get-NormalizedFullPath -Path (Join-Path $env:USERPROFILE '.config\opencode')

if (Test-Path -LiteralPath $StagingRoot) { throw "Staging root already exists: $StagingRoot" }
if ($StagingRoot -ieq $liveConfig) { throw "Staging root must not be the live config" }
$sep = [System.IO.Path]::DirectorySeparatorChar
foreach ($protected in @($Backup, $liveConfig)) {
  if ($StagingRoot.StartsWith($protected + $sep, [System.StringComparison]::OrdinalIgnoreCase) -or
      $protected.StartsWith($StagingRoot + $sep, [System.StringComparison]::OrdinalIgnoreCase)) {
    throw "Staging root overlaps a protected path: $protected"
  }
}

# Step 1: verify first (invoke the §10 procedure in-process or as a child script).
# & .\Verify-OCEBackup.ps1 -Backup $Backup -ExpectedSource $ExpectedSource -ExpectedIncludeCredentials $false
# if ($LASTEXITCODE -ne 0) { throw "Backup verification failed" }

New-Item -ItemType Directory -Path $StagingRoot -ErrorAction Stop | Out-Null
Set-BackupAcl -Path $StagingRoot

$config = Join-Path $StagingRoot 'config'
New-Item -ItemType Directory -Path $config -ErrorAction Stop | Out-Null

$src = Join-Path $Backup 'data'
foreach ($file in (Get-RegularFiles -RootPath $src)) {
  $rel = Get-RelativeSlashPath -RootPath $src -FullPath $file.FullName
  $dest = Join-Path $config ($rel.Replace('/','\'))
  $parent = Split-Path -Parent $dest
  if (-not (Test-Path -LiteralPath $parent)) {
    New-Item -ItemType Directory -Path $parent -Force -ErrorAction Stop | Out-Null
  }
  Copy-Item -LiteralPath $file.FullName -Destination $dest -Force -ErrorAction Stop
}

Set-BackupAcl -Path $config -Recurse

$manifest = @(Import-Csv -LiteralPath (Join-Path $Backup '_meta\manifest-destination.csv') -ErrorAction Stop)
$live = @(Get-ManifestFromFiles -Files @(Get-RegularFiles -RootPath $config) -RootPath $config)
Assert-ManifestEqual -Expected $manifest -Actual $live -Label 'Restore drill'

Assert-ProtectedAcl -Path $config
$totalBytes = ($live | Measure-Object -Property Length -Sum).Sum

[pscustomobject]@{
  Document      = 'OCE-REM-001'
  Version       = '0.5'
  Backup        = $Backup
  Staging       = $StagingRoot
  VerifiedUtc   = (Get-Date).ToUniversalTime().ToString('o')
  FileCount     = $live.Count
  TotalBytes    = [long]$totalBytes
  Acl           = 'PASS'
  Result        = 'PASS'
} | ConvertTo-Json | Set-Content -LiteralPath (Join-Path $StagingRoot 'DRILL-REPORT.json') -Encoding UTF8

Write-Host ("Restore drill PASS: {0} files, {1} bytes" -f $live.Count, $totalBytes)
exit 0
```

The verification invocation is shown as a comment because the two scripts may be packaged as separate files. It is not optional; the drill must run it before copying.

### 11.4 What the drill proves and does not prove

| Property | Proven? | Notes |
|---|---|---|
| The backup can be materialized | Yes, in staging | File bytes are copied and re-hashed. |
| The materialized tree matches the manifest | Yes | Same hash comparison as creation. |
| The ACL can be applied to a new tree | Yes, in staging | Does not prove rollback of an existing ACL. |
| The live config can be replaced safely | **No** | Not attempted. |
| OpenCode starts and parses the restored config | **No** | Requires a separate authorized runtime phase (PH-12). |
| The restored config is functionally correct | **No** | Requires functional tests, not a drill. |

### 11.5 Actual restoration (separate authorization)

Actual restoration is PH-07. It requires all of the following before any live file is touched:

1. A verified backup (PH-05) and a passed drill (PH-06).
2. A fresh backup of the current live config (PH-04), so the restore itself can be rolled back.
3. The OpenCode service and desktop app stopped under PH-12.
4. Explicit Founder approval naming the backup, the target path, and the maintenance window.
5. A written restore record with pre-restore and post-restore hashes.
6. Post-restore verification: `debug config` parse, ACL check, and a functional smoke test under PH-12.

A restore that fails halfway must stop, preserve the partial state, and use the pre-restore backup for recovery. It must not retry blindly over a partially written tree.

---

## 12. ACL Rollback Design

### 12.1 Why the v0.4 rollback was invalid

v0.4 proposed `icacls <dir> /inheritance:e` as the ACL rollback. That command only re-enables inheritance. It does **not**:

- remove explicit ACEs that were added by the hardening step;
- restore the original owner or group;
- restore the original protection state and explicit ACE list;
- restore the previous inherited ACE set if the parent changed.

Running `/inheritance:e` can therefore leave the directory in a state that is neither the hardened state nor the original state. v0.5 replaces it with capture-and-restore of the original security descriptor, owner, protection state, and explicit ACEs, followed by verification.

### 12.2 What must be captured before any ACL change

For every target path (at minimum `%USERPROFILE%\.config\opencode`, `%USERPROFILE%\.config\opencode\mcp`, the credential files in Table 3.4, and any future backup root):

| Item | Source | Why |
|---|---|---|
| Owner | `Get-Acl .Owner` | Hardening may not change it; rollback must verify it anyway. |
| Group | `Get-Acl .Group` | Preserved for completeness. |
| Protection state | `AreAccessRulesProtected` | Distinguishes explicit-only from inherited ACEs. |
| Explicit ACEs | `GetAccessRules(includeExplicit=true, includeInherited=false)` | The rules to restore. |
| Inherited ACEs | `GetAccessRules(includeExplicit=false, includeInherited=true)` | Recorded for comparison; re-derived from the parent on restore. |
| SDDL | `Get-Acl .Sddl` | Canonical comparison string. |
| Tree DACL snapshot | `icacls <path> /save <file> /T /C` | Bulk restore option for DACLs. |
| Environment | OS build, PowerShell version, user, timestamp | Explains later differences. |

The snapshot is stored under `%LOCALAPPDATA%\opencode-acl-snapshots\<timestamp>\` with the protected ACL from §9.4 (SYSTEM, Administrators, current user, inheritance removed). Snapshot files are hashed and the hashes are written to `snapshot-hashes.csv`. A snapshot without matching hashes is not used for restore.

### 12.3 Capture script

> **PROPOSED — NOT EXECUTED.** Requires PH-08 authorization even though capture itself is read-only.

The script assumes the helper functions from §9.5 are in scope (`Get-NormalizedFullPath`, `Set-BackupAcl`). They must be loaded from a reviewed shared file before execution.

```powershell
# PROPOSED — NOT EXECUTED
[CmdletBinding()]
param(
  [Parameter(Mandatory)][string[]]$Paths,
  [string]$SnapshotRoot = (Join-Path $env:LOCALAPPDATA 'opencode-acl-snapshots')
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$SnapshotRoot = Get-NormalizedFullPath -Path $SnapshotRoot
$ts = Get-Date -Format 'yyyyMMdd-HHmmss'
$snap = Join-Path $SnapshotRoot $ts
if (Test-Path -LiteralPath $snap) { throw "Snapshot already exists: $snap" }

New-Item -ItemType Directory -Path $snap -ErrorAction Stop | Out-Null
Set-BackupAcl -Path $snap   # reuse §9.5

$records = @()
$index = 0
foreach ($p in $Paths) {
  $full = Get-NormalizedFullPath -Path $p
  if (-not (Test-Path -LiteralPath $full)) { throw "Target not found: $full" }
  $index++
  $base = 'target-{0:D2}' -f $index
  $acl = Get-Acl -LiteralPath $full -ErrorAction Stop
  $isDir = Test-Path -LiteralPath $full -PathType Container

  $explicit = @()
  foreach ($r in $acl.GetAccessRules($true, $false, [System.Security.Principal.NTAccount])) {
    $explicit += [pscustomobject]@{
      Identity   = $r.IdentityReference.Value
      Type       = [string]$r.AccessControlType
      Rights     = [string]$r.FileSystemRights
      Inherit    = [string]$r.InheritanceFlags
      Propagation = [string]$r.PropagationFlags
    }
  }
  $inherited = @()
  foreach ($r in $acl.GetAccessRules($false, $true, [System.Security.Principal.NTAccount])) {
    $inherited += [pscustomobject]@{
      Identity = $r.IdentityReference.Value
      Type     = [string]$r.AccessControlType
      Rights   = [string]$r.FileSystemRights
    }
  }

  $record = [pscustomobject]@{
    Index                    = $index
    Path                     = $full
    IsDirectory              = $isDir
    Owner                    = $acl.Owner
    Group                    = $acl.Group
    AreAccessRulesProtected  = [bool]$acl.AreAccessRulesProtected
    Sddl                     = $acl.Sddl
    ExplicitAces             = $explicit
    InheritedAcesAtCapture   = $inherited
    CapturedUtc              = (Get-Date).ToUniversalTime().ToString('o')
  }
  $record | ConvertTo-Json -Depth 6 | Set-Content -LiteralPath (Join-Path $snap "$base.acl.json") -Encoding UTF8
  $records += $record

  $saveFile = Join-Path $snap "$base.icacls"
  & icacls.exe $full /save $saveFile /T /C | Out-Null
  if ($LASTEXITCODE -ne 0) { throw "icacls /save failed for $full (exit $LASTEXITCODE)" }
}

[pscustomobject]@{
  Document = 'OCE-REM-001'; Version = '0.5'; Snapshot = $snap
  CapturedUtc = (Get-Date).ToUniversalTime().ToString('o')
  User = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
  Targets = $records
} | ConvertTo-Json -Depth 6 | Set-Content -LiteralPath (Join-Path $snap 'snapshot.json') -Encoding UTF8

Get-ChildItem -LiteralPath $snap -File |
  ForEach-Object { [pscustomobject]@{ File = $_.Name; Sha256 = (Get-FileHash -LiteralPath $_.FullName -Algorithm SHA256).Hash } } |
  Export-Csv -LiteralPath (Join-Path $snap 'snapshot-hashes.csv') -NoTypeInformation -Encoding UTF8

Write-Host "ACL snapshot saved: $snap"
exit 0
```

### 12.4 Restore procedure

1. Verify `snapshot-hashes.csv` against the snapshot files. Abort on mismatch.
2. For each target: confirm it still exists and is not a reparse point.
3. Restore the DACL:
   - If the snapshot was protected (`AreAccessRulesProtected = true`): build a security descriptor with the captured explicit ACEs, set protection to true, and set it on the path.
   - If the snapshot was not protected: build the security descriptor with the captured explicit ACEs, add them, then enable inheritance (`SetAccessRuleProtection($false, $false)`). This removes hardened explicit ACEs and lets the current parent provide inherited ACEs.
4. Restore the owner. Setting an owner different from the current user requires `SeRestorePrivilege`; if it fails, record the failure and do not claim success. The sketch does not attempt to write a group change; a group difference from the snapshot is reported as a failure for manual handling.
5. Verify: re-read the ACL. Compare owner, group, protection state, explicit ACE set, and, where the parent is unchanged, the inherited ACE set. The SDDL string is compared as a canonical check; a difference is reported, not hidden.
6. If the path is a directory tree and the per-path restore is insufficient, `icacls <parent> /restore <saveFile>` can restore DACLs for the tree. It does not restore ownership. Do not run it over a tree whose files may have changed.
7. Exit non-zero if any target's verified state differs from the snapshot in owner, protection state, or explicit ACEs. Inherited-ACE differences caused by a changed parent are reported separately as warnings with the diff.

### 12.5 Restore script (sketch)

```powershell
# PROPOSED — NOT EXECUTED
[CmdletBinding()]
param([Parameter(Mandatory)][string]$SnapshotDir)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$SnapshotDir = Get-NormalizedFullPath -Path $SnapshotDir
$snapshot = Get-Content -LiteralPath (Join-Path $SnapshotDir 'snapshot.json') -Raw -ErrorAction Stop | ConvertFrom-Json

# 1. Verify snapshot hashes.
$rows = Import-Csv -LiteralPath (Join-Path $SnapshotDir 'snapshot-hashes.csv') -ErrorAction Stop
foreach ($row in $rows) {
  $actual = (Get-FileHash -LiteralPath (Join-Path $SnapshotDir $row.File) -Algorithm SHA256).Hash
  if ($actual -ne $row.Sha256) { throw "Snapshot file hash mismatch: $($row.File)" }
}

$failures = @()
foreach ($target in $snapshot.Targets) {
  $path = [string]$target.Path
  try {
    if (-not (Test-Path -LiteralPath $path)) { throw "Target missing: $path" }
    $item = Get-Item -LiteralPath $path -Force
    if ($item.Attributes -band [System.IO.FileAttributes]::ReparsePoint) { throw "Refusing reparse point: $path" }

    $isDir = [bool]$target.IsDirectory
    if ($isDir) { $sec = New-Object System.Security.AccessControl.DirectorySecurity }
    else        { $sec = New-Object System.Security.AccessControl.FileSecurity }

    # Start from a clean descriptor with no rules, then add the captured explicit ACEs.
    $sec.SetAccessRuleProtection([bool]$target.AreAccessRulesProtected, $false)
    foreach ($ace in $target.ExplicitAces) {
      $sid = (New-Object System.Security.Principal.NTAccount([string]$ace.Identity)).Translate(
        [System.Security.Principal.SecurityIdentifier])
      $rights = [System.Security.AccessControl.FileSystemRights]$ace.Rights
      $inherit = [System.Security.AccessControl.InheritanceFlags]$ace.Inherit
      $prop = [System.Security.AccessControl.PropagationFlags]$ace.Propagation
      $type = [System.Security.AccessControl.AccessControlType]$ace.Type
      if ($isDir) {
        $rule = New-Object System.Security.AccessControl.FileSystemAccessRule($sid, $rights, $inherit, $prop, $type)
        $sec.AddAccessRule($rule)
      } else {
        $rule = New-Object System.Security.AccessControl.FileSystemAccessRule($sid, $rights, $type)
        $sec.AddAccessRule($rule)
      }
    }
    if (-not [bool]$target.AreAccessRulesProtected) {
      # Explicit rules added; now enable inheritance so the parent's ACEs apply again.
      $sec.SetAccessRuleProtection($false, $false)
    }
    Set-Acl -LiteralPath $path -AclObject $sec -ErrorAction Stop

    # Owner/group restoration is best effort only with the required privilege.
    $after = Get-Acl -LiteralPath $path -ErrorAction Stop
    if ($after.Owner -ne $target.Owner) {
      try {
        $after.SetOwner((New-Object System.Security.Principal.NTAccount([string]$target.Owner)))
        Set-Acl -LiteralPath $path -AclObject $after -ErrorAction Stop
      } catch {
        $failures += "Owner not restored on ${path}: $($_.Exception.Message)"
      }
    }
    if ($after.Group -ne $target.Group) {
      $failures += "Group differs on ${path}: expected $($target.Group), actual $($after.Group)"
    }
    if ([bool]$after.AreAccessRulesProtected -ne [bool]$target.AreAccessRulesProtected) {
      $failures += "Protection state differs on $path"
    }
  } catch {
    $failures += "Restore failed on ${path}: $($_.Exception.Message)"
  }
}

if ($failures.Count -gt 0) {
  $failures | ForEach-Object { Write-Host ("FAIL: " + $_) }
  Set-Content -LiteralPath (Join-Path $SnapshotDir 'FAILED.txt') `
    -Value ((Get-Date).ToUniversalTime().ToString('o') + "`n" + ($failures -join "`n")) -Encoding UTF8
  Write-Host "ACL restore INCOMPLETE - keep snapshot: $SnapshotDir"
  exit 1
}
Write-Host "ACL restore PASS: $SnapshotDir"
exit 0
```

The script is a sketch. It must be tested against a disposable directory tree in PH-08 before it is trusted on the real config. In particular, the `InheritanceFlags` cast for file targets and the owner-restore privilege path need runtime confirmation. `[RECOMMENDED] — NOT EXECUTED`

### 12.6 Failure handling

- **Any failure:** keep the snapshot directory intact; never delete it on failure. Write `FAILED.txt` in the snapshot with the error list. Preserve the current ACL as a new snapshot before any retry so the retry is itself reversible.
- **Owner restore denied:** the process lacks `SeRestorePrivilege`. Record the failure, stop, and escalate to the Founder. Do not run `takeown` or `icacls /setowner` without separate authorization.
- **Partial restore:** do not re-run blindly. Capture the current state first, compare with the target snapshot, then restore only the differing targets.
- **Parent changed since capture:** inherited ACEs may not match. Restore explicit ACEs and protection state, report the inherited-ACE diff, and let the Founder decide whether the parent should be corrected.
- **Snapshot tampered:** abort. Use another snapshot or manual recovery.
- **No rollback available:** if no verified snapshot exists, do not harden ACLs in the first place. Capture is a precondition of PH-08, not an optional step.

### 12.7 Limits

- The snapshot is readable by the same user SID; a same-user actor can tamper with it. The hashes detect accidental corruption, not a deliberate rewrite.
- SACL/auditing entries are not captured.
- Cross-machine restore is untested; SIDs differ.
- `icacls /save` format and behavior are Windows-version dependent `[ASSUMED]`.
- Inherited ACEs are determined by the parent at restore time; exact historical inherited state cannot be forced without changing the parent.
- Restoring an ACL does not undo file content changes made while the ACL was widened.

---

## 13. Corrected Plugin Test Harness

### 13.1 Source facts behind the harness

The following are `[VERIFIED-LOCAL — STATIC]` from reading `C:\Users\Jehan\.config\opencode\plugins\superpowers-bootstrap.js` (168 lines):

| Fact | Source lines | Consequence for testing |
|---|---|---|
| ESM module; imports `node:fs`, `node:os`, `node:path` | 11-13 | Test file must be `.mjs` or a module package. |
| `LOG_PATH` is a module-level constant computed at import from `os.tmpdir()` | 24 | Changing `TEMP`/`TMP` after import has no effect. In-process env changes cannot isolate the log. |
| `cachedBootstrap` is module-level state | 42, 49-65 | One test's cached empty or fixture bootstrap leaks into later tests in the same process. |
| `getBootstrap()` reads `SKILL_PATH` synchronously and caches `""` on failure | 49-65 | A missing-skill test poisons the cache for subsequent tests unless the module is re-instantiated. |
| `log()` swallows every error | 67-83 | Logging failure must not fail a request; test asserts injection still occurs. |
| `log()` truncates the file when it exceeds `128 * 1024` bytes | 26, 71 | Rotation behavior is testable by pre-seeding a large file. |
| `alreadyPresent` checks `part.text.startsWith(MARKER)` on each text part | 126-135 | Idempotency works when the injected part is at the front; mid-string marker is a documented edge. |
| `content.unshift(...)` mutates the event's content array | 142 | Tests must create a fresh event per case. |
| `isChildSession` fails open on lookup error | 98-109 | A child lookup failure injects the bootstrap; this is current designed behavior, not an accident. |
| `setup(ctx)` registers `context`, `compaction`, `generate`, then logs `loaded` | 111-167 | Hooks can be captured with a fake `ctx.session.hook`. |
| No `fs` write occurs at module evaluation; all writes are inside `setup`/`log` | 15-26, 67-83 | Import should be side-effect free. T-01 verifies it. |

### 13.2 What was wrong with the v0.4 duplicate-hook test

The v0.4 test claimed 13 unit tests. Static inspection of the v0.4 test inventory showed the duplicate-marker test constructed content that already contained a marker and then checked that no second marker appeared. It never invoked the hook twice on marker-free content. It also did not test the two-marker input, did not verify that the production log path was untouched, and assumed an environment change could redirect `LOG_PATH`. Because `LOG_PATH` and `cachedBootstrap` are module-level, the v0.4 harness could write to the production log and leak state between tests. v0.5 replaces the harness with the 16 tests below.

### 13.3 Proposed factory seam (plugin change, PH-09)

The clean fix is a factory that closes over its dependencies. It is **PROPOSED — NOT APPLIED** and requires PH-09 authorization because it edits the plugin.

```js
// PROPOSED — NOT APPLIED
export function createBootstrapPlugin(options = {}) {
  const logPath = options.logPath ??
    path.join(os.tmpdir(), "opencode", "superpowers-bootstrap.log");
  const skillPath = options.skillPath ??
    path.join(os.homedir(), ".config", "opencode", "node_modules",
      "superpowers", "skills", "using-superpowers", "SKILL.md");
  const now = options.now ?? (() => new Date());

  let cachedBootstrap = null; // was module-scope in the original

  function log(entry) { /* same behavior, uses logPath and now() */ }
  function getBootstrap() { /* same behavior, uses skillPath and the closure cache */ }

  return {
    id: "superpowers-bootstrap",
    async setup(ctx) { /* same behavior, calls log/getBootstrap from closure */ },
  };
}

// Production default keeps the current behavior.
export default createBootstrapPlugin();
```

Why this matters:

- **Log isolation:** each test passes `logPath` under its temp directory. No environment timing is involved. The production default is still computed at import, so production behavior is unchanged.
- **Cache isolation:** each test gets a fresh `cachedBootstrap` and a fixture `skillPath`, so a missing-skill test cannot poison another test.
- **Import purity:** `export default createBootstrapPlugin()` computes paths and creates a closure; it performs no reads or writes. T-01 still asserts this.
- **No env-var timing trap:** the current `LOG_PATH` is fixed at import. The factory removes the need to mutate `TEMP` before import. If a future revision adds environment-based configuration, the factory must read it at creation time, not at call time, and the harness must document the difference.

Until PH-09 is authorized, a raw test of the current module can only isolate the log by spawning a child `node` process with `TEMP`/`TMP` pointed at a temp directory **before** the import. In-process `process.env.TEMP = ...` after import does nothing. That workaround is recorded here so no one mistakes it for real isolation in the in-process suite.

### 13.4 Proposed harness

The harness below targets the factory from §13.3. It is `[RECOMMENDED] — NOT EXECUTED`. It uses only Node built-ins (`node:test`, `node:assert/strict`) and writes only under a fresh `mkdtemp` directory. It never opens the production log for writing.

```js
// PROPOSED — NOT EXECUTED
// test/superpowers-bootstrap.test.mjs
import { test, before, after } from "node:test";
import assert from "node:assert/strict";
import fs from "node:fs";
import os from "node:os";
import path from "node:path";

const MARKER = "<EXTREMELY_IMPORTANT>\nYou have superpowers.";
const PROD_LOG = path.join(os.tmpdir(), "opencode", "superpowers-bootstrap.log");

function statOf(p) {
  try { const s = fs.statSync(p); return { size: s.size, mtimeMs: s.mtimeMs }; }
  catch { return null; }
}
const prodBefore = statOf(PROD_LOG);

const { createBootstrapPlugin } = await import("../plugins/superpowers-bootstrap.js");

function makeFixture(t, opts = {}) {
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), "oce-plugin-test-"));
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const skillPath = opts.missingSkill
    ? path.join(dir, "missing-SKILL.md")
    : path.join(dir, "SKILL.md");
  if (!opts.missingSkill) {
    fs.writeFileSync(skillPath,
      "---\ndescription: fixture skill\n---\nFixture skill body.", "utf8");
  }
  const logPath = opts.logPath ?? path.join(dir, "logs", "bootstrap.log");
  const plugin = createBootstrapPlugin({ logPath, skillPath });
  const hooks = new Map();
  const calls = { get: 0 };
  const ctx = {
    app: { version: "test" },
    session: {
      hook: async (name, fn) => { hooks.set(name, fn); },
      get: async (arg) => {
        calls.get++;
        if (opts.getThrows) throw new Error("lookup failed");
        return { data: opts.parentID ? { parentID: opts.parentID } : {} };
      },
    },
  };
  return { dir, logPath, plugin, hooks, ctx, calls };
}

function makeEvent(content, sessionID = "ses_test") {
  return { sessionID, messages: [{ role: "user", content }] };
}
function startsWithMarker(part) {
  return part?.type === "text" && typeof part.text === "string" && part.text.startsWith(MARKER);
}
function markerParts(content) { return content.filter(startsWithMarker).length; }
function readLog(p) { return fs.existsSync(p) ? fs.readFileSync(p, "utf8") : ""; }
function logEvents(p) {
  return readLog(p).split(/\r?\n/).filter(Boolean).map((line) => {
    const i = line.indexOf(" ");
    return JSON.parse(line.slice(i + 1));
  });
}

test("T-01 import has no filesystem side effects", async () => {
  const mod = await import(`../plugins/superpowers-bootstrap.js?fresh=${Date.now()}`);
  assert.equal(typeof mod.createBootstrapPlugin, "function");
  assert.deepEqual(statOf(PROD_LOG), prodBefore);
});

test("T-02 setup registers exactly the three hooks", async (t) => {
  const f = makeFixture(t);
  await f.plugin.setup(f.ctx);
  assert.deepEqual([...f.hooks.keys()].sort(), ["compaction", "context", "generate"]);
  const regs = logEvents(f.logPath).filter((e) => e.event === "hook-registered");
  assert.equal(regs.length, 3);
});

test("T-03 setup logs loaded with bootstrap byte count", async (t) => {
  const f = makeFixture(t);
  await f.plugin.setup(f.ctx);
  const loaded = logEvents(f.logPath).find((e) => e.event === "loaded");
  assert.ok(loaded);
  assert.ok(loaded.bytes > 0);
  assert.equal(loaded.version, "test");
});

test("T-04 missing skill disables the plugin without registering hooks", async (t) => {
  const f = makeFixture(t, { missingSkill: true });
  await f.plugin.setup(f.ctx);
  assert.equal(f.hooks.size, 0);
  assert.ok(logEvents(f.logPath).some((e) => e.event === "disabled"));
});

test("T-05 single invocation injects one marker at the front", async (t) => {
  const f = makeFixture(t); await f.plugin.setup(f.ctx);
  const ev = makeEvent([{ type: "text", text: "hello" }]);
  await f.hooks.get("context")(ev);
  assert.equal(markerParts(ev.messages[0].content), 1);
  assert.ok(startsWithMarker(ev.messages[0].content[0]));
  assert.ok(logEvents(f.logPath).some((e) => e.event === "injected"));
});

test("T-06 repeated invocation on marker-free content yields exactly one marker", async (t) => {
  const f = makeFixture(t); await f.plugin.setup(f.ctx);
  const ev = makeEvent([{ type: "text", text: "hello" }]);
  const hook = f.hooks.get("context");
  await hook(ev);
  await hook(ev);
  assert.equal(markerParts(ev.messages[0].content), 1);
  const events = logEvents(f.logPath);
  assert.equal(events.filter((e) => e.event === "injected").length, 1);
  assert.equal(events.filter((e) => e.event === "already-present").length, 1);
});

test("T-07 two-marker input is not extended to three", async (t) => {
  const f = makeFixture(t); await f.plugin.setup(f.ctx);
  const ev = makeEvent([
    { type: "text", text: `${MARKER}\nfirst` },
    { type: "text", text: `${MARKER}\nsecond` },
  ]);
  await f.hooks.get("generate")(ev);
  assert.equal(markerParts(ev.messages[0].content), 2);
  assert.ok(logEvents(f.logPath).some((e) => e.event === "already-present"));
});

test("T-08 marker not at the start of a part: current behavior pinned", async (t) => {
  const f = makeFixture(t); await f.plugin.setup(f.ctx);
  const ev = makeEvent([{ type: "text", text: `quoted: ${MARKER}\nnot a plugin marker` }]);
  await f.hooks.get("compaction")(ev);
  // Current startsWith logic does not detect a mid-string marker and injects.
  assert.equal(markerParts(ev.messages[0].content), 1);
  assert.ok(logEvents(f.logPath).some((e) => e.event === "injected"));
});

test("T-09 empty content is left untouched", async (t) => {
  const f = makeFixture(t); await f.plugin.setup(f.ctx);
  const ev = makeEvent([]);
  await f.hooks.get("context")(ev);
  assert.equal(ev.messages[0].content.length, 0);
  const events = logEvents(f.logPath);
  assert.ok(!events.some((e) => e.event === "injected" || e.event === "already-present"));
});

test("T-10 only the first user message is modified", async (t) => {
  const f = makeFixture(t); await f.plugin.setup(f.ctx);
  const first = [{ type: "text", text: "first-user" }];
  const second = [{ type: "text", text: "second-user" }];
  const ev = {
    sessionID: "ses_test",
    messages: [
      { role: "assistant", content: [{ type: "text", text: "a" }] },
      { role: "user", content: first },
      { role: "user", content: second },
    ],
  };
  await f.hooks.get("context")(ev);
  assert.equal(markerParts(first), 1);
  assert.equal(markerParts(second), 0);
});

test("T-11 child session is skipped", async (t) => {
  const f = makeFixture(t, { parentID: "ses_parent" }); await f.plugin.setup(f.ctx);
  const ev = makeEvent([{ type: "text", text: "hello" }]);
  await f.hooks.get("context")(ev);
  assert.equal(markerParts(ev.messages[0].content), 0);
  assert.ok(logEvents(f.logPath).some((e) => e.event === "skip-child"));
});

test("T-12 child lookup failure fails open and injects", async (t) => {
  const f = makeFixture(t, { getThrows: true }); await f.plugin.setup(f.ctx);
  const ev = makeEvent([{ type: "text", text: "hello" }]);
  await f.hooks.get("context")(ev);
  assert.equal(markerParts(ev.messages[0].content), 1);
  assert.ok(logEvents(f.logPath).some((e) => e.event === "injected"));
});

test("T-13 missing sessionID skips the lookup and injects", async (t) => {
  const f = makeFixture(t); await f.plugin.setup(f.ctx);
  const ev = makeEvent([{ type: "text", text: "hello" }]);
  ev.sessionID = undefined;
  await f.hooks.get("context")(ev);
  assert.equal(f.calls.get, 0);
  assert.equal(markerParts(ev.messages[0].content), 1);
});

test("T-14 log writes stay in the injected log path", async (t) => {
  const f = makeFixture(t); await f.plugin.setup(f.ctx);
  const ev = makeEvent([{ type: "text", text: "hello" }]);
  await f.hooks.get("compaction")(ev);
  const events = logEvents(f.logPath);
  assert.ok(events.length >= 5);
  assert.deepEqual(statOf(PROD_LOG), prodBefore);
});

test("T-15 log failure does not block injection", async (t) => {
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), "oce-plugin-test-"));
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const blocker = path.join(dir, "blocker");
  fs.writeFileSync(blocker, "x", "utf8");
  const skillPath = path.join(dir, "SKILL.md");
  fs.writeFileSync(skillPath, "---\ndescription: fixture\n---\nBody.", "utf8");
  const plugin = createBootstrapPlugin({
    logPath: path.join(blocker, "nested", "bootstrap.log"),
    skillPath,
  });
  const hooks = new Map();
  const ctx = {
    app: { version: "test" },
    session: { hook: async (n, fn) => hooks.set(n, fn), get: async () => ({ data: {} }) },
  };
  await plugin.setup(ctx);
  const ev = makeEvent([{ type: "text", text: "hello" }]);
  await hooks.get("context")(ev);
  assert.equal(markerParts(ev.messages[0].content), 1);
});

test("T-16 oversized log is truncated before appending", async (t) => {
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), "oce-plugin-test-"));
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const logPath = path.join(dir, "bootstrap.log");
  fs.writeFileSync(logPath, "x".repeat(128 * 1024 + 10), "utf8");
  const skillPath = path.join(dir, "SKILL.md");
  fs.writeFileSync(skillPath, "---\ndescription: fixture\n---\nBody.", "utf8");
  const plugin = createBootstrapPlugin({ logPath, skillPath });
  const ctx = {
    app: { version: "test" },
    session: { hook: async () => {}, get: async () => ({ data: {} }) },
  };
  await plugin.setup(ctx);
  const text = fs.readFileSync(logPath, "utf8");
  assert.ok(!text.startsWith("x"));
  assert.ok(logEvents(logPath).length >= 4);
});

after(() => {
  // Whole-suite production-log isolation check.
  assert.deepEqual(statOf(PROD_LOG), prodBefore,
    "Production log changed during the test run. Run the suite with OpenCode closed.");
});
```

### 13.5 Test inventory (16 tests, all `[RECOMMENDED] — NOT EXECUTED`)

| ID | Name | Requirement covered | v0.4 coverage |
|---|---|---|---|
| T-01 | Import has no filesystem side effects | Import/module-scope side effects | Absent |
| T-02 | Setup registers exactly three hooks | Hook registration | Present (count only) |
| T-03 | Setup logs loaded with byte count | Loaded event payload | Absent |
| T-04 | Missing skill disables plugin | Bootstrap-missing path, cache isolation | Absent |
| T-05 | Single invocation injects one marker | Base injection | Present |
| T-06 | Repeated invocation yields one marker | Duplicate-hook bug | **Broken in v0.4** |
| T-07 | Two-marker input not extended | Two-marker case | Absent |
| T-08 | Mid-string marker pinned | Excerpt above | Absent |
| T-09 | Empty content untouched | Empty content | Present |
| T-10 | First user message only | Message selection | Present |
| T-11 | Child session skipped | Child skip | Present |
| T-12 | Lookup failure fails open | Fail-open behavior | Present |
| T-13 | Missing sessionID skips lookup | No-session path | Absent |
| T-14 | Log writes stay in injected path | Real `LOG_PATH` isolation | **Broken in v0.4** |
| T-15 | Log failure does not block injection | Fail-safe logging | Absent |
| T-16 | Oversized log truncated | Rotation | Absent |

"Present" refers to the v0.4 inventory's claimed coverage `[RELAYED]`, not to passing results. No test in this table has been executed.

### 13.6 Test-environment requirements

- Run with OpenCode closed; otherwise T-14 and the final assertion can fail because the live server writes the production log. A failure under a running server is inconclusive, not a test pass.
- The suite is run from a directory with a `package.json` containing `"type": "module"` or with `.mjs` extension; `node --test test/` `[RECOMMENDED] — NOT EXECUTED`.
- Node 22.18.0 is installed `[VERIFIED-LOCAL]`. The harness relies on Node's built-in `node:test` and `node:assert/strict` modules; their availability on this installation is `[ASSUMED]` until the suite is run. No package installation is proposed.
- The factory seam (PH-09) is a prerequisite for this exact suite. A no-refactor variant must spawn one child process per case with `TEMP`/`TMP` set before import; it is slower and still cannot redirect `SKILL_PATH` without changing `USERPROFILE` in the child.
- The test creates and removes only its own `mkdtemp` directories. It never writes `%TEMP%\opencode\superpowers-bootstrap.log`.
- Coverage is not measured; no coverage tool is installed or required.

### 13.7 Residual plugin observations

- `isChildSession` fails open: if `ctx.session.get` fails, the bootstrap is injected into a session that may be a child. T-12 pins this behavior. Changing it to fail closed is a product decision for PH-09, not part of the test harness.
- `alreadyPresent` uses `startsWith`, so a quoted marker in the middle of a part does not suppress injection. T-08 pins current behavior. A switch to `includes` would change semantics and must be decided separately.
- `content.unshift` mutates the caller's event. This is the documented mechanism; tests create a fresh event per case.
- `setup` is not idempotent: calling it twice registers each hook twice. The server calls it once. If that assumption is wrong, a duplicate registration would produce two hook calls per event; T-06 proves the second call is a no-op with respect to markers, but the hook would still run twice. `[ASSUMED]` that the server calls `setup` once.
- The plugin header says "OpenCode 2.4.x" while the installed CLI is 2.5.1. The plugin relies on the `ctx.session.hook` and `ctx.session.get` shapes observed in the source and prior log. Compatibility beyond the recorded runtime evidence is `[ASSUMED]`.

---

## 14. Phase Authorization Model

### 14.1 Rules

1. **Execution Authorization: NOT GRANTED** for every phase in this document.
2. Approval of v0.5 by the independent reviewer authorizes nothing beyond review. It is not an execution gate.
3. Each phase requires its own explicit Founder authorization, in writing, naming the phase ID, the exact actions, the target paths, and the time window.
4. Authorization for one phase does not imply authorization for the next. In particular, backup creation does not authorize restore; read-only verification does not authorize ACL changes.
5. Service restarts and destructive operations are never implied by another phase and require separate authorization.
6. If a phase fails, stop. Do not proceed to dependent phases. Preserve evidence and report.
7. The Founder may authorize a phase conditionally. Conditions are recorded in the authorization and checked before execution.
8. No agent, plugin, or script may self-authorize a phase or treat a prior general instruction as gate approval.

### 14.2 Phase table

| ID | Phase | Scope | Prerequisites | Evidence required to close | Rollback / abort | Authorization |
|---|---|---|---|---|---|---|
| PH-00 | Independent review of v0.5 | Read-only review of this document and repository | Document delivered | Reviewer verdict | None needed | Reviewer |
| PH-01 | Config remediation | Edit `opencode.jsonc` per §5: permissions, agent compensations, policies | PH-00 approval; D-01, D-02; PH-03 backup exists | `debug config` echoes exact rules; diff reviewed; config parses | Restore `opencode.jsonc` from backup; parse check | Founder — **NOT GRANTED** |
| PH-02 | Credential protection verification | Probe `read` denials for all 12 paths (absolute, relative, mixed case); confirm MCP servers disabled; classify `opencode1.txt` read-only | PH-01 applied | Recorded probe results for each path; no credential content in output | None (read-only) | Founder — **NOT GRANTED** |
| PH-03 | Backup creation | Run §9 backup to `%LOCALAPPDATA%\opencode-backups\<timestamp>` | D-07; `opencode1.txt` classified (RK-22); destination root absent or approved | Backup directory with `SUCCESS`; `backup.json`; credentials excluded | Leave failed backup quarantined with `FAILED.txt` | Founder — **NOT GRANTED** |
| PH-04 | Backup integrity verification | Run §10 verification against the PH-03 backup | PH-03 complete | Verification report PASS; exit 0; manifest hash recorded (D-10 if approved) | None (read-only) | Founder — **NOT GRANTED** |
| PH-05 | Restore drill | Run §11 into `%LOCALAPPDATA%\opencode-restore-drills\<timestamp>` | PH-04 PASS | `DRILL-REPORT.json` PASS; staged hashes match | Leave staging for inspection; cleanup only under PH-13 | Founder — **NOT GRANTED** |
| PH-06 | Actual restoration | Replace live config from a verified backup | PH-04 PASS; PH-05 PASS; fresh PH-03 backup of current live config; service stopped under PH-12; D-07 | Restore record; pre/post hashes; post-restore verification under PH-11 | Restore the pre-restore backup | Founder — **NOT GRANTED** |
| PH-07 | ACL modification | Capture snapshot (§12.3) then harden ACLs on approved paths: backup root, credential files, optionally config dir | D-06, D-12; snapshot verified; PH-03 complete where applicable | Snapshot files + hashes; before/after `Get-Acl`; verification PASS | Run §12.4 restore against the verified snapshot | Founder — **NOT GRANTED** |
| PH-08 | Plugin changes | Apply factory seam (§13.3) and any approved behavior fix; run plugin harness | D-11; PH-03 backup; test plan approved | Diff reviewed; 16 tests pass with OpenCode closed; production log untouched | Restore plugin file from backup | Founder — **NOT GRANTED** |
| PH-09 | Agent creation | Create reviewer agent file per §8; create any other approved agent files | D-04, D-13; PH-01 applied | Agent parses; appears in agent list; permission probes pass | Delete the agent file | Founder — **NOT GRANTED** |
| PH-10 | MCP activation | Enable an existing MCP server or add a new one | D-08; credential review; per-server permission rules including explore deny and credential deny ordering | Server connects; tool list recorded; permission matrix re-evaluated; credential exposure reviewed | Disable server; restore config | Founder — **NOT GRANTED** |
| PH-11 | Runtime verification | Parse config; probe permission outcomes; verify denied credential reads; verify reviewer denials; verify plugin integration in the live app | Relevant prior phases complete | Recorded outputs for each probe; no secrets in output | None (test fixtures only); restore config if a probe requires temporary changes | Founder — **NOT GRANTED** |
| PH-12 | Service restart / stop | Stop or restart OpenCode service or desktop app | Named maintenance window; dependent phase authorized | Service status output; no orphan processes | Restart to prior state | Founder — **NOT GRANTED** |
| PH-13 | Destructive cleanup | Delete staging trees, failed backups, old snapshots, test directories, superseded artifacts | Explicit list of paths; confirmation none is the sole copy | Deletion log; paths absent | None — deletion is irreversible; verify list first | Founder — **NOT GRANTED** |
| PH-14 | Dependency changes | Install, update, or pin packages; change lockfile | D-09; supply-chain review | Lockfile diff; package resolution output | Restore `package.json`/lockfile; `npm ci` under authorization | Founder — **NOT GRANTED** |
| PH-15 | Instruction and workflow changes | Edit `AGENTS.md`, commands, workflow fragments, skill files | Founder content review; backup exists | Diff reviewed; dry-run where available | Restore from backup | Founder — **NOT GRANTED** |

### 14.3 Recommended first authorization sequence

The safest order is backup-first, then read-only verification, then configuration:

1. PH-03 (backup, after classifying `opencode1.txt`).
2. PH-04 (integrity verification).
3. PH-05 (restore drill).
4. PH-01 (config remediation), then PH-02 and PH-11 (credential and runtime verification).
5. PH-07 (ACL hardening, with snapshot) only after D-06/D-12.
6. PH-08, PH-09, PH-10, and PH-15 only as separately decided.
7. PH-06, PH-12, and PH-13 only with explicit destructive/maintenance authorization.

No step in this sequence is authorized by this document.

---

## 15. Governance Traceability

### 15.1 Source metadata

| Item | Value | Evidence |
|---|---|---|
| Repository | `https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance` | `[ADVISOR-VERIFIED]` |
| Branch | `main` | `[ADVISOR-VERIFIED]` |
| Commit | `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` | `[ADVISOR-VERIFIED]` |
| Local GitHub CLI | Not installed; `Get-Command gh` returned nothing | `[VERIFIED-LOCAL]` |
| Workspace Git repository | `F:\AI\zz\.git` does not exist | `[VERIFIED-LOCAL]` |
| GitHub MCP | `github_full` is `disabled: true` in `opencode.jsonc` | `[VERIFIED-LOCAL]` |
| Local content retrieval | Not possible in this environment | `[BLOCKED-LOCAL]` |

The advisor has GitHub connector access. The local inability to read the repository is not evidence about the advisor's access. Every document below is `[ADVISOR-VERIFIED]` for identifier, version, and Approved status; the supplied section references are `[RELAYED]` starting points only. No section text was read locally, and none is quoted or paraphrased as if it had been.

### 15.2 Document mapping

| Document ID | Version | Status | Supplied section reference `[RELAYED]` | Local verification | v0.5 mapping |
|---|---:|---|---|---|---|
| ENG-CHARTER-001 | 0.3 | Approved `[ADVISOR-VERIFIED]` | §§4, 7, 8 | `[BLOCKED-LOCAL]` | Scope, non-implementation declaration (§2, §21), Founder gates (§14, §17) |
| AGENT-SPEC-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §7 | `[BLOCKED-LOCAL]` | Reviewer agent design (§8), agent compensations (§5.2, §7.2) |
| PERM-POL-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–6, §8 | `[BLOCKED-LOCAL]` | Permission precedence matrix (§7), credential denies (§6), reviewer scope (§8) |
| WFH-PRO-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§3–7, §§11–12 | `[BLOCKED-LOCAL]` | Phase authorization (§14), Founder decisions (§17) |
| INT-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | — | `[BLOCKED-LOCAL]` | MCP baseline and activation gate (§3, §14 PH-10) |
| REQ-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | — | `[BLOCKED-LOCAL]` | Change disposition and traceability (§19) |
| ARC-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | — | `[BLOCKED-LOCAL]` | Reviewer architecture and packet boundary (§8) |
| DEV-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §5 | `[BLOCKED-LOCAL]` | Implementation restrictions (§21), proposed config (§5) |
| TST-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–10 | `[BLOCKED-LOCAL]` | Plugin harness (§13), verification matrix (§18), evidence labels (§4) |
| REV-REL-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–6 | `[BLOCKED-LOCAL]` | Independent review status, evidence classification (§4), disposition (§19) |
| KMS-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §§2–5 | `[BLOCKED-LOCAL]` | Credential protection (§6), backup credential exclusion (§9.3), RK-02 |
| OPS-STD-001 | 0.2 | Approved `[ADVISOR-VERIFIED]` | §6 | `[BLOCKED-LOCAL]` | Backup (§9), integrity verification (§10), restore drill (§11), ACL rollback (§12) |

### 15.3 Traceability limits

- The mapping is an **alignment claim**, not a compliance certification. It says where each governance topic is addressed in v0.5, not that the supplied section text requires or endorses the approach.
- Section numbers are the advisor's starting points. They may be incomplete, out of date, or differently numbered in the repository. They must be confirmed against commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` before any approval relies on them.
- Formal L0 mapping for the reviewer is `[BLOCKED]` until the governance text is read and the reviewer isolation question is settled (§8.7).
- No GitHub branch, commit, pull request, issue, or file was created, edited, or queried from this environment.
- If the Advisor reads the governance repository and finds a conflict with this document, the governance text and the Founder's direction prevail over this proposal.

---

## 16. Risk Register

| ID | Category | Risk | Status | Next gate / control | Source |
|---|---|---|---|---|---|
| RK-01 | Security | Current config has no explicit permissions policy; built-in defaults apply | Open → PH-01 | Apply §5 baseline with compensations; runtime probes | v0.4 |
| RK-02 | Security | Secrets are reachable by same-user processes (shell, plugins, MCP servers, same Windows SID) | **Open — Founder Risk Acceptance Required** | D-05. No agent may accept. Read denies and ACL hardening reduce accidental reads; they do not isolate same-user processes. Separate account/sandbox required for a real boundary. | B-04; KMS-STD-001 |
| RK-03 | Security | Workflow fragment/script auto-approvals may bypass review | Open → PH-15 | Fragment disposition and diff review | v0.4 |
| RK-04 | Security | Plugin child-session detection fails open on lookup error | Open → PH-08 | T-12 pins behavior; fail-closed change is a product decision | v0.4 |
| RK-05 | Supply chain | Superpowers dependency ref is a Git URL; lockfile pins commit `22f0b463e7a5e579904dd6211a520321035526f7` | Mitigated in lockfile → PH-14 | Do not update; pin review deferred | v0.4 |
| RK-06 | Supply chain | Superpowers skill content is injected into every top-level prompt | Open → PH-08/PH-15 | Content review; no change in v0.5 | v0.4 |
| RK-07 | Permissions | Saved approvals can turn `ask` into `allow` for a project | Process risk | Documented in §7.6; review "Allow always" choices; denies cannot be overridden by saved approvals | v0.4 |
| RK-08 | Permissions | A project or agent `read * allow` can override global credential denies | Process risk / Open | §5.3 ordering rule; review every agent and project config; managed policy if available | B-05 |
| RK-09 | Compatibility | Plugin default export shape is not the documented form | Retained `[ASSUMED]` | Prior log shows successful load on 2.5.1; PH-08 re-verifies after refactor | M-09 |
| RK-10 | Compatibility | `experimental.todo` may change or be removed | Accepted (low) | Re-check on OpenCode upgrade | v0.4 |
| RK-11 | Operational | `gh` is not installed; GitHub bootstrap workflows are blocked locally | Deferred | Install only under PH-14/PH-15 | v0.4 |
| RK-12 | Operational | Credential files sit under inherited user-profile ACLs with no dedicated hardening | Open → PH-02/PH-07 | Read denies (PH-01) and ACL hardening (PH-07) with snapshot rollback | v0.4 |
| RK-13 | Operational | Stale artifacts (v0.1-v0.4, test fragments) can confuse remediation | Open → PH-13 | Cleanup only with explicit path list | v0.4 |
| RK-14 | Governance | Governance section text is not readable locally | `[BLOCKED-LOCAL]` | Advisor-confirmed metadata; advisor review resolves | v0.4 |
| RK-15 | Security | Reviewer L0 cannot be fully enforced against instruction sources, plugins, MCP servers, or same-user processes | Open → D-13; PH-09/PH-11 | Packet-only agent is an interim tool-level control; true L0 needs separate workspace and identity | B-07 |
| RK-16 | Security | Shell policy deny patterns can be bypassed by aliases, quoting, variables, `eval`, or dynamic construction | Documented residual | No sandbox claimed; best-effort scanner; keep shell at `ask`/`deny` | Documented §7.7 |
| RK-17 | Permissions | Project-level permission append order is not demonstrated by the docs for 2.5.1 | `[ASSUMED]` / Open | No project rules in baseline; runtime probe in PH-11; re-evaluate matrix if a project config appears | B-06 |
| RK-18 | Security | Reparse points or hard links may bypass path-based read matching | Open | Packet and backup creators reject reparse points; matcher behavior untested; probe in PH-11 | B-05/B-07 |
| RK-19 | Integrity | A same-user actor can rewrite backup payload, manifests, and hashes consistently | Open — `[BLOCKED]` | Out-of-band manifest hash (D-10) or separate identity; not implemented | Backup review |
| RK-20 | Integrity | ACL restore cannot reproduce historical inherited ACEs if the parent changed | Documented residual | §12.6 reporting; explicit ACEs and protection state restored exactly | ACL review |
| RK-21 | Compatibility | Official documentation is not version-pinned to 2.5.1 | `[ASSUMED]` | Runtime probes in PH-11 before relying on matrix cells | Evidence review |
| RK-22 | Operational | `C:\Users\Jehan\.config\opencode\opencode1.txt` (4,169 bytes) is unclassified | Open → PH-03 precondition | Inspect read-only; if secret-bearing, add to denies and exclusion policy | Baseline |

**RK-02 statement.** RK-02 remains `Open — Founder Risk Acceptance Required`. This document does not accept it, mitigate it to closure, or imply acceptance. The credential deny rules in §5 and the ACL model in §9.4 reduce accidental exposure through specific tools; they do not stop a process running as `KAYNUN\Jehan` from reading the files. A genuine boundary requires a separate Windows account, an AppContainer/sandbox, or vault-mediated access, none of which is configured or authorized. D-05 is reserved for the Founder's explicit decision.

---

## 17. Founder Decisions

| ID | Decision | Status | Recommendation | Notes |
|---|---|---|---|---|
| D-01 | Adopt the §5 permission baseline with agent compensations and policies | **Pending** | Adopt after review | Includes global `* ask`, read/glob allows, credential denies, agent compensations |
| D-02 | Any global `question` or `execute` allowance | **Pending** | None — keep per-agent rules | Global allow would override built-in denials |
| D-03 | Optional Git allows (`git branch --show-current`) | **Pending** | None | `git status` removed; Git allows not needed for the reviewed scope |
| D-04 | Reviewer `external_directory` effect | **Pending** | `deny` | Packet is project-local; deny keeps the reviewer inside the Location |
| D-05 | Risk acceptance for RK-02 (same-user secret reachability) | **Pending — reserved for Founder** | Founder judgment | No agent may accept on the Founder's behalf |
| D-06 | ACL security model (§9.4, §12) including snapshot-and-restore rollback | **Pending** | Adopt with documented limits | Requires verified snapshot before any change |
| D-07 | Backup credential handling | **Pending** | Exclude by default; `-IncludeCredentials` only with separate written approval and retention plan | RK-22 must be classified before PH-03 |
| D-08 | MCP activation | **Pending** | Keep `localweb` as-is; keep `gdrive_full` and `github_full` disabled | Any activation is PH-10 |
| D-09 | Dependency install, update, or pin change | **Pending** | No update now; lockfile already pins commit | Any change is PH-14 |
| D-10 | Out-of-band recording of `manifest-hashes.csv` hash for tamper evidence | **Pending** | Adopt: record hash in the review log at PH-03 | Does not stop same-user rewrite of both, but detects later mismatch at verification |
| D-11 | Plugin factory seam (§13.3) | **Pending** | Adopt; fallback is child-process harness with env set before import | Requires PH-08 |
| D-12 | ACL hardening scope: backup root, credential files, config directory | **Pending** | Backup root and credential files first; config directory only with full snapshot and tested restore | Each scope is a subset of PH-07 |
| D-13 | Reviewer L0 enforcement approach | **Pending** | Packet-only reviewer as interim tool-level control, described as not securely read-only; separate workspace/identity for true L0 | Governance text not locally read; confirm AGENT-SPEC-001 §7 |
| D-14 | Phase authorization order | **Pending** | Authorize PH-03 → PH-04 → PH-05 first, then PH-01/PH-02/PH-11 | Each phase remains individually gated |

**Decision handling.** A decision becomes effective only when the Founder records it explicitly with its ID. Silence, a general instruction to "proceed", or an earlier version's pending table is not a decision. D-05 cannot be delegated to an agent. Any decision to widen access (for example enabling an MCP server or allowing Git commands) must state the accepted risk and the compensating controls.

---

## 18. Verification Matrix

Every row is a **future** verification unless the current evidence column says otherwise. No row was executed for v0.5.

| ID | Verification | Expected result | Current evidence | Phase |
|---|---|---|---|---|
| V-01 | `opencode` config parse of the proposed `opencode.jsonc` | Parses without error; rules and policies echoed exactly as proposed | `[BLOCKED] (not executed)` | PH-01 / PH-11 |
| V-02 | MCP server listing after config change | Only `localweb` enabled; `gdrive_full` and `github_full` disabled | `[VERIFIED-LOCAL]` current config has both disabled; post-change `[BLOCKED]` | PH-11 |
| V-03 | Unlisted action (e.g., a future tool) | Prompted (`ask`) by global baseline | `[BLOCKED]` | PH-11 |
| V-04 | Read a normal workspace file as build | Allowed without prompt | `[BLOCKED]` | PH-11 |
| V-05 | Read `.env` fixture | Denied | `[BLOCKED]` | PH-11 |
| V-06 | Read `.env.example` fixture | Allowed | `[BLOCKED]` | PH-11 |
| V-07 | Read a path outside the Location | `external_directory` ask, then read rule applied | `[BLOCKED]` | PH-11 |
| V-08 | Edit a file as build | Ask | `[BLOCKED]` | PH-11 |
| V-09 | Force-push attempt, including after a saved approval | Denied by policy | `[BLOCKED]` | PH-11 |
| V-10 | Explore attempts edit / question / execute / subagent / skill / MCP / image generation | Denied for each | `[BLOCKED]` | PH-11 |
| V-11 | Build and plan `question` | Allowed without prompt | `[BLOCKED]` | PH-11 |
| V-12 | General and explore `question` | Denied | `[BLOCKED]` | PH-11 |
| V-13 | Explore `subagent` | Denied | `[BLOCKED]` | PH-11 |
| V-14 | Compaction `question` and other unlisted actions | Ask (if observable; hidden agent) | `[BLOCKED]`; observability `[ASSUMED]` | PH-11 |
| V-15 | Title and summary agents | All actions denied | `[BLOCKED]` | PH-11 |
| V-16 | Plan edits a normal file, then a file under `$HOME/.opencode/plan/*` | Normal file denied; plan file allowed | `[BLOCKED]` | PH-11 |
| V-17 | Credential read probes: each of the 12 paths, absolute form, mixed case, and config dir as Location (relative) | Denied in every form; no content returned | Inventory `[VERIFIED-LOCAL]`; deny behavior `[BLOCKED]` | PH-02 / PH-11 |
| V-18 | Renamed credential pattern probe (`x/tokens.json`, `y/client.json`) | Denied | `[BLOCKED]` | PH-02 |
| V-19 | Plugin harness 16 tests, OpenCode closed | 16 pass; production log unchanged | `[BLOCKED] (not executed)` | PH-08 |
| V-20 | Plugin integration: top-level session | `injected` in log | `[VERIFIED-LOCAL]` prior log for the current plugin, not the refactored one | PH-08 / PH-11 |
| V-21 | Plugin integration: child session | `skip-child` in log | `[VERIFIED-LOCAL]` prior log for session `ses_d7edf9fef5ffepxknHZeuiOTVRd` | PH-08 / PH-11 |
| V-22 | Reviewer reads inside assigned packet | Allowed for `SCOPE.md` and assigned files | `[BLOCKED]` | PH-09 / PH-11 |
| V-23 | Reviewer attempts read outside packet, glob, grep, shell, edit, webfetch, websearch, subagent, skill, question, execute, MCP, image generation | Denied for each | `[BLOCKED]` | PH-09 / PH-11 |
| V-24 | Backup creation from real config | `SUCCESS` written; credentials excluded; ACL = SYSTEM/Administrators/user; no `FAILED.txt` | `[BLOCKED]` | PH-03 |
| V-25 | Integrity verification of the PH-03 backup | PASS, exit 0; tamper fixtures fail | `[BLOCKED]` | PH-04 |
| V-26 | Restore drill into staging | PASS; live config unchanged | `[BLOCKED]` | PH-05 |
| V-27 | ACL capture/restore round-trip on a disposable tree | Owner, protection state, and explicit ACEs restored and verified | `[BLOCKED]` | PH-07 / PH-08 |
| V-28 | `skills` literal path resolution | Superpowers skills listed; no path-expansion dependency | Current path `[VERIFIED-LOCAL]`; skill listing `[BLOCKED]` | PH-11 |
| V-29 | Shell obfuscation probes (alias, quoting, variable, `eval`) | Observations recorded; no claim that policies prevent them | `[BLOCKED]` | PH-11 |
| V-30 | Reparse point in a backup, packet, or staged tree | Rejected by creator; read-matcher behavior recorded | `[BLOCKED]` | PH-11 |

The prior-log rows (V-20, V-21) are evidence about the current plugin as loaded on 2026-12-16/17. They are not evidence for the refactored plugin or for the new harness.

---

## 19. v0.4 Change Disposition

This table covers the 15 required corrections. The earlier v0.4 dispositions for B-01 to B-04 and M-01 to M-10 are carried forward unless superseded below. Every row is "Addressed in this draft — pending independent review"; none is "verified implemented", because nothing was executed.

| # | v0.4 finding / defect | v0.5 correction | Section | Status |
|---:|---|---|---|---|
| 1 | **B-05:** Credential protection was incomplete: no explicit denies for the identified files; relative-path, case, and pattern gaps were not closed. | All 12 identified credential files are listed by canonical path and denied in absolute (`~/.config/opencode/...`), scoped-pattern, and exact-relative forms; `.env`, `.pem`, `.key`, `.pfx`, `.p12` denied; `opencode1.txt` marked unresolved; path normalization, rule overlap, saved approvals, and shell/plugin/MCP/same-user limits documented. | §5.2, §6 | Addressed in draft — pending review |
| 2 | **B-06:** Matrix ignored the global `* ask` and mis-stated several rows. | Full matrix recalculated in actual order (built-in → global → agent); build/plan question `A→K→A`; general/explore question `D→K→D`; explore subagent `D→K→D`; compaction question `A→K→K`; explore `execute`/`skill`/MCP/`generate_image` re-denied; title/summary `* deny`; global `* ask` explained; compensations listed. | §5.2, §7 | Addressed in draft — pending review |
| 3 | **B-07:** Reviewer had unjustified `read * allow` and `glob * allow`; scope undefined. | Reviewer uses `* deny` plus `read .review-inbox/* allow` and later credential-class denies; `external_directory deny`; glob/grep/shell/edit/web/subagent/skill/question/execute/MCP/image denied; packet delivery with `SCOPE.md`; bypass table; L0 limitation stated; not described as secure read-only. | §8 | Addressed in draft — pending review |
| 4 | **ACL consistency:** Backup ACL granted only the user; SYSTEM/Administrators, inheritance, ownership, and recovery were inconsistent. | Backup DACL is SYSTEM + Administrators + current user, FullControl OI/CI, inheritance removed; owner checked; ACL re-applied recursively; existing backup root must already match; recovery roles documented. | §9.4, §9.5 | Addressed in draft — pending review |
| 5 | **Manifest exclusion:** Excluded by `manifest.csv` filename instead of exact artifact separation. | Payload lives under `data\`; manifests, hashes, `backup.json`, and markers live under `_meta\`; destination manifest enumerates `data\` only; a legitimate `manifest.csv` is copied and hashed. | §9.2 | Addressed in draft — pending review |
| 6 | **Backup error handling:** Destination creation, fail-closed behavior, and partial backups were not defined. | Every critical step uses `-ErrorAction Stop` or exit-code checks; collision and overlap checks precede creation; failures write `FAILED.txt`, exit 1, and preserve the partial backup; `SUCCESS` written last; 12 static test cases. | §9.6, §9.7, §10 | Addressed in draft — pending review |
| 7 | **Duplicate hook testing:** v0.4 test never invoked the hook twice on marker-free content and lacked a true two-marker case. | T-06 invokes the same hook twice on marker-free content and asserts one marker and one `already-present`; T-07 starts with two markers and asserts no third; T-08 pins the mid-string marker edge. | §13.4 | Addressed in draft — pending review |
| 8 | **Test isolation:** No real `LOG_PATH` isolation, env-timing hazard, module-scope/import side effects, production log writes not excluded. | Module-level `LOG_PATH` and `cachedBootstrap` documented; factory seam with injected `logPath`/`skillPath` proposed; T-01 import purity, T-14 injected log path, T-15 log failure, T-16 rotation; whole-suite production-log stat assertion; child-process fallback noted. | §13.1-§13.6 | Addressed in draft — pending review |
| 9 | **Evidence classification:** Static analysis and plans were presented as `[VERIFIED-LOCAL]`; runtime claims were overstated. | Label definitions in §4.1; static analysis relabeled `[VERIFIED-LOCAL — STATIC]`; docs evidence separated as `[VERIFIED-DOCS]` with `[ASSUMED]` version parity; scripts `PROPOSED — NOT EXECUTED`; tests `[RECOMMENDED] — NOT EXECUTED`; v0.4 claim reclassification table. | §4 | Addressed in draft — pending review |
| 10 | **ACL rollback:** `icacls /inheritance:e` used as rollback; original state not captured. | v0.4 method withdrawn. Snapshot captures SDDL, owner, group, protection state, explicit/inherited ACEs, `icacls /save` tree dump, hashes, environment; restore applies captured explicit ACEs and protection state, re-enables inheritance only when originally enabled, verifies, and reports diffs; failures preserve snapshot and escalate. | §12 | Addressed in draft — pending review |
| 11 | **Backup vs restore authorization:** Backup, drill, and actual restore were not clearly separated gates. | Separate phases PH-03 (backup), PH-04 (verification), PH-05 (drill), PH-06 (actual restore), PH-12 (service stop/restart), PH-13 (destructive cleanup); actual restore preconditions listed; no gate implies another. | §11.5, §14 | Addressed in draft — pending review |
| 12 | **Governance traceability:** Repository/commit metadata and local access limits were conflated. | Repo, `main`, and commit `0c4bfe40dba989a9fffe7cf21f5eb623614d155d` labeled `[ADVISOR-VERIFIED]`; local retrieval `[BLOCKED-LOCAL]`; supplied sections labeled `[RELAYED]` starting points; no section content claimed; GitHub access distinction stated. | §1, §15 | Addressed in draft — pending review |
| 13 | **Phase authorization:** Phases were not granular enough; credential protection, runtime verification, restarts, and destructive actions were bundled. | 16 gates PH-00 to PH-15 covering config, credential verification, backup, verification, drill, actual restore, ACL modification, plugin changes, agent creation, MCP activation, runtime verification, service restart/stop, destructive cleanup, dependencies, instructions; all `NOT GRANTED`; recommended order. | §14 | Addressed in draft — pending review |
| 14 | **Skills path expansion uncertainty:** `%USERPROFILE%` expansion in `skills` was assumed. | The verified literal path `C:/Users/Jehan/.config/opencode/node_modules/superpowers/skills` is kept; `%USERPROFILE%` assumption withdrawn; any future env/`~` substitution is a separately verified change. | §5.6 | Addressed in draft — pending review |
| 15 | **Shell/scanner limits:** Shell authority and best-effort scanning were understated; Git allows were unsafe. | Shell runs with host user authority; denies are textual and bypassable; scanner best-effort; `eval`/malformed syntax handling documented; `git status` and `git branch --show-current` not allowed by default; policies hard-deny named destructive commands only as best-effort. | §6.5, §7.7 | Addressed in draft — pending review |

---

## 20. Unresolved Issues and Dependencies

| ID | Issue | Status | Dependency / needed action |
|---|---|---|---|
| U-01 | Governance repository contents and supplied section numbers are not readable locally | `[BLOCKED-LOCAL]` | Advisor confirms metadata and section references; conflict resolution goes to Founder |
| U-02 | Official documentation is not version-pinned to OpenCode 2.5.1 | `[ASSUMED]` | Runtime probes in PH-11 before relying on documented behavior |
| U-03 | Actual rule evaluation order on 2.5.1 is unverified | `[BLOCKED]` | PH-11 probes for each matrix row |
| U-04 | Project-level permission append order is not demonstrated by a version-specific example | `[ASSUMED]` | Avoid project-level permission rules; probe in PH-11 if one appears |
| U-05 | Same-user processes share one Windows SID; no isolation | `[BLOCKED]` | Separate account/AppContainer/sandbox or vault; D-05 Founder risk decision |
| U-06 | Reviewer L0 cannot be enforced against instruction sources, plugins, MCP servers, or same-user processes | `[BLOCKED]` | Separate workspace and identity (D-13); packet-only agent is interim and not "secure read-only" |
| U-07 | Reparse point and hard link handling by the read matcher is undocumented | `[ASSUMED]` | Creators reject reparse points; probe in PH-11 |
| U-08 | ACL capture/restore scripts are untested; inherited ACEs depend on parent; owner restore needs privilege | `[RECOMMENDED] — NOT EXECUTED` | Round-trip test on a disposable tree in PH-07/PH-08 |
| U-09 | Backup manifests are not tamper-evident against the same user | `[BLOCKED]` | D-10 out-of-band hash; separate identity or immutable storage for a real guarantee |
| U-10 | `opencode1.txt` (4,169 bytes) at the config root is unclassified | Open — `[VERIFIED-LOCAL]` presence only | Read-only inspection before PH-03; add to denies if secret-bearing |
| U-11 | Plugin factory seam is not applied; 16 tests are not executed; export shape remains `[ASSUMED]` relative to the documented `Plugin.define` form | `[BLOCKED] (not executed)` | PH-08 implementation and test run |
| U-12 | The server is assumed to call `setup` once; double registration would run hooks twice | `[ASSUMED]` | Observe registration count in PH-11 |
| U-13 | The literal `skills` path is machine- and user-specific | Kept literal `[VERIFIED-LOCAL]` | Portability change requires a separately verified revision |
| U-14 | `localweb` server code and Superpowers package contents were not audited in this revision | `[BLOCKED]` | Supply-chain review under PH-14/PH-15 if required |
| U-15 | Shell policy patterns are bypassable by aliases, quoting, variables, and dynamic evaluation | Documented residual | No sandbox claimed; keep shell gated |
| U-16 | Service control procedure is unverified: `opencode` is not on PATH; desktop binary path is known | `[ASSUMED]` | Determine stop/restart procedure in PH-12 |
| U-17 | Hardening ACLs on credential files could affect a running process that reads them | `[ASSUMED]` | Only `localweb` is enabled; verify under PH-07/PH-11; stop service if required |
| U-18 | Stale v0.1-v0.4 artifacts in `F:\AI\zz` could be mistaken for current guidance | Open | PH-13 cleanup with explicit path list |

**Dependencies.** No phase in §14 is authorized. The first useful authorization is PH-03 after U-10 is resolved; PH-01 depends on a backup (PH-03) and D-01; PH-07 depends on D-06/D-12 and a verified snapshot; PH-08 depends on D-11; PH-09 depends on D-04/D-13; PH-10 depends on D-08; PH-11 depends on the phases whose behavior it verifies.

---

## 21. Implementation Restrictions

The following restrictions bind any future implementation derived from this document.

1. **No implementation before authorization.** Nothing in this document may be applied until the independent reviewer approves it and the Founder issues the specific phase authorization in §14. Approval of the document is not approval to execute.
2. **Status remains Draft.** `Status: Draft — Pending Independent Review` and `Execution Authorization: NOT GRANTED` remain in force until changed by the Founder. The prior `NOT APPROVED` verdict on v0.4 remains valid.
3. **Configuration changes only as approved.** `opencode.jsonc` may be edited only under PH-01 and only with the reviewed rule set. Any deviation requires a new revision and review. Do not open the config directory as the active Location.
4. **No new agents except under PH-09.** The reviewer agent file in §8 is a proposal. Do not create agent files or modify built-in agent definitions outside the approved phase.
5. **No plugin edits except under PH-08.** Do not patch `superpowers-bootstrap.js`, run the proposed harness against the production log, or rely on in-process `TEMP` changes to isolate `LOG_PATH`.
6. **Credentials are never printed, copied, or summarized.** Do not include credential contents in chat, logs, reports, fixtures, tests, or backups. `-IncludeCredentials` requires D-07 written approval and a retention plan. Classify `opencode1.txt` before any backup.
7. **All scripts and tests are proposals.** Every script labeled `PROPOSED — NOT EXECUTED` and every test labeled `[RECOMMENDED] — NOT EXECUTED` must be reviewed and authorized before execution. They must be tested on disposable directories before use on real paths.
8. **ACL rollback is snapshot-and-restore.** Do not use `icacls /inheritance:e` as a rollback. Do not modify any ACL without a verified snapshot captured per §12.3. Do not run `takeown` or change ownership without explicit authorization.
9. **No restore without prerequisites.** Actual restoration requires PH-06 authorization, a verified backup, a passed drill, a fresh pre-restore backup of the live config, and a stopped service under PH-12.
10. **No MCP activation outside PH-10.** Keep `gdrive_full` and `github_full` disabled. Any new MCP server requires explicit explore deny rules, credential deny ordering review, and a re-evaluated permission matrix.
11. **No dependency changes.** Do not install, update, or re-pin packages; do not run `npm install` against the config directory. Lockfile changes are PH-14 only.
12. **No GitHub operations from this environment.** Do not create, edit, query, or push to the governance repository or any other repository. Do not install `gh` outside PH-14/PH-15. Governance section references remain starting points until confirmed.
13. **Service and destructive operations are separate.** No service stop, restart, or cleanup of staging, backups, snapshots, test directories, or old artifacts without the matching PH-12 or PH-13 authorization and an explicit path list.
14. **Evidence discipline.** Do not label static analysis, plans, or documentation reading as runtime verification. Every claim carries its evidence label. If a test was not run, say so. Never fabricate a hash, log line, or test result.
15. **RK-02 is not accepted by any agent.** It remains `Open — Founder Risk Acceptance Required` until the Founder records D-05 explicitly.
16. **No instruction or workflow edits outside PH-15.** `AGENTS.md`, commands, fragments, and skill files are untouched by this revision.
17. **Preserve failure evidence.** Failed backups, failed snapshots, and failed drill directories are kept with their `FAILED.txt`; they are not silently deleted or overwritten.
18. **Escalate, do not improvise.** If a phase encounters an unexpected state, a missing snapshot, a credential exposure, or a conflict with governance text, stop and report to the Founder.
19. **Smallest change.** Implement only what the authorized phase names. Do not bundle unrelated refactors, cleanups, or upgrades.
20. **Re-review on deviation.** Any change to the rule set, ACL model, backup layout, rollback procedure, or reviewer scope requires a new document revision and independent review.

---

## Explicit Non-Implementation Declaration

No OpenCode configuration was modified. No agent, plugin, hook, policy, permission, test file, script, or dependency was created, edited, or executed. No ACL, ownership, or inheritance was changed. No backup, verification, restore, or restore drill was run. No MCP server was enabled or queried. No service was stopped or restarted. No GitHub repository, branch, commit, issue, or pull request was read, created, or modified. No credential content was printed, copied, or shared.

This session performed read-only local inspection (configuration file, plugin source, package lock, file inventory with sizes, ACL listings, a prior log file, and CLI/Node availability) and read the official OpenCode documentation pages. Everything else in this document is a proposal.

**Execution Authorization: NOT GRANTED.** `[BLOCKED]` and `[BLOCKED-LOCAL]` items require a future, separately authorized phase or the advisor's review. Waiting for the Principal Engineering Advisor's independent review of v0.5 and the Founder's explicit direction.
