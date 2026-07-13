---
name: edit-form
description: Use when the user wants to change an EXISTING Oratora form — add a field, edit or reword a field, make one required/optional, remove a field, reorder fields, rename the form, change its settings (email collection, thank-you message, layout), republish, close, or delete it. Operates on forms already created, via the Oratora MCP tools. For building a brand-new form use create-form.
---

# Edit an existing Oratora form

Modify a form the user already has. All edits go through the `oratora` MCP tools —
never hand-write API calls.

## The two rules that make edits correct

1. **`get_form` first — always.** Every field edit needs the field's real `id`,
   and you only get those (plus the current `config`) from `get_form`. Find the
   form with `list_forms` if you only know its name, then `get_form({ formId })`.
2. **`update_form_field` REPLACES the whole config.** It does not patch. To change
   one property (e.g. make a field required, reword a prompt, add an option), take
   the field's **existing** `config` from `get_form`, apply your change on top, and
   send the **complete** merged config. Sending a partial config drops everything
   you omitted.

## Workflow

1. **Locate + inspect.** `list_forms` → `get_form({ formId })`. Read back the
   fields and their `id`s so you (and the user, if helpful) know what you're
   changing.
2. **Apply the change(s):**
   - **Add a field** — `add_form_field({ formId, kind, config })` (appended last).
     Field kinds/config are the same as [[create-form]].
   - **Edit a field** — `update_form_field({ formId, fieldId, config })` with the
     **full merged config** (see rule 2).
   - **Remove a field** — `remove_form_field({ formId, fieldId })`. Remaining
     fields are re-packed in order. **Destructive — confirm first.**
   - **Reorder** — `reorder_form_fields({ formId, orderedIds })` where `orderedIds`
     is the **complete** field-id list in the new order.
   - **Rename / edit description** — `update_form({ formId, title?, description? })`.
   - **Settings** — `update_form_settings({ formId, settings })`: `collectEmail`,
     `emailRequired`, `thankYouMessage`, `redirectUrl`, `showProgress`, `layout`
     (`single_page` | `multistep` | `card` | `conversational` — see [[create-form]]
     for multi-step rules).
3. **Publish / lifecycle:**
   - A form needs ≥1 field to publish. If it's still a draft and the user wants it
     live, `publish_form({ formId })`.
   - `close_form({ formId })` stops new responses (reversible-ish; **confirm**).
   - `delete_form({ formId })` is **permanent** — deletes the form *and its
     responses*. **Always confirm explicitly** before calling it.
4. **Report** what changed in one line, plus the `shareUrl` if it's published.
   To read submissions, hand off to [[manage-engagement]] (`get_form_responses`).

## Examples

*"Add an email field to my 'Hackathon feedback' form and publish it."*
```
list_forms()                       // find the form's id by title
get_form({ formId })               // confirm current fields
add_form_field({ formId, kind: "email", config: { prompt: "Your email" } })
publish_form({ formId })
```

*"Make the 'What should we improve?' question required."*
```
get_form({ formId })               // read that field's id AND its current config
update_form_field({ formId, fieldId,
  config: { prompt: "What should we improve?", multiline: true, required: true } })  // full config, not just { required }
```

*"Delete the phone-number field."* → `get_form` for its id → **confirm** →
`remove_form_field({ formId, fieldId })`.

Keep summaries short — don't dump raw JSON unless asked.
