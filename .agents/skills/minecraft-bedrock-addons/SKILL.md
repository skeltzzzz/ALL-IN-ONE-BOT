---
name: minecraft-bedrock-addons
description: Crie behavior packs, add-ons e scripts para Minecraft Bedrock, incluindo manifest e Script API.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:b91dfd690c56ed5017b4704529b51db04acc3dd7e18f0992db24b60dbf2901d4 -->

# Add-ons Bedrock

## Como e quando usar

- **Quando usar:** Quer montar um add-on Bedrock e seus behavior ou resource packs.
- **Quando não usar como principal:** O projeto é exclusivamente um plugin Paper Java; prefira [minecraft-paper-plugins](../minecraft-paper-plugins/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie a estrutura de um add-on Bedrock para a versão que eu informar.” Se o agente aceitar invocação explícita, use `$minecraft-bedrock-addons`.


<!-- /coderabbit-ai-generated:v1 -->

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
