# Inzulínová pumpa AP550

_Inzulínová pumpa uAP 550S_

_Tento návod popisuje, ako nastaviť AAPS a pumpu, ak používate uAP 550S. Ovládač komunikuje s pumpou cez Bluetooth LE._

Pumpa používa bežné **batérie AAA**.

(AP550-Insulin-Pump-pairing-pump)=
## Párovanie pumpy

* Na hlavnej obrazovke AAPS ťuknite na ponuku (☰) v ľavom hornom rohu a prejdite do **Konfigurácia**.
* V sekcii Pumpa vyberte **AP550**. ![AAPS AP550 v Konfigurácii](../images/AP550/configureBuilder.jpg)
* Otvorí sa obrazovka prehľadu AP550. Ťuknite na kartu pripojenia s textom **„Inzulínová pumpa nie je spárovaná“**. Môžete tiež ťuknúť na tlačidlo dole **„Spárovať“**

  ![Prehľad AAPS AP550, pumpa nie je spárovaná](../images/AP550/unbound.jpg)

* Spustí sa sprievodca párovaním. Pumpu môžete nájsť dvoma spôsobmi:

  1. **Skenovať** — sprievodca 15 sekúnd hľadá pumpy v okolí a zobrazí ich podľa názvu a sériového čísla (sériové číslo pumpy je na štítku na zadnej strane). V zozname ťuknite na svoju pumpu.
  2. **QR kód** — ťuknite na „Skenovať QR kód“ a namierte fotoaparát na QR kód na **zadnej strane pumpy**. QR kód obsahuje model a sériové číslo. AAPS potom hľadá, kým nenájde pumpu s týmto sériovým číslom.

  ![Sprievodca párovaním AP550, skenovanie](../images/AP550/pair.jpg)

* AAPS sa pripojí k pumpe („Bluetooth sa pripája...“).
* **Zadajte 6-miestny párovací kód, ktorý sa zobrazí na pumpe.** Kód musíte potvrdiť aj na pumpe. Funguje to ako bežné párovanie cez Bluetooth, napríklad telefónu s autorádiom. ![AP550, zadanie párovacieho kódu](../images/AP550/Enter_pairing_code.jpg)
* Ak je kód nesprávny, môžete to skúsiť ešte raz. Po druhom nesprávnom kóde sa spojenie preruší a začnete znova krokom skenovania.
* Keď sa párovanie podarí, zobrazí sa „Pumpa bola úspešne spárovaná“. Ťuknutím na OK sa vrátite na prehľad.

## Ovládanie pumpy

Predvolené heslo na vstup do ponuky pumpy je **211**.


### Odomknutie pumpy

1. **Dvakrát ťuknite na krúžok na displeji**, aby sa displej zobudil.
2. Ťuknite na **tlačidlo odomknutia**.
3. Na odomknutie **potiahnite prstom nahor**. ![AP550, odomknutie pumpy](../images/AP550/unlock_the_pump.jpg)

### Tlačidlá pumpy

V tabuľke nižšie sú bežné tlačidlá pumpy AP550 a čo každé z nich robí. Jeden obrázok môže ukazovať viac tlačidiel naraz; v takom prípade obrázok zaberá viac riadkov a každé tlačidlo má vlastný riadok s popisom.

