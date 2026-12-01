# エージェント向け DNS JSON（1回 0.001 USD）と、無料リゾルバ・一括APIの使い分け

名前解決だけなら Cloudflare 1.1.1.1 と Google Public DNS は無料である（公式ドキュメント、2026-12-01: https://developers.cloudflare.com/1.1.1.1/ · https://developers.google.com/speed/public-dns）。

FMF の `https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup` は **1回 0.001 USD**（同日の 402 と OpenAPI）。`?test=1` は `example.com` の固定サンプルで、ライブ照会ではない。

Apify の `publicrecords/dns-lookup` は **1,000ドメインあたり 0.56 USD から**（https://apify.com/publicrecords/dns-lookup）。「from」単価では FMF より安く、大量リスト向け。**この Actor も publicrecords（当社側）の製品である。** WhoisXML の公式料金表は本日読めなかったため、金額は記載しない。

```bash
curl -sS 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup?test=1'
```

MCP: `https://mpp-tools.fmf-x402.workers.dev/mcp`。FMF Tools。
