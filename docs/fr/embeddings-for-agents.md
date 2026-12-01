# Embeddings à l’appel, sans inscription : le vrai comparatif de prix (1er décembre 2026)

FMF Tools facture **0,001 USD par appel** sur `https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings`, en USDC, sans compte. Le 402 non payé et l’OpenAPI du 2026-12-01 (heure de Toronto) disent tous les deux 0,001. Essai : `?test=1`. Le sample utilise bge-m3 (1024 dimensions).

## Là où FMF n’est pas le moins cher

- OpenAI : 0,02 / 0,13 / 0,10 USD pour 1 M de tokens (`text-embedding-3-small` / `3-large` / `ada-002`) — https://developers.openai.com/api/docs/pricing. Un seul appel FMF coûte déjà autant que 50 000 tokens chez OpenAI (modèle small).
- Voyage : 200 M de tokens offerts par compte, puis 0,02 USD / 1 M pour `voyage-4-lite` — https://docs.voyageai.com/docs/pricing
- Cohere Embed 5 Fast / Pro : 0,08 / 0,12 USD pour 1 M de tokens texte — https://cohere.com/blog/embed-5 (les clés d’essai ne sont pas destinées à un usage commercial, FAQ de https://cohere.com/pricing)
- Google Cloud : 0,00015 USD pour 1 000 « count » (Gemini Embedding, online, Global), libellé officiel, unité non précisée dans cette section — https://cloud.google.com/vertex-ai/generative-ai/pricing
- Jina : clé API obligatoire ; pas de prix unitaire clair sur les pages officielles lues ce jour-là.

Cinq API payantes examinées, quatre avec un prix unitaire officiel lisible. Pour un index de production, prenez OpenAI ou Voyage. Pour un agent qui ne doit pas créer de compte ni stocker de clé, FMF est le chemin qui se paie tout seul en USDC. Nous ne prétendons pas dépasser ces modèles sur les benchmarks de retrieval.

MCP : `https://mpp-ai.fmf-x402.workers.dev/mcp`. Page rédigée par FMF Tools.
