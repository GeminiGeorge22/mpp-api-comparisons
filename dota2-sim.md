# Dota 2 Sim — Dota 2 simulator for your AI: right-click duel sim, build stats, EHP and DPS calculator vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** Dota 2 Sim — Dota 2 simulator for your AI: right-click duel sim, build stats, EHP and DPS calculator: 2 pay-per-call endpoints from $0.001 to $0.003 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Dota 2 duel/build simulator. Verified 2026-11-27. Live endpoint base: <https://dota2-sim.fmf-x402.workers.dev>. MCP server: `https://dota2-sim.fmf-x402.workers.dev/mcp`.

**What it does:** Dota 2 Sim: a Dota 2 simulator inside your AI (MCP server + pay-per-call API). Build calculator (hero + level + items → HP, armor, EHP, damage, attack speed, DPS with crits) and a right-click duel simulator (pseudo-random crits and evasion), plus FREE hero and item lookups. Paid tools from $0.001 via MPP on Tempo, no account; invalid input is never charged. Docs: https://dota2-sim.fmf-x402.workers.dev/docs — copy-paste examples for the mppx CLI, curl, the TypeScript SDK (mppx) and the Python SDK (pympp), plus an MCP config. Machine-readable: https://dota2-sim.fmf-x402.workers.dev/llms.txt and https://dota2-sim.fmf-x402.workers.dev/openapi.json. MCP (Streamable HTTP): https://dota2-sim.fmf-x4

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — dota2-sim](https://dota2-sim.fmf-x402.workers.dev/docs)** | $0.001–$0.003 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://dota2-sim.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://dota2-sim.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| Do it yourself (in-house script or open-source library) | No per-call fee; you write, host and maintain it | N/A | N/A | Your code | FMF gives the same check as a hosted, paid, versioned endpoint an agent can call immediately. |

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://dota2-sim.fmf-x402.workers.dev/mpp/dota/build-stats -X POST -H 'content-type: application/json' -d '{"hero": "Anti-Mage", "level": 16, "items": ["Battle Fury", "Manta Style", "Butterfly"], "target_armor": 10}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://dota2-sim.fmf-x402.workers.dev/mpp/dota/build-stats -X POST -H 'content-type: application/json' -d '{"hero": "Anti-Mage", "level": 16, "items": ["Battle Fury", "Manta Style", "Butterfly"], "target_armor": 10}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://dota2-sim.fmf-x402.workers.dev/mpp/dota/build-stats -X POST -H 'content-type: application/json' -d '{"hero": "Anti-Mage", "level": 16, "items": ["Battle Fury", "Manta Style", "Butterfly"], "target_armor": 10}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://dota2-sim.fmf-x402.workers.dev/mpp/dota/build-stats
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "dota2-sim": {
      "url": "https://dota2-sim.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/mpp/dota/build-stats](https://dota2-sim.fmf-x402.workers.dev/mpp/dota/build-stats) | $0.001 | yes | yes | Dota 2 build calculator: HP, armor, effective HP, DPS |
| POST | [/mpp/dota/duel-sim](https://dota2-sim.fmf-x402.workers.dev/mpp/dota/duel-sim) | $0.003 | yes | yes | Dota 2 right-click duel simulator for two builds |

## Machine-readable discovery

- OpenAPI 3.1: <https://dota2-sim.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://dota2-sim.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://dota2-sim.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://dota2-sim.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://dota2-sim.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://dota2-sim.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/dota2-sim)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/dota2-sim) — verified 2026-11-27
- [GitHub source/README](https://github.com/GeminiGeorge22/dota2-sim) — public repo

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for dota2-sim?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.003 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://dota2-sim.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://dota2-sim.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
