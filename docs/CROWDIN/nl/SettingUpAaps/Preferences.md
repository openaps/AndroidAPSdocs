# Instellingen

In **AAPS** v4 vind je de voorkeuren op het scherm **Instellingen**. Er zijn drie manieren om ze te openen — zie [Wijzigingen maken in de configuratie van AAPS](../SettingUpAaps/ChangeAapsConfiguration.md) voor de details:

1. Tik op het pictogram **Instellingen** (tandwiel) rechtsboven in het hoofdscherm: alle instellingen, verdeeld over secties die je kunt openklappen.
2. Tik in **Configuratie** op "**Instellingen**" onder een actieve plugin: alleen de instellingen van die plugin.
3. Gebruik de **zoekbalk** bovenaan het hoofdscherm: begin gewoon een deel van de tekst te typen die je zoekt. Zo vind je losse instellingen (ook instellingen die niet zichtbaar zijn op het scherm Instellingen), dialogen en documentatie.

![Zoekresultaten voor "target"](../images/preferences/settings_search.png)

- Je opent en sluit **secties** door erop te tikken. Welke secties je ziet, hangt af van de plugins die je hebt ingeschakeld en van de [Eenvoudige modus](#preferences-simple-mode).

![Het scherm Instellingen met secties die je kunt openklappen](../images/v4/Configuration/settings_overview.png)

```{contents}
:backlinks: entry
:depth: 2
```

(Preferences-general)=
## Algemeen

![Instellingen > Algemeen](../images/preferences/settings_general.png)

**Eenheid**

- Stel de eenheid in op mmol/l of mg/dl, zoals jij dat wilt.

**Taal**

- Standaard volgt **AAPS** de taal van de telefoon (aanbevolen).

- Wil je **AAPS** in een andere taal dan de telefoon, kies die dan hier. Op Android 13 en nieuwer registreert **AAPS** deze taal in Android als eigen app-taal. Daardoor volgen alle schermen, het hoofdscherm, de widgets en de manier waarop getallen worden geschreven deze taal.
- De instelling heet altijd **Language** (Taal), en elke taal staat in de lijst in haar eigen naam (bijvoorbeeld *Deutsch*, *Français* of *Polski*). Zo kun je je taal altijd terugvinden, ook als **AAPS** op een taal staat die je niet kunt lezen.

- Als je de taal verandert, worden de teksten van **AAPS** meteen in de nieuwe taal getoond. Zie je nog teksten in de oude taal? Start **AAPS** dan opnieuw.
- Op Android 12 wordt deze instelling niet getoond: **AAPS** gebruikt altijd de taal van de telefoon.
- Instelling verborgen in [eenvoudige modus](#preferences-simple-mode).

(preferences-simple-mode)=

**Eenvoudige modus**

De **eenvoudige modus** staat standaard aan als je **AAPS** voor het eerst installeert. In de **eenvoudige modus** is een groot deel van de instellingen verborgen en worden instellingen vervangen door vooraf ingestelde waarden. Zet de eenvoudige modus uit zodra je de gebruikersinterface en de instellingen van **AAPS** goed kent.

Zolang de Eenvoudige modus iets verbergt in een lijst met instellingen, zegt een banner bovenaan de lijst "*De eenvoudige modus is ingeschakeld. Hierdoor zijn sommige instellingen verborgen.*". Tik op de banner om naar de schakelaar in **Algemeen** te gaan.

**Insuline concentratie ondersteuning**

- Zet ondersteuning aan voor andere insulineconcentraties (U50, U200, ...). Zet dit alleen aan als je echt een andere concentratie dan U100 gebruikt, en lees de waarschuwingen goed.
- Instelling verborgen in [eenvoudige modus](#preferences-simple-mode).

**Scherm aan houden**

- Zorgt dat Android het scherm altijd aan houdt. Dit is handig voor presentaties enz. Maar het kost veel batterijstroom. Daarom wordt aangeraden om de smartphone aan een oplaadkabel te koppelen.

**Naam van dit exemplaar**

- De naam van de persoon die deze telefoon gebruikt. Hiermee is deze **AAPS** te herkennen in rapporten en bij synchronisatie, bijvoorbeeld als twee kinderen met diabetes type 1 in je gezin **AAPS** gebruiken.
- Wordt gebruikt in de namen van geëxporteerde instellingenbestanden.
- Wordt getoond op de [Dual Watchface](../WearOS/WearOsSmartwatch.md).

(Preferences-skin)=
### Skin

De keuze van de skin uit **AAPS** 3.x (Original, Low resolution, Large display...) bestaat niet meer in **AAPS** 4. De nieuwe interface past zich automatisch aan je scherm aan, en het kleurenschema kun je veranderen in [Weergave](#preferences-appearance).

(preferences-appearance)=
## Weergave

![Instellingen > Weergave](../images/preferences/settings_appearance.png)

(Preferences-range-for-visualization)=
### Bereik voor visualisatie

Kies de hoge en lage grens voor de BG-grafiek op het hoofdscherm van **AAPS** en op de smartwatch. Het is alleen voor de weergave, niet het streefbereik voor je BG. Voorbeeld: 70 - 180 mg/dl of 3,9 - 10 mmol/l

(Preferences-show-notes-field-in-treatments-dialogs)=
### Notities weergeven in dialogen

Hiermee kun je korte notities toevoegen aan je behandelingen (bolus wizard, koolhydraten, insuline...)

Instelling verborgen in [eenvoudige modus](#preferences-simple-mode).

### Kleurenschema

Kies tussen het lichte thema, het donkere thema of de systeeminstelling van je telefoon.

(Preferences-protection)=
## Beveiliging

![Instellingen > Beveiliging](../images/preferences/settings_protection.png)

Welke beveiliging je ook kiest (aangepast wachtwoord, pincode of biometrisch), het venster accepteert ook je **hoofdwachtwoord**. Als je een aangepast wachtwoord of een pincode vergeet, voer dan het hoofdwachtwoord in.

Een aangepast wachtwoord of een pincode die je nooit hebt ingevoerd, telt als geen beveiliging: **AAPS** vraagt er dan niet om.

(Preferences-master-password)=
### Hoofdwachtwoord

Verplicht om [instellingen te kunnen exporteren](../Maintenance/ExportImportSettings.md), omdat die vanaf versie 2.7 versleuteld zijn.

Ben je je hoofdwachtwoord vergeten, zie dan [Hoe reset ik het hoofdwachtwoord?](#FAQ-reset-master-password)

**Biometrische beveiliging werkt misschien niet op OnePlus-telefoons. Dit is een bekend probleem van OnePlus op sommige telefoons.**

![Hoofdwachtwoord instellen](../images/preferences/master_password_dialog.png)

(Preferences-settings-protection)=
### Instellingen beveiliging

- Beveilig je instellingen met een wachtwoord of met de biometrische verificatie van je telefoon (bijv. als een [kind **AAPS** gebruikt](../RemoteFeatures/RemoteMonitoring.md)). Als je deze functie aanzet, moet je je elke keer verifiëren als je een scherm met instellingen wilt openen.

- De beheerschermen (**Profiel**, **Insuline instellingen**, **Tijdelijk streefdoel**, **QuickWizard**) openen dan als **alleen lezen**. Je kunt een item nog steeds activeren of gebruiken, maar toevoegen, bewerken, klonen en verwijderen zijn verborgen tot je je instellingen ontgrendelt. Zie [Instellingen beveiliging vergrendelt nu ook de beheerschermen](#v4changes-read-only-management).

- Gebruik een aangepast wachtwoord als je het hoofdwachtwoord alleen wilt gebruiken om [geëxporteerde instellingen](../Maintenance/ExportImportSettings.md) te beveiligen, en een ander wachtwoord om de instellingen te bewerken.

- Gebruik je een aangepast wachtwoord? Tik dan op de regel "Wachtwoord instellingen" om het wachtwoord in te stellen zoals [hierboven](#Preferences-master-password) beschreven.

### App beveiliging

Als de app beveiligd is, moet je het wachtwoord invoeren of de biometrische verificatie van je telefoon gebruiken om **AAPS** te openen. Dat moet opnieuw als je terugkomt na de [time-out van de beveiliging](#Preferences-password-and-pin-retention). Tot je dat doet, blijft het scherm afgedekt: je BG, IOB en grafieken zijn achter het venster niet te lezen.

Als je het venster annuleert of de verificatie mislukt, toont **AAPS** *Autorisatie mislukt* en sluit het zijn scherm. Op de achtergrond blijft het werken als het eerder met succes is geopend.

### Bolus beveiliging

- Bolus beveiliging kan handig zijn als **AAPS** door een klein kind wordt gebruikt en je [een bolus via sms](../RemoteFeatures/SMSCommands.md) geeft.

- **Bolus beveiliging** kun je pas kiezen als **Instellingen beveiliging** (niveau 2) is ingesteld.

- In het voorbeeld hieronder gebruikt de bolus beveiliging het **Hoofdwachtwoord**: **AAPS** vraagt erom voordat een behandelingsdialoog zoals **Insuline** opent. Met **Biometrisch** kun je het hoofdwachtwoord invoeren als de biometrische verificatie niet werkt.

![Melding Authenticatie vereist, die om het hoofdwachtwoord vraagt](../images/preferences/bolus_protection_prompt.png)

(Preferences-password-and-pin-retention)=
### Geldigheid wachtwoord en pincode

**Time-out** bepaalt hoe lang (in seconden) de instellingen of bolusfuncties ontgrendeld blijven nadat je het wachtwoord goed hebt ingevoerd.

## Veiligheid van behandelingen

![Instellingen > Veiligheid](../images/preferences/settings_safety.png)

(preferences-patient-type)=
### Leeftijd patiënt

- Veiligheidslimieten worden ingesteld op basis van de leeftijd die je in deze instelling selecteert.
- Als je deze harde limieten (zoals max bolus) vaak bereikt, is het tijd om één stap hoger te kiezen.
- Het is een slecht idee om een hogere leeftijd te kiezen dan de echte leeftijd. Dat kan leiden tot een overdosis als je een verkeerde waarde invoert in het insulinedialoog (bijvoorbeeld als je het decimaalteken vergeet).
- Wil je de echte getallen van deze vaste veiligheidslimieten weten? Scroll dan op [deze pagina](../DailyLifeWithAaps/KeyAapsFeatures.md) naar de algoritmefunctie die je gebruikt.

(Preferences-maximum-bolus)=
### Maximum bolus

- Bepaalt de maximale hoeveelheid bolusinsuline, in insuline-eenheden, die **AAPS** in één keer mag afgeven.
- Deze instelling is een veiligheidslimiet om te voorkomen dat er per ongeluk een enorme bolus wordt afgegeven door een misrekening of typfout van de gebruiker.
- Het wordt aangeraden om dit in te stellen op een verstandige hoeveelheid die ongeveer gelijk is aan de grootste hoeveelheid bolusinsuline die je ooit nodig zult hebben voor een maaltijd of een correctie.
- Deze beperking wordt ook toegepast op de resultaten van de Boluscalculator.

### Maximum toegestane koolhydraten

- Bepaalt de maximale hoeveelheid koolhydraten, in grammen, waarvoor de boluscalculator van **AAPS** een bolus mag berekenen.
- Deze instelling is een veiligheidslimiet om te voorkomen dat er per ongeluk een enorme bolus wordt afgegeven door een misrekening of typfout van de gebruiker.
- Het wordt aangeraden om dit in te stellen op een verstandige hoeveelheid die ongeveer gelijk is aan de grootste hoeveelheid koolhydraten die je ooit nodig zult hebben voor een maaltijd.

## BG bron

De instellingen van je gekozen [BG bron](#Config-Builder-bg-source) staan in een eigen sectie. Bijvoorbeeld met **xDrip+ BG**:

![Instellingen > xDrip+ BG](../images/preferences/settings_xdrip.png)

- **Log plaatsen nieuwe sensor**: maak automatisch een therapiegebeurtenis 'sensor gewisseld' aan als de sensor wordt geplaatst.

## Het hoofdscherm

In **AAPS** 3.x stonden deze instellingen samen in een sectie "Overzicht". In **AAPS** 4 stel je ze direct in vanuit de onderdelen van het hoofdscherm waar ze bij horen.

(Preferences-buttons)=
### QuickLaunch-knoppen

Bepaal welke actieknoppen zichtbaar zijn op het hoofdscherm: tik op het kleine **tandwiel** onderaan in het midden van het hoofdscherm ("Configureer QuickLaunch") en kies **Toevoegen** voor de acties die je snel wilt kunnen gebruiken (behandelingen, CGM-acties, Careportal-invoer...).

![Configureer QuickLaunch](../images/preferences/quicklaunch_config.png)

(Preferences-quick-wizard)=
### Quick Wizard

Maak eigen knoppen voor bepaalde standaardmaaltijden of tussendoortjes. Deze knoppen worden op het hoofdscherm getoond. Handig voor standaardmaaltijden die je vaak eet.

Voor elke knop stel je de koolhydraten en de berekeningsmethode voor de bolus in. Daarna stel je in tijdens welke tijdsperiode de knop zichtbaar is op je hoofdscherm - maar één knop per periode. De knop is niet zichtbaar buiten de ingestelde tijdsperiode, of als je genoeg IOB hebt voor de koolhydraten van de QuickWizard-knop. Als je voor verschillende maaltijden verschillende tijden instelt, heb je op het hoofdscherm altijd de juiste knop voor de standaardmaaltijd, afhankelijk van het tijdstip van de dag.

Om je QuickWizard-instellingen te beheren, typ je "QuickWizard" in de zoekbalk van het hoofdscherm en open je **QuickWizard - QuickWizard-instellingen beheren**.

Als je op de QuickWizard-knop tikt, berekent **AAPS** een bolus voor die koolhydraten op basis van je huidige ratio's en stelt die voor (rekening houdend met de bloedglucose of de actieve insuline (IOB), als dat zo is ingesteld).

Je moet het voorstel bevestigen voordat de insuline wordt afgeleverd.

(Preferences-default-temp-targets)=
### Standaard tijdelijke streefdoelen

Met [tijdelijke streefdoelen (TT)](../DailyLifeWithAaps/TempTargets.md) kun je je bloedglucosestreefdoel voor een bepaalde tijd veranderen. Met standaard TT's kun je je streefdoel gemakkelijk aanpassen voor activiteit, binnenkort eten enz.

Tik op het **streefbereik** op het hoofdscherm om het scherm **Tijdelijk streefdoel** te openen. Veeg door de kaarten met voorinstellingen (Eet Binnenkort, Activiteit, Hypo) en verander het streefdoel en de duur van elke voorinstelling onder **Presetinstellingen**. Standaardwaardes zijn:

* Eet Binnenkort: streefdoel 90 mg/dl / 5,0 mmol/l, duur 45 min
* Activiteit: streefdoel 140 mg/dl / 7,8 mmol/l, duur 90 min
* Hypo: streefdoel 160 mg/dl / 8,9 mmol/l, duur 60 min

![Voorinstellingen voor tijdelijke streefdoelen](../images/preferences/temp_target_presets.png)

Lees [hier hoe je tijdelijke streefdoelen activeert](#TempTargets-where-can-i-select-a-temp-target).

### Prime/Vul standaard insuline hoeveelheden

Wil je de slang vullen of de canule voorvullen via **AAPS**? Dat doe je met de knoppen **Prime/Vul** in het uitgeklapte statuspaneel van het hoofdscherm.

De standaardhoeveelheden van de drie vulknoppen stel je in bij de instellingen **Prime/Vul**, afhankelijk van de lengte van je canule. Typ "prime" in de zoekbalk van het hoofdscherm om ze te openen.

![Standaardhoeveelheden Prime/Vul](../images/preferences/settings_prime_fill.png)

(Preferences-status-lights)=
### Statusindicatoren

Statusindicatoren geven een visuele waarschuwing voor:

- Sensor leeftijd
- Insuline leeftijd (aantal dagen dat reservoir wordt gebruikt)
- Reservoir niveau (eenheden)
- Canule leeftijd
- Pomp batterij leeftijd
- Pomp batterij niveau (%)

Als de waarschuwingsdrempel wordt overschreden, worden de waarden geel weergegeven. Als de kritieke drempel wordt overschreden, worden de waarden rood weergegeven.

Om de drempels te veranderen, klap je het statuspaneel op het hoofdscherm uit (pijltje rechts van de statusregel) en tik je op het kleine pictogram **Instellingen** naast "Status":

![Statusindicatoren](../images/preferences/status_lights.png)

Tik op een onderdeel (**Canule**, **Insuline**, **Sensor** of **Pomp batterij**) om de waarschuwings- en kritieke drempels te openen:

![Drempels van de statusindicatoren voor de canule](../images/preferences/status_lights_cannula.png)

Met de laatste optie kun je deze instellingen uit Nightscout importeren, als ze daar zijn ingesteld. Zie de [Nightscout-documentatie](https://nightscout.github.io/nightscout/setup_variables/#age-pills) voor meer informatie.

(Preferences-deliver-this-part-of-bolus-wizard-result)=
### Instellingen bolus wizard

Typ "bolus" in de zoekbalk van het hoofdscherm om de instellingen van de **Bolus wizard** te openen:

![Instellingen bolus wizard](../images/preferences/settings_bolus_wizard.png)

**Bolus percentage** stelt het [standaardpercentage](#AapsScreens-section-j) in van de bolus die de bolus wizard berekent.

Standaard is 100%: geen correctie. Ook als je hier een andere waarde instelt, kun je die nog steeds aanpassen elke keer dat je de bolus wizard gebruikt. Als deze instelling 75% is en je 10 E zou moeten bolussen, stelt de bolus wizard een maaltijdbolus voor van maar 7,5 eenheden.

Bij gebruik van [SMB](#objectives-objective9) geven veel mensen niet 100% van de benodigde insuline als maaltijdbolus, maar maar een deel ervan (bijv. 75%). De rest laten ze over aan SMB met UAM (Unattended Meal Detection, detectie van niet-aangekondigde maaltijden). Een waarde lager dan 100% kan hier handig zijn:
* voor mensen met een trage vertering: de hele bolus vooraf geven kan een hypo veroorzaken, omdat de insuline sneller werkt dan de vertering.
* om **AAPS** meer ruimte te geven om zelf met een **stijgende BG** om te gaan. In beide gevallen vult **AAPS** het ontbrekende deel van de bolus aan met SMB's, als en wanneer dat nodig is.

**Gebruik de bolusadviseur**

Als dit aan staat en je de bolus wizard gebruikt terwijl je BG te hoog is (hyperglykemie), krijg je een waarschuwing. Je wordt dan gevraagd of je een pre-bolus wilt geven en later wilt eten, als je **BG** weer binnen bereik is.

(Preferences-advanced-settings-overview)=
### Superbolus

De optie Superbolus uit **AAPS** 3.x is in **AAPS** 4 niet beschikbaar als instelling.

## Loop

Zie [AAPS-schermen > Het hoofdscherm > Loop status](#AapsScreens-loop-status) om de loopmodus nu te veranderen.

(Preferences-minimal-request-change)=
### Minimum wijziging open loop

Bij gebruik van **Open loop** krijg je een melding telkens als **AAPS** voorstelt de basaalstand aan te passen. Om het aantal meldingen te verminderen, kun je een [breder BG-streefbereik](#profile-glucose-targets) gebruiken of het percentage van de instelling "**Minimum wijziging open loop**" verhogen. Dit bepaalt hoe groot de relatieve wijziging moet zijn voordat je een melding krijgt.

![Instellingen > Loop](../images/preferences/settings_loop.png)

## Advanced Meal Assist (AMA) of Super Micro Bolus (SMB)

Afhankelijk van je instellingen in [Configuratie > APS](../SettingUpAaps/ConfigBuilder.md) kun je kiezen tussen twee algoritmes:

- [Advanced meal assist (OpenAPS AMA)](#Open-APS-features-advanced-meal-assist-ama) - stand van het algoritme in 2017
- [Super Micro Bolus (OpenAPS SMB)](#Open-APS-features-super-micro-bolus-smb) - het nieuwste algoritme, aanbevolen voor beginners

Vanaf [**AAPS** versie 3.3](#version3300) is de functie [Dynamische ISF](../DailyLifeWithAaps/DynamicISF.md) verplaatst naar OpenAPS SMB.

### OpenAPS AMA

Alle instellingen voor OpenAPS AMA staan beschreven in het eigen gedeelte in [Belangrijkste functies van AAPS > Advanced Meal Assist (AMA)](#Open-APS-features-advanced-meal-assist-ama).

(Preferences-openaps-smb-settings)=
### OpenAPS SMB

Alle instellingen voor OpenAPS SMB staan beschreven in het eigen gedeelte in [Belangrijkste functies van AAPS > Super Micro Bolus (SMB)](#Open-APS-features-super-micro-bolus-smb).

Welke instellingen je ziet, hangt af van je voortgang in de [leerdoelen](../SettingUpAaps/CompletingTheObjectives.md) en van de [Eenvoudige modus](#preferences-simple-mode). Bij een nieuwe installatie wordt alleen **Gebruik dynamische gevoeligheid** getoond. Als de leerdoelen zijn afgerond, ziet de sectie er zo uit:

![Instellingen > OpenAPS SMB, eerste deel](../images/preferences/settings_openaps_smb_1.png)

![Instellingen > OpenAPS SMB, SMB-opties](../images/preferences/settings_openaps_smb_2.png)

![Instellingen > OpenAPS SMB, UAM en benodigde koolhydraten](../images/preferences/settings_openaps_smb_3.png)

**Geavanceerde instellingen** onderaan de sectie bevat waarden die je normaal niet hoeft te veranderen:

![Instellingen > OpenAPS SMB > Geavanceerde instellingen](../images/preferences/settings_openaps_smb_advanced.png)

![Instellingen > OpenAPS SMB > Geavanceerde instellingen, vervolg](../images/preferences/settings_openaps_smb_advanced_2.png)

## Opname instellingen

![Instellingen > Opname instellingen](../images/preferences/settings_absorption.png)

(Preferences-min_5m_carbimpact)=
### SMB min 5 m koolhydraten impact (min_5m_carbimpact)

Instelling verborgen in [eenvoudige modus](#preferences-simple-mode).

Het algoritme gebruikt BGI (blood glucose impact, invloed op de bloedglucose) om te bepalen wanneer [koolhydraten zijn opgenomen](../DailyLifeWithAaps/CobCalculation.md).

Als de opname van koolhydraten niet dynamisch kan worden bepaald uit de reactie van je bloed, gebruikt **AAPS** een standaard afbraak voor je koolhydraten. Het is in feite een vangnet. Zolang je COB hebt, vergelijkt **AAPS** elke 5 minuten het effect van koolhydraten dat het in je BG ziet met dit minimum, en gebruikt het de grootste van de twee.

Eenvoudig gezegd: het algoritme "weet" hoe je BG zich *zou moeten* gedragen onder invloed van de huidige dosis insuline enz. Elke keer als er een positieve afwijking is van het verwachte gedrag, worden er wat koolhydraten als opgenomen/afgebroken beschouwd. Hierbij geldt: grote verandering = veel koolhydraten.

De min_5m_carbimpact is het minimale effect van koolhydraten op je BG, in mg/dl per 5 minuten (ook als je mmol/l gebruikt). Zolang je COB hebt, haalt **AAPS** elke 5 minuten minstens zoveel van COB af, ook als je BG dat niet laat zien.

Om te zien wat de waarde betekent in gram koolhydraten, deel je haar door je koolhydraatgevoeligheid en vermenigvuldig je met 12. De koolhydraatgevoeligheid is je ISF gedeeld door je IC: ze zegt hoeveel 1 g koolhydraten je BG laat stijgen. Het resultaat is de minimale hoeveelheid koolhydraten die per uur uit COB verdwijnt.

Bijvoorbeeld: met een ISF van 40 mg/dl per eenheid en een IC van 10 g per eenheid laat 1 g koolhydraten de BG met 4 mg/dl stijgen. Een waarde van 8 betekent dan dat COB met minstens 8 ÷ 4 × 12 = 24 g per uur daalt.

Waar het minimum vandaan komt, hangt af van de [gevoeligheidsplug-in](../DailyLifeWithAaps/SensitivityDetectionAndCob.md):

- **Gevoeligheid Oref1** gebruikt de vaste instelling **SMB minimale koolhydraatimpact per 5 min**. De standaardwaarde is 8, en je kunt waarden van 1 tot en met 12 instellen. Koolhydraten die na de tijd van **Afkapmoment koolhydraatabsorptie** nog over zijn, worden verwijderd.
- **Gevoeligheid AAPS** en **Gevoeligheid: gewogen gemiddelde** gebruiken geen vaste waarde. Voor elke maaltijd deelt **AAPS** de koolhydraten door de **Maximale absorptietijd koolhydraten**, zodat COB uiterlijk aan het einde van die tijd op nul komt.

De instelling **AMA minimale koolhydraatimpact per 5 min** (standaard 3) hoort bij het algoritme OpenAPS AMA. Deze COB-berekening gebruikt die instelling niet.

Je hoeft geen instelling met de hand te wijzigen als je de gevoeligheidsplug-in of het algoritme wijzigt. De standaardwaarden zijn door de ontwikkelaars van het algoritme gekozen als vangnet. Het zijn geen klinisch geteste waarden. De bron is [de OpenAPS-documentatie over voorkeuren en veiligheidsinstellingen](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html?highlight=carbimpact#min-5m-carbimpact).

Wat dit betekent voor de COB van een maaltijd, lees je in [COB berekening](#cob-calculation-oref1). Wat je kunt doen als COB te vroeg op nul komt, lees je in de [Handleiding voor het afstellen van je profiel](#profiletuning-cob-zero-early).

De COB-grafiek op het hoofdscherm laat met oranje stippen bovenaan de COB-lijn zien wanneer min_5m_carbimpact wordt gebruikt.

![COB-grafiek](../images/main/cob_graph_min_5m_carbimpact.png)

### Afkapmoment koolhydraatabsorptie

Tijd waarna een maaltijd als opgenomen wordt beschouwd; de overgebleven koolhydraten worden dan geschrapt. Als je vaak maaltijden met een hoog vet- of eiwitgehalte eet, moet je de opnametijd verhogen.

### Geavanceerde instellingen - autosens ratio

![Geavanceerde opname-instellingen](../images/preferences/settings_absorption_advanced.png)

- Stel de min. en max. [autosens](#Open-APS-features-autosens)-ratio in.
- Normaal gesproken moet je de standaardwaarden (max. 1,2 en min. 0,7) niet veranderen.

## Pomp

![Instellingen > Pomp](../images/preferences/settings_pump.png)

### BT Watchdog

Zet de BT Watchdog aan als dat nodig is (bijv. voor Dana-pompen). Deze zet Bluetooth één seconde uit als er geen verbinding met de pomp mogelijk is. Dit kan helpen op sommige telefoons waarop de Bluetooth-stack vastloopt.

## Pomp instellingen

De opties hier hangen af van het pompstuurprogramma dat je hebt gekozen in [Configuratie > Pomp](#Config-Builder-pump). Koppel en stel je pomp in volgens de [instructies voor je pomp](../Getting-Started/CompatiblePumps.md).

Bijvoorbeeld met de **Virtuele Pomp** heet de sectie **Virtuele pomp instellingen**. Je kiest de **Soort pomp** die de virtuele pomp nabootst. De pompstatus wordt altijd naar Nightscout geüpload, dus de schakelaar "Upload pompstatus naar NS" is verdwenen:

![Instellingen > Virtuele pomp instellingen](../images/preferences/settings_virtual_pump.png)

## Tidepool

Meer informatie vind je op de pagina [Tidepool](../SettingUpAaps/Tidepool.md).

(Preferences-nsclient)=
## NSClientV3

![Instellingen > NSClientV3](../images/preferences/settings_nsclient.png)

De NSClient-plugin (in het configuratiemenu getoond als **NSClientV3**) synchroniseert je gegevens met Nightscout. Deze gebruikt de Nightscout API v3.

```{admonition} Data uploaders
:class: warning

Bij gebruik van NSClientV3 moeten alle uploaders de Nightscout API v3 gebruiken. Als een andere uploader (bijvoorbeeld je CGM-app) niet geschikt is voor API v3, **laat dan AAPS alle gegevens** (BG, behandelingen, ...) naar Nightscout uploaden en zet die uploader uit.
```

- Stel je *Nightscout URL* in (bijv. <https://yoursitename.yourplatform.dom>).
- **Zorg ervoor dat de URL is ingevuld ZONDER /api/v1/ aan het eind.**
- Maak in Nightscout een *[beheerderstoken (admin token)](https://nightscout.github.io/nightscout/security/#create-a-token)* aan (hiervoor heb je [Nightscout 15](https://nightscout.github.io/update/update/) nodig om de V3 API te gebruiken, en **AAPS** 4.0.2 heeft Nightscout 15.0.9 of nieuwer nodig) en vul het in bij **Nightscout-toegangstoken** (niet je API Secret!). Op **AAPSClient** kun je in plaats daarvan de QR-code van de AAPS-telefoon scannen. Daarmee krijgt de client een eigen token. Een client die met de pincode is gekoppeld, krijgt na het koppelen een eigen token van de AAPS-telefoon. Zie [Het eigen Nightscout-token van de client](#client-master-control-own-token).
- Als je vastzit in Leerdoel 1, controleer dan goed of je hier geen typfouten hebt gemaakt.

(Preferences-nsclient-synchronization)=
### Synchronisatie

Vanaf **AAPS** 4.0.2 zijn er geen instellingen voor synchronisatie meer. **AAPS** uploadt al zijn gegevens naar Nightscout en neemt daarvan alleen de BG over (als Nightscout je BG-bron is), de lijst met voeding en de gegevens van een **Volledige synchronisatie**. Zie [Wat de master van Nightscout overneemt](#client-master-control-hardened-mode).

Een websocket houdt de verbinding met Nightscout open, zodat gegevens en opdrachten meteen aankomen. **AAPSClient** gebruikt er altijd een. De mastertelefoon gebruikt er alleen een zolang **Sta bediening door clients toe** aan staat of Nightscout zijn BG-bron is; anders controleert hij Nightscout elke 5 minuten.

### Alarm opties

![Alarm opties](../images/preferences/settings_nsclient_alarms.png)

- Met Alarm opties kies je welke Nightscout-alarmen je via de app wilt gebruiken. **AAPS** geeft een alarm als er een Nightscout-alarm afgaat.
- Om de alarmen te laten klinken, moet je de alarmwaarden Urgent High, High, Low en Urgent Low instellen in je [Nightscout-variabelen](https://nightscout.github.io/nightscout/setup_variables/#alarms).
- Ze werken alleen als je verbinding hebt met Nightscout en zijn bedoeld voor ouders/verzorgers.
- Op de mastertelefoon werken ze alleen zolang **Sta bediening door clients toe** aan staat of Nightscout de BG-bron is, omdat de telefoon alleen dan een websocket open houdt.
- Heb je de **CGM**-bron op je telefoon (bijv. xDrip of BYODA)? Gebruik dan die alarmen in plaats van de Nightscout-alarmen.
- NS meldingen toont Nightscout-[aankondigingen](https://nightscout.github.io/nightscout/discover/#announcement) als meldingen in **AAPS**.
- Alarmen en mededelingen van Nightscout komen binnen via de websocket-verbinding. Op een mastertelefoon werken ze alleen zolang **Sta bediening door clients toe** aan staat of Nightscout de BG-bron is; anders zegt een opmerking onder beide schakelaars dat.
- Je kunt de drempels voor de alarmen voor oude gegevens en dringend oude gegevens aanpassen. Deze alarmen gaan af als er na een bepaalde tijd geen gegevens van Nightscout zijn ontvangen.

### Afstandsbediening

Met **Sta bediening door clients toe** kunnen gekoppelde **AAPSClient**-telefoons opdrachten naar deze telefoon sturen. Het staat standaard uit, ook in de eenvoudige modus. Dezelfde schakelaar staat bovenaan in **Beheren → Geautoriseerde clients**, waar je de gekoppelde clients beheert. Zolang hij aan staat, houdt de telefoon een websocket naar Nightscout open, wat iets meer batterij verbruikt. De schakelaar wordt niet getoond op **AAPSClient**. Zie de aparte pagina [Master ↔ client: bediening op afstand](../RemoteFeatures/ClientMasterControl.md).

### Verbindings instellingen

![NSClient verbindingsinstellingen](../images/preferences/settings_nsclient_connection.png)

- Met Verbindings instellingen bepaal je wanneer de verbinding met Nightscout actief is.
- Beperk de Nightscout-upload tot alleen wifi, of zelfs tot bepaalde wifi-SSID's.
- Wil je alleen een bepaald wifi-netwerk gebruiken? Dan kun je de wifi-SSID van dat netwerk invullen.
- Meerdere SSID's kunnen worden gescheiden door puntkomma's.
- Om alle SSID's te verwijderen, vul je een spatie in dit veld in.

(Preferences-advanced-settings-nsclient)=
### Geavanceerde instellingen (NSClientV3)

![Geavanceerde instellingen NSClient](../images/preferences/settings_nsclient_advanced.png)

De opties in de geavanceerde instellingen spreken voor zich.

## SMS Commando's

Meer informatie vind je op de pagina [SMS-commando's](../RemoteFeatures/SMSCommands.md).

(preferences-wear)=
## Wear

Deze sectie wordt getoond als de plugin **Wear** is ingeschakeld in [Configuratie > Communicatie](#Config-Builder-wear). Meer informatie vind je op de pagina's [AAPS instellen op je Wear OS-horloge](../WearOS/WearOsSmartwatch.md) en [AAPS bedienen via je Wear OS smartwatch](../RemoteFeatures/RemoteControlWearOS.md).

![Instellingen > Wear](../images/preferences/settings_wear.png)

- **Bediening via smartwatch**: sta toe dat behandelingen en andere acties vanaf het horloge worden verstuurd. Zonder deze instelling toont het horloge alleen gegevens: de telefoon weigert elke opdracht van het horloge. Als je op een complicatie tikt die een bedieningsscherm zou openen, opent in plaats daarvan het menu van **AAPS** op het horloge.

**Instellingen Wear Wizard** bepaalt welke berekeningen worden meegenomen in het resultaat van de bolus wizard op het horloge. Op het horloge voer je alleen de koolhydraten in; deze schakelaars vervangen de keuzes die je in de bolus wizard op de telefoon zou maken:

- **Gebruik BG in wizard**: voeg een correctie toe voor het verschil tussen je huidige glucose en je streefdoel.
- **Gebruik tijdelijk streefdoel in wizard**: gebruik voor deze correctie het actieve tijdelijke streefdoel in plaats van het streefdoel uit het profiel.
- **Gebruik trend in wizard**: houd rekening met de huidige trend van de glucose.
- **Gebruik COB in wizard**: voeg insuline toe voor de koolhydraten die nog actief zijn.
- **Gebruik IOB in wizard**: trek de insuline af die nog actief is.

![Instellingen > Wear > Instellingen Wear Wizard](../images/preferences/settings_wear_wear_wizard.png)

**Aanpasbare Wijzerplaat Instellingen** bevat **Aangepaste wijzerplaten toestaan**. Een bestand met een aangepaste watchface kan waarden bevatten voor sommige instellingen van het horloge. Als deze schakelaar aan staat, mag zo'n watchface bij het laden die instellingen op het horloge veranderen; als hij uit staat, wordt de watchface geladen maar blijven de instellingen zoals ze zijn:

![Instellingen > Wear > Aanpasbare Wijzerplaat Instellingen](../images/preferences/settings_wear_custom_watchface.png)

**Algemene instellingen** bevat **Melding bij SMB**, zodat je op het horloge een melding krijgt elke keer als er een SMB wordt gegeven:

![Instellingen > Wear > Algemene instellingen](../images/preferences/settings_wear_general.png)

## Autotune

Deze sectie wordt getoond als de plugin **Autotune** is ingeschakeld in [Configuratie > Algemeen](#Config-Builder-autotune). De instellingen staan beschreven op de pagina [Autotune](../AdvancedOptions/Autotune.md).

![Instellingen > Autotune](../images/preferences/settings_autotune.png)

## Automatisering

![Instellingen > Automatisering](../images/preferences/settings_automation.png)

Selecteer welke locatieservice moet worden gebruikt:

- Gebruik passieve locatie: **AAPS** neemt alleen locaties over als andere apps erom vragen
- Gebruik netwerklocatie: locatie van je wifi
- Gebruik GPS-locatie (Let op! Dit kan veel batterijverbruik geven!)

## Lokale alarmen

![Instellingen > Lokale alarmen](../images/preferences/settings_local_alerts.png)

Instellingen spreken voor zich.

**Niet storen-stand negeren** (standaard aan): de alarmen van **AAPS** gaan ook af als de telefoon op stil of op Niet storen staat. Zet het uit als **AAPS** rekening moet houden met die standen: de alarmen gaan dan niet af, en bij Niet storen trillen ze alleen, op de telefoon en op het horloge. Loop-voorstellen die binnenkomen tijdens Niet storen worden zonder geluid getoond.

Als een alarm afgaat, biedt het alarmscherm **5 minuten dempen**, **Alarmen dempen** (het scherm blijft open, zodat je de melding kunt lezen) en **Dempen en sluiten**. Als je de alarmmelding in het meldingenpaneel wegveegt, wordt het alarm gedempt. Als je **AAPS** later opent, wordt een alarm dat je niet hebt beantwoord opnieuw getoond.

(preferences-alarm-sound-volume-vibration)=
### Alarmgeluid, volume en trillen

- **Geluid**: de alarmgeluiden van **AAPS** zijn ingebouwd en kunnen niet worden veranderd.
- **Volume**: **AAPS** heeft geen eigen volume-instelling. Met **Niet storen-stand negeren** aan volgen de alarmen het alarmvolume van de telefoon. Staat het uit, dan volgen ze het meldingsvolume.
- **Geleidelijk volume voor meldingen verhogen** (standaard aan): het alarm begint zacht en wordt steeds harder. Zet het uit om meteen op vol volume af te gaan.
- **Trillen**: ga in de instellingen van de telefoon naar **Apps** > **AAPS** > **Meldingen**. De lijst **AAPS alarmen** verschijnt daar na het eerste alarm. Tik op een alarm om **Trillen** aan of uit te zetten. Laat deze alarmen aan staan.

![AAPS-alarmen in de meldingsinstellingen van de telefoon](../images/preferences/settings_alarm_channels.png) ![Trilinstelling van één AAPS-alarm](../images/preferences/settings_alarm_channel.png)

- Glucose-alarmen (hoog, laag, geen gegevens) komen van je CGM-app of van Nightscout: stel daar het geluid en het trillen in.

(preferences-maintenance-settings)=
## Onderhoud instellingen

![Instellingen > Onderhoud](../images/preferences/settings_maintenance.png)

**E-mailontvanger**: de standaardontvanger van logbestanden is <logs@aaps.app>.

**Aantal logbestanden te verzenden**: hoeveel van de nieuwste logbestanden worden meegestuurd als je logbestanden verstuurt.

**Data Keuzes**

![Data Keuzes](../images/preferences/settings_data_choices.png)

Je kunt helpen **AAPS** verder te ontwikkelen door crashrapporten naar de ontwikkelaars te sturen.

**Automatisch instellingen exporteren**<br/> Als je deze functie aanzet, mag **AAPS** instellingen exporteren zonder dat jij iets hoeft te doen. Hiervoor wordt het hoofdwachtwoord bij de volgende handmatige export veilig opgeslagen op je telefoon (alleen daar). Het opgeslagen wachtwoord wordt maximaal 4 weken gebruikt. Na 4 weken krijg je een melding dat het wachtwoord bijna verloopt. Tijdens een extra periode van 1 week kun je het wachtwoord dan vernieuwen door handmatig instellingen te exporteren vanuit het menu Onderhoud.

Als deze extra periode van 1 week voorbij is, verloopt het opgeslagen wachtwoord. Elke automatische export van instellingen stopt dan en je krijgt een melding met de vraag om het wachtwoord opnieuw in te voeren. [(**Automatische exports van instellingen**)](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export) worden vastgelegd in de lijsten 'Careportal' en 'Gebruikersinvoer' van **AAPS** onder Behandelingen.

Doe na het aanzetten van deze optie een handmatige export van de instellingen. Je wordt dan om je wachtwoord gevraagd, zodat **AAPS** het kan opslaan.

### Logbestanden

AAPS slaat logbestanden op om problemen te kunnen oplossen.

Zet deze functie niet uit: als er iets misgaat, helpt het om de oorzaak te begrijpen.

Moet je de logbestanden naar de ontwikkelaars sturen? Beschrijf het probleem dan nauwkeurig in de e-mail. Stuur logbestanden het liefst alleen als daarom wordt gevraagd, na een [probleemmelding op GitHub](https://github.com/nightscout/AndroidAPS/issues).

Je vindt de logbestanden van AAPS in het geheugen van je telefoon -> Android -> data -> info.nightscout.androidaps -> files.

Het beheer van logbestanden (log-instellingen, logbestanden verzenden en verwijderen) en het bestandsbeheer vind je op het scherm **Onderhoud**. Je opent dat via het **menu** (☰) linksboven in het hoofdscherm:

![Scherm Onderhoud](../images/preferences/maintenance_file_management.png)

(preferences-maintenance-logdirectory)=

### De lokale AAPS map instellen

Op het scherm **Onderhoud** staat ook de **AAPS map**. Met deze instelling kies je een map op je telefoon waarin **AAPS** instellingen, logbestanden en andere bestanden opslaat. Als je een map hebt gekozen, wordt het pad ervan (bijvoorbeeld `Documents/AAPS`) getoond onder **AAPS map**. Zo zie je altijd waar je bestanden worden opgeslagen.

Het wordt sterk aangeraden om een map te gebruiken die direct in de hoofdmap van het telefoongeheugen staat. Standaard is dat AAPS.

![Locatie van de lokale map](../images/preferences/maintenance_settings_directory.png)

Als je een submap van AAPS kiest, krijg je een foutmelding. Tik op "OK" en probeer het opnieuw. Kies dan de juiste map (één niveau hoger). Kies niet "NEGEREN", tenzij je precies weet wat je doet.

![Locatie van de lokale map](../images/preferences/maintenance_settings_wrongdirectory.png)

Android kan de toestemming voor de map zonder melding intrekken, bijvoorbeeld als je **AAPS** opnieuw installeert of de opslag ervan wist. Als dat gebeurt, toont **AAPS** een blijvende melding **De toegang tot de AAPS map is verloren**. Het lokaal exporteren van instellingen werkt dan niet meer tot je hier terugkomt en de map opnieuw kiest. Doe dit snel, anders worden je back-ups op de telefoon niet meer bijgewerkt.

(preferences-maintenance-cloud)=

### Een cloud map instellen

Je kunt je instellingen, logbestanden en CSV-gegevens exporteren naar een clouddienst.

1. Open het **menu** (☰), kies **Onderhoud** en tik op **Cloud map** (onder **Bestandsbeheer**).

   ![Cloud map in het menu Onderhoud](../images/preferences/maintenance_settings_cloud.png)

2. Kies bij **Selecteer een opslagtype** de optie **Google Drive**.

   ![Dialoog Selecteer een opslagtype](../images/preferences/maintenance_cloud_select_storage.png)

3. Er opent een inlogpagina van Google. Kies het Google-account waarin je back-ups worden bewaard (je kunt een [apart Google-account](../UsefulLinks/DedicatedGoogleAccountForAaps.md) gebruiken).

   ![Inlogpagina van Google: kies een account](../images/preferences/maintenance_cloud_google_account.png)

4. Controleer of het account het juiste is en tik op **Continue** (Doorgaan) om **AAPS** toegang te geven. Als je de cloud map al eerder hebt ingesteld, staat op de pagina dat **AAPS** al enige toegang heeft.

   ![Pagina van Google die vraagt om AAPS toegang te geven, met de knop Continue](../images/preferences/maintenance_cloud_google_access.png)

5. Terug in **AAPS** verschijnt de melding **Authenticatie cloudopslag gelukt** onderaan het hoofdscherm:

   ![Melding Authenticatie cloudopslag gelukt](../images/preferences/maintenance_cloud_auth_success.png)

   In het menu **Onderhoud** heeft **Cloud map** nu een groene stip, en de knoppen **Cloud** naast **Logbestanden verzenden**, **Exporteer instellingen**, **Importeer instellingen** en **Exporteer gebruikersinvoer naar Excel (csv)** zijn beschikbaar.

   ![Menu Onderhoud met ingestelde cloudopslag: knoppen Cloud beschikbaar en het wis-pictogram bij Cloud map](../images/preferences/maintenance_settings_cloud_ready.png)

Om te stoppen met exporteren naar de cloud, tik je op het pictogram **✕** (**Wis instellingen**) aan het eind van de regel **Cloud map** in het menu **Onderhoud** (dit wordt getoond als er een clouddienst is ingesteld) en bevestig je **Wis cloud instellingen**. Dan wordt er teruggeschakeld naar lokale opslag en wordt de autorisatie gewist.

## Open Humans

Je kunt de community verder helpen door jouw gegevens te doneren aan wetenschappelijk onderzoek. De details staan op de [Open Humans-pagina](../SupportingAaps/OpenHumans.md).

In **Instellingen → Open Humans** kun je instellen wanneer gegevens worden geüpload
- alleen als er verbinding is met wifi
- alleen tijdens opladen
