---
name: minecraft-npcs-mobs
description: Desenvolva NPCs e mobs personalizados em plugins Paper e integrações como Citizens.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:c8b27dabd8bd7e0651344a9713abdea96924e74c9482fbc5cd66496be01665f8 -->

# NPCs e mobs personalizados

## Como e quando usar

- **Quando usar:** Quer entidades ou NPCs interativos e seu ciclo de vida.
- **Quando não usar como principal:** O pedido é uma luta de chefe com fases e raid; prefira [minecraft-bosses-raids](../minecraft-bosses-raids/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie um NPC Citizens que abra um menu na versão do servidor.” Se o agente aceitar invocação explícita, use `$minecraft-npcs-mobs`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique se o pedido é entidade real do servidor, NPC fornecido por plugin ou entidade apenas visual. Defina necessidade de hitbox, pathfinding, persistência, interação, equipamentos e visibilidade; uma entidade visual pode não gerar os mesmos eventos de uma entidade real.
- Ao integrar Citizens, verifique versão, dependência e disponibilidade antes de acessar seu registro de NPCs. Use identificadores estáveis e eventos/traits da API disponível; não presuma que uma referência a entidade continua válida após despawn ou recarga de chunk.
- Para mobs, defina criação, marcação, propriedade de arena, recompensas e limpeza por ciclo de vida. Confirme compatibilidade com proteção, chunks e outros plugins; não duplique recompensas em morte ou remoção repetida.
- Teste spawn, interação, morte, reload do chunk, reinício, plugin ausente e dois mundos. Use API pública e evite depender de internals do servidor sem exigência e plano de versões.

## Fontes

- [Citizens: API](https://wiki.citizensnpcs.co/API)
- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: display entities](https://docs.papermc.io/paper/dev/display-entities/)
