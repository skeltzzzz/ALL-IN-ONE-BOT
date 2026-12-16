---
name: minecraft-bosses-raids
description: Projete chefes, fases de combate e raids de jogadores em servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:83f84d30ed66582ac82b0e43f5b9f39ffe7a4bc3cb1f2bf280f4c61996886679 -->

# Chefes e raids

## Como e quando usar

- **Quando usar:** Quer encontros com chefes, fases e participantes.
- **Quando não usar como principal:** O objetivo é uma habilidade isolada sem encontro de chefe; prefira [minecraft-combat-abilities](../minecraft-combat-abilities/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete um chefe de duas fases e defina a limpeza ao terminar a raid.” Se o agente aceitar invocação explícita, use `$minecraft-bosses-raids`.


<!-- /coderabbit-ai-generated:v1 -->

- Modele identidade do encontro, participantes, arena e fases com condições claras de entrada e saída. Defina como escolher alvos, resolver empate, distribuir dano/crédito e terminar se jogadores se desconectarem.
- Para cada habilidade, especifique sinal visual, atraso, área, efeito, cooldown e cancelamento. Valide que o chefe, alvo e encontro ainda existem quando a tarefa executar; respeite regras de dano e proteção.
- Isole entidades e temporizadores por encontro e remova-os ao concluir ou abortar. Recompensas devem usar ID da raid e jogador para evitar processamento repetido; trate falha de entrega separadamente.
- Teste transição de fase no mesmo tick, morte durante habilidade, dois chefes simultâneos, arena descarregada e reinício. Não trate efeitos visuais como autoridade do combate.

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
