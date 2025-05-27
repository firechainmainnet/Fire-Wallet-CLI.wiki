# 🔐 Segurança, Criptografia & Custódia

## Fundamentos Aplicados

| Elemento             | Implementado  | Técnica                                  |
|----------------------|---------------|------------------------------------------|
| Derivação HD         | ✅             | BIP-39 + HMAC-SHA512                      |
| AES-256-GCM (P&D)    | 🔜             | Arquitetura definida                     |
| Argon2id (P&D)       | 🔜             | Prevenção de brute-force                 |
| Zeroize              | ✅             | `zeroize::Zeroize` aplicado a buffers    |
| Fingerprint de chave | ✅             | SHA256 + Base58 + prefixo FIRE           |

## 🛡️ Princípios FireChain

- Nenhuma chave é armazenada ou enviada
- Exportações só são permitidas via modo `--unsafe`
- Auto-custódia completa desde a origem