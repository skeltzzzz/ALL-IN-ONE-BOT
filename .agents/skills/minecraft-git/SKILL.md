---
name: minecraft-git
description: Organize versionamento Git e arquivos de projeto de plugins e packs Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:6ec1f5af0d694cd14d91b2626a01b99f30de014b68ad3a09a442582d50c53174 -->

# Git em projetos Minecraft

## Como e quando usar

- **Quando usar:** Precisa organizar arquivos e versionamento de um projeto Minecraft.
- **Quando não usar como principal:** A tarefa é configurar o ambiente Java ou Gradle; prefira [minecraft-dev-environment](../minecraft-dev-environment/SKILL.md).
- **Como usar:** peça, por exemplo: “Revise o que deve ser versionado no meu plugin sem ignorar o wrapper.” Se o agente aceitar invocação explícita, use `$minecraft-git`.


<!-- /coderabbit-ai-generated:v1 -->

- Inspecione regras existentes e o build antes de alterar rastreamento. Versione código, descritores, assets autorizados e wrappers exigidos; exclua saídas regeneráveis, caches e dados de teste conforme o projeto. Não ignore cegamente um JAR do Gradle Wrapper ou arquivos necessários ao build.
- Mantenha mundos de teste, logs e credenciais fora do histórico. Recursos grandes exigem decisão de armazenamento compatível com o repositório e sua licença; não adicione Git LFS como dependência sem necessidade.
- Revise diferenças de configurações, alterações de recursos e migrações junto com código. Em conflitos de `plugin.yml`, manifest ou arquivos de recurso, preserve registradores e dependências de ambas as mudanças quando compatíveis e valide o artefato.
- Ao publicar uma versão, registre versões de Minecraft, API, Java e dependências testadas; use [releases](../minecraft-releases/SKILL.md) para build e distribuição.

## Fontes

- [Paper: configuração de projeto](https://docs.papermc.io/paper/dev/project-setup/)
- [Gradle: wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