<table>
  <tr>
    <th>Tlačidlo</th>
    <th>Popis</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="tlačidlá"></td>
    <td>1: Stop pump Injection (zastaviť podávanie inzulínu)</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: basal (bazál)</td></tr>
  <tr><td>4: Change the infusion set (výmena infúznej súpravy)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="tlačidlá"></td>
    <td>1: Settings (nastavenia)</td>
  </tr>
  <tr><td>2: History (história)</td></tr>
  <tr><td>3: Device Info (informácie o zariadení)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="ponuka bazálu"></td>
    <td>1: Normal Basal Rate (bežná bazálna dávka)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (dočasná bazálna dávka)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="tlačidlá"></td>
    <td>1: Nastavenie dočasnej bazálnej dávky v percentách.</td>
  </tr>
  <tr><td>2: Nastavenie dočasnej bazálnej dávky ako hodnoty (U/h)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="tlačidlá"></td>
    <td>1: Manual Bolus (ručný bolus)</td>
  </tr>
  <tr><td>2: Preset Bolus (prednastavený bolus)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="tlačidlá"></td>
    <td>1: Alarm (alarm)</td>
  </tr>
  <tr><td>2: Time (čas)</td></tr>
  <tr><td>3: Infusion (podávanie)</td></tr>
  <tr><td>4: Wireless (bezdrôtové pripojenie)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="tlačidlá"></td>
    <td>1: Bolus Settings (nastavenia bolusu)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (hranica nízkej hladiny zásobníka)</td></tr>
  <tr><td>3: Max basal (maximálny bazál)</td></tr>
  <tr><td>4: Max bolus (maximálny bolus)</td></tr>

</table>

### Výmena zásobníka a infúznej súpravy

Tlačidlo **Change the infusion set** v hlavnej ponuke použijete vždy, keď treba otvoriť cestu podávania inzulínu. Sú dve situácie:

* inzulín v zásobníku sa minul a zásobník treba vymeniť za nový:

  ![AP550, výmena zásobníka, kroky 1 až 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, výmena zásobníka, kroky 4 až 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, výmena zásobníka, kroky 7 až 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, výmena zásobníka, kroky 10 až 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, výmena zásobníka, kroky 13 a 14](../images/AP550/rewind_change_reservoir_5.jpg)

* treba vymeniť infúznu súpravu (hadičku a kanylu):

  ![AP550, iba plnenie, kroky 1 až 3](../images/AP550/prime_only_1.jpg)

  ![AP550, iba plnenie, kroky 4 až 6](../images/AP550/prime_only_2.jpg)

  ![AP550, iba plnenie, kroky 7 až 9](../images/AP550/prime_only_3.jpg)

  ![AP550, iba plnenie, kroky 10 až 12](../images/AP550/prime_only_4.jpg)


### Alarmy pumpy

Keď niečo vyžaduje vašu pozornosť, pumpa zobrazí obrazovku alarmu. Na obrázku nižšie sú alarmy tak, ako sa zobrazujú na pumpe, spolu s tlačidlami, ktoré môžete stlačiť. Každý alarm je vysvetlený v tabuľke.


<table>
  <tr>
    <th>Alarm</th>
    <th>Význam / čo urobiť</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmy pumpy"></td>
    <td><strong>H1 Pump battery empty</strong> — batérie AAA sú vybité. Ihneď ich vymeňte.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> — pumpa zistila poruchu motora. Prestaňte pumpu používať a kontaktujte svojho dodávateľa.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> — inzulín sa minul. Podanie nie je možné dokončiť.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> — hadička alebo kanyla je upchatá. Skontrolujte infúznu súpravu a v prípade potreby ju vymeňte.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> — nebol zistený žiadny zásobník.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> — hadička sa odpojila. Znova pripojte alebo vymeňte infúznu súpravu.</td></tr>
  <tr><td><strong>L3 Low battery</strong> — batérie sú takmer vybité. Čoskoro ich vymeňte.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> — zostávajúci inzulín je pod hranicou alarmu.</td></tr>
</table>

### Hlásenia pumpy

Okrem alarmov pumpa zobrazuje aj **hlásenia**: krátke obrazovky, ktoré vás žiadajú potvrdiť akciu alebo vás informujú o stave pumpy. V tabuľke nižšie je každá obrazovka hlásenia a vysvetlenie, čo znamená.


