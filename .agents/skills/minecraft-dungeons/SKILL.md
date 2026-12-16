---
name: minecraft-dungeons
description: Projete dungeons instanciadas, salas e progressão cooperativa para Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:981ccb3704309af0a70c1f71b78e40c7e4dacb4487ba3be1c1678401ce0f8780 -->

# Dungeons e salas

## Como e quando usar

- **Quando usar:** Quer salas e objetivos cooperativos em instâncias de dungeon.
- **Quando não usar como principal:** O foco é um chefe isolado sem fluxo de salas; prefira [minecraft-bosses-raids](../minecraft-bosses-raids/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete uma dungeon de três salas para grupos independentes.” Se o agente aceitar invocação explícita, use `$minecraft-dungeons`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina grupo, instância de mundo, sequência de salas, condições de avanço e falha. Separe template do estado vivo da partida; NPCs, baús e tarefas devem pertencer a uma instância.
- Uma sala pode ter estados `BLOQUEADA → ATIVA → CONCLUÍDA`; somente a transição para concluída abre a próxima. Defina como tratar jogadores que saem, entram tarde ou reconectam.
- Preserve a origem ao criar mundo de teste, limite instâncias simultâneas e garanta limpeza de entidades, tarefas e arquivos próprios. Não descarregue mundo enquanto jogadores estiverem nele sem política de retorno.
- Teste dois grupos no mesmo template, falha de criação, conclusão duplicada e servidor reiniciado. Combine com [instâncias](../minecraft-world-instances/SKILL.md) e [recompensas](../minecraft-rewards-systems/SKILL.md).

## Fontes

- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
- [Paper: WorldCreator](https://jd.papermc.io/paper/1.21.8/org/bukkit/WorldCreator.html)
