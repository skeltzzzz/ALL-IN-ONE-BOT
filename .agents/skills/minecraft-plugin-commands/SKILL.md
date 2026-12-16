---
name: minecraft-plugin-commands
description: Implemente comandos de plugins Paper, argumentos, sugestões e permissões.
---
<!-- coderabbit-ai-generated:v1 -->


# Comandos de plugins

- Identifique versão, descritor e API de comandos em uso. Diferencie comando de plugin Paper, comando vanilla e função de datapack; confira o contrato do projeto antes de trocar a forma de registro.
- Valide executor, permissão, quantidade e tipo de argumentos antes de acessar jogadores ou mundo. Defina mensagens úteis para console, jogador offline e argumento inválido; não exponha comandos privilegiados apenas porque aparecem nas sugestões.
- Para operações custosas, separe parsing de I/O assíncrono e retorne ao contexto correto para mudanças no jogo. Sugestões devem respeitar visibilidade e não depender de leitura bloqueante por tecla.
- Teste registro, ajuda, permissão negada, console, nomes inválidos, autocompletar e colisão de nomes com outros plugins. Use a documentação Brigadier correspondente à versão se o projeto adotar a API de comandos Paper.

## Fontes

- [Paper: registro de comandos](https://docs.papermc.io/paper/dev/command-api/basics/registration/)
- [Paper: executores](https://docs.papermc.io/paper/dev/command-api/basics/executors/)
- [Paper: plugin.yml](https://docs.papermc.io/paper/dev/plugin-yml/)
