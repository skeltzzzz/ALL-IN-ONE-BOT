---
name: minecraft-crossplay
description: Implemente e teste compatibilidade entre jogadores Java e Bedrock em servidores com Geyser e Floodgate.
---
<!-- coderabbit-ai-generated:v1 -->


# Crossplay Java e Bedrock

- Identifique versões de servidor, Geyser, Floodgate e clientes, além do caminho de autenticação e proxy. Use a API suportada quando precisar distinguir plataformas; não deduza edição pela aparência do nome.
- Planeje diferenças de controles, formulários, movimentação, menus, pacotes de recursos e semântica de comandos. Um menu Java funcional não prova que a experiência Bedrock é equivalente.
- Mantenha IDs de jogadores e o encaminhamento de autenticação de acordo com a configuração real; valide com a documentação do projeto antes de migrar perfis. Não trate configuração insegura de backend como requisito de crossplay.
- Teste entrada, permissões, menus, recursos visuais, desconexão e reconexão com ambas as edições e registre versões. Diferencie comportamento observado de compatibilidade não testada.

## Fontes

- [Geyser: FAQ](https://geysermc.org/wiki/geyser/faq/)
- [Floodgate: API](https://geysermc.org/wiki/floodgate/api/)
