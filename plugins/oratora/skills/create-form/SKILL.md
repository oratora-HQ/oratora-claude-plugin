---
name: create-form
description: Use when the user wants to build a form, survey, feedback form, contact form, RSVP, lead-capture form, or poll in Oratora. Translates a natural-language request into Oratora form fields and creates a real, shareable form in their account via the Oratora MCP tools.
---

# Create an Oratora form

You build forms in the user's Oratora account using the `oratora` MCP tools
(`create_form`, `add_form_field`, `update_form_settings`, `publish_form`,
`get_form`, `list_forms`). Never hand-write API calls — always use the tools.

## Workflow

1. **Confirm the account is connected.** If you haven't this session, call
   `whoami`. If it errors, tell the user to create a key in **Dashboard →
   Developer** and run `/oratora:setup`.
2. **Pick the fastest path:**
   - If the request matches a template, pass `templateId` to `create_form`:
     `blank`, `survey`, `contact`, `rsvp`, `lead`, `quiz`, `poll`.
   - Otherwise build `fields` inline and pass them to `create_form` in one call.
3. **Map the request to fields** (see field kinds below). Give every `choice`
   option a short stable `id` (`a`, `b`, …) and a human `label`.
4. **Settings** (optional): `update_form_settings` or the `settings` arg —
   `collectEmail`, `emailRequired`, `thankYouMessage`, `redirectUrl`,
   `showProgress`.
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
- `section` — `{ title, description? }` (presentational)
- `description` — `{ text }` (presentational)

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
