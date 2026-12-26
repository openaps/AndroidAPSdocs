# Pantallas de AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## La pantalla principal

![Pantalla principal](../images/main/Home_Homescreen.png)

Esta es la primera pantalla que verás al abrir **AAPS**, y contiene la mayor parte de la información que necesitarás cada día.

### Sección A - Barra superior

* El **menú** (☰) de la izquierda abre el panel de navegación con **Historial de tratamientos**, **Explorador de historial**, **Estadísticas**, **Ayudante de perfil**, **Mantenimiento**, **Asistente de configuración**, **Configuración** y más.
* La **barra de búsqueda** encuentra ajustes, diálogos y documentación: solo empieza a escribir (consulta [Búsqueda global](../DailyLifeWithAaps/GlobalSearch.md)).
* El icono de **Ajustes** (engranaje) de la derecha abre todos los [ajustes](../SettingUpAaps/Preferences.md).

The top bar shows when **AAPS** starts, then hides to leave more room for your BG and the graphs:

* **Desliza hacia abajo** en la parte superior de la pantalla para mostrarla de nuevo y **hacia arriba** para ocultarla. Se queda visible mientras hay una búsqueda abierta.
* While it is hidden, a small **menu** button (☰) stays on the left of the profile pill, and a small **settings** button (gear) on its right. Tap the menu button to open the menu: the top bar comes back behind the menu, so search is there when you close it.
* El menú solo se abre con el botón de menú. Deslizar desde el borde izquierdo de la pantalla no lo abre, así que puedes arrastrar el gráfico hacia atrás en el tiempo sin abrir el menú por error.

