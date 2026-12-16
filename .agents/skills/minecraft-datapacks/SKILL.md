---
name: minecraft-datapacks
description: Desenvolva datapacks Java com funções, tags, receitas, avanços e dados orientados por versão.
---
<!-- coderabbit-ai-generated:v1 -->


# Datapacks Java

- Confirme a versão exata de Java Edition e os dados existentes do mundo. Leia a documentação dessa versão para estrutura de diretórios, nomes de pastas, `pack.mcmeta`, formatos de pacote e mudanças de componentes; nomes e formatos mudam entre versões.
- Use namespace próprio e caminhos consistentes para funções, tags, receitas, loot e avanços. Diferencie IDs de recurso de caminhos no disco. Não atribua estruturas Bedrock de behavior pack a datapacks Java.
- Em funções agendadas ou de tick, limite trabalho por execução e forneça inicialização, migração e limpeza de objetivos, tags e dados persistentes. Faça comandos idempotentes quando possível.
- Verifique carregamento e diagnóstico com os comandos e logs apropriados à versão; teste instalação limpa, recarga, execução repetida e remoção num mundo descartável.

## Fontes

- [Minecraft Wiki: data pack](https://minecraft.wiki/w/Data_pack)
- [Minecraft Wiki: função](https://minecraft.wiki/w/Function_(Java_Edition))
