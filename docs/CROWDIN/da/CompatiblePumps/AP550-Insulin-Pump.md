# AP550 insulinpumpe

_Insulinpumpe uAP 550S_

_Denne vejledning beskriver, hvordan du konfigurerer AAPS og din pumpe, hvis du bruger uAP 550S. Driveren taler med pumpen via Bluetooth LE._

Pumpen bruger almindelige **AAA-batterier**.

(AP550-Insulin-Pump-pairing-pump)=
## Parring af pumpen

* På hovedskærmen i AAPS trykker du på hamburgermenuen øverst til venstre og går til **Konfiguration**.
* Vælg **AP550** i afsnittet om pumpe. ![AAPS AP550 i Konfiguration](../images/AP550/configureBuilder.jpg)
* Oversigtsskærmen for AP550 åbnes. Tryk på forbindelseskortet, hvor der står **»Insulinpumpe ikke parret«**. Du kan også trykke på knappen nederst, **»Par«**

  ![AAPS AP550-oversigt, ikke parret](../images/AP550/unbound.jpg)

* Parringsguiden starter. Du kan finde pumpen på to måder:

  1. **Scan** — guiden søger efter pumper i nærheden i 15 sekunder og viser dem med navn og serienummer (pumpens serienummer står på mærkaten på bagsiden). Tryk på din pumpe på listen.
  2. **QR-kode** — tryk på »Scan QR-kode«, og ret kameraet mod QR-koden på **bagsiden af pumpen**. QR-koden indeholder model og serienummer. AAPS søger derefter, indtil den finder pumpen med dette serienummer.

  ![AP550 parringsguide, scanning](../images/AP550/pair.jpg)

* AAPS forbinder til pumpen (»Bluetooth forbinder...«).
* **Indtast den 6-cifrede parringskode, som vises på pumpen.** Du skal også bekræfte koden på pumpen. Det virker som en normal Bluetooth-parring, f.eks. mellem telefon og bilradio. ![AP550 indtast parringskoden](../images/AP550/Enter_pairing_code.jpg)
* Hvis koden er forkert, kan du prøve én gang mere. Efter endnu en forkert kode afbrydes forbindelsen, og du starter forfra ved scanningen.
* Når parringen lykkes, ser du »Pumpen er parret«. Tryk på OK for at gå tilbage til oversigten.

## Betjening af pumpen

Standardadgangskoden til menuen på pumpen er **211**.


### Lås pumpen op

1. **Dobbelttryk på cirklen på skærmen** for at vække skærmen.
2. Tryk på **knappen til oplåsning**.
3. **Stryg opad** for at låse op. ![AP550 lås pumpen op](../images/AP550/unlock_the_pump.jpg)

### Pumpens knapper

Tabellen nedenfor viser de almindelige knapper på AP550-pumpen, og hvad hver knap gør. Et skærmbillede kan vise flere knapper på én gang; så strækker billedet sig over flere rækker, og hver knap har sin egen række med en beskrivelse.

<table>
  <tr>
    <th>Knap</th>
    <th>Beskrivelse</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="knapper"></td>
    <td>1: Stop pump Injection (stop insulintilførslen)</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: basal</td></tr>
  <tr><td>4: Change the infusion set (skift infusionssæt)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="knapper"></td>
    <td>1: Settings (indstillinger)</td>
  </tr>
  <tr><td>2: History (historik)</td></tr>
  <tr><td>3: Device Info (oplysninger om enheden)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="basalmenu"></td>
    <td>1: Normal Basal Rate (normal basalrate)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (midlertidig basalrate)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="knapper"></td>
    <td>1: Sæt en midlertidig basalrate som procent.</td>
  </tr>
  <tr><td>2: Sæt en midlertidig basalrate som rate</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="knapper"></td>
    <td>1: Manual Bolus (manuel bolus)</td>
  </tr>
  <tr><td>2: Preset Bolus (forudindstillet bolus)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="knapper"></td>
    <td>1: Alarm</td>
  </tr>
  <tr><td>2: Time (tid)</td></tr>
  <tr><td>3: Infusion</td></tr>
  <tr><td>4: Wireless (trådløs)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="knapper"></td>
    <td>1: Bolus Settings (bolusindstillinger)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (grænse for lavt reservoir)</td></tr>
  <tr><td>3: Max basal (maks. basal)</td></tr>
  <tr><td>4: Max bolus (maks. bolus)</td></tr>

</table>

### Skift af reservoir og infusionssæt

Knappen **Change the infusion set** i hovedmenuen bruges, hver gang slangen til insulintilførslen skal åbnes. Der er to situationer:

* insulinen i reservoiret er brugt op, og reservoiret skal skiftes til et nyt:

  ![AP550 skift reservoir, trin 1 til 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 skift reservoir, trin 4 til 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 skift reservoir, trin 7 til 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 skift reservoir, trin 10 til 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 skift reservoir, trin 13 og 14](../images/AP550/rewind_change_reservoir_5.jpg)

