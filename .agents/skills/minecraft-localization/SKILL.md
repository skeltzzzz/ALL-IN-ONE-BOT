---
name: minecraft-localization
description: Implemente localização, idiomas e mensagens configuráveis em projetos Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:c0451599dc232e797b589af96ee71a39c28e944a66badd26d5f6b3ac86a90e7e -->

# Idiomas e localização

## Como e quando usar

- **Quando usar:** Quer idiomas, chaves traduzíveis e fallback em projetos Minecraft.
- **Quando não usar como principal:** A tarefa é somente escolher a cor de uma mensagem; prefira [minecraft-text](../minecraft-text/SKILL.md).
- **Como usar:** peça, por exemplo: “Adicione português e inglês com fallback e placeholders nomeados.” Se o agente aceitar invocação explícita, use `$minecraft-localization`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique edição, versões, idioma padrão e fontes de preferência do usuário. Separe chave estável de texto exibido; defina fallback para chave e idioma ausentes sem apagar traduções existentes.
- Use placeholders nomeados e trate texto de jogador como dado não interpretado. Pluralização e ordem de palavras variam por idioma; evite montar frases por concatenação ou assumir que todos usam as mesmas regras.
- Considere onde a tradução acontece: plugin/servidor, componente do cliente ou resource pack. Confirme formato e chaves suportados pela plataforma; Java e Bedrock não compartilham automaticamente o mesmo arquivo.
- Teste caracteres acentuados, strings longas, fallback, valores não confiáveis e mudança de idioma. Em HUD e menus, verifique truncamento na versão alvo.

## Fontes

- [Adventure: substituições](https://docs.papermc.io/adventure/minimessage/dynamic-replacements/)
- [Minecraft Wiki: resource pack](https://minecraft.wiki/w/Resource_pack)
