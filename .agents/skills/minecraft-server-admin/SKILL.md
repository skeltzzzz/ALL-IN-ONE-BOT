---
name: minecraft-server-admin
description: Configure e mantenha servidores Minecraft Java ou Bedrock, backups, atualizações e conectividade.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:75503480f781d4dfa4c8dac63890e6fc1ac411eb7dd5306df90cd2f6e3b07f63 -->

# Administração de servidores

## Como e quando usar

- **Quando usar:** Quer operar, atualizar ou recuperar um servidor Minecraft.
- **Quando não usar como principal:** Quer desenvolver a lógica interna de um plugin; prefira [minecraft-paper-plugins](../minecraft-paper-plugins/SKILL.md).
- **Como usar:** peça, por exemplo: “Planeje um backup e restauração para o servidor Java informado.” Se o agente aceitar invocação explícita, use `$minecraft-server-admin`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique edição, versão, software, hospedagem, rede e plugins/mods. Faça inventário de configurações e dependências antes de alterar o servidor; não misture binários ou arquivos de configuração entre plataformas.
- Planeje backups consistentes de mundos e configurações, teste a restauração e documente onde ficam os dados. Para migração, valide primeiro em cópia; confira versão de Java, compatibilidade de plugins e alterações de formato.
- Investigue logs, porta, firewall, bind e autenticação sem expor credenciais. Não desative autenticação nem exponha serviços administrativos como solução padrão. Para crossplay, confirme os requisitos dos componentes e limites das versões.
- Meça TPS, uso de memória e desempenho antes de modificar limites de entidades ou distâncias; registre o impacto sobre mecânicas e renderização.

## Fontes

- [Paper: documentação de administração](https://docs.papermc.io/paper/)
- [Paper: configuração global](https://docs.papermc.io/paper/reference/global-configuration/)
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:3cdbe966b95b2067dd44b405bbbcd68001b9b0de7e412b41c9f638f78a303be8 -->

- [Bedrock: servidor dedicado](https://learn.microsoft.com/en-us/minecraft/creator/documents/bedrockserver/getting-started?view=minecraft-bedrock-stable)

<!-- /coderabbit-ai-generated:v1 -->
