---
name: minecraft-plugin-integrations
description: Integre plugins Minecraft com provedores de permissões, economia e placeholders sem dependências rígidas acidentais.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:066a4f9de59586608109962f49770d65ca10a3904d45d309e6070b97c46f7a71 -->

# Integrações de plugins

## Como e quando usar

- **Quando usar:** Quer integrar APIs de outros plugins de Minecraft.
- **Quando não usar como principal:** A integração é um serviço HTTP próprio fora do servidor; prefira [minecraft-backend](../minecraft-backend/SKILL.md).
- **Como usar:** peça, por exemplo: “Integre economia opcional sem quebrar quando o provedor estiver ausente.” Se o agente aceitar invocação explícita, use `$minecraft-plugin-integrations`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique o plugin e a versão de cada API, seu ciclo de vida e a necessidade real da integração. Declare dependência obrigatória ou opcional conforme o descritor e o comportamento exigido; uma API presente na compilação não garante um provedor ativo no servidor.
- Verifique presença, estado e provedor antes de usar uma integração opcional; mantenha tipos da API opcional isolados para evitar erros de carregamento quando ela faltar. Em desativação ou recarga do provedor, não continue usando referência inválida.
- Trate falhas de rede ou provedor sem esconder erros. Não faça acesso síncrono bloqueante na thread de jogo, mas confirme a política de threads da própria API antes de mover chamadas para um executor.
- Teste plugin ausente, instalado sem provedor, versão incompatível, provedor indisponível e cenário normal. Não invente nomes de permissões ou placeholders: consulte o plugin específico.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:14bb1ff4c7c3a67b93ae1bff6536cc0e0af72468df63b393e3b957309b1652bb -->

## Integrações adicionais

Para [Discord](../minecraft-discord/SKILL.md) ou [backend](../minecraft-backend/SKILL.md), consulte os guias próprios.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:4b089c90da695563937e256ca440222a999b8057487635a8be07a1206b0a6e26 -->

## Outras integrações

Para [crossplay](../minecraft-crossplay/SKILL.md) e [WorldEdit](../minecraft-worldedit/SKILL.md), confira os guias próprios.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

- [Paper: plugin.yml](https://docs.papermc.io/paper/dev/plugin-yml/)
- [Vault API](https://github.com/MilkBowl/VaultAPI)
- [PlaceholderAPI: expansão](https://wiki.placeholderapi.com/developers/creating-a-placeholderexpansion/)
- [LuckPerms: documentação](https://luckperms.net/wiki/Home)
