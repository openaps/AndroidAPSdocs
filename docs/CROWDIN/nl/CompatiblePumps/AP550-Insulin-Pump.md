# AP550-insulinepomp

_Insulinepomp uAP 550S_

_Deze instructies zijn voor het instellen van AAPS en je pomp als je de uAP 550S gebruikt. De driver communiceert met de pomp via Bluetooth LE._

De pomp werkt op gewone **AAA-batterijen**.

(AP550-Insulin-Pump-pairing-pump)=
## Koppelen van de pomp

* Druk op het AAPS-startscherm op het hamburgermenu linksboven en ga naar **Configuratie**.
* Kies in het deel Pomp **AP550**. ![AAPS AP550 in Configuratie](../images/AP550/configureBuilder.jpg)
* Het AP550-overzichtsscherm opent. Tik op de verbindingskaart met de tekst **"Insulinepomp niet gekoppeld"**. Je kunt ook op de knop onderaan klikken: **"Koppelen"**

  ![AAPS AP550-overzicht, niet gekoppeld](../images/AP550/unbound.jpg)

* De koppelwizard start. Je kunt de pomp op twee manieren vinden:

  1. **Scannen** — de wizard zoekt 15 seconden naar pompen in de buurt en toont ze met naam en serienummer (het serienummer van de pomp staat op het label op de achterkant). Tik op je pomp in de lijst.
  2. **QR-code** — tik op "QR-code scannen" en richt de camera op de QR-code op de **achterkant van de pomp**. De QR-code bevat het model en het serienummer. AAPS zoekt dan tot het de pomp met dit serienummer vindt.

  ![AP550-koppelwizard, scannen](../images/AP550/pair.jpg)

* AAPS maakt verbinding met de pomp ("Bluetooth maakt verbinding...").
* **Voer de 6-cijferige koppelcode in die de pomp toont.** Je moet de code ook op de pomp bevestigen. Dit werkt als een gewone Bluetooth-koppeling, bijvoorbeeld van een telefoon met een autoradio. ![AP550 koppelcode invoeren](../images/AP550/Enter_pairing_code.jpg)
* Als de code fout is, kun je het nog één keer proberen. Na een tweede foute code wordt de verbinding verbroken en begin je opnieuw bij de stap Scannen.
* Als het koppelen lukt, zie je "Pomp gekoppeld". Druk op OK om terug te gaan naar het overzicht.

## De pomp bedienen

Het standaardwachtwoord om het menu op de pomp te openen is **211**.


### De pomp ontgrendelen

1. **Tik twee keer op de cirkel op het scherm** om het scherm te activeren.
2. Tik op de **ontgrendelknop**.
3. **Veeg omhoog** om te ontgrendelen. ![AP550 pomp ontgrendelen](../images/AP550/unlock_the_pump.jpg)

### Knoppen van de pomp

De tabel hieronder toont de gewone knoppen op de AP550-pomp en wat elke knop doet. Eén schermafbeelding kan meerdere knoppen tegelijk tonen; dan beslaat de afbeelding meerdere rijen en krijgt elke knop een eigen rij met uitleg.

<table>
  <tr>
    <th>Knop</th>
    <th>Beschrijving</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="knoppen"></td>
    <td>1: Stop pump Injection (insulinetoediening stoppen)</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: basal (basaal)</td></tr>
  <tr><td>4: Change the infusion set (infusieset vervangen)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="knoppen"></td>
    <td>1: Settings (instellingen)</td>
  </tr>
  <tr><td>2: History (geschiedenis)</td></tr>
  <tr><td>3: Device Info (apparaatinformatie)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="basaalmenu"></td>
    <td>1: Normal Basal Rate (normale basaalstand)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (tijdelijke basaalstand)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="knoppen"></td>
    <td>1: Een tijdelijke basaalstand instellen als percentage.</td>
  </tr>
  <tr><td>2: Een tijdelijke basaalstand instellen als dosis (E/u)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="knoppen"></td>
    <td>1: Manual Bolus (handmatige bolus)</td>
  </tr>
  <tr><td>2: Preset Bolus (vooraf ingestelde bolus)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="knoppen"></td>
    <td>1: Alarm</td>
  </tr>
  <tr><td>2: Time (tijd)</td></tr>
  <tr><td>3: Infusion (toediening)</td></tr>
  <tr><td>4: Wireless (draadloos)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="knoppen"></td>
    <td>1: Bolus Settings (bolusinstellingen)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (drempel laag reservoirniveau)</td></tr>
  <tr><td>3: Max basal (maximale basaalstand)</td></tr>
  <tr><td>4: Max bolus (maximale bolus)</td></tr>

</table>

### Reservoir en infusieset vervangen

De knop **Change the infusion set** (infusieset vervangen) in het hoofdmenu gebruik je altijd als de toedieningslijn geopend moet worden. Er zijn twee situaties:

* de insuline in het reservoir is op en het reservoir moet door een nieuw reservoir vervangen worden:

  ![AP550 reservoir vervangen, stap 1 tot 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 reservoir vervangen, stap 4 tot 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 reservoir vervangen, stap 7 tot 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 reservoir vervangen, stap 10 tot 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 reservoir vervangen, stap 13 en 14](../images/AP550/rewind_change_reservoir_5.jpg)

