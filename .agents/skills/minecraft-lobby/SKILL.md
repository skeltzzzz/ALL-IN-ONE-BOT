---
name: minecraft-lobby
description: Implemente lobbies, spawn e navegação entre modos em servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:abe7f6093e1c99972dbb110db6a0b0b77d6980b60c360a3f7df0d9a271dfb3d3 -->

# Lobby e spawn

## Como e quando usar

- **Quando usar:** Quer organizar spawn, navegação e estado ao entrar ou sair do lobby.
- **Quando não usar como principal:** Precisa apenas de um teleporte entre dois pontos; prefira [minecraft-teleports](../minecraft-teleports/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete um lobby que restaure o inventário ao sair para uma partida.” Se o agente aceitar invocação explícita, use `$minecraft-lobby`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina mundo, posição, orientação, itens do lobby, canais e permissões. Decida o que salvar e restaurar ao entrar e sair: inventário, modo de jogo, efeitos, localização e estado de voo conforme a finalidade.
- Separe sessão de lobby da sessão de partida. Um item de navegação deve ser identificado por dados próprios e tratado somente no contexto certo; não apague ou sobrescreva inventário do jogador sem estratégia de restauração.
- Valide destino e disponibilidade antes de transferir; trate queda do servidor, desconexão e entrada repetida. Respeite proteção de áreas e regras de thread da plataforma.
- Teste primeiro acesso, troca de modo, falha na transferência, morte, reconexão e restauração do estado anterior.

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Velocity: mensagens de plugin](https://docs.papermc.io/velocity/dev/plugin-messaging/)
