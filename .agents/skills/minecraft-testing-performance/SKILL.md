---
name: minecraft-testing-performance
description: Teste e diagnostique desempenho de servidores, plugins, mods, comandos e conteúdo Minecraft.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:057d3a998b4274411c3cc86f7bde4d72c3663194dff468c987a1544bec310efa -->

# Testes e desempenho

## Como e quando usar

- **Quando usar:** Quer investigar TPS, tempo de tick ou desempenho de servidor.
- **Quando não usar como principal:** Precisa apenas de teste unitário de uma regra de plugin; prefira [minecraft-plugin-testing](../minecraft-plugin-testing/SKILL.md).
- **Como usar:** peça, por exemplo: “Ajude a analisar um perfil spark coletado durante o lag.” Se o agente aceitar invocação explícita, use `$minecraft-testing-performance`.


<!-- /coderabbit-ai-generated:v1 -->

- Registre edição, versão, loader/servidor, ambiente, carga, configurações e passos para reproduzir. Estabeleça uma linha de base e altere uma variável por vez; TPS, tempo por tick, memória e latência medem problemas diferentes.
- Em Java com Paper e uma versão compatível de spark, capture perfil durante o problema e analise tarefas, entidades, chunks e plugins antes de recomendar mudanças. Não suponha que aumentar RAM ou desativar recursos resolve a causa.
- Exercite inicialização, desligamento, atualização, falhas, permissões e interações repetidas em mundo descartável. Para UI, teste inventário inferior, arrasto, shift-click e desconexão; para Bedrock, cancelamento e erros de formulário.
- Diferencie testes unitários de validação no runtime real. Se não houver servidor ou versão alvo, documente o que foi conferido e o que ficou sem teste; não afirme compatibilidade que não foi observada.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:dfa42b1dc8bcc8d359e0a0ae652e1f02d3aafe79be194fa6af3e22f3bb76c9ba -->

## Diagnóstico de lag

- Reproduza o problema com número de jogadores, chunks e tarefas semelhantes e registre tempo por tick durante a ocorrência. TPS é uma média e pode esconder picos curtos; compare perfis no mesmo cenário.
- Em um servidor compatível, capture um perfil do spark durante o atraso e investigue as tarefas ou chamadas que ocupam o tempo observado. Confirme a hipótese com uma mudança isolada e nova medição antes de alterar distâncias, taxas de spawn ou mecânicas.
- Diferencie atraso do servidor de latência de rede e renderização do cliente. Informe limites da coleta e preserve a configuração original para reversão.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [spark: documentação e profiling](https://spark.lucko.me/docs/)
- [Paper: scheduler e threads](https://docs.papermc.io/paper/dev/scheduler/)
- [Bedrock: Script API](https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/introduction?view=minecraft-bedrock-stable)
