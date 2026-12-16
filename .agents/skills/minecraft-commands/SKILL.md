---
name: minecraft-commands
description: Crie e depure comandos, seletores, scoreboards e funções para Minecraft Java ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


# Comandos e scoreboards

- Determine edição, versão, executor, dimensão, permissões e local de execução: chat, bloco de comando ou função. Em arquivos de função, use a sintaxe exigida pelo formato, sem assumir que um comando de Java funciona no Bedrock.
- Explique seleção de alvos, contexto de posição e executor antes de usar `execute`; evite seletores globais sem necessidade. Apresente comandos na ordem de instalação, execução e limpeza, junto com resultado esperado.
- Modele pontuações com objetivo, participantes e operações; confira criação, reset e comportamento para quem ainda não possui pontuação. Evite gerar laços frequentes sem limite.

## Exemplo: Java e Bedrock com scoreboards habilitados

Executar uma vez por alguém autorizado, no chat:

```mcfunction
/scoreboard objectives add visitas dummy
```

Em seguida, executar como jogador no chat ou como jogador por meio do contexto apropriado de comando:

```mcfunction
/scoreboard players add @s visitas 1
```

Isso incrementa `visitas` para o executor; `@s` exige uma entidade executora. Em arquivos de função, remova a barra inicial. Verifique a sintaxe da versão e permissões antes de reutilizar.

## Fontes

- [Minecraft Wiki: comandos](https://minecraft.wiki/w/Commands)
- [Bedrock: scoreboard](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/commandsreference/examples/commands/scoreboard?view=minecraft-bedrock-stable)
