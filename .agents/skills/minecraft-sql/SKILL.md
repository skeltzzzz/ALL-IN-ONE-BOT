---
name: minecraft-sql
description: Implemente consultas SQL, esquemas e migrações para dados de plugins Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:272b34ec8d1b7f90b499d07f316972201df73faeec4fa99605dcaf7315af16dd -->

# SQL para sistemas Minecraft

## Como e quando usar

- **Quando usar:** Quer esquema, consulta ou migração SQL para dados do plugin.
- **Quando não usar como principal:** Ainda precisa escolher uma estratégia de persistência; prefira [minecraft-data-storage](../minecraft-data-storage/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie uma tabela SQLite de progresso com chave por jogador e missão.” Se o agente aceitar invocação explícita, use `$minecraft-sql`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique banco, versão, driver e volume antes de escolher sintaxe; SQLite e MySQL não são intercambiáveis em `UPSERT`, tipos ou controle de concorrência. Use parâmetros nas consultas e transações para operações que precisam permanecer consistentes.
- Defina chave estável, restrições, índices usados pelas consultas e migração versionada. Não armazene conexão ou transação aberta durante interação de jogador. Faça I/O fora da thread de jogo e volte ao contexto correto antes de alterar mundo ou inventário.
- Se uma mensagem ou evento puder ser repetido, use ID de operação e registro único **na mesma transação** da atualização. Um simples contador atômico evita perda por concorrência, mas não impede contagem duplicada.

## Exemplo: SQLite 3.24.0 ou posterior

```sql
CREATE TABLE progresso (
    jogador_uuid TEXT NOT NULL,
    missao TEXT NOT NULL,
    quantidade INTEGER NOT NULL DEFAULT 0 CHECK (quantidade >= 0),
    PRIMARY KEY (jogador_uuid, missao)
);
```

Execute com parâmetros de UUID e ID da missão; a quantidade cresce uma vez por execução bem-sucedida:

```sql
INSERT INTO progresso (jogador_uuid, missao, quantidade) VALUES (?, ?, 1)
ON CONFLICT(jogador_uuid, missao) DO UPDATE
SET quantidade = progresso.quantidade + excluded.quantidade;
```

Esse exemplo **não** deduplica eventos. Para recompensa ou progresso exatamente uma vez, registre o ID da operação e aplique a mudança na mesma transação; teste rollback, repetição, duas conexões e migração.

## Fontes

- [SQLite: UPSERT](https://www.sqlite.org/lang_upsert.html)
- [SQLite: transações](https://www.sqlite.org/lang_transaction.html)
- [Java: conexão JDBC](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)
