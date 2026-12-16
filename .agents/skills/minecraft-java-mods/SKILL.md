---
name: minecraft-java-mods
description: Desenvolva mods Java para Fabric, NeoForge ou Forge e avalie compatibilidade entre loaders.
---
<!-- coderabbit-ai-generated:v1 -->


# Mods Java

- Identifique Minecraft, loader, versão da API, mappings, Java e Gradle existentes. Fabric, NeoForge e Forge têm ciclos de vida, registries e APIs diferentes; não troque imports ou formatos como se fossem intercambiáveis.
- Separe código exclusivo de cliente de código comum/servidor; registre blocos, itens, eventos e rede pela API do loader e versão alvo. Valide dados recebidos no servidor e defina claramente autoridade sobre estado de jogo.
- Para suporte a múltiplos loaders, isole lógica compartilhada das integrações específicas e teste cada artefato. Consulte documentação da versão, especialmente para alterações de registries, recursos e componentes.
- Verifique inicialização de cliente e servidor dedicado, dependências, serialização de dados e atualização de mundos em cópias descartáveis.

## Fontes

- [Fabric: documentação de desenvolvimento](https://docs.fabricmc.net/develop/)
- [NeoForge: primeiros passos](https://docs.neoforged.net/docs/gettingstarted/)
- [Forge: primeiros passos](https://docs.minecraftforge.net/en/latest/gettingstarted/)
