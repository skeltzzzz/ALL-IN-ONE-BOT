---
name: minecraft-building
description: Planeje construções, paletas de blocos e layouts de mundos em Minecraft Java ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:d1fdfd9c58fc6592a1d1a3a6b8e79c76a810f48a9c23de5dd5ab8e1cb9d9f8c3 -->

# Construção e paletas

## Como e quando usar

- **Quando usar:** Quer plantas, blocos ou paletas para construir no jogo.
- **Quando não usar como principal:** O pedido é modelar e exportar um item 3D; prefira [minecraft-models](../minecraft-models/SKILL.md).
- **Como usar:** peça, por exemplo: “Planeje uma torre de madeira 9×9 para a edição e versão informadas.” Se o agente aceitar invocação explícita, use `$minecraft-building`.


<!-- /coderabbit-ai-generated:v1 -->

- Peça ou infira tema, escala, bioma, versão, dimensões e finalidade; diferencie decoração de requisitos funcionais como circulação, iluminação e acesso de mobs.
- Entregue planta por camadas ou coordenadas relativas, dimensões externas, materiais e ordem de construção. Indique quais blocos são estruturais e quais podem ser trocados, incluindo orientação de escadas e lajes quando importar.
- Forme paletas com contraste de valor, material principal, secundário e acento. Verifique a disponibilidade de cada bloco na edição e versão; ofereça substituições existentes se necessário.
- Para estruturas interativas, coordene com `minecraft-redstone`; para modelos e texturas personalizados, use `minecraft-models` e `minecraft-resource-packs`.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:4e0c50d22a006e047bd193c757f1ef0bcbccd000b0f00345185cefb99a675875 -->

## Exemplo: abrigo compacto

Para Java e Bedrock 1.20 ou posterior, em terreno plano: use 25 tábuas no piso (`x=0..4`, `z=0..4`, `y=0`); nas quatro quinas, erga troncos de carvalho em `y=1..3`. Preencha as demais posições do perímetro em `y=1..3` com tábuas, exceto `(2,1,0)` e `(2,2,0)` para a porta. Cubra toda a área `x=0..4`, `z=0..4` em `y=4` com tábuas.

A estrutura usa 12 troncos, 84 tábuas e uma porta; o interior mede 3×3 blocos. Acrescente iluminação e detalhes conforme o uso. O eixo e a origem são relativos ao canto do piso.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Minecraft Wiki: blocos](https://minecraft.wiki/w/Block)
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:037b8ef3558e4c7da2db02cb8a440b1b7831fd980851cbef715e8cf95066c551 -->

- [Minecraft Wiki: construções](https://minecraft.wiki/w/Building)

<!-- /coderabbit-ai-generated:v1 -->
