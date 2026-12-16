---
name: minecraft-dialogs
description: Crie diálogos nativos Paper e formulários Bedrock com entradas, ações e tratamento de cancelamento.
---
<!-- coderabbit-ai-generated:v1 -->


# Diálogos e formulários

- Determine edição, versão do servidor e do cliente e se o pedido é diálogo nativo, inventário ou formulário Bedrock. Diálogos chegaram ao Java em 1.21.6; a API de desenvolvimento Paper para eles começou em 1.21.7. A página Paper citada é escrita para 1.21.8; consulte a documentação exata antes de implementar.
- Modele conteúdo, entradas, botões e fluxo de retorno; valide novamente permissão, valores e estado no servidor ao receber uma resposta. Trate fechamento, resposta ausente, desconexão, repetição e ação executada depois que o contexto deixou de valer.
- No Bedrock, `@minecraft/server-ui` tem ciclo assíncrono e configurações de dependência próprios. Não misture seu resultado ou JSON com a API Paper. Para inventários e um formulário de exemplo, use [menus](../minecraft-menus/SKILL.md).
- Teste navegação em telas pequenas, retorno, valores extremos e concorrência entre duas janelas; mantenha alternativas compatíveis quando exigidas pelo cliente e versão.

## Fontes

- [Paper: Dialog API](https://docs.papermc.io/paper/dev/dialogs/)
- [Bedrock: ActionFormData](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server-ui/actionformdata?view=minecraft-bedrock-stable)
