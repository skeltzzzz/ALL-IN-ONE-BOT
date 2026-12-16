---
name: minecraft-teleports
description: Implemente teleporte, homes, warps e pedidos de viagem em servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Teleportes e viagem

- Defina origem, destino, custo, cooldown, espera e condições de cancelamento. Valide permissão, estado, mundo, região e destino seguro no momento do teleporte, não apenas quando o pedido é criado.
- Para pedidos entre jogadores, associe ID e validade; ao aceitar, confirme que solicitante e destino ainda são elegíveis. Evite que um timeout antigo cancele um pedido novo do mesmo jogador.
- Trate carregamento de chunk e agendadores conforme a plataforma e versão; no Folia, respeite propriedade de entidade e região. Decida como recuperar custo se transferência falhar, sem supor atomicidade de plugins externos.
- Teste mover-se durante espera, destino removido, desconexão, dois pedidos simultâneos e mudança de servidor. Defina proteção de chegada e exceções por modo de jogo quando solicitadas.

## Fontes

- [Paper: suporte ao Folia](https://docs.papermc.io/paper/dev/folia-support/)
- [WorldGuard: consultas espaciais](https://worldguard.enginehub.org/en/latest/developer/regions/spatial-queries/)
