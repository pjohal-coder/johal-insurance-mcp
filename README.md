# Johal Insurance Brokers · Commercial & property insurance MCP

Start a **quote request** for a business or property in California, Illinois, Iowa, Kansas, Louisiana, Missouri or Texas, even with partial information. A licensed broker reviews the request and follows up. The server does not give instant prices, make offers, bind coverage or guarantee availability.

**Service area (December 22, 2026):** Johal Insurance Brokers serves businesses and property owners in California, Illinois, Iowa, Kansas, Louisiana, Missouri and Texas. A request from another state is still recorded and a broker replies, but we may not be able to quote it.

## Connect

Use Streamable HTTP without credentials. This repo contains configuration and documentation for a hosted service, not the server source. Choose **one** endpoint:

- Full server: `https://johalinsurancebrokers.com/mcp` — [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.johalinsurancebrokers%2Fcommercial-insurance/versions/latest), version 3.0.0.
- Store app: `https://johalinsurancebrokers.com/mcp/app` — only the four core tools below.

**Claude:** In Settings → Connectors, add a custom connector named Johal Insurance Brokers with URL `https://johalinsurancebrokers.com/mcp`. For Claude Code:

```sh
claude mcp add --transport http johal https://johalinsurancebrokers.com/mcp
```

**ChatGPT:** Where developer mode and custom apps are available, open Settings → Apps, create an app named Johal Insurance Brokers, use `https://johalinsurancebrokers.com/mcp/app` as the MCP server URL and select no authentication. Workspace approval may be required.

**Cursor:** Merge [mcp.json](mcp.json) into `.cursor/mcp.json`:

```json
{"mcpServers":{"johal":{"url":"https://johalinsurancebrokers.com/mcp"}}}
```

**VS Code:** Use [.vscode/mcp.json](.vscode/mcp.json) in a trusted workspace:

```json
{"servers":{"johal":{"type":"http","url":"https://johalinsurancebrokers.com/mcp"}}}
```

**Gemini CLI:** Review [gemini-extension.json](gemini-extension.json), then run:

```sh
gemini extensions install https://github.com/pjohal-coder/johal-insurance-mcp
```

**Cline:** Follow [llms-install.md](llms-install.md) or add a remote Streamable HTTP server called `johal` with URL `https://johalinsurancebrokers.com/mcp`. Leave auto-approval off.

**Windsurf:** Merge this into `~/.codeium/windsurf/mcp_config.json` and refresh MCP servers:

```json
{"mcpServers":{"johal":{"serverUrl":"https://johalinsurancebrokers.com/mcp"}}}
```

## Try it privately

Ask: “Use only get_quote_questions. What would a bakery in Texas need for general liability insurance? Do not submit anything.”

Before sending any information, show the owner exactly what will be shared and obtain explicit authorization and consent to broker contact. Never infer consent. Keep the AQ reference, private completion link and status credentials with the authorized owner. Do not put personal details or documents in public issues.

## Tools

Both endpoints support:

- `get_quote_questions` — check needed information without starting a request.
- `start_insurance_quote` — provide contact name, email, state and both confirmed flags (`owner_authorized`, `consent_to_contact`) to receive a reference, missing questions and a private completion link.
- `continue_insurance_quote` — add authorized details to an existing request.
- `get_insurance_quote_status` — check progress using the private credentials requested by the tool.

Full server only:

- Research: `get_appetite`, `get_commercial_insurance_guide`, `get_submission_requirements`, `get_premium_estimate_options` (not a price), `get_ai_liability_coverage_info`.
- Additional request flows: `request_property_quote`, `request_ai_liability_quote`, `submit_quote_request`, `request_service`.
- Submission workflows: `submit_commercial_insurance_submission`, `get_submission_status`, `send_submission_documents`.

Use the core flow first; do not duplicate a request through other tools.

[Agent documentation](https://johalinsurancebrokers.com/for-ai-agents) · [A2A card](https://johalinsurancebrokers.com/.well-known/agent-card.json) · [Privacy](https://johalinsurancebrokers.com/privacy-policy) · [Service terms](https://johalinsurancebrokers.com/terms-of-service)

Support and private security reports: service@johalinsurancebrokers.com. The [MIT license](LICENSE) covers configuration and documentation only, not the hosted service or brand assets.
