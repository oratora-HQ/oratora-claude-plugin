---
description: Connect Claude Code to your Oratora account — set your API key and verify the connection.
---

# Connect Oratora

Help the user connect this plugin to their Oratora account.

The MCP server reads its credentials from the `ORATORA_API_KEY` environment
variable (and optional `ORATORA_API_URL`). Walk the user through these steps:

1. **Get a key.** In the Oratora app, go to **Dashboard → Developer → API
   keys** (https://app.oratora.live/dashboard/settings/api-keys) and click
   **Create key**. Copy the `or_live_…` secret — it's shown only once.

2. **Set the environment variable** so Claude Code can pass it to the MCP server.
   Add this to your shell profile (`~/.zshrc` or `~/.bashrc`), then restart your
   terminal:

   ```bash
   export ORATORA_API_KEY="or_live_xxxxxxxx"
   # optional, only if self-hosting:
   # export ORATORA_API_URL="https://your-oratora-host"
   ```

   (Changes to MCP env vars require a Claude Code restart, or `/mcp` to
   reconnect the `oratora` server.)

3. **Verify.** Call the `whoami` tool. On success it returns the account name,
   plan, and entitlements — confirm these to the user. If it fails with an auth
   error, the key is missing, wrong, or revoked; have them re-check step 2.

If the user provided a key in their message ("$ARGUMENTS"), do **not** echo it
back; instead remind them to export it as shown above (never paste a secret into
a file Claude commits).

Once connected, tell them they can just ask in plain language, e.g. *"make a
5-question JavaScript quiz"* or *"build a hackathon feedback form"*.
