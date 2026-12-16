---
name: minecraft-chat-moderation
description: Implemente canais de chat e moderação para servidores Minecraft com compatibilidade de API.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:7474ee1c2e50de2769bee68c8b98da2971c261cf2b6c2521fce886a30b98b7ed -->

# Chat e moderação

## Como e quando usar

- **Quando usar:** Precisa de canais de chat, mute ou moderação de mensagens.
- **Quando não usar como principal:** Quer somente personalizar uma mensagem exibida pelo plugin; prefira [minecraft-text](../minecraft-text/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie um canal de chat de equipe para a versão Paper do projeto.” Se o agente aceitar invocação explícita, use `$minecraft-chat-moderation`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina canais, destinatários, permissões e regras de mute. Identifique edição, servidor e versão; no Paper, confira se o evento de chat é assíncrono e quais operações podem ser feitas no contexto do evento.
- Trate conteúdo de jogador como dado. Em componentes ou MiniMessage, não interprete nomes e mensagens como tags; controle menções ao retransmitir para Discord e preserve a origem da mensagem.
- Para mute, registre identidade estável, emissor, início, expiração e motivo segundo os requisitos. Ao expirar ou revogar, invalide cache e comunique servidores relevantes sem depender apenas de estado local.
- Teste canais sem destinatários, usuário silenciado, mudança de permissão, plugin de chat concorrente e falha da integração. Mantenha política de retenção e visibilidade dos registros conforme configuração do servidor.

## Fontes

- [Paper: eventos de chat](https://docs.papermc.io/paper/dev/chat-events/)
- [Adventure: placeholders](https://docs.papermc.io/adventure/minimessage/dynamic-replacements/)
