# Factory terminal transport

Use this instead of native peer sessions when the user wants herdr-core
(`hc`). Run an interactive Copilot CLI with HVE Core, not Factory's default
Claude command. Check `hc ls --all` for name collisions. Pass the filled
brief as a single argument, not shell source. Set `model` and `effort` from
the worker's Model selection row (`model` and `reasoningEffort` respectively).

```sh
hc run --bg --name "$name" --cwd "$worktree" copilot --name "$name" \
  --model "$model" --reasoning-effort "$effort" --interactive "$brief"
```

Use the returned terminal address for all subsequent commands. In the
brief replace peer messaging with a request to end each turn with a visible
`FACTORY REPORT` containing the handoff or question. If the PM runs inside
hc, give the worker the PM's actual terminal address and ask it to notify
that address with `hc send` when the report is ready.

Inspect `hc get "$address"` and `hc read "$address" --lines 80`. For an
agent reporting state use `hc wait "$address"`. For a plain program check
the screen first, then use `hc wait "$address" --output 'FACTORY REPORT'`
and read the screen again. A timeout, echoed prompt or exit is not a report.
Check the role, evidence and actual turn completion. If blocked on trust or
permissions, have the user attach with `hc attach "$address"`. Never answer
a dialog or force a send. Use `hc send "$address" "$answer"` only at the
worker's input prompt. At closeout use `hc kill "$address"` for a live
worker, then `hc rm "$address"` for its finished terminal.
