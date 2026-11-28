# Bomba de insulina AP550

_Bomba de insulina uAP 550S_

_Estas instrucciones sirven para configurar AAPS y tu bomba si usas la uAP 550S. El driver se comunica con la bomba por Bluetooth LE._

La bomba funciona con **pilas AAA** normales.

(AP550-Insulin-Pump-pairing-pump)=
## Emparejar la bomba

* En la pantalla principal de AAPS, pulsa el menú de hamburguesa arriba a la izquierda y ve a **Tabla de configuraciones**.
* En la sección de la bomba, selecciona **AP550**. ![AAPS AP550 en la Tabla de configuraciones](../images/AP550/configureBuilder.jpg)
* Se abre la pantalla de resumen de la AP550. Toca la tarjeta de conexión que dice **«Bomba de insulina no emparejada»**. También puedes pulsar el botón de abajo **«Emparejar»**.

  ![Resumen de AAPS AP550, sin emparejar](../images/AP550/unbound.jpg)

* Se inicia el asistente de emparejamiento. Puedes encontrar la bomba de dos formas:

  1. **Escanear**: el asistente busca bombas cercanas durante 15 segundos y las muestra por nombre y número de serie (el número de serie de la bomba está en la etiqueta de atrás). Toca tu bomba en la lista.
  2. **Código QR**: toca «Escanear código QR» y apunta la cámara al código QR de la **parte de atrás de la bomba**. El código QR contiene el modelo y el número de serie. Después, AAPS busca hasta encontrar la bomba con ese número de serie.

  ![Asistente de emparejamiento de la AP550, búsqueda](../images/AP550/pair.jpg)

* AAPS se conecta a la bomba («Conectando Bluetooth...»).
* **Introduce el código de emparejamiento de 6 dígitos que aparece en la bomba.** También tienes que confirmar el código en la bomba. Funciona como un emparejamiento Bluetooth normal, por ejemplo entre el teléfono y el equipo de audio del coche. ![AP550, introducir el código de emparejamiento](../images/AP550/Enter_pairing_code.jpg)
* Si el código es incorrecto, puedes intentarlo una vez más. Después de un segundo código incorrecto, la conexión se corta y empiezas de nuevo en el paso de búsqueda.
* Cuando el emparejamiento sale bien, ves «Bomba emparejada correctamente». Pulsa OK para volver al resumen.

## Uso de la bomba

La contraseña por defecto para entrar en el menú de la bomba es **211**.


### Desbloquear la bomba

1. **Toca dos veces el círculo de la pantalla** para encender la pantalla.
2. Toca el **botón de desbloqueo**.
3. **Desliza hacia arriba** para desbloquear. ![AP550, desbloquear la bomba](../images/AP550/unlock_the_pump.jpg)

### Botones de la bomba

La tabla de abajo muestra los botones más comunes de la bomba AP550 y lo que hace cada uno. Una captura de pantalla puede mostrar varios botones a la vez; en ese caso la imagen ocupa varias filas y cada botón tiene su propia fila de descripción.

<table>
  <tr>
    <th>Botón</th>
    <th>Descripción</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="botones"></td>
    <td>1: Detener la infusión de la bomba</td>
  </tr>
  <tr><td>2: bolo</td></tr>
  <tr><td>3: basal</td></tr>
  <tr><td>4: Cambiar el set de infusión</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="botones"></td>
    <td>1: Ajustes</td>
  </tr>
  <tr><td>2: Historial</td></tr>
  <tr><td>3: Información del dispositivo</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="menú basal"></td>
    <td>1: Tasa basal normal</td>
  </tr>
  <tr><td>2: Tasa basal temporal</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="botones"></td>
    <td>1: Ajustar una tasa basal temporal como porcentaje.</td>
  </tr>
  <tr><td>2: Ajustar una tasa basal temporal como tasa</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="botones"></td>
    <td>1: Bolo manual</td>
  </tr>
  <tr><td>2: Bolo predefinido</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="botones"></td>
    <td>1: Alarma</td>
  </tr>
  <tr><td>2: Hora</td></tr>
  <tr><td>3: Infusión</td></tr>
  <tr><td>4: Inalámbrico</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="botones"></td>
    <td>1: Ajustes de bolo</td>
  </tr>
  <tr><td>2: Umbral de reservorio bajo</td></tr>
  <tr><td>3: Basal máxima</td></tr>
  <tr><td>4: Bolo máximo</td></tr>

</table>

### Cambiar el reservorio y el set de infusión

El botón **Cambiar el set de infusión** del menú principal se usa siempre que hay que abrir la línea de infusión. Hay dos situaciones:

* la insulina del reservorio se ha terminado y hay que cambiar el reservorio por uno nuevo:

  ![AP550, cambiar el reservorio, pasos 1 a 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, cambiar el reservorio, pasos 4 a 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, cambiar el reservorio, pasos 7 a 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, cambiar el reservorio, pasos 10 a 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, cambiar el reservorio, pasos 13 y 14](../images/AP550/rewind_change_reservoir_5.jpg)

