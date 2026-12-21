# factory-rpi

The [Factory](https://github.com/jacygao/factory) PM pattern for Copilot.
This is a separate entry point, not a change to `/factory:pm`. Install this
folder in `~/.copilot/skills/` so new worktrees can see it. Enable Microsoft
HVE Core for the PM and workers. Use Copilot with independent session creation
and messaging enabled, or use `hc` with interactive Copilot workers.

## What to add to AGENTS.md

```markdown
- Load `factory-rpi` for Factory with HVE or a Factory Architect consultation.
```

## Use it

> Use factory-rpi as PM for issue 42. Run research, planning, implementation
> and review in separate Copilot sessions. Stop for plan approval. Keep changes local.

For a larger initiative, ask the PM to develop a PRD with you first. The PM
uses HVE's `requirements-author` PRD lifecycle in the PM session.

## Optional Architect

> Use factory-rpi to send just the Architect. Compare the two demos' Bicep
> modules. What can we reuse without tying their deployments together?
> Recommendations only.

The Architect uses HVE's System Architecture Reviewer to compare options
against the current code. It returns advice without changing files or
creating ADRs. In full RPI, the PM adds this session between research and
planning for an open design decision or on request. You choose the design
before the Planner turns it into a plan. Routine work keeps four workers.

## Seeing workers in herdr

Start the PM in a herdr terminal. Factory automatically launches interactive
Copilot workers under that PM, including individual PR reviewers. Expand
the PM's helpers in the agents list to see them. The PM checks registration
and reports each terminal address. `hc ls --table` shows the terminal tree.
Outside herdr, Factory defaults to native Copilot sessions.

For PR reviews, the PM [checks each draft](SKILL.md#pr-review-comments)
against the evidence before asking for approval. Comments explain the
impact in plain English and keep the details needed to reproduce the issue.

## Models

Select `gpt-6.3-astra` with `high` effort in `/model` before invoking the PM.
The skill uses the current session for the PM. It requests Claude Opus 5.5
at high effort for research and implementation, and GPT-6.3 Astra at max
effort for architecture, planning and review. Both transports use the same
[role settings](SKILL.md#model-selection). If a model or effort is unavailable,
the PM asks before substituting another.

## Eval

[Factory handoff cases](../../evals/factory-rpi/) exercise PM decisions in dry
runs, not live worker launches.

| | With the skill | No skill |
|---|---|---|
| Mean grade | 100% | 0% |
| Cases passed | 7 of 7 | 0 of 7 |

Graded on 2026-12-21 against `SKILL.md` blob `9acc770`, with 21 trials
per variant. The cases cover PRD and phase ownership, changed candidates,
unavailable model settings, missing herdr sidebar registration, readable
review comments, standalone architecture advice and design handoff to the Planner.
