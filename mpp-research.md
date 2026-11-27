# FMF Tools Research: pay-per-call papers, FDA labels, trials and LEI (no API key, MPP) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools Research: pay-per-call papers, FDA labels, trials and LEI (no API key, MPP): 8 pay-per-call endpoints from $0.001 to $0.003 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Research data: papers/DOI, FDA labels, recalls, clinical trials, LEI. Verified 2026-11-27. Live endpoint base: <https://mpp-research.fmf-x402.workers.dev>. MCP server: `https://mpp-research.fmf-x402.workers.dev/mcp`.

**What it does:** Pay-per-call research data for AI agents: scholarly paper search and DOI metadata (Crossref, 150M+ works), FDA drug labels, FAERS adverse-event signals and food/drug/device recalls (openFDA), clinical trial search and study details (ClinicalTrials.gov), and global legal-entity lookup with parents (GLEIF LEI). Clean, normalized JSON. No account or API key: pay per call with MPP on Tempo (USDC.e or pathUSD). No match, invalid input or upstream failure returns 402 and is not charged. Docs: https://mpp-research.fmf-x402.workers.dev/docs — copy-paste examples for the mppx CLI, curl, the TypeScript SDK (mppx) and the Python SDK (pympp), plus an MCP config. Machine-readable: https://mpp-research.fm

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-research](https://mpp-research.fmf-x402.workers.dev/docs)** | $0.001–$0.003 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-research.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-research.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [Academic Paper Search & DOI Lookup: Crossref Citations](https://apify.com/publicrecords/crossref-papers-doi-lookup) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.001; Paper returned $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/crossref-papers-doi-lookup) | Use when you already run Apify workflows, datasets and schedules. |
| [Crossref REST API](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) | Free; "polite pool" by adding mailto= to requests | No (email recommended for polite pool) | Free | HTTP API | Free raw source; FMF wraps search + DOI lookup as paid MCP/HTTP tools with stable JSON. |
| [Semantic Scholar API](https://www.semanticscholar.org/product/api) | Free; unauthenticated traffic shares 1,000 req/sec across all users; API key intro limit 1 RPS | Optional API key (emailed on request) | Free | HTTP API | Free but shared limits; FMF is pay-per-call. |
| [openFDA](https://open.fda.gov/apis/authentication/) | Free; no key: 240 req/min and 1,000 req/day per IP; free key: 120,000 req/day | Free API key for higher limits | Free | HTTP API | Free with daily IP caps; FMF drugs/recalls routes are $0.003 per call. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://mpp-research.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [Academic Paper Search & DOI Lookup: Crossref Citations](https://apify.com/publicrecords/crossref-papers-doi-lookup) (`publicrecords/crossref-papers-doi-lookup`) — Apify Store https://apify.com/publicrecords/crossref-papers-doi-lookup · Apify MCP `https://mcp.apify.com?tools=publicrecords/crossref-papers-doi-lookup` (Apify API token). Price: Actor Start $0.001; Paper returned $0.0008 (Apify FREE-tier event prices; lower on paid Apify tiers).

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-research.fmf-x402.workers.dev/mpp/papers/search -X POST -H 'content-type: application/json' -d '{"query":"large language model agents tool use","rows":5,"from_year":2024,"sort":"relevance"}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-research.fmf-x402.workers.dev/mpp/papers/search -X POST -H 'content-type: application/json' -d '{"query":"large language model agents tool use","rows":5,"from_year":2024,"sort":"relevance"}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-research.fmf-x402.workers.dev/mpp/papers/search -X POST -H 'content-type: application/json' -d '{"query":"large language model agents tool use","rows":5,"from_year":2024,"sort":"relevance"}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-research.fmf-x402.workers.dev/mpp/papers/search
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-research": {
      "url": "https://mpp-research.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/mpp/papers/search](https://mpp-research.fmf-x402.workers.dev/mpp/papers/search) | $0.002 | yes | yes | Scholarly paper search (150M+ works) |
| POST | [/mpp/papers/doi](https://mpp-research.fmf-x402.workers.dev/mpp/papers/doi) | $0.001 | yes | yes | Paper metadata by DOI |
| POST | [/mpp/drugs/label](https://mpp-research.fmf-x402.workers.dev/mpp/drugs/label) | $0.003 | yes | yes | FDA drug label (indications, warnings, dosage) |
| POST | [/mpp/drugs/adverse-events](https://mpp-research.fmf-x402.workers.dev/mpp/drugs/adverse-events) | $0.003 | yes | yes | FDA adverse event reports for a drug (FAERS) |
| POST | [/mpp/recalls/search](https://mpp-research.fmf-x402.workers.dev/mpp/recalls/search) | $0.003 | yes | yes | FDA recalls search (food, drugs, devices) |
| POST | [/mpp/trials/search](https://mpp-research.fmf-x402.workers.dev/mpp/trials/search) | $0.003 | yes | yes | Clinical trials search (ClinicalTrials.gov) |
| POST | [/mpp/trials/study](https://mpp-research.fmf-x402.workers.dev/mpp/trials/study) | $0.002 | yes | yes | Clinical trial details by NCT id |
| POST | [/mpp/company/lei](https://mpp-research.fmf-x402.workers.dev/mpp/company/lei) | $0.002 | yes | yes | Legal entity lookup (GLEIF LEI) |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-research.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-research.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-research.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-research.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-research.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-research.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-research)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-research) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/398d4d3b24b861fb95c94ac853bfcb00314de17a1676a06867be5ea74dee1268) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-research?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.003 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-research.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-research.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
