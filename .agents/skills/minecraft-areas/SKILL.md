---
name: minecraft-areas
description: Implemente áreas, regiões e proteção de ações em servidores Minecraft, incluindo integração com WorldGuard.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:6e6ed0984f6abf497c9fff235242e72221982e1070272741f27b573e8d5830ee -->

# Áreas e regiões

## Como e quando usar

- **Quando usar:** Precisa definir regiões, limites ou integração de proteção.
- **Quando não usar como principal:** O pedido é apenas criar uma estrutura visual; prefira [minecraft-building](../minecraft-building/SKILL.md).
- **Como usar:** peça, por exemplo: “Proteja uma região no Paper usando a versão instalada do WorldGuard.” Se o agente aceitar invocação explícita, use `$minecraft-areas`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina mundo, forma, limites inclusivos ou exclusivos e ponto de referência. Guarde identificadores de mundo estáveis; compare coordenadas no mesmo mundo e teste bordas, alturas negativas e regiões sobrepostas.
- Se usar WorldGuard, consulte sua API de consulta espacial e de cálculo de flags para a versão instalada. Proteções, prioridades, membros e bypass dependem do contexto e da integração; não substitua sua avaliação por simples teste de caixa delimitadora.
- Faça autorização no servidor na hora de quebrar, construir, atacar, interagir ou entrar, conforme as regras pedidas. Considere origem de projéteis, ações indiretas e mudança de região antes da conclusão; não suponha que um único evento capture todas as formas de alteração.
- Armazene e invalide cache quando regiões ou permissões mudarem; evite varrer todas as regiões a cada movimento sem necessidade. Teste região ausente, sobreposição, bypass e plugin opcional indisponível.

## Fontes

- [WorldGuard: consultas espaciais](https://worldguard.enginehub.org/en/latest/developer/regions/spatial-queries/)
- [WorldGuard: regiões protegidas](https://worldguard.enginehub.org/en/latest/developer/regions/protected-region/)
