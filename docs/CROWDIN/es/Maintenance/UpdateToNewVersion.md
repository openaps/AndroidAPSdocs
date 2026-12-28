# Actualizar a una nueva versión o rama

## Compílala tú en lugar de descargarla

**AAPS** no está disponible para descargar, debido a la normativa sobre productos sanitarios. Es legal compilar la app para tu propio uso, ¡pero no debes dar una copia a otras personas! Consulta la página de [preguntas frecuentes](../UsefulLinks/FAQ.md) para más detalles.

## Notas importantes

- Actualiza a la nueva versión de **AAPS** lo antes posible cuando salga una nueva versión.
- Cuando haya una nueva versión, recibirás en la propia app **AAPS** un aviso con información sobre la nueva versión.
- La nueva versión también se anunciará en Facebook en el momento de su publicación.
- Tras la publicación, lee con detalle las [notas de la versión](ReleaseNotes.md) y aclara cualquier duda con la comunidad en Facebook o Discord antes de hacer la actualización.
- ¿Actualizas desde **AAPS** 3.x? Lee primero [Qué cambió en AAPS v4](V4Changes.md): ahí están las funciones que se movieron, cambiaron de nombre o se eliminaron.
- No olvides [exportar tus ajustes](ExportImportSettings.md). Si tienes que volver a importarlos después de actualizar (por ejemplo, después de reinstalar con un nuevo almacén de claves), eliges si también se reemplazan los ajustes de la bomba.

## Actualizar AAPS con la compilación en el navegador

¿Ya compilaste tu app AAPS con un navegador? Sigue las instrucciones del método que usaste:

- **AAPS Builder**: compilas desde la página **Build AAPS** de tu repositorio privado (normalmente llamado `my-aaps`) y descargas la app de GitHub. Sigue [Actualizar AAPS con AAPS Builder](#aaps-builder-updates). No hay ningún fork que sincronizar.
- **Fork y archivo de preparación**: ejecutas el workflow **AAPS-CI** en tu propia copia (fork) de AndroidAPS, un repositorio llamado `AndroidAPS` en tu cuenta de GitHub, y la app llega a tu Google Drive. Sigue [Actualizar con un navegador (fork)](./UpdateBrowserBuild.md).

## Actualizar AAPS con Android Studio

Sigue [estas instrucciones](./UpdateComputerBuild.md).

## Actualizar AAPS con la línea de comandos

Usa las [mismas instrucciones](../SettingUpAaps/CLIBuild.md) que cuando compilaste AAPS antes, pero descarga los nuevos cambios con git.

(Update-to-new-version-check-aaps-version-on-phone)=

## Después de actualizar

Estos pasos son los mismos para todos los métodos de compilación. Consulta en las [notas de la versión](../Maintenance/ReleaseNotes.md) si hay instrucciones específicas para después de la actualización.

Después de instalar el nuevo APK:

- puedes comprobar la versión de **AAPS** en tu teléfono abriendo el **menú** (☰) arriba a la izquierda y luego **Acerca de** (como en la captura de pantalla de abajo). Puedes ver la versión actual de **AAPS**;
- si tuviste que desinstalar **AAPS** primero, asegúrate de que has importado tus ajustes; y
- revisa los ajustes de **AAPS** en **Ajustes** y asegúrate de que siguen siendo correctos.

![Diálogo «Acerca de» con la versión de AAPS instalada](../images/update/about_dialog_version.png)