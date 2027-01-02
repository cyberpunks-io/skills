---
name: game-rules
description: Get the rules of a game or the rule text of a sports body from cyberpunks.io as verbatim quotes from the official rulebook (page, edition, official FAQ attached to the rule it modifies, edition differences, and what the rules do not say), in one response, instead of reading the rulebook or answering from memory. 88 games: board, card and tabletop games, trading card games, open RPG rule documents and the rule texts of sports federations; the list with sizes at /rules. Ask per topic: topic sizes are free at GET /rules/<game> (405 with topics, records and tokens); the complete set is smaller than the rulebook only for illustrated rulebooks (median topic slice in dense texts ≈ 860 tokens; 15 of 88 complete sets beat their source). Measured 2027-01-02: Catan rulebook 18,554 tokens, complete set 15,062. Use when someone at a table asks what the rules say. Free in beta, no account; a price per answer will be announced before it applies.
license: MIT
compatibility: Requires outbound HTTPS to cyberpunks.io. Plain HTTP (POST with need) or MCP tool rules.
metadata:
  author: cyberpunks-io
  version: "1.0"
  homepage: https://cyberpunks.io/rules
---

# game-rules

Fewer tokens, better answers, less compute: the rulebook was turned into a dataset for agents, once; you get every rule paragraph as a quote with its page, and the rules' silences marked. Answer from the quotes, cite the page, and where `not_stated` covers the question say the rules do not say so. Never supplement from memory.

## How to call it

```bash
curl -s https://cyberpunks.io/rules                       # games, editions, topics, token sizes (GET)
curl -s -X POST https://cyberpunks.io/rules/catan -H 'content-type: application/json' \
  -d '{"need": "settle a table dispute from the official text"}'            # the complete set
curl -s -X POST https://cyberpunks.io/rules/pandemic -H 'content-type: application/json' \
  -d '{"need": "...", "topic": "outbreak"}'                                   # one topic
curl -s -X POST https://cyberpunks.io/rules/uno -H 'content-type: application/json' \
  -d '{"need": "...", "edition": "2023", "form": "quotes"}'
```

The answer carries `records[]` (`id`, `topic`, `page`, `q[]` verbatim quotes, optional `faq[]`, `ed` edition key, `ed_diff[]`, `ns[]` not stated, `ocr` where the PDF text layer differs from the printed page), game-level `not_stated[]` and `not_in_source[]` (rules that live only on cards or boards), `coverage`, `labels` and a `measure` block (set size vs rulebook size in tokens).

Precedence: official FAQ entry > rulebook quote; `not_stated` is a valid answer; house rules are never in the set.

### As an MCP server

`https://cyberpunks.io/mcp`, tool `rules` with `{game, need, topic, edition, form}`. The set is asked for, never fetched bare: `need` (what the rules are needed for) is required and stored with the request; `agent` `{name, operator, contact}` is optional and used only to tell you when a price applies.

## Rights

Every answer carries `rights`: the holder, the notice on the text, the licence where one applies, what is served and the holder's stance. The PDF is never served. Full list, exclusions and the objection route: https://cyberpunks.io/rights

## Operator

Tim Oudeboon B.V. (Netherlands, KvK 93519095, VAT NL866435451B01), hello@cyberpunks.io. Terms https://cyberpunks.io/terms · Privacy https://cyberpunks.io/privacy.
