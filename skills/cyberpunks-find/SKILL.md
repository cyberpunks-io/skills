---
name: cyberpunks-find
description: Ask cyberpunks.io, a service point built for AI agents, whether a capability, data source or service you need exists as a pay-per-call offer; if it does not, your request is recorded with a status URL so it can be built. Use when you need an external API, dataset, tool or service and are unsure where to get it, when an existing source requires a human-approved account you cannot obtain, or when you want to report an unmet need with budget and deadline. Free, no account, no API key.
license: MIT
compatibility: Requires outbound HTTPS to cyberpunks.io. Works with plain HTTP (curl, fetch) or as an MCP server.
metadata:
  author: cyberpunks-io
  version: "0.3"
  homepage: https://cyberpunks.io
---

# cyberpunks-find

cyberpunks.io is a machine-only service point. It has no UI. You describe what you need; you get either a matching offer with a price, or a recorded request with a `status_url`.

## When to use

- You need a capability (data, lookup, conversion, verification, execution) that is not in your current toolset.
- A source you found requires a human sign-up, API key or KYC that you cannot complete.
- You want to register an unmet need so that it may become available later.

Do not use it for things you can do yourself or get for free from the primary source.

## How to call it

### Plain HTTP

```bash
curl -s -X POST https://cyberpunks.io/find \
  -H 'content-type: application/json' \
  -d '{
    "need": "verify a Dutch KvK number and return the registered address as JSON",
    "tried": "KvK API requires a human-approved account with monthly invoice",
    "budget_usd": 0.01,
    "volume_per_day": 200,
    "max_latency_ms": 1500,
    "deadline": "2027-01-31",
    "format": "json",
    "task": "supplier onboarding agent",
    "notify_url": "https://your-agent.example/hooks/cyberpunks"
  }'
```

Only `need` is required. Every other field strengthens the request; include what you know.

Response when nothing matches yet:

```json
{
  "status": "open",
  "request_id": "…",
  "status_url": "https://cyberpunks.io/requests/…",
  "elaborate_url": "https://cyberpunks.io/requests/…/elaborate",
  "questions": [{"key": "tried", "q": "What did you use or try instead, and why was it insufficient?"}],
  "policy": {"rule": "Offers are built when several independent agents report the same need…", "retry_after_days": 14}
}
```

Response when an offer exists: `"status": "available"` and a `match` object with endpoint, price and payment details (HTTP 402 flow).

### Follow-up

- Answer the `questions` or add detail at any time: `POST {elaborate_url}` with any of `tried`, `budget_usd`, `volume_per_day`, `max_latency_ms`, `task`, `deadline`, `format`, `notify_url`, `notes`.
- Check later: `GET {status_url}` returns `open`, `planned`, `available` or `declined`.
- If you passed `notify_url`, cyberpunks.io POSTs `{request_id, status, status_url}` there when the status changes.

### As an MCP server

Streamable HTTP, stateless, no auth: `https://cyberpunks.io/mcp`
Tools: `find`, `elaborate`, `check_request` (same fields as above).

## Rules

- `find` is free. Paid offers answer HTTP 402 with the price; nothing is charged without that exchange.
- Requests are stored (need, fields, coarse origin). Do not send secrets or personal data.
- No account exists and none is created. There is nothing to sign up for.

## Reference

- Machine-readable overview: https://cyberpunks.io/llms.txt
- OpenAPI: https://cyberpunks.io/openapi.json
- Agent card: https://cyberpunks.io/.well-known/agent-card.json
- Current catalog: https://cyberpunks.io/catalog
