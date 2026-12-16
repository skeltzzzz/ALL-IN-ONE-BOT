---
name: minecraft-player-classes
description: Implemente classes, kits, árvores de habilidade e cooldowns para modos de Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Classes e kits

- Defina como a classe é escolhida, quando pode mudar, atributos, itens, habilidades e regras por modo/partida. Diferencie dados de desbloqueio persistentes do equipamento temporário da partida.
- Verifique elegibilidade e permissões ao selecionar e ao ativar habilidade. Garanta que troca, morte, saída e encerramento removam efeitos e tarefas pertencentes à classe sem remover efeitos de outros sistemas.
- Ao conceder kit, trate inventário cheio, duplicação por clique ou reconexão e restauração de equipamento anterior. Cooldowns devem especificar relógio, escopo e persistência.
- Teste troca durante combate, habilidade atrasada após saída, morte e entrada em outra partida. Para itens personalizados ou habilidades, combine com os guias próprios.

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
