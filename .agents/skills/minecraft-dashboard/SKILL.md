---
name: minecraft-dashboard
description: Projete painéis web para gerenciar servidores e plugins Minecraft com ações autorizadas.
---
<!-- coderabbit-ai-generated:v1 -->


# Painel web para servidores

- Identifique operações, papéis e fontes de dados: configuração, jogadores, logs e métricas podem pertencer a serviços diferentes. Autenticação ao painel não substitui autorização por servidor e ação.
- Para comandos ou mudanças, valide os mesmos limites no backend e no plugin; registre autor, operação, resultado e identificador de solicitação sem gravar segredos. Mostre erro, progresso e estado real quando a operação for assíncrona.
- Separe leitura de execução e proteja credenciais de administração no servidor. Trate sessão expirada, CSRF conforme arquitetura e falha de conexão sem repetir ações mutáveis cegamente.
- Teste escopo entre servidores, usuário sem permissão, requisição duplicada, reinício e atualização concorrente de configuração. Use dados sintéticos em testes.

## Fontes

- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
- [Velocity: mensagens](https://docs.papermc.io/velocity/dev/plugin-messaging/)
