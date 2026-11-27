# FMF Vulnerability Lookup vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Vulnerability Lookup: 3 pay-per-call endpoints from $0.001 to $0.003 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Package vulnerability lookup (OSV-backed). Verified 2026-11-27. Live endpoint base: <https://vuln-lookup.fmf-x402.workers.dev>. MCP server: `https://vuln-lookup.fmf-x402.workers.dev/mcp`.

**What it does:** Check up to 100 package versions (npm, PyPI, Maven, Go, crates.io, RubyGems, NuGet, Packagist, Pub, Hex, Debian, Alpine... or purls) for known vulnerabilities in one call. Per package: advisory ids with CVE aliases, summary, CVSS vector and computed base score, severity, fixed versions and the lowest upgrade that clears them, CISA KEV known-exploited flag and FIRST EPSS exploit probability. Data: OSV.dev, CISA KEV, FIRST EPSS. Docs: https://vuln-lookup.fmf-x402.workers.dev/docs — copy-paste examples for the mppx CLI, curl, the TypeScript SDK (mppx) and the Python SDK (pympp), plus an MCP config. Machine-readable: https://vuln-lookup.fmf-x402.workers.dev/llms.txt and https://vuln-lookup.fmf-x

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — vuln-lookup](https://vuln-lookup.fmf-x402.workers.dev/docs)** | $0.001–$0.003 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://vuln-lookup.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://vuln-lookup.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [OSV.dev API (Google open source)](https://google.github.io/osv.dev/api/) | Free; docs state "Currently there are no limits on the API" | No | Free | HTTP API | Free raw data source; FMF adds batch/manifest scanning with one payment and an MCP tool. |
| [Snyk](https://snyk.io/plans/) | Free $0/month (limited tests, e.g. 200 open source tests); Team from $25/month | Yes: account | Card (subscription) | CLI + web + API (paid plans) | Platform with seats; FMF is one paid call per check. |
| [Socket.dev](https://socket.dev/pricing) | Free $0 tier; Team $25 per dev seat/month | Yes: account | Card (per seat) | GitHub app + CLI + API | Per-seat; FMF Package Check is $0.005 per call with no seat. |

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://vuln-lookup.fmf-x402.workers.dev/v1/vulns/check -X POST -H 'content-type: application/json' -d '{"packages":[{"ecosystem":"npm","name":"lodash","version":"4.17.20"},{"ecosystem":"PyPI","name":"requests","version":"2.19.0"},"pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1"]}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://vuln-lookup.fmf-x402.workers.dev/v1/vulns/check -X POST -H 'content-type: application/json' -d '{"packages":[{"ecosystem":"npm","name":"lodash","version":"4.17.20"},{"ecosystem":"PyPI","name":"requests","version":"2.19.0"},"pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1"]}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://vuln-lookup.fmf-x402.workers.dev/v1/vulns/check -X POST -H 'content-type: application/json' -d '{"packages":[{"ecosystem":"npm","name":"lodash","version":"4.17.20"},{"ecosystem":"PyPI","name":"requests","version":"2.19.0"},"pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1"]}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://vuln-lookup.fmf-x402.workers.dev/v1/vulns/check
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "vuln-lookup": {
      "url": "https://vuln-lookup.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/v1/vulns/check](https://vuln-lookup.fmf-x402.workers.dev/v1/vulns/check) | $0.001 | yes | yes | Package vulnerability check (batch 100) |
| POST | [/v1/vulns/scan-manifest](https://vuln-lookup.fmf-x402.workers.dev/v1/vulns/scan-manifest) | $0.003 | yes | yes | Lockfile / manifest vulnerability scan (up to 1000 deps) |
| POST | [/v1/vulns/get](https://vuln-lookup.fmf-x402.workers.dev/v1/vulns/get) | $0.001 | yes | yes | Vulnerability details by CVE / GHSA / OSV id (batch 50) |

## Machine-readable discovery

- OpenAPI 3.1: <https://vuln-lookup.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://vuln-lookup.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://vuln-lookup.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://vuln-lookup.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://vuln-lookup.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://vuln-lookup.fmf-x402.workers.dev/mcp>

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for vuln-lookup?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.003 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://vuln-lookup.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://vuln-lookup.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
