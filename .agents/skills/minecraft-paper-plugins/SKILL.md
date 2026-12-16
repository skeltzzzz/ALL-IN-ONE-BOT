---
name: minecraft-paper-plugins
description: Desenvolva plugins Java para Paper, Spigot ou Bukkit, com eventos, comandos, configuração e persistência.
---
<!-- coderabbit-ai-generated:v1 -->


# Plugins Paper, Spigot e Bukkit

- Leia dependências, descritor do plugin, versão Java e convenções existentes. Identifique a API exata: Paper pode oferecer recursos não disponíveis no Spigot/Bukkit. Não misture plugin de servidor com mod de cliente ou add-on Bedrock.
- Registre comandos, permissões e listeners nos pontos exigidos pelo projeto e pela versão; trate configuração ausente e desligamento. Evite manter referências de jogador após desconexão quando um UUID basta.
- Acesse entidades, mundo e inventários somente no contexto permitido pela plataforma. Faça I/O fora da thread principal e retorne ao agendador correto antes de aplicar mudanças. Folia requer seus agendadores e regras regionais próprios: não assuma que código Bukkit tradicional é compatível.
- Construa e teste no servidor e versão alvo: habilitação, eventos, permissões, recarga ou reinício e persistência. Para GUIs, complemente com `minecraft-menus`.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:bcce1ac4e316696e0a9ea10fcc1a63835244cc0478fbf7424ecb3a6cc3aef1ad -->

## Guias especializados

- [Arquitetura e ciclo de vida](../minecraft-plugin-architecture/SKILL.md), [configuração](../minecraft-plugin-config/SKILL.md) e [integrações](../minecraft-plugin-integrations/SKILL.md).
- [Itens personalizados](../minecraft-custom-items/SKILL.md), [persistência](../minecraft-data-storage/SKILL.md) e [testes de plugins](../minecraft-plugin-testing/SKILL.md).

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:1d218b031c79330f29d5c439915e1e8905bc8934eeae0974e522b46948a3156d -->

## Outros guias de desenvolvimento

- [Ambiente](../minecraft-dev-environment/SKILL.md), [Kotlin](../minecraft-kotlin/SKILL.md), [eventos da API](../minecraft-event-api/SKILL.md) e [tarefas](../minecraft-scheduler-tasks/SKILL.md).
- [Encantamentos](../minecraft-enchantments/SKILL.md) e [pacotes](../minecraft-packets/SKILL.md).

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:191631df4cdad92266d428a7cd3df1bc4e0fe9d37c2c7b18de53883675fc1dd3 -->

## Comandos e versões

Consulte [comandos de plugin](../minecraft-plugin-commands/SKILL.md) e [compatibilidade](../minecraft-compatibility/SKILL.md) para registro e suporte a versões.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

- [Paper: início do desenvolvimento](https://docs.papermc.io/paper/dev/getting-started/)
- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: agendamento](https://docs.papermc.io/paper/dev/scheduler/)
- [Paper: plugin.yml](https://docs.papermc.io/paper/dev/plugin-yml/)
