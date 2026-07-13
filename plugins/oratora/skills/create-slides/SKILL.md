---
name: create-slides
description: Use when the user wants to add slides or build a slide deck in Oratora — intro slides, agendas, section dividers, or takeaways shown on the big screen between interactive activities. Creates real slide activities in the user's account via the Oratora MCP tools.
---

# Create Oratora slides / a slide deck

Slides are presentational activities Oratora renders on the big screen (and mirrors
to phones). They collect no responses. **One slide = one activity**, so a deck is
several `slides` activities in run order — interleave them with polls, quizzes, etc.

## Workflow

1. **Check entitlements.** Call `whoami`. Slides use `activity.slides` (on by default,
   including the free plan) — so they're almost always available.
2. **Build slide activities inline** and pass them to `create_session` (array order =
   run order). Interleave with interactive activities.
3. **Open it** with `open: true` (or `open_session`), then give the user the `joinCode`,
   `joinUrl` (participants) and `screenUrl` (big screen).

## Slides config

`slides` — `{ heading, body?, bullets?, imageUrl?, layout }` where `layout` is one of:

- `title` — big centered heading + optional `body` subtitle (a section divider).
- `bullets` — heading + `bullets[]` (up to 8). Default layout.
- `statement` — one large centered statement (use `heading` for the line).
- `image` — heading + `imageUrl` (https), optional `body` caption.

## Example

Request: *"Kick off my workshop with an intro slide, an agenda, then a warm-up poll."*

```
create_session({
  title: "Workshop kickoff",
  activities: [
    { kind: "slides", config: { heading: "Welcome to the Workshop", body: "We start in 2 minutes", layout: "title" } },
    { kind: "slides", config: { heading: "Agenda", layout: "bullets", bullets: ["Intros", "Live poll", "Hands-on", "Q&A"] } },
    { kind: "poll", config: { question: "How new are you to this?", options: [{ id: "a", label: "Brand new" }, { id: "b", label: "Some experience" }] } }
  ],
  open: true
})
```

Then report the `joinCode`, `joinUrl` and `screenUrl`. Summarize briefly.
