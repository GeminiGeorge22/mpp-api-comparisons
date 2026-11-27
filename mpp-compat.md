# FMF Tools Compat APIs: OpenWeather-, Mapbox- and EDGAR-compatible routes at 1/3 the price (no API key, MPP + x402) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools Compat APIs: OpenWeather-, Mapbox- and EDGAR-compatible routes at 1/3 the price (no API key, MPP + x402): 9 pay-per-call endpoints from $0.001 to $0.003 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Drop-in OpenWeather / Mapbox / SEC EDGAR compatible routes. Verified 2026-11-27. Live endpoint base: <https://mpp-compat.fmf-x402.workers.dev>. MCP server: `https://mpp-compat.fmf-x402.workers.dev/mcp`.

**What it does:** Drop-in, request- and response-compatible routes for the most-paid MPP data APIs, from sources that allow commercial reuse: OpenWeather-shaped current weather, 5-day/3-hour forecast and geocoding (MET Norway + GeoNames), Mapbox-shaped city geocoding (GeoNames), and SEC EDGAR submissions, company facts and concepts (public domain). Same paths as the "via Locus" listings, so switching is a base-URL change. Pay per call with MPP on Tempo (USDC.e/pathUSD) or x402 on Base (USDC). Invalid input or upstream failure returns 402 and is not charged. Not affiliated with OpenWeather, Mapbox or the SEC. Docs: https://mpp-compat.fmf-x402.workers.dev/docs — copy-paste examples for the mppx CLI, curl, the T

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-compat](https://mpp-compat.fmf-x402.workers.dev/docs)** | $0.001–$0.003 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-compat.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-compat.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [OpenWeather API](https://openweathermap.org/price) | First 1,000 API calls per day free; paid plans for more | Yes: account + API key | Card (subscription) | HTTP API | FMF mpp-compat exposes OpenWeather-compatible routes with no key. |
| [Mapbox Temporary Geocoding API](https://www.mapbox.com/pricing) | Up to 100,000 requests/month free; $0.75 per 1,000 for 100,001-500,000 | Yes: account + access token | Card (account billing) | HTTP API | Cheaper at volume with an account; FMF Mapbox-compatible geocoding is $0.001 per call without one. |
| [GeoNames web services](https://www.geonames.org/export/web-services.html) | Free service with limits (e.g. 30 km radius / 500 maxRows); premium service for higher limits | Yes: free account (username) required | Free / premium contract | HTTP API | Free but needs a registered username; FMF geo routes need no account. |

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-compat.fmf-x402.workers.dev/openweather/current-weather -X POST -H 'content-type: application/json' -d '{"lat":51.5074,"lon":-0.1278,"units":"metric"}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-compat.fmf-x402.workers.dev/openweather/current-weather -X POST -H 'content-type: application/json' -d '{"lat":51.5074,"lon":-0.1278,"units":"metric"}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-compat.fmf-x402.workers.dev/openweather/current-weather -X POST -H 'content-type: application/json' -d '{"lat":51.5074,"lon":-0.1278,"units":"metric"}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-compat.fmf-x402.workers.dev/openweather/current-weather
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-compat": {
      "url": "https://mpp-compat.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/openweather/current-weather](https://mpp-compat.fmf-x402.workers.dev/openweather/current-weather) | $0.002 | yes | yes | Current weather (OpenWeather-compatible) |
| POST | [/openweather/forecast-5day](https://mpp-compat.fmf-x402.workers.dev/openweather/forecast-5day) | $0.003 | yes | yes | 5-day / 3-hour forecast (OpenWeather-compatible) |
| POST | [/openweather/geocode](https://mpp-compat.fmf-x402.workers.dev/openweather/geocode) | $0.001 | yes | yes | Direct geocoding (OpenWeather-compatible) |
| POST | [/openweather/reverse-geocode](https://mpp-compat.fmf-x402.workers.dev/openweather/reverse-geocode) | $0.001 | yes | yes | Reverse geocoding (OpenWeather-compatible) |
| POST | [/mapbox/geocode-forward](https://mpp-compat.fmf-x402.workers.dev/mapbox/geocode-forward) | $0.001 | yes | yes | Forward geocoding, city-level (Mapbox-compatible) |
| POST | [/mapbox/geocode-reverse](https://mpp-compat.fmf-x402.workers.dev/mapbox/geocode-reverse) | $0.001 | yes | yes | Reverse geocoding, city-level (Mapbox-compatible) |
| POST | [/edgar/company-submissions](https://mpp-compat.fmf-x402.workers.dev/edgar/company-submissions) | $0.002 | yes | yes | SEC company submissions (EDGAR-compatible) |
| POST | [/edgar/company-facts](https://mpp-compat.fmf-x402.workers.dev/edgar/company-facts) | $0.003 | yes | yes | SEC XBRL company facts (EDGAR-compatible) |
| POST | [/edgar/company-concept](https://mpp-compat.fmf-x402.workers.dev/edgar/company-concept) | $0.002 | yes | yes | SEC XBRL company concept (EDGAR-compatible) |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-compat.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-compat.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-compat.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-compat.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-compat.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-compat.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-compat)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-compat) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/577a3f28a89ea9f6bd798f50faf769158370135fbcf2d5e0179bae0826a15142) — recorded live in FMF distribution ledger
- [Saylor Agent Bazaar](https://mpp-compat.fmf-x402.workers.dev/.well-known/x402.json) — recorded live in FMF distribution ledger
- [x402dash](https://mpp-compat.fmf-x402.workers.dev/openweather/current-weather) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-compat?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.003 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-compat.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-compat.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
