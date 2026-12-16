---
name: minecraft-auctions-trading
description: Implemente leilões, mercado e trocas entre jogadores de Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Leilões e trocas

- Defina propriedade e estado do item (`LISTADO`, `RESERVADO`, `VENDIDO`, `DEVOLVIDO`) e regras de preço, expiração e cancelamento. Um item listado não deve permanecer utilizável em outro inventário.
- Valide comprador, vendedor, saldo, prazo e estado no momento da confirmação; serialização deve preservar os dados suportados pela plataforma e versão. Considere leilões de servidores diferentes e concorrência pelo mesmo lote.
- Faça transições condicionais para que apenas um comprador reserve o lote. Se itens e dinheiro não compartilham uma transação, registre etapas pendentes e reconcilie falhas: não prometa atomicidade inexistente.
- Teste compra dupla, cancelamento durante compra, jogador offline, inventário cheio e falha após saque. Mostre status recuperável ao usuário.

## Fontes

- [Vault API](https://github.com/MilkBowl/VaultAPI)
- [SQLite: transações](https://www.sqlite.org/lang_transaction.html)
- [Paper: dados persistentes](https://docs.papermc.io/paper/dev/pdc/)
