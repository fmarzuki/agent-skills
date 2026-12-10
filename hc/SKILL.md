---
name: hc
description: "Run and orchestrate programs and coding agents in persistent herdr-core terminals with the `hc` CLI: start background terminals or agents, read their output, send text or keys, wait for them, delegate tasks to other agents. Use when the user mentions hc, herdr-core, or asks to run something in a background terminal or hand a task to another agent in Herdr, and $HC_TERMINAL_ID is set. Window layout (splits, tabs, focus) belongs to the herdr-app skill."
---

# hc: persistent terminals and agents (herdr-core)

Load the current manual first; it is authoritative and changes between releases:

```sh
hc --skill
```

Your address is `$HC_TERMINAL_ID`. Use `hc ls` to see live terminals, `hc read <t>`
to read one, `hc send <t> <text>` / `hc keys <t> ...` to talk to it, and
`hc wait <t>` instead of sleeping. Terminals you start are your children and end
with you unless started with `--outlive-parent`. Do not kill or send input to
terminals the user owns (e.g. the one running this session) unless asked.
