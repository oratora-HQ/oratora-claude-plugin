---
name: create-hackathon
description: Use when the user wants to run a hackathon in Oratora — team registration, project submissions, and judging — optionally paired with a live demo/pitch day. In Oratora a hackathon is not a single object; it's a set of forms (built from the hack-* templates) plus an optional live session. This skill assembles those in one go via the Oratora MCP tools.
---

# Run an Oratora hackathon

**A hackathon in Oratora is a bundle, not one object** — there is no "hackathon"
record. It's built from **forms** (from the `hack-*` templates) plus, for demo
day, a **live session**. This skill creates the pieces the user needs and hands
back every link. Each form is created with `create_form({ templateId })` (see
[[create-form]]); the live pitch is a session (see [[create-event]] / [[create-quiz]]).

## Workflow

1. **Check entitlements.** Call `whoami`. The `hack-*` templates **require the
   matching plan entitlement** — if it's off, tell the user to upgrade, or fall
   back to building equivalent forms inline with plain fields.
2. **Ask which phases they need** (skip any already stated; default = all three):
   - **Registration** — `templateId: "hack-register"` (team/participant sign-up).
   - **Submission** — `templateId: "hack-submit"` (project + repo/demo links).
   - **Judging** — `templateId: "hack-judge"` (scored rubric for judges).
   - **Live demo day?** — a `session` for pitches: an intro `slides`, a `qa` for
     the audience, and a **people's-choice `poll`** (or a scored `quiz`).
3. **Create each requested piece**, publishing the forms. Keep the judging form's
   `shareUrl` for judges only — don't hand it to participants.
4. **Report a tidy bundle** — group the links by phase:
   - Registration form `shareUrl` + `joinCode`
   - Submission form `shareUrl`
   - Judging form `shareUrl` (judges only)
   - Live pitch session `joinUrl` / `screenUrl` (if made)

## Example

Request: *"Set up our hackathon — sign-ups, project submission, judging, and a live pitch session."*

```
create_form({ templateId: "hack-register", title: "Hackathon — Register", publish: true })
create_form({ templateId: "hack-submit",   title: "Hackathon — Submit a project", publish: true })
create_form({ templateId: "hack-judge",    title: "Hackathon — Judging", publish: true })
create_session({
  title: "Demo Day",
  activities: [
    { kind: "slides", config: { heading: "Demo Day", body: "Pitches start now", layout: "title" } },
    { kind: "qa",     config: { prompt: "Questions for the teams", allowUpvotes: true } },
    { kind: "poll",   config: { question: "People's choice — best project?",
        options: [{ id: "a", label: "Team A" }, { id: "b", label: "Team B" }, { id: "c", label: "Team C" }] } }
  ],
  open: true
})
```

Then report the grouped links (registration / submission / judging / live pitch).
Keep it short — don't dump raw JSON unless asked.
