---
name: minecraft-plugin-commands
description: Implemente comandos de plugins Paper, argumentos, sugestões e permissões.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:3b1dc1065741af5b32e4cb635f6e5075f26c1829d6060c9d9085464962b3ce9e -->

# Comandos de plugins

## Como e quando usar

- **Quando usar:** Quer registrar, validar e sugerir argumentos de comando de plugin.
- **Quando não usar como principal:** Precisa de comandos vanilla para um datapack; prefira [minecraft-commands](../minecraft-commands/SKILL.md).
- **Como usar:** peça, por exemplo: “Implemente um comando Paper com permissão e argumentos validados.” Se o agente aceitar invocação explícita, use `$minecraft-plugin-commands`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique versão, descritor e API de comandos em uso. Diferencie comando de plugin Paper, comando vanilla e função de datapack; confira o contrato do projeto antes de trocar a forma de registro.
- Valide executor, permissão, quantidade e tipo de argumentos antes de acessar jogadores ou mundo. Defina mensagens úteis para console, jogador offline e argumento inválido; não exponha comandos privilegiados apenas porque aparecem nas sugestões.
- Para operações custosas, separe parsing de I/O assíncrono e retorne ao contexto correto para mudanças no jogo. Sugestões devem respeitar visibilidade e não depender de leitura bloqueante por tecla.
- Teste registro, ajuda, permissão negada, console, nomes inválidos, autocompletar e colisão de nomes com outros plugins. Use a documentação Brigadier correspondente à versão se o projeto adotar a API de comandos Paper.

## Fontes

- [Paper: registro de comandos](https://docs.papermc.io/paper/dev/command-api/basics/registration/)
- [Paper: executores](https://docs.papermc.io/paper/dev/command-api/basics/executors/)
- [Paper: plugin.yml](https://docs.papermc.io/paper/dev/plugin-yml/)
