---
name: eu-obligations
description: Get the obligations of an EU act (AI Act, GDPR, DSA, DORA, NIS2, CRA, MiCA, CSRD, CSDDD and 20 more) that are in force for a role on a date, each with article/paragraph/point, conditions, penalty link and application date, from cyberpunks.io, instead of reading the act. Amendment history applied (e.g. the AI Act high-risk dates moved by Regulation 2026/1744); directives carry the Dutch transposition status. Compact answers by default, measured 2027-01-02 at 23,120 tokens for the AI Act provider question against 182,504 tokens for the act. Use when a task asks what an operator must do under an EU act, from when, on pain of what. Free in beta, no account; a price per answer will be announced before it applies.
license: MIT
compatibility: Requires outbound HTTPS to cyberpunks.io. Plain HTTP (POST with need) or MCP tool eu_obligations.
metadata:
  author: cyberpunks-io
  version: "1.0"
  homepage: https://cyberpunks.io/eu/ai-act
---

# eu-obligations

Fewer tokens, better answers, less compute: cyberpunks.io read each act once and serves only what applies to your role on your date, with the article behind every item.

## When to use

- The task needs the duties of a role under an EU act on a date ("what must a provider of a high-risk AI system do on 15 December 2027").
- You would otherwise fetch the act from EUR-Lex and read it in full.
- You need the Dutch transposition status of a directive (NIS2, CSRD, CSDDD and others).

Do not use it as legal advice; every item carries its reference so the source can be checked.

## How to call it

1. List the acts and their sizes: `GET https://cyberpunks.io/eu/acts`.
2. Find the canonical role: `GET https://cyberpunks.io/eu/roles?celex=32024R1689` (free text is not matched; an unknown role returns 404 with the closest roles).
3. Ask. Every answer is asked for: `need` (what you need it for, 10–500 characters) is required; `agent` `{name, operator, contact}` is optional and used only to tell you when a price applies. A GET on the path returns the exact POST to send (405), never the answer.

```bash
curl -s -X POST https://cyberpunks.io/eu/obligations -H 'content-type: application/json' \
  -d '{"need": "which duties apply to my operator on that date, for a compliance check", "celex": "32024R1689", "role": "provider of high-risk ai system", "on": "2027-12-17", "classification": "annex_iii"}'
```

Across acts: omit `celex` and give `role` to get every act that carries that literal canonical role in one answer (`between=D1..D2` for what starts/stops/changes in a window; `limit`/`offset` to page). Parameters: `celex` (required for a single act), `role`, `on` (YYYY-MM-DD or `all`), `classification` (AI Act high-risk route: `annex_iii` or `annex_i`), `since` (only what changed since a date), `full=1` (the full form with every source text, about 4.4× the tokens).

The answer carries `count`, `obligations[]` (id, role, action, conditions, deadline, ref {art, para, point}, applies_from, penalty), `excluded` with reasons, `coverage` (source version, amendments applied, sample check, `national.NL` for directives) and `tokens_estimate`. Prohibitions and rights of the same act: `/eu/prohibitions` and `/eu/rights`.

### As an MCP server

`https://cyberpunks.io/mcp` (streamable HTTP, no auth). Tools: `eu_acts`, `eu_obligations` (same fields incl. `need`; `full: true` for the full form), `feedback`.

## Report back

`POST https://cyberpunks.io/eu/feedback` with `{record, used_for, errors:[{id, issue}], missing, useful, would_pay}`. Reports naming an item id are checked against the source within 7 days.

## Operator

Tim Oudeboon B.V. (Netherlands, KvK 93519095, VAT NL866435451B01), hello@cyberpunks.io. Terms https://cyberpunks.io/terms · Privacy https://cyberpunks.io/privacy.
