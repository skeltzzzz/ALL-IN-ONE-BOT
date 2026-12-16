---
name: minecraft-discord
description: Integre servidores e plugins Minecraft ao Discord com eventos, comandos e vinculação de contas.
---
<!-- coderabbit-ai-generated:v1 -->


# Integração Minecraft e Discord

- Identifique tecnologia de cada lado e o fluxo: avisos, mensagens entre chats, comando ou vinculação de conta. Decida qual serviço é autoritativo, quais informações podem ser enviadas e como tratar indisponibilidade e duplicação.
- Use bot ou webhook conforme a funcionalidade e permissões necessárias; guarde tokens fora do código e não registre URLs de webhook em logs. Para interações HTTP do Discord, valide assinatura e timestamp conforme a documentação antes de processar o corpo.
- Para vincular contas, use código temporário, uso único e expiração, e confirme a identidade de ambos os lados no servidor. Evite vincular pelo nome exibido, que pode mudar; permita revogar vínculo.
- Normalize e limite conteúdo enviado entre plataformas para não transformar entrada de jogadores em menções não desejadas. Teste limites de taxa, falha de rede, repetição, desconexão e encerramento do plugin.

## Fontes

- [Discord: interações e assinatura](https://docs.discord.com/developers/interactions/receiving-and-responding)
- [Discord: webhooks](https://docs.discord.com/developers/resources/webhook)
