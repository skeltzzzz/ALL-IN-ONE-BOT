---
name: minecraft-event-api
description: Implemente listeners e eventos personalizados em plugins Paper ou Bukkit, incluindo cancelamento e prioridades.
---
<!-- coderabbit-ai-generated:v1 -->


# Eventos da API de plugins

- Identifique a API e versão, quem dispara o evento, seu contexto e momento no fluxo. Registre cada listener com o plugin e determine se a ação deve respeitar eventos já cancelados; não suponha que um evento de intenção confirma que a ação foi concluída.
- Use prioridade conforme a necessidade de cooperação com outros plugins. A prioridade `MONITOR` destina-se à observação: não altere o evento nela. Não assuma que registrar antes torna o plugin dono exclusivo do resultado.
- Para uma API pública de eventos, defina dados disponíveis, nulidade, momento de disparo e possibilidade de cancelamento; se for Bukkit/Paper, siga o contrato de `Event` e `HandlerList` da versão. Documente se listeners podem alterar o resultado e o que acontece com falhas.
- Teste listener ausente, evento cancelado, outro plugin que altera dados, disparo repetido e desligamento. Respeite o contexto de thread do evento e da API.

## Exemplo de projeto

Antes de uma compra, dispare um evento de tentativa com jogador, produto e preço; se for cancelado, não cobre nem entregue. Após registrar o resultado, publique um evento separado de conclusão com a identidade da operação. Uma falha antes de concluir não deve gerar conclusão.

## Fontes

- [Paper: listeners](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: eventos personalizados](https://docs.papermc.io/paper/dev/custom-events/)
