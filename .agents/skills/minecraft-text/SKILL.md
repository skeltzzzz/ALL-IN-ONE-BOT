---
name: minecraft-text
description: Formate mensagens, cores, componentes e traduções em Minecraft Java, Paper ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:f60c5acec719de4b1a9770e52dd167c45ff635584e128473d5eec76a67e6050f -->

# Cores e texto

## Como e quando usar

- **Quando usar:** Quer formatar, colorir ou traduzir componentes e mensagens.
- **Quando não usar como principal:** Quer construir layout e interação de inventário; prefira [minecraft-menus](../minecraft-menus/SKILL.md).
- **Como usar:** peça, por exemplo: “Formate uma mensagem Paper com nome do jogador sem interpretar tags.” Se o agente aceitar invocação explícita, use `$minecraft-text`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique canal (chat, título, lore, placa ou comando), edição, versão e API. Componentes Adventure/MiniMessage, códigos legados `§` e `rawtext` Bedrock são formatos distintos; confirme a sintaxe aceita pelo campo específico.
- No Paper com Adventure, use componentes e MiniMessage para texto controlado; use placeholders não interpretados para nomes e conteúdo de jogadores. Não concatene entrada não confiável em uma string que será interpretada como tags.
- Em Bedrock, utilize `rawtext` no contexto de comando ou API que o documenta. Não suponha que tags MiniMessage ou sintaxe de componentes Java sejam aceitas.
- Avalie contraste, legibilidade, ausência de cor e tradução; não dependa apenas de cor para transmitir estado.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:36774a42c9cb3d1f95dbb2b877f2a679784a2d960fdbaa796b1fd4f9f98b3e92 -->

## Texto de menus

Para nomes e descrições de itens em menus deste usuário, siga a hierarquia de [estilo visual](../minecraft-menus/references/estilo-visual.md), salvo outra preferência explícita.

## Exemplo: Paper com Adventure MiniMessage

<!-- /coderabbit-ai-generated:v1 -->

Para uma dependência Adventure que forneça MiniMessage e `Placeholder.unparsed`, com `player` válido:

```java
var texto = MiniMessage.miniMessage().deserialize(
    "<green>Olá, <nome>!</green>",
    Placeholder.unparsed("nome", player.getName())
);
player.sendMessage(texto);
```

Imports: `net.kyori.adventure.text.minimessage.MiniMessage` e `net.kyori.adventure.text.minimessage.tag.resolver.Placeholder`. A saída é verde e o nome não é interpretado como marcação. Confirme a versão de Adventure/Paper do projeto.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:07e4c9f6edabd3f05760f04e482bbd404280845ea02e7623cf74b73ef15ea305 -->

## Exemplo: cor no Bedrock

No chat do Bedrock com comandos habilitados, execute como jogador:

```mcfunction
/tellraw @s {"rawtext":[{"text":"§aOlá§r"}]}
```

`§a` inicia verde e `§r` encerra a formatação. O comando usa `rawtext` Bedrock; não transplante esse JSON para um comando Java. Confirme permissões e suporte a códigos de formatação no contexto de destino.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Adventure: formato MiniMessage](https://docs.papermc.io/adventure/minimessage/format/)
- [Adventure: substituições seguras](https://docs.papermc.io/adventure/minimessage/dynamic-replacements/)
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:531e95a260ef1e5251ad9981f2aa7c3eb914c66f1150a6dcea5b241b125dfc2f -->

- [Bedrock: tellraw](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/commandsreference/examples/commands/tellraw?view=minecraft-bedrock-stable)
- [Minecraft Wiki: códigos de formatação](https://minecraft.wiki/w/Formatting_codes)

<!-- /coderabbit-ai-generated:v1 -->
