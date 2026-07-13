---
name: create-hr-pulse
description: Use when the user wants a quick recurring HR check-in in Oratora — engagement, eNPS, onboarding, wellbeing, or a 1-on-1 prep survey — to gauge how a workforce is feeling. In Oratora an HR pulse is a form built from a pulse-* template; this skill creates and shares it via the Oratora MCP tools.
---

# Create an Oratora HR pulse

**An HR pulse in Oratora is a short form**, built from a `pulse-*` template —
there's no separate pulse object. It's designed to be **quick and recurring**:
share the same link each cycle (or make a fresh one per period) and track the
trend. Created with `create_form({ templateId })` (see [[create-form]]).

## Workflow

1. **Check entitlements.** Call `whoami`. The `pulse-*` templates **require the
   matching plan entitlement** — if it's off, tell the user to upgrade, or fall
   back to a plain form (an `nps` + a `rating` + one open-text is a solid pulse).
2. **Pick the check-in** (ask if unstated):
   - `pulse-engagement` — general engagement pulse (the default).
   - `pulse-enps` — employee NPS ("how likely to recommend us as a place to work").
   - `pulse-onboarding` — new-joiner check-in.
   - `pulse-wellbeing` — workload / wellbeing.
   - `pulse-1on1` — manager 1-on-1 prep.
3. **Keep it anonymous** unless the user wants attribution — honest answers depend
   on it. For **recurring** use, tell them to reshare the same `shareUrl` each
   cycle, or make a dated copy per period so trends stay separable.
4. **Publish and share** — report the `shareUrl` + `joinCode`, and point at
   [[manage-engagement]] (`get_form_responses`) to read the results and the
   room-mood summary.

## Example

Request: *"Send out a monthly wellbeing pulse."*

```
create_form({ templateId: "pulse-wellbeing", title: "Wellbeing pulse — July", publish: true })
```

Then report the `shareUrl` + `joinCode`, note it's anonymous, and suggest
resharing or re-copying it each month. Keep it short — no raw JSON unless asked.
