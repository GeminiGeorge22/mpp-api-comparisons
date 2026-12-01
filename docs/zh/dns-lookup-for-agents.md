# 给 agent 的按次 DNS JSON（0.001 USD），以及什么时候该用免费解析器

只需解析域名时，请用免费公共解析器：Cloudflare 1.1.1.1、Google Public DNS（官方文档，2026-12-01，https://developers.cloudflare.com/1.1.1.1/ 、https://developers.google.com/speed/public-dns）。

FMF `https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup` 当日 402 与 OpenAPI 均为 **每次 0.001 USD**。`?test=1` 返回 `example.com` 的固定样本，不是实时查询。

Apify Actor `publicrecords/dns-lookup` 标价为 **每 1,000 个域名 0.56 USD 起**（https://apify.com/publicrecords/dns-lookup）。按 "from" 单价比 FMF 便宜，适合大批量。**该 Actor 同属 publicrecords，即我们自己的产品。** WhoisXML 官方价目表当日无法读出，故不引用第三方数字。

本页同样只放在国际文档源，不作大陆论坛报价。

```bash
curl -sS 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup?test=1'
```

MCP：`https://mpp-tools.fmf-x402.workers.dev/mcp`。FMF Tools。
