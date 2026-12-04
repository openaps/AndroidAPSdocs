# Vítejte v dokumentaci AAPS

![obrázek](./images/basic-outline-of-AAPS.png)

```{admonition} Latest Release
:class: note

30 November 2026: Version 4.0.1 is out. V [poznámkách k vydání](#latestrelease) zjistíte, co je nového. Pro aktualizaci postupujte podle [návodu k aktualizaci](./Maintenance/UpdateToNewVersion.md).

```

Android APS (**AAPS**) je open source aplikace pro lidi s diabetem léčeným inzulínem. Je to systém umělé slinivky (APS), který běží na chytrých telefonech s Androidem. **AAPS** používá softwarový algoritmus OpenAPS a snaží se dělat to, co skutečná slinivka: udržovat glykémii ve zdravých mezích pomocí automatického dávkování inzulínu. Pro používání **AAPS** potřebujete **tři** kompatibilní zařízení: **(1)** telefon s Androidem, **(2)** systém kontinuální monitorace glukózy (CGM) a **(3)** inzulínovou pumpu schválenou FDA/CE. Můžete přidat také **(4)** cloudové služby pro vzdálené ovládání **AAPS**, sdílení dat a jejich ukládání na reportovací server a **(5)** chytré hodinky.

Tato dokumentace vysvětluje, jak **AAPS** nastavit a používat. V dokumentaci **AAPS** se můžete pohybovat pomocí nabídky vlevo (a praktického **vyhledávání v dokumentaci**), nebo pomocí [obsahu](#index-aaps-documentation-index) na konci této stránky.

## Přehled dokumentace AAPS (dále jen „dokumentace“)

Část **1) Začínáme**: stránka [Úvod do APS a AAPS](Getting-Started/Introduction.md) vysvětluje obecný princip a k čemu slouží systém umělé slinivky (APS). Popisuje obecné základy smyčky, proč vznikl **AAPS**, porovnává **AAPS** s jinými systémy a zabývá se bezpečností. Radí, jak o **AAPS** mluvit s lékařským týmem, vysvětluje, proč si aplikaci **AAPS** musíte sestavit sami a nemůžete ji jen stáhnout, a dává přehled o typickém propojení systému **AAPS**. Zabývá se také dostupností a tím, komu **AAPS** pravděpodobně pomůže.

[Příprava na začátek s AAPS](./Getting-Started/PreparingForAaps.md) podrobněji popisuje bezpečnostní hlediska a telefony, CGM (systémy kontinuální monitorace glukózy) a inzulínové pumpy, které jsou s **AAPS** kompatibilní. Dává přehled o postupu, kterým projdete, a uvádí přibližný časový plán, za jak dlouho získáte plnou funkčnost **AAPS**. Tato část vás technicky připraví, abyste svůj systém **AAPS** sestavili co nejrychleji a nejefektivněji. Podsekce [Kompatibilní CGM](./Getting-Started/CompatiblesCgms.md) vysvětluje, jak optimalizovat nastavení CGM a které možnosti vyhlazování jsou nejlepší.

Teď, když dobře rozumíte celému postupu, můžete začít sestavovat svou smyčku **AAPS**.

Část **2) Sestavení aplikace** vysvětluje, proč si aplikaci **AAPS** musíte sestavit sami a nemůžete ji jen stáhnout. Krok za krokem vás provede [sestavením](./SettingUpAaps/BuildingAaps.md) (v prohlížeči, v Android Studiu nebo z příkazové řádky) a pak přenosem a instalací do telefonu. Začíná volitelným krokem: založením [samostatného účtu Google](./UsefulLinks/DedicatedGoogleAccountForAaps.md) pro vaše sestavení a zálohy. Vysvětluje také [ověřování vývojářů Androidu](#android-developer-verification). Je to změna, kterou Google zavádí od září 2026 a která ovlivňuje instalaci vlastnoručně sestavených aplikací.

Část **3) Nastavení reportovacího serveru** popisuje výběr a [nastavení reportovacího serveru](./SettingUpAaps/SettingUpTheReportingServer.md) (Nightscout nebo Tidepool), abyste mohli svá data prohlížet a sdílet.

Část **4) [Konfigurace AAPS](./SettingUpAaps/SetupWizard.md)** popisuje nastavení aplikace **AAPS** pomocí průvodce nastavením, propojení s aplikací CGM a se skutečnou nebo virtuální inzulínovou pumpou a také propojení **AAPS** s reportovacím serverem. Pak se seznámíte se vším, co **AAPS** umí, a to bezpečně, v přiměřeném tempu a krok za krokem. Díky tomu vy (nebo vaše dítě) dobře poznáte všechny úrovně a nastavení v nabídkách a budete s nimi jistě pracovat, než přejdete do další fáze. Té se obvykle říká další „cíl“. Takto postupujete dál, dokud nemáte dost zkušeností, abyste mohli začít používat pokročilejší možnosti aplikace. Tyto cíle jsou navrženy tak, aby postupně odemykaly další možnosti **AAPS** a převedly vás z otevřené smyčky na uzavřenou smyčku.