* de infusieset (slang en canule) moet vervangen worden:

  ![AP550 alleen vullen, stap 1 tot 3](../images/AP550/prime_only_1.jpg)

  ![AP550 alleen vullen, stap 4 tot 6](../images/AP550/prime_only_2.jpg)

  ![AP550 alleen vullen, stap 7 tot 9](../images/AP550/prime_only_3.jpg)

  ![AP550 alleen vullen, stap 10 tot 12](../images/AP550/prime_only_4.jpg)


### Alarmen van de pomp

De pomp toont een alarmscherm als iets je aandacht nodig heeft. De afbeelding hieronder toont de alarmen zoals ze op de pomp verschijnen, samen met de knoppen waarop je kunt drukken. Elk alarm wordt uitgelegd in de tabel.


<table>
  <tr>
    <th>Alarm</th>
    <th>Betekenis / wat te doen</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmen van de pomp"></td>
    <td><strong>H1 Pump battery empty</strong> (pompbatterij leeg) — de AAA-batterijen zijn leeg. Vervang ze meteen.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (storing pompmotor) — de pomp heeft een fout in de motor gevonden. Stop met het gebruik van de pomp en neem contact op met je leverancier.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (insuline op) — De insuline is op. De toediening kan niet worden afgemaakt.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (verstopping) — de slang of de canule is verstopt. Controleer de infusieset en vervang die als dat nodig is.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (reservoir leeg) — Geen reservoir gevonden.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (slang los) — de slang is losgeraakt. Sluit de infusieset opnieuw aan of vervang hem.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (batterij bijna leeg) — de batterijen zijn bijna leeg. Vervang ze binnenkort.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (te weinig insuline) — De resterende insuline is onder de alarmdrempel.</td></tr>
</table>

### Berichten van de pomp

Naast alarmen toont de pomp ook **berichten**: korte schermen die je vragen om een actie te bevestigen, of die je informeren over de toestand van de pomp. De tabel hieronder toont elk berichtscherm en legt uit wat het betekent.


<table>
  <tr>
    <th>Bericht</th><th>Betekenis</th>
    <th>Bericht</th><th>Betekenis</th>
    <th>Bericht</th><th>Betekenis</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="bericht 1"></td>
    <td>Het apparaat is te lang uitgeschakeld geweest. Stel de tijd opnieuw in.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="bericht 2"></td>
    <td>De waarde is hoger dan het maximum. Voer de waarde opnieuw in.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="bericht 3"></td>
    <td>** E ** minuten geleden toegediend.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="bericht 4"></td>
    <td>Voor deze bolus kan maximaal ** E worden toegediend.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="bericht 5"></td>
    <td>De boluslimiet voor 4 uur is bereikt: ** E.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="bericht 6"></td>
    <td>De dagelijkse boluslimiet is bereikt: ** E.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="bericht 7"></td>
    <td>Bolus afgebroken. Controleer de registratie.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="bericht 8"></td>
    <td>De toediening kan niet worden hervat zolang dit alarm actief is.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="bericht 9"></td>
    <td>Bolus bezig. De infusieset vervangen is niet toegestaan.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="bericht 10"></td>
    <td>Tijdelijke basaalstand bezig. De infusieset vervangen is niet toegestaan.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="bericht 11"></td>
    <td>Bolus bezig. Wijzigen is niet toegestaan.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="bericht 12"></td>
    <td>Tijdelijke basaalstand bezig. Wijzigen is niet toegestaan.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="bericht 13"></td>
    <td>De dosis is 0. Kan niet worden ingesteld.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="bericht 14"></td>
    <td>Toediening gepauzeerd. Ga naar het startscherm om de toediening te hervatten.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="bericht 15"></td>
    <td>Alle toedieningen zijn gepauzeerd. Wijzigen is niet toegestaan.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="bericht 16"></td>
    <td>Geen nieuwe batterij.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="bericht 17"></td>
    <td>Vervang de batterij.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="bericht 18"></td>
    <td>Stel de tijd opnieuw in.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="bericht 19"></td>
    <td>Stel de parameters van de insulinepomp opnieuw in.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="bericht 20"></td>
    <td>Er is een handeling die niet is afgemaakt.</td>
  </tr>
</table>

## Overzichtsscherm

Het AP550-overzichtsscherm toont de toestand van de pomp:

* Verbindingskaart bovenaan: tik erop om te **verbinden** of de **verbinding te verbreken**.
* Informatierijen: serienummer, batterij, laatste verbinding, dagtotaal, reservoir, basisbasaalstand, basaalstap, bolusstap, firmware, maximale bolus, maximale basaalstand.
* **Pompgeschiedenis** — bolussen, tijdelijke basaalstanden, alarmen, vullingen van het reservoir en meer. Deze geschiedenis komt van de pomp zelf en blijft op de telefoon.
* **Stop pomptoediening / Hervat pomptoediening** — onderbreek of hervat de pomp. AAPS vraagt je eerst om te bevestigen.
* **Verbindingsstatus** — een lijst van eerdere momenten van verbinden en verbinding verbreken.
* **Zet pompgeluid aan/uit** — zet het geluid van de pomp uit of weer aan. AAPS vraagt je eerst om te bevestigen.

