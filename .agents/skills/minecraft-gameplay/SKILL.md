---
name: minecraft-gameplay
description: Investigue mecânicas de jogo, sobrevivência, combate, mobs, itens e progressão em Minecraft Java ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:3318a69cbd5ffd977d8720e576ea0eab38d42c4d9d15e3167be4bccc66cf5a9f -->

# Mecânicas e sobrevivência

## Como e quando usar

- **Quando usar:** Quer explicar mecânicas de sobrevivência ou regras do jogo.
- **Quando não usar como principal:** Precisa implementar código de plugin para alterar essas regras; prefira [minecraft-paper-plugins](../minecraft-paper-plugins/SKILL.md).
- **Como usar:** peça, por exemplo: “Explique os requisitos de spawn para a edição e versão que eu informar.” Se o agente aceitar invocação explícita, use `$minecraft-gameplay`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique edição, versão, dificuldade, modo e regras relevantes antes de calcular taxas ou recomendar uma mecânica. As versões Java e Bedrock podem divergir em desova, combate, aldeões e geração.
- Separe regra confirmada de hipótese; detalhe pré-requisitos mensuráveis, limites e resultado esperado. Para uma farm, considere carregamento de chunks, distância do jogador, limites de mobs e condições de luz específicas da edição.
- Para progressão ou combate, explique materiais, riscos, alternativas disponíveis e como verificar o resultado no mundo do usuário. Não afirme probabilidades ou quantidades sem fonte correspondente à versão.
- Ao orientar experimentos, use um mundo de teste e registre condições iniciais. Para automação física, combine com `minecraft-redstone`.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:e2effb2d9644a35261fe5a52d1c795af273a39284d91e2d273ac9fa59e90c978 -->

## Exemplo: tempo de jogo

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:36d2a6fd9dc11da85b5d283d00ec46f3d7bf251437191eb34451a4e82b27a8b0 -->

Java e Bedrock usam ticks de jogo; a taxa padrão é 20 ticks por segundo. Assim, 100 ticks correspondem a cinco segundos **se** o mundo processar 20 ticks por segundo; com atraso do servidor, a duração real pode ser maior. A taxa pode ser configurável conforme a edição e a versão. Diferencie esse relógio de tempo real e de random ticks ao explicar farms ou timers.

<!-- /coderabbit-ai-generated:v1 -->

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Minecraft Wiki: mechanics](https://minecraft.wiki/w/Mechanics)
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:a54686045648e8875fc27d446a62c9e19cbc16fd5c2ab51785562e4109f5d942 -->

- [Minecraft Wiki: spawning](https://minecraft.wiki/w/Mob_spawning)

<!-- /coderabbit-ai-generated:v1 -->
- [Minecraft Wiki: game tick](https://minecraft.wiki/w/Tick)
