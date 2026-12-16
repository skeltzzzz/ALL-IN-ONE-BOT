---
name: minecraft-compatibility
description: Planeje compatibilidade entre versões, APIs e loaders em projetos de desenvolvimento Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:975bfade46e72cb5ba36daab8a2e2cf91f27be0f7ff1c93dd0e07d165acba740 -->

# Compatibilidade e migração

## Como e quando usar

- **Quando usar:** Precisa suportar ou migrar entre versões, servidores ou loaders.
- **Quando não usar como principal:** Quer criar um ambiente local sem definir compatibilidade entre versões; prefira [minecraft-dev-environment](../minecraft-dev-environment/SKILL.md).
- **Como usar:** peça, por exemplo: “Monte uma matriz de suporte para duas versões específicas do Paper.” Se o agente aceitar invocação explícita, use `$minecraft-compatibility`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina matriz concreta: versões de Minecraft, software de servidor, Java, APIs e cliente. Compile e teste cada combinação prometida; a existência de uma dependência não comprova execução em todas.
- Separe código comum das chamadas dependentes de versão. Evite internals quando a API pública resolver; se usar internals, isole adaptadores e teste carregamento e comportamento em cada versão suportada.
- Confira mudanças em metadados, componentes de item, datapacks e resource packs; forneça migração de dados e teste em cópia de mundo antes de atualizar. Não aplique formato Java em Bedrock.
- Especifique versão mínima e condições de fallback. Ao detectar versão incompatível, apresente erro claro em vez de produzir dados parcialmente migrados.

## Fontes

- [Paper: configuração de projeto](https://docs.papermc.io/paper/dev/project-setup/)
- [Paper: componentes de dados](https://docs.papermc.io/paper/dev/data-component-api/)
- [Minecraft Wiki: resource pack](https://minecraft.wiki/w/Resource_pack)
