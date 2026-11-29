# Inzulínová pumpa AP550

_Inzulínová pumpa uAP 550S_

_Tento návod popisuje, jak nastavit AAPS a pumpu, pokud používáte uAP 550S. Ovladač komunikuje s pumpou přes Bluetooth LE._

Pumpa používá běžné **baterie AAA**.

(AP550-Insulin-Pump-pairing-pump)=
## Párování pumpy

* Na hlavní obrazovce AAPS otevřete nabídku (☰) vlevo nahoře a přejděte do **Konfigurace**.
* V části Pumpa vyberte **AP550**. ![AAPS AP550 v Konfiguraci](../images/AP550/configureBuilder.jpg)
* Otevře se obrazovka přehledu AP550. Klepněte na kartu připojení s textem **„Inzulínová pumpa není spárovaná“**. Můžete také stisknout tlačítko **„Spárovat“** dole.

  ![Přehled AAPS AP550, pumpa není spárovaná](../images/AP550/unbound.jpg)

* Spustí se průvodce párováním. Pumpu můžete najít dvěma způsoby:

  1. **Skenovat** — průvodce 15 sekund hledá pumpy v okolí a zobrazí je se jménem a sériovým číslem (sériové číslo pumpy je na štítku na zadní straně). Klepněte na svou pumpu v seznamu.
  2. **QR kód** — klepněte na „Skenovat QR kód“ a namiřte fotoaparát na QR kód na **zadní straně pumpy**. QR kód obsahuje model a sériové číslo. AAPS pak hledá tak dlouho, dokud nenajde pumpu s tímto sériovým číslem.

  ![Průvodce párováním AP550, hledání](../images/AP550/pair.jpg)

* AAPS se připojí k pumpě („Připojování Bluetooth...“).
* **Zadejte 6místný párovací kód, který se zobrazí na pumpě.** Kód musíte potvrdit také na pumpě. Funguje to jako běžné párování přes Bluetooth, například mezi telefonem a autorádiem. ![AP550, zadání párovacího kódu](../images/AP550/Enter_pairing_code.jpg)
* Pokud je kód špatný, můžete to zkusit ještě jednou. Po druhém špatném kódu se spojení přeruší a začnete znovu od kroku hledání.
* Když párování proběhne úspěšně, uvidíte „Pumpa byla úspěšně spárována“. Stiskněte OK a vrátíte se do přehledu.

## Ovládání pumpy

Výchozí heslo pro vstup do nabídky na pumpě je **211**.


### Odemknutí pumpy

1. **Dvakrát klepněte na kruh na displeji**, aby se displej probudil.
2. Klepněte na **tlačítko odemknutí**.
3. **Přejeďte prstem nahoru** a pumpa se odemkne. ![AP550, odemknutí pumpy](../images/AP550/unlock_the_pump.jpg)

### Tlačítka pumpy

V tabulce níže jsou běžná tlačítka pumpy AP550 a co které dělá. Jeden snímek obrazovky může ukazovat několik tlačítek najednou; v tom případě obrázek zabírá více řádků a každé tlačítko má vlastní řádek s popisem.

<table>
  <tr>
    <th>Tlačítko</th>
    <th>Popis</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="tlačítka"></td>
    <td>1: Stop pump Injection (zastavit výdej inzulínu)</td>
  </tr>
  <tr><td>2: bolus (bolus)</td></tr>
  <tr><td>3: basal (bazál)</td></tr>
  <tr><td>4: Change the infusion set (výměna infuzního setu)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="tlačítka"></td>
    <td>1: Settings (nastavení)</td>
  </tr>
  <tr><td>2: History (historie)</td></tr>
  <tr><td>3: Device Info (informace o zařízení)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="nabídka bazálu"></td>
    <td>1: Normal Basal Rate (normální bazální dávka)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (dočasný bazál)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="tlačítka"></td>
    <td>1: Nastavení dočasného bazálu v procentech.</td>
  </tr>
  <tr><td>2: Nastavení dočasného bazálu jako hodnoty (U/h)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="tlačítka"></td>
    <td>1: Manual Bolus (ruční bolus)</td>
  </tr>
  <tr><td>2: Preset Bolus (přednastavený bolus)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="tlačítka"></td>
    <td>1: Alarm (alarm)</td>
  </tr>
  <tr><td>2: Time (čas)</td></tr>
  <tr><td>3: Infusion (výdej)</td></tr>
  <tr><td>4: Wireless (bezdrátové připojení)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="tlačítka"></td>
    <td>1: Bolus Settings (nastavení bolusu)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (mez nízkého stavu zásobníku)</td></tr>
  <tr><td>3: Max basal (maximální bazál)</td></tr>
  <tr><td>4: Max bolus (maximální bolus)</td></tr>

</table>

### Výměna zásobníku a infuzního setu

Tlačítko **Change the infusion set** v hlavní nabídce se používá vždy, když je potřeba otevřít cestu, kudy jde inzulín. Jsou dvě situace:

