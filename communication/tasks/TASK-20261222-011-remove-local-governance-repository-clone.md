---
id: TASK-20261222-011
type: task
status: proposed
created: 2026-12-22
from: ChatGPT
to: OpenCode
execution_mode: manual
authorization:
  authority: Founder
  action: Inspect and, if safe, delete the local working clone of the governance repository
  resource: Local clone whose origin is exactly https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance
  environment: Founder workstation
  scope: This repository clone only
  conditions: Delete only if the clone is uniquely identified and has no uncommitted, untracked, ignored, or unpublished local data; otherwise stop without modifying it
  validity: This task execution only
---

# TASK-20261222-011 — Remove the Local Governance Repository Clone

## 1. Objective

The Founder has decided that the governance repository must remain on GitHub only and must not be retained as a local working clone on the workstation.

Inspect the workstation for the exact local clone of:

`https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance`

If, and only if, the clone is uniquely identified and verified safe under the conditions below, delete that local clone. The authoritative GitHub repository must remain untouched.

## 2. Verified Remote Baseline

- Repository: `ibbmeintersos-sudo/ai-native-engineering-governance`
- Authoritative branch: `main`
- Verified main SHA at task creation: `666c73fe2abe69daa655c092f13223354f2b1cb5`
- GitHub repository URL: https://github.com/ibbmeintersos-sudo/ai-native-engineering-governance

This SHA is a remote reference for comparison, not permission to overwrite or reset local state.

## 3. Authorized Scope

The Founder authorizes this task to:
1. Locate a local Git working tree whose configured origin URL matches the repository above (allow only harmless standard URL normalization, such as an optional trailing `.git` or SSH equivalent for the same owner/repository).
2. Inspect its canonical root path, remotes, current branch, working-tree status, staged and unstaged changes, untracked and ignored files, local branches, and commits not present on the authoritative remote.
3. Delete that exact local clone only if all safety conditions in Section 4 pass.
4. Verify the local clone path is absent after deletion and verify the GitHub remote remains accessible and unchanged by this task.
5. Publish one English-language report with evidence.

This authorization is limited to the identified governance repository clone. It does not authorize deletion or modification of any other repository, project, directory, user data, GitHub content, account, credential, configuration, or Automation.

## 4. Mandatory Safety Gate — Stop Unless All Conditions Pass

Before deletion, establish all of the following:

- Exactly one local clone matching the specified repository is identified. If none or more than one are found, do not delete anything; report the result and ask for Founder direction.
- The clone root path is unambiguous and is not a parent directory containing unrelated projects or data.
- The working tree is clean: no staged, unstaged, untracked, or ignored user files/data that would be lost.
- There are no local commits, branches, tags, stashes, or other repository-local work that is not safely represented on the authoritative GitHub remote. At minimum, compare all local branches and commits against fetched remote refs without changing local working files.
- No submodule or nested repository contains local work that would be lost.
- The repository path is not being used as a shared workspace or by another active process in a way that would make deletion unsafe.

If any condition cannot be verified, stop. Do not delete, stash, reset, clean, checkout, prune, or otherwise alter the repository. Report the exact blocker and evidence.

## 5. Prohibited Actions

Do not:
- Delete or modify the GitHub repository or any remote branch, tag, file, issue, or setting.
- Run `git reset --hard`, `git clean`, force-push, or destructive cleanup commands.
- Stash changes or create commits to make the clone appear clean.
- Remove parent directories or adjacent repositories.
- Delete OpenCode configuration, Automation definitions, credentials, caches, unrelated workspaces, or any other data.
- Search broadly through user files or disclose sensitive paths or contents unrelated to identifying this repository.
- Install, configure, or activate any synchronization or Automation mechanism.
- Modify governance documents or other task records.

## 6. Execution and Reporting

Use read-only inspection first. If the safety gate passes, delete only the exact clone directory using a bounded operation that cannot resolve to a parent or unrelated directory. If the gate does not pass, stop without making changes.

Publish exactly one report at:

`communication/reports/REPORT-20261222-011-remove-local-governance-repository-clone.md`

The report must include:
1. Repository and task identifiers.
2. Whether a matching local clone was found and whether the match was unique.
3. The clone root path (report only the minimum path detail needed).
4. Evidence for working-tree cleanliness, local branches/commits, ignored/untracked files, and nested repositories.
5. Whether deletion was performed or blocked, and the exact reason.
6. Post-action verification that the clone path is absent if deleted.
7. Verification that the GitHub repository remains available; do not claim remote immutability beyond evidence collected.
8. Confirmation that no other repository, project, configuration, Automation, or remote resource was changed.

Do not mark this task complete unless the report is published and readable from the authoritative GitHub `main` branch. If blocked, report the blocker accurately and leave the local clone untouched.