* hay que cambiar el set de infusión (tubo y cánula):

  ![AP550, solo cebado, pasos 1 a 3](../images/AP550/prime_only_1.jpg)

  ![AP550, solo cebado, pasos 4 a 6](../images/AP550/prime_only_2.jpg)

  ![AP550, solo cebado, pasos 7 a 9](../images/AP550/prime_only_3.jpg)

  ![AP550, solo cebado, pasos 10 a 12](../images/AP550/prime_only_4.jpg)


### Alarmas de la bomba

La bomba muestra una pantalla de alarma cuando algo necesita tu atención. La imagen de abajo muestra las alarmas tal como aparecen en la bomba, junto con los botones que puedes pulsar. Cada alarma se explica en la tabla.


<table>
  <tr>
    <th>Alarma</th>
    <th>Significado / qué hacer</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmas de la bomba"></td>
    <td><strong>H1 Batería de la bomba agotada</strong>: las pilas AAA están agotadas. Cámbialas inmediatamente.</td>
  </tr>
  <tr><td><strong>H2 Motor de la bomba anómalo</strong>: la bomba ha detectado un fallo del motor. Deja de usar la bomba y contacta con tu proveedor.</td></tr>
  <tr><td><strong>H3 Insulina agotada</strong>: la insulina se ha agotado. No se puede completar la infusión.</td></tr>
  <tr><td><strong>H4 Oclusión</strong>: el tubo o la cánula están bloqueados. Revisa el set de infusión y cámbialo si hace falta.</td></tr>
  <tr><td><strong>L1 Reservorio vacío</strong>: no se detecta ningún reservorio.</td></tr>
  <tr><td><strong>L2 Desconexión del tubo</strong>: el tubo se ha soltado. Vuelve a conectar o cambia el set de infusión.</td></tr>
  <tr><td><strong>L3 Batería baja</strong>: las pilas están casi agotadas. Cámbialas pronto.</td></tr>
  <tr><td><strong>L4 Insulina insuficiente</strong>: la insulina que queda está por debajo del umbral de alarma.</td></tr>
</table>

### Avisos de la bomba

Además de las alarmas, la bomba también muestra **avisos**: pantallas cortas que te piden confirmar una acción o que te informan sobre el estado de la bomba. La tabla de abajo muestra cada pantalla de aviso y explica lo que significa.


<table>
  <tr>
    <th>Aviso</th><th>Significado</th>
    <th>Aviso</th><th>Significado</th>
    <th>Aviso</th><th>Significado</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="aviso 1"></td>
    <td>El dispositivo ha estado apagado demasiado tiempo. Vuelve a ajustar la hora.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="aviso 2"></td>
    <td>El valor supera el máximo. Vuelve a introducirlo.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="aviso 3"></td>
    <td>Se infundieron ** U hace ** minutos.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="aviso 4"></td>
    <td>Con este bolo se pueden infundir como máximo ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="aviso 5"></td>
    <td>Se ha alcanzado el límite de bolo de 4 horas: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="aviso 6"></td>
    <td>Se ha alcanzado el límite diario de bolo: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="aviso 7"></td>
    <td>Bolo cancelado. Revisa el registro.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="aviso 8"></td>
    <td>La infusión no se puede reanudar con la alarma actual.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="aviso 9"></td>
    <td>Bolo en curso. No se permite cambiar el set de infusión.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="aviso 10"></td>
    <td>Tasa basal temporal en curso. No se permite cambiar el set de infusión.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="aviso 11"></td>
    <td>Bolo en curso. No se permite editar.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="aviso 12"></td>
    <td>Tasa basal temporal en curso. No se permite editar.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="aviso 13"></td>
    <td>La dosis es 0. No se puede ajustar.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="aviso 14"></td>
    <td>Infusión en pausa. Ve a la pantalla de inicio para reanudar la infusión.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="aviso 15"></td>
    <td>Todas las infusiones están en pausa. No se permite editar.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="aviso 16"></td>
    <td>No es una pila nueva.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="aviso 17"></td>
    <td>Cambia la pila.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="aviso 18"></td>
    <td>Vuelve a ajustar la hora.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="aviso 19"></td>
    <td>Vuelve a ajustar los parámetros de la bomba de insulina.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="aviso 20"></td>
    <td>Hay una operación sin terminar.</td>
  </tr>
</table>

## Pantalla de resumen

La pantalla de resumen de la AP550 muestra el estado de la bomba:

