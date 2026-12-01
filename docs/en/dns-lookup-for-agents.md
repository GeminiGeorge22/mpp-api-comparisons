# DNS lookup for agents at $0.001 / call vs Apify and free public resolvers

**Best for:** an agent that needs a packed JSON DNS answer (A/AAAA/MX/NS/TXT/CNAME/CAA, plus related email-auth routes on the same host) for one domain, paid in USDC, with no API token. **Not best for:** resolving millions of names, or bulk lists of thousands of domains in one job.

FMF Tools DNS lookup: `POST https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup` at **$0.001 per call**. Live unpaid 402 on 2026-12-01 9:30 AM ET advertised `amount=1000` (6-decimal USDC) on Base. OpenAPI listed the same price. `?test=1` returns a **fixed built-in sample** for `example.com` (`sample=true`, `charged=false`, `resolver=fixed-sample`), not a live lookup.

This page covers **only** `/mpp/dns/lookup`. It is not a reprint of https://geminigeorge22.github.io/mpp-api-comparisons/mpp-tools.html, which still lists this route at $0.0005 from 2026-11-27. The live price on 2026-12-01 is $0.001.

Docs: https://mpp-tools.fmf-x402.workers.dev/docs · llms.txt: https://mpp-tools.fmf-x402.workers.dev/llms.txt · MCP: `https://mpp-tools.fmf-x402.workers.dev/mcp` · OpenAPI: https://mpp-tools.fmf-x402.workers.dev/openapi.json · Hub: https://tools.fmf-x402.workers.dev/

## Comparison table (prices read 2026-12-01)

| Provider | Price (as published) | Signup / key? | Paid? | When they win | When FMF wins |
|---|---|---|---|---|---|
| **FMF Tools `/mpp/dns/lookup`** | **$0.001 per call** | No | Yes (USDC, after sample + one free trial call per network) | — | One (or a few) domain lookups from an agent wallet; HTTP + MCP; no token to store |
| Apify Actor `publicrecords/dns-lookup` | **from $0.56 / 1,000 domains looked up** (page also says the price gets lower on higher Apify plans) | Yes: Apify account + token (or OAuth for hosted MCP) | Yes | Bulk lists. At the published "from" rate this is $0.00056/domain, below FMF's $0.001, and one run can take thousands of domains. SPF/DMARC and email-provider fields are included. **Disclosure: this Actor is also published by publicrecords, the same operator family as FMF Tools.** | You do not have an Apify account and only need one domain now |
| Cloudflare 1.1.1.1 | Free public recursive resolver | No | No | Any ordinary DNS resolution with no JSON product, no invoice, no MCP | You want a pay-per-call JSON/MCP API with a 402 challenge an agent can settle |
| Google Public DNS | Free public recursive resolver | No | No | Same as 1.1.1.1 | Same as above |
| WhoisXML API DNS Lookup API | Official product page exists; the official pricing page fetched on 2026-12-01 rendered **no usable price table**, so no figure is quoted | Yes | Yes (product is sold) | Likely volume contracts — but we will not invent the numbers | When you need a wallet-settled call and a published per-call USDC price |

**Competitor count:** 4 considered. 1 with a clear official unit price (Apify). 2 free public resolvers. 1 paid API whose official price table was not readable today.

## Honest verdict

Free public resolvers win if all you need is to resolve a name. The Apify Actor wins on **bulk** price and batch size, and we say so even though we also operate that Actor. FMF wins when the caller is an agent that should not hold an Apify token and only needs one packed lookup, paid per call in USDC, with a free `?test=1` sample and no charge on bad input.

Related routes on the same host (also $0.001 on 2026-12-01 OpenAPI, not re-priced individually here beyond that file): `/mpp/dns/reverse`, `/mpp/dns/propagation`, `/mpp/dns/email-auth`.

## Try it (no wallet)

```bash
curl -sS 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup?test=1'
```

Paid call (HTTP 402 until paid):

```bash
curl -i -X POST 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup' \
  -H 'content-type: application/json' \
  -d '{"domain":"example.com"}'
```

MCP:

```json
{ "mcpServers": { "fmf-dns": { "url": "https://mpp-tools.fmf-x402.workers.dev/mcp" } } }
```

## Policy (what we actually observed)

- Free labelled sample, no wallet: `?test=1` (and `?sample=1` on some hosts).
- Invalid input is not charged. A malformed link-check body on 2026-12-01 returned `charged: false` and no HTTP 402.
- 402 bodies advertise one free real call per network (IPv4 address or IPv6 /64), for life; a failed call does not use it up.
- Paid calls take USDC on Base via x402 (optional Tempo MPP on many routes). Pay-to `0xB2070a4A874E7141E551890a3642bF7B24a1a148`. No account, no API key.
- Disclosure: FMF Tools runs these APIs. This page is written by FMF Tools.

## Sources

Competitor prices were read from the linked official pages on **2026-12-01** (America/Toronto). FMF prices were read the same morning from each host's `/openapi.json` and from an unpaid 402. Machine-readable source list: `sources/competitors-2026-12-01.json`. No price in this page is estimated.
