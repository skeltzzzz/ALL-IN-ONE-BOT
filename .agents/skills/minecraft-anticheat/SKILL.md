---
name: minecraft-anticheat
description: Projete validações de ações e detecção de comportamento anômalo em servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:03784a10591e1d88d49dd174a4b55828530eca2101ed6005b4494f3acee5d650 -->

# Validação e detecção

## Como e quando usar

- **Quando usar:** Precisa validar ações do cliente ou investigar detecção de anomalias.
- **Quando não usar como principal:** O objetivo é diagnosticar lag sem análise de comportamento; prefira [minecraft-testing-performance](../minecraft-testing-performance/SKILL.md).
- **Como usar:** peça, por exemplo: “Avalie uma detecção de movimento considerando teleporte e latência.” Se o agente aceitar invocação explícita, use `$minecraft-anticheat`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique versão, edição, proxy, latência e mecânicas permitidas. Comece validando no servidor autorização, distância, alvo e estado de ações que o próprio plugin executa; entrada do cliente é uma solicitação, não prova de resultado.
- Para detecção, registre evidências e condições observáveis e diferencie sinal de decisão. Movimentos de plugins, knockback, lag e correção de posição podem parecer anomalias; calibre em ambiente representativo e permita revisão humana quando aplicável.
- Não calcule velocidade apenas a partir de uma única amostra atrasada; considere janela de tempo, teleporte legítimo e mudanças de mundo. Defina política configurável de alerta ou ação e evite punição automática sem evidência adequada.
- Teste latência variável, clientes Bedrock via proxy, movimento causado por habilidades e eventos cancelados. Não dependa de uma versão fixa de pacote sem validação.

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Minecraft Wiki: protocolo Java](https://minecraft.wiki/w/Java_Edition_protocol)
- [Geyser: perguntas frequentes](https://geysermc.org/wiki/geyser/faq/)
