# AAPS-skærme

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## Hovedskærmen

![Hovedskærm](../images/main/Home_Homescreen.png)

Det er den første skærm, du ser, når du åbner **AAPS**, og den indeholder det meste af den information, du har brug for i hverdagen.

### Sektion A - Topbjælke

* **Menuen** (☰) til venstre åbner navigationsmenuen med **Behandlingshistorik**, **Historikbrowser**, **Statistik**, **Profilhjælper**, **Vedligeholdelse**, **Opsætningsguide**, **Konfiguration** og mere.
* **Søgefeltet** finder indstillinger, dialoger og dokumentation - begynd bare at skrive (se [Global søgning](../DailyLifeWithAaps/GlobalSearch.md)).
* Ikonet **Indstillinger** (tandhjul) til højre åbner alle [indstillinger](../SettingUpAaps/Preferences.md).

The top bar shows when **AAPS** starts, then hides to leave more room for your BG and the graphs:

* **Træk ned** øverst på skærmen for at vise den igen, og **skub op** for at skjule den. Den bliver stående, mens en søgning er åben.
* While it is hidden, a small **menu** button (☰) stays on the left of the profile pill, and a small **settings** button (gear) on its right. Tap the menu button to open the menu: the top bar comes back behind the menu, so search is there when you close it.
* Menuen åbnes kun med menuknappen. Et stryg fra skærmens venstre kant åbner den ikke, så du kan trække grafen tilbage i tiden uden at åbne menuen ved en fejl.

