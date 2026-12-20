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
For Factory terminals add "Use hc for the four sessions."

## Eval

[Factory handoff cases](../../evals/factory-rpi/) exercise PM decisions in dry
runs, not live worker launches.

| | With the skill | No skill |
|---|---|---|
| Mean grade | 100% | 0% |
| Cases passed | 2 of 2 | 0 of 2 |

Graded on 2026-12-21 against `SKILL.md` blob `f42c108`, with six trials per
variant. The cases cover PRD and phase ownership, and a changed candidate
after review.
