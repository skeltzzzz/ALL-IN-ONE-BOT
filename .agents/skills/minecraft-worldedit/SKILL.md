---
name: minecraft-worldedit
description: Integre WorldEdit e operações de região em ferramentas de construção e plugins Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:30787bf815453845cdb996877e551f8fba3ae26ce133f9924cf85cfc8e103df2 -->

# WorldEdit e operações em área

## Como e quando usar

- **Quando usar:** Quer selecionar ou alterar regiões usando a API WorldEdit.
- **Quando não usar como principal:** Quer apenas verificar a proteção de uma área; prefira [minecraft-areas](../minecraft-areas/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete uma operação WorldEdit com limites e reversão em mundo de teste.” Se o agente aceitar invocação explícita, use `$minecraft-worldedit`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique versão de Minecraft, servidor e API WorldEdit ou implementação compatível. Defina seleção, mundo, limites e finalidade antes de alterar blocos; não trate nomes de comandos ou APIs de forks como garantidos em todas as versões.
- Use as abstrações de sessão e edição documentadas pela versão e feche recursos conforme contrato. Verifique permissões, proteção, volume e impacto de chunks; programe trabalho no contexto suportado pelo servidor e pela ferramenta.
- Para mudanças destrutivas, planeje reversão ou cópia do mundo e preserve entidades e dados especiais quando a tarefa exigir. Evite assumir que todo formato de estrutura preserva blocos, dados e entidades da mesma maneira.
- Teste seleção vazia, limites, regiões protegidas, falha parcial e undo em mundo descartável. Não exponha operações administrativas a jogadores sem autorização apropriada.

## Fontes

- [WorldEdit: API](https://worldedit.enginehub.org/en/latest/api/)
- [WorldGuard: regiões](https://worldguard.enginehub.org/en/latest/developer/regions/spatial-queries/)
