(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient-Fehlerbehebung

Der NSClient benötigt eine stabile Verbindung mit Nightscout. Instabile Verbindungen führen zu Synchronisationsfehlern und hoher Datennutzung.

Wenn Dir niemand auf Nightscout folgt, kannst Du den NSClient pausieren, um die Akkulaufzeit zu velängern oder Du kannst den NSClient so einstellen, dass er nur bei WLAN-Verbindung und/oder während des Ladevorgangs Daten hochlädt.

* Wie erkenne ich eine instabile Verbindung?

Öffne den NSClient-Bildschirm (**Konfiguration** > **Kommunikation** > **NSClientV3** > **Plugin öffnen**) und beobachte den **Status** und das Log. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Wenn Du viele Wiederverbindungen siehst, liegt ein Problem vor.

* Neustart

Starte als ersten Schritt Nightscout und dann Dein Smartphone neu, um zu sehen, ob das Problem dauerhaft ist.

Wenn Dein Hightscout auf Heroku gehostet ist, kannst Du NS wie folgt neu starten: Melde Dich in Heroku an, klicke auf den Namen Deiner Nightscout App, klicke auf das 'More'- Menü und dann auf 'Restart all dynos'.

Für andere Hosts folge bitte der Dokumentation Deines Hosts.

* Probleme mit dem Smartphone

Android kann dein Smartphone in den Ruhezustand versetzen. Überprüfe, ob Du eine Ausnahme für AndroidAPS im Akku-Manager Deines Smartphones hast, damit die App die ganze Zeit im Hintergrund laufen kann.

Überprüfe den NSClient bei starkem Netzwerksignal (WLAN / mobile Daten).

Probiere ein anderes Smartphone aus.

* Nightscout

Falls Deine Nightscout-Seite bei Azure gehostet wird: Viele Nutzer haben eine Zunahme der Verbindungsprobleme nach dem Wechsel zu Heroku bemerkt.

Ein Workaround für Verbindungsprobleme in Azure ist, in den 'Application settings' das HTTP Protokoll auf 2.0 zu setzen und die 'Websockets' einzuschalten.

    {admonition} Remote-Steuerung braucht Websockets
    :class: important
    Websockets sind für die Remote-Steuerung über **AAPSClient** auf beiden Smartphones **Pflicht**. The main phone uses one only while **Allow client control** is on. Wenn die Websocket-Verbindung immer wieder abbricht, funktioniert die Remote-Steuerung nicht. Die Datensynchronisierung funktioniert noch, aber langsamer. Dein Nightscout-Host muss Websockets unterstützen.

* Keine Blutzuckerwerte von Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Wenn Du immernoch eine Fehlermeldung bekommst...

Überprüfe die Datenbankgröße in MongoDB oder über das Plugin für die Datenbankgröße in Nightscout. Wenn Du die kostenfreie Version von MongoDB nutzt, ist die Datenbank bei 496 MB voll und muss bereinigt werden. [Folge dieser Anleitung von Nightscout, um die Größe Deiner Datenbank zu prüfen und Daten zu löschen](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Bevor Du Deine Datenbank bereinigst und Daten löschst, solltest Du Dir überlegen, diese vorher dem Open Humans Projekt für wissenschaftlich Studien zur Verfügung zu stellen - wenn Du dies noch nicht getan hast. Die Anleitung findest Du auf der [OpenHumans Konfigurationsseite](../SupportingAaps/OpenHumans.md).