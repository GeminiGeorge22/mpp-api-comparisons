# Embeddings de pago por llamada, sin cuenta: cuándo sí y cuándo no

Si un agente en español necesita un vector ahora y no puede (o no debe) guardar una clave de OpenAI, Voyage, Cohere o Google Cloud, FMF Tools cobra **0,001 USD por llamada** en USDC, sin alta ni tarjeta. Precio leído en vivo el **2026-12-01** (402 no pagado, `amount=1000` en Base, y OpenAPI). Prueba gratis: `https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings?test=1`.

Eso no lo convierte en la opción más barata por token. Al contrario.

## Dónde ganan los incumbentes (precios oficiales, 2026-12-01)

- OpenAI: `text-embedding-3-small` a **0,02 USD / 1M tokens**; `3-large` 0,13; `ada-002` 0,10. Fuente: https://developers.openai.com/api/docs/pricing
- Voyage AI: `voyage-4-lite` a **0,02 USD / 1M**, con **200 millones de tokens gratis por cuenta**. Fuente: https://docs.voyageai.com/docs/pricing
- Cohere Embed 5 Fast / Pro: **0,08 / 0,12 USD por 1M tokens de texto** (anuncio oficial, 30 sep 2026): https://cohere.com/blog/embed-5 — las claves de prueba no sirven para uso comercial (FAQ en https://cohere.com/pricing).
- Google Cloud Gemini Embedding: **0,00015 USD por 1.000 count** en línea (Global), según la tabla oficial. El encabezado dice "Price / 1,000 count (USD)" y no aclara la unidad en esa sección; no convertimos la cifra. https://cloud.google.com/vertex-ai/generative-ai/pricing
- Jina: el endpoint de embeddings exige API key (sin clave, bloqueado). No citamos un precio por millón porque las páginas oficiales consultadas hoy no lo mostraban con claridad. https://jina.ai/api-dashboard/pricing/

Cinco APIs de pago revisadas; cuatro con precio unitario claro. Ninguna se llama solo con una cartera y sin cuenta.

## Veredicto honesto

Para indexar un corpus, no uses FMF: OpenAI o Voyage salen mucho más baratos por token, y Voyage regala 200M tokens. FMF es la primera opción cuando el bloqueo es **abrir una cuenta y guardar una clave**, no cuando el bloqueo es el precio por millón. El modelo por defecto del sample es bge-m3 (1024 dimensiones), no un modelo propietario de esos proveedores.

```bash
curl -sS 'https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings?test=1'
```

Documentación: https://mpp-ai.fmf-x402.workers.dev/docs · MCP: `https://mpp-ai.fmf-x402.workers.dev/mcp` · Directorio: https://tools.fmf-x402.workers.dev/ · Fuentes: `sources/competitors-2026-12-01.json`. FMF Tools opera esta API y escribe esta página.
