---
name: minecraft-matchmaking
description: Implemente filas, pareamento e alocação de partidas para servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Filas e pareamento

- Defina modo, tamanho de equipe, regras de região/ping e tempo máximo de espera. Trate partidas privadas, grupos e jogadores isolados explicitamente; não separe um grupo se a regra exigir entrada conjunta.
- Modele estados `FORA → FILA → RESERVADO → PARTIDA`, com transições de cancelamento, timeout e falha. Uma reserva precisa de ID e expiração; valide novamente disponibilidade antes da transferência.
- Em vários servidores, mantenha fila e reserva em um serviço autoritativo que permita exclusão mútua ou atualização condicional. Mensagens de proxy podem se perder: torne confirmações repetíveis e libere reservas expiradas.
- Teste entrada dupla, cancelamento durante pareamento, último espaço ocupado por outro processo, backend indisponível e reconexão. Meça tempo de espera sem presumir que um algoritmo serve a todo servidor.

## Exemplo

Uma fila 2×2 reserva quatro jogadores, aloca uma arena disponível e só confirma a partida depois de receber confirmação da arena. Se a reserva expirar, participantes ainda elegíveis retornam à fila segundo a política escolhida; não inicie uma segunda partida com a mesma reserva.

## Fontes

- [Velocity: mensagens entre plugins](https://docs.papermc.io/velocity/dev/plugin-messaging/)
- [Paper: agendadores](https://docs.papermc.io/paper/dev/scheduler/)