<table>
  <tr>
    <th>Hlásenie</th><th>Význam</th>
    <th>Hlásenie</th><th>Význam</th>
    <th>Hlásenie</th><th>Význam</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="hlásenie 1"></td>
    <td>Zariadenie bolo príliš dlho vypnuté. Znova nastavte čas.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="hlásenie 2"></td>
    <td>Hodnota je vyššia ako maximum. Zadajte ju znova.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="hlásenie 3"></td>
    <td>Podané ** U pred ** minútami.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="hlásenie 4"></td>
    <td>Pri tomto boluse je možné podať najviac ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="hlásenie 5"></td>
    <td>Bol dosiahnutý 4-hodinový limit bolusu: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="hlásenie 6"></td>
    <td>Bol dosiahnutý denný limit bolusu: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="hlásenie 7"></td>
    <td>Bolus bol prerušený. Skontrolujte záznam.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="hlásenie 8"></td>
    <td>Pri aktuálnom alarme nie je možné obnoviť podávanie.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="hlásenie 9"></td>
    <td>Prebieha bolus. Výmena infúznej súpravy nie je povolená.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="hlásenie 10"></td>
    <td>Prebieha dočasná bazálna dávka. Výmena infúznej súpravy nie je povolená.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="hlásenie 11"></td>
    <td>Prebieha bolus. Úpravy nie sú povolené.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="hlásenie 12"></td>
    <td>Prebieha dočasná bazálna dávka. Úpravy nie sú povolené.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="hlásenie 13"></td>
    <td>Dávka je 0. Nie je možné nastaviť.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="hlásenie 14"></td>
    <td>Podávanie je pozastavené. Na obnovenie podávania prejdite na hlavnú obrazovku.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="hlásenie 15"></td>
    <td>Všetky podávania sú pozastavené. Úpravy nie sú povolené.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="hlásenie 16"></td>
    <td>Nie je to nová batéria.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="hlásenie 17"></td>
    <td>Vymeňte batériu.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="hlásenie 18"></td>
    <td>Znova nastavte čas.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="hlásenie 19"></td>
    <td>Znova nastavte parametre inzulínovej pumpy.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="hlásenie 20"></td>
    <td>Jedna operácia nie je dokončená.</td>
  </tr>
</table>

## Obrazovka prehľadu

Obrazovka prehľadu AP550 zobrazuje stav pumpy:

* Karta pripojenia hore: ťuknutím na ňu sa **pripojíte** alebo **odpojíte**.
* Riadky s informáciami: sériové číslo, batéria, posledné pripojenie, denné jednotky, zásobník, základná bazálna dávka, krok bazálu, krok bolusu, firmvér, maximálny bolus, maximálny bazál.
* **História pumpy** — bolusy, dočasné bazály, alarmy, doplnenia a ďalšie. Táto história pochádza priamo z pumpy a zostáva v telefóne.
* **Zastaviť podávanie / Obnoviť podávanie** — pozastaví alebo obnoví pumpu. AAPS vás najprv požiada o potvrdenie.
* **Stav pripojenia** — zoznam minulých pripojení a odpojení.
* **Zapnúť/vypnúť zvuk pumpy** — stlmí alebo zapne zvuk pumpy. AAPS vás najprv požiada o potvrdenie.

## Nastavenia

Nastavenia pumpy otvoríte cez Konfiguráciu (ozubené koliesko vedľa AP550):

* **Zobraziť bazál v percentách** — pumpa používa dočasné bazály v percentách (10 % – 300 %). Keď je táto možnosť zapnutá, AAPS posiela a zobrazuje dočasné bazály v percentách namiesto U/h.
* **Upozornenie na riziko hypoglykémie** — pumpa varuje, keď je pravdepodobná nízka glykémia v blízkej budúcnosti. AAPS kontroluje riziko raz denne a po každom boluse.
* **Zrušiť párovanie** — zabudne pumpu.

## Limity bolusu

Pumpa a ovládač obmedzujú, koľko inzulínu je možné podať:

