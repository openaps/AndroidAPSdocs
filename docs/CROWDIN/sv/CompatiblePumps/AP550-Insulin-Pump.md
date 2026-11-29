# Insulinpump AP550

_Insulinpump uAP 550S_

_De här instruktionerna gäller för att ställa in AAPS och din pump om du använder uAP 550S. Drivrutinen kommunicerar med pumpen via Bluetooth LE._

Pumpen drivs med vanliga **AAA-batterier**.

(AP550-Insulin-Pump-pairing-pump)=
## Parkoppla pumpen

* På startskärmen i AAPS trycker du på hamburgermenyn uppe till vänster och går till **Konfiguration**.
* Välj **AP550** i avsnittet för pumpar. ![AAPS AP550 i Konfiguration](../images/AP550/configureBuilder.jpg)
* Översiktsskärmen för AP550 öppnas. Tryck på anslutningskortet där det står **”Insulinpumpen är inte parkopplad”**. Du kan också trycka på knappen **”Parkoppla”** längst ned

  ![AAPS AP550-översikt, inte parkopplad](../images/AP550/unbound.jpg)

* Parkopplingsguiden startar. Du kan hitta pumpen på två sätt:

  1. **Sök** – guiden söker efter pumpar i närheten i 15 sekunder och visar dem med namn och serienummer (serienumret står på etiketten på pumpens baksida). Tryck på din pump i listan.
  2. **QR-kod** – tryck på ”Skanna QR-kod” och rikta kameran mot QR-koden på **pumpens baksida**. QR-koden innehåller modell och serienummer. Sedan söker AAPS tills den hittar pumpen med detta serienummer.

  ![Parkopplingsguide för AP550, sökning](../images/AP550/pair.jpg)

* AAPS ansluter till pumpen (”Bluetooth ansluter...”).
* **Ange den 6-siffriga parkopplingskoden som visas på pumpen.** Du måste också bekräfta koden på pumpen. Det fungerar som en vanlig Bluetooth-parkoppling, till exempel mellan telefon och bilstereo. ![AP550, ange parkopplingskoden](../images/AP550/Enter_pairing_code.jpg)
* Om koden är fel kan du försöka en gång till. Efter en andra felaktig kod bryts anslutningen och du börjar om från sökningen.
* När parkopplingen lyckas visas ”Pumpen har parkopplats”. Tryck på OK för att gå tillbaka till översikten.

## Använda pumpen

Standardlösenordet för att öppna menyn på pumpen är **211**.


### Låsa upp pumpen

1. **Dubbeltryck på cirkeln på skärmen** för att väcka skärmen.
2. Tryck på **upplåsningsknappen**.
3. **Svep uppåt** för att låsa upp. ![AP550, lås upp pumpen](../images/AP550/unlock_the_pump.jpg)

### Pumpens knappar

Tabellen nedan visar de vanligaste knapparna på AP550-pumpen och vad varje knapp gör. En skärmbild kan visa flera knappar samtidigt. Då sträcker sig bilden över flera rader och varje knapp har en egen rad med beskrivning.

<table>
  <tr>
    <th>Knapp</th>
    <th>Beskrivning</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="knappar"></td>
    <td>1: Stop pump Injection (stoppa insulintillförseln)</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: basal</td></tr>
  <tr><td>4: Change the infusion set (byt infusionsset)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="knappar"></td>
    <td>1: Settings (inställningar)</td>
  </tr>
  <tr><td>2: History (historik)</td></tr>
  <tr><td>3: Device Info (information om enheten)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="basalmeny"></td>
    <td>1: Normal Basal Rate (normal basaldos)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (tillfällig basaldos)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="knappar"></td>
    <td>1: Ställ in en tillfällig basaldos i procent.</td>
  </tr>
  <tr><td>2: Ställ in en tillfällig basaldos som en dos (U/h)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="knappar"></td>
    <td>1: Manual Bolus (manuell bolus)</td>
  </tr>
  <tr><td>2: Preset Bolus (förinställd bolus)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="knappar"></td>
    <td>1: Alarm (larm)</td>
  </tr>
  <tr><td>2: Time (tid)</td></tr>
  <tr><td>3: Infusion (tillförsel)</td></tr>
  <tr><td>4: Wireless (trådlöst)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="knappar"></td>
    <td>1: Bolus Settings (bolusinställningar)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (gräns för låg reservoar)</td></tr>
  <tr><td>3: Max basal (högsta basal)</td></tr>
  <tr><td>4: Max bolus (högsta bolus)</td></tr>

</table>

### Byta reservoar och infusionsset

Knappen **Change the infusion set** (byt infusionsset) i huvudmenyn används varje gång tillförselslangen måste öppnas. Det finns två situationer:

