# DNS-Lookup ohne API-Token, 0,001 USD — und wann 1.1.1.1 die bessere Wahl ist

Cloudflare 1.1.1.1 und Google Public DNS sind kostenlose Resolver. Wer nur einen Namen auflösen will, braucht FMF nicht. Quellen, 2026-12-01: https://developers.cloudflare.com/1.1.1.1/ · https://developers.google.com/speed/public-dns

FMF liefert eine JSON-Antwort zum Bezahlen in USDC, ohne Token: `https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup`, **0,001 USD** (402 und OpenAPI, 2026-12-01). `?test=1` ist ein festes Sample für `example.com`, keine Live-Abfrage.

Der Apify-Actor `publicrecords/dns-lookup` steht **ab 0,56 USD / 1.000 Domains** (https://apify.com/publicrecords/dns-lookup). Das ist im "from"-Preis günstiger pro Domain und für große Listen gebaut. **Den Actor betreiben wir selbst (publicrecords).** WhoisXML: offizielle Preistabelle am 2026-12-01 nicht lesbar, daher keine Zahl.

```bash
curl -sS 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup?test=1'
```

MCP: `https://mpp-tools.fmf-x402.workers.dev/mcp`. FMF Tools.
