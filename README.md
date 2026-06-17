# aura-beacon

Canal de **redundância do beacon** do Aura Player (anti-bloqueio).
O app lê `beacon.json` pra descobrir onde está a API e se curar **sem update de loja**.

- Cloudflare Pages: https://aura-beacon.pages.dev/beacon.json
- GitHub (este repo): https://raw.githubusercontent.com/JonthanCarpini/aura-beacon/main/beacon.json
- CDN jsDelivr: https://cdn.jsdelivr.net/gh/JonthanCarpini/aura-beacon@main/beacon.json

Conteúdo público e seguro (só endpoints). A lista vai **assinada** (campo `sig`) — o app valida com a chave pública.