* Tarjeta de conexión arriba: tócala para **conectar** o **desconectar**.
* Filas de información: número de serie, batería, última conexión, unidades diarias, reservorio, tasa basal base, paso de basal, paso de bolo, firmware, bolo máximo, basal máxima.
* **Historial de la bomba**: bolos, basales temporales, alarmas, rellenados y más. Este historial viene de la propia bomba y se queda en el teléfono.
* **Detener la infusión de la bomba / Reanudar la infusión de la bomba**: suspende o reanuda la bomba. AAPS te pide que lo confirmes antes.
* **Estado de conexión**: una lista de conexiones y desconexiones anteriores.
* **Activar/desactivar el sonido de la bomba**: silencia la bomba o vuelve a activar su sonido. AAPS te pide que lo confirmes antes.

## Ajustes

Abre los ajustes de la bomba desde la Tabla de configuraciones (rueda dentada junto a AP550):

* **Mostrar la basal como porcentaje**: la bomba usa basales temporales en porcentaje (10 % – 300 %). Cuando está activado, AAPS envía y muestra las basales temporales en porcentaje en lugar de U/h.
* **Alerta de riesgo de hipoglucemia**: la bomba avisa cuando es probable una glucosa baja en poco tiempo. AAPS revisa el riesgo una vez al día y después de cada bolo.
* **Desemparejar**: olvida la bomba.

## Límites de bolo

La bomba y el driver limitan cuánta insulina se puede administrar:

* Bolo único máximo: se ajusta en la bomba.
* **Límite total de bolo en 4 horas**: 2 veces el bolo máximo de la bomba.
* **Límite total diario de bolo**: 4 veces el bolo máximo de la bomba.

AAPS bloquea un bolo que superaría uno de estos límites.

## Errores y alarmas

### Errores durante la administración de insulina

Si la conexión se pierde mientras un bolo está en curso (por ejemplo, te alejas del teléfono), AAPS muestra un mensaje de que ha perdido la comunicación con la bomba y te pide que **compruebes en la bomba cuánto bolo se ha administrado de verdad**. La cantidad real se lee de la bomba en la siguiente conexión.

### Códigos de error de administración

Cuando una administración falla, la bomba envía un código. Los más importantes:

| Código | Significado                                                              |
| ------ | ------------------------------------------------------------------------ |
| 01     | Infusión pausada manualmente                                             |
| 03     | Motor de la bomba anómalo                                                |
| 04     | Batería de la bomba agotada                                              |
| 05     | Se ha alcanzado el límite de dosis diaria                                |
| 06     | Oclusión (bloqueo del tubo de la bomba)                                  |
| 07     | Reservorio vacío                                                         |
| 08     | Desconexión del tubo                                                     |
| 09     | Bolo por encima del máximo de la bomba                                   |
| 10     | Batería baja, o ya hay un bolo / una basal temporal en curso en la bomba |
| 12     | Error de comunicación, vuelve a conectar la bomba                        |

### Problemas de conexión

Mientras AAPS intenta conectar con la bomba, te avisa cada pocos minutos:

1. Confirma que la bomba está dentro del alcance.
2. Confirma que el Bluetooth de la bomba y del teléfono está activado.

Si AAPS no recibe datos de glucosa durante más de 10 minutos, muestra una notificación («AAPS perdió los datos de glucosa») para que puedas revisar la conexión.

### El perfil basal no coincide

Si el perfil basal de la bomba no coincide con el perfil de AAPS, la bomba informa de su propia tasa (por ejemplo «tasa basal de la bomba: 0,80 U/h, restablece el perfil»). Vuelve a enviar tu perfil desde AAPS.

## Desemparejar y cambiar de teléfono

* **Desemparejar**: en los ajustes de la bomba pulsa «Desemparejar» y confirma. El driver olvida la dirección y el número de serie de la bomba. La bomba sigue emparejada en los ajustes de Bluetooth de Android; si quieres, también puedes quitarla allí.
* **Emparejar otra bomba**: simplemente vuelve a iniciar el asistente de emparejamiento. Emparejar una bomba nueva sustituye el registro anterior, y el historial de la bomba anterior no se combina con el nuevo.
* **Cambiar de teléfono**: desempareja en el teléfono anterior (o simplemente vuelve a emparejar), después [exporta los ajustes](../Maintenance/ExportImportSettings.md) en el teléfono anterior, instala AAPS en el teléfono nuevo e [importa los ajustes](../Maintenance/ExportImportSettings.md). Si la conexión no vuelve, empareja la bomba otra vez como se explica [más arriba](#AP550-Insulin-Pump-pairing-pump).

## Viajar entre zonas horarias con la AP550

La AP550 no admite cambios de hora de más de 24 horas. Si viajas a otras zonas horarias, AAPS actualiza la hora de la bomba en la siguiente conexión después de que cambie la hora del teléfono. Si la diferencia es de más de 24 horas, AAPS te pide que revises primero la hora del teléfono y de la bomba.

Ten en cuenta que los cambios de hora en la bomba pueden causar registros basales incorrectos en el historial de la bomba. Consulta también [Viajar entre zonas horarias con bombas](#timezone-traveling-with-pumps).