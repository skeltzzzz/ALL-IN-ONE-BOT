---
name: minecraft-quests-progression
description: Implemente missões, objetivos, níveis, passes e recompensas em plugins ou add-ons Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Missões e progressão

- Defina objetivo, evento que conta, alvo, quantidade, período, estado e elegibilidade. Para cada missão use estados explícitos como disponível, ativa, concluída e recompensa entregue; defina se ela pode ser repetida e quando reinicia.
- Processe o evento somente se cumprir critérios de jogador, mundo e item. Considere eventos cancelados, múltiplas mãos e ações repetidas; valide novamente o progresso antes de conceder a recompensa. Escolha se blocos colocados por jogadores contam e implemente rastreamento se a regra exigir.
- Persista progresso e identifique cada concessão; ao reconectar ou reiniciar, restaure o estado sem entregar duas vezes. Explicite limites de garantias se a recompensa for enviada a um provedor externo que não oferece operação idempotente.

## Exemplo de missão

"Mine 20 minérios naturais" exige definir quais blocos valem, dimensão, jogador e como distinguir minério natural de minério colocado. Atualize o contador até o máximo de 20, conclua uma única vez e exiba `atual/20`. Teste evento cancelado, bloco colocado, quebra simultânea, desconexão e reclamação repetida da recompensa.

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Bedrock: Script API](https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/introduction?view=minecraft-bedrock-stable)
