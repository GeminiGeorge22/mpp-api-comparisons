# Research paper, FDA and clinical-trial APIs for AI agents: pay-per-call (MPP/x402) vs account-based APIs (2026-11-27)

This is a reference table: prices come from each provider's official pricing page, read on 2026-11-27. "Pay-per-call" means the API returns HTTP 402 and the client pays per request in USDC over Tempo MPP (https://mpp.dev/) or Base x402 (https://www.x402.org/), with no account or API key. Full dataset (CC0): https://geminigeorge22.github.io/mpp-api-comparisons/ · https://huggingface.co/datasets/Publicrecords/fmf-mpp-api-comparisons

## FMF Tools Research: pay-per-call papers, FDA labels, trials and LEI (no API key, MPP)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-research.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-research | $0.001–$0.003 per call | No | Tempo MPP + Base x402 | https://mpp-research.fmf-x402.workers.dev/openapi.json |
| publicrecords/crossref-papers-doi-lookup (Apify) | Actor Start $0.001; Paper returned $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/crossref-papers-doi-lookup |
| Crossref REST API | Free; "polite pool" by adding mailto= to requests | No (email recommended for polite pool) | Free | https://www.crossref.org/documentation/retrieve-metadata/rest-api/ |
| Semantic Scholar API | Free; unauthenticated traffic shares 1,000 req/sec across all users; API key intro limit 1 RPS | Optional API key (emailed on request) | Free | https://www.semanticscholar.org/product/api |
| openFDA | Free; no key: 240 req/min and 1,000 req/day per IP; free key: 120,000 req/day | Free API key for higher limits | Free | https://open.fda.gov/apis/authentication/ |

```bash
npx mppx --network mainnet https://mpp-research.fmf-x402.workers.dev/mpp/papers/search -X POST -H 'content-type: application/json' -d '{"query":"large language model agents tool use","rows":5,"from_year":2024,"sort":"relevance"}'
```

## When to pick which

- Pick pay-per-call when an agent has to call an API right away and no one is there to create an account, or when volume is low or bursty.
- Pick an account-based API when volume is high and steady: per-unit prices are often lower once you hold a key and a plan.
