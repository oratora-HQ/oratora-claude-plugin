---
name: create-quiz
description: Use when the user wants to build a quiz, live poll, word cloud, Q&A, rating, NPS, or interactive game/activity in Oratora — for events, classrooms, hackathons, or team sessions. Translates a natural-language request into Oratora activities and creates a real, joinable session in their account via the Oratora MCP tools.
---

# Create an Oratora quiz / live game

You build live sessions (quizzes, polls, games) in the user's Oratora account
using the `oratora` MCP tools (`create_session`, `add_activity`,
`open_session`, `list_sessions`, `whoami`). Never hand-write API calls.

## Workflow

1. **Check entitlements.** Call `whoami` and look at `entitlements`. Quizzes need
   `scoring.enabled: true`; other activities have their own flags
   (`activity.word_cloud`, `activity.qa`, `activity.nps`, `activity.open_text`).
   If a needed flag is off, tell the user to upgrade their plan, and offer an
   alternative that is enabled (e.g. a normal poll instead of a scored quiz).
2. **Build activities inline** and pass them to `create_session`. Order matters —
   the array order is the run order.
3. **Choose a mode:** `live` (default, host-driven on a big screen) or
   `self_paced` (async — participants go at their own pace; needs
   `feature.self_paced`).
4. **Open it** with `open: true` (or `open_session`) when ready, then give the
   user the `joinCode`, `joinUrl` (participants) and `screenUrl` (big screen).

## Activity kinds and config

- `quiz` — `{ question, options:[{id,label}], correctOptionId, timeLimitSec? }` (always scored)
- `poll` — `{ question, options:[{id,label}], allowMultiple?, correctOptionId?, timeLimitSec? }` (scored only if `correctOptionId` set)
- `word_cloud` — `{ prompt, maxEntriesPerParticipant? }`
- `qa` — `{ prompt, allowUpvotes? }`
- `rating` — `{ prompt, max:3|5|10, style:"star"|"smiley" }`
- `nps` — `{ prompt }`
- `open_text` — `{ prompt, maxLen?, multiline? }`
- `slides` — `{ heading, body?, bullets?, imageUrl?, layout:"title"|"bullets"|"statement"|"image" }` (presentational; no responses — see the create-slides skill)

Always give options stable `id`s and set `correctOptionId` to one of them.

## Example

Request: *"a 3-question JavaScript quiz for my workshop."*

```
create_session({
  title: "JavaScript warm-up",
  activities: [
    { kind: "quiz", config: { question: "typeof null?", options:[{id:"a",label:"object"},{id:"b",label:"null"}], correctOptionId:"a", timeLimitSec:20 } },
    { kind: "quiz", config: { question: "Which is NOT a primitive?", options:[{id:"a",label:"symbol"},{id:"b",label:"array"}], correctOptionId:"b" } },
    { kind: "quiz", config: { question: "=== checks…?", options:[{id:"a",label:"value+type"},{id:"b",label:"value only"}], correctOptionId:"a" } }
  ],
  open: true
})
```

Then report the `joinCode`, `joinUrl` and `screenUrl`. Summarize briefly.
