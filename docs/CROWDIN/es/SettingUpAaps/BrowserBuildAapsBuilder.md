(aaps-builder)=

# Compilación en el navegador con AAPS Builder

```{note}
Esta es la forma recomendada de compilar AAPS desde un **teléfono Android**. También funciona desde el navegador de cualquier ordenador. Para las otras formas de compilar desde un ordenador o un iPhone, consulta el resumen de la [Compilación en el navegador](BrowserBuild.md).
```

```{contents} In this page
:backlinks: entry
:depth: 2
```

**AAPS Builder** compila la app AAPS por ti en GitHub, el sitio web gratuito para alojar código. No tienes que instalar nada en tu teléfono, ni abrir ningún archivo de preparación.

Una página de configuración te guía paso a paso. La primera vez se tarda unos 10 minutos:

1. Crea tu propia **copia privada** de AAPS Builder en tu cuenta de GitHub: la página de configuración abre GitHub con todo ya rellenado, tú solo confirmas. El workflow de compilación, el archivo que le dice a GitHub cómo compilar AAPS, ya está dentro.
2. Crea o sube tu **clave de firma** (el almacén de claves).
3. Da la clave a tu repositorio como **secreto** de GitHub.
4. **Compila** la app. Una compilación tarda de 15 a 30 minutos.
5. **Descarga e instala** la app en tu teléfono.

**No** necesitas hacer un fork de AndroidAPS: el código fuente de AAPS se descarga del repositorio oficial de AndroidAPS en cada compilación. **Tampoco** necesitas Google Drive: descargas la app directamente desde GitHub.

```{admonition} Where the code comes from
:class: note

Los desarrolladores de AAPS mantienen el workflow de compilación en el repositorio [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), y tu repositorio es una copia de él. El [workflow](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml) de tu copia es corto: ejecuta los [pasos de compilación](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/aaps-builder.yml) guardados en ese repositorio, así las mejoras te llegan sin ningún cambio en tu repositorio. Puedes leer los dos archivos. Al compilar, el workflow solo descarga el código fuente oficial de AAPS y las herramientas de compilación de GitHub. Tu almacén de claves nunca sale de tu navegador ni de tu repositorio privado.
```

(aaps-builder-before-you-start)=

## Antes de empezar

Necesitarás:

