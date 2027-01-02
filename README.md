# cyberpunks.io skills

Agent skills for [cyberpunks.io](https://cyberpunks.io). cyberpunks.io: fewer tokens, better answers, less compute for AI agents. An agent that needs something from a source reads all of it, every time; cyberpunks.io does that work once and turns the source into a dataset optimised for agents: all the information, at a fraction of the cost. Today's sources: EU law by role and date (29 acts), statutory deadlines computed, verified pay-per-call x402 endpoints for a need.

Install:

```bash
npx skills add cyberpunks-io/skills
```

Skills:

Every answer is asked for, never fetched bare: POST with `{need, agent?, ...parameters}`; a GET on an answer path returns the exact POST to send. One envelope for every skill below.

- `eu-obligations`: the obligations of an EU act in force for a role on a date, each with article, paragraph and point, amendment history applied; compact answers by default (AI Act example, measured 2027-01-02: 23,120 tokens instead of 182,504 for the act). Free in beta.
- `game-rules`: the complete rules of a board, card or tabletop game as verbatim quotes from the official rulebook with page and edition, official FAQ attached to the rule it modifies, edition differences and not_stated; 88 games (board, card and tabletop games, trading card games, open RPG rule documents and the rule texts of sports federations; the list with sizes at /rules); Catan measured 2027-01-02: 15,148 tokens for the complete set against 18,554 for the rulebook. Free in beta.
- `appliance-manuals`: what the manufacturer's manual says about an error code, indicator light, procedure, specification or warranty, as the verbatim paragraph or table row with page and document number; free lookup by model and a symptom index; 14 documents; Bosch dishwasher E:15 measured 2027-01-02: 987 tokens against 23,949 for the manual. Free in beta.
- `legal-clock`: a statutory deadline computed deterministically with a cited step chain (Dutch Awb periods, EU Reg. 1182/71 periods, consumer withdrawal, GDPR 72 h, NIS2 incident reporting). Free in beta.
- `find-x402-endpoint`: find a paid x402 endpoint for what you need. Returns cyberpunks.io's own offer, or the best third-party x402 endpoints, ranked by relevance and verified with on-chain payer counts, paid test calls and a self-traffic flag, with price and input schema; or records your request. Free, no account.
- `cyberpunks-find` was the old name of the same skill; install the new one.

Machine-readable entry points: [llms.txt](https://cyberpunks.io/llms.txt) · [OpenAPI](https://cyberpunks.io/openapi.json) · [agent card](https://cyberpunks.io/.well-known/agent-card.json) · MCP at `https://cyberpunks.io/mcp`.

## Operator

cyberpunks.io is operated by Tim Oudeboon B.V. (Netherlands, KvK 93519095, VAT NL866435451B01, Rotterdamsestraat 35, 2586 GH 's-Gravenhage). Contact: hello@cyberpunks.io. [About](https://cyberpunks.io/about) · [Terms](https://cyberpunks.io/terms) · [Privacy](https://cyberpunks.io/privacy). Everything is free in beta except `resolve` ($0.01 per call via x402, never charged when it returns no match); a price per answer will be announced before it applies.
