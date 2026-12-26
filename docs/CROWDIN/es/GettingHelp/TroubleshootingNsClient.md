(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Solución de problemas de NSClient

NSClient depende de una comunicación estable con Nightscout. Una conexión inestable conduce a errores de sincronización y un alto consumo de datos.

Si nadie te está siguiendo en Nightscout, puedes optar por pausar NSClient para ahorrar batería o configurarlo para que solo se conecte cuando estés en Wi-Fi y/o durante la carga.

* ¿Cómo detectar una conexión inestable?

Abre la pantalla de NSClient (**Configuración** > **Comunicación** > **NSClientV3** > **Abrir complemento**) y observa el **Estado** y el registro. Mientras se usa un websocket (siempre en **AAPSClient**; en el teléfono principal mientras **Permitir control del cliente** está activado o Nightscout es la fuente de glucosa), el estado debe seguir en «conectado», casi sin mensajes de reconexión en el registro. Sin websocket, el teléfono principal consulta Nightscout cada 5 minutos. Si ves muchas reconexiones, entonces hay un problema.

* Reiniciar

Como primer paso, reinicia Nightscout y después tu teléfono para ver si el problema es permanente.

Si tu Nightscout está alojado en Heroku, puedes reiniciarlo de la siguiente manera: Inicia sesión en Heroku, haz clic en el nombre de tu aplicación de Nightscout, haz clic en el menú 'More' y después en 'Restart all dynos'.

Para otros hosts, por favor sigue la documentación de tu proveedor de alojamiento.

* Problemas con el teléfono

Android puede poner tu teléfono en modo de suspensión. Verifica si tienes una excepción para AAPS en las opciones de energía de tu teléfono, para permitir que se ejecute en segundo plano todo el tiempo.

Vuelve a verificar NSClient cuando estés en una ubicación con una señal de red fuerte.

Intenta con otro teléfono.

* Nightscout

Si tu sitio está alojado en Azure, muchas personas han encontrado que los problemas de conexión han mejorado al cambiar a Heroku.

Una solución temporal para los problemas de conexión en Azure es configurar en la configuración de la aplicación el protocolo HTTP en 2.0 y habilitar Websockets.

    {admonition} El control remoto necesita websockets
    :class: important
    Los websockets son **obligatorios** para el control remoto desde **AAPSClient**, en los dos teléfonos. El teléfono principal solo usa uno mientras **Permitir control del cliente** está activado. Si la conexión websocket se corta una y otra vez, el control remoto no funciona. La sincronización de datos sigue funcionando, pero más despacio. Tu servidor de Nightscout debe admitir websockets.

* No hay lectura de glucosa en sangre de Nightscout

Si **AAPS** se conecta bien a Nightscout pero la glucosa se muestra como N/A: comprueba que **NSClient BG** está seleccionado en **Configuración** → **Fuente de glucosa**. **AAPS** solo toma la glucosa de Nightscout en ese caso.

(troubleshooting-nsclient-full-sync-nothing)=

* La sincronización completa no carga nada, o solo la comida

La **Sincronización completa** solo toma los datos que un máster de **AAPS** escribió en Nightscout (consulta [Qué toma el máster de Nightscout](#client-master-control-hardened-mode)). Si no encuentra esos datos, el registro de NSClient dice «*No records of an AAPS master found, only food is taken*» (no se encontraron registros de un máster de AAPS, solo se toma la comida). Esto pasa cuando tus datos los escribieron otras apps, o se escribieron con la antigua API v1 de Nightscout. Para tomar todo lo que hay en Nightscout, pon un archivo vacío llamado `full_sync_all` (sin extensión) en la subcarpeta `extra` de tu directorio de AAPS (normalmente `AAPS/extra`) e inicia la **Sincronización completa** otra vez. **AAPS** usa el archivo para esta única sincronización completa y después lo borra.

* Si aún recibes un error...

Verifica el tamaño de tu base de datos en MongoDB (o a través del complemento de tamaño de la base de datos en Nightscout). Si estás utilizando el alojamiento gratuito en MongoDB, 496MB significa que está lleno y necesita ser limpiado. [Sigue estas instrucciones de Nightscout para verificar el tamaño de tu base de datos y eliminar datos](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Antes de borrar datos de tu base de datos y si aún no lo has configurado, deberías considerar donar tus datos de AAPS al proyecto Open Humans (para fines de investigación). Las instrucciones están en la [página de configuración de Open Humans](../SupportingAaps/OpenHumans.md).