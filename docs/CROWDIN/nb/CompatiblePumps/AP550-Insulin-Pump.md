# AP550 insulinpumpe

_Insulinpumpe uAP 550S_

_Denne veiledningen viser hvordan du setter opp AAPS og pumpen din hvis du bruker uAP 550S. Driveren kommuniserer med pumpen via Bluetooth LE._

Pumpen bruker vanlige **AAA-batterier**.

(AP550-Insulin-Pump-pairing-pump)=
## Sammenkobling med pumpen

* På hovedskjermen i AAPS trykker du på menyen (☰) øverst til venstre og går til **Konfigurasjon**.
* Velg **AP550** i pumpedelen. ![AP550 i Konfigurasjon i AAPS](../images/AP550/configureBuilder.jpg)
* Oversikten for AP550 åpnes. Trykk på tilkoblingskortet der det står **«Insulinpumpen er ikke koblet sammen»**. Du kan også trykke på knappen **«Koble sammen»** nederst

  ![AP550-oversikten i AAPS, ikke sammenkoblet](../images/AP550/unbound.jpg)

* Veiviseren for sammenkobling starter. Du kan finne pumpen på to måter:

  1. **Søk** – veiviseren søker etter pumper i nærheten i 15 sekunder og viser dem med navn og serienummer (serienummeret til pumpen står på etiketten på baksiden). Trykk på pumpen din i listen.
  2. **QR-kode** – trykk på «Skann QR-kode» og rett kameraet mot QR-koden på **baksiden av pumpen**. QR-koden inneholder modell og serienummer. AAPS søker så til den finner pumpen med dette serienummeret.

  ![Veiviseren for sammenkobling av AP550, søk](../images/AP550/pair.jpg)

* AAPS kobler til pumpen («Bluetooth kobler til ...»).
* **Skriv inn den 6-sifrede sammenkoblingskoden som vises på pumpen.** Du må også bekrefte koden på pumpen. Dette fungerer som en vanlig Bluetooth-sammenkobling, for eksempel mellom telefon og bilstereo. ![AP550, skriv inn sammenkoblingskoden](../images/AP550/Enter_pairing_code.jpg)
* Hvis koden er feil, kan du prøve én gang til. Etter den andre feile koden brytes forbindelsen, og du må begynne på nytt fra søketrinnet.
* Når sammenkoblingen er vellykket, ser du «Pumpen er sammenkoblet». Trykk på OK for å gå tilbake til oversikten.

## Bruke pumpen

Standardpassordet for å åpne menyen på pumpen er **211**.


### Låse opp pumpen

1. **Dobbelttrykk på sirkelen på skjermen** for å vekke skjermen.
2. Trykk på **opplåsingsknappen**.
3. **Sveip opp** for å låse opp. ![AP550, lås opp pumpen](../images/AP550/unlock_the_pump.jpg)

### Knapper på pumpen

Tabellen nedenfor viser de vanligste knappene på AP550-pumpen og hva hver av dem gjør. Ett skjermbilde kan vise flere knapper samtidig. Da går bildet over flere rader, og hver knapp har sin egen rad med beskrivelse.

<table>
  <tr>
    <th>Knapp</th>
    <th>Beskrivelse</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="knapper"></td>
    <td>1: Stop pump Injection (stopp insulintilførselen)</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: basal</td></tr>
  <tr><td>4: Change the infusion set (bytt infusjonssett)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="knapper"></td>
    <td>1: Settings (innstillinger)</td>
  </tr>
  <tr><td>2: History (historikk)</td></tr>
  <tr><td>3: Device Info (enhetsinformasjon)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="basalmenyen"></td>
    <td>1: Normal Basal Rate (normal basaldose)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (midlertidig basaldose)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="knapper"></td>
    <td>1: Still inn en midlertidig basaldose i prosent.</td>
  </tr>
  <tr><td>2: Still inn en midlertidig basaldose som dose (E/t)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="knapper"></td>
    <td>1: Manual Bolus (manuell bolus)</td>
  </tr>
  <tr><td>2: Preset Bolus (forhåndsinnstilt bolus)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="knapper"></td>
    <td>1: Alarm</td>
  </tr>
  <tr><td>2: Time (tid)</td></tr>
  <tr><td>3: Infusion (infusjon)</td></tr>
  <tr><td>4: Wireless (trådløs)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="knapper"></td>
    <td>1: Bolus Settings (bolusinnstillinger)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (grense for lavt reservoar)</td></tr>
  <tr><td>3: Max basal (maks basal)</td></tr>
  <tr><td>4: Max bolus (maks bolus)</td></tr>

</table>

### Bytte reservoar og infusjonssett

Knappen **Change the infusion set** (bytt infusjonssett) i hovedmenyen brukes hver gang leveringslinjen må åpnes. Det finnes to situasjoner:

