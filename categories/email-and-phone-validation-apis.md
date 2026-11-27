# Email verification and phone validation APIs for AI agents: pay-per-call (MPP/x402) vs account-based APIs (2026-11-27)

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

## Business Docs & Data (MPP + x402): invoice/receipt PDFs with crypto QR, payment URIs, phone validation, barcodes - from $0.001

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-biz.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-biz | $0.001–$0.01 per call | No | Tempo MPP + Base x402 | https://mpp-biz.fmf-x402.workers.dev/openapi.json |
| publicrecords/phone-number-validator (Apify) | Actor Start $0.001; Invoice or receipt PDF $0.01; Phone number parsed $0.001; Barcode SVG $0.002; Payment URI $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers) | Apify account + token | Apify billing | https://apify.com/publicrecords/phone-number-validator |
| numverify (apilayer) | Free plan 100 requests/month; Standard plan $479.88 billed annually | Yes: account + API key | Card (subscription) | https://numverify.com/product |
| Twilio Lookup | Formatting and validation free; caller name $0.01/request; identity match $0.1/request | Yes: Twilio account | Card (account billing) | https://www.twilio.com/en-us/user-authentication-identity/pricing/lookup |
| Abstract Phone Validation API | Free API key to start (no credit card required); paid tiers listed on site | Yes: API key | Card (subscription) | https://www.abstractapi.com/api/phone-validation-api |

```bash
npx mppx --network mainnet https://mpp-biz.fmf-x402.workers.dev/invoice/pdf -X POST -H 'content-type: application/json' -d '{"number":"INV-1042","date":"2026-11-24","due_date":"2026-12-08","currency":"USDC","seller":{"name":"Acme Labs","email":"billing@acme.example"},"buyer":{"name":"Client Co"},"items":[{"description":"Smart contract audit","quantity":1,"unit_price":2500},{"description":"Gas reimbursement","quantity":3,"unit_price":12.5}],"tax_rate":13,"tax_label":"HST 13%","crypto":{"network":"base","token":"USDC","address":"0xB2070a4A874E7141E551890a3642bF7B24a1a148"}}'
```

## When to pick which

- Pick pay-per-call when an agent has to call an API right away and no one is there to create an account, or when volume is low or bursty.
- Pick an account-based API when volume is high and steady: per-unit prices are often lower once you hold a key and a plan.
