---
name: minecraft-clans-guilds
description: Projete clãs, guildas, cargos e relacionamentos persistentes para servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:0f840901a09282399227a9d5f824081c40201a08fe4ae3776b2113ae0c72918e -->

# Clãs e guildas

## Como e quando usar

- **Quando usar:** Quer organizações persistentes com membros, cargos ou alianças.
- **Quando não usar como principal:** O pedido trata apenas de um grupo temporário para uma partida; prefira [minecraft-parties-teams](../minecraft-parties-teams/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete convites e transferência de líder para um sistema de clãs.” Se o agente aceitar invocação explícita, use `$minecraft-clans-guilds`.


<!-- /coderabbit-ai-generated:v1 -->

- Modele clã, ID estável, nome visível, membros e cargos com permissões explícitas. Defina criação, convites, expulsão, promoção e transferência de liderança; valide unicidade com restrição no armazenamento, não apenas na interface.
- Determine regras de aliança, PvP, territórios e limites com o usuário. Mudanças concorrentes de cargo ou dono precisam verificar o estado atual; ao apagar clã, trate dependências, histórico e dados de território.
- Não use cor, prefixo ou nome exibido como autorização. Aplique permissão na ação e atualize caches ou outros servidores após commit; se a propagação falhar, mantenha uma forma de reconciliação.
- Teste criação simultânea com mesmo nome, saída do último líder, convite antigo, reinício e conflito de território. Combine com [regiões](../minecraft-areas/SKILL.md) quando houver proteção de área.

## Fontes

- [SQLite: transações](https://www.sqlite.org/lang_transaction.html)
- [WorldGuard: consultas de regiões](https://worldguard.enginehub.org/en/latest/developer/regions/spatial-queries/)
