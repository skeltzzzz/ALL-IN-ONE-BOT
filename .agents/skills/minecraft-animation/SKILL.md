---
name: minecraft-animation
description: Crie animações de entidades, modelos e efeitos visuais Minecraft para Java ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:586a9dba688bb4a484ef61bb3fe6752b5476dade6b4da5e6bc6afbf7c8a19b9d -->

# Animações e efeitos

## Como e quando usar

- **Quando usar:** Quer animar entidades, modelos ou displays na edição informada.
- **Quando não usar como principal:** A tarefa é somente desenhar a textura estática; prefira [minecraft-texture-design](../minecraft-texture-design/SKILL.md).
- **Como usar:** peça, por exemplo: “Anime a rotação de um display no Paper da versão do projeto.” Se o agente aceitar invocação explícita, use `$minecraft-animation`.


<!-- /coderabbit-ai-generated:v1 -->

- Determine edição, versão e alvo: entidade Bedrock e suas animações/controladores, ou entidades de exibição Java gerenciadas pelo servidor. Não trate transformações e formatos das duas edições como equivalentes.
- Para Bedrock, mapeie identificadores de geometria, animação, controlador e entidade de cliente; defina estado inicial, gatilhos e retorno. Verifique suporte de cada componente na versão do pack e teste em cliente real.
- Para Java Paper, entidades de exibição podem representar texto, blocos ou itens; use interpolação conforme a API e a versão. Defina duração, coordenação, visibilidade e remoção, especialmente após reinício ou saída de jogadores.
- Limite criação de entidades e frequência de atualização de acordo com medição; teste atraso, chunk descarregado, desconexão e limpeza. Renderização e colisão não são intercambiáveis: displays não são substitutos automáticos de entidades interativas.

## Fontes

- [Paper: display entities](https://docs.papermc.io/paper/dev/display-entities/)
- [Bedrock: visão geral de animações](https://learn.microsoft.com/en-us/minecraft/creator/documents/animations/animationsoverview?view=minecraft-bedrock-stable)
