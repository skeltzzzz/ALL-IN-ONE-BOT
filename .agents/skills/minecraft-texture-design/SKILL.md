---
name: minecraft-texture-design
description: Crie texturas pixel art e integre ícones de itens, blocos e modelos em resource packs Java ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:4fe67ab3523a1d2d7b9d173f8118f20ab146461179c679ce2fec626272f122ab -->

# Texturas e pixel art

## Como e quando usar

- **Quando usar:** Quer desenhar ou integrar texturas pixel art de recursos.
- **Quando não usar como principal:** Quer somente implementar lógica de item em plugin Paper sem alterar a aparência; prefira [minecraft-custom-items](../minecraft-custom-items/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie uma textura de ícone para um item Bedrock na versão alvo.” Se o agente aceitar invocação explícita, use `$minecraft-texture-design`.


<!-- /coderabbit-ai-generated:v1 -->

- Determine edição, versão, alvo (item, bloco, entidade ou interface), dimensão, estilo e se há pack existente. Solicite ou preserve os arquivos de origem e a licença dos assets; não substitua texturas genéricas quando o pedido for um item exclusivo.
- Desenhe em escala de pixels inteira, com transparência e contorno coerentes; use paleta limitada, contraste visível em fundos claros e escuros e uma silhueta legível em tamanho de inventário. Teste também na mão, no chão ou no modelo específico, quando aplicável.
- Em Java, confira a definição de modelo e de item correspondente à versão, pois a associação entre item, modelo e dados mudou ao longo das versões. Em Bedrock, mapeie o identificador de textura no atlas e referencie-o no componente de ícone do item. Um arquivo PNG sozinho não registra um item.

## Exemplo: ícone Bedrock na API de conteúdo estável

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:585f4d38081ad4b9e22b46dd18e3daeaddd00d419dd4a45c6db072122a217b08 -->

Em um resource pack Bedrock ativo, coloque a imagem em `textures/items/runa_azul.png` e acrescente a entrada abaixo ao `textures/item_texture.json` existente, preservando outras entradas:

<!-- /coderabbit-ai-generated:v1 -->

```json
{
  "resource_pack_name": "meu_pack",
  "texture_name": "atlas.items",
  "texture_data": {
    "runa_azul": { "textures": "textures/items/runa_azul" }
  }
}
```

No objeto `components` da definição do item Bedrock, o trecho correspondente é:

```json
{ "minecraft:icon": { "textures": { "default": "runa_azul" } } }
```

Esse trecho não é uma definição completa: forneça identificador, versão de formato, manifestos e dependências válidos para o alvo. Evite sobrescrever o atlas existente e teste a textura no cliente com os packs corretos ativos.

## Fontes

- [Bedrock: componente minecraft:icon](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/itemreference/examples/itemcomponents/minecraft_icon?view=minecraft-bedrock-stable)
- [Mojang: atlas de referência](https://github.com/Mojang/bedrock-samples/blob/main/resource_pack/textures/item_texture.json)
- [Java: definição de modelo de item](https://minecraft.wiki/w/Items_model_definition)
- [Blockbench Wiki](https://www.blockbench.net/wiki/)
