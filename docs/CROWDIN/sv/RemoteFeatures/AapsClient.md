(aapsclient-app)=
# Appen AAPSClient

**AAPSClient** är tillbehörsappen till **AAPS**: en hjälpapp för en andra telefon – oftast en anhörigs – som **följer** personen som använder **AAPS**. Från och med **AAPS** version 4 kan den anhöriga också **styra** loopen på distans med signerade kommandon. Båda telefonerna kommunicerar via din **Nightscout**-webbplats. Det behövs ingen direkt anslutning mellan telefonerna.

```{admonition} Wording used on this page
:class: note
- **Klient** = en telefon som kör **AAPSClient**.
- **Huvudenhet** = **AAPS**-huvudtelefonen som har pumpen och kör loopen.
```

```{admonition} Which devices can run AAPSClient?
:class: note
Från och med **AAPS** version 4 körs **AAPSClient** på Android-telefoner och surfplattor, på klockor med Wear OS och på datorer (Windows, Mac och Linux). På en iPhone finns det ingen färdig fil att ladda ned: du bygger appen själv. Se [tabellen med nedladdningar per enhet](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## Vad AAPSClient är (och inte är)

**AAPSClient** ser ut och känns som **AAPS**, men har **ingen egen loop**:

- Den innehåller **ingen APS-algoritm**, inga **Mål** och **inga pumpdrivrutiner** – den doserar aldrig själv.
- De plugins som bara används av huvudappen (**SMS-kommunikation**, **Tidepool**, **Open Humans**) finns inte heller med.
- Det den *innehåller*: synkronisering med **NSClientV3**, plugins för BG-källor, sändning till **xDrip+** och kopplingarna till **Wear OS** / **Garmin** – allt som behövs för att följa och vidarebefordra kommandon. En **Garmin**-klocka som är ansluten till en klient kan visa data, men kolhydrater som den skickar registreras inte och den kan inte koppla från eller återansluta pumpen: klienten visar ett meddelande, och du anger dem i stället i **AAPS**.

Allt som du startar från **AAPSClient** kontrolleras, begränsas, bekräftas och **utförs av huvudenheten** (telefonen med pumpen). Sidan [Styrning huvudenhet ↔ klient](ClientMasterControl.md) förklarar hur detta fungerar: hur du parkopplar de två telefonerna, hur huvudenheten skriver bekräftelsetexten som du ser, hur en bolus som startas på klienten ges och vad som händer när huvudenheten är offline.

## Versioner: AAPSClient, AAPSClient2 och AAPSClient3

Upp till tre klientappar kan installeras sida vid sida på samma följartelefon, och var och en följer en **annan** person: **AAPSClient** (gul uggleikon), **AAPSClient2** (blå uggla) och – nytt i **AAPS** version 4 – **AAPSClient3** (grön uggla). De fungerar på exakt samma sätt. Bara namnet och färgen skiljer sig (appikonen, widgetens bakgrund och statusavsnittet på huvudskärmen), så att du kan skilja dem åt. Varje app är parkopplad med sin egen huvudenhet. Se [Om AAPSClient, AAPSClient2 och AAPSClient3](#remotecontrol-aapsclient-versions) för mer information.

(aapsclient-platforms)=
## Skaffa appen

Alla färdiga filer finns i listan *Assets* för den senaste versionen på [GitHub](https://github.com/nightscout/AndroidAPS/releases/) (klicka på *Assets* längst ned i versionen för att visa listan). I tabellen står *x.y.z* för versionsnumret. Välj den fil som passar din enhet:

| Enhet                            | Fil att ladda ned                   | Anteckningar                                                                                                                                                                                         |
| -------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android-telefon eller surfplatta | `app-aapsclient-release_x.y.z.apk`  | Installera den som huvudappen: se [Hämta och installera AAPSClient](#RemoteControl_aapsclient) och [Överföra och installera AAPS på din telefon](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Klocka med Wear OS               | `wear-aapsclient-release_x.y.z.apk` | Hör ihop med appen AAPSClient på telefonen. Se [Smartklocka med Wear OS](../WearOS/WearOsSmartwatch.md).                                                                                             |
| Windows-dator                    | `AAPSClient-x.y.z.msi`              | Öppna filen för att installera.                                                                                                                                                                      |
| Mac                              | `AAPSClient-x.y.z.dmg`              | Se anmärkningen om macOS under tabellen.                                                                                                                                                             |
| Linux (Debian, Ubuntu)           | `aapsclient_x.y.z_amd64.deb`        | Installera den med din pakethanterare.                                                                                                                                                               |
| iPhone                           | inga                                | Det finns ingen version i App Store och ingen fil att ladda ned. Du bygger appen själv, se [AAPSClient på en iPhone](#aapsclient-iphone).                                                            |

**Följer du två personer?** Varje fil ovan finns också som *aapsclient2* / *AAPSClient2*. Det är en andra klientapp som installeras bredvid den första, så att en enhet kan följa två personer (se [Om AAPSClient, AAPSClient2 och AAPSClient3](#remotecontrol-aapsclient-versions)). **AAPSClient3** finns inte bland filerna i versionen: bygg den själv ([byggvarianter](#browserbuild-variant)).

**Filer som du inte ska använda:** filerna för *pumpcontrol* (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) är inte en klient. Hoppa över dem.

**Mac: första starten.** Appen är inte notariserad av Apple, så macOS blockerar den första gången du öppnar den. Klicka på *Done* (Klar), öppna sedan *System Settings → Privacy & Security* (Systeminställningar → Integritet och säkerhet), scrolla ned och klicka på *Open Anyway* (Öppna ändå).

**Dator: så ansluter du.** En dator har ingen kamera, så QR-koden kan inte skannas. Ställ in **Nightscout** i klienten, lägg sedan till klienten med en **PIN-kod** på huvudenheten och skriv in den 8-siffriga PIN-koden i klienten (**Parkoppla med huvudenheten**). Se [Parkoppla med huvudenheten](#aapsclient-pairing-with-the-master).

**Samma version överallt.** Huvudenheten och alla dess klienter måste köra samma version av **AAPS**. När du uppdaterar huvudenheten ska du också uppdatera klienterna.

(aapsclient-iphone)=
### AAPSClient på en iPhone

Det finns ingen **AAPSClient** i App Store och ingen färdig fil att ladda ned, så du bygger appen själv:

- Du behöver en Mac med **Xcode** och ett utvecklarkonto hos Apple.
- Projektet är mappen `ios` i [AndroidAPS-repot på GitHub](https://github.com/nightscout/AndroidAPS/tree/master/ios).
- Ett bygge för en riktig iPhone signeras med ditt eget utvecklarteam hos Apple. Ett bygge för iPhone-simulatorn behöver inget sådant.
- Det finns ingen steg-för-steg-guide än. Den här sidan uppdateras när det finns en.

iPhone-versionen parkopplas med huvudenheten på samma sätt som de andra. Till skillnad från datorversionerna kan iPhone skanna huvudenhetens QR-kod med kameran.

## Första start: en kortare installationsguide

Vid första starten kör **AAPSClient** samma **Installationsguide** som du känner igen från **AAPS**, men med mycket färre steg – på en följartelefon ställer du inte in profil, insulin, pump, APS eller mål:

1. **Välkommen**, **licensavtal**, **behörigheter** och **huvudlösenord** – samma som i huvudappen, se [Installationsguiden i AAPS](../SettingUpAaps/SetupWizard.md).
2. Klienten frågar **inte** efter **enheter** eller **LÅG-/HÖG-markeringar**: den hämtar dem från huvudtelefonen så snart den är ansluten till Nightscout. Du kan se dem senare i **Inställningar**, där en liten **telefonikon** visar att de är [synkroniserade med huvudtelefonen](#client-master-config-prefs). De kan bara redigeras när huvudenheten går att nå.
3. **Ställ in från huvudenheten** — på huvudenheten öppnar du **Hantera → Auktoriserade klienter**, slår på **Tillåt klientstyrning**, lägger till den här telefonen med en **QR-kod** och trycker på **Skanna QR-kod** här. En enda skanning ställer in Nightscout med en egen token för den här telefonen och, om koden även parkopplar, parkopplas också telefonen. Telefonen tar också det namn som den lades till med på huvudenheten som sitt instansnamn (bokstäver med accenter blir vanliga bokstäver, ”Miloš” blir ”Milos”). **När koden har skannats är installationen klar**: guiden stängs, eftersom nästa steg bara skulle visa vad koden har gjort. Hoppa över detta steg om du inte har någon QR-kod. (Inte på en dator: den har ingen kamera, se [Skaffa appen](#aapsclient-platforms).)

   ![Steget Ställ in från huvudenheten med knappen Skanna QR-kod](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **Kommunikation** – listan med plugins visar bara det som en följare behöver (NSClientV3, xDrip+, Klocka (Wear), Externa hjälpappar, Garmin). Om du inte har skannat en QR-kod aktiverar du **NSClientV3** och anger **samma Nightscout-URL** som på huvudtelefonen och en åtkomsttoken — precis som beskrivs i [Synkronisering](#RemoteControl_aapsclient). **AAPSClient** använder alltid en websocket, vilket fjärrstyrning kräver.

   ![Steget Kommunikation på klienten](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Parkoppla med huvudenheten** – detta steg finns **bara** på klienten. Det ansluter den här enheten till huvudenheten via den säkra kommandokanalen med PIN-koden, och tar det namn som telefonen lades till med på huvudenheten, på samma sätt som QR-koden. **När parkopplingen är klar är installationen klar.** Du kan också hoppa över steget och parkoppla när som helst senare via **Hantera → Parkoppla med huvudenheten**.

   ![Steget Parkoppla med huvudenheten i klientens guide](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Vem använder den här telefonen?** – bara om du inte parkopplade i guiden: namnet på personen som använder den här telefonen. Namnet skiljer den här instansen från andra i rapporter och vid synkronisering.

(aapsclient-pairing-with-the-master)=

## Parkoppla med huvudenheten

På **huvudenheten** öppnar du **Hantera → Auktoriserade klienter**, slår på **Tillåt klientstyrning** (den är av som standard) och lägger till en klient. Det finns två sätt att parkoppla:

- **Med en QR-kod** (snabbast, om telefonen har en kamera): skanna koden i guidesteget ”**Ställ in från huvudenheten**” eller via **Hantera → Parkoppla med huvudenheten → Skanna QR-kod**, och bekräfta med ”**Använd**”. Det ställer också in Nightscout.
- **Med PIN-koden**: öppna guidesteget ovan på **klienten** (eller **Hantera → Parkoppla med huvudenheten**), skriv in engångs-PIN-koden som visas på huvudenheten och tryck på ”**Parkoppla**”. Klienten visar sedan vem den kommer att lita på – bekräfta med ”**Parkoppla**”:

![Bekräftelse på klienten innan parkopplingen slutförs](../images/v4/AapsClient/aapsclient_pair_confirm.png)

Om du parkopplar från guiden avslutas installationen när parkopplingen har lyckats, och huvudskärmen öppnas. På huvudenheten visas klienten som **Aktiv** i listan [Auktoriserade klienter](#client_master_master_setup). Därefter visar **Hantera → Parkoppla med huvudenheten** "*Redan parkopplad*" och telefonens roll:

![Hantera → Parkoppla med huvudenheten på en parkopplad klient: Redan parkopplad, Roll: Vårdgivare](../images/v4/ClientMaster/pair_with_master_client.png) Hela parkopplingen, säkerhetsdetaljer och felsökning finns på [Styrning huvudenhet ↔ klient](#client_master_client_setup).

Efter parkopplingen får klienten en egen Nightscout-token från huvudenheten (om huvudenheten har en administratörstoken), med bara de rättigheter som en klient behöver, och slutar använda den token som du kanske har angett. **AAPSClient** skriver aldrig själv behandlingar eller BG till Nightscout: allt den gör skickas till huvudenheten, som skriver det. Se [Klientens egen Nightscout-token](#client-master-control-own-token).

Huvudenheten bestämmer vad den här telefonen får göra med hjälp av dess **[roll](#client-master-control-roles)** (Skrivskyddad, Måltider, Vårdgivare eller Administratör). **Hantera → Parkoppla med huvudenheten** visar telefonens roll.

## Huvudskärmen

Klientens huvudskärm speglar loopen som den följer:

![Huvudskärmen i AAPSClient](../images/v4/AapsClient/aapsclient_home.png)

- **BG, grafer, IOB/COB och profil** kommer från Nightscout, precis som huvudenheten laddade upp dem.
- **Loopstatusen** som visas är **huvudenhetens** (en klient har ingen egen loop). Until the client has received the master's running mode from Nightscout, the profile pill shows a **question mark** (unknown) in place of the running mode.
- **Statuskortet** visar reservoar och batteri för **pumpen som följs** och uppladdarens batteri, hämtade från enhetsstatusen i Nightscout – en klient har ingen pump, så det finns ingen lokal pumpstatus och ingen pumphantering någonstans i appen.
- Det nedre fältet visar **Behandlingar**, **Scener** och **Hantera** när klienten är parkopplad (bara **Hantera** före parkopplingen) – det finns inga flikar för pump eller mål.

## Behandlingar och åtgärder

Allt under **Hantera** fungerar som i huvudappen, med en viktig skillnad: på en klient är åtgärder som skulle ändra behandlingen (bolus, kolhydrater, tillfälliga målvärden, scener …) **dolda tills enheten är parkopplad**, och när den är parkopplad **skickas de vidare till huvudenheten** för bekräftelse och utförande – se [Använda fjärrstyrning](#client-master-control).

Posten **Profil** är undantaget: den visas även på en klient som **inte är parkopplad**, men öppnas **skrivskyddad** – klienten visar de profiler som den får via Nightscout (den behöver dem för sina egna beräkningar), utan knappar för att redigera eller aktivera. När klienten är **parkopplad** synkroniseras profillistan med huvudenheten, och du kan redigera och aktivera profiler från klienten som vilken annan fjärråtgärd som helst.

På en klient som **inte är parkopplad** visar **Hantera** bara **Profil** och **Parkoppla med huvudenheten**:

![Skärmen Hantera på en klient som inte är parkopplad: bara Profil och Parkoppla med huvudenheten](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

Den röda banderollen ”*Huvudenheten kan inte nås. Redigering är inaktiverad tills anslutningen är återställd.*” visas också på en klient som inte är parkopplad. Det är normalt: det finns ännu ingen huvudenhet att nå. Banderollen försvinner när klienten är parkopplad och huvudenheten är online.

När klienten är parkopplad visas behandlingsåtgärderna:

![Skärmen Hantera på en parkopplad klient, med posten Parkoppla med huvudenheten](../images/v4/AapsClient/aapsclient_manage.png)

Det finns **ingen post för Pump** – en klient har ingen pump.

Om huvudenheten inte går att nå visas samma banderoll på en parkopplad klient: behandlingsåtgärderna är nedtonade, och allt du försöker göra stoppas innan det skickas. Klienten märker att huvudenheten är offline när du försöker göra en åtgärd, och aktiverar åtgärderna igen när huvudenheten är online igen.

![Skärmen Hantera på en parkopplad klient medan huvudenheten är offline: åtgärderna är nedtonade under banderollen](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Inställningar som synkroniseras med huvudenheten

Den aktiva **konfigurationen** av plugins och många **inställningar** hålls synkroniserade mellan huvudenheten och dess parkopplade klienter. Synkroniserade poster är markerade med en liten **telefonikon** och är inaktiverade (med banderollen ”*Huvudenhet kan inte nås*”) medan huvudenheten inte går att nå. Detta beskrivs i [Ändra konfiguration och inställningar](#client-master-config-prefs).

## AAPSClient på en smartklocka

En klocka med Wear OS kan parkopplas med **klient**-telefonen. Klockans åtgärder skickas via klienten till huvudenheten. Se [Wear OS](../WearOS/WearOsSmartwatch.md) och [alternativen för smartklockor under fjärrstyrning](#RemoteControl_smartwatches).