* insulinet i reservoaren är slut och reservoaren måste bytas mot en ny:

  ![AP550 byta reservoar, steg 1 till 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 byta reservoar, steg 4 till 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 byta reservoar, steg 7 till 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 byta reservoar, steg 10 till 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 byta reservoar, steg 13 och 14](../images/AP550/rewind_change_reservoir_5.jpg)

* infusionssetet (slang och kanyl) måste bytas:

  ![AP550 endast förfyllning, steg 1 till 3](../images/AP550/prime_only_1.jpg)

  ![AP550 endast förfyllning, steg 4 till 6](../images/AP550/prime_only_2.jpg)

  ![AP550 endast förfyllning, steg 7 till 9](../images/AP550/prime_only_3.jpg)

  ![AP550 endast förfyllning, steg 10 till 12](../images/AP550/prime_only_4.jpg)


### Pumpens larm

Pumpen visar en larmskärm när något behöver din uppmärksamhet. Bilden nedan visar larmen så som de ser ut på pumpen, tillsammans med knapparna du kan trycka på. Varje larm förklaras i tabellen.


<table>
  <tr>
    <th>Larm</th>
    <th>Betydelse / vad du ska göra</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="pumpens larm"></td>
    <td><strong>H1 Pump battery empty</strong> – AAA-batterierna är tomma. Byt dem omedelbart.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> – pumpen har upptäckt ett fel på motorn. Sluta använda pumpen och kontakta din leverantör.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> – insulinet är slut. Tillförseln kan inte slutföras.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> – slangen eller kanylen är blockerad. Kontrollera infusionssetet och byt det vid behov.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> – ingen reservoar hittades.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> – slangen har lossnat. Anslut infusionssetet igen eller byt det.</td></tr>
  <tr><td><strong>L3 Low battery</strong> – batterierna är nästan tomma. Byt dem snart.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> – insulinet som finns kvar är under larmgränsen.</td></tr>
</table>

### Pumpens meddelanden

Utöver larm visar pumpen också **meddelanden**: korta skärmar som ber dig bekräfta en åtgärd eller som informerar dig om pumpens status. Tabellen nedan visar varje meddelandeskärm och förklarar vad den betyder.


<table>
  <tr>
    <th>Meddelande</th><th>Betydelse</th>
    <th>Meddelande</th><th>Betydelse</th>
    <th>Meddelande</th><th>Betydelse</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="meddelande 1"></td>
    <td>Enheten har varit avstängd för länge. Ställ in tiden igen.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="meddelande 2"></td>
    <td>Värdet är högre än det högsta tillåtna. Ange värdet igen.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="meddelande 3"></td>
    <td>** U gavs för ** minuter sedan.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="meddelande 4"></td>
    <td>Högst ** U kan ges för den här bolusen.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="meddelande 5"></td>
    <td>Bolusgränsen för 4 timmar har nåtts: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="meddelande 6"></td>
    <td>Bolusgränsen per dag har nåtts: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="meddelande 7"></td>
    <td>Bolusen avbröts. Kontrollera historiken.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="meddelande 8"></td>
    <td>Tillförseln kan inte återupptas så länge det aktuella larmet finns kvar.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="meddelande 9"></td>
    <td>En bolus pågår. Det går inte att byta infusionsset.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="meddelande 10"></td>
    <td>En tillfällig basaldos pågår. Det går inte att byta infusionsset.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="meddelande 11"></td>
    <td>En bolus pågår. Det går inte att ändra.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="meddelande 12"></td>
    <td>En tillfällig basaldos pågår. Det går inte att ändra.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="meddelande 13"></td>
    <td>Dosen är 0. Kan inte ställas in.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="meddelande 14"></td>
    <td>Tillförseln är pausad. Gå till startskärmen för att återuppta tillförseln.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="meddelande 15"></td>
    <td>All tillförsel är pausad. Det går inte att ändra.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="meddelande 16"></td>
    <td>Batteriet är inte nytt.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="meddelande 17"></td>
    <td>Byt batteriet.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="meddelande 18"></td>
    <td>Ställ in tiden igen.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="meddelande 19"></td>
    <td>Ställ in insulinpumpens parametrar igen.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="meddelande 20"></td>
    <td>Det finns en åtgärd som inte är slutförd.</td>
  </tr>
</table>

## Översiktsskärm

Översiktsskärmen för AP550 visar pumpens status:

* Anslutningskortet högst upp: tryck på det för att **ansluta** eller **koppla från**.
* Informationsrader: serienummer, batteri, senast ansluten, U per dag, reservoar, profilens basaldos, basalsteg, bolussteg, firmware, max bolus, max basal.
* **Pumphistorik** – bolusar, tillfälliga basaler, larm, påfyllningar med mera. Den här historiken kommer från själva pumpen och sparas på telefonen.
* **Stoppa insulintillförsel / Återuppta insulintillförsel** – pausa eller återuppta pumpen. AAPS ber dig bekräfta först.
* **Anslutningsstatus** – en lista över tidigare anslutningar och frånkopplingar.
* **Slå på/av pumpljud** – stäng av eller slå på ljudet på pumpen. AAPS ber dig bekräfta först.

