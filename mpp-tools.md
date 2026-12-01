# FMF Tools Utilities: pay-per-call DNS, RDAP/WHOIS, SSL, IP/ASN, HTTP headers, data diff/convert/validate, geocoding, QR, math and Tempo tools (no API key, MPP + x402) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools Utilities: pay-per-call DNS, RDAP/WHOIS, SSL, IP/ASN, HTTP headers, data diff/convert/validate, geocoding, QR, math and Tempo tools (no API key, MPP + x402): 51 pay-per-call endpoints from $0.001 to $0.003 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Utilities: DNS, RDAP, SSL, IP, email verify, geo, QR, math, tech detect, Tempo. Verified 2026-11-27; FMF route prices updated 2026-12-01 from live x402. Live endpoint base: <https://mpp-tools.fmf-x402.workers.dev>. MCP server: `https://mpp-tools.fmf-x402.workers.dev/mcp`.

**What it does:** Pay-per-call utilities for AI agents: signed timestamped attestation receipts for agent sessions and transcripts (SHA-256, RFC 6962 Merkle root, drand round, Tempo block; nothing stored) plus verification, Tempo gas/fees, transaction decoder, wallet snapshot and activity score, stablecoin peg monitor from on-chain DEX quotes, QR codes (PNG/SVG, Wi-Fi, vCard, Tempo payment) and QR/barcode scanning, city geocoding, reverse geocoding and timezones (GeoNames), website technology-stack detection, high-precision math with units and symbolic algebra, DNS lookup with SPF/DMARC, reverse DNS, DNS propagation across 5 resolvers, email-auth grading (SPF/DMARC/DKIM/MTA-STS), RDAP domain WHOIS and…

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-tools](https://mpp-tools.fmf-x402.workers.dev/docs)** | $0.001–$0.003 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-tools.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-tools.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [DNS Lookup: Bulk DNS Records, MX, SPF and DMARC Checker](https://apify.com/publicrecords/dns-lookup) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.001; Domain looked up $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/dns-lookup) | Use when you already run Apify workflows, datasets and schedules. |
| [Email Verifier: Bulk Email Validation, MX & Disposable Check](https://apify.com/publicrecords/email-verifier) (publicrecords on Apify — same publisher, second avenue) | Email verified $0.0005; Actor Start $0.0005 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/email-verifier) | Use when you already run Apify workflows, datasets and schedules. |
| [Tech Stack Detector: Website Technology Lookup](https://apify.com/publicrecords/tech-stack-detector) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.001; Site analyzed $0.0015 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/tech-stack-detector) | Use when you already run Apify workflows, datasets and schedules. |
| [IPinfo](https://ipinfo.io/pricing) | IPinfo Lite $0/month (country-level + ASN); Core $26/month; overages from $0.000342/request | Yes: account + token (Lite: no credit card) | Card (subscription) | HTTP API | Cheapest at volume with an account; FMF ipinfo routes are $0.001 per call with no token. |
| [ZeroBounce email validation](https://www.zerobounce.net/email-validation-pricing) | Pay as you go from $39 for 2,000 validations (minimum purchase); 100 free monthly verifications with a business domain | Yes: account | Card | HTTP API | $39 minimum purchase; FMF email/verify is $0.002 per single call. |
| [Wappalyzer](https://www.wappalyzer.com/pricing/) | Free account: 50 technology lookups/month; Pro $250/month | Yes: account | Card (subscription) | HTTP API + extension | $250/month for API volume; FMF tech/detect is $0.003 per call. |
| [GeoNames web services](https://www.geonames.org/export/web-services.html) | Free service with limits (e.g. 30 km radius / 500 maxRows); premium service for higher limits | Yes: free account (username) required | Free / premium contract | HTTP API | Free but needs a registered username; FMF geo routes need no account. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://mpp-tools.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [DNS Lookup: Bulk DNS Records, MX, SPF and DMARC Checker](https://apify.com/publicrecords/dns-lookup) (`publicrecords/dns-lookup`) — Apify Store https://apify.com/publicrecords/dns-lookup · Apify MCP `https://mcp.apify.com?tools=publicrecords/dns-lookup` (Apify API token). Price: Actor Start $0.001; Domain looked up $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Apify Store / Apify MCP:** [Email Verifier: Bulk Email Validation, MX & Disposable Check](https://apify.com/publicrecords/email-verifier) (`publicrecords/email-verifier`) — Apify Store https://apify.com/publicrecords/email-verifier · Apify MCP `https://mcp.apify.com?tools=publicrecords/email-verifier` (Apify API token). Price: Email verified $0.0005; Actor Start $0.0005 (Apify FREE-tier event prices; lower on paid Apify tiers). Note: The Apify Email Verifier checks domain/MX and disposable providers; it does not do SMTP mailbox probing. FMF equivalent: mpp-tools /mpp/email/verify ($0.002).
- **Apify Store / Apify MCP:** [Tech Stack Detector: Website Technology Lookup](https://apify.com/publicrecords/tech-stack-detector) (`publicrecords/tech-stack-detector`) — Apify Store https://apify.com/publicrecords/tech-stack-detector · Apify MCP `https://mcp.apify.com?tools=publicrecords/tech-stack-detector` (Apify API token). Price: Actor Start $0.001; Site analyzed $0.0015 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Other FMF services overlapping the same Actor(s):** [mpp-domain](mpp-domain.md)

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/gas -X POST -H 'content-type: application/json' -d '{}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/gas -X POST -H 'content-type: application/json' -d '{}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/gas -X POST -H 'content-type: application/json' -d '{}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/gas
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-tools": {
      "url": "https://mpp-tools.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/mpp/tempo/gas](https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/gas) | $0.002 | yes | yes | Tempo gas price and fee costs |
| POST | [/mpp/tempo/tx](https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/tx) | $0.003 | yes | yes | Decode a Tempo transaction |
| POST | [/mpp/tempo/wallet](https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/wallet) | $0.003 | yes | yes | Tempo wallet snapshot and activity score |
| POST | [/mpp/tempo/peg](https://mpp-tools.fmf-x402.workers.dev/mpp/tempo/peg) | $0.002 | yes | yes | Tempo stablecoin peg monitor (DEX quotes) |
| POST | [/mpp/qr/png](https://mpp-tools.fmf-x402.workers.dev/mpp/qr/png) | $0.002 | yes | yes | QR code PNG |
| POST | [/mpp/qr/svg](https://mpp-tools.fmf-x402.workers.dev/mpp/qr/svg) | $0.001 | yes | yes | QR code SVG |
| POST | [/mpp/qr/scan](https://mpp-tools.fmf-x402.workers.dev/mpp/qr/scan) | $0.002 | yes | yes | Scan QR codes and barcodes in an image |
| POST | [/mpp/geo/search](https://mpp-tools.fmf-x402.workers.dev/mpp/geo/search) | $0.001 | yes | yes | Geocode a place name (city-level) |
| POST | [/mpp/geo/reverse](https://mpp-tools.fmf-x402.workers.dev/mpp/geo/reverse) | $0.001 | yes | yes | Reverse geocode lat/lon to nearest places |
| POST | [/mpp/geo/timezone](https://mpp-tools.fmf-x402.workers.dev/mpp/geo/timezone) | $0.001 | yes | yes | Timezone and local time for a place, coordinate or zone |
| POST | [/mpp/tech/detect](https://mpp-tools.fmf-x402.workers.dev/mpp/tech/detect) | $0.003 | yes | yes | Detect a website's technology stack |
| POST | [/mpp/math/eval](https://mpp-tools.fmf-x402.workers.dev/mpp/math/eval) | $0.001 | yes | yes | Evaluate math expressions (64-digit precision, units, matrices) |
| POST | [/mpp/math/convert](https://mpp-tools.fmf-x402.workers.dev/mpp/math/convert) | $0.001 | yes | yes | Unit conversion (300+ units) |
| POST | [/mpp/math/symbolic](https://mpp-tools.fmf-x402.workers.dev/mpp/math/symbolic) | $0.002 | yes | yes | Symbolic algebra: simplify, derivative, rationalize |
| POST | [/mpp/dns/lookup](https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup) | $0.001 | yes | yes | DNS lookup (all record types) |
| POST | [/mpp/email/verify](https://mpp-tools.fmf-x402.workers.dev/mpp/email/verify) | $0.002 | yes | yes | Email address verification (no-send) |
| POST | [/mpp/ip/lookup](https://mpp-tools.fmf-x402.workers.dev/mpp/ip/lookup) | $0.001 | yes | yes | IP geolocation and ASN |
| POST | [/mpp/attest/session](https://mpp-tools.fmf-x402.workers.dev/mpp/attest/session) | $0.002 | yes | yes | Attest an agent session (signed timestamped receipt) |
| POST | [/mpp/attest/verify](https://mpp-tools.fmf-x402.workers.dev/mpp/attest/verify) | $0.001 | yes | yes | Verify an attestation receipt |
| POST | [/ipinfo/ip-lite](https://mpp-tools.fmf-x402.workers.dev/ipinfo/ip-lite) | $0.001 | yes | yes | IP to country and ASN (IPinfo Lite-compatible) |
| POST | [/ipinfo/ip-lookup](https://mpp-tools.fmf-x402.workers.dev/ipinfo/ip-lookup) | $0.001 | yes | yes | IP geolocation (IPinfo-compatible) |
| POST | [/mpp/dns/reverse](https://mpp-tools.fmf-x402.workers.dev/mpp/dns/reverse) | $0.001 | yes | yes | Reverse DNS (PTR) for IPs |
| POST | [/mpp/dns/propagation](https://mpp-tools.fmf-x402.workers.dev/mpp/dns/propagation) | $0.001 | yes | yes | DNS propagation check across 5 public resolvers |
| POST | [/mpp/dns/email-auth](https://mpp-tools.fmf-x402.workers.dev/mpp/dns/email-auth) | $0.001 | yes | yes | Email auth check: MX, SPF, DMARC, DKIM, MTA-STS, BIMI |
| POST | [/mpp/domain/rdap](https://mpp-tools.fmf-x402.workers.dev/mpp/domain/rdap) | $0.001 | yes | yes | Domain WHOIS via RDAP: registrar, dates, status, age |
| POST | [/mpp/domain/available](https://mpp-tools.fmf-x402.workers.dev/mpp/domain/available) | $0.001 | yes | yes | Domain availability check (RDAP + DNS) |
| POST | [/mpp/ip/rdap](https://mpp-tools.fmf-x402.workers.dev/mpp/ip/rdap) | $0.001 | yes | yes | IP network owner via RDAP (RIR allocation) |
| POST | [/mpp/ip/asn](https://mpp-tools.fmf-x402.workers.dev/mpp/ip/asn) | $0.001 | yes | yes | IP to ASN, network and country (batch 100) |
| POST | [/mpp/http/headers](https://mpp-tools.fmf-x402.workers.dev/mpp/http/headers) | $0.001 | yes | yes | HTTP response headers + security header grade |
| POST | [/mpp/http/redirects](https://mpp-tools.fmf-x402.workers.dev/mpp/http/redirects) | $0.001 | yes | yes | Redirect chain trace / URL unshortener |
| POST | [/mpp/ssl/cert](https://mpp-tools.fmf-x402.workers.dev/mpp/ssl/cert) | $0.001 | yes | yes | SSL/TLS certificate check: issuer, expiry, SANs |
| POST | [/mpp/domain/subdomains](https://mpp-tools.fmf-x402.workers.dev/mpp/domain/subdomains) | $0.001 | yes | yes | Subdomain discovery from Certificate Transparency |
| POST | [/mpp/url/robots](https://mpp-tools.fmf-x402.workers.dev/mpp/url/robots) | $0.001 | yes | yes | robots.txt check: may this agent fetch this URL? |
| POST | [/mpp/data/csv-diff](https://mpp-tools.fmf-x402.workers.dev/mpp/data/csv-diff) | $0.001 | yes | yes | CSV diff: added, removed and changed rows by key |
| POST | [/mpp/data/json-diff](https://mpp-tools.fmf-x402.workers.dev/mpp/data/json-diff) | $0.001 | yes | yes | JSON diff as an RFC 6902 patch |
| POST | [/mpp/data/json-schema](https://mpp-tools.fmf-x402.workers.dev/mpp/data/json-schema) | $0.001 | yes | yes | Validate JSON against a JSON Schema |
| POST | [/mpp/data/dedupe](https://mpp-tools.fmf-x402.workers.dev/mpp/data/dedupe) | $0.001 | yes | yes | Deduplicate records or strings (exact, normalized, fuzzy) |
| POST | [/mpp/data/convert](https://mpp-tools.fmf-x402.workers.dev/mpp/data/convert) | $0.001 | yes | yes | Convert data: CSV, TSV, JSON, NDJSON, YAML, XML |
| POST | [/mpp/text/diff](https://mpp-tools.fmf-x402.workers.dev/mpp/text/diff) | $0.001 | yes | yes | Text diff: unified patch or line/word/char changes |
| POST | [/mpp/pro/dns/lookup](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/dns/lookup) | $0.001 | yes | yes | DNS lookup (all record types) (listed tier) |
| POST | [/mpp/pro/dns/reverse](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/dns/reverse) | $0.001 | yes | yes | Reverse DNS (PTR) for IPs (listed tier) |
| POST | [/mpp/pro/dns/email-auth](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/dns/email-auth) | $0.001 | yes | yes | Email auth check: MX, SPF, DMARC, DKIM, MTA-STS, BIMI (listed tier) |
| POST | [/mpp/pro/http/headers](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/http/headers) | $0.001 | yes | yes | HTTP response headers + security header grade (listed tier) |
| POST | [/mpp/pro/http/redirects](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/http/redirects) | $0.001 | yes | yes | Redirect chain trace / URL unshortener (listed tier) |
| POST | [/mpp/pro/ssl/cert](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/ssl/cert) | $0.001 | yes | yes | SSL/TLS certificate check: issuer, expiry, SANs (listed tier) |
| POST | [/mpp/pro/data/json-schema](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/data/json-schema) | $0.001 | yes | yes | Validate JSON against a JSON Schema (listed tier) |
| POST | [/mpp/pro/text/diff](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/text/diff) | $0.001 | yes | yes | Text diff: unified patch or line/word/char changes (listed tier) |
| POST | [/mpp/pro/ip/asn](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/ip/asn) | $0.001 | yes | yes | IP to ASN, network and country (batch 100) (listed tier) |
| POST | [/mpp/pro/domain/rdap](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/domain/rdap) | $0.001 | yes | yes | Domain WHOIS via RDAP: registrar, dates, status, age (listed tier) |
| POST | [/mpp/pro/domain/subdomains](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/domain/subdomains) | $0.001 | yes | yes | Subdomain discovery from Certificate Transparency (listed tier) |
| POST | [/mpp/pro/data/dedupe](https://mpp-tools.fmf-x402.workers.dev/mpp/pro/data/dedupe) | $0.001 | yes | yes | Deduplicate records or strings (exact, normalized, fuzzy) (listed tier) |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-tools.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-tools.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-tools.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-tools.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-tools.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-tools.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-tools)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-tools) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/9e1bdd61a4a81d1415afb31b63bf2b1fcdbf65f81ed6cd0786aee167a74b7edf) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity: on 2026-12-01, live 402 / `.well-known/x402` for `/mpp/dns/lookup` and the other listed utility routes used amount 1000 ($0.001) where this page previously said $0.0005 or $0.0008. Settlement follows the 402.

## FAQ

**Do I need an API key for mpp-tools?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.003 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-tools.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

FMF prices re-read 2026-12-01 from live unpaid 402s and `/.well-known/x402` (e.g. `/mpp/dns/lookup` amount 1000 = $0.001). A focused DNS comparison is at [dns-lookup-for-agents.html](https://geminigeorge22.github.io/mpp-api-comparisons/dns-lookup-for-agents.html).



All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-tools.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
