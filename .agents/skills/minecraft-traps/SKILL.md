---
name: minecraft-traps
description: Projete armadilhas e gatilhos de jogo para plugins, mapas e minigames Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:95d35d160cba5e2e9421e2901bfa9e66509b8dd9d0f2b809503f6cf24bb78c68 -->

# Armadilhas e gatilhos

## Como e quando usar

- **Quando usar:** Quer armadilhas com gatilho, efeito e reset em mapas ou plugins.
- **Quando não usar como principal:** Precisa de um circuito simples de redstone sem mecânica de armadilha; prefira [minecraft-redstone](../minecraft-redstone/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete uma armadilha de lentidão com recarga para uma arena.” Se o agente aceitar invocação explícita, use `$minecraft-traps`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina gatilho, área, vítima, dono, efeito, duração e reset. Distinga uma armadilha física de redstone de uma mecânica implementada por plugin; valide edição e versão antes de combinar APIs e circuitos.
- Modele estados como armada, ativada, recarga e removida. Verifique mundo, região, equipe e permissões na ativação e novamente antes de efeitos atrasados. Decida se jogadores que saíram da área continuam elegíveis.
- Para dano ou mudança de blocos, coopere com proteção e eventos cancelados; não modifique uma região por caminho alternativo que ignore as regras do servidor. Limpe tarefas e entidades quando a partida termina ou o chunk descarrega.

## Exemplo

Uma placa de pressão ativa uma armadilha de lentidão: somente adversários na área configurada ativam o efeito; o dispositivo entra em recarga e depois volta a ficar armado. Defina duração e cooldown como configuração, teste aliados, região protegida, acionamento duplo e fim da partida durante a espera.

## Fontes

- [Paper: listeners](https://docs.papermc.io/paper/dev/event-listeners/)
- [WorldGuard: regiões](https://worldguard.enginehub.org/en/latest/developer/regions/spatial-queries/)
