# Batch link-check for agents at $0.01 vs doing it yourself

**Best for:** an agent that must know whether one or several http(s) URLs are actually reachable before it cites them, pays in USDC, and should not be charged for a malformed request. **Not best for:** crawling an entire site; this route accepts 1 to 40 URLs per call.

FMF Tools Batch Link Check: `POST https://fmf-proof.fmf-x402.workers.dev/v1/web/link-check` at **$0.01 per call**. Live unpaid 402 on 2026-12-01 9:30 AM ET, with a correct `{"urls":[...]}` body, advertised `amount=10000` (6-decimal USDC) on Base. OpenAPI listed `0.01`. `?test=1` returns a fixed uncharged sample for `https://example.com/` and `https://example.org/`.

A **wrong** body (`{"url":"https://example.com"}`, singular) returned HTTP 200 with `ok:false`, `charged:false`, `error:bad_input` and no 402. That is the no-charge-on-bad-input rule in practice.

This route went live on 2026-11-30 (FMF-80). It is not in the 2026-11-27 comparison set.

## Comparison table (2026-12-01)

| Provider | Price (as published) | Signup / key? | Paid? | When they win | When FMF wins |
|---|---|---|---|---|---|
| **FMF Tools `/v1/web/link-check`** | **$0.01 per call** (1–40 URLs) | No | Yes (USDC, after sample + one free trial call per network) | — | Agent needs a settled, no-key JSON check of up to 40 URLs |
| FMF Tools Soft-404 Link Classifier (sister tool, same operator) | $0.002 per call on the 2026-11-27 comparison page (that figure was **not** re-read from a live 402 in this pass) | No | Yes | Cheaper per call if you only need a soft-404 classification and the 2026-11-27 price still holds | You need the batch link-check route specifically |
| Self-hosted crawlers / open-source link checkers | Free software, you run it | You run infrastructure | Infra cost only | Full-site crawls, custom rules, no per-call fee | You do not want to run a crawler just to check a handful of URLs |

Outside SaaS broken-link APIs (Ahrefs, commercial site auditors, and similar) are **not** given a dollar figure here. No official public per-call price table for those products was fetched and clearly readable on 2026-12-01, and this page will not invent one.

**Competitor count:** 2 practical alternatives described (one sister FMF tool, one self-hosted path). 0 outside vendors quoted, because their official unit prices were not in hand.

## Honest verdict

$0.01 is a lot more than FMF's $0.001 DNS or embeddings calls. If you already run a crawler, keep running it. If an agent has to verify a short list of links and should fail closed when a URL is dead, this is a paid, no-key option with a working free sample and a demonstrated no-charge path for bad input.

## Try it (no wallet)

```bash
curl -sS 'https://fmf-proof.fmf-x402.workers.dev/v1/web/link-check?test=1'
```

Paid call (HTTP 402 until paid). The field name is `urls` (a list), not `url`:

```bash
curl -i -X POST 'https://fmf-proof.fmf-x402.workers.dev/v1/web/link-check' \
  -H 'content-type: application/json' \
  -d '{"urls":["https://example.com/","https://example.org/"]}'
```

## Policy (what we actually observed)

- Free labelled sample, no wallet: `?test=1` (and `?sample=1` on some hosts).
- Invalid input is not charged. A malformed link-check body on 2026-12-01 returned `charged: false` and no HTTP 402.
- 402 bodies advertise one free real call per network (IPv4 address or IPv6 /64), for life; a failed call does not use it up.
- Paid calls take USDC on Base via x402 (optional Tempo MPP on many routes). Pay-to `0xB2070a4A874E7141E551890a3642bF7B24a1a148`. No account, no API key.
- Disclosure: FMF Tools runs these APIs. This page is written by FMF Tools.

## Sources

Competitor prices were read from the linked official pages on **2026-12-01** (America/Toronto). FMF prices were read the same morning from each host's `/openapi.json` and from an unpaid 402. Machine-readable source list: `sources/competitors-2026-12-01.json`. No price in this page is estimated.
