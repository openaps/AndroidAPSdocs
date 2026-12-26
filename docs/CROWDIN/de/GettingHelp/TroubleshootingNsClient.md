(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient-Fehlerbehebung

Der NSClient benötigt eine stabile Verbindung mit Nightscout. Instabile Verbindungen führen zu Synchronisationsfehlern und hoher Datennutzung.

Wenn Dir niemand auf Nightscout folgt, kannst Du den NSClient pausieren, um die Akkulaufzeit zu velängern oder Du kannst den NSClient so einstellen, dass er nur bei WLAN-Verbindung und/oder während des Ladevorgangs Daten hochlädt.

* Wie erkenne ich eine instabile Verbindung?

Öffne den NSClient-Bildschirm (**Konfiguration** > **Kommunikation** > **NSClientV3** > **Plugin öffnen**) und beobachte den **Status** und das Log. Solange ein Websocket genutzt wird (immer bei **AAPSClient**; auf dem Haupt-Smartphone, solange **Client-Steuerung erlauben** eingeschaltet ist oder Nightscout die BZ-Quelle ist), sollte der Status „connected“ bleiben, mit fast keinen Meldungen über Neuverbindungen im Protokoll. Ohne Websocket fragt das Haupt-Smartphone Nightscout alle 5 Minuten ab. Wenn Du viele Wiederverbindungen siehst, liegt ein Problem vor.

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
    Websockets sind für die Remote-Steuerung über **AAPSClient** auf beiden Smartphones **Pflicht**. Das Haupt-Smartphone nutzt einen nur, solange **Client-Steuerung erlauben** eingeschaltet ist. Wenn die Websocket-Verbindung immer wieder abbricht, funktioniert die Remote-Steuerung nicht. Die Datensynchronisierung funktioniert noch, aber langsamer. Dein Nightscout-Host muss Websockets unterstützen.

* Keine Blutzuckerwerte von Nightscout

Wenn sich **AAPS** korrekt mit Nightscout verbindet, der BZ aber als N/A angezeigt wird: Prüfe, ob in **Konfiguration** → **BZ-Quelle** **Nightscout-Client BZ** ausgewählt ist. Nur dann übernimmt **AAPS** den BZ aus Nightscout.

(troubleshooting-nsclient-full-sync-nothing)=

* Die vollständige Synchronisierung lädt nichts oder nur Lebensmittel

**Vollständige Synchronisierung** übernimmt nur die Daten, die ein **AAPS**-Master in Nightscout geschrieben hat (siehe [Was der Master aus Nightscout übernimmt](#client-master-control-hardened-mode)). Findet sie keine solchen Daten, steht im NSClient-Protokoll „*No records of an AAPS master found, only food is taken*“. Das passiert, wenn Deine Daten von anderen Apps oder über die alte Nightscout-API v1 geschrieben wurden. Um alles zu übernehmen, was in Nightscout steht, lege eine leere Datei mit dem Namen `full_sync_all` (ohne Dateiendung) in den Unterordner `extra` Deines AAPS-Verzeichnisses (meist `AAPS/extra`) und starte **Vollständige Synchronisierung** erneut. **AAPS** nutzt die Datei für diese eine vollständige Synchronisierung und löscht sie danach.

* Wenn Du immernoch eine Fehlermeldung bekommst...

Überprüfe die Datenbankgröße in MongoDB oder über das Plugin für die Datenbankgröße in Nightscout. Wenn Du die kostenfreie Version von MongoDB nutzt, ist die Datenbank bei 496 MB voll und muss bereinigt werden. [Folge dieser Anleitung von Nightscout, um die Größe Deiner Datenbank zu prüfen und Daten zu löschen](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Bevor Du Deine Datenbank bereinigst und Daten löschst, solltest Du Dir überlegen, diese vorher dem Open Humans Projekt für wissenschaftlich Studien zur Verfügung zu stellen - wenn Du dies noch nicht getan hast. Die Anleitung findest Du auf der [OpenHumans Konfigurationsseite](../SupportingAaps/OpenHumans.md).