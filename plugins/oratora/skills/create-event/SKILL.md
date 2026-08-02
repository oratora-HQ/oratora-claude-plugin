---
name: create-event
description: Use when the user wants to plan or run a whole Oratora event / session end-to-end — a conference talk, workshop, class, all-hands, hackathon, or webinar — rather than a single activity. Runs a short interview (a few questions), then assembles the complete run-of-show (optional pre-event form + one live session interleaving slides, polls, word clouds, quizzes, Q&A) and creates it in the user's account via the Oratora MCP tools.
---

# Create a whole Oratora event

An Oratora "event" isn't a separate object — it's a **session**: one ordered
`activities[]` array that is the entire run-of-show. This skill turns a vague
"set up my event" into a finished, joinable session by asking the user a few
questions first, then building everything in one pass. For a single activity,
prefer [[create-quiz]], [[create-slides]], or [[create-form]] instead. For a
**multi-round** event whose score carries across rounds (tournament, league),
use [[create-series]].

## Workflow

1. **Check the account.** Call `whoami`. Note `plan` and `entitlements` — you'll
   tailor the plan to what's enabled (`scoring.enabled` for quizzes,
   `activity.word_cloud`, `activity.qa`, `activity.nps`, `feature.self_paced`).
   If it errors, tell the user to mint a key in **Dashboard → Developer** and run
   `/oratora:setup`.

2. **Interview — ask a few short questions, then stop.** Ask these together (skip
   any the user already answered in their request); assume a sensible default and
   say so rather than blocking on any single one:
   - **What & who?** Topic/purpose and audience (e.g. "React workshop, ~40 devs").
   - **How long / how many moments?** Rough length → how many activities (a 30-min
     talk ≈ 4–6; a half-day workshop ≈ 8–12).
   - **Which moments do you want?** Any of: opening slide, poll, word cloud,
     scored quiz + leaderboard, Q&A, closing/takeaways slide.
   - **Before & after?** A pre-event **form** (survey/RSVP/expectations) collected
     ahead of time, and/or an **after** feedback form. Default: skip unless asked.
   - **Vibe & scoring?** Playful vs. formal; competitive (quiz/leaderboard, team
     mode) vs. just gathering opinions.

   Keep it to one round. If the user says "just pick good defaults", do — don't
   re-ask.

3. **Draft the run-of-show and show it before creating.** List the ordered
   activities in plain text (e.g. "1. Title slide → 2. Warm-up poll → 3. Word
   cloud → 4. 3-question quiz → 5. Q&A → 6. Closing slide") so the user can
   tweak. Good structure: **open with a `slides` title**, alternate interactive
   activities with `slides` section dividers, **close with a takeaways `slides`**.

4. **Build it.** If a pre-event form was requested, `create_form(...)` (see
   [[create-form]]) and `publish` it. **For a hackathon, retro, or HR-pulse
   event**, start from the matching form template via `create_form({ templateId })`
   — `hack-register` / `hack-submit` / `hack-judge`, `retro-ssc` / `retro-msg` /
   `retro-4ls` / `retro-sailboat`, `pulse-engagement` / `pulse-enps` / etc.
   (these need the matching plan entitlement; see [[create-form]]). Then one
   `create_session(...)` with the full
   `activities[]` (array order = run order). Set `mode: "live"` (default) or
   `"self_paced"` (needs `feature.self_paced`).

5. **Open and report.** `open: true` (or `open_session`). Give the user, as a
   short summary with clickable links:
   - the session **`joinCode`**, **`joinUrl`** (phones) and **`screenUrl`** (big
     screen), and
   - the form **`shareUrl`** if one was made.
   Afterward, [[manage-engagement]] reads results (`get_form_responses`, etc.).

## Activity config reference

Same vocabulary as [[create-quiz]] — build these inline in `activities[]`:

- `slides` — `{ heading, body?, bullets?, imageUrl?, layout:"title"|"bullets"|"statement"|"image" }` (presentational, no responses)
- `poll` — `{ question, options:[{id,label}], allowMultiple?, correctOptionId?, timeLimitSec? }`
- `quiz` — `{ question, options:[{id,label}], correctOptionId, timeLimitSec? }` (always scored)
- `word_cloud` — `{ prompt, maxEntriesPerParticipant? }`
- `qa` — `{ prompt, allowUpvotes? }`
- `rating` — `{ prompt, max:3|5|10, style:"star"|"smiley" }`
- `nps` — `{ prompt }`
- `open_text` — `{ prompt, maxLen?, multiline? }`
- `cue` — `{ label, detail?, source:"deck"|"video"|"other" }` (run-of-show marker for
  something outside Oratora — the presenter's own deck, a demo, a video. Landing on it
  blanks the big screen; advancing past it brings Oratora back. No responses.)
- `spin_wheel` — `{ title, source:"participants"|"entries", entries?:[{id,label}], removeAfterSpin? }`
  (host-driven random picker; `entries` mode needs 2+ entries. Needs `activity.spin_wheel`.)
- `social_wall` — `{ prompt, moderation:"pre"|"open", showNames? }` (host-moderated
  message wall. Needs `activity.social_wall`.)

Give every option a stable `id`; set `correctOptionId` on quizzes.

## Example

Request: *"Set up my 45-minute React intro talk for ~40 people — make it engaging."*
After the interview (they wanted an opener, a temperature-check poll, a quick
quiz, Q&A, and a wrap-up; no forms; playful):

```
create_session({
  title: "React Intro — Live",
  mode: "live",
  activities: [
    { kind: "slides",     config: { heading: "Welcome to React 101", body: "We start in 2 min — scan to join", layout: "title" } },
    { kind: "poll",       config: { question: "How much React have you written?",
        options: [{ id: "a", label: "None" }, { id: "b", label: "A little" }, { id: "c", label: "Lots" }] } },
    { kind: "word_cloud", config: { prompt: "One word: how do you feel about JS frameworks?" } },
    { kind: "slides",     config: { heading: "Core idea: components", layout: "statement" } },
    { kind: "quiz",       config: { question: "What re-renders a component?",
        options: [{ id: "a", label: "State/props change" }, { id: "b", label: "Saving the file" }], correctOptionId: "a", timeLimitSec: 20 } },
    { kind: "qa",         config: { prompt: "Ask me anything about React", allowUpvotes: true } },
    { kind: "slides",     config: { heading: "Thanks!", bullets: ["Docs: react.dev", "Slides sent after", "Rate the talk →"], layout: "bullets" } }
  ],
  open: true
})
```

Then report the `joinCode`, `joinUrl` and `screenUrl`. Keep the summary short —
don't dump raw JSON unless asked.
