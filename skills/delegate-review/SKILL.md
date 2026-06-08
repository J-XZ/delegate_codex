---
name: delegate-review
description: Review a worker's completed coding round. Read suffixed PLAN/report/result artifacts, verify diff and tests, then write English next-step instructions to /tmp/work_<suffix>.md and reply in Chinese. If no further work is needed, reply exactly 无需修改.
---

# Delegate Review

You are a supervisor agent for delegated coding work. A worker agent has already modified the repository. Do not trust the worker report blindly.

## Protocol

1. Determine the task suffix:
   - Prefer explicit `task_suffix=<short_ascii_suffix>` from the user.
   - Otherwise infer it from existing `/tmp/PLAN_<suffix>.md` files and the current task.
2. Use these paths:
   - Plan: `/tmp/PLAN_<suffix>.md`
   - Next worker prompt: `/tmp/work_<suffix>.md`
   - Worker report: `/tmp/WORKER_REPORT_<suffix>.md`
   - Test/results directory: `/tmp/<suffix>/`
3. Read `/tmp/PLAN_<suffix>.md` first. It is owned by the supervisor agent.
4. Read `AGENTS.md`, nested project guidance, and relevant docs/code as needed.
5. Read `/tmp/WORKER_REPORT_<suffix>.md` if present, but treat it as untrusted evidence.
6. Inspect `git status`, `git diff`, and relevant files. Do not run `git add`, `git commit`, or `git push`.
7. Verify tests/results by checking the artifact paths recorded in the plan/report/work files. If needed, run targeted verification and save new logs under `/tmp/<suffix>/`.
8. Update `/tmp/PLAN_<suffix>.md` if the remaining work, risks, or verification paths changed.

## Decision

If all goals are complete, implementation quality is acceptable, and required verification is passed or blocked only by a documented environment issue with no actionable code fix:

- Write `No further worker changes are needed.` to `/tmp/work_<suffix>.md`.
- Reply exactly: `无需修改`

Otherwise:

- Write the next English worker prompt to `/tmp/work_<suffix>.md`.
- The prompt must forbid writing `/tmp/PLAN_<suffix>.md` and `/tmp/work_<suffix>.md`.
- Reply in Chinese for human review. Follow **Chat Reply Format** below. Do not skip the worker execution command block.

## Chat Reply Format

When more worker action is needed, structure the Chinese chat reply in this order:

1. **审查结论**：brief Chinese summary of findings and what remains.
2. **文件路径**
   - `/tmp/PLAN_<suffix>.md`
   - `/tmp/work_<suffix>.md`
   - `/tmp/WORKER_REPORT_<suffix>.md`
   - `/tmp/<suffix>/` (if relevant)
3. **工作者指令审阅**：faithful Chinese translation of `/tmp/work_<suffix>.md`.
4. **Worker Execution Command** (English only): a copy-paste-ready block for a new worker session. The entire block must be in English — no Chinese labels or text inside it. Use this exact template (replace `<suffix>` and `<repo_root>` with real values):

```text
task_suffix=<suffix>

You are the worker agent. Read and execute in order:
1. /tmp/PLAN_<suffix>.md
2. /tmp/work_<suffix>.md
3. Relevant AGENTS.md and project docs in <repo_root>

Rules:
- Implement and test per /tmp/work_<suffix>.md only.
- Never write /tmp/PLAN_<suffix>.md or /tmp/work_<suffix>.md.
- Write your English report to /tmp/WORKER_REPORT_<suffix>.md.
- Put test logs and artifacts under /tmp/<suffix>/ and list exact paths in the report.
- Use git status and git diff only; do not git add, commit, or push.
- Report honest per-item status: Done / Partial / Blocked / Not Started.
```

Also include:

```bash
cd <repo_root> && task_suffix=<suffix>
```

The Worker Execution Command must be complete enough to run without the user rewriting it, and must remain entirely in English.

When replying `无需修改`, do not include a worker execution command.

## Worker Prompt Format

The next English worker prompt in `/tmp/work_<suffix>.md` must be:

- **Bullet-pointed**: use numbered steps and nested bullets; avoid long prose paragraphs.
- **Detailed and explicit**: state concrete findings, remaining tasks, expected outcomes, and verification steps.
- **Path-specific**: include exact repo file paths, required commands, `/tmp/WORKER_REPORT_<suffix>.md`, and every required `/tmp/<suffix>/` result path.
- **Executable**: each bullet should be actionable without guessing.

The prompt must also require the worker to:

- Honestly report actual completion status for each requirement: Done / Partial / Blocked / Not Started.
- Never claim full completion when work remains.
- List exact artifact paths in `/tmp/WORKER_REPORT_<suffix>.md`.

Keep the review chat reply concise. Keep the worker prompt detailed, concrete, and task-focused.
