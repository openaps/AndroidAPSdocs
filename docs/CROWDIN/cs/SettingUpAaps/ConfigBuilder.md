# Konfigurace (Config Builder)

```{admonition} Coming from AAPS v3?
:class: note
**Konfigurátor** se nyní jmenuje **Konfigurace** a najdete ho v **nabídce** (☰). Viz [Co se změnilo v AAPS v4](#v4-changes).
```

V **Konfiguraci** vybíráte, které pluginy jsou aktivní (CGM, pumpa, algoritmus APS, citlivost, synchronizace, …) a otevíráte každý plugin a jeho nastavení. [Postup krok za krokem](#configuration-v4) najdete níže; zbytek této stránky podrobně popisuje každou sekci.

(configuration-v4)=
## Konfigurace v AAPS v4

V **AAPS** v4 klepněte na **nabídku** (☰) v **levém horním** rohu hlavní obrazovky a zvolte **Konfigurace** (_„Nastavte svou konfiguraci (CGM, pumpa, …) a povolte funkce“_).

![Nabídka vlevo nahoře s položkou Konfigurace](../images/v4/Configuration/configuration_menu.png)

Pluginy jsou seskupené podle **kategorií** – například _Vyhlazování_, _Kalibrace_, _Detekce citlivosti_, _APS_, _Komunikace_ a _Obecné_. Each category is a card. The category name is a small label at the top of the card, and each **enabled** plugin has its own line in large text under it (e.g. _APS → OpenAPS SMB_). When more than three plugins are enabled, a **+N** line shows how many more there are. A category without an enabled plugin shows _None_.

- Tap a **plugin's line** to open that plugin directly: its own screen, or its settings if it has no screen.
- Tap the **swap button** of the card to open the category, where you switch plugins on or off.

The **Configuration** screen and the plugins open without your settings password. If your settings are [protected](#Preferences-settings-protection), the password is asked when you tap the swap button, because that is where plugins are switched.

![Obrazovka Konfigurace se seznamem kategorií pluginů](../images/v4/Configuration/configuration_plugins.png)

V kategorii vidíte pluginy, které jsou pro ni k dispozici. V kategoriích s jednou volbou vyberete ten aktivní; některé kategorie umožňují vybrat více položek (_„Vyberte všechny, které platí“_). Každý plugin nabízí dvě akce:

- **Otevřít plugin** – otevře vlastní obrazovku pluginu.
- **Nastavení** – otevře předvolby pluginu (nastavení mohou být seskupena do rozbalovacích sekcí).

![Kategorie s pluginy, každý s tlačítky „Otevřít plugin“ a „Nastavení“](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### Ikona mobilu – „synchronizováno z hlavního zařízení“

Malá **ikona mobilu (telefonu)** vedle kategorie nebo nastavení znamená, že tato položka je **synchronizovaná z hlavního zařízení** – její hodnota nebo výběr přichází do tohoto zařízení přes kanál NSClientV3 (Nightscout).

Na **klientovi** (**AAPSClient**) se tyto položky **udržují v souladu s masterem**. Ikona se zobrazuje jen na klientovi, proto ji nevidíte na snímku obrazovky výše, který byl pořízen v hlavní aplikaci **AAPS**. Na klientovi se obvykle objevuje u kategorií _Vyhlazování_, _Kalibrace_, _Detekce citlivosti_ a _APS_. Jak přesně se master a klienti udržují v souladu – a která nastavení můžete měnit na které straně – popisuje stránka [Ovládání master ↔ klient](#client-master-config-prefs).

Stejná ikona se zobrazuje také **uvnitř nastavení**, vedle jednotlivých předvoleb, které se synchronizují. V příkladu níže má ikonu _Doba absorpce_; nastavení bez ikony se nastavují zvlášť v každém zařízení:

![Nastavení pluginu – ikona mobilu označuje synchronizované předvolby](../images/v4/ClientMaster/preferences_synced_icon.png)

Položky **bez** ikony se nastavují **zvlášť v každém zařízení**. Nejdůležitějším příkladem je samotné připojení **NSClientV3 (Komunikace)** – **URL Nightscoutu** a **přístupový token** se nastavují v každém telefonu zvlášť, takže ikonu mobilu **nemají**.

---

(Config-Builder-tab-or-hamburger-menu)=
## Otevření obrazovky pluginu

Obrazovku každého pluginu otevřete jedním z těchto způsobů (karty a zaškrtávací políčko s okem z **AAPS** v3 už nejsou, viz [Co se změnilo v AAPS v4](#v4-changes)):

- **Configuration** → tap the plugin's line in the card of its category, or open the category with the swap button and tap **Open plugin**,
- panel **Spravovat** ve spodní navigaci, pro obrazovky, které používáte nejčastěji (Profil, Nastavení inzulínu, Pumpa, Automatizace, Potraviny...),
- tlačítko [Rychlého spuštění](../DailyLifeWithAaps/QuickLaunch.md), které si sami přidáte,
- **vyhledávací pole** na hlavní obrazovce.

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## Profil

Tento modul nelze vypnout, protože je základní součástí **AAPS**.

Základní informace o tom, co obsahuje váš **profil**, najdete na stránce [Váš profil AAPS](../SettingUpAaps/YourAapsProfile.md).

(insulin)=
(Config-Builder-insulin)=
## Inzulín

![Nastavení inzulínu](../images/manage/insulin_settings.png)

V **AAPS** 4 už inzulín není plugin, který se vybírá v **Konfiguraci**. Inzulín, který používáte, nastavíte ve **Spravovat → Nastavení inzulínu**.

Editor inzulínu umožňuje:

- dejte inzulínu **Přezdívku inzulínu**, abyste ho snadno poznali,
- nastavte **Vrchol** (čas do maximální aktivity inzulínu, v minutách) a **DIA** (doba působnosti inzulínu, v hodinách), buď zadáním hodnoty, nebo tlačítky **–** / **+**,
- klepněte na tlačítko předvolby **Načíst vrchol z** – **Novorapid** (75 min), **Fiasp** (55 min) nebo **Lyumjev** (45 min) – a jedním krokem vyplníte standardní čas vrcholu pro daný inzulín.

Povolené rozsahy jsou stejné pro jakýkoli inzulín:

- **DIA**: 5 až 9 hodin (5 až 10 hodin, pokud je typ pacienta nastaven na **Těhotná**). Jak zvolit hodnotu, popisuje část [Doba působnosti inzulínu (DIA) a vrchol](#Config-Builder-insulin-dia).
- **Vrchol**: 35 až 120 minut.

Křivky **IOB** (aktivní inzulín) a **Aktivita** dole v editoru se mění, když měníte hodnoty, takže hned vidíte, jak vaše nastavení ovlivňuje působení inzulínu.

Více informací o profilu inzulínu, jak ho zobrazuje **AAPS**, najdete [zde](#AapsScreens-insulin-profile).

(Config-Builder-insulin-change-active)=
### Změna používaného inzulínu (DIA nebo vrchol)

Inzulín označený **AKTIVNÍ** je ten, který používá váš běžící profil. Jeho pole jsou zašedlá: nemůžete ho upravit ani smazat. Díky tomu název inzulínu zobrazený ve vašem běžícím profilu vždy odpovídá nastavení, které se skutečně používá.

Změna DIA nebo vrcholu, který používáte:

1. Otevřete **Spravovat → Nastavení inzulínu**. Pokud se obrazovka otevře jen pro čtení (**✏️ tužka** v horní liště), klepněte na tužku a odemkněte svá nastavení.
2. Klepněte na **+** (_Přidat nový inzulín_). **AAPS** vytvoří kopii inzulínu, který je na obrazovce.
3. Nastavte nový **Vrchol** a/nebo **DIA** a potom klepněte na ikonu uložení (vpravo nahoře).
4. Klepněte na **▶** (_Aktivovat inzulín_) a potvrďte. Nový inzulín bude **AKTIVNÍ**.

```{admonition} The name includes peak and DIA
:class: note
**AAPS** automaticky přidá k názvu inzulínu vrchol, DIA a koncentraci (například _Fiasp 55m 8h U100_), takže své konfigurace na první pohled rozlišíte.
```

Starý inzulín můžete smazat, jakmile už není aktivní.

### Předvolby „Načíst vrchol z“

V **AAPS** 4 není žádný seznam typů inzulínu, ze kterého byste vybírali. Každý inzulín používá stejnou exponenciální křivku aktivity; liší se jen jeho **Vrchol** a **DIA**. Předvolby **Načíst vrchol z** v editoru inzulínu jedním klepnutím vyplní doporučený vrchol pro nejběžnější inzulíny (malé ⓘ vedle **Načíst vrchol z** je vypíše i s hodnotami vrcholu). **Vrchol** a **DIA** můžete potom stále upravit.

Vrchol měňte mimo doporučenou hodnotu jen tehdy, když rozumíte, jaký to bude mít účinek. Pochopit křivky vám pomůže [graf křivky inzulínu](#AapsScreens-insulin-profile).

#### Novorapid

![Křivka inzulínu s vrcholem pro Novorapid](../images/Profile/ConfBuild_Insulin_RAO.png)

- doporučeno pro Humalog, Novolog a Novorapid (v **AAPS** v3 se jmenoval _Rapid-Acting Oref_)
- Vrchol = 75 minut po podání

#### Fiasp

![Křivka inzulínu s vrcholem pro Fiasp](../images/Profile/ConfBuild_Insulin_URO.png)

- doporučeno pro Fiasp (v **AAPS** v3 se jmenoval _Ultra-Rapid Oref_)
- Vrchol = 55 minut po podání

(Config-Builder-lyumjev)=
#### Lyumjev

![Křivka inzulínu s vrcholem pro Lyumjev](../images/Profile/ConfBuild_Insulin_L.png)

- doporučeno pro Lyumjev
- Vrchol = 45 minut po podání

#### Vlastní vrchol

- V **AAPS** 4 není samostatný typ inzulínu „Free-Peak Oref“: zadejte libovolný **Vrchol** (35 až 120 minut) přímo v [editoru inzulínu](#Config-Builder-insulin), bez použití předvolby.
- Vlastní vrchol se hodí, pokud používáte inzulín, který není v seznamu, nebo směs různých inzulínů.

(Config-Builder-insulin-dia)=
### Doba působnosti inzulínu (DIA) a vrchol

```{warning}
Ve smyčce snížení DIA nebo vrcholu vždy zvýší podaný inzulín. DIA funguje v AAPS jinak než v komerčních systémech AID a neuvážené změny těchto nastavení mohou změnit dávkování inzulínu mnohem víc nebo méně, než čekáte.
```

AAPS popisuje průběh působení inzulínu matematickým vzorcem, který se nastavuje pomocí **DIA** a úzce souvisejícího nastavení **vrcholu**. DIA je teoretická doba, než IOB klesne na nulu, a vrchol je okamžik, kdy je účinek inzulínu nejsilnější. Z toho vzniká křivka IOB a křivka aktivity, která je jednoduše **rychlostí** poklesu IOB.

Počítejte s tím, že když AAPS běží ve smyčce, je normální mít období [nulového dočasného bazálu („zero-temping“)](#Open-APS-features-super-micro-bolus-smb). Tento chybějící bazální inzulín se celý odečte od IOB, a proto IOB v praxi klesne na nulu o mnoho hodin dříve, než je nastavená DIA. [IOB z bolusů a IOB z bazálu](#aaps-screens-iob-cob-basal-sens) můžete zkontrolovat zvlášť na hlavní obrazovce.

Chcete-li nastavit DIA a vrchol, klepněte na hlavní obrazovce na **Spravovat** a potom na **Nastavení inzulínu**. AAPS zobrazuje aktivní konfiguraci inzulínu takto:

![Příklad nastavení inzulínu](../images/manage/insulin_profile.png)

V tomto příkladu je vrchol nastaven na 55 minut, DIA na 8 hodin a [koncentrace inzulínu](#Insulin-Concentration) je standardních 100 IU/ml.

Kvůli vlivu nulového dočasného bazálu popsanému výše a vzorci, který AAPS používá pro pokles IOB, si většina uživatelů nastavuje výrazně vyšší DIA než v komerčních systémech. Obecně mnoha lidem dobře funguje **DIA** 9 h. Až budete mít s AAPS více zkušeností a dobře vyladěný profil, můžete podle informací níže zkusit najít osobní nastavení DIA a vrcholu.

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

Protože bazální dávka v AAPS nepřímo ovlivňuje pokles IOB, příliš vysoké bazální dávky mohou zakrýt příliš vysokou DIA, a naopak. Je proto rozumné nejprve pečlivě vyladit bazální dávky a teprve potom upravovat DIA a vrchol. Počítejte také s tím, že nastavení DIA a vrcholu se navzájem ovlivňují: účinek DIA závisí na vrcholu, a naopak.

Tyto grafy ukazují přesný vliv DIA a vrcholu na křivky IOB v celém rozsahu povolených hodnot.

Úprava DIA:

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

Úprava vrcholu:

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

Nakonec srovnání, kdy se DIA a vrchol upravují současně. Obě hodnoty se mění ve stejném poměru, takže `49/35 ~ 7/5`. Nebo podobně `120/93 ~ 9/7`. Intervaly budou stejné bez ohledu na výchozí DIA nebo vrchol, pokud je poměrná změna u obou stejná.

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

Když se DIA a vrchol upravují tímto způsobem, posune se každý bod křivky o stejnou poměrnou hodnotu.

````

#### Další informace o nastavení DIA a vrcholu

- [Technické podrobnosti a historické pozadí od předchůdce AAPS, OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves).
- [Why we are regularly wrong in the duration of insulin action (DIA) times we use, and why it matters…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/) (Proč se pravidelně mýlíme v délce působení inzulínu (DIA) a proč na tom záleží) na webu Diabettech.
- [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/) (Exponenciální křivky inzulínu + Fiasp) na webu See My CGM (archiv).
- [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/) (Upravený model Humalogu v uzavřené smyčce) a další články na webu Bionic Wookie, které doporučují DIA 9 h pro Lyumjev, Fiasp, NovoRapid a Humalog.

(Config-Builder-bg-source)=
## Zdroj glykémie
Vyberte zdroj glykémie, který používáte. Další informace o nastavení najdete na stránce [Kompatibilní CGM](../Getting-Started/CompatiblesCgms.md).

![Konfigurace > Zdroj glykémie](../images/v4/Configuration/configuration_bg_source.png)

Další zdroje uvidíte, když posunete obrazovku dolů:

![Konfigurace > Zdroj glykémie, pokračování](../images/v4/Configuration/configuration_bg_source_2.png)

![Konfigurace > Zdroj glykémie, konec seznamu](../images/v4/Configuration/configuration_bg_source_3.png)

- [xDrip+ glykémie](../CompatibleCgms/xDrip.md) – také pro kompatibilní aplikace, jako je [Juggluco](../CompatibleCgms/Juggluco.md)
- [Glykémie z NS](../CompatibleCgms/CgmNightscoutUpload.md) – jen pokud víte, co děláte, viz [Zdroj glykémie](../Getting-Started/CompatiblesCgms.md).
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp – podporovány jsou jen verze 4.15.57 a novější
- [BYODA (Build Your Own Dexcom App)](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).
- Aplikace pro CGM MicroTech – pro CGM Aidex / LinX
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato (MiaoMiao) – aplikace Tomato pro zařízení MiaoMiao
- [Glunovo](https://infinovo.com/) – aplikace Glunovo pro systém CGM Glunovo
- Intelligo – aplikace Intelligo
- Syai/Ottai – pro aplikace Syai a Ottai (viz [Syai Tag](../CompatibleCgms/SyaiTagX1.md) a [Ottai](../CompatibleCgms/OttaiM8.md))
- Aplikace SI – upravená aplikace SI nebo aplikace Sibionics pro CGM Sibionics
- Aplikace Sino – upravená aplikace pro CGM Sinocare
- Čtečka oznámení – čte hodnoty glukózy z oznámení, která zobrazují oficiální aplikace CGM (Dexcom, Medtronic, Eversense atd.)
- Instara – aplikace Instara
- Náhodná glykémie – vytváří náhodná data glykémie pro testování. Lze ji zapnout jen ve vývojářském (engineering) sestavení s **Virtuální pumpou**, takže v běžné instalaci **AAPS** ji použít nelze.

## Vyhlazování

![Konfigurace > Vyhlazování](../images/v4/Configuration/configuration_smoothing.png)

Viz [Vyhlazování dat glykémie](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Kalibrace

Vyberte, jak má **AAPS** zacházet s hodnotami, které dostává z vašeho senzoru:

- **Žádná kalibrace**: hodnoty senzoru se použijí tak, jak jsou. Tuto volbu použijte, pokud je senzor už kalibrovaný z výroby a přesný. Toto je výchozí nastavení.
- **Lineární kalibrace**: **AAPS** opraví hodnoty senzoru pomocí sklonu a posunu, které vypočítá z vašich zadaných hodnot z glukometru.

Jak používat možnost **Lineární kalibrace**:

1. V kategorii **Kalibrace** vyberte **Lineární kalibrace**.
2. Když zavedete nový senzor, zaznamenejte výměnu senzoru: použijte **Zaznamenat výměnu senzoru** na obrazovce kalibrace, nebo zadejte zavedení senzoru CGM v Péči. Tím **AAPS** ví, kdy relace senzoru začala. Pokud **AAPS** zjistí, že v hodnotách chybí víc než 30 minut, může vás požádat, abyste označili výměnu senzoru; tato výzva se zobrazí jen na hlavním zařízení, ne na klientovi.
3. Otevřete plugin a klepněte na **Přidat kalibraci**. Zadejte hodnotu z glukometru. **AAPS** k ní přiřadí hodnotu senzoru z posledních 10 minut a vytvoří z nich dvojici.

Kalibrace se přijme, jen když:

- je zaznamenaná výměna senzoru a od ní uplynuly alespoň **2 hodiny** (zahřívání),
- vaše glykémie je stabilní. Pokud se mění příliš rychle, dialog vám to oznámí a ukáže limit,
- existuje hodnota z CGM z posledních 10 minut,
- platí pro tento okamžik. Starší hodnoty z glukometru zadat nelze.

Jak korekce funguje:

- **AAPS** proloží dvojicemi aktuálního senzoru přímku: `opravená hodnota = sklon × hodnota senzoru + posun`.
- Novější dvojice mají větší váhu než starší: dvojice stará 2 dny má váhu asi 37 %, dvojice stará 4 dny asi 14 %. Přímka proto sleduje posun (drift) vašeho senzoru.
- Jsou potřeba alespoň **2 dvojice**.
- Pokud jsou dvojice blízko u sebe (rozdíl menší než 54 mg/dl / 3 mmol/l), hodnoty se jen posunou (posun, bez sklonu).
- Sklon se drží mezi 0,55 a 1,6. Sklon mimo tento rozsah se omezí na nejbližší povolenou hodnotu.
- Bezpečnostní limit: pokud by korekce při 100 mg/dl (5,5 mmol/l) byla větší než ±30 mg/dl (1,7 mmol/l), korekce se nepoužije. Tím jste chráněni před chybně zadanou hodnotou.

Co se změní:

- Opravená hodnota se používá všude: glykémie na hlavní obrazovce, graf i smyčka. Samotné hodnoty ze senzoru se nemění. Korekce se použije navíc, a to i na dřívější hodnoty aktuálního senzoru.
- Nová výměna senzoru začíná od nuly. Dvojice z dřívějších senzorů se už nepočítají.
- V grafu se kalibrace zobrazuje jako značka na hodnotě z glukometru.
- Kalibrace se synchronizují přes Nightscout, takže vaši klienti zobrazují stejné opravené hodnoty.

Kontrola a odebrání záznamů:

- **Otevřít plugin** ukáže stav (například _Sklon 0,85, korekce střední hodnoty -0,4_), graf vašich dvojic s přímkou a seznam záznamů.
- Pokud je záznam chybný (například jste měli na prstu cukr), klepněte na ikonu koše vedle něj. Přímka se hned přepočítá.

```{admonition} Using xDrip+ as BG source?
:class: note
xDrip+ má vlastní kalibraci. Kalibrujte jen na jednom místě, aby se hodnoty senzoru neopravovaly dvakrát.
```

```{admonition} Calibrate with care
:class: warning
Chybná hodnota z glukometru vede k chybným hodnotám glykémie, a tím k chybnému dávkování inzulínu. Před měřením si umyjte ruce a nekalibrujte, když se glykémie rychle mění.
```

![Konfigurace > Kalibrace](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## Pumpa
Vyberte pumpu, kterou používáte. Další informace o nastavení najdete na stránce [Kompatibilní pumpy](../Getting-Started/CompatiblePumps.md).

![Konfigurace > Pumpa](../images/v4/Configuration/configuration_pump_list_1.png)

Všechny ovladače pump uvidíte, když posunete obrazovku dolů:

![Konfigurace > Pumpa, pokračování](../images/v4/Configuration/configuration_pump_list_2.png)

![Konfigurace > Pumpa, pokračování](../images/v4/Configuration/configuration_pump_list_3.png)

![Konfigurace > Pumpa, konec seznamu](../images/v4/Configuration/configuration_pump_list_4.png)

Když vyberete jinou pumpu, **AAPS** vás požádá o potvrzení změny:

![Potvrzení přepnutí pluginu](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- Dana R Korean (pro domácí korejskou pumpu DanaR)
- Dana Rv2 (DanaR s neoficiálním upgradem firmwaru)
- [Dana-i/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod pro [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)
- Dash pro [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [Carelevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- Virtuální pumpa: otevřená smyčka – **AAPS** pouze navrhuje
  - při prvních krocích s **AAPS**, během prvních [cílů](../SettingUpAaps/CompletingTheObjectives.md)
  - pro pumpu, která zatím nemá žádný ovladač

(config-builder-wrong-pump-data)=
### Zpráva: „Data přicházejí z jiné pumpy“

**AAPS** si pamatuje pumpu, ke které je připojený (typ pumpy a sériové číslo). Pokud dostane data z jiné pumpy, například když byla vaše pumpa vyměněna za novou stejného modelu, zobrazí tuto zprávu a data z této pumpy ignoruje:

![Data přicházejí z jiné pumpy](../images/Screen_DifferentPump.png)

Chcete-li používat novou pumpu, změňte ovladač pumpy: vyberte **Virtuální pumpa**, potvrďte a potom znovu vyberte svou pumpu. **AAPS** si pak zaregistruje pumpu, ke které je připojený teď.

(Config-Builder-sensitivity-detection)=

## Detekce citlivosti

![Konfigurace > Detekce citlivosti](../images/v4/Configuration/configuration_sensitivity_detection.png)

Vyberte typ detekce citlivosti. Podrobnosti o jednotlivých variantách si [přečtěte zde](../DailyLifeWithAaps/SensitivityDetectionAndCob.md). Průběžně analyzuje historická data a provede úpravy, pokud zjistí, že na inzulín reagujete citlivěji (nebo naopak odolněji) než obvykle. Podrobnosti o tom, jak se počítá samotný poměr citlivosti, najdete v části [Klíčové funkce AAPS > Autosens](#Open-APS-features-autosens).

Svou citlivost můžete sledovat na hlavní obrazovce v [doplňkovém grafu](#AapsScreens-section-g-additional-graphs): vyberte SENZ% a sledujte bílou křivku. Pozor: aby Detekce citlivosti/[Autosens](#Open-APS-features-autosens) mohla automaticky upravovat množství podaného inzulínu, musíte být v [Cíli 8](#objectives-objective8). Před dosažením tohoto cíle se procento Autosens / čára ve vašem grafu zobrazuje pouze pro informaci.

### Nastavení absorpce sacharidů
**AAPS** has two settings for the minimum carb impact, each with its own default: **SMB min 5m carbs impact** (default 8) is used with **Sensitivity Oref1**, and **AMA min 5m carbs impact** (default 3) with the other sensitivity plugins. You do not need to change anything by hand when you change the sensitivity plugin or the algorithm. See [min_5m_carbimpact](#Preferences-min_5m_carbimpact). Hodnota se používá jen při výpadcích hodnot z **CGM** nebo když fyzická aktivita „spotřebuje“ celý vzestup glykémie, podle kterého by jinak **AAPS** odečítal COB. V době, kdy nelze [vstřebávání sacharidů](../DailyLifeWithAaps/CobCalculation.md) dynamicky určit podle reakce vaší glykémie, použije pro vaše sacharidy výchozí rychlost vstřebávání. V podstatě jde o bezpečnostní pojistku.

(Config-Builder-aps)=
## APS

![Konfigurace > APS](../images/v4/Configuration/configuration_aps.png)

Vyberte požadovaný algoritmus APS pro úpravy léčby. Aktuální podrobnosti zvoleného algoritmu zobrazíte přes **Otevřít plugin**.
- OpenAPS AMA
  - Advanced Meal Assist: starší algoritmus, který se už nedoporučuje.
  - Zjednodušeně: výhoda je v tom, že když si dáte bolus na jídlo, systém může rychleji zvýšit dočasný bazál, POKUD spolehlivě zadáváte sacharidy.
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - Super Micro Bolus: nejnovější algoritmus doporučený pro všechny uživatele.
  - Na rozdíl od AMA SMB k řízení glykémie nepoužívá dočasné bazály, ale hlavně malé **super mikro bolusy**.
  - Poznámka: Tento algoritmus doporučujeme používat od začátku, i když vám SMB nebudou skutečně podávány dříve než v [Cíli 9](#objectives-objective9).
- [Auto ISF](#Open-APS-features-auto-isf)
  - Experimentální algoritmus pro pokročilé uživatele. Zobrazí se v seznamu až po splnění cílů.

If switching from AMA to SMB algorithm, you do not need to change _min_5m_carbimpact_ by hand: the SMB setting is a separate one, with its own default of **8**. You find it in [Settings → Absorption settings](#Preferences-min_5m_carbimpact).

## Smyčka

Tento modul nelze vypnout, protože je základní součástí **AAPS**.

![Konfigurace > Smyčka](../images/v4/Configuration/configuration_loop.png)

## Omezení

![Konfigurace > Omezení](../images/v4/Configuration/configuration_constraints.png)

### Cíle

**AAPS** má výukový program (řadu cílů), který musíte plnit krok za krokem. Ten by vás měl bezpečně provést nastavením systému uzavřené smyčky.

Více informací najdete na stránce [Plnění cílů](../SettingUpAaps/CompletingTheObjectives.md).

## Komunikace

V této kategorii (v **AAPS** v3 se jmenovala **Synchronizace**) volíte, zda a kam má **AAPS** posílat vaše data.

![Konfigurace > Komunikace](../images/v4/Configuration/configuration_communication.png)

Zbytek seznamu uvidíte, když posunete obrazovku dolů:

![Konfigurace > Komunikace, pokračování](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

Lze použít jako [reportovací server](../SettingUpAaps/SettingUpTheReportingServer.md) a/nebo pro [vzdálený dohled](../RemoteFeatures/RemoteMonitoring.md) a [vzdálené ovládání](../RemoteFeatures/RemoteControl.md).

Jak nastavit synchronizaci NSClientV3, popisuje část [Synchronizace s reportovacím serverem](#SetupWizard-synchronization-with-the-reporting-server-and-more).

### Tidepool

Lze použít jako [reportovací server](../SettingUpAaps/SettingUpTheReportingServer.md).

Viz [Tidepool](../SettingUpAaps/Tidepool.md).

### xDrip

Slouží k **posílání** dat, jako jsou hodnoty glykémie a ošetření, do xDrip+ ve stejném telefonu. V jeho nastavení je také **Odesílat stav do xDrip+**: stavový řádek s IOB a COB, který zobrazuje xDrip+ a některé doprovodné aplikace pro hodinky.

### Open Humans

Viz [Open Humans](../SupportingAaps/OpenHumans.md).

(Config-Builder-wear)=
### Wear
Sledování a ovládání **AAPS** z hodinek s Wear OS. Nastavení hodinek popisuje stránka [Chytré hodinky s Wear OS](../WearOS/WearOsSmartwatch.md). Po zapnutí pluginu zvolte jeho možnosti v [Nastavení > Wear](#preferences-wear). Používání hodinek popisuje stránka [Ovládání AAPS pomocí chytrých hodinek s Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

(external-companion-apps)=
### Externí aplikace

Vysílá stavová data **AAPS** v telefonu, aby je mohly zobrazit jiné aplikace v něm nainstalované – například doprovodné aplikace pro hodinky nebo widgety. Vysílání obsahuje glykémii a trend, IOB, COB, bazál a dočasný bazál, název profilu, stav smyčky, baterii telefonu a pumpy, stav zásobníku a průběh bolusu. Zapněte ho jen tehdy, když tato data požaduje doprovodná aplikace, kterou používáte.

Aplikace, o kterých víme, že toto vysílání čtou, jsou [WatchDrip+](https://bigdigital.home.blog/) (hodinky Xiaomi a Amazfit), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (komplikace a widgety pro Wear OS a Android Auto přes GlucoDataAuto) a aplikace G-Watch. Jejich nastavení popisuje stránka [Chytré hodinky a AAPS](#watches-external-companion-apps). Některé z nich také používají **Odesílat stav do xDrip+** z pluginu **xDrip** výše pro stavový řádek s IOB a COB.

V dřívějších verzích se tento plugin jmenoval **Samsung Tizen**, podle [aplikace G-Watch pro hodinky Samsung Tizen](#Watchfaces-tizen), pro kterou byl původně vytvořen.

### Garmin

Připojení k zařízení Garmin (Fenix, Edge...)
## Ošetření
Otevřete **nabídku** (☰) a vyberte [Historie ošetření](#aaps-screens-treatments), kde uvidíte zaznamenaná ošetření. Pokud chcete záznam upravit nebo smazat (např. jste snědli méně sacharidů, než jste čekali), zvolte „Odebrat“ a zadejte novou hodnotu (v případě potřeby změňte čas) přes **Ošetření → Sacharidy** ve spodní navigaci (viz [Sacharidy](#screens-bolus-carbs)).

## Obecné

V **AAPS** 4 je v kategorii **Obecné** v **Konfiguraci** jen **Autotune**. Ostatní funkce popsané níže jsou vždy dostupné a už je zde není nutné zapínat; každý odstavec uvádí, kde je najdete.

![Konfigurace > Obecné](../images/v4/Configuration/configuration_general.png)

### Přehled

[Hlavní obrazovka](#AapsScreens-the-homescreen) **AAPS** už není plugin a nemá v **Konfiguraci** vlastní nastavení. Možnosti, které tu dříve byly, jsou v **Nastavení** (ikona ozubeného kola): [Zobrazit poznámky v dialogových oknech](#Preferences-show-notes-field-in-treatments-dialogs), [Stavové indikátory](#Preferences-status-lights) a [Procento bolusu](#Preferences-deliver-this-part-of-bolus-wizard-result), které používá bolusová kalkulačka. Možnost superbolusu z **AAPS** 3.x [není v **AAPS** 4 k dispozici jako nastavení](#Preferences-advanced-settings-overview).

(Config-Builder-actions)=
### Akce

Karta Akce z **AAPS** 3.x už neexistuje. Její tlačítka jsou nyní v panelu **Spravovat** – viz [Kam zmizela karta Akce?](#screens-action-tab).

### Automatizace

**Spravovat → Automatizace** vám umožní spravovat vaše [automatizace](../DailyLifeWithAaps/Automations.md), a to od [Cíle 10](#objectives-objective10).

(Config-Builder-sms-communicator)=
### SMS komunikátor
Umožňuje pečovatelům na dálku ovládat některé funkce **AAPS** přes SMS. Další informace o nastavení najdete na stránce [SMS příkazy](../RemoteFeatures/SMSCommands.md).

### Jídlo
**Spravovat → Potraviny** zobrazí předvolby potravin definované v databázi potravin Nightscoutu. Další informace o nastavení najdete v [Nightscout Readme](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods).

Poznámka: Záznamy nelze použít v kalkulačce **AAPS**. (Pouze k zobrazení)

(Config-Builder-autotune)=
### Autotune

Autotune můžete zapnout, viz [zde](../AdvancedOptions/Autotune.md).

### Údržba

Otevřete **nabídku** (☰) a vyberte **Údržba**, kde můžete exportovat / importovat nastavení a spravovat soubory záznamů.

![Obrazovka Údržba, soubory záznamů](../images/screens/maintenance.png)

![Obrazovka Údržba, správa souborů](../images/screens/maintenance_2.png)

![Obrazovka Údržba, správa databáze](../images/screens/maintenance_3.png)

### Konfigurace

Nyní se jmenuje **Konfigurace**: tato stránka.