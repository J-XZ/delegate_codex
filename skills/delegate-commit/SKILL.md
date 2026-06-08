---
name: delegate-commit
description: High-risk explicit skill. Use only when the user asks to commit. Read suffixed /tmp handoff files for context only; delete multi-round delegation test artifacts under /tmp; clean repository temporary files; then git add and git commit -m with a Chinese summary. Never write files under /tmp. Never git push.
---

# Delegate Commit

Use this skill only when the user explicitly asks to commit.

## Goal

Clean multi-round delegation artifacts under `/tmp`, clean obvious temporary files in the repository, verify the remaining changes are intended, then commit the current repository state with a Chinese `git commit -m` message.

## /tmp Rules

- **Read only** `/tmp` handoff files for context when a suffix is provided or can be inferred.
- **Never write or create** any file or directory under `/tmp/`.
- **Delete** confirmed delegation handoff and test artifacts from prior plan/review/worker rounds for the task suffix.

Typical `/tmp` paths to delete after reading:

```text
/tmp/PLAN_<suffix>.md
/tmp/work_<suffix>.md
/tmp/WORKER_REPORT_<suffix>.md
/tmp/<suffix>/
```

Delete only paths tied to the current delegation task. Do not delete unrelated `/tmp` files.

## Required Steps

1. Read `AGENTS.md` and relevant project docs.
2. Determine the task suffix:
   - Prefer explicit `task_suffix=<short_ascii_suffix>` from the user.
   - Otherwise infer from `/tmp/PLAN_<suffix>.md` or other suffixed handoff files for the current task.
3. Read relevant `/tmp/PLAN_<suffix>.md`, `/tmp/work_<suffix>.md`, and `/tmp/WORKER_REPORT_<suffix>.md` if present. Use them only for context; do not modify them except by deleting them in step 6.
4. Run:
   - `git rev-parse --show-toplevel`
   - `git branch --show-current`
   - `git status --short --branch`
   - `git diff --stat`
   - `git diff`
5. If submodules exist, inspect their status. Do not commit inside submodules. Do not submit unclear submodule dirtiness.
6. Delete confirmed useless files:
   - Suffixed `/tmp` delegation handoff files and `/tmp/<suffix>/` test logs/artifacts from prior rounds.
   - Repository-local temporary files such as temporary logs, cache directories, build/test leftovers, editor backups, and worker report drafts.
   - Do not delete formal docs, test fixtures, source files, configs, or unclear files.
7. Re-check `git status` and `git diff --stat` after cleanup.
8. If there are no intended changes, do not create an empty commit unless explicitly requested.
9. Stage intended changes with `git add` or `git add -A` only after cleanup and diff review.
10. Check staged diff with:
    - `git diff --cached --stat`
    - `git diff --cached`
11. Commit with a concise Chinese message:
    - `git commit -m "<中文概括>"`
12. Never run `git push`.
13. After commit, run:
    - `git status --short --branch`
    - `git log -1 --oneline`

## Safety Rules

Stop and report instead of committing if:

- You are not in a git repository.
- The repository is in a merge/rebase/cherry-pick conflict state.
- The current branch is detached and the user did not explicitly allow committing there.
- Submodules have unclear dirty state.
- The diff contains secrets, local-only paths, unrelated changes, or unclear large files.
- Required verification clearly failed due to the current changes.

## Final Reply

Reply in Chinese. Include:

- Deleted `/tmp` delegation artifacts, if any.
- Deleted repository temporary files, if any.
- Commit hash and Chinese message, if committed.
- Current branch.
- Whether the working tree is clean.
- Test/verification status, including whether you only reused existing logs from suffixed `/tmp` files before deletion.
