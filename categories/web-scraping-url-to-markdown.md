# Web scraping and URL-to-Markdown APIs for AI agents: pay-per-call (MPP/x402) vs account-based APIs (2026-11-27)

This is a reference table: prices come from each provider's official pricing page, read on 2026-11-27. "Pay-per-call" means the API returns HTTP 402 and the client pays per request in USDC over Tempo MPP (https://mpp.dev/) or Base x402 (https://www.x402.org/), with no account or API key. Full dataset (CC0): https://geminigeorge22.github.io/mpp-api-comparisons/ · https://huggingface.co/datasets/Publicrecords/fmf-mpp-api-comparisons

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

## FMF Tools Web & Data: scrape, SEC, weather, FX, daily facts and HQ packs (no API key, MPP)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-agent-data.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-agent-data | $0.001–$0.02 per call | No | Tempo MPP + Base x402 | https://mpp-agent-data.fmf-x402.workers.dev/openapi.json |
| publicrecords/url-to-markdown (Apify) | Page converted $0.0012; Actor Start $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/url-to-markdown |
| publicrecords/wikipedia-search (Apify) | Actor Start $0.001; Wikipedia, FX or Treasury row $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/wikipedia-search |
| Firecrawl | Free 1,000 credits/month; Hobby $19/month (5,000 credits); Standard $99/month (100,000 credits); 1 credit = 1 page scrape | Yes: account + API key (free tier, no credit card) | Card (monthly subscription) | https://www.firecrawl.dev/pricing |
| Jina Reader API | Free with rate limits; API key raises limits; every new key gets 10M free tokens, then token-based pricing | Optional API key (required for higher rate limits) | Card (token top-up) | https://jina.ai/reader/ |
| OpenWeather API | First 1,000 API calls per day free; paid plans for more | Yes: account + API key | Card (subscription) | https://openweathermap.org/price |
| ExchangeRate-API | Free plan (no credit card); Pro $10/month | Yes: account + API key | Card (subscription) | https://www.exchangerate-api.com/ |

```bash
npx mppx --network mainnet https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/scrape -X POST -H 'content-type: application/json' -d '{"url":"https://example.com"}'
```

## FMF Tools Browser: pay-per-call screenshots, JS render and PDF (no API key, MPP)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-browser.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-browser | $0.004–$0.006 per call | No | Tempo MPP + Base x402 | https://mpp-browser.fmf-x402.workers.dev/openapi.json |
| publicrecords/js-page-to-markdown (Apify) | Actor Start $0.002; Page rendered $0.0015; Screenshot $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/js-page-to-markdown |
| ScreenshotOne | 100 free screenshots; Basic $17/month (2,000 screenshots, $0.009 per extra) | Yes: account (no credit card for free tier) | Card (monthly subscription) | https://screenshotone.com/pricing/ |
| Browserless | Plans include 20k units/month with $0.0020 per unit overages (lower overage on larger plans) | Yes: account + API token | Card (subscription) | https://www.browserless.io/pricing |

```bash
npx mppx --network mainnet https://mpp-browser.fmf-x402.workers.dev/mpp/browser/screenshot -X POST -H 'content-type: application/json' -d '{"url":"https://mpp.dev","width":1280,"height":800,"format":"png"}'
```

## When to pick which

- Pick pay-per-call when an agent has to call an API right away and no one is there to create an account, or when volume is low or bursty.
- Pick an account-based API when volume is high and steady: per-unit prices are often lower once you hold a key and a plan.
