---
name: minecraft-dungeons
description: Projete dungeons instanciadas, salas e progressão cooperativa para Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Dungeons e salas

- Defina grupo, instância de mundo, sequência de salas, condições de avanço e falha. Separe template do estado vivo da partida; NPCs, baús e tarefas devem pertencer a uma instância.
- Uma sala pode ter estados `BLOQUEADA → ATIVA → CONCLUÍDA`; somente a transição para concluída abre a próxima. Defina como tratar jogadores que saem, entram tarde ou reconectam.
- Preserve a origem ao criar mundo de teste, limite instâncias simultâneas e garanta limpeza de entidades, tarefas e arquivos próprios. Não descarregue mundo enquanto jogadores estiverem nele sem política de retorno.
- Teste dois grupos no mesmo template, falha de criação, conclusão duplicada e servidor reiniciado. Combine com [instâncias](../minecraft-world-instances/SKILL.md) e [recompensas](../minecraft-rewards-systems/SKILL.md).

## Fontes

- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
- [Paper: WorldCreator](https://jd.papermc.io/paper/1.21.8/org/bukkit/WorldCreator.html)
