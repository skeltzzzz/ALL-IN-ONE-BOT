---
name: minecraft-plugin-ideas
description: Crie ideias detalhadas e implementáveis de plugins, modos e sistemas para servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:2d7da68f28f005653a74d9c83167900ba3a7768f9e52d7ed07fa1b529e61d8fd -->

# Ideias de plugins e sistemas

## Como e quando usar

- **Quando usar:** Quer ideias originais ou transformar uma ideia em proposta de sistema.
- **Quando não usar como principal:** O pedido exige corrigir um bug já identificado no código; prefira [minecraft-paper-plugins](../minecraft-paper-plugins/SKILL.md).
- **Como usar:** peça, por exemplo: “Sugira três sistemas originais de exploração para meu servidor.” Se o agente aceitar invocação explícita, use `$minecraft-plugin-ideas`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique o público, edição, versão, estilo de servidor, duração de sessão e restrições de implementação. Se o usuário pedir apenas ideias, não escreva um plugin inteiro; proponha opções distintas que caibam no contexto.
- Para cada ideia, descreva objetivo do jogador, ciclo de interação, entrada e saída, progressão, recompensa, limite contra exploração e por que o sistema combina com o servidor. Diferencie inovação de simples troca de tema.
- Quando pedirem implementação, transforme a ideia escolhida em ações, estados, comandos/menus, permissões, dados persistentes, integrações e critérios observáveis. Marque os valores de balanceamento como sugestões configuráveis, não como regras de Minecraft.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:ee42bb3a04501651da3ca471ed5e19b49ec5c75fa1d8dfaf6833847527597325 -->

## Direção para este usuário

Ao criar ideias para este usuário, consulte a [direção de experiência](references/experiencia-original.md) e desenvolva identidade própria, conforme o escopo pedido.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:4039ea35f4b9a82b6c58dfb6fff585e746604df12c3ecf0c1827ce05982e8f8f -->

## Exemplos práticos

Para detalhar menus e fluxos, consulte os [exemplos originais](references/exemplos-originais.md) e adapte-os ao projeto solicitado.

## Exemplos de conceitos

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

- **Contratos de expedição:** o jogador escolhe uma região e recebe três objetivos; conclui antes do prazo para obter uma recompensa. Salve progresso por contrato, evite contar o mesmo evento duas vezes e defina o que ocorre na desconexão.
- **Oficina comunitária:** jogadores entregam recursos a um projeto coletivo com etapas e barra de progresso. Registre contribuições individuais e distribua a recompensa uma vez por etapa, inclusive após reinício.
- **Arena com mutações:** a cada rodada o servidor sorteia uma regra de uma lista configurada. Mostre a regra antes da rodada, valide combinações incompatíveis e remova efeitos ao terminar.

Para arquitetura e implementação, combine com as skills de plugins e de lógica de jogo. Os números e temas devem ser ajustados ao servidor.