## Instellingen

Open de pompinstellingen via Configuratie (tandwiel naast AP550):

* **Toon basaal als percentage** — de pomp gebruikt tijdelijke basaalstanden in procenten (10%–300%). Als dit aan staat, stuurt en toont AAPS tijdelijke basaalstanden als percentage in plaats van in E/u.
* **Waarschuwing hypoglykemierisico** — de pomp waarschuwt als een lage glucose in de nabije toekomst waarschijnlijk is. AAPS controleert het risico één keer per dag en na elke bolus.
* **Ontkoppelen** — vergeet de pomp.

## Boluslimieten

De pomp en de driver beperken hoeveel insuline gegeven kan worden:

* Maximale enkele bolus — ingesteld op de pomp.
* **Totale boluslimiet per 4 uur** — 2× de maximale bolus van de pomp.
* **Totale boluslimiet per dag** — 4× de maximale bolus van de pomp.

AAPS blokkeert een bolus die boven een van deze limieten zou komen.

## Fouten en alarmen

### Fouten tijdens insulinetoediening

Als de verbinding wegvalt terwijl een bolus loopt (bijvoorbeeld omdat je bij de telefoon wegloopt), toont AAPS een bericht dat de communicatie met de pomp verloren is, en vraagt het je om **op de pomp te controleren hoeveel bolus echt is toegediend**. De echte hoeveelheid wordt bij de volgende verbinding uit de pomp gelezen.

### Foutcodes bij toediening

Als een toediening mislukt, meldt de pomp een code. De belangrijkste:

| Code | Betekenis                                                                          |
| ---- | ---------------------------------------------------------------------------------- |
| 01   | Toediening handmatig gepauzeerd                                                    |
| 03   | Storing pompmotor                                                                  |
| 04   | Pompbatterij leeg                                                                  |
| 05   | Dagelijkse dosislimiet bereikt                                                     |
| 06   | Verstopping (slang van de pomp verstopt)                                           |
| 07   | Reservoir leeg                                                                     |
| 08   | Slang los                                                                          |
| 09   | Bolus boven het maximum van de pomp                                                |
| 10   | Batterij bijna leeg — of er loopt al een bolus / tijdelijke basaalstand op de pomp |
| 12   | Communicatiefout, verbind de pomp opnieuw                                          |

### Verbindingsproblemen

Terwijl AAPS de pomp probeert te bereiken, herinnert het je om de paar minuten:

1. Controleer of de pomp binnen bereik is.
2. Controleer of Bluetooth op de pomp en op de telefoon aan staat.

Als AAPS meer dan 10 minuten geen bloedglucosegegevens ontvangt, toont het een melding ("AAPS-bloedglucosegegevens verloren"), zodat je de verbinding kunt controleren.

### Basaalprofiel komt niet overeen

Als het basaalprofiel op de pomp niet overeenkomt met het profiel in AAPS, meldt de pomp zijn eigen basaalstand (bijvoorbeeld "basaalstand pomp: 0,80 E/u, stel het profiel opnieuw in"). Stuur je profiel opnieuw vanuit AAPS.

## Ontkoppelen en van telefoon wisselen

* **Ontkoppelen** — druk in de pompinstellingen op "Ontkoppelen" en bevestig. De driver vergeet het adres en het serienummer van de pomp. De pomp blijft gekoppeld in de Bluetooth-instellingen van Android; je kunt hem daar ook verwijderen als je wilt.
* **Een andere pomp koppelen** — start gewoon de koppelwizard opnieuw. Het koppelen van een nieuwe pomp vervangt de oude registratie, en de geschiedenis van de oude pomp wordt niet samengevoegd.
* **Van telefoon wisselen** — ontkoppel op de oude telefoon (of koppel gewoon opnieuw), [exporteer dan de instellingen](../Maintenance/ExportImportSettings.md) op de oude telefoon, installeer AAPS op de nieuwe telefoon en [importeer de instellingen](../Maintenance/ExportImportSettings.md). Als de verbinding niet terugkomt, koppel de pomp dan opnieuw zoals [hierboven](#AP550-Insulin-Pump-pairing-pump) beschreven.

## Wisselen van tijdzone met de AP550

De AP550 ondersteunt geen tijdwijzigingen van meer dan 24 uur. Als je door tijdzones reist, past AAPS de tijd van de pomp aan bij de eerste verbinding nadat de tijd van de telefoon is veranderd. Als het verschil meer dan 24 uur is, vraagt AAPS je om eerst de tijd op de telefoon en op de pomp te controleren.

Houd er rekening mee dat tijdverschuivingen op de pomp foute basaalregistraties in de pompgeschiedenis kunnen geven. Zie ook [Wisselen van tijdzone met pompen](#timezone-traveling-with-pumps).