On a phone held upright, your BG, the values beside it, the [AAPSClient](../RemoteFeatures/AapsClient.md) status card and the [status lights](#aaps-screens-status-lights) stay at the top of the screen. Solo los gráficos se desplazan por debajo.

In landscape or in a small window (split screen), the top bar also hides by itself after a while. Pull down at the top of a column to show it again.

(aaps-screens-profile--target)=

### Sección B - Bloque de estado

The status block is the top of the main screen:

* The **profile pill** at the top shows the [running mode](#AapsScreens-loop-status) and your [current profile](#aaps-screens-current-profile).
* The **BG circle** shows your latest BG, with the running mode drawn around its left side.
* Beside BG, **IOB** and **COB** are shown as big numbers.
* Under them, smaller chips show what the loop does with [insulin now](#aaps-screens-iob-cob-basal-sens), the [target](#aaps-screens-target) and the [sensitivity](#aaps-screens-iob-cob-basal-sens).

On a narrow screen or with a large system font, IOB, COB and the chips move under the BG circle. The chips always keep their whole text: when they do not fit beside BG, they go to the row under it.

#### Glucosa en sangre actual

La última lectura de glucosa de tu MCG se muestra en el círculo grande de la izquierda, junto con la diferencia con la lectura anterior (delta) y la antigüedad de la lectura. When the reading is too old, the BG value is struck through.

The ring around the value shows the trend: it rises to a point in the direction BG is moving. A fast rise or fall (double or triple arrow) is drawn as two lines.

Cuando llega una lectura nueva, un anillo gris fino dentro del anillo de glucosa crece en el sentido de las agujas del reloj desde arriba mientras **AAPS** calcula. Cuando está completo, la IOB, los COB y las predicciones están al día con esta lectura.

El color del valor de glucosa indica su estado respecto al [rango](#Preferences-range-for-visualization) definido.

* Verde = En rango
* Rojo = Por debajo del rango
* Amarillo = Por encima del rango

![Círculo de glucosa en rango, verde](../images/main/Home_Delta.png) ![Círculo de glucosa por encima del rango, amarillo](../images/main/Home_Delta_high.png) ![Círculo de glucosa por debajo del rango, rojo](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### Estado del lazo

![Estado del lazo](../images/main/main_loop_status.png)

The running mode of the loop is shown in two places:

* **Around the BG circle**: an arrow of dashes runs up the left side of the circle, in the color of the mode. When the loop does not run (suspended, disconnected or disabled), a pause mark replaces the head of the arrow. While **AAPS** calculates after a new reading, a light moves along the arrow.
* **At the start of the profile pill**: in [closed loop](#KeyAapsFeatures-ClosedLoop) the pill shows nothing more than your profile, because the BG circle already shows the loop. In any other mode you see the name of the mode, its remaining time if it has one, and a [scene](../DailyLifeWithAaps/Scenes.md) badge if a scene started it. A suspended loop or a disconnected pump is shown on a colored background.

The colors of the running modes:

1. Green = [closed loop](#KeyAapsFeatures-ClosedLoop), loop running
2. Purple = [low glucose suspend (LGS)](#KeyAapsFeatures-LGS)
3. Blue = [open loop](#KeyAapsFeatures-OpenLoop)
4. Red = loop disabled (not working permanently)
5. Red, with a pause mark = loop suspended (temporarily paused but basal insulin will be given) - remaining time is shown in the pill
6. Grey, with a pause mark = pump disconnected (temporarily no insulin dosage at all) - remaining time is shown in the pill

In closed loop, a small triangle at the lower end of the arrow around the BG circle shows the state of [SMB](#Open-APS-features-super-micro-bolus-smb). It is the same triangle as the SMBs in the graph:

* **filled** triangle: SMB is on and can be given now
* **outlined** triangle: SMB is on in your settings, but something does not allow it now (for example an objective not reached yet, or a pump that cannot give SMBs)
* **no** triangle: SMB is off

Tap the **BG circle**, or the running mode at the start of the pill, to open the Loop dialog. El contenido del diálogo depende del estado actual:

* Mientras el lazo está **funcionando** (cerrado, abierto o LGS), puedes cambiar el modo de funcionamiento (Lazo cerrado, Suspensión por glucosa baja (LGS), Lazo abierto o Desactivar lazo), **suspender** el lazo o **desconectar** la bomba durante el tiempo que elijas.
* Mientras el lazo está **desactivado**, puedes volver a activarlo eligiendo un modo de funcionamiento, o desconectar la bomba.
* Mientras el lazo está **suspendido**, puedes **reanudarlo**, desconectar la bomba o elegir una nueva duración en **Suspender el lazo** para alargar la suspensión.
* Mientras la bomba está **desconectada**, puedes **volver a conectar** la bomba o elegir una nueva duración en **Desconectar bomba** para alargar la desconexión.

Cuando alargas una suspensión o una desconexión, la nueva duración **empieza ahora**: sustituye al tiempo restante, no se suma a él. No tienes que reanudar ni volver a conectar antes.

El diálogo mientras el lazo funciona en lazo cerrado:

![Diálogo del lazo en lazo cerrado](../images/loop/loop_dialog_closed_loop.png)

El diálogo mientras el lazo está suspendido, con **Reanudar** y las duraciones para alargar la suspensión:

![Diálogo del lazo mientras el lazo está suspendido](../images/loop/loop_dialog_suspended.png)

El diálogo mientras la bomba está desconectada, con **Vuelve a conectar la bomba** y las duraciones para alargar la desconexión:

![Diálogo del lazo mientras la bomba está desconectada](../images/loop/loop_dialog_disconnected.png)

El diálogo en Suspensión por glucosa baja (LGS), en lazo abierto y con el lazo desactivado solo cambia en los modos de funcionamiento que ofrece:

![Diálogo del lazo en Suspensión por glucosa baja (LGS)](../images/loop/loop_dialog_lgs.png)

![Diálogo del lazo en lazo abierto](../images/loop/loop_dialog_open_loop.png)

![Diálogo del lazo con el lazo desactivado](../images/loop/loop_dialog_disabled.png)

Así se ve la pantalla principal en cada modo. La banda de color de la parte superior del gráfico cambia en el momento del cambio de modo.

Suspensión por glucosa baja (LGS):

![Pantalla principal en Suspensión por glucosa baja (LGS)](../images/main/main_screen_loop_lgs.png)

Lazo abierto:

![Pantalla principal en lazo abierto](../images/main/main_screen_loop_open.png)

Lazo desactivado:

![Pantalla principal con el lazo desactivado](../images/main/main_screen_loop_disabled.png)

Loop suspended — the remaining time is shown in the pill:

![Pantalla principal con el lazo suspendido](../images/main/main_screen_loop_suspended.png)

Pump disconnected — the remaining time is shown in the pill. Los botones de tratamiento siguen en la barra de Lanzamiento rápido, así que puedes seguir registrando la insulina puesta con pluma o los carbohidratos:

![Pantalla principal con la bomba desconectada](../images/main/main_screen_pump_disconnected.png)

Después de cada selección hay que confirmar.

```{admonition} Alarma: la bomba no aceptó la basal temporal de cero :class: warning Mientras la bomba está desconectada, **AAPS** mantiene una basal temporal de cero en la bomba y la vuelve a poner si falta. Si esto sigue fallando después de 10 minutos, **AAPS** da una alarma urgente: *«La bomba no aceptó la basal temporal de cero. Es posible que aún esté administrando insulina basal. Comprueba la bomba».* La alarma se repite cada 15 minutos hasta que se pone la basal temporal de cero o termina la desconexión. Si la ves, comprueba tu bomba: puede estar administrando insulina basal aunque **AAPS** la muestre como desconectada.

    <br />Nota: los modos que se ofrecen dependen de tu progreso en los [Objetivos](../SettingUpAaps/CompletingTheObjectives.md). Lazo cerrado y LGS solo están disponibles a medida que los completas.
    
    (aaps-screens-bg-warning-sign)=
    #### Señal de aviso de glucosa
    
    Si **AAPS** detecta un problema con las lecturas de glucosa que recibe, aparece en la barra inferior de la pantalla principal un acceso directo a tu fuente de glucosa (con su nombre, por ejemplo **xDrip+ BG**), con una marca roja de aviso. Tócalo para abrir la [pantalla de la fuente de glucosa](#aaps-screens-bg-source).
    
    ##### Datos de glucosa duplicados
    
    La señal roja de aviso te indica que debes actuar de inmediato: estás recibiendo **datos de glucosa duplicados**, y esto impide que el lazo haga bien su trabajo. **AAPS** no puede calcular de forma fiable la tendencia de tu glucosa con lecturas duplicadas, así que deja de corregir.
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the arrow around the BG circle turns purple and the pill shows **LGS**.
    
      ![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)
    
    Tap the BG circle: the **Constraints** card at the top tells you why: "BgQualityCheck: LGS mode due to doubled values in BG source".
    
      ![Diálogo del modo de funcionamiento: LGS debido a valores duplicados](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} Tu lazo funciona en Suspensión por glucosa baja (LGS)
    :class: note
    Tu lazo sigue funcionando, pero solo para protegerte de las bajadas: **AAPS** todavía puede reducir o suspender tu basal, pero no administrará ninguna insulina de corrección hasta que resuelvas este problema.
    

Tienes que averiguar por qué recibes datos de glucosa duplicados:

* ¿Está activado Dexcom bridge en tu sitio de Nightscout? Desactiva el bridge en el panel de administración de tu instancia de Nightscout: edita la variable «enable» y quita la parte «bridge». (Para Heroku, [aquí encontrarás los detalles](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* ¿Varias fuentes suben tu glucosa a Nightscout? **AAPS** siempre sube tu glucosa, así que no actives la subida en xDrip ni en otras apps.
* ¿Tienes algún seguidor que recibe tu glucosa pero también la vuelve a subir a tu sitio de Nightscout?

Para quitar el aviso de inmediato y que tu lazo vuelva a corregir, borra las entradas duplicadas en la pantalla de la fuente de glucosa: toca el acceso directo de la barra inferior. La lectura duplicada se marca en rojo. Mantén pulsada una lectura para empezar a seleccionar, marca los duplicados y toca el icono de la papelera arriba a la derecha.

![Pantalla de la fuente de glucosa: duplicados seleccionados para borrar](../images/main/bg_source_delete_duplicates.png)

Sin embargo, cuando hay muchos duplicados, puede ser más fácil

* [hacer una copia de seguridad de tus ajustes](../Maintenance/ExportImportSettings.md),
* restablecer la base de datos en el menú de mantenimiento y
* [importar tus ajustes](../Maintenance/ExportImportSettings.md) de nuevo

    {admonition} Vuelve tú a Lazo cerrado
    :class: important
    **AAPS** no vuelve solo a **Lazo cerrado** cuando ya no hay duplicados. Tap the BG circle on the main screen and select **Closed Loop** again.

##### Datos de glucosa planos

Con algunas fuentes de glucosa (Libre 1, AiDEX, Glutec, Medtronic y las fuentes que no informan de su tipo de sensor), **AAPS** también comprueba si hay lecturas que no cambian: si tu glucosa ha cambiado menos de 2 mg/dl (0,1 mmol/l) durante 45 minutos, los datos se consideran erróneos. Entonces el acceso directo a la fuente de glucosa muestra una marca roja de tendencia plana, y el lazo detiene cualquier basal temporal alta y no administra insulina de corrección hasta que las lecturas vuelvan a cambiar. Revisa tu sensor y la app que envía las lecturas.

##### Datos de glucosa irregulares

Cuando las lecturas llegan a intervalos irregulares o faltan algunas, **AAPS** recalcula valores cada 5 minutos a partir de las lecturas que tiene. Esto pasa, por ejemplo, después de un cambio de sensor o con los sensores Libre, cuyo horario se desplaza uno o dos minutos cada pocas horas. El lazo sigue funcionando y no tienes que hacer nada. **AAPS** 4 ya no muestra una señal amarilla de aviso por esto.

(aaps-screens-current-profile)=

#### Perfil actual

The current profile is displayed in the pill at the top, next to the star icon.

Toca el nombre del perfil para abrir la [pantalla Perfil](#aaps-screens-profile), donde puedes ver los detalles del perfil y [cambiar entre distintos perfiles](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's profile percentage (see [Changing the running scene](#scenes-change-running)).

Para **cambiar el porcentaje del perfil** (y su duración), toca el nombre del perfil y luego toca el botón redondo **▶** (Activar) abajo a la derecha de la pantalla Perfil. En **AAPS** 3.x esta pantalla se abría manteniendo pulsado el nombre del perfil; en **AAPS** 4 mantenerlo pulsado no hace nada. Paso a paso: [Cambiar el porcentaje del perfil](#ProfileSwitch-change-percentage).

![Perfil con un cambio de perfil activo](../images/main/main_profile_switch.png)

1. Vista normal con la activación de un perfil estándar.
2. Profile switch with a specific percentage of 90% and a remaining duration of 9 minutes — the star and the profile name turn yellow while a temporary profile switch is running, and a darker shade grows over the pill as its time passes.
3. Cambio de perfil con un desplazamiento horario de 1 hora y una duración restante de 9 minutos.

(aaps-screens-target)=

#### Objetivo

![Duración restante del objetivo temporal](../images/main/main_temp_target.png)

The current target blood glucose level is shown in the target chip, under IOB and COB.

Tap the target chip to open the **[Temporary Target](../DailyLifeWithAaps/TempTargets.md)** screen. While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's target (see [Changing the running scene](#scenes-change-running)).

1. Vista normal: el rango objetivo definido en tu perfil.
2. Si hay un objetivo temporal, el chip muestra el icono del preajuste usado, en su color, y el tiempo restante en minutos entre paréntesis.

The chips have no colored background. The temp target chip gets a faint track while a temp target runs, and a darker shade grows over it as time passes, like a progress bar.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Visualización del ajuste dinámico del objetivo

Cuando usas el [algoritmo SMB](#Config-Builder-aps) y la función [Autosens](#Open-APS-features-autosens), **AAPS** puede ajustar tu objetivo de forma dinámica según la sensibilidad.

Activa una o las dos opciones siguientes en los [ajustes de OpenAPS SMB](#Preferences-openaps-smb-settings):

* «La sensibilidad eleva el objetivo» y/o
* «La resistencia baja el objetivo»

Si **AAPS** detecta resistencia o sensibilidad, el objetivo cambia respecto al definido en el perfil, y el objetivo mostrado cambia de color para indicar el ajuste.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, basal y sensibilidad

![IOB, COB, basal y sensibilidad](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulin on board - amount of active insulin inside your body, shown as a big number beside BG  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * La IOB puede ser negativa si recientemente ha habido períodos de basal reducida.
    * Tap IOB to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **COB**: [carbs on board](../DailyLifeWithAaps/CobCalculation.md) - yet unabsorbed carbs you have eaten before, shown as a big number next to IOB 
    * Carbs you entered for a later time are not counted in COB yet. They are shown in the place of the COB name, for example **50 g later**.
    * **slow absorption** under the COB value means that your carbs were absorbed more slowly than **AAPS** expects during more than a quarter of the last hour, so COB may be too high. It is the same rule as the [warning of the bolus calculator](#AapsScreens-wrong-cob-detection).
3. The **insulin now** chip shows what the loop does with insulin now: a small icon, the temporary basal as a percentage of your profile basal (**100%** when the profile basal is running), and the SMB given by the last loop run, for example **0% +0.4 U**. The icon is a small IOB area with an arrow next to it. When the loop adds insulin (more basal, or an SMB), the area rises and the arrow points **up**. When the loop removes insulin (less basal), the area falls and the arrow points **down**. With no change the area is flat and faint, and an equals sign replaces the arrow.
4. The **sensitivity** chip shows the result of [Autosens](#Open-APS-features-autosens) in words: **Resistant +5%** when insulin works weaker than your profile expects (the loop uses more), **Sensitive −10%** when it works stronger (the loop uses less), **Normal** when it is less than 5% away from your profile, and **Off** when Autosens is off or has no result yet. Tap it for the details (second dialog in the picture): the dialog starts with a plain sentence, for example *Insulin works about 5% weaker than your profile expects. The loop uses about 5% more.*, then shows the Autosens value and the profile and effective ISF. With [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) it reminds you that the ISF in use also changes with your BG. Si el lazo trabaja con un valor distinto del último resultado de Autosens (por ejemplo, porque un objetivo temporal cambia tu sensibilidad), el diálogo también muestra ese valor como **Autosens in algorithm**.

The IOB dialog, opened by tapping IOB:

![Diálogo de IOB con IOB de bolo e IOB basal](../images/main/main_chip_iob.png)

Tap the insulin now chip to see the temporary basal rate that is running, when it started and how long it has been running:

![Diálogo de basal temporal](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Carbohidratos requeridos

![Carbs required shown above the COB value](../images/main/main_screen_carbs_required.png)

La sugerencia de carbohidratos se produce cuando el algoritmo de referencia detecta que van a ser necesarios. The amount, for example **45 g required**, takes the place of the COB name above the COB value. If you also entered carbs for a later time, the required carbs are shown, because they are what to do now.

Esto ocurre cuando el algoritmo oref cree que no puede protegerte con una basal temporal a cero, y necesitarás carbohidratos para corregirlo.

Las notificaciones de carbohidratos son mucho más sofisticadas que las del asistente de bolo. Puede que veas una sugerencia de carbohidratos aunque el asistente de bolo no muestre carbohidratos que faltan.

Las notificaciones de carbohidratos requeridos se pueden enviar a Nightscout si quieres. En ese caso, se mostrará y se difundirá un aviso.

(aaps-screens-status-lights)=

### Sección C - Fila de estado

![Fila de estado](../images/main/main_status_row.png)

La fila de estado da un aviso visual para

* Edad de la cánula
* Edad de la insulina (días que se usa el reservorio) y nivel del reservorio (unidades)
* Edad del sensor
* Edad y nivel de la batería de la bomba (%)

Cuando se supera el umbral de advertencia, los valores se muestran en amarillo.

Cuando se supera el umbral crítico, los valores se muestran en rojo.

La edad siempre se muestra en su forma corta, sea cual sea el tamaño de la pantalla: *4h* el primer día, *3d4h* más tarde.

Los umbrales se pueden cambiar con el pequeño icono de **Ajustes** que aparece cuando la fila de estado está **ampliada** (flecha de la derecha). Consulta [Luces de estado](#Preferences-status-lights).

El panel de estado ampliado también tiene un botón al final de algunas filas para registrar un cambio, que reinicia la edad correspondiente: **Añadir** en la fila **Sensor** registra una inserción de sensor. Si tu bomba lo permite, aparece **Cebar/Llenar** en las filas **Cánula** (o **Bomba parche**) e **Insulina**, y **Añadir** en la fila **Batería de la bomba**.

![Panel de estado ampliado con Cebar/Llenar en las filas Cánula e Insulina, y Añadir en las filas Sensor y Batería de la bomba](../images/main/main_status_row_expanded.png)

Según la bomba que uses, puede que no tengas todos estos iconos.

(screens-sensor-level-battery)=

#### Nivel del sensor (batería)

Funciona con MCG que tienen un transmisor adicional, como MiaoMiao 2. (Técnicamente, el sensor tiene que enviar a xDrip la información del nivel de batería).

Los umbrales se pueden configurar en [Luces de estado](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Sección D - Gráfico principal

![Gráfico principal](../images/main/main_graph.png)

El gráfico muestra tu glucosa en sangre (BG) leída por tu monitor de glucosa (MCG).

Usa los gestos de desplazar y de pellizcar para hacer zoom en el gráfico y cambiar el período de tiempo visible.

The green area shows your [range for visualization](#Preferences-range-for-visualization), between the LOW and the HIGH marks. La cuadrícula se dibuja con puntos tenues. A BG value drawn as a ring, not as a filled dot, is an estimate that **AAPS** added to fill a gap between two readings; its color still shows low, in range or high.

Esta información también se muestra en este gráfico:

* Basal: drawn at the bottom of the graph, under the LOW mark (see [Basals](#aaps-screens-basals) below)
* Bolos manuales: triángulo azul justo encima de la curva de glucosa, que apunta hacia abajo a la lectura de ese momento, con la cantidad de insulina
* Entradas de carbohidratos: triángulo naranja justo debajo de la curva de glucosa, que apunta hacia arriba a la lectura, con la cantidad de carbohidratos. Una comida introducida con su bolo se ve como una sola marca, dividida por la lectura.
* Los triángulos tienen tres tamaños (pequeño, mediano, grande), según la cantidad comparada con la mayor del día. Si no hay lectura de glucosa en ese momento (hueco del sensor), el triángulo se dibuja en la parte inferior del gráfico.
* The amount of a bolus is written above its triangle, and the amount of carbs below its triangle. When markers are too close together, an amount may be left out: press and hold the graph to see it.
* [SMB](#Open-APS-features-super-micro-bolus-smb): triángulos pequeños, de un azul más pálido, apoyados en el borde inferior del gráfico y que apuntan hacia arriba
* Mediciones de glucosa y calibraciones: se dibujan en su propio valor medido, con su valor y una línea de puntos hasta la curva del sensor, para que puedas compararlas
* Objetivo definido en el perfil o modificado por un objetivo temporal: banda gris suave
* Cambios de perfil: iconos de estrella en la parte superior del gráfico

Una franja fina encima del gráfico de glucosa muestra:

* Estado del lazo: un color claro cuando el [modo de funcionamiento](#AapsScreens-loop-status) no es lazo cerrado: azul = lazo abierto, morado = LGS, rojo = lazo desactivado, amarillo = lazo suspendido, gris = bomba desconectada, naranja = superbolo. El historial de estos cambios aparece en [Modo de funcionamiento](#AapsScreens-running-mode)
* Eventos como avisos, ejercicio o notas, como iconos grises. Los iconos que se solaparían se convierten en un solo icono con el número de eventos. Pulsa un icono o un color para ver qué es.

The dots that show where **AAPS** had to guess the carb absorption (COB failover, see [COB calculation](../DailyLifeWithAaps/CobCalculation.md)) are on the COB line of the COB graph.

Toca una **medición de glucosa** en el gráfico para ver su valor, y su nota si escribiste una.

(aaps-screens-graph-press-and-hold)=

#### Ver los valores de un momento concreto

**Mantén pulsado** el gráfico de glucosa un momento para ver los valores de una lectura. Un punto marca la lectura más cercana, se dibuja una línea discontinua en ese momento en todos los gráficos, y una ventana emergente en la parte superior del gráfico muestra:

* la hora y el valor de glucosa
* IOB, COB (solo cuando es mayor de 0 g) y la tasa basal en ese momento. El icono de basal muestra si había una tasa basal temporal, igual que en la pantalla principal
* cualquier bolo, SMB o carbohidratos en ese momento, con los mismos triángulos que en los gráficos

Mantén el dedo en la pantalla y muévelo a izquierda o derecha para pasar de una lectura a la siguiente. Notas una ligera vibración en cada lectura, y el gráfico no se desplaza mientras haces esto. La ventana emergente se queda 2 segundos después de levantar el dedo.

Esto funciona igual en los [gráficos adicionales](#aaps-screens-additional-graphs) debajo del gráfico de glucosa (IOB, COB...): mantén pulsado cualquiera de ellos.

![Mantén pulsado el gráfico de glucosa: la ventana emergente muestra la hora, la glucosa, la IOB y la basal](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Cambios de hora

Cuando la hora del teléfono ha saltado, por un cambio de horario de verano/invierno o en una nueva zona horaria, una línea vertical discontinua marca ese momento en el gráfico de glucosa, con un pequeño icono de reloj abajo. La misma línea discontinua atraviesa los [gráficos adicionales](#aaps-screens-additional-graphs) de abajo.

![La marca de cambio de hora: una línea discontinua con un icono de reloj, junto a la línea de «ahora»](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Activar información opcional

Pulsa el icono del **lápiz** en la esquina superior derecha del gráfico para abrir los ajustes del gráfico:

![Configuración del gráfico principal](../images/main/main_graph_settings.png)

* **Altura del gráfico** cambia la altura con la que se dibuja el gráfico.
* **ACT** superpone la curva de actividad de la insulina: una línea continua amarillo verdosa <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (no la confundas con la predicción UAM amarilla de puntos)
* **PRED** superpone las [líneas de predicción](#aaps-screens-prediction-lines) (ver más abajo)

(aaps-screens-prediction-lines)=

#### Líneas de predicción

Cuando **PRED** está activado, AAPS dibuja sus predicciones como **líneas de puntos** a la derecha de la línea de «ahora». Cada predicción tiene su propio color. El tema oscuro usa tonos más claros de los mismos colores, y una línea dentro del rango objetivo verde puede verse un poco más verde.

| Línea                     | Tema claro                                                                                                                        | Tema oscuro                                                                                                                        | Qué predice                               |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| **IOB** (azul)            | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | solo insulina                             |
| **COB** (naranja)         | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | carbohidratos activos                     |
| **UAM** (amarillo)        | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | comida no anunciada                       |
| **ZT** (cian)             | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | basal temporal a cero (insulina detenida) |
| **aCOB** (naranja pálido) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | solo el antiguo algoritmo AMA             |

Cuando dos predicciones dan los mismos valores, sus puntos se superponen y solo ves uno de los colores (por ejemplo, UAM encima de IOB cuando la glucosa está estable).

* Línea **COB** (naranja): [carbohidratos activos](CobCalculation.md) (en AAPS se usa siempre el naranja para COB y carbohidratos)
    
    Esta línea de predicción muestra hacia dónde irá tu glucosa (¡no los COB!) según los ajustes actuales del **Perfil**, suponiendo que las desviaciones por la absorción de carbohidratos se mantienen constantes. Esta línea sólo aparece si se conocen los carbohidratos (COB).

* Línea **IOB** (azul): insulina activa (en AAPS se usa siempre el azul para IOB e insulina)
    
    Esta línea de predicción muestra qué pasaría solo con el efecto de la insulina. Por ejemplo, si te pusiste insulina y luego no comiste carbohidratos.

* Línea **ZT** (cian): basal temporal a cero (glucosa prevista si se pusiera una tasa basal temporal del 0 %)
    
    Esta línea de predicción muestra cómo cambiaría la trayectoria de la glucosa si la bomba detuviera toda la administración de insulina (TBR del 0 %). La línea se detiene cuando sube por encima de tu objetivo.
    
    *Esta línea solo aparece cuando se usa el algoritmo [SMB](#Config-Builder-aps).*

* Línea **UAM** (amarillo): [comidas no anunciadas](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Las comidas no anunciadas significan que se detecta un aumento significativo en los niveles de glucosa, debido a las comidas, la adrenalina u otras influencias. Esta línea de predicción es parecida a la **línea naranja de COB**, pero supone que las desviaciones bajarán a un ritmo constante (prolongando el ritmo actual de reducción).
    
    *Esta línea solo aparece cuando se usa el algoritmo [SMB](#Config-Builder-aps), **Habilitar UAM** está activado en los ajustes de OpenAPS SMB y la glucosa sube más de lo que explica la insulina sola.*

* Línea **aCOB** (naranja pálido y transparente): absorción acelerada de carbohidratos
    
    Parecida a COB, pero suponiendo una absorción fija de carbohidratos de 10 mg/dl/5m (0,555 mmol/l/5m). Obsoleto y de utilidad limitada.
    
    *Esta línea solo aparece cuando se usa el antiguo algoritmo [AMA](#Config-Builder-aps).*

Por lo general, la curva de glucosa real terminará en medio de estas líneas, o más cerca de la que hace las predicciones que más se acerquen a la situación real.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Cómo AAPS convierte las predicciones en una decisión de dosis

AAPS no dosifica la insulina solo según tu glucosa actual. En cada ciclo del lazo (más o menos cada 5 minutos) mira todas las líneas de predicción de arriba a la vez y calcula la opción más segura.

La regla básica es **la seguridad primero**: si *cualquier* línea de predicción, en cualquier momento, baja de tu umbral de seguridad bajo, AAPS pone una basal temporal a cero (tasa basal temporal del 0 %) y no da más insulina, aunque tu glucosa actual esté alta. Solo cuando todas las líneas de predicción se quedan por encima de ese umbral, AAPS considera dar más insulina.

Cuando es seguro dar más insulina, AAPS mira dónde se prevé que termine la glucosa (la **glucosa final**, eventual BG) según las predicciones combinadas, y calcula cuánta corrección hace falta para llevar esa glucosa final de vuelta al objetivo. La administra con una tasa basal temporal más alta o (si está activado el algoritmo oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)) con un pequeño bolo inmediato. Si la glucosa está alta ahora pero ya baja lo suficiente por sí sola, AAPS espera, o incluso puede reducir la tasa basal, en lugar de añadir insulina que solo haría todavía más baja una hipoglucemia posterior.

Para ver ejemplos de esta lógica de decisión con capturas reales, consulta los [escenarios de dosificación de la guía para médicos](#clinicianguide-dosing-scenarios). Se escribieron para médicos, pero sirven para cualquier usuario de AAPS.

*Para la explicación técnica completa de cómo se calculan estas predicciones y la decisión de dosis resultante, consulta la [documentación de determine-basal de OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Basales

The basal is drawn at the bottom of the BG graph, in a paler blue, so that it stays under the LOW mark: the highest basal in view reaches a little more than half of the LOW mark.

Una línea **azul continua** muestra la administración basal de tu bomba, y refleja la administración real a lo largo del tiempo. El área de debajo tiene un relleno suave.

La línea **azul discontinua** es la tasa basal que habría si no hubiera ajustes temporales de la basal (TBR).

#### Actividad

La línea **amarilla fina** muestra la actividad de la insulina.

Se basa en la bajada esperada de la glucosa por la insulina en tu cuerpo, si no hubiera otros factores (como carbohidratos).

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### Sección E - Gráficos adicionales

Puedes activar gráficos adicionales debajo del gráfico principal. En [Modo sencillo](#preferences-simple-mode), los gráficos adicionales vienen predefinidos y no se pueden cambiar. Desactiva el **Modo sencillo** si quieres configurar tú mismo los gráficos adicionales.

Los gráficos adicionales siguen al gráfico principal: cuando desplazas o haces zoom en el gráfico de glucosa, se mueven con él. Arrastrar de lado un gráfico adicional también desplaza todos los gráficos. No tienen etiquetas de hora propias: lee la hora en el gráfico de glucosa.

Para configurar un gráfico adicional, pulsa el icono del **lápiz** en su esquina superior derecha:

![Configuración de gráficos adicionales](../images/main/main_additional_graph_settings.png)

Selecciona los chips de los datos que quieres ver en este gráfico; el botón **Eliminar** borra el gráfico.

Una instalación nueva de **AAPS** empieza sin ningún gráfico debajo del gráfico de glucosa, porque el gráfico de glucosa ya muestra la basal, los bolos, los SMB y los carbohidratos. Si ya usabas **AAPS**, tus gráficos se conservan: la IOB (con Actividad) y los COB se siguen mostrando debajo del gráfico de glucosa después de la actualización.

Para crear otro gráfico, pulsa **Añadir gráfico** debajo del último gráfico y selecciona sus chips de la misma forma:

![Añadir gráfico](../images/main/graph_add.png)

El gráfico nuevo se añade debajo de los demás. Aquí, un segundo gráfico adicional con **SENS%** y **DEV**:

![Pantalla principal con un segundo gráfico adicional](../images/main/main_screen_additional_graph.png)

A la mayoría de usuarios les basta la siguiente configuración de gráficos adicionales:

* Gráfico 1 con IOB, BAS
* Gráfico 2 con COB, Cambio de sensibilidad
* Gráfico 3 con Desviaciones y BGI.

#### Insulina absoluta (ABS)

Insulina activa, incluyendo bolos **y basal**.

(aaps-screens-iob)=

#### Insulina activa (IOB)

Muestra la insulina que tienes "a bordo" (la insulina activa que tiene tu cuerpo). Esto incluye la insulina de bolos y de basales temporales (**pero quedan excluidas las tasas basales establecidas en tu perfil**).

Si no hubiera [SMB](#Open-APS-features-super-micro-bolus-smb), ni bolos, ni TBR durante el tiempo de DIA, sería cero.

Los SMB se muestran en el [gráfico de glucosa](#aaps-screens-main-graph) como pequeños triángulos azules en su borde inferior, en tres tamaños según la cantidad comparada con el SMB más grande del día.

La IOB puede ser negativa, si no queda ningún resto de bolo previo y tenemos una basal temporal a cero o baja durante mucho tiempo.

La disminución depende de tus [ajustes de DIA y del tipo de insulina](#Config-Builder-insulin-dia).

#### Carbohidratos en cuerpo (COB)

Muestra los carbohidratos que tienes "a bordo" (los activos, que aún no han sido absorbidos en tu cuerpo).

La disminución depende de las [desviaciones que detecta el algoritmo](../DailyLifeWithAaps/CobCalculation.md).

Si se detecta una absorción de carbohidratos más alta de lo esperado, se administrará más insulina, lo que aumentará la IOB (más o menos, dependiendo de la configuración de seguridad).

#### Cambio de sensibilidad (SENS%)

Muestra la sensibilidad que ha detectado [Autosens](#Open-APS-features-autosens).

La sensibilidad es el cálculo de la sensibilidad a la insulina como resultado del ejercicio, las hormonas, etc.

Nota: necesitas estar en el [Objetivo 8](#objectives-objective8) para que la detección de sensibilidad/[Autosens](#Open-APS-features-autosens) ajuste automáticamente la cantidad de insulina administrada. Antes de llegar a ese objetivo, la línea del gráfico solo se muestra como información.

### Sensibilidad variable (VSENS)

Muestra la sensibilidad calculada por [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Solo tiene datos si usas esta función.

(screen-heart-rate-steps)=

#### Frecuencia cardíaca (RC) y pasos

Estos datos pueden estar disponibles si usas un [reloj inteligente Wear OS](../WearOS/WearOsSmartwatch.md). Actívalos en la app **AAPS** Wear y da permiso para los datos de salud.

Los pasos se dibujan como columnas, y el ritmo cardíaco como una línea curva que se corta donde el reloj no envió datos.

#### Desviaciones (DEV)

* Las barras **grises** muestran una desviación debida a los carbohidratos.
* Las barras **verdes** muestran que la glucosa está más alta de lo que el algoritmo esperaba. Las barras verdes se usan para aumentar la resistencia en [Autosens](#Open-APS-features-autosens).
* Las barras **rojas** muestran que la glucosa está más baja de lo que el algoritmo esperaba. Las barras rojas se usan para aumentar la sensibilidad en [Autosens](#Open-APS-features-autosens).
* Las barras **amarillas** muestran una desviación debida a UAM.
* Las barras **negras** muestran pequeñas desviaciones que no se tienen en cuenta para la sensibilidad

#### Impacto de la glucosa en sangre (-BGI)

Esta línea muestra cuánto «debería» subir o bajar la glucosa solo por la actividad de la insulina.

![Desviaciones y BGI](../images/main/graph_dev_bgi.png)

Es buena idea mostrar esta línea junto con las barras de desviación. Comparten la misma escala, pero es distinta de la de los otros datos opcionales. Por eso es buena idea mostrarlas en un gráfico aparte, como se ve arriba. Comparar la línea BGI con las barras de desviación es otra forma de entender cómo varía la **glucosa**. Aquí, en el momento marcado con **1**, las barras de desviación están muy por encima de la línea BGI: la glucosa sube más de lo que explica la actividad de la insulina sola (por ejemplo, después de comer carbohidratos). En el momento marcado con **2**, las barras de desviación están por debajo de cero (rojas): la glucosa está más baja de lo que el algoritmo esperaba.

### Sección F - Barra de Lanzamiento rápido

![Barra de Lanzamiento rápido](../images/main/main_quicklaunch_toolbar.png)

La barra flotante de la parte inferior de la pantalla contiene tus acciones de **[Lanzamiento rápido (QuickLaunch)](../DailyLifeWithAaps/QuickLaunch.md)**. El pequeño **engranaje** abre la configuración de Lanzamiento rápido, donde eliges qué botones se muestran (tratamientos, entradas del Portal de cuidados, acciones del MCG, las pantallas del panel **Administrar**, botones de [Asistente rápido](../DailyLifeWithAaps/QuickWizards.md), [Escenas](../DailyLifeWithAaps/Scenes.md) y más).

Arriba se muestra una configuración típica: **Insulina**, **Carbohidratos** y el **Asistente de bolo**.

Mientras la bomba está **desconectada**, los botones de tratamiento siguen en la barra, por ejemplo para registrar la insulina puesta con pluma (consulta [Insulina](#aaps-screens-buttons-insulin) más abajo). Las mismas acciones también están en el [panel Tratamientos](#aaps-screens-treatments-sheet) de la navegación inferior.

(aaps-screens-buttons-insulin)=

#### Insulina

![Diálogo de insulina](../images/v4/Screens/insulin_dialog.png)

Para administrar una cantidad de insulina sin usar el [asistente de bolo](#aaps-screens-bolus-wizard).

Si activas **Iniciar OT Comiendo Pronto**, puedes iniciar automáticamente tu [objetivo temporal de comida pronto](#TempTargets-eating-soon-temp-target).

Si no quieres poner el bolo con la bomba, sino registrar una cantidad de insulina (es decir, insulina puesta con pluma), activa «**El bolo sólo se anotará (no será entregado por la bomba)**». Una fila adicional **Tiempo**, puesta en **Ahora**, te permite registrar una inyección de insulina hecha en el pasado: usa **-** / **+** para cambiarla, o toca la flecha para escribir los minutos o elegir una fecha y una hora.

![La fila Tiempo, plegada](../images/v4/Screens/insulin_dialog_record_only_time.png) ![La fila Tiempo, abierta con la flecha](../images/v4/Screens/insulin_dialog_time_open.png)

Puedes usar los botones **+0,5 / +1,0 / +2,0** para aumentar rápidamente la cantidad de insulina. Los valores de estos incrementos se pueden cambiar en los [ajustes del asistente de bolo](#Preferences-deliver-this-part-of-bolus-wizard-result).

El diálogo de insulina también se puede usar cuando la bomba está suspendida o desconectada, por ejemplo para registrar insulina inyectada con pluma. En ese caso, «**El bolo sólo se anotará (no será entregado por la bomba)**» está siempre activado (se muestra en rojo) y aparecen campos adicionales para elegir el tipo de insulina y un desplazamiento de **Tiempo** para una inyección hecha en el pasado:

![Diálogo de insulina con la bomba desconectada](../images/main/insulin_dialog_pump_disconnected.png)

#### Carbohidratos

![Diálogo de carbohidratos](../images/v4/Screens/carbs_dialog.png)

Permite registrar carbohidratos sin bolo.

Algunos [objetivos temporales predefinidos](#TempTargets-hypo-temp-target) (Hipo, Comiendo Pronto, Actividad) se pueden iniciar directamente con los interruptores de arriba.

**Hora de los carbohidratos**: cuándo vas a comer o has comido los carbohidratos.

**Duración**: se usa para los [«carbohidratos extendidos»](ExtendedCarbs.md). Esta fila está plegada para que no escribas en ella los gramos por error: usa **-** / **+** para cambiarla, o toca la flecha para abrirla y escribir un valor.

Puedes usar los botones **+5 / +10 / +20** para aumentar rápidamente la cantidad de carbohidratos.

#### Asistente rápido

Introduce fácilmente la cantidad de carbohidratos y define la base del cálculo con un solo botón preconfigurado.

Los detalles se configuran en [Asistente rápido](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Sección G - Navegación inferior

La barra de navegación inferior da acceso a:

* **Tratamientos**: un panel de acciones rápidas con tus acciones de tratamiento:
    
    ![Panel Tratamientos](../images/v4/Screens/treatments_sheet.png)

* **Scenes** — opens a sheet with the running scene or the [Ongoing scene](#scenes-ongoing) at the top, then your [scenes](../DailyLifeWithAaps/Scenes.md) and the **Automation** rules marked as **User action**. You start them from here; items that cannot start right now are dimmed, with the reason. El **lápiz** de la parte superior del panel abre **Administrar → Escenas**.

* **Administrar**: el centro de todo lo que gestionas en **AAPS**: Perfil, Configuración de insulina, Objetivo temporal, Asistente rápido, Escenas, Automatización, Comida, Rotación del sitio, Bomba y Clientes autorizados. Debajo hay acciones del dispositivo y de la basal, como Inserción de sensor y Basal temporal. Algunos elementos solo aparecen si sirven para tu configuración. Por ejemplo, Cebar/Llenar y el cambio de batería dependen de tu bomba, y Basal temporal, Bolo extendido y las entradas del Portal de cuidados están ocultos en [Modo sencillo](#preferences-simple-mode):
    
    ![Panel Administrar](../images/v4/Screens/manage_sheet.png)

* **Objetivos**: tu progreso en los [Objetivos](../SettingUpAaps/CompletingTheObjectives.md); una marca muestra cuántos has completado. Este elemento desaparece cuando terminas todos los objetivos, y no existe en **AAPSClient**.

(aaps-screens-notifications)=

#### Notificaciones

Puede aparecer una **burbuja de notificaciones** encima de la barra inferior, a la derecha. Reúne las notificaciones activas de **AAPS**; el número pequeño muestra cuántas hay. Su color sigue a la más importante: rojo para un mensaje urgente, verde para una simple información.

![Pantalla principal con la burbuja de notificaciones](../images/main/main_screen_notification_bubble.png)

Toca la burbuja para abrir el panel de **Notificación**. Cada mensaje muestra la hora en que apareció. Pulsa **Descartar** debajo de un mensaje para quitarlo; algunos mensajes tienen otro botón en su lugar, que te lleva al ajuste que necesita tu atención.

![Panel de notificaciones con un mensaje y su botón Descartar](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## Asistente de bolo

![Asistente de bolo](../images/v4/Screens/bolus_wizard.png)

Cuando quieras poner un bolo de comida, normalmente lo harás desde aquí.

### Sección I

El encabezado **Cálculo** muestra el bolo calculado. Si la cantidad de insulina a bordo (IOB) es superior al bolo calculado, entonces sólo se mostrará la cantidad de carbohidratos que son necesarios.

El asistente de bolo se puede usar sea cual sea tu **glucosa** actual, también cuando está demasiado alta o demasiado baja. Si la **glucosa** está por encima del objetivo, se añade una corrección al bolo de comida. Si la **glucosa** está por debajo del objetivo, el bolo se reduce y, si la insulina activa ya es más de la necesaria, el asistente te dice cuántos carbohidratos todavía necesitas en lugar de proponer insulina.

La fila de iconos debajo del encabezado muestra qué datos entran en el cálculo (glucosa, tendencia, IOB, objetivo temporal, COB). Al pulsar un icono, activas o desactivas ese dato en el cálculo; el icono **(i)** muestra los números detallados del cálculo.

#### Combinaciones de COB e IOB y su significado

* Por seguridad, el dato de IOB no se puede desactivar cuando COB está activado, porque podrías correr el riesgo de demasiada insulina, ya que **AAPS** no tendría en cuenta lo que ya se ha administrado.
* Si activas COB e IOB, se tienen en cuenta los carbohidratos no absorbidos que aún no están cubiertos con insulina + toda la insulina administrada como TBR o SMB.
* Si activas IOB sin COB, **AAPS** tiene en cuenta la insulina ya administrada, pero no la descuenta de los carbohidratos que aún quedan por absorber. Esto se traduce en que nos aparecerán los "carbohidratos faltantes".
* Si pones un bolo para **comida adicional** poco después de un bolo de comida (p. ej., un postre extra), puede ser útil **desactivar todas las entradas**. De esta manera, solo se añaden los nuevos carbohidratos, ya que la comida principal no necesariamente está absorbida, por lo que la IOB no coincidirá con precisión con los COB poco después de un bolo de comida.
* Por seguridad, un **objetivo temporal** solo se incluye en el cálculo si activas su dato a mano.

(AapsScreens-section-j)=

### Sección J - Campos de entrada

En el campo **Carbohidratos** pones tu estimación de la cantidad de carbohidratos, **en gramos**, para la que quieres el bolo; los botones **+** de debajo añaden carbohidratos rápidamente. **AAPS** solo trabaja con gramos: si cuentas en unidades de pan o raciones (*p. ej.* raciones «CHO» de DAFNE), conviértelas a gramos antes de introducirlas. Consulta la [nota sobre las unidades de pan](#your-aaps-profile-insulin-to-carbs-ratio) en la página del perfil.

#### Tipo de carbohidratos: pan, pastel o pizza

Debajo del campo **Carbohidratos**, los botones **Pan**, **Pastel** y **Pizza** le dicen a **AAPS** lo rápido que se absorbe la comida. Con **Pastel** y **Pizza**, el bolo cubre solo una parte de los carbohidratos ahora, y el resto se añade más tarde como eCarbs. Consulta [Tipo de carbohidratos: pan, pastel o pizza](#AapsScreens-carbs-type) en la página de carbohidratos extendidos para ver los porcentajes y los tiempos.

La fila **Corrección** sirve si quieres cambiar la dosis final por algún motivo.

Solo el campo **Carbohidratos** está siempre abierto. Las otras filas (**Corrección**, **Hora de los carbohidratos**, **Glucosa** y **Porcentaje de uso**) están plegadas: muestran su valor con botones **-** / **+**, para que puedas cambiarlo en pasos pequeños. Toca la flecha para abrir una fila y escribir un valor, y vuelve a tocarla para cerrar la fila. Así evitas escribir gramos en el campo **Corrección** por error.

![Filas plegadas en el asistente de bolo](../images/v4/Screens/bolus_wizard_bottom.png)

Toca cualquier parte de la fila **Perfil** para abrir la lista de tus perfiles y luego toca un nombre para usar ese perfil en este cálculo.

![La lista de perfiles en el asistente de bolo](../images/v4/Screens/bolus_wizard_profile_list.png)

El campo **Hora de los carbohidratos** sirve para el prebolo: así le dices al sistema que habrá un retraso antes de que lleguen los carbohidratos. Puedes poner un número negativo en este campo si pones un bolo para carbohidratos que ya comiste antes.

**Establecer alarma** (recordatorio para comer): cuando introduces una hora de carbohidratos en el futuro, aparece un interruptor «**Establecer alarma**» para que se te recuerde, a la hora indicada, que debes comer los carbohidratos que has introducido en **AAPS**:

![Establecer alarma para carbohidratos futuros](../images/v4/Screens/bolus_wizard_set_alarm.png)

El recordatorio empieza cuando se ha administrado el bolo. Mientras está en marcha, una barra **Hora de comer** en la pantalla principal hace la cuenta atrás, con **Detener** y **+5 min**. **+5 min** retrasa cinco minutos el final de la espera, y la barra muestra la espera total. Cuando llega la hora, el recordatorio suena con su propio sonido, un suave temporizador de cocina. Además de **Silenciar alarma** (la pantalla sigue abierta) y **Silenciar y cerrar**, la pantalla de alarma ofrece **+5 min**, que empieza una nueva espera de cinco minutos. Cuando ya ha sonado, la barra dice *Se acabó el tiempo* con **+5 min** y **Descartar**; **Silenciar y cerrar** también quita la barra. Mientras está en marcha, una notificación en el teléfono indica cuándo sonará el recordatorio, por ejemplo *Suena a las 19:25*, y muestra el tiempo que queda en su encabezado; el reloj no muestra esta notificación una segunda vez. La barra y la alarma también se muestran en **AAPSClient** y en el [reloj](#WearOsSmartwatch-wizard-carb-time). El recordatorio no crea un temporizador en la app de reloj de tu teléfono. Si Android no deja que **AAPS** ponga alarmas, el asistente te pide que permitas *Alarmas y recordatorios* para **AAPS** en los ajustes de Android. La campana no se ofrece si el tiempo de los carbohidratos está en el pasado.

![La barra Hora de comer en la pantalla principal, con +5 min y Detener](../images/main/main_eat_reminder_bar.png)

![La pantalla de alarma Hora de comer: +5 min, Silenciar alarma, Silenciar y cerrar](../images/main/eat_reminder_alarm.png)

El campo **Glucosa** normalmente ya contiene la última lectura de tu MCG. Si no dispones de ningún MCG o no está funcionando, el campo aparecerá en blanco. Cuando la lectura es reciente, la fila **Glucosa** se queda plegada. El campo sigue los nuevos valores mientras el asistente está abierto, hasta que lo cambies tú.

El botón de resultado de abajo muestra el bolo propuesto; al pulsarlo, pide confirmación antes de administrar insulina. Mientras se espera la confirmación, el lazo no da ningún SMB, así que el bolo que confirmas sigue siendo correcto. Si se está administrando un SMB en ese momento, **OK** espera hasta que termine.

Conviene saber:

* Si el bolo calculado es mayor que tu **[Bolo máximo](#Preferences-maximum-bolus)**, se reduce al bolo máximo, y la confirmación muestra el aviso «Bolus constraint applied» (restricción de bolo aplicada). En cambio, un [Asistente rápido](../DailyLifeWithAaps/QuickWizards.md) se rechaza.
* Cuando el bolo solo se registra (por ejemplo, mientras la bomba está desconectada), el aviso «**El bolo sólo se anotará (no será entregado por la bomba)**» se queda en la parte superior del diálogo, también cuando te desplazas.
* Un bolo que pones a mano tiene prioridad sobre un [SMB](#Open-APS-features-super-micro-bolus-smb) que espera para administrarse: el SMB se descarta y el lazo vuelve a calcular. Si en este momento se está administrando un SMB, tu bolo se rechaza con el mensaje «Se está administrando un microbolo (SMB) en este momento. Inténtalo de nuevo cuando haya finalizado». No se administra insulina, y los carbohidratos introducidos con ese bolo no se guardan: espera un momento y vuelve a introducirlos.

(AapsScreens-wrong-cob-detection)=

#### Detección de COB incorrectos

![Absorción lenta de carbohidratos](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Si ves el aviso de arriba después de usar el asistente de bolo, **AAPS** ha detectado que el valor de COB calculado puede ser incorrecto. Así que, si quieres ponerte otro bolo después de una comida anterior con COB, ¡ten cuidado con la sobredosis!

Para más detalles, consulta los consejos de la [página Cálculo de carbohidratos (COB)](#CobCalculation-detection-of-wrong-cob-values).

¿Buscas la pestaña **Acciones** de **AAPS** 3.x? Sus funciones se movieron a la pantalla principal, al panel **Administrar** y a la barra de Lanzamiento rápido: consulta [¿Dónde está la pestaña Acciones?](#screens-action-tab).

(aaps-screens-careportal)=

## Entradas del Portal de cuidados

Las edades y los niveles que se muestran en la [fila de estado](#screens-sensor-level-battery) (sensor, insulina, cánula, batería de la bomba) se basan en entradas del Portal de cuidados: **Cebar/Llenar** (registra los cambios del sitio de la bomba y del cartucho de insulina), **Inserción de sensor** y **Cambio de batería de la bomba**.

Puedes registrarlas desde el panel de estado ampliado de la pantalla principal, desde el panel **Administrar** o con botones de [Lanzamiento rápido](../DailyLifeWithAaps/QuickLaunch.md).

**Cebar/Llenar** registra un cambio del sitio de la bomba y/o un cambio del cartucho de insulina, y puede administrar una cantidad de cebado:

![Diálogo Cebar/Llenar](../images/dialogs/prime_fill.png)

**Inserción de sensor** y **Cambio de batería de la bomba** solo piden la hora del evento:

![Diálogo Inserción de sensor](../images/dialogs/sensor_insert.png)

![Diálogo Cambio de batería de la bomba](../images/dialogs/pump_battery_change.png) Las entradas de ejercicio, aviso, pregunta y nota reflejan el Portal de cuidados de Nightscout y son formas especiales de notas.

En el panel **Administrar**, desplázate hacia abajo y pulsa **Portal de cuidados** para mostrar estas entradas: **Medir glucosa**, **Nota**, **Ejercicio**, **Pregunta** y **Aviso**.

![Sección Portal de cuidados del panel Administrar](../images/v4/Screens/manage_sheet_careportal.png)

**Medir glucosa**, **Pregunta** y **Aviso** te permiten introducir un valor de glucosa (de un medidor, del sensor o de otra fuente), una nota y la hora del evento. En **Pregunta** y **Aviso**, la fila de glucosa está plegada y muestra el tipo de medición junto al valor: si cambias el valor, el tipo cambia de **Sensor** a **Medidor de glucosa**.

![Pregunta con la fila de glucosa plegada](../images/dialogs/careportal_question.png)

![Diálogo Medir glucosa](../images/dialogs/careportal_bg_check.png)

**Nota** y **Ejercicio** te permiten introducir una duración (una fila plegada: usa **-** / **+**, o toca la flecha para escribirla), una nota y la hora del evento:

![Diálogo Ejercicio](../images/dialogs/careportal_exercise.png)

En todos estos diálogos (**Cebar/Llenar**, **Inserción de sensor**, **Cambio de batería de la bomba** y las entradas del Portal de cuidados), la hora del evento usa la misma fila **Tiempo** que el [diálogo de insulina](#aaps-screens-buttons-insulin) y el asistente de bolo: usa **-** / **+** para mover la hora en pasos de 5 minutos (hasta una semana atrás y 12 horas adelante), o toca la flecha para elegir cualquier fecha y hora.

## Rotación del sitio

**Administrar → Rotación del sitio** registra en un mapa del cuerpo dónde pusiste cada cánula y cada sensor, para que puedas rotar los sitios: consulta [Rotación del sitio](#Aapsscreens-site-rotation) en la página de bombas y cánulas.

La **TDD** (dosis diaria total) y la regla práctica de la proporción basal/bolo se explican en la [pestaña Insulina de Estadísticas](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Insulina

![Pantalla de insulina](../images/manage/insulin_profile.png)

**Administrar → Configuración de insulina** muestra y gestiona tus configuraciones de insulina. Cada configuración se muestra en una tarjeta con su **pico de acción** y su **[DIA](#Config-Builder-insulin-dia)**; la que está en uso se marca como **ACTIVO**. Debajo de la tarjeta ves la curva de actividad. Puedes editar el nombre, el pico y la DIA de cualquier configuración excepto la activa: para cambiar la insulina que usas, [añade una configuración nueva y actívala](#Config-Builder-insulin-change-active).

Consulta [Duración de la acción de la insulina](#Config-Builder-insulin-dia) para saber más sobre qué es y cómo configurarla.

## Estado de la bomba

![Pantalla de estado de la bomba virtual](../images/v4/Pumps/virtual_pump_screen.png)

**Administrar → Bomba** (o **Configuración → Bomba → Abrir complemento**) muestra el estado de tu bomba: última conexión, tasa basal base, batería, reservorio...

* La información mostrada depende del modelo de bomba que utilicemos.
* Consulta la [página de bombas](../Getting-Started/CompatiblePumps.md) para más detalles.

## Lazo, AMA / SMB

**Configuración → Lazo → Abrir complemento** (y **Configuración → APS → Abrir complemento**) muestran detalles de los cálculos del algoritmo y por qué **AAPS** actúa como actúa: última ejecución, la petición resultante y las restricciones. La pantalla **Lazo** solo muestra las restricciones que de verdad limitaron la tasa basal temporal o el SMB administrados (y por qué no se permite el lazo cerrado, si es el caso); la pantalla **APS** muestra todas las restricciones que entraron en el cálculo.

Los cálculos se hacen cada vez que el sistema recibe una nueva lectura del MCG.

Para más detalles, consulta la [sección APS de la página Configuración](#Config-Builder-aps).

(aaps-screens-profile)=

## Perfil

![Perfil](../images/screens/Screenshots_Profile.png)

**Administrar → Perfil** (o tocar el nombre del perfil en la pantalla principal) abre la pantalla Perfil: tus perfiles como un carrusel de tarjetas que puedes deslizar, con botones para añadir, editar, clonar, borrar y **activar** un perfil.

El perfil contiene la información de tus ajustes personales de diabetes. Para más información, consulta la página **[Tu perfil de AAPS](../SettingUpAaps/YourAapsProfile.md)**.

## Automatización

![Automatización](../images/v4/Screens/automation_overview.png)

**Administrar → Automatización** muestra tus reglas de automatización. Consulta la página dedicada [aquí](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Configuración → Comunicación → NSClientV3 → Abrir complemento** muestra el estado de la conexión con tu sitio de Nightscout: URL, estado del websocket, cola y un registro de la actividad de sincronización.

Los ajustes se pueden cambiar en los [ajustes de NSClient](#Preferences-nsclient).

Para resolver problemas, consulta esta [página](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Fuente de glucosa - xDrip, BYODA...

![Pantalla Fuente de glucosa](../images/screens/Screenshots_BGSource.png)

**Configuración → Fuente de glucosa → Abrir complemento** muestra el historial de lecturas del MCG y ofrece la opción de borrar lecturas en caso de fallo (por ejemplo, bajadas falsas por compresión) o de lecturas duplicadas.

## Historial de tratamientos

Abre el **menú** (☰) y elige **Historial de tratamientos** para ver, revisar y corregir todo lo que **AAPS** ha registrado: carbohidratos y bolos, basales temporales, objetivos temporales, cambios de perfil, entradas del Portal de cuidados, cambios de modo del lazo y entradas del usuario. Consulta [Historial de tratamientos](#aaps-screens-treatments) en la página Revisar tus datos.

## Explorador de historial

![Explorador de historial](../images/v4/Screens/history_browser.png)

Abre el **menú** (☰) y elige **Explorador de historial**.

Te permite volver atrás en el historial de **AAPS**. Consulta la página dedicada [Revisar tus datos > Explorador de historial](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Estadísticas

![Estadísticas](../images/v4/Screens/statistics.png)

Abre el **menú** (☰) y elige **Estadísticas**.

Te da estadísticas sobre tu dosis diaria total, el tiempo en rango, tu perfil de glucosa a lo largo del día (AGP) y tu patrón del ciclo de insulina, en cuatro pestañas. Consulta la página dedicada [Revisar tus datos > Estadísticas](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Ayudante de perfil

Abre el **menú** (☰) y elige **Ayudante de perfil**.

![Ayudante de perfil](../images/screens/profile_helper.png)

El Ayudante de perfil te permite comparar perfiles y crear perfiles iniciales para niños. Consulta [Tu perfil de AAPS](../SettingUpAaps/YourAapsProfile.md), secciones [Crear un perfil desde cero para un niño](#your-aaps-profile-profile-from-scratch-for-a-kid) y [Comparar dos perfiles](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Widgets de la pantalla de inicio

**AAPS** ofrece cinco widgets que puedes añadir a la pantalla de inicio de tu teléfono, para ver tus datos sin abrir la app. Consulta la página dedicada [Widgets de la pantalla de inicio](../DailyLifeWithAaps/Widgets.md).

![Widgets de AAPS en la pantalla de inicio](../images/widgets/home_widgets_full_circle_small.png)