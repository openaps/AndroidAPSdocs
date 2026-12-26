# Konfigurácia (Config Builder)

```{admonition} Coming from AAPS v3?
:class: note
**Config Builder** sa teraz volá **Konfigurácia** a nájdete ho v **ponuke** (☰). Pozrite [Čo sa zmenilo v AAPS v4](#v4-changes).
```

V **Konfigurácii** vyberáte, ktoré pluginy sú aktívne (CGM, pumpa, algoritmus APS, citlivosť, synchronizácia, …), a otvárate každý plugin a jeho nastavenia. [Postup krok za krokom](#configuration-v4) nájdete nižšie; zvyšok stránky podrobne opisuje každú časť.

(configuration-v4)=
## Konfigurácia v AAPS v4

V **AAPS** v4 ťuknite na **ponuku** (☰) v **ľavom hornom** rohu hlavnej obrazovky a vyberte **Konfigurácia** (_„Nastaviť konfiguráciu (CGM, pumpa, …) a zapnúť funkcie“_).

![Ponuka vľavo hore s položkou Konfigurácia](../images/v4/Configuration/configuration_menu.png)

Pluginy sú zoskupené podľa **kategórie** – napríklad _Vyhladzovanie_, _Kalibrácia_, _Detekcia citlivosti_, _APS_, _Komunikácia_ a _Všeobecné_. Each category is a card. The category name is a small label at the top of the card, and each **enabled** plugin has its own line in large text under it (e.g. _APS → OpenAPS SMB_). When more than three plugins are enabled, a **+N** line shows how many more there are. A category without an enabled plugin shows _None_.

- Tap a **plugin's line** to open that plugin directly: its own screen, or its settings if it has no screen.
- Tap the **swap button** of the card to open the category, where you switch plugins on or off.

The **Configuration** screen and the plugins open without your settings password. If your settings are [protected](#Preferences-settings-protection), the password is asked when you tap the swap button, because that is where plugins are switched.

![Obrazovka Konfigurácia so zoznamom kategórií pluginov](../images/v4/Configuration/configuration_plugins.png)

V kategórii vidíte pluginy, ktoré sú pre ňu k dispozícii. V kategóriách s jednou voľbou vyberiete jeden aktívny plugin; niektoré kategórie umožňujú vybrať viac pluginov (_„Vyberte, čo sa použije.“_). Každý plugin ponúka dve akcie:

- **Otvoriť plugin** – otvorí vlastnú obrazovku pluginu.
- **Nastavenia** – otvorí nastavenia pluginu (nastavenia môžu byť zoskupené do rozbaľovacích častí).

![Kategória s pluginmi, každý s „Otvoriť plugin“ a „Nastavenia“](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### Ikona mobilu – „synchronizované z hlavného zariadenia“

Malá **ikona mobilu (telefónu)** vedľa kategórie alebo nastavenia znamená, že táto položka je **synchronizovaná z hlavného zariadenia (master)** – jej hodnota alebo výber prichádza do tohto zariadenia cez kanál NSClientV3 (Nightscout).

Na **klientovi** (**AAPSClient**) sa tieto položky **udržiavajú v súlade s hlavným zariadením**. Ikona sa zobrazuje iba na klientovi, preto ju na snímke obrazovky vyššie, ktorá bola urobená v hlavnej aplikácii **AAPS**, nevidíte. Na klientovi sa zvyčajne zobrazuje pri _Vyhladzovanie_, _Kalibrácia_, _Detekcia citlivosti_ a _APS_. Ako presne zostávajú hlavné zariadenie a klienti zosúladení a ktoré nastavenia môžete zmeniť na ktorej strane, opisuje časť [Ovládanie Master ↔ Client](#client-master-config-prefs).

Rovnaká ikona sa zobrazuje aj **v nastaveniach**, pri jednotlivých nastaveniach, ktoré sa synchronizujú. V príklade nižšie má ikonu _Hraničný čas absorpcie (vstrebávania)_; nastavenia bez ikony sa nastavujú na každom zariadení zvlášť:

![Nastavenia pluginu – ikona mobilu označuje synchronizované nastavenia](../images/v4/ClientMaster/preferences_synced_icon.png)

Položky **bez** ikony sa nastavujú **na každom zariadení zvlášť**. Najdôležitejším príkladom je samotné pripojenie **NSClientV3 (Komunikácia)** – **Adresa Nightscoutu** a **prístupový token** sa nastavujú v každom telefóne zvlášť, takže ikonu mobilu **nemajú**.

---

(Config-Builder-tab-or-hamburger-menu)=
## Otvorenie obrazovky pluginu

Obrazovku pluginu otvoríte jedným z týchto spôsobov (karty a zaškrtávacie políčko s okom z **AAPS** v3 už nie sú, pozrite [Čo sa zmenilo v AAPS v4](#v4-changes)):

- **Configuration** → tap the plugin's line in the card of its category, or open the category with the swap button and tap **Open plugin**,
- panel **Spravovať** v dolnej navigácii, pre obrazovky, ktoré používate najčastejšie (Profil, Nastavenia inzulínu, Pumpa, Automatizácia, Jedlo...),
- tlačidlo [Rýchleho spustenia](../DailyLifeWithAaps/QuickLaunch.md), ktoré si pridáte sami,
- **vyhľadávacie pole** na hlavnej obrazovke.

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## Profil

Tento modul sa nedá vypnúť, pretože je základnou súčasťou **AAPS**.

Základné informácie o tom, čo obsahuje váš **Profil**, nájdete na stránke [Váš profil AAPS](../SettingUpAaps/YourAapsProfile.md).

(insulin)=
(Config-Builder-insulin)=
## Inzulín

![Nastavenia inzulínu](../images/manage/insulin_settings.png)

V **AAPS** 4 už inzulín nie je plugin, ktorý sa vyberá v **Konfigurácii**. Inzulín, ktorý používate, nastavíte v **Spravovať → Nastavenia inzulínu**.

Editor inzulínu vám umožňuje:

- dať inzulínu **Prezývku inzulínu**, aby ste ho ľahko spoznali,
- nastaviť **Vrchol** (čas do najväčšej aktivity inzulínu, v minútach) a **DIA** (dobu pôsobenia inzulínu, v hodinách), buď zadaním hodnoty, alebo tlačidlami **–** / **+**,
- ťuknúť na tlačidlo predvoľby **Načítať vrchol z** – **Novorapid** (75 min), **Fiasp** (55 min) alebo **Lyumjev** (45 min) – a jedným krokom vyplniť štandardný čas vrcholu pre daný inzulín.

Povolené rozsahy sú rovnaké pre každý inzulín:

- **DIA**: 5 až 9 hodín (5 až 10 hodín, ak je typ pacienta nastavený na **Tehotná**). Ako zvoliť hodnotu, nájdete v časti [Doba pôsobenia inzulínu (DIA) a vrchol](#Config-Builder-insulin-dia).
- **Vrchol**: 35 až 120 minút.

Krivky **IOB** (aktívny inzulín) a **Aktivita** v dolnej časti editora sa menia hneď, ako meníte hodnoty, takže okamžite vidíte, ako vaše nastavenia ovplyvňujú pôsobenie inzulínu.

Viac informácií o inzulínovom profile, ako ho zobrazuje **AAPS**, nájdete [tu](#AapsScreens-insulin-profile).

(Config-Builder-insulin-change-active)=
### Zmena používaného inzulínu (DIA alebo vrcholu)

Inzulín označený **AKTÍVNY** je ten, ktorý používa váš bežiaci profil. Jeho polia sú sivé: nemôžete ho upraviť ani vymazať. Vďaka tomu sa názov inzulínu vo vašom bežiacom profile vždy zhoduje s nastaveniami, ktoré sa naozaj používajú.

Ak chcete zmeniť používané DIA alebo vrchol:

1. Otvorte **Spravovať → Nastavenia inzulínu**. Ak sa obrazovka otvorí iba na čítanie (**✏️ ceruzka** v hornej lište), ťuknite na ceruzku a odomknite nastavenia.
2. Ťuknite na **+** (_Pridať nový inzulín_). **AAPS** vytvorí kópiu inzulínu zobrazeného na obrazovke.
3. Nastavte nový **Vrchol** a/alebo **DIA** a potom ťuknite na ikonu uloženia (vpravo hore).
4. Ťuknite na **▶** (_Aktivovať inzulín_) a potvrďte. Nový inzulín sa stane **AKTÍVNYM**.

```{admonition} The name includes peak and DIA
:class: note
**AAPS** automaticky pridá do názvu inzulínu vrchol, DIA a koncentráciu (napríklad _Fiasp 55m 8h U100_), takže svoje konfigurácie na prvý pohľad rozlíšite.
```

Starý inzulín môžete vymazať, keď už nie je aktívny.

### Predvoľby „Načítať vrchol z“

V **AAPS** 4 už nie je zoznam typov inzulínu, z ktorého by ste vyberali. Každý inzulín používa rovnakú exponenciálnu krivku aktivity; líši sa iba jeho **Vrchol** a **DIA**. Predvoľby **Načítať vrchol z** v editore inzulínu jedným ťuknutím vyplnia odporúčaný vrchol pre najčastejšie inzulíny (malé ⓘ vedľa **Načítať vrchol z** ich vypíše aj s hodnotami vrcholu). **Vrchol** a **DIA** môžete potom ešte upraviť.

Vrchol meňte mimo odporúčanej hodnoty iba vtedy, ak rozumiete, aký to bude mať účinok. [Graf krivky inzulínu](#AapsScreens-insulin-profile) vám pomôže krivkám porozumieť.

#### Novorapid

![Krivka inzulínu s vrcholom Novorapid](../images/Profile/ConfBuild_Insulin_RAO.png)

- odporúča sa pre Humalog, Novolog a Novorapid (v **AAPS** v3 sa volal _Rapid-Acting Oref_)
- Vrchol = 75 minút po podaní

#### Fiasp

![Krivka inzulínu s vrcholom Fiasp](../images/Profile/ConfBuild_Insulin_URO.png)

- odporúča sa pre Fiasp (v **AAPS** v3 sa volal _Ultra-Rapid Oref_)
- Vrchol = 55 minút po podaní

(Config-Builder-lyumjev)=
#### Lyumjev

![Krivka inzulínu s vrcholom Lyumjev](../images/Profile/ConfBuild_Insulin_L.png)

- odporúča sa pre Lyumjev
- Vrchol = 45 minút po podaní

#### Vlastný vrchol

- V **AAPS** 4 nie je samostatný typ inzulínu „Voliteľný vrchol Oref“ (Free-Peak Oref): ľubovoľný **Vrchol** (35 až 120 minút) zadajte priamo v [editore inzulínu](#Config-Builder-insulin), bez použitia predvoľby.
- Vlastný vrchol sa hodí, ak používate inzulín, ktorý v zozname nie je, alebo zmes rôznych inzulínov.

(Config-Builder-insulin-dia)=
### Doba pôsobenia inzulínu (DIA) a vrchol

```{warning}
Pri používaní okruhu znamená zníženie DIA alebo vrcholu vždy viac podaného inzulínu. DIA funguje v AAPS inak ako v komerčných systémoch AID a neopatrné zmeny týchto nastavení môžu zmeniť dávkovanie inzulínu oveľa viac alebo menej, než čakáte.
```

AAPS modeluje priebeh pôsobenia inzulínu matematickým vzorcom, ktorý sa nastavuje pomocou **DIA** a úzko súvisiaceho nastavenia **vrcholu**. DIA je teoretická doba, kým IOB klesne na nulu, a vrchol je okamih, keď je účinok inzulínu najsilnejší. Z toho vyplýva krivka IOB a krivka aktivity, ktorá je jednoducho **rýchlosť** poklesu IOB.

Majte na pamäti, že keď AAPS používa okruh, je normálne mať obdobia [nulového dočasného bazálu (zero-temping)](#Open-APS-features-super-micro-bolus-smb). Tento chýbajúci bazálny inzulín sa celý odpočíta od IOB, a preto IOB v praxi klesne na nulu o mnoho hodín skôr, než je nastavené DIA. [IOB z bolusov a IOB z bazálu](#aaps-screens-iob-cob-basal-sens) si môžete pozrieť zvlášť na hlavnej obrazovke.

Ak chcete nastaviť DIA a vrchol, ťuknite na hlavnej obrazovke na **Spravovať** a potom na **Nastavenia inzulínu**. AAPS zobrazí aktívnu konfiguráciu inzulínu takto:

![Príklad konfigurácie inzulínu](../images/manage/insulin_profile.png)

V tomto príklade je vrchol nastavený na 55 minút, DIA na 8 hodín a [koncentrácia inzulínu](#Insulin-Concentration) je štandardných 100 IU/ml.

Pre vplyv nulového dočasného bazálu opísaný vyššie a pre vzorec, ktorý AAPS používa na pokles IOB, nastavuje väčšina používateľov zreteľne dlhšie DIA ako v komerčných systémoch. Mnohým ľuďom vo všeobecnosti dobre funguje **DIA** 9 h. Keď budete mať s AAPS viac skúseností a dobre vyladený profil, môžete skúsiť nájsť vlastné nastavenie DIA a vrcholu pomocou informácií nižšie.

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

Keďže bazálna dávka má v AAPS nepriamy vplyv na pokles IOB, príliš vysoké bazálne dávky môžu zakryť príliš vysoké DIA a naopak. Je rozumné najprv starostlivo vyladiť bazálne dávky a až potom upravovať DIA a vrchol. Majte tiež na pamäti, že nastavenia DIA a vrcholu sa navzájom ovplyvňujú: účinok DIA závisí od vrcholu a naopak.

Tieto grafy ukazujú presný vplyv DIA a vrcholu na krivky IOB v celom rozsahu povolených hodnôt.

Úprava DIA:

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

Úprava vrcholu:

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

Nakoniec porovnanie, keď sa DIA a vrchol upravujú súčasne. Logika je tu taká, že obe hodnoty sa upravia v rovnakom pomere, takže `49/35 ~ 7/5`. Alebo podobne `120/93 ~ 9/7`. Intervaly budú rovnaké bez ohľadu na východiskové DIA alebo vrchol, pokiaľ je pomerná zmena pre obe hodnoty rovnaká.

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

Všimnite si, že keď sa DIA a vrchol upravujú týmto spôsobom, každý bod krivky sa posunie o rovnaký pomer.

````

#### Ďalšie čítanie o nastavení DIA a vrcholu

- [Technické podrobnosti a historické pozadie od predchodcu AAPS, OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves).
- [Why we are regularly wrong in the duration of insulin action (DIA) times we use, and why it matters…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/) (prečo často používame nesprávnu dobu pôsobenia inzulínu) na Diabettech.
- [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/) (exponenciálne krivky inzulínu a Fiasp) na See My CGM (archív).
- [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/) (upravený model Humalogu v uzavretom okruhu) a ďalšie články na Bionic Wookie, ktoré odporúčajú DIA 9 h pre Lyumjev, Fiasp, NovoRapid a Humalog.

(Config-Builder-bg-source)=
## Zdroj glykémie
Vyberte zdroj glukózy v krvi, ktorý používate. Ďalšie informácie o nastavení nájdete na stránke [Zdroj glykémie](../Getting-Started/CompatiblesCgms.md).

![Konfigurácia > Zdroj glykémie](../images/v4/Configuration/configuration_bg_source.png)

Ďalšie zdroje uvidíte, keď posuniete obrazovku nadol:

![Konfigurácia > Zdroj glykémie, pokračovanie](../images/v4/Configuration/configuration_bg_source_2.png)

![Konfigurácia > Zdroj glykémie, koniec zoznamu](../images/v4/Configuration/configuration_bg_source_3.png)

- [xDrip+ glykémia](../CompatibleCgms/xDrip.md) – aj pre kompatibilné aplikácie, napríklad [Juggluco](../CompatibleCgms/Juggluco.md)
- [Glykémia z NS](../CompatibleCgms/CgmNightscoutUpload.md) – iba ak viete, čo robíte, pozrite [Zdroj glykémie](../Getting-Started/CompatiblesCgms.md).
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp – podporované sú iba verzie 4.15.57 a novšie
- [BYODA (Build Your Own Dexcom App – vlastnoručne zostavená aplikácia Dexcom)](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).
- MicroTech CGM aplikácia – pre CGM Aidex / LinX
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato (MiaoMiao) – aplikácia Tomato pre zariadenie MiaoMiao
- [Glunovo](https://infinovo.com/) – aplikácia Glunovo pre systém CGM Glunovo
- Intelligo – aplikácia Intelligo
- Syai/Ottai – pre aplikácie Syai a Ottai (pozrite [Syai Tag](../CompatibleCgms/SyaiTagX1.md) a [Ottai](../CompatibleCgms/OttaiM8.md))
- Aplikácia SI – upravená aplikácia SI alebo aplikácia Sibionics pre CGM Sibionics
- Aplikácia Sino – upravená aplikácia pre CGM Sinocare
- Čítačka notifikácií – číta hodnoty glykémie z notifikácií, ktoré zobrazujú oficiálne aplikácie CGM (Dexcom, Medtronic, Eversense atď.)
- Instara – aplikácia Instara
- Náhodná glykémia – generuje náhodné údaje glykémie na testovanie. Dá sa zapnúť iba vo vývojárskom (engineering) zostavení s **Virtuálnou pumpou**, takže v bežnej inštalácii **AAPS** sa použiť nedá.

## Vyhladzovanie

![Konfigurácia > Vyhladzovanie](../images/v4/Configuration/configuration_smoothing.png)

Pozrite [Vyhladzovanie údajov glykémie](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Kalibrácia

Vyberte, ako má **AAPS** zaobchádzať s hodnotami, ktoré dostáva zo senzora:

- **Žiadna kalibrácia**: hodnoty zo senzora sa použijú tak, ako sú. Použite to, keď je senzor kalibrovaný už z výroby a je presný. Toto je predvolené nastavenie.
- **Lineárna kalibrácia**: **AAPS** opraví hodnoty zo senzora pomocou sklonu a posunu, ktoré vypočíta z vašich meraní z prsta.

Ako používať **Lineárna kalibrácia**:

1. V kategórii **Kalibrácia** vyberte **Lineárna kalibrácia**.
2. Keď zavediete nový senzor, zaznamenajte výmenu senzora: použite **Zaznamenať výmenu senzora** na obrazovke kalibrácie alebo zadajte zavedenie senzora CGM v Starostlivosti. Tak **AAPS** vie, kedy sa relácia senzora začala. Ak **AAPS** zistí, že v hodnotách chýba viac ako 30 minút, môže vás požiadať, aby ste označili výmenu senzora; táto výzva sa zobrazí iba na hlavnom zariadení, nie na klientovi.
3. Otvorte plugin a ťuknite na **Pridať kalibráciu**. Zadajte hodnotu z merania z prsta. **AAPS** k nej priradí hodnotu zo senzora z posledných 10 minút a vytvorí z nich dvojicu.

Kalibrácia sa prijme iba vtedy, keď:

- je zaznamenaná výmena senzora a odvtedy uplynuli aspoň **2 hodiny** (zahrievanie),
- vaša glykémia je stabilná. Ak sa mení príliš rýchlo, dialóg vám to oznámi a ukáže limit,
- existuje hodnota z CGM za posledných 10 minút,
- platí pre aktuálny okamih. Staršie hodnoty z merania z prsta zadať nemôžete.

Ako funguje oprava:

- **AAPS** preloží dvojicami aktuálneho senzora priamku: `opravená hodnota = sklon × hodnota zo senzora + posun`.
- Novšie dvojice majú väčšiu váhu ako staršie: dvojica stará 2 dni má váhu asi 37 %, dvojica stará 4 dni asi 14 %. Priamka preto sleduje posun (drift) vášho senzora.
- Potrebné sú aspoň **2 dvojice**.
- Ak sú dvojice blízko pri sebe (rozdiel menší ako 54 mg/dl / 3 mmol/l), hodnoty sa iba posunú (posun, bez sklonu).
- Sklon sa udržiava medzi 0,55 a 1,6. Sklon mimo tohto rozsahu sa obmedzí na najbližšiu hodnotu.
- Bezpečnostný limit: ak by korekcia pri 100 mg/dl (5,5 mmol/l) bola väčšia ako ±30 mg/dl (1,7 mmol/l), korekcia sa nepoužije. To vás chráni pred chybne zadanou hodnotou.

Čo to mení:

- Opravená hodnota sa používa všade: glykémia na hlavnej obrazovke, graf aj okruh. Samotné hodnoty zo senzora sa nemenia. Korekcia sa použije navyše, a to aj na skoršie hodnoty aktuálneho senzora.
- Nová výmena senzora začína od nuly. Dvojice zo skorších senzorov sa už nepočítajú.
- V grafe sa kalibrácia zobrazuje ako značka na hodnote z merania z prsta.
- Kalibrácie sa synchronizujú cez Nightscout, takže vaši klienti zobrazujú rovnaké opravené hodnoty.

Kontrola a odstránenie záznamov:

- **Otvoriť plugin** ukazuje stav (napríklad _Sklon 0,85, korekcia stredného rozsahu -0,4_), graf vašich dvojíc s priamkou a zoznam záznamov.
- Ak je záznam chybný (napríklad ste mali na prste cukor), ťuknite na ikonu koša vedľa neho. Priamka sa hneď prepočíta.

```{admonition} Using xDrip+ as BG source?
:class: note
xDrip+ má vlastnú kalibráciu. Kalibrujte iba na jednom mieste, aby sa hodnoty zo senzora neopravovali dvakrát.
```

```{admonition} Calibrate with care
:class: warning
Nesprávna hodnota z merania z prsta vedie k nesprávnym hodnotám glykémie, a tým aj k nesprávnemu dávkovaniu inzulínu. Pred meraním si umyte ruky a nekalibrujte, keď sa glykémia rýchlo mení.
```

![Konfigurácia > Kalibrácia](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## Pumpa
Vyberte pumpu, ktorú používate. Ďalšie informácie o nastavení nájdete na stránke [Kompatibilné pumpy](../Getting-Started/CompatiblePumps.md).

![Konfigurácia > Pumpa](../images/v4/Configuration/configuration_pump_list_1.png)

Všetky ovládače púmp uvidíte, keď posuniete obrazovku nadol:

![Konfigurácia > Pumpa, pokračovanie](../images/v4/Configuration/configuration_pump_list_2.png)

![Konfigurácia > Pumpa, pokračovanie](../images/v4/Configuration/configuration_pump_list_3.png)

![Konfigurácia > Pumpa, koniec zoznamu](../images/v4/Configuration/configuration_pump_list_4.png)

Keď vyberiete inú pumpu, **AAPS** vás požiada o potvrdenie zmeny:

![Potvrdenie prepnutia pluginu](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- Dana R Korean (pre domácu kórejskú verziu pumpy DanaR)
- Dana Rv2 (pumpa DanaR s neoficiálnou aktualizáciou firmvéru)
- [Dana-i/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod pre [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)
- Dash pre [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [CareLevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- Virtuálna pumpa: otvorený okruh – **AAPS** iba navrhuje
  - keď robíte prvé kroky s **AAPS**, počas prvých [cieľov](../SettingUpAaps/CompletingTheObjectives.md)
  - pre pumpu, ktorá ešte nemá žiadny ovládač

(config-builder-wrong-pump-data)=
### Správa: „Dáta prichádzajú z inej pumpy“

**AAPS** si pamätá pumpu, ku ktorej je pripojený (typ pumpy a sériové číslo). Ak dostane dáta z inej pumpy, napríklad po výmene pumpy za novú rovnakého modelu, zobrazí túto správu a dáta z tejto pumpy ignoruje:

![Dáta prichádzajú z inej pumpy](../images/Screen_DifferentPump.png)

Ak chcete použiť novú pumpu, zmeňte ovládač pumpy: vyberte **Virtuálna pumpa**, potvrďte a potom znova vyberte svoju pumpu. **AAPS** potom zaregistruje pumpu, ku ktorej je teraz pripojený.

(Config-Builder-sensitivity-detection)=

## Detekcia citlivosti

![Konfigurácia > Detekcia citlivosti](../images/v4/Configuration/configuration_sensitivity_detection.png)

Vyberte akým spôsobom má byť zisťovaná vaša citlivosť na inzulín. Viac podrobností o jednotlivých variantoch si [prečítajte tu](../DailyLifeWithAaps/SensitivityDetectionAndCob.md). Táto funkcia priebežne analyzuje vaše dáta a upravuje parametre, ak rozpozná, že reagujete na inzulín citlivejšie (alebo naopak, odolnejšie) ako obvykle. Viac podrobností o tom, ako sa počíta samotný pomer citlivosti, nájdete v časti [Kľúčové funkcie AAPS > Autosens](#Open-APS-features-autosens).

Svoju citlivosť môžete sledovať na hlavnej obrazovke v [ďalšom grafe](#AapsScreens-section-g-additional-graphs): vyberte SENS% a sledujte bielu čiaru. Poznámka: aby detekcia citlivosti/[Autosens](#Open-APS-features-autosens) mohla automaticky upravovať množstvo podaného inzulínu, musíte byť v [Cieli 8](#objectives-objective8). Pred dosiahnutím tohto cieľa sa percento Autosensu / čiara v grafe zobrazí len pre informáciu.

### Nastavenie vstrebávania sacharidov
**AAPS** has two settings for the minimum carb impact, each with its own default: **SMB min 5m carbs impact** (default 8) is used with **Sensitivity Oref1**, and **AMA min 5m carbs impact** (default 3) with the other sensitivity plugins. You do not need to change anything by hand when you change the sensitivity plugin or the algorithm. See [min_5m_carbimpact](#Preferences-min_5m_carbimpact). Táto hodnota sa používa iba pri výpadkoch hodnôt z **CGM** alebo keď fyzická aktivita „spotrebuje“ všetok vzostup glykémie, ktorý by inak spôsobil, že **AAPS** zníži COB. V čase, keď sa [vstrebávanie sacharidov](../DailyLifeWithAaps/CobCalculation.md) nedá dynamicky určiť podľa reakcie vašej glykémie, použije sa pre vaše sacharidy predvolený pokles. V podstate je to niečo ako poistka.

(Config-Builder-aps)=
## APS

![Konfigurácia > APS](../images/v4/Configuration/configuration_aps.png)

Zvoľte ktorý algoritmus má AAPS používať na prispôsobenie dávkovania vášho inzulínu. Aktuálne podrobnosti zvoleného algoritmu si pozriete cez **Otvoriť plugin**.
- OpenAPS AMA
  - Advanced Meal Assist: starší algoritmus sa už neodporúča.
  - Jednoducho povedané, výhoda je v tom, že po podaní bolusu k jedlu môže systém rýchlejšie nastaviť vysoký dočasný bazál, AK spoľahlivo zadáte sacharidy.
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - Super Micro Bolus: najnovší algoritmus, odporúčaný pre všetkých používateľov.
  - Na rozdiel od AMA nepoužíva SMB na riadenie glykémie dočasné bazálne dávky, ale hlavne malé **Super Micro Bolusy**.
  - Poznámka: Tento algoritmus sa odporúča používať od začiatku, aj keď SMB sa v skutočnosti začnú podávať až od [Cieľa 9](#objectives-objective9).
- [Auto ISF](#Open-APS-features-auto-isf)
  - Experimentálny algoritmus pre pokročilých používateľov. Zobrazí sa v zozname až po splnení cieľov.

If switching from AMA to SMB algorithm, you do not need to change _min_5m_carbimpact_ by hand: the SMB setting is a separate one, with its own default of **8**. You find it in [Settings → Absorption settings](#Preferences-min_5m_carbimpact).

## Okruh

Tento modul sa nedá vypnúť, pretože je základnou súčasťou **AAPS**.

![Konfigurácia > Uzavretý okruh](../images/v4/Configuration/configuration_loop.png)

## Obmedzenia

![Konfigurácia > Obmedzenia](../images/v4/Configuration/configuration_constraints.png)

### Ciele

**AAPS** má výukový program (sériu cieľov), ktorý musíte splniť krok za krokom. Mal by vás bezpečne previesť nastavením systému s uzavretým okruhom.

Viac informácií nájdete na stránke [Ciele](../SettingUpAaps/CompletingTheObjectives.md).

## Komunikácia

V tejto kategórii (v **AAPS** v3 sa volala **Synchronizácia**) vyberáte, či a kam má **AAPS** posielať vaše dáta.

![Konfigurácia > Komunikácia](../images/v4/Configuration/configuration_communication.png)

Zvyšok zoznamu uvidíte, keď posuniete obrazovku nadol:

![Konfigurácia > Komunikácia, pokračovanie](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

Môže sa použiť ako [reportovací server](../SettingUpAaps/SettingUpTheReportingServer.md) a/alebo na [vzdialené sledovanie](../RemoteFeatures/RemoteMonitoring.md), [vzdialené ovládanie](../RemoteFeatures/RemoteControl.md).

Ako nastaviť synchronizáciu NSClientV3, nájdete v časti [Synchronizácia s reportovacím serverom](#SetupWizard-synchronization-with-the-reporting-server-and-more).

### Tidepool

Môže sa použiť ako [reportovací server](../SettingUpAaps/SettingUpTheReportingServer.md).

Pozrite [Tidepool](../SettingUpAaps/Tidepool.md).

### xDrip

Slúži na **odosielanie** dát, napríklad hodnôt glykémie a ošetrení, do xDrip+ v tom istom telefóne. Jeho nastavenia obsahujú aj **Odosielať stav do xDrip+**, riadok stavu s IOB a COB, ktorý zobrazuje xDrip+ a niektoré sprievodné aplikácie pre hodinky.

### Open Humans

Pozrite [Open Humans](../SupportingAaps/OpenHumans.md).

(Config-Builder-wear)=
### Wear
Sledujte a ovládajte **AAPS** z hodiniek s Wear OS. Nastavenie hodiniek je opísané na stránke [Inteligentné hodinky s Wear OS](../WearOS/WearOsSmartwatch.md). Po zapnutí pluginu vyberte jeho možnosti v [Nastavenia > Wear](#preferences-wear). Používanie hodiniek je opísané na stránke [Ovládanie AAPS pomocou inteligentných hodiniek s Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

(external-companion-apps)=
### Externé sprievodné (Companion) aplikácie

Vysiela stavové údaje **AAPS** v telefóne, aby ich mohli zobraziť iné aplikácie nainštalované v tom istom telefóne – napríklad sprievodné aplikácie pre hodinky alebo widgety. Vysielanie obsahuje glykémiu a trend, IOB, COB, bazál a dočasný bazál, názov profilu, stav okruhu, batériu telefónu a pumpy, stav zásobníka a priebeh bolusu. Zapnite ho, iba ak tieto údaje vyžaduje sprievodná aplikácia, ktorú používate.

Aplikácie, o ktorých vieme, že toto vysielanie čítajú, sú [WatchDrip+](https://bigdigital.home.blog/) (hodinky Xiaomi a Amazfit), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (komplikácie a widgety pre Wear OS a Android Auto cez GlucoDataAuto) a aplikácia G-Watch. Ich nastavenie je opísané na stránke [Inteligentné hodinky a AAPS](#watches-external-companion-apps). Niektoré z nich používajú aj **Odosielať stav do xDrip+** z pluginu **xDrip** vyššie, kvôli riadku stavu s IOB a COB.

V starších verziách sa tento plugin volal **Samsung Tizen**, podľa [aplikácie G-Watch pre hodinky Samsung Tizen](#Watchfaces-tizen), pre ktorú bol pôvodne vytvorený.

### Garmin

Pripojenie k zariadeniu Garmin (Fenix, Edge...)
## Ošetrenia
Otvorte **ponuku** (☰) a vyberte [História ošetrení](#aaps-screens-treatments), kde uvidíte zaznamenané ošetrenia. Ak chcete záznam upraviť alebo vymazať (napr. ste zjedli menej sacharidov, ako ste čakali), vyberte „Odstrániť“ a zadajte novú hodnotu (v prípade potreby zmeňte čas) cez **Ošetrenia → Sacharidy** v dolnej navigácii (pozrite [Sacharidy](#screens-bolus-carbs)).

## Všeobecne

V **AAPS** 4 kategória **Všeobecné** v **Konfigurácii** obsahuje iba **Autotune**. Ostatné funkcie opísané nižšie sú vždy k dispozícii a netreba ich tu zapínať; v každom odseku je uvedené, kde ich nájdete.

![Konfigurácia > Všeobecné](../images/v4/Configuration/configuration_general.png)

### Prehľad

[Hlavná obrazovka](#AapsScreens-the-homescreen) **AAPS** už nie je plugin a v **Konfigurácii** nemá vlastné nastavenia. Možnosti, ktoré tu boli predtým, sú v **Nastaveniach** (ikona ozubeného kolieska): [Zobraziť poznámky v dialogových oknách](#Preferences-show-notes-field-in-treatments-dialogs), [Indikátory stavu](#Preferences-status-lights) a [Percento bolusu](#Preferences-deliver-this-part-of-bolus-wizard-result), ktoré používa bolusová kalkulačka. Možnosť superbolusu z **AAPS** 3.x [nie je dostupná ako nastavenie](#Preferences-advanced-settings-overview) v **AAPS** 4.

(Config-Builder-actions)=
### Akcie

Karta Akcie z **AAPS** 3.x už neexistuje. Jej tlačidlá sú teraz v paneli **Spravovať** – pozrite [Kam zmizla karta Akcie?](#screens-action-tab).

### Automatizácia

**Spravovať → Automatizácia** vám umožní spravovať vaše [automatizácie](../DailyLifeWithAaps/Automations.md), a to od [Cieľa 10](#objectives-objective10).

(Config-Builder-sms-communicator)=
### SMS komunikátor
Umožňuje opatrovateľom na diaľku ovládať niektoré funkcie **AAPS** pomocou SMS, ďalšie informácie o nastavení nájdete na stránke [SMS príkazy](../RemoteFeatures/SMSCommands.md).

### Jedlo
**Spravovať → Jedlo** zobrazuje predvoľby jedál definované v databáze jedál Nightscoutu, ďalšie informácie o nastavení nájdete v [Nightscout Readme](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods).

Poznámka: Záznamy sa nedajú použiť v kalkulačke **AAPS**. (iba na zobrazenie)

(Config-Builder-autotune)=
### Autotune

Môžete povoliť Autotune, pozrite [tu](../AdvancedOptions/Autotune.md).

### Údržba

Otvorte **ponuku** (☰) a vyberte **Údržba**, kde môžete exportovať / importovať nastavenia a spravovať log súbory.

![Obrazovka Údržba, log súbory](../images/screens/maintenance.png)

![Obrazovka Údržba, správa súborov](../images/screens/maintenance_2.png)

![Obrazovka Údržba, správa databázy](../images/screens/maintenance_3.png)

### Konfigurácia

Teraz sa volá **Konfigurácia**: táto stránka.