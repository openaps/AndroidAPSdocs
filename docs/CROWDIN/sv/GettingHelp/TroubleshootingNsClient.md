(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Felsökning av NSClient

NSClient behöver en stabil kommunikation med Nightscout. En instabil anslutning leder till synkroniseringsfel och hög dataförbrukning.

Om ingen följer dig på Nightscout kan du pausa NSClient för att spara batteri. Du kan också ställa in NSClient så att den bara ansluter via Wi-Fi och/eller under laddning.

* Hur upptäcker man en instabil anslutning?

Öppna skärmen för NSClient (**Konfiguration** > **Kommunikation** > **NSClientV3** > **Öppna plugin**) och titta på **Status** och loggen. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Om du ser många återanslutningar finns det ett problem.

* Starta om

Som ett första steg: starta om Nightscout och sedan telefonen för att se om problemet finns kvar.

Om din Nightscout körs på Heroku kan du starta om Nightscout så här: logga in på Heroku, klicka på namnet på din Nightscout-app, klicka på menyn 'More' och sedan på 'Restart all dynos'.

För andra värdtjänster: följ dokumentationen från din värdtjänst.

* Problem med telefonen

Android kan sätta telefonen i viloläge. Kontrollera att AAPS har ett undantag i telefonens energiinställningar, så att appen alltid får köras i bakgrunden.

Kontrollera NSClient igen på en plats med stark nätverkssignal.

Prova en annan telefon.

* Nightscout

Om din webbplats körs på Azure har många märkt att anslutningsproblemen blev mindre efter flytten till Heroku.

En tillfällig lösning på anslutningsproblem i Azure är att i Application settings ställa in HTTP protocol på 2.0 och Websockets på ON

    {admonition} Fjärrstyrning kräver websockets
    :class: important
    Websockets är **obligatoriska** för fjärrstyrning från **AAPSClient**, på båda telefonerna. The main phone uses one only while **Allow client control** is on. Om websocket-anslutningen hela tiden bryts fungerar inte fjärrstyrningen. Datasynkroniseringen fungerar fortfarande, men långsammare. Din värdtjänst för Nightscout måste ha stöd för websockets.

* Inga BG-värden från Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Om du fortfarande får ett fel...

Kontrollera storleken på din databas i MongoDB (eller med pluginet för databasstorlek i Nightscout). Om du använder gratisnivån i MongoDB betyder 496 MB att databasen är full och måste rensas. [Följ dessa instruktioner från Nightscout för att kontrollera storleken på databasen och rensa bort data](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Innan du rensar data från databasen bör du överväga att donera dina AAPS-data till projektet Open Humans (för forskning), om du inte redan har ställt in det. Instruktionerna finns på [sidan om konfiguration av OpenHumans](../SupportingAaps/OpenHumans.md).