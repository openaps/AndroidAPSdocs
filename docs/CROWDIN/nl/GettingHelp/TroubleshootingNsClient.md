(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Problemen met NSClient oplossen

NSClient heeft een stabiele verbinding met Nightscout nodig. Een onstabiele verbinding leidt tot synchronisatiefouten en veel dataverbruik.

Als niemand je volgt via Nightscout, kun je NSClient pauzeren om de batterij te sparen. Je kunt NSClient ook zo instellen dat het alleen verbinding maakt via wifi en/of tijdens het opladen.

* Hoe herken je een onstabiele verbinding?

Open het NSClient-scherm (**Configuratie** > **Communicatie** > **NSClientV3** > **Plug-in openen**) en kijk naar de **Status** en het logboek. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Als je veel nieuwe verbindingen (reconnects) ziet, dan is er een probleem.

* Herstarten

Herstart als eerste stap Nightscout en daarna je telefoon, om te zien of het probleem blijft.

Als je Nightscout op Heroku draait, kun je Nightscout zo herstarten: log in bij Heroku, klik op de naam van je Nightscout-app, klik op het menu 'More' en dan op 'Restart all dynos'.

Voor andere hosts: volg de handleiding van je host.

* Telefoonproblemen

Android kan je telefoon in een slaapstand zetten. Controleer of AAPS een uitzondering heeft in de energie-instellingen van je telefoon, zodat het altijd op de achtergrond mag draaien.

Controleer NSClient opnieuw op een plek met een sterk netwerksignaal.

Probeer een andere telefoon.

* Nightscout

Als je site op Azure draait: veel mensen merkten dat de verbindingsproblemen minder werden na de overstap naar Heroku.

Een oplossing voor verbindingsproblemen in Azure: zet in de Application settings het HTTP-protocol op 2.0 en Websockets op ON

    {admonition} Bediening op afstand heeft websockets nodig
    :class: important
    Websockets zijn **verplicht** voor bediening op afstand vanuit **AAPSClient**, op beide telefoons. The main phone uses one only while **Allow client control** is on. Als de websocket-verbinding steeds wegvalt, werkt bediening op afstand niet. Het synchroniseren van gegevens werkt dan nog wel, maar langzamer. Je Nightscout-host moet websockets ondersteunen.

* Geen BG-waarden van Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Als je nog steeds een foutmelding krijgt...

Controleer de grootte van je database in MongoDB (of via de database size plugin in Nightscout). Als je de gratis versie (free tier) van MongoDB gebruikt, betekent 496MB dat de database vol is en opgeschoond moet worden. [Volg deze Nightscout-instructies om de grootte van je database te controleren en gegevens te verwijderen](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Heb je dit nog niet ingesteld? Overweeg dan om je AAPS-gegevens aan het Open Humans-project te doneren (voor onderzoek), voordat je gegevens uit je database verwijdert. De instructies staan op de pagina [Open Humans Uploader](../SupportingAaps/OpenHumans.md).