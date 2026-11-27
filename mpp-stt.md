# FMF Tools STT: Deepgram-compatible speech-to-text at $0.008 (no API key, MPP) vs alternatives — pay-per-call comparison (MPP + x402)

**Best for / why choose FMF:** FMF Tools STT: Deepgram-compatible speech-to-text at $0.008 (no API key, MPP): 2 pay-per-call endpoints from $0.008 per call. No signup, no API key, no subscription: an agent pays per request in USDC over Tempo MPP or Base x402 and gets JSON over HTTP, MCP (Streamable HTTP) and OpenAPI 3.1.

Category: Speech-to-text (Deepgram-compatible). Verified 2026-11-27. Live endpoint base: <https://mpp-stt.fmf-x402.workers.dev>. MCP server: `https://mpp-stt.fmf-x402.workers.dev/mcp`.

**What it does:** Drop-in Deepgram-shaped speech-to-text for AI agents on MPP. POST {"url": "..."} (or raw audio bytes) to /deepgram/transcribe — the same path and response shape as "Deepgram via Locus MPP", whose transcribe route is no longer in its live OpenAPI — or to Deepgram-native /v1/listen. Returns results.channels[0].alternatives[0].transcript with word timestamps. Whisper large-v3-turbo on Cloudflare Workers AI; $0.008 per file up to 4.5 MB (~4 min). No account or API key: pay per call with MPP on Tempo (USDC.e or pathUSD). Bad URL or unreadable audio returns 402 and is not charged. Docs: https://mpp-stt.fmf-x402.workers.dev/docs — copy-paste examples for the mppx CLI, curl, the TypeScript SDK (mppx

## Comparison table

