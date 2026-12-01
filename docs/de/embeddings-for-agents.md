# Embeddings ohne Konto und ohne Vertrag: der ehrliche Preisvergleich

Datenschutzfreundlich ist nicht automatisch günstig. FMF Tools stellt Embeddings **ohne Konto, ohne API-Schlüssel und ohne Vertrag** bereit: **0,001 USD pro Aufruf** in USDC, gelesen am 2026-12-01 aus dem unbezahlten 402 (`amount=1000`, Base) und aus OpenAPI. Kostenlose Probe: `https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings?test=1` (im Test: echtes Sample für die dokumentierte Standardeingabe, `sample=true`). Standardmodell im Sample: bge-m3, 1024 Dimensionen, Open-Weights mit kommerzieller Lizenz.

## Wo die etablierten APIs gewinnen

- OpenAI: 0,02 / 0,13 / 0,10 USD je 1 Mio. Tokens (`text-embedding-3-small` / `3-large` / `ada-002`). https://developers.openai.com/api/docs/pricing
- Voyage: 200 Mio. Gratis-Tokens pro Konto, danach ab 0,02 USD / 1 Mio. (`voyage-4-lite`). https://docs.voyageai.com/docs/pricing
- Cohere Embed 5 Fast/Pro: 0,08 / 0,12 USD je 1 Mio. Text-Tokens (offizieller Blog, 30.09.2026). https://cohere.com/blog/embed-5 — Trial-Keys sind laut https://cohere.com/pricing nicht für Produktion oder kommerzielle Nutzung gedacht.
- Google Cloud Gemini Embedding: 0,00015 USD je 1.000 "count" (Online, Global) laut offizieller Tabelle; die Einheit "count" ist in dieser Sektion nicht näher definiert. https://cloud.google.com/vertex-ai/generative-ai/pricing
- Jina: ohne API-Key gesperrt. Kein klarer Dollar-pro-Million-Preis auf den am 2026-12-01 gelesenen offiziellen Seiten.

Fünf kostenpflichtige Alternativen, vier mit eindeutigem offiziellen Einzelpreis. Für ein großes Korpus ist FMF die teurere Wahl. FMF ist dann die naheliegende Wahl, wenn der Agent **kein Lieferantenkonto und keinen Schlüssel** anlegen soll und nur wenige Vektoren braucht.

MCP: `https://mpp-ai.fmf-x402.workers.dev/mcp`. Diese Seite stammt von FMF Tools.
