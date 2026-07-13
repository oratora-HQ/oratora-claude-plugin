---
name: create-form
description: Use when the user wants to build a form, survey, feedback form, contact form, RSVP, lead-capture form, poll, or multi-step/wizard form in Oratora. Translates a natural-language request into Oratora form fields and creates a real, shareable form in their account via the Oratora MCP tools.
---

# Create an Oratora form

> Changing a form that already exists (add / edit / remove / reorder fields,
> rename, settings, publish, close, delete)? Use [[edit-form]] instead.

You build forms in the user's Oratora account using the `oratora` MCP tools
(`create_form`, `add_form_field`, `update_form_settings`, `publish_form`,
`get_form`, `list_forms`). Never hand-write API calls — always use the tools.

## Workflow

1. **Confirm the account is connected.** If you haven't this session, call
   `whoami`. If it errors, tell the user to create a key in **Dashboard →
   Developer** and run `/oratora:setup`.
2. **Pick the fastest path:**
   - If the request matches a template, pass `templateId` to `create_form`:
     - **General:** `blank`, `survey`, `contact`, `rsvp`, `lead`, `quiz`, `poll`.
     - **Hackathons:** `hack-blank`, `hack-register`, `hack-submit`, `hack-judge`.
     - **Retros:** `retro-ssc` (start/stop/continue), `retro-msg` (mad/sad/glad),
       `retro-4ls`, `retro-sailboat`.
     - **HR pulse:** `pulse-engagement`, `pulse-enps`, `pulse-onboarding`,
       `pulse-wellbeing`, `pulse-1on1`.

     The use-case templates (`hack-*`, `retro-*`, `pulse-*`) **require the
     matching plan entitlement** — call `whoami` first and, if it's off, tell the
     user to upgrade or fall back to building equivalent `fields` inline.
   - Otherwise build `fields` inline and pass them to `create_form` in one call.
3. **Map the request to fields** (see field kinds below). Give every `choice`
   option a short stable `id` (`a`, `b`, …) and a human `label`.
4. **Settings** (optional): `update_form_settings` or the `settings` arg —
   `collectEmail`, `emailRequired`, `thankYouMessage`, `redirectUrl`,
   `showProgress`, `layout` (see *Layouts & multi-step* below).
5. **Publish** when the user is ready (`publish: true` on create, or
   `publish_form`). Then give them the `shareUrl` and `joinCode` from the result.

## Field kinds and config

- `text` — `{ prompt, maxLen?, multiline?, required? }`
- `email` — `{ prompt, required? }`
- `number` — `{ prompt, min?, max?, required? }`
- `phone` — `{ prompt, required? }`
- `date` — `{ prompt, min?, max?, required? }`
- `choice` — `{ prompt, options:[{id,label}], allowMultiple?, display:"radio"|"checkbox"|"dropdown", required? }`
- `rating` — `{ prompt, max:3|5|10, style:"star"|"smiley", required? }`
- `nps` — `{ prompt, required? }` (0–10)
- `contact` — `{ fields:["name"|"email"|"phone"|"company"], required:[…] }`
- `section` — `{ title, description? }` — a step divider. In `multistep`/`card`
  layouts a new step begins at each `section`, and its title/description become
  the step heading. In `single_page` it renders inline as a heading.
- `description` — `{ text }` (presentational)

## Layouts & multi-step forms

`layout` (a setting) controls how the SAME ordered fields are chunked across
screens. It changes nothing about storage or validation — only pagination.

- `single_page` (default) — classic scroll, all fields at once.
- `multistep` — a wizard; a new step starts at each `section` field. Use this
  for "multi-step form", "wizard", "form in steps/pages".
- `card` — same stepping as `multistep`, with slide chrome.
- `conversational` — one answerable field per screen (Typeform-style).

**To build a multi-step form:** set `settings.layout = "multistep"`, then place a
`section` field at the start of each step to group the fields under it and give
the step a heading. Keep `showProgress: true` so respondents see step progress.
With no `section` fields, `multistep`/`card` fall back to a single step.

## Example

Request: *"feedback form for our hackathon — how was it (1–5), what to improve, and their email."*

```
create_form({
  title: "Hackathon feedback",
  fields: [
    { kind: "rating", config: { prompt: "How was the event?", max: 5, style: "star" } },
    { kind: "text",   config: { prompt: "What should we improve?", multiline: true } },
    { kind: "email",  config: { prompt: "Your email (optional)" } }
  ],
  publish: true
})
```

Then report the returned `shareUrl` and `joinCode`. Keep it to a quick summary —
don't dump the raw JSON unless asked.

## Example — multi-step

Request: *"a multi-step signup form: first their contact details, then their preferences."*

```
create_form({
  title: "Signup",
  settings: { layout: "multistep", showProgress: true },
  fields: [
    { kind: "section", config: { title: "Your details", description: "Step 1 of 2" } },
    { kind: "contact", config: { fields: ["name", "email"], required: ["name", "email"] } },
    { kind: "section", config: { title: "Your preferences", description: "Step 2 of 2" } },
    { kind: "choice",  config: { prompt: "How did you hear about us?",
        options: [{ id: "a", label: "Friend" }, { id: "b", label: "Search" }, { id: "c", label: "Social" }],
        display: "radio" } }
  ],
  publish: true
})
```

Each `section` opens a new step; the two groups above render as steps 1 and 2.
