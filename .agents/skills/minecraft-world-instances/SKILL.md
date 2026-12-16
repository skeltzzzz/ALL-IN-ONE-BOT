---
name: minecraft-world-instances
description: Implemente mundos e instâncias isoladas para arenas, partidas e servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Mundos e instâncias de partida

- Defina template, mundo de destino, limite de instâncias, participantes e responsabilidade pelo armazenamento. Isole dados de partida, entidades e tarefas por ID; defina claramente o que ocorre quando um jogador desconecta ou uma criação falha.
- Faça cópias apenas com origem consistente e em diretórios controlados. Não copie ou remova um mundo ativo como se fosse arquivo comum: coordene salvamento, descarregamento e uso da API compatível com a versão do servidor.
- Evite I/O bloqueante no contexto de jogo; chamadas de criação, teleporte, entidades e unload devem seguir a política de thread do servidor ou região. No Folia, avalie separadamente cada ação.
- Teste duas arenas simultâneas, falha parcial, jogadores ainda presentes, restauração e limpeza após encerramento. Antes de remover dados, confirme que a instância pertence ao sistema e não é um mundo persistente do usuário.

## Fontes

- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
- [Paper: suporte ao Folia](https://docs.papermc.io/paper/dev/folia-support/)
- [Paper API: WorldCreator](https://jd.papermc.io/paper/1.21.8/org/bukkit/WorldCreator.html)
