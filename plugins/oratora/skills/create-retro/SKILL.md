---
name: create-retro
description: Use when the user wants to run a team retrospective in Oratora — Start/Stop/Continue, Mad/Sad/Glad, 4 Ls, or Sailboat — to collect reflections (anonymously) and agree on actions. In Oratora a retro is a form built from a retro-* template; this skill creates and shares it via the Oratora MCP tools.
---

# Create an Oratora retro

**A retro in Oratora is a form**, built from a `retro-*` template — there's no
separate retro object. Share the link, collect reflections (typically anonymous),
and agree on actions. Created with `create_form({ templateId })` (see [[create-form]]).

## Workflow

1. **Check entitlements.** Call `whoami`. The `retro-*` templates **require the
   matching plan entitlement** — if it's off, tell the user to upgrade, or fall
   back to a plain form with open-text columns.
2. **Pick the format** (ask if unstated):
   - `retro-ssc` — Start / Stop / Continue (the default).
   - `retro-msg` — Mad / Sad / Glad.
   - `retro-4ls` — Liked / Learned / Lacked / Longed for.
   - `retro-sailboat` — Wind / Anchors / Rocks / Island.
3. **Keep it anonymous.** Don't enable email collection unless the user explicitly
   wants attribution — anonymity is the point of a retro.
4. **Publish and share** — report the `shareUrl` + `joinCode`. Remind the user
   that [[manage-engagement]] reads the responses (`get_form_responses`) so they
   can review reflections and turn them into actions.

## Example

Request: *"Run a Mad/Sad/Glad retro for my team."*

```
create_form({ templateId: "retro-msg", title: "Sprint 12 Retro", publish: true })
```

Then report the `shareUrl` + `joinCode` and note it's anonymous. Keep the summary
short — don't dump raw JSON unless asked.
