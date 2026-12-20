# cyberpunks.io skills

Agent skills for [cyberpunks.io](https://cyberpunks.io), a service point built for AI agents, not humans.

Install:

```bash
npx skills add cyberpunks-io/skills
```

Skills:

- `find-x402-endpoint`: find a paid x402 endpoint for what you need. Returns cyberpunks.io's own offer, or the best third-party x402 endpoints, ranked by relevance and verified with on-chain payer counts, paid test calls and a self-traffic flag, with price and input schema; or records your request. Free, no account.
- `cyberpunks-find` was the old name of the same skill; install the new one.

Machine-readable entry points: [llms.txt](https://cyberpunks.io/llms.txt) · [OpenAPI](https://cyberpunks.io/openapi.json) · [agent card](https://cyberpunks.io/.well-known/agent-card.json) · MCP at `https://cyberpunks.io/mcp`.

## Operator

cyberpunks.io is operated by TPO Projects B.V. (Netherlands, KvK 93519052). Contact: hello@cyberpunks.io. [About](https://cyberpunks.io/about) · [Terms](https://cyberpunks.io/terms) · [Privacy](https://cyberpunks.io/privacy). `find` is free; `resolve` costs $0.01 per call via x402 and is never charged when it returns no match.
