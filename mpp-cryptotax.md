# Crypto Tax Calculator (MPP + x402): capital gains, cost basis, Form 8949, Canada ACB/Schedule 3 - from $0.01 vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** Crypto Tax Calculator (MPP + x402): capital gains, cost basis, Form 8949, Canada ACB/Schedule 3 - from $0.01: 5 pay-per-call endpoints from $0.01 to $0.1 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Crypto tax: gains, Form 8949, Canada ACB/Schedule 3. Verified 2026-11-27. Live endpoint base: <https://mpp-cryptotax.fmf-x402.workers.dev>. MCP server: `https://mpp-cryptotax.fmf-x402.workers.dev/mcp`.

**What it does:** Pay-per-report crypto tax engine for agents and holders who would rather pay in stablecoins than buy a $49-$199 yearly plan: realized gains with FIFO, LIFO, HIFO, average or Canadian ACB (superficial-loss rule), short/long term, staking and airdrop income, IRS Form 8949 rows with the 2025+ digital-asset boxes G-L and Schedule D line totals, Canada Schedule 3 at 50% inclusion, tax-loss harvesting candidates, and Coinbase / Koinly-universal / generic CSV import. Up to 5,000 transactions per call; nothing stored. Pay with MPP on Tempo (USDC.e/pathUSD) or x402 on Base (USDC). Bad input returns 402 with the row errors and is not charged. Information, not tax advice. Docs: https://mpp-cryptotax.fm

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-cryptotax](https://mpp-cryptotax.fmf-x402.workers.dev/docs)** | $0.01–$0.1 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-cryptotax.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-cryptotax.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [Koinly](https://koinly.io/pricing/) | Free until you need a report; Newbie $49 per tax year (100 transactions); Hodler $99; up to $199 per tax year (10,000 transactions) | Yes: account | Card or crypto (BTC, ETH, DAI, USDC), per tax year | Web app (no pay-per-call API) | Consumer web app billed per tax year; FMF computes gains/8949/Schedule 3 in one API call from $0.01. |

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-cryptotax.fmf-x402.workers.dev/tax/gains -X POST -H 'content-type: application/json' -d '{"method":"fifo","country":"us","year":2025,"transactions":[{"date":"2024-01-05","type":"buy","asset":"BTC","amount":1,"price":40000,"fee":10},{"date":"2024-06-01","type":"buy","asset":"BTC","amount":1,"price":60000},{"date":"2025-03-01","type":"sell","asset":"BTC","amount":1.5,"price":80000,"fee":20},{"date":"2025-04-01","type":"income","asset":"ETH","amount":2,"price":2000},{"date":"2025-05-01","type":"trade","sell_asset":"ETH","sell_amount":1,"buy_asset":"USDC","buy_amount":2500,"value":2500}]}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-cryptotax.fmf-x402.workers.dev/tax/gains -X POST -H 'content-type: application/json' -d '{"method":"fifo","country":"us","year":2025,"transactions":[{"date":"2024-01-05","type":"buy","asset":"BTC","amount":1,"price":40000,"fee":10},{"date":"2024-06-01","type":"buy","asset":"BTC","amount":1,"price":60000},{"date":"2025-03-01","type":"sell","asset":"BTC","amount":1.5,"price":80000,"fee":20},{"date":"2025-04-01","type":"income","asset":"ETH","amount":2,"price":2000},{"date":"2025-05-01","type":"trade","sell_asset":"ETH","sell_amount":1,"buy_asset":"USDC","buy_amount":2500,"value":2500}]}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-cryptotax.fmf-x402.workers.dev/tax/gains -X POST -H 'content-type: application/json' -d '{"method":"fifo","country":"us","year":2025,"transactions":[{"date":"2024-01-05","type":"buy","asset":"BTC","amount":1,"price":40000,"fee":10},{"date":"2024-06-01","type":"buy","asset":"BTC","amount":1,"price":60000},{"date":"2025-03-01","type":"sell","asset":"BTC","amount":1.5,"price":80000,"fee":20},{"date":"2025-04-01","type":"income","asset":"ETH","amount":2,"price":2000},{"date":"2025-05-01","type":"trade","sell_asset":"ETH","sell_amount":1,"buy_asset":"USDC","buy_amount":2500,"value":2500}]}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-cryptotax.fmf-x402.workers.dev/tax/gains
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-cryptotax": {
      "url": "https://mpp-cryptotax.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/tax/gains](https://mpp-cryptotax.fmf-x402.workers.dev/tax/gains) | $0.05 | yes | yes | Crypto capital gains & cost basis (FIFO/LIFO/HIFO/ACB) |
| POST | [/tax/form-8949](https://mpp-cryptotax.fmf-x402.workers.dev/tax/form-8949) | $0.1 | yes | yes | IRS Form 8949 + Schedule D lines for crypto (boxes G-L) |
| POST | [/tax/schedule-3](https://mpp-cryptotax.fmf-x402.workers.dev/tax/schedule-3) | $0.1 | yes | yes | Canada crypto capital gains: ACB + Schedule 3 (superficial-loss aware) |
| POST | [/tax/harvest](https://mpp-cryptotax.fmf-x402.workers.dev/tax/harvest) | $0.05 | yes | yes | Crypto tax-loss harvesting candidates |
| POST | [/tax/import](https://mpp-cryptotax.fmf-x402.workers.dev/tax/import) | $0.01 | yes | yes | Normalize exchange CSV (Coinbase, Koinly universal, generic) to transactions JSON |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-cryptotax.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-cryptotax.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-cryptotax.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-cryptotax.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-cryptotax.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-cryptotax.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-cryptotax)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-cryptotax) — verified 2026-11-27

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-cryptotax?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.01 to $0.1 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-cryptotax.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-cryptotax.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
