---
name: minecraft-permissions-economy
description: Projete permissões, grupos, economia e transações para servidores Minecraft e seus plugins.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:895d995b19e1bc94069a2922ee1d97f63fc1fc047d275fde82fe47ff81f624a2 -->

# Permissões e economia

## Como e quando usar

- **Quando usar:** Precisa definir papéis, permissões ou integração com provedor econômico.
- **Quando não usar como principal:** Quer construir o fluxo visual e transacional de uma loja; prefira [minecraft-shops-economy](../minecraft-shops-economy/SKILL.md).
- **Como usar:** peça, por exemplo: “Defina permissões e verificação de saldo para os papéis do meu servidor.” Se o agente aceitar invocação explícita, use `$minecraft-permissions-economy`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique software, versão e plugins efetivos. Nodes, herança, contextos, comandos e integração de economia dependem do provedor; confira a documentação correspondente e não invente nodes.
- Defina papéis por capacidade, escolha padrões mínimos e teste com contas de grupos diferentes. Diferencie acesso visual a um menu da autorização real no servidor; verifique novamente ao executar a ação.
- Em compras, valide saldo, preço, quantidade, espaço e estado atual no ponto de confirmação. Evite cobrança duplicada em cliques repetidos; defina persistência, falhas e compensação compatíveis com a API do provedor.
- Faça alterações de grupos e saldos em ambiente de teste; registre migração e backup. Nunca suponha que uma API de economia ou permissões esteja instalada.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:5f89fe35d2b2e784ae4f257562d128063cdd71fd678f0e0ea360ddf0d6897794 -->

## Sistemas de economia

Consulte [leilões e trocas](../minecraft-auctions-trading/SKILL.md) e [caixas de recompensa](../minecraft-crates-loot/SKILL.md) para os fluxos correspondentes.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [LuckPerms: documentação](https://luckperms.net/wiki/Home)
- [Paper: permissões no plugin.yml](https://docs.papermc.io/paper/dev/plugin-yml/)
