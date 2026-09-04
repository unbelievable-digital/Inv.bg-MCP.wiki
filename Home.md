# invbg-mcp Wiki

**invbg-mcp** is a remote MCP (Model Context Protocol) server that connects Claude to the [inv.bg](https://inv.bg) invoicing platform. It runs on Cloudflare Workers and is attached to claude.ai as a custom connector, giving Claude 29 tools over the firm's clients, invoices, payments and reports.

Ask Claude things like:

> *"Show all invoices from the last 90 days"* · *"Which recurring clients skipped a month?"* · *"Compare this month's revenue to last month"* · *"Build me a dunning list with PDF links"* · *"What kind of client is МОРЕ 2020?"*

...and the connector answers from live inv.bg data.

## Pages

| Page | What's in it |
|------|--------------|
| [Architecture](Architecture) | The Cloudflare design: Worker, Durable Object, transport, security, caching |
| [Tool Reference](Tool-Reference) | All 29 tools explained one by one, with parameters |
| [Setup and Deployment](Setup-and-Deployment) | Local dev, secrets, deploying, connecting to Claude |
| [Usage Cookbook](Usage-Cookbook) | Example prompts and which tools they trigger |
| [inv.bg API Notes](invbg-API-Notes) | Quirks of the inv.bg APIv3 learned from live testing |

## At a glance

- **Runtime:** Cloudflare Workers + Durable Objects (`McpAgent` from the `agents` SDK)
- **Transport:** MCP Streamable HTTP at `/mcp/<path-secret>`
- **Auth to inv.bg:** bearer JWT stored as a Wrangler secret — never in the repo
- **Tools:** 16 read, 6 analytics (computed), 5 write (conservative), 2 document-sharing
- **Caching:** invoice listings cached in memory for 5 minutes; writes invalidate
