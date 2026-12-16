<!-- coderabbit-ai-generated:v1 -->

# Direção de experiência para projetos Minecraft

O usuário quer criar projetos próprios com uma experiência inspirada no servidor que chamou de Screen. A identidade exata e os recursos desse servidor ainda precisam ser confirmados por uma fonte indicada pelo usuário; não atribua funcionalidades específicas a ele sem verificação.

## Como aplicar

- Respeite o pedido e o projeto existente: uma ideia pode virar um único plugin, um conjunto de sistemas ou uma proposta de servidor inteiro, conforme o usuário solicitar. Identifique edição, versão, público e objetivo antes de escolher APIs ou prometer compatibilidade.
- Busque uma experiência de servidor fácil de entender: ações relevantes acessíveis por menus organizados, explicações curtas, feedback claro e continuidade entre telas e sistemas. Use o [estilo visual dos menus](../../minecraft-menus/references/estilo-visual.md) quando aplicável.
- Trate recursos como homes, progressão, lojas, missões e eventos como possibilidades para avaliar com o usuário, não como requisitos automáticos nem como recursos confirmados do servidor de referência.
- Crie identidade própria: nomes, textos, ícones, texturas, identidade visual, valores de balanceamento e combinações de mecânicas devem ser desenvolvidos para o projeto do usuário. A inspiração está na qualidade e na clareza da experiência; respeite conteúdo e identidade de terceiros.

## Transforme uma ideia em sistema

Para cada sistema escolhido, descreva objetivo do jogador, entrada pelo menu ou comando, regra principal, estados, feedback, permissões e dados que precisam sobreviver ao reinício. Defina integração com outros sistemas e como lidar com cancelamento, repetição e falhas antes de implementar. Mantenha valores configuráveis quando fizer sentido e teste na edição e versão alvo.

Exemplos originais para adaptar, sem presumir que existam no servidor de referência:

- **Diário de exploração:** o jogador recebe objetivos próprios por região, acompanha o progresso em um menu e resgata recompensas com um registro por objetivo concluído.
- **Rede de viagens:** locais desbloqueados aparecem em uma grade com nomes claros, custo e restrições; uma confirmação valida saldo, permissão e destino antes do teleporte.

A imagem fornecida anteriormente mostra um inventário organizado e um tooltip com instruções para homes. Ela é referência para apresentação, não uma especificação completa das regras do servidor.
