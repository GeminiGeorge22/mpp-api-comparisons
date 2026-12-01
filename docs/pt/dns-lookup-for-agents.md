# DNS JSON para um agente, sem token da Apify

Resolvers públicos são de graça (Cloudflare 1.1.1.1, Google Public DNS — docs oficiais lidas em 2026-12-01). Usa-os quando só precisas de resolver um nome.

O endpoint FMF `https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup` custa **US$ 0,001 por chamada** (402 e OpenAPI, 2026-12-01). `?test=1` devolve um sample fixo de `example.com`, sem cobrança.

O Actor Apify `publicrecords/dns-lookup` está **a partir de US$ 0,56 / 1.000 domínios** (https://apify.com/publicrecords/dns-lookup, mesma data). É mais barato por domínio no preço "from" e serve listas grandes. **Também é nosso (publicrecords).** Se já tens conta Apify, usa o Actor para volume. WhoisXML tem API paga; a tabela oficial de preços não era legível hoje, por isso não citamos valores.

```bash
curl -sS 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup?test=1'
```

MCP: `https://mpp-tools.fmf-x402.workers.dev/mcp`. FMF Tools.
