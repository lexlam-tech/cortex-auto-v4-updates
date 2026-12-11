# Cortex Auto v4 — manifestos de versões

Manifestos assinados (Ed25519) que as instalações Cortex Auto v4 consultam para mostrar "Nova versão disponível".
Contêm apenas o número da versão, as notas, o commit/tag e a assinatura. O código está num repositório privado.

- `stable/latest.json` + `latest.json.sig` — a versão mais recente do canal estável
- `stable/<versão>/release-manifest.json` + `.sig` — cada versão publicada (para rollback e histórico)
