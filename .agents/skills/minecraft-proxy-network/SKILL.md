---
name: minecraft-proxy-network
description: Projete comunicação e transferência de jogadores entre servidores Minecraft com Velocity ou canais de mensagens.
---
<!-- coderabbit-ai-generated:v1 -->


# Rede de servidores e proxies

- Identifique proxy, servidores de backend, versão, modo de autenticação e encaminhamento de identidade. Defina qual serviço é autoritativo para grupos, economia e sessões; não confunda mensagens de plugin com armazenamento durável ou transação.
- Em canais de mensagens, valide origem e conteúdo, registre canais e trate mensagens desconhecidas ou duplicadas. No Velocity, marque mensagens que não devem ser repassadas conforme a documentação para evitar que clientes se passem pelo proxy ou backend.
- Crie operações com ID, tempo limite e política de repetição; para pagamentos e recompensas, deduplique no armazenamento compartilhado ou no serviço responsável. Um backend indisponível ou uma mensagem perdida não equivale a sucesso.
- Teste transferência, desconexão, reinício, mensagem repetida e falha do backend. Restrinja o acesso aos backends conforme a topologia; nunca presuma que informações recebidas diretamente do cliente são autenticadas.

## Fontes

- [Velocity: mensagens entre plugins](https://docs.papermc.io/velocity/dev/plugin-messaging/)
- [Velocity: fundamentos da API](https://docs.papermc.io/velocity/dev/api-basics/)
