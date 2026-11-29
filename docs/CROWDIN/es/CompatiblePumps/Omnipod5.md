(omnipod5)=
# Omnipod 5

Estas instrucciones son para usar los pods **Omnipod 5** con **AAPS**.

```{admonition} In development
:class: warning
El controlador de Omnipod 5 está en desarrollo. Todavía no forma parte de ninguna versión publicada de **AAPS** y solo funciona en compilaciones de prueba. Las pantallas y los pasos de esta página pueden cambiar antes de la publicación.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Cómo usa AAPS el Omnipod 5

El controlador de Omnipod 5 funciona casi igual que el [controlador de Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** se conecta al pod por el Bluetooth del teléfono. No hace falta un RileyLink ni otro dispositivo puente.
- **AAPS** solo se conecta para enviar un comando (por ejemplo, un bolo o una **TBR**) o para leer el estado del pod, y se desconecta justo después.
- **AAPS** controla el pod como una bomba normal: fija las dosis basales, las **TBR**, los bolos y los **SMB**. El modo automatizado propio del pod no se usa nunca.
- Las dosis y los límites son los mismos que con DASH: bolos en pasos de 0,05 U, dosis basales en pasos de 0,05 U/h (mínimo 0,05 U/h), **TBR** de hasta 30 U/h durante hasta 12 horas.
- Los bolos extendidos no son compatibles.

La principal diferencia con DASH es el **certificado personal**. **AAPS** lo necesita para emparejarse con un pod Omnipod 5. Lo obtienes una sola vez, antes de activar tu primer pod, iniciando sesión con tu cuenta de GitHub (consulta [Obtener tu certificado de Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Requisitos

- Pods Omnipod 5.
- Un teléfono Android compatible con Bluetooth Low Energy (consulta [Teléfonos](../Getting-Started/Phones.md)).
- Una compilación de **AAPS** que incluya el controlador de Omnipod 5.
- Una [cuenta de GitHub](#omnipod5-github-account) con una dirección de correo electrónico verificada y con al menos 7 días de antigüedad.
- Conexión a internet en el teléfono la primera vez que activas un pod.
- Un [monitor continuo de glucosa (MCG)](../Getting-Started/CompatiblesCgms.md) compatible, conectado a **AAPS** como de costumbre.

### La seguridad es lo primero

No conectes **AAPS** a un pod por primera vez sin tener:

1. Pods de repuesto (3 o más).
2. Insulina de repuesto y material para inyecciones.
3. Un controlador o una app de Omnipod 5 que funcione, por si **AAPS** falla.

### El pod solo habla con AAPS

El dispositivo que activa un pod es el único dispositivo que puede controlarlo. Cuando **AAPS** ha activado un pod, ya no puedes usar tu controlador o tu app de Omnipod 5 con ese pod. Aun así, guarda tu controlador o tu app como reserva para el siguiente pod.

### El pod sigue administrando insulina sin AAPS

Al activarlo, **AAPS** programa en el pod las dosis basales de tu [**Perfil**](../SettingUpAaps/YourAapsProfile.md) activo. Las **TBR** que fija **AAPS** duran un tiempo limitado. Si el teléfono pierde el contacto con el pod, el pod vuelve a estas dosis basales cuando termina la **TBR**.

### Límites del perfil

Se aplican los mismos límites que con DASH:

- Los perfiles de **AAPS** solo admiten dosis basales que empiezan a la hora en punto. Una dosis que empieza a las 09:30 debe pasarse a las 09:00 o a las 10:00.
- Las dosis basales de 0 U/h no son compatibles en un **Perfil**. En su lugar, usa una **TBR** a cero, **Desconectar bomba** o **Suspender el lazo**.

(omnipod5-select)=
## Seleccionar Omnipod 5 en AAPS

1. Abre el **menú** (☰) en la esquina superior izquierda de la pantalla principal y selecciona **Configuración**.
2. Toca **Bomba** y selecciona **Omnipod 5** (*"Integración de bomba para Omnipod 5."*).
3. La tarjeta **Omnipod 5** muestra ahora dos botones:
   - **Ajustes** abre los [ajustes de Omnipod 5](#omnipod5-settings).
   - **Abrir complemento** abre la [pantalla de la bomba Omnipod 5](#omnipod5-pump-screen).

![El complemento Omnipod 5 seleccionado en Configuración > Bomba](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## La pantalla de la bomba Omnipod 5

Ábrela con **Administrar** > **Bomba**, o con **Abrir complemento** en la tarjeta **Omnipod 5**. Aquí activas y desactivas pods, actualizas el estado del pod y ves el historial del pod.

Sin un pod activo, el campo **Estado del Pod** muestra **Ningún Pod activo** y se ve el botón **Activar Pod**:

![La pantalla de la bomba Omnipod 5 sin un pod activo](../images/v4/Pumps/omnipod5_pump_screen.png)

Con un pod activo, la pantalla muestra la información del pod y el botón **Desactivar Pod**:

![La pantalla de la bomba Omnipod 5 con un pod activo](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Los campos y los botones son los mismos que en la pantalla de la bomba DASH: consulta [Campos](#omnipod-dash-tab) y la lista de botones que hay debajo. Algunas notas:

- **Estado de entrega** solo se muestra en compilaciones con el modo de ingeniería.
- **Reservorio** muestra *Más de 50,00 U restantes* hasta que al pod le quedan menos de 50 unidades. Después muestra la cantidad exacta.
- Tras un fallo del pod, el campo **Notificación del PDM** muestra el fallo como lo habría mostrado la app de Omnipod 5, por ejemplo *Bloqueo detectado*, *Pod sin insulina*, *Pod caducado*, *Pod apagado* o *Error del Pod*.
- No hay ningún botón para suspender el pod. Para parar la administración de insulina durante un tiempo, fija una **TBR** a cero.

El icono de **Ajustes** (engranaje) de la esquina superior derecha abre los [ajustes de Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Obtener tu certificado de Omnipod 5

**AAPS** necesita un certificado personal para emparejarse con los pods Omnipod 5. Lo obtienes una sola vez, iniciando sesión con GitHub. Después puedes activar pods nuevos sin conexión a internet.

No tienes que empezar este paso tú: cuando pulsas **Activar Pod** y todavía no hay ningún certificado instalado, **AAPS** abre primero la pantalla **Importar certificado**.

(omnipod5-github-account)=
### Tu cuenta de GitHub

Usa la cuenta de GitHub que usas para compilar **AAPS**. La cuenta debe:

- tener una **dirección de correo electrónico verificada**: debes haber hecho clic en el enlace de confirmación que te envió GitHub,
- tener al menos **7 días de antigüedad**.

Si todavía no tienes una cuenta de GitHub, consulta [Compilar AAPS](../SettingUpAaps/BuildingAaps.md). Créala al menos una semana antes de empezar con Omnipod 5.

### Pasos

1. Asegúrate de que el teléfono está conectado a internet. Abre la pantalla de la bomba Omnipod 5 y pulsa **Activar Pod**.

   Si no hay conexión a internet, **AAPS** muestra *No se puede conectar. Se necesita una conexión a internet para obtener tu certificado de Omnipod 5.* Conecta el teléfono a internet y pulsa **Inténtalo de nuevo**.

   ![La pantalla Importar certificado sin conexión a internet](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Se abre la pantalla **Importar certificado** y carga la página **Connect O5 to AAPS**. Léela y pulsa **Sign in with GitHub** (Iniciar sesión con GitHub).

   Tu inicio de sesión de GitHub solo se usa para este paso. **AAPS** no lo guarda.

   ![La página Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Se abre la página de inicio de sesión de GitHub: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager es el servicio que emite tu certificado. Escribe tu nombre de usuario de GitHub o tu dirección de correo electrónico y tu contraseña, y pulsa **Sign in**.

   ![La página de inicio de sesión de GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Si usas la autenticación en dos pasos en GitHub, confirma el inicio de sesión como lo haces normalmente. Por ejemplo, abre la app GitHub Mobile y escribe los dígitos que se muestran en el teléfono.

   ![La página de autenticación en dos pasos de GitHub](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Durante un momento se muestra *You are being redirected to the authorized application* (se te está redirigiendo a la aplicación autorizada). Espera: no hace falta tocar el enlace.

   ![La página de redirección](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** muestra *Certificado de Omnipod 5 importado* y el asistente de activación se abre en el paso **Llenar Pod**. Continúa con [Activar Pod](#omnipod5-activate-pod), paso 2.

GitHub te envía un correo electrónico que dice que una aplicación de terceros (*OSAID Keymanager*) con el permiso *user:email* se ha autorizado para tu cuenta. Esto es normal: el servicio solo lee tu dirección de correo electrónico para comprobar tu cuenta.

![El correo electrónico de GitHub después de iniciar sesión](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
El certificado se guarda cifrado en el teléfono. No forma parte de los ajustes exportados. Después de reinstalar **AAPS** o en un teléfono nuevo, **AAPS** te pide que vuelvas a iniciar sesión con GitHub la próxima vez que pulses **Activar Pod**. Asegúrate de que el teléfono tiene conexión a internet en ese momento.
```