Část **5) [Každodenní život s AAPS](./DailyLifeWithAaps/AapsScreens.md)** popisuje klíčové funkce **AAPS**, které vám pomohou **AAPS** používat (a přizpůsobit si ho). Patří sem pochopení obrazovek, aktivních sacharidů (COB), citlivosti, dynamické ISF, přepínání profilů, dočasných cílů, rozložených sacharidů (eSacharidů), automatizací a [kontroly dat](./Maintenance/Reviewing.md) v prohlížeči historie a ve statistikách. Popisuje také častá témata, například jak zvládat různé typy jídel, výměnu kanyly a senzoru, aktualizace telefonu, přechod na letní čas, [cestování s AAPS](DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) a sport. Časté otázky a odpovědi najdete v části o řešení problémů.

Část **6) [Vzdálené funkce AAPS](./RemoteFeatures/RemoteControl.md)** ukazuje jednu z velkých předností **AAPS**. Existuje mnoho možností, jak na dálku posílat příkazy do **AAPS** nebo jen sledovat jeho data. To je užitečné jak pro pečovatele, kteří chtějí používat **AAPS** u nezletilých, tak pro dospělé s diabetem, kteří chtějí sledovat svou glykémii (a další údaje) pohodlněji než jen v telefonu (na hodinkách, v autě _atd._), nebo chtějí, aby data sledovali i jejich blízcí. Tato část také radí, jak používat Android Auto, abyste viděli glykémii v autě.

Část **7) [Chytré hodinky s Wear OS](./WearOS/BuildingAapsWearOS.md)** obsahuje informace a postupy pro používání chytrých hodinek s Androidem **Wear OS** s ciferníky určenými pro **AAPS** nebo s vlastními ciferníky, buď jako dálkové ovládání telefonu, nebo jen jako displej.


Část **8) [Údržba AAPS](./Maintenance/ExportImportSettings.md)** popisuje, jak exportovat a zálohovat nastavení (to je velmi důležité pro případ, že telefon ztratíte nebo rozbijete), uvádí poznámky k nejnovější verzi, podrobně popisuje aktualizaci **AAPS** a vysvětluje, co se stane, když verze dosáhne konce podpory. Můžete počítat s jednou novou verzí a 2–3 povinnými aktualizacemi ročně. Tyto aktualizace musíte provádět jako u každého softwaru, protože se v nich opravují drobné chyby a **AAPS** se vylepšuje. Pro aktualizace existuje samostatná část řešení problémů s častými dotazy.

Část **9) [Pomoc a řešení problémů](GettingHelp/WhereCanIGetHelp.md)** vám ukáže nejlepší místa, kde najít obecnou pomoc s **AAPS**. Je to jediné místo, kam jít, když něco nefunguje: rozcestník [Řešení problémů](GettingHelp/GeneralTroubleshooting.md) shromažďuje podle témat řešení nejčastějších problémů a stránka [Nejčastější otázky uživatelů APS](UsefulLinks/FAQ.md) odpovídá na časté dotazy. To je velmi důležité, abyste se co nejrychleji spojili s ostatními, vyjasnili si otázky a vyřešili obvyklé potíže. Mnoho lidí už **AAPS** úspěšně používá, ale každý má někdy otázku, kterou sám nevyřeší. Díky velkému počtu uživatelů přicházejí odpovědi na otázky obvykle velmi rychle, většinou během několika hodin. Nebojte se požádat o pomoc, hloupé otázky neexistují! Doporučujeme uživatelům s jakoukoli úrovní zkušeností, aby se ptali tolikrát, kolikrát potřebují, aby mohli AAPS začít bezpečně používat. Tato část obsahuje obecné řešení problémů pro **AAPS** a **AAPSClient** (doprovodnou aplikaci pro sledování) a také vysvětluje, jak poslat data z **AAPS** (log soubory) vývojářům k prošetření, pokud si myslíte, že **AAPS** má technický problém, na který je třeba se podívat.

Část **10)** popisuje **[Pokročilé možnosti AAPS](./AdvancedOptions/FullClosedLoop.md)**, například jak přejít od používání **AAPS** jako hybridní uzavřené smyčky (bolusy na jídlo _atd._) k plně uzavřené smyčce (bez bolusů), jak [ladit profil](./GettingHelp/ProfileTuning.md) a používat Autotune. Podrobně popisuje také vývojový a inženýrský režim. Většina uživatelů si plně vystačí s hlavní („Master“) verzí **AAPS** a tyto možnosti nepotřebuje. Tato část je pro uživatele, kteří už mají dobrou kompenzaci a chtějí své nastavení dále zlepšit.

