---
name: minecraft-bedrock-addons
description: Crie behavior packs, add-ons e scripts para Minecraft Bedrock, incluindo manifest e Script API.
---
<!-- coderabbit-ai-generated:v1 -->


# Add-ons Bedrock

- Identifique versão estável ou preview, plataforma e recursos experimentais realmente necessários. Escolha versões de módulos e `min_engine_version` conforme a documentação do alvo, sem copiar valores antigos como padrão universal.
- Separe behavior pack e resource pack; gere UUIDs distintos para header e módulos, mantenha referências de dependência coerentes e declare o módulo de script e dependências de APIs utilizadas no manifest.
- Entidades, itens, blocos e componentes são orientados por arquivos e dependem de `format_version`; valide identificadores, eventos e schemas contra a versão alvo. Para scripts, respeite fases de inicialização, permissões e operações permitidas pelo evento.
- Teste importação, ativação, logs de conteúdo, persistência e recuperação de erro num mundo de teste. Para formulários, consulte `minecraft-menus`.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:1d5a7e47fc276e72a20cf5d77730c6a95369ef3876b90e14ff13fdf8da31093a -->

## Outros guias Bedrock

Consulte [Script API](../minecraft-bedrock-scripting/SKILL.md), [receitas](../minecraft-recipes/SKILL.md) e [blocos personalizados](../minecraft-custom-blocks/SKILL.md).

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Bedrock: behavior pack](https://learn.microsoft.com/en-us/minecraft/creator/documents/behaviorpack?view=minecraft-bedrock-stable)
- [Bedrock: introdução a scripts](https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/introduction?view=minecraft-bedrock-stable)
- [Bedrock: documentação de criadores](https://learn.microsoft.com/en-us/minecraft/creator/?view=minecraft-bedrock-stable)
