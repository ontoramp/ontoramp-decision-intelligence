# Install — OntoRamp Decision Intelligence (for AI agents)

You are an AI agent (e.g. Cline) setting up the **OntoRamp Decision Intelligence** MCP server. It is a **hosted, remote** server (Streamable HTTP). There is **nothing to clone, build, install, or run locally** — add one config entry pointing at the hosted endpoint with the user's API key.

## Step 1 — Ensure the user has a free API key

Ask the user for their OntoRamp API key (`or_free_…`). If they don't have one, tell them to get a free key — no credit card — at **https://ontoramp.com/mcp** (emailed). Do **not** invent a key.

## Step 2 — Add the server to the MCP config

In Cline that is `~/.cline/mcp.json` (CLI) or the Cline UI → MCP Servers → Configure. Merge into any existing `mcpServers`:

```json
{
  "mcpServers": {
    "ontoramp-decision-intelligence": {
      "url": "https://ontoramp-decision-intelligence.fly.dev/mcp",
      "headers": { "Authorization": "Bearer <USER_API_KEY>" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Replace `<USER_API_KEY>` with the user's key. Transport is **Streamable HTTP**; do not set `command`/`args` (not a stdio server).

## Step 3 — Confirm reachability

```bash
curl https://ontoramp-decision-intelligence.fly.dev/health
```

Expect `{"status":"ok",...}`.

## Step 4 — Available tools

- `find_decision_precedent` — look up prior relevant decisions (Free tier, read-only)
- `log_decision` — record a decision with authority context (paid key with write access: Knowledge Graph, Projection Engine or Bundle, Org tier)
- `evaluate_decision` — get a heuristic, advisory PASS / WARN / BLOCK signal over the authority context you supply (free key)
- `request_assessment` — request an Agentic Readiness Assessment (all tiers)

A **free key** is read-only: `find_decision_precedent`, `evaluate_decision` and `request_assessment` work, and `log_decision` returns a message saying which plans include write access — that is expected, not an error. `log_decision` never accepts unauthenticated writes by design.

## Notes

- No environment variables, dependencies, or local process.
- Bearer API key in the `Authorization` header. The server does not read a key from the URL.
