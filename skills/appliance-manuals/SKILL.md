---
name: appliance-manuals
description: Get what the manufacturer's manual says about an error code, an indicator light, a procedure (descaling, filters, first use), a specification or the warranty from cyberpunks.io: the verbatim paragraph or table row with page and document number, labelled text / text+fig / pict, and not_stated where the manual is silent, instead of reading a manual of 1,215–154,742 tokens. Free lookup by model number and a symptom index first; then one ask per code, symptom, topic or kind. 14 documents (appliances, coffee machines, vacuums, a car, a thermostat; list at /manuals). Measured 2027-01-02: Bosch dishwasher E:15, 23,949 tokens for the manual, 987 for the answer. Use when someone has an appliance, car or device at hand and asks what the manual says. Free in beta, no account; a price per answer will be announced before it applies.
license: MIT
compatibility: Requires outbound HTTPS to cyberpunks.io. Plain HTTP (GET lookup, POST with need) or MCP tool manual.
metadata:
  author: cyberpunks-io
  version: "1.0"
  homepage: https://cyberpunks.io/manuals
---

# appliance-manuals

Fewer tokens, better answers, less compute: the manufacturer's manual was turned into a dataset once; you get the row or paragraph that answers the question, with page and document number, and the manual's silences marked. Quote it, name the document number, and where `not_stated` covers the question say the manual does not say so. Never supplement from memory; codes change between product generations.

## How to call it

```bash
curl -s "https://cyberpunks.io/manuals?model=SMS4HVW33E"            # free: which document covers this model, topics, symptom index
curl -s https://cyberpunks.io/manuals/bosch-9001432777-d     # free shop window of one document (405 with topics and symptoms)
curl -s -X POST https://cyberpunks.io/manuals/bosch-9001432777-d -H 'content-type: application/json' \
  -d '{"need": "the dishwasher shows E:15; what does the manual say and what do we do", "code": "E:15"}'
curl -s -X POST https://cyberpunks.io/manuals/bosch-9001432777-d -H 'content-type: application/json' \
  -d '{"need": "...", "symptom": "no water"}'                          # or "topic": "descaling", "kind": "warranty"
curl -s -X POST https://cyberpunks.io/manuals/code -H 'content-type: application/json' \
  -d '{"need": "the dishwasher shows E:15; what does the manual say and what do we do", "code": "E:15", "brand": "bosch", "product": "dishwasher"}'   # codes across documents: no lookup first
```

Codes across documents (`/manuals/code`): one answer per code for every model of a brand, product type and generation: `variants[]` (the verbatim row of the newest document with `page`, `doc_id`, `identical_in`, `docs`, `models`, `generations`), `absent_in`, `renamed` (only renumberings the manuals state), `symptom_terms`; about 772 tokens. Add `model` to pin the generation; without `brand` a code that exists for several brands returns HTTP 300 with the options. MCP: `manual` with `{need, code, brand, product?, model?}` and no `doc_id`.

The answer carries `records[]` (`id`, `kind`, `code`, `topic`, `page`, `label` text|text+fig|pict, `fig`, `q[]` verbatim quotes, `summary` only when pict, `ns[]` not stated, `ocr` where the PDF text layer differs from the printed page, `models` when a record applies to a subset), the document (`number`, `revision`, `version_string`, `date_code`, `sha256`, `url`), the `models` the document covers, `not_in_source`, `rights`, `labels` and a `measure` block (answer vs the English part of the manual; the whole document listed next to it).

An absent code answers `not_stated` with the range row if the document has one; an unknown model returns the brand's documents and how a model matched (exact, model family, brand and product).

### As an MCP server

`https://cyberpunks.io/mcp`, tool `manual` with `{need, model | doc_id, code, symptom, topic, kind}`. The answer is asked for, never fetched bare: `need` is required with `doc_id` and stored with the request; `agent` `{name, operator, contact}` is optional and used only to tell you when a price applies.

## Rights

Every answer carries `rights`: the manufacturer, the notice on the text, the licence where one applies, what is served and the manufacturer's stance. EU Ecodesign rules oblige manufacturers to publish user manuals on a free-access website; the PDF is never served. Full list and the objection route: https://cyberpunks.io/rights

## Operator

Tim Oudeboon B.V. (Netherlands, KvK 93519095, VAT NL866435451B01), hello@cyberpunks.io. Terms https://cyberpunks.io/terms · Privacy https://cyberpunks.io/privacy.
