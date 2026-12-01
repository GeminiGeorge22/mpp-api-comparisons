# API anahtarı olmadan gömme vektörü: Türkiye’deki bir ajan geliştiricisi için dürüst fiyat

2026-11-25’te FMF embeddings rotasına gerçekten tekrar tekrar ödeme yapan tek dış cüzdan, bir Node istemcisinden geldi ve ülke kodu **TR** idi (Frankfurt colo). Bu sayfa o senaryo için yazıldı: kartla OpenAI / Voyage hesabı açmak sürtünmeliyse, USDC ile cüzdan üzerinden **çağrı başı 0,001 USD** ödenebilir.

FMF: `https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings`. Fiyat, 2026-12-01 Toronto saatiyle ödenmemiş 402 (`amount=1000`) ve OpenAPI’den. Ücretsiz örnek: `?test=1`. Örnekteki varsayılan model: bge-m3, 1024 boyut. Hesap yok, anahtar yok.

## Hacimde kaybettiğimiz yer (resmi sayfalar, 2026-12-01)

- OpenAI `text-embedding-3-small`: **1M token başına 0,02 USD** (`3-large` 0,13; `ada-002` 0,10). https://developers.openai.com/api/docs/pricing — Bir FMF çağrısı, small modelde 50.000 token’lık ücrete denk.
- Voyage: hesap başına **200M ücretsiz token**, sonra `voyage-4-lite` 1M başına 0,02 USD. https://docs.voyageai.com/docs/pricing
- Cohere Embed 5 Fast/Pro: metin 1M başına 0,08 / 0,12 USD (https://cohere.com/blog/embed-5). Deneme anahtarları ticari / üretim için değil (https://cohere.com/pricing SSS).
- Google Cloud Gemini Embedding: resmi tabloda online Global **1.000 count başına 0,00015 USD**; "count" birimi o bölümde açıkça tanımlanmamış, çevirmiyoruz. https://cloud.google.com/vertex-ai/generative-ai/pricing
- Jina: API anahtarı zorunlu; bugün okunan resmi sayfada net 1M fiyatı yok, rakam uydurmuyoruz.

Beş ücretli rakip; dördünde net resmi birim fiyat var. Büyük bir korpusu indeksleyecekseniz FMF’yi seçmeyin. Engel «hesap + kart + anahtar» ise, cüzdanla kapanan yol FMF’dir. Tescilli modellerden daha iyi retrieval iddia etmiyoruz.

```bash
curl -sS 'https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings?test=1'
```

MCP: `https://mpp-ai.fmf-x402.workers.dev/mcp`. Bu sayfayı FMF Tools yazdı. Tek alıcının referrer’ı boştu; TR vurgusu yalnızca gözlenen ülke koduna dayanır, o cüzdanın kimliği bilinmiyor.
