# Installation

Install three user-level Codex skills for a supervised multi-agent coding workflow:

- `delegate-plan` — 委派·任务规划
- `delegate-review` — 委派·成果审查
- `delegate-commit` — 委派·整理提交

Skill sources live in [`skills/`](skills/). Each skill folder contains a required `SKILL.md` and an `agents/openai.yaml` file, matching the Codex skill layout under `$HOME/.agents/skills`.

## Requirements

- macOS or Linux
- Bash

## Install

```bash
chmod +x install.sh
./install.sh
```

Skills are installed to:

```text
$HOME/.agents/skills/
```

The script overwrites existing same-name skills on every run and is safe to run multiple times. Each run mirrors `skills/` exactly, including removal of stale files from prior installs. Legacy `architect-*` skills are removed automatically.

## Options

```bash
./install.sh --backup      # back up existing skills before overwriting
./install.sh --quiet       # reduce output
./install.sh --help        # show help
```

## After Install

1. Restart Codex if the skills do not appear immediately.
2. Run `/skills` in Codex.
3. Invoke explicitly:

```text
$delegate-plan
$delegate-review
$delegate-commit
```

All three skills set `allow_implicit_invocation: false`, so they are not invoked implicitly.

For workflow details, file protocol, and usage examples, see [README.md](README.md).