* insulinet i reservoaret er brukt opp, og reservoaret må byttes med et nytt:

  ![AP550 bytte reservoar, trinn 1 til 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 bytte reservoar, trinn 4 til 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 bytte reservoar, trinn 7 til 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 bytte reservoar, trinn 10 til 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 bytte reservoar, trinn 13 og 14](../images/AP550/rewind_change_reservoir_5.jpg)

* infusjonssettet (slange og kanyle) må byttes:

  ![AP550 bare fylling (priming), trinn 1 til 3](../images/AP550/prime_only_1.jpg)

  ![AP550 bare fylling (priming), trinn 4 til 6](../images/AP550/prime_only_2.jpg)

  ![AP550 bare fylling (priming), trinn 7 til 9](../images/AP550/prime_only_3.jpg)

  ![AP550 bare fylling (priming), trinn 10 til 12](../images/AP550/prime_only_4.jpg)


### Alarmer på pumpen

Pumpen viser en alarmskjerm når noe trenger oppmerksomheten din. Bildet nedenfor viser alarmene slik de vises på pumpen, sammen med knappene du kan trykke på. Hver alarm er forklart i tabellen.


<table>
  <tr>
    <th>Alarm</th>
    <th>Betydning / hva du skal gjøre</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmer på pumpen"></td>
    <td><strong>H1 Pump battery empty</strong> – AAA-batteriene er tomme. Bytt dem straks.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> – pumpen har oppdaget en feil på motoren. Slutt å bruke pumpen, og kontakt leverandøren din.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> – insulinet er brukt opp. Leveringen kan ikke fullføres.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> – slangen eller kanylen er blokkert. Kontroller infusjonssettet, og bytt det om nødvendig.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> – ingen reservoar funnet.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> – slangen har løsnet. Koble til infusjonssettet igjen, eller bytt det.</td></tr>
  <tr><td><strong>L3 Low battery</strong> – batteriene er nesten tomme. Bytt dem snart.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> – insulinet som er igjen, er under alarmgrensen.</td></tr>
</table>

### Meldinger på pumpen

I tillegg til alarmer viser pumpen også **meldinger**: korte skjermbilder som ber deg bekrefte en handling, eller som forteller deg om tilstanden til pumpen. Tabellen nedenfor viser hver meldingsskjerm og forklarer hva den betyr.


<table>
  <tr>
    <th>Melding</th><th>Betydning</th>
    <th>Melding</th><th>Betydning</th>
    <th>Melding</th><th>Betydning</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="melding 1"></td>
    <td>Enheten har vært slått av for lenge. Still inn tiden på nytt.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="melding 2"></td>
    <td>Verdien er større enn maksimum. Skriv inn på nytt.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="melding 3"></td>
    <td>Ga ** E for ** minutter siden.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="melding 4"></td>
    <td>Maksimalt ** E kan gis for denne bolusen.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="melding 5"></td>
    <td>Bolusgrensen for 4 timer er nådd: ** E.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="melding 6"></td>
    <td>Den daglige bolusgrensen er nådd: ** E.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="melding 7"></td>
    <td>Bolusen ble avbrutt. Kontroller registreringen.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="melding 8"></td>
    <td>Infusjonen kan ikke gjenopptas mens den nåværende alarmen er aktiv.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="melding 9"></td>
    <td>Bolus pågår. Det er ikke tillatt å bytte infusjonssett.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="melding 10"></td>
    <td>Midlertidig basaldose pågår. Det er ikke tillatt å bytte infusjonssett.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="melding 11"></td>
    <td>Bolus pågår. Redigering er ikke tillatt.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="melding 12"></td>
    <td>Midlertidig basaldose pågår. Redigering er ikke tillatt.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="melding 13"></td>
    <td>Dosen er 0. Kan ikke stilles inn.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="melding 14"></td>
    <td>Infusjonen er pauset. Gå til startskjermen for å gjenoppta infusjonen.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="melding 15"></td>
    <td>All infusjon er pauset. Redigering er ikke tillatt.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="melding 16"></td>
    <td>Ikke et nytt batteri.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="melding 17"></td>
    <td>Bytt batteriet.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="melding 18"></td>
    <td>Still inn tiden på nytt.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="melding 19"></td>
    <td>Still inn parameterne for insulinpumpen på nytt.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="melding 20"></td>
    <td>Det finnes en operasjon som ikke er fullført.</td>
  </tr>
</table>

## Oversiktsskjermen

Oversiktsskjermen for AP550 viser tilstanden til pumpen:

* Tilkoblingskortet øverst: trykk på det for å **koble til** eller **koble fra**.
* Informasjonsrader: serienummer, batteri, siste tilkobling, daglige enheter, reservoar, profilens basaldose, basaltrinn, bolustrinn, fastvare, maks bolus, maks basal.
* **Pumpehistorikk** – boluser, midlertidige basaler, alarmer, påfyllinger og mer. Denne historikken kommer fra selve pumpen og blir lagret på telefonen.
* **Stopp insulintilførsel / Gjenoppta insulintilførsel** – sett pumpen på pause eller gjenoppta den. AAPS ber deg bekrefte først.
* **Tilkoblingsstatus** – en liste over tidligere tilkoblinger og frakoblinger.
* **Slå pumpelyd på/av** – demp lyden på pumpen eller slå den på igjen. AAPS ber deg bekrefte først.

