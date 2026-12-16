---
name: minecraft-npcs-mobs
description: Desenvolva NPCs e mobs personalizados em plugins Paper e integrações como Citizens.
---
<!-- coderabbit-ai-generated:v1 -->


# NPCs e mobs personalizados

- Identifique se o pedido é entidade real do servidor, NPC fornecido por plugin ou entidade apenas visual. Defina necessidade de hitbox, pathfinding, persistência, interação, equipamentos e visibilidade; uma entidade visual pode não gerar os mesmos eventos de uma entidade real.
- Ao integrar Citizens, verifique versão, dependência e disponibilidade antes de acessar seu registro de NPCs. Use identificadores estáveis e eventos/traits da API disponível; não presuma que uma referência a entidade continua válida após despawn ou recarga de chunk.
- Para mobs, defina criação, marcação, propriedade de arena, recompensas e limpeza por ciclo de vida. Confirme compatibilidade com proteção, chunks e outros plugins; não duplique recompensas em morte ou remoção repetida.
- Teste spawn, interação, morte, reload do chunk, reinício, plugin ausente e dois mundos. Use API pública e evite depender de internals do servidor sem exigência e plano de versões.

## Fontes

- [Citizens: API](https://wiki.citizensnpcs.co/API)
- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: display entities](https://docs.papermc.io/paper/dev/display-entities/)
