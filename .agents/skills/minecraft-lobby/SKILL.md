---
name: minecraft-lobby
description: Implemente lobbies, spawn e navegação entre modos em servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Lobby e spawn

- Defina mundo, posição, orientação, itens do lobby, canais e permissões. Decida o que salvar e restaurar ao entrar e sair: inventário, modo de jogo, efeitos, localização e estado de voo conforme a finalidade.
- Separe sessão de lobby da sessão de partida. Um item de navegação deve ser identificado por dados próprios e tratado somente no contexto certo; não apague ou sobrescreva inventário do jogador sem estratégia de restauração.
- Valide destino e disponibilidade antes de transferir; trate queda do servidor, desconexão e entrada repetida. Respeite proteção de áreas e regras de thread da plataforma.
- Teste primeiro acesso, troca de modo, falha na transferência, morte, reconexão e restauração do estado anterior.

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Velocity: mensagens de plugin](https://docs.papermc.io/velocity/dev/plugin-messaging/)