## Innstillinger

Åpne pumpeinnstillingene via Konfigurasjon (tannhjulikonet ved siden av AP550):

* **Vis basal i prosent** – pumpen bruker midlertidige basaler i prosent (10 % – 300 %). Når dette er slått på, sender og viser AAPS midlertidige basaler i prosent i stedet for E/t.
* **Varsel om risiko for hypo** – pumpen varsler når lavt blodsukker er sannsynlig i nær fremtid. AAPS sjekker risikoen én gang om dagen og etter hver bolus.
* **Opphev sammenkobling** – glemmer pumpen.

## Bolusgrenser

Pumpen og driveren begrenser hvor mye insulin som kan gis:

* Største enkeltbolus – stilles inn på pumpen.
* **Grense for total bolus på 4 timer** – 2 × pumpens maks bolus.
* **Daglig grense for total bolus** – 4 × pumpens maks bolus.

AAPS stopper en bolus som ville gått over en av disse grensene.

## Feil og alarmer

### Feil under insulinlevering

Hvis forbindelsen blir brutt mens en bolus pågår (for eksempel hvis du går bort fra telefonen), viser AAPS en melding om at den har mistet kommunikasjonen med pumpen, og ber deg **sjekke på pumpen hvor mye bolus som faktisk ble gitt**. Den faktiske mengden leses fra pumpen ved neste tilkobling.

### Feilkoder ved levering

Når en levering mislykkes, rapporterer pumpen en kode. De viktigste:

| Kode | Betydning                                                                   |
| ---- | --------------------------------------------------------------------------- |
| 01   | Infusjonen er pauset manuelt                                                |
| 03   | Feil på pumpemotoren                                                        |
| 04   | Pumpebatteriet er tomt                                                      |
| 05   | Daglig dosegrense er nådd                                                   |
| 06   | Okklusjon (blokkering i pumpeslangen)                                       |
| 07   | Reservoaret er tomt                                                         |
| 08   | Slangen har løsnet                                                          |
| 09   | Bolus over pumpens maksimum                                                 |
| 10   | Lavt batteri – eller en bolus / midlertidig basal kjører allerede på pumpen |
| 12   | Kommunikasjonsfeil, koble til pumpen på nytt                                |

### Tilkoblingsproblemer

Mens AAPS prøver å nå pumpen, minner den deg på dette med noen minutters mellomrom:

1. Kontroller at pumpen er innenfor rekkevidde.
2. Kontroller at Bluetooth er slått på i både pumpen og telefonen.

Hvis AAPS ikke får blodsukkerdata på over 10 minutter, viser den et varsel («AAPS har mistet blodsukkerdata»), slik at du kan sjekke tilkoblingen.

### Basalprofilen stemmer ikke

Hvis basalprofilen på pumpen ikke stemmer med profilen i AAPS, rapporterer pumpen sin egen dose (for eksempel «pumpens basaldose: 0,80 E/t, still inn profilen på nytt»). Send profilen fra AAPS på nytt.

## Opphev sammenkobling og bytt telefon

* **Opphev sammenkobling** – i pumpeinnstillingene trykker du på «Opphev sammenkobling» og bekrefter. Driveren glemmer adressen og serienummeret til pumpen. Pumpen forblir sammenkoblet i Bluetooth-innstillingene i Android. Du kan også fjerne den der hvis du vil.
* **Koble sammen en annen pumpe** – start veiviseren for sammenkobling på nytt. Når du kobler sammen en ny pumpe, erstatter den den gamle registreringen, og historikken til den gamle pumpen blir ikke slått sammen med den nye.
* **Bytte telefon** – opphev sammenkoblingen på den gamle telefonen (eller bare koble sammen på nytt), deretter [eksporter innstillingene](../Maintenance/ExportImportSettings.md) på den gamle telefonen, installer AAPS på den nye telefonen, og [importer innstillingene](../Maintenance/ExportImportSettings.md). Hvis forbindelsen ikke kommer tilbake, kobler du sammen pumpen på nytt slik det er beskrevet [ovenfor](#AP550-Insulin-Pump-pairing-pump).

## Reise på tvers av tidssoner med AP550

AP550 støtter ikke tidsendringer på mer enn 24 timer. Hvis du reiser på tvers av tidssoner, oppdaterer AAPS tiden på pumpen ved neste tilkobling etter at tiden på telefonen er endret. Hvis forskjellen er mer enn 24 timer, ber AAPS deg først sjekke tiden på telefonen og på pumpen.

Husk at tidsendringer på pumpen kan gi feil basalregistreringer i pumpehistorikken. Se også [Reise på tvers av tidssoner med pumper](#timezone-traveling-with-pumps).