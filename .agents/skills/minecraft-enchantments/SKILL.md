---
name: minecraft-enchantments
description: Implemente e configure encantamentos e efeitos personalizados em Minecraft respeitando versão e registries.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:40a86effb835ae6cdbd1c32c534a782b9c4b7e773904ef030e8a3679e228d068 -->

# Encantamentos e efeitos

## Como e quando usar

- **Quando usar:** Quer encantamentos ou efeitos vinculados a encantamentos.
- **Quando não usar como principal:** Precisa de uma habilidade geral sem relação com encantamentos; prefira [minecraft-combat-abilities](../minecraft-combat-abilities/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete um efeito de ferramenta verificando a API e a versão Paper.” Se o agente aceitar invocação explícita, use `$minecraft-enchantments`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique edição, versão, loader e objetivo: encantamento vanilla, dados de datapack ou efeito implementado pelo plugin são caminhos distintos. Lore e nome por si só não registram um encantamento nem são uma identidade confiável.
- Para Paper, confirme a API de registry e a fase suportada pela versão. A documentação atual exige mutações de registries no bootstrap de plugins Paper; não tente registrar conteúdos arbitrariamente durante `onEnable` ou em Spigot presumindo a mesma API.
- Para efeitos de plugin, armazene identidade e nível de forma compatível com o item, valide limites e aplique o efeito apenas em eventos apropriados. Defina regras de combinação, bigorna, troca de mão, morte e itens alterados por outros plugins.
- Teste criação, persistência após reinício, versões de cliente, nível inválido e conflito de eventos. Consulte formato e limites oficiais da versão antes de fornecer exemplos de datapack.

## Fontes

- [Paper: registries](https://docs.papermc.io/paper/dev/registries/)
- [Paper: PDC](https://docs.papermc.io/paper/dev/pdc/)
- [Minecraft Wiki: encantamentos](https://minecraft.wiki/w/Enchanting)