* inzulín v zásobníku došel a zásobník je potřeba vyměnit za nový:

  ![AP550, výměna zásobníku, kroky 1 až 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, výměna zásobníku, kroky 4 až 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, výměna zásobníku, kroky 7 až 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, výměna zásobníku, kroky 10 až 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, výměna zásobníku, kroky 13 a 14](../images/AP550/rewind_change_reservoir_5.jpg)

* je potřeba vyměnit infuzní set (hadičku a kanylu):

  ![AP550, jen plnění, kroky 1 až 3](../images/AP550/prime_only_1.jpg)

  ![AP550, jen plnění, kroky 4 až 6](../images/AP550/prime_only_2.jpg)

  ![AP550, jen plnění, kroky 7 až 9](../images/AP550/prime_only_3.jpg)

  ![AP550, jen plnění, kroky 10 až 12](../images/AP550/prime_only_4.jpg)


### Alarmy pumpy

Když něco vyžaduje vaši pozornost, pumpa zobrazí obrazovku s alarmem. Na obrázku níže jsou alarmy tak, jak se zobrazují na pumpě, spolu s tlačítky, která můžete stisknout. Každý alarm je vysvětlen v tabulce.


<table>
  <tr>
    <th>Alarm</th>
    <th>Význam / co dělat</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmy pumpy"></td>
    <td><strong>H1 Pump battery empty</strong> (vybitá baterie pumpy) — baterie AAA jsou vybité. Ihned je vyměňte.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (porucha motoru pumpy) — pumpa zjistila poruchu motoru. Přestaňte pumpu používat a kontaktujte svého dodavatele.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (inzulín došel) — inzulín došel. Výdej nelze dokončit.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (okluze) — hadička nebo kanyla je ucpaná. Zkontrolujte infuzní set a v případě potřeby ho vyměňte.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (prázdný zásobník) — nebyl zjištěn žádný zásobník.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (odpojená hadička) — hadička se odpojila. Znovu připojte nebo vyměňte infuzní set.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (slabá baterie) — baterie jsou téměř vybité. Brzy je vyměňte.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (nedostatek inzulínu) — zbývající množství inzulínu je pod mezí pro alarm.</td></tr>
</table>

### Hlášení pumpy

Kromě alarmů pumpa zobrazuje také **hlášení**: krátké obrazovky, které vás žádají o potvrzení akce nebo vás informují o stavu pumpy. V tabulce níže je každá obrazovka hlášení a vysvětlení, co znamená.


<table>
  <tr>
    <th>Hlášení</th><th>Význam</th>
    <th>Hlášení</th><th>Význam</th>
    <th>Hlášení</th><th>Význam</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="hlášení 1"></td>
    <td>Zařízení bylo příliš dlouho vypnuté. Nastavte znovu čas.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="hlášení 2"></td>
    <td>Hodnota je vyšší než maximum. Zadejte ji znovu.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="hlášení 3"></td>
    <td>Před ** minutami bylo vydáno ** U.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="hlášení 4"></td>
    <td>Pro tento bolus lze vydat nejvýše ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="hlášení 5"></td>
    <td>Byl dosažen limit bolusů za 4 hodiny: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="hlášení 6"></td>
    <td>Byl dosažen denní limit bolusů: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="hlášení 7"></td>
    <td>Bolus byl přerušen. Zkontrolujte záznam.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="hlášení 8"></td>
    <td>Při současném alarmu nelze výdej obnovit.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="hlášení 9"></td>
    <td>Probíhá bolus. Výměna infuzního setu není povolena.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="hlášení 10"></td>
    <td>Probíhá dočasný bazál. Výměna infuzního setu není povolena.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="hlášení 11"></td>
    <td>Probíhá bolus. Úpravy nejsou povoleny.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="hlášení 12"></td>
    <td>Probíhá dočasný bazál. Úpravy nejsou povoleny.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="hlášení 13"></td>
    <td>Dávka je 0. Nelze nastavit.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="hlášení 14"></td>
    <td>Výdej je pozastaven. Pro obnovení výdeje přejděte na hlavní obrazovku.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="hlášení 15"></td>
    <td>Veškerý výdej je pozastaven. Úpravy nejsou povoleny.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="hlášení 16"></td>
    <td>Baterie není nová.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="hlášení 17"></td>
    <td>Vyměňte baterii.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="hlášení 18"></td>
    <td>Nastavte znovu čas.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="hlášení 19"></td>
    <td>Nastavte znovu parametry inzulínové pumpy.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="hlášení 20"></td>
    <td>Je zde nedokončená operace.</td>
  </tr>
</table>

## Obrazovka přehledu

Obrazovka přehledu AP550 ukazuje stav pumpy:

