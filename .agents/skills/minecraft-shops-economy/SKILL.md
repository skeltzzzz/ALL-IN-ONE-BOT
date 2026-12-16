---
name: minecraft-shops-economy
description: Implemente lojas, preços, compras e recompensas econômicas para servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Lojas e economia

- Identifique provedor, versão, moeda, regras de arredondamento, preço, quantidade e suporte a operações de depósito/saque. Modele dinheiro com a precisão exigida pelo provedor; evite somas repetidas em ponto flutuante sem política de arredondamento.
- Na confirmação, releia preço, permissão, saldo, estoque e espaço. Desabilite cliques duplicados por jogador e produto enquanto uma operação estiver pendente; isso melhora a UX, mas não substitui idempotência persistente.
- Defina ordem de cobrança e entrega, registre IDs da operação e resultados e trate falhas parciais com compensação ou reconciliação. Não prometa atomicidade entre inventário, banco e economia externa se o provedor não a oferece; documente o que ocorre se o servidor cair após o saque.
- Teste saldo insuficiente, inventário cheio, duas compras concorrentes, preço alterado durante a visualização, desconexão e falha de integração. A interface não deve ser a única barreira de autorização.

## Fontes

- [Vault API: integração de economia](https://github.com/MilkBowl/VaultAPI)
- [Paper: inventários personalizados](https://docs.papermc.io/paper/dev/custom-inventory-holder/)
- [SQLite: transações](https://www.sqlite.org/lang_transaction.html)
