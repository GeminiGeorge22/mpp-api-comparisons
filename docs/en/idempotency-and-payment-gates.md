# Idempotency and payment-approval gates for agents

Agents that retry a write, replay a payment, or approve a 402 need checks that a free GET cannot give them. FMF Tools sells small, no-key, pay-per-call checkers for that job. This page is about **when those checkers are the right tool**, and when a platform you already pay for (Stripe, your own idempotency middleware) is the better one.

Existing English comparison pages, verified 2026-11-27 and **not rewritten here**:

- Idempotency Replay Checker — https://geminigeorge22.github.io/mpp-api-comparisons/idempotency-replay-checker.html ($0.002/call on that page)
- Write Read-Back Checker — https://geminigeorge22.github.io/mpp-api-comparisons/write-read-back-checker.html
- Landed Receipt Checker — https://geminigeorge22.github.io/mpp-api-comparisons/landed-receipt-checker.html
- x402 Facilitator and Pay-To Checker — https://geminigeorge22.github.io/mpp-api-comparisons/x402-facilitator-and-pay-to-checker.html
- Claim Quote Checker — https://geminigeorge22.github.io/mpp-api-comparisons/claim-quote-checker.html

Newer payment-approval routes (`/wallet/risk` at $0.01 and `/pay/precheck` at $0.02, live 402s on 2026-12-01) are **intentionally not marketed on this page**. A standing FMF-90 hold keeps new walletintel marketing parked until Mark has read I5b. Live prices were recorded in `sources/competitors-2026-12-01.json` only.

## Honest split

| Job | Use FMF when | Use something else when |
|---|---|---|
| "Does this third-party API honour the idempotency key it advertised?" | You do not operate the API. You need an outside replay check, paid per call, no vendor account. | You own the API: add idempotency in your own code. If you already charge through Stripe, use Stripe's idempotency keys; that is part of the Stripe integration, not a $0.002 add-on. |
| "Did my write actually land?" | The write returned 200 or timed out and you must not resend blindly. | You can read your own database or ledger directly. |
| "Is this 402 naming the facilitator and payTo I was told?" | You are about to pay a stranger's x402 offer. | You already trust the seller and have pinned the payTo yourself. |

Directory MCP (includes these checkers when they are listed): `https://tools.fmf-x402.workers.dev/mcp`. Free sample: pass `test: true` or `?test=1` on a route. Do not treat a sample as a live verdict.

We did not invent competitor unit prices for "idempotency as a service" vendors on 2026-12-01; the useful comparison is usually "your own stack" vs a one-call checker, not two paid SaaS price lists.

## Policy (what we actually observed)

- Free labelled sample, no wallet: `?test=1` (and `?sample=1` on some hosts).
- Invalid input is not charged. A malformed link-check body on 2026-12-01 returned `charged: false` and no HTTP 402.
- 402 bodies advertise one free real call per network (IPv4 address or IPv6 /64), for life; a failed call does not use it up.
- Paid calls take USDC on Base via x402 (optional Tempo MPP on many routes). Pay-to `0xB2070a4A874E7141E551890a3642bF7B24a1a148`. No account, no API key.
- Disclosure: FMF Tools runs these APIs. This page is written by FMF Tools.

## Sources

Competitor prices were read from the linked official pages on **2026-12-01** (America/Toronto). FMF prices were read the same morning from each host's `/openapi.json` and from an unpaid 402. Machine-readable source list: `sources/competitors-2026-12-01.json`. No price in this page is estimated.
