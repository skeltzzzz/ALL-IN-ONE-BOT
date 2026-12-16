---
name: minecraft-releases
description: Prepare builds, compatibilidade, migrações e distribuição de plugins, mods, datapacks e add-ons Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:351365ea58c7c37356d2e300f871fe8e80ca5ae4be33a1348bce5419dfa5c00b -->

# Build e distribuição

## Como e quando usar

- **Quando usar:** Quer gerar, versionar e distribuir artefatos Minecraft.
- **Quando não usar como principal:** Precisa somente configurar Git no projeto; prefira [minecraft-git](../minecraft-git/SKILL.md).
- **Como usar:** peça, por exemplo: “Prepare a distribuição de um plugin Paper com suas versões suportadas.” Se o agente aceitar invocação explícita, use `$minecraft-releases`.


<!-- /coderabbit-ai-generated:v1 -->

- Determine o artefato e o público: plugin, mod por loader, datapack, resource pack ou add-on Bedrock. Informe edição, versões testadas, dependências e requisitos de instalação; não confunda compatibilidade da API com compatibilidade comprovada no jogo.
- Respeite o sistema de build existente, versões do Java/Gradle e descritores. Inspecione o conteúdo do artefato para verificar metadados, recursos e dependências; evite empacotar bibliotecas fornecidas pelo servidor sem necessidade.
- Documente backup, alterações de dados, migração e retorno à versão anterior. Teste instalação limpa e atualização em cópia do mundo, incluindo restauração de backup quando há migração persistente.
- Identifique licença e atribuição dos recursos distribuídos. Publique somente no destino autorizado pelo usuário.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:aa5bc058081fde9340606f540d8ec92ecbff2cf4961c0012fbe68f4b16a6bd5c -->

## Ambiente e versionamento

Consulte [ambiente de desenvolvimento](../minecraft-dev-environment/SKILL.md) e [Git em projetos Minecraft](../minecraft-git/SKILL.md) para preparação e organização dos arquivos.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Paper: desenvolvimento de plugins](https://docs.papermc.io/paper/dev/getting-started/)
- [Fabric: desenvolvimento](https://docs.fabricmc.net/develop/)
- [Bedrock: behavior packs](https://learn.microsoft.com/en-us/minecraft/creator/documents/behaviorpack?view=minecraft-bedrock-stable)
