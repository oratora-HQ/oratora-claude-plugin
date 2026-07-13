---
name: manage-engagement
description: Use when the user wants to list, inspect, publish, share, or read results of existing Oratora forms and sessions — e.g. "show my forms", "what's the link for X", "how many responses did the survey get", "publish that form". Uses the Oratora MCP tools.
---

# Manage existing Oratora content

Use the `oratora` MCP tools to inspect and operate on what already exists.

- **List**: `list_forms`, `list_sessions`.
- **Inspect**: `get_form` (includes fields + `shareUrl`).
- **Share links**: forms have `shareUrl` + `joinCode`; sessions have `joinUrl`
  (participants), `screenUrl` (big screen) + `joinCode`.
- **Publish / open**: `publish_form` (forms need ≥1 field); `open_session`.
- **Results**: `get_form_responses` returns totals + per-field distributions.

**Editing content** (not just inspecting): to change a form's fields, title,
settings, or lifecycle, use [[edit-form]]; to build something new, use
[[create-form]] / [[create-quiz]] / [[create-slides]].

Always call `whoami` first if you're unsure the account is connected. When a tool
fails with an auth error, tell the user to mint a key in **Dashboard →
Developer** and run `/oratora:setup`. Report results as a short summary with
the relevant links — only show raw JSON if the user asks.
