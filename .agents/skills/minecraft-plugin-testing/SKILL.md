---
name: minecraft-plugin-testing
description: Crie testes para plugins Paper e Bukkit, com mocks e verificação em servidor real.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:1948ff206b748803a2fead3c02a19dacacc74877400cd839c08206be724b75c1 -->

# Testes de plugins

## Como e quando usar

- **Quando usar:** Quer testes automatizados ou em servidor para plugin Paper/Bukkit.
- **Quando não usar como principal:** Quer investigar desempenho de uma instância já em produção; prefira [minecraft-testing-performance](../minecraft-testing-performance/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie testes de permissão e cancelamento para este listener Paper.” Se o agente aceitar invocação explícita, use `$minecraft-plugin-testing`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique versão de Paper/Bukkit, Java e ferramentas existentes. Teste regras de domínio com objetos comuns, sem inicializar servidor; use mocks adequados à versão apenas para fronteiras da API. Não trate um mock como prova de compatibilidade com todas as implementações do servidor.
- Cubra ativação, registro de eventos e comandos, permissões, casos inválidos, dados persistentes e desligamento. Para menus, teste cliques normais, shift-click, teclas numéricas, arraste e fechamento. Para operações econômicas, teste concorrência e falhas parciais.
- Para comportamento de chunks, eventos, rede, ordem de plugins e desempenho, execute também um servidor de teste compatível quando viável. Registre versão exata e diferencie compilação, teste unitário e execução no jogo.
- Para dados, use fixtures isoladas e verifique migração e restauração. Não rode testes destrutivos contra mundos, servidores ou bancos de usuários.

## Fontes

- [MockBukkit: documentação](https://docs.mockbukkit.org/)
- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: inventários personalizados](https://docs.papermc.io/paper/dev/custom-inventory-holder/)
