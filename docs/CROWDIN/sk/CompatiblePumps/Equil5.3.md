# Equil

Tento návod popisuje nastavenie inzulínovej pumpy Equil.

```{contents} Table of contents
:depth: 1
:local: true
```

## Funkcie pumpy s AAPS

* Náplasťová pumpa bez hadičky, ktorá komunikuje s **AAPS** cez vstavaný Bluetooth vášho telefónu, bez ďalšieho komunikačného zariadenia.
* **AAPS** považuje Equil za náplasťovú pumpu so zásobníkom 200 U: hlavná obrazovka zobrazuje indikátory stavu náplasťovej pumpy. Naplnenie zásobníka, plnenie (prime) a výmena batérie sa vykonávajú v sprievodcoch pumpy, preto sa **Výmena batérie v pumpe** neponúka.
* **Plnenie/doplňovanie** sa ponúka v paneli **Spravovať**, v Rýchlom spustení a v rozbalenom paneli stavu na hlavnej obrazovke. Používajte ho iba vtedy, keď je pumpa **zložená zo základne**, aby inzulín išiel do vzduchu: ako každé plnenie sa nezapočítava do IOB, takže plnenie, keď je pumpa pripojená, podá inzulín, o ktorom okruh nevie.
* Kým je pumpa pozastavená alebo zastavená, **AAPS** zaznamená dočasný bazál 0 U/h. Do IOB sa tak nezapočíta žiadny bazálny inzulín.
* Zmeny letného času a časového pásma musíte riešiť ručne.

## Hardvérové a softvérové požiadavky
* **Kompatibilný hardvér Equil**

  **AAPS** podporuje pumpy uvedené v tejto tabuľke. Pri párovaní pumpy kontroluje sériové číslo a verziu firmvéru:

  | Sériové číslo sa začína na | Firmware         |
  | -------------------------- | ---------------- |
  | A, D, 0, 1 alebo 3         | 5.3 alebo vyššia |
  | A                          | 2.x              |
  | 6, 7, 8 alebo 9            | 1.0 alebo vyššia |

  Každá iná pumpa je pri párovaní odmietnutá so správou „*AAPS nepodporuje túto pumpu alebo verziu jej firmvéru*“. Ak je taká pumpa už spárovaná, beží ďalej, ale **AAPS** zobrazí rovnakú správu, keď začnete výmenu zásobníka, a plnenie nespustí.

* **AAPS** zostavená a nainštalovaná podľa návodu [Zostavenie AAPS](../SettingUpAaps/BuildingAaps.md)

## Nastavenie

### Výber pumpy Equil

