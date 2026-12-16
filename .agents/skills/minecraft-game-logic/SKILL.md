---
name: minecraft-game-logic
description: Implemente lógica de minigames, partidas, classes, recompensas, cooldowns e progressão em Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:f12dc4424740dfda00c2f7362c9e90878395807c6a277247c53f767184b2ddac -->

# Lógica de jogo e minigames

## Como e quando usar

- **Quando usar:** Precisa modelar fases, estado ou regras centrais de minigame.
- **Quando não usar como principal:** O pedido é somente uma ideia sem implementar regras; prefira [minecraft-plugin-ideas](../minecraft-plugin-ideas/SKILL.md).
- **Como usar:** peça, por exemplo: “Modele espera, partida e encerramento de uma arena de equipes.” Se o agente aceitar invocação explícita, use `$minecraft-game-logic`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique plataforma, autoridade do servidor, participantes, limites e dados persistentes. Modele fases explícitas, como espera, preparação, partida e encerramento, com transições e condições de entrada/saída.
- Separe estado por partida e por jogador; trate desconexão, reconexão, desistência, morte, empate e reinício. Cancele tarefas e remova referências de sessão quando a partida termina.
- Para recompensas e cooldowns, defina unidade de tempo, ponto de início, validação da ação e persistência. Uma ação deve ser processada uma vez mesmo se o jogador repetir a interação ou o evento for entregue mais de uma vez.
- Teste transições válidas e inválidas, isolamento entre arenas, erros de armazenamento e eventos atrasados. Adapte threads e APIs à plataforma selecionada; para menus e plugins, use as respectivas skills.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:1759dfcd66623ca47e1edc9158048a3a5f4f2c6b4cf3dd744171ab2e1dd930c1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:b7dbc35fd87e9208c3e2bbbc439c9fa0e369763ab8e17874195b36afd3446729 -->

## Direção para este usuário

Ao projetar sistemas para este usuário, consulte a [direção de experiência](../minecraft-plugin-ideas/references/experiencia-original.md), adaptando-a ao sistema solicitado.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:0bffd9e8d4dbb4ed7b662ca9a5bd4f2aaf9db361c6de95e4f4fd3d6ed2e81749 -->

## Exemplos de sistemas

Para fluxos de viagem, exploração e compra, consulte os [exemplos originais](../minecraft-plugin-ideas/references/exemplos-originais.md).

## Exemplo: ciclo de arena

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

Para uma partida isolada, permita `ESPERA → PREPARAÇÃO → ATIVA → ENCERRAMENTO → ESPERA`. Ao atingir o mínimo de jogadores, inicie uma contagem na preparação; se cair abaixo do mínimo, cancele a tarefa e volte à espera. Ao iniciar a partida, bloqueie novas entradas e vincule cada jogador a uma única arena.

No encerramento, registre o resultado uma vez, entregue recompensas com uma chave única da partida por jogador e limpe temporizadores e sessão. Teste dois encerramentos consecutivos, desconexão durante a contagem e duas arenas simultâneas. A garantia de entrega única exige suporte transacional ou deduplicação persistente no armazenamento escolhido.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:e09bdd0032de4f4eb183476437b073914b77cc8023829727b3765b353950762f -->

## Guias especializados

- [Ideias de plugins](../minecraft-plugin-ideas/SKILL.md), [missões e progressão](../minecraft-quests-progression/SKILL.md), [combate e habilidades](../minecraft-combat-abilities/SKILL.md) e [lojas](../minecraft-shops-economy/SKILL.md).

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:a9c96606eb9ad737b0158f801c0b7aeeea54fc545d414b674673185f1ca18d74 -->

## Mais sistemas

Para [eventos de servidor](../minecraft-server-events/SKILL.md), [regiões](../minecraft-areas/SKILL.md), [NPCs e mobs](../minecraft-npcs-mobs/SKILL.md), [armadilhas](../minecraft-traps/SKILL.md), [instâncias de mundo](../minecraft-world-instances/SKILL.md) e [recompensas](../minecraft-rewards-systems/SKILL.md), use os respectivos guias.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:3928372a130b43bc51d83a49e77802e89e591e25018b1b028cad58ecf5e98021 -->

## Partidas e progressão avançada

- [Filas](../minecraft-matchmaking/SKILL.md), [grupos](../minecraft-parties-teams/SKILL.md), [clãs](../minecraft-clans-guilds/SKILL.md) e [classes](../minecraft-player-classes/SKILL.md).
- [Chefes](../minecraft-bosses-raids/SKILL.md), [dungeons](../minecraft-dungeons/SKILL.md) e [rankings](../minecraft-leaderboards/SKILL.md).

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: agendadores](https://docs.papermc.io/paper/dev/scheduler/)
- [Bedrock: Script API](https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/introduction?view=minecraft-bedrock-stable)