V části **11) [Jak podpořit AAPS](SupportingAaps/HowCanIHelp.md)** najdete informace o tom, jak můžete tento projekt podpořit. Můžete darovat peníze, vybavení nebo odborné znalosti. Můžete sami navrhovat a dělat změny v dokumentaci, pomoci s [překladem dokumentace](SupportingAaps/Translations.md) a poskytnout svá data přes projekt Open Humans.

Část **12) Zdroje** obsahuje archivní nebo doplňkovou dokumentaci, včetně podčásti pro [lékaře](UsefulLinks/ClinicianGuideToAaps.md), kteří se zajímají o open source technologii umělé slinivky, jako je **AAPS**, nebo pro pacienty, kteří chtějí tyto informace sdílet se svými lékaři. Tomuto tématu se věnuje i úvod. V této části najdete také další odkazy a zdroje o diabetu a smyčce. Obsahuje [Slovníček](./UsefulLinks/Glossary.md), seznam zkratek (neboli krátkých názvů) používaných v **AAPS**. Zde zjistíte například, co znamenají zkratky ISF nebo TT.


 ### Chcete začít s **AAPS**? Více o **AAPS** si přečtete v části [Úvod do APS a AAPS](Getting-Started/Introduction.md).

```{admonition} SAFETY NOTICE
:class: danger
Bezpečnost **AAPS** závisí na bezpečnostních funkcích vašeho hardwaru (telefon, pumpa, CGM). Používejte pouze plně funkční inzulínovou pumpu a CGM schválené FDA/CE. Nepoužívejte poškozené, upravené nebo vlastnoručně vyrobené inzulínové pumpy nebo přijímače CGM. Používejte pouze originální spotřební materiál (zavaděče, kanyly a zásobníky inzulínu) schválený výrobcem pro použití s vaší pumpou a CGM. Použití netestovaného nebo upraveného spotřebního materiálu může způsobit nepřesnosti a chyby v dávkování inzulínu, což pro uživatele znamená vážné riziko. 

Nepoužívejte **AAPS**, pokud užíváte SGLT-2 inhibitory (glifloziny), protože snižují glykémii. Zvyšujete riziko diabetické ketoacidózy (DKA) kvůli menšímu podávání inzulínu a riziko hypoglykémie kvůli snížené glykémii. 
```

```{admonition} Disclaimer
:class: note

- Všechny zde popsané informace a kód slouží pouze k informačním a vzdělávacím účelům. [Nightscout](https://nightscout.github.io/) a **AAPS** používáte na vlastní riziko. Informace ani kód nepoužívejte k lékařským rozhodnutím. Nightscout se nesnaží v současné době dodržovat zákon HIPAA. 
- Použití kódu z github.com je bez záruky nebo formální podpory jakéhokoliv druhu. Přečtěte licenci z této repozitoře pro další podrobnosti.
- Všechny názvy společností a produktů, ochranné známky, servisní známky, registrované ochranné známky a registrované servisní známky jsou vlastnictvím jejich příslušných držitelů. Jejich použití je pro informační účely a neznamená žádné spojení.

**AAPS** nemá žádné spojení s těmito firmami a není jimi podporován: [SOOIL](http://www.sooil.com/eng/), [Dexcom](https://www.dexcom.com/), [Accu-Chek, Roche Diabetes Care](https://www.accu-chek.com/), [Insulet](https://www.insulet.com/), [Medtronic](https://www.medtronic.com/), [Diaconn](https://www.diaconn.com/en/index.html), [EOFlow](http://www.eoflow.com/), [MicroTech Medical (Equil)](https://www.microtechmd.com/), [Medtrum](https://www.medtrum.com/), [Senseonics (Eversense)](https://www.senseonics.com/), [i-SENS (CareSens)](https://i-sens.com/), [POCTech](https://poctechcorp.com/en/), [Ottai](https://ottai.com/) ani [Syai](https://www.syai.com/).

```

(index-aaps-documentation-index)=

## Obsah dokumentace AAPS

### Using this documentation

```{toctree}
:titlesonly:

./NavigateDoc/ChangeLanguageVersion.md
./NavigateDoc/SearchDoc.md
./Maintenance/DocumentationUpdate.md
```

### 1) Getting started

```{toctree}
./Getting-Started/Introduction.md
./Getting-Started/PreparingForAaps.md
./Getting-Started/ComponentOverview.md
- <./Getting-Started/CompatiblePumps.md>
- <./Getting-Started/CompatiblesCgms.md>
- <./Getting-Started/Phones.md>
- <./Getting-Started/Watches.md>
```

