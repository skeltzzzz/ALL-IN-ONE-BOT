---
name: minecraft-bedrock-scripting
description: Implemente eventos, tarefas e estado usando Script API de Minecraft Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:728c25335d3b6421c81ac84dc73eac6895a4717ecde9a392effc6e491b3f9938 -->

# Script API Bedrock

## Como e quando usar

- **Quando usar:** Precisa programar eventos ou tarefas com a Script API Bedrock.
- **Quando não usar como principal:** Quer somente texturas sem programação de comportamento; prefira [minecraft-resource-packs](../minecraft-resource-packs/SKILL.md).
- **Como usar:** peça, por exemplo: “Mostre como reagir ao primeiro spawn por entrada na versão Bedrock alvo.” Se o agente aceitar invocação explícita, use `$minecraft-bedrock-scripting`.


<!-- /coderabbit-ai-generated:v1 -->

- Confirme versão do jogo, módulos `@minecraft/server` e recursos estáveis ou preview declarados no manifest. Eventos, permissões e fases de inicialização mudam; verifique a API da versão instalada em vez de copiar números de versões de outro pack.
- Diferencie eventos antes/depois da ação e contextos que permitem ou restringem mutações. Quando a API exigir reagendamento, use os mecanismos documentados para a fase e confira novamente validade de jogador e entidade.
- Separe IDs persistentes e dados transitórios; trate desconexão, recurso indisponível e cancelamento de formulário. Não presuma que callbacks Bedrock seguem o ciclo de eventos do Bukkit.
- Teste importação do pack, dependências, inicialização, repetição de evento, restrições de fase e logs de conteúdo em mundo descartável.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:d28a32d9ae6e50a7c7fb0f94a1f3e099591e14080634679fbe569b300d73406f -->

## Exemplo: primeiro spawn após cada entrada

Para a API Bedrock estável documentada em dezembro de 2026, com `@minecraft/server` declarado no manifest em versão compatível:

```js
import { world } from "@minecraft/server";

world.afterEvents.playerSpawn.subscribe((evento) => {
  if (evento.initialSpawn && evento.player.isValid) {
    evento.player.sendMessage("Bem-vindo ao servidor!");
  }
});
```

`initialSpawn` indica o primeiro spawn após entrar na sessão; ele não significa primeira visita permanente. Para uma mensagem apenas na primeira visita, é necessário persistir essa informação por jogador.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Bedrock: introdução a scripts](https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/introduction?view=minecraft-bedrock-stable)
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:339e934b6b342692c0f93e9688f84208b3dd70c311a523dfda7d46d369267f6e -->

- [Bedrock: classe World](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/world?view=minecraft-bedrock-stable)
- [Bedrock: eventos após ações](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/worldafterevents?view=minecraft-bedrock-stable)
- [Bedrock: spawn de jogador](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/playerspawnafterevent?view=minecraft-bedrock-stable)

<!-- /coderabbit-ai-generated:v1 -->
