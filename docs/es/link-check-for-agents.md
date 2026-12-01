# Comprobar hasta 40 enlaces por 0,01 USD, sin cuenta

`POST https://fmf-proof.fmf-x402.workers.dev/v1/web/link-check` cuesta **0,01 USD por llamada** (1 a 40 URLs). 402 e OpenAPI del 2026-12-01. `?test=1` devuelve una muestra fija. Un cuerpo mal formado (`url` en singular) respondió `charged: false` y no cobró.

0,01 USD es caro frente a las rutas FMF de 0,001. Si ya crawleas el sitio, no lo necesitas. No cotizamos auditorías SaaS ajenas: el 2026-12-01 no leímos una tabla oficial de precio por llamada claramente publicada. El clasificador soft-404 hermano estaba a 0,002 USD en la comparativa del 2026-11-27 (no reconfirmado hoy con un 402).

```bash
curl -sS 'https://fmf-proof.fmf-x402.workers.dev/v1/web/link-check?test=1'
curl -i -X POST 'https://fmf-proof.fmf-x402.workers.dev/v1/web/link-check' \
  -H 'content-type: application/json' \
  -d '{"urls":["https://example.com/"]}'
```

FMF Tools.
