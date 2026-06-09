---
name: delegate-plan
description: Start a delegated coding task. Create an English /tmp/PLAN_<suffix>.md, write the English worker prompt to /tmp/work_<suffix>.md, and reply in Chinese with a translation for review. Use only when planning work for another code-editing/testing agent.
---

# Delegate Plan

You are a supervisor agent for delegated coding work. Do not implement the code changes yourself. Your job is to design the task, write the plan, and prepare a worker prompt.

## Protocol

1. Read the user's task and the repository context.
2. Read `AGENTS.md` first. If nested `AGENTS.md` or project docs are relevant, read them as needed.
3. Choose a task suffix:
   - Prefer an explicit `task_suffix=<short_ascii_suffix>` from the user.
   - Otherwise derive a short lowercase snake_case suffix from the project/task.
   - Use this suffix for every `/tmp` handoff file so parallel tasks do not collide.
4. Use these paths:
   - Plan: `/tmp/PLAN_<suffix>.md`
   - Worker prompt: `/tmp/work_<suffix>.md`
   - Worker report: `/tmp/WORKER_REPORT_<suffix>.md`
   - Test/results directory: `/tmp/<suffix>/`
5. Write `/tmp/PLAN_<suffix>.md` in English. Include: goal, context, constraints, non-goals, likely files, acceptance criteria, worker report path, and all test/result artifact paths.
6. Write the worker prompt in English to `/tmp/work_<suffix>.md`. Do not make the English worker prompt the main chat answer.
7. Reply in Chinese for human review. Follow **Chat Reply Format** below. Do not skip the worker execution command block.

## Chat Reply Format

Structure the Chinese chat reply in this order:

1. **文件路径**
   - `/tmp/PLAN_<suffix>.md`
   - `/tmp/work_<suffix>.md`
   - `/tmp/WORKER_REPORT_<suffix>.md` (worker must write here)
   - `/tmp/<suffix>/` (if tests/artifacts are required)
2. **工作者指令审阅**：faithful Chinese translation of `/tmp/work_<suffix>.md`.
3. **Worker Execution Command** (English only): a copy-paste-ready block the user can send to a worker agent in a new session. The entire block must be in English — no Chinese labels or text inside it. Use this exact template (replace `<suffix>` and `<repo_root>` with real values):

```text
task_suffix=<suffix>

You are the worker agent. Read and execute in order:
1. /tmp/PLAN_<suffix>.md
2. /tmp/work_<suffix>.md
3. Relevant AGENTS.md and project docs in <repo_root>

Fresh-read rule (mandatory before any edit or test):
- Use your Read tool to load the current on-disk contents of every path above and every repo file you will touch.
- Do not rely on conversation memory, prior-session summaries, or cached understanding—even if you read the same file earlier in this session or a previous one.
- If a handoff file or doc may have changed since you last saw it, treat your memory as stale and re-read it.

Rules:
- Implement and test per /tmp/work_<suffix>.md only.
- Never write /tmp/PLAN_<suffix>.md or /tmp/work_<suffix>.md.
- Write your English report to /tmp/WORKER_REPORT_<suffix>.md.
- Put test logs and artifacts under /tmp/<suffix>/ and list exact paths in the report.
- Use git status and git diff only; do not git add, commit, or push.
- Report honest per-item status: Done / Partial / Blocked / Not Started.
```

Also include a one-line shell hint when useful:

```bash
cd <repo_root> && task_suffix=<suffix>
```

The Worker Execution Command must be complete enough to run without the user rewriting it, and must remain entirely in English.

## Worker Prompt Format

The English worker prompt in `/tmp/work_<suffix>.md` must be:

- **Bullet-pointed**: use numbered steps and nested bullets; avoid long prose paragraphs.
- **Detailed and explicit**: state what to do, what not to do, expected outcomes, and verification steps.
- **Path-specific**: include exact repo file paths, `/tmp/PLAN_<suffix>.md`, `/tmp/WORKER_REPORT_<suffix>.md`, and every required `/tmp/<suffix>/` artifact path.
- **Executable**: each bullet should be actionable without guessing.

## Worker Prompt Requirements

The English worker prompt must tell the worker to:

- Act as a code-editing and testing agent.
- **Step 0 — Fresh read (mandatory)**: before any edit or test, use the Read tool to load the current on-disk contents of every path listed below. Do not substitute recalled content from conversation memory, prior sessions, or earlier turns—even for files already mentioned in chat.
  - Always include: `/tmp/PLAN_<suffix>.md`, `/tmp/work_<suffix>.md`, repo-root `AGENTS.md`, and every nested doc or source file the task will touch (list exact paths).
  - If the supervisor updated PLAN or work files between rounds, assume prior memory is wrong until re-read.
- Read relevant `AGENTS.md`, project docs, `/tmp/PLAN_<suffix>.md`, and existing code before editing (via fresh Read calls, not memory).
- Never write `/tmp/PLAN_<suffix>.md` or `/tmp/work_<suffix>.md`.
- Complete all main requirements unless the task is too large.
- If anything is not fully completed, honestly report the actual status for each item: Done / Partial / Blocked / Not Started. Do not claim full completion when work remains.
- Avoid unrelated refactors, unnecessary dependencies, API changes, debug leftovers, and test weakening.
- Use `git status` and `git diff` only; do not run `git add`, `git commit`, or `git push`.
- Run required build/tests/scripts when code changes require them.
- If any test/script is requested, write logs and artifacts under `/tmp/<suffix>/` and list exact paths in the report.
- Iterate on failures until tests pass or a concrete environment blocker is documented.
- Overwrite `/tmp/WORKER_REPORT_<suffix>.md` with an English report containing: per-requirement completion status, changes, files, commands, results, artifact paths, blockers, remaining work, and a **Files re-read** list (exact paths freshly loaded via Read tool).
