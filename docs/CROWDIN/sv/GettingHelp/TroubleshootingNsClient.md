(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Felsökning av NSClient

NSClient behöver en stabil kommunikation med Nightscout. En instabil anslutning leder till synkroniseringsfel och hög dataförbrukning.

Om ingen följer dig på Nightscout kan du pausa NSClient för att spara batteri. Du kan också ställa in NSClient så att den bara ansluter via Wi-Fi och/eller under laddning.

* Hur upptäcker man en instabil anslutning?

Öppna skärmen för NSClient (**Konfiguration** > **Kommunikation** > **NSClientV3** > **Öppna plugin**) och titta på **Status** och loggen. Medan en websocket används (alltid på **AAPSClient**; på huvudtelefonen medan **Tillåt klientstyrning** är på eller Nightscout är BG-källa) ska statusen förbli "connected" (ansluten), med nästan inga meddelanden om återanslutning i loggen. Utan websocket kontrollerar huvudtelefonen Nightscout var 5:e minut. Om du ser många återanslutningar finns det ett problem.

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
    Websockets är **obligatoriska** för fjärrstyrning från **AAPSClient**, på båda telefonerna. Huvudtelefonen använder en bara medan **Tillåt klientstyrning** är på. Om websocket-anslutningen hela tiden bryts fungerar inte fjärrstyrningen. Datasynkroniseringen fungerar fortfarande, men långsammare. Din värdtjänst för Nightscout måste ha stöd för websockets.

* Inga BG-värden från Nightscout

Om **AAPS** ansluter till Nightscout korrekt men BG visas som N/A: kontrollera att **NSClient BG** är valt i **Konfiguration** → **BG-källa**. **AAPS** hämtar BG från Nightscout bara då.

(troubleshooting-nsclient-full-sync-nothing)=

* Full synkronisering hämtar ingenting, eller bara mat

**Full synkronisering** hämtar bara de data som en **AAPS**-huvudenhet har skrivit till Nightscout (se [Vad huvudenheten hämtar från Nightscout](#client-master-control-hardened-mode)). Om den inte hittar några sådana data säger NSClient-loggen "*No records of an AAPS master found, only food is taken*" (inga poster från en AAPS-huvudenhet hittades, bara mat hämtas). Detta händer när dina data har skrivits av andra appar, eller via det gamla Nightscout API v1. För att hämta allt som finns i Nightscout lägger du en tom fil med namnet `full_sync_all` (utan filändelse) i undermappen `extra` i din AAPS-mapp (vanligtvis `AAPS/extra`) och startar **Full synkronisering** igen. **AAPS** använder filen för just den här fulla synkroniseringen och tar sedan bort den.

* Om du fortfarande får ett fel...

Kontrollera storleken på din databas i MongoDB (eller med pluginet för databasstorlek i Nightscout). Om du använder gratisnivån i MongoDB betyder 496 MB att databasen är full och måste rensas. [Följ dessa instruktioner från Nightscout för att kontrollera storleken på databasen och rensa bort data](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Innan du rensar data från databasen bör du överväga att donera dina AAPS-data till projektet Open Humans (för forskning), om du inte redan har ställt in det. Instruktionerna finns på [sidan om konfiguration av OpenHumans](../SupportingAaps/OpenHumans.md).