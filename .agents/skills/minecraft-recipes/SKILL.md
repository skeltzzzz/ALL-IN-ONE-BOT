---
name: minecraft-recipes
description: Crie receitas de crafting para plugins Paper e packs Java ou Bedrock com versões compatíveis.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:4a1cd5eec2f4c227f0c8ad17c239b71bc70aa327ca7fc704737f14300ebf61a6 -->

# Receitas e crafting

## Como e quando usar

- **Quando usar:** Quer registrar ou definir receitas de crafting para a plataforma alvo.
- **Quando não usar como principal:** Quer apenas uma textura de item sem receita; prefira [minecraft-texture-design](../minecraft-texture-design/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie uma receita Paper para a versão do servidor usando chave própria.” Se o agente aceitar invocação explícita, use `$minecraft-recipes`.


<!-- /coderabbit-ai-generated:v1 -->

- Identifique edição, versão, tipo de receita e quais ingredientes são aceitos. Paper, datapacks Java e receitas Bedrock usam mecanismos e formatos distintos; confira nomes e schemas da versão alvo.
- Use chave própria para registro e atualizações e defina desativação, conflito e migração. Quando um ingrediente for item personalizado, material sozinho não prova identidade: valide metadados e ação de crafting conforme os eventos e API aplicáveis.
- Teste forma espelhada ou deslocada quando aplicável, quantidades, crafting em massa, inventário cheio, recarga e interação com outros plugins.

## Exemplo: Paper 1.21.8

Registra uma receita ilustrativa de quatro tochas usando carvão, ouro e graveto; invoque durante a inicialização e trate `false` como falha de registro. A receita não registra itens personalizados.

```java
import org.bukkit.Bukkit;
import org.bukkit.Material;
import org.bukkit.NamespacedKey;
import org.bukkit.inventory.ItemStack;
import org.bukkit.inventory.ShapedRecipe;
import org.bukkit.plugin.java.JavaPlugin;

public final class ReceitaExemplo {
    public static boolean registrar(JavaPlugin plugin) {
        NamespacedKey chave = new NamespacedKey(plugin, "tochas_ouradas");
        ShapedRecipe receita = new ShapedRecipe(chave, new ItemStack(Material.TORCH, 4));
        receita.shape(" C ", " G ", " S ");
        receita.setIngredient('C', Material.COAL);
        receita.setIngredient('G', Material.GOLD_INGOT);
        receita.setIngredient('S', Material.STICK);
        return Bukkit.addRecipe(receita);
    }
}
```

## Fontes

- [Paper: receitas](https://docs.papermc.io/paper/dev/recipes/)
- [Bedrock: introdução a receitas](https://learn.microsoft.com/en-us/minecraft/creator/documents/recipeintroduction?view=minecraft-bedrock-stable)
