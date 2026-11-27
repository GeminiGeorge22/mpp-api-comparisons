# DNS, RDAP/WHOIS and domain-check APIs for AI agents: pay-per-call (MPP/x402) vs account-based APIs (2026-11-27)

This is a reference table: prices come from each provider's official pricing page, read on 2026-11-27. "Pay-per-call" means the API returns HTTP 402 and the client pays per request in USDC over Tempo MPP (https://mpp.dev/) or Base x402 (https://www.x402.org/), with no account or API key. Full dataset (CC0): https://geminigeorge22.github.io/mpp-api-comparisons/ · https://huggingface.co/datasets/Publicrecords/fmf-mpp-api-comparisons

## FMF Tools Utilities: pay-per-call DNS, RDAP/WHOIS, SSL, IP/ASN, HTTP headers, data diff/convert/validate, geocoding, QR, math and Tempo tools (no API key, MPP + x402)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-tools.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-tools | $0.0005–$0.003 per call | No | Tempo MPP + Base x402 | https://mpp-tools.fmf-x402.workers.dev/openapi.json |
| publicrecords/dns-lookup (Apify) | Actor Start $0.001; Domain looked up $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/dns-lookup |
| publicrecords/email-verifier (Apify) | Email verified $0.0005; Actor Start $0.0005 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/email-verifier |
| publicrecords/tech-stack-detector (Apify) | Actor Start $0.001; Site analyzed $0.0015 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/tech-stack-detector |
| IPinfo | IPinfo Lite $0/month (country-level + ASN); Core $26/month; overages from $0.000342/request | Yes: account + token (Lite: no credit card) | Card (subscription) | https://ipinfo.io/pricing |
| ZeroBounce email validation | Pay as you go from $39 for 2,000 validations (minimum purchase); 100 free monthly verifications with a business domain | Yes: account | Card | https://www.zerobounce.net/email-validation-pricing |
| Wappalyzer | Free account: 50 technology lookups/month; Pro $250/month | Yes: account | Card (subscription) | https://www.wappalyzer.com/pricing/ |
| GeoNames web services | Free service with limits (e.g. 30 km radius / 500 maxRows); premium service for higher limits | Yes: free account (username) required | Free / premium contract | https://www.geonames.org/export/web-services.html |

```bash
npx mppx --network mainnet https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/gas -X POST -H 'content-type: application/json' -d '{}'
```

## FMF Tools Domain & Web Checks: one-call domain health report, RDAP WHOIS, domain age, availability, HTTP status, security headers, SPF/DMARC (no API key, MPP + x402)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-domain.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-domain | $0.001–$0.005 per call | No | Tempo MPP + Base x402 | https://mpp-domain.fmf-x402.workers.dev/openapi.json |
| publicrecords/dns-lookup (Apify) | Actor Start $0.001; Domain looked up $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/dns-lookup |
| publicrecords/email-verifier (Apify) | Email verified $0.0005; Actor Start $0.0005 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/email-verifier |
| publicrecords/tech-stack-detector (Apify) | Actor Start $0.001; Site analyzed $0.0015 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/tech-stack-detector |
| Do it yourself (in-house script or open-source library) | No per-call fee; you write, host and maintain it | N/A | N/A | n/a |

```bash
npx mppx --network mainnet https://mpp-domain.fmf-x402.workers.dev/domain/whois -X POST -H 'content-type: application/json' -d '{"domain":"cloudflare.com"}'
```

## When to pick which

- Pick pay-per-call when an agent has to call an API right away and no one is there to create an account, or when volume is low or bursty.
- Pick an account-based API when volume is high and steady: per-unit prices are often lower once you hold a key and a plan.
