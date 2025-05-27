# ⚙️ Integrações & Automação DevOps

A FireChain CLI foi desenhada para ser **acoplada com pipelines CI/CD, bots de gestão, e aplicações validadoras Web3**.

## STDIN / JSON Mode (em desenvolvimento)

- Aceitar input via `stdin`
- Output `--json` com todos os dados assináveis
- Comandos idempotentes para uso em scripts

## Exemplo de uso com shell

```bash
firechain-cli new --output temp.wallet > logs.txt
cat temp.wallet | jq .address
```

## Suporte Futuro

- Integração com WebUSB (Ledger / Trezor)
- Exportação segura para ambientes isolados