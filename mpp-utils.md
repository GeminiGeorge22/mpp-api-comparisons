# FMF Tools Dev & Data Utils: IBAN, GTIN, ISIN, crypto addresses, JWT, hashes, cron, RRULE, semver, CSV - $0.001 (no API key, MPP + x402) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools Dev & Data Utils: IBAN, GTIN, ISIN, crypto addresses, JWT, hashes, cron, RRULE, semver, CSV - $0.001 (no API key, MPP + x402): 19 pay-per-call endpoints from $0.001 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Dev & data utils: IBAN, GTIN, ISIN, crypto addresses, JWT, hashes, cron, CSV. Verified 2026-11-27. Live endpoint base: <https://mpp-utils.fmf-x402.workers.dev>. MCP server: `https://mpp-utils.fmf-x402.workers.dev/mcp`.

**What it does:** Deterministic utilities agents call constantly, at $0.001 per call and batched (up to 100 items): IBAN, EAN/UPC/ISBN, ISIN/CUSIP/SEDOL and card-number checks; multi-chain address validation; JWT decode, hashes/HMAC, semver, URL + Public Suffix parsing, UUID/ULID; cron and RRULE expansion, business days, time-zone conversion; string similarity and slugs; geodesic distance and geohash; CSV<->JSON. Pure compute, nothing stored. Pay with MPP on Tempo (USDC.e/pathUSD) or x402 on Base (USDC). Invalid input returns 402 and is not charged. Docs: https://mpp-utils.fmf-x402.workers.dev/docs — copy-paste examples for the mppx CLI, curl, the TypeScript SDK (mppx) and the Python SDK (pympp), plus an MCP…

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-utils](https://mpp-utils.fmf-x402.workers.dev/docs)** | $0.001 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-utils.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-utils.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [Phone Number Validator: E.164 Format, Country & Line Type](https://apify.com/publicrecords/phone-number-validator) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.001; Invoice or receipt PDF $0.01; Phone number parsed $0.001; Barcode SVG $0.002; Payment URI $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/phone-number-validator) | Use when you already run Apify workflows, datasets and schedules. |
| Do it yourself (in-house script or open-source library) | No per-call fee; you write, host and maintain it | N/A | N/A | Your code | FMF gives the same check as a hosted, paid, versioned endpoint an agent can call immediately. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://mpp-utils.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [Phone Number Validator: E.164 Format, Country & Line Type](https://apify.com/publicrecords/phone-number-validator) (`publicrecords/phone-number-validator`) — Apify Store https://apify.com/publicrecords/phone-number-validator · Apify MCP `https://mcp.apify.com?tools=publicrecords/phone-number-validator` (Apify API token). Price: Actor Start $0.001; Invoice or receipt PDF $0.01; Phone number parsed $0.001; Barcode SVG $0.002; Payment URI $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers). Note: mpp-utils has no phone route; FMF phone validation is mpp-biz POST /phone/validate ($0.001, batch 100).
- **Other FMF services overlapping the same Actor(s):** [mpp-biz](mpp-biz.md)

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-utils.fmf-x402.workers.dev/id/iban -X POST -H 'content-type: application/json' -d '{"ibans":["GB82 WEST 1234 5698 7654 32","DE89370400440532013001","FR7630006000011234567890188"]}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-utils.fmf-x402.workers.dev/id/iban -X POST -H 'content-type: application/json' -d '{"ibans":["GB82 WEST 1234 5698 7654 32","DE89370400440532013001","FR7630006000011234567890188"]}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-utils.fmf-x402.workers.dev/id/iban -X POST -H 'content-type: application/json' -d '{"ibans":["GB82 WEST 1234 5698 7654 32","DE89370400440532013001","FR7630006000011234567890188"]}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-utils.fmf-x402.workers.dev/id/iban
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-utils": {
      "url": "https://mpp-utils.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/id/iban](https://mpp-utils.fmf-x402.workers.dev/id/iban) | $0.001 | yes | yes | IBAN validator (batch of 100) |
| POST | [/id/gs1](https://mpp-utils.fmf-x402.workers.dev/id/gs1) | $0.001 | yes | yes | EAN/UPC/GTIN/ISBN check-digit validator |
| POST | [/id/security](https://mpp-utils.fmf-x402.workers.dev/id/security) | $0.001 | yes | yes | ISIN / CUSIP / SEDOL / FIGI validator |
| POST | [/id/card](https://mpp-utils.fmf-x402.workers.dev/id/card) | $0.001 | yes | yes | Payment card number check (Luhn + brand) |
| POST | [/chain/address](https://mpp-utils.fmf-x402.workers.dev/chain/address) | $0.001 | yes | yes | Crypto address validator (EVM, BTC, SOL, TRON, LTC, DOGE) |
| POST | [/code/jwt](https://mpp-utils.fmf-x402.workers.dev/code/jwt) | $0.001 | yes | yes | JWT decoder |
| POST | [/code/hash](https://mpp-utils.fmf-x402.workers.dev/code/hash) | $0.001 | yes | yes | Hash / HMAC generator |
| POST | [/code/semver](https://mpp-utils.fmf-x402.workers.dev/code/semver) | $0.001 | yes | yes | Semver parse / compare / range check |
| POST | [/code/url](https://mpp-utils.fmf-x402.workers.dev/code/url) | $0.001 | yes | yes | URL parser + registrable domain (Public Suffix List) |
| POST | [/text/similarity](https://mpp-utils.fmf-x402.workers.dev/text/similarity) | $0.001 | yes | yes | String similarity (Levenshtein, Jaro-Winkler, Soundex) |
| POST | [/text/slug](https://mpp-utils.fmf-x402.workers.dev/text/slug) | $0.001 | yes | yes | URL slug generator (with transliteration) |
| POST | [/geo/distance](https://mpp-utils.fmf-x402.workers.dev/geo/distance) | $0.001 | yes | yes | Geodesic distance, bearing, midpoint + geohash |
| POST | [/time/cron](https://mpp-utils.fmf-x402.workers.dev/time/cron) | $0.001 | yes | yes | Cron expression: next/previous run times |
| POST | [/time/rrule](https://mpp-utils.fmf-x402.workers.dev/time/rrule) | $0.001 | yes | yes | RFC 5545 RRULE expander |
| POST | [/time/business-days](https://mpp-utils.fmf-x402.workers.dev/time/business-days) | $0.001 | yes | yes | Business days: add or count |
| POST | [/time/convert](https://mpp-utils.fmf-x402.workers.dev/time/convert) | $0.001 | yes | yes | Time zone converter |
| POST | [/id/uuid](https://mpp-utils.fmf-x402.workers.dev/id/uuid) | $0.001 | yes | yes | UUID v4/v7 and ULID generator + decoder |
| POST | [/data/csv-to-json](https://mpp-utils.fmf-x402.workers.dev/data/csv-to-json) | $0.001 | yes | yes | CSV -> JSON |
| POST | [/data/json-to-csv](https://mpp-utils.fmf-x402.workers.dev/data/json-to-csv) | $0.001 | yes | yes | JSON -> CSV |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-utils.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-utils.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-utils.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-utils.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-utils.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-utils.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-utils)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-utils) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/f9f22a479ca9182ecfb6a405b99319515b75d716c65a2f92dffbb7600be0eb2d) — recorded live in FMF distribution ledger
- [Saylor Agent Bazaar](https://mpp-utils.fmf-x402.workers.dev/.well-known/x402.json) — recorded live in FMF distribution ledger
- [x402dash](https://mpp-utils.fmf-x402.workers.dev/id/iban) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-utils?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-utils.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-utils.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
