---
name: minecraft-audio
description: Crie e integre sons, músicas e feedback sonoro em plugins e packs Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:d2070bbe34255b36ce6bd10951d51c45c50ded81af28249374920c9914222276 -->

# Áudio e feedback sonoro

## Como e quando usar

- **Quando usar:** Quer criar ou tocar sons e músicas em um pack ou plugin.
- **Quando não usar como principal:** A tarefa é apenas alterar cores e mensagens; prefira [minecraft-text](../minecraft-text/SKILL.md).
- **Como usar:** peça, por exemplo: “Adicione um som ao concluir uma missão no Paper da minha versão.” Se o agente aceitar invocação explícita, use `$minecraft-audio`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique edição, versão e recurso: som nativo, evento de áudio em resource pack ou reprodução por plugin. Defina quando, para quem, em qual posição e com quais volume e altura; não suponha que um ID válido em Java exista em Bedrock.
- Para áudio customizado, mantenha os caminhos e IDs consistentes com o formato da versão, confira licença do arquivo e inclua o pack necessário. Teste em cliente sem pack e com volumes diferentes.
- Evite tocar som a cada tick ou enviar a todos quando somente um jogador deve recebê-lo. Limpe tarefas de repetição e trate jogador desconectado ou troca de mundo.
- Teste evento ausente, recurso não carregado, pausa e reinício do efeito. Separe feedback sonoro de confirmação de estado no servidor.

## Fontes

- [Minecraft Wiki: sounds.json](https://minecraft.wiki/w/Sounds.json)
- [Bedrock: resource pack](https://learn.microsoft.com/en-us/minecraft/creator/documents/resourcepack?view=minecraft-bedrock-stable)
