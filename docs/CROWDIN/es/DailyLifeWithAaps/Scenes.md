(scenes)=
# Escenas (ajustes de situación)

Una **escena** es un ajuste guardado con nombre que aplica un **conjunto de acciones a la vez**. Por ejemplo, un ajuste *Dormir*, *Ejercicio* o *Día de enfermedad* que cambia tu perfil, pone un objetivo temporal, activa o desactiva SMB y añade una nota del portal de cuidados con un solo toque, si quieres durante un tiempo fijo.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Qué es una escena

En lugar de cambiar varias cosas a mano cada vez que se repite una situación, las configuras una vez como escena y la activas con un toque. Una escena puede agrupar cualquiera de estas acciones:

- **Cambio de perfil** — cambia el perfil y/o lo ajusta por porcentaje (p. ej., 70 %).
- **Objetivo temporal** — pone un objetivo temporal (p. ej., *Actividad*, *Comiendo Pronto* o un valor propio).
- **SMB activado/desactivado**: activa o desactiva los supermicrobolos mientras la escena está activa. La escena no cambia tu ajuste **Habilitar SMB**: mientras está en marcha, la escena decide, y el ajuste vuelve a aplicarse cuando la escena finaliza.
- **Modo del lazo** — cambia el modo de funcionamiento (p. ej., a un modo más prudente).
- **Nota del portal de cuidados** — registra un evento (p. ej., *Ejercicio*, *Enfermedad*) para que se vea en el gráfico y en Nightscout.

Una escena también tiene una **duración** — un tiempo fijo (minutos/horas/días) o *Indefinido (finalización manual)* — y una **acción final** que se ejecuta cuando termina: o bien una **notificación**, o bien puede **encadenar** otra escena (por ejemplo, *Día de enfermedad → Ejercicio*).

---

## Administrar escenas

Abre **Administrar → Escenas** para ver, crear, editar, activar/desactivar y reordenar tus escenas.

![La pantalla de administración de Escenas](../images/v4/Scenes/scenes_list.png)

Cada tarjeta de escena muestra:

- una **casilla** para activar/desactivar la escena,
- un **icono** y un **nombre**,
- un resumen — *«N acciones, duración»* — y la **→ escena encadenada**, si encadena otra,
- y tres botones: **▶ activar**, **✏️ editar**, **🗑️ borrar**.

Toca el botón **+** para crear una nueva escena.

---

## Crear o editar una escena

### Empezar desde una plantilla

Para **crear** una escena, toca el botón **+** en la pantalla Escenas. El primer paso es **Empezar desde plantilla**: elige una escena preparada para una situación común — *Ejercicio*, *Día de enfermedad*, *Día de enfermedad — Vómitos*, *Dormir*, *Noche tras ejercicio*, *Antes de comer*, *Alcohol*, *Conducción*, *Baño | Ducha*, *Fase lútea*, *Clima cálido*, *Procedimiento médico* — o empieza desde una escena *Vacío | En blanco*. Cada plantilla **rellena las acciones recomendadas** y puedes ajustarlo todo en los pasos siguientes. Por ejemplo, la plantilla *Dormir* dura 8 horas y pone un objetivo temporal: selecciona tu preajuste de objetivo temporal *Personalizado* si tienes uno; si no, eliges un preajuste en el paso *Objetivo temporal*.

![«Empezar desde plantilla» — elige un punto de partida](../images/v4/Scenes/templates_picker.png)

Después de elegir una plantilla, se explica su propósito — *cuándo* y *por qué* usarla — antes de continuar:

![La explicación de una plantilla](../images/v4/Scenes/template_explanation.png)

### Recorre las acciones paso a paso

El resto del editor es un asistente corto **paso a paso**. Cada paso es un tipo de acción con un interruptor *«Incluir … en la escena»*. Actívalo solo para las acciones que quieres que haga esta escena y deja el resto desactivado.

![El editor de escenas — el paso Cambio de perfil](../images/v4/Scenes/scene_editor.png)

Avanza por los pasos con **Siguiente**/**Atrás**: *Cambio de perfil*, *Objetivo temporal*, *SMB*, *Modo del lazo*, *Nota del portal de cuidados*, después la **duración**, la **acción final** (notificar o encadenar otra escena) y por último el **nombre y el icono** de la escena. Guarda cuando termines. (Para **editar** una escena existente, toca su botón **✏️** — entras directamente en estos pasos.)

Cada paso empieza con una breve explicación de lo que hace la acción. Los pasos se ven así, aquí con la plantilla *Ejercicio*:

**Objetivo temporal**: introduce el valor del objetivo. Los botones **Cargar objetivo desde** de debajo copian el objetivo de uno de tus preajustes de objetivo temporal. La escena conserva su propio valor: si cambias el preajuste más tarde, la escena no cambia.

![El paso Objetivo temporal](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — activa o desactiva SMB mientras la escena está activa:

![El paso SMB](../images/v4/Scenes/scene_editor_step4.png)

**Modo de funcionamiento** — si quieres, cambia el modo del lazo:

![El paso Modo de funcionamiento](../images/v4/Scenes/scene_editor_step5.png)

**Portal de cuidados** — el tipo de evento y la nota que se registran:

![El paso Portal de cuidados](../images/v4/Scenes/scene_editor_step6.png)

**Duración** — cuánto tiempo sigue activa la escena; 0 significa hasta que la finalices tú:

![El paso Duración](../images/v4/Scenes/scene_editor_step7.png)

**Escena de seguimiento** — si quieres, la escena que empieza cuando termina esta:

![El paso Escena de seguimiento](../images/v4/Scenes/scene_editor_followup.png)

**Escena** — el nombre y el icono. Pulsa **Finalizar** para guardar:

![El paso de nombre e icono](../images/v4/Scenes/scene_editor_step9.png)

---

## Activar una escena

Activa una escena desde la lista **Escenas** (el botón **▶**) o desde la entrada **Escenas** de la navegación inferior. En el panel **Escenas** de la navegación inferior, cada escena muestra el mismo resumen que en la lista de Escenas, y el **lápiz** de la parte superior del panel abre **Administrar → Escenas** para crear o editar tus escenas.

![El panel Escenas de la navegación inferior](../images/v4/Scenes/scenes_sheet.png)

Si la [protección de bolo](#Preferences-protection) está activada, **AAPS** la pide antes de que una escena empiece o termine. Para cambiar una escena hace falta, en su lugar, la [protección de ajustes](#Preferences-settings-protection).

Antes de aplicar nada, recibes una **confirmación** con la lista exacta de lo que hará la escena, para que puedas revisarlo:

![Confirmación de la activación de una escena, con la lista de las acciones agrupadas](../images/v4/Scenes/scene_confirmation.png)

Si la escena encadena otra, la confirmación termina con **→** y el nombre de esa escena de seguimiento, igual que se muestra en la lista de Escenas.

Cuando inicias la escena desde la entrada **Escenas** de la navegación inferior, la confirmación es un diálogo más sencillo con la misma lista de acciones. Pulsa **OK** para activar:

![Confirmación de la escena al iniciarla desde la navegación inferior](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Después de confirmar, se aplican las acciones y la **escena activa** se muestra en la parte superior de la pantalla principal con un botón **Finalizar escena**. Si la escena encadena otra, el banner también muestra el nombre de esa escena de seguimiento:

![El banner de escena activa en la pantalla principal, con el botón Finalizar escena](../images/v4/Scenes/scene_active_banner.png)

Las acciones de la escena siguen en efecto hasta que:

- termina su **duración** (se ejecuta la **acción final** — una notificación, o encadena la siguiente escena), o
- tocas **Finalizar escena** para terminarla a mano. Si la escena encadena otra, tienes dos opciones: **Saltar a** la escena de seguimiento (la escena activa termina y la de seguimiento empieza ahora), o **Finalizar escena** (la escena activa termina y la de seguimiento no empieza).

Una escena sin seguimiento solo te pide confirmar:

![Diálogo Finalizar escena](../images/v4/Scenes/scene_end_dialog.png)

Finalizar una escena **deshace** los cambios que hizo (por ejemplo, el cambio de perfil y el objetivo temporal que inició). El diálogo **Finalizar escena** muestra lo que se va a deshacer, por ejemplo *Cancelar objetivo temporal*, *Revertir cambio de perfil*, *Volver a habilitar SMB* o *Cancelar anulación de modo de funcionamiento*. Las entradas del portal de cuidados hechas por la escena se quedan: el diálogo dice entonces *No se revertirán las entradas del portal de cuidados*. La confirmación pregunta *¿Finalizar escena "..." y revertir cambios?* y muestra lo que se va a deshacer, una línea por cambio: por ejemplo *Cancelar objetivo temporal*, *Revertir cambio de perfil*, *Volver a habilitar SMB* o *Cancelar anulación de modo de funcionamiento*. Las notas del portal de cuidados se quedan: la lista termina entonces con *No se revertirán las entradas del portal de cuidados*. Ves la misma confirmación tanto si finalizas la escena desde el banner de la pantalla principal como desde la pantalla Escenas.

Mientras una escena está activa, el panel **Escenas** de la navegación inferior sigue disponible para iniciar otra escena:

![El panel Escenas mientras una escena está activa](../images/v4/Scenes/scenes_sheet_active.png)

Cuando la duración termina por sí sola, los cambios se deshacen enseguida y el banner cambia a **Escena finalizada** con un botón **Descartar**. Descartar solo quita el banner de la pantalla — la escena ya ha terminado, así que las reglas de automatización y una escena encadenada continúan sin esperar.

(scenes-change-running)=
### Cambiar la escena en marcha

No tienes que finalizar una escena para ajustarla. Mientras una escena está en marcha, una tarjeta en la parte superior del panel **Escenas** muestra lo que hace ahora: el **porcentaje de perfil**, el **objetivo**, los **SMB** y la hora de **fin**. Para abrir el panel, toca **Escenas** en la navegación inferior o toca el banner de la escena en la pantalla principal.

- Cambia un valor con **−** y **+**. El porcentaje de perfil cambia en pasos de 5. Un valor cambiado se muestra en el color de acento.
- Toca **Aplicar**. Igual que al iniciar una escena, recibes una confirmación que muestra el cambio antes de que se aplique nada.
- **Finalizar** finaliza la escena.

Un valor que la escena no define muestra lo que se aplica ahora. Si lo cambias, pasa a formar parte de la escena y finaliza con ella. Una escena sin fin muestra *Hasta que usted la finalice*: su fin no se puede mover. Cambiar el fin no envía nada nuevo a la bomba; una escena de seguimiento se mueve con el nuevo fin.

(scenes-ongoing)=
### La escena En curso

Cuando no hay ninguna escena en marcha, la tarjeta de la parte superior del panel **Escenas** se llama **En curso** (*Cambie el porcentaje de perfil, el objetivo o SMB temporalmente*). Tócala para abrirla, pon los valores que quieras y la hora de fin, y después toca **Iniciar**. Esto inicia una escena hecha solo con estos valores:

- No se guarda en tu lista de escenas.
- Siempre tiene un fin. La tarjeta propone una hora a partir de ahora; mueve el fin según lo necesites.
- Cuando está en marcha, se comporta como cualquier otra escena: puedes cambiarla o finalizarla desde la misma tarjeta.

Gracias a la escena En curso, el botón **Escenas** de la navegación inferior está ahí aunque no hayas creado ninguna escena.

(scenes-locks)=
### Lo que no puedes cambiar mientras una escena está en marcha

El objetivo temporal y el perfil son de la escena en marcha, para que su fin pueda deshacer lo que ha definido. Mientras una escena está en marcha:

- Un **cambio de perfil** o un **objetivo temporal** por separado se rechaza, con el mensaje *La escena "…" está en ejecución. Cámbiela en la escena o finalice primero la escena*. Es igual desde el teléfono, **AAPSClient**, los comandos SMS y el reloj. En su lugar, cambia el valor en la escena (ver más arriba) o finaliza la escena.
- En la pantalla principal, un toque en el perfil o en el objetivo abre el panel **Escenas** en lugar de la pantalla Perfil u Objetivo temporal.
- Un objetivo temporal **Hipo** siempre está permitido, y también finalizarlo. Mientras hay un objetivo temporal Hipo en marcha, el objetivo de la pantalla principal abre la pantalla Objetivo temporal como siempre.
- Un bolo con un objetivo temporal *Comiendo Pronto* se administra igualmente. Solo se omite el objetivo temporal, y la confirmación dice *Objetivo temporal no establecido: la escena "…" está en ejecución*.
- [Autotune](../AdvancedOptions/Autotune.md) conserva su perfil ajustado, pero espera con el cambio de perfil hasta que la escena ha finalizado.
- El **modo de funcionamiento** y el ajuste **Habilitar SMB** no están bloqueados. Debajo de **Habilitar SMB**, una nota te dice cuándo una escena decide los SMB, por ejemplo *La escena Sport desactiva SMB. Esta configuración vuelve a aplicarse cuando finaliza la escena*. Cuando una escena desactiva los SMB, el resultado del lazo dice *SMB desactivado por la escena …*. Una escena también puede activar los SMB, pero tus objetivos, tu bomba, el modo de funcionamiento y el IOB máximo aún pueden impedir los SMB.

---

## Iniciar escenas desde Automatización

No hace falta iniciar una escena a mano — la **Automatización** puede ejecutarla por ti. Cuando añades una acción a una regla de automatización (**Administrar → Automatización**), el selector de acciones tiene una categoría **Escenas**:

- **Ejecutar escena** — activa una escena cuando se cumplen los disparadores de la regla (por ejemplo, a una hora fija, al llegar a un lugar o cuando la glucosa cruza un umbral).
- **Detener escena**: finaliza una escena antes de que se acabe su duración, por ejemplo cuando te vas de un lugar. Solo finaliza la escena seleccionada si esa escena es la que está en marcha ahora, y no inicia la escena de seguimiento.
- **Activar escena** / **Desactivar escena** — hace que una escena esté disponible (o no disponible) sin activarla.

![Las acciones «Escenas» en el selector de acciones de Automatización](../images/v4/Scenes/automation_scene_action.png)

La automatización también puede **reaccionar a** una escena: la lista de disparadores incluye un disparador **Escena**, así que una regla puede ejecutarse solo mientras una escena concreta está activa. Junto con la **acción final** de una escena (deshacer, notificar o encadenar otra escena), esto permite que las escenas empiecen, continúen y terminen de forma automática.

Mientras una escena está en marcha, las acciones de Automatización que inician o detienen un objetivo temporal, cambian el perfil o cambian el porcentaje de perfil no se ejecutan, porque estos valores son de la escena. Para que una sola regla pase de una escena a la siguiente, o ponga un objetivo temporal después de una escena, pon **Detener escena** en primer lugar en la lista de acciones de la regla: consulta [el orden de las acciones](#Automations-order-of-actions).

---

## Escenas con máster/cliente y un reloj

La **escena activa en este momento se sincroniza** entre todos tus dispositivos emparejados — actívala en un teléfono y los demás también la muestran.

Un **cliente** emparejado (**AAPSClient**) también puede activar, cambiar o finalizar una escena, e iniciar la escena En curso: la petición se envía al **máster**, que crea la confirmación y la aplica sobre su propio estado. Esto necesita el [rol](#client-master-control-roles) *Cuidador* o superior, y la misma versión de **AAPS** en los dos teléfonos. Consulta [Control máster ↔ cliente](../RemoteFeatures/ClientMasterControl.md) para saber cómo funciona.

(scenes-from-watch)=
### Desde un reloj Wear OS

Las escenas están disponibles en un **reloj Wear OS** como **mosaico Escena**. Desliza hasta el mosaico **Escena** en el carrusel de mosaicos del reloj (si aún no está, añádelo primero desde la lista de mosaicos del carrusel) y toca la escena que quieres iniciar:

![El mosaico Escena en un reloj Wear OS](../images/v4/Scenes/scene_watch_tile.png)

El mosaico tiene cuatro espacios. Por defecto, cada espacio se llena **automáticamente** con la siguiente de tus escenas activadas, en el mismo orden que en el teléfono. Para elegir tú, **mantén pulsado el mosaico** y abre sus ajustes: para cada uno de los cuatro espacios puedes dejar **Automático**, fijar una **escena concreta** o elegir **Ninguna** para dejar el espacio vacío. Un espacio fijado a una escena que después se ha borrado o desactivado muestra **No disponible** — elige otra escena para él.

Después, el reloj muestra una confirmación — toca **✓** para activar, o desliza hacia atrás para cancelar:

![Confirmar una escena en el reloj](../images/v4/Scenes/scene_watch_confirm.png)

Igual que en un cliente, el **máster crea la confirmación y ejecuta la escena**; el reloj solo pasa la petición (a través del teléfono cliente, si el reloj está emparejado con un cliente).

Mientras una escena está en marcha — o su banner **Escena finalizada** aún se muestra en el teléfono — el mosaico muestra un botón **Fin** con el nombre de la escena debajo. Tócalo para finalizar la escena activa, o para quitar el banner que queda, desde tu muñeca.

Si la escena en marcha encadena otra, el mosaico también muestra un botón **Omitir** con el nombre de la escena de seguimiento debajo. Son las mismas dos opciones que en el teléfono:

- **Fin** — la escena activa termina. La confirmación te dice que la escena de seguimiento no empezará.
- **Omitir** — la escena activa termina y la escena de seguimiento empieza ahora. La confirmación muestra el nombre de las dos escenas.

La [pantalla Estado del lazo](#WearOsSmartwatch-loop-status) del reloj también muestra la escena activa, el tiempo que le queda y su escena de seguimiento.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
