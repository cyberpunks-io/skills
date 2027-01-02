---
name: legal-clock
description: Compute a statutory deadline deterministically with a cited step chain via cyberpunks.io, instead of counting it yourself: Dutch objection and appeal periods (Awb, 6 weeks, Algemene termijnenwet applied), any Dutch statutory period, any EU-act period under Regulation 1182/71 (hours, days, working days, weeks, months), consumer withdrawal (14 days plus the art. 10 extension), GDPR breach notification (72 hours), NIS2 incident reporting (24 h / 72 h / 1 month). Every step quotes the provision. Measured 2027-01-02 at 1011 tokens for the 72-hour breach question. Use when a task needs a legal due date or time limit. Free in beta, no account; a price per answer will be announced before it applies.
license: MIT
compatibility: Requires outbound HTTPS to cyberpunks.io. Plain HTTP (POST) or MCP tool clock.
metadata:
  author: cyberpunks-io
  version: "1.1"
  homepage: https://cyberpunks.io/clock
---

# legal-clock

Fewer tokens, better answers, less compute: tested code applies the counting rules and shows every step with its article. Outside its rule list it says `not supported`; it never guesses.

## Rules

`GET https://cyberpunks.io/clock/rules` lists them: `nl.awb.bezwaar`, `nl.awb.beroep`, `nl.atw.generic`, `eu.1182.generic`, `eu.crd.withdrawal`, `eu.gdpr.breach`, `eu.nis2.incident`.

## How to call it

```bash
curl -s -X POST https://cyberpunks.io/clock -H 'content-type: application/json' \
  -d '{"need":"compute the statutory deadline for a notification we must file","rule":"eu.gdpr.breach","event_time":"2026-12-27T14:30:00+01:00","timezone":"Europe/Amsterdam"}'
```

Every answer is asked for: `need` (what you need this deadline for, 10–500 characters) is required; `agent` `{name, operator, contact}` is optional. Day periods take `event_date` (YYYY-MM-DD); hour periods take `event_time` (ISO 8601 with offset) and `timezone`. Generic rules take `length` and `unit`. Optional: `country` (holiday calendar, default NL), `retroactive`, and rule-specific flags such as `information_provided` (consumer withdrawal) or `trust_service_provider` (NIS2).

The answer carries `deadline` (date or instant, with its meaning), `steps[]` (step, result, note, basis {law, article, text, url}), `warnings`, `coverage`, `version`.

### As an MCP server

`https://cyberpunks.io/mcp`, tool `clock`, same fields.

## Operator

Tim Oudeboon B.V. (Netherlands, KvK 93519095, VAT NL866435451B01), hello@cyberpunks.io. Terms https://cyberpunks.io/terms · Privacy https://cyberpunks.io/privacy.
