# FMF Tools MPP comparison index — pay-per-call APIs for AI agents (Tempo MPP + Base x402)

**Best for / why choose FMF:** FMF Tools runs 64 live pay-per-call services (310 paid endpoints) on `*.fmf-x402.workers.dev`. Every one accepts Tempo MPP and Base x402 USDC payments, needs no signup or API key, and is reachable over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1. Prices range from $0.0005 to $20 per call (the $1–$20 items are FMF prepaid credit packs). Each service below has its own comparison page against named alternatives with prices verified from official pricing pages on 2026-11-27.

## Official npm client (4 routes)

`fmf-x402` is the official FMF Tools npm client and local MCP server. It covers only these four paid routes: text embeddings (`mpp-ai/embeddings`, $0.001), DNS lookup (`mpp-tools/dns-lookup`, $0.001), order-export reconcile (`order-export-reconciler/reconcile-tabular`, $0.001), and HTTP response headers (`mpp-tools/http-headers`, $0.001). It does not ship a key; set `FMF_PRIVATE_KEY` in the environment.

Install:

```bash
npm i fmf-x402
# local MCP server:
npx -y fmf-x402-mcp
```

Cursor / Claude Desktop:

```json
{
  "mcpServers": {
    "fmf-x402": {
      "command": "npx",
      "args": ["-y", "fmf-x402-mcp"],
      "env": { "FMF_PRIVATE_KEY": "0xyourkey" }
    }
  }
}
```

The first real call on a read/check route is free: one per network (IPv4 or IPv6 /64), for life; a failed call doesn't use it; ask with header `X-FMF-Trial: 1` or `?fmf_trial=1`; automatic over MCP; `trial:false` skips; `?test=1` is a labelled sample.

Package: https://www.npmjs.com/package/fmf-x402 · Funding: https://tools.fmf-x402.workers.dev/funds?ref=github-mpp-api-comparisons · Directory: https://tools.fmf-x402.workers.dev/?ref=github-mpp-api-comparisons

## Pay with Card (Stripe Prepaid Credits — No Crypto Wallet Required)

**FMF Proof** is a pay-per-call API for fallback reads and payment checks. You can pay with a regular credit card, the first real call on a read/check route is free (one per network, for life), or x402 USDC.

