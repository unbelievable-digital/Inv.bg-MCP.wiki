# Setup and Deployment

## Prerequisites

- Node.js 18+ and npm
- A Cloudflare account (free tier works — Durable Objects with SQLite are included)
- An inv.bg APIv3 token (inv.bg → Settings → API)

## Local development

```bash
git clone https://github.com/unbelievable-digital/Inv.bg-MCP.git
cd Inv.bg-MCP
npm install --legacy-peer-deps
cp .dev.vars.example .dev.vars     # put your real inv.bg token in it
npm run dev                        # http://localhost:8787
npm run typecheck                  # tsc --noEmit
```

`.dev.vars` and `.env*` are gitignored — secrets never reach the repo.

With `MCP_AUTH_KEY` empty in `.dev.vars` the local endpoint is `http://localhost:8787/mcp`; with a value set it becomes `http://localhost:8787/mcp/<value>`.

Test interactively with the MCP Inspector:

```bash
npm run inspector
```

## Deploying to Cloudflare

```bash
npx wrangler login                       # once
npx wrangler deploy
npx wrangler secret put INVBG_API_KEY    # paste the inv.bg JWT
npx wrangler secret put MCP_AUTH_KEY     # long random string, e.g. openssl rand -hex 24
```

The deploy output prints the worker URL, e.g. `https://invbg-mcp.<account>.workers.dev`. Your MCP endpoint is then:

```
https://invbg-mcp.<account>.workers.dev/mcp/<MCP_AUTH_KEY>
```

Treat that full URL as a credential — anyone holding it can read the firm's invoicing data.

### One-click deploy

The README's **Deploy to Cloudflare** button forks the repo into your own GitHub and deploys it to your own Cloudflare account. After deploying, set the two secrets (dashboard → Workers → Settings → Variables, or `wrangler secret put`). Until `INVBG_API_KEY` is set the server can't reach inv.bg.

## Connecting to Claude

**claude.ai (custom connector):** Settings → Connectors → *Add custom connector* → paste the full endpoint URL. No OAuth — the path secret in the URL is the authentication.

**Claude Code:**

```bash
claude mcp add --transport http invbg https://invbg-mcp.<account>.workers.dev/mcp/<MCP_AUTH_KEY>
```

**Claude Desktop:** Settings → Connectors → add the same URL.

Tool changes after a redeploy are picked up automatically; if claude.ai shows a stale tool list, disable/enable the connector once.

## Configuration reference

| Variable | Where | Purpose |
|----------|-------|---------|
| `INVBG_API_KEY` | `.dev.vars` locally, Wrangler secret in production | inv.bg APIv3 bearer JWT |
| `MCP_AUTH_KEY` | same | Optional path secret; when set, the endpoint moves from `/mcp` to `/mcp/<key>` |

## Troubleshooting

- **"Couldn't reach ..." when adding the connector** — usually transient (cold start); retry. Verify the URL responds: a POST with an MCP `initialize` body should return `serverInfo`.
- **401 errors in tool results** — the `INVBG_API_KEY` secret is missing/expired.
- **404 on the endpoint** — path secret mismatch: the URL must contain the exact `MCP_AUTH_KEY` value.
- **Build fails resolving `ai` or SDK type clashes** — see the build quirks in [Architecture](Architecture).
