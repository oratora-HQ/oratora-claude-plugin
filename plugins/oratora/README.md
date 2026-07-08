# Oratora plugin for Claude Code

Create forms, surveys, quizzes and live games in your [Oratora](https://app.oratora.live)
account — in plain language, from your terminal.

## Install

```shell
/plugin marketplace add oratora/claude-plugin
/plugin install oratora@oratora
```

(Once it's in Anthropic's community marketplace you can also
`/plugin marketplace add anthropics/claude-plugins-community` and install
`oratora@claude-community`.)

## Connect your account

1. Create an API key in **Dashboard → Developer → API keys**.
2. Export it so Claude Code can use it:
   ```bash
   export ORATORA_API_KEY="or_live_xxxxxxxx"
   ```
3. Run `/oratora:setup` and let it verify the connection.

## Use it

Just ask:

- *"Build a hackathon feedback form — rating, what to improve, and email."*
- *"Make a 5-question JavaScript quiz and open it."*
- *"How many responses did my survey get?"*

## What's inside

- **MCP server** (`@oratora/mcp`) — tools that talk to the Oratora API.
- **Skills** — `create-form`, `create-quiz`, `manage-engagement` (auto-invoked).
- **Command** — `/oratora:setup` to connect your account.

## Configuration

| Env var              | Required | Default                       |
| -------------------- | -------- | ----------------------------- |
| `ORATORA_API_KEY` | yes      | —                             |
| `ORATORA_API_URL` | no       | `https://app.oratora.live`  |
