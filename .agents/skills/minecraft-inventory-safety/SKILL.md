---
name: minecraft-inventory-safety
description: Evite perda, troca indevida e duplicação em inventários de plugins Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Integridade de inventário

- Defina quais slots e movimentos o sistema controla. Em menus Paper, avalie clique normal, shift-click, número, troca com mão secundária, double-click, arrasto e ações fora da janela; identifique o inventário por holder ou estado próprio.
- Valide autorização e item atual na execução, pois o estado pode mudar entre abertura e clique. Nunca confie somente no nome do item ou no índice exibido; para itens especiais, use uma identidade e regras de propriedade adequadas.
- Defina ordem de remoção e entrega e o tratamento de inventário cheio, desconexão e falha. Se os dados econômicos estiverem em outro serviço, documente reconciliação e teste falhas entre etapas.
- Para cada caminho, teste retorno do cursor, transferência com teclado, arrasto entre inventários e fechamento durante operação. Não afirme segurança completa apenas por cancelar cliques normais.

## Fontes

- [Paper: custom inventory holders](https://docs.papermc.io/paper/dev/custom-inventory-holder/)
- [Paper API: InventoryClickEvent](https://jd.papermc.io/paper/1.21.8/org/bukkit/event/inventory/InventoryClickEvent.html)
