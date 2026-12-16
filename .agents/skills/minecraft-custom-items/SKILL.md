---
name: minecraft-custom-items
description: Implemente itens e habilidades personalizadas para plugins Paper, identificando itens com dados persistentes.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:147fa1188a47d6063b32edac54a481a8b09b3d10310683962862cd9582f7cac2 -->

# Itens personalizados em plugins Paper

## Como e quando usar

- **Quando usar:** Quer identificar e programar comportamento de itens em plugin Paper.
- **Quando não usar como principal:** O objetivo é somente desenhar a imagem de um item; prefira [minecraft-texture-design](../minecraft-texture-design/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie uma chave de portal Paper identificada por dados persistentes.” Se o agente aceitar invocação explícita, use `$minecraft-custom-items`.


<!-- /coderabbit-ai-generated:v1 -->

- Confirme a versão de Minecraft e Paper e o projeto de resource pack. Separe identidade e comportamento do item de sua aparência: nome, lore ou material isolados podem coincidir com outros itens.
- Identifique o item com uma chave PDC sob o namespace do plugin, verificando também o tipo e valor. Dados persistentes não são autenticação: valide permissão, contexto, posse e cooldown no servidor, inclusive quando outro plugin altera ou copia itens.
- Defina quando consumir o item e a habilidade, o que acontece se o evento for cancelado e como tratar mão principal/secundária, troca de slot, inventário cheio, morte e desconexão. Evite executar a mesma ação duas vezes por interações distintas.
- Para textura/modelo, determine a versão e a forma de associação suportada pelo cliente; não considere o identificador PDC uma textura. Combine com `minecraft-texture-design` e `minecraft-resource-packs`.

## Exemplo: Paper 1.21.8, marcador em ItemMeta

```java
import org.bukkit.Material;
import org.bukkit.NamespacedKey;
import org.bukkit.inventory.ItemStack;
import org.bukkit.inventory.meta.ItemMeta;
import org.bukkit.persistence.PersistentDataType;
import org.bukkit.plugin.Plugin;

public final class ChavePortal {
    private final NamespacedKey chave;

    public ChavePortal(Plugin plugin) {
        chave = new NamespacedKey(plugin, "chave_portal");
    }

    public ItemStack criar() {
        ItemStack item = new ItemStack(Material.TRIPWIRE_HOOK);
        ItemMeta meta = item.getItemMeta();
        meta.getPersistentDataContainer().set(chave, PersistentDataType.BYTE, (byte) 1);
        item.setItemMeta(meta);
        return item;
    }

    public boolean reconhece(ItemStack item) {
        if (item == null || !item.hasItemMeta()) return false;
        Byte valor = item.getItemMeta().getPersistentDataContainer().get(chave, PersistentDataType.BYTE);
        return Byte.valueOf((byte) 1).equals(valor);
    }
}
```

Este marcador identifica a espécie do item, não sua unicidade. Para uso único ou economia, armazene uma identidade por instância e valide seu estado de consumo de forma persistente.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:c8a8a3a8b55cb9e224af66ae41279251a084dfaeac6f15b53c45ddca9f9437e7 -->

## Crafting e integridade

Para [receitas](../minecraft-recipes/SKILL.md), [blocos personalizados](../minecraft-custom-blocks/SKILL.md) e [integridade de inventários](../minecraft-inventory-safety/SKILL.md), consulte os guias especializados.

## Fontes

<!-- /coderabbit-ai-generated:v1 -->

- [Paper: dados persistentes](https://docs.papermc.io/paper/dev/pdc/)
- [Paper: eventos](https://docs.papermc.io/paper/dev/event-listeners/)
