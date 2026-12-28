# Obrazovky AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)=

(AapsScreens-the-homescreen)=

## Hlavná obrazovka

![Hlavná obrazovka](../images/main/Home_Homescreen.png)

Toto je prvá obrazovka, s ktorou sa stretnete po otvorení **AAPS** a obsahuje väčšinu informácií, ktoré budete denne potrebovať.

### Sekcia A – Horná lišta

* **Ponuka** (☰) vľavo otvorí navigačný panel s položkami **História ošetrení**, **Prehliadač histórie**, **Štatistiky**, **Pomocník s profilom**, **Údržba**, **Sprievodca nastavením**, **Konfigurácia** a ďalšími.
* **Vyhľadávací riadok** nájde nastavenia, dialógy a dokumentáciu – stačí začať písať (pozrite [Globálne vyhľadávanie](../DailyLifeWithAaps/GlobalSearch.md)).
* Ikona **Nastavenia** (ozubené koliesko) vpravo otvorí všetky [nastavenia](../SettingUpAaps/Preferences.md).

Horná lišta sa zobrazí pri spustení **AAPS** a potom sa skryje, aby zostalo viac miesta pre glykémiu a grafy:

* **Potiahnite nadol** v hornej časti obrazovky a lišta sa znova zobrazí, **posuňte nahor** a skryje sa. Zostáva zobrazená, kým je otvorené vyhľadávanie.
* Kým je skrytá, vľavo od pilulky profilu zostáva malé tlačidlo **ponuky** (☰) a vpravo od nej malé tlačidlo **nastavení** (ozubené koliesko). Ťuknutím na tlačidlo ponuky otvoríte ponuku: horná lišta sa vráti za ponukou, takže po jej zatvorení máte k dispozícii vyhľadávanie.
* Ponuka sa otvára iba tlačidlom ponuky. Potiahnutie od ľavého okraja obrazovky ju neotvorí, takže môžete graf posúvať späť v čase a neotvoríte ponuku omylom.

