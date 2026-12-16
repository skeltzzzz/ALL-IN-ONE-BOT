---
name: minecraft-data-storage
description: Projete persistência de perfis, economia e progresso para plugins Minecraft com arquivos ou banco de dados.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:dda9d9019341ba7efb3e5f5d42abe38c7433f73f3a826db1060412dbd8457fd0 -->

# Dados e persistência

## Como e quando usar

- **Quando usar:** Precisa escolher persistência e ciclo de vida dos dados do plugin.
- **Quando não usar como principal:** Quer apenas o desenho de uma consulta SQL específica; prefira [minecraft-sql](../minecraft-sql/SKILL.md).
- **Como usar:** peça, por exemplo: “Projete como salvar perfis e restaurá-los após reinício do servidor.” Se o agente aceitar invocação explícita, use `$minecraft-data-storage`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique dados, volume, frequência de escrita, número de servidores e exigências de recuperação. Use UUID para identificar jogadores e IDs estáveis para partidas, missões e transações. Escolha arquivo, SQLite ou banco externo conforme o uso; não presuma que um armazenamento local é compartilhado entre servidores.
- Descreva schema, restrições únicas, versão e migração antes da implementação. Valide configurações, trabalhe com consultas parametrizadas e mantenha credenciais fora de arquivos distribuídos. Faça backup e teste restauração antes de alterar dados existentes.
- Execute I/O fora do contexto de jogo quando permitido; retorne ao scheduler correto antes de acessar API de mundo. Defina como salvar, invalidar cache e lidar com gravações concorrentes, desconexão e desligamento. Nunca confirme sucesso antes de saber se o armazenamento aceitou a alteração.
- Para uma recompensa repetível, use um ID único de operação e uma restrição no banco; apenas o processo que registrou a operação deve aplicar a mudança dentro da mesma transação. Se a recompensa depender de outro plugin, essa transação isolada não cobre o provedor externo: implemente reconciliação compatível com a API usada.

## Testes

Cubra reinício, duas atualizações concorrentes, falha antes/depois do commit, operação duplicada e migração de dados antigos. Para SQLite, entenda sua política de bloqueio antes de escolher concorrência.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:b449bdb95d7d61ca705167a490030c61547b10712cbef7e154eb76af1bb93dfb -->

## SQL e identidade

Use [SQL](../minecraft-sql/SKILL.md) para consultas e migrações, e [identidade](../minecraft-identity/SKILL.md) para vincular perfis a jogadores e contas externas.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Java: transações JDBC](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)
- [SQLite: transações](https://www.sqlite.org/lang_transaction.html)
- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
