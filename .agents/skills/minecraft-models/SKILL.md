---
name: minecraft-models
description: Modele blocos, itens e entidades Minecraft com Blockbench, texturas e animações adequadas à plataforma.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:40493bc7d3f2e9283c9d27d88b362f29f3a1248b2417f149e16f1d979d8a8d72 -->

# Modelos e animações

## Como e quando usar

- **Quando usar:** Quer criar geometria, UV ou animações de modelos Minecraft.
- **Quando não usar como principal:** Precisa somente de um PNG de textura sem modelo; prefira [minecraft-texture-design](../minecraft-texture-design/SKILL.md).
- **Como usar:** peça, por exemplo: “Modele uma espada no formato compatível com a edição e versão informadas.” Se o agente aceitar invocação explícita, use `$minecraft-models`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique se o alvo é item/bloco Java, entidade Bedrock ou modelo específico de mod/plugin. Escolha no Blockbench o formato de projeto e exportação correspondente; não assuma que geometria Bedrock é carregada como modelo vanilla Java.
- Planeje escala, origem, pivôs, hierarquia, UV e atlas de textura antes de animar. Confirme limites e capacidades do formato e da versão, incluindo quais transformações e animações o renderizador suporta.
- Entregue os identificadores e caminhos que conectam geometria, texturas, animações e definições do recurso. Teste orientação, transparência e poses no jogo, não apenas na prévia do editor.
- Para empacotamento e substituição de arquivos use `minecraft-resource-packs` ou `minecraft-bedrock-addons`, conforme a edição.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:02e3ccf3a2ec9d629eb9acaac4fea47fc6f300d686a8eda9693f56179ab5152e -->

## Guia especializado

- Para criar a imagem e ligá-la ao recurso, consulte [texturas e pixel art](../minecraft-texture-design/SKILL.md).

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:64ffb7ef025633d158f719266c00775e487591ee5ced05772dc82c117276ede0 -->

## Animação

Para interpolação Java e animações/controladores Bedrock, consulte [animações](../minecraft-animation/SKILL.md).

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

- [Blockbench Wiki](https://www.blockbench.net/wiki/)
- [Bedrock: documentação de criadores](https://learn.microsoft.com/en-us/minecraft/creator/?view=minecraft-bedrock-stable)
