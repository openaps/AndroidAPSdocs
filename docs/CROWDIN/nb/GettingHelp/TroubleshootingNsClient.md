(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Feilsøking av NSClient

NSClient er avhengig av stabil kommunikasjon med Nightscout. En ustabil tilkobling gir synkroniseringsfeil og høyt dataforbruk.

Hvis ingen følger deg på Nightscout, kan du velge å sette NSClient på pause for å spare batteri, eller du kan sette opp NSClient slik at den bare kobler til når du er på Wi-Fi og/eller under lading.

* Hvordan oppdage en ustabil tilkobling?

Åpne NSClient-skjermen (**Konfigurasjon** > **Kommunikasjon** > **NSClientV3** > **Åpne plugin**) og følg med på **Status** og loggen. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Hvis du ser mange gjentilkoblinger, er det et problem.

* Start på nytt

Som et første steg starter du Nightscout på nytt, og deretter telefonen, for å se om problemet er varig.

Hvis Nightscout er hostet på Heroku, kan du starte Nightscout på nytt slik: logg inn på Heroku, klikk på navnet på nightscout-appen din, klikk på menyen «More» og så på «Restart all dynos».

For andre leverandører følger du leverandørens egen veiledning.

* Problemer med telefonen

Android kan sette telefonen din i hvilemodus. Sjekk at du har et unntak for AAPS i telefonens strøminnstillinger, slik at den alltid får kjøre i bakgrunnen.

Sjekk NSClient igjen når du er et sted med sterkt nettverkssignal.

Prøv en annen telefon.

* Nightscout

Hvis siden din er hostet på Azure, har mange opplevd at tilkoblingsproblemene ble bedre etter at de flyttet til Heroku.

En løsning på tilkoblingsproblemer i Azure er å sette HTTP protocol til 2.0 og Websockets til ON under Application settings

    {admonition} Fjernstyring trenger websockets
    :class: important
    Websockets er **påkrevd** for fjernstyring fra **AAPSClient**, på begge telefonene. The main phone uses one only while **Allow client control** is on. Hvis websocket-tilkoblingen stadig faller ut, virker ikke fjernstyringen. Synkronisering av data virker fortsatt, men langsommere. Nightscout-verten din må støtte websockets.

* Ingen BS-måling fra Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Hvis du fortsatt får en feil ...

Sjekk størrelsen på databasen din i MongoDB (eller via pluginen for databasestørrelse i nightscout). Hvis du bruker gratisnivået i MongoDB, betyr 496 MB at den er full og må ryddes opp i. [Følg disse instruksjonene fra Nightscout for å sjekke størrelsen på databasen og rydde ut data](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Før du rydder data ut av databasen, og hvis du ikke allerede har satt det opp, bør du vurdere å donere AAPS-dataene dine til Open Humans-prosjektet (til forskning). Instruksjonene finner du på [siden om oppsett av Open Humans](../SupportingAaps/OpenHumans.md).