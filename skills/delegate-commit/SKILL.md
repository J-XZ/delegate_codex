---
name: delegate-commit
description: High-risk explicit skill. Use only when the user asks to clean temporary test files or worker reports and commit current changes. Inspect AGENTS.md, git status, diff, submodules, and relevant suffixed /tmp files; clean obvious temporary files; then git add and git commit -m with a Chinese summary. Never git push.
---

# Delegate Commit

Use this skill only when the user explicitly asks to commit.

## Goal

Clean obvious temporary files and worker-agent reports, verify the remaining changes are intended, then commit the current repository state with a Chinese `git commit -m` message.

## Required Steps

1. Read `AGENTS.md` and relevant project docs.
2. Read relevant `/tmp/PLAN_<suffix>.md`, `/tmp/work_<suffix>.md`, and `/tmp/WORKER_REPORT_<suffix>.md` files if a suffix is provided or can be inferred.
3. Run:
   - `git rev-parse --show-toplevel`
   - `git branch --show-current`
   - `git status --short --branch`
   - `git diff --stat`
   - `git diff`
4. If submodules exist, inspect their status. Do not commit inside submodules. Do not submit unclear submodule dirtiness.
5. Delete only confirmed useless files, such as temporary logs, cache directories, build/test leftovers, editor backups, and repository-local worker report drafts. Do not delete formal docs, test fixtures, source files, configs, or unclear files.
6. Re-check `git status` and `git diff --stat` after cleanup.
7. If there are no intended changes, do not create an empty commit unless explicitly requested.
8. Stage intended changes with `git add` or `git add -A` only after cleanup and diff review.
9. Check staged diff with:
   - `git diff --cached --stat`
   - `git diff --cached`
10. Commit with a concise Chinese message:
   - `git commit -m "<中文概括>"`
11. Never run `git push`.
12. After commit, run:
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

- Deleted temporary files, if any.
- Commit hash and Chinese message, if committed.
- Current branch.
- Whether the working tree is clean.
- Test/verification status, including whether you only reused existing logs from suffixed `/tmp` files.
