---
name: minecraft-identity
description: Projete identificação de jogadores, perfis e vinculação de contas para servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:b014ef51b26656686e5ab1bdd8d58afd1d466f1a9dab48096562d2065549fcb7 -->

# Identidade e perfis

## Como e quando usar

- **Quando usar:** Precisa identificar jogadores ou vincular perfis e contas.
- **Quando não usar como principal:** O pedido é apenas criar cargos internos de um clã; prefira [minecraft-clans-guilds](../minecraft-clans-guilds/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete vínculo de conta usando UUID e código temporário.” Se o agente aceitar invocação explícita, use `$minecraft-identity`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique edição, configuração de autenticação, proxy e fonte confiável de identidade. Em plugins Java, use UUID do jogador como chave de perfil e nome apenas como atributo mutável; confirme a estratégia de migração antes de alterar chaves existentes.
- Atrás de proxy, configure e valide o encaminhamento compatível com a topologia, restringindo quem alcança os backends. Não trate um nome fornecido pelo cliente como prova de identidade.
- Para vincular conta externa, associe IDs estáveis usando desafio de uso único com validade limitada e confirmação em ambos os sistemas. Defina revogação, troca de conta e proteção contra tentativas simultâneas; nunca registre tokens ou códigos ativos em logs.
- Teste troca de nome, código expirado, repetição, duas solicitações simultâneas, usuário sem vínculo e indisponibilidade do provedor. Respeite os dados existentes durante migrações.

## Fontes

- [Paper: documentação](https://docs.papermc.io/paper/)
- [Velocity: fundamentos da API](https://docs.papermc.io/velocity/dev/api-basics/)
- [Discord: interações](https://docs.discord.com/developers/interactions/receiving-and-responding)
