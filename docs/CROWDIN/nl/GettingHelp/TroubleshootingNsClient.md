(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Problemen met NSClient oplossen

NSClient heeft een stabiele verbinding met Nightscout nodig. Een onstabiele verbinding leidt tot synchronisatiefouten en veel dataverbruik.

Als niemand je volgt via Nightscout, kun je NSClient pauzeren om de batterij te sparen. Je kunt NSClient ook zo instellen dat het alleen verbinding maakt via wifi en/of tijdens het opladen.

* Hoe herken je een onstabiele verbinding?

Open het NSClient-scherm (**Configuratie** > **Communicatie** > **NSClientV3** > **Plug-in openen**) en kijk naar de **Status** en het logboek. Zolang een websocket wordt gebruikt (altijd op **AAPSClient**; op de mastertelefoon zolang **Sta bediening door clients toe** aan staat of Nightscout de BG-bron is), moet de status "connected" blijven, met bijna geen meldingen over opnieuw verbinden in het logboek. Zonder websocket controleert de mastertelefoon Nightscout elke 5 minuten. Als je veel nieuwe verbindingen (reconnects) ziet, dan is er een probleem.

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
    Websockets zijn **verplicht** voor bediening op afstand vanuit **AAPSClient**, op beide telefoons. De mastertelefoon gebruikt er alleen een zolang **Sta bediening door clients toe** aan staat. Als de websocket-verbinding steeds wegvalt, werkt bediening op afstand niet. Het synchroniseren van gegevens werkt dan nog wel, maar langzamer. Je Nightscout-host moet websockets ondersteunen.

* Geen BG-waarden van Nightscout

Als **AAPS** goed verbinding maakt met Nightscout maar de BG als N/A wordt getoond: controleer of **NSClient BG** is geselecteerd in **Configuratie** → **BG-bron**. Alleen dan neemt **AAPS** de BG over van Nightscout.

(troubleshooting-nsclient-full-sync-nothing)=

* Volledige synchronisatie laadt niets, of alleen voeding

**Volledige synchronisatie** neemt alleen de gegevens over die een **AAPS**-master naar Nightscout heeft geschreven (zie [Wat de master van Nightscout overneemt](#client-master-control-hardened-mode)). Als er geen zulke gegevens worden gevonden, staat in het NSClient-logboek "*No records of an AAPS master found, only food is taken*". Dit gebeurt als je gegevens door andere apps zijn geschreven, of via de oude Nightscout-API v1. Om alles over te nemen wat in Nightscout staat, zet je een leeg bestand met de naam `full_sync_all` (zonder bestandsextensie) in de submap `extra` van je AAPS-map (meestal `AAPS/extra`) en start je **Volledige synchronisatie** opnieuw. **AAPS** gebruikt het bestand voor deze ene volledige synchronisatie en verwijdert het daarna.

* Als je nog steeds een foutmelding krijgt...

Controleer de grootte van je database in MongoDB (of via de database size plugin in Nightscout). Als je de gratis versie (free tier) van MongoDB gebruikt, betekent 496MB dat de database vol is en opgeschoond moet worden. [Volg deze Nightscout-instructies om de grootte van je database te controleren en gegevens te verwijderen](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Heb je dit nog niet ingesteld? Overweeg dan om je AAPS-gegevens aan het Open Humans-project te doneren (voor onderzoek), voordat je gegevens uit je database verwijdert. De instructies staan op de pagina [Open Humans Uploader](../SupportingAaps/OpenHumans.md).