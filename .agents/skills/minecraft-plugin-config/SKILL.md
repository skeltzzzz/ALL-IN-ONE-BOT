---
name: minecraft-plugin-config
description: Implemente configuração, mensagens, validação e recarga para plugins Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Configuração e mensagens de plugins

- Analise o formato e a convenção existentes antes de criar chaves. Separe parâmetros de jogo, textos e dados de jogadores; defina tipos, valores padrão, limites e versão do arquivo. Não sobrescreva a configuração editada pelo administrador ao atualizar o plugin.
- Carregue configuração em uma representação validada antes de trocar o estado ativo. Se a recarga falhar, apresente o caminho e a causa e mantenha a configuração válida anterior; não deixe metade dos serviços com valores antigos e metade com novos.
- Prefira mensagens configuráveis com placeholders tipados. Em MiniMessage, insira nomes e valores de usuário com substituições não interpretadas; valide também permissão e uso de markup permitido pela aplicação.
- Teste primeira execução, arquivo ausente, valor inválido, migração, recarga concorrente e reinício. Não salve tokens ou senhas em exemplos ou logs.

## Exemplo de contrato

Para um cooldown em segundos, valide inteiro não negativo, documente se zero desativa a espera, converta para a unidade interna apenas após validação e explicite se uma alteração na configuração afeta cooldowns já iniciados.

## Fontes

- [Paper: configuração de plugin](https://docs.papermc.io/paper/dev/plugin-configurations/)
- [Adventure: substituições](https://docs.papermc.io/adventure/minimessage/dynamic-replacements/)
