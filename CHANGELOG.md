# Changelog — Oratora Claude plugin

All notable changes to the plugin (`@oratora/mcp` + `claude-plugin/`).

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