* infusionssættet (slange og kanyle) skal skiftes:

  ![AP550 kun klargøring, trin 1 til 3](../images/AP550/prime_only_1.jpg)

  ![AP550 kun klargøring, trin 4 til 6](../images/AP550/prime_only_2.jpg)

  ![AP550 kun klargøring, trin 7 til 9](../images/AP550/prime_only_3.jpg)

  ![AP550 kun klargøring, trin 10 til 12](../images/AP550/prime_only_4.jpg)


### Pumpens alarmer

Pumpen viser en alarmskærm, når noget kræver din opmærksomhed. Billedet nedenfor viser alarmerne, som de ser ud på pumpen, sammen med de knapper, du kan trykke på. Hver alarm er forklaret i tabellen.


<table>
  <tr>
    <th>Alarm</th>
    <th>Betydning / hvad du skal gøre</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="pumpens alarmer"></td>
    <td><strong>H1 Pump battery empty</strong> — AAA-batterierne er tomme. Skift dem med det samme.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> — pumpen har fundet en fejl i motoren. Stop med at bruge pumpen, og kontakt din leverandør.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> — insulinen er brugt op. Tilførslen kan ikke gøres færdig.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> — slangen eller kanylen er blokeret. Kontroller infusionssættet, og skift det om nødvendigt.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> — intet reservoir fundet.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> — slangen er gået løs. Tilslut infusionssættet igen, eller skift det.</td></tr>
  <tr><td><strong>L3 Low battery</strong> — batterierne er næsten tomme. Skift dem snart.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> — den resterende insulin er under alarmgrænsen.</td></tr>
</table>

### Pumpens meddelelser

Ud over alarmer viser pumpen også **meddelelser**: korte skærme, der beder dig bekræfte en handling, eller som fortæller dig om pumpens tilstand. Tabellen nedenfor viser hver meddelelsesskærm og forklarer, hvad den betyder.


<table>
  <tr>
    <th>Meddelelse</th><th>Betydning</th>
    <th>Meddelelse</th><th>Betydning</th>
    <th>Meddelelse</th><th>Betydning</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="meddelelse 1"></td>
    <td>Enheden har været slukket for længe. Indstil tiden igen.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="meddelelse 2"></td>
    <td>Værdien er over maksimum. Indtast igen.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="meddelelse 3"></td>
    <td>Tilført ** IE for ** minutter siden.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="meddelelse 4"></td>
    <td>Der kan højst tilføres ** IE for denne bolus.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="meddelelse 5"></td>
    <td>Bolusgrænsen for 4 timer er nået: ** IE.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="meddelelse 6"></td>
    <td>Den daglige bolusgrænse er nået: ** IE.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="meddelelse 7"></td>
    <td>Bolus afbrudt. Kontroller registreringen.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="meddelelse 8"></td>
    <td>Tilførslen kan ikke genoptages, så længe den aktuelle alarm er aktiv.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="meddelelse 9"></td>
    <td>Bolus i gang. Det er ikke tilladt at skifte infusionssæt.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="meddelelse 10"></td>
    <td>Midlertidig basalrate i gang. Det er ikke tilladt at skifte infusionssæt.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="meddelelse 11"></td>
    <td>Bolus i gang. Det er ikke tilladt at redigere.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="meddelelse 12"></td>
    <td>Midlertidig basalrate i gang. Det er ikke tilladt at redigere.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="meddelelse 13"></td>
    <td>Dosis er 0. Kan ikke indstilles.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="meddelelse 14"></td>
    <td>Tilførsel sat på pause. Gå til startskærmen for at genoptage tilførslen.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="meddelelse 15"></td>
    <td>Al tilførsel er sat på pause. Det er ikke tilladt at redigere.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="meddelelse 16"></td>
    <td>Ikke et nyt batteri.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="meddelelse 17"></td>
    <td>Skift batteriet.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="meddelelse 18"></td>
    <td>Indstil tiden igen.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="meddelelse 19"></td>
    <td>Indstil insulinpumpens parametre igen.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="meddelelse 20"></td>
    <td>Der er en handling, som ikke er gjort færdig.</td>
  </tr>
</table>

## Oversigtsskærm

Oversigtsskærmen for AP550 viser pumpens tilstand:

* Forbindelseskortet øverst: tryk på det for at **forbinde** eller **afbryde forbindelsen**.
* Rækker med oplysninger: serienummer, batteri, sidste forbindelse, daglige enheder, reservoir, standardbasalrate, basaltrin, bolustrin, firmware, maks. bolus, maks. basal.
* **Pumpehistorik** — boluser, midlertidige basaler, alarmer, påfyldninger og mere. Denne historik kommer fra selve pumpen og bliver på telefonen.
* **Stop insulintilførsel / Genoptag insulintilførsel** — sæt pumpen på pause, eller genoptag pumpen. AAPS beder dig bekræfte først.
* **Forbindelsesstatus** — en liste over tidligere hændelser, hvor forbindelsen blev oprettet eller afbrudt.
* **Slå pumpelyd til/fra** — slå lyden på pumpen fra eller til. AAPS beder dig bekræfte først.

