(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Resolució de problemes de NSClient

NSClient necessita una comunicació estable amb Nightscout. Una connexió inestable provoca errors de sincronització i un gran consum de dades.

Si ningú no us segueix a Nightscout, podeu posar en pausa NSClient per estalviar bateria, o podeu configurar NSClient perquè només es connecti amb Wi-Fi i/o mentre es carrega.

* Com detectar una connexió inestable?

Obriu la pantalla de NSClient (**Configurador** > **Comunicació** > **NSClientV3** > **Obrir plugin**) i mireu l'**Estat** i el registre. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Si veieu moltes reconnexions, hi ha un problema.

* Reiniciar

Com a primer pas, reinicieu Nightscout i després el telèfon per veure si el problema és permanent.

Si el vostre Nightscout està allotjat a Heroku, podeu reiniciar Nightscout així: inicieu la sessió a Heroku, feu clic al nom de la vostra aplicació de Nightscout, feu clic al menú 'More' i després a 'Restart all dynos'.

Per a altres proveïdors, seguiu la documentació del vostre proveïdor.

* Problemes del telèfon

Android pot posar el telèfon en mode de repòs. Comproveu si teniu una excepció per a AAPS a les opcions d'energia del telèfon, perquè pugui funcionar sempre en segon pla.

Torneu a comprovar NSClient en un lloc amb bon senyal de xarxa.

Proveu amb un altre telèfon.

* Nightscout

Si el vostre lloc està allotjat a Azure, molta gent ha vist que els problemes de connexió han millorat després de passar a Heroku.

Una solució per als problemes de connexió a Azure és posar, a la configuració de l'aplicació (Application settings), el protocol HTTP a 2.0 i Websockets a ON

    {admonition} El control remot necessita websockets
    :class: important
    Els websockets són **obligatoris** per al control remot des d'**AAPSClient**, als dos telèfons. The main phone uses one only while **Allow client control** is on. Si la connexió websocket es talla sovint, el control remot no funciona. La sincronització de dades continua funcionant, però més lentament. El vostre proveïdor de Nightscout ha de permetre websockets.

* No hi ha valors de glucèmia de Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Si encara teniu un error...

Comproveu la mida de la vostra base de dades a MongoDB (o amb el plugin de mida de la base de dades a Nightscout). Si feu servir el nivell gratuït de MongoDB, 496 MB vol dir que està plena i cal netejar-la. [Seguiu aquestes instruccions de Nightscout per comprovar la mida de la base de dades i esborrar dades](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Abans d'esborrar dades de la base de dades, i si encara no ho heu configurat, penseu a donar les vostres dades d'AAPS al projecte Open Humans (per a la recerca). Les instruccions són a la [pàgina de configuració d'Open Humans](../SupportingAaps/OpenHumans.md).