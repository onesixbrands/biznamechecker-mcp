# BizNameChecker MCP server

A hosted, read-only MCP server that checks a business name across state LLC registers, federal trademarks, domains and social handles. Every answer is dated and names its sources.

This repository holds install instructions only. The server runs at biznamechecker.com; there is nothing to build or run locally, no account and no API key.

- Endpoint: `https://biznamechecker.com/mcp` (Streamable HTTP, no authentication)
- Install page: https://biznamechecker.com/mcp-server
- Setup guides: https://biznamechecker.com/mcp-server/setup/getting-started

## Tools

- `check_business_name`: LLC availability, federal trademark conflicts, domains and social handles in one call.
- `check_llc_name`: LLC name availability in specific states.
- `check_trademark_conflicts`: federal trademark conflicts.
- `check_domain_availability`: whether domains are available or taken.
- `check_social_handles`: whether social handles are available or taken.
- `get_state_naming_rules`: a state's LLC naming rules.
- `get_trademark`: one federal trademark record by serial number.
- `compare_business_names`: 2 to 10 candidate names screened and ranked from bulk records, with a reason for each.

Results are checks, not reservations or legal clearance. A trademark result is a conflict screen, not legal advice. Unknown never reads as Available.

## Install

Each client has its own address. Use the one listed for your client.

### Claude

Guide: https://biznamechecker.com/mcp-server/setup/claude

1. Open Customize > Connectors in Claude.
2. Select + Add, then Add custom connector.
3. Paste this URL, then select Continue:

   ```
   https://biznamechecker.com/mcp/claude
   ```

4. Choose No sign-in, then select Add.

### ChatGPT

Guide: https://biznamechecker.com/mcp-server/setup/chatgpt

1. Open chatgpt.com/plugins in ChatGPT on the web.
2. Select Add, then Add custom MCP server.
3. Enter a name, for example BizNameChecker.
4. Under Connection, keep Server URL and paste this URL:

   ```
   https://biznamechecker.com/mcp/chatgpt
   ```

5. Change Authentication from OAuth to No authentication.
6. Tick I understand and want to continue.
7. Select Create as a plugin, then install the plugin.
8. In a new chat, type @ and pick BizNameChecker to turn it on.

### Cursor

Guide: https://biznamechecker.com/mcp-server/setup/cursor

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "biznamechecker": {
      "url": "https://biznamechecker.com/mcp/cursor"
    }
  }
}
```

### Claude Code

Guide: https://biznamechecker.com/mcp-server/setup/claude-code

```
claude mcp add --transport http biznamechecker https://biznamechecker.com/mcp/claude
```

### Gemini

Guide: https://biznamechecker.com/mcp-server/setup/gemini

1. On a computer, go to gemini.google.com.
2. Select Settings, then Connected Apps.
3. Under Custom apps, select Add a custom app.
4. Paste this URL:

   ```
   https://biznamechecker.com/mcp/gemini
   ```

5. Select Next and follow the on-screen steps.

### Codex

Guide: https://biznamechecker.com/mcp-server/setup/codex

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.biznamechecker]
url = "https://biznamechecker.com/mcp"
```

### VS Code

Guide: https://biznamechecker.com/mcp-server/setup/vs-code

Run MCP: Add Server from the Command Palette, choose HTTP and paste `https://biznamechecker.com/mcp`, or add this to `.mcp.json` at your workspace root:

```json
{
  "mcpServers": {
    "biznamechecker": {
      "type": "http",
      "url": "https://biznamechecker.com/mcp"
    }
  }
}
```

### Grok

Guide: https://biznamechecker.com/mcp-server/setup/grok

1. Open grok.com/connectors.
2. Click New Connector, select Custom and paste this URL:

   ```
   https://biznamechecker.com/mcp
   ```

### Any other client

Add a remote MCP server using Streamable HTTP at `https://biznamechecker.com/mcp`. No API key is needed. The `mcp.json` file in this repository holds the same entry.

## Links

Answers on plain `/mcp`, `/mcp/claude`, `/mcp/cursor` and `/mcp/gemini-cli` (the Gemini CLI extension) can include disclosed affiliate links. Answers on `/mcp/chatgpt` and `/mcp/gemini` carry none.

- Privacy: https://biznamechecker.com/privacy
- Terms: https://biznamechecker.com/terms
- Support: support@biznamechecker.com
