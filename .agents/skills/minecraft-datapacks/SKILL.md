---
name: minecraft-datapacks
description: Desenvolva datapacks Java com funções, tags, receitas, avanços e dados orientados por versão.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:6649177b6b48b2b3840f52a05e342234edf56321e45335288c33bcf9bd6243e6 -->

# Datapacks Java

## Como e quando usar

- **Quando usar:** Quer funções e dados de datapack Java, como receitas ou loot.
- **Quando não usar como principal:** O projeto é um behavior pack de Bedrock; prefira [minecraft-bedrock-addons](../minecraft-bedrock-addons/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie uma função em datapack para a versão Java informada.” Se o agente aceitar invocação explícita, use `$minecraft-datapacks`.


<!-- /coderabbit-ai-generated:v1 -->

- Confirme a versão exata de Java Edition e os dados existentes do mundo. Leia a documentação dessa versão para estrutura de diretórios, nomes de pastas, `pack.mcmeta`, formatos de pacote e mudanças de componentes; nomes e formatos mudam entre versões.
- Use namespace próprio e caminhos consistentes para funções, tags, receitas, loot e avanços. Diferencie IDs de recurso de caminhos no disco. Não atribua estruturas Bedrock de behavior pack a datapacks Java.
- Em funções agendadas ou de tick, limite trabalho por execução e forneça inicialização, migração e limpeza de objetivos, tags e dados persistentes. Faça comandos idempotentes quando possível.
- Verifique carregamento e diagnóstico com os comandos e logs apropriados à versão; teste instalação limpa, recarga, execução repetida e remoção num mundo descartável.

## Fontes

- [Minecraft Wiki: data pack](https://minecraft.wiki/w/Data_pack)
- [Minecraft Wiki: função](https://minecraft.wiki/w/Function_(Java_Edition))
