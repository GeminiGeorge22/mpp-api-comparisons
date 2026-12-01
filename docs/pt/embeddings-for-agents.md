# Embeddings por chamada em USDC: a conta da OpenAI ainda ganha no volume

A pergunta útil para quem constrói agentes no Brasil ou em Portugal não é "qual modelo é o melhor do MTEB". É: **consigo chamar isto sem abrir conta, sem cartão internacional e sem guardar uma API key?**

FMF Tools: `https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings`, **US$ 0,001 por chamada**, lido no 402 e no OpenAPI em 1 de dezembro de 2026 (horário de Toronto). Amostra grátis: `?test=1`. Modelo do sample: bge-m3, 1024 dimensões. Pagamento em USDC na Base (x402). Sem cadastro.

## Onde FMF perde, com números oficiais (2026-12-01)

Uma chamada FMF já custa o equivalente a 50.000 tokens no `text-embedding-3-small` da OpenAI (**US$ 0,02 / 1M tokens**; `3-large` US$ 0,13; `ada-002` US$ 0,10 — https://developers.openai.com/api/docs/pricing). Voyage dá **200 milhões de tokens grátis por conta** no `voyage-4-lite` a US$ 0,02 / 1M depois disso (https://docs.voyageai.com/docs/pricing). Cohere Embed 5 Fast/Pro: US$ 0,08 / 0,12 por 1M de texto (https://cohere.com/blog/embed-5); chaves de trial não servem para uso comercial. Google Cloud cobra US$ 0,00015 por 1.000 count no Gemini Embedding (unidade "count" como na tabela oficial): https://cloud.google.com/vertex-ai/generative-ai/pricing. Jina exige API key; o preço por milhão não estava claro nas páginas oficiais lidas hoje.

Cinco concorrentes pagos; quatro com preço unitário claro.

Se o teu agente vai indexar um arquivo grande, abre a conta da Voyage ou da OpenAI. Se o agente só precisa de uns vetores e a fricção é PIX/cartão/KYC para criar essa conta, FMF é o caminho que fecha a chamada. Não afirmamos qualidade superior aos modelos proprietários.

```bash
curl -sS 'https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings?test=1'
```

MCP: `https://mpp-ai.fmf-x402.workers.dev/mcp`. Operado e escrito por FMF Tools.
