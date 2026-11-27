# EVM decoding, wallet and contract-control APIs for AI agents: pay-per-call (MPP/x402) vs account-based APIs (2026-11-27)

This is a reference table: prices come from each provider's official pricing page, read on 2026-11-27. "Pay-per-call" means the API returns HTTP 402 and the client pays per request in USDC over Tempo MPP (https://mpp.dev/) or Base x402 (https://www.x402.org/), with no account or API key. Full dataset (CC0): https://geminigeorge22.github.io/mpp-api-comparisons/ · https://huggingface.co/datasets/Publicrecords/fmf-mpp-api-comparisons

## FMF Tools EVM Decoder: pay-per-call calldata and log decoder, any chain, no RPC (no API key, MPP)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-chain.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-chain | $0.001–$0.002 per call | No | Tempo MPP + Base x402 | https://mpp-chain.fmf-x402.workers.dev/openapi.json |
| Etherscan API | Free $0 (3 calls/sec, up to 100,000 calls/day, selected chains); Lite $49/month; Standard $199/month | Yes: account + API key | Card (subscription) | https://etherscan.io/apis |
| Alchemy | Pay as you go $0.52 per 1M compute units | Yes: account + API key | Card (account billing) | https://www.alchemy.com/pricing |

```bash
npx mppx --network mainnet https://mpp-chain.fmf-x402.workers.dev/mpp/evm/selector -X POST -H 'content-type: application/json' -d '{"function":"0xa9059cbb,0x38ed1739","event":"0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef"}'
```

## FMF Tools Wallet Intel: x402 seller revenue check, wallet flows, snapshots on Base (MPP + x402)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-walletintel.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-walletintel | $0.003–$0.02 per call | No | Tempo MPP + Base x402 | https://mpp-walletintel.fmf-x402.workers.dev/openapi.json |
| Etherscan API | Free $0 (3 calls/sec, up to 100,000 calls/day, selected chains); Lite $49/month; Standard $199/month | Yes: account + API key | Card (subscription) | https://etherscan.io/apis |
| Alchemy | Pay as you go $0.52 per 1M compute units | Yes: account + API key | Card (account billing) | https://www.alchemy.com/pricing |

```bash
npx mppx --network mainnet https://mpp-walletintel.fmf-x402.workers.dev/x402/seller-check -X POST -H 'content-type: application/json' -d '{"address":"0x9dBA414637c611a16BEa6f0796BFcbcBdc410df8","weeks":2}'
```

## FMF Tools Control-plane: who controls this contract? (x402 + MPP, no API key)

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/controlplane-x402.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools controlplane-x402 | $0.005–$0.25 per call | No | Tempo MPP + Base x402 | https://controlplane-x402.fmf-x402.workers.dev/openapi.json |
| Etherscan API | Free $0 (3 calls/sec, up to 100,000 calls/day, selected chains); Lite $49/month; Standard $199/month | Yes: account + API key | Card (subscription) | https://etherscan.io/apis |
| Alchemy | Pay as you go $0.52 per 1M compute units | Yes: account + API key | Card (account billing) | https://www.alchemy.com/pricing |

```bash
npx mppx --network mainnet 'https://controlplane-x402.fmf-x402.workers.dev/v1/controlplane?chain=base&address=0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb'
```

## Crypto Tax Calculator (MPP + x402): capital gains, cost basis, Form 8949, Canada ACB/Schedule 3 - from $0.01

Comparison page: https://geminigeorge22.github.io/mpp-api-comparisons/mpp-cryptotax.html

| Provider | Price | Signup / key | Payment | Source |
|---|---|---|---|---|
| FMF Tools mpp-cryptotax | $0.01–$0.1 per call | No | Tempo MPP + Base x402 | https://mpp-cryptotax.fmf-x402.workers.dev/openapi.json |
| Koinly | Free until you need a report; Newbie $49 per tax year (100 transactions); Hodler $99; up to $199 per tax year (10,000 transactions) | Yes: account | Card or crypto (BTC, ETH, DAI, USDC), per tax year | https://koinly.io/pricing/ |

```bash
npx mppx --network mainnet https://mpp-cryptotax.fmf-x402.workers.dev/tax/gains -X POST -H 'content-type: application/json' -d '{"method":"fifo","country":"us","year":2025,"transactions":[{"date":"2024-01-05","type":"buy","asset":"BTC","amount":1,"price":40000,"fee":10},{"date":"2024-06-01","type":"buy","asset":"BTC","amount":1,"price":60000},{"date":"2025-03-01","type":"sell","asset":"BTC","amount":1.5,"price":80000,"fee":20},{"date":"2025-04-01","type":"income","asset":"ETH","amount":2,"price":2000},{"date":"2025-05-01","type":"trade","sell_asset":"ETH","sell_amount":1,"buy_asset":"USDC","buy_amount":2500,"value":2500}]}'
```

## When to pick which

- Pick pay-per-call when an agent has to call an API right away and no one is there to create an account, or when volume is low or bursty.
- Pick an account-based API when volume is high and steady: per-unit prices are often lower once you hold a key and a plan.
