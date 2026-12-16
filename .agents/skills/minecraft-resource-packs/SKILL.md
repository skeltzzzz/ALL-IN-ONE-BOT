---
name: minecraft-resource-packs
description: Crie ou migre resource packs Java e Bedrock para texturas, modelos, sons e localização.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:0c28aced53b9ed5aa498d5badce1cb1801e7b2a4fef456029a762df17e190850 -->

# Pacotes de recursos

## Como e quando usar

- **Quando usar:** Quer empacotar texturas, sons, modelos ou traduções.
- **Quando não usar como principal:** Quer somente programar um evento de plugin; prefira [minecraft-event-api](../minecraft-event-api/SKILL.md).
- **Como usar:** peça, por exemplo: “Organize um resource pack Bedrock para a versão que eu informar.” Se o agente aceitar invocação explícita, use `$minecraft-resource-packs`.


<!-- /coderabbit-ai-generated:v1 -->

- Confirme edição, versão e objetivo. Java usa estrutura e metadados de resource pack próprios; Bedrock usa manifest e organização próprios. Conversão exige mapear formatos e recursos, não apenas renomear pastas.
- Identifique o caminho e o identificador original do recurso, dimensões de textura, transparência e regras de animação da versão. Para fontes, sons e traduções, preserve chaves e ordem de resolução exigidas pela plataforma.
- Evite substituir assets não relacionados; verifique licenças e autoria dos recursos de terceiros. Em alterações de versão, confira `pack_format` ou schema equivalente em documentação específica da versão.
- Teste ativação, prioridade, recursos ausentes, logs e resultado visual dentro do jogo com o pacote selecionado.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:8ec02f96f2da953fe6bfc477cbe5c81acffed685a85ed2309573b7324bcc6c9f -->

## Guias especializados

- [Texturas e pixel art](../minecraft-texture-design/SKILL.md) e [itens personalizados Paper](../minecraft-custom-items/SKILL.md).

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:a006a78b3ac37ba81ae20c1a8e413fe068da38709074b8c4a9a873e61f015a5f -->

## Áudio e idiomas

Consulte [áudio](../minecraft-audio/SKILL.md) e [localização](../minecraft-localization/SKILL.md) para os recursos correspondentes.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

- [Minecraft Wiki: resource pack](https://minecraft.wiki/w/Resource_pack)
- [Bedrock: primeiro resource pack](https://learn.microsoft.com/en-us/minecraft/creator/documents/resourcepack?view=minecraft-bedrock-stable)
