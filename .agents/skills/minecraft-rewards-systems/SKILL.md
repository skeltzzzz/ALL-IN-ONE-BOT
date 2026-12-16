---
name: minecraft-rewards-systems
description: Implemente recompensas de missões, partidas e eventos com entrega recuperável em Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:ab5729bb87b5e49975fd6807e1690e1ef55b18b4e92120891edd6296ac733d98 -->

# Recompensas e entrega

## Como e quando usar

- **Quando usar:** Precisa registrar e entregar recompensas de forma recuperável.
- **Quando não usar como principal:** Quer apenas calcular e ordenar um ranking de jogadores; prefira [minecraft-leaderboards](../minecraft-leaderboards/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete entrega de prêmio com jogador offline e falha do provedor.” Se o agente aceitar invocação explícita, use `$minecraft-rewards-systems`.


<!-- /coderabbit-ai-generated:v1 -->

- Separe cálculo de elegibilidade, criação da concessão e entrega. Defina identificador único por evento e beneficiário, conteúdo, destino e estados persistentes como pendente, entregue ou falhou; identifique quem é autoritativo.
- Em recompensas locais que cabem numa transação, registre a concessão e a alteração juntos. Inventário de jogo e provedores externos podem não compartilhar essa transação: escolha uma estratégia de reconciliação e não prometa entrega exatamente uma vez sem suporte verificável do destino.
- Defina o que acontece com inventário cheio, jogador offline, falha do provedor, cancelamento e reinício entre etapas. Itens deixados no mundo, caixa postal ou retorno ao usuário têm consequências diferentes; escolha conforme o pedido.
- Teste repetição de evento, duas tentativas simultâneas, reinício antes e depois da entrega e duplicação do callback. Não conceda privilégios apenas porque o cliente exibiu uma mensagem de sucesso.

## Fontes

- [SQLite: transações](https://www.sqlite.org/lang_transaction.html)
- [Vault API](https://github.com/MilkBowl/VaultAPI)
