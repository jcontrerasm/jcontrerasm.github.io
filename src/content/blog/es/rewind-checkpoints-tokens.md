---
title: "Rewind antes que \"revierte lo que hiciste\": checkpoints para no pagar tokens por deshacer"
description: "Por qué pedirle a un agente de IA que revierta sus cambios cuesta tokens y contexto, y cómo los checkpoints de Claude Code y GitHub Copilot permiten volver atrás sin ese gasto."
pubDate: 2026-12-08
lang: es
status: draft
tags: ["IA", "Optimización de tokens", "GitHub Copilot", "Claude Code", "DevSecOps"]
---

![Ilustración de un rewind: una línea de tiempo de checkpoints donde se vuelve del error al checkpoint anterior sin tokens, frente a un prompt de "revierte" que genera tokens nuevos](/images/blog/rewind-checkpoints-tokens/portada.png)

Todos lo hemos hecho. El agente propone un cambio, lo aplica en cinco archivos, ejecutamos las pruebas y algo no cuadra. Lo más natural es escribir en el chat: *"Revierte lo que hiciste"*. El agente obedece, lee de nuevo el contexto, abre los archivos, razona qué cambió y genera las ediciones inversas.

Funciona, pero tiene un costo que pocas veces miramos: **deshacer con un prompt es un turno más de trabajo para el modelo, y se cobra como tal**. Este tipo de gasto silencioso es justamente el que encarece cada cambio que llega a producción, con tokens que no aportan nada al resultado.

La buena noticia es que las herramientas actuales ya traen una alternativa que no consume tokens: el **rewind a un checkpoint**. En este artículo explico la diferencia, cómo usarlo en Claude Code y en GitHub Copilot, y qué límites hay que conocer.

## Qué pasa cuando le pides a la IA que revierta

Un modelo no tiene un botón de "deshacer". Para revertir, tiene que hacer lo mismo que hace para cualquier otra tarea:

1. **Leer todo el contexto de la conversación** (tokens de entrada), incluido el intento fallido: los diffs, las salidas de las herramientas y las pruebas que ejecutó.
2. **Volver a leer los archivos afectados** para saber en qué estado quedaron.
3. **Razonar y escribir las ediciones inversas** (tokens de salida, que suelen ser los más caros).

Y hay dos costos que no se ven en ese turno:

- **El error se queda en el historial.** El intento fallido y la reversión siguen dentro del contexto, así que cada turno posterior vuelve a enviarlos al modelo. Ese "peso muerto" se paga en todos los prompts que vienen después, y además acerca la sesión al límite de la ventana de contexto, donde la calidad de las respuestas suele empezar a degradarse.
- **La reversión puede no ser exacta.** El modelo reconstruye el estado anterior a partir de lo que recuerda. Si olvida un archivo nuevo, un import o una línea de depuración, toca otro turno para corregirlo.

## Qué pasa cuando haces rewind

Un checkpoint es una **instantánea local de los archivos** que la herramienta toma antes de procesar cada prompt. Hacer rewind es restaurar esa instantánea: es una operación del cliente, no una llamada al modelo. Por eso, **volver atrás no genera tokens**.

Además, la mayoría de las herramientas permiten restaurar también la conversación. Eso significa que el intento fallido sale del contexto y los turnos siguientes no cargan con él. El prompt original vuelve al cuadro de texto para que puedas ajustarlo y reenviarlo: solo pagas por el nuevo intento, ya corregido.

```mermaid
flowchart LR
    A[Checkpoint estable] --> B[Prompt con error]
    B --> C{¿Cómo vuelvo atrás?}
    C -->|"Revierte lo que hiciste"| D[Nuevo turno: lee contexto + archivos y escribe ediciones]
    D --> E[Más tokens y el error queda en el contexto]
    C -->|Rewind| F[Restaura archivos y conversación desde la instantánea]
    F --> G[0 tokens y contexto limpio]
```

## Un ejemplo con números

Los números de este ejemplo son ilustrativos, pero el orden de magnitud es el que se ve en sesiones reales con agentes.

Imagina una sesión que ya lleva **60 000 tokens** de contexto. El agente hace un cambio que no funciona y, entre lecturas de archivos, diffs y salidas de pruebas, ese intento agrega **15 000 tokens** más.

