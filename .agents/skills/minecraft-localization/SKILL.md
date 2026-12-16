---
name: minecraft-localization
description: Implemente localização, idiomas e mensagens configuráveis em projetos Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Idiomas e localização

- Identifique edição, versões, idioma padrão e fontes de preferência do usuário. Separe chave estável de texto exibido; defina fallback para chave e idioma ausentes sem apagar traduções existentes.
- Use placeholders nomeados e trate texto de jogador como dado não interpretado. Pluralização e ordem de palavras variam por idioma; evite montar frases por concatenação ou assumir que todos usam as mesmas regras.
- Considere onde a tradução acontece: plugin/servidor, componente do cliente ou resource pack. Confirme formato e chaves suportados pela plataforma; Java e Bedrock não compartilham automaticamente o mesmo arquivo.
- Teste caracteres acentuados, strings longas, fallback, valores não confiáveis e mudança de idioma. Em HUD e menus, verifique truncamento na versão alvo.

## Fontes

- [Adventure: substituições](https://docs.papermc.io/adventure/minimessage/dynamic-replacements/)
- [Minecraft Wiki: resource pack](https://minecraft.wiki/w/Resource_pack)
