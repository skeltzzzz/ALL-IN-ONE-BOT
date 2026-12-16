---
name: minecraft-advancements
description: Crie advancements e progresso baseado em critérios para datapacks e servidores Java.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:a13d1fa21657bf824057d399379a324f4b86202a46b846e0093ee1947db09959 -->

# Advancements Java

## Como e quando usar

- **Quando usar:** Quer criar critérios de conquista em datapack Java.
- **Quando não usar como principal:** A tarefa é um sistema de missões com estado e resgate próprios; prefira [minecraft-quests-progression](../minecraft-quests-progression/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie um avanço Java para visitar uma estrutura na versão que eu informar.” Se o agente aceitar invocação explícita, use `$minecraft-advancements`.


<!-- /coderabbit-ai-generated:v1 -->

- Confirme versão de Java Edition, namespace, critério, condições e momento de concessão. Formatos de dados e componentes mudam entre versões: valide arquivos e triggers específicos antes de gerar JSON.
- Defina se o objetivo é apenas visual ou também concede recompensa, e como progresso e revogação são tratados. Não use advancement como armazenamento transacional de saldo ou como prova de entrega externa.
- Evite critérios excessivamente amplos e loops de concessão em funções; mantenha recompensas idempotentes conforme o sistema. Teste jogador novo, progresso parcial, conclusão repetida, reload e remoção do pack.
- Para Bedrock, procure o mecanismo suportado pela plataforma ao invés de reutilizar automaticamente JSON de advancement Java.

## Fontes

- [Minecraft Wiki: advancements](https://minecraft.wiki/w/Advancement)
- [Minecraft Wiki: data packs](https://minecraft.wiki/w/Data_pack)