| | Pedir "revierte lo que hiciste" | Rewind al checkpoint |
| --- | --- | --- |
| Tokens de entrada del turno de reversión | ~75 000 + relectura de archivos | 0 |
| Tokens de salida del turno de reversión | Varios miles (ediciones inversas) | 0 |
| Contexto para los siguientes prompts | ~80 000 (incluye el error y la reversión) | ~60 000 |
| Costo extra en los próximos 10 prompts | ~200 000 tokens de entrada que no aportan nada | 0 |
| Riesgo de reversión incompleta | Sí | No, en los archivos que rastrea el checkpoint |

Un detalle adicional: muchos proveedores aplican **caché de prompts** sobre el prefijo de la conversación. Al hacer rewind y reenviar el prompt corregido, el prefijo hasta el checkpoint es el mismo, así que, si la caché no expiró, ese tramo se cobra a una tarifa reducida. Con el prompt de "revierte", en cambio, el contexto sigue creciendo.

## Cómo hacer rewind en las herramientas que usamos

### Claude Code

Claude Code crea un checkpoint con cada prompt que envías. Para volver atrás, ejecuta `/rewind` (o su alias `/undo`), o presiona `Esc` dos veces con el cuadro de texto vacío. El menú lista tus prompts: eliges el punto al que quieres volver, normalmente el prompt que introdujo el error.

![Terminal con Claude Code: las pruebas fallan, se ejecuta /rewind y el menú lista los prompts de la sesión con el prompt problemático seleccionado](/images/blog/rewind-checkpoints-tokens/rewind-menu.es.png)

Al elegir el prompt, Claude Code ofrece estas acciones:

![Menú de acciones del rewind en Claude Code con la opción Restore code and conversation seleccionada](/images/blog/rewind-checkpoints-tokens/rewind-opciones.es.png)

- **Restore code and conversation:** devuelve el código y la conversación a ese punto.
- **Restore conversation:** vuelve a ese mensaje pero mantiene el código actual.
- **Restore code:** revierte los archivos y mantiene la conversación.
- **Summarize from here / Summarize up to here:** comprime parte de la conversación en un resumen para liberar ventana de contexto.

Para optimizar tokens, la opción que más uso es **Restore code and conversation**: elimina el intento fallido de los archivos y del contexto en un solo paso. El prompt original vuelve al cuadro de texto para que lo ajustes antes de reenviarlo:

![Terminal con Claude Code después del rewind: la conversación termina en el prompt anterior y el prompt problemático vuelve al cuadro de texto para editarlo](/images/blog/rewind-checkpoints-tokens/rewind-resultado.es.png)

Las opciones de resumen son útiles cuando la sesión es larga y no quieres perder el hilo, pero necesitas recuperar espacio.

Los checkpoints se guardan con la sesión, así que puedes hacer rewind incluso después de retomarla.

### GitHub Copilot en VS Code

En VS Code los checkpoints están activos por defecto (se controlan con `chat.checkpoints.enabled`). Antes de procesar cada solicitud, VS Code toma una instantánea de los archivos afectados. Para volver atrás:

1. Ubica la solicitud anterior en la conversación.
2. Pasa el cursor sobre ella y selecciona **Restore Checkpoint**.
3. Confirma.

![VS Code con el editor y el panel de chat de GitHub Copilot: sobre una solicitud anterior aparece el botón Restore Checkpoint](/images/blog/rewind-checkpoints-tokens/copilot-vscode.es.png)

VS Code restaura los archivos y elimina del historial las solicitudes posteriores. También puedes **editar una solicitud anterior** (`chat.editRequests`): VS Code revierte los cambios de esa solicitud y de las siguientes, y envía la versión corregida al modelo.

Esto es especialmente útil con [Copilot Fusion](/es/blog/copilot-fusion/): en modo agente, si el modelo económico de Cascade ya editó archivos y luego se escala a un modelo más potente, esos cambios no se revierten solos. Restaurar el checkpoint deja el código como estaba antes de la solicitud.

### GitHub Copilot CLI

En Copilot CLI el atajo es el mismo que en Claude Code: `Esc` dos veces con el cuadro de texto vacío, o los comandos `/undo` o `/rewind`. El selector lista tus prompts recientes con el tiempo que pasó desde cada uno:

![Terminal con GitHub Copilot CLI: las pruebas fallan, se ejecuta /rewind y el selector lista los prompts de la sesión con el prompt problemático seleccionado](/images/blog/rewind-checkpoints-tokens/copilot-cli-rewind.es.png)

Eliges el punto al que quieres volver y decides entre **Conversation only** o **Conversation + files**. Antes de restaurar archivos, muestra una vista previa por archivo:

![Terminal con GitHub Copilot CLI: opción Conversation + files seleccionada y lista de archivos que se van a restaurar](/images/blog/rewind-checkpoints-tokens/copilot-cli-archivos.es.png)

No necesita que el directorio sea un repositorio de Git.

## Lo que el rewind no cubre

Los checkpoints son una red de seguridad para la sesión, no un reemplazo del control de versiones. Antes de depender de ellos, conviene conocer sus límites:

- **Comandos de terminal y efectos externos.** VS Code no revierte comandos de terminal ya ejecutados, solicitudes de red, despliegues ni cambios en servicios externos. En Claude Code, un archivo que solo modificó un comando de Bash no queda rastreado. Si el agente ejecutó una migración o un `npm install`, el rewind no lo deshace.
- **Subagentes.** En Claude Code, las ediciones de la mayoría de los subagentes no quedan capturadas en los checkpoints de tu sesión.
- **Cambios tuyos o de otra sesión.** En Claude Code, restaurar código puede descartar cambios que hiciste a mano en un archivo que el agente ya había editado. Copilot CLI, en cambio, omite los archivos cuyo contenido ya no coincide con lo último que escribió.
- **No siempre se puede deshacer el rewind.** En Copilot CLI, la documentación es explícita: *"Rewinding cannot be undone"*. El historial posterior se elimina.
- **Retención y tamaño.** Claude Code conserva las instantáneas de los 100 checkpoints más recientes de una sesión y las borra alrededor de 30 días después. Copilot CLI no captura archivos de más de 10 MB ni turnos que cambian más de 500 archivos.

Por eso, la práctica que recomiendo es simple: **commit antes de pedirle al agente una tarea grande, rewind para los errores dentro de la sesión y Git para todo lo demás**.

## Cómo llevarlo a los equipos

Desde el rol de arquitecto DevSecOps, esto no es solo un truco de productividad: es una práctica que impacta el costo y la calidad, y como tal se puede fomentar y medir.

1. **Incluirlo en la guía de uso de IA del equipo.** Una regla corta funciona: *"Si el agente se equivocó, no le pidas que lo arregle hacia atrás; haz rewind y mejora el prompt"*.
2. **Verificar la configuración base.** Confirmar que `chat.checkpoints.enabled` y `chat.editRequests` estén activos en VS Code y que las versiones de los clientes soporten rewind.
3. **Medir tokens por cambio entregado, no por prompt.** Si la herramienta expone telemetría de consumo, comparar el promedio de tokens por PR antes y después de promover el rewind.
4. **Observar los prompts de "deshacer".** Una alta proporción de prompts como *"revierte"*, *"deshaz"* o *"vuelve a como estaba"* es una señal de que el equipo no está usando los checkpoints.
5. **Acompañarlo de higiene de contexto.** Iniciar sesiones nuevas por tarea y resumir las largas reduce el mismo tipo de desperdicio.

## Conclusiones

Pedirle a la IA que revierta sus propios cambios parece gratis, pero no lo es: es un turno completo de lectura, razonamiento y escritura, deja el error dentro del contexto y se sigue pagando en cada prompt posterior. El rewind a un checkpoint resuelve lo mismo con una operación local que **no consume tokens** y además deja la conversación limpia para el siguiente intento.

La optimización de tokens no siempre pasa por elegir un modelo más barato. Muchas veces está en los hábitos: saber cuándo dejar de conversar con el agente y simplemente volver atrás. Para quienes lideramos la IA en el SDLC, convertir ese hábito en práctica de equipo, y medirlo, es una de las formas más simples de bajar el costo por cambio entregado sin sacrificar calidad.

Muchas gracias por el tiempo y espero que este artículo haya sido de ayuda.

**Fuentes:** [checkpoints en Claude Code](https://code.claude.com/docs/en/checkpointing), [checkpoints en VS Code](https://code.visualstudio.com/docs/chat/chat-checkpoints), [rollback en GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/roll-back-changes).
