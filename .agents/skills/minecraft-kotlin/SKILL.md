---
name: minecraft-kotlin
description: Desenvolva plugins Minecraft em Kotlin e converta código Java preservando comportamento e compatibilidade.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:cb66e5b4ba66f42ccfe0bfcb625d851ca004fde7f529a217dfb8decd87fd00d4 -->

# Kotlin para plugins Minecraft

## Como e quando usar

- **Quando usar:** Quer desenvolver ou migrar um plugin Minecraft entre Java e Kotlin.
- **Quando não usar como principal:** O projeto permanece Java e só precisa estruturar serviços; prefira [minecraft-plugin-architecture](../minecraft-plugin-architecture/SKILL.md).
- **Como usar:** peça, por exemplo: “Converta este listener Java para Kotlin preservando seus eventos.” Se o agente aceitar invocação explícita, use `$minecraft-kotlin`.


<!-- /coderabbit-ai-generated:v1 -->

- Confira a versão de Paper/Bukkit, Java, Kotlin, build e bibliotecas usadas pelo projeto. Preserve a linguagem existente quando a tarefa não pedir migração; em comparação, relacione interoperabilidade e manutenção ao caso concreto, sem afirmar que uma linguagem é sempre mais rápida.
- Ao converter Java, preserve registro de eventos e comandos, visibilidade, tipos anuláveis e ciclo de vida. APIs Java podem expor tipos de plataforma: valide valores potencialmente nulos como `getPlayer` ou `getItemMeta` conforme contrato da versão, em vez de espalhar `!!`.
- Corrotinas não tornam APIs do servidor seguras em qualquer thread. Defina dispatcher e cancelamento vinculados ao plugin e retorne ao scheduler correto antes de acessar entidades ou mundo; em Folia, respeite posse de região/entidade.
- Configure a disponibilização do runtime Kotlin conforme o build e o servidor; confira conflitos e relocação quando aplicável. Compare eventos, erros, desligamento e artefato com o comportamento Java anterior.

## Fontes

- [Kotlin: interoperabilidade com Java](https://kotlinlang.org/docs/java-interop.html)
- [Kotlin: corrotinas](https://kotlinlang.org/docs/coroutines-basics.html)
- [Paper: suporte ao Folia](https://docs.papermc.io/paper/dev/folia-support/)
