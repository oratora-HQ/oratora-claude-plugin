---
name: create-sponsor-report
description: Use when the user wants to generate a sponsor engagement report in Oratora — a shareable rollup of participation and engagement across their events to prove value to a sponsor or funder, optionally scoped to a date range. Creates a real, public-linkable report in their account via the Oratora MCP tools.
---

# Create an Oratora sponsor report

A **sponsor report** is a *generated* rollup — Oratora aggregates participation and
engagement across the account's events into one page at a **public URL** you can
send a sponsor. It reflects the data that exists when generated (regenerate later
for fresh numbers). Built with `create_sponsor_report`; list existing ones with
`list_sponsor_reports`. To read event results feeding it, see [[manage-engagement]].

## Workflow

1. **Check entitlements.** Call `whoami`. Sponsor reports require the
   **data export & analytics** entitlement — `create_sponsor_report` errors if the
   plan lacks it. If it's off, tell the user to upgrade.
2. **Gather (ask only what's missing):**
   - **title** — e.g. "Q3 Sponsor Report".
   - **brandLabel** — the sponsor's name to show on the report (optional).
   - **date window** — `start` / `end` (ISO dates). Omit both for an **all-time**
     rollup. Convert relative phrasing ("last quarter") to concrete dates.
3. **Generate** with `create_sponsor_report`. It rolls up the events in range —
   there must be some event activity in the window for the numbers to be meaningful.
4. **Report** the returned **`publicUrl`** (the sponsor-facing link) and `title`.
   Mention they can regenerate it later for updated figures, and that
   `list_sponsor_reports` shows everything they've made.

## Example

Request: *"Make a sponsor report for Acme covering last quarter."*

```
create_sponsor_report({
  title: "Q3 Sponsor Report",
  brandLabel: "Acme",
  start: "2026-07-01",
  end: "2026-09-30"
})
```

Then hand over the `publicUrl` for them to send to the sponsor. Keep it short —
don't dump the raw payload unless asked.
