---
name: minecraft-dialogs
description: Crie diálogos nativos Paper e formulários Bedrock com entradas, ações e tratamento de cancelamento.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:5c601eba0b422d98352e8081dd6deb18b6afe4a2d48c69d66ea95f2228ff40eb -->

# Diálogos e formulários

## Como e quando usar

- **Quando usar:** Quer diálogos Paper nativos ou formulários Bedrock com entradas.
- **Quando não usar como principal:** Precisa de um menu Paper baseado em inventário; prefira [minecraft-menus](../minecraft-menus/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie um formulário Bedrock de confirmação para a versão da API informada.” Se o agente aceitar invocação explícita, use `$minecraft-dialogs`.


<!-- /coderabbit-ai-generated:v1 -->

- Determine edição, versão do servidor e do cliente e se o pedido é diálogo nativo, inventário ou formulário Bedrock. Diálogos chegaram ao Java em 1.21.6; a API de desenvolvimento Paper para eles começou em 1.21.7. A página Paper citada é escrita para 1.21.8; consulte a documentação exata antes de implementar.
- Modele conteúdo, entradas, botões e fluxo de retorno; valide novamente permissão, valores e estado no servidor ao receber uma resposta. Trate fechamento, resposta ausente, desconexão, repetição e ação executada depois que o contexto deixou de valer.
- No Bedrock, `@minecraft/server-ui` tem ciclo assíncrono e configurações de dependência próprios. Não misture seu resultado ou JSON com a API Paper. Para inventários e um formulário de exemplo, use [menus](../minecraft-menus/SKILL.md).
- Teste navegação em telas pequenas, retorno, valores extremos e concorrência entre duas janelas; mantenha alternativas compatíveis quando exigidas pelo cliente e versão.

## Fontes

- [Paper: Dialog API](https://docs.papermc.io/paper/dev/dialogs/)
- [Bedrock: ActionFormData](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server-ui/actionformdata?view=minecraft-bedrock-stable)
