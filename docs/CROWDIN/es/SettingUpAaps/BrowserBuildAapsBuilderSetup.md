(aaps-builder-setup)=

# Página de configuración de AAPS Builder

Compila tu propia app **AAPS** en GitHub. Sin programas que instalar, sin terminal. La primera vez tarda unos 10 minutos; después, tú inicias cada compilación.

Cada paso se explica con más detalle, con capturas de pantalla, en [Compilación en el navegador con AAPS Builder](#aaps-builder). Deja esa página abierta en otra pestaña.

Los botones de abajo abren GitHub en una nueva pestaña de Chrome. Para volver a esta página, toca el botón de pestañas junto a la barra de direcciones de Chrome (el cuadrado con un número) y elige esta página.

(aaps-builder-setup-step1)=

## Paso 1 – Crea tu repositorio privado de compilación

Esto crea tu propia copia privada de AAPS Builder en tu cuenta de GitHub: un repositorio que ya contiene el workflow de compilación. Solo tú puedes verlo, y también las apps que compila. **No** necesitas hacer un fork de AndroidAPS: el código fuente de AAPS se descarga del repositorio oficial de AndroidAPS en cada compilación.

<label class="aapsb-label" for="aapsb-user">Your GitHub username</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

Primero inicia sesión en github.com en este navegador (¿no tienes cuenta? crea una gratis). Después vuelve aquí. Usa tu nombre de usuario (aparece en tu perfil de GitHub), no tu correo electrónico: la página pregunta a GitHub si existe este nombre de usuario.

<label class="aapsb-label" for="aapsb-repo">Name of your repository</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

Deja el nombre propuesto. ¿Ya creaste tu repositorio con otro nombre? Escribe aquí ese nombre exacto.

```{note}
**¿Ya tienes un repositorio de AAPS Builder** (creado con una versión anterior de esta página)? No crees uno nuevo: escribe aquí su nombre exacto, sáltate el botón de abajo y actualiza su workflow una vez: consulta **Updating your copy** (Actualizar tu copia) al final de este paso. Tus secretos se quedan como están.

Si aun así quieres un repositorio nuevo, elige un nombre que todavía no tengas, por ejemplo `my-aaps-2`, y usa el mismo almacén de claves en el paso 2.

No escribas el nombre de tu fork de AndroidAPS: un fork es público y ya compila con su propio workflow **AAPS CI**.
```

Tu repositorio:<code class="aapsb-repoUrl"></code>

Comprueba este nombre antes de usar los botones de abajo: la página recuerda el nombre de tu última visita.

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">Create my private repository</a>

En la página de GitHub que se abre, todo está ya rellenado: la plantilla `nightscout/aaps-builder`, tu cuenta como propietario, el nombre de tu repositorio y **Private**. No cambies nada y deja **Include all branches** sin marcar.

1. Haz clic en el botón verde **Create repository**.
2. GitHub muestra tu nuevo repositorio con una carpeta `.github` y un archivo `README.md`: el workflow de compilación está dentro. Vuelve a esta página para el paso 2.

```{admonition} Your new repository is empty (no files)?
:class: warning

No se creó a partir de la plantilla. Bórralo (**Settings** → final de la página → **Delete this repository**) y luego toca otra vez **Create my private repository**.
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

Ya tienes tu repositorio: cierra la pestaña de GitHub y continúa con esta página. Si tu clave ya está en él, continúa con el [paso 4](#aaps-builder-setup-step4). Consulta la [solución de problemas](#aaps-builder-ts-repo-exists).
```

<div class="admonition dropdown">
<p class="admonition-title">Actualizar tu copia (repositorio de AAPS Builder existente)</p>

Los pasos de compilación se actualizan solos: en cada compilación, tu repositorio usa la versión publicada por los desarrolladores de AAPS en nightscout/aaps-builder, y no cambia nada en tu repositorio. Solo tienes que sustituir tu archivo de workflow cuando lo anuncie [Actualizaciones y cambios de la documentación](../Maintenance/DocumentationUpdate.md) (por ejemplo, para una nueva variante de compilación), o una vez si tu repositorio se creó con una versión anterior de esta página o a partir de la plantilla antigua. Tu secreto `KEYSTORE_SET` se queda como está.

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">Open the newest workflow</a>

   En un ordenador, haz clic en el **icono de copiar** («Copy raw file») arriba a la derecha del archivo. En un teléfono, abre en su lugar la <a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">versión de texto plano</a>, mantén pulsado el texto → **Seleccionar todo** → **Copiar**.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">Open my workflow file</a>

   Abre `.github/workflows/build.yml` en <code class="aapsb-repoUrl"></code>. Toca el menú **⋯** arriba a la derecha del archivo y luego **Edit file… In place** (en un ordenador, haz clic en el lápiz).
3. Sustituye todo el texto por el workflow copiado (en un teléfono: mantén pulsado → **Seleccionar todo** → **Pegar**) y luego haz clic dos veces en **Commit changes…**. La primera línea del archivo muestra su versión.

</div>

(aaps-builder-setup-step2)=

## Paso 2 – Tu clave de firma

La app debe estar firmada con tu propia clave. Usa siempre la misma clave; si no, para actualizar tendrás que desinstalar AAPS (y perder sus ajustes). Elige una de las dos pestañas.

`````{tab-set}

````{tab-item} I already have a keystore
Por ejemplo, de Android Studio (.jks).

<label class="aapsb-label" for="aapsb-ksFile">Keystore file</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">Keystore password</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">Key alias</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> Key password is the same as the keystore password</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">Key password</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">Check and continue</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
````

````{tab-item} Create a new key
¿Compilas AAPS por primera vez? Aquí, en tu navegador, se crea una clave nueva. No se envía nada a ningún sitio.

<label class="aapsb-label" for="aapsb-newPass">Choose a password (at least 8 characters, no accented letters)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">Repeat the password</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">Create key</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**¡Guarda una copia de seguridad de tu clave!**

Descarga el archivo. Guarda juntas estas tres cosas, en un lugar seguro fuera de tu teléfono (por ejemplo, tu propio almacenamiento en la nube):

- el archivo `aaps-keystore.jks`
- tu contraseña
- el alias de la clave: **`key0`**

Necesitarás las tres si alguna vez compilas AAPS de otra forma, por ejemplo con Android Studio.

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">Download backup (aaps-keystore.jks)</button>

</div>
````

`````
(aaps-builder-setup-step3)=
## Paso 3 – Da la clave a tu repositorio
<span id="aapsb-s3wait">Finish step 2 first.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Open the secrets page</a>

   Opens: <code class="aapsb-repoUrl"></code>

   Getting "Page not found" (404)? Primero comprueba que has iniciado sesión en github.com en este navegador: GitHub muestra 404 para los repositorios privados cuando no has iniciado sesión. Si no, tu nombre de usuario o el nombre del repositorio del paso 1 no coinciden con tu repositorio: compruébalos en github.com y escríbelos en el paso 1.
2. Tap "Copy name", then paste it into the small "Name" field: `KEYSTORE_SET`

<button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copy name</button>
3. Tap "Copy secret", then paste the long code into the big "Secret" box: <code id="aapsb-secretPreview"></code>

<button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copy secret</button>
<span class="aapsb-msg" id="aapsb-copyMsg"></span>
The secret is a very long code (thousands of characters), NOT the word KEYSTORE_SET. Copia y pega primero el nombre y después el código largo. 4. Toca «Add secret». Hecho: nunca más tendrás que hacer esto.
(aaps-builder-setup-step4)=
## Paso 4 – Compila la app

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">Open the build page</a>

   Abre: <code class="aapsb-repoUrl"></code>

   ¿Ves «Page not found» (404)? Primero comprueba que has iniciado sesión en github.com en este navegador: GitHub muestra 404 para los repositorios privados cuando no has iniciado sesión. Si no, tu nombre de usuario o el nombre del repositorio del paso 1 no coinciden con tu repositorio: compruébalos en github.com y escríbelos en el paso 1. ¿Se abrió la app de GitHub? Toca «RUN WORKFLOW», comprueba la versión y la variante y toca otra vez «RUN WORKFLOW». Si la app todavía muestra «Nothing to see here», desliza la lista hacia abajo para ver tu compilación.
2. Si te lo pide, haz clic en el botón verde para activar los workflows.
La lista de workflows muestra dos entradas: usa «Build AAPS». Ignora «AAPS Builder»: contiene los pasos de compilación y no tiene el botón «Run workflow».
3. Haz clic en «Run workflow» y luego en el botón verde «Run workflow». «latest» compila la versión más nueva de AAPS. ***consejo:*** *puedes compilar otra versión escribiendo el nombre de su [tag](https://github.com/nightscout/AndroidAPS/tags) en lugar de «latest»*
4. Espera unos 15–30 minutos. Una marca verde significa que ha terminado.
¿Quieres recibir un correo cuando termine la compilación? GitHub solo te envía un correo cuando una compilación falla. Para recibir uno también cuando sale bien: en github.com, abre tu foto de perfil → Settings → Notifications → System → Actions, y desmarca «Only notify for failed workflows».

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. Abre tu repositorio y comprueba que tiene una carpeta `.github` con el archivo `workflows/build.yml`. Si el repositorio está vacío, no se creó a partir de la plantilla: bórralo (**Settings** → final de la página → **Delete this repository**) y repite el [paso 1](#aaps-builder-setup-step1) con el botón.
2. El archivo está ahí, pero GitHub muestra «This workflow does not exist»: consulta la [solución de problemas](#aaps-builder-ts-workflow-not-found).
3. Abre la pestaña Actions. Si dice que los workflows están desactivados, haz clic en el botón verde para activarlos. Luego haz clic en «Build AAPS» en la lista.
```

(aaps-builder-setup-step5)=

## Paso 5 – Instalar en tu teléfono

```{admonition} Before every update: back up your settings!
:class: warning

1. En AAPS: Mantenimiento → Exportar ajustes. (Hazlo de todos modos con regularidad, por ejemplo después de un cambio de perfil o una vez al mes).
2. Copia el archivo exportado FUERA del teléfono, por ejemplo a Google Drive o Dropbox. Una copia de seguridad que solo está en el teléfono se pierde junto con el teléfono.
3. Guarda allí también los archivos APK y varias exportaciones antiguas. Así siempre podrás volver atrás.

[Cómo exportar los ajustes](#ExportImportSettings-Settings-Export) · [Preguntas frecuentes de AAPS: cómo organizar las copias de seguridad](#FAQ-organize-backups)
```

1. Abre esta página en tu teléfono, en el navegador web (Chrome). Inicia sesión en github.com si te lo pide.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">Open my builds</a>

   ¿Se abrió la app de GitHub? No puede descargar compilaciones. En la app, abre la compilación más nueva y toca «Artifacts ↗», o toca el icono de compartir y elige Chrome (o «Copy link» y luego pega el enlace en la barra de direcciones de Chrome). Continúa en Chrome.

   ¿Ves «Page not found» (404)? Primero comprueba que has iniciado sesión en github.com en este navegador: GitHub muestra 404 para los repositorios privados cuando no has iniciado sesión. Si no, tu nombre de usuario o el nombre del repositorio del paso 1 no coinciden con tu repositorio: compruébalos en github.com y escríbelos en el paso 1.

   Para que los enlaces de GitHub no se abran en la app: Ajustes de Android → Aplicaciones → GitHub → Abrir de forma predeterminada → desactiva «Abrir enlaces compatibles».
3. Toca la compilación más nueva con una marca verde ✅.
4. Desplázate hacia abajo hasta el resumen de la compilación y toca el enlace grande «📱 Download AAPS …» (o desplázate más abajo hasta «Artifacts» y toca aaps-….apk). Desplázate con el dedo sobre el texto, no sobre el diagrama de los pasos de compilación.
5. Cuando termine la descarga, toca el archivo y elige Instalar. Si te lo pide, permite instalar apps de esta fuente.
6. aaps-wear-….apk es para un reloj inteligente. Omítelo si no usas uno.

El APK no aparece en «Code» en tu repositorio, solo en la página de la compilación. Se guarda durante 14 días.

¿Nueva versión de AAPS? Haz una copia de seguridad de tus ajustes y luego compílala con el [paso 4](#aaps-builder-setup-step4). Tu repositorio nunca compila nada por sí solo.

(aaps-builder-setup-step6)=

## Paso 6 – Opcional: tener la app en Google Drive

¿Quieres que el APK aparezca en tu Google Drive (guardado para siempre)? Añade un secreto más, GDRIVE_OAUTH2. Esta página lo obtiene de Google por ti. Así AAPS solo puede ver y cambiar los archivos que él mismo crea en tu Google Drive, nada más.

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">Connect Google Drive</a>

   Google se abre en una pestaña nueva. Elige tu cuenta de Google y permite que AAPS vea y cambie sus propios archivos. Si Google dice que la app no está verificada, toca «Advanced» (Configuración avanzada) y luego «Go to …» (Ir a …).
2. Después, la nueva pestaña muestra un error como **«This site can't be reached»** (No se puede acceder a este sitio web) o **«127.0.0.1 refused to connect»** (127.0.0.1 ha rechazado la conexión). **Es lo esperado.** La respuesta de Google está en la dirección de esa pestaña.

   Toca la barra de direcciones de esa pestaña y luego el icono de copiar junto a la dirección (en un ordenador: selecciona toda la dirección y cópiala). Empieza por `http://127.0.0.1:47913/`. Vuelve a esta página en pocos minutos: la respuesta solo es válida durante poco tiempo.
3. <label class="aapsb-label" for="aapsb-googleUrl">Paste the copied address here</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">Get GDRIVE_OAUTH2</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">Open the secrets page</a>

   Abre: <code class="aapsb-repoUrl"></code>

   ¿Ves «Page not found» (404)? Primero comprueba que has iniciado sesión en github.com en este navegador: GitHub muestra 404 para los repositorios privados cuando no has iniciado sesión. Si no, tu nombre de usuario o el nombre del repositorio del paso 1 no coinciden con tu repositorio: compruébalos en github.com y escríbelos en el paso 1.
5. Toca «Copy name» y pégalo en el campo pequeño «Name»: `GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">Copy name</button>
6. Toca «Copy secret» y pega el código en el cuadro grande «Secret»: <code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">Copy secret</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. Toca «Add secret».

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

También sirve un valor de la página de preparación de AAPS de la otra compilación en el navegador: abre la página de secretos, añade el nombre `GDRIVE_OAUTH2` y pega tu valor. Consulta [Guardar las compilaciones en Google Drive](#aaps-builder-google-drive).
```

En la siguiente compilación, los APK también se guardan en Google Drive, en la carpeta AAPS/&lt;version&gt;.

Si no compilas durante 6 meses o cambias tu contraseña de Google, Google quita el acceso. La compilación te lo dirá: entonces repite este paso.

----

Todo en esta página funciona en tu navegador. Tu clave y tus contraseñas nunca se envían a ningún sitio, excepto donde tú mismo las pegas. Solo tu nombre de usuario de GitHub se envía a GitHub, para comprobar que existe. En el paso 6, la respuesta de Google solo se envía a Google, para obtener GDRIVE_OAUTH2. Los desarrolladores de AAPS mantienen el workflow de compilación en [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), basado en AAPS Builder (AGPL-3.0).

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">Código largo copiado: pégalo en el cuadro grande «Secret» y luego toca «Add secret».</span>
- <span data-aapsb-msg="copiedName">Nombre copiado: pégalo en el campo pequeño «Name».</span>
- <span data-aapsb-msg="userOk">✓ Usuario de GitHub encontrado.</span>
- <span data-aapsb-msg="userBad">✗ No hay ningún usuario de GitHub con este nombre. Usa tu nombre de usuario (aparece en tu perfil de GitHub), no tu correo electrónico.</span>
- <span data-aapsb-msg="copiedShort">Copiado ✓</span>
- <span data-aapsb-msg="needUser">Primero escribe tu nombre de usuario de GitHub en el paso 1.</span>
- <span data-aapsb-msg="errPipe">Las contraseñas y el alias no pueden contener el carácter |</span>
- <span data-aapsb-msg="errNoFile">Elige tu archivo de almacén de claves (keystore).</span>
- <span data-aapsb-msg="errEmpty">Rellena la contraseña y el alias.</span>
- <span data-aapsb-msg="errPass">Contraseña del almacén de claves incorrecta.</span>
- <span data-aapsb-msg="errKeyPass">Contraseña de la clave incorrecta.</span>
- <span data-aapsb-msg="errAlias">No se encontró el alias en el almacén de claves. Disponibles: {aliases}</span>
- <span data-aapsb-msg="errFormat">Esto no parece un archivo de almacén de claves.</span>
- <span data-aapsb-msg="okHave">¡Almacén de claves correcto! Continúa con el paso 3.</span>
- <span data-aapsb-msg="okHaveUnchecked">Almacén de claves leído. La contraseña se comprobará cuando compiles. Continúa con el paso 3.</span>
- <span data-aapsb-msg="errShort">La contraseña debe tener al menos 8 caracteres.</span>
- <span data-aapsb-msg="errAscii">Usa solo a–z, A–Z, 0–9 y símbolos como ! ? # – sin espacios, sin letras con tilde y sin |</span>
- <span data-aapsb-msg="errMatch">Las contraseñas no coinciden.</span>
- <span data-aapsb-msg="working">Creando la clave…</span>
- <span data-aapsb-msg="okNew">Clave creada. Descarga abajo la copia de seguridad y luego continúa con el paso 3.</span>
- <span data-aapsb-msg="gNoUrl">Primero pega la dirección completa de la pestaña de Google.</span>
- <span data-aapsb-msg="gNoCode">Esta dirección no contiene ninguna respuesta de Google. Copia la dirección completa de la pestaña que muestra el error, empieza por http://127.0.0.1:47913/</span>
- <span data-aapsb-msg="gDenied">No se permitió el acceso a Google. Toca otra vez «Connect Google Drive» y permite el acceso.</span>
- <span data-aapsb-msg="gOldUrl">Esta dirección es de un intento anterior. Toca otra vez «Connect Google Drive» y usa la nueva dirección.</span>
- <span data-aapsb-msg="gWorking">Preguntando a Google…</span>
- <span data-aapsb-msg="gFailed">Google no lo aceptó ({error}). La respuesta solo es válida unos minutos y una sola vez: toca otra vez «Connect Google Drive».</span>
- <span data-aapsb-msg="gNoRefresh">Google no envió un acceso de larga duración. Toca otra vez «Connect Google Drive».</span>
- <span data-aapsb-msg="gOk">GDRIVE_OAUTH2 está listo. Añádelo abajo como secreto.</span>
- <span data-aapsb-msg="gCopied">Código copiado: pégalo en el cuadro grande «Secret» y luego toca «Add secret».</span>

</div>

<style>
  .rst-content .aapsb-label { display: block; font-weight: 700; margin: 14px 0 4px; }
  .rst-content .aapsb-input { display: block; width: 100%; max-width: 480px; padding: 8px 10px; font: inherit; border: 1px solid #ccc; border-radius: 4px; }
  .rst-content .aapsb-check { display: flex; gap: 8px; align-items: center; margin-top: 10px; }
  .rst-content .aapsb-btn, .rst-content a.aapsb-btn:visited {
    display: inline-block; margin: 4px 0; padding: 8px 16px; border-radius: 4px; border: 1px solid #2980b9; cursor: pointer;
    background: #2980b9; color: #fff; font: inherit; font-weight: 700; text-decoration: none;
  }
  .rst-content .aapsb-btn:hover { background: #1f6391; color: #fff; }
  .rst-content .aapsb-btn.aapsb-secondary, .rst-content a.aapsb-btn.aapsb-secondary:visited { background: transparent; color: #2980b9; }
  .rst-content .aapsb-btn.aapsb-secondary:hover { background: #e7f2fa; }
  .rst-content .aapsb-btn:disabled { opacity: .45; cursor: not-allowed; }
  .rst-content .aapsb-msg { display: inline-block; margin-left: 6px; }
  .rst-content .aapsb-msg.ok { color: #1a7f37; } .rst-content .aapsb-msg.err { color: #cf222e; } .rst-content .aapsb-msg.warn { color: #9a6700; }
  .rst-content .aapsb-box { background: #e7f2fa; border-radius: 4px; padding: 12px 14px; margin: 12px 0; }
  .rst-content section.aapsb-done > h2::after { content: " ✓"; color: #1a7f37; }
  .rst-content [hidden] { display: none !important; }
</style>

<script src="../_static/aaps-builder/aaps-builder.forge.min.js"></script>
<script>
// AAPS Builder setup page logic. Walks the user through creating a private copy of the
// github.com/nightscout/aaps-builder template (the build workflow is in it) and creating the
// KEYSTORE_SET secret. The repository then builds AAPS from the official source,
// github.com/nightscout/AndroidAPS, with GitHub Actions.
//
// The keystore and passwords never leave this browser. The only requests are asking GitHub's
// public API whether the typed username exists (only the name is sent) and, in the optional
// Google Drive step, sending Google's one-time answer to Google's token endpoint. The page's
// Content-Security-Policy (set in docs/shared.conf.py) allows only the AAPS documentation site
// itself, https://api.github.com and https://oauth2.googleapis.com/token.
//
// Based on AAPS Builder by the AAPS Builder authors (github.com/dio99/aaps-builder), GNU Affero
// General Public License v3.0 (AGPL-3.0). Modified for the AAPS documentation: texts in the page
// so they can be translated, workflow maintained in github.com/nightscout/aaps-builder.
// Vendor library: _static/aaps-builder/aaps-builder.forge.min.js = node-forge 1.3.1
// (BSD-3-Clause or GPL-2.0), https://github.com/digitalbazaar/forge, the unmodified
// dist/forge.min.js of the npm package node-forge@1.3.1.
(() => {
  const TEMPLATE = { owner: 'nightscout', name: 'aaps-builder' };
  const REPO_NAME = 'my-aaps';
  const WORKFLOW_PATH = '.github/workflows/build.yml';       // where the template puts it

  const $ = id => document.getElementById('aapsb-' + id);
  // The texts are in the page (hidden list above), so they are translated with it.
  const M = {};
  document.querySelectorAll('[data-aapsb-msg]').forEach(el => { M[el.dataset.aapsbMsg] = el.textContent.trim(); });
  const t = (key, vars = {}) => M[key].replace(/\{(\w+)\}/g, (all, k) => k in vars ? vars[k] : all);
  const store = {
    get: k => { try { return localStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { localStorage.setItem(k, v); } catch {} }
  };
  const done = step => { const el = document.getElementById('aaps-builder-setup-step' + step); if (el) el.closest('section').classList.add('aapsb-done'); };

  // ---------- step 1: links ----------
  const userInput = $('user');
  userInput.value = store.get('ghUser') || '';
  const user = () => userInput.value.trim().replace(/^@/, '');
  const repoInput = $('repo');
  repoInput.value = store.get('ghRepo') || REPO_NAME;
  const repo = () => repoInput.value.trim() || REPO_NAME;

  const LINKS = [
    ['openWorkflowFile', '/blob/HEAD/' + WORKFLOW_PATH],
    ['openSecrets', '/settings/secrets/actions/new'],
    ['openSecrets2', '/settings/secrets/actions/new'],
    ['openActions', '/actions/workflows/build.yml'],
    ['openRuns', '/actions/workflows/build.yml']
  ];

  function updateLinks() {
    const u = user();
    store.set('ghUser', u);
    store.set('ghRepo', repo());
    // GitHub's own "Use this template" page, with its documented prefill parameters: the copy is
    // private and contains the build workflow. owner=@me is the signed-in user.
    const p = new URLSearchParams({ template_owner: TEMPLATE.owner, template_name: TEMPLATE.name,
                                    owner: '@me', name: repo(), visibility: 'private' });
    $('createRepo').href = 'https://github.com/new?' + p;
    document.querySelectorAll('.aapsb-repoUrl').forEach(el => { el.textContent = `github.com/${u || '…'}/${repo()}`; });
    const base = `https://github.com/${encodeURIComponent(u)}/${encodeURIComponent(repo())}`;
    for (const [id, path] of LINKS) $(id).href = u ? base + path : '#aaps-builder-setup-step1';
  }
  userInput.addEventListener('input', updateLinks);
  // Check that the username exists (GitHub's public API, sends only the name)
  let userTimer;
  async function checkUser() {
    const u = user();
    if (!u) { $('userMsg').textContent = ''; return; }
    try {
      const r = await fetch(`https://api.github.com/users/${encodeURIComponent(u)}`);
      if (u !== user()) return;
      if (r.status === 200) msg('userMsg', t('userOk'), 'ok');
      else if (r.status === 404) msg('userMsg', t('userBad'), 'err');
      else $('userMsg').textContent = '';
    } catch { $('userMsg').textContent = ''; }
  }
  userInput.addEventListener('input', () => { clearTimeout(userTimer); userTimer = setTimeout(checkUser, 600); });
  repoInput.addEventListener('input', updateLinks);
  for (const [id] of LINKS) {
    $(id).addEventListener('click', e => { if (!user()) { e.preventDefault(); userInput.focus(); alert(t('needUser')); } });
  }
  $('createRepo').addEventListener('click', () => done(1));

  // ---------- helpers ----------
  const utf8 = s => new TextEncoder().encode(s);
  function bytesToB64(bytes) {
    let s = '';
    for (let i = 0; i < bytes.length; i += 0x8000) s += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
    return btoa(s);
  }
  const binStrToBytes = s => Uint8Array.from(s, c => c.charCodeAt(0));
  const sha1 = async (...parts) => {
    const all = new Uint8Array(parts.reduce((n, p) => n + p.length, 0));
    let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
    return new Uint8Array(await crypto.subtle.digest('SHA-1', all));
  };
  const eq = (a, b) => a.length === b.length && a.every((v, i) => v === b[i]);
  // JKS uses the password as UTF-16BE bytes
  const utf16be = s => { const b = new Uint8Array(s.length * 2); for (let i = 0; i < s.length; i++) { b[2*i] = s.charCodeAt(i) >> 8; b[2*i+1] = s.charCodeAt(i) & 255; } return b; };

  async function copyText(text) {
    try { await navigator.clipboard.writeText(text); }
    catch {
      const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta);
      ta.select(); document.execCommand('copy'); ta.remove();
    }
  }
  function msg(id, text, cls) { const el = $(id); el.className = 'aapsb-msg ' + cls; el.textContent = text; }

  // Step 3 stays hidden until the key is ready. It is a plain list, not a <div>: Crowdin breaks a list
  // in a <div> that stands directly after a heading.
  const step3List = $('openSecrets').closest('ol');
  if (step3List) step3List.hidden = true;

  let secretValue = null;
  function setSecret(ksBytes, storePass, alias, keyPass) {
    const raw = [bytesToB64(ksBytes), storePass, alias, keyPass].join('|');
    secretValue = bytesToB64(utf8(raw));
    $('secretPreview').textContent = secretValue.slice(0, 16) + '…';
    done(2);
    $('s3wait').hidden = true;
    if (step3List) step3List.hidden = false;
  }

  // ---------- step 2a: existing keystore ----------
  function parseJks(bytes) {
    const v = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength);
    if (v.getUint32(0) !== 0xFEEDFEED) return null;
    let o = 12; const n = v.getUint32(8); const entries = [];
    const readUtf = () => { const len = v.getUint16(o); o += 2; const s = new TextDecoder().decode(bytes.subarray(o, o + len)); o += len; return s; };
    const skipCert = () => { if (v.getUint32(4) === 2) readUtf(); const len = v.getUint32(o); o += 4 + len; };
    for (let i = 0; i < n; i++) {
      const tag = v.getUint32(o); o += 4;
      const alias = readUtf(); o += 8;
      if (tag === 1) {
        const len = v.getUint32(o); o += 4;
        const key = bytes.subarray(o, o + len); o += len;
        const chain = v.getUint32(o); o += 4;
        for (let c = 0; c < chain; c++) skipCert();
        entries.push({ alias, key });
      } else { skipCert(); }
    }
    return { entries, body: bytes.subarray(0, o), digest: bytes.subarray(o, o + 20) };
  }

  // Sun JKS KeyProtector: verify key password without fully decrypting
  async function jksKeyPassOk(encKeyInfo, pass) {
    // EncryptedPrivateKeyInfo: SEQ { AlgId, OCTET STRING data }
    const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, encKeyInfo)));
    const data = binStrToBytes(asn.value[1].value);
    const salt = data.subarray(0, 20), enc = data.subarray(20, data.length - 20), check = data.subarray(data.length - 20);
    const pw = utf16be(pass);
    const plain = new Uint8Array(enc.length);
    let d = salt;
    for (let off = 0; off < enc.length; off += 20) {
      d = await sha1(pw, d);
      for (let j = 0; j < 20 && off + j < enc.length; j++) plain[off + j] = enc[off + j] ^ d[j];
    }
    return eq(await sha1(pw, plain), check);
  }

  let haveBytes = null, haveKind = null, haveJks = null;
  $('ksFile').addEventListener('change', async () => {
    const f = $('ksFile').files[0]; $('haveMsg').textContent = '';
    if (!f) return;
    haveBytes = new Uint8Array(await f.arrayBuffer());
    haveJks = null; haveKind = null;
    try { haveJks = parseJks(haveBytes); } catch { haveJks = null; }
    if (haveJks) {
      haveKind = 'jks';
      const sel = $('ksAliasSel');
      sel.innerHTML = '';
      haveJks.entries.forEach(e => sel.add(new Option(e.alias, e.alias)));
      if (haveJks.entries.length > 0) {
        sel.hidden = false; $('ksAlias').hidden = true; $('ksAlias').value = haveJks.entries[0].alias;
        sel.onchange = () => { $('ksAlias').value = sel.value; };
      }
    } else if (haveBytes[0] === 0x30) {
      haveKind = 'p12';
      $('ksAliasSel').hidden = true; $('ksAlias').hidden = false;
    } else {
      msg('haveMsg', t('errFormat'), 'err');
    }
  });
  $('samePass').addEventListener('change', () => { $('keyPassWrap').hidden = $('samePass').checked; });

  $('haveGo').addEventListener('click', async () => {
    const pass = $('ksPass').value, alias = $('ksAlias').value.trim();
    const keyPass = $('samePass').checked ? pass : $('keyPass').value;
    if (!haveBytes) return msg('haveMsg', t('errNoFile'), 'err');
    if (!haveKind) return msg('haveMsg', t('errFormat'), 'err');
    if (!pass || !alias || !keyPass) return msg('haveMsg', t('errEmpty'), 'err');
    if ([pass, alias, keyPass].some(s => s.includes('|'))) return msg('haveMsg', t('errPipe'), 'err');

    try {
      if (haveKind === 'jks') {
        const d = await sha1(utf16be(pass), utf8('Mighty Aphrodite'), haveJks.body);
        if (!eq(d, haveJks.digest)) return msg('haveMsg', t('errPass'), 'err');
        const entry = haveJks.entries.find(e => e.alias.toLowerCase() === alias.toLowerCase());
        if (!entry) return msg('haveMsg', t('errAlias', { aliases: haveJks.entries.map(e => e.alias).join(', ') }), 'err');
        if (!(await jksKeyPassOk(entry.key, keyPass))) return msg('haveMsg', t('errKeyPass'), 'err');
        setSecret(haveBytes, pass, entry.alias, keyPass);
        return msg('haveMsg', t('okHave'), 'ok');
      }
      // PKCS12
      let p12;
      try {
        const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, haveBytes)));
        p12 = forge.pkcs12.pkcs12FromAsn1(asn, pass);
      } catch (e) {
        if (/password|MAC/i.test(String(e && e.message))) return msg('haveMsg', t('errPass'), 'err');
        // Could not parse locally; let the build validate it
        setSecret(haveBytes, pass, alias, keyPass);
        return msg('haveMsg', t('okHaveUnchecked'), 'warn');
      }
      const names = [...new Set(p12.safeContents.flatMap(sc => sc.safeBags.flatMap(b => (b.attributes.friendlyName || []))))];
      if (names.length && !names.some(n => n.toLowerCase() === alias.toLowerCase())) {
        return msg('haveMsg', t('errAlias', { aliases: names.join(', ') }), 'err');
      }
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHave'), 'ok');
    } catch (e) {
      console.error(e);
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHaveUnchecked'), 'warn');
    }
  });

  // ---------- step 2b: new keystore ----------
  // Use the browser's cryptographic RNG for everything forge needs (salts, IVs, serial)
  forge.random.getBytesSync = n => String.fromCharCode.apply(null, crypto.getRandomValues(new Uint8Array(n)));
  forge.random.getBytes = (n, cb) => cb ? cb(null, forge.random.getBytesSync(n)) : forge.random.getBytesSync(n);
  let newKsBytes = null;
  $('newGo').addEventListener('click', async () => {
    const p1 = $('newPass').value, p2 = $('newPass2').value;
    if (p1.length < 8) return msg('newMsg', t('errShort'), 'err');
    if (p1 !== p2) return msg('newMsg', t('errMatch'), 'err');
    if (!/^[\x21-\x7e]+$/.test(p1) || p1.includes('|')) return msg('newMsg', t('errAscii'), 'err');
    $('newGo').disabled = true;
    msg('newMsg', t('working'), '');
    try {
      const kp = await crypto.subtle.generateKey(
        { name: 'RSASSA-PKCS1-v1_5', modulusLength: 2048, publicExponent: new Uint8Array([1, 0, 1]), hash: 'SHA-256' },
        true, ['sign', 'verify']);
      const pkcs8 = new Uint8Array(await crypto.subtle.exportKey('pkcs8', kp.privateKey));
      const key = forge.pki.privateKeyFromAsn1(forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, pkcs8))));
      const cert = forge.pki.createCertificate();
      cert.publicKey = forge.pki.setRsaPublicKey(key.n, key.e);
      cert.serialNumber = '01' + forge.util.bytesToHex(forge.random.getBytesSync(8));
      cert.validity.notBefore = new Date();
      cert.validity.notAfter = new Date(); cert.validity.notAfter.setFullYear(cert.validity.notBefore.getFullYear() + 50);
      const subject = [{ name: 'commonName', value: 'AAPS' }];
      cert.setSubject(subject); cert.setIssuer(subject);
      cert.sign(key, forge.md.sha256.create());
      const asn = forge.pkcs12.toPkcs12Asn1(key, [cert], p1, { algorithm: '3des', friendlyName: 'key0', generateLocalKeyId: true });
      newKsBytes = binStrToBytes(forge.asn1.toDer(asn).getBytes());
      setSecret(newKsBytes, p1, 'key0', p1);
      $('backupBox').hidden = false;
      msg('newMsg', t('okNew'), 'ok');
    } catch (e) {
      console.error(e);
      msg('newMsg', String(e), 'err');
      $('newGo').disabled = false;
    }
  });
  $('downloadKs').addEventListener('click', () => {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([newKsBytes], { type: 'application/octet-stream' }));
    a.download = 'aaps-keystore.jks';
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
  });

  // ---------- step 6: Google Drive access (GDRIVE_OAUTH2) ----------
  // The same Google OAuth client, scope and PKCE flow as the AAPS preparation page
  // (github.com/nightscout/aaps-ci-preparation), so the build workflow reads the value the same
  // way: base64(client_id|refresh_token). Google sends the browser to a loopback address where
  // nothing listens: the tab shows an error, but its address holds the answer. The user copies that
  // address here, and this page sends the code to Google's token endpoint, and nowhere else.
  // The PKCE verifier stays in this tab, so the code is useless to anything else that sees it.
  const GOOGLE_CLIENT_ID = '705061051276-5ssikkg2ag39l7hj9t63saq549n3s2n5.apps.googleusercontent.com';
  const GOOGLE_REDIRECT = 'http://127.0.0.1:47913/aaps-builder';
  const session = {
    get: k => { try { return sessionStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { sessionStorage.setItem(k, v); } catch {} }
  };
  const randomHex = n => [...crypto.getRandomValues(new Uint8Array(n))].map(b => b.toString(16).padStart(2, '0')).join('');
  const b64url = bytes => bytesToB64(bytes).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

  // The link is ready before the tap, so the browser opens it as a normal link and does not
  // block it as a pop-up.
  async function setGoogleLink(verifier, state) {
    const challenge = b64url(new Uint8Array(await crypto.subtle.digest('SHA-256', utf8(verifier))));
    const p = new URLSearchParams({
      client_id: GOOGLE_CLIENT_ID, redirect_uri: GOOGLE_REDIRECT, response_type: 'code',
      scope: 'https://www.googleapis.com/auth/drive.file', access_type: 'offline',
      // consent: Google sends a refresh token only when the user is asked, also after an earlier grant
      prompt: 'consent', code_challenge_method: 'S256', code_challenge: challenge, state
    });
    $('googleAuth').href = 'https://accounts.google.com/o/oauth2/v2/auth?' + p;
  }
  // A new attempt: new verifier and state
  function newGoogleAttempt() {
    const verifier = randomHex(32), state = randomHex(16);
    session.set('gVerifier', verifier);
    session.set('gState', state);
    return setGoogleLink(verifier, state);
  }
  // Keep the attempt of this tab if the page is reloaded while the user is in the Google tab
  if (session.get('gVerifier') && session.get('gState')) setGoogleLink(session.get('gVerifier'), session.get('gState'));
  else newGoogleAttempt();

  let gdriveValue = null;
  $('googleGo').addEventListener('click', async () => {
    const text = $('googleUrl').value.trim();
    if (!text) return msg('googleMsg', t('gNoUrl'), 'err');
    let params;
    try { params = new URL(text).searchParams; } catch { return msg('googleMsg', t('gNoCode'), 'err'); }
    if (params.get('error')) return msg('googleMsg', t('gDenied'), 'err');
    const code = params.get('code');
    if (!code) return msg('googleMsg', t('gNoCode'), 'err');
    if (params.get('state') !== session.get('gState')) return msg('googleMsg', t('gOldUrl'), 'err');
    $('googleGo').disabled = true;
    msg('googleMsg', t('gWorking'), '');
    try {
      const r = await fetch('https://oauth2.googleapis.com/token', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams({
          client_id: GOOGLE_CLIENT_ID, code, code_verifier: session.get('gVerifier'),
          grant_type: 'authorization_code', redirect_uri: GOOGLE_REDIRECT
        })
      });
      const data = await r.json().catch(() => ({}));
      if (!r.ok) {
        msg('googleMsg', t('gFailed', { error: data.error || r.status }), 'err');
        await newGoogleAttempt();
        return;
      }
      if (!data.refresh_token) { msg('googleMsg', t('gNoRefresh'), 'err'); await newGoogleAttempt(); return; }
      gdriveValue = bytesToB64(utf8(GOOGLE_CLIENT_ID + '|' + data.refresh_token));
      $('gdrivePreview').textContent = gdriveValue.slice(0, 16) + '…';
      $('gdriveReady').hidden = false;
      $('googleUrl').value = '';
      msg('googleMsg', t('gOk'), 'ok');
      done(6);
      await newGoogleAttempt();      // the code is used up; a new tap starts a new attempt
    } catch (e) {
      console.error(e);
      msg('googleMsg', t('gFailed', { error: String(e) }), 'err');
    } finally {
      $('googleGo').disabled = false;
    }
  });

  // ---------- step 3 / 6: copy secret names and values ----------
  document.querySelectorAll('[data-aapsb-copy]').forEach(b => b.addEventListener('click', async () => {
    const kind = b.dataset.aapsbCopy;
    const values = { name: 'KEYSTORE_SET', gdrive: 'GDRIVE_OAUTH2', secret: secretValue, gdriveValue };
    await copyText(values[kind]);
    if (kind === 'secret') msg('copyMsg', t('copied'), 'ok');
    if (kind === 'name') msg('copyMsg', t('copiedName'), 'ok');
    if (kind === 'gdriveValue') msg('gdriveCopyMsg', t('gCopied'), 'ok');
    const label = b.textContent;
    b.textContent = t('copiedShort');
    setTimeout(() => { b.textContent = label; }, 2000);
  }));

  updateLinks();
  checkUser();
})();
</script>