Na telefóne držanom na výšku zostávajú v hornej časti obrazovky glykémia, hodnoty vedľa nej, stavová karta [AAPSClient](../RemoteFeatures/AapsClient.md) a [indikátory stavu](#aaps-screens-status-lights). Pod nimi sa posúvajú iba grafy.

Pri zobrazení na šírku alebo v malom okne (rozdelená obrazovka) sa horná lišta po chvíli tiež sama skryje. Znova ju zobrazíte potiahnutím nadol v hornej časti stĺpca.

(aaps-screens-profile--target)=

### Sekcia B – Blok stavu

Blok stavu je horná časť hlavnej obrazovky:

* **Pilulka profilu** hore zobrazuje [režim prevádzky](#AapsScreens-loop-status) a váš [aktuálny profil](#aaps-screens-current-profile).
* **Kruh glykémie** zobrazuje vašu poslednú glykémiu a okolo jeho ľavej strany je nakreslený režim prevádzky.
* Vedľa glykémie sú veľkými číslami zobrazené **IOB** a **COB**.
* Pod nimi menšie rámčeky zobrazujú, čo okruh robí s [inzulínom teraz](#aaps-screens-iob-cob-basal-sens), [cieľ](#aaps-screens-target) a [citlivosť](#aaps-screens-iob-cob-basal-sens).

Na úzkej obrazovke alebo pri veľkom systémovom písme sa IOB, COB a rámčeky presunú pod kruh glykémie. Rámčeky vždy zobrazujú celý svoj text: keď sa nezmestia vedľa glykémie, presunú sa do riadka pod ňou.

#### Aktuálna glykémia

Posledná hodnota glykémie z vášho CGM sa zobrazuje vo veľkom kruhu vľavo spolu s rozdielom oproti predchádzajúcej hodnote (delta) a vekom hodnoty. Keď je hodnota príliš stará, hodnota glykémie je prečiarknutá.

Prstenec okolo hodnoty zobrazuje trend: vybieha do špičky v smere, ktorým sa glykémia pohybuje. Rýchly vzostup alebo pokles (dvojitá alebo trojitá šípka) je nakreslený dvoma čiarami.

Keď príde nová hodnota, vnútri kruhu glykémie rastie zhora v smere hodinových ručičiek tenký sivý krúžok, kým **AAPS** počíta. Keď je krúžok úplný, IOB, COB a predikcie zodpovedajú tejto hodnote.

Farba hodnoty glykémie odráža stav v zadanom [rozsahu](#Preferences-range-for-visualization).

* zelená = v rozsahu
* červená = pod rozsahom
* žltá = nad rozsahom

![Kruh glykémie v rozsahu, zelený](../images/main/Home_Delta.png) ![Kruh glykémie nad rozsahom, žltý](../images/main/Home_Delta_high.png) ![Kruh glykémie pod rozsahom, červený](../images/main/Home_Delta_low.png)

(loop-status)=

(AapsScreens-loop-status)=

#### Stav okruhu

![Stav okruhu](../images/main/main_loop_status.png)

Režim prevádzky okruhu sa zobrazuje na dvoch miestach:

* **Okolo kruhu glykémie**: po ľavej strane kruhu vedie nahor čiarkovaná šípka vo farbe režimu. Keď okruh nebeží (je pozastavený, odpojený alebo deaktivovaný), hrot šípky nahradí značka pauzy. Kým **AAPS** po novej hodnote glykémie počíta, po šípke sa pohybuje svetlo.
* **Na začiatku pilulky profilu**: v [uzavretom okruhu](#KeyAapsFeatures-ClosedLoop) pilulka nezobrazuje nič iné ako váš profil, pretože okruh už zobrazuje kruh glykémie. V každom inom režime vidíte názov režimu, jeho zostávajúci čas, ak nejaký má, a odznak [scény](../DailyLifeWithAaps/Scenes.md), ak režim spustila scéna. Pozastavený okruh alebo odpojená pumpa sa zobrazuje na farebnom pozadí.

Farby režimov prevádzky:

1. Zelená = [uzavretý okruh](#KeyAapsFeatures-ClosedLoop), okruh beží
2. Fialová = [ochrana pred nízkou glykémiou (LGS)](#KeyAapsFeatures-LGS)
3. Modrá = [otvorený okruh](#KeyAapsFeatures-OpenLoop)
4. Červená = okruh deaktivovaný (trvalo nepracuje)
5. Červená so značkou pauzy = okruh pozastavený (dočasne nepracuje, ale bazálny inzulín sa podáva) – zostávajúci čas je zobrazený v pilulke
6. Sivá so značkou pauzy = pumpa odpojená (dočasne sa nepodáva vôbec žiadny inzulín) – zostávajúci čas je zobrazený v pilulke

(aaps-screens-smb-triangle)=

{bdg-info}`AAPS 4.0.2+` V uzavretom okruhu zobrazuje malý trojuholník na dolnom konci šípky okolo kruhu glykémie stav [SMB](#Open-APS-features-super-micro-bolus-smb). Je to rovnaký trojuholník ako pri SMB v grafe:

* **vyplnený** trojuholník: SMB je zapnuté a posledný beh okruhu ho dovolil. Trojuholník je vyplnený aj vtedy, keď okruh nepodal žiadne SMB, pretože nebol potrebný žiadny inzulín.
* **obrysový** trojuholník: SMB je vo vašich nastaveniach zapnuté, ale posledný beh okruhu ho nedovolil
* **žiadny** trojuholník: SMB je vypnuté alebo algoritmus SMB nemá (AMA)

Trojuholník zobrazuje, ako rozhodol posledný beh okruhu, takže sa môže zmeniť pri každom behu. Toto sú príklady, prečo beh okruhu SMB nedovolí:

* vysoký dočasný cieľ, kým je [Povoliť SMB s vysokými dočasnými cieľmi](#Open-APS-features-enable-smb-with-high-temp-targets) vypnuté
* práve neplatí žiadne z nastavení **Povoliť SMB**, napríklad nie sú žiadne aktívne sacharidy a [Vždy povoliť SMB](#Open-APS-features-enable-smb-always) je vypnuté
* vaša glykémia je nízka alebo predikcia klesá príliš nízko
* vaša glykémia stúpa veľmi rýchlo, o viac než 20% svojej hodnoty za 5 minút
* niektorý cieľ (Objective) ešte nie je splnený alebo pumpa nedokáže podávať SMB

Trojuholník je obrysový aj vtedy, keď okruh v posledných 10 minútach nebežal. Spárovaný **AAPSClient** a [ciferník Prehľad](#wearos-overview-watchface) zobrazujú rovnaký trojuholník ako hlavný telefón.

Ťuknutím na **kruh glykémie** alebo na režim prevádzky na začiatku pilulky otvoríte dialóg okruhu. Obsah dialógu závisí od aktuálneho stavu:

* Keď okruh **beží** (uzavretý, otvorený alebo LGS), môžete prepnúť režim prevádzky (Uzavretý okruh, Ochrana pred nízkou glykémiou, Otvorený okruh alebo Deaktivovať uzavretý okruh), **pozastaviť** okruh alebo **odpojiť** pumpu na zvolený čas.
* Keď je okruh **deaktivovaný**, môžete ho znova zapnúť výberom režimu prevádzky alebo odpojiť pumpu.
* Keď je okruh **pozastavený**, môžete ho **obnoviť**, odpojiť pumpu alebo predĺžiť pozastavenie výberom nového času v časti **Pozastaviť uzavretý okruh**.
* Keď je pumpa **odpojená**, môžete ju **znovu pripojiť** alebo predĺžiť odpojenie výberom nového času v časti **Odpojiť pumpu**.

Keď predĺžite pozastavenie alebo odpojenie, nový čas **začína teraz**: nahradí zostávajúci čas, nepripočíta sa k nemu. Najprv nemusíte okruh obnoviť ani pumpu znovu pripojiť.

Dialóg, keď okruh beží ako uzavretý okruh:

![Dialóg okruhu v režime uzavretého okruhu](../images/loop/loop_dialog_closed_loop.png)

Dialóg pri pozastavenom okruhu s tlačidlom **Obnoviť** a časmi na predĺženie pozastavenia:

![Dialóg okruhu pri pozastavenom okruhu](../images/loop/loop_dialog_suspended.png)

Dialóg pri odpojenej pumpe s tlačidlom **Znovu pripojiť pumpu** a časmi na predĺženie odpojenia:

![Dialóg okruhu pri odpojenej pumpe](../images/loop/loop_dialog_disconnected.png)

Dialóg v režime Ochrana pred nízkou glykémiou, v otvorenom okruhu a pri deaktivovanom okruhu sa líši iba ponúkanými režimami prevádzky:

![Dialóg okruhu v režime Ochrana pred nízkou glykémiou](../images/loop/loop_dialog_lgs.png)

![Dialóg okruhu v otvorenom okruhu](../images/loop/loop_dialog_open_loop.png)

![Dialóg okruhu pri deaktivovanom okruhu](../images/loop/loop_dialog_disabled.png)

Takto vyzerá hlavná obrazovka v jednotlivých režimoch. Farebný pás v hornej časti grafu sa zmení v čase prepnutia.

Ochrana pred nízkou glykémiou:

![Hlavná obrazovka v režime Ochrana pred nízkou glykémiou](../images/main/main_screen_loop_lgs.png)

Otvorený okruh:

![Hlavná obrazovka v otvorenom okruhu](../images/main/main_screen_loop_open.png)

Uzavretý okruh je deaktivovaný:

![Hlavná obrazovka s deaktivovaným okruhom](../images/main/main_screen_loop_disabled.png)

Okruh pozastavený – zostávajúci čas je zobrazený v pilulke:

![Hlavná obrazovka s pozastaveným okruhom](../images/main/main_screen_loop_suspended.png)

Pumpa odpojená – zostávajúci čas je zobrazený v pilulke. Tlačidlá ošetrení zostávajú na lište Rýchleho spustenia, takže stále môžete zadať inzulín podaný perom alebo sacharidy:

![Hlavná obrazovka s odpojenou pumpou](../images/main/main_screen_pump_disconnected.png)

Po každom výbere je potrebné potvrdenie.

```{warning}
**Alarm: pumpa neprijala nulový dočasný bazál**

Kým je pumpa odpojená, **AAPS** udržiava na pumpe nulový dočasný bazál a ak chýba, nastaví ho znova. Ak sa to ani po 10 minútach nepodarí, **AAPS** spustí naliehavý alarm: *„Pumpa neprijala nulový dočasný bazál. Možno stále podáva bazálny inzulín. Skontrolujte pumpu.“* Alarm sa opakuje každých 15 minút, kým sa nulový dočasný bazál nenastaví alebo kým sa odpojenie neskončí. Ak ho uvidíte, skontrolujte pumpu: môže podávať bazálny inzulín, hoci ju **AAPS** zobrazuje ako odpojenú.
```

Poznámka: ponúkané režimy závisia od vášho postupu v [Cieľoch](../SettingUpAaps/CompletingTheObjectives.md) – Uzavretý okruh a LGS sú dostupné až po splnení príslušných cieľov.

(aaps-screens-bg-warning-sign)=

#### Varovný znak glykémie

Ak **AAPS** zistí problém s prijímanými hodnotami glykémie, v dolnej lište hlavnej obrazovky sa objaví skratka k vášmu zdroju glykémie (pomenovaná podľa neho, napríklad **xDrip+ glykémia**) s červeným varovným odznakom. Ťuknutím naň otvoríte [obrazovku zdroja glykémie](#aaps-screens-bg-source).

##### Duplicitné údaje glykémie

Červený varovný znak vás upozorňuje, že musíte hneď konať: prijímate **duplicitné údaje glykémie**, ktoré bránia okruhu pracovať správne. **AAPS** nedokáže z duplicitných hodnôt spoľahlivo vypočítať trend glykémie, preto prestane robiť korekcie.

Ak bol váš okruh uzavretý, **AAPS** ho prepne do režimu [Ochrana pred nízkou glykémiou (LGS)](#KeyAapsFeatures-LGS): šípka okolo kruhu glykémie sa sfarbí na fialovo a pilulka zobrazuje **LGS**.

![Duplicitné údaje glykémie: ikona okruhu LGS a skratka zdroja glykémie s červeným varovným odznakom](../images/bg_warn_red.png)

Ťuknite na kruh glykémie: karta **Obmedzenia** hore vám povie prečo: „BgQualityCheck: Režim LGS v dôsledku duplicitných hodnôt v zdroji glykémie“.

![Dialóg režimu prevádzky: LGS kvôli zdvojeným hodnotám](../images/main/bg_doubled_constraint.png)

```{note}
**Váš okruh beží v režime Ochrana pred nízkou glykémiou**

Váš okruh beží ďalej, ale iba na ochranu pred nízkou glykémiou: **AAPS** môže stále znížiť alebo pozastaviť bazál, ale nepodá žiadny korekčný inzulín, kým tento problém nevyriešite!
```

Musíte zistiť, prečo máte duplicitné hodnoty glykémie:

* Je Dexcom bridge povolený na vašej Nightscout stránke? Vypnutie bridge je možné cez administračný panel vašej Nightscout stránky: nájdite premennú „enable“ a z nej odstráňte hodnotu „bridge“. (Pre Heroku [nájdete podrobnosti tu](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Nahráva sa viacero zdrojov vašej glykémie do Nightscoutu? **AAPS** vždy nahráva vaše glykémie, preto nezapínajte nahrávanie v xDrip ani v iných aplikáciách.
* Máte nejakých sledujúcich, ktorí prijímajú údaje o vašej glykémii, ale zároveň ich aj odosielajú na vašu Nightscout stránku?

Ak chcete varovanie hneď odstrániť a znova spustiť korekcie okruhu, vymažte duplicitné záznamy na obrazovke zdroja glykémie: ťuknite na skratku v dolnej lište. Duplicitná hodnota je zvýraznená červenou. Dlhým stlačením hodnoty začnete výber, označte duplicitné hodnoty a ťuknite na ikonu koša vpravo hore.

![Obrazovka zdroja glykémie: duplicitné hodnoty vybrané na vymazanie](../images/main/bg_source_delete_duplicates.png)

Ak je však veľa zdvojených údajov, jednoduchšie môže byť

* [zálohujte si nastavenia](../Maintenance/ExportImportSettings.md),
* resetujte databázu v ponuke údržby a
* [importujte nastavenia](../Maintenance/ExportImportSettings.md) znova

```{important}
**Prepnite späť na uzavretý okruh sami**

**AAPS** sa po odstránení duplicitných hodnôt sám nevráti do režimu **Uzavretý okruh**. Ťuknite na kruh glykémie na hlavnej obrazovke a znova vyberte **Uzavretý okruh**.
```

##### Ploché údaje glykémie

Pri niektorých zdrojoch glykémie (Libre 1, AiDEX, Glutec, Medtronic a zdroje, ktoré neuvádzajú typ senzora) **AAPS** kontroluje aj hodnoty, ktoré sa nemenia: ak sa vaša glykémia počas 45 minút zmenila o menej ako 2 mg/dl (0,1 mmol/l), údaje sa považujú za chybné. Skratka zdroja glykémie potom zobrazí červený odznak plochého trendu a okruh zastaví každý vysoký dočasný bazál a nepodá žiadny korekčný inzulín, kým sa hodnoty znova nezačnú meniť. Skontrolujte senzor a aplikáciu, ktorá posiela hodnoty.

##### Nepravidelné údaje glykémie

Keď hodnoty prichádzajú v nepravidelných intervaloch alebo niektoré chýbajú, **AAPS** prepočíta 5-minútové hodnoty z hodnôt, ktoré má. Stáva sa to napríklad po výmene senzora alebo pri senzoroch Libre, ktorých časovanie sa každých pár hodín posunie o minútu či dve. Okruh funguje ďalej a nemusíte nič robiť. **AAPS** 4 pre tento prípad už nezobrazuje žltý varovný znak.

(aaps-screens-current-profile)=

#### Aktuálny profil

Aktuálny profil je zobrazený v pilulke hore, vedľa ikony hviezdy.

Ťuknutím na názov profilu otvoríte [obrazovku Profil](#aaps-screens-profile), kde môžete zobraziť podrobnosti profilu a [prepínať medzi rôznymi profilmi](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Kým beží [scéna](../DailyLifeWithAaps/Scenes.md), ťuknutie namiesto toho otvorí panel **Scény**, kde zmeníte percento profilu scény (pozrite [Zmena bežiacej scény](#scenes-change-running)).

Ak chcete **zmeniť percento profilu** (a jeho trvanie), ťuknite na názov profilu a potom na okrúhle tlačidlo **▶** (Aktivovať) vpravo dole na obrazovke Profil. V **AAPS** 3.x sa táto obrazovka otvárala dlhým stlačením názvu profilu; v **AAPS** 4 dlhé stlačenie nerobí nič. Postup krok za krokom: [Zmena percenta profilu](#ProfileSwitch-change-percentage).

![Profil s aktívnym prepnutím profilu](../images/main/main_profile_switch.png)

1. Bežné zobrazenie so štandardnou aktiváciou profilu.
2. Prepnutie profilu s konkrétnym percentom 90 % a zostávajúcim trvaním 9 minút – hviezda a názov profilu zožltnú, kým beží dočasné prepnutie profilu, a ako čas plynie, cez pilulku rastie tmavší odtieň.
3. Prepnutie profilu s časovým posunom 1 hodina a zostávajúcim trvaním 9 minút.

(aaps-screens-target)=

#### Cieľ

![Zostávajúci čas dočasného cieľa](../images/main/main_temp_target.png)

Aktuálna cieľová glykémia je zobrazená v rámčeku cieľa pod IOB a COB.

Ťuknutím na rámček cieľa otvoríte obrazovku **[Dočasný cieľ](../DailyLifeWithAaps/TempTargets.md)**. Kým beží [scéna](../DailyLifeWithAaps/Scenes.md), ťuknutie namiesto toho otvorí panel **Scény**, kde zmeníte cieľ scény (pozrite [Zmena bežiacej scény](#scenes-change-running)).

1. Bežné zobrazenie: cieľový rozsah definovaný vo vašom profile.
2. Ak je nastavený dočasný cieľ, rámček ukazuje ikonu použitej predvoľby v jej farbe a v zátvorke zostávajúci čas v minútach.

Rámčeky nemajú farebné pozadie. Rámček dočasného cieľa dostane slabo viditeľný pruh, kým dočasný cieľ beží, a ako čas plynie, rastie cez neho tmavší odtieň ako ukazovateľ priebehu.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Vizualizácia dynamickej úpravy cieľa

Pri použití [algoritmu SMB](#Config-Builder-aps) a funkcie [Autosens](#Open-APS-features-autosens) dokáže **AAPS** dynamicky upraviť váš cieľ na základe citlivosti.

V [nastaveniach OpenAPS SMB](#Preferences-openaps-smb-settings) povoľte jednu alebo obe tieto možnosti:

* „Citlivosť zvyšuje cieľ“ a/alebo
* „Rezistencia znižuje cieľ“

Ak **AAPS** zistí rezistenciu alebo citlivosť, cieľ sa zmení oproti hodnote z profilu a zobrazený cieľ zmení farbu, aby naznačil úpravu.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, bazál a citlivosť

![IOB, COB, bazál a citlivosť](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: aktívny inzulín (insulin on board) – množstvo aktívneho inzulínu vo vašom tele, zobrazené ako veľké číslo vedľa glykémie  
    Hodnota aktívneho inzulínu by bola nulová, keby bežal iba váš štandardný bazál a nezostával žiadny inzulín z predchádzajúcich bolusov. 
    * IOB môže byť záporný, ak bol v poslednom čase aktívny znížený bazál.
    * Ťuknutím na IOB zobrazíte rozdelenie na bolusový a bazálny inzulín (prvý dialóg na obrázku – tu so záporným IOB po období zníženého bazálu)
2. **COB**: [aktívne sacharidy (carbs on board)](../DailyLifeWithAaps/CobCalculation.md) – zatiaľ nevstrebané sacharidy, ktoré ste zjedli skôr, zobrazené ako veľké číslo vedľa IOB 
    * Sacharidy, ktoré ste zadali na neskorší čas, sa do COB zatiaľ nepočítajú. Zobrazujú sa na mieste názvu COB, napríklad **50 g neskôr**.
    * **pomalé vstrebávanie sacharidov** pod hodnotou COB znamená, že sa vaše sacharidy počas viac než štvrtiny poslednej hodiny vstrebávali pomalšie, než **AAPS** očakáva, takže COB môže byť príliš vysoké. Je to rovnaké pravidlo ako pri [varovaní bolusovej kalkulačky](#AapsScreens-wrong-cob-detection).
3. Rámček **inzulín teraz** zobrazuje, čo okruh práve robí s inzulínom: malú ikonu, dočasný bazál ako percento vášho bazálu z profilu (**100%**, keď beží bazál z profilu) a SMB podané pri poslednom behu okruhu, napríklad **0% +0,4 U**. Ikona je malá plocha IOB so šípkou vedľa nej. Keď okruh inzulín pridáva (viac bazálu alebo SMB), plocha stúpa a šípka smeruje **nahor**. Keď okruh inzulín uberá (menej bazálu), plocha klesá a šípka smeruje **nadol**. Bez zmeny je plocha rovná a slabo viditeľná a šípku nahradí znak rovnosti.
4. Rámček **citlivosti** zobrazuje výsledok funkcie [Autosens](#Open-APS-features-autosens) slovami: **Rezistentný +5%**, keď inzulín účinkuje slabšie, než predpokladá váš profil (okruh ho použije viac), **Citlivý −10%**, keď účinkuje silnejšie (okruh ho použije menej), **Normálna**, keď sa od vášho profilu líši o menej než 5 %, a **Vypnutá**, keď je Autosens vypnutý alebo ešte nemá výsledok. Ťuknutím naň zobrazíte podrobnosti (druhý dialóg na obrázku): dialóg sa začína jednoduchou vetou, napríklad *Inzulín účinkuje približne o 5% slabšie, než predpokladá váš profil. Okruh preto používa približne o 5% viac inzulínu.*, potom zobrazuje hodnotu Autosens, ISF z profilu a účinnú ISF. Pri [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) vám pripomenie, že používaná ISF sa mení aj s vašou glykémiou. Ak okruh pracuje s inou hodnotou, ako je posledný výsledok Autosens (napríklad preto, že dočasný cieľ mení vašu citlivosť), dialóg zobrazí túto hodnotu aj ako **Autosens v algoritme**.

Dialóg IOB, ktorý sa otvorí ťuknutím na IOB:

![Dialóg IOB s bolusovým IOB a bazálnym IOB](../images/main/main_chip_iob.png)

Ťuknutím na rámček inzulín teraz zobrazíte bežiaci dočasný bazál, kedy sa začal a ako dlho už beží:

![Dialóg dočasného bazálu](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Požadované sacharidy

![Požadované sacharidy zobrazené nad hodnotou COB](../images/main/main_screen_carbs_required.png)

Návrhy na sacharidy sa zobrazia, keď systém zistí potrebu ďalších sacharidov. Množstvo, napríklad **Vyžaduje sa 45 g**, je zobrazené na mieste názvu COB nad hodnotou COB. Ak ste zadali aj sacharidy na neskorší čas, zobrazia sa požadované sacharidy, pretože tie treba riešiť teraz.

V tomto prípade si algoritmus oref myslí, že vám nebude stačiť nulový dočasný bazál a preto budete potrebovať ďalšie sacharidy.

Upozornenia na sacharidy sú oveľa sofistikovanejšie ako tie z bolusovej kalkulačky. Návrh sacharidov sa môže zobraziť, aj keď bolusová kalkulačka nezobrazuje chýbajúce sacharidy.

Upozornenia na potrebu sacharidov je možné v prípade potreby odoslať do Nightscoutu, v takom prípade sa upozornenie zobrazí a pošle ďalej.

(aaps-screens-status-lights)=

### Sekcia C – Riadok stavu

![Riadok stavu](../images/main/main_status_row.png)

Riadok stavu vizuálne upozorňuje na

* Vek kanyly
* Vek inzulínu (koľko dní sa používa zásobník) a stav zásobníka (jednotky)
* Vek senzora
* Vek a úroveň nabitia batérie pumpy (%)

Pri prekročení limitu sa hodnoty zobrazia žltou farbou.

Ak je prekročená kritická hodnota, hodnoty sa zobrazia červenou farbou.

Vek sa vždy zobrazuje v skrátenej podobe, bez ohľadu na veľkosť obrazovky: *4h* v prvý deň, neskôr *3d4h*.

Limity môžete zmeniť cez malú ikonu **Nastavenia**, ktorá sa zobrazí, keď je riadok stavu **rozbalený** (šípka vpravo) – pozrite [Indikátory stavu](#Preferences-status-lights).

Rozbalený panel stavu má na konci niektorých riadkov aj tlačidlo na zaznamenanie výmeny, ktoré vynuluje príslušný vek: **Pridať** v riadku **Senzor** zaznamená zavedenie senzora. Ak to vaša pumpa podporuje, v riadkoch **Kanyla** (alebo **Náplasťová pumpa**) a **Inzulín** sa zobrazí **Plnenie/doplňovanie** a v riadku **Batéria pumpy** tlačidlo **Pridať**.

![Rozbalený panel stavu s tlačidlom Plnenie/doplňovanie v riadkoch Kanyla a Inzulín a s tlačidlom Pridať v riadkoch Senzor a Batéria pumpy](../images/main/main_status_row_expanded.png)

V závislosti od používanej pumpy sa nemusia zobraziť všetky tieto ikony.

(screens-sensor-level-battery)=

#### Úroveň nabitia senzora (batéria)

Funguje pre CGM s ďalším vysielačom, ako je MiaoMiao 2. (Technicky musí senzor posielať informácie o úrovni nabitia batérie do xDripu.)

Limity môžete nastaviť v [Indikátoroch stavu](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Sekcia D – Hlavný graf

![Hlavný graf](../images/main/main_graph.png)

Graf zobrazuje vašu glykémiu (BG) nameranú vaším glukózovým senzorom (CGM).

Posúvaním a roztiahnutím dvoma prstami na grafe zmeníte zobrazený časový úsek.

Zelená oblasť zobrazuje váš [rozsah pre zobrazenie](#Preferences-range-for-visualization) medzi Dolnou a Hornou značkou. Mriežka je nakreslená slabými bodkami. Hodnota glykémie nakreslená ako krúžok, nie ako vyplnená bodka, je odhad, ktorý **AAPS** pridal, aby vyplnil medzeru medzi dvoma hodnotami; jej farba stále ukazuje nízku hodnotu, hodnotu v rozsahu alebo vysokú hodnotu.

Tento graf zobrazuje aj tieto informácie:

* Bazál: je nakreslený v dolnej časti grafu pod Dolnou značkou (pozrite [Bazály](#aaps-screens-basals) nižšie)
* Ručné bolusy: modrý trojuholník tesne nad krivkou glykémie, ktorý ukazuje nadol na hodnotu v danom okamihu, s množstvom inzulínu
* Zadané sacharidy: oranžový trojuholník tesne pod krivkou glykémie, ktorý ukazuje nahor na hodnotu, s množstvom sacharidov. Jedlo zadané spolu s bolusom vyzerá ako jedna značka rozdelená hodnotou glykémie.
* Trojuholníky majú tri veľkosti (malý, stredný, veľký) podľa množstva v porovnaní s najväčším množstvom za deň. Ak v tom čase nie je žiadna hodnota glykémie (výpadok senzora), trojuholník sa nakreslí v spodnej časti grafu.
* Množstvo bolusu je napísané nad jeho trojuholníkom a množstvo sacharidov pod ich trojuholníkom. Keď sú značky príliš blízko pri sebe, niektoré množstvo môže byť vynechané: zobrazíte ho stlačením a podržaním grafu.
* [SMB](#Open-APS-features-super-micro-bolus-smb): malé, svetlejšie modré trojuholníky, ktoré stoja na dolnom okraji grafu a smerujú nahor
* Kontroly glykémie a kalibrácie: kreslia sa na svojej nameranej hodnote, s hodnotou a bodkovanou čiarou ku krivke senzora, aby ste ich mohli porovnať
* Cieľ podľa profilu alebo upravený dočasným cieľom: jemne sivé pásmo
* Prepnutia profilu: ikony hviezdičky v hornej časti grafu

Tenký pásik nad grafom glykémie ukazuje:

* Stav okruhu: svetlá farba, keď je [režim prevádzky](#AapsScreens-loop-status) iný než uzavretý okruh: modrá = otvorený okruh, fialová = LGS, červená = okruh deaktivovaný, žltá = okruh pozastavený, sivá = pumpa odpojená, oranžová = superbolus. História týchto zmien je uvedená v časti [Režim prevádzky](#AapsScreens-running-mode)
* Udalosti, ako sú oznámenia, pohyb alebo poznámky, ako sivé ikony. Ikony, ktoré by sa prekrývali, sa spoja do jednej ikony s počtom udalostí. Ťuknutím na ikonu alebo farbu zistíte, čo znamená.

Bodky, ktoré ukazujú, kde **AAPS** musel vstrebávanie sacharidov odhadnúť (záložný výpočet COB, pozrite [Výpočet COB](../DailyLifeWithAaps/CobCalculation.md)), sú na čiare COB v grafe COB.

Ťuknutím na **kontrolu glykémie** v grafe zobrazíte jej hodnotu a poznámku, ak ste ju napísali.

(aaps-screens-graph-press-and-hold)=

#### Zobrazenie hodnôt v danom čase

**Stlačte a chvíľu podržte** graf glykémie, aby ste videli hodnoty pri jednom meraní. Bodka označí najbližšiu hodnotu, vo všetkých grafoch sa v tom čase nakreslí prerušovaná čiara a okno v hornej časti grafu zobrazí:

* čas a hodnotu glykémie
* IOB, COB (iba ak je nad 0 g) a bazálnu dávku v tom čase – ikona bazálu ukazuje, či bežal dočasný bazál, rovnako ako na hlavnej obrazovke
* každý bolus, SMB alebo sacharidy v tom čase, s rovnakými trojuholníkmi ako v grafoch

Držte prst na obrazovke a posúvaním doľava alebo doprava prechádzajte od jednej hodnoty k ďalšej. Pri každej hodnote pocítite jemné cvaknutie a graf sa počas toho neposúva. Okno zostane zobrazené 2 sekundy po zdvihnutí prsta.

Rovnako to funguje aj v [ďalších grafoch](#aaps-screens-additional-graphs) pod grafom glykémie (IOB, COB...): stlačte a podržte ktorýkoľvek z nich.

![Stlačenie a podržanie grafu glykémie: okno zobrazuje čas, glykémiu, IOB a bazál](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Zmeny času

Keď čas v telefóne skočil, pri prechode na letný alebo zimný čas alebo v novom časovom pásme, označí tento okamih v grafe glykémie prerušovaná zvislá čiara s malou ikonou hodín na jej spodnom konci. Rovnaká prerušovaná čiara prechádza aj [ďalšími grafmi](#aaps-screens-additional-graphs) nižšie.

![Značka zmeny času: prerušovaná čiara s ikonou hodín vedľa čiary „teraz“](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Aktivovať voliteľné údaje

Stlačením ikony **ceruzky** v pravom hornom rohu grafu otvoríte nastavenia grafu:

![Nastavenie hlavného grafu](../images/main/main_graph_settings.png)

* **Výška grafu** určuje, aký vysoký bude graf.
* **AKT** pridá krivku aktivity inzulínu: plnú žltozelenú čiaru <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (nezamieňajte si ju s bodkovanou žltou predikciou UAM)
* **PRED** pridá [predikčné čiary](#aaps-screens-prediction-lines) (pozrite nižšie)

(aaps-screens-prediction-lines)=

#### Predikčné čiary

Keď je **PRED** zapnuté, AAPS kreslí svoje predikcie ako **bodkované čiary** vpravo od čiary „teraz“. Každá predikcia má svoju farbu. Tmavá téma používa svetlejšie odtiene tých istých farieb a čiara vo vnútri zeleného cieľového rozsahu môže vyzerať trochu zelenšie.

| Čiara                     | Svetlá téma                                                                                                                       | Tmavá téma                                                                                                                         | Čo predpovedá                            |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **IOB** (modrá)           | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | iba inzulín                              |
| **COB** (oranžová)        | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | aktívne sacharidy                        |
| **UAM** (žltá)            | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | neohlásené jedlo                         |
| **ZT** (azúrová)          | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | nulový dočasný bazál (inzulín zastavený) |
| **aCOB** (svetlooranžová) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | iba starší algoritmus AMA                |

Keď dve predikcie dávajú rovnaké hodnoty, ich bodky sa prekrývajú a vidíte iba jednu z farieb (napríklad UAM nad IOB, keď je glykémia stabilná).

* Čiara **COB** (oranžová): [aktívne sacharidy](CobCalculation.md) (oranžová sa v celom AAPS používa pre COB a sacharidy)
    
    Táto predikčná čiara ukazuje, kam sa bude uberať vaša glykémia (nie samotný COB!) na základe aktuálnych nastavení **Profilu**, za predpokladu, že odchýlky spôsobené vstrebávaním sacharidov zostanú konštantné. Táto čiara sa zobrazí, iba ak sú známe COB.

* Čiara **IOB** (modrá): aktívny inzulín (modrá sa v celom AAPS používa pre IOB a inzulín)
    
    Táto predikčná čiara ukazuje, čo by sa stalo iba pod vplyvom inzulínu. Napríklad ak ste si podali inzulín a potom ste nezjedli žiadne sacharidy.

* Čiara **ZT** (azúrová): nulový dočasný bazál (predpovedaná glykémia, keby sa nastavil dočasný bazál 0 %)
    
    Táto predikčná čiara ukazuje, ako by sa zmenila krivka glykémie, keby pumpa zastavila všetko podávanie inzulínu (0 % TBR). Čiara sa skončí, keď stúpne nad váš cieľ.
    
    *Táto čiara sa zobrazí iba vtedy, keď sa používa algoritmus [SMB](#Config-Builder-aps).*

* Čiara **UAM** (žltá): [neohlásené jedlá](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Neohlásené jedlá znamenajú, že systém zistil výrazný nárast glykémie spôsobený jedlom, adrenalínom alebo inými vplyvmi. Táto predikčná čiara je podobná **oranžovej čiare COB**, ale predpokladá, že odchýlky budú klesať konštantnou rýchlosťou (predĺžením súčasnej rýchlosti poklesu).
    
    *Táto čiara sa zobrazí iba vtedy, keď sa používa algoritmus [SMB](#Config-Builder-aps), v nastaveniach OpenAPS SMB je zapnuté **Povoliť UAM** a glykémia stúpa viac, ako vysvetľuje samotný inzulín.*

* Čiara **aCOB** (bledá, priehľadná oranžová): zrýchlené vstrebávanie sacharidov
    
    Podobne ako COB, ale predpokladá pevnú rýchlosť vstrebávania sacharidov 10 mg/dl/5 min (0,555 mmol/l/5 min). Zastarané a s obmedzenou užitočnosťou.
    
    *Táto čiara sa zobrazí iba vtedy, keď sa používa starší algoritmus [AMA](#Config-Builder-aps).*

Vaša skutočná krivka glykémie sa zvyčajne nachádza uprostred týchto čiar alebo blízko tej, ktorej predpoklady sa najviac podobajú vašej situácii.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Ako AAPS mení predikcie na rozhodnutie o dávke

AAPS nedávkuje inzulín iba podľa vašej aktuálnej glykémie – v každom cykle okruhu (zhruba každých 5 minút) posúdi všetky vyššie uvedené predikčné čiary spolu a určí najbezpečnejší postup.

Základné pravidlo je **bezpečnosť na prvom mieste**: ak *ktorákoľvek* predikčná čiara v akomkoľvek časovom úseku klesne pod váš dolný bezpečnostný limit, AAPS nastaví nulový dočasný bazál (dočasný bazál 0 %) a ďalší inzulín nepodá, aj keď je vaša aktuálna glykémia vysoká. Až keď všetky predikčné čiary zostanú nad týmto limitom, AAPS zváži podanie ďalšieho inzulínu.

Keď je bezpečné podať viac inzulínu, AAPS sa pozrie, kde má glykémia podľa spojených predikcií nakoniec skončiť (**konečná glykémia**), a vypočíta, aká korekcia je potrebná na vrátenie tejto konečnej glykémie na cieľ – podá ju buď ako zvýšený dočasný bazál, alebo (ak je povolený algoritmus oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)) ako malý okamžitý bolus. Ak je glykémia teraz vysoká, ale už sama dostatočne klesá, AAPS počká alebo môže dokonca znížiť bazálnu dávku, namiesto aby pridal inzulín, ktorý by neskoršiu nízku glykémiu ešte viac prehĺbil.

Príklady tejto logiky rozhodovania so skutočnými snímkami obrazovky nájdete v časti [scenáre dávkovania v Príručke pre lekárov](#clinicianguide-dosing-scenarios) – sú napísané pre lekárov, ale platia pre každého používateľa AAPS.

*Úplný technický popis výpočtu týchto predikcií a z nich vyplývajúceho rozhodnutia o dávke nájdete v [dokumentácii OpenAPS k determine-basal](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Bazály

Bazál je nakreslený v dolnej časti grafu glykémie svetlejšou modrou, aby zostal pod Dolnou značkou: najvyšší zobrazený bazál siaha o niečo vyššie než do polovice Dolnej značky.

**Plná modrá** čiara zobrazuje bazálnu dávku podávanú vašou pumpou a zodpovedá skutočnému podávaniu v čase. Plocha pod ním je jemne vyplnená.

**Čiarkovaná modrá** čiara ukazuje, aká by bola bazálna dávka bez úprav dočasným bazálom (TBR).

#### Aktivita

**Tenká žltá** čiara zobrazuje aktivitu inzulínu.

Vychádza z očakávaného poklesu glykémie vplyvom inzulínu vo vašom tele, ak by neboli prítomné žiadne iné faktory (napríklad sacharidy).

(AapsScreens-section-g-additional-graphs)=

(aaps-screens-additional-graphs)=

### Sekcia E – Ďalšie grafy

Pod hlavným grafom môžete aktivovať ďalšie grafy. V [Jednoduchom móde](#preferences-simple-mode) sú ďalšie grafy prednastavené a nedajú sa zmeniť. Ak chcete nastaviť vlastnú konfiguráciu ďalších grafov, vypnite **Jednoduchý mód**.

Ďalšie grafy nasledujú hlavný graf: keď posúvate alebo zväčšujete graf glykémie, pohybujú sa s ním. Posunutie prsta do strany na ďalšom grafe tiež posunie všetky grafy. Nemajú vlastné časové popisy – čas odčítajte z grafu glykémie.

Ak chcete nastaviť ďalší graf, stlačte ikonu **ceruzky** v jeho pravom hornom rohu:

![Ďalšie nastavenia grafov](../images/main/main_additional_graph_settings.png)

Vyberte rámčeky zodpovedajúce údajom, ktoré chcete v tomto grafe vidieť; tlačidlo **Odstrániť** graf vymaže.

Nová inštalácia **AAPS** sa začína bez grafu pod grafom glykémie, pretože graf glykémie už ukazuje bazál, bolusy, SMB a sacharidy. Ak ste **AAPS** používali už predtým, vaše grafy zostanú zachované: IOB (s Aktivitou) a COB sa po aktualizácii naďalej zobrazujú pod grafom glykémie.

Ak chcete vytvoriť ďalší graf, stlačte **Pridať graf** pod posledným grafom a rovnako vyberte jeho rámčeky:

![Pridať graf](../images/main/graph_add.png)

Nový graf sa pridá pod ostatné – tu druhý ďalší graf so **SENS%** a **DEV**:

![Hlavná obrazovka s druhým ďalším grafom](../images/main/main_screen_additional_graph.png)

Väčšina používateľov považuje nasledujúcu konfiguráciu ďalších grafov za postačujúcu:

* Graf 1 s IOB, BAS
* Graf 2 s COB, zmenou citlivosti
* Graf 3 s odchýlkami a BGI.

#### Celkový inzulín (ABS)

Aktívny inzulín vrátane bolusov **a bazálu**.

(aaps-screens-iob)=

#### Aktívny inzulín (IOB)

Zobrazuje inzulín, ktorý máte v tele (= aktívny inzulín vo vašom tele). Zahŕňa inzulín z bolusov a dočasného bazálu (**ale nezahŕňa bazálne dávky nastavené vo vašom profile**).

Ak by počas DIA neboli žiadne [SMB](#Open-APS-features-super-micro-bolus-smb), žiadne bolusy a žiadna TBR, táto hodnota by bola nulová.

SMB sa zobrazujú v [grafe glykémie](#aaps-screens-main-graph) ako malé modré trojuholníky na jeho dolnom okraji, v troch veľkostiach podľa množstva v porovnaní s najväčším SMB dňa.

IOB môže byť záporný, ak nemáte žiadny zostávajúci bolus a dlhší čas máte nulový alebo nízky dočasný bazál.

Ubúdanie závisí od vašich [nastavení DIA a typu inzulínu](#Config-Builder-insulin-dia).

#### Aktívne sacharidy (COB)

Zobrazuje sacharidy, ktoré máte v tele (= aktívne, ešte nevstrebané sacharidy).

Ich ubúdanie závisí od [odchýlok, ktoré zistí algoritmus](../DailyLifeWithAaps/CobCalculation.md).

Ak zistí vyššiu absorpciu sacharidov, ako sa očakávalo, podá sa inzulín, čo zvýši IOB (viac alebo menej, v závislosti od vašich bezpečnostných nastavení).

#### Zmena citlivosti (SENS%)

Zobrazuje citlivosť, ktorú zistila funkcia [Autosens](#Open-APS-features-autosens).

Citlivosť je výpočet citlivosti na inzulín v dôsledku cvičenia, hormónov atď.

Upozorňujeme, že musíte plniť [Cieľ 8](#objectives-objective8), aby detekcia citlivosti/[Autosens](#Open-APS-features-autosens) automaticky upravila množstvo podaného inzulínu. Pred dosiahnutím tohto cieľa sa čiara v grafe zobrazí len pre informáciu.

### Premenlivá citlivosť (VSENS)

Zobrazuje citlivosť vypočítanú funkciou [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Vyplní sa, iba ak túto funkciu používate.

(screen-heart-rate-steps)=

#### Srdcová frekvencia (HR) a kroky

Tieto údaje môžu byť dostupné pri používaní [inteligentných hodiniek s Wear OS](../WearOS/WearOsSmartwatch.md). Povoľte ich v aplikácii **AAPS** Wear a udeľte povolenie na prístup k zdravotným údajom.

Kroky sa kreslia ako stĺpce a srdcová frekvencia ako zakrivená čiara, ktorá sa preruší tam, kde hodinky neposlali žiadne údaje.

#### Odchýlky (DEV)

* **Sivé** stĺpce zobrazujú odchýlku spôsobenú sacharidmi.
* **Zelené** stĺpce zobrazujú, že glykémia je vyššia, než algoritmus očakával. Zelené stĺpce sa v [Autosens](#Open-APS-features-autosens) používajú na zvýšenie rezistencie.
* **Červené** stĺpce znázorňujú, že glykémia je nižšia, ako algoritmus očakával. Červené stĺpce sa v [Autosens](#Open-APS-features-autosens) používajú na zvýšenie citlivosti.
* **Žlté** stĺpce zobrazujú odchýlku spôsobenú UAM.
* **Čierne** stĺpce zobrazujú malé odchýlky, ktoré sa nezohľadňujú pri výpočte citlivosti

#### Vplyv na glykémiu (-BGI)

Táto čiara zobrazuje mieru, do akej by sa glykémia „mala“ zvýšiť alebo znížiť len na základe samotnej aktivity inzulínu.

![Odchýlky a BGI](../images/main/graph_dev_bgi.png)

Je vhodné zobrazovať túto čiaru spoločne so stĺpcami odchýlky. Majú rovnakú stupnicu, ale inú ako ostatné voliteľné údaje, preto je dobré zobraziť ich v samostatnom grafe, ako je ukázané vyššie. Porovnanie čiary BGI a stĺpcov odchýlok je ďalší spôsob, ako pochopiť, ako kolíše **glykémia**. Tu, v čase označenom **1**, sú stĺpce odchýlok vysoko nad čiarou BGI: glykémia stúpa viac, ako vysvetľuje samotná aktivita inzulínu (napríklad po sacharidoch). V čase označenom **2** sú stĺpce odchýlok pod nulou (červené): glykémia je nižšia, ako algoritmus očakával.

### Sekcia F – Lišta Rýchleho spustenia

![Lišta Rýchleho spustenia](../images/main/main_quicklaunch_toolbar.png)

Plávajúca lišta v dolnej časti obrazovky obsahuje vaše akcie **[Rýchleho spustenia](../DailyLifeWithAaps/QuickLaunch.md)**. Malé **ozubené koliesko** otvorí nastavenie Rýchleho spustenia, kde vyberiete, ktoré tlačidlá sa zobrazia (ošetrenia, záznamy v Starostlivosti, akcie CGM, obrazovky z panela **Spravovať**, tlačidlá [Rýchleho sprievodcu](../DailyLifeWithAaps/QuickWizards.md), [Scény](../DailyLifeWithAaps/Scenes.md) a ďalšie).

Typické nastavenie je zobrazené vyššie: **Inzulín**, **Sacharidy** a **Bolusová kalkulačka**.

Keď je pumpa **odpojená**, tlačidlá ošetrení zostávajú na lište, napríklad na zaznamenanie inzulínu podaného perom (pozrite [Inzulín](#aaps-screens-buttons-insulin) nižšie). Tie isté akcie sú dostupné aj v [paneli Ošetrenia](#aaps-screens-treatments-sheet) v dolnej navigácii.

(aaps-screens-buttons-insulin)=

#### Inzulín

![Dialóg Inzulín](../images/v4/Screens/insulin_dialog.png)

Na podanie určitého množstva inzulínu bez použitia [bolusovej kalkulačky](#aaps-screens-bolus-wizard).

Zapnutím **Spustiť dočasný cieľ Pred jedlom** môžete automaticky spustiť [dočasný cieľ Pred jedlom](#TempTargets-eating-soon-temp-target).

Ak nechcete podať bolus pumpou, ale iba zaznamenať množstvo inzulínu (napr. inzulín podaný perom), zapnite „**Bolus bude iba zaznamenaný (pumpa ho nepodá)**“. Ďalší riadok **Čas**, nastavený na **Teraz**, vám umožní zaznamenať injekciu inzulínu podanú v minulosti: zmeňte ho tlačidlami **-** / **+** alebo ťuknite na šípku a zadajte minúty alebo vyberte dátum a čas.

![Riadok Čas, zbalený](../images/v4/Screens/insulin_dialog_record_only_time.png) ![Riadok Čas, otvorený šípkou](../images/v4/Screens/insulin_dialog_time_open.png)

Tlačidlami **+0.5 / +1.0 / +2.0** môžete rýchlo zvýšiť množstvo inzulínu. Hodnoty prírastkov môžete zmeniť v [nastaveniach bolusovej kalkulačky](#Preferences-deliver-this-part-of-bolus-wizard-result).

Dialóg Inzulín môžete použiť aj vtedy, keď je pumpa pozastavená alebo odpojená, napr. na zaznamenanie inzulínu podaného perom. V tomto prípade je „**Bolus bude iba zaznamenaný (pumpa ho nepodá)**“ zapnuté natrvalo (zobrazené červenou) a objavia sa ďalšie polia na výber typu inzulínu a posunu **Čas** pre injekciu podanú v minulosti:

![Dialóg Inzulín pri odpojenej pumpe](../images/main/insulin_dialog_pump_disconnected.png)

#### Sacharidy

![Dialóg Sacharidy](../images/v4/Screens/carbs_dialog.png)

Zadávanie sacharidov bez podávania bolusu.

Niektoré [prednastavené dočasné ciele](#TempTargets-hypo-temp-target) (Hypoglykémia, Pred jedlom, Aktivita) môžete spustiť priamo prepínačmi hore.

**Čas sacharidov**: Kedy budete jesť / ste jedli sacharidy.

**Trvanie**: Používa sa pre [„predĺžené sacharidy“](ExtendedCarbs.md). Tento riadok je zbalený, aby ste doň omylom nezadali gramy: zmeňte ho tlačidlami **-** / **+** alebo ťuknite na šípku, otvorte ho a zadajte hodnotu.

Tlačidlami **+5 / +10 / +20** môžete rýchlo zvýšiť množstvo sacharidov.

#### Rýchly sprievodca

Jedným vopred nastaveným tlačidlom jednoducho zadáte množstvo sacharidov a nastavíte základy výpočtu.

Podrobnosti sa nastavujú v časti [Rýchly sprievodca](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Sekcia G – Dolná navigácia

Dolná navigačná lišta poskytuje prístup k:

* **Ošetrenia** – panel rýchlych akcií s vašimi akciami ošetrení:
    
    ![Panel Ošetrenia](../images/v4/Screens/treatments_sheet.png)

* **Scény** – otvorí panel, kde je hore bežiaca scéna alebo [scéna Prebiehajúca](#scenes-ongoing), potom vaše [scény](../DailyLifeWithAaps/Scenes.md) a pravidlá **automatizácie** označené ako **Akcia používateľa**. Odtiaľto ich spúšťate; položky, ktoré sa teraz nedajú spustiť, sú zosivené a je pri nich uvedený dôvod. **Ceruzka** v hornej časti panela otvorí **Spravovať → Scény**.

* **Spravovať** – miesto pre všetko, čo v **AAPS** spravujete: Profil, Nastavenia inzulínu, Dočasný cieľ, Rýchly sprievodca, Scény, Automatizácia, Jedlo, Striedanie miest, Pumpa a Autorizovaní klienti. Pod nimi sú akcie pre zariadenia a bazál, napríklad Zavedenie senzora a Dočasný bazál. Niektoré položky sa zobrazia, iba ak sa týkajú vášho nastavenia – napríklad Plnenie/doplňovanie a výmena batérie závisia od vašej pumpy a Dočasný bazál, Predĺžený bolus a záznamy v Starostlivosti sú v [Jednoduchom móde](#preferences-simple-mode) skryté:
    
    ![Panel Spravovať](../images/v4/Screens/manage_sheet.png)

* **Ciele** – váš postup v [Cieľoch](../SettingUpAaps/CompletingTheObjectives.md); odznak ukazuje, koľko ich je splnených. Táto položka zmizne, keď sú všetky ciele splnené, a v **AAPSClient** nie je.

(aaps-screens-notifications)=

#### Notifikácie

Nad dolnou lištou vpravo sa môže zobraziť **bublina notifikácií**. Zhromažďuje aktívne notifikácie **AAPS**; malé číslo ukazuje, koľko ich je. Jej farba zodpovedá najdôležitejšej z nich: červená pre naliehavú správu, zelená pre jednoduchú informáciu.

![Hlavná obrazovka s bublinou notifikácií](../images/main/main_screen_notification_bubble.png)

Ťuknutím na bublinu otvoríte panel **Notifikácia**. Pri každej správe je uvedený čas, kedy vznikla. Stlačením **Zatvoriť** pod správou ju odstránite; niektoré správy majú namiesto toho iné tlačidlo, ktoré vás prenesie k nastaveniu, ktoré si vyžaduje vašu pozornosť.

![Panel notifikácií s jednou správou a jej tlačidlom Zatvoriť](../images/main/main_notification_panel.png)

(bolus-wizard)=

(aaps-screens-bolus-wizard)=

## Bolusová kalkulačka

![Bolusová kalkulačka](../images/v4/Screens/bolus_wizard.png)

Keď chcete podať bolus k jedlu, zvyčajne ho podávate odtiaľto.

### Sekcia I

Hlavička **Výpočet** zobrazuje vypočítaný bolus. Ak aktívny inzulín (IOB) už prevyšuje vypočítaný bolus, zobrazí sa iba množstvo sacharidov, ktoré ešte treba zjesť.

Bolusovú kalkulačku môžete použiť pri akejkoľvek aktuálnej **glykémii**, aj keď je príliš vysoká alebo príliš nízka. Ak je **glykémia** nad cieľom, k bolusu na jedlo sa pridá korekcia. Ak je **glykémia** pod cieľom, bolus sa zníži, a ak je aktívneho inzulínu viac, ako je potrebné, kalkulačka namiesto návrhu inzulínu ukáže, koľko sacharidov ešte treba zjesť.

Riadok ikon pod hlavičkou ukazuje, ktoré vstupy idú do výpočtu (glykémia, trend, IOB, dočasný cieľ, COB). Stlačením ikony tento vstup do výpočtu zahrniete / vylúčite; ikona **(i)** zobrazí podrobné čísla výpočtu.

#### Kombinácie COB a IOB a ich význam

* Z bezpečnostných dôvodov nemožno vstup IOB vypnúť, keď je zapnutý COB, pretože by hrozilo riziko príliš veľa inzulínu, keďže **AAPS** by nezohľadnil už podaný inzulín.
* Ak zapnete COB a IOB, zohľadnia sa nevstrebané sacharidy, ktoré ešte nie sú pokryté inzulínom, + všetok inzulín podaný ako TBR alebo SMB.
* Ak zapnete IOB bez COB, **AAPS** zohľadní už podaný inzulín, ale neodpočíta ho voči sacharidom, ktoré sa ešte majú vstrebať. To vedie k upozorneniu na „chýbajúce sacharidy“.
* Ak podávate bolus na **ďalšie jedlo** krátko po boluse k jedlu (napr. dezert navyše), môže byť užitočné **vypnúť všetky vstupy**. Takto sa pridávajú iba nové sacharidy, pretože hlavné jedlo sa nemusí hneď vstrebať, a preto sa IOB krátko po boluse k jedlu nebude presne zhodovať s COB.
* Z bezpečnostných dôvodov sa **dočasný cieľ** zahrnie do výpočtu, iba ak jeho vstup zapnete ručne.

(AapsScreens-section-j)=

### Sekcia J – Vstupné polia

Do poľa **Sacharidy** zadáte svoj odhad množstva sacharidov **v gramoch**, na ktoré chcete podať bolus; tlačidlá **+** pod ním rýchlo pridajú sacharidy. **AAPS** pracuje iba s gramami: ak počítate v chlebových jednotkách alebo výmenných jednotkách (*napr.* výmenné jednotky DAFNE „CHO“), pred zadaním ich prepočítajte na gramy. Pozrite si [poznámku o chlebových jednotkách](#your-aaps-profile-insulin-to-carbs-ratio) na stránke o profile.

#### Typ sacharidov: chlieb, koláč alebo pizza

Pod poľom **Sacharidy** tlačidlá **Chlieb**, **Koláč** a **Pizza** oznámia **AAPS**, ako rýchlo sa jedlo vstrebe. Pri možnostiach **Koláč** a **Pizza** bolus pokryje teraz iba časť sacharidov a zvyšok sa pridá neskôr ako eSacharidy. Percentá a časovanie nájdete v časti [Typ sacharidov: chlieb, koláč alebo pizza](#AapsScreens-carbs-type) na stránke o predĺžených sacharidoch.

Riadok **Korekcia** slúži na úpravu konečnej dávky, ak to z nejakého dôvodu potrebujete.

Vždy otvorené je iba pole **Sacharidy**. Ostatné riadky (**Korekcia**, **Čas sacharidov**, **Glykémia** a **Použiť percento**) sú zbalené: zobrazujú svoju hodnotu s tlačidlami **-** / **+**, takže ju môžete meniť po malých krokoch. Ťuknutím na šípku riadok otvoríte a zadáte hodnotu, ďalším ťuknutím ho zatvoríte. Tak sa vyhnete tomu, že by ste omylom zadali gramy do poľa **Korekcia**.

![Zbalené riadky v bolusovej kalkulačke](../images/v4/Screens/bolus_wizard_bottom.png)

Ťuknutím kdekoľvek na riadok **Profil** otvoríte zoznam svojich profilov; potom ťuknite na názov profilu, ktorý chcete použiť pre tento výpočet.

![Zoznam profilov v bolusovej kalkulačke](../images/v4/Screens/bolus_wizard_profile_list.png)

Pole **Čas sacharidov** slúži na predbolus: systému oznámite, že sacharidy prídu až s oneskorením. Do tohto poľa môžete zadať záporné číslo, ak podávate bolus na sacharidy zjedené skôr.

**Nastaviť upozornenie** (pripomienka jedla): keď zadáte čas sacharidov v budúcnosti, zobrazí sa prepínač „**Nastaviť upozornenie**“, aby vám v zadanom čase pripomenul, že máte zjesť sacharidy, ktoré ste zadali do **AAPS**:

![Nastavenie upozornenia pre budúce sacharidy](../images/v4/Screens/bolus_wizard_set_alarm.png)

Pripomienka sa spustí, keď je bolus podaný. Kým beží, na hlavnej obrazovke odpočítava čas lišta **Čas na jedlo** s tlačidlami **Zastaviť** a **+5 min**. **+5 min** posunie koniec čakania o päť minút neskôr a lišta ukazuje celkový čas čakania. Keď nastane čas, pripomienka zazvoní vlastným zvukom, jemnou kuchynskou minútkou. Okrem tlačidiel **Stíšiť alarm** (obrazovka zostane otvorená) a **Stíšiť a zavrieť** ponúka obrazovka alarmu aj **+5 min**, ktoré spustí nové päťminútové čakanie. Po zazvonení lišta ukazuje *Čas vypršal* s tlačidlami **+5 min** a **Zatvoriť**; **Stíšiť a zavrieť** odstráni aj lištu. Kým pripomienka beží, notifikácia v telefóne ukazuje, kedy zazvoní, napríklad *Zazvoní o 19:25*, a v hlavičke zobrazuje zostávajúci čas; hodinky túto notifikáciu druhýkrát nezobrazia. Lišta a alarm sa zobrazujú aj v **AAPSClient** a na [hodinkách](#WearOsSmartwatch-wizard-carb-time). Pripomienka nevytvára minútku v aplikácii Hodiny vo vašom telefóne. Ak Android nedovolí **AAPS** nastavovať alarmy, kalkulačka vás požiada, aby ste v nastaveniach Androidu povolili pre **AAPS** *Alarmy a pripomienky*. Zvonček sa pri čase sacharidov v minulosti neponúka.

![Lišta Čas na jedlo na hlavnej obrazovke s tlačidlami +5 min a Zastaviť](../images/main/main_eat_reminder_bar.png)

![Obrazovka alarmu Čas na jedlo: +5 min, Stíšiť alarm, Stíšiť a zavrieť](../images/main/eat_reminder_alarm.png)

Pole **Glykémia** je zvyčajne už vyplnené poslednou hodnotou z vášho CGM. Ak nemáte funkčný CGM, pole bude prázdne. Keď je hodnota aktuálna, riadok **Glykémia** zostane zbalený. Pokiaľ je kalkulačka otvorená, pole sa aktualizuje podľa nových hodnôt, až kým ho sami nezmeníte.

Tlačidlo s výsledkom v dolnej časti zobrazuje navrhovaný bolus; po jeho stlačení sa pred podaním inzulínu zobrazí žiadosť o potvrdenie. Kým sa čaká na potvrdenie, okruh nepodáva žiadne SMB, takže bolus, ktorý potvrdíte, je stále správny. Ak sa práve v tej chvíli podáva SMB, **OK** počká, kým sa dokončí.

Dobré vedieť:

* Ak je vypočítaný bolus vyšší ako váš **[Maximálny bolus](#Preferences-maximum-bolus)**, zníži sa na maximálny bolus a potvrdenie zobrazí varovanie „Použité obmedzenie bolusu“. [Rýchly sprievodca](../DailyLifeWithAaps/QuickWizards.md) sa v takom prípade namiesto toho odmietne.
* Keď sa bolus iba zaznamenáva (napríklad keď je pumpa odpojená), varovanie „**Bolus bude iba zaznamenaný (pumpa ho nepodá)**“ zostáva v hornej časti dialógu, aj keď posúvate obsah.
* Bolus, ktorý podáte ručne, má prednosť pred [SMB](#Open-APS-features-super-micro-bolus-smb), ktorý čaká na podanie: SMB sa zruší a okruh znova prepočíta. Ak sa práve podáva SMB, váš bolus sa odmietne so správou „Práve prebieha podávanie SMB. Skúste to znova po jeho dokončení.“ Nepodá sa žiadny inzulín a sacharidy zadané s týmto bolusom sa neuložia: chvíľu počkajte a zadajte ich znova.

(AapsScreens-wrong-cob-detection)=

#### Chybná detekcia COB

![Pomalé vstrebávanie sacharidov](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Ak sa po použití bolusovej kalkulačky zobrazí vyššie uvedené upozornenie, **AAPS** zistil, že vypočítaná hodnota COB môže byť nesprávna. Ak si teda chcete znova podať bolus po predchádzajúcom jedle s COB, dávajte pozor na predávkovanie!

Podrobnosti nájdete v tipoch na [stránke s výpočtom COB](#CobCalculation-detection-of-wrong-cob-values).

Hľadáte kartu **Akcie** z **AAPS** 3.x? Jej funkcie sa presunuli na hlavnú obrazovku, do panela **Spravovať** a na lištu Rýchleho spustenia: pozrite [Kam zmizla karta Akcie?](#screens-action-tab).

(aaps-screens-careportal)=

## Záznamy v Starostlivosti

Vek a úrovne zobrazené v [riadku stavu](#screens-sensor-level-battery) (senzor, inzulín, kanyla, batéria pumpy) vychádzajú zo záznamov v Starostlivosti: **Plnenie/doplňovanie** (zaznamenáva výmenu miesta vpichu a zásobníka inzulínu), **Zavedenie senzora** a **Výmena batérie v pumpe**.

Môžete ich zaznamenať z rozbaleného panela stavu na hlavnej obrazovke, z panela **Spravovať** alebo tlačidlami [Rýchleho spustenia](../DailyLifeWithAaps/QuickLaunch.md).

**Plnenie/doplňovanie** zaznamená výmenu miesta vpichu a/alebo výmenu zásobníka inzulínu a môže podať množstvo na plnenie:

![Dialóg Plnenie/doplňovanie](../images/dialogs/prime_fill.png)

**Zavedenie senzora** a **Výmena batérie v pumpe** sa pýtajú iba na čas udalosti:

![Dialóg Zavedenie senzora](../images/dialogs/sensor_insert.png)

![Dialóg Výmena batérie v pumpe](../images/dialogs/pump_battery_change.png) Záznamy pohybu, oznámenia, otázky a poznámky zodpovedajú Careportalu v Nightscoute a sú špeciálnou formou poznámok.

V paneli **Spravovať** sa posuňte nadol a stlačením **Starostlivosť** zobrazíte tieto záznamy: **Kontrola glykémie**, **Poznámka**, **Pohyb**, **Otázka** a **Oznámenie**.

![Časť Starostlivosť v paneli Spravovať](../images/v4/Screens/manage_sheet_careportal.png)

**Kontrola glykémie**, **Otázka** a **Oznámenie** umožňujú zadať hodnotu glykémie (z glukomera, zo senzora alebo z iného zdroja), poznámku a čas udalosti. V záznamoch **Otázka** a **Oznámenie** je riadok glykémie zbalený a vedľa hodnoty ukazuje typ merania: ak hodnotu zmeníte, typ sa zmení zo **Senzor** na **Glukomer**.

![Otázka so zbaleným riadkom glykémie](../images/dialogs/careportal_question.png)

![Dialóg Kontrola glykémie](../images/dialogs/careportal_bg_check.png)

**Poznámka** a **Pohyb** umožňujú zadať trvanie (zbalený riadok: použite **-** / **+** alebo ťuknite na šípku a zadajte ho), poznámku a čas udalosti:

![Dialóg Pohyb](../images/dialogs/careportal_exercise.png)

Vo všetkých týchto dialógoch (**Plnenie/doplňovanie**, **Zavedenie senzora**, **Výmena batérie v pumpe** a záznamy v Starostlivosti) sa pre čas udalosti používa rovnaký riadok **Čas** ako v [dialógu Inzulín](#aaps-screens-buttons-insulin) a v bolusovej kalkulačke: tlačidlami **-** / **+** posuniete čas po 5 minútach (až jeden týždeň dozadu a 12 hodín dopredu) alebo ťuknutím na šípku vyberiete ľubovoľný dátum a čas.

## Striedanie miest

**Spravovať → Striedanie miest** zaznamenáva na mape tela, kde bola umiestnená každá kanyla a senzor, aby ste mohli miesta striedať: pozrite [Striedanie miest](#Aapsscreens-site-rotation) na stránke o pumpách a kanylách.

**TDD** (celková denná dávka) a orientačné pravidlo pre pomer bazálu a bolusu sú vysvetlené pri [karte Inzulín v Štatistikách](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Inzulín

![Obrazovka Inzulín](../images/manage/insulin_profile.png)

**Spravovať → Nastavenia inzulínu** zobrazuje a spravuje vaše nastavenia inzulínu. Každé nastavenie sa zobrazuje na karte s **časom vrcholu** a **[DIA](#Config-Builder-insulin-dia)**; to, ktoré sa používa, je označené **AKTÍVNY**. Pod kartou vidíte krivku aktivity. Prezývku, vrchol a DIA môžete upraviť pri každom nastavení okrem aktívneho: ak chcete zmeniť inzulín, ktorý používate, [pridajte nové nastavenie a aktivujte ho](#Config-Builder-insulin-change-active).

Čo to je a ako to nastaviť, sa dozviete v časti [Doba pôsobenia inzulínu](#Config-Builder-insulin-dia).

## Stav pumpy

![Obrazovka stavu virtuálnej pumpy](../images/v4/Pumps/virtual_pump_screen.png)

**Spravovať → Pumpa** (alebo **Konfigurácia → Pumpa → Otvoriť plugin**) zobrazuje stav vašej pumpy: posledné pripojenie, základnú bazálnu dávku, batériu, zásobník...

* Zobrazené informácie závisia od modelu vašej pumpy.
* Podrobnosti nájdete na [stránke o pumpách](../Getting-Started/CompatiblePumps.md).

## Okruh, AMA / SMB

**Konfigurácia → Okruh → Otvoriť plugin** (a **Konfigurácia → APS → Otvoriť plugin**) zobrazujú podrobnosti o výpočtoch algoritmu a o tom, prečo **AAPS** koná tak, ako koná: posledný beh, výslednú požiadavku a obmedzenia. Obrazovka **Okruh** uvádza iba obmedzenia, ktoré skutočne obmedzili podaný dočasný bazál alebo SMB (a prečo uzavretý okruh nie je povolený, ak je to tak); obrazovka **APS** uvádza všetky obmedzenia, ktoré vstúpili do výpočtu.

Výpočty sa robia vždy, keď systém získa nový údaj z CGM.

Viac podrobností nájdete v [časti APS na stránke Konfigurácia](#Config-Builder-aps).

(aaps-screens-profile)=

## Profil

![Profil](../images/screens/Screenshots_Profile.png)

**Spravovať → Profil** (alebo ťuknutie na názov profilu na hlavnej obrazovke) otvorí obrazovku Profil: vaše profily ako karty, medzi ktorými prechádzate potiahnutím, s tlačidlami na pridanie, úpravu, klonovanie, vymazanie a **aktiváciu** profilu.

Profil obsahuje informácie o vašich individuálnych nastaveniach diabetu, ďalšie informácie nájdete na podrobnej stránke **[Profil](../SettingUpAaps/YourAapsProfile.md)**.

## Automatizácia

![Automatizácia](../images/v4/Screens/automation_overview.png)

**Spravovať → Automatizácia** zobrazuje zoznam vašich pravidiel automatizácie. Pozrite si samostatnú stránku [tu](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Konfigurácia → Komunikácia → NSClientV3 → Otvoriť plugin** zobrazuje stav pripojenia k vašej stránke Nightscout: URL, stav websocketu, front a log synchronizácie.

Nastavenia môžete zmeniť v [nastaveniach NSClienta](#Preferences-nsclient).

V prípade problémov nájdete ďalšie informácie na tejto [stránke](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Zdroj glykémie – xDrip, BYODA...

![Obrazovka Zdroj glykémie](../images/screens/Screenshots_BGSource.png)

**Konfigurácia → Zdroj glykémie → Otvoriť plugin** zobrazuje históriu hodnôt z CGM a umožňuje odstrániť hodnoty pri poruche (napr. falošne nízke hodnoty pri stlačení senzora) alebo duplicitné hodnoty.

## História ošetrení

Otvorte **ponuku** (☰) a vyberte **História ošetrení**, kde môžete zobraziť, skontrolovať a opraviť všetko, čo **AAPS** zaznamenal: sacharidy a bolusy, dočasné bazály, dočasné ciele, prepnutia profilu, záznamy v Starostlivosti, zmeny režimu okruhu a záznamy používateľa. Pozrite [História ošetrení](#aaps-screens-treatments) na stránke Kontrola údajov.

## Prehliadač histórie

![Prehliadač histórie](../images/v4/Screens/history_browser.png)

Otvorte **ponuku** (☰) a vyberte **Prehliadač histórie**.

Umožňuje vrátiť sa späť v histórii **AAPS**. Pozrite si samostatnú stránku [Kontrola údajov > Prehliadač histórie](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Štatistiky

![Štatistiky](../images/v4/Screens/statistics.png)

Otvorte **ponuku** (☰) a vyberte **Štatistiky**.

Na štyroch kartách zobrazuje štatistiky o vašej celkovej dennej dávke, čase v rozsahu, profile glykémie počas dňa (AGP) a vzorci vášho inzulínového cyklu. Pozrite si samostatnú stránku [Kontrola údajov > Štatistiky](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Pomocník s profilom

Otvorte **ponuku** (☰) a vyberte **Pomocník s profilom**.

![Pomocník s profilom](../images/screens/profile_helper.png)

Pomocník s profilom vám umožní porovnať profily a vytvoriť počiatočné profily pre deti. Pozrite [Váš profil AAPS](../SettingUpAaps/YourAapsProfile.md) – časti [Vytvorenie profilu pre dieťa od začiatku](#your-aaps-profile-profile-from-scratch-for-a-kid) a [Porovnanie dvoch profilov](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Widgety na domovskej obrazovke

**AAPS** ponúka päť widgetov, ktoré môžete pridať na domovskú obrazovku telefónu, aby ste videli svoje údaje bez otvorenia aplikácie. Pozrite samostatnú stránku [Widgety na domovskej obrazovke](../DailyLifeWithAaps/Widgets.md).

![Widgety AAPS na domovskej obrazovke](../images/widgets/home_widgets_full_circle_small.png)