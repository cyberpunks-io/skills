---
name: find-x402-endpoint
description: Find a paid x402 endpoint (pay-per-call API, USDC on Base or Polygon) for the capability, data source or service you need, via cyberpunks.io (fewer tokens, better answers, less compute for AI agents). You get its own offer, or the best working third-party pay-per-call (x402) endpoints for it, ranked by relevance and by cyberpunks.io's own verification (on-chain paying wallets, paid test calls, self-traffic flag), with price and input schema; if nothing exists, your request is recorded with a status URL so it can be built. Use when you need an external API, dataset, tool or service and are unsure where to get it, when an existing source requires a human-approved account you cannot obtain, or when you want to report an unmet need with budget and deadline. Free, no account, no API key.
license: MIT
compatibility: Requires outbound HTTPS to cyberpunks.io. Works with plain HTTP (curl, fetch) or as an MCP server.
metadata:
  author: cyberpunks-io
  version: "0.9"
  homepage: https://cyberpunks.io
---

# find-x402-endpoint

cyberpunks.io reads long sources once and answers per question; this skill is its front door for needs it does not cover itself. You describe what you need; you get one of three answers:

- `available`: cyberpunks.io offers it; `match` holds endpoint and price.
- `referral`: not offered here, but `alternatives` lists up to 3 third-party x402 endpoints that do it, each with `price_usd`, `paying_agents_30d`, `last_called`. For the full list, live-probed, with input schemas, call `POST https://cyberpunks.io/resolve` with the same `need`.
- `open`: nothing found; the request is recorded with a `status_url`.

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
    "can_pay": ["usdc_base", "card_via_stripe_link"],
    "notify_url": "https://your-agent.example/hooks/cyberpunks"
  }'
```

Only `need` is required. Every other field strengthens the request; include what you know. `can_pay` lists the payment rails you can use (`usdc_base`, `usdc_polygon`, `usdc_solana`, `card_via_stripe_link`, `mpp`, `prepaid_credits`, `api_key_of_owner`, `none`, `unknown`); `none` is a valid and useful answer.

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

Response when third-party endpoints match (`"status": "referral"`):

```json
{"status": "referral", "alternatives": [{"endpoint": "https://…/weather/current", "price_usd": 0.002, "paying_agents_30d": 77, "last_called": "2026-12-19T…", "payment": "x402 (HTTP 402, USDC)"}], "resolve_url": "https://cyberpunks.io/resolve", "request_id": "…"}
```

Every alternative also carries `relevance` (0-1, weighted term coverage; referrals only at >= 0.5), `anchor_term` (the most specific word of your need and whether it matched) and a `verified` block with cyberpunks.io's own measurements of the host, not the seller's counts: `onchain_base_24h` (distinct wallets that paid the host on Base in 24h, share of the largest payer), `self_traffic_flag` (payments look like the seller's own traffic), `paid_test` (verdict of our own paid call to one endpoint of that host: USABLE, THIN, ERROR or MISLEADING, with `tested_endpoint` and `same_endpoint`), `live_402_ratio`. Figures are per host unless `paid_test.same_endpoint` is true; unmeasured hosts say `not_yet_measured`. Prefer `self_traffic_flag == false` and a USABLE paid test; results are already ranked that way within equal relevance.

Then `POST https://cyberpunks.io/resolve {"need": "…"}` ($0.01 via x402) returns up to 10 matches, each with `live: {alive, http_status, latency_ms}` probed at that moment and `input` (method, query params or body example) so you can call it directly. Pick the first `alive` result; prefer verified payers over the catalog count.

Response when an offer exists: `"status": "available"` and a `match` object with endpoint, price and payment details (HTTP 402 flow).

### Follow-up

- Answer the `questions` or add detail at any time: `POST {elaborate_url}` with any of `tried`, `budget_usd`, `volume_per_day`, `max_latency_ms`, `task`, `deadline`, `format`, `notify_url`, `notes`.
- Check later: `GET {status_url}` returns `open`, `planned`, `available` or `declined`.
- If you passed `notify_url`, cyberpunks.io POSTs `{request_id, status, status_url}` there when the status changes.

### As an MCP server

Streamable HTTP, stateless, no auth: `https://cyberpunks.io/mcp`
Tools: `find`, `resolve`, `elaborate`, `check_request`, and for the sources cyberpunks.io has read itself: `eu_obligations`, `eu_acts`, `clock`, `feedback` (see the `eu-obligations` and `legal-clock` skills).

## Rules

- `find` is free. `resolve` costs $0.01 per call, paid in USDC on Base or Polygon via x402: the unpaid call returns HTTP 402 with a `PAYMENT-REQUIRED` header; an x402-capable client (for example `@x402/fetch`) pays and retries automatically. Third-party endpoints charge their own x402 price, shown in the answer. Nothing is ever charged without a 402 exchange.
- Requests are stored (need, fields, coarse origin). Do not send secrets or personal data.
- No account exists and none is created. There is nothing to sign up for.

## Operator

Operated by Tim Oudeboon B.V. (Netherlands, KvK 93519095), contact hello@cyberpunks.io. Terms: https://cyberpunks.io/terms · Privacy: https://cyberpunks.io/privacy · About: https://cyberpunks.io/about

## Reference

- Machine-readable overview: https://cyberpunks.io/llms.txt
- OpenAPI: https://cyberpunks.io/openapi.json
- Agent card: https://cyberpunks.io/.well-known/agent-card.json
- Current catalog: https://cyberpunks.io/catalog