(omnipod5-activate-pod)=
## Activar Pod

1. Abre la pantalla de la bomba Omnipod 5 (**Administrar** > **Bomba**) y pulsa **Activar Pod**.

   La primera vez, **AAPS** te pide antes que [obtengas tu certificado](#omnipod5-certificate).

   Si nunca has activado un **Perfil** en **AAPS**, el asistente muestra primero el paso **Perfil requerido**: selecciona el perfil que se aplicará en la activación y continúa.

2. En el paso **Llenar Pod**, llena un pod nuevo con insulina suficiente para 3 días, **al menos 80 unidades**. Escucha dos pitidos del pod: significan que se ha llenado la cantidad mínima de 80 unidades. Vacía la jeringa de llenado por completo, también después de oír los dos pitidos. No quites todavía la tapa de la aguja del pod.

   ***NOTA:** El purgado del pod usa unas 3–10 unidades. Tenlo en cuenta cuando calcules la insulina que necesitas para 3 días.*

   Mantén el pod nuevo cerca del teléfono y pulsa **Siguiente**.

   ![El paso Llenar Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Si usas más de una insulina en **AAPS**, se muestra el paso **Seleccionar insulina**. **Se activará** muestra la insulina que usará **AAPS**. Si llenaste el pod con otra insulina, pulsa **Cambiar** y selecciónala. **AAPS** aplica un **Cambio de perfil** con esta insulina cuando termina la activación. Pulsa **Siguiente**.

   ![El paso Seleccionar insulina](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. En el paso **Inicializar Pod**, **AAPS** se empareja con el pod nuevo y lo ceba. Oyes un clic y después una serie de tics mientras el pod se purga solo. Cuando termina, aparece el botón **Siguiente**. Pulsa **Siguiente**.

   ![El paso Inicializar Pod durante el emparejamiento](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![El paso Inicializar Pod cuando ha terminado](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Si se muestra un error como *Error de escaneo* o *Se han encontrado demasiados Pods*, pulsa **Reintentar**. Con *Se han encontrado demasiados Pods*, aléjate primero de otros pods que estén esperando a ser activados.

5. Si gestionas la rotación del lugar de inserción en **AAPS** (**Gestionar la rotación del lugar de inserción de la bomba** en los ajustes de [Rotación del sitio](#Aapsscreens-site-rotation)), se muestra el paso **Ubicación de la zona**. Toca en el dibujo del cuerpo el lugar donde vas a poner el pod y pulsa **Siguiente**, o pulsa **Omitir**.

   ![El paso Ubicación de la zona](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Prepara el lugar de infusión: lávate las manos, limpia la piel con agua y jabón o con una toallita con alcohol y deja que se seque por completo.

   En el paso **Insertar el Pod**, quita el capuchón de la aguja del pod. Si la cánula o cualquier otra cosa sobresale del pod, **PARA**: pulsa **Cancelar** y empieza de nuevo con un pod nuevo. Si todo parece normal, quita el papel del adhesivo y pega el pod en el lugar elegido. Pulsa **Siguiente**.

   ![El paso Insertar el Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Un diálogo te pide que confirmes: *Cuando pulses OK, se insertará la cánula.* **Pulsa OK solo cuando el pod esté pegado a tu cuerpo.**

   ![La confirmación antes de insertar la cánula](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. En el paso **Insertar cánula**, **AAPS** programa tu horario basal y el pod inserta la cánula. Esto puede tardar 1–2 minutos. Cuando se ha insertado la cánula, aparece el botón **Siguiente**. Pulsa **Siguiente**.

   ***NOTA:** Pellizcar la piel cerca del pod antes de que se inserte la cánula ayuda a que la cánula entre con suavidad.*

   ![El paso Insertar cánula en curso](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![El paso Insertar cánula cuando ha terminado](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Se muestra el paso **Pod activado**. Comprueba que la cánula se ha insertado correctamente. Cambia el pod si crees que no es así. Pulsa **Finalizar**.

   ![El paso Pod activado](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. La pantalla de la bomba muestra ahora tu pod activo, con **Estado del Pod** *Funcionando*. **Activar Pod** se sustituye por **Desactivar Pod**: debes desactivar el pod activo antes de poder activar uno nuevo.

    ***NOTA:** Exporta tus ajustes después de cada activación de pod y copia el archivo a un lugar seguro fuera del teléfono (consulta [Exportar ajustes](../Maintenance/ExportImportSettings.md)).*

Si una activación se paró después de purgar el pod, al pulsar **Activar Pod** se continúa desde el paso **Insertar el Pod**.

(omnipod5-daily-use)=
## Desactivar, alertas e historial del pod

Esto funciona igual que con DASH:

- [Desactivar Pod](#omnipod-dash-deactivate-pod), y [Descartar un pod](#omnipod-dash-discard-pod) cuando el pod ya no responde.
- [Reanudar la administración de insulina](#omnipod-dash-resuming-insulin-delivery) cuando la administración se quedó suspendida después de un **Cambio de perfil**.
- [Silenciar alertas del pod](#omnipod-dash-silencing-pod-alerts) para las alertas de caducidad y de reservorio bajo.
- [Ver el historial del pod](#omnipod-dash-view-pod-history), incluidos los pequeños bolos de *Corrección basal* que el controlador envía por sí mismo.

Un pod caduca 72 horas después de la activación (**El Pod caduca**). Sigue administrando insulina durante un periodo de gracia de 8 horas y se para en **Fin de vida del Pod**, 80 horas después de la activación.

(omnipod5-settings)=
## Ajustes de Omnipod 5

Ábrelos con el icono de **Ajustes** (engranaje) en la pantalla de la bomba Omnipod 5, o con **Ajustes** en la tarjeta **Omnipod 5** en **Configuración** > **Bomba**.

Los ajustes son los mismos que los de DASH, en tres secciones:

- [Sonido de confirmación](#omnipod-dash-settings): pitidos del pod para bolo, basal, **SMB** y **TBR**.
- **Alertas**: el recordatorio de caducidad, la alerta de caducidad y la alerta de reservorio bajo. Si los cambias mientras hay un pod activo, **AAPS** envía los nuevos ajustes de alertas al pod.
- **Notificaciones**: si **AAPS** emite un sonido cuando no está seguro de que se haya administrado una **TBR**, un **SMB** o un bolo, y cuando la administración está suspendida.

No hay sección **Ajustes avanzados**: la vinculación Bluetooth no está disponible para Omnipod 5.

(omnipod5-troubleshooting)=
## Solucionando problemas

La mayoría de los problemas son los mismos que con DASH: consulta [Solucionando problemas](#omnipod-dash-troubleshooting) y [Solución de problemas de Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Los siguientes son propios de Omnipod 5.

### Problemas con el certificado

- *No se puede conectar. Se necesita una conexión a internet para obtener tu certificado de Omnipod 5.*: conecta el teléfono a internet y pulsa **Inténtalo de nuevo**.
- GitHub rechaza el inicio de sesión: comprueba que la dirección de correo electrónico de tu cuenta de GitHub está verificada y que la cuenta tiene al menos 7 días de antigüedad.
- *Error al importar el certificado* o *No se pudo importar el certificado. Por favor, inténtalo de nuevo.*: vuelve a la pantalla de la bomba y pulsa **Activar Pod** otra vez.
- *El WebView de este dispositivo no es compatible con el puente de certificados.*: actualiza **Android System WebView** desde Google Play Store y vuelve a intentarlo.

### Comandos inciertos

Si el teléfono pierde el contacto con el pod mientras envía un comando, **AAPS** puede no estar seguro de si el comando se ha ejecutado. Entonces muestra una notificación, por ejemplo *No se pudo verificar si el bolo SMB (0,55 U) se realizó correctamente. Actualiza el estado del pod para confirmar o denegar este comando.*

Pulsa **Actualizar** en la pantalla de la bomba Omnipod 5 cuando el pod esté al alcance. Hasta que el comando incierto se confirme o se deniegue, **AAPS** no envía nuevos bolos ni **TBR** (*No se pudo confirmar una dosis anterior con el pod, así que no se envió una nueva.*).

### Fallos del pod

Cuando un pod falla, deja de administrar insulina y pita. **AAPS** muestra una notificación con el código del fallo. El campo **Notificación del PDM** de la pantalla de la bomba te dice qué ha pasado, como lo haría la app de Omnipod 5, por ejemplo *Bloqueo detectado. Administración de insulina detenida. Cambia el POD ahora. Comprueba tu glucosa.*

Comprueba tu glucosa y después [desactiva el pod](#omnipod-dash-deactivate-pod) y activa uno nuevo. Un pod que ha fallado no se puede volver a usar.

(omnipod5-help)=
## Dónde obtener ayuda

El controlador de Omnipod 5 lo hacen voluntarios. Lee primero esta página y la [página de Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Después pregunta en el canal *#AAPS* de **Discord** ([enlace de invitación](https://discord.gg/4fQUWHZ4Mw)) o consulta [¿Dónde puedo obtener ayuda?](../GettingHelp/WhereCanIGetHelp.md). Informa de los errores en [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) con tus [archivos de log](../GettingHelp/AccessingLogFiles.md).
