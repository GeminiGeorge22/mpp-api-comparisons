# FMF Tools Domain & Web Checks: one-call domain health report, RDAP WHOIS, domain age, availability, HTTP status, security headers, SPF/DMARC (no API key, MPP + x402) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools Domain & Web Checks: one-call domain health report, RDAP WHOIS, domain age, availability, HTTP status, security headers, SPF/DMARC (no API key, MPP + x402): 7 pay-per-call endpoints from $0.001 to $0.005 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Domain health: WHOIS/RDAP, age, availability, headers, SPF/DMARC. Verified 2026-11-27. Live endpoint base: <https://mpp-domain.fmf-x402.workers.dev>. MCP server: `https://mpp-domain.fmf-x402.workers.dev/mcp`.

**What it does:** POST /mpp/domain/report {domain} for $0.005 returns registration, DNS, email auth, TLS and HTTP security in one call (not charged on invalid input; free sample ?test=1). Also pay-per-call domain and website diagnostics for agents: RDAP WHOIS (registrar, dates, status, nameservers), bulk domain age and availability (20 per call), HTTP status and redirect chains (10 URLs per call), security-header grading, and SPF/DMARC/DKIM/MX email-auth audits. 2-10x cheaper than the x402 DNS/WHOIS, header and email-auth checkers agents pay for today. Pay with MPP on Tempo (USDC.e/pathUSD) or x402 on Base (USDC). Invalid input or upstream failure returns 402 and is not charged. Docs: https://mpp-domain.fmf-x

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-domain](https://mpp-domain.fmf-x402.workers.dev/docs)** | $0.001–$0.005 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-domain.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-domain.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [DNS Lookup: Bulk DNS Records, MX, SPF and DMARC Checker](https://apify.com/publicrecords/dns-lookup) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.001; Domain looked up $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/dns-lookup) | Use when you already run Apify workflows, datasets and schedules. |
| [Email Verifier: Bulk Email Validation, MX & Disposable Check](https://apify.com/publicrecords/email-verifier) (publicrecords on Apify — same publisher, second avenue) | Email verified $0.0005; Actor Start $0.0005 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/email-verifier) | Use when you already run Apify workflows, datasets and schedules. |
| [Tech Stack Detector: Website Technology Lookup](https://apify.com/publicrecords/tech-stack-detector) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.001; Site analyzed $0.0015 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/tech-stack-detector) | Use when you already run Apify workflows, datasets and schedules. |
| Do it yourself (in-house script or open-source library) | No per-call fee; you write, host and maintain it | N/A | N/A | Your code | FMF gives the same check as a hosted, paid, versioned endpoint an agent can call immediately. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://mpp-domain.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [DNS Lookup: Bulk DNS Records, MX, SPF and DMARC Checker](https://apify.com/publicrecords/dns-lookup) (`publicrecords/dns-lookup`) — Apify Store https://apify.com/publicrecords/dns-lookup · Apify MCP `https://mcp.apify.com?tools=publicrecords/dns-lookup` (Apify API token). Price: Actor Start $0.001; Domain looked up $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Apify Store / Apify MCP:** [Email Verifier: Bulk Email Validation, MX & Disposable Check](https://apify.com/publicrecords/email-verifier) (`publicrecords/email-verifier`) — Apify Store https://apify.com/publicrecords/email-verifier · Apify MCP `https://mcp.apify.com?tools=publicrecords/email-verifier` (Apify API token). Price: Email verified $0.0005; Actor Start $0.0005 (Apify FREE-tier event prices; lower on paid Apify tiers). Note: Closest FMF routes: mpp-domain /email/auth (SPF/DMARC) and mpp-tools /mpp/email/verify. The Apify Email Verifier checks domain/MX and disposable providers; it does not do SMTP mailbox probing.
- **Apify Store / Apify MCP:** [Tech Stack Detector: Website Technology Lookup](https://apify.com/publicrecords/tech-stack-detector) (`publicrecords/tech-stack-detector`) — Apify Store https://apify.com/publicrecords/tech-stack-detector · Apify MCP `https://mcp.apify.com?tools=publicrecords/tech-stack-detector` (Apify API token). Price: Actor Start $0.001; Site analyzed $0.0015 (Apify FREE-tier event prices; lower on paid Apify tiers). Note: mpp-domain has no tech-detect route; the FMF equivalent is mpp-tools POST /mpp/tech/detect ($0.003).
- **Other FMF services overlapping the same Actor(s):** [mpp-tools](mpp-tools.md)

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-domain.fmf-x402.workers.dev/domain/whois -X POST -H 'content-type: application/json' -d '{"domain":"cloudflare.com"}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-domain.fmf-x402.workers.dev/domain/whois -X POST -H 'content-type: application/json' -d '{"domain":"cloudflare.com"}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-domain.fmf-x402.workers.dev/domain/whois -X POST -H 'content-type: application/json' -d '{"domain":"cloudflare.com"}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-domain.fmf-x402.workers.dev/domain/whois
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-domain": {
      "url": "https://mpp-domain.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/domain/whois](https://mpp-domain.fmf-x402.workers.dev/domain/whois) | $0.002 | yes | yes | Domain WHOIS via RDAP |
| POST | [/domain/age](https://mpp-domain.fmf-x402.workers.dev/domain/age) | $0.001 | yes | yes | Domain age and expiry |
| POST | [/domain/available](https://mpp-domain.fmf-x402.workers.dev/domain/available) | $0.001 | yes | yes | Bulk domain availability check |
| POST | [/http/status](https://mpp-domain.fmf-x402.workers.dev/http/status) | $0.002 | yes | yes | HTTP status + redirect chain checker |
| POST | [/http/security-headers](https://mpp-domain.fmf-x402.workers.dev/http/security-headers) | $0.002 | yes | yes | HTTP security headers grade |
| POST | [/email/auth](https://mpp-domain.fmf-x402.workers.dev/email/auth) | $0.002 | yes | yes | Email authentication audit (SPF, DMARC, DKIM, MX, BIMI, MTA-STS) |
| POST | [/mpp/domain/report](https://mpp-domain.fmf-x402.workers.dev/mpp/domain/report) | $0.005 | yes | yes | Domain health report: registration, DNS, email auth, TLS and HTTP security in one call |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-domain.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-domain.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-domain.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-domain.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-domain.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-domain.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-domain)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-domain) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/8c28af28b9d8a95029b83c4343424bf702e67f2bc82b9fd8415c1253989ffeab) — recorded live in FMF distribution ledger
- [Saylor Agent Bazaar](https://mpp-domain.fmf-x402.workers.dev/.well-known/x402.json) — recorded live in FMF distribution ledger
- [x402dash](https://mpp-domain.fmf-x402.workers.dev/domain/whois) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-domain?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.005 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-domain.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-domain.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
