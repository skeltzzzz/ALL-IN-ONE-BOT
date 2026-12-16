---
name: minecraft-custom-blocks
description: Crie blocos personalizados e seus comportamentos para mods, plugins ou add-ons Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


# Blocos personalizados

- Identifique edição, versão e mecanismo: bloco de mod Java, combinação de recursos/plugin ou bloco definido em add-on Bedrock. Não afirme que um plugin Paper comum registra novo bloco vanilla para o cliente sem considerar dependências e protocolo.
- Defina identidade, modelo/textura, orientação, colisão, quebra, drop e persistência. Em Bedrock, verifique formato do bloco, componentes e capacidades experimentais na versão; em Java, use o loader ou técnica explicitamente adotados pelo projeto.
- Garanta que conversão de mundo, chunk, proteção de região e remoção não deixem dados órfãos. Para itens que representam blocos, associe identidade de forma verificável e valide a ação no servidor.
- Teste instalação, quebra com e sem ferramenta, explosão, descarregamento de chunk, reinício e ausência do resource pack.

## Fontes

- [Bedrock: documentação de criadores](https://learn.microsoft.com/en-us/minecraft/creator/?view=minecraft-bedrock-stable)
- [Fabric: desenvolvimento](https://docs.fabricmc.net/develop/)
- [Paper: PDC](https://docs.papermc.io/paper/dev/pdc/)
