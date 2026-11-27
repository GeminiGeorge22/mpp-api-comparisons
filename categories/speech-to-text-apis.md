# Speech-to-text APIs for AI agents: pay-per-call (MPP/x402) vs account-based APIs (2026-11-27)

This is a reference table: prices come from each provider's official pricing page, read on 2026-11-27. "Pay-per-call" means the API returns HTTP 402 and the client pays per request in USDC over Tempo MPP (https://mpp.dev/) or Base x402 (https://www.x402.org/), with no account or API key. Full dataset (CC0): https://geminigeorge22.github.io/mpp-api-comparisons/ · https://huggingface.co/datasets/Publicrecords/fmf-mpp-api-comparisons

## FMF Tools STT: Deepgram-compatible speech-to-text at $0.008 (no API key, MPP)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-stt.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-stt | $0.008–$0.008 per call | No | Tempo MPP + Base x402 | https://mpp-stt.fmf-x402.workers.dev/openapi.json |
| publicrecords/audio-file-transcriber (Apify) | Actor Start $0.0025; Audio minute transcribed $0.008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/audio-file-transcriber |
| Deepgram Speech-to-Text | Nova-3 Monolingual $0.0048/min pay-as-you-go (pre-recorded); free $200 credit on signup | Yes: Deepgram account + API key | Card (account billing) | https://deepgram.com/pricing |
| OpenAI transcription API (Whisper / gpt-4o-mini-transcribe) | Whisper $0.006/min; gpt-4o-mini-transcribe $0.003/min; gpt-transcribe $0.0045/min | Yes: OpenAI account + API key | Card (account billing) | https://developers.openai.com/api/docs/pricing |
| AssemblyAI | Universal-2 $0.15/hr; AssemblyAI-STT-3.7 $0.21/hr (pay as you go) | Yes: account (no credit card required to start) | Card (account billing) | https://www.assemblyai.com/pricing |

```bash
npx mppx --network mainnet https://mpp-stt.fmf-x402.workers.dev/deepgram/transcribe -X POST -H 'content-type: application/json' -d '{"url":"https://github.com/openai/whisper/raw/main/tests/jfk.flac","smart_format":true}'
```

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

## When to pick which

- Pick pay-per-call when an agent has to call an API right away and no one is there to create an account, or when volume is low or bursty.
- Pick an account-based API when volume is high and steady: per-unit prices are often lower once you hold a key and a plan.
