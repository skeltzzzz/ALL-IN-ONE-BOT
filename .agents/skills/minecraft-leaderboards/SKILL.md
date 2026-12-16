---
name: minecraft-leaderboards
description: Implemente rankings e classificações de jogadores com persistência e atualização controlada.
---
<!-- coderabbit-ai-generated:v1 -->


# Rankings de jogadores

- Defina métrica, período, ordenação, empates e inclusão de jogadores inativos. Use IDs estáveis para pontuação e nomes como exibição; descreva se o ranking é global, por modo ou por temporada.
- Armazene pontuações e atualização de temporada de forma consistente. Faça consultas paginadas com ordenação determinística e índice apropriado; se usar cache, defina validade e invalidação após mudança.
- Não execute consultas bloqueantes durante renderização de scoreboard ou interação. Exiba versão ou instante da atualização se a classificação puder estar defasada.
- Teste pontuações iguais, mudança de nome, temporada reiniciada, atualização simultânea e dados indisponíveis. Para HUD, complemente com [scoreboards](../minecraft-scoreboards-hud/SKILL.md).

## Fontes

- [Java: JDBC](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)
- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
