<!-- coderabbit-ai-generated:v1 -->

# Exemplos originais para projetos Minecraft

Estes exemplos são ideias próprias para adaptar ao pedido. Não descrevem recursos confirmados do servidor citado pelo usuário. Valores, nomes e conteúdos são sugestões; confirme edição, versão e regras antes de implementar. Para a apresentação geral, use o [estilo visual de menus](../../minecraft-menus/references/estilo-visual.md).

## 1. Rede de viagens

**Objetivo:** apresentar destinos disponíveis, bloqueados e com custo em um menu de inventário Java. Em Bedrock, adapte a organização ao formulário disponível, sem prometer slots ou aparência idênticos.

### Menu ilustrativo: 6 linhas × 9 colunas

```text
. . . . . . . . .
. A B C . . . . .
. . . . . . . . .
. . . . . . . . .
. . . . . . . . .
. . . V . I . . .
```

- `A`, slot 10: **Bosque Sereno**, livre; `B`, slot 11: **Caverna Esquecida**, bloqueada até completar um objetivo configurado; `C`, slot 12: **Ruínas do Vale**, disponível por 25 moedas fictícias.
- `V`, slot 48: voltar; `I`, slot 50: informações ao passar o cursor; `.`: espaço vazio. Os slots são índices de inventário Java iniciados em zero. Os destinos e o custo devem ser configuráveis.
- No tooltip de `C`, use o nome em amarelo, descrição curta em cinza, uma linha vazia, o subtítulo **Custo** em branco e negrito e **25 moedas** em amarelo. Acrescente uma ação clara, como “Clique para viajar”. `B` deve dizer por escrito qual condição falta.

### Fluxo e testes

Ao clicar, confira jogador, permissão, desbloqueio, saldo e destino atuais. Enquanto a viagem estiver pendente, ignore cliques repetidos da mesma solicitação. Execute o teleporte no contexto permitido pela plataforma; informe sucesso ou falha. Registre o estado e defina como reconciliar cobrança e teleporte se o provedor de economia não oferecer uma transação compartilhada. Teste saldo insuficiente, destino inválido, desconexão, duplo clique e mudança de permissão.

## 2. Diário de exploração

**Objetivo:** oferecer uma pequena sequência de exploração sem prender o jogador a uma única rota.

- **Acesso:** item de diário no menu principal; a descrição explica quantos objetivos estão concluídos.
- **Exemplo:** visitar o bosque e a caverna definidos no projeto. Mostre `0/2`, `1/2` ou `2/2` e identifique cada destino por nome e estado, além da cor.
- **Estados:** `DISPONÍVEL → ATIVO → CONCLUÍDO → RECOMPENSA_ENTREGUE`. Registrar uma visita duas vezes ao mesmo destino não deve aumentar o contador.
- **Dados:** UUID do jogador, ID da tarefa, IDs dos destinos visitados e ID da concessão. Persista progresso e defina estratégia para entrega após desconexão ou reinício.
- **Validação:** teste entrada repetida na região, dois jogadores ao mesmo tempo, reinício com progresso parcial e tentativa repetida de resgatar. Se a recompensa depender de provedor externo, descreva a reconciliação em vez de prometer entrega exatamente uma vez.

## 3. Loja de materiais

**Objetivo:** tornar a compra compreensível antes da confirmação.

- O menu mostra item, quantidade e preço fictício configurável. Uma segunda ação confirma a compra; o servidor revalida preço, permissão, saldo e espaço no inventário.
- Mostre feedback de sucesso, saldo insuficiente ou operação pendente. Um clique repetido não deve iniciar outra compra enquanto a primeira estiver pendente.
- Teste preço alterado após abrir o menu, inventário cheio, falha do provedor e queda entre saque e entrega. Registre operações e reconcilie estados parciais conforme a capacidade real das integrações.

Para código, selecione as APIs e versões reais do projeto; estes fluxos são especificações, não plugins prontos.
