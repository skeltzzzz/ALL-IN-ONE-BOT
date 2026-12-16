---
name: minecraft-combat-abilities
description: Implemente habilidades, cooldowns e mecânicas de combate em plugins e sistemas Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:b006c4e74c0b018914de6a4ce7c6750b4f19385b1f47b382d8777c216e1c0e82 -->

# Combate e habilidades

## Como e quando usar

- **Quando usar:** Precisa implementar habilidades, dano ou cooldowns de combate.
- **Quando não usar como principal:** Quer apenas desenhar uma textura de arma; prefira [minecraft-texture-design](../minecraft-texture-design/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie uma habilidade de avanço com cooldown para o Paper alvo.” Se o agente aceitar invocação explícita, use `$minecraft-combat-abilities`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique edição, versão, tipo de servidor, fonte de dano, mundo, regras PvP e interação com outros plugins. Separe ativação, validação de alvo, cálculo, aplicação e efeitos visuais; não use dano visual como fonte de verdade.
- Para cooldowns, escolha relógio de ticks ou tempo real e defina início, persistência, reinício e comportamento após falha. Proteja contra cliques repetidos, mão secundária e tarefas atrasadas que atingem jogador ou alvo já inválido.
- Respeite eventos cancelados e as regras da API; não altere eventos na prioridade destinada apenas à observação. Considere armadura, imunidade, regiões protegidas e dano causado por projéteis antes de substituir o resultado de outra integração.

## Exemplo de habilidade

Uma lança pode conceder avanço curto após clique válido: verifique permissão, estado, região e cooldown; calcule a direção do jogador; aplique movimento apenas no contexto permitido; depois registre cooldown e envie feedback. Defina previamente o tratamento de colisões e falhas. Teste mundo proibido, alvo inválido, mão secundária, spam e desconexão antes da tarefa terminar.

## Fontes

- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