On a phone held upright, your BG, the values beside it, the [AAPSClient](../RemoteFeatures/AapsClient.md) status card and the [status lights](#aaps-screens-status-lights) stay at the top of the screen. Kun graferne ruller under dem.

In landscape or in a small window (split screen), the top bar also hides by itself after a while. Pull down at the top of a column to show it again.

(aaps-screens-profile--target)=

### Sektion B - Statusblok

The status block is the top of the main screen:

* The **profile pill** at the top shows the [running mode](#AapsScreens-loop-status) and your [current profile](#aaps-screens-current-profile).
* The **BG circle** shows your latest BG, with the running mode drawn around its left side.
* Beside BG, **IOB** and **COB** are shown as big numbers.
* Under them, smaller chips show what the loop does with [insulin now](#aaps-screens-iob-cob-basal-sens), the [target](#aaps-screens-target) and the [sensitivity](#aaps-screens-iob-cob-basal-sens).

On a narrow screen or with a large system font, IOB, COB and the chips move under the BG circle. The chips always keep their whole text: when they do not fit beside BG, they go to the row under it.

#### Aktuelt blodsukker

Den seneste blodsukkermåling fra din CGM vises i den store cirkel til venstre sammen med forskellen til den forrige måling (delta) og målingens alder. When the reading is too old, the BG value is struck through.

The ring around the value shows the trend: it rises to a point in the direction BG is moving. A fast rise or fall (double or triple arrow) is drawn as two lines.

Når der kommer en ny måling, vokser en tynd grå ring inde i BS-ringen med uret fra toppen, mens **AAPS** beregner. Når den er hel, er IOB, COB og prognoserne opdateret med denne måling.

Farven på BS-værdien viser status i forhold til det fastsatte [område](#Preferences-range-for-visualization).

* grøn = i området
* rød = under området
* gul = over området

![BS-cirkel i området, grøn](../images/main/Home_Delta.png) ![BS-cirkel over området, gul](../images/main/Home_Delta_high.png) ![BS-cirkel under området, rød](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### Loop-status

![Loop-status](../images/main/main_loop_status.png)

The running mode of the loop is shown in two places:

* **Around the BG circle**: an arrow of dashes runs up the left side of the circle, in the color of the mode. When the loop does not run (suspended, disconnected or disabled), a pause mark replaces the head of the arrow. While **AAPS** calculates after a new reading, a light moves along the arrow.
* **At the start of the profile pill**: in [closed loop](#KeyAapsFeatures-ClosedLoop) the pill shows nothing more than your profile, because the BG circle already shows the loop. In any other mode you see the name of the mode, its remaining time if it has one, and a [scene](../DailyLifeWithAaps/Scenes.md) badge if a scene started it. A suspended loop or a disconnected pump is shown on a colored background.

The colors of the running modes:

1. Green = [closed loop](#KeyAapsFeatures-ClosedLoop), loop running
2. Purple = [low glucose suspend (LGS)](#KeyAapsFeatures-LGS)
3. Blue = [open loop](#KeyAapsFeatures-OpenLoop)
4. Red = loop disabled (not working permanently)
5. Red, with a pause mark = loop suspended (temporarily paused but basal insulin will be given) - remaining time is shown in the pill
6. Grey, with a pause mark = pump disconnected (temporarily no insulin dosage at all) - remaining time is shown in the pill

In closed loop, a small triangle at the lower end of the arrow around the BG circle shows the state of [SMB](#Open-APS-features-super-micro-bolus-smb). It is the same triangle as the SMBs in the graph:

* **filled** triangle: SMB is on and can be given now
* **outlined** triangle: SMB is on in your settings, but something does not allow it now (for example an objective not reached yet, or a pump that cannot give SMBs)
* **no** triangle: SMB is off

Tap the **BG circle**, or the running mode at the start of the pill, to open the Loop dialog. Hvad dialogen viser, afhænger af den aktuelle tilstand:

* Mens loopet **kører** (lukket, åbent eller LGS), kan du skifte loop-tilstand (Lukket loop, Stop ved lavt BS, Åbent loop eller Deaktiver loop), **suspendere** loopet eller **afbryde** pumpen i en valgt periode.
* Mens loopet er **deaktiveret**, kan du aktivere det igen ved at vælge en loop-tilstand, eller du kan afbryde pumpen.
* Mens loopet er **suspenderet**, kan du **genoptage** det, afbryde pumpen eller vælge en ny varighed under **Suspender loop** for at forlænge suspenderingen.
* Mens pumpen er **afbrudt**, kan du **genforbinde** pumpen eller vælge en ny varighed under **Afbryd pumpe** for at forlænge afbrydelsen.

Når du forlænger en suspendering eller en afbrydelse, **starter den nye varighed fra nu**: den erstatter den resterende tid, den lægges ikke til. Du behøver ikke at genoptage eller genforbinde først.

Dialogen, mens loopet kører som lukket loop:

![Loop-dialog i lukket loop](../images/loop/loop_dialog_closed_loop.png)

Dialogen, mens loopet er suspenderet, med **Genoptag** og varighederne til at forlænge suspenderingen:

![Loop-dialog, mens loopet er suspenderet](../images/loop/loop_dialog_suspended.png)

Dialogen, mens pumpen er afbrudt, med **Genforbind pumpe** og varighederne til at forlænge afbrydelsen:

![Loop-dialog, mens pumpen er afbrudt](../images/loop/loop_dialog_disconnected.png)

Dialogen i Stop ved lavt BS, i åbent loop og mens loopet er deaktiveret er kun forskellig i de loop-tilstande, den tilbyder:

![Loop-dialog i Stop ved lavt BS](../images/loop/loop_dialog_lgs.png)

![Loop-dialog i åbent loop](../images/loop/loop_dialog_open_loop.png)

![Loop-dialog, mens loopet er deaktiveret](../images/loop/loop_dialog_disabled.png)

Sådan ser hovedskærmen ud i hver tilstand. Farvebåndet øverst i grafen skifter på tidspunktet for skiftet.

Stop ved lavt BS:

![Hovedskærm i Stop ved lavt BS](../images/main/main_screen_loop_lgs.png)

Åbent loop:

![Hovedskærm i åbent loop](../images/main/main_screen_loop_open.png)

Loop deaktiveret:

![Hovedskærm med loopet deaktiveret](../images/main/main_screen_loop_disabled.png)

Loop suspended — the remaining time is shown in the pill:

![Hovedskærm med loopet suspenderet](../images/main/main_screen_loop_suspended.png)

Pump disconnected — the remaining time is shown in the pill. Behandlingsknapperne bliver på Hurtigstart-værktøjslinjen, så du stadig kan registrere insulin givet med pen eller kulhydrater:

![Hovedskærm med pumpen afbrudt](../images/main/main_screen_pump_disconnected.png)

Hvert valg skal bekræftes.

```{admonition} Alarm: pumpen accepterede ikke nul-basalen :class: warning Mens pumpen er afbrudt, holder **AAPS** en midlertidig nul-basal på pumpen og sætter den igen, hvis den mangler. Hvis det stadig ikke lykkes efter 10 minutter, giver **AAPS** en akut alarm: *»Pumpen accepterede ikke nul-basalen. Den giver måske stadig basalinsulin. Tjek pumpen.«* Alarmen gentages hvert 15. minut, indtil den midlertidige nul-basal er sat, eller afbrydelsen slutter. Hvis du ser den, så tjek din pumpe: den giver måske basalinsulin, selv om **AAPS** viser den som afbrudt.

    <br />Bemærk: hvilke tilstande der tilbydes, afhænger af, hvor langt du er nået i [læringsmålene](../SettingUpAaps/CompletingTheObjectives.md) - Lukket loop og LGS bliver først tilgængelige, når du gennemfører dem.
    
    (aaps-screens-bg-warning-sign)=
    #### BS-advarselstegn
    
    Hvis **AAPS** opdager et problem med de BS-målinger, den modtager, vises en genvej til din BS-kilde (med kildens navn, f.eks. **xDrip+ BG**) i den nederste bjælke på hovedskærmen med et rødt advarselsmærke. Tryk på den for at åbne [skærmen for BS-kilden](#aaps-screens-bg-source).
    
    ##### Dobbelte BS-data
    
    Det røde advarselstegn betyder, at du skal handle med det samme: Du modtager **dobbelte BS-data**, og det forhindrer loopet i at gøre sit arbejde rigtigt. **AAPS** kan ikke beregne din BS-tendens sikkert ud fra dobbelte målinger, så den holder op med at korrigere.
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the arrow around the BG circle turns purple and the pill shows **LGS**.
    
      ![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)
    
    Tap the BG circle: the **Constraints** card at the top tells you why: "BgQualityCheck: LGS mode due to doubled values in BG source".
    
      ![Dialog for loop-tilstand: LGS på grund af dobbelte værdier](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} Dit loop kører i Stop ved lavt BS
    :class: note
    Dit loop kører stadig, men kun for at beskytte dig mod lave værdier: **AAPS** kan stadig sænke eller stoppe din basal, men den giver ingen korrektionsinsulin, før du har løst dette problem!
    

Du skal finde ud af, hvorfor du får dobbelte BS-værdier:

* Er Dexcom bridge slået til på dit Nightscout-site? Slå bridge fra: gå til administrationspanelet for din Nightscout-instans, rediger variablen "enable" og fjern delen "bridge" der. (For Heroku [kan du finde detaljer her](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Uploader flere kilder dit BS til Nightscout? **AAPS** uploader altid dit BS, så slå ikke upload til i xDrip eller i andre apps.
* Har du følgere, som modtager dit BS, men som også uploader det igen til dit Nightscout-site?

For at fjerne advarslen med det samme og få dit loop til at korrigere igen skal du slette de dobbelte målinger på skærmen for BS-kilden: tryk på genvejen i den nederste bjælke. Den dobbelte måling er markeret med rødt. Tryk længe på en måling for at begynde at vælge, sæt flueben ved dubletterne, og tryk på skraldespandsikonet øverst til højre.

![Skærmen for BS-kilden: dubletter valgt til sletning](../images/main/bg_source_delete_duplicates.png)

Men når der er mange dubletter, kan det være lettere at

* [sikkerhedskopiere dine indstillinger](../Maintenance/ExportImportSettings.md),
* nulstille din database i menuen Vedligeholdelse og
* [importere dine indstillinger](../Maintenance/ExportImportSettings.md) igen

    {admonition} Skift selv tilbage til Lukket loop
    :class: important
    **AAPS** går ikke selv tilbage til **Lukket loop**, når dubletterne er væk. Tap the BG circle on the main screen and select **Closed Loop** again.

##### Flade BS-data

Med nogle BS-kilder (Libre 1, AiDEX, Glutec, Medtronic og kilder, der ikke oplyser deres sensortype) tjekker **AAPS** også for målinger, der ikke ændrer sig: hvis dit BS har ændret sig mindre end 2 mg/dl (0,1 mmol/l) i 45 minutter, anses dataene for at være forkerte. Genvejen til BS-kilden viser så et rødt mærke for flad tendens, og loopet stopper enhver høj midlertidig basal og giver ingen korrektionsinsulin, før målingerne ændrer sig igen. Tjek din sensor og den app, der sender målingerne.

##### Uregelmæssige BS-data

Når målingerne kommer med uregelmæssige mellemrum, eller nogle mangler, beregner **AAPS** nye 5-minutters værdier ud fra de målinger, den har. Det sker f.eks. efter et sensorskift eller med Libre-sensorer, hvis tidspunkt forskydes et minut eller to med nogle timers mellemrum. Loopet virker stadig, og du behøver ikke at gøre noget. **AAPS** 4 viser ikke længere et gult advarselstegn for dette.

(aaps-screens-current-profile)=

#### Aktuel profil

The current profile is displayed in the pill at the top, next to the star icon.

Tryk på profilnavnet for at åbne [profilskærmen](#aaps-screens-profile), hvor du kan se detaljerne i profilen og [skifte mellem forskellige profiler](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's profile percentage (see [Changing the running scene](#scenes-change-running)).

For at **ændre profilprocenten** (og dens varighed) skal du trykke på profilnavnet og derefter trykke på den runde knap **▶** (Aktiver) nederst til højre på profilskærmen. I **AAPS** 3.x åbnede denne skærm med et langt tryk på profilnavnet; i **AAPS** 4 sker der ikke noget ved et langt tryk. Trin for trin: [Ændring af profilprocenten](#ProfileSwitch-change-percentage).

![Profil med et aktivt profilskift](../images/main/main_profile_switch.png)

1. Almindelig visning med en standardprofil aktiveret.
2. Profile switch with a specific percentage of 90% and a remaining duration of 9 minutes — the star and the profile name turn yellow while a temporary profile switch is running, and a darker shade grows over the pill as its time passes.
3. Profilskift med en tidsforskydning på 1 time og en resterende varighed på 9 minutter.

(aaps-screens-target)=

#### Målværdi

![Resterende tid for midlertidigt mål](../images/main/main_temp_target.png)

The current target blood glucose level is shown in the target chip, under IOB and COB.

Tap the target chip to open the **[Temporary Target](../DailyLifeWithAaps/TempTargets.md)** screen. While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's target (see [Changing the running scene](#scenes-change-running)).

1. Almindelig visning: målområdet, som det er fastsat i din profil.
2. Hvis der er sat et midlertidigt mål, viser chippen ikonet for det anvendte forvalg i dets farve og den resterende tid i minutter i parentes.

The chips have no colored background. The temp target chip gets a faint track while a temp target runs, and a darker shade grows over it as time passes, like a progress bar.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Visning af dynamisk justering af målværdien

Når du bruger [SMB-algoritmen](#Config-Builder-aps) og funktionen [Autosens](#Open-APS-features-autosens), kan **AAPS** justere din målværdi dynamisk ud fra følsomheden.

Slå den ene eller begge af disse indstillinger til i [OpenAPS SMB-indstillinger](#Preferences-openaps-smb-settings):

* »Følsomhed hæver målværdi« og/eller
* »Resistens sænker målværdi«

Hvis **AAPS** opdager resistens eller følsomhed, ændres målværdien i forhold til profilen, og den viste målværdi skifter farve for at vise justeringen.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, basal og følsomhed

![IOB, COB, basal og følsomhed](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulin on board - amount of active insulin inside your body, shown as a big number beside BG  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * IOB kan være negativ, hvis der for nylig har været perioder med lavere basal.
    * Tap IOB to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **COB**: [carbs on board](../DailyLifeWithAaps/CobCalculation.md) - yet unabsorbed carbs you have eaten before, shown as a big number next to IOB 
    * Carbs you entered for a later time are not counted in COB yet. They are shown in the place of the COB name, for example **50 g later**.
    * **slow absorption** under the COB value means that your carbs were absorbed more slowly than **AAPS** expects during more than a quarter of the last hour, so COB may be too high. It is the same rule as the [warning of the bolus calculator](#AapsScreens-wrong-cob-detection).
3. The **insulin now** chip shows what the loop does with insulin now: a small icon, the temporary basal as a percentage of your profile basal (**100%** when the profile basal is running), and the SMB given by the last loop run, for example **0% +0.4 U**. The icon is a small IOB area with an arrow next to it. When the loop adds insulin (more basal, or an SMB), the area rises and the arrow points **up**. When the loop removes insulin (less basal), the area falls and the arrow points **down**. With no change the area is flat and faint, and an equals sign replaces the arrow.
4. The **sensitivity** chip shows the result of [Autosens](#Open-APS-features-autosens) in words: **Resistant +5%** when insulin works weaker than your profile expects (the loop uses more), **Sensitive −10%** when it works stronger (the loop uses less), **Normal** when it is less than 5% away from your profile, and **Off** when Autosens is off or has no result yet. Tap it for the details (second dialog in the picture): the dialog starts with a plain sentence, for example *Insulin works about 5% weaker than your profile expects. The loop uses about 5% more.*, then shows the Autosens value and the profile and effective ISF. With [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) it reminds you that the ISF in use also changes with your BG. Hvis loopet arbejder med en anden værdi end det seneste Autosens-resultat (f.eks. fordi et midlertidigt mål ændrer din følsomhed), viser dialogen også den værdi som **Autosens i algoritmen**.

The IOB dialog, opened by tapping IOB:

![IOB-dialog med bolus-IOB og basal-IOB](../images/main/main_chip_iob.png)

Tap the insulin now chip to see the temporary basal rate that is running, when it started and how long it has been running:

![Dialog for midlertidig basal](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Kulhydrater påkrævet

![Carbs required shown above the COB value](../images/main/main_screen_carbs_required.png)

Forslag om kulhydrater gives, når referencedesignet opdager, at der er brug for kulhydrater. The amount, for example **45 g required**, takes the place of the COB name above the COB value. If you also entered carbs for a later time, the required carbs are shown, because they are what to do now.

Det sker, når oref-algoritmen mener, at den ikke kan redde dig med nul-basal, og at du har brug for kulhydrater.

Notifikationerne om kulhydrater er meget mere avancerede end dem fra bolusberegneren. Du kan se et forslag om kulhydrater, selv om bolusberegneren ikke viser manglende kulhydrater.

Notifikationer om påkrævede kulhydrater kan sendes til Nightscout, hvis du ønsker det. I så fald vises og udsendes en meddelelse.

(aaps-screens-status-lights)=

### Sektion C - Statusrække

![Statusrække](../images/main/main_status_row.png)

Statusrækken giver en visuel advarsel for

* Kanylealder
* Insulinalder (antal dage, reservoiret er brugt) og reservoirniveau (enheder)
* Sensoralder
* Pumpebatteriets alder og niveau (%)

Hvis advarselsgrænsen overskrides, vises værdierne med gult.

Hvis den kritiske grænse overskrides, vises værdierne med rødt.

Alderen vises altid i kort form, uanset skærmens størrelse: *4h* den første dag, *3d4h* senere.

Grænserne kan ændres med det lille ikon **Indstillinger**, der vises, når statuslinjen er **udvidet** (pilen til højre) - se [Statuslys](#Preferences-status-lights).

Det udvidede statuspanel har også en knap i slutningen af nogle rækker til at registrere et skift, som nulstiller den tilhørende alder: **Tilføj** i rækken **Sensor** registrerer et sensorindstik. Hvis din pumpe understøtter det, vises **Klargør/Fyld** i rækkerne **Kanyle** (eller **Patchpumpe**) og **Insulin**, og **Tilføj** i rækken **Pumpebatteri**.

![Udvidet statuspanel med Klargør/Fyld i rækkerne Kanyle og Insulin og Tilføj i rækkerne Sensor og Pumpebatteri](../images/main/main_status_row_expanded.png)

Afhængigt af din pumpe har du måske ikke alle disse ikoner.

(screens-sensor-level-battery)=

#### Sensorniveau (batteri)

Virker for CGM med en ekstra sender som f.eks. MiaoMiao 2. (Teknisk set skal sensoren sende information om batteriniveau til xDrip.)

Grænserne kan indstilles i [Statuslys](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Sektion D - Hovedgraf

![Hovedgraf](../images/main/main_graph.png)

Grafen viser dit blodsukker (BS), som det er aflæst fra din glukosemåler (CGM).

Brug rulle- og knibe-zoom-bevægelser på grafen for at ændre det viste tidsrum.

The green area shows your [range for visualization](#Preferences-range-for-visualization), between the LOW and the HIGH marks. Gitteret tegnes som svage prikker. A BG value drawn as a ring, not as a filled dot, is an estimate that **AAPS** added to fill a gap between two readings; its color still shows low, in range or high.

Denne information vises også på denne graf:

* Basal: drawn at the bottom of the graph, under the LOW mark (see [Basals](#aaps-screens-basals) below)
* Manuelle boluser: blå trekant lige over BS-kurven, der peger ned mod målingen på det tidspunkt, med insulinmængden
* Kulhydrater: orange trekant lige under BS-kurven, der peger op mod målingen, med mængden af kulhydrater. Et måltid, der er indtastet sammen med sin bolus, ligner én markering, delt af målingen.
* Trekanterne findes i tre størrelser (lille, mellem, stor) efter mængden sammenlignet med den største på dagen. Hvis der ikke er nogen BS-måling på det tidspunkt (hul i sensordata), tegnes trekanten nederst i grafen.
* The amount of a bolus is written above its triangle, and the amount of carbs below its triangle. When markers are too close together, an amount may be left out: press and hold the graph to see it.
* [SMB'er](#Open-APS-features-super-micro-bolus-smb): små, lysere blå trekanter, der står på grafens nederste kant og peger opad
* BS-kontroller og kalibreringer: tegnes ved deres egen målte værdi, med værdien og en stiplet linje til sensorkurven, så du kan sammenligne dem
* Mål som angivet i profilen eller ændret af et midlertidigt mål: blødt gråt bånd
* Profilskift: stjerneikoner øverst i grafen

En tynd stribe over BS-grafen viser:

* Loop-status: en lys farve, når [loop-tilstanden](#AapsScreens-loop-status) er alt andet end lukket loop: blå = åbent loop, lilla = LGS, rød = loop deaktiveret, gul = loop suspenderet, grå = pumpe afbrudt, orange = superbolus. Historikken for disse skift står i [Loop-tilstand](#AapsScreens-running-mode)
* Hændelser som meddelelser, motion eller notater, som grå ikoner. Ikoner, der ville overlappe, bliver til ét ikon med antallet af hændelser. Tryk på et ikon eller en farve for at se, hvad det er.

The dots that show where **AAPS** had to guess the carb absorption (COB failover, see [COB calculation](../DailyLifeWithAaps/CobCalculation.md)) are on the COB line of the COB graph.

Tryk på en **BS-kontrol** i grafen for at se dens værdi og dens notat, hvis du har skrevet et.

(aaps-screens-graph-press-and-hold)=

#### Se værdierne på et bestemt tidspunkt

**Tryk og hold** på BS-grafen et øjeblik for at se værdierne for én måling. En prik markerer den nærmeste måling, en stiplet linje tegnes på det tidspunkt i alle graferne, og et pop op-vindue øverst i grafen viser:

* tidspunktet og BS-værdien
* IOB, COB (kun når den er over 0 g) og basalraten på det tidspunkt - basalikonet viser, om en midlertidig basalrate kørte, som på hovedskærmen
* enhver bolus, SMB eller kulhydrater på det tidspunkt, med de samme trekanter som i graferne

Hold fingeren på skærmen, og flyt den til venstre eller højre for at gå fra én måling til den næste. Du mærker en let vibration ved hver måling, og grafen ruller ikke, mens du gør det. Pop op-vinduet bliver i 2 sekunder, efter at du har løftet fingeren.

Det virker på samme måde på de [ekstra grafer](#aaps-screens-additional-graphs) under BS-grafen (IOB, COB ...): tryk og hold på en af dem.

![Tryk og hold på BS-grafen: pop op-vinduet viser tid, BS, IOB og basal](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Ændringer af uret

Når telefonens ur har sprunget, ved skift til eller fra sommertid eller i en ny tidszone, markerer en stiplet lodret linje det øjeblik i BS-grafen med et lille urikon ved foden. Den samme stiplede linje går gennem de [ekstra grafer](#aaps-screens-additional-graphs) nedenfor.

![Markeringen for ændring af uret: en stiplet linje med et urikon ved siden af nu-linjen](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Aktiver valgfri information

Tryk på **blyant**-ikonet i grafens øverste højre hjørne for at åbne grafindstillingerne:

![Indstilling af hovedgraf](../images/main/main_graph_settings.png)

* **Grafhøjde** justerer, hvor høj grafen tegnes.
* **ACT** viser insulinaktivitetskurven oven på grafen: en fuldt optrukket gulgrøn linje <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (må ikke forveksles med den prikkede gule UAM-prognose)
* **PRED** viser [prognoselinjerne](#aaps-screens-prediction-lines) oven på grafen (se nedenfor)

(aaps-screens-prediction-lines)=

#### Prognoselinjer

Når **PRED** er slået til, tegner AAPS sine prognoser som **prikkede linjer** til højre for »nu«-linjen. Hver prognose har sin egen farve. Det mørke tema bruger lysere nuancer af de samme farver, og en linje inden for det grønne målområde kan se lidt mere grøn ud.

| Linje                 | Lyst tema                                                                                                                         | Mørkt tema                                                                                                                         | Hvad den forudsiger         |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| **IOB** (blå)         | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | kun insulin                 |
| **COB** (orange)      | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | kulhydrater om bord         |
| **UAM** (gul)         | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | uanmeldt måltid             |
| **ZT** (cyan)         | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | nul-basal (insulin stoppet) |
| **aCOB** (lys orange) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | kun den ældre AMA-algoritme |

Når to prognoser giver de samme værdier, ligger deres prikker oven på hinanden, og du ser kun en af farverne (f.eks. UAM oven på IOB, når BS er fladt).

* **COB**-linje (orange): [kulhydrater om bord](CobCalculation.md) (orange bruges overalt i AAPS til COB og kulhydrater)
    
    Denne prognoselinje viser, hvor dit BS (ikke COB selv!) vil gå hen ud fra de nuværende indstillinger i **profilen**, hvis afvigelserne på grund af kulhydratabsorption forbliver konstante. Denne linje vises kun, hvis der er kendte COB.

* **IOB**-linje (blå): insulin om bord (blå bruges overalt i AAPS til IOB og insulin)
    
    Denne prognoselinje viser, hvad der ville ske, hvis kun insulin virkede. F.eks. hvis du gav noget insulin og så ikke spiste nogen kulhydrater.

* **ZT**-linje (cyan): nul-basal (forventet BS, hvis en midlertidig basalrate på 0% blev sat)
    
    Denne prognoselinje viser, hvordan BS-kurven ville ændre sig, hvis pumpen stoppede al insulintilførsel (0% TBR). Linjen stopper, når den stiger over din målværdi.
    
    *Denne linje vises kun, når [SMB](#Config-Builder-aps)-algoritmen bruges.*

* **UAM**-linje (gul): [uanmeldte måltider](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Uanmeldte måltider betyder, at der er opdaget en tydelig stigning i blodsukkeret på grund af måltider, adrenalin eller andre påvirkninger. Prognoselinjen ligner den **orange COB-linje**, men den antager, at afvigelserne aftager med en konstant hastighed (ved at forlænge den nuværende hastighed for faldet).
    
    *Denne linje vises kun, når [SMB](#Config-Builder-aps)-algoritmen bruges, **Aktiver UAM** er slået til i OpenAPS SMB-indstillingerne, og BS stiger mere, end insulin alene kan forklare.*

* **aCOB**-linje (lys, gennemsigtig orange): accelereret kulhydratabsorption
    
    Ligner COB, men antager en fast kulhydratabsorption på 10 mg/dl/5m (0,555 mmol/l/5m). Forældet og kun til begrænset nytte.
    
    *Denne linje vises kun, når den ældre [AMA](#Config-Builder-aps)-algoritme bruges.*

Normalt ender din rigtige blodsukkerkurve midt mellem disse linjer, eller tæt på den linje, hvis antagelser passer bedst til din situation.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Sådan gør AAPS prognoser til en beslutning om dosering

AAPS doserer ikke insulin kun ud fra dit aktuelle BS - i hver loop-cyklus (cirka hvert 5. minut) ser den på alle prognoselinjerne ovenfor samlet og finder den sikreste handling.

Hovedreglen er **sikkerhed først**: hvis *nogen* prognoselinje, i et hvilket som helst tidsrum, falder under din nedre sikkerhedsgrænse, sætter AAPS en nul-basal (0% midlertidig basalrate) og holder mere insulin tilbage, selv om dit aktuelle BS er højt. Først når alle prognoselinjer holder sig over den grænse, vil AAPS overveje at give mere insulin.

Når det er sikkert at give mere insulin, ser AAPS på, hvor BS forventes at ende til sidst (**endeligt BS**) ud fra de samlede prognoser, og beregner, hvor meget korrektion der skal til for at bringe dette endelige BS tilbage til målværdien - givet enten som en højere midlertidig basalrate eller (hvis oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)-algoritmen er slået til) som en lille bolus med det samme. Hvis BS er højt nu, men allerede er på vej nok ned af sig selv, venter AAPS, eller den sænker måske endda basalraten, i stedet for at give insulin, som kun ville gøre et senere lavt BS endnu lavere.

Eksempler på denne beslutningslogik med rigtige skærmbilleder finder du i [doseringsscenarierne i vejledningen til sundhedspersonale](#clinicianguide-dosing-scenarios) - de er skrevet til sundhedspersonale, men gælder for alle AAPS-brugere.

*Den fulde tekniske forklaring på, hvordan disse prognoser og den deraf følgende beslutning om dosering beregnes, finder du i [OpenAPS' dokumentation om determine-basal](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Basaler

The basal is drawn at the bottom of the BG graph, in a paler blue, so that it stays under the LOW mark: the highest basal in view reaches a little more than half of the LOW mark.

En **fuldt optrukket blå** linje viser pumpens basallevering og afspejler den faktiske levering over tid. Området under den er let udfyldt.

Den **stiplede blå** linje viser, hvad basalraten ville være, hvis der ikke var midlertidige basaljusteringer (TBR'er).

#### Aktivitet

Den **tynde gule** linje viser insulinens aktivitet.

Den er baseret på det forventede fald i BS fra insulinen i din krop, hvis der ikke var andre faktorer (som kulhydrater).

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### Sektion E - Ekstra grafer

Du kan aktivere ekstra grafer under hovedgrafen. I [Simpel tilstand](#preferences-simple-mode) er de ekstra grafer forudindstillede og kan ikke ændres. Slå **Simpel tilstand** fra, hvis du selv vil vælge opsætningen af de ekstra grafer.

De ekstra grafer følger hovedgrafen: når du ruller eller zoomer i BS-grafen, flytter de sig med. Hvis du trækker sidelæns på en ekstra graf, ruller alle graferne også. De har ingen egne tidsangivelser - aflæs tiden på BS-grafen.

For at indstille en ekstra graf skal du trykke på **blyant**-ikonet i grafens øverste højre hjørne:

![Flere grafindstillinger](../images/main/main_additional_graph_settings.png)

Vælg de chips, der passer til de data, du vil se på denne graf; knappen **Fjern** sletter grafen.

En ny installation af **AAPS** starter uden nogen graf under BS-grafen, fordi BS-grafen allerede viser basal, boluser, SMB'er og kulhydrater. Hvis du har brugt **AAPS** før, beholdes dine grafer: IOB (med aktivitet) og COB vises stadig under BS-grafen efter opdateringen.

For at oprette en graf mere skal du trykke på **Tilføj graf** under den sidste graf og vælge dens chips på samme måde:

![Tilføj graf](../images/main/graph_add.png)

Den nye graf tilføjes under de andre - her en ekstra graf nummer to med **SENS%** og **DEV**:

![Hovedskærm med en ekstra graf nummer to](../images/main/main_screen_additional_graph.png)

De fleste brugere synes, at denne opsætning af ekstra grafer er tilstrækkelig:

* Graf 1 med IOB, BAS
* Graf 2 med COB, ændring i følsomhed
* Graf 3 med afvigelser og BGI.

#### Absolut insulin (ABS)

Aktiv insulin, inklusive boluser **og basal**.

(aaps-screens-iob)=

#### Insulin om bord (IOB)

Viser din insulin om bord (= aktiv insulin i din krop). Den omfatter insulin fra bolus og midlertidig basal (**men ikke basalrater, der er sat i din profil**).

Hvis der ikke havde været nogen [SMB'er](#Open-APS-features-super-micro-bolus-smb), ingen boluser og ingen TBR i DIA-tiden, ville denne værdi være nul.

SMB'er vises på [BS-grafen](#aaps-screens-main-graph) som små blå trekanter ved dens nederste kant, i tre størrelser efter mængden sammenlignet med dagens største SMB.

IOB kan være negativ, hvis du ikke har nogen bolus tilbage og har haft nul-basal eller lav midlertidig basal i længere tid.

Hvor hurtigt den falder, afhænger af dine [indstillinger for DIA og insulintype](#Config-Builder-insulin-dia).

#### Kulhydrater om bord (COB)

Viser dine kulhydrater om bord (= aktive kulhydrater i din krop, som endnu ikke er optaget).

Hvor hurtigt de falder, afhænger af de [afvigelser, som algoritmen finder](../DailyLifeWithAaps/CobCalculation.md).

Hvis den opdager en højere kulhydratabsorption end forventet, gives der insulin, og det øger IOB (mere eller mindre, afhængigt af dine sikkerhedsindstillinger).

#### Ændring i følsomhed (SENS%)

Viser den følsomhed, som [Autosens](#Open-APS-features-autosens) har fundet.

Følsomhed er en beregning af følsomheden for insulin som følge af motion, hormoner osv.

Bemærk: Du skal være nået til [læringsmål 8](#objectives-objective8), før Detektering af følsomhed/[Autosens](#Open-APS-features-autosens) automatisk kan justere mængden af insulin, der leveres. Indtil du når det læringsmål, vises linjen i din graf kun til information.

### Variabel følsomhed (VSENS)

Viser følsomheden, som den er beregnet af [Dynamisk ISF](../DailyLifeWithAaps/DynamicISF.md). Har kun data, hvis du bruger denne funktion.

(screen-heart-rate-steps)=

#### Puls (HR) & skridt

Disse data kan være tilgængelige, når du bruger et [Wear-smartur](../WearOS/WearOsSmartwatch.md). Slå dem til i **AAPS**-appen på uret, og giv tilladelse til helbredsdata.

Skridt tegnes som søjler, og pulsen som en buet linje, der er afbrudt, hvor uret ikke sendte data.

#### Afvigelser (DEV)

* **Grå** søjler viser en afvigelse på grund af kulhydrater.
* **Grønne** søjler viser, at BS er højere, end algoritmen forventede. Grønne søjler bruges til at øge resistensen i [Autosens](#Open-APS-features-autosens).
* **Røde** søjler viser, at BS er lavere, end algoritmen forventede. Røde søjler bruges til at øge følsomheden i [Autosens](#Open-APS-features-autosens).
* **Gule** søjler viser en afvigelse på grund af UAM.
* **Sorte** søjler viser små afvigelser, som der ikke tages hensyn til ved følsomhed

#### Blodsukkerpåvirkning (-BGI)

Denne linje viser, hvor meget BS »burde« stige eller falde, kun ud fra insulinaktiviteten.

![Afvigelser og BGI](../images/main/graph_dev_bgi.png)

Det er en god idé at vise denne linje sammen med afvigelsessøjlerne. De har den samme skala, men den er en anden end for de andre valgfri data, så det er en god idé at vise dem på en separat graf, som vist ovenfor. At sammenligne BGI-linjen og afvigelsessøjlerne er en anden måde at forstå, hvordan **BS** svinger. Her, på tidspunktet markeret med **1**, ligger afvigelsessøjlerne et godt stykke over BGI-linjen: BS stiger mere, end insulinaktiviteten alene kan forklare (f.eks. efter kulhydrater). På tidspunktet markeret med **2** er afvigelsessøjlerne under nul (røde): BS er lavere, end algoritmen forventede.

### Sektion F - Hurtigstart-værktøjslinje

![Hurtigstart-værktøjslinje](../images/main/main_quicklaunch_toolbar.png)

Den svævende værktøjslinje nederst på skærmen indeholder dine **[Hurtigstart](../DailyLifeWithAaps/QuickLaunch.md)**-handlinger. Det lille **tandhjul** åbner indstillingerne for Hurtigstart, hvor du vælger, hvilke knapper der vises (behandlinger, careportal-registreringer, CGM-handlinger, skærmene i arket **Administrer**, [Hurtigbolus](../DailyLifeWithAaps/QuickWizards.md)-knapper, [Scener](../DailyLifeWithAaps/Scenes.md) og mere).

En typisk opsætning er vist ovenfor: **Insulin**, **Kulhydrater** og **Bolusberegner**.

Mens pumpen er **afbrudt**, bliver behandlingsknapperne på værktøjslinjen, f.eks. så du kan registrere insulin givet med pen (se [Insulin](#aaps-screens-buttons-insulin) nedenfor). De samme handlinger findes også i [arket Behandlinger](#aaps-screens-treatments-sheet) i den nederste navigation.

(aaps-screens-buttons-insulin)=

#### Insulin

![Insulindialog](../images/v4/Screens/insulin_dialog.png)

Til at give en bestemt mængde insulin uden at bruge [bolusberegneren](#aaps-screens-bolus-wizard).

Ved at slå **Start "Spiser snart" mål** til kan du automatisk starte dit [midlertidige mål Spiser snart](#TempTargets-eating-soon-temp-target).

Hvis du ikke vil give bolus med pumpen, men registrere en mængde insulin (f.eks. insulin givet med pen), så slå »**Bolus registreres kun (bliver ikke leveret af pumpe)**« til. En ekstra række **Tid**, sat til **Nu**, lader dig registrere en insulininjektion, du har taget tidligere: brug **-** / **+** til at ændre den, eller tryk på pilen for at skrive minutterne eller vælge dato og klokkeslæt.

![Rækken Tid, foldet sammen](../images/v4/Screens/insulin_dialog_record_only_time.png) ![Rækken Tid, åbnet med pilen](../images/v4/Screens/insulin_dialog_time_open.png)

Du kan bruge knapperne **+0,5 / +1,0 / +2,0** til hurtigt at øge insulinmængden. Værdierne for knapperne kan ændres i [indstillingerne for bolusberegneren](#Preferences-deliver-this-part-of-bolus-wizard-result).

Insulindialogen kan også bruges, når pumpen er sat på pause eller afbrudt, f.eks. til at registrere insulin, der er injiceret med pen. I dette tilfælde er »**Bolus registreres kun (bliver ikke leveret af pumpe)**« tvunget til (vist med rødt), og der vises ekstra felter til at vælge insulintypen og en forskydning i **Tid** for en injektion, der er taget tidligere:

![Insulindialog med pumpen afbrudt](../images/main/insulin_dialog_pump_disconnected.png)

#### Kulhydrater

![Kulhydratdialog](../images/v4/Screens/carbs_dialog.png)

Til at registrere kulhydrater uden at give bolus.

Visse [forudindstillede midlertidige mål](#TempTargets-hypo-temp-target) (Hypo, Spiser snart, Aktivitet) kan startes direkte med kontakterne øverst.

**Kulhydrattid**: Hvornår du vil spise / har spist kulhydraterne.

**Varighed**: Bruges til [»forlængede kulhydrater«](ExtendedCarbs.md). Denne række er foldet sammen, så du ikke skriver grammene i den ved en fejl: brug **-** / **+** til at ændre den, eller tryk på pilen for at åbne den og skrive en værdi.

Du kan bruge knapperne **+5 / +10 / +20** til hurtigt at øge mængden af kulhydrater.

#### Hurtigbolus

Indtast nemt mængden af kulhydrater og grundlaget for beregningen med en enkelt forudindstillet knap.

Detaljerne indstilles i [Hurtigboluser (bolus med ét tryk)](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Sektion G - Nederste navigation

Den nederste navigationsbjælke giver adgang til:

* **Behandlinger** - et ark med hurtige handlinger med dine behandlinger:
    
    ![Arket Behandlinger](../images/v4/Screens/treatments_sheet.png)

* **Scenes** — opens a sheet with the running scene or the [Ongoing scene](#scenes-ongoing) at the top, then your [scenes](../DailyLifeWithAaps/Scenes.md) and the **Automation** rules marked as **User action**. You start them from here; items that cannot start right now are dimmed, with the reason. **Blyanten** øverst i arket åbner **Administrer → Scener**.

* **Administrer** - stedet for alt det, du administrerer i **AAPS**: Profil, Insulinindstillinger, Midlertidigt mål, Hurtigbolus, Scener, Automatisering, Mad, Rotation af indstikssteder, Pumpe og Godkendte klienter. Under dem er der handlinger for enheder og basal, f.eks. Sensorindstik og Midlertidig basal. Nogle punkter vises kun, når de passer til din opsætning - f.eks. afhænger Klargør/Fyld og batteriskift af din pumpe, og Midlertidig basal, Forlænget bolus og careportal-registreringerne er skjult i [Simpel tilstand](#preferences-simple-mode):
    
    ![Arket Administrer](../images/v4/Screens/manage_sheet.png)

* **Mål** - hvor langt du er nået i [læringsmålene](../SettingUpAaps/CompletingTheObjectives.md); et mærke viser, hvor mange der er gennemført. Dette punkt forsvinder, når alle læringsmål er gennemført, og det findes ikke i **AAPSClient**.

(aaps-screens-notifications)=

#### Notifikationer

En **notifikationsboble** kan blive vist over den nederste bjælke til højre. Den samler de aktive notifikationer fra **AAPS**; det lille tal viser, hvor mange der er. Dens farve følger den vigtigste: rød for en akut besked, grøn for en simpel information.

![Hovedskærm med notifikationsboblen](../images/main/main_screen_notification_bubble.png)

Tryk på boblen for at åbne panelet **Notifikation**. Hver besked viser det tidspunkt, hvor den kom. Tryk på **Afvis** under en besked for at fjerne den; nogle beskeder har i stedet en anden knap, der fører dig til den indstilling, der kræver din opmærksomhed.

![Notifikationspanel med én besked og knappen Afvis](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## Bolusberegner

![Bolusberegner](../images/v4/Screens/bolus_wizard.png)

Når du vil give en måltidsbolus, er det normalt her, du gør det.

### Sektion I

Overskriften **Beregning** viser den beregnede bolus. Hvis mængden af insulin om bord allerede er større end den beregnede bolus, viser den kun den mængde kulhydrater, der stadig er brug for.

Bolusberegneren kan bruges uanset dit aktuelle **BS**, også når det er for højt eller for lavt. Hvis **BS** er over målværdien, lægges en korrektion til måltidsbolussen. Hvis **BS** er under målværdien, bliver bolussen mindre, og hvis den insulin, der allerede er om bord, er mere end nødvendigt, fortæller beregneren dig, hvor mange kulhydrater der stadig er brug for, i stedet for at foreslå insulin.

Rækken med ikoner under overskriften viser, hvilke data der indgår i beregningen (BS, tendens, IOB, midlertidigt mål, COB). Et tryk på et ikon slår dette input til / fra i beregningen; ikonet **(i)** viser de detaljerede tal bag beregningen.

#### Kombinationer af COB og IOB, og hvad de betyder

* Af sikkerhedsgrunde kan IOB ikke slås fra, når COB er slået til, fordi du så risikerer at få for meget insulin, da **AAPS** ikke tager hensyn til det, der allerede er givet.
* Hvis du slår COB og IOB til, tages der hensyn til ikke-optagne kulhydrater, der ikke allerede er dækket med insulin, + al insulin, der er givet som TBR eller SMB.
* Hvis du slår IOB til uden COB, tager **AAPS** hensyn til insulin, der allerede er givet, men modregner den ikke mod kulhydrater, der stadig skal optages. Det giver en besked om »manglende kulhydrater«.
* Hvis du giver bolus for **ekstra mad** kort efter en måltidsbolus (f.eks. en ekstra dessert), kan det være en hjælp at **slå alle input fra**. På den måde lægges kun de nye kulhydrater til, fordi hovedmåltidet ikke nødvendigvis er optaget, så IOB passer ikke præcist med COB kort efter en måltidsbolus.
* Af sikkerhedsgrunde tages et **midlertidigt mål** kun med i beregningen, hvis du selv slår det til.

(AapsScreens-section-j)=

### Sektion J - Indtastningsfelter

I feltet **Kulhydrater** skriver du dit skøn over den mængde kulhydrater, **i gram**, du vil give bolus for; knapperne **+** under feltet lægger hurtigt kulhydrater til. **AAPS** arbejder kun med gram: hvis du tæller i brødenheder eller udvekslinger (*f.eks.* DAFNE "CHO"-udvekslinger), skal du regne dem om til gram, før du indtaster dem. Se [bemærkningen om brødenheder](#your-aaps-profile-insulin-to-carbs-ratio) på profilsiden.

#### Kulhydrattype: brød, kage eller pizza

Under feltet **Kulhydrater** fortæller knapperne **Brød**, **Kage** og **Pizza** **AAPS**, hvor hurtigt måltidet optages. Med **Kage** og **Pizza** dækker bolussen kun en del af kulhydraterne nu, og resten lægges til senere som e-kulhydrater. Se [Kulhydrattype: brød, kage eller pizza](#AapsScreens-carbs-type) på siden om forlængede kulhydrater for procenter og tidspunkter.

Rækken **Korrektion** bruges, hvis du af en eller anden grund vil ændre den endelige dosis.

Kun feltet **Kulhydrater** er altid åbent. De andre rækker (**Korrektion**, **Kulhydrattid**, **BS** og **Brug procent**) er foldet sammen: de viser deres værdi med knapperne **-** / **+**, så du kan ændre den i små trin. Tryk på pilen for at åbne en række og skrive en værdi, og tryk på den igen for at lukke rækken. Det forhindrer, at du ved en fejl skriver gram i feltet **Korrektion**.

![Sammenfoldede rækker i bolusberegneren](../images/v4/Screens/bolus_wizard_bottom.png)

Tryk et vilkårligt sted på rækken **Profil** for at åbne listen over dine profiler, og tryk derefter på et navn for at bruge den profil til denne beregning.

![Listen over profiler i bolusberegneren](../images/v4/Screens/bolus_wizard_profile_list.png)

Feltet **Kulhydrattid** er til at give bolus før måltidet, så du kan fortælle systemet, at der vil gå noget tid, før kulhydraterne kommer. Du kan skrive et negativt tal i dette felt, hvis du giver bolus for kulhydrater, du allerede har spist.

**Indstil alarm** (påmindelse om at spise): når du indtaster en kulhydrattid i fremtiden, vises en kontakt »**Indstil alarm**«, så du på det angivne tidspunkt bliver mindet om at spise de kulhydrater, du har indtastet i **AAPS**:

![Indstil alarm for kulhydrater i fremtiden](../images/v4/Screens/bolus_wizard_set_alarm.png)

Påmindelsen starter, når bolussen er givet. Mens den kører, tæller en bjælke **Tid til at spise** ned på hovedskærmen med **Stop** og **+5 min**. **+5 min** flytter slutningen af ventetiden fem minutter senere, og bjælken viser den samlede ventetid. Når tiden er gået, ringer påmindelsen med sin egen lyd, et blødt køkkenur. Ud over **Gør alarmen lydløs** (skærmen forbliver åben) og **Lydløs og luk** tilbyder alarmskærmen **+5 min**, som starter en ny ventetid på fem minutter. Når den har ringet, viser bjælken *Tiden er gået* med **+5 min** og **Afvis**; **Lydløs og luk** fjerner også bjælken. Mens den kører, viser en notifikation på telefonen, hvornår påmindelsen ringer, f.eks. *Ringer kl. 19:25*, og viser den resterende tid i sin overskrift; uret viser ikke denne notifikation en gang til. Bjælken og alarmen vises også i **AAPSClient** og på [uret](#WearOsSmartwatch-wizard-carb-time). Påmindelsen opretter ikke en timer i telefonens ur-app. Hvis Android ikke lader **AAPS** sætte alarmer, beder beregneren dig om at tillade *Alarmer og påmindelser* for **AAPS** i Android-indstillingerne. Klokken tilbydes ikke for en kulhydrattid i fortiden.

![Bjælken Tid til at spise på hovedskærmen med +5 min og Stop](../images/main/main_eat_reminder_bar.png)

![Alarmskærmen Tid til at spise: +5 min, Gør alarmen lydløs, Lydløs og luk](../images/main/eat_reminder_alarm.png)

Feltet **BS** er normalt allerede udfyldt med den seneste måling fra din CGM. Hvis du ikke har en CGM, der virker, er feltet tomt. Når målingen er ny, forbliver rækken **BS** foldet sammen. Feltet følger nye målinger, mens beregneren er åben, indtil du selv ændrer det.

Resultatknappen nederst viser den foreslåede bolus; når du trykker på den, bliver du bedt om at bekræfte, før der gives insulin. Mens bekræftelsen venter, giver loopet ingen SMB, så den bolus, du bekræfter, stadig er rigtig. Hvis en SMB bliver givet i det øjeblik, venter **OK**, indtil den er færdig.

Godt at vide:

* Hvis den beregnede bolus er større end din **[Maks. bolus](#Preferences-maximum-bolus)**, sænkes den til maks. bolus, og bekræftelsen viser advarslen »Bolus-begrænsning anvendt«. En [Hurtigbolus](../DailyLifeWithAaps/QuickWizards.md) bliver i stedet afvist.
* Når bolussen kun registreres (f.eks. mens pumpen er afbrudt), bliver advarslen »**Bolus registreres kun (bliver ikke leveret af pumpe)**« øverst i dialogen, også når du ruller.
* En bolus, du giver selv, har forrang for en [SMB](#Open-APS-features-super-micro-bolus-smb), der venter på at blive givet: SMB'en droppes, og loopet beregner igen. Hvis en SMB bliver givet lige nu, afvises din bolus med beskeden »Der leveres en SMB lige nu. Prøv igen, når den er færdig.« Der gives ingen insulin, og kulhydrater, der er indtastet med den bolus, gemmes ikke: vent et øjeblik, og indtast dem igen.

(AapsScreens-wrong-cob-detection)=

#### Forkert COB-detektering

![Langsom kulhydratabsorption](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Hvis du ser advarslen ovenfor efter at have brugt bolusberegneren, har **AAPS** opdaget, at den beregnede COB-værdi måske er forkert. Så hvis du vil give bolus igen efter et tidligere måltid med COB, skal du passe på ikke at give for meget insulin!

Se tipsene på [siden COB-beregning](#CobCalculation-detection-of-wrong-cob-values) for detaljer.

Leder du efter fanen **Handlinger** fra **AAPS** 3.x? Dens funktioner er flyttet til hovedskærmen, arket **Administrer** og Hurtigstart-værktøjslinjen: se [Hvor er fanen Handlinger blevet af?](#screens-action-tab).

(aaps-screens-careportal)=

## Careportal-registreringer

Alderen og niveauerne i [statuslinjen](#screens-sensor-level-battery) (sensor, insulin, kanyle, pumpebatteri) er baseret på careportal-registreringer: **Klargør/Fyld** (registrerer skift af infusionssæt og insulinampul), **Sensorindstik** og **Skift af pumpebatteri**.

Du kan registrere dem fra det udvidede statuspanel på hovedskærmen, fra arket **Administrer** eller med [Hurtigstart](../DailyLifeWithAaps/QuickLaunch.md)-knapper.

**Klargør/Fyld** registrerer et skift af infusionssæt og/eller et skift af insulinampul og kan give en mængde til klargøring:

![Dialogen Klargør/Fyld](../images/dialogs/prime_fill.png)

**Sensorindstik** og **Skift af pumpebatteri** spørger kun om tidspunktet for hændelsen:

![Dialogen Sensorindstik](../images/dialogs/sensor_insert.png)

![Dialogen Skift af pumpebatteri](../images/dialogs/pump_battery_change.png) Registreringerne motion, meddelelse, spørgsmål og notat svarer til careportal i Nightscout og er særlige former for notater.

I arket **Administrer** skal du rulle ned og trykke på **Careportal** for at se disse registreringer: **BS-kontrol**, **Notat**, **Motion**, **Spørgsmål** og **Meddelelse**.

![Careportal-sektionen i arket Administrer](../images/v4/Screens/manage_sheet_careportal.png)

**BS-kontrol**, **Spørgsmål** og **Meddelelse** lader dig indtaste en glukoseværdi (fra et blodsukkerapparat, sensoren eller en anden kilde), et notat og tidspunktet for hændelsen. I **Spørgsmål** og **Meddelelse** er glukoserækken foldet sammen og viser målertypen ved siden af værdien: hvis du ændrer værdien, skifter typen fra **Sensor** til **Meter**.

![Spørgsmål med den sammenfoldede glukoserække](../images/dialogs/careportal_question.png)

![Dialogen BS-kontrol](../images/dialogs/careportal_bg_check.png)

**Notat** og **Motion** lader dig indtaste en varighed (en sammenfoldet række: brug **-** / **+**, eller tryk på pilen for at skrive den), et notat og tidspunktet for hændelsen:

![Dialogen Motion](../images/dialogs/careportal_exercise.png)

I alle disse dialoger (**Klargør/Fyld**, **Sensorindstik**, **Skift af pumpebatteri** og careportal-registreringerne) bruger tidspunktet for hændelsen den samme række **Tid** som [insulindialogen](#aaps-screens-buttons-insulin) og bolusberegneren: brug **-** / **+** til at flytte tiden i trin på 5 minutter (op til en uge tilbage og 12 timer frem), eller tryk på pilen for at vælge en vilkårlig dato og et klokkeslæt.

## Rotation af indstikssteder

**Administrer → Rotation af indstikssteder** registrerer på et kropskort, hvor hver kanyle og sensor blev sat, så du kan skifte mellem stederne: se [Rotation af indstikssteder](#Aapsscreens-site-rotation) på siden Pumper og kanyler.

**TDD** (samlet daglig dosis) og tommelfingerreglen for forholdet mellem basal og bolus er forklaret under [fanen Insulin i Statistik](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Insulin

![Insulinskærm](../images/manage/insulin_profile.png)

**Administrer → Insulinindstillinger** viser og administrerer dine insulinkonfigurationer. Hver konfiguration vises på et kort med sit **spidstidspunkt** og sin **[DIA](#Config-Builder-insulin-dia)**; den, der er i brug, er markeret med **AKTIV**. Under kortet ser du aktivitetskurven. Du kan redigere kaldenavn, spids og DIA for alle konfigurationer undtagen den aktive: for at skifte den insulin, du bruger, skal du [tilføje en ny konfiguration og aktivere den](#Config-Builder-insulin-change-active).

Se [Varighed af insulinvirkning](#Config-Builder-insulin-dia) for at lære mere om, hvad det er, og hvordan du indstiller det.

## Pumpestatus

![Statusskærm for virtuel pumpe](../images/v4/Pumps/virtual_pump_screen.png)

**Administrer → Pumpe** (eller **Konfiguration → Pumpe → Åbn plugin**) viser status for din pumpe: seneste forbindelse, grundlæggende basalrate, batteri, reservoir ...

* Hvilke oplysninger der vises, afhænger af din pumpemodel.
* Se [siden om pumper](../Getting-Started/CompatiblePumps.md) for detaljer.

## Loop, AMA / SMB

**Konfiguration → Loop → Åbn plugin** (og **Konfiguration → APS → Åbn plugin**) viser detaljer om algoritmens beregninger, og hvorfor **AAPS** handler, som den gør: seneste kørsel, den deraf følgende anmodning og begrænsningerne. Skærmen **Loop** viser kun de begrænsninger, der faktisk begrænsede den givne midlertidige basalrate eller SMB (og hvorfor lukket loop ikke er tilladt, hvis det er tilfældet); skærmen **APS** viser alle de begrænsninger, der indgik i beregningen.

Beregningerne køres, hver gang systemet får en ny måling fra CGM'en.

Se [APS-afsnittet på siden Konfiguration](#Config-Builder-aps) for flere detaljer.

(aaps-screens-profile)=

## Profil

![Profil](../images/screens/Screenshots_Profile.png)

**Administrer → Profil** (eller et tryk på profilnavnet på hovedskærmen) åbner profilskærmen: dine profiler som kort, du kan bladre i med et swipe, med knapper til at tilføje, redigere, klone, slette og **aktivere** en profil.

Profilen indeholder oplysninger om dine personlige diabetesindstillinger. Se siden **[Din AAPS-profil](../SettingUpAaps/YourAapsProfile.md)** for flere oplysninger.

## Automatisering

![Automatisering](../images/v4/Screens/automation_overview.png)

**Administrer → Automatisering** viser dine automatiseringsregler. Se den særlige side [her](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Konfiguration → Kommunikation → NSClientV3 → Åbn plugin** viser status for forbindelsen til dit Nightscout-site: URL, websocket-status, kø og en log over synkroniseringen.

Indstillingerne kan ændres i [NSClient-indstillinger](#Preferences-nsclient).

Fejlfinding: se denne [side](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## BS-kilde - xDrip, BYODA ...

![Skærmen BS-kilde](../images/screens/Screenshots_BGSource.png)

**Konfiguration → BS-kilde → Åbn plugin** viser historikken for CGM-målinger og giver mulighed for at fjerne målinger, hvis der er fejl (f.eks. kompressions-lav) eller dobbelte målinger.

## Behandlingshistorik

Åbn **menuen** (☰), og vælg **Behandlingshistorik** for at se, tjekke og rette alt det, **AAPS** har registreret: kulhydrater og boluser, midlertidige basaler, midlertidige mål, profilskift, careportal-registreringer, skift af loop-tilstand og brugerregistreringer. Se [Behandlingshistorik](#aaps-screens-treatments) på siden Gennemgang af dine data.

## Historikbrowser

![Historikbrowser](../images/v4/Screens/history_browser.png)

Åbn **menuen** (☰), og vælg **Historikbrowser**.

Lader dig gå tilbage i historikken i **AAPS**. Se den særlige side [Gennemgang af dine data > Historikbrowser](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Statistik

![Statistik](../images/v4/Screens/statistics.png)

Åbn **menuen** (☰), og vælg **Statistik**.

Giver dig statistik om din samlede daglige dosis, tid i målområde, din glukoseprofil over døgnet (AGP) og dit mønster for insulincyklus, på fire faner. Se den særlige side [Gennemgang af dine data > Statistik](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Profilhjælper

Åbn **menuen** (☰), og vælg **Profilhjælper**.

![Profilhjælper](../images/screens/profile_helper.png)

Profilhjælperen lader dig sammenligne profiler og lave startprofiler til børn. Se [Din AAPS-profil](../SettingUpAaps/YourAapsProfile.md) - afsnittene [Lav en profil fra bunden til et barn](#your-aaps-profile-profile-from-scratch-for-a-kid) og [Sammenlign to profiler](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Widgets på startskærmen

**AAPS** har fem widgets, som du kan tilføje til telefonens startskærm, så du kan se dine data uden at åbne appen. Se den særlige side [Widgets på startskærmen](../DailyLifeWithAaps/Widgets.md).

![AAPS-widgets på startskærmen](../images/widgets/home_widgets_full_circle_small.png)