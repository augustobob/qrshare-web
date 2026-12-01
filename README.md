# qrshare-web

Página receptora do app **QR Share** (compartilhamento P2P). Arquivo único e estático, sem segredos; é gerado a partir de `web/` no repositório do app.

Abra pelo QR mostrado no app. A chave vai no `#` do link (o navegador nunca o envia a servidor nenhum). A combinação da conexão passa cifrada (AES-256-GCM) por relays Nostr públicos e o arquivo vai direto entre os aparelhos por WebRTC.
