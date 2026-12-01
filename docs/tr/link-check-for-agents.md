# 40 URL’ye kadar bağlantı kontrolü, çağrı başı 0,01 USD

`https://fmf-proof.fmf-x402.workers.dev/v1/web/link-check` 2026-12-01’de **0,01 USD** (OpenAPI ve doğru `urls` gövdesiyle 402). `?test=1` sabit örnektir. Yanlış alan adı (`url` tekil) `charged: false` döndü, 402 yok.

Kendi tarayıcınız varsa bunu almayın. Dış SaaS kırık-bağlantı API’lerinin resmi birim fiyatını bugün net okuyamadık, uydurmuyoruz.

```bash
curl -sS 'https://fmf-proof.fmf-x402.workers.dev/v1/web/link-check?test=1'
```

FMF Tools.
