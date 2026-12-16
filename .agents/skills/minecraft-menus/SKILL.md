---
name: minecraft-menus
description: Implemente menus de inventário no Paper ou formulários na Script API do Minecraft Bedrock.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:a9150c4badb3830000b13f2879467b7e2384547ac749d7d35230886a9bc964f3 -->

# Menus de Minecraft

## Como e quando usar

- **Quando usar:** Quer construir menus de inventário ou formulários para jogadores.
- **Quando não usar como principal:** O pedido é apenas registrar um comando sem interface; prefira [minecraft-plugin-commands](../minecraft-plugin-commands/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie um menu Paper de viagens no estilo visual salvo para a versão alvo.” Se o agente aceitar invocação explícita, use `$minecraft-menus`.


<!-- /coderabbit-ai-generated:v1 -->

- Confirme edição, versão e tecnologia: inventário e eventos no Paper são diferentes de formulários `@minecraft/server-ui` no Bedrock. Não prometa que uma solução de uma plataforma funciona na outra.
- No Paper, identifique o inventário por `InventoryHolder` próprio, não pelo título. Trate cliques, arrasto, shift-click, teclas numéricas e inventário inferior para evitar mover ou duplicar itens; valide permissão e estado no momento da ação. Separe estado de cada jogador, feche ou limpe sessões e respeite a thread da API.
- No Bedrock, `ActionFormData.show` é assíncrono: trate cancelamento, erro e índice de botão; verifique se o jogador e o estado ainda são válidos depois da resposta. Configure dependências e versão estável de `@minecraft/server-ui` compatíveis com o runtime do mundo.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:e6685721907a89e1858d077376f7e5ccef9408e8e2e51f13011d93ef4a4f4109 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:b411725b2604f9c63d313d6a2c33f3311a2cc7cc3c245353b710b71a16b77a32 -->

## Estilo padrão

Ao desenhar o visual de menus para este usuário, siga [a referência de estilo](references/estilo-visual.md), salvo quando ele pedir outro estilo. Adapte-a à interface e versão usadas.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:533c7f17955fde42ec9b131a98aff806b094513905b9bd5812bfe36ae39b66bb -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:dd439fee53abe95171c9a2f363c30b3f00b1e7a148efd6f12b2e335830cd1347 -->

## Exemplo visual e fluxo

Para um menu organizado de destinos, com slots, textos e validações de interação, consulte os [exemplos originais](../minecraft-plugin-ideas/references/exemplos-originais.md).

## Experiência do projeto

<!-- /coderabbit-ai-generated:v1 -->

Ao integrar menus aos sistemas deste usuário, consulte a [direção de experiência](../minecraft-plugin-ideas/references/experiencia-original.md), sem presumir funcionalidades que ele não tenha pedido.

## Exemplo: menu de inventário em Paper 1.21.8

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

A API Paper 1.21.8 fornece `Inventory#getHolder(false)`. Registre o listener uma vez com `registerEvents(new MenuExemplo(), plugin)` e abra com `player.openInventory(new MenuExemplo().getInventory())`. O exemplo cancela todas as transferências enquanto essa tela estiver aberta; adapte essa política se o menu permitir inventário de jogador.

```java
import org.bukkit.Bukkit;
import org.bukkit.Material;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.inventory.ClickType;
import org.bukkit.event.inventory.InventoryClickEvent;
import org.bukkit.event.inventory.InventoryDragEvent;
import org.bukkit.inventory.Inventory;
import org.bukkit.inventory.InventoryHolder;
import org.bukkit.inventory.ItemStack;

public final class MenuExemplo implements InventoryHolder, Listener {
    private final Inventory inventario = Bukkit.createInventory(this, 9);

    public MenuExemplo() {
        inventario.setItem(4, new ItemStack(Material.COMPASS));
    }

    @Override
    public Inventory getInventory() { return inventario; }

    @EventHandler
    public void aoClicar(InventoryClickEvent evento) {
        if (!(evento.getView().getTopInventory().getHolder(false) instanceof MenuExemplo)) return;
        evento.setCancelled(true);
        if (evento.getRawSlot() == 4 && evento.getClick() == ClickType.LEFT) {
            evento.getWhoClicked().sendMessage("Ajuda selecionada");
        }
    }

    @EventHandler
    public void aoArrastar(InventoryDragEvent evento) {
        if (evento.getView().getTopInventory().getHolder(false) instanceof MenuExemplo) {
            evento.setCancelled(true);
        }
    }
}
```

Valide acesso antes de ações reais. Confirme compatibilidade antes de usar com outra versão ou outro servidor.

## Exemplo: Bedrock Script API estável

<!-- /coderabbit-ai-generated:v1 -->

A API documentada em dezembro de 2026 suporta a seguinte forma; declare `@minecraft/server-ui` no manifest com versão compatível com o servidor alvo. `player` deve ser um jogador válido e a chamada deve ocorrer em contexto que permita exibir formulários.

```js
import { ActionFormData } from "@minecraft/server-ui";

export async function mostrarMenu(player) {
  try {
    const resposta = await new ActionFormData()
      .title("Menu")
      .body("Escolha uma opção")
      .button("Ajuda")
      .show(player);
    if (resposta.canceled) return;
    if (resposta.selection === 0 && player.isValid) player.sendMessage("Ajuda selecionada");
  } catch (erro) {
    console.warn(`Não foi possível exibir o menu: ${erro}`);
  }
}
```

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:dc41e907c8717ac2f89637d4416f822ffaf5382777012293159d94c327aeb6eb -->

Na documentação estável atual, `Entity.isValid` é propriedade booleana. Confira a assinatura para outras versões da API. Teste fechamento, desconexão e repetição de cliques.

<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:b63c6030eb02853e77a9c2c70b6d6643bef495ce943757c07b10878a8e341e0e -->

## Diálogos nativos

Para diálogos Paper e diferenças de versão em relação a formulários Bedrock, consulte [diálogos](../minecraft-dialogs/SKILL.md).

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Paper: custom inventory holders](https://docs.papermc.io/paper/dev/custom-inventory-holder/)
- [Bedrock: ActionFormData](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server-ui/actionformdata?view=minecraft-bedrock-stable)
- [Bedrock: Script API](https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/introduction?view=minecraft-bedrock-stable)