* Maximálny jednorazový bolus — nastavuje sa v pumpe.
* **Celkový limit bolusu za 4 hodiny** — 2× maximálny bolus pumpy.
* **Celkový denný limit bolusu** — 4× maximálny bolus pumpy.

AAPS zablokuje bolus, ktorý by prekročil niektorý z týchto limitov.

## Chyby a alarmy

### Chyby počas podávania inzulínu

Ak sa počas bolusu preruší spojenie (napríklad odídete od telefónu), AAPS zobrazí správu, že stratil komunikáciu s pumpou, a požiada vás, aby ste **na pumpe skontrolovali, koľko bolusu sa naozaj podalo**. Skutočné množstvo sa načíta z pumpy pri ďalšom pripojení.

### Kódy chýb podávania

Keď podanie zlyhá, pumpa nahlási kód. Najdôležitejšie kódy:

| Kód | Význam                                                          |
| --- | --------------------------------------------------------------- |
| 01  | Podávanie ručne pozastavené                                     |
| 03  | Porucha motora pumpy                                            |
| 04  | Batéria pumpy je vybitá                                         |
| 05  | Dosiahnutý denný limit dávky                                    |
| 06  | Oklúzia (upchatie hadičky pumpy)                                |
| 07  | Zásobník je prázdny                                             |
| 08  | Odpojenie hadičky                                               |
| 09  | Bolus vyšší ako maximum pumpy                                   |
| 10  | Slabá batéria — alebo v pumpe už prebieha bolus / dočasný bazál |
| 12  | Chyba komunikácie, znova pripojte pumpu                         |

### Problémy so spojením

Kým sa AAPS pokúša spojiť s pumpou, každých niekoľko minút vám pripomenie:

1. Skontrolujte, či je pumpa v dosahu.
2. Skontrolujte, či je zapnutý Bluetooth v pumpe aj v telefóne.

Ak AAPS viac ako 10 minút nedostane údaje glykémie, zobrazí notifikáciu („AAPS stratil údaje glykémie“), aby ste mohli skontrolovať pripojenie.

### Nezhoda bazálneho profilu

Ak bazálny profil v pumpe nezodpovedá profilu v AAPS, pumpa nahlási svoju vlastnú dávku (napríklad „pump basal rate: 0.80 U/h, please reset profile“). Znova odošlite profil z AAPS.

## Zrušenie párovania a výmena telefónu

* **Zrušiť párovanie** — v nastaveniach pumpy stlačte „Zrušiť párovanie“ a potvrďte. Ovládač zabudne adresu a sériové číslo pumpy. Pumpa zostane spárovaná v nastaveniach Bluetooth v Androide; ak chcete, môžete ju odstrániť aj tam.
* **Spárovanie inej pumpy** — jednoducho znova spustite sprievodcu párovaním. Spárovanie novej pumpy nahradí registráciu starej pumpy a história starej pumpy sa nezlúči.
* **Výmena telefónu** — v starom telefóne zrušte párovanie (alebo len spárujte znova), potom v starom telefóne [exportujte nastavenia](../Maintenance/ExportImportSettings.md), nainštalujte AAPS do nového telefónu a [importujte nastavenia](../Maintenance/ExportImportSettings.md). Ak sa spojenie neobnoví, spárujte pumpu znova podľa postupu [vyššie](#AP550-Insulin-Pump-pairing-pump).

## Cestovanie cez časové pásma s AP550

AP550 nepodporuje zmeny času o viac ako 24 hodín. Ak cestujete cez časové pásma, AAPS aktualizuje čas v pumpe pri ďalšom pripojení po zmene času v telefóne. Ak je rozdiel väčší ako 24 hodín, AAPS vás najprv požiada, aby ste skontrolovali čas v telefóne a v pumpe.

Pamätajte, že posuny času v pumpe môžu spôsobiť nesprávne záznamy bazálu v histórii pumpy. Pozrite aj [Cestovanie cez časové pásma s pumpami](#timezone-traveling-with-pumps).