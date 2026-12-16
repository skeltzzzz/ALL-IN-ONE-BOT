---
name: minecraft-areas
description: Implemente áreas, regiões e proteção de ações em servidores Minecraft, incluindo integração com WorldGuard.
---
<!-- coderabbit-ai-generated:v1 -->


# Áreas e regiões

- Defina mundo, forma, limites inclusivos ou exclusivos e ponto de referência. Guarde identificadores de mundo estáveis; compare coordenadas no mesmo mundo e teste bordas, alturas negativas e regiões sobrepostas.
- Se usar WorldGuard, consulte sua API de consulta espacial e de cálculo de flags para a versão instalada. Proteções, prioridades, membros e bypass dependem do contexto e da integração; não substitua sua avaliação por simples teste de caixa delimitadora.
- Faça autorização no servidor na hora de quebrar, construir, atacar, interagir ou entrar, conforme as regras pedidas. Considere origem de projéteis, ações indiretas e mudança de região antes da conclusão; não suponha que um único evento capture todas as formas de alteração.
- Armazene e invalide cache quando regiões ou permissões mudarem; evite varrer todas as regiões a cada movimento sem necessidade. Teste região ausente, sobreposição, bypass e plugin opcional indisponível.

## Fontes

- [WorldGuard: consultas espaciais](https://worldguard.enginehub.org/en/latest/developer/regions/spatial-queries/)
- [WorldGuard: regiões protegidas](https://worldguard.enginehub.org/en/latest/developer/regions/protected-region/)
