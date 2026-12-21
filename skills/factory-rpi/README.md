# factory-rpi

The [Factory](https://github.com/jacygao/factory) PM pattern for Copilot.
This is a separate entry point, not a change to `/factory:pm`. Install this
folder in `~/.copilot/skills/` so new worktrees can see it. Enable Microsoft
HVE Core for the PM and workers. Use Copilot with independent session creation
and messaging enabled, or use `hc` with interactive Copilot workers.

## What to add to AGENTS.md

```markdown
- Load `factory-rpi` when asked to run Factory with HVE in separate sessions.
```

## Use it

> Use factory-rpi as PM for issue 42. Run research, planning, implementation
> and review in separate Copilot sessions. Stop for plan approval. Keep changes local.

For a larger initiative, ask the PM to develop a PRD with you first. The PM
uses HVE's `requirements-author` PRD lifecycle, not a fifth worker.

## Seeing workers in herdr

Start the PM in a herdr terminal. Factory automatically launches interactive
Copilot workers under that PM, including individual PR reviewers. Expand
the PM's helpers in the agents list to see them. The PM checks registration
and reports each terminal address. `hc ls --table` shows the terminal tree.
Outside herdr, Factory defaults to native Copilot sessions.

## Models

Select `gpt-6.3-astra` with `high` effort in `/model` before invoking the PM.
The skill uses the current session for the PM. It requests Claude Opus 5.5
at high effort for research and implementation, and GPT-6.3 Astra at max
effort for planning and review. Both transports use the same
[role settings](SKILL.md#model-selection). If a model or effort is unavailable,
the PM asks before substituting another.

## Eval

[Factory handoff cases](../../evals/factory-rpi/) exercise PM decisions in dry
runs, not live worker launches.

| | With the skill | No skill |
|---|---|---|
| Mean grade | 100% | 0% |
| Cases passed | 4 of 4 | 0 of 4 |

Graded on 2026-12-21 against `SKILL.md` blob `ecdf708`, with twelve trials
per variant. The cases cover PRD and phase ownership, changed candidates,
unavailable model settings and missing herdr sidebar registration.
