---
name: minecraft-redstone
description: Projete e depure circuitos de redstone, farms e automações para Minecraft Java ou Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:84654149ab6f419445485969fdd0e8645ef24aa331cbc0df0a7039921e623838 -->

# Redstone e automação

## Como e quando usar

- **Quando usar:** Quer projetar ou depurar circuitos de redstone no jogo.
- **Quando não usar como principal:** O efeito é inteiramente controlado por lógica de plugin; prefira [minecraft-game-logic](../minecraft-game-logic/SKILL.md).
- **Como usar:** peça, por exemplo: “Explique um circuito de lâmpada e botão para a edição informada.” Se o agente aceitar invocação explícita, use `$minecraft-redstone`.


<!-- /coderabbit-ai-generated:v1 -->

- Confirme edição, versão, posição/orientação, dimensões disponíveis e se o circuito deve funcionar entre chunks. Não presuma paridade: atualizações de blocos, quase conectividade, pistões e dispensers podem se comportar de forma diferente.
- Descreva entrada, estado, saída, temporização e reset antes da lista de blocos. Informe coordenadas relativas ou camadas e direção dos componentes, e explicite se o projeto é empilhável.
- Para depurar, isole fonte de energia, transmissão e atuador; teste transição de subida e descida, carregamento do chunk e reinício do mundo. Nunca apresente um circuito dependente de ordem de atualização como universal.
- Exemplo conceitual para ambas as edições: botão → fio de redstone → lâmpada adjacente. Ao pressionar o botão a lâmpada acende durante o pulso; confirme que o fio está conectado e que a lâmpada desliga depois. É um teste de sinal, não um relógio.

## Fontes

- [Minecraft Wiki: circuitos de redstone](https://minecraft.wiki/w/Redstone_circuits)
- [Minecraft Wiki: redstone dust](https://minecraft.wiki/w/Redstone_Dust)
