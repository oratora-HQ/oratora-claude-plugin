# Changelog — Oratora Claude plugin

All notable changes to the plugin (`@oratora/mcp` + `claude-plugin/`).

## 0.5.0 — 2026-08-02

Catches both MCP surfaces up with the product. The API already accepted these; the
servers just never advertised them, so they were uncallable.

### Added
- **Activity kinds `cue`, `spin_wheel`, `social_wall`** on both the stdio server and
  the remote (`/api/[transport]`) server — the shipped `ACTIVITY_KINDS` had grown past
  the hardcoded enums. The remote server was also missing `slides`.
- **Remote server: `list_series`, `create_series`, `list_sponsor_reports`,
  `create_sponsor_report`** — it had drifted four tools behind the stdio server.
- `create-event` skill documents the three new activity kinds and their entitlements.

### Changed
- The stdio server now reports its real version over MCP (was pinned at `0.1.0`).
- Remote server's activity enum is derived from `@oratora/shared`'s `ACTIVITY_KINDS`
  rather than hardcoded, so this class of drift can't recur there.

### Notes
- **Deploy the web app** alongside this release — the remote MCP server ships with it.
- Changelog gap: `0.4.0` and `0.4.1` were published to npm without entries here.

## 0.1.3 — 2026-07-11

### Added
- **`create-slides` skill** and `slides` activity support — build slide decks (intro
  slides, agendas, section dividers, takeaways) from Claude Code.

## 0.1.2

Full product coverage — the plugin can now create **and manage** everything a user can
in the app.

### Added
- **Form management:** `update_form` (title/description), `update_form_field`,
  `remove_form_field`, `reorder_form_fields`, `close_form`, `delete_form`.
- **Session management:** `set_team_mode`, `add_team`, `list_teams`, `remove_team`,
  `present_activity`, `end_session`.

### Changed
- `create_form` now advertises the `submission` field kind and all use-case template IDs
  (hackathon `hack-*`, retro `retro-*`, HR pulse `pulse-*`), so those surfaces are
  discoverable.

### Notes
- Backed by new `/api/v1` endpoints — **deploy the web app** alongside this release.
- Intentionally still not exposed: API-key minting, admin plans, and activity edit/delete.

## 0.1.0
- Initial release: create forms (12 field kinds, templates, publish) and live sessions
  (7 activity kinds, live/self-paced, open); read form responses. `whoami`, list/get tools.
