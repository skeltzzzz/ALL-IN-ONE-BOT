---
name: minecraft-world-generation
description: Planeje e desenvolva geração de mundos, biomas, estruturas e terreno para Java ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


# Geração de mundo

- Determine edição, versão, tipo de mundo, seed e se o objetivo é gerar novo terreno ou alterar chunks já existentes. Alterações em geração normalmente afetam chunks gerados depois da mudança; preserve cópia do mundo existente.
- Em Java, confira na documentação do datapack da versão os registries, dimension types, biomas, estruturas e formatos de worldgen. Em Bedrock, use os recursos de geração e schemas suportados pelo alvo; não copie JSON Java para behavior packs.
- Declare condições de distribuição e dependências entre bioma, estrutura e dimensão. Reproduza com seed e coordenadas, e teste múltiplas seeds e bordas entre chunks.
- Valide carregamento dos dados e logs antes de explorar; teste em novo mundo descartável e documente como reverter a alteração.

## Fontes

- [Minecraft Wiki: world generation](https://minecraft.wiki/w/World_generation)
- [Minecraft Wiki: data pack](https://minecraft.wiki/w/Data_pack)
- [Bedrock: documentação de criadores](https://learn.microsoft.com/en-us/minecraft/creator/?view=minecraft-bedrock-stable)
