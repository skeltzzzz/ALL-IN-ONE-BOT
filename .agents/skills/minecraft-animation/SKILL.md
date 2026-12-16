---
name: minecraft-animation
description: Crie animações de entidades, modelos e efeitos visuais Minecraft para Java ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


# Animações e efeitos

- Determine edição, versão e alvo: entidade Bedrock e suas animações/controladores, ou entidades de exibição Java gerenciadas pelo servidor. Não trate transformações e formatos das duas edições como equivalentes.
- Para Bedrock, mapeie identificadores de geometria, animação, controlador e entidade de cliente; defina estado inicial, gatilhos e retorno. Verifique suporte de cada componente na versão do pack e teste em cliente real.
- Para Java Paper, entidades de exibição podem representar texto, blocos ou itens; use interpolação conforme a API e a versão. Defina duração, coordenação, visibilidade e remoção, especialmente após reinício ou saída de jogadores.
- Limite criação de entidades e frequência de atualização de acordo com medição; teste atraso, chunk descarregado, desconexão e limpeza. Renderização e colisão não são intercambiáveis: displays não são substitutos automáticos de entidades interativas.

## Fontes

- [Paper: display entities](https://docs.papermc.io/paper/dev/display-entities/)
- [Bedrock: visão geral de animações](https://learn.microsoft.com/en-us/minecraft/creator/documents/animations/animationsoverview?view=minecraft-bedrock-stable)