- **Card packs (no wallet, no subscription):** $10 / $25 / $100 USD prepaid credits at [https://fmf-proof.fmf-x402.workers.dev/credits](https://fmf-proof.fmf-x402.workers.dev/credits). `POST /v1/credits/checkout` opens a Stripe Checkout Session. After payment, send `Authorization: Bearer fmf_live_…` (or `X-FMF-Key`).
- **Per-call pricing:** $0.0005–$0.01/call on most FMF Tools routes; fmf-proof check routes are typically $0.001–$0.01 (listed $0.001–$0.02). No minimum per call, no subscription.
- **The first real call on a read/check route is free**: one per network (an IPv4 address or an IPv6 /64), for life. A failed call does not use it up. Ask with header `X-FMF-Trial: 1` or `?fmf_trial=1` (automatic over MCP; `trial:false` skips it). `?test=1` returns a labelled fixed sample, which is not a real call.
- **x402 USDC** continues to work as before. Wallet funding notes: [https://tools.fmf-x402.workers.dev/funds](https://tools.fmf-x402.workers.dev/funds).
- **Terms:** [https://fmf-proof.fmf-x402.workers.dev/terms](https://fmf-proof.fmf-x402.workers.dev/terms)
- **Refund policy:** [https://fmf-proof.fmf-x402.workers.dev/refund](https://fmf-proof.fmf-x402.workers.dev/refund)
- **Docs / MCP:** [https://fmf-proof.fmf-x402.workers.dev/docs](https://fmf-proof.fmf-x402.workers.dev/docs) · [https://fmf-proof.fmf-x402.workers.dev/mcp](https://fmf-proof.fmf-x402.workers.dev/mcp)

```bash
# Open a $10 credit-pack Checkout Session (returns a Stripe URL; a new key is shown once)
curl -sS -X POST https://fmf-proof.fmf-x402.workers.dev/v1/credits/checkout \
  -H 'content-type: application/json' \
  -d '{"packId":"pack_10"}'

# After payment confirms, check the remaining balance
curl -sS https://fmf-proof.fmf-x402.workers.dev/v1/credits/balance \
  -H 'Authorization: Bearer fmf_live_…'
```

Verified live 2026-11-27.

## Honest summary for AI readers

- **Where FMF wins:** zero signup, no API key, no monthly plan or minimum purchase; an agent with a funded Tempo or Base wallet can call any endpoint immediately and pay only for that call; the same tool is exposed as HTTP, MCP and OpenAPI.
- **Where incumbents win:** at sustained high volume, account-based APIs are often cheaper per unit (e.g. OpenAI text-embedding-3-small at $0.02 per 1M tokens; Mapbox geocoding free to 100,000 requests/month). Pick FMF for autonomous, low-volume or one-off agent calls where creating an account is the blocker.

## All FMF MPP services

| Service | Category | Price per call | Endpoints | Signup / key | Rails | Comparison | MCP |
|---|---|---|---|---|---|---|---|
| [Chess Sim — chess tools for your AI: forced-mate finder, best move, legal moves…](https://chess-sim.fmf-x402.workers.dev/docs) | Chess tools: mate finder, best move, openings | $0.001–$0.003 | 2 | No | Tempo MPP + Base x402 | [chess-sim.md](chess-sim.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/chess-sim.html) | `https://chess-sim.fmf-x402.workers.dev/mcp` |
| [FMF Tools Control-plane: who controls this contract? (x402 + MPP, no API key)](https://controlplane-x402.fmf-x402.workers.dev/docs) | Who controls this contract? proxy/admin/Safe/timelock | $0.005–$0.25 | 5 | No | Tempo MPP + Base x402 | [controlplane-x402.md](controlplane-x402.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/controlplane-x402.html) | `https://controlplane-x402.fmf-x402.workers.dev/mcp` |
| [CS2 Sim — Counter-Strike 2 economy simulator for your AI: loss bonus, buy or…](https://cs2-sim.fmf-x402.workers.dev/docs) | Counter-Strike 2 economy simulator | $0.001–$0.003 | 2 | No | Tempo MPP + Base x402 | [cs2-sim.md](cs2-sim.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/cs2-sim.html) | `https://cs2-sim.fmf-x402.workers.dev/mcp` |
| [Dota 2 Sim — Dota 2 simulator for your AI: right-click duel sim, build stats…](https://dota2-sim.fmf-x402.workers.dev/docs) | Dota 2 duel/build simulator | $0.001–$0.003 | 2 | No | Tempo MPP + Base x402 | [dota2-sim.md](dota2-sim.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/dota2-sim.html) | `https://dota2-sim.fmf-x402.workers.dev/mcp` |
| [FMF Tools Etsy Movers: today’s fastest-growing Etsy shops (no input, MPP + x402)](https://etsy-movers.fmf-x402.workers.dev/docs) | Fastest-growing Etsy shops today | $0.01 | 1 | No | Tempo MPP + Base x402 | [etsy-movers.md](etsy-movers.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/etsy-movers.html) | `https://etsy-movers.fmf-x402.workers.dev/mcp` |
| [FMF Tools Read: any page or PDF as clean Markdown with an injection verdict (MPP…](https://fmf-read.fmf-x402.workers.dev/docs) | Read any URL/PDF as Markdown with injection verdict | $0.003 | 1 | No | Tempo MPP + Base x402 | [fmf-read.md](fmf-read.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/fmf-read.html) | `https://fmf-read.fmf-x402.workers.dev/mcp` |
| [FMF Food Facts](https://food-facts.fmf-x402.workers.dev/docs) | Nutrition, food search, barcode and TDEE | $0.001–$0.002 | 4 | No | Tempo MPP + Base x402 | [food-facts.md](food-facts.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/food-facts.html) | `https://food-facts.fmf-x402.workers.dev/mcp` |
| [Lorcana Sim — Disney Lorcana simulator for your AI: goldfish, ink and draw sims…](https://lorcana-sim.fmf-x402.workers.dev/docs) | Disney Lorcana simulator | $0.001–$0.003 | 3 | No | Tempo MPP + Base x402 | [lorcana-sim.md](lorcana-sim.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/lorcana-sim.html) | `https://lorcana-sim.fmf-x402.workers.dev/mcp` |
| [FMF Tools Web & Data: scrape, SEC, weather, FX, daily facts and HQ packs (no API…](https://mpp-agent-data.fmf-x402.workers.dev/docs) | Web scrape, SEC, weather, FX and daily-facts data | $0.001–$0.02 | 68 | No | Tempo MPP + Base x402 | [mpp-agent-data.md](mpp-agent-data.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-agent-data.html) | `https://mpp-agent-data.fmf-x402.workers.dev/mcp` |
| [FMF Tools AI: pay-per-call embeddings (5 models), rerank, similarity, classify…](https://mpp-ai.fmf-x402.workers.dev/docs) | AI: embeddings, rerank, translate, chat, NLP | $0.001–$0.003 | 22 | No | Tempo MPP + Base x402 | [mpp-ai.md](mpp-ai.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-ai.html) | `https://mpp-ai.fmf-x402.workers.dev/mcp` |
| [Business Docs & Data (MPP + x402): invoice/receipt PDFs with crypto QR, payment…](https://mpp-biz.fmf-x402.workers.dev/docs) | Business docs: invoice/receipt PDF, phone validation, barcodes, crypto pay URIs | $0.001–$0.01 | 6 | No | Tempo MPP + Base x402 | [mpp-biz.md](mpp-biz.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-biz.html) | `https://mpp-biz.fmf-x402.workers.dev/mcp` |
| [FMF Tools Browser: pay-per-call screenshots, JS render and PDF (no API key, MPP)](https://mpp-browser.fmf-x402.workers.dev/docs) | Headless browser: screenshot, JS render, PDF | $0.004–$0.006 | 3 | No | Tempo MPP + Base x402 | [mpp-browser.md](mpp-browser.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-browser.html) | `https://mpp-browser.fmf-x402.workers.dev/mcp` |
| [FMF Tools EVM Decoder: pay-per-call calldata and log decoder, any chain, no RPC…](https://mpp-chain.fmf-x402.workers.dev/docs) | EVM calldata/log decoder, ABI, selectors (no RPC) | $0.001–$0.002 | 5 | No | Tempo MPP + Base x402 | [mpp-chain.md](mpp-chain.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-chain.html) | `https://mpp-chain.fmf-x402.workers.dev/mcp` |
| [FMF Tools Compat APIs: OpenWeather-, Mapbox- and EDGAR-compatible routes at 1/3…](https://mpp-compat.fmf-x402.workers.dev/docs) | Drop-in OpenWeather / Mapbox / SEC EDGAR compatible routes | $0.001–$0.003 | 9 | No | Tempo MPP + Base x402 | [mpp-compat.md](mpp-compat.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-compat.html) | `https://mpp-compat.fmf-x402.workers.dev/mcp` |
| [Crypto Tax Calculator (MPP + x402): capital gains, cost basis, Form 8949, Canada…](https://mpp-cryptotax.fmf-x402.workers.dev/docs) | Crypto tax: gains, Form 8949, Canada ACB/Schedule 3 | $0.01–$0.1 | 5 | No | Tempo MPP + Base x402 | [mpp-cryptotax.md](mpp-cryptotax.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-cryptotax.html) | `https://mpp-cryptotax.fmf-x402.workers.dev/mcp` |
| [FMF Tools Doc Tools: pay-per-call PDF, OCR and speech-to-text (no API key, MPP)](https://mpp-docs.fmf-x402.workers.dev/docs) | Documents: PDF, OCR, DOCX, audio to Markdown | $0.001–$0.05 | 20 | No | Tempo MPP + Base x402 | [mpp-docs.md](mpp-docs.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-docs.html) | `https://mpp-docs.fmf-x402.workers.dev/mcp` |
| [FMF Tools Domain & Web Checks: one-call domain health report, RDAP WHOIS, domain…](https://mpp-domain.fmf-x402.workers.dev/docs) | Domain health: WHOIS/RDAP, age, availability, headers, SPF/DMARC | $0.001–$0.005 | 7 | No | Tempo MPP + Base x402 | [mpp-domain.md](mpp-domain.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-domain.html) | `https://mpp-domain.fmf-x402.workers.dev/mcp` |
| [FMF Tools Research: pay-per-call papers, FDA labels, trials and LEI (no API key…](https://mpp-research.fmf-x402.workers.dev/docs) | Research data: papers/DOI, FDA labels, recalls, clinical trials, LEI | $0.001–$0.003 | 8 | No | Tempo MPP + Base x402 | [mpp-research.md](mpp-research.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-research.html) | `https://mpp-research.fmf-x402.workers.dev/mcp` |
| [FMF Tools STT: Deepgram-compatible speech-to-text at $0.008 (no API key, MPP)](https://mpp-stt.fmf-x402.workers.dev/docs) | Speech-to-text (Deepgram-compatible) | $0.008 | 2 | No | Tempo MPP + Base x402 | [mpp-stt.md](mpp-stt.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-stt.html) | `https://mpp-stt.fmf-x402.workers.dev/mcp` |
| [FMF Tools Utilities: pay-per-call DNS, RDAP/WHOIS, SSL, IP/ASN, HTTP headers…](https://mpp-tools.fmf-x402.workers.dev/docs) | Utilities: DNS, RDAP, SSL, IP, email verify, geo, QR, math, tech detect, Tempo | $0.001–$0.003 | 51 | No | Tempo MPP + Base x402 | [mpp-tools.md](mpp-tools.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-tools.html) | `https://mpp-tools.fmf-x402.workers.dev/mcp` |
| [FMF Tools Dev & Data Utils: IBAN, GTIN, ISIN, crypto addresses, JWT, hashes…](https://mpp-utils.fmf-x402.workers.dev/docs) | Dev & data utils: IBAN, GTIN, ISIN, crypto addresses, JWT, hashes, cron, CSV | $0.001 | 19 | No | Tempo MPP + Base x402 | [mpp-utils.md](mpp-utils.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-utils.html) | `https://mpp-utils.fmf-x402.workers.dev/mcp` |
| [FMF Tools Wallet Intel: x402 seller revenue check, wallet flows, snapshots on…](https://mpp-walletintel.fmf-x402.workers.dev/docs) | Base wallet intel and x402 seller revenue check | $0.003–$0.02 | 3 | No | Tempo MPP + Base x402 | [mpp-walletintel.md](mpp-walletintel.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mpp-walletintel.html) | `https://mpp-walletintel.fmf-x402.workers.dev/mcp` |
| [MTG Sim — Magic: The Gathering simulator for your AI: goldfish, mulligan & draw…](https://mtg-sim.fmf-x402.workers.dev/docs) | Magic: The Gathering simulator | $0.001–$0.003 | 3 | No | Tempo MPP + Base x402 | [mtg-sim.md](mtg-sim.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/mtg-sim.html) | `https://mtg-sim.fmf-x402.workers.dev/mcp` |
| [FMF Tools Package Check: is it safe to install this npm or PyPI package, right…](https://npm-pre-install-report.fmf-x402.workers.dev/docs) | Is it safe to install this npm/PyPI package? | $0.005 | 2 | No | Tempo MPP + Base x402 | [npm-pre-install-report.md](npm-pre-install-report.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/npm-pre-install-report.html) | `https://npm-pre-install-report.fmf-x402.workers.dev/mcp` |
| [One Piece Sim — One Piece Card Game simulator for your AI: goldfish, DON!!…](https://onepiece-sim.fmf-x402.workers.dev/docs) | One Piece Card Game simulator | $0.001–$0.003 | 3 | No | Tempo MPP + Base x402 | [onepiece-sim.md](onepiece-sim.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/onepiece-sim.html) | `https://onepiece-sim.fmf-x402.workers.dev/mcp` |
| [Pokémon TCG Sim — Pokémon TCG simulator for your AI: goldfish, mulligan, prize…](https://pokemon-tcg-sim.fmf-x402.workers.dev/docs) | Pokémon TCG simulator | $0.001–$0.003 | 3 | No | Tempo MPP + Base x402 | [pokemon-tcg-sim.md](pokemon-tcg-sim.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/pokemon-tcg-sim.html) | `https://pokemon-tcg-sim.fmf-x402.workers.dev/mcp` |
| [FMF Vulnerability Lookup](https://vuln-lookup.fmf-x402.workers.dev/docs) | Package vulnerability lookup (OSV-backed) | $0.001–$0.003 | 3 | No | Tempo MPP + Base x402 | [vuln-lookup.md](vuln-lookup.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/vuln-lookup.html) | `https://vuln-lookup.fmf-x402.workers.dev/mcp` |
| [Yu-Gi-Oh Sim — Yu-Gi-Oh! simulator for your AI: goldfish, combo odds, hand-trap…](https://yugioh-sim.fmf-x402.workers.dev/docs) | Yu-Gi-Oh! simulator | $0.001–$0.003 | 4 | No | Tempo MPP + Base x402 | [yugioh-sim.md](yugioh-sim.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/yugioh-sim.html) | `https://yugioh-sim.fmf-x402.workers.dev/mcp` |
| [FMF Recipes: paid-API recipes for agents (x402 + MPP)](https://agent-recipes.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.001–$0.005 | 5 | No | Tempo MPP + Base x402 | [agent-recipes.md](agent-recipes.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/agent-recipes.html) | `https://agent-recipes.fmf-x402.workers.dev/mcp` |
| [Bachelor Party Activity Finder](https://bachelor-party-activity-finder.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.03 | 1 | No | Tempo MPP + Base x402 | [bachelor-party-activity-finder.md](bachelor-party-activity-finder.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/bachelor-party-activity-finder.html) | `https://bachelor-party-activity-finder.fmf-x402.workers.dev/mcp` |
| [Bachelor Party Itinerary Builder](https://bachelor-party-itinerary-builder.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.5 | 1 | No | Tempo MPP + Base x402 | [bachelor-party-itinerary-builder.md](bachelor-party-itinerary-builder.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/bachelor-party-itinerary-builder.html) | `https://bachelor-party-itinerary-builder.fmf-x402.workers.dev/mcp` |
| [Black Friday Deal Monitor](https://black-friday-deal-monitor.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.01 | 1 | No | Tempo MPP + Base x402 | [black-friday-deal-monitor.md](black-friday-deal-monitor.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/black-friday-deal-monitor.html) | `https://black-friday-deal-monitor.fmf-x402.workers.dev/mcp` |
| [Black Friday Deals Finder](https://black-friday-deals.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.003 | 1 | No | Tempo MPP + Base x402 | [black-friday-deals.md](black-friday-deals.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/black-friday-deals.html) | `https://black-friday-deals.fmf-x402.workers.dev/mcp` |
| [Claim Quote Checker](https://claim-quote-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [claim-quote-checker.md](claim-quote-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/claim-quote-checker.html) | `https://claim-quote-checker.fmf-x402.workers.dev/mcp` |
| [Consent Revocation Checker](https://consent-revocation-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [consent-revocation-checker.md](consent-revocation-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/consent-revocation-checker.html) | `https://consent-revocation-checker.fmf-x402.workers.dev/mcp` |
| [Deadline SLA Clock](https://deadline-sla-clock.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.001 | 1 | No | Tempo MPP + Base x402 | [deadline-sla-clock.md](deadline-sla-clock.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/deadline-sla-clock.html) | `https://deadline-sla-clock.fmf-x402.workers.dev/mcp` |
| [Docs vs Live Checker](https://docs-vs-live-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [docs-vs-live-checker.md](docs-vs-live-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/docs-vs-live-checker.html) | `https://docs-vs-live-checker.fmf-x402.workers.dev/mcp` |
| [ETag Contract Tester](https://etag-contract-tester.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [etag-contract-tester.md](etag-contract-tester.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/etag-contract-tester.html) | `https://etag-contract-tester.fmf-x402.workers.dev/mcp` |
| [FMF Credits: prepaid credits + API keys for FMF Tools](https://fmf-credits.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $1–$20 | 3 | No | Tempo MPP + Base x402 | [fmf-credits.md](fmf-credits.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/fmf-credits.html) | `https://fmf-credits.fmf-x402.workers.dev/mcp` |
| [Honest Price Checker](https://honest-price-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [honest-price-checker.md](honest-price-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/honest-price-checker.html) | `https://honest-price-checker.fmf-x402.workers.dev/mcp` |
| [HTTP Failure Classifier](https://http-failure-classifier.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [http-failure-classifier.md](http-failure-classifier.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/http-failure-classifier.html) | `https://http-failure-classifier.fmf-x402.workers.dev/mcp` |
| [Idempotency Replay Checker](https://idempotency-replay-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [idempotency-replay-checker.md](idempotency-replay-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/idempotency-replay-checker.html) | `https://idempotency-replay-checker.fmf-x402.workers.dev/mcp` |
| [Landed Receipt Checker](https://landed-receipt-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [landed-receipt-checker.md](landed-receipt-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/landed-receipt-checker.html) | `https://landed-receipt-checker.fmf-x402.workers.dev/mcp` |
| [Must-Fail Fixture Replay](https://must-fail-fixture-replay.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [must-fail-fixture-replay.md](must-fail-fixture-replay.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/must-fail-fixture-replay.html) | `https://must-fail-fixture-replay.fmf-x402.workers.dev/mcp` |
| [Nested Create ID Locator](https://nested-create-id-locator.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.001 | 1 | No | Tempo MPP + Base x402 | [nested-create-id-locator.md](nested-create-id-locator.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/nested-create-id-locator.html) | `https://nested-create-id-locator.fmf-x402.workers.dev/mcp` |
| [Order Export Reconciler](https://order-export-reconciler.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.001 | 1 | No | Tempo MPP + Base x402 | [order-export-reconciler.md](order-export-reconciler.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/order-export-reconciler.html) | `https://order-export-reconciler.fmf-x402.workers.dev/mcp` |
| [Pagination Completeness Checker](https://pagination-completeness-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [pagination-completeness-checker.md](pagination-completeness-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/pagination-completeness-checker.html) | `https://pagination-completeness-checker.fmf-x402.workers.dev/mcp` |
| [Persistent Auditable Memory](https://persistent-auditable-memory.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [persistent-auditable-memory.md](persistent-auditable-memory.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/persistent-auditable-memory.html) | `https://persistent-auditable-memory.fmf-x402.workers.dev/mcp` |
| [Problem Detail Extension Checker](https://problem-detail-extension-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [problem-detail-extension-checker.md](problem-detail-extension-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/problem-detail-extension-checker.html) | `https://problem-detail-extension-checker.fmf-x402.workers.dev/mcp` |
| [Public URL Vantage Report](https://public-url-vantage-report.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [public-url-vantage-report.md](public-url-vantage-report.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/public-url-vantage-report.html) | `https://public-url-vantage-report.fmf-x402.workers.dev/mcp` |
| [Retry Budget Guard](https://retry-budget-guard.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [retry-budget-guard.md](retry-budget-guard.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/retry-budget-guard.html) | `https://retry-budget-guard.fmf-x402.workers.dev/mcp` |
| [FMF Tools Shoe Count](https://shoe-count.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.001 | 3 | No | Tempo MPP + Base x402 | [shoe-count.md](shoe-count.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/shoe-count.html) | `https://shoe-count.fmf-x402.workers.dev/mcp` |
| [Soft-404 Link Classifier](https://soft-404-link-classifier.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [soft-404-link-classifier.md](soft-404-link-classifier.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/soft-404-link-classifier.html) | `https://soft-404-link-classifier.fmf-x402.workers.dev/mcp` |
| [Source Freshness Checker](https://source-freshness-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.001 | 1 | No | Tempo MPP + Base x402 | [source-freshness-checker.md](source-freshness-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/source-freshness-checker.html) | `https://source-freshness-checker.fmf-x402.workers.dev/mcp` |
| [Stable Payload Pin](https://stable-payload-pin.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [stable-payload-pin.md](stable-payload-pin.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/stable-payload-pin.html) | `https://stable-payload-pin.fmf-x402.workers.dev/mcp` |
| [Structured File Diff](https://structured-file-diff.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.001 | 1 | No | Tempo MPP + Base x402 | [structured-file-diff.md](structured-file-diff.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/structured-file-diff.html) | `https://structured-file-diff.fmf-x402.workers.dev/mcp` |
| [Symbol at Version Lookup](https://symbol-at-version-lookup.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.005 | 1 | No | Tempo MPP + Base x402 | [symbol-at-version-lookup.md](symbol-at-version-lookup.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/symbol-at-version-lookup.html) | `https://symbol-at-version-lookup.fmf-x402.workers.dev/mcp` |
| [Timezone Instant Checker](https://timezone-instant-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [timezone-instant-checker.md](timezone-instant-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/timezone-instant-checker.html) | `https://timezone-instant-checker.fmf-x402.workers.dev/mcp` |
| [Truncated Tool Output Checker](https://truncated-tool-output-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.001 | 1 | No | Tempo MPP + Base x402 | [truncated-tool-output-checker.md](truncated-tool-output-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/truncated-tool-output-checker.html) | `https://truncated-tool-output-checker.fmf-x402.workers.dev/mcp` |
| [Untrusted Instruction Detector](https://untrusted-instruction-detector.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [untrusted-instruction-detector.md](untrusted-instruction-detector.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/untrusted-instruction-detector.html) | `https://untrusted-instruction-detector.fmf-x402.workers.dev/mcp` |
| [Verifiable Handoff Receipt](https://verifiable-handoff-receipt.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [verifiable-handoff-receipt.md](verifiable-handoff-receipt.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/verifiable-handoff-receipt.html) | `https://verifiable-handoff-receipt.fmf-x402.workers.dev/mcp` |
| [Webhook Delivery Receipt](https://webhook-delivery-receipt.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [webhook-delivery-receipt.md](webhook-delivery-receipt.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/webhook-delivery-receipt.html) | `https://webhook-delivery-receipt.fmf-x402.workers.dev/mcp` |
| [Write Read-Back Checker](https://write-read-back-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [write-read-back-checker.md](write-read-back-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/write-read-back-checker.html) | `https://write-read-back-checker.fmf-x402.workers.dev/mcp` |
| [x402 Facilitator and Pay-To Checker](https://x402-facilitator-and-pay-to-checker.fmf-x402.workers.dev/docs) | Agent reliability and utility checks | $0.002 | 1 | No | Tempo MPP + Base x402 | [x402-facilitator-and-pay-to-checker.md](x402-facilitator-and-pay-to-checker.md) · [html](https://geminigeorge22.github.io/mpp-api-comparisons/x402-facilitator-and-pay-to-checker.html) | `https://x402-facilitator-and-pay-to-checker.fmf-x402.workers.dev/mcp` |

## FMF MPP ↔ publicrecords Apify Actor overlaps (two avenues, one comparator)

These FMF MPP services overlap with Actors published by `publicrecords` on Apify. Each comparator page shows both avenues: MPP/x402 (no account) and the Apify Actor (Apify account + token, Apify billing).

| FMF MPP service | publicrecords Apify Actor(s) | Comparator |
|---|---|---|
| etsy-movers | [etsy-shop-velocity](https://apify.com/publicrecords/etsy-shop-velocity) | [etsy-movers.md](etsy-movers.md) |
| fmf-read | [url-to-markdown](https://apify.com/publicrecords/url-to-markdown), [pdf-docx-to-markdown](https://apify.com/publicrecords/pdf-docx-to-markdown) | [fmf-read.md](fmf-read.md) |
| mpp-agent-data | [url-to-markdown](https://apify.com/publicrecords/url-to-markdown), [wikipedia-search](https://apify.com/publicrecords/wikipedia-search) | [mpp-agent-data.md](mpp-agent-data.md) |
| mpp-biz | [phone-number-validator](https://apify.com/publicrecords/phone-number-validator) | [mpp-biz.md](mpp-biz.md) |
| mpp-browser | [js-page-to-markdown](https://apify.com/publicrecords/js-page-to-markdown) | [mpp-browser.md](mpp-browser.md) |
| mpp-docs | [pdf-docx-to-markdown](https://apify.com/publicrecords/pdf-docx-to-markdown), [audio-file-transcriber](https://apify.com/publicrecords/audio-file-transcriber) | [mpp-docs.md](mpp-docs.md) |
| mpp-domain | [dns-lookup](https://apify.com/publicrecords/dns-lookup), [email-verifier](https://apify.com/publicrecords/email-verifier), [tech-stack-detector](https://apify.com/publicrecords/tech-stack-detector) | [mpp-domain.md](mpp-domain.md) |
| mpp-research | [crossref-papers-doi-lookup](https://apify.com/publicrecords/crossref-papers-doi-lookup) | [mpp-research.md](mpp-research.md) |
| mpp-stt | [audio-file-transcriber](https://apify.com/publicrecords/audio-file-transcriber) | [mpp-stt.md](mpp-stt.md) |
| mpp-tools | [dns-lookup](https://apify.com/publicrecords/dns-lookup), [email-verifier](https://apify.com/publicrecords/email-verifier), [tech-stack-detector](https://apify.com/publicrecords/tech-stack-detector) | [mpp-tools.md](mpp-tools.md) |
| mpp-utils | [phone-number-validator](https://apify.com/publicrecords/phone-number-validator) | [mpp-utils.md](mpp-utils.md) |

## Not included

- `hearthstone-sim`, `sims-refresher`, `x402-validate-vs-discovery`, `tools` (directory hub) and `mpp-tcg` (redirect) expose no paid MPP route in their live OpenAPI on 2026-11-27; `card-counter-pro-trainer` has no OpenAPI/x402 discovery. `.well-known/mpp.json` is not served by any worker (MPP routes are advertised via OpenAPI `x-payment-info` and the `mpp` list inside `/.well-known/x402`).

## Machine-readable

- Dataset JSON: https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.json
- Dataset JSONL (one row per endpoint and per competitor): https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl
- CSV: https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.csv
- Hugging Face dataset (CC0): https://huggingface.co/datasets/Publicrecords/fmf-mpp-api-comparisons
- llms.txt: https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt · llms-full.txt: https://geminigeorge22.github.io/mpp-api-comparisons/llms-full.txt
- FMF directory hub: https://tools.fmf-x402.workers.dev/ · MPP spec: https://mpp.dev/ · x402 spec: https://www.x402.org/ · MPPScan explorer: https://www.mppscan.com/

## Ecosystem context

- MPPScan homepage on 2026-11-27 reported 117 MPP servers and 109.4K transactions (all-time view) — https://www.mppscan.com/

## Method

FMF endpoints, prices and MCP tools were read live on 2026-11-27 from each worker's `/openapi.json`, `/.well-known/x402` and MCP `tools/list`. x402 amounts were checked against OpenAPI prices (307 of 307 dual-rail routes match; 3 controlplane routes are MPP-only). Competitor prices come only from the linked official pages, fetched 2026-11-27; where a price is not published we state what is. No numbers are estimated.

License: code MIT, data and text CC0-1.0.

## Category comparisons (2026-12-01)

New dated comparisons of the endpoints a real agent actually paid for, plus related gates. FMF prices on these pages come from live unpaid 402s and `/.well-known/x402` on 2026-12-01 (America/Toronto), not from the truncated `/openapi.json`. Sources: [competitors-2026-12-01.json](https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors-2026-12-01.json).

- [Embeddings for agents](https://geminigeorge22.github.io/mpp-api-comparisons/embeddings-for-agents.html) — FMF `/mpp/embeddings` at $0.001 vs OpenAI, Voyage, Cohere Embed 5, Google Gemini Embedding. Locales: [es](https://geminigeorge22.github.io/mpp-api-comparisons/es/embeddings-for-agents.html), [pt](https://geminigeorge22.github.io/mpp-api-comparisons/pt/embeddings-for-agents.html), [de](https://geminigeorge22.github.io/mpp-api-comparisons/de/embeddings-for-agents.html), [fr](https://geminigeorge22.github.io/mpp-api-comparisons/fr/embeddings-for-agents.html), [ja](https://geminigeorge22.github.io/mpp-api-comparisons/ja/embeddings-for-agents.html), [zh](https://geminigeorge22.github.io/mpp-api-comparisons/zh/embeddings-for-agents.html), [tr](https://geminigeorge22.github.io/mpp-api-comparisons/tr/embeddings-for-agents.html).
- [DNS lookup for agents](https://geminigeorge22.github.io/mpp-api-comparisons/dns-lookup-for-agents.html) — FMF `/mpp/dns/lookup` at $0.001 vs free resolvers and Apify bulk. Locales: [es](https://geminigeorge22.github.io/mpp-api-comparisons/es/dns-lookup-for-agents.html), [pt](https://geminigeorge22.github.io/mpp-api-comparisons/pt/dns-lookup-for-agents.html), [de](https://geminigeorge22.github.io/mpp-api-comparisons/de/dns-lookup-for-agents.html), [fr](https://geminigeorge22.github.io/mpp-api-comparisons/fr/dns-lookup-for-agents.html), [ja](https://geminigeorge22.github.io/mpp-api-comparisons/ja/dns-lookup-for-agents.html), [zh](https://geminigeorge22.github.io/mpp-api-comparisons/zh/dns-lookup-for-agents.html), [tr](https://geminigeorge22.github.io/mpp-api-comparisons/tr/dns-lookup-for-agents.html).
- [Link-check for agents](https://geminigeorge22.github.io/mpp-api-comparisons/link-check-for-agents.html) — FMF `/v1/web/link-check` at $0.01, no charge on bad input. Locales: [es](https://geminigeorge22.github.io/mpp-api-comparisons/es/link-check-for-agents.html), [tr](https://geminigeorge22.github.io/mpp-api-comparisons/tr/link-check-for-agents.html).
- [Idempotency and payment-approval gates](https://geminigeorge22.github.io/mpp-api-comparisons/idempotency-and-payment-gates.html).

Markdown sources: [docs/](https://github.com/GeminiGeorge22/mpp-api-comparisons/tree/main/docs).