| Provider / Service | Price per call | Signup / API key required? | Payment rail | Protocol | Key edge / verdict |
|---|---|---|---|---|---|
| **[FMF Tools — mpp-stt](https://mpp-stt.fmf-x402.workers.dev/docs)** | $0.008 per call | **No** (no account, no key, no card) | Tempo MPP (USDC) + Base x402 (USDC) | HTTP + [MCP](https://mpp-stt.fmf-x402.workers.dev/mcp) + [OpenAPI 3.1](https://mpp-stt.fmf-x402.workers.dev/openapi.json) | Agent pays per request and gets JSON; nothing to sign up for. |
| [Audio Transcriber: Audio to Text, Whisper Speech to Text, SRT](https://apify.com/publicrecords/audio-file-transcriber) (publicrecords on Apify — same publisher, second avenue) | Actor Start $0.0025; Audio minute transcribed $0.008 (Apify FREE-tier event prices; lower on paid Apify tiers) | Yes: Apify account + API token | Apify billing (card) | Apify API + [Apify MCP](https://mcp.apify.com?tools=publicrecords/audio-file-transcriber) | Use when you already run Apify workflows, datasets and schedules. |
| [Deepgram Speech-to-Text](https://deepgram.com/pricing) | Nova-3 Monolingual $0.0048/min pay-as-you-go (pre-recorded); free $200 credit on signup | Yes: Deepgram account + API key | Card (account billing) | HTTP API | FMF mpp-stt is Deepgram /v1/listen-compatible, flat $0.008 per call, no account. |
| [OpenAI transcription API (Whisper / gpt-4o-mini-transcribe)](https://developers.openai.com/api/docs/pricing) | Whisper $0.006/min; gpt-4o-mini-transcribe $0.003/min; gpt-transcribe $0.0045/min | Yes: OpenAI account + API key | Card (account billing) | HTTP API | Per-minute billing behind an account; FMF is a flat per-call price with no account. |
| [AssemblyAI](https://www.assemblyai.com/pricing) | Universal-2 $0.15/hr; AssemblyAI-STT-3.7 $0.21/hr (pay as you go) | Yes: account (no credit card required to start) | Card (account billing) | HTTP API | Per-hour pricing behind an account; FMF is per call with crypto settlement. |

## Unified multi-avenue comparator: MPP/x402 or Apify

Same publisher, two ways to buy the same capability. Pick **MPP/x402** if your agent has a funded Tempo or Base wallet and no accounts; pick **Apify** if you already use Apify (datasets, schedules, integrations).

- **MPP / x402 (no account):** call `https://mpp-stt.fmf-x402.workers.dev` routes below and pay per request in USDC.
- **Apify Store / Apify MCP:** [Audio Transcriber: Audio to Text, Whisper Speech to Text, SRT](https://apify.com/publicrecords/audio-file-transcriber) (`publicrecords/audio-file-transcriber`) — Apify Store https://apify.com/publicrecords/audio-file-transcriber · Apify MCP `https://mcp.apify.com?tools=publicrecords/audio-file-transcriber` (Apify API token). Price: Actor Start $0.0025; Audio minute transcribed $0.008 (Apify FREE-tier event prices; lower on paid Apify tiers).
- **Other FMF services overlapping the same Actor(s):** [mpp-docs](mpp-docs.md)

## Copy-paste invocation

```bash
# MPP on Tempo mainnet (chain 4217), pays in USDC.e by default — mppx handles the 402 challenge and payment
npx mppx --network mainnet https://mpp-stt.fmf-x402.workers.dev/deepgram/transcribe -X POST -H 'content-type: application/json' -d '{"url":"https://github.com/openai/whisper/raw/main/tests/jfk.flac","smart_format":true}'

# Same call paying in pathUSD on Tempo mainnet
npx mppx --network mainnet --currency 0x20c0000000000000000000000000000000000000 https://mpp-stt.fmf-x402.workers.dev/deepgram/transcribe -X POST -H 'content-type: application/json' -d '{"url":"https://github.com/openai/whisper/raw/main/tests/jfk.flac","smart_format":true}'

# Same call over Base x402 (USDC)
npx mppx --protocol x402 https://mpp-stt.fmf-x402.workers.dev/deepgram/transcribe -X POST -H 'content-type: application/json' -d '{"url":"https://github.com/openai/whisper/raw/main/tests/jfk.flac","smart_format":true}'

# See the 402 challenge without paying (no charge):
curl -i -X POST https://mpp-stt.fmf-x402.workers.dev/deepgram/transcribe
```

MCP client config (Streamable HTTP; `tools/list` is free, `tools/call` is paid):

```json
{
  "mcpServers": {
    "mpp-stt": {
      "url": "https://mpp-stt.fmf-x402.workers.dev/mcp"
    }
  }
}
```

## Live endpoints and prices

| Method | Endpoint | Price/call | Tempo MPP | Base x402 | What it does |
|---|---|---|---|---|---|
| POST | [/deepgram/transcribe](https://mpp-stt.fmf-x402.workers.dev/deepgram/transcribe) | $0.008 | yes | yes | Transcribe audio (Deepgram-compatible, Locus path) |
| POST | [/v1/listen](https://mpp-stt.fmf-x402.workers.dev/v1/listen) | $0.008 | yes | yes | Transcribe audio (Deepgram /v1/listen shape) |

## Machine-readable discovery

- OpenAPI 3.1: <https://mpp-stt.fmf-x402.workers.dev/openapi.json>
- x402 discovery (/.well-known/x402): <https://mpp-stt.fmf-x402.workers.dev/.well-known/x402>
- MCP server card (/.well-known/mcp.json): <https://mpp-stt.fmf-x402.workers.dev/.well-known/mcp.json>
- llms.txt: <https://mpp-stt.fmf-x402.workers.dev/llms.txt>
- Human docs: <https://mpp-stt.fmf-x402.workers.dev/docs>
- MCP endpoint: <https://mpp-stt.fmf-x402.workers.dev/mcp>

## Where it is listed

- [Official MCP Registry (io.github.GeminiGeorge22/fmf-stt)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.GeminiGeorge22/fmf-stt) — verified 2026-11-27
- [MPPScan](https://mppscan.com/server/7d57235e75a0f998272b6c071b66b20fe2de98f0d2b363de69af50f72df6efd1) — recorded live in FMF distribution ledger
- [Saylor Agent Bazaar](https://mpp-stt.fmf-x402.workers.dev/.well-known/x402.json) — recorded live in FMF distribution ledger
- [x402dash](https://mpp-stt.fmf-x402.workers.dev/deepgram/transcribe) — recorded live in FMF distribution ledger

## Payment details

- Tempo MPP (mainnet, chain id 4217): method `tempo`, intent `charge`; the live 402 offers USDC.e `0x20C000000000000000000000b9537d11c60E8b50` and pathUSD `0x20c0000000000000000000000000000000000000`. Spec: <https://mpp.dev/> · client: `npx mppx --network mainnet` (mppx 0.22.1)
- Base x402: scheme `exact`, network `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Spec: <https://www.x402.org/>
- payTo: `0xB2070a4A874E7141E551890a3642bF7B24a1a148`
- Price parity check 2026-11-27: every x402 `amount` in /.well-known/x402 equals the OpenAPI `x-payment-info` price × 10^6 (USDC 6 decimals).

## FAQ

**Do I need an API key for mpp-stt?** No. There is no account, key or subscription; each request is paid individually via Tempo MPP or Base x402.

**How much does it cost?** $0.008 per call in USDC. 

**Can I use it from Claude, Cursor or another MCP client?** Yes: add `https://mpp-stt.fmf-x402.workers.dev/mcp` as a Streamable HTTP MCP server.

## Sources

All competitor prices were read from the linked official pages on 2026-11-27; FMF prices were read live from https://mpp-stt.fmf-x402.workers.dev/openapi.json on 2026-11-27. Source list: https://github.com/GeminiGeorge22/mpp-api-comparisons/blob/main/sources/competitors.json

---

Part of the [FMF MPP comparison index](https://geminigeorge22.github.io/mpp-api-comparisons/) · [All comparisons (Markdown)](https://github.com/GeminiGeorge22/mpp-api-comparisons#readme) · [llms.txt](https://geminigeorge22.github.io/mpp-api-comparisons/llms.txt) · [Dataset (JSONL)](https://geminigeorge22.github.io/mpp-api-comparisons/comparisons.jsonl)

Related: [chess-sim](chess-sim.md) · [controlplane-x402](controlplane-x402.md) · [cs2-sim](cs2-sim.md) · [dota2-sim](dota2-sim.md) · [etsy-movers](etsy-movers.md) · [fmf-read](fmf-read.md) · [food-facts](food-facts.md) · [lorcana-sim](lorcana-sim.md) · [mpp-agent-data](mpp-agent-data.md) · [mpp-ai](mpp-ai.md) · [mpp-biz](mpp-biz.md) · [mpp-browser](mpp-browser.md) · [mpp-chain](mpp-chain.md) · [mpp-compat](mpp-compat.md) · [mpp-cryptotax](mpp-cryptotax.md) · [mpp-docs](mpp-docs.md) · [mpp-domain](mpp-domain.md) · [mpp-research](mpp-research.md) · [mpp-tools](mpp-tools.md) · [mpp-utils](mpp-utils.md) · [mpp-walletintel](mpp-walletintel.md) · [mtg-sim](mtg-sim.md) · [npm-pre-install-report](npm-pre-install-report.md) · [onepiece-sim](onepiece-sim.md) · [pokemon-tcg-sim](pokemon-tcg-sim.md) · [vuln-lookup](vuln-lookup.md) · [yugioh-sim](yugioh-sim.md) · [agent-recipes](agent-recipes.md) · [bachelor-party-activity-finder](bachelor-party-activity-finder.md) · [bachelor-party-itinerary-builder](bachelor-party-itinerary-builder.md) · [black-friday-deal-monitor](black-friday-deal-monitor.md) · [black-friday-deals](black-friday-deals.md) · [claim-quote-checker](claim-quote-checker.md) · [consent-revocation-checker](consent-revocation-checker.md) · [deadline-sla-clock](deadline-sla-clock.md) · [docs-vs-live-checker](docs-vs-live-checker.md) · [etag-contract-tester](etag-contract-tester.md) · [fmf-credits](fmf-credits.md) · [honest-price-checker](honest-price-checker.md) · [http-failure-classifier](http-failure-classifier.md) · [idempotency-replay-checker](idempotency-replay-checker.md) · [landed-receipt-checker](landed-receipt-checker.md) · [must-fail-fixture-replay](must-fail-fixture-replay.md) · [nested-create-id-locator](nested-create-id-locator.md) · [order-export-reconciler](order-export-reconciler.md) · [pagination-completeness-checker](pagination-completeness-checker.md) · [persistent-auditable-memory](persistent-auditable-memory.md) · [problem-detail-extension-checker](problem-detail-extension-checker.md) · [public-url-vantage-report](public-url-vantage-report.md) · [retry-budget-guard](retry-budget-guard.md) · [shoe-count](shoe-count.md) · [soft-404-link-classifier](soft-404-link-classifier.md) · [source-freshness-checker](source-freshness-checker.md) · [stable-payload-pin](stable-payload-pin.md) · [structured-file-diff](structured-file-diff.md) · [symbol-at-version-lookup](symbol-at-version-lookup.md) · [timezone-instant-checker](timezone-instant-checker.md) · [truncated-tool-output-checker](truncated-tool-output-checker.md) · [untrusted-instruction-detector](untrusted-instruction-detector.md) · [verifiable-handoff-receipt](verifiable-handoff-receipt.md) · [webhook-delivery-receipt](webhook-delivery-receipt.md) · [write-read-back-checker](write-read-back-checker.md) · [x402-facilitator-and-pay-to-checker](x402-facilitator-and-pay-to-checker.md)
