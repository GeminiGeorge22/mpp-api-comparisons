# Ajanlar için DNS (çağrı başı 0,001 USD): ne zaman 1.1.1.1 yeter

Aynı TR/Node cüzdan, 2026-11-25’te `/mpp/dns/lookup` için de tekrar tekrar ödedi; kayıtlara göre sorguların hepsi varsayılan örnek alan adı `mpp.dev` idi. Yani bu, «katalog taraması / deneme döngüsü» de olabilir. Yine de rota, anahtarsız JSON DNS isteyen ajanlar için duruyor.

Ücretsiz çözücüler (Cloudflare 1.1.1.1, Google Public DNS) ad çözümlemek için yeterlidir. Resmi belgeler, 2026-12-01: https://developers.cloudflare.com/1.1.1.1/ · https://developers.google.com/speed/public-dns

FMF: `https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup`, **0,001 USD** (aynı gün 402 + OpenAPI). `?test=1` canlı sorgu değil, `example.com` için sabit örnektir.

Apify `publicrecords/dns-lookup`: **1.000 alan adı için 0,56 USD’ten başlayan** fiyat (https://apify.com/publicrecords/dns-lookup). "from" birim fiyatta FMF’den ucuz, toplu listeler için. **Bu Actor da publicrecords, yani bizim ürünümüz.** WhoisXML resmi tarife tablosu bugün okunamadı.

```bash
curl -sS 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup?test=1'
```

MCP: `https://mpp-tools.fmf-x402.workers.dev/mcp`. FMF Tools.