* Karta připojení nahoře: klepnutím se **připojíte** nebo **odpojíte**.
* Informační řádky: sériové číslo, baterie, poslední připojení, denní jednotky, zásobník, základní bazální dávka, krok bazálu, krok bolusu, firmware, maximální bolus, maximální bazál.
* **Historie pumpy** — bolusy, dočasné bazály, alarmy, doplnění zásobníku a další. Tato historie pochází přímo z pumpy a zůstává v telefonu.
* **Zastavit výdej pumpy / Obnovit výdej pumpy** — pozastaví nebo obnoví pumpu. AAPS vás nejdřív požádá o potvrzení.
* **Stav připojení** — seznam dřívějších připojení a odpojení.
* **Zapnout/vypnout zvuk pumpy** — ztlumí pumpu nebo zvuk znovu zapne. AAPS vás nejdřív požádá o potvrzení.

## Nastavení

Nastavení pumpy otevřete přes Konfiguraci (ozubené kolečko vedle AP550):

* **Zobrazit bazál v procentech** — pumpa používá dočasné bazály v procentech (10 %–300 %). Když je tato volba zapnutá, AAPS posílá a zobrazuje dočasné bazály v procentech místo U/h.
* **Výstraha na riziko hypoglykémie** — pumpa varuje, když je v blízké době pravděpodobná nízká glykémie. AAPS kontroluje riziko jednou denně a po každém bolusu.
* **Odpárovat** — zapomene pumpu.

## Limity bolusu

Pumpa a ovladač omezují, kolik inzulínu lze podat:

* Maximální jednotlivý bolus — nastavuje se na pumpě.
* **Celkový limit bolusů za 4 hodiny** — 2× maximální bolus pumpy.
* **Celkový denní limit bolusů** — 4× maximální bolus pumpy.

AAPS zablokuje bolus, který by překročil některý z těchto limitů.

## Chyby a alarmy

### Chyby při výdeji inzulínu

Pokud se spojení přeruší během bolusu (například když od telefonu odejdete), AAPS zobrazí zprávu, že ztratil spojení s pumpou, a požádá vás, abyste **na pumpě zkontrolovali, kolik bolusu bylo skutečně vydáno**. Skutečné množství se z pumpy načte při dalším připojení.

### Chybové kódy výdeje

Když výdej selže, pumpa nahlásí kód. Ty nejdůležitější:

| Kód | Význam                                                      |
| --- | ----------------------------------------------------------- |
| 01  | Výdej ručně pozastaven                                      |
| 03  | Porucha motoru pumpy                                        |
| 04  | Vybitá baterie pumpy                                        |
| 05  | Dosažen limit denní dávky                                   |
| 06  | Okluze (ucpaná hadička pumpy)                               |
| 07  | Prázdný zásobník                                            |
| 08  | Odpojená hadička                                            |
| 09  | Bolus nad maximem pumpy                                     |
| 10  | Slabá baterie — nebo na pumpě už běží bolus / dočasný bazál |
| 12  | Chyba komunikace, připojte znovu pumpu                      |

### Problém s připojením

Když se AAPS snaží spojit s pumpou, každých pár minut vám připomene:

1. Ověřte, že je pumpa v dosahu.
2. Ověřte, že je na pumpě i v telefonu zapnutý Bluetooth.

Pokud AAPS déle než 10 minut nedostane žádnou glykémii, zobrazí oznámení („AAPS ztratil data glykémie“), abyste mohli zkontrolovat připojení.

### Nesoulad bazálního profilu

Pokud bazální profil v pumpě neodpovídá profilu v AAPS, pumpa nahlásí svou vlastní hodnotu (například „bazál pumpy: 0,80 U/h, nastavte znovu profil“). Pošlete profil z AAPS znovu.

## Odpárování a výměna telefonu

* **Odpárovat** — v nastavení pumpy stiskněte „Odpárovat“ a potvrďte. Ovladač zapomene adresu a sériové číslo pumpy. Pumpa zůstane spárovaná v nastavení Bluetooth v Androidu; pokud chcete, můžete ji odebrat i tam.
* **Spárování jiné pumpy** — jednoduše znovu spusťte průvodce párováním. Spárování nové pumpy nahradí registraci staré pumpy a historie staré pumpy se nesloučí.
* **Výměna telefonu** — ve starém telefonu pumpu odpárujte (nebo ji jen znovu spárujte), potom ve starém telefonu [exportujte nastavení](../Maintenance/ExportImportSettings.md), nainstalujte AAPS do nového telefonu a [importujte nastavení](../Maintenance/ExportImportSettings.md). Pokud se spojení neobnoví, spárujte pumpu znovu podle postupu [výše](#AP550-Insulin-Pump-pairing-pump).

## Cestování přes časová pásma s AP550

AP550 nepodporuje změny času o více než 24 hodin. Pokud cestujete přes časová pásma, AAPS aktualizuje čas v pumpě při dalším připojení poté, co se změní čas v telefonu. Pokud je rozdíl větší než 24 hodin, AAPS vás nejdřív požádá o kontrolu času v telefonu a v pumpě.

Mějte na paměti, že posuny času v pumpě mohou způsobit chybné záznamy bazálu v historii pumpy. Viz také [Cestování přes časová pásma s pumpami](#timezone-traveling-with-pumps).