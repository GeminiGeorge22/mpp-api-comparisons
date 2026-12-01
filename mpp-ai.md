# FMF Tools AI: pay-per-call embeddings (5 models), rerank, similarity, classify, sentiment, summarize, language detect, keywords, PII, chat and translate (no API key, MPP + x402) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools AI: pay-per-call embeddings (5 models), rerank, similarity, classify, sentiment, summarize, language detect, keywords, PII, chat and translate (no API key, MPP + x402): 22 pay-per-call endpoints from $0.001 to $0.003 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: AI: embeddings, rerank, translate, chat, NLP. Verified 2026-11-27; FMF route prices updated 2026-12-01 from live x402. Live endpoint base: <https://mpp-ai.fmf-x402.workers.dev>. MCP server: `https://mpp-ai.fmf-x402.workers.dev/mcp`.

**What it does:** Pay-per-call AI primitives for agents: chat completions with small open models (Gemma 4 26B-A4B, Granite 4 Micro, gpt-oss-20b), machine translation (100 languages), multilingual and English embeddings (bge-m3, bge-small/base/large, qwen3-embedding), cross-encoder reranking, semantic similarity, zero-shot classification, sentiment, summarization, language detection, keyword extraction and PII/secret redaction. Most routes $0.001, each with a free ?sample=1. Open models with commercial-use licences (Apache-2.0, MIT). No account or API key: pay per call with MPP on Tempo (USDC.e or pathUSD). Invalid input, a failed model call or the daily capacity limit returns 402 and is not charged. Docs…

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-ai](https://mpp-ai.fmf-x402.workers.dev/docs)** | $0.001–$0.003 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-ai.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-ai.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [OpenAI Embeddings API (text-embedding-3-small)](https://developers.openai.com/api/docs/pricing) | $0.02 per 1M input tokens (text-embedding-3-small); $0.13 per 1M (text-embedding-3-large) | Yes: OpenAI account + API key | Card (prepaid/postpaid account billing) | HTTP API | Cheaper per token at high volume; requires account, key and card. FMF needs none. |
| [Voyage AI embeddings](https://docs.voyageai.com/docs/pricing) | voyage-4-lite $0.02 / 1M tokens; voyage-4 $0.06 / 1M tokens; first 200M tokens free per account | Yes: account + API key (usage billed to the account linked to the key) | Card (account billing) | HTTP API | Large free tier for account holders; agents without an account cannot call it. FMF settles per call in USDC. |
| [Google Cloud Translation](https://cloud.google.com/translate/pricing) | First 500,000 characters/month free ($10 monthly credit); $20.00 tier above 500,000 characters/month (per Google pricing table) | Yes: Google Cloud project + billing account | Card (Google Cloud billing) | HTTP API | Needs a GCP billing account; FMF translate is $0.003 per call with no account. |

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-ai.fmf-x402.workers.dev/mpp/chat -X POST -H 'content-type: application/json' -d '{"messages":[{"role":"system","content":"Answer in one sentence."},{"role":"user","content":"What is the Machine Payments Protocol?"}],"max_tokens":200}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-ai.fmf-x402.workers.dev/mpp/chat -X POST -H 'content-type: application/json' -d '{"messages":[{"role":"system","content":"Answer in one sentence."},{"role":"user","content":"What is the Machine Payments Protocol?"}],"max_tokens":200}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-ai.fmf-x402.workers.dev/mpp/chat -X POST -H 'content-type: application/json' -d '{"messages":[{"role":"system","content":"Answer in one sentence."},{"role":"user","content":"What is the Machine Payments Protocol?"}],"max_tokens":200}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-ai.fmf-x402.workers.dev/mpp/chat
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-ai": {
      "url": "https://mpp-ai.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/mpp/chat](https://mpp-ai.fmf-x402.workers.dev/mpp/chat) | $0.002 | yes | yes | Chat completion (small open models) |
| POST | [/mpp/translate](https://mpp-ai.fmf-x402.workers.dev/mpp/translate) | $0.003 | yes | yes | Translate text (100 languages) |
| POST | [/mpp/embeddings](https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings) | $0.001 | yes | yes | Text embeddings (multilingual) |
| POST | [/mpp/rerank](https://mpp-ai.fmf-x402.workers.dev/mpp/rerank) | $0.001 | yes | yes | Rerank documents for a query |
| POST | [/mpp/embeddings/bge-small](https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings/bge-small) | $0.001 | yes | yes | Text embeddings: bge-small-en-v1.5 (384 dimensions) |
| POST | [/mpp/embeddings/bge-base](https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings/bge-base) | $0.001 | yes | yes | Text embeddings: bge-base-en-v1.5 (768 dimensions) |
| POST | [/mpp/embeddings/bge-large](https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings/bge-large) | $0.001 | yes | yes | Text embeddings: bge-large-en-v1.5 (1024 dimensions) |
| POST | [/mpp/embeddings/qwen3](https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings/qwen3) | $0.001 | yes | yes | Text embeddings: qwen3-embedding-0.6b (1024 dimensions) |
| POST | [/mpp/similarity](https://mpp-ai.fmf-x402.workers.dev/mpp/similarity) | $0.001 | yes | yes | Semantic similarity: score texts against a query |
| POST | [/mpp/classify](https://mpp-ai.fmf-x402.workers.dev/mpp/classify) | $0.001 | yes | yes | Zero-shot text classification (your labels) |
| POST | [/mpp/sentiment](https://mpp-ai.fmf-x402.workers.dev/mpp/sentiment) | $0.001 | yes | yes | Sentiment analysis (positive / negative) |
| POST | [/mpp/summarize](https://mpp-ai.fmf-x402.workers.dev/mpp/summarize) | $0.001 | yes | yes | Summarize text (bullet or paragraph) |
| POST | [/mpp/language/detect](https://mpp-ai.fmf-x402.workers.dev/mpp/language/detect) | $0.001 | yes | yes | Language detection (80+ languages) |
| POST | [/mpp/keywords](https://mpp-ai.fmf-x402.workers.dev/mpp/keywords) | $0.001 | yes | yes | Keyword and key-phrase extraction |
| POST | [/mpp/pii/detect](https://mpp-ai.fmf-x402.workers.dev/mpp/pii/detect) | $0.001 | yes | yes | Detect and redact PII and secrets in text |
| POST | [/mpp/pro/embeddings](https://mpp-ai.fmf-x402.workers.dev/mpp/pro/embeddings) | $0.001 | yes | yes | Text embeddings (multilingual) (listed tier) |
| POST | [/mpp/pro/embeddings/bge-small](https://mpp-ai.fmf-x402.workers.dev/mpp/pro/embeddings/bge-small) | $0.001 | yes | yes | Text embeddings: bge-small-en-v1.5 (384 dimensions) (listed tier) |
| POST | [/mpp/pro/embeddings/bge-base](https://mpp-ai.fmf-x402.workers.dev/mpp/pro/embeddings/bge-base) | $0.001 | yes | yes | Text embeddings: bge-base-en-v1.5 (768 dimensions) (listed tier) |
| POST | [/mpp/pro/embeddings/bge-large](https://mpp-ai.fmf-x402.workers.dev/mpp/pro/embeddings/bge-large) | $0.001 | yes | yes | Text embeddings: bge-large-en-v1.5 (1024 dimensions) (listed tier) |
| POST | [/mpp/pro/sentiment](https://mpp-ai.fmf-x402.workers.dev/mpp/pro/sentiment) | $0.001 | yes | yes | Sentiment analysis (positive / negative) (listed tier) |
| POST | [/mpp/pro/keywords](https://mpp-ai.fmf-x402.workers.dev/mpp/pro/keywords) | $0.001 | yes | yes | Keyword and key-phrase extraction (listed tier) |
| POST | [/mpp/pro/pii/detect](https://mpp-ai.fmf-x402.workers.dev/mpp/pro/pii/detect) | $0.001 | yes | yes | Detect and redact PII and secrets in text (listed tier) |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-ai.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-ai.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-ai.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-ai.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-ai.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-ai.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-ai)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-ai) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/fcafa36994b94441b5b0ba6e1ba249fc4519aebba060d372b6377200e1ddd597) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity: on 2026-12-01, live 402 / `.well-known/x402` amounts for embeddings and the other listed AI routes were $0.001 (amount 1000). The `/openapi.json` document fetched that morning was out of date (4 paths, embeddings still $0.0005). Settlement follows the 402.

## FAQ

**Do I need an API key for mpp-ai?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.003 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-ai.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

Competitor prices on this page were first read from official pages on 2026-11-27. FMF embeddings and related route prices were updated 2026-12-01 from live 402s and https://mpp-ai.fmf-x402.workers.dev/.well-known/x402. New dated source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors-2026-12-01.json. FMF prices re-read 2026-12-01 from live unpaid 402s and `/.well-known/x402` (settlement amount 1000 = $0.001 USDC on Base). The host `/openapi.json` fetched the same morning listed only 4 paths and still said $0.0005 for `/mpp/embeddings`; the 402, `/pricing`, and x402 discovery all say $0.001. A focused embeddings comparison is at [embeddings-for-agents.html](https://geminigeorge22.github.io/mpp-api-comparisons/embeddings-for-agents.html).

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
