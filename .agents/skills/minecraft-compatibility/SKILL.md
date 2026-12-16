---
name: minecraft-compatibility
description: Planeje compatibilidade entre versões, APIs e loaders em projetos de desenvolvimento Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Compatibilidade e migração

- Defina matriz concreta: versões de Minecraft, software de servidor, Java, APIs e cliente. Compile e teste cada combinação prometida; a existência de uma dependência não comprova execução em todas.
- Separe código comum das chamadas dependentes de versão. Evite internals quando a API pública resolver; se usar internals, isole adaptadores e teste carregamento e comportamento em cada versão suportada.
- Confira mudanças em metadados, componentes de item, datapacks e resource packs; forneça migração de dados e teste em cópia de mundo antes de atualizar. Não aplique formato Java em Bedrock.
- Especifique versão mínima e condições de fallback. Ao detectar versão incompatível, apresente erro claro em vez de produzir dados parcialmente migrados.

## Fontes

- [Paper: configuração de projeto](https://docs.papermc.io/paper/dev/project-setup/)
- [Paper: componentes de dados](https://docs.papermc.io/paper/dev/data-component-api/)
- [Minecraft Wiki: resource pack](https://minecraft.wiki/w/Resource_pack)
