---
name: minecraft-backend
description: Projete APIs e serviços backend para plugins Minecraft, incluindo filas, autenticação e consistência de dados.
---
<!-- coderabbit-ai-generated:v1 -->


# Backend para servidores Minecraft

- Defina contratos de requisição e resposta, identidade do servidor, timeout, limites e dono dos dados. Separe autenticação de servidor, conta de jogador e permissões de jogo; não exponha chaves em cliente ou configuração distribuída publicamente.
- Faça I/O remoto fora da thread de jogo e retorne ao scheduler correto antes de alterar entidades. Trate timeout, indisponibilidade e desligamento; limites de fila e retry devem evitar trabalho ilimitado.
- Para operações mutáveis, use IDs de idempotência e explique quando uma resposta perdida pode ter sido aplicada. Em saldo e recompensas, não repita uma operação externa cegamente; reconcile o estado no serviço autoritativo.
- Teste resposta inválida, credencial revogada, indisponibilidade, fila cheia, duplicação e servidor encerrado durante uma solicitação. Use dados sintéticos em ambiente isolado.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:8b97c151fd265eda3d3cfdcce17d7efdb5e529cd60e65911f3b7c89245d944f6 -->

## Painéis

Para acesso administrativo e integração web, use [painéis](../minecraft-dashboard/SKILL.md).

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
- [Velocity: canais de mensagens](https://docs.papermc.io/velocity/dev/plugin-messaging/)
