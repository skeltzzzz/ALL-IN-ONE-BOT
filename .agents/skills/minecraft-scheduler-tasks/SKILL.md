---
name: minecraft-scheduler-tasks
description: Implemente tarefas agendadas, timers e trabalho assíncrono em plugins Paper ou Folia.
---
<!-- coderabbit-ai-generated:v1 -->


<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:e1f7fd035ca3ba21fbbd6285f875a392f61d88ae1125b0ded95ad244ebd1c257 -->

# Tarefas e temporizadores

## Como e quando usar

- **Quando usar:** Quer agendar tarefas ou separar I/O de operações de jogo.
- **Quando não usar como principal:** O problema é apenas registrar um listener de evento; prefira [minecraft-event-api](../minecraft-event-api/SKILL.md).
- **Como usar:** peça, por exemplo: “Crie uma contagem no Paper e cancele-a no desligamento.” Se o agente aceitar invocação explícita, use `$minecraft-scheduler-tasks`.


<!-- /coderabbit-ai-generated:v1 -->

- Defina dono, início, intervalo, cancelamento, unidade de tempo e comportamento no desligamento. Em agendamento por ticks, 20 ticks correspondem a um segundo apenas à taxa de 20 TPS; não use ticks como relógio de calendário sem justificar.
- No Paper tradicional, mantenha operações Bukkit que exigem thread principal no agendador apropriado; use execução assíncrona para I/O e retorne antes de acessar estado de jogo. Não acesse entidades ou mundo assincronamente apenas porque a tarefa é mais rápida.
- No Folia, escolha o agendador de entidade, região, global ou assíncrono conforme a propriedade do estado. A declaração de compatibilidade não prova que o código é seguro; teste transferência e entidade removida.

## Exemplo: Paper 1.21.8, não Folia

O método retorna a tarefa para que o chamador também possa cancelá-la no desligamento:

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:4829d2353ddb0db4caf593187429469e90cc7e606ef31ca91e4440de3446f0e8 -->

```java
import net.kyori.adventure.text.Component;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;
import org.bukkit.scheduler.BukkitRunnable;
import org.bukkit.scheduler.BukkitTask;

public final class Contagem {
    public static BukkitTask iniciar(JavaPlugin plugin) {
        return new BukkitRunnable() {
            private int restante = 3;
            @Override public void run() {
                if (restante == 0) { cancel(); return; }
                Bukkit.broadcast(Component.text("Começa em " + restante));
                restante--;
            }
        }.runTaskTimer(plugin, 1L, 20L);
    }
}
```

<!-- /coderabbit-ai-generated:v1 -->

Teste cancelamento antes do fim, plugin desabilitado e TPS abaixo do esperado.

## Fontes

- [Paper: scheduler](https://docs.papermc.io/paper/dev/scheduler/)
- [Paper: schedulers no Folia](https://docs.papermc.io/paper/dev/folia-support/)
