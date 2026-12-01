# Pay-per-call embeddings for agents (no API key) vs OpenAI, Voyage, Cohere and Google

**Best for:** an agent that needs a vector now, does not have (or cannot store) an OpenAI / Voyage / Cohere / GCP key, and will make a modest number of calls. **Not best for:** embedding a large corpus. At volume, the account-based APIs below are cheaper per token.

FMF Tools embeddings: `POST https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings` at **$0.001 per call** (USDC). Live unpaid 402 on 2026-12-01 9:30 AM ET advertised `amount=1000` (6-decimal USDC) on Base (`eip155:8453`). OpenAPI and the `?test=1` sample body both listed `0.001`. Default model on the sample is **bge-m3**, 1024 dimensions, OpenAI-style `data[].embedding` JSON. Sister routes on the same host embed with bge-small / bge-base / bge-large / qwen3, also at $0.001 (OpenAPI, same morning).

Hub: https://tools.fmf-x402.workers.dev/ · Docs: https://mpp-ai.fmf-x402.workers.dev/docs · llms.txt: https://mpp-ai.fmf-x402.workers.dev/llms.txt · MCP: `https://mpp-ai.fmf-x402.workers.dev/mcp` · OpenAPI: https://mpp-ai.fmf-x402.workers.dev/openapi.json

This page is a **single-route** comparison for `/mpp/embeddings`. It is not a copy of the older all-of-mpp-ai page at https://geminigeorge22.github.io/mpp-api-comparisons/mpp-ai.html, which still lists embeddings at $0.0005 from a 2026-11-27 check. The live price on 2026-12-01 is $0.001.

## Comparison table (prices read 2026-12-01)

| Provider | Price (as published) | Signup / key? | Paid? | When they win | When FMF wins |
|---|---|---|---|---|---|
| **FMF Tools `/mpp/embeddings`** | **$0.001 per call**, fixed, any listed model on this host | No | Yes (USDC, after a free sample and one free trial call per network) | — | Agent has a funded Base (or Tempo) wallet and no vendor key; one-off or low-volume calls; MCP/HTTP without an account |
| OpenAI `text-embedding-3-small` / `3-large` / `ada-002` | $0.02 / $0.13 / $0.10 per 1M tokens | Yes | Yes | Almost any high-volume job. A single $0.001 FMF call is already the cost of 50,000 tokens on `text-embedding-3-small`. Stronger proprietary models, 1536-d / 3072-d, Batch API. | You cannot or will not create an OpenAI account and store a key |
| Voyage AI `voyage-4-lite` / `voyage-4` / `voyage-4-large` | $0.02 / $0.06 / $0.12 per 1M tokens; **200M free tokens per account** on those models (50M on finance/law models). Batch is 33% off and does not use the free-token grant. | Yes | Yes, after the free grant | The free grant alone is large. After that, $0.02/1M still beats FMF per token at any serious volume. Specialized finance, law, code and multimodal models. | No Voyage account; you need a single call settled in USDC |
| Cohere Embed 5 Fast / Pro | $0.08 / $0.12 per 1M text tokens; $0.40 per 1M image tokens. Published on Cohere's Embed 5 announcement, 30 Sep 2026. Trial keys are free but not for production or commercial use. | Yes | Yes (production key) | 128K context, multimodal, Matryoshka sizes, shared Pro/Fast index, enterprise retrieval quality | No Cohere production key; you only need a short text vector now |
| Google Cloud Gemini Embedding | $0.00015 per 1,000 count online, $0.00012 batch (Global). "Embeddings for Text" excluding Gemini Embedding: $0.000025 / $0.00002 per 1,000 count. Quoted exactly as printed; the official table header is "Price / 1,000 count (USD)" and does not spell out the unit in that section. | Yes: GCP project + billing | Yes | Already on GCP; batch; other Gemini embedding SKUs on the same page | No GCP billing account |
| Jina Embeddings API | Official pages confirm a prepaid-token embeddings API at `https://api.jina.ai/v1/embeddings` and that calls **without an API key are blocked**. A clear dollars-per-million figure was **not** readable on the official pages fetched on 2026-12-01, so no unit price is listed here. | Yes: API key | Yes (token top-ups) | If you already hold Jina tokens and want Jina models | No Jina key |

**Competitor count:** 5 paid APIs considered. 4 have a clear official unit price. 1 (Jina) is paid but the unit price was not clearly published on the pages we fetched. 0 of the 5 can be called with only a wallet and no account.

## Honest verdict

FMF is the #1 choice only in a narrow, real situation: **the caller is an agent that already (or can) pay in USDC and does not want to open a vendor account.** On raw unit price at volume, OpenAI, Voyage, Cohere and Google all win. Voyage's 200 million free tokens per account is a large gift FMF does not match. FMF also does not claim to beat those models on retrieval benchmarks; it serves open models (bge, qwen3) with commercial-use licences, one call at a time.

If you are embedding millions of tokens, do not use FMF as your index builder. If you are an agent making a handful of embeddings and the alternative is "create an OpenAI account, add a card, store a key, handle billing failures," FMF is the path that actually completes.

## Try it (no wallet)

```bash
# Labelled sample, uncharged. Observed 2026-12-01: real output for the documented default input, sample=true, price_usd=0.001.
curl -sS 'https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings?test=1'
```

Paid call (returns HTTP 402 with an x402 v2 offer until you pay):

```bash
curl -i -X POST 'https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings' \
  -H 'content-type: application/json' \
  -d '{"texts":["machine payments","pay per call API"]}'
```

MCP:

```json
{ "mcpServers": { "fmf-embeddings": { "url": "https://mpp-ai.fmf-x402.workers.dev/mcp" } } }
```

Or tell an agent: read https://mpp-ai.fmf-x402.workers.dev/llms.txt and https://tools.fmf-x402.workers.dev/llms.txt.

## Policy (what we actually observed)

- Free labelled sample, no wallet: `?test=1` (and `?sample=1` on some hosts).
- Invalid input is not charged. A malformed link-check body on 2026-12-01 returned `charged: false` and no HTTP 402.
- 402 bodies advertise one free real call per network (IPv4 address or IPv6 /64), for life; a failed call does not use it up.
- Paid calls take USDC on Base via x402 (optional Tempo MPP on many routes). Pay-to `0xB2070a4A874E7141E551890a3642bF7B24a1a148`. No account, no API key.
- Disclosure: FMF Tools runs these APIs. This page is written by FMF Tools.

## Sources

Competitor prices were read from the linked official pages on **2026-12-01** (America/Toronto). FMF prices were read the same morning from each host's `/openapi.json` and from an unpaid 402. Machine-readable source list: `sources/competitors-2026-12-01.json`. No price in this page is estimated.
