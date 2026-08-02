# Oratora — Claude Code marketplace

This repository is a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
that distributes the **Oratora** plugin: create forms, quizzes and live games
in your Oratora account directly from Claude Code.

## For users

```shell
/plugin marketplace add oratora-HQ/oratora-claude-plugin
/plugin install oratora@oratora
```

Then create a key in **Dashboard → Settings → API keys**, `export ORATORA_API_KEY=…`,
and run `/oratora:setup`. See [`plugins/oratora/README.md`](./plugins/oratora/README.md).

## Layout

```
.claude-plugin/marketplace.json   ← the catalog
plugins/oratora/               ← the plugin (plugin.json, .mcp.json, skills, command)
```

## Validate locally

```bash
claude plugin validate .                       # marketplace.json
claude plugin validate ./plugins/oratora    # plugin + skills/command frontmatter
claude --plugin-dir ./plugins/oratora       # load it for a dev session
```

## Publishing

- **Own marketplace:** push this repo to GitHub as `oratora-HQ/oratora-claude-plugin`.
  Users add it with `/plugin marketplace add oratora-HQ/oratora-claude-plugin`.
- **Community marketplace:** run `claude plugin validate`, then submit the plugin
  at https://platform.claude.com/plugins/submit (or the claude.ai directory
  submissions form for Team/Enterprise orgs). After review it installs as
  `oratora@claude-community`.

The MCP server is published separately to npm as
[`@oratora/mcp`](https://www.npmjs.com/package/@oratora/mcp); the plugin's
`.mcp.json` runs it via `npx -y @oratora/mcp`.
