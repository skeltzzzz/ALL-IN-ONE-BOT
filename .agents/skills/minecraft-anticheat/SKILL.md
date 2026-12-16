---
name: minecraft-anticheat
description: Projete validações de ações e detecção de comportamento anômalo em servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Validação e detecção

- Identifique versão, edição, proxy, latência e mecânicas permitidas. Comece validando no servidor autorização, distância, alvo e estado de ações que o próprio plugin executa; entrada do cliente é uma solicitação, não prova de resultado.
- Para detecção, registre evidências e condições observáveis e diferencie sinal de decisão. Movimentos de plugins, knockback, lag e correção de posição podem parecer anomalias; calibre em ambiente representativo e permita revisão humana quando aplicável.
- Não calcule velocidade apenas a partir de uma única amostra atrasada; considere janela de tempo, teleporte legítimo e mudanças de mundo. Defina política configurável de alerta ou ação e evite punição automática sem evidência adequada.
- Teste latência variável, clientes Bedrock via proxy, movimento causado por habilidades e eventos cancelados. Não dependa de uma versão fixa de pacote sem validação.

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Minecraft Wiki: protocolo Java](https://minecraft.wiki/w/Java_Edition_protocol)
- [Geyser: perguntas frequentes](https://geysermc.org/wiki/geyser/faq/)
