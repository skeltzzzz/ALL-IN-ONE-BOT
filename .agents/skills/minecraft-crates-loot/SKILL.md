---
name: minecraft-crates-loot
description: Implemente caixas de recompensa, tabelas de loot e aberturas recuperáveis em servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:b45c446330aa5effcc234d5f6862c4a65ac5d725b2c3a44d1d472eb611b46301 -->

# Caixas e sorteios de loot

## Como e quando usar

- **Quando usar:** Quer caixas com sorteio, pesos e entrega de recompensas.
- **Quando não usar como principal:** O jogador compra diretamente um item conhecido por preço fixo; prefira [minecraft-shops-economy](../minecraft-shops-economy/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete uma caixa com três recompensas e tratamento de abertura repetida.” Se o agente aceitar invocação explícita, use `$minecraft-crates-loot`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina chave, custo, tabela, pesos, itens indisponíveis e apresentação. Informe como os pesos se transformam em probabilidade e o que acontece se uma condição filtrar recompensas; valide que a soma dos pesos válidos é positiva.
- A animação é visual: registre resultado e identidade da abertura no servidor antes de apresentar a recompensa, conforme a estratégia de persistência. Não sorteie novamente por clique repetido, desconexão ou reinício.
- Trate consumo de chave, inventário cheio e entrega após falha. Se inventário e economia estiverem em sistemas diferentes, use reconciliação; uma transação em apenas um deles não garante entrega única no outro.
- Teste tabela vazia, pesos inválidos, callback duplicado e encerramento durante animação. Para JSON de loot vanilla, consulte formato e versão próprios da edição.

## Fontes

- [Minecraft Wiki: loot tables](https://minecraft.wiki/w/Loot_table)
- [Paper: inventários](https://docs.papermc.io/paper/dev/custom-inventory-holder/)
