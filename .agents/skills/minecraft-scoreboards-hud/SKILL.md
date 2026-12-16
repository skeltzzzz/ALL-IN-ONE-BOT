---
name: minecraft-scoreboards-hud
description: Implemente scoreboards, boss bars e HUDs de plugins Minecraft com atualização eficiente e isolamento por jogador.
---
<!-- coderabbit-ai-generated:v1 -->


# Scoreboards e HUD de servidor

- Defina os dados e seu público: informação global, equipe ou visão individual. Identifique a API, versão e outros plugins que manipulam scoreboard, tab list ou boss bars; determine quem possui cada objeto e como restaurá-lo ao terminar.
- Atualize apenas quando o estado mudar ou com intervalo adequado. Evite recriar toda a interface a cada tick e limpe tarefas e referências no fechamento ou desconexão. Respeite as regras de thread e limites de tamanho do protocolo/API alvo.
- Use identificadores internos estáveis e exiba texto separado; linhas com texto visivelmente igual ainda precisam de entradas distintas conforme a API utilizada. Mensagens dinâmicas devem tratar formatação de dados externos como texto.
- Teste entrada e saída, jogadores com visões diferentes, valores grandes, atualização rápida e convivência com outros plugins. Não sobrescreva a scoreboard de terceiros sem planejar integração.

## Fontes

- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
- [Paper: Adventure](https://docs.papermc.io/adventure/)
- [Paper API: Scoreboard](https://jd.papermc.io/paper/1.21.8/org/bukkit/scoreboard/Scoreboard.html)