Otvorte **ponuku** (☰) v ľavom hornom rohu, zvoľte **[Konfigurácia](#Config-Builder-pump)** a v sekcii **Pumpa** vyberte **Equil**.

Po výbere sa na karte **Equil** zobrazia dve tlačidlá, **Nastavenia** a **Otvoriť plugin**:

![Plugin Equil vybraný v Konfigurácia > Pumpa](../images/v4/Pumps/equil_enabled.png)

**Otvoriť plugin** (alebo **Spravovať** → **Pumpa**) otvorí obrazovku pumpy Equil. Kým nie je pumpa spárovaná, vyzerá takto:

![Obrazovka pumpy Equil pred spárovaním](../images/v4/Pumps/equil_pump_screen.png)

### Nastavenia

Nastavenia Equil otvoríte tlačidlom **Nastavenia** na karte **Equil** alebo ikonou ozubeného kolieska v pravom hornom rohu obrazovky pumpy.

![Nastavenia ovládača Equil](../images/v4/Pumps/equil_settings.png)

* **Upozornenie na nízky stav batérie**: upozorní vás, keď je batéria pumpy slabá.
* **Upozornenie na nízky stav zásobníka**: upozorní vás, keď je v zásobníku málo inzulínu.
* **Tón výstrahy**: ako vás pumpa upozorní: **Stíšiť**, **Iba vibrovať**, **Iba zvuky** alebo **Vibrácie a zvuky**.
* **Bolus speed**: how fast a bolus is given: **1.5 U/min (standard)** or **3 U/min**. A faster bolus may give more occlusion alarms.

  From **AAPS** 4.0.2, the speeds 6 U/min and 12 U/min are no longer offered. Tests on a real pump showed that the pump gives only a part of the bolus at these speeds. If you had chosen one of them, **AAPS** sets the speed to **3 U/min** by itself.

![Voľby Rýchlosť bolusu v nastaveniach Equil](../images/v4/Pumps/equil_bolus_speed.png)

```{admonition} Max basal and max bolus on the patch
:class: note
Samotná pumpa odmietne každú bazálnu dávku nad maximom, ktoré do nej **AAPS** naprogramuje. **AAPS** vezme vyššiu z dvoch hodnôt: vaše [nastavenie](../SettingUpAaps/Preferences.md) **max bazál** alebo najvyššiu hodinovú bazálnu dávku vo vašom **Profile**. Pumpa tak vždy prijme váš profil aj dočasné bazály, ktoré okruh požaduje. **AAPS** do pumpy posiela aj váš maximálny povolený bolus.

Keď zmeníte **max bazál** alebo **max bolus**, **AAPS** pošle nové hodnoty do pumpy automaticky. Posielajú sa aj pri každom prepnutí profilu. Na samotnej pumpe nie je potrebné nič nastavovať.
```

### Spárovanie pumpy

Na obrazovke pumpy stlačte **Párovať**. Sprievodca vás prevedie každým krokom. Rad bodiek hore ukazuje, ako ďaleko ste.

Ak sa Android opýta, či môže **AAPS** vyhľadávať zariadenia v okolí a pripájať sa k nim, stlačte **Povoliť** (Allow). **AAPS** to potrebuje na nájdenie pumpy.

![Android žiada o povolenie vyhľadávať zariadenia v okolí](../images/Equil/activate1.png)

Sprievodca má tieto kroky. Stlačením **Ďalej** pokračujete, stlačením **Zrušiť** sprievodcu opustíte.

1. **Vyžaduje sa profil**: zobrazí sa, len ak ste v **AAPS** ešte nikdy neaktivovali **Profil**. Vyberte profil, ktorý chcete použiť, a stlačte **Aktivovať profil**.
1. **Zložiť pumpu**: spojte pumpu, naplnený zásobník a nabitú batériu.

   ![Krok Zložiť pumpu](../images/Equil/activate2.png)

1. **Vyhľadať pumpu**: **AAPS** vyhľadá pumpy Equil v okolí. Zo zoznamu vyberte svoju pumpu.

   ![Krok Vyhľadať pumpu s pumpou Equil v zozname](../images/Equil/find_pump.png)
1. **Spárovať zariadenie**: v poli **Nastaviť heslo pre spárovanie** môžete zadať heslo na spárovanie. Musí mať 4 znaky, zvolené z `ABCDEF0123456789`. Stlačte **Párovať**.

   ![Krok Spárovať zariadenie s heslom na spárovanie](../images/Equil/activate3.png)

1. **Zvoliť inzulín**: zobrazí sa, len ak máte nastavený viac ako jeden inzulín. Vyberte inzulín, ktorý je v zásobníku.
1. **Plnenie / Doplňovanie**: pumpa **nesmie** byť na svojej základni. Stlačte **Plnenie/doplňovanie** a plňte zásobník, kým sa na hrote ihly neobjaví kvapka inzulínu. Stlačte **Ďalej**.

   ![Krok Plnenie / Doplňovanie](../images/Equil/prime_fill.png)
1. **Striedanie miest**: zobrazí sa, len ak je v nastaveniach striedania miest zapnuté **Spravovať rotáciu umiestnenia pumpy**. Ťuknite na miesto, kam pumpu pripojíte, alebo stlačte **Preskočiť**.
1. **Pripojiť pumpu**: pripojte pumpu na jej základňu.

   ![Krok Pripojiť pumpu](../images/Equil/attach_pump.png)
1. **Naplniť kanylu**: keď je pumpa na základni, stlačte **Odstrániť vzduch**, aby sa z kanyly odstránil vzduch. Stlačte **Ďalej**.

   ![Krok Naplniť kanylu s tlačidlom Odstrániť vzduch](../images/Equil/prime_cannula.png)

1. **Potvrdiť**: umiestnite pumpu na telo a stlačte **Dokončiť**.

   ![Krok Potvrdiť s tlačidlom Dokončiť](../images/Equil/confirm.png)

```{warning}
Ak ste si nastavili vlastné heslo na spárovanie (odporúča sa kvôli vašej bezpečnosti), uložte si ho na bezpečné miesto. Heslo sa uloží v pumpe. Pumpa ho bude vyžadovať pri každom novom spárovaní, kým ju v **AAPS** správne neodpárujete. Dovtedy sa pumpa nedá používať ani s pôvodným ručným ovládačom (PDA).
```

### Obrazovka pumpy po spárovaní

Keď je pumpa spárovaná, obrazovka pumpy ukazuje tieto tlačidlá:

* **Obnoviť**: hneď načíta stav a históriu pumpy.
* **Pozastaviť** / **Obnoviť podávanie inzulínu**: zastaví alebo znova spustí podávanie inzulínu.
* **Vymeniť zásobník**: prevedie vás odpojením pumpy, vložením nového zásobníka (a v prípade potreby novej batérie), plnením a opätovným pripojením. Prvý krok sa pýta: *Zavediete aj nový infúzny set (základňu a kanylu)?*
  * **Áno, nový infúzny set**: zvolíte miesto, kanyla sa naplní a **AAPS** zaznamená výmenu inzulínu aj výmenu kanyly.
  * **Nie, iba zásobník alebo batériu**: kanyla sa nenaplní a **AAPS** zaznamená iba výmenu inzulínu. From **AAPS** 4.0.2, the wizard has a **Purge air** step before you put the pump back on the base plate: the needle of the pump is empty after the change. The pump must **not** be on its base plate. Press **Purge air** until there is a drop of insulin on the needle tip, then press **Next**. If there is already a drop after the fill, press **Next** directly.

  Po výmene zásobníka sa ako stav batérie zobrazuje **-**, kým ho **AAPS** znova nenačíta z pumpy.

  ![Prvý krok Vymeniť zásobník sa pýta na nový infúzny set](../images/Equil/change_reservoir_question.png)

* **História**: ukáže udalosti zaznamenané pumpou.
* **Zrušiť párovanie zariadenia**: prevedie vás odpojením pumpy a zrušením jej spárovania s **AAPS**. Tým sa zastaví podávanie inzulínu, piest pumpy sa vráti späť na začiatok a spárovanie sa odstráni.

### Alarmy

* Alarm nízkej hladiny inzulínu zaznie raz pri každej úrovni (10 U, 5 U a 2 U) a keď je zásobník prázdny. Alarm slabej batérie zaznie raz pri 10 % a raz pri 5 %. Každá úroveň spustí alarm iba raz, až do ďalšej výmeny zásobníka.
* Alarmy a zastavenia pumpy sa zaznamenávajú aj ako oznámenia v ošetreniach, s časom, keď ich pumpa zapísala. Neskôr tak uvidíte, kedy a prečo sa pumpa zastavila.
* Ak sa zásobník počas bolusu vyprázdni, **AAPS** zaznamená iba inzulín podaný do tej chvíle a oznámi vám obe množstvá.

## Kde získať pomoc

Ovládač Equil vyvíja komunita na **dobrovoľníckom** základe. Skôr než požiadate o pomoc:

1. **Prečítajte si** príslušnú časť tejto dokumentácie a overte si, ako má funkcia fungovať.
2. **Opýtajte sa** na kanáli *#AAPS* na [Discorde](https://discord.gg/4fQUWHZ4Mw) alebo v niektorom z ďalších [komunitných kanálov](../GettingHelp/WhereCanIGetHelp.md).
3. **Nahláste chybu**: prehľadajte [existujúce hlásenia (issues)](https://github.com/nightscout/AndroidAPS/issues); ak tam vaša chyba nie je, otvorte [nové hlásenie](https://github.com/nightscout/AndroidAPS/issues) a priložte svoje [log súbory](../GettingHelp/AccessingLogFiles.md).

Keď žiadate o pomoc, uveďte značku a model telefónu, verziu Androidu, verziu **AAPS** a jednoduchý opis problému (čo sa zmenilo a kedy to naposledy fungovalo).