## Inställningar

Öppna pumpinställningarna via Konfiguration (kugghjulet bredvid AP550):

* **Visa basal i procent** – pumpen använder tillfälliga basaler i procent (10 % – 300 %). När detta är på skickar och visar AAPS tillfälliga basaler i procent i stället för U/h.
* **Varning för risk för hypoglykemi** – pumpen varnar när ett lågt blodsocker är troligt inom den närmaste tiden. AAPS kontrollerar risken en gång per dag och efter varje bolus.
* **Ta bort parkoppling** – glömmer pumpen.

## Bolusgränser

Pumpen och drivrutinen begränsar hur mycket insulin som kan ges:

* Högsta enskilda bolus – ställs in på pumpen.
* **Total bolusgräns för 4 timmar** – 2× pumpens max bolus.
* **Total bolusgräns per dag** – 4× pumpens max bolus.

AAPS stoppar en bolus som skulle gå över någon av dessa gränser.

## Fel och larm

### Fel under insulintillförsel

Om anslutningen bryts medan en bolus pågår (till exempel om du går iväg från telefonen) visar AAPS ett meddelande om att kommunikationen med pumpen bröts och ber dig att **kontrollera på pumpen hur mycket bolus som faktiskt gavs**. Den verkliga mängden läses från pumpen vid nästa anslutning.

### Felkoder vid tillförsel

När en tillförsel misslyckas rapporterar pumpen en kod. De viktigaste:

| Kod | Betydelse                                                                 |
| --- | ------------------------------------------------------------------------- |
| 01  | Tillförseln pausades manuellt                                             |
| 03  | Fel på pumpens motor                                                      |
| 04  | Pumpbatteriet är tomt                                                     |
| 05  | Gränsen för dygnsdos har nåtts                                            |
| 06  | Ocklusion (slangen är blockerad)                                          |
| 07  | Reservoar tom                                                             |
| 08  | Slangen har lossnat                                                       |
| 09  | Bolusen är större än pumpens högsta tillåtna                              |
| 10  | Lågt batteri – eller så pågår redan en bolus / tillfällig basal på pumpen |
| 12  | Kommunikationsfel, anslut pumpen igen                                     |

### Anslutningsproblem

Medan AAPS försöker nå pumpen påminner den dig med några minuters mellanrum:

1. Kontrollera att pumpen är inom räckhåll.
2. Kontrollera att Bluetooth är på i både pumpen och telefonen.

Om AAPS inte får några blodsockervärden på över 10 minuter visas en avisering (”AAPS har förlorat blodsockerdata”) så att du kan kontrollera anslutningen.

### Basalprofilen stämmer inte

Om basalprofilen i pumpen inte stämmer med profilen i AAPS rapporterar pumpen sin egen dos (till exempel ”pumpens basaldos: 0,80 U/h, ställ in profilen igen”). Skicka din profil från AAPS igen.

## Ta bort parkoppling och byta telefon

* **Ta bort parkoppling** – tryck på ”Ta bort parkoppling” i pumpinställningarna och bekräfta. Drivrutinen glömmer pumpens adress och serienummer. Pumpen förblir parkopplad i Androids Bluetooth-inställningar. Du kan ta bort den där också om du vill.
* **Parkoppla en annan pump** – starta bara parkopplingsguiden igen. När du parkopplar en ny pump ersätts den gamla registreringen, och historiken från den gamla pumpen slås inte ihop med den nya.
* **Byta telefon** – ta bort parkopplingen på den gamla telefonen (eller parkoppla bara igen), [exportera inställningarna](../Maintenance/ExportImportSettings.md) på den gamla telefonen, installera AAPS på den nya telefonen och [importera inställningarna](../Maintenance/ExportImportSettings.md). Om anslutningen inte kommer tillbaka parkopplar du pumpen igen enligt beskrivningen [ovan](#AP550-Insulin-Pump-pairing-pump).

## Resa över tidszoner med AP550

AP550 klarar inte tidsändringar på mer än 24 timmar. Om du reser över tidszoner uppdaterar AAPS pumpens tid vid nästa anslutning efter att telefonens tid har ändrats. Om skillnaden är mer än 24 timmar ber AAPS dig att först kontrollera tiden på telefonen och pumpen.

Tänk på att tidsändringar på pumpen kan ge felaktiga basalposter i pumphistoriken. Se även [Resa över tidszoner med pumpar](#timezone-traveling-with-pumps).