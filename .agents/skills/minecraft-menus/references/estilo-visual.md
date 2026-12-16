<!-- coderabbit-ai-generated:v1 -->

# Estilo visual padrão para menus Minecraft

Use esta referência ao criar menus para este usuário quando ele não indicar outro estilo. Adapte ao objetivo, à edição e aos limites da interface disponível; uma preferência visual do pedido atual tem prioridade.

## Composição

- Prefira a aparência nativa de inventário Minecraft, com itens agrupados em linhas, espaçamento regular e espaços vazios para dar respiro. Escolha a quantidade de linhas conforme o conteúdo; não preencha espaços só para decorar.
- Mantenha ações secundárias na parte inferior, como voltar e informações, com ícones coerentes e nomes claros. Para listas grandes, use paginação e indique a página.
- Na referência, o destaque é uma grade central de itens coloridos; as cores ajudam a diferenciar opções, mas não substituem nome, descrição ou indicação de estado. Use ícones e cores relacionados à função real, sem depender de camas em todos os menus.
- Exemplo ilustrativo de inventário com 6 linhas e 9 colunas: `H` são opções, `V` volta, `I` abre informações e `.` é espaço vazio. Adapte a quantidade de opções e preserve a lógica de clique e arrasto do menu.

```text
. . . . . . . . .
. H H H H H H H .
. H H H H H H H .
. H H H H H H H .
. . . . . . . . .
. . . V . I . . .
```

## Texto e cores

- Use dourado ou amarelo como cor de destaque para título, comandos e números relevantes; branco ou cinza claro em subtítulos, com negrito quando ajudar; cinza para texto de apoio. Evite texto comprido, excesso de cores e efeitos apenas decorativos.
- Na descrição de um item, separe blocos com linhas vazias e prefira subtítulos curtos, seguidos de uma instrução concreta. Exemplo de hierarquia: título **Informações** em amarelo; descrição em cinza; **Como usar?** em branco e negrito; comando ou valor importante em amarelo.
- Diferencie ações e estados também por palavras ou ícones, não apenas por cor; confira contraste e legibilidade. Texto inserido por jogadores deve ser tratado como dado, seguindo a skill de texto.

## Limites da plataforma

Na referência, as informações aparecem no tooltip nativo ao passar o cursor sobre um item, com fundo escuro e borda do próprio cliente; não suponha que seja um painel independente. Não exija resource pack para reproduzir essa organização. Em formulários Bedrock, adapte a hierarquia ao que a API realmente permite, sem prometer personalização visual que não exista. Verifique edição, versão, tamanho da tela e compatibilidade antes de entregar.
