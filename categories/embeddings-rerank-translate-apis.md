# Embeddings, rerank and translation APIs for AI agents: pay-per-call (MPP/x402) vs account-based APIs (2026-11-27)

This is a reference table: prices come from each provider's official pricing page, read on 2026-11-27. "Pay-per-call" means the API returns HTTP 402 and the client pays per request in USDC over Tempo MPP (https://mpp.dev/) or Base x402 (https://www.x402.org/), with no account or API key. Full dataset (CC0): https://geminigeorge22.github.io/mpp-api-comparisons/ · https://huggingface.co/datasets/Publicrecords/fmf-mpp-api-comparisons

## FMF Tools AI: pay-per-call embeddings (5 models), rerank, similarity, classify, sentiment, summarize, language detect, keywords, PII, chat and translate (no API key, MPP + x402)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-ai.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-ai | $0.0005–$0.003 per call | No | Tempo MPP + Base x402 | https://mpp-ai.fmf-x402.workers.dev/openapi.json |
| OpenAI Embeddings API (text-embedding-3-small) | $0.02 per 1M input tokens (text-embedding-3-small); $0.13 per 1M (text-embedding-3-large) | Yes: OpenAI account + API key | Card (prepaid/postpaid account billing) | https://developers.openai.com/api/docs/pricing |
| Voyage AI embeddings | voyage-4-lite $0.02 / 1M tokens; voyage-4 $0.06 / 1M tokens; first 200M tokens free per account | Yes: account + API key (usage billed to the account linked to the key) | Card (account billing) | https://docs.voyageai.com/docs/pricing |
| Google Cloud Translation | First 500,000 characters/month free ($10 monthly credit); $20.00 tier above 500,000 characters/month (per Google pricing table) | Yes: Google Cloud project + billing account | Card (Google Cloud billing) | https://cloud.google.com/translate/pricing |

```bash
npx mppx --network mainnet https://mpp-ai.fmf-x402.workers.dev/mpp/chat -X POST -H 'content-type: application/json' -d '{"messages":[{"role":"system","content":"Answer in one sentence."},{"role":"user","content":"What is the Machine Payments Protocol?"}],"max_tokens":200}'
```

## When to pick which

- Pick pay-per-call when an agent has to call an API right away and no one is there to create an account, or when volume is low or bursty.
- Pick an account-based API when volume is high and steady: per-unit prices are often lower once you hold a key and a plan.