### 2) Build the app

```{toctree}
./UsefulLinks/DedicatedGoogleAccountForAaps.md
./SettingUpAaps/BuildingAaps.md
- <./SettingUpAaps/BrowserBuild.md>
- <./SettingUpAaps/ComputerBuild.md>
- <./SettingUpAaps/CLIBuild.md>
./SettingUpAaps/TransferringAndInstallingAaps.md
```

### 3) Setting up the reporting server

```{toctree}
./SettingUpAaps/SettingUpTheReportingServer.md
- <./SettingUpAaps/Nightscout.md>
- <./SettingUpAaps/Tidepool.md>
```

### 4) Configure AAPS

```{toctree}
./SettingUpAaps/SetupWizard.md
./SettingUpAaps/YourAapsProfile.md
./SettingUpAaps/ChangeAapsConfiguration.md
- <./SettingUpAaps/ConfigBuilder.md>
- <./SettingUpAaps/Preferences.md>
./SettingUpAaps/CompletingTheObjectives.md
```

### 5) Daily Life with AAPS

```{toctree}
./DailyLifeWithAaps/AapsScreens.md
./DailyLifeWithAaps/KeyAapsFeatures.md
./DailyLifeWithAaps/CobCalculation.md
./DailyLifeWithAaps/SensitivityDetectionAndCob.md
./DailyLifeWithAaps/DynamicISF.md
./DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md
./DailyLifeWithAaps/TempTargets.md
./DailyLifeWithAaps/ExtendedCarbs.md
./DailyLifeWithAaps/QuickWizards.md
./DailyLifeWithAaps/Scenes.md
./DailyLifeWithAaps/Automations.md
./DailyLifeWithAaps/QuickLaunch.md
./DailyLifeWithAaps/Widgets.md
./DailyLifeWithAaps/Food.md
./DailyLifeWithAaps/GlobalSearch.md
./Maintenance/Reviewing.md
./DailyLifeWithAaps/AapsForChildren.md
./DailyLifeWithAaps/PumpsAndCannulas.md
./DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md
```

### 6) Remote AAPS features

```{toctree}
./RemoteFeatures/RemoteMonitoring.md
./RemoteFeatures/FollowingOnly.md
./RemoteFeatures/AndroidAuto.md
./RemoteFeatures/RemoteControl.md
./RemoteFeatures/AapsClient.md
./RemoteFeatures/ClientMasterControl.md
./RemoteFeatures/SMSCommands.md
```

### 7) Wear OS Smartwatches

```{toctree}
./WearOS/BuildingAapsWearOS.md
./WearOS/WearOsSmartwatch.md
./RemoteFeatures/RemoteControlWearOS.md
./ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md
./ExchangeSiteCustomWatchfaces/index.md
```

### 8) Maintenance of AAPS

```{toctree}
./Maintenance/ExportImportSettings.md
./Maintenance/ReleaseNotes.md
./Maintenance/V4Changes.md
./Maintenance/UpdateToNewVersion.md
- <./Maintenance/UpdateBrowserBuild.md>
- <./Maintenance/UpdateComputerBuild.md>
./Maintenance/EndOfLife.md
```

### 9) Help & Troubleshooting

```{toctree}
./GettingHelp/WhereCanIGetHelp.md
./GettingHelp/GeneralTroubleshooting.md
- <./GettingHelp/BluetoothTroubleshooting.md>
- <./GettingHelp/TroubleshootingNsClient.md>
- <./GettingHelp/TroubleshootingAndroidStudio.md>
- <./GettingHelp/BrowserBuildTroubleshooting.md>
- <./GettingHelp/ReinstallAaps.md>
- <./GettingHelp/AccessingLogFiles.md>
./UsefulLinks/FAQ.md
```

### 10) Advanced AAPS options

```{toctree}
./AdvancedOptions/FullClosedLoop.md
./GettingHelp/ProfileTuning.md
./AdvancedOptions/Autotune.md
./AdvancedOptions/InsulinConcentration.md
./AdvancedOptions/DevBranch.md
./AdvancedOptions/BrowserBuildCherryPick.md
```

### 11) How to support AAPS

```{toctree}
./SupportingAaps/HowCanIHelp.md
./SupportingAaps/HowToEditTheDocs.md
./SupportingAaps/Translations.md
./SupportingAaps/StateOfTranslations.md
./SupportingAaps/OpenHumans.md
```

### 12) Resources

```{toctree}
./UsefulLinks/Glossary.md
./UsefulLinks/BackgroundReading.md
./UsefulLinks/ClinicianGuideToAaps.md
```
