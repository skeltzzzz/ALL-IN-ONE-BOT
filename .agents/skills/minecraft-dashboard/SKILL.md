---
name: minecraft-dashboard
description: Projete painéis web para gerenciar servidores e plugins Minecraft com ações autorizadas.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:12031cb4ab571b3b901e8b9b4c9f2df940c13c0437948bfa47eaf5352eb36a51 -->

# Painel web para servidores

## Como e quando usar

- **Quando usar:** Quer um painel web para administrar servidores ou plugins.
- **Quando não usar como principal:** A tarefa é somente integrar um comando do Discord; prefira [minecraft-discord](../minecraft-discord/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete uma tela web que altera a configuração autorizada de um servidor.” Se o agente aceitar invocação explícita, use `$minecraft-dashboard`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique operações, papéis e fontes de dados: configuração, jogadores, logs e métricas podem pertencer a serviços diferentes. Autenticação ao painel não substitui autorização por servidor e ação.
- Para comandos ou mudanças, valide os mesmos limites no backend e no plugin; registre autor, operação, resultado e identificador de solicitação sem gravar segredos. Mostre erro, progresso e estado real quando a operação for assíncrona.
- Separe leitura de execução e proteja credenciais de administração no servidor. Trate sessão expirada, CSRF conforme arquitetura e falha de conexão sem repetir ações mutáveis cegamente.
- Teste escopo entre servidores, usuário sem permissão, requisição duplicada, reinício e atualização concorrente de configuração. Use dados sintéticos em testes.

## Fontes

- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
- [Velocity: mensagens](https://docs.papermc.io/velocity/dev/plugin-messaging/)
