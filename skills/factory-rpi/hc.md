# Factory terminal transport

Use an interactive Copilot CLI with HVE Core. Before each launch, check
`hc ls --all` for collisions and reconcile any existing worker for the task.
If the user explicitly requests standalone `hc` outside herdr and there is
no `HC_TERMINAL_ID`, omit `--parent`, PM messaging and the parent and window
checks. Read the report from the worker terminal. Do not claim registration.

Use the PM's own `HC_TERMINAL_ID`, never a saved address, window title or
focused pane. Check `hc get "$HC_TERMINAL_ID"` and locate that terminal in
`herdr-app ls`. If the PM is not in the window, pause rather than start a
hidden worker. Do not set `herdr.space` or `herdr.tab`: a worker with its
own pane is no longer nested under the PM.

In the brief, give the worker the PM's literal terminal address for `hc send`
replies. The worker's own `HC_TERMINAL_ID` points to itself. Require a
`FACTORY REPORT` with its role, address, handoff or question. Pass the brief
as a single argument, not shell source. Set `model` and `effort` from the
worker's Model selection row (`model` and `reasoningEffort` respectively).
For the Architect only, insert `--agent hve-core:system-architecture-reviewer`
after `copilot` in the launch below.

```sh
hc run --bg --json --parent "$HC_TERMINAL_ID" --name "$name" \
  --cwd "$worktree" copilot --name "$name" \
  --model "$model" --reasoning-effort "$effort" --interactive "$brief"
```

Record the returned `address` immediately. Once Copilot starts, check that
`hc get "$address"` reports `state: live`, the expected `parent` and
`status.app: copilot`. In `herdr-app ls` find the PM in
`spaces[].tabs[].terminals[]` by `terminal` and confirm its `sub_agents`
contains the worker address. Report the role, name, address and status to
the user. Helpers can be folded in the sidebar. If verification fails, report
the existing address and pause. Never relaunch to fix visibility.

Inspect `hc get "$address"` and `hc read "$address" --lines 80`. For an
agent reporting state use `hc wait "$address"`. For a plain program check
the screen first, then use `hc wait "$address" --output 'FACTORY REPORT'`
and read the screen again. A timeout, echoed prompt or exit is not a report.
Check the role, evidence and actual turn completion. If blocked on trust or
permissions, have the user attach with `hc attach "$address"`. Never answer
a dialog or force a send. Use `hc send "$address" "$answer"` only at the
worker's input prompt. At closeout use `hc kill "$address"` for a live
worker, then `hc rm "$address"` for its finished terminal.
