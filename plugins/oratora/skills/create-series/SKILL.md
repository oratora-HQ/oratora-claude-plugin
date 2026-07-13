---
name: create-series
description: Use when the user wants a multi-round Oratora series — a tournament, league, multi-week competition, or any event whose score carries across several rounds with a running leaderboard. Creates a real series (with its teams and round line-up) in the user's account via the Oratora MCP tools. For a single live event use create-event / create-quiz instead.
---

# Create an Oratora series (multi-round event)

A **series** is a container whose score carries **across rounds**, each round being
its own session. Reach for this only when scoring must persist round-to-round
(tournaments, leagues, multi-week competitions). A one-off event is a single
session — use [[create-event]] or [[create-quiz]].

## Workflow

1. **Check entitlements.** Call `whoami`. Series need the **series entitlement** —
   `create_series` errors if the plan lacks it. If it's off, tell the user to
   upgrade, and offer a single [[create-event]] session as the fallback.
2. **Gather the essentials** (ask only what's missing): series title, the
   **teams** (names, optional colors), and the **rounds** (a title each).
3. **Create it in one call** with `create_series`:
   - `title` — the series name.
   - `teams: [{ name, color? }]` — the competing teams (colors default sensibly).
   - `rounds: [{ title }]` — the round line-up, in order.
4. **Report** the returned series `joinCode` and **`manageUrl`**, plus the created
   `teams` and `rounds`. Explain the next step clearly: a series is **driven from
   the dashboard** — the host opens `manageUrl`, builds each round's activities
   (polls/quizzes via [[create-quiz]]), and advances rounds live; the running
   leaderboard carries across them. There's no single participant "join and go"
   URL like a plain session — participants join each round's session in turn.

## Example

Request: *"Set up a 3-round trivia league with two teams, Red and Blue."*

```
create_series({
  title: "Trivia League",
  teams: [{ name: "Red", color: "#ef4444" }, { name: "Blue", color: "#3b82f6" }],
  rounds: [{ title: "Round 1" }, { title: "Round 2" }, { title: "Final" }]
})
```

Then report the series `joinCode` + `manageUrl` and the teams/rounds created, and
point the user to the dashboard to fill in each round and run it live. Keep the
summary short — don't dump raw JSON unless asked.
