---
name: minecraft-parties-teams
description: Implemente grupos, convites e equipes temporárias para partidas Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Grupos e equipes

- Diferencie grupo persistente, grupo temporário e equipe de partida. Defina líder, capacidade, expiração de convite, política de entrada e o que acontece quando o líder sai.
- Indexe participantes por UUID e IDs de grupo/partida. Aceitar convite deve verificar que ele ainda existe, o grupo tem espaço e o jogador não está em outro grupo; trate aceitações concorrentes no armazenamento autoritativo.
- Na transição para partida, reserve vagas para o grupo inteiro ou explique que ele pode ser dividido. Ao sair, morrer ou desconectar, defina efeitos sobre equipe, espectadores e reentrada.
- Teste convite expirado, convite aceito duas vezes, líder desconectado, transferência entre servidores e encerramento da partida. Para dados de longo prazo, use também [clãs](../minecraft-clans-guilds/SKILL.md).

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Velocity: mensagens](https://docs.papermc.io/velocity/dev/plugin-messaging/)
