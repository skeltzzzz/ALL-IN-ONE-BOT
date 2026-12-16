---
name: minecraft-leaderboards
description: Implemente rankings e classificações de jogadores com persistência e atualização controlada.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:379a9b8a06d524925b8cc8546fb4d9b1e9d11a94e52681f51b52c0d3529fc84f -->

# Rankings de jogadores

## Como e quando usar

- **Quando usar:** Quer classificar jogadores por métrica, período ou temporada.
- **Quando não usar como principal:** Quer apenas desenhar um HUD sem regras de ranking; prefira [minecraft-scoreboards-hud](../minecraft-scoreboards-hud/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete um ranking semanal com critério de desempate definido.” Se o agente aceitar invocação explícita, use `$minecraft-leaderboards`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina métrica, período, ordenação, empates e inclusão de jogadores inativos. Use IDs estáveis para pontuação e nomes como exibição; descreva se o ranking é global, por modo ou por temporada.
- Armazene pontuações e atualização de temporada de forma consistente. Faça consultas paginadas com ordenação determinística e índice apropriado; se usar cache, defina validade e invalidação após mudança.
- Não execute consultas bloqueantes durante renderização de scoreboard ou interação. Exiba versão ou instante da atualização se a classificação puder estar defasada.
- Teste pontuações iguais, mudança de nome, temporada reiniciada, atualização simultânea e dados indisponíveis. Para HUD, complemente com [scoreboards](../minecraft-scoreboards-hud/SKILL.md).

## Fontes

- [Java: JDBC](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)
- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
