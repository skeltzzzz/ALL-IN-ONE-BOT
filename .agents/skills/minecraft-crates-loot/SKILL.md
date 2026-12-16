---
name: minecraft-crates-loot
description: Implemente caixas de recompensa, tabelas de loot e aberturas recuperáveis em servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Caixas e sorteios de loot

- Defina chave, custo, tabela, pesos, itens indisponíveis e apresentação. Informe como os pesos se transformam em probabilidade e o que acontece se uma condição filtrar recompensas; valide que a soma dos pesos válidos é positiva.
- A animação é visual: registre resultado e identidade da abertura no servidor antes de apresentar a recompensa, conforme a estratégia de persistência. Não sorteie novamente por clique repetido, desconexão ou reinício.
- Trate consumo de chave, inventário cheio e entrega após falha. Se inventário e economia estiverem em sistemas diferentes, use reconciliação; uma transação em apenas um deles não garante entrega única no outro.
- Teste tabela vazia, pesos inválidos, callback duplicado e encerramento durante animação. Para JSON de loot vanilla, consulte formato e versão próprios da edição.

## Fontes

- [Minecraft Wiki: loot tables](https://minecraft.wiki/w/Loot_table)
- [Paper: inventários](https://docs.papermc.io/paper/dev/custom-inventory-holder/)
