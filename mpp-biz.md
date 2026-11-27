# Business Docs & Data (MPP + x402): invoice/receipt PDFs with crypto QR, payment URIs, phone validation, barcodes - from $0.001 vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** Business Docs & Data (MPP + x402): invoice/receipt PDFs with crypto QR, payment URIs, phone validation, barcodes - from $0.001: 6 pay-per-call endpoints from $0.001 to $0.01 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Business docs: invoice/receipt PDF, phone validation, barcodes, crypto pay URIs. Verified 2026-11-27. Live endpoint base: <https://mpp-biz.fmf-x402.workers.dev>. MCP server: `https://mpp-biz.fmf-x402.workers.dev/mcp`.

**What it does:** Card-only SaaS jobs, pay-per-call in stablecoins: invoice and receipt PDFs from JSON with a pay-in-crypto QR (EIP-681 USDC on Base/Ethereum/L2s, Solana Pay, bitcoin:) at $0.01; wallet payment-request URIs + QR at $0.001; phone-number validation, line type and formatting for 240+ regions (batch 100) at $0.001; barcodes (EAN/UPC, Code 128, GS1-128, DataMatrix, PDF417, QR, Aztec and more) as SVG at $0.002. Pure compute, nothing stored. Pay with MPP on Tempo (USDC.e/pathUSD) or x402 on Base (USDC). Invalid input returns 402 with the reason and is not charged. Docs: https://mpp-biz.fmf-x402.workers.dev/docs — copy-paste examples for the mppx CLI, curl, the TypeScript SDK (mppx) and the Python SDK…

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-biz](https://mpp-biz.fmf-x402.workers.dev/docs)** | $0.001–$0.01 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-biz.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-biz.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [Phone Number Validator: E.164 Format, Country & Line Type](https://apify.com/publicrecords/phone-number-validator) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.001; Invoice or receipt PDF $0.01; Phone number parsed $0.001; Barcode SVG $0.002; Payment URI $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/phone-number-validator) | Use when you already run Apify workflows, datasets and schedules. |
| [numverify (apilayer)](https://numverify.com/product) | Free plan 100 requests/month; Standard plan $479.88 billed annually | Yes: account + API key | Card (subscription) | HTTP API | Annual plans; FMF phone/validate is $0.001 per call, batch of 100. |
| [Twilio Lookup](https://www.twilio.com/en-us/user-authentication-identity/pricing/lookup) | Formatting and validation free; caller name $0.01/request; identity match $0.1/request | Yes: Twilio account | Card (account billing) | HTTP API | Free basic validation but only with a Twilio account; FMF needs none. |
| [Abstract Phone Validation API](https://www.abstractapi.com/api/phone-validation-api) | Free API key to start (no credit card required); paid tiers listed on site | Yes: API key | Card (subscription) | HTTP API | Key required; FMF needs none. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://mpp-biz.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [Phone Number Validator: E.164 Format, Country & Line Type](https://apify.com/publicrecords/phone-number-validator) (`publicrecords/phone-number-validator`) — Apify Store https://apify.com/publicrecords/phone-number-validator · Apify MCP `https://mcp.apify.com?tools=publicrecords/phone-number-validator` (Apify API token). Price: Actor Start $0.001; Invoice or receipt PDF $0.01; Phone number parsed $0.001; Barcode SVG $0.002; Payment URI $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Other FMF services overlapping the same Actor(s):** [mpp-utils](mpp-utils.md)

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-biz.fmf-x402.workers.dev/invoice/pdf -X POST -H 'content-type: application/json' -d '{"number":"INV-1042","date":"2026-11-24","due_date":"2026-12-08","currency":"USDC","seller":{"name":"Acme Labs","email":"billing@acme.example"},"buyer":{"name":"Client Co"},"items":[{"description":"Smart contract audit","quantity":1,"unit_price":2500},{"description":"Gas reimbursement","quantity":3,"unit_price":12.5}],"tax_rate":13,"tax_label":"HST 13%","crypto":{"network":"base","token":"USDC","address":"0xB2070a4A874E7141E551890a3642bF7B24a1a148"}}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-biz.fmf-x402.workers.dev/invoice/pdf -X POST -H 'content-type: application/json' -d '{"number":"INV-1042","date":"2026-11-24","due_date":"2026-12-08","currency":"USDC","seller":{"name":"Acme Labs","email":"billing@acme.example"},"buyer":{"name":"Client Co"},"items":[{"description":"Smart contract audit","quantity":1,"unit_price":2500},{"description":"Gas reimbursement","quantity":3,"unit_price":12.5}],"tax_rate":13,"tax_label":"HST 13%","crypto":{"network":"base","token":"USDC","address":"0xB2070a4A874E7141E551890a3642bF7B24a1a148"}}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-biz.fmf-x402.workers.dev/invoice/pdf -X POST -H 'content-type: application/json' -d '{"number":"INV-1042","date":"2026-11-24","due_date":"2026-12-08","currency":"USDC","seller":{"name":"Acme Labs","email":"billing@acme.example"},"buyer":{"name":"Client Co"},"items":[{"description":"Smart contract audit","quantity":1,"unit_price":2500},{"description":"Gas reimbursement","quantity":3,"unit_price":12.5}],"tax_rate":13,"tax_label":"HST 13%","crypto":{"network":"base","token":"USDC","address":"0xB2070a4A874E7141E551890a3642bF7B24a1a148"}}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-biz.fmf-x402.workers.dev/invoice/pdf
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-biz": {
      "url": "https://mpp-biz.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/invoice/pdf](https://mpp-biz.fmf-x402.workers.dev/invoice/pdf) | $0.01 | yes | yes | Invoice PDF (with pay-in-crypto QR) |
| POST | [/receipt/pdf](https://mpp-biz.fmf-x402.workers.dev/receipt/pdf) | $0.01 | yes | yes | Receipt PDF (PAID stamp, tx hash) |
| POST | [/crypto/pay-uri](https://mpp-biz.fmf-x402.workers.dev/crypto/pay-uri) | $0.001 | yes | yes | Crypto payment request URI + QR (EIP-681, Solana Pay, BIP-21) |
| POST | [/phone/validate](https://mpp-biz.fmf-x402.workers.dev/phone/validate) | $0.001 | yes | yes | Phone number validation & formatting (batch 100) |
| POST | [/phone/extract](https://mpp-biz.fmf-x402.workers.dev/phone/extract) | $0.001 | yes | yes | Find & normalize phone numbers in text |
| POST | [/barcode/svg](https://mpp-biz.fmf-x402.workers.dev/barcode/svg) | $0.002 | yes | yes | Barcode generator (EAN/UPC, Code 128, GS1-128, DataMatrix, PDF417, QR, Aztec...) |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-biz.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-biz.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-biz.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-biz.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-biz.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-biz.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-biz)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-biz) — verified 2026-11-27

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-biz?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.01 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-biz.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-biz.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
