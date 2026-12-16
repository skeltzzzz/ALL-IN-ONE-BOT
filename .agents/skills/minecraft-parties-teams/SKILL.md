---
name: minecraft-parties-teams
description: Implemente grupos, convites e equipes temporárias para partidas Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:c01c2d14ff8ffbf4509f70044935d691747ab36961c98ec1b1d71af25dd07aa8 -->

# Grupos e equipes

## Como e quando usar

- **Quando usar:** Quer grupos, convites e equipes de curta duração.
- **Quando não usar como principal:** Quer clãs com cargos e associações persistentes; prefira [minecraft-clans-guilds](../minecraft-clans-guilds/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete convites para grupos de até quatro jogadores.” Se o agente aceitar invocação explícita, use `$minecraft-parties-teams`.


<!-- /coderabbit-ai-generated:v1 -->

- Diferencie grupo persistente, grupo temporário e equipe de partida. Defina líder, capacidade, expiração de convite, política de entrada e o que acontece quando o líder sai.
- Indexe participantes por UUID e IDs de grupo/partida. Aceitar convite deve verificar que ele ainda existe, o grupo tem espaço e o jogador não está em outro grupo; trate aceitações concorrentes no armazenamento autoritativo.
- Na transição para partida, reserve vagas para o grupo inteiro ou explique que ele pode ser dividido. Ao sair, morrer ou desconectar, defina efeitos sobre equipe, espectadores e reentrada.
- Teste convite expirado, convite aceito duas vezes, líder desconectado, transferência entre servidores e encerramento da partida. Para dados de longo prazo, use também [clãs](../minecraft-clans-guilds/SKILL.md).

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Velocity: mensagens](https://docs.papermc.io/velocity/dev/plugin-messaging/)
