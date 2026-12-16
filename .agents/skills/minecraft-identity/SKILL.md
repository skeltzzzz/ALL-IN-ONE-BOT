---
name: minecraft-identity
description: Projete identificação de jogadores, perfis e vinculação de contas para servidores Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Identidade e perfis

- Identifique edição, configuração de autenticação, proxy e fonte confiável de identidade. Em plugins Java, use UUID do jogador como chave de perfil e nome apenas como atributo mutável; confirme a estratégia de migração antes de alterar chaves existentes.
- Atrás de proxy, configure e valide o encaminhamento compatível com a topologia, restringindo quem alcança os backends. Não trate um nome fornecido pelo cliente como prova de identidade.
- Para vincular conta externa, associe IDs estáveis usando desafio de uso único com validade limitada e confirmação em ambos os sistemas. Defina revogação, troca de conta e proteção contra tentativas simultâneas; nunca registre tokens ou códigos ativos em logs.
- Teste troca de nome, código expirado, repetição, duas solicitações simultâneas, usuário sem vínculo e indisponibilidade do provedor. Respeite os dados existentes durante migrações.

## Fontes

- [Paper: documentação](https://docs.papermc.io/paper/)
- [Velocity: fundamentos da API](https://docs.papermc.io/velocity/dev/api-basics/)
- [Discord: interações](https://docs.discord.com/developers/interactions/receiving-and-responding)
