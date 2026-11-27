# FMF Tools Doc Tools: pay-per-call PDF, OCR and speech-to-text (no API key, MPP) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools Doc Tools: pay-per-call PDF, OCR and speech-to-text (no API key, MPP): 20 pay-per-call endpoints from $0.001 to $0.05 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Documents: PDF, OCR, DOCX, audio to Markdown. Verified 2026-11-27. Live endpoint base: <https://mpp-docs.fmf-x402.workers.dev>. MCP server: `https://mpp-docs.fmf-x402.workers.dev/mcp`.

**What it does:** Pay-per-call document conversion for AI agents: PDF to Markdown/text, PDF info/split/merge, DOCX/XLSX/CSV/HTML conversion, image OCR, Markdown to PDF, speech-to-text, voice memo to document, meeting notes, RAG chunking and JSON Schema validation. No account, no API key: pay per call with MPP on Tempo (USDC.e or pathUSD). Docs: https://mpp-docs.fmf-x402.workers.dev/docs — copy-paste examples for the mppx CLI, curl, the TypeScript SDK (mppx) and the Python SDK (pympp), plus an MCP config. Machine-readable: https://mpp-docs.fmf-x402.workers.dev/llms.txt and https://mpp-docs.fmf-x402.workers.dev/openapi.json. MCP (Streamable HTTP): https://mpp-docs.fmf-x402.workers.dev/mcp. Fleet of sister servi

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-docs](https://mpp-docs.fmf-x402.workers.dev/docs)** | $0.001–$0.05 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-docs.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-docs.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [PDF to Markdown & Text Extractor: OCR, DOCX, RAG Chunks](https://apify.com/publicrecords/pdf-docx-to-markdown) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.0025; Document converted $0.004; Extra text page $0.0003; OCR page $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/pdf-docx-to-markdown) | Use when you already run Apify workflows, datasets and schedules. |
| [Audio Transcriber: Audio to Text, Whisper Speech to Text, SRT](https://apify.com/publicrecords/audio-file-transcriber) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.0025; Audio minute transcribed $0.008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/audio-file-transcriber) | Use when you already run Apify workflows, datasets and schedules. |
| [Mathpix OCR API](https://mathpix.com/pricing) | OCR API pay as you go from $0.002/image | Yes: Mathpix account + API key | Card | HTTP API | Strong math/LaTeX OCR; account required. FMF image OCR is $0.004 per call, no account. |
| [OpenAI transcription API (Whisper / gpt-4o-mini-transcribe)](https://developers.openai.com/api/docs/pricing) | Whisper $0.006/min; gpt-4o-mini-transcribe $0.003/min; gpt-transcribe $0.0045/min | Yes: OpenAI account + API key | Card (account billing) | HTTP API | Per-minute billing behind an account; FMF is a flat per-call price with no account. |
| [Firecrawl](https://www.firecrawl.dev/pricing) | Free 1,000 credits/month; Hobby $19/month (5,000 credits); Standard $99/month (100,000 credits); 1 credit = 1 page scrape | Yes: account + API key (free tier, no credit card) | Card (monthly subscription) | HTTP API + SDKs | Subscription plans; FMF is pay-per-call with no plan or key. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://mpp-docs.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [PDF to Markdown & Text Extractor: OCR, DOCX, RAG Chunks](https://apify.com/publicrecords/pdf-docx-to-markdown) (`publicrecords/pdf-docx-to-markdown`) — Apify Store https://apify.com/publicrecords/pdf-docx-to-markdown · Apify MCP `https://mcp.apify.com?tools=publicrecords/pdf-docx-to-markdown` (Apify API token). Price: Actor Start $0.0025; Document converted $0.004; Extra text page $0.0003; OCR page $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Apify Store / Apify MCP:** [Audio Transcriber: Audio to Text, Whisper Speech to Text, SRT](https://apify.com/publicrecords/audio-file-transcriber) (`publicrecords/audio-file-transcriber`) — Apify Store https://apify.com/publicrecords/audio-file-transcriber · Apify MCP `https://mcp.apify.com?tools=publicrecords/audio-file-transcriber` (Apify API token). Price: Actor Start $0.0025; Audio minute transcribed $0.008 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Other FMF services overlapping the same Actor(s):** [fmf-read](fmf-read.md), [mpp-stt](mpp-stt.md)

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/markdown -X POST -H 'content-type: application/json' -d '{"url":"https://raw.githubusercontent.com/py-pdf/sample-files/main/001-trivial/minimal-document.pdf"}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/markdown -X POST -H 'content-type: application/json' -d '{"url":"https://raw.githubusercontent.com/py-pdf/sample-files/main/001-trivial/minimal-document.pdf"}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/markdown -X POST -H 'content-type: application/json' -d '{"url":"https://raw.githubusercontent.com/py-pdf/sample-files/main/001-trivial/minimal-document.pdf"}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/markdown
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-docs": {
      "url": "https://mpp-docs.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/mpp/pdf/markdown](https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/markdown) | $0.005 | yes | yes | PDF to Markdown |
| POST | [/mpp/pdf/text](https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/text) | $0.003 | yes | yes | PDF to plain text |
| POST | [/mpp/pdf/info](https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/info) | $0.001 | yes | yes | PDF metadata and page count |
| POST | [/mpp/pdf/split](https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/split) | $0.003 | yes | yes | PDF extract pages |
| POST | [/mpp/pdf/merge](https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/merge) | $0.005 | yes | yes | PDF merge |
| POST | [/mpp/doc/markdown](https://mpp-docs.fmf-x402.workers.dev/mpp/doc/markdown) | $0.005 | yes | yes | Any document to Markdown |
| POST | [/mpp/docx/markdown](https://mpp-docs.fmf-x402.workers.dev/mpp/docx/markdown) | $0.003 | yes | yes | DOCX to Markdown |
| POST | [/mpp/html/markdown](https://mpp-docs.fmf-x402.workers.dev/mpp/html/markdown) | $0.003 | yes | yes | URL/HTML to clean Markdown |
| POST | [/mpp/sheet/json](https://mpp-docs.fmf-x402.workers.dev/mpp/sheet/json) | $0.002 | yes | yes | CSV/XLSX to JSON |
| POST | [/mpp/image/ocr](https://mpp-docs.fmf-x402.workers.dev/mpp/image/ocr) | $0.004 | yes | yes | Image OCR |
| POST | [/mpp/markdown/pdf](https://mpp-docs.fmf-x402.workers.dev/mpp/markdown/pdf) | $0.005 | yes | yes | Markdown to PDF |
| POST | [/mpp/audio/transcribe](https://mpp-docs.fmf-x402.workers.dev/mpp/audio/transcribe) | $0.01 | yes | yes | Speech to text |
| POST | [/mpp/audio/memo](https://mpp-docs.fmf-x402.workers.dev/mpp/audio/memo) | $0.02 | yes | yes | Voice memo to Markdown document |
| POST | [/mpp/audio/meeting](https://mpp-docs.fmf-x402.workers.dev/mpp/audio/meeting) | $0.03 | yes | yes | Meeting audio to summary |
| POST | [/mpp/url/metadata](https://mpp-docs.fmf-x402.workers.dev/mpp/url/metadata) | $0.001 | yes | yes | URL metadata / link preview |
| POST | [/mpp/text/chunk](https://mpp-docs.fmf-x402.workers.dev/mpp/text/chunk) | $0.001 | yes | yes | Text chunking for RAG |
| POST | [/mpp/json/validate](https://mpp-docs.fmf-x402.workers.dev/mpp/json/validate) | $0.001 | yes | yes | JSON Schema validate |
| POST | [/mpp/pdf/images](https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/images) | $0.005 | yes | yes | PDF pages to images |
| POST | [/mpp/text/tokens](https://mpp-docs.fmf-x402.workers.dev/mpp/text/tokens) | $0.001 | yes | yes | Exact token count (tiktoken) |
| POST | [/mpp/audio/transcribe-long](https://mpp-docs.fmf-x402.workers.dev/mpp/audio/transcribe-long) | $0.05 | yes | yes | Long audio transcription (up to 30 min) |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-docs.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-docs.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-docs.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-docs.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-docs.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-docs.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-docs)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-docs) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/a51d41e3e6b7e13c023381cc3205bc39c9f86fcaa876b0a537aa376aaa94c08c) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-docs?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.05 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-docs.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-docs.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
