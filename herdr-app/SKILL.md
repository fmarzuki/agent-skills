---
name: herdr-app
description: "Control the Herdr desktop app (herdr-app) window: list spaces, tabs and panes, create or rename or close spaces/tabs, split, focus, swap or zoom panes, and show a new agent or terminal beside the user's work. Use when the user mentions herdr-app, the Herdr app/window/GUI, or asks to open, split, focus or arrange panes, tabs or spaces, and $HC_TERMINAL_ID is set (terminals run in herdr-core). Not for the older Herdr TUI (that is the `herdr` skill, needs HERDR_ENV=1); for starting, reading, messaging or waiting on programs and agents use the hc skill."
---

# herdr-app: drive the Herdr window

This agent runs in a herdr-core terminal (`$HC_TERMINAL_ID`), not necessarily in
the old TUI, so `HERDR_ENV` may be unset. Do not use `herdr pane ...` for the app.

Before issuing any command, load the current manual (it changes with releases,
so do not rely on a copy):

```sh
herdr-app --skill      # how to drive the window: ls, status, do <command>, mods, keys
hc --skill             # start/read/send/wait on terminals and agents (not window layout)
```

Quick reference, details are in the manual above:

- Inspect first: `herdr-app ls` (spaces > tabs > panes, with IDs) and `herdr-app status`.
  Both talk to the **running** window; if they fail with "no Herdr window ...
  Connection refused", the window is closed. Tell the user to open Herdr; do not
  launch bare `herdr-app` yourself just to inspect, and never stop or restart the
  app or herdr-core.
- Act with IDs from `ls`, not the focused pane: `herdr-app do pane.split --direction right --pane <id>`,
  `herdr-app do pane.go ...`, `pane.focus`, `pane.swap`, `pane.zoom`, `pane.close`,
  `tab.new`, `space.new` (always give new tabs/spaces an explicit `--name`).
- `herdr-app commands` lists every command and its arguments.
- Only create or close things the user asked for; closing a space ends its terminals.
