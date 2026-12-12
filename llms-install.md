# Install in Cline

Add this entry under `mcpServers` in Cline’s `cline_mcp_settings.json`. Merge it with existing entries. Do not overwrite other servers or enable auto-approval.

```json
{
  "mcpServers": {
    "johal": {
      "type": "streamableHttp",
      "url": "https://johalinsurancebrokers.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save and reconnect. No package, build, token or environment variable is required. Verify that Cline shows `get_quote_questions` in the connected server’s tool list. Do not submit anything during installation.

Alternatively, for a fresh Cline CLI 3 installation (not the VS Code extension), run:

```sh
cline mcp add johal --transport streamableHttp https://johalinsurancebrokers.com/mcp --yes --json
```

Check for installed status, then confirm tool discovery in Cline. Use one setup method only.
