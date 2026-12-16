---
name: minecraft-audio
description: Crie e integre sons, músicas e feedback sonoro em plugins e packs Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Áudio e feedback sonoro

- Identifique edição, versão e recurso: som nativo, evento de áudio em resource pack ou reprodução por plugin. Defina quando, para quem, em qual posição e com quais volume e altura; não suponha que um ID válido em Java exista em Bedrock.
- Para áudio customizado, mantenha os caminhos e IDs consistentes com o formato da versão, confira licença do arquivo e inclua o pack necessário. Teste em cliente sem pack e com volumes diferentes.
- Evite tocar som a cada tick ou enviar a todos quando somente um jogador deve recebê-lo. Limpe tarefas de repetição e trate jogador desconectado ou troca de mundo.
- Teste evento ausente, recurso não carregado, pausa e reinício do efeito. Separe feedback sonoro de confirmação de estado no servidor.

## Fontes

- [Minecraft Wiki: sounds.json](https://minecraft.wiki/w/Sounds.json)
- [Bedrock: resource pack](https://learn.microsoft.com/en-us/minecraft/creator/documents/resourcepack?view=minecraft-bedrock-stable)
