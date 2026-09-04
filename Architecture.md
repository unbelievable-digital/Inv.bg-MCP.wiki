# Architecture

## Why Cloudflare Workers

claude.ai custom connectors need a **publicly reachable HTTPS endpoint** speaking MCP Streamable HTTP. Cloudflare Workers gives that with zero servers to maintain, global edge deployment, free-tier friendly pricing, and first-class MCP support through the `agents` SDK (`McpAgent`).

## Request flow

```mermaid
sequenceDiagram
    participant C as Claude (claude.ai / Claude Code)
    participant W as Worker fetch handler
    participant DO as InvBgMCP (Durable Object)
    participant API as api.inv.bg/v3

    C->>W: POST /mcp/<MCP_AUTH_KEY> (JSON-RPC)
    W->>W: path secret check, rewrite to /mcp
    W->>DO: InvBgMCP.serve("/mcp")
    DO->>DO: MCP session, tool dispatch
    DO->>API: GET/POST/PATCH with Bearer INVBG_API_KEY
    API-->>DO: JSON
    DO-->>C: tool result (SSE / JSON-RPC)
```

## Components

| File | Role |
|------|------|
| `src/index.ts` | Worker entry point, path-secret gate, `InvBgMCP` McpAgent with all 29 tool registrations, invoice cache |
| `src/invbg.ts` | Thin HTTP client for api.inv.bg/v3 — `get` / `post` / `patch`, bearer auth, typed errors |
| `src/recurring.ts` | `InvoiceSummary` type, recurring-billing detection, derived periodic templates |
| `src/reports.ts` | Turnover, receivables aging and item-turnover aggregations |
| `src/analytics.ts` | Period comparison, cash-flow forecast, client health, VAT summary |

## The Durable Object

`InvBgMCP` extends `McpAgent` from the `agents` SDK. Each MCP session is handled by a Durable Object instance (SQLite-backed, declared via `new_sqlite_classes` in `wrangler.jsonc`). The DO holds the `McpServer` instance and dispatches JSON-RPC tool calls.

## Security model

1. **inv.bg credentials never leave the server.** The JWT lives in the Wrangler secret `INVBG_API_KEY` (locally in gitignored `.dev.vars`). Claude only sees tool results, never the token.
2. **Path-secret gate.** The endpoint is served at `/mcp/<MCP_AUTH_KEY>` where the key is a 48-char random hex secret. Plain `/mcp` returns 404. The full URL acts as the connector credential — it exists only in the claude.ai connector settings and Cloudflare secrets, not in the repo.
3. **Conservative writes.** Document creation is draft-only (`is_draft: 1`); nothing the server does can issue an invoice without a human confirming in the inv.bg UI.
4. **Public repo, zero data.** The codebase contains no firm data and no secrets (history verified). One-click deployers run their own copy in their own Cloudflare account with their own token.

## Caching

`fetchAllInvoices` caches full invoice listings in isolate memory for **5 minutes**, keyed by the query parameters. Analytics tools that sweep thousands of documents drop from ~2 s (cold) to ~0.2 s (warm). Every write tool calls `invalidateInvoiceCache()` so results never lag behind a mutation made through the server. The cache is per-isolate and ephemeral — safe to lose at any time.

## Pagination strategy

inv.bg caps `per_page` at 1000. `fetchAllInvoices` walks up to 10 pages (10k documents) following `next_page`, mapping each document to a compact `InvoiceSummary` so tool responses stay small enough for the model's context.

## Build quirks

- `agents` pins `@modelcontextprotocol/sdk` — the project locks **exactly 1.23.0** (both in `dependencies` and `overrides`) or TypeScript sees two incompatible copies.
- `agents`'s dist lazily imports the `ai` package; it must be installed or the Worker bundle fails to build.
- Install with `npm install --legacy-peer-deps` (a `@cloudflare/workers-types` peer-range conflict between wrangler and partyserver).
