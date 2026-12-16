---
name: minecraft-plugin-architecture
description: Estruture plugins Paper, Spigot ou Bukkit em serviços, listeners e ciclos de vida testáveis.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:7cd04d92fe401b0eabf2ef203fbe551a8a555117b19d593e90519da4ad342148 -->

# Arquitetura de plugins de servidor

## Como e quando usar

- **Quando usar:** Quer separar serviços, listeners e ciclo de vida de plugin.
- **Quando não usar como principal:** Precisa apenas registrar um comando específico; prefira [minecraft-plugin-commands](../minecraft-plugin-commands/SKILL.md).
- **Como usar:** peça, por exemplo: “Organize este plugin Paper em serviços e adaptadores de dados.” Se o agente aceitar invocação explícita, use `$minecraft-plugin-architecture`.


<!-- /coderabbit-ai-generated:v1 -->

- Examine a API alvo, versão do servidor, Java, build, descritor e padrão já adotado. Não transforme um projeto pequeno em uma estrutura complexa sem necessidade; mantenha um ponto claro de composição em `onEnable` e liberação em `onDisable`.
- Faça listeners e comandos traduzirem entradas da API para serviços de domínio. Serviços recebem dependências explícitas; armazenamento e integrações externas ficam atrás de interfaces pequenas. Não use `Player` ou `Inventory` como chave persistente: prefira UUID e identificadores do domínio.
- Defina quem cria e encerra tarefas, conexões, caches e sessões. Na desativação, impeça novos trabalhos, conclua ou cancele operações conforme a garantia do projeto e feche recursos; não dependa de `/reload` para persistência.
- O estado de mundo e jogadores deve seguir as regras de thread da plataforma. No Folia, use o scheduler apropriado para entidade ou região; uma troca simples para o scheduler Bukkit não demonstra compatibilidade.

## Exemplo de fluxo

Um clique de loja é capturado pelo listener, que identifica o menu e chama `LojaService.comprar(jogadorId, produtoId)`. O serviço valida regras e solicita a transação; o adaptador de inventário entrega o item no contexto correto. Teste permissão negada, saldo insuficiente, clique repetido e falha de armazenamento.

## Fontes

- [Paper: como funcionam plugins](https://docs.papermc.io/paper/dev/how-do-plugins-work/)
- [Paper: agendamento](https://docs.papermc.io/paper/dev/scheduler/)
- [Paper: suporte ao Folia](https://docs.papermc.io/paper/dev/folia-support/)
