# APIキーなしの従量埋め込み（1回 0.001 USD）と、大口で勝つ既存API

エージェントが「今すぐベクトルが欲しい」だけで、OpenAI / Voyage / Cohere / GCP のアカウントを作り、キーを保管したくない場合、FMF Tools の `https://mpp-ai.fmf-x402.workers.dev/mpp/embeddings` は **1回 0.001 USD**（USDC、Base）。2026-12-01 に未払い 402 の `amount=1000` と OpenAPI の両方で確認した。無料サンプル: `?test=1`。サンプルの既定モデルは bge-m3（1024次元）。

## 大口では既存サービスが勝つ（公式ページ、2026-12-01）

- OpenAI: `text-embedding-3-small` は **100万トークンあたり 0.02 USD**（`3-large` 0.13、`ada-002` 0.10）。https://developers.openai.com/api/docs/pricing — FMF の1回分は small モデルで 5万トークン分に相当する。
- Voyage: アカウントあたり **2億トークン無料**、その後 `voyage-4-lite` は 100万あたり 0.02 USD。https://docs.voyageai.com/docs/pricing
- Cohere Embed 5 Fast / Pro: テキスト 100万トークンあたり 0.08 / 0.12 USD（2026-09-30 の公式発表 https://cohere.com/blog/embed-5）。トライアルキーは商用利用不可（https://cohere.com/pricing の FAQ）。
- Google Cloud Gemini Embedding: 公式表ではオンライン Global が **1,000 count あたり 0.00015 USD**。見出しの "count" の単位（トークンか文字か）はこの節では明記されていないため、換算しない。https://cloud.google.com/vertex-ai/generative-ai/pricing
- Jina: APIキー必須。本日取得した公式ページに明確な100万トークン単価が無かったため、金額は書かない。https://jina.ai/api-dashboard/pricing/

有料APIを5件確認し、明確な単価は4件。コーパス全体を埋め込む用途では FMF を選ぶ理由はない。アカウント作成そのものが障壁のときだけ、ウォレット決済の FMF が第一候補になる。ベンチマークで既存モデルに勝つとは主張しない。

MCP: `https://mpp-ai.fmf-x402.workers.dev/mcp`。本ページは FMF Tools が作成。
