(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Solución de problemas de NSClient

NSClient depende de una comunicación estable con Nightscout. Una conexión inestable conduce a errores de sincronización y un alto consumo de datos.

Si nadie te está siguiendo en Nightscout, puedes optar por pausar NSClient para ahorrar batería o configurarlo para que solo se conecte cuando estés en Wi-Fi y/o durante la carga.

* ¿Cómo detectar una conexión inestable?

Abre la pantalla de NSClient (**Configuración** > **Comunicación** > **NSClientV3** > **Abrir complemento**) y observa el **Estado** y el registro. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Si ves muchas reconexiones, entonces hay un problema.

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
    Los websockets son **obligatorios** para el control remoto desde **AAPSClient**, en los dos teléfonos. The main phone uses one only while **Allow client control** is on. Si la conexión websocket se corta una y otra vez, el control remoto no funciona. La sincronización de datos sigue funcionando, pero más despacio. Tu servidor de Nightscout debe admitir websockets.

* No hay lectura de glucosa en sangre de Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Si aún recibes un error...

Verifica el tamaño de tu base de datos en MongoDB (o a través del complemento de tamaño de la base de datos en Nightscout). Si estás utilizando el alojamiento gratuito en MongoDB, 496MB significa que está lleno y necesita ser limpiado. [Sigue estas instrucciones de Nightscout para verificar el tamaño de tu base de datos y eliminar datos](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Antes de borrar datos de tu base de datos y si aún no lo has configurado, deberías considerar donar tus datos de AAPS al proyecto Open Humans (para fines de investigación). Las instrucciones están en la [página de configuración de Open Humans](../SupportingAaps/OpenHumans.md).