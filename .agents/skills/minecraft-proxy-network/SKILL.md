---
name: minecraft-proxy-network
description: Projete comunicação e transferência de jogadores entre servidores Minecraft com Velocity ou canais de mensagens.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:83dac53327013fbcf2060686aedac6234d16ef77c0f34869d204cc9272341492 -->

# Rede de servidores e proxies

## Como e quando usar

- **Quando usar:** Precisa comunicar backends ou transferir jogadores por proxy.
- **Quando não usar como principal:** Quer apenas autenticar usuários em um painel web; prefira [minecraft-dashboard](../minecraft-dashboard/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete transferência entre dois servidores Velocity com timeout.” Se o agente aceitar invocação explícita, use `$minecraft-proxy-network`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique proxy, servidores de backend, versão, modo de autenticação e encaminhamento de identidade. Defina qual serviço é autoritativo para grupos, economia e sessões; não confunda mensagens de plugin com armazenamento durável ou transação.
- Em canais de mensagens, valide origem e conteúdo, registre canais e trate mensagens desconhecidas ou duplicadas. No Velocity, marque mensagens que não devem ser repassadas conforme a documentação para evitar que clientes se passem pelo proxy ou backend.
- Crie operações com ID, tempo limite e política de repetição; para pagamentos e recompensas, deduplique no armazenamento compartilhado ou no serviço responsável. Um backend indisponível ou uma mensagem perdida não equivale a sucesso.
- Teste transferência, desconexão, reinício, mensagem repetida e falha do backend. Restrinja o acesso aos backends conforme a topologia; nunca presuma que informações recebidas diretamente do cliente são autenticadas.

## Fontes

- [Velocity: mensagens entre plugins](https://docs.papermc.io/velocity/dev/plugin-messaging/)
- [Velocity: fundamentos da API](https://docs.papermc.io/velocity/dev/api-basics/)