- Una **cuenta de GitHub** (gratuita). Si no tienes una, créala primero en [github.com](https://github.com/signup).
- Un **navegador web**: Chrome en tu teléfono o cualquier navegador en un ordenador. Inicia sesión en github.com en ese navegador antes de empezar.
- **¿Tienes la app de GitHub en tu teléfono?** Puedes conservarla. Entonces algunos botones de la página de configuración abren la app en lugar de Chrome. Se puede compilar en la app, pero la app **no puede descargar** el AAPS terminado: el [paso 5](#aaps-builder-step5) explica cómo cambiar a Chrome para la descarga.
- Tu **almacén de claves actual** (archivo `.jks`), su contraseña y su alias, si ya compilaste AAPS antes y quieres actualizarlo sin reinstalar.

```{warning}
**Tu repositorio de compilación debe seguir siendo privado.** Todo lo que produce una compilación es visible para cualquiera que pueda ver el repositorio. La página de configuración crea un repositorio privado para ti. Nunca lo cambies a público, y no hagas un **fork** de AAPS Builder en su lugar: un fork siempre es público.

Un repositorio privado recibe 2000 minutos gratuitos de GitHub Actions al mes, lo que basta para varias compilaciones.
```

```{warning}
**Clave nueva o clave existente: esto decide si puedes actualizar AAPS.**

- **Ya tienes AAPS en tu teléfono, compilado con un almacén de claves que todavía tienes**: elige **I already have a keystore** en la página de configuración y súbelo. Tu próxima compilación actualizará AAPS sin reinstalarlo. ¿Compilaste AAPS con la compilación en el navegador anterior (tu propio fork)? Tu almacén de claves está en tu fork: [primero obtén una copia](#aaps-builder-from-fork).
- **Compilas AAPS por primera vez, o perdiste tu almacén de claves o su contraseña**: elige **Create a new key**. Una app firmada con una clave nueva **no puede actualizar** un AAPS firmado con otra clave. Debes exportar tus ajustes, copiar el archivo fuera de tu teléfono, desinstalar el AAPS antiguo, instalar el nuevo y luego importar tus ajustes: consulta [Reinstalar AAPS con un nuevo almacén de claves](#reinstall-aaps).

Después, usa siempre la misma clave. Cuando crees una clave nueva, descarga la copia de seguridad que ofrece la página y guárdala con su contraseña y su alias (`key0`) en un lugar seguro, fuera de tu teléfono.
```

(aaps-builder-from-fork)=

## Si vienes de la compilación en el navegador anterior (fork)

Sáltate esta sección si nunca compilaste AAPS con el método anterior de compilación en el navegador (tu propia copia, o fork, de AndroidAPS en GitHub, con el archivo de preparación y Google Drive).

Tu almacén de claves está guardado como secretos en tu fork. GitHub nunca vuelve a mostrar un secreto, así que no puedes copiarlo a tu nuevo repositorio. Primero obtén una copia de tu almacén de claves y luego úsala en el [paso 2](#aaps-builder-step2) con **I already have a keystore**.

```{warning}
No elijas **Create a new key**. Un AAPS compilado con una clave nueva no puede actualizar el AAPS de tu teléfono.
```

¿Cuál es tu caso?

- **Usaste la Opción 2** (subiste tu propio almacén de claves de Android Studio) y todavía tienes el archivo `.jks`, sus contraseñas y su alias: no tienes que hacer nada aquí. Usa ese archivo en el paso 2.
- **Usaste la Opción 1** (el archivo de preparación creó tu clave), o ya no tienes el archivo de tu almacén de claves: expórtalo desde tu fork como se explica abajo.

Para exportar tu almacén de claves desde tu fork:

1. En tu fork, abre **Settings** → **Secrets and variables** → **Actions** y añade un secreto llamado `ZIP_PASSWORD`. Elige una contraseña solo con letras inglesas (sin acentos ni ñ) y números. Protege el archivo que vas a crear.
2. Abre la pestaña **Actions** de tu fork, toca **CI Keystore Export** y luego **Run workflow**. Más detalles: [Exportar tu almacén de claves](#ci-keystore-export).
3. Cuando la ejecución tenga una marca verde, abre tu Google Drive: el archivo `keystore.zip` está en la carpeta **AAPS** → **KeyStore**. Si la ejecución falla en el paso de Google Drive, el acceso de tu fork a Google Drive ha caducado: consulta [El token de actualización de Google ha caducado](#aaps-ci-google-token-expired).
4. Descarga `keystore.zip` y ábrelo con tu `ZIP_PASSWORD`: en un ordenador, o en tu teléfono con una app de archivos que pueda abrir archivos ZIP protegidos con contraseña. Contiene:
   - `keystore.jks`: tu almacén de claves,
   - `keyStoreInfo.txt`: tu `KEYSTORE_PASSWORD`, `KEY_PASSWORD` y `ALIAS` (normalmente `key0`).
5. Copia `keystore.jks` a tu teléfono (o a Google Drive, para elegirlo desde allí).

En el [paso 2](#aaps-builder-step2) de la página de configuración:

1. Toca **I already have a keystore**.
2. En **Keystore file**, elige `keystore.jks`.
3. En **Keystore password**, escribe la `KEYSTORE_PASSWORD` de `keyStoreInfo.txt`.
4. En **Key alias**, elige o escribe el `ALIAS` de `keyStoreInfo.txt`.
5. Si `KEY_PASSWORD` es distinta de `KEYSTORE_PASSWORD`, desmarca **Key password is the same as the keystore password** y escribe la `KEY_PASSWORD`.

Guarda `keystore.zip` y su `ZIP_PASSWORD` en un lugar seguro, fuera de tu teléfono: es la copia de seguridad de tu clave.

Para guardar también las compilaciones de AAPS Builder en Google Drive, haz el [paso 6](#aaps-builder-google-drive): la página de configuración obtiene un nuevo `GDRIVE_OAUTH2` por ti. Puedes conservar tu fork hasta que el AAPS compilado con AAPS Builder esté instalado en tu teléfono.

## Abre la página de configuración

**→ [Abre la página de configuración de AAPS Builder](#aaps-builder-setup)**

La página de configuración forma parte de esta documentación y está en tu idioma. Deja también esta página abierta en otra pestaña: las secciones de abajo explican con más detalle cada paso de la página de configuración, con capturas de pantalla.

La página de configuración abre cada página de GitHub en una pestaña nueva de Chrome. Para volver a la página de configuración, toca el botón de pestañas junto a la barra de direcciones de Chrome (el cuadrado con un número) y elige la página de configuración de AAPS Builder.

![Selector de pestañas](../images/Building-the-App/CI/AapsBuilder36_TabSwitcher.png)

La página de configuración funciona completamente en tu navegador: tu clave y tus contraseñas nunca se envían a ningún sitio, excepto al secreto de GitHub en el que tú mismo las pegas. Solo tu nombre de usuario de GitHub se envía a GitHub, para comprobar que existe. Recuerda tu nombre de usuario de GitHub y el nombre del repositorio, así que puedes volver a ella en cualquier momento para abrir otra vez tu página de secretos o tus compilaciones.

![La página de configuración de AAPS Builder](../images/Building-the-App/CI/AapsBuilder30_Step1.png)

(aaps-builder-step1)=

## Paso 1 – Crea tu repositorio privado de compilación

Este paso crea tu propia copia privada de AAPS Builder en tu cuenta de GitHub, con el workflow de compilación ya dentro. Solo tú puedes verlo, y también las apps que compila.

1. Asegúrate de que has iniciado sesión en github.com en este navegador.

2. En **Your GitHub username**, escribe tu nombre de usuario de GitHub, no tu correo electrónico. La página lo comprueba con GitHub: **✓ Usuario de GitHub encontrado** significa que es correcto.

3. En **Name of your repository**, deja la sugerencia `my-aaps`. Si ya creaste tu repositorio con otro nombre, escribe exactamente ese nombre.

   ```{note}
   **¿Ya tienes un repositorio de AAPS Builder** (creado con una versión anterior de la página de configuración)? No crees uno nuevo: escribe su nombre exacto, sáltate **Create my private repository** y actualiza su workflow una vez como se explica en [Actualizar AAPS](#aaps-builder-updates). Tus secretos se quedan como están. Si aun así quieres un repositorio nuevo, elige un nombre que todavía no tengas, por ejemplo `my-aaps-2`, y usa el mismo almacén de claves en el paso 2.

   No escribas el nombre de tu fork de AndroidAPS: un fork es público y ya compila con su propio workflow **AAPS CI**.
   ```

   ![Paso 1 de la página de configuración, ya rellenado](../images/Building-the-App/CI/AapsBuilder31_Step1Filled.png)

4. Comprueba la línea **Tu repositorio:** muestra `github.com/<your username>/my-aaps`. La página de configuración recuerda el nombre de tu última visita: compruébalo cada vez antes de usar sus botones.

5. Toca **Create my private repository**.

   ![La línea del repositorio y el botón Create my private repository](../images/Building-the-App/CI/AapsBuilder33_Step1Button.png)

6. GitHub abre **Create a new repository** en una pestaña nueva. Todo está ya rellenado: en **Start with a template**, la plantilla `nightscout/aaps-builder` con **Include all branches** desactivado, y en **General**, tu cuenta como **Owner** y el nombre que elegiste.

   ![Página Create a new repository de GitHub](../images/Building-the-App/CI/AapsBuilder32_GitHubNewRepo.png)

   No cambies nada.

7. Desplázate hacia abajo: en **Configuration**, **Choose visibility** ya está en **Private**. Toca el botón verde **Create repository**.

   ![Visibilidad Private y el botón Create repository](../images/Building-the-App/CI/AapsBuilder34_GitHubCreate.png)

   GitHub muestra tu nuevo repositorio: contiene una carpeta `.github` (con el workflow de compilación) y un archivo `README.md`. **Vuelve a la pestaña de la página de configuración** para el paso 2: toca el botón de pestañas junto a la barra de direcciones de Chrome y elige la página de configuración.

   ![Nuevo repositorio](../images/Building-the-App/CI/AapsBuilder35_RepoCreated.png)

```{warning}
**¿Tu nuevo repositorio está vacío**, sin archivos? No se creó a partir de la plantilla y no puede compilar. Bórralo (**Settings** → final de la página → **Delete this repository**) y luego toca otra vez **Create my private repository** en la página de configuración.
```

```{tip}
¿GitHub dice **my-aaps already exists in this account**? Ya tienes tu repositorio: cierra la pestaña de GitHub y continúa con la página de configuración. Si tu clave ya está en él, continúa con el [paso 4](#aaps-builder-step4). Consulta la [solución de problemas](#aaps-builder-ts-repo-exists).
```

(aaps-builder-step2)=

## Paso 2 – Tu clave de firma

La app debe estar firmada con tu propia clave. Elige una de las dos pestañas. Lee primero el [aviso sobre clave nueva o clave existente](#aaps-builder-before-you-start).

![Paso 2 de la página de configuración: las dos opciones de clave](../images/Building-the-App/CI/AapsBuilder40_Step3.png)

### I already have a keystore (ya tengo un almacén de claves)

1. Toca **I already have a keystore**.
2. En **Keystore file**, elige tu archivo `.jks` (o `.keystore`, `.p12`, `.pfx`). En un teléfono, copia primero el archivo a tu teléfono o a Google Drive.
3. En **Keystore password**, escribe la contraseña del almacén de claves.
4. En **Key alias**, elige tu alias de la lista, o escríbelo si no hay lista. En los almacenes de claves creados con Android Studio suele ser `key0`.
5. Si la contraseña de tu clave es distinta de la contraseña del almacén de claves, desmarca **Key password is the same as the keystore password** y escribe la contraseña de la clave.
6. Toca **Check and continue**.

La página comprueba la contraseña y el alias en tu dispositivo. **Keystore OK! Continúa con el paso 3.** significa que todo está bien. Si dice que la contraseña se comprobará al compilar, continúa de todos modos: la compilación te dirá si algo está mal.

### Create a new key (crear una clave nueva)

1. Toca **Create a new key**.

2. Elige una contraseña y escríbela dos veces. Reglas: al menos 8 caracteres, solo las letras a–z y A–Z, los dígitos 0–9 y símbolos como `! ? #`. Sin espacios, sin letras con acento y sin el carácter `|`.

3. Toca **Create key**. Pasan unos segundos hasta que aparece **Clave creada**.

   ![Formulario de clave nueva con la contraseña escrita dos veces](../images/Building-the-App/CI/AapsBuilder41_NewKey.png)

4. Toca **Download backup (aaps-keystore.jks)**. Si Chrome pregunta **¿Volver a descargar el archivo?**, en tu teléfono ya hay una copia de seguridad anterior con el mismo nombre: toca **Volver a descargar**. Entonces Chrome guarda la clave nueva como `aaps-keystore (1).jks`: ese es el archivo de esta clave; consérvalo y no lo confundas con el anterior.

   Guarda estas tres cosas juntas, en un lugar seguro fuera de tu teléfono (por ejemplo, tu propio almacenamiento en la nube):

   - el archivo `aaps-keystore.jks`,
   - tu contraseña,
   - el alias de la clave: **`key0`**.

   Necesitas las tres cosas si alguna vez compilas AAPS de otra forma, por ejemplo con Android Studio. Las claves creadas con una versión anterior de la página de configuración tienen el alias `aaps`.

   ![Clave creada y el cuadro de copia de seguridad](../images/Building-the-App/CI/AapsBuilder42_KeyCreated.png)

(aaps-builder-step3)=

## Paso 3 – Da la clave a tu repositorio

El paso 3 se desbloquea cuando el paso 2 está hecho. Tu clave, sus contraseñas y su alias se guardan juntos en un solo valor, el secreto `KEYSTORE_SET`.

1. Toca **Open the secrets page**.

![Paso 3 de la página de configuración](../images/Building-the-App/CI/AapsBuilder43_Step4.png)

2. GitHub abre la página **New secret** de tu repositorio. En un teléfono está debajo del menú de ajustes: desplázate hacia abajo.

![Formulario New secret de GitHub](../images/Building-the-App/CI/AapsBuilder11_NewSecret.png)

3. Cambia a la pestaña de la página de configuración y toca **Copy name**. Vuelve a la pestaña de GitHub y pégalo en el campo pequeño **Name**. El nombre es `KEYSTORE_SET`.

4. Cambia a la pestaña de la página de configuración y toca **Copy secret**. Vuelve a la pestaña de GitHub y pégalo en el cuadro grande **Secret** (en un teléfono, mantén pulsado). El secreto es un código muy largo, de miles de caracteres: la página de configuración muestra sus primeros caracteres junto al botón. No pegues ahí la palabra `KEYSTORE_SET`.

5. Toca **Add secret**. `KEYSTORE_SET` aparece ahora en **Repository secrets**.

![Lista Repository secrets con KEYSTORE_SET](../images/Building-the-App/CI/AapsBuilder13_SecretList.png)

Solo tienes que hacer esto una vez.

```{tip}
¿GitHub muestra **Page not found** (404)? Primero comprueba que has iniciado sesión en github.com en este navegador: GitHub muestra 404 para los repositorios privados cuando no has iniciado sesión. Si no, el nombre de usuario o el nombre del repositorio del paso 1 no coincide con tu repositorio. Comprueba el nombre en github.com, corrígelo en el paso 1 y toca el botón otra vez.
```

(aaps-builder-step4)=

## Paso 4 – Compila la app

1. En la página de configuración, toca **Open the build page**. GitHub abre la página **Build AAPS** de tu repositorio.

   ![Página Build AAPS de GitHub con el botón Run workflow](../images/Building-the-App/CI/AapsBuilder15_BuildPage.png)

   Si en su lugar se abre la **app de GitHub**: toca **RUN WORKFLOW**, comprueba la versión y la variante, y toca **RUN WORKFLOW** otra vez. La app puede seguir mostrando **Nothing to see here**: desliza la lista hacia abajo para actualizarla y ver tu compilación. Luego continúa con el paso 4 de abajo.

2. Si GitHub te lo pide, toca el botón verde para activar los workflows.

   La lista de workflows muestra dos entradas: usa **Build AAPS**. Ignora **AAPS Builder**: contiene los pasos de compilación y no tiene el botón **Run workflow**.

3. Toca **Run workflow**. Se abre un pequeño formulario:
   - **Version**: deja `latest` para compilar la versión más reciente de AAPS, o escribe un número de versión como `4.0.0`.
   - **Variant**: deja `fullRelease` para el uso normal con una bomba. Las otras variantes se explican en [variantes de compilación](#browserbuild-variant). `aapsclient3Release` compila **AAPSClient3**, disponible desde la versión 4.0 de **AAPS** (consulta [Acerca de AAPSClient, AAPSClient2 y AAPSClient3](#remotecontrol-aapsclient-versions)).
   - Toca el botón verde **Run workflow**.

   ![Formulario Run workflow con latest y fullRelease](../images/Building-the-App/CI/AapsBuilder16_RunWorkflow.png)

4. La compilación empieza y muestra **In progress**, con dos partes: primero **AAPS / Check** y luego **AAPS / Build AAPS**.

   ![Compilación en curso](../images/Building-the-App/CI/AapsBuilder45_BuildRunning.png)

5. Espera de 15 a 30 minutos. Una marca verde significa que la compilación ha terminado. Una cruz roja significa que ha fallado: abre la compilación para leer el mensaje y luego consulta [solución de problemas](#aaps-builder-troubleshooting).

   ![Compilación terminada con una marca verde](../images/Building-the-App/CI/AapsBuilder22_BuildDone.png)

   ```{tip}
   **Correo electrónico cuando termina una compilación:** GitHub solo te envía un correo cuando una compilación falla. Para recibir también un correo cuando termina con éxito: en github.com, abre tu foto de perfil → **Settings** → **Notifications** → **System** → **Actions** y desmarca **Only notify for failed workflows**.
   ```

Si no hay un botón **Build AAPS** o **Run workflow**:

- Abre tu repositorio y comprueba que tiene una carpeta `.github` con el archivo `workflows/build.yml`. Si el repositorio está vacío, no se creó a partir de la plantilla: bórralo (**Settings** → final de la página → **Delete this repository**) y repite el [paso 1](#aaps-builder-step1) con el botón.
- El archivo está ahí, pero GitHub muestra **This workflow does not exist**: consulta la [solución de problemas](#aaps-builder-ts-workflow-not-found).
- Abre la pestaña **Actions**. Si dice que los workflows están desactivados, toca el botón verde para activarlos y luego toca **Build AAPS** en la lista.

(aaps-builder-step5)=

## Paso 5 – Instala la app en tu teléfono

```{warning}
**Antes de cada actualización**, [exporta tus ajustes](#ExportImportSettings-Automating-Settings-Export) en AAPS y copia el archivo **fuera del teléfono** (Google Drive, Dropbox…). Guarda allí también varias exportaciones anteriores y los archivos APK, para poder volver atrás siempre.
```

1. En tu teléfono, abre la página de configuración en **Chrome**. Inicia sesión en github.com si te lo pide.
2. Toca **Open my builds** y luego la compilación más reciente con una marca verde.

   ```{admonition} The GitHub app opened instead of Chrome?
   :class: note

   La app de GitHub no puede descargar compilaciones. En la app, abre la compilación más reciente y luego toca **Artifacts ↗**, o toca el icono de compartir arriba y elige **Chrome** (o **Copiar enlace**, y luego pega el enlace en la barra de direcciones de Chrome). La compilación se abre en Chrome: continúa allí con el siguiente paso.

   Para que los enlaces de GitHub no se abran en la app: **Ajustes** de Android → **Aplicaciones** → **GitHub** → **Abrir de forma predeterminada** → desactiva **Abrir enlaces compatibles**.
   ```

   ![Compilación terminada: estado Success y 2 artifacts](../images/Building-the-App/CI/AapsBuilder50_RunSummary.png)

3. Desplázate hacia abajo hasta el resumen de la compilación y toca el enlace **Download AAPS**.

   ![Resumen de la compilación con el enlace Download AAPS](../images/Building-the-App/CI/AapsBuilder51_DownloadLink.png)

   ```{tip}
   Desplázate con el dedo sobre el texto, no sobre el diagrama de los pasos de la compilación: si no, se mueve el diagrama en lugar de la página.
   ```

   También puedes bajar más hasta **Artifacts** y tocar el icono de descarga junto a `aaps-….apk`.

   ![Artifacts con las apps del teléfono y del reloj](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

4. Cuando termine la descarga, abre el menú de Chrome **⋮** → **Descargas**, toca `aaps-….apk` y elige **Instalar**. Si te lo pide, permite instalar apps de esta fuente.

   ![Descargas de Chrome con el APK de AAPS](../images/Building-the-App/CI/AapsBuilder29_Downloads.png)

`aaps-wear-….apk` es la app para el reloj inteligente. Sáltala si no usas uno.

La app se guarda en la página de la compilación durante **14 días**. No aparece en **Code** de tu repositorio. Cópiala a un lugar seguro, fuera de tu teléfono, junto con tus exportaciones de ajustes.

Para más formas de instalar la app, consulta [Transferir e instalar AAPS](TransferringAndInstallingAaps.md).

```{note}
Desde septiembre de 2026, la [verificación de desarrolladores de Android](#android-developer-verification) de Google puede bloquear la instalación del APK al tocar el archivo, según tu país. En esa página se explican soluciones gratuitas.
```

(aaps-builder-google-drive)=

## Paso 6 (opcional) – Guarda también la app en Google Drive

También puedes hacer que cada compilación se guarde en tu Google Drive, en la carpeta `AAPS/<version>`. Esto es opcional: la app siempre está disponible en la página de la compilación.

Necesita un secreto más, `GDRIVE_OAUTH2`. El paso 6 de la página de configuración lo obtiene de Google por ti, en un teléfono o en un ordenador. Así **AAPS** solo puede ver y cambiar los archivos que él mismo crea en tu Google Drive, nada más.

1. En la página de configuración, toca **Connect Google Drive**. Google se abre en una pestaña nueva.

2. Elige tu cuenta de Google y permite el acceso. Si Google dice que la app no está verificada, toca **Advanced** (Configuración avanzada) y luego **Go to …** (Ir a …).

   ![Elegir una cuenta](../images/Building-the-App/CI/AapsBuilder61_GoogleChoose.png)

   ![Continuar](../images/Building-the-App/CI/AapsBuilder63_GoogleContinue.png)

3. Después, la nueva pestaña muestra un error como **This site can't be reached** (No se puede acceder a este sitio web) o **127.0.0.1 refused to connect** (127.0.0.1 ha rechazado la conexión). **Es lo esperado:** la respuesta de Google está en la dirección de esa pestaña. Toca la barra de direcciones y luego el icono de copiar junto a la dirección (en un ordenador: selecciona toda la dirección y cópiala). Empieza por `http://127.0.0.1:47913/`.

   ![No se puede acceder a este sitio web](../images/Building-the-App/CI/AapsBuilder64_GoogleAnswer.png)

   ![Icono de copiar](../images/Building-the-App/CI/AapsBuilder65_CopyAddress.png)

4. Vuelve a la pestaña de la página de configuración en pocos minutos: la respuesta de Google solo es válida durante poco tiempo y una sola vez. Pega la dirección en **Paste the copied address here** y toca **Get GDRIVE_OAUTH2**. La página muestra **GDRIVE_OAUTH2 está listo**.

   ![Dirección pegada](../images/Building-the-App/CI/AapsBuilder67_Pasted.png)

   ![GDRIVE_OAUTH2 está listo](../images/Building-the-App/CI/AapsBuilder68_Ready.png)

5. Toca **Open the secrets page**. Toca **Copy name** y luego pégalo en el campo pequeño **Name** (el nombre es `GDRIVE_OAUTH2`). Toca **Copy secret**, pégalo en el cuadro grande **Secret** y toca **Add secret**.

   ![Añadir el secreto](../images/Building-the-App/CI/AapsBuilder69_AddSecret.png)

Desde la siguiente compilación, los APK también se guardan en Google Drive.

¿Ya tienes un valor `GDRIVE_OAUTH2` del archivo de preparación de los otros métodos de compilación en el navegador? También sirve: añádelo como secreto `GDRIVE_OAUTH2`.

Google quita el acceso si no compilas durante 6 meses o si cambias tu contraseña de Google. Entonces la compilación te lo indica: repite estos pasos. Consulta [El token de actualización de Google ha caducado](#aaps-ci-google-token-expired).

(aaps-builder-updates)=

## Actualizar AAPS

Tu repositorio nunca compila nada por sí solo: tú decides cuándo compilar, qué versión y qué variante. Cuando sale una nueva versión de AAPS:

1. [Haz una copia de seguridad de tus ajustes](#aaps-builder-step5) como se explica en el paso 5.
2. Compila la nueva versión como en el [paso 4](#aaps-builder-step4). Deja `latest` o escribe el número de versión.
3. Descárgala e instálala como en el [paso 5](#aaps-builder-step5).

**Las actualizaciones de los pasos de compilación** te llegan solas: en cada compilación, tu repositorio usa los pasos de compilación que publican los desarrolladores de AAPS en nightscout/aaps-builder. Nada cambia en tu repositorio y no hay ninguna compilación automática.

**Las actualizaciones de tu archivo de workflow** son raras: solo cuando cambia el formulario **Run workflow**, por ejemplo para una nueva variante de compilación, o una vez si tu repositorio se creó con una versión anterior de la página de configuración (un repositorio vacío con un archivo de workflow corto) o con la plantilla antigua. La página [Actualizaciones y cambios de la documentación](../Maintenance/DocumentationUpdate.md) lo indica. Tu secreto `KEYSTORE_SET` se queda como está. En la página de configuración, abre **Updating your copy** (Actualizar tu copia) al final del paso 1:

1. Toca **Open the newest workflow**. En un ordenador, haz clic en el **icono de copiar** («Copy raw file») arriba a la derecha del archivo. En un teléfono, abre en su lugar la **versión de texto plano**, mantén pulsado el texto y luego **Seleccionar todo** y **Copiar**.
2. Toca **Open my workflow file**, luego el menú **⋯** arriba a la derecha del archivo y **Edit file… In place** (en un ordenador, haz clic en el lápiz).
3. Sustituye todo el texto por el workflow copiado (en un teléfono, mantén pulsado: **Seleccionar todo** y luego **Pegar**).
4. Toca **Commit changes…** y luego **Commit changes**.

La primera línea del archivo muestra su versión.

## Solucionando problemas

¿Algo ha salido mal? Consulta [Solución de problemas de AAPS Builder](#aaps-builder-troubleshooting).

```{toctree}
:hidden:

Página de configuración de AAPS Builder <BrowserBuildAapsBuilderSetup.md>
```
