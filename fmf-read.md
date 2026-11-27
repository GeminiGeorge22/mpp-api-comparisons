# FMF Tools Read: any page or PDF as clean Markdown with an injection verdict (MPP + x402) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools Read: any page or PDF as clean Markdown with an injection verdict (MPP + x402): 1 pay-per-call endpoint from $0.003 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Read any URL/PDF as Markdown with injection verdict. Verified 2026-11-27. Live endpoint base: <https://fmf-read.fmf-x402.workers.dev>. MCP server: `https://fmf-read.fmf-x402.workers.dev/mcp`.

**What it does:** One call: give url, pdf_url or html; get clean Markdown, tables as rows, title, final URL, HTTP status, token estimate, and a prompt-injection verdict (safe|suspicious|malicious with spans) covering both visible text and hidden markup. JS-only pages are rendered in headless Chrome automatically (rendered=true). Not charged if the fetch fails or no text comes out. Free sample: ?test=1. Price $0.003 per call.

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — fmf-read](https://fmf-read.fmf-x402.workers.dev/docs)** | $0.003 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://fmf-read.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://fmf-read.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [URL to Markdown: Web Page to LLM-Ready Text](https://apify.com/publicrecords/url-to-markdown) (publicrecords on Apify — same publisher, second avenue) | Page converted $0.0012; Actor Start $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/url-to-markdown) | Use when you already run Apify workflows, datasets and schedules. |
| [PDF to Markdown & Text Extractor: OCR, DOCX, RAG Chunks](https://apify.com/publicrecords/pdf-docx-to-markdown) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.0025; Document converted $0.004; Extra text page $0.0003; OCR page $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/pdf-docx-to-markdown) | Use when you already run Apify workflows, datasets and schedules. |
| [Jina Reader API](https://jina.ai/reader/) | Free with rate limits; API key raises limits; every new key gets 10M free tokens, then token-based pricing | Optional API key (required for higher rate limits) | Card (token top-up) | HTTP API | Free tier is rate-limited per IP; FMF has no key and pays per call so limits do not depend on an account. |
| [Firecrawl](https://www.firecrawl.dev/pricing) | Free 1,000 credits/month; Hobby $19/month (5,000 credits); Standard $99/month (100,000 credits); 1 credit = 1 page scrape | Yes: account + API key (free tier, no credit card) | Card (monthly subscription) | HTTP API + SDKs | Subscription plans; FMF is pay-per-call with no plan or key. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://fmf-read.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [URL to Markdown: Web Page to LLM-Ready Text](https://apify.com/publicrecords/url-to-markdown) (`publicrecords/url-to-markdown`) — Apify Store https://apify.com/publicrecords/url-to-markdown · Apify MCP `https://mcp.apify.com?tools=publicrecords/url-to-markdown` (Apify API token). Price: Page converted $0.0012; Actor Start $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Apify Store / Apify MCP:** [PDF to Markdown & Text Extractor: OCR, DOCX, RAG Chunks](https://apify.com/publicrecords/pdf-docx-to-markdown) (`publicrecords/pdf-docx-to-markdown`) — Apify Store https://apify.com/publicrecords/pdf-docx-to-markdown · Apify MCP `https://mcp.apify.com?tools=publicrecords/pdf-docx-to-markdown` (Apify API token). Price: Actor Start $0.0025; Document converted $0.004; Extra text page $0.0003; OCR page $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Other FMF services overlapping the same Actor(s):** [mpp-agent-data](mpp-agent-data.md), [mpp-docs](mpp-docs.md)

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://fmf-read.fmf-x402.workers.dev/mpp/read -X POST -H 'content-type: application/json' -d '{"url":"https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402"}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://fmf-read.fmf-x402.workers.dev/mpp/read -X POST -H 'content-type: application/json' -d '{"url":"https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402"}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://fmf-read.fmf-x402.workers.dev/mpp/read -X POST -H 'content-type: application/json' -d '{"url":"https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402"}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://fmf-read.fmf-x402.workers.dev/mpp/read
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "fmf-read": {
      "url": "https://fmf-read.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/mpp/read](https://fmf-read.fmf-x402.workers.dev/mpp/read) | $0.003 | yes | yes | Read a page, PDF or HTML as clean Markdown you can trust |

## Machine-readable discovery

- OpenAPI 3.1: <https://fmf-read.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://fmf-read.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://fmf-read.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://fmf-read.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://fmf-read.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://fmf-read.fmf-x402.workers.dev/mcp>

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for fmf-read?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.003 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://fmf-read.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://fmf-read.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
