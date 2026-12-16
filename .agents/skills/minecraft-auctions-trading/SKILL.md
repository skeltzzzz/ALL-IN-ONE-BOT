---
name: minecraft-auctions-trading
description: Implemente leilões, mercado e trocas entre jogadores de Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:2326d317bdc5a5a6b86c2408aa7616eba369d8485154d83e616852a71d52e9a7 -->

# Leilões e trocas

## Como e quando usar

- **Quando usar:** Quer permitir negociação de itens entre jogadores com estado de venda.
- **Quando não usar como principal:** A compra é de um item fixo vendido pelo servidor; prefira [minecraft-shops-economy](../minecraft-shops-economy/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete um leilão em que duas pessoas tentam comprar o mesmo lote.” Se o agente aceitar invocação explícita, use `$minecraft-auctions-trading`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina propriedade e estado do item (`LISTADO`, `RESERVADO`, `VENDIDO`, `DEVOLVIDO`) e regras de preço, expiração e cancelamento. Um item listado não deve permanecer utilizável em outro inventário.
- Valide comprador, vendedor, saldo, prazo e estado no momento da confirmação; serialização deve preservar os dados suportados pela plataforma e versão. Considere leilões de servidores diferentes e concorrência pelo mesmo lote.
- Faça transições condicionais para que apenas um comprador reserve o lote. Se itens e dinheiro não compartilham uma transação, registre etapas pendentes e reconcilie falhas: não prometa atomicidade inexistente.
- Teste compra dupla, cancelamento durante compra, jogador offline, inventário cheio e falha após saque. Mostre status recuperável ao usuário.

## Fontes

- [Vault API](https://github.com/MilkBowl/VaultAPI)
- [SQLite: transações](https://www.sqlite.org/lang_transaction.html)
- [Paper: dados persistentes](https://docs.papermc.io/paper/dev/pdc/)
