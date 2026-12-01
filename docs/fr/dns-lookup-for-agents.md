# Résoudre un nom de domaine depuis un agent, sans jeton Apify

Les résolveurs publics (1.1.1.1, Google Public DNS) sont gratuits. Documentation officielle lue le 2026-12-01 : https://developers.cloudflare.com/1.1.1.1/ · https://developers.google.com/speed/public-dns. Si c’est tout ce dont vous avez besoin, arrêtez-vous là.

FMF Tools vend une réponse JSON à **0,001 USD l’appel** : `https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup` (402 et OpenAPI du 2026-12-01). `?test=1` renvoie un échantillon fixe pour `example.com`, pas une requête live.

L’Actor Apify `publicrecords/dns-lookup` affiche **à partir de 0,56 USD / 1 000 domaines** (https://apify.com/publicrecords/dns-lookup). Moins cher par domaine au tarif « from », pensé pour les listes. **C’est aussi un Actor publicrecords, donc le nôtre.** WhoisXML : tarif officiel illisible ce jour, aucun chiffre inventé.

```bash
curl -sS 'https://mpp-tools.fmf-x402.workers.dev/mpp/dns/lookup?test=1'
```

MCP : `https://mpp-tools.fmf-x402.workers.dev/mcp`. FMF Tools.
