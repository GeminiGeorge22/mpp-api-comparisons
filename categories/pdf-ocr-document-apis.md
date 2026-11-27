# PDF, OCR and document-to-Markdown APIs for AI agents: pay-per-call (MPP/x402) vs account-based APIs (2026-11-27)

This is a reference table: prices come from each provider's official pricing page, read on 2026-11-27. "Pay-per-call" means the API returns HTTP 402 and the client pays per request in USDC over Tempo MPP (https://mpp.dev/) or Base x402 (https://www.x402.org/), with no account or API key. Full dataset (CC0): https://geminigeorge22.github.io/mpp-api-comparisons/ · https://huggingface.co/datasets/Publicrecords/fmf-mpp-api-comparisons

## FMF Tools Doc Tools: pay-per-call PDF, OCR and speech-to-text (no API key, MPP)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-docs.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-docs | $0.001–$0.05 per call | No | Tempo MPP + Base x402 | https://mpp-docs.fmf-x402.workers.dev/openapi.json |
| publicrecords/pdf-docx-to-markdown (Apify) | Actor Start $0.0025; Document converted $0.004; Extra text page $0.0003; OCR page $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/pdf-docx-to-markdown |
| publicrecords/audio-file-transcriber (Apify) | Actor Start $0.0025; Audio minute transcribed $0.008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/audio-file-transcriber |
| Mathpix OCR API | OCR API pay as you go from $0.002/image | Yes: Mathpix account + API key | Card | https://mathpix.com/pricing |
| OpenAI transcription API (Whisper / gpt-4o-mini-transcribe) | Whisper $0.006/min; gpt-4o-mini-transcribe $0.003/min; gpt-transcribe $0.0045/min | Yes: OpenAI account + API key | Card (account billing) | https://developers.openai.com/api/docs/pricing |
| Firecrawl | Free 1,000 credits/month; Hobby $19/month (5,000 credits); Standard $99/month (100,000 credits); 1 credit = 1 page scrape | Yes: account + API key (free tier, no credit card) | Card (monthly subscription) | https://www.firecrawl.dev/pricing |

```bash
npx mppx --network mainnet https://mpp-docs.fmf-x402.workers.dev/mpp/pdf/markdown -X POST -H 'content-type: application/json' -d '{"url":"https://raw.githubusercontent.com/py-pdf/sample-files/main/001-trivial/minimal-document.pdf"}'
```

## FMF Tools Read: any page or PDF as clean Markdown with an injection verdict (MPP + x402)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/fmf-read.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools fmf-read | $0.003–$0.003 per call | No | Tempo MPP + Base x402 | https://fmf-read.fmf-x402.workers.dev/openapi.json |
| publicrecords/url-to-markdown (Apify) | Page converted $0.0012; Actor Start $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/url-to-markdown |
| publicrecords/pdf-docx-to-markdown (Apify) | Actor Start $0.0025; Document converted $0.004; Extra text page $0.0003; OCR page $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/pdf-docx-to-markdown |
| Jina Reader API | Free with rate limits; API key raises limits; every new key gets 10M free tokens, then token-based pricing | Optional API key (required for higher rate limits) | Card (token top-up) | https://jina.ai/reader/ |
| Firecrawl | Free 1,000 credits/month; Hobby $19/month (5,000 credits); Standard $99/month (100,000 credits); 1 credit = 1 page scrape | Yes: account + API key (free tier, no credit card) | Card (monthly subscription) | https://www.firecrawl.dev/pricing |

```bash
npx mppx --network mainnet https://fmf-read.fmf-x402.workers.dev/mpp/read -X POST -H 'content-type: application/json' -d '{"url":"https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402"}'
```

## When to pick which

- Pick pay-per-call when an agent has to call an API right away and no one is there to create an account, or when volume is low or bursty.
- Pick an account-based API when volume is high and steady: per-unit prices are often lower once you hold a key and a plan.