## Indstillinger

Åbn pumpens indstillinger via Konfiguration (tandhjulet ved siden af AP550):

* **Vis basal som procent** — pumpen bruger midlertidige basaler i procent (10% – 300%). Når dette er slået til, sender og viser AAPS midlertidige basaler i procent i stedet for E/t.
* **Advarsel om risiko for hypoglykæmi** — pumpen advarer, når et lavt blodsukker er sandsynligt i den nærmeste fremtid. AAPS kontrollerer risikoen én gang om dagen og efter hver bolus.
* **Ophæv parring** — glemmer pumpen.

## Bolusgrænser

Pumpen og driveren begrænser, hvor meget insulin der kan gives:

* Maksimal enkelt bolus — indstilles på pumpen.
* **Samlet bolusgrænse for 4 timer** — 2× pumpens maks. bolus.
* **Samlet daglig bolusgrænse** — 4× pumpens maks. bolus.

AAPS blokerer en bolus, som ville gå over en af disse grænser.

## Fejl og alarmer

### Fejl under insulintilførsel

Hvis forbindelsen mistes, mens en bolus er i gang (f.eks. hvis du går væk fra telefonen), viser AAPS en besked om, at den har mistet forbindelsen til pumpen, og beder dig **kontrollere på pumpen, hvor meget bolus der faktisk blev givet**. Den faktiske mængde læses fra pumpen ved næste forbindelse.

### Fejlkoder ved tilførsel

Når en tilførsel mislykkes, sender pumpen en kode. De vigtigste:

| Kode | Betydning                                                                      |
| ---- | ------------------------------------------------------------------------------ |
| 01   | Injektion sat på pause manuelt                                                 |
| 03   | Unormal pumpemotor                                                             |
| 04   | Pumpebatteri tomt                                                              |
| 05   | Daglig dosisgrænse nået                                                        |
| 06   | Okklusion (blokering i pumpens slange)                                         |
| 07   | Reservoir tomt                                                                 |
| 08   | Slangen er gået løs                                                            |
| 09   | Bolus over pumpens maksimum                                                    |
| 10   | Lavt batteri — eller en bolus / midlertidig basal er allerede i gang på pumpen |
| 12   | Kommunikationsfejl, forbind pumpen igen                                        |

### Forbindelsesproblemer

Mens AAPS prøver at nå pumpen, minder den dig om det med få minutters mellemrum:

1. Kontroller, at pumpen er inden for rækkevidde.
2. Kontroller, at Bluetooth er slået til på pumpen og telefonen.

Hvis AAPS ikke modtager blodsukkerdata i over 10 minutter, viser den en notifikation (»AAPS blodsukkerdata mistet«), så du kan kontrollere forbindelsen.

### Basalprofilen passer ikke

Hvis basalprofilen på pumpen ikke passer med profilen i AAPS, melder pumpen sin egen rate (f.eks. »pumpens basalrate: 0,80 E/t, indstil profilen igen«). Send din profil igen fra AAPS.

## Ophæv parring og skift af telefon

* **Ophæv parring** — i pumpens indstillinger trykker du på »Ophæv parring« og bekræfter. Driveren glemmer pumpens adresse og serienummer. Pumpen forbliver parret i Androids Bluetooth-indstillinger; du kan også fjerne den der, hvis du vil.
* **Par en anden pumpe** — start blot parringsguiden igen. Når du parrer en ny pumpe, erstatter den den gamle registrering, og historikken fra den gamle pumpe bliver ikke lagt sammen.
* **Skift af telefon** — ophæv parringen på den gamle telefon (eller par bare igen), og [eksporter indstillingerne](../Maintenance/ExportImportSettings.md) på den gamle telefon, installer AAPS på den nye telefon, og [importer indstillingerne](../Maintenance/ExportImportSettings.md). Hvis forbindelsen ikke kommer tilbage, skal du parre pumpen igen som beskrevet [ovenfor](#AP550-Insulin-Pump-pairing-pump).

## Skift af tidszone med AP550

AP550 understøtter ikke tidsændringer på over 24 timer. Hvis du rejser over tidszoner, opdaterer AAPS pumpens tid ved næste forbindelse, efter at telefonens tid er ændret. Hvis forskellen er over 24 timer, beder AAPS dig først kontrollere tiden på telefonen og pumpen.

Husk, at tidsforskydninger på pumpen kan give forkerte basalregistreringer i pumpehistorikken. Se også [Skift af tidszone med pumper](#timezone-traveling-with-pumps).