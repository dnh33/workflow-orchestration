# Workflow Orchestration

[![Cursor](https://img.shields.io/badge/Cursor-Agent%20Skill-0052CC?style=flat&logo=cursor)](https://cursor.com) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A **Cursor Agent Skill** that keeps non-trivial work on rails: plan-first execution, subagent use, self-improvement from corrections, verification before done, and autonomous bug fixing. Use it for multi-step tasks, architectural decisions, bug reports, or whenever the agent (or you) needs to level up.

---

## Why this skill?

Agents that “just start coding” often waste context, miss edge cases, and don’t learn from mistakes. This skill encodes a **senior-style workflow**: plan in `tasks/todo.md`, capture lessons in `tasks/lessons.md`, verify before marking done, and fix bugs from logs/tests without hand-holding.

| Principle | What it does |
|-----------|--------------|
| **Plan first** | No implementation without a plan; re-plan when things go sideways. |
| **Subagents** | Offload research and exploration; one focused task per subagent. |
| **Self-improvement** | After any correction → update `tasks/lessons.md` with rules to avoid the same mistake. |
| **Verify before done** | Prove it works (tests, logs, diff behavior) before marking complete. |
| **Elegance** | For non-trivial changes: ask “Is there a more elegant way?” and prefer it. |
| **Autonomous bug fixing** | Fix from bug reports, logs, and failing CI without extra guidance. |

---

## Install

**All your projects (recommended)** — copy the skill into your Cursor skills directory:

| OS | Path |
|----|------|
| **Windows** | `%USERPROFILE%\.cursor\skills\workflow-orchestration\SKILL.md` |
| **macOS / Linux** | `~/.cursor/skills/workflow-orchestration/SKILL.md` |

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$env:USERPROFILE\.cursor\skills\workflow-orchestration"
Copy-Item SKILL.md "$env:USERPROFILE\.cursor\skills\workflow-orchestration\"
```

```bash
# macOS / Linux
mkdir -p ~/.cursor/skills/workflow-orchestration
cp SKILL.md ~/.cursor/skills/workflow-orchestration/
```

**Single project only** — use the project’s Cursor skills folder:

- `.cursor/skills/workflow-orchestration/SKILL.md`

Cursor applies skills based on task context; this one is used for non-trivial tasks (3+ steps, architecture, bugs, or after a correction). No config required.

---

## When the skill applies

- Any **non-trivial task** (3+ steps or architectural decisions)
- When **something goes sideways** during execution
- **After any user correction** (and then update lessons)
- When given a **bug report** or **failing CI**
- When **verifying behavior** before marking work complete

---

## Task management (what the agent does)

| Practice | Action |
|----------|--------|
| Plan first | Write plan to `tasks/todo.md` with checkable items |
| Verify plan | Check in before starting implementation |
| Track progress | Mark items complete as you go |
| Document results | Add review section to `tasks/todo.md` |
| Capture lessons | Update `tasks/lessons.md` after corrections |

---

## Repo setup (for discoverability)

On GitHub, set:

- **Description:** `Cursor Agent Skill: plan-first workflow, subagents, lessons, and verification for non-trivial tasks`
- **Topics:** `cursor`, `cursor-ide`, `agent-skill`, `workflow`, `productivity`, `ai-agents`

---

## License

MIT — see [LICENSE](LICENSE).
