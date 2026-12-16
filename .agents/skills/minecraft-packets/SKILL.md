---
name: minecraft-packets
description: Analise protocolos e pacotes Minecraft para plugins de servidor, com compatibilidade por versão.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:8a90a6d8b6534c69652c4386c41a12b6c91d52dc054133105017688f3855a836 -->

# Pacotes e protocolo

## Como e quando usar

- **Quando usar:** Precisa analisar ou interceptar protocolo que a API pública não resolve.
- **Quando não usar como principal:** A funcionalidade pode ser feita com evento público da API; prefira [minecraft-event-api](../minecraft-event-api/SKILL.md).
- **Como usar:** peça, por exemplo: “Analise a compatibilidade de um pacote entre as versões do meu servidor.” Se o agente aceitar invocação explícita, use `$minecraft-packets`.


<!-- /coderabbit-ai-generated:v1 -->

- Primeiro identifique por que a API pública não resolve o problema. Informe cliente, servidor, proxy e suas versões; IDs, estruturas e fases do protocolo mudam, e código interno do servidor não é interface estável.
- Quando usar ProtocolLib ou outra abstração, confira suporte às versões reais e integração com outros interceptadores. Não presuma que interceptar pacote equivale a atualizar o estado autoritativo do servidor.
- Valide origem, tamanho e semântica dos dados recebidos; trate versões e desconexões. Não envie informação reservada apenas ocultando-a visualmente no cliente, nem force pacotes sem considerar estado da conexão.
- Teste cliente real, proxy, troca de mundo e plugin ausente. Documente custo de manutenção e prefira a API de alto nível quando ela atender ao requisito.

## Fontes

- [ProtocolLib](https://github.com/dmulloy2/ProtocolLib)
- [Minecraft Wiki: protocolo Java](https://minecraft.wiki/w/Java_Edition_protocol)
- [Velocity: mensagens de plugin](https://docs.papermc.io/velocity/dev/plugin-messaging/)
