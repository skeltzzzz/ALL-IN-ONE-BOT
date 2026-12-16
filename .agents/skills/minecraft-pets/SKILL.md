---
name: minecraft-pets
description: Implemente pets, companheiros e montarias em sistemas Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:f6fa859ba3586494f6bf0f509f6d01503726f448f6854fa9846b11d9d76e2d80 -->

# Pets e companheiros

## Como e quando usar

- **Quando usar:** Quer companheiros ou montarias com dono e ciclo de vida.
- **Quando não usar como principal:** Quer um mob de combate de chefe com fases; prefira [minecraft-bosses-raids](../minecraft-bosses-raids/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete um pet que acompanhe seu dono entre mundos permitidos.” Se o agente aceitar invocação explícita, use `$minecraft-pets`.


<!-- /coderabbit-ai-generated:v1 -->

- Determine entidade real, NPC ou efeito visual, dono, habilidades e locais permitidos. Defina spawn, despawn, persistência, nome, dano e comportamento ao mudar de mundo ou entrar em arena.
- Guarde ID do pet e UUID do dono; uma referência de entidade pode deixar de ser válida quando chunk descarrega. Evite criar outra entidade no reconnect antes de decidir como recuperar a anterior.
- Faça ações de IA, teleporte e remoção no contexto permitido pela plataforma; limite frequência com base em medição. Não suponha que uma display entity possui colisão ou IA de mob.
- Teste troca de mundo, morte do dono, entidade já removida, reinício e restrição por região. Preserve a autoridade de outros plugins que controlam NPCs.

## Fontes

- [Paper: display entities](https://docs.papermc.io/paper/dev/display-entities/)
- [Citizens: API](https://wiki.citizensnpcs.co/API)
