# FMF Tools Web & Data: scrape, SEC, weather, FX, daily facts and HQ packs (no API key, MPP) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools Web & Data: scrape, SEC, weather, FX, daily facts and HQ packs (no API key, MPP): 68 pay-per-call endpoints from $0.001 to $0.02 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Web scrape, SEC, weather, FX and daily-facts data. Verified 2026-11-27. Live endpoint base: <https://mpp-agent-data.fmf-x402.workers.dev>. MCP server: `https://mpp-agent-data.fmf-x402.workers.dev/mcp`.

**What it does:** Pay-per-call web fetch/extract and public reference data for AI agents: URL to clean Markdown, article extraction, structured JSON, links and sitemaps, Wikipedia search, daily facts, safe jokes, and respectful religious calendars and public-domain scripture, plus premium HQ packs (merged multi-source briefs, multi-language on-this-day with extracts and images, month/year calendars with ICS, multi-translation Bible and Quran with context, themed faith and fun daily packs, newsletter/markdown/HTML output). Also SEC EDGAR, global weather, US alerts, ECB FX and the US Treasury yield curve. No account, no API key: pay per call with MPP on Tempo (USDC.e or pathUSD) or x402 on Base (USDC). Invalid…

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-agent-data](https://mpp-agent-data.fmf-x402.workers.dev/docs)** | $0.001–$0.02 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-agent-data.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-agent-data.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [URL to Markdown: Web Page to LLM-Ready Text](https://apify.com/publicrecords/url-to-markdown) (publicrecords on Apify — same publisher, second avenue) | Page converted $0.0012; Actor Start $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/url-to-markdown) | Use when you already run Apify workflows, datasets and schedules. |
| [Wikipedia Search, ECB Exchange Rates & Treasury Yields](https://apify.com/publicrecords/wikipedia-search) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.001; Wikipedia, FX or Treasury row $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/wikipedia-search) | Use when you already run Apify workflows, datasets and schedules. |
| [Firecrawl](https://www.firecrawl.dev/pricing) | Free 1,000 credits/month; Hobby $19/month (5,000 credits); Standard $99/month (100,000 credits); 1 credit = 1 page scrape | Yes: account + API key (free tier, no credit card) | Card (monthly subscription) | HTTP API + SDKs | Subscription plans; FMF is pay-per-call with no plan or key. |
| [Jina Reader API](https://jina.ai/reader/) | Free with rate limits; API key raises limits; every new key gets 10M free tokens, then token-based pricing | Optional API key (required for higher rate limits) | Card (token top-up) | HTTP API | Free tier is rate-limited per IP; FMF has no key and pays per call so limits do not depend on an account. |
| [OpenWeather API](https://openweathermap.org/price) | First 1,000 API calls per day free; paid plans for more | Yes: account + API key | Card (subscription) | HTTP API | FMF mpp-compat exposes OpenWeather-compatible routes with no key. |
| [ExchangeRate-API](https://www.exchangerate-api.com/) | Free plan (no credit card); Pro $10/month | Yes: account + API key | Card (subscription) | HTTP API | Key required; FMF fx/rates is $0.001 per call. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://mpp-agent-data.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [URL to Markdown: Web Page to LLM-Ready Text](https://apify.com/publicrecords/url-to-markdown) (`publicrecords/url-to-markdown`) — Apify Store https://apify.com/publicrecords/url-to-markdown · Apify MCP `https://mcp.apify.com?tools=publicrecords/url-to-markdown` (Apify API token). Price: Page converted $0.0012; Actor Start $0.002 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Apify Store / Apify MCP:** [Wikipedia Search, ECB Exchange Rates & Treasury Yields](https://apify.com/publicrecords/wikipedia-search) (`publicrecords/wikipedia-search`) — Apify Store https://apify.com/publicrecords/wikipedia-search · Apify MCP `https://mcp.apify.com?tools=publicrecords/wikipedia-search` (Apify API token). Price: Actor Start $0.001; Wikipedia, FX or Treasury row $0.001 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Other FMF services overlapping the same Actor(s):** [fmf-read](fmf-read.md)

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/scrape -X POST -H 'content-type: application/json' -d '{"url":"https://example.com"}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/scrape -X POST -H 'content-type: application/json' -d '{"url":"https://example.com"}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/scrape -X POST -H 'content-type: application/json' -d '{"url":"https://example.com"}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/scrape
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-agent-data": {
      "url": "https://mpp-agent-data.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/mpp/web/scrape](https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/scrape) | $0.0015 | yes | yes | URL to clean Markdown |
| POST | [/mpp/web/links](https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/links) | $0.001 | yes | yes | Page links (map) |
| POST | [/mpp/web/sitemap](https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/sitemap) | $0.002 | yes | yes | Site URL map from sitemaps |
| POST | [/mpp/web/extract](https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/extract) | $0.004 | yes | yes | Structured extraction from a URL |
| POST | [/mpp/wiki/search](https://mpp-agent-data.fmf-x402.workers.dev/mpp/wiki/search) | $0.002 | yes | yes | Wikipedia search with extracts |
| POST | [/mpp/weather/forecast](https://mpp-agent-data.fmf-x402.workers.dev/mpp/weather/forecast) | $0.003 | yes | yes | Weather forecast (global) |
| POST | [/mpp/weather/alerts-us](https://mpp-agent-data.fmf-x402.workers.dev/mpp/weather/alerts-us) | $0.002 | yes | yes | US weather alerts (NWS) |
| POST | [/mpp/sec/filings](https://mpp-agent-data.fmf-x402.workers.dev/mpp/sec/filings) | $0.004 | yes | yes | SEC filings for a company |
| POST | [/mpp/sec/financials](https://mpp-agent-data.fmf-x402.workers.dev/mpp/sec/financials) | $0.004 | yes | yes | Company financials (SEC XBRL) |
| POST | [/mpp/sec/search](https://mpp-agent-data.fmf-x402.workers.dev/mpp/sec/search) | $0.004 | yes | yes | SEC full-text filing search |
| POST | [/mpp/fx/rates](https://mpp-agent-data.fmf-x402.workers.dev/mpp/fx/rates) | $0.001 | yes | yes | FX reference rates (ECB) |
| POST | [/mpp/rates/treasury](https://mpp-agent-data.fmf-x402.workers.dev/mpp/rates/treasury) | $0.002 | yes | yes | U.S. Treasury yield curve |
| POST | [/mpp/daily/word](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/word) | $0.002 | yes | yes | Word of the day |
| POST | [/mpp/daily/onthisday](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/onthisday) | $0.002 | yes | yes | On this day + random fact |
| POST | [/mpp/web/article](https://mpp-agent-data.fmf-x402.workers.dev/mpp/web/article) | $0.003 | yes | yes | Article extraction |
| POST | [/mpp/daily/featured](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/featured) | $0.002 | yes | yes | Wikipedia featured article of the day |
| POST | [/mpp/daily/picture](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/picture) | $0.002 | yes | yes | Wikipedia picture of the day |
| POST | [/mpp/daily/mostread](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/mostread) | $0.002 | yes | yes | Wikipedia most-read articles of the day |
| POST | [/mpp/daily/holidays](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/holidays) | $0.002 | yes | yes | Public holidays by country and date |
| POST | [/mpp/daily/nameday](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/nameday) | $0.002 | yes | yes | Name days for a date |
| POST | [/mpp/daily/history](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/history) | $0.002 | yes | yes | Today in science, sports, music or tech history |
| POST | [/mpp/daily/people](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/people) | $0.002 | yes | yes | Famous births and deaths on a date, by field |
| POST | [/mpp/daily/apod](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/apod) | $0.002 | yes | yes | NASA Astronomy Picture of the Day |
| POST | [/mpp/daily/sky](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/sky) | $0.002 | yes | yes | Moon phase, sunrise, sunset and golden hour |
| POST | [/mpp/daily/quote](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/quote) | $0.002 | yes | yes | Wikiquote quote of the day |
| POST | [/mpp/daily/thisweek](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/thisweek) | $0.002 | yes | yes | This week in history |
| POST | [/mpp/daily/birthday](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/birthday) | $0.002 | yes | yes | Age, zodiac and weekday facts for a birthdate |
| POST | [/mpp/daily/trivia](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/trivia) | $0.002 | yes | yes | Daily trivia question set |
| POST | [/mpp/daily/number](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/number) | $0.001 | yes | yes | Number and date facts (computed) |
| POST | [/mpp/daily/onthisday-lang](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/onthisday-lang) | $0.002 | yes | yes | On this day in another Wikipedia language |
| POST | [/mpp/daily/range](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/range) | $0.003 | yes | yes | On this day over a date range |
| POST | [/mpp/daily/brief](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/brief) | $0.003 | yes | yes | Daily newsletter / social brief |
| POST | [/mpp/daily/fx](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/fx) | $0.001 | yes | yes | Historical FX rates for a date |
| POST | [/mpp/funny/joke](https://mpp-agent-data.fmf-x402.workers.dev/mpp/funny/joke) | $0.001 | yes | yes | Joke of the day (safe) |
| POST | [/mpp/funny/dadjoke](https://mpp-agent-data.fmf-x402.workers.dev/mpp/funny/dadjoke) | $0.001 | yes | yes | Dad joke of the day |
| POST | [/mpp/funny/pun](https://mpp-agent-data.fmf-x402.workers.dev/mpp/funny/pun) | $0.001 | yes | yes | Pun of the day (safe) |
| POST | [/mpp/funny/holiday](https://mpp-agent-data.fmf-x402.workers.dev/mpp/funny/holiday) | $0.002 | yes | yes | Funny or unofficial holiday of the day |
| POST | [/mpp/funny/onthisday](https://mpp-agent-data.fmf-x402.workers.dev/mpp/funny/onthisday) | $0.002 | yes | yes | Weird and funny on-this-day events |
| POST | [/mpp/funny/fact](https://mpp-agent-data.fmf-x402.workers.dev/mpp/funny/fact) | $0.002 | yes | yes | Absurd or surprising fact of the day |
| POST | [/mpp/faith/bible](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/bible) | $0.002 | yes | yes | Bible verse of the day or lookup |
| POST | [/mpp/faith/psalm](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/psalm) | $0.002 | yes | yes | Daily Psalm and Proverbs chapter |
| POST | [/mpp/faith/liturgical](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/liturgical) | $0.002 | yes | yes | Liturgical calendar and saint of the day |
| POST | [/mpp/faith/feasts](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/feasts) | $0.002 | yes | yes | Christian feast days |
| POST | [/mpp/faith/quran](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/quran) | $0.002 | yes | yes | Quran ayah of the day or lookup |
| POST | [/mpp/faith/prayer](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/prayer) | $0.002 | yes | yes | Hijri date and Islamic prayer times |
| POST | [/mpp/faith/hebrew](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hebrew) | $0.002 | yes | yes | Hebrew calendar date |
| POST | [/mpp/faith/jewish](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/jewish) | $0.002 | yes | yes | Jewish holidays, Shabbat times and Torah portion |
| POST | [/mpp/faith/observances](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/observances) | $0.002 | yes | yes | Multifaith observances of the day |
| POST | [/mpp/daily/hq/brief](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/brief) | $0.012 | yes | yes | HQ daily newsletter pack |
| POST | [/mpp/daily/hq/onthisday](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/onthisday) | $0.01 | yes | yes | HQ multi-language on this day |
| POST | [/mpp/daily/hq/wiki](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/wiki) | $0.01 | yes | yes | HQ Wikipedia today pack |
| POST | [/mpp/daily/hq/history](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/history) | $0.008 | yes | yes | HQ themed history with extracts |
| POST | [/mpp/daily/hq/people](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/people) | $0.008 | yes | yes | HQ births and deaths with context |
| POST | [/mpp/daily/hq/week](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/week) | $0.015 | yes | yes | HQ week-in-history pack |
| POST | [/mpp/daily/hq/month](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/month) | $0.02 | yes | yes | HQ month calendar of facts and holidays |
| POST | [/mpp/daily/hq/holidays](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/holidays) | $0.012 | yes | yes | HQ multi-country holidays with ICS |
| POST | [/mpp/daily/hq/sky](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/sky) | $0.01 | yes | yes | HQ sky calendar (moon, sunrise, ICS) |
| POST | [/mpp/daily/hq/range](https://mpp-agent-data.fmf-x402.workers.dev/mpp/daily/hq/range) | $0.015 | yes | yes | HQ on-this-day date range with context |
| POST | [/mpp/funny/hq/pack](https://mpp-agent-data.fmf-x402.workers.dev/mpp/funny/hq/pack) | $0.008 | yes | yes | HQ fun daily pack (SFW) |
| POST | [/mpp/funny/hq/month](https://mpp-agent-data.fmf-x402.workers.dev/mpp/funny/hq/month) | $0.012 | yes | yes | HQ month of unofficial holidays (SFW) |
| POST | [/mpp/faith/hq/pack](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hq/pack) | $0.012 | yes | yes | HQ faith daily pack |
| POST | [/mpp/faith/hq/bible](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hq/bible) | $0.01 | yes | yes | HQ Bible in multiple public-domain translations |
| POST | [/mpp/faith/hq/scripture](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hq/scripture) | $0.01 | yes | yes | HQ bulk Bible verses (PD translations) |
| POST | [/mpp/faith/hq/quran](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hq/quran) | $0.01 | yes | yes | HQ Quran ayah with context and permitted translations |
| POST | [/mpp/faith/hq/calendar](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hq/calendar) | $0.02 | yes | yes | HQ multifaith year calendar with ICS |
| POST | [/mpp/faith/hq/prayer](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hq/prayer) | $0.015 | yes | yes | HQ prayer times calendar with ICS |
| POST | [/mpp/faith/hq/shabbat](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hq/shabbat) | $0.01 | yes | yes | HQ year of Shabbat times and Torah portions with ICS |
| POST | [/mpp/faith/hq/liturgical](https://mpp-agent-data.fmf-x402.workers.dev/mpp/faith/hq/liturgical) | $0.008 | yes | yes | HQ liturgical year with ICS |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-agent-data.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-agent-data.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-agent-data.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-agent-data.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-agent-data.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-agent-data.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-agent-data)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-agent-data) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/c01b78f360331f2a67fd834188b8245d717c1fc388d8ffc88d768af8ce1a9f1a) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-agent-data?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.001 to $0.02 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-agent-data.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-agent-data.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-stt](mpp-stt.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
