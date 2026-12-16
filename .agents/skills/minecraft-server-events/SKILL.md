---
name: minecraft-server-events
description: Projete eventos temporários, competições e temporadas para servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:80336775329d04a34c11d3fb58e20b0b87701e4a5bb6ec5927eb4ef6ac349ca5 -->

# Eventos e temporadas de servidor

## Como e quando usar

- **Quando usar:** Quer planejar competições, eventos temporários ou temporadas.
- **Quando não usar como principal:** Quer criar um evento programático para outros plugins; prefira [minecraft-event-api](../minecraft-event-api/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete uma caça a artefatos com inscrição e regra de empate.” Se o agente aceitar invocação explícita, use `$minecraft-server-events`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina público, inscrição, horário com fuso, regras, mundo ou instância, capacidade e duração. Modele fases e transições, incluindo cancelamento, empate, mínimo de participantes e reinício durante o evento.
- Separe tempo real, usado para horários de calendário, de ticks do servidor, usados para tarefas de jogo. Persista a identidade do evento e o estado necessário; ao reiniciar, aplique uma política explícita de retomada ou cancelamento.
- Registre pontuação e vencedores de forma auditável; não distribua prêmios novamente por uma conclusão repetida. Se a entrega usa outros plugins, modele falha parcial e reconciliação sem assumir uma transação comum.

## Exemplo

Em uma caça a artefatos, inscrições abrem por cinco minutos; na partida, apenas interações de participantes em regiões e mundos configurados pontuam. Ao terminar, feche a pontuação, resolva empates pela regra anunciada e entregue uma recompensa por ID de evento e jogador. Teste jogador que sai, dois eventos simultâneos, servidor reiniciado e empate.

## Fontes

- [Paper: agendador](https://docs.papermc.io/paper/dev/scheduler/)
- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
