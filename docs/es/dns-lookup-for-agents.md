# Consulta DNS para agentes, a 0,001 USD, frente a resolvers libres y Apify

Un resolver público (Cloudflare 1.1.1.1, Google Public DNS) es **gratis**. Si solo necesitas resolver un nombre, úsalo. Documentación oficial leída el 2026-12-01: https://developers.cloudflare.com/1.1.1.1/ y https://developers.google.com/speed/public-dns

FMF Tools entra cuando el agente necesita una respuesta JSON de pago por llamada, sin token, liquidada en USDC: `POST https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup` a **0,001 USD**. Precio del 402 y del OpenAPI, 2026-12-01 ~9:30 AM ET. `?test=1` devuelve una muestra fija de `example.com`, no una consulta en vivo.

## El rival de volumen (y una revelación)

El Actor de Apify `publicrecords/dns-lookup` publica **desde 0,56 USD / 1.000 dominios** el 2026-12-01 (https://apify.com/publicrecords/dns-lookup). Eso es 0,00056 USD por dominio al precio "from", más barato que FMF, y admite listas grandes. **Lo operamos nosotros también (publicrecords).** Si ya tienes cuenta de Apify y una lista de miles de dominios, usa el Actor.

WhoisXML API vende un DNS Lookup API; su página oficial de precios no mostró una tabla usable el 2026-12-01, así que no inventamos cifras.

```bash
curl -sS 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup?test=1'
```

MCP: `https://mpp-tools.fmf-x402.workers.dev/mcp`. FMF Tools escribe esta página.
