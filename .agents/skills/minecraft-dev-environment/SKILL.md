---
name: minecraft-dev-environment
description: Prepare e diagnostique ambientes locais para desenvolvimento de plugins, mods e add-ons Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


# Ambiente de desenvolvimento Minecraft

- Identifique edição, versão do jogo, software do servidor, loader, Java, Gradle/Maven e sistema operacional usados pelo projeto. Leia o build, wrappers e documentação existentes antes de instalar ou alterar ferramentas.
- Para Paper, configure a dependência da API conforme a versão do projeto e mantenha o artefato do servidor separado do código do plugin. Para mods ou Bedrock, siga o loader ou runtime correspondente; uma dependência Paper não cria compatibilidade com Fabric ou Bedrock.
- Crie um diretório de teste isolado, com mundo descartável e configuração reproduzível. Documente como compilar, instalar o artefato, iniciar o servidor e verificar logs; não exponha credenciais ou endereços administrativos no repositório.
- Diagnostique erros de versão, classe ausente, dependência, descritor e logs pela causa observada. Preserve dados e configurações existentes e diferencie compilação de teste no servidor.

## Fontes

- [Paper: configuração de projeto](https://docs.papermc.io/paper/dev/project-setup/)
- [Fabric: desenvolvimento](https://docs.fabricmc.net/develop/)
- [Bedrock: introdução a scripts](https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/introduction?view=minecraft-bedrock-stable)
