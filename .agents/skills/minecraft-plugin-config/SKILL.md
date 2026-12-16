---
name: minecraft-plugin-config
description: Implemente configuração, mensagens, validação e recarga para plugins Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:ba170d95c56d7228d0190db27a3b613a0d6be0122f1844d35bfa02b7c8ffb424 -->

# Configuração e mensagens de plugins

## Como e quando usar

- **Quando usar:** Quer arquivos de configuração, mensagens ou recarga de plugin.
- **Quando não usar como principal:** O objetivo é persistir progresso individual no banco; prefira [minecraft-data-storage](../minecraft-data-storage/SKILL.md).
- **Como usar:** peça, por exemplo: “Valide um cooldown configurável e preserve a configuração após reload inválido.” Se o agente aceitar invocação explícita, use `$minecraft-plugin-config`.


<!-- /coderabbit-ai-generated:v1 -->

- Analise o formato e a convenção existentes antes de criar chaves. Separe parâmetros de jogo, textos e dados de jogadores; defina tipos, valores padrão, limites e versão do arquivo. Não sobrescreva a configuração editada pelo administrador ao atualizar o plugin.
- Carregue configuração em uma representação validada antes de trocar o estado ativo. Se a recarga falhar, apresente o caminho e a causa e mantenha a configuração válida anterior; não deixe metade dos serviços com valores antigos e metade com novos.
- Prefira mensagens configuráveis com placeholders tipados. Em MiniMessage, insira nomes e valores de usuário com substituições não interpretadas; valide também permissão e uso de markup permitido pela aplicação.
- Teste primeira execução, arquivo ausente, valor inválido, migração, recarga concorrente e reinício. Não salve tokens ou senhas em exemplos ou logs.

## Exemplo de contrato

Para um cooldown em segundos, valide inteiro não negativo, documente se zero desativa a espera, converta para a unidade interna apenas após validação e explicite se uma alteração na configuração afeta cooldowns já iniciados.

## Fontes

- [Paper: configuração de plugin](https://docs.papermc.io/paper/dev/plugin-configurations/)
- [Adventure: substituições](https://docs.papermc.io/adventure/minimessage/dynamic-replacements/)
