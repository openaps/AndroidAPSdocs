# Obrazovky AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)=

(AapsScreens-the-homescreen)=

## Hlavní obrazovka

![Hlavní obrazovka](../images/main/Home_Homescreen.png)

Toto je první obrazovka, kterou uvidíte po otevření **AAPS**, a obsahuje většinu informací, které budete denně potřebovat.

### Část A – Horní lišta

* **Nabídka** (☰) vlevo otevře navigační panel s položkami **Historie ošetření**, **Prohlížeč historie**, **Statistiky**, **Pomocník s profilem**, **Údržba**, **Průvodce nastavením**, **Konfigurace** a dalšími.
* **Vyhledávací pole** najde nastavení, dialogy i dokumentaci – stačí začít psát (viz [Globální vyhledávání](../DailyLifeWithAaps/GlobalSearch.md)).
* Ikona **Nastavení** (ozubené kolo) vpravo otevře všechna [nastavení](../SettingUpAaps/Preferences.md).

Horní lišta se zobrazí při spuštění **AAPS** a potom se skryje, aby zůstalo více místa pro glykémii a grafy:

* **Potáhněte dolů** v horní části obrazovky a lišta se znovu zobrazí, **posuňte nahoru** a skryje se. Zůstává zobrazená, dokud je otevřené vyhledávání.
* Když je skrytá, zůstává vlevo od pilulky profilu malé tlačítko **nabídky** (☰) a vpravo od ní malé tlačítko **nastavení** (ozubené kolo). Klepnutím na tlačítko nabídky otevřete nabídku: horní lišta se vrátí za nabídkou, takže po jejím zavření máte k dispozici vyhledávání.
* Nabídka se otevírá jen tlačítkem nabídky. Přejetí od levého okraje obrazovky ji neotevře, takže můžete graf posouvat zpět v čase a neotevřete nabídku omylem.

Na telefonu drženém na výšku zůstávají v horní části obrazovky glykémie, hodnoty vedle ní, stavová karta [AAPSClient](../RemoteFeatures/AapsClient.md) a [kontrolky](#aaps-screens-status-lights). Pod nimi se posouvají jen grafy.

Při zobrazení na šířku nebo v malém okně (rozdělená obrazovka) se horní lišta po chvíli také sama skryje. Znovu ji zobrazíte tažením dolů v horní části sloupce.

(aaps-screens-profile--target)=

### Část B – Stavový blok

Stavový blok je horní část hlavní obrazovky:

* **Pilulka profilu** nahoře ukazuje [režim smyčky](#AapsScreens-loop-status) a váš [aktuální profil](#aaps-screens-current-profile).
* **Kruh glykémie** ukazuje vaši poslední glykémii a kolem jeho levé strany je nakreslen režim smyčky.
* Vedle glykémie jsou velkými čísly zobrazeny **IOB** a **COB**.
* Pod nimi menší štítky ukazují, co smyčka dělá s [inzulínem nyní](#aaps-screens-iob-cob-basal-sens), [cíl](#aaps-screens-target) a [citlivost](#aaps-screens-iob-cob-basal-sens).

Na úzké obrazovce nebo při velkém systémovém písmu se IOB, COB a štítky přesunou pod kruh glykémie. Štítky vždy ukazují celý svůj text: když se nevejdou vedle glykémie, přesunou se na řádek pod ní.

#### Aktuální hodnota glykémie

Poslední hodnota glykémie z vašeho CGM je zobrazena ve velkém kruhu vlevo, spolu s rozdílem oproti předchozí hodnotě (delta) a stářím hodnoty. Když je hodnota příliš stará, je hodnota glykémie přeškrtnutá.

Prstenec kolem hodnoty ukazuje trend: vybíhá do špičky ve směru, kterým se glykémie pohybuje. Rychlý vzestup nebo pokles (dvojitá nebo trojitá šipka) je nakreslen dvěma čarami.

Když přijde nová hodnota, uvnitř kruhu glykémie roste shora po směru hodinových ručiček tenký šedý kroužek, dokud **AAPS** počítá. Když je kroužek úplný, IOB, COB a predikce odpovídají této hodnotě.

Barva hodnoty glykémie ukazuje, jak se hodnota má k nastavenému [rozsahu](#Preferences-range-for-visualization).

* zelená = v rozsahu
* červená = pod rozsahem
* žlutá = nad rozsahem

![Kruh glykémie v rozsahu, zelený](../images/main/Home_Delta.png) ![Kruh glykémie nad rozsahem, žlutý](../images/main/Home_Delta_high.png) ![Kruh glykémie pod rozsahem, červený](../images/main/Home_Delta_low.png)

(loop-status)=

(AapsScreens-loop-status)=

#### Stav smyčky

![Stav smyčky](../images/main/main_loop_status.png)

Režim smyčky je zobrazen na dvou místech:

* **Kolem kruhu glykémie**: po levé straně kruhu vede nahoru čárkovaná šipka v barvě režimu. Když smyčka neběží (je pozastavená, odpojená nebo zakázaná), nahradí hrot šipky značka pauzy. Když **AAPS** po nové hodnotě glykémie počítá, pohybuje se po šipce světlo.
* **Na začátku pilulky profilu**: v [uzavřené smyčce](#KeyAapsFeatures-ClosedLoop) pilulka neukazuje nic jiného než váš profil, protože smyčku už ukazuje kruh glykémie. V každém jiném režimu vidíte název režimu, jeho zbývající čas, pokud nějaký má, a odznak [scény](../DailyLifeWithAaps/Scenes.md), pokud režim spustila scéna. Pozastavená smyčka nebo odpojená pumpa se zobrazuje na barevném pozadí.

Barvy režimů smyčky:

1. Zelená = [uzavřená smyčka](#KeyAapsFeatures-ClosedLoop), smyčka běží
2. Fialová = [ochrana před nízkou glykémií (LGS)](#KeyAapsFeatures-LGS)
3. Modrá = [otevřená smyčka](#KeyAapsFeatures-OpenLoop)
4. Červená = smyčka zakázána (trvale nepracuje)
5. Červená se značkou pauzy = smyčka pozastavena (dočasně nepracuje, ale bazální inzulín se podává) – zbývající čas je zobrazen v pilulce
6. Šedá se značkou pauzy = pumpa odpojena (dočasně se nepodává vůbec žádný inzulín) – zbývající čas je zobrazen v pilulce

(aaps-screens-smb-triangle)=

{bdg-info}`AAPS 4.0.2+` V uzavřené smyčce ukazuje malý trojúhelník na dolním konci šipky kolem kruhu glykémie stav [SMB](#Open-APS-features-super-micro-bolus-smb). Je to stejný trojúhelník jako u SMB v grafu:

* **vyplněný** trojúhelník: SMB je zapnuté a poslední běh smyčky ho dovolil. Trojúhelník je vyplněný i tehdy, když smyčka nepodala žádné SMB, protože nebyl potřeba žádný inzulín.
* **obrysový** trojúhelník: SMB je ve vašem nastavení zapnuté, ale poslední běh smyčky ho nedovolil
* **žádný** trojúhelník: SMB je vypnuté, nebo algoritmus SMB nemá (AMA)

Trojúhelník ukazuje, jak rozhodl poslední běh smyčky, takže se může změnit při každém běhu. Zde jsou příklady, proč běh smyčky SMB nedovolí:

* vysoký dočasný cíl, když je [Povolit SMB při vysokém dočasném cíli](#Open-APS-features-enable-smb-with-high-temp-targets) vypnuté
* právě neplatí žádné z nastavení **Povolit SMB**, například nejsou žádné aktivní sacharidy a [Povolit SMB vždy](#Open-APS-features-enable-smb-always) je vypnuté
* vaše glykémie je nízká, nebo predikce klesá příliš nízko
* vaše glykémie stoupá velmi rychle, o více než 20% své hodnoty za 5 minut
* některý cíl (Objective) ještě není splněný, nebo pumpa neumí SMB podávat

Trojúhelník je obrysový i tehdy, když smyčka v posledních 10 minutách neběžela. Spárovaný **AAPSClient** a [ciferník Přehled](#wearos-overview-watchface) ukazují stejný trojúhelník jako hlavní telefon.

Klepnutím na **kruh glykémie** nebo na režim smyčky na začátku pilulky otevřete dialog smyčky. Obsah dialogu závisí na aktuálním stavu:

* Když smyčka **běží** (uzavřená, otevřená nebo LGS), můžete přepnout režim smyčky (Uzavřená smyčka, Ochrana před nízkou glykémií, Otevřená smyčka nebo Zakázat smyčku), **pozastavit** smyčku nebo **odpojit** pumpu na zvolenou dobu.
* Když je smyčka **zakázána**, můžete ji znovu povolit výběrem režimu smyčky, nebo odpojit pumpu.
* Když je smyčka **pozastavena**, můžete ji **obnovit**, odpojit pumpu nebo vybrat novou dobu v části **Pozastavit smyčku** a pozastavení tak prodloužit.
* Když je pumpa **odpojena**, můžete pumpu **znovu připojit** nebo vybrat novou dobu v části **Odpojit pumpu** a odpojení tak prodloužit.

Když prodloužíte pozastavení nebo odpojení, nová doba **začíná od teď**: nahradí zbývající čas, nepřičte se k němu. Nemusíte smyčku nejdřív obnovit ani pumpu znovu připojit.

Dialog, když smyčka běží jako uzavřená smyčka:

![Dialog smyčky při uzavřené smyčce](../images/loop/loop_dialog_closed_loop.png)

Dialog, když je smyčka pozastavena, s tlačítkem **Obnovit** a dobami pro prodloužení pozastavení:

![Dialog smyčky při pozastavené smyčce](../images/loop/loop_dialog_suspended.png)

Dialog, když je pumpa odpojena, s tlačítkem **Znovu připojit pumpu** a dobami pro prodloužení odpojení:

![Dialog smyčky při odpojené pumpě](../images/loop/loop_dialog_disconnected.png)

Dialog v režimu Ochrana před nízkou glykémií, při otevřené smyčce a při zakázané smyčce se liší jen nabízenými režimy smyčky:

![Dialog smyčky v režimu Ochrana před nízkou glykémií](../images/loop/loop_dialog_lgs.png)

![Dialog smyčky při otevřené smyčce](../images/loop/loop_dialog_open_loop.png)

![Dialog smyčky při zakázané smyčce](../images/loop/loop_dialog_disabled.png)

Takto vypadá hlavní obrazovka v jednotlivých režimech. Barevný pruh v horní části grafu se změní v okamžiku přepnutí.

Ochrana před nízkou glykémií:

![Hlavní obrazovka v režimu Ochrana před nízkou glykémií](../images/main/main_screen_loop_lgs.png)

Otevřená smyčka:

![Hlavní obrazovka při otevřené smyčce](../images/main/main_screen_loop_open.png)

Smyčka zakázána:

![Hlavní obrazovka se zakázanou smyčkou](../images/main/main_screen_loop_disabled.png)

Smyčka pozastavena – zbývající čas je zobrazen v pilulce:

![Hlavní obrazovka s pozastavenou smyčkou](../images/main/main_screen_loop_suspended.png)

Pumpa odpojena – zbývající čas je zobrazen v pilulce. Tlačítka ošetření zůstávají v panelu nástrojů QuickLaunch, takže můžete dál zaznamenávat inzulín podaný perem nebo sacharidy:

![Hlavní obrazovka s odpojenou pumpou](../images/main/main_screen_pump_disconnected.png)

Po každém výběru je potřeba potvrzení.

```{warning}
**Alarm: pumpa nepřijala nulový dočasný bazál**

Když je pumpa odpojená, udržuje **AAPS** na pumpě nulový dočasný bazál a nastaví ho znovu, pokud chybí. Pokud se to nepodaří ani po 10 minutách, spustí **AAPS** naléhavý alarm: *„Pumpa nepřijala nulový dočasný bazál. Může stále dávat bazální inzulín. Zkontrolujte pumpu.“* Alarm se opakuje každých 15 minut, dokud není nulový dočasný bazál nastaven nebo dokud odpojení neskončí. Pokud ho uvidíte, zkontrolujte pumpu: může dávat bazální inzulín, i když ji **AAPS** ukazuje jako odpojenou.
```

Poznámka: nabízené režimy závisí na tom, jak daleko jste v [Cílech](../SettingUpAaps/CompletingTheObjectives.md) – Uzavřená smyčka a LGS jsou dostupné až po splnění příslušných cílů.

(aaps-screens-bg-warning-sign)=

#### Varovná značka glykémie

Pokud **AAPS** zjistí problém s hodnotami glykémie, které dostává, objeví se ve spodní liště hlavní obrazovky zkratka k vašemu zdroji glykémie (pojmenovaná podle něj, například **xDrip+ glykémie**) s červeným varovným odznakem. Klepnutím na ni otevřete [obrazovku zdroje glykémie](#aaps-screens-bg-source).

##### Duplicitní data glykémie

Červená varovná značka vás vyzývá, abyste hned jednali: dostáváte **duplicitní data glykémie**, která brání smyčce správně pracovat. **AAPS** nedokáže z duplicitních hodnot spolehlivě vypočítat trend glykémie, a proto přestane provádět korekce.

Pokud byla vaše smyčka uzavřená, **AAPS** ji přepne do režimu [Ochrana před nízkou glykémií (LGS)](#KeyAapsFeatures-LGS): šipka kolem kruhu glykémie zfialoví a pilulka ukazuje **LGS**.

![Duplicitní data glykémie: ikona smyčky LGS a zkratka zdroje glykémie s červeným varovným odznakem](../images/bg_warn_red.png)

Klepněte na kruh glykémie: karta **Omezení** nahoře vám řekne proč: „BgQualityCheck: Režim LGS v důsledku duplicitních hodnot ve zdroji glykémie“.

![Dialog režimu smyčky: LGS kvůli duplicitním hodnotám](../images/main/bg_doubled_constraint.png)

```{note}
**Vaše smyčka běží v režimu Ochrana před nízkou glykémií**

Smyčka dál běží, ale jen aby vás chránila před hypoglykémií: **AAPS** může stále snížit nebo pozastavit bazál, ale nepodá žádný korekční inzulín, dokud tento problém nevyřešíte!
```

Musíte zjistit, proč dostáváte duplicitní hodnoty glykémie:

* Máte na svém webu Nightscout zapnutý Dexcom bridge? Vypněte bridge v administraci své instance Nightscout: upravte proměnnou "enable" a odstraňte z ní část "bridge". (Pro Heroku [najdete podrobnosti zde](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Nahrává vaši glykémii do Nightscoutu více zdrojů? **AAPS** vždy nahrává vaše glykémie, proto nezapínejte nahrávání v xDrip ani v jiných aplikacích.
* Máte sledující, kteří vaši glykémii přijímají, ale zároveň ji znovu nahrávají do vašeho Nightscoutu?

Chcete-li varování hned odstranit a znovu umožnit smyčce provádět korekce, smažte duplicitní záznamy na obrazovce zdroje glykémie: klepněte na zkratku ve spodní liště. Duplicitní hodnota je zvýrazněna červeně. Dlouhým stiskem hodnoty začnete výběr, označte duplicity a klepněte na ikonu koše vpravo nahoře.

![Obrazovka zdroje glykémie: duplicity vybrané ke smazání](../images/main/bg_source_delete_duplicates.png)

Pokud je ale duplicit hodně, může být jednodušší

* [zálohovat nastavení](../Maintenance/ExportImportSettings.md),
* resetovat databázi v nabídce Údržba a
* [znovu importovat nastavení](../Maintenance/ExportImportSettings.md)

```{important}
**Přepněte zpět na uzavřenou smyčku sami**

**AAPS** se po odstranění duplicit nevrátí do režimu **Uzavřená smyčka** samo. Klepněte na kruh glykémie na hlavní obrazovce a znovu vyberte **Uzavřená smyčka**.
```

##### Neměnná data glykémie

U některých zdrojů glykémie (Libre 1, AiDEX, Glutec, Medtronic a zdroje, které neuvádějí typ senzoru) **AAPS** kontroluje také hodnoty, které se nemění: pokud se vaše glykémie po dobu 45 minut změnila o méně než 2 mg/dl (0,1 mmol/l), považují se data za chybná. Zkratka zdroje glykémie pak ukazuje červený odznak plochého trendu a smyčka zruší každý vysoký dočasný bazál a nepodá žádný korekční inzulín, dokud se hodnoty znovu nezačnou měnit. Zkontrolujte senzor a aplikaci, která hodnoty odesílá.

##### Nepravidelná data glykémie

Když hodnoty přicházejí v nepravidelných intervalech nebo některé chybí, **AAPS** přepočítá z dostupných hodnot 5minutové hodnoty. To se stává například po výměně senzoru nebo u senzorů Libre, jejichž časování se každých několik hodin posune o minutu nebo dvě. Smyčka dál funguje a nemusíte nic dělat. **AAPS** 4 už kvůli tomu nezobrazuje žlutou varovnou značku.

(aaps-screens-current-profile)=

#### Aktuální profil

Aktuální profil je zobrazen v pilulce nahoře, vedle ikony hvězdy.

Klepnutím na název profilu otevřete [obrazovku Profil](#aaps-screens-profile), kde si můžete prohlédnout podrobnosti profilu a [přepínat mezi různými profily](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Když běží [scéna](../DailyLifeWithAaps/Scenes.md), klepnutí místo toho otevře panel **Scény**, kde změníte procento profilu scény (viz [Změna běžící scény](#scenes-change-running)).

Chcete-li **změnit procento profilu** (a jeho trvání), klepněte na název profilu a pak na kulaté tlačítko **▶** (Aktivovat) vpravo dole na obrazovce Profil. V **AAPS** 3.x se tato obrazovka otevírala dlouhým stiskem názvu profilu; v **AAPS** 4 dlouhý stisk nic nedělá. Postup krok za krokem: [Změna procenta profilu](#ProfileSwitch-change-percentage).

![Profil s aktivním přepnutím profilu](../images/main/main_profile_switch.png)

1. Běžné zobrazení při aktivaci standardního profilu.
2. Přepnutí profilu s konkrétním procentem 90 % a zbývající dobou 9 minut – hvězda a název profilu zežloutnou, dokud běží dočasné přepnutí profilu, a jak čas ubíhá, roste přes pilulku tmavší odstín.
3. Přepnutí profilu s časovým posunem 1 hodina a zbývající dobou 9 minut.

(aaps-screens-target)=

#### Cíl

![Zbývající doba dočasného cíle](../images/main/main_temp_target.png)

Aktuální cílová glykémie je zobrazena ve štítku cíle pod IOB a COB.

Klepnutím na štítek cíle otevřete obrazovku **[Dočasný cíl](../DailyLifeWithAaps/TempTargets.md)**. Když běží [scéna](../DailyLifeWithAaps/Scenes.md), klepnutí místo toho otevře panel **Scény**, kde změníte cíl scény (viz [Změna běžící scény](#scenes-change-running)).

1. Běžné zobrazení: cílový rozsah nastavený ve vašem profilu.
2. Pokud je nastaven dočasný cíl, štítek ukazuje ikonu použité předvolby v její barvě a v závorce zbývající čas v minutách.

Štítky nemají barevné pozadí. Štítek dočasného cíle dostane slabě viditelný pruh, dokud dočasný cíl běží, a jak čas ubíhá, roste přes něj tmavší odstín jako ukazatel průběhu.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Vizualizace dynamické úpravy cíle

Když používáte [algoritmus SMB](#Config-Builder-aps) a funkci [Autosens](#Open-APS-features-autosens), může **AAPS** dynamicky upravovat váš cíl podle citlivosti.

V [nastavení OpenAPS SMB](#Preferences-openaps-smb-settings) povolte jednu nebo obě tyto volby:

* „Citlivost zvyšuje cíl“ a/nebo
* „Rezistence snižuje cíl“

Pokud **AAPS** zjistí rezistenci nebo citlivost, cíl se změní oproti hodnotě z profilu a zobrazený cíl změní barvu, aby úpravu ukázal.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, bazál a citlivost

![IOB, COB, bazál a citlivost](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: aktivní inzulín (insulin on board) – množství aktivního inzulínu ve vašem těle, zobrazené jako velké číslo vedle glykémie  
    Hodnota aktivního inzulínu by byla nulová, kdyby běžel jen váš standardní bazál a nezbýval žádný inzulín z předchozích bolusů. 
    * IOB může být i záporný, pokud byl dříve aktivován snížený bazál.
    * Klepnutím na IOB zobrazíte rozdělení na bolusový a bazální inzulín (první dialog na obrázku – zde se záporným IOB po období sníženého bazálu)
2. **COB**: [zbývající sacharidy (carbs on board)](../DailyLifeWithAaps/CobCalculation.md) – dosud nevstřebané sacharidy, které jste snědli dříve, zobrazené jako velké číslo vedle IOB 
    * Sacharidy, které jste zadali na pozdější čas, se do COB zatím nepočítají. Zobrazují se na místě názvu COB, například **50 g později**.
    * **pomalé vstřebávání** pod hodnotou COB znamená, že se vaše sacharidy během více než čtvrtiny poslední hodiny vstřebávaly pomaleji, než **AAPS** očekává, takže COB může být příliš vysoké. Je to stejné pravidlo jako u [varování bolusové kalkulačky](#AapsScreens-wrong-cob-detection).
3. Štítek **inzulín nyní** ukazuje, co smyčka právě dělá s inzulínem: malou ikonu, dočasný bazál jako procento vašeho bazálu z profilu (**100%**, když běží bazál z profilu) a SMB podané při posledním běhu smyčky, například **0% +0,4 U**. Ikona je malá plocha IOB se šipkou vedle ní. Když smyčka inzulín přidává (více bazálu nebo SMB), plocha stoupá a šipka míří **nahoru**. Když smyčka inzulín ubírá (méně bazálu), plocha klesá a šipka míří **dolů**. Beze změny je plocha rovná a slabě viditelná a šipku nahradí rovnítko.
4. Štítek **citlivosti** ukazuje výsledek [Autosens](#Open-APS-features-autosens) slovy: **Rezistentní +5%**, když inzulín působí slaběji, než očekává váš profil (smyčka ho použije více), **Citlivější –10%**, když působí silněji (smyčka ho použije méně), **Normální**, když se od vašeho profilu liší o méně než 5 %, a **Vypnuto**, když je Autosens vypnutý nebo ještě nemá výsledek. Klepnutím na něj zobrazíte podrobnosti (druhý dialog na obrázku): dialog začíná jednoduchou větou, například *Inzulín funguje o 5% slaběji, než se dle vašeho profilu očekává. Smyčka používá asi o 5% více.*, potom ukazuje hodnotu Autosens, ISF z profilu a účinnou ISF. S [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) vám připomene, že používaná ISF se mění také s vaší glykémií. Pokud smyčka pracuje s jinou hodnotou než s posledním výsledkem Autosens (například protože dočasný cíl mění vaši citlivost), dialog tuto hodnotu ukáže také jako **Autosens v algoritmu**.

Dialog IOB, který se otevře klepnutím na IOB:

![Dialog IOB s bolusovým IOB a bazálním IOB](../images/main/main_chip_iob.png)

Klepnutím na štítek inzulín nyní zobrazíte běžící dočasný bazál, kdy začal a jak dlouho už běží:

![Dialog dočasného bazálu](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Požadavek sacharidů

![Požadované sacharidy zobrazené nad hodnotou COB](../images/main/main_screen_carbs_required.png)

Návrhy sacharidů jsou uvedeny v případě, že algoritmus detekuje potřebu sacharidů. Množství, například **Požadováno 45 g**, je zobrazeno na místě názvu COB nad hodnotou COB. Pokud jste zadali také sacharidy na pozdější čas, zobrazí se požadované sacharidy, protože ty je potřeba řešit teď.

To je situace, kdy si algoritmus oref myslí, že vás nemůže zachránit nulovým dočasným bazálem, a k nápravě budete potřebovat sacharidy.

Oznámení o sacharidech jsou mnohem propracovanější než oznámení z bolusové kalkulačky. Návrh sacharidů můžete vidět i tehdy, když bolusová kalkulačka chybějící sacharidy neukazuje.

V případě potřeby může být notifikace vyžadovaných sacharidů odeslána do Nightscoutu. Notifikace se pak zobrazí v Nightscoutu a bude vysílána.

(aaps-screens-status-lights)=

### Část C – Stavový řádek

![Stavový řádek](../images/main/main_status_row.png)

Stavový řádek vizuálně upozorňuje na

* Stáří kanyly
* Stáří inzulínu (kolik dní se používá zásobník) a množství v zásobníku (jednotky)
* Stáří senzoru
* Stáří a úroveň baterie pumpy (%)

Pokud dojde k dosažení prahové hodnoty, zobrazí se hodnoty žlutě.

Pokud dojde k dosažení kritické prahové hodnoty, hodnoty se zobrazí červeně.

Stáří se vždy zobrazuje ve zkrácené podobě, bez ohledu na velikost obrazovky: *4h* v první den, později *3d4h*.

Meze můžete změnit malou ikonou **Nastavení**, která se zobrazí, když je stavový řádek **rozbalený** (šipka vpravo) – viz [Stavové indikátory](#Preferences-status-lights).

Rozbalený stavový panel má na konci některých řádků také tlačítko pro záznam výměny, které vynuluje příslušné stáří: **Přidat** na řádku **Senzor** zaznamená zavedení senzoru. Pokud to vaše pumpa podporuje, zobrazí se **Plnění/doplňování** na řádcích **Kanyla** (nebo **Patch pumpa**) a **Inzulín** a **Přidat** na řádku **Baterie pumpy**.

![Rozbalený stavový panel s tlačítkem Plnění/doplňování na řádcích Kanyla a Inzulín a tlačítkem Přidat na řádcích Senzor a Baterie pumpy](../images/main/main_status_row_expanded.png)

Podle toho, jakou pumpu používáte, nemusíte mít všechny tyto ikony.

(screens-sensor-level-battery)=

#### Úroveň senzoru (baterie)

Funguje u CGM s přídavným vysílačem, například MiaoMiao 2. (Technicky musí senzor posílat informaci o stavu baterie do xDripu.)

Meze můžete nastavit ve [Stavových indikátorech](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Část D – Hlavní graf

![Hlavní graf](../images/main/main_graph.png)

Graf ukazuje vaši glykémii (BG) tak, jak ji načetl váš glukózový monitor (CGM).

Posouváním a roztažením dvěma prsty v grafu změníte zobrazený časový úsek.

Zelená oblast ukazuje váš [rozsah pro zobrazení](#Preferences-range-for-visualization) mezi Dolní a Horní značkou. Mřížka je nakreslena slabými tečkami. Hodnota glykémie nakreslená jako kroužek, ne jako vyplněná tečka, je odhad, který **AAPS** přidal, aby vyplnil mezeru mezi dvěma hodnotami; její barva stále ukazuje nízkou hodnotu, hodnotu v cíli nebo vysokou hodnotu.

Tento graf ukazuje také tyto informace:

* Bazál: je nakreslen ve spodní části grafu pod Dolní značkou (viz [Bazály](#aaps-screens-basals) níže)
* Ruční bolusy: modrý trojúhelník těsně nad křivkou glykémie, který ukazuje dolů na hodnotu v daném okamžiku, s množstvím inzulínu
* Záznamy sacharidů: oranžový trojúhelník těsně pod křivkou glykémie, který ukazuje nahoru na hodnotu, s množstvím sacharidů. Jídlo zadané spolu s bolusem vypadá jako jedna značka, kterou hodnota rozdělí.
* Trojúhelníky mají tři velikosti (malá, střední, velká) podle množství ve srovnání s největším množstvím daného dne. Pokud v daném čase není žádná hodnota glykémie (výpadek senzoru), trojúhelník se vykreslí ve spodní části grafu.
* Množství bolusu je napsáno nad jeho trojúhelníkem a množství sacharidů pod jejich trojúhelníkem. Když jsou značky příliš blízko u sebe, může být některé množství vynecháno: zobrazíte ho stisknutím a podržením grafu.
* [SMB](#Open-APS-features-super-micro-bolus-smb): malé, světlejší modré trojúhelníky, které stojí na spodním okraji grafu a míří nahoru
* Kontroly glykémie a kalibrace: kreslí se na své naměřené hodnotě, s hodnotou a tečkovanou čárou ke křivce senzoru, abyste je mohli porovnat
* Cíl podle profilu nebo upravený dočasným cílem: jemně šedé pásmo
* Přepnutí profilu: ikony hvězdičky v horní části grafu

Tenký proužek nad grafem glykémie ukazuje:

* Stav smyčky: světlá barva, když je [režim smyčky](#AapsScreens-loop-status) jiný než uzavřená smyčka: modrá = otevřená smyčka, fialová = LGS, červená = smyčka zakázána, žlutá = smyčka pozastavena, šedá = pumpa odpojena, oranžová = superbolus. Historie těchto změn je uvedena v části [Režim smyčky](#AapsScreens-running-mode)
* Události, jako jsou oznámení, cvičení nebo poznámky, jako šedé ikony. Ikony, které by se překrývaly, se spojí do jedné ikony s počtem událostí. Klepnutím na ikonu nebo barvu zjistíte, co znamená.

Tečky, které ukazují, kde **AAPS** musel vstřebávání sacharidů odhadnout (záložní výpočet COB, viz [Kalkulace COB](../DailyLifeWithAaps/CobCalculation.md)), jsou na křivce COB v grafu COB.

Klepnutím na **kontrolu glykémie** v grafu zobrazíte její hodnotu a poznámku, pokud jste ji napsali.

(aaps-screens-graph-press-and-hold)=

#### Zobrazení hodnot v určitém čase

**Stiskněte a podržte** chvíli graf glykémie, abyste viděli hodnoty u jedné hodnoty glykémie. Tečka označí nejbližší hodnotu, ve všech grafech se v tomto čase vykreslí přerušovaná čára a vyskakovací okno v horní části grafu ukáže:

* čas a hodnotu glykémie
* IOB, COB (jen když je vyšší než 0 g) a bazální dávku v daném čase – ikona bazálu ukazuje, zda běžel dočasný bazál, stejně jako na hlavní obrazovce
* každý bolus, SMB nebo sacharidy v daném čase, se stejnými trojúhelníky jako v grafech

Držte prst na obrazovce a posouvejte ho doleva nebo doprava, abyste přešli z jedné hodnoty na další. U každé hodnoty ucítíte lehké zavibrování a graf se při tom neposouvá. Vyskakovací okno zůstane zobrazené 2 sekundy po zvednutí prstu.

Stejně to funguje i v [doplňkových grafech](#aaps-screens-additional-graphs) pod grafem glykémie (IOB, COB...): stiskněte a podržte kterýkoli z nich.

![Stisknutí a podržení grafu glykémie: vyskakovací okno ukazuje čas, glykémii, IOB a bazál](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Změny času

Když se čas v telefonu skokově změnil, při přechodu na letní nebo zimní čas nebo v novém časovém pásmu, označí tento okamžik v grafu glykémie čárkovaná svislá čára s malou ikonou hodin u své paty. Stejná čárkovaná čára prochází i [doplňkovými grafy](#aaps-screens-additional-graphs) níže.

![Značka změny času: čárkovaná čára s ikonou hodin vedle čáry „teď“](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Aktivovat volitelné informace

Stiskem ikony **tužky** v pravém horním rohu grafu otevřete nastavení grafu:

![Nastavení hlavního grafu](../images/main/main_graph_settings.png)

* **Výška grafu** mění výšku vykresleného grafu.
* **AKT** přidá křivku aktivity inzulínu: plná žlutozelená čára <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (nezaměňujte s tečkovanou žlutou predikcí UAM)
* **PRED** přidá [predikční křivky](#aaps-screens-prediction-lines) (viz níže)

(aaps-screens-prediction-lines)=

#### Predikční křivky

Když je **PRED** zapnuté, kreslí AAPS své predikce jako **tečkované čáry** vpravo od čáry „teď“. Každá predikce má svou barvu. Tmavý motiv používá světlejší odstíny stejných barev a čára uvnitř zeleného cílového rozsahu může vypadat trochu zelenější.

| Křivka                     | Světlý motiv                                                                                                                      | Tmavý motiv                                                                                                                        | Co předpovídá                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **IOB** (modrá)            | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | jen inzulín                             |
| **COB** (oranžová)         | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | zbývající sacharidy                     |
| **UAM** (žlutá)            | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | neoznámené jídlo                        |
| **ZT** (azurová)           | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | nulový dočasný bazál (inzulín zastaven) |
| **aCOB** (světle oranžová) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | jen starší algoritmus AMA               |

Když dvě predikce dávají stejné hodnoty, jejich tečky se překrývají a vidíte jen jednu z barev (například UAM přes IOB, když je glykémie stabilní).

* Křivka **COB** (oranžová): [zbývající sacharidy](CobCalculation.md) (oranžová se v celém AAPS používá pro COB a sacharidy)
    
    Tato predikční křivka ukazuje, kam se bude ubírat vaše glykémie (ne samotný COB!) podle aktuálního nastavení **profilu**, za předpokladu, že odchylky způsobené vstřebáváním sacharidů zůstanou stejné. Tato linka se zobrazí pouze v případě, že je známý COB.

* Křivka **IOB** (modrá): aktivní inzulín (modrá se v celém AAPS používá pro IOB a inzulín)
    
    Tato predikční křivka ukazuje, co by se stalo jen pod vlivem inzulínu. Například pokud jste si podali inzulín a pak nesnědli žádné sacharidy.

* Křivka **ZT** (azurová): nulový dočasný bazál (předpokládaná glykémie, kdyby byl nastaven dočasný bazál 0 %)
    
    Tato predikční křivka ukazuje, jak by se změnil průběh glykémie, kdyby pumpa zastavila veškerý výdej inzulínu (dočasný bazál 0 %). Křivka končí, jakmile vystoupá nad váš cíl.
    
    *Tato křivka se zobrazí jen tehdy, když používáte algoritmus [SMB](#Config-Builder-aps).*

* Křivka **UAM** (žlutá): [neoznámená jídla](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Neoznámená jídla znamenají, že je zjištěn výrazný nárůst glykémie v důsledku jídla, adrenalinu nebo jiných vlivů. Tato predikční křivka je podobná **oranžové křivce COB**, ale předpokládá, že odchylky budou klesat stálou rychlostí (prodloužením současné rychlosti poklesu).
    
    *Tato křivka se zobrazí jen tehdy, když používáte algoritmus [SMB](#Config-Builder-aps), v nastavení OpenAPS SMB je zapnuté **Povolit UAM** a glykémie stoupá víc, než vysvětluje samotný inzulín.*

* Křivka **aCOB** (bledá, průhledná oranžová): zrychlené vstřebávání sacharidů
    
    Podobně jako COB, ale předpokládá pevnou rychlost vstřebávání sacharidů 10 mg/dl/5 min (0,555 mmol/l/5 min). Zastaralé a jen málo užitečné.
    
    *Tato křivka se zobrazí jen tehdy, když používáte starší algoritmus [AMA](#Config-Builder-aps).*

Obvykle vaše skutečná křivka glykémie končí uprostřed těchto linek nebo blízko k té, jejíž předpoklady se nejvíce podobají vaší situaci.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Jak AAPS mění predikce v rozhodnutí o dávce

AAPS nedávkuje inzulín jen podle vaší aktuální glykémie – v každém cyklu smyčky (zhruba každých 5 minut) se podívá na všechny výše uvedené predikční křivky najednou a určí nejbezpečnější postup.

Základní pravidlo je **bezpečnost především**: pokud *kterákoli* predikční křivka v jakémkoli časovém úseku klesne pod vaši dolní bezpečnostní mez, nastaví AAPS nulový dočasný bazál (dočasný bazál 0 %) a další inzulín nepodá, i když je vaše aktuální glykémie vysoká. AAPS zváží podání dalšího inzulínu, až když všechny predikční křivky zůstávají nad touto mezí.

Když je bezpečné podat další inzulín, podívá se AAPS, kde má glykémie podle spojených predikcí nakonec skončit (**konečná glykémie**), a vypočítá, jak velká korekce je potřeba, aby se tato konečná glykémie vrátila k cíli – podá ji buď jako zvýšený dočasný bazál, nebo (pokud je zapnutý algoritmus oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)) jako malý okamžitý bolus. Pokud je glykémie teď vysoká, ale už sama dostatečně klesá, AAPS počká, nebo dokonce může bazál snížit, místo aby přidal inzulín, který by pozdější hypoglykémii jen prohloubil.

Příklady této rozhodovací logiky se skutečnými snímky obrazovky najdete ve [scénářích dávkování v Průvodci pro lékaře](#clinicianguide-dosing-scenarios) – byly napsány pro lékaře, ale platí pro každého uživatele AAPS.

*Úplný technický popis toho, jak se tyto predikce a výsledné rozhodnutí o dávce počítají, najdete v [dokumentaci OpenAPS k determine-basal](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Bazály

Bazál je nakreslen ve spodní části grafu glykémie světlejší modrou, aby zůstal pod Dolní značkou: nejvyšší zobrazený bazál sahá o něco výše než do poloviny Dolní značky.

**Nepřerušovaná modrá** linka ukazuje bazál z pumpy, který se aktuálně vydává. Plocha pod ním je lehce vyplněná.

**Čárkovaná modrá** čára ukazuje, jaká by byla bazální dávka bez úprav dočasným bazálem (TBR).

#### Aktivita

**Tenká žlutá** linka ukazuje aktivitu inzulínu.

Je založena na očekávaném poklesu glykémie odpovídajícímu množství inzulínu, pokud nebyly přítomny žádné jiné faktory (jako např. sacharidy).

(AapsScreens-section-g-additional-graphs)=

(aaps-screens-additional-graphs)=

### Část E – Doplňkové grafy

Pod hlavním grafem můžete zapnout doplňkové grafy. V [Zjednodušeném režimu](#preferences-simple-mode) jsou doplňkové grafy přednastavené a nelze je změnit. Pokud chcete doplňkové grafy nastavit sami, vypněte **Zjednodušený režim**.

Doplňkové grafy sledují hlavní graf: když posouváte nebo zvětšujete graf glykémie, pohybují se s ním. Posunutí do strany v doplňkovém grafu posune také všechny grafy. Nemají vlastní časové popisky – čas čtěte v grafu glykémie.

Chcete-li doplňkový graf nastavit, stiskněte ikonu **tužky** v jeho pravém horním rohu:

![Nastavení doplňkových grafů](../images/main/main_additional_graph_settings.png)

Vyberte položky odpovídající datům, která chcete v tomto grafu vidět; tlačítko **Odebrat** graf smaže.

Nová instalace **AAPS** začíná bez grafu pod grafem glykémie, protože graf glykémie už ukazuje bazál, bolusy, SMB a sacharidy. Pokud jste **AAPS** používali už dříve, vaše grafy zůstanou zachovány: IOB (s Aktivitou) a COB se po aktualizaci dál zobrazují pod grafem glykémie.

Chcete-li vytvořit další graf, stiskněte **Přidat graf** pod posledním grafem a stejným způsobem vyberte jeho položky:

![Přidat graf](../images/main/graph_add.png)

Nový graf se přidá pod ostatní – zde druhý doplňkový graf se **SENZ%** a **ODCH**:

![Hlavní obrazovka s druhým doplňkovým grafem](../images/main/main_screen_additional_graph.png)

Většině uživatelů vyhovuje toto nastavení doplňkových grafů:

* Graf 1 s IOB, BAS
* Graf 2 s COB, změnou citlivosti
* Graf 3 s odchylkami a BGI.

#### Absolutní inzulín (ABS)

Aktivní inzulín včetně bolusů **a bazálu**.

(aaps-screens-iob)=

#### Aktivní inzulín (IOB)

Zobrazuje vydaný inzulín, který je aktivní (= aktivní inzulín v těle). Zahrnuje inzulín z bolusu a dočasného bazálu (**ale nezahrnuje bazální dávky nastavené ve vašem profilu**).

Pokud by během doby DIA nebyly žádné [SMB](#Open-APS-features-super-micro-bolus-smb), žádné bolusy a žádný dočasný bazál, byla by hodnota nulová.

SMB se zobrazují v [grafu glykémie](#aaps-screens-main-graph) jako malé modré trojúhelníky na jeho spodním okraji, ve třech velikostech podle množství v porovnání s největším SMB dne.

IOB může být záporný, pokud již není aktivní žádný bolus a po delší dobu byl nastaven nulový/nízký dočasný bazál.

Odbourávání závisí na vašem [nastavení DIA a typu inzulínu](#Config-Builder-insulin-dia).

#### Zbývající sacharidy (COB)

Zobrazuje zkonzumované sacharidy (= aktivní, dosud nevstřebané sacharidy v těle).

Odbourávání závisí na [odchylkách, které algoritmus zjistí](../DailyLifeWithAaps/CobCalculation.md).

Pokud se zjistí vyšší absorpce, než se očekávalo, může dojít k vydání inzulínu. To bude mít za následek zvýšení IOB (zda více či méně závisí na vašich bezpečnostních nastaveních).

#### Změna citlivosti (SENZ%)

Ukazuje citlivost, kterou zjistil [Autosens](#Open-APS-features-autosens).

Citlivost je výpočet citlivosti na inzulín v důsledku pohybu, hormonů atd.

Pozor: aby detekce citlivosti/[Autosens](#Open-APS-features-autosens) mohla automaticky upravovat množství podaného inzulínu, musíte být v [Cíli 8](#objectives-objective8). Než tohoto cíle dosáhnete, slouží čára v grafu jen pro informaci.

### Proměnná citlivost (VSEN)

Ukazuje citlivost vypočtenou funkcí [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Vyplní se jen tehdy, když tuto funkci používáte.

(screen-heart-rate-steps)=

#### Tepová frekvence (TF) a kroky

Tato data mohou být k dispozici, když používáte [chytré hodinky s Wear OS](../WearOS/WearOsSmartwatch.md). Povolte je v aplikaci **AAPS** Wear a udělte oprávnění k údajům o zdraví.

Kroky se kreslí jako sloupce a tepová frekvence jako zakřivená čára, která se přeruší tam, kde hodinky neposlaly žádná data.

#### Odchylky (ODCH)

* **Šedé** sloupce ukazují odchylku způsobenou sacharidy.
* **Zelené** sloupce ukazují, že glykémie je vyšší, než algoritmus očekával. Zelené sloupce se v [Autosens](#Open-APS-features-autosens) používají ke zvýšení rezistence.
* **Červené** sloupce ukazují, že glykémie je nižší, než algoritmus očekával. Červené sloupce se v [Autosens](#Open-APS-features-autosens) používají ke zvýšení citlivosti.
* **Žluté** sloupce ukazují odchylku způsobenou UAM.
* **Černé** sloupce ukazují malé odchylky, které se pro citlivost neberou v úvahu

#### Vliv na hladinu glukózy (-BGI)

Tato čára ukazuje, jak moc by glykémie „měla“ stoupat nebo klesat jen podle aktivity inzulínu.

![Odchylky a BGI](../images/main/graph_dev_bgi.png)

Je dobré zobrazit tuto čáru spolu se sloupci odchylek. Mají stejné měřítko, ale jiné než ostatní volitelná data, proto je dobré je zobrazit v samostatném grafu, jak je ukázáno výše. Porovnání čáry BGI a sloupců odchylek je další způsob, jak pochopit, jak **glykémie** kolísá. Zde v čase označeném **1** jsou sloupce odchylek vysoko nad čarou BGI: glykémie stoupá víc, než vysvětluje samotná aktivita inzulínu (například po sacharidech). V čase označeném **2** jsou sloupce odchylek pod nulou (červené): glykémie je nižší, než algoritmus očekával.

### Část F – Panel nástrojů QuickLaunch

![Panel nástrojů QuickLaunch](../images/main/main_quicklaunch_toolbar.png)

Plovoucí panel nástrojů ve spodní části obrazovky obsahuje vaše akce **[Rychlého spuštění](../DailyLifeWithAaps/QuickLaunch.md)**. Malé **ozubené kolo** otevře nastavení QuickLaunch, kde vyberete, která tlačítka se zobrazí (ošetření, záznamy péče, akce CGM, obrazovky z panelu **Spravovat**, tlačítka [Rychlý bolus](../DailyLifeWithAaps/QuickWizards.md), [Scény](../DailyLifeWithAaps/Scenes.md) a další).

Výše je ukázáno běžné nastavení: **Inzulín**, **Sacharidy** a **Bolusová kalkulačka**.

Když je pumpa **odpojena**, tlačítka ošetření zůstávají v panelu nástrojů, například abyste mohli zaznamenat inzulín podaný perem (viz [Inzulín](#aaps-screens-buttons-insulin) níže). Stejné akce jsou dostupné také v [panelu Ošetření](#aaps-screens-treatments-sheet) spodní navigace.

(aaps-screens-buttons-insulin)=

#### Inzulín

![Dialog Inzulín](../images/v4/Screens/insulin_dialog.png)

Pro podání určitého množství inzulínu bez použití [bolusové kalkulačky](#aaps-screens-bolus-wizard).

Zapnutím volby **Spustit dočasný cíl Před jídlem** můžete automaticky spustit [dočasný cíl „Před jídlem“](#TempTargets-eating-soon-temp-target).

Pokud nechcete podat bolus pumpou, ale jen zaznamenat množství inzulínu (např. inzulín podaný perem), zapněte „**Bolus nebude pumpou vydán, pouze zaznamenán**“. Další řádek **Čas**, nastavený na **Nyní**, umožňuje zaznamenat injekci inzulínu podanou v minulosti: změňte ho tlačítky **-** / **+**, nebo klepněte na šipku a zadejte minuty nebo vyberte datum a čas.

![Řádek Čas, sbalený](../images/v4/Screens/insulin_dialog_record_only_time.png) ![Řádek Čas, otevřený šipkou](../images/v4/Screens/insulin_dialog_time_open.png)

Tlačítky **+0.5 / +1.0 / +2.0** můžete rychle zvýšit množství inzulínu. Hodnoty přírůstků můžete změnit v [nastavení bolusové kalkulačky](#Preferences-deliver-this-part-of-bolus-wizard-result).

Dialog Inzulín můžete použít i tehdy, když je pumpa pozastavená nebo odpojená, např. pro záznam inzulínu podaného perem. V tomto případě je „**Bolus nebude pumpou vydán, pouze zaznamenán**“ vynuceně zapnuté (zobrazené červeně) a objeví se další pole pro výběr typu inzulínu a posunu **Čas** pro injekci podanou v minulosti:

![Dialog Inzulín s odpojenou pumpou](../images/main/insulin_dialog_pump_disconnected.png)

#### Sacharidy

![Dialog Sacharidy](../images/v4/Screens/carbs_dialog.png)

Zadání sacharidů bez podání bolusu.

Některé [přednastavené dočasné cíle](#TempTargets-hypo-temp-target) (Hypoglykémie, Před jídlem, Aktivita) můžete spustit přímo přepínači nahoře.

**Čas sacharidů**: Kdy budete jíst / kdy jste jedli sacharidy.

**Trvání**: Používá se pro [„rozložené sacharidy“](ExtendedCarbs.md). Tento řádek je sbalený, abyste do něj omylem nezadali gramy: změňte ho tlačítky **-** / **+**, nebo klepněte na šipku, řádek otevřete a zadejte hodnotu.

Tlačítky **+5 / +10 / +20** můžete rychle zvýšit množství sacharidů.

#### Rychlý bolus

Snadno zadáte množství sacharidů a nastavíte základ výpočtu jedním předem nastaveným tlačítkem.

Podrobnosti se nastavují v části [Rychlý bolus](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Část G – Spodní navigace

Spodní navigační lišta nabízí:

* **Ošetření** – panel rychlých akcí s vašimi akcemi ošetření:
    
    ![Panel Ošetření](../images/v4/Screens/treatments_sheet.png)

* **Scény** – otevře panel, kde je nahoře běžící scéna nebo [scéna Probíhající](#scenes-ongoing), potom vaše [scény](../DailyLifeWithAaps/Scenes.md) a pravidla **automatizace** označená jako **Uživatelská akce**. Odtud je spouštíte; položky, které teď spustit nelze, jsou zešedlé a je u nich uveden důvod. **Tužka** v horní části panelu otevře **Spravovat → Scény**.

* **Spravovat** – centrum pro vše, co v **AAPS** spravujete: Profil, Nastavení inzulínu, Dočasný cíl, Rychlý bolus, Scény, Automatizace, Potraviny, Rotace míst aplikace, Pumpa a Autorizovaní klienti. Pod nimi jsou akce pro zařízení a bazál, například Výměna senzoru a Dočasný bazál. Některé položky se zobrazí, jen když se týkají vašeho nastavení – například Plnění/doplňování a výměna baterie závisí na vaší pumpě a Dočasný bazál, Prodloužený bolus a záznamy Péče jsou v [Zjednodušeném režimu](#preferences-simple-mode) skryté:
    
    ![Panel Spravovat](../images/v4/Screens/manage_sheet.png)

* **Cíle** – váš postup v [Cílech](../SettingUpAaps/CompletingTheObjectives.md); odznak ukazuje, kolik jich je splněno. Tato položka zmizí, jakmile jsou splněny všechny cíle, a v **AAPSClient** není.

(aaps-screens-notifications)=

#### Oznámení

Nad spodní lištou vpravo se může objevit **bublina oznámení**. Shromažďuje aktivní oznámení **AAPS**; malé číslo ukazuje, kolik jich je. Její barva odpovídá nejdůležitějšímu z nich: červená pro naléhavou zprávu, zelená pro běžnou informaci.

![Hlavní obrazovka s bublinou oznámení](../images/main/main_screen_notification_bubble.png)

Klepnutím na bublinu otevřete panel **Oznámení**. U každé zprávy je uveden čas, kdy vznikla. Stiskem **Zavřít** pod zprávou ji odstraníte; některé zprávy mají místo toho jiné tlačítko, které vás přenese k nastavení, jež vyžaduje vaši pozornost.

![Panel Oznámení s jednou zprávou a tlačítkem Zavřít](../images/main/main_notification_panel.png)

(bolus-wizard)=

(aaps-screens-bolus-wizard)=

## Bolusová kalkulačka

![Bolusová kalkulačka](../images/v4/Screens/bolus_wizard.png)

Když chcete podat bolus na jídlo, obvykle ho podáte odsud.

### Část I

Záhlaví **Výpočet** ukazuje vypočtený bolus. Pokud množství již aktivního inzulínu v krvi převyšuje vypočtený bolus, pak se jen zobrazí doporučené množství sacharidů k jeho pokrytí.

Bolusovou kalkulačku můžete použít při jakékoli aktuální **glykémii**, i když je příliš vysoká nebo příliš nízká. Pokud je **glykémie** nad cílem, přidá se k bolusu na jídlo korekce. Pokud je **glykémie** pod cílem, bolus se sníží, a pokud je aktivního inzulínu už víc, než je potřeba, kalkulačka místo návrhu inzulínu ukáže, kolik sacharidů je ještě potřeba.

Řada ikon pod záhlavím ukazuje, které vstupy se do výpočtu započítávají (glykémie, trend, IOB, dočasný cíl, COB). Stiskem ikony tento vstup do výpočtu zahrnete / vyřadíte; ikona **(i)** ukazuje podrobná čísla, ze kterých výpočet vychází.

#### Kombinace COB a IOB a jejich význam

* Z bezpečnostních důvodů nelze vstup IOB vypnout, když je zapnutý COB, protože byste riskovali příliš mnoho inzulínu – **AAPS** by nepočítal s tím, co už bylo podáno.
* Když zapnete COB i IOB, započítají se nevstřebané sacharidy, které ještě nejsou pokryty inzulínem, a veškerý inzulín podaný jako dočasný bazál (TBR) nebo SMB.
* Když zapnete IOB bez COB, **AAPS** započítá už podaný inzulín, ale neodečte ho proti sacharidům, které se ještě budou vstřebávat. To vede k oznámení o 'chybějících sacharidech'.
* Pokud podáváte bolus na **další jídlo** krátce po bolusu na jídlo (např. dezert navíc), může být užitečné **vypnout všechny vstupy**. Tak lze přidat pouze nově zkonzumované sacharidy, jelikož hlavní jídlo dosud nemusí být stráveno, takže IOB krátce po bolusu k jídlu nebude přesně odpovídat množství COB.
* Z bezpečnostních důvodů se **dočasný cíl** započítá do výpočtu, jen když jeho vstup zapnete ručně.

(AapsScreens-section-j)=

### Část J – Vstupní pole

Do pole **Sacharidy** zadáte odhad množství sacharidů **v gramech**, na které chcete podat bolus; tlačítka **+** pod ním sacharidy rychle přidávají. **AAPS** pracuje jen s gramy: pokud počítáte ve výměnných jednotkách (*např.* výměnné jednotky DAFNE „CHO“), převeďte je před zadáním na gramy. Viz [poznámku o výměnných jednotkách](#your-aaps-profile-insulin-to-carbs-ratio) na stránce o profilu.

#### Typ sacharidů: chléb, koláč nebo pizza

Tlačítka **Chléb**, **Koláč** a **Pizza** pod polem **Sacharidy** říkají **AAPS**, jak rychle se jídlo vstřebává. U volby **Koláč** a **Pizza** pokryje bolus teď jen část sacharidů a zbytek se přidá později jako eSacharidy. Procenta a časování najdete v části [Typ sacharidů: chléb, koláč nebo pizza](#AapsScreens-carbs-type) na stránce Rozložené sacharidy.

Řádek **Korekce** slouží k úpravě výsledné dávky, pokud ji z nějakého důvodu chcete změnit.

Vždy otevřené je jen pole **Sacharidy**. Ostatní řádky (**Korekce**, **Čas sacharidů**, **Glykémie** a **Použít procenta**) jsou sbalené: ukazují svou hodnotu s tlačítky **-** / **+**, takže ji můžete měnit po malých krocích. Klepnutím na šipku řádek otevřete a zadáte hodnotu, dalším klepnutím ho zavřete. Tak omylem nezadáte gramy do pole **Korekce**.

![Sbalené řádky v bolusové kalkulačce](../images/v4/Screens/bolus_wizard_bottom.png)

Klepnutím kamkoli na řádek **Profil** otevřete seznam svých profilů; klepnutím na název pak použijete daný profil pro tento výpočet.

![Seznam profilů v bolusové kalkulačce](../images/v4/Screens/bolus_wizard_profile_list.png)

Pole **Čas sacharidů** slouží pro předstihový bolus: můžete systému říct, že sacharidy přijdou až za nějakou dobu. Můžete zde zadat i záporné číslo, pokud později dopichujete bolus k dříve zkonzumovaným sacharidům.

**Nastavit alarm** (připomínka jídla): když zadáte čas sacharidů v budoucnosti, objeví se přepínač „**Nastavit alarm**“, aby vám v zadaný čas připomněl, že máte sníst sacharidy, které jste zadali do **AAPS**:

![Nastavení alarmu pro budoucí sacharidy](../images/v4/Screens/bolus_wizard_set_alarm.png)

Připomínka začne běžet, jakmile je bolus podán. Během běhu odpočítává na hlavní obrazovce lišta **Čas na jídlo** s tlačítky **Zastavit** a **+5 min**. **+5 min** posune konec čekání o pět minut později a lišta ukazuje celkovou dobu čekání. Když nastane čas, připomínka zazvoní vlastním zvukem, jemnou kuchyňskou minutkou. Kromě tlačítek **Ztišit alarm** (obrazovka zůstane otevřená) a **Ztišit a zavřít** nabízí obrazovka alarmu také **+5 min**, které spustí nové pětiminutové čekání. Po zazvonění lišta ukazuje *Čas vypršel* s tlačítky **+5 min** a **Zavřít**; **Ztišit a zavřít** odstraní i lištu. Během odpočtu oznámení v telefonu ukazuje, kdy připomínka zazvoní, například *Vyzvánění v 19:25*, a v záhlaví zobrazuje zbývající čas; hodinky toto oznámení podruhé nezobrazují. Lišta a alarm se zobrazují také v **AAPSClient** a na [hodinkách](#WearOsSmartwatch-wizard-carb-time). Připomínka nevytváří minutku v aplikaci Hodiny ve vašem telefonu. Pokud Android nedovolí **AAPS** nastavovat alarmy, kalkulačka vás požádá, abyste v nastavení Androidu pro **AAPS** povolili *Alarmy a připomenutí*. Zvonek se pro čas sacharidů v minulosti nenabízí.

![Lišta Čas na jídlo na hlavní obrazovce s tlačítky +5 min a Zastavit](../images/main/main_eat_reminder_bar.png)

![Obrazovka alarmu Čas na jídlo: +5 min, Ztišit alarm, Ztišit a zavřít](../images/main/eat_reminder_alarm.png)

Pole **Glykémie** je obvykle už vyplněné poslední hodnotou z vašeho CGM. Pokud právě nemáte senzor v provozu, pak bude pole prázdné. Když je hodnota čerstvá, zůstává řádek **Glykémie** sbalený. Když je kalkulačka otevřená, pole se aktualizuje podle nových hodnot, dokud ho sami nezměníte.

Tlačítko s výsledkem dole ukazuje navržený bolus; po jeho stisknutí se před podáním inzulínu zobrazí žádost o potvrzení. Zatímco čeká potvrzení, smyčka nepodává žádné SMB, takže bolus, který potvrdíte, je stále správný. Pokud se v tu chvíli právě podává SMB, **OK** počká, až skončí.

Dobré vědět:

* Pokud je vypočtený bolus vyšší než váš **[Maximální bolus](#Preferences-maximum-bolus)**, sníží se na maximální bolus a v potvrzení se zobrazí varování „Použito omezení bolusu“. [Rychlý bolus](../DailyLifeWithAaps/QuickWizards.md) se v takovém případě odmítne.
* Když se bolus pouze zaznamenává (například když je pumpa odpojená), zůstává varování „**Bolus nebude pumpou vydán, pouze zaznamenán**“ nahoře v dialogu, i když posouváte obsah.
* Bolus, který podáte ručně, má přednost před [SMB](#Open-APS-features-super-micro-bolus-smb), který čeká na podání: SMB se zruší a smyčka počítá znovu. Pokud se SMB právě podává, váš bolus se odmítne se zprávou „Právě nyní se vydává SMB. Zkuste to znovu po dokončení výdeje.“ Nepodá se žádný inzulín a sacharidy zadané s tímto bolusem se neuloží: chvíli počkejte a zadejte je znovu.

(AapsScreens-wrong-cob-detection)=

#### Chybná detekce COB

![Pomalá absorpce sacharidů](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Pokud po použití bolusové kalkulačky uvidíte výše uvedené varování, **AAPS** zjistil, že vypočtená hodnota COB může být chybná. Pokud tedy chcete znovu podat bolus po předchozím jídle s COB, dejte si pozor na předávkování!

Podrobnosti najdete v radách na stránce [Kalkulace COB](#CobCalculation-detection-of-wrong-cob-values).

Hledáte kartu **Akce** z **AAPS** 3.x? Její funkce se přesunuly na hlavní obrazovku, do panelu **Spravovat** a do panelu nástrojů QuickLaunch: viz [Kam zmizela karta Akce?](#screens-action-tab).

(aaps-screens-careportal)=

## Záznamy péče

Stáří a úrovně zobrazené ve [stavovém řádku](#screens-sensor-level-battery) (senzor, inzulín, kanyla, baterie pumpy) vycházejí ze záznamů péče: **Plnění/doplňování** (zaznamenává výměnu místa aplikace a zásobníku inzulínu), **Výměna senzoru** a **Výměna baterie pumpy**.

Můžete je zaznamenat z rozbaleného stavového panelu na hlavní obrazovce, z panelu **Spravovat** nebo tlačítky [Rychlého spuštění](../DailyLifeWithAaps/QuickLaunch.md).

**Plnění/doplňování** zaznamená výměnu místa aplikace pumpy a/nebo výměnu zásobníku inzulínu a může podat dávku pro naplnění:

![Dialog Plnění/doplňování](../images/dialogs/prime_fill.png)

**Výměna senzoru** a **Výměna baterie pumpy** se ptají jen na čas události:

![Dialog Výměna senzoru](../images/dialogs/sensor_insert.png)

![Dialog Výměna baterie pumpy](../images/dialogs/pump_battery_change.png) Záznamy cvičení, oznámení, otázky a poznámky odpovídají careportalu v Nightscoutu a jsou zvláštní formou poznámek.

V panelu **Spravovat** sjeďte dolů a stiskněte **Péče**, abyste zobrazili tyto záznamy: **Kontrola glykémie**, **Poznámka**, **Cvičení**, **Otázka** a **Oznámení**.

![Sekce Péče v panelu Spravovat](../images/v4/Screens/manage_sheet_careportal.png)

**Kontrola glykémie**, **Otázka** a **Oznámení** vám umožní zadat hodnotu glykémie (z glukometru, senzoru nebo jiného zdroje), poznámku a čas události. V **Otázce** a **Oznámení** je řádek glykémie sbalený a vedle hodnoty ukazuje typ měření: pokud hodnotu změníte, typ se změní ze **Senzor** na **Glukoměr**.

![Otázka se sbaleným řádkem glykémie](../images/dialogs/careportal_question.png)

![Dialog Kontrola glykémie](../images/dialogs/careportal_bg_check.png)

**Poznámka** a **Cvičení** vám umožní zadat dobu trvání (sbalený řádek: použijte **-** / **+**, nebo klepněte na šipku a zadejte ji), poznámku a čas události:

![Dialog Cvičení](../images/dialogs/careportal_exercise.png)

Ve všech těchto dialozích (**Plnění/doplňování**, **Výměna senzoru**, **Výměna baterie pumpy** a záznamy péče) se pro čas události používá stejný řádek **Čas** jako v [dialogu Inzulín](#aaps-screens-buttons-insulin) a v bolusové kalkulačce: tlačítky **-** / **+** posunete čas po 5 minutách (až o jeden týden zpět a 12 hodin dopředu), nebo klepnutím na šipku vyberete libovolné datum a čas.

## Rotace míst aplikace

**Spravovat → Rotace míst aplikace** zaznamenává na mapě těla, kam byla umístěna každá kanyla a každý senzor, abyste mohli místa střídat: viz [Rotace míst aplikace](#Aapsscreens-site-rotation) na stránce o pumpách a kanylách.

**CDD** (celková denní dávka) a orientační pravidlo pro poměr bazálu a bolusu jsou vysvětleny u [karty Inzulín ve Statistikách](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Inzulín

![Obrazovka Inzulín](../images/manage/insulin_profile.png)

**Spravovat → Nastavení inzulínu** zobrazuje a spravuje vaše konfigurace inzulínu. Každá konfigurace je zobrazena na kartě s **časem vrcholu** a **[DIA](#Config-Builder-insulin-dia)**; ta, která se používá, je označena **AKTIVNÍ**. Pod kartou vidíte křivku aktivity. Přezdívku, vrchol a DIA můžete upravit u každé konfigurace kromě aktivní: chcete-li změnit inzulín, který používáte, [přidejte novou konfiguraci a aktivujte ji](#Config-Builder-insulin-change-active).

Co to je a jak ji nastavit, se dozvíte v části [Doba působnosti inzulínu](#Config-Builder-insulin-dia).

## Stav pumpy

![Obrazovka stavu virtuální pumpy](../images/v4/Pumps/virtual_pump_screen.png)

**Spravovat → Pumpa** (nebo **Konfigurace → Pumpa → Otevřít plugin**) ukazuje stav vaší pumpy: poslední spojení, základní bazální dávku, baterii, zásobník...

* Zobrazené informace závisí na modelu vaší pumpy.
* Podrobnosti najdete na [stránce o pumpách](../Getting-Started/CompatiblePumps.md).

## Smyčka, AMA / SMB

**Konfigurace → Smyčka → Otevřít plugin** (a **Konfigurace → APS → Otevřít plugin**) ukazují podrobnosti o výpočtech algoritmu a o tom, proč **AAPS** jedná tak, jak jedná: poslední běh, výsledný požadavek a omezení. Obrazovka **Smyčka** uvádí jen omezení, která skutečně omezila podaný dočasný bazál nebo SMB (a proč není povolena uzavřená smyčka, pokud tomu tak je); obrazovka **APS** uvádí všechna omezení, která vstoupila do výpočtu.

Výpočty probíhají pokaždé, když systém dostane z CGM novou hodnotu.

Další podrobnosti najdete v [části APS na stránce Konfigurace](#Config-Builder-aps).

(aaps-screens-profile)=

## Profil

![Profil](../images/screens/Screenshots_Profile.png)

**Spravovat → Profil** (nebo klepnutí na název profilu na hlavní obrazovce) otevře obrazovku Profil: vaše profily jako karusel karet, mezi kterými můžete přejíždět, s tlačítky pro přidání, úpravu, klonování, smazání a **aktivaci** profilu.

Profil obsahuje informace o vašem individuálním nastavení pro diabetes, podrobnosti najdete na stránce **[Profil](../SettingUpAaps/YourAapsProfile.md)**.

## Automatizace

![Automatizace](../images/v4/Screens/automation_overview.png)

**Spravovat → Automatizace** zobrazuje seznam vašich pravidel automatizace. Viz samostatnou stránku [zde](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Konfigurace → Komunikace → NSClientV3 → Otevřít plugin** zobrazuje stav spojení s vaším webem Nightscout: URL, stav websocketu, frontu a záznam synchronizace.

Nastavení můžete změnit v [nastavení NSClient](#Preferences-nsclient).

Řešení problémů najdete na této [stránce](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Zdroj glykémie – xDrip, BYODA...

![Obrazovka Zdroj glykémie](../images/screens/Screenshots_BGSource.png)

**Konfigurace → Zdroj glykémie → Otevřít plugin** ukazuje historii hodnot z CGM a nabízí možnost odstranit hodnoty v případě chyby (např. falešně nízké hodnoty při stlačení senzoru) nebo duplicitní hodnoty.

## Historie ošetření

Otevřete **nabídku** (☰) a vyberte **Historie ošetření**, kde můžete zobrazit, zkontrolovat a opravit vše, co **AAPS** zaznamenal: sacharidy a bolusy, dočasné bazály, dočasné cíle, přepnutí profilu, záznamy péče, změny režimu smyčky a uživatelské záznamy. Viz [Historie ošetření](#aaps-screens-treatments) na stránce Kontrola dat.

## Prohlížeč historie

![Prohlížeč historie](../images/v4/Screens/history_browser.png)

Otevřete **nabídku** (☰) a vyberte **Prohlížeč historie**.

Umožňuje vrátit se zpět v historii **AAPS**. Viz samostatnou stránku [Kontrola dat > Prohlížeč historie](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Statistiky

![Statistiky](../images/v4/Screens/statistics.png)

Otevřete **nabídku** (☰) a vyberte **Statistiky**.

Na čtyřech kartách zobrazuje statistiky celkové denní dávky, času v cíli, průběhu glykémie během dne (AGP) a vzorce vašeho inzulínového cyklu. Viz samostatnou stránku [Kontrola dat > Statistiky](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Pomocník s profilem

Otevřete **nabídku** (☰) a vyberte **Pomocník s profilem**.

![Pomocník s profilem](../images/screens/profile_helper.png)

Pomocník s profilem umožňuje porovnat profily a vytvořit výchozí profily pro děti. Viz [Váš profil AAPS](../SettingUpAaps/YourAapsProfile.md) – části [Vytvoření profilu pro dítě od začátku](#your-aaps-profile-profile-from-scratch-for-a-kid) a [Porovnání dvou profilů](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Widgety na domovské obrazovce

**AAPS** nabízí pět widgetů, které si můžete přidat na domovskou obrazovku telefonu a vidět svá data bez otevření aplikace. Viz samostatnou stránku [Widgety na domovské obrazovce](../DailyLifeWithAaps/Widgets.md).

![Widgety AAPS na domovské obrazovce](../images/widgets/home_widgets_full_circle_small.png)