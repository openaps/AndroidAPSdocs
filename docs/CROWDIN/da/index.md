# Velkommen til AAPS-dokumentationen

![billede](./images/basic-outline-of-AAPS.png)

```{admonition} Latest Release
:class: note

30. november 2026: Version 4.0.1 er udkommet. Se [udgivelsesnoterne](#latestrelease) for at se, hvad der er nyt, og følg vejledningen i [opdateringsvejledningen](./Maintenance/UpdateToNewVersion.md) for at opdatere.

```

Android APS (**AAPS**) er en open source-app til personer, der lever med insulinkrævende diabetes. Det er et kunstigt bugspytkirtelsystem (APS), som kører på Android-smartphones. **AAPS** bruger en OpenAPS-algoritme og forsøger at gøre det, som en rigtig bugspytkirtel gør: holde blodsukkeret inden for sunde grænser ved hjælp af automatisk insulindosering. For at bruge **AAPS** skal du have **tre** kompatible enheder: **(1)** en Android-telefon, **(2)** en kontinuerlig glukosemåler (CGM) og **(3)** en FDA/CE-godkendt insulinpumpe. Du kan også tilføje **(4)** skytjenester til at fjernstyre **AAPS**, dele dine data og gemme dem på en rapporteringsserver, og **(5)** et smartur.

Denne dokumentation forklarer, hvordan du sætter **AAPS** op og bruger det. Du kan finde rundt i **AAPS**-dokumentationen enten via menuen til venstre (og den praktiske søgefunktion **Search docs**) eller via [indekset](#index-aaps-documentation-index) nederst på denne side.

## Oversigt over AAPS-dokumentationen (»dokumentationen«)

I afsnit **1) Kom godt i gang** forklarer [Introduktion til APS og AAPS](Getting-Started/Introduction.md) den grundlæggende idé bag, hvad et kunstigt bugspytkirtelsystem (APS) skal gøre. Det beskriver baggrunden for loop generelt, hvorfor **AAPS** blev udviklet, sammenligner **AAPS** med andre systemer og handler om sikkerhed. Det giver forslag til, hvordan du kan tale med dit behandlerteam om **AAPS**, forklarer, hvorfor du selv skal bygge **AAPS**-appen i stedet for bare at downloade den, og giver en oversigt over, hvordan et **AAPS**-system typisk er forbundet. Det handler også om tilgængelighed, og om hvem der sandsynligvis har gavn af **AAPS**.

[Forberedelse til at starte med AAPS](./Getting-Started/PreparingForAaps.md) giver flere detaljer om sikkerhed og om de telefoner, CGM'er (kontinuerlige glukosemålere) og insulinpumper, der er kompatible med **AAPS**. Det giver en oversigt over den proces, du skal igennem, og en omtrentlig tidsplan for, hvornår du kan bruge alle funktioner i **AAPS**. Dette afsnit gør dig teknisk klar til at sætte dit **AAPS**-system sammen så hurtigt og effektivt som muligt. Underafsnittet [Kompatible CGM'er](./Getting-Started/CompatiblesCgms.md) forklarer, hvordan du optimerer din CGM-opsætning, og hvilke udjævningsmuligheder der er bedst.

Nu hvor du har en god forståelse af processen, kan du begynde at sætte dit **AAPS**-loop sammen.

Afsnit **2) Byg appen** forklarer, hvorfor du selv skal bygge **AAPS**-appen i stedet for bare at downloade den, og tager dig trin for trin gennem [bygningen af den](./SettingUpAaps/BuildingAaps.md) (med en browser, Android Studio eller kommandolinjen) og derefter overførsel og installation på din telefon. Det begynder med et valgfrit trin: at oprette en [separat Google-konto](./UsefulLinks/DedicatedGoogleAccountForAaps.md) til dine builds og sikkerhedskopier. Det forklarer også [Androids udviklerbekræftelse](#android-developer-verification), en ændring som Google indfører fra september 2026, og som påvirker, hvordan selvbyggede apps installeres.

Afsnit **3) Opsætning af rapporteringsserveren** handler om at vælge og [opsætte din rapporteringsserver](./SettingUpAaps/SettingUpTheReportingServer.md) (Nightscout eller Tidepool), så du kan gennemgå og dele dine data.

Afsnit **4) [Konfigurer AAPS](./SettingUpAaps/SetupWizard.md)** handler om at sætte **AAPS**-appen op med opsætningsguiden, forbinde den med din CGM-app og en rigtig eller virtuel insulinpumpe, og forbinde **AAPS** med din rapporteringsserver. Derefter bliver du introduceret til alt, hvad **AAPS** kan, gennem en sikker og omhyggeligt tilrettelagt proces trin for trin. Det sikrer, at du (eller dit barn) kender og er tryg ved alle de forskellige niveauer og menuindstillinger, før du går videre til næste fase, som normalt kaldes det næste »læringsmål«. Du fortsætter på denne måde, indtil du har erfaring nok til at begynde at bruge de mere avancerede muligheder i appen. Disse læringsmål er lavet specielt, så de trin for trin låser op for flere muligheder i **AAPS** og skifter fra åbent loop til lukket loop.

Afsnit **5) [Hverdagen med AAPS](./DailyLifeWithAaps/AapsScreens.md)** handler om vigtige **AAPS**-funktioner, så du kan bruge (og tilpasse) **AAPS**. Det omfatter forståelse af skærmene, kulhydrater om bord, følsomhed, Dynamisk ISF, profilskift, midlertidige mål, forlængede kulhydrater (eller e-kulhydrater), automatiseringer og [gennemgang af dine data](./Maintenance/Reviewing.md) i historikbrowseren og statistikken. Det handler også om emner, der ofte kommer op, f.eks. hvordan du håndterer forskellige typer måltider, skift af kanyle og sensor, opdateringer af smartphonen, skift til og fra sommertid, [rejser med AAPS](DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) og sport. Almindelige spørgsmål og svar findes i afsnittet om fejlfinding.

Afsnit **6) [AAPS-fjernfunktioner](./RemoteFeatures/RemoteControl.md)** viser en af de store styrker ved **AAPS**. Der er mange muligheder for at sende kommandoer på afstand til eller bare følge dataene fra **AAPS**. Det er lige så nyttigt for omsorgspersoner, der vil bruge **AAPS** til børn, og for voksne med diabetes, som enten vil følge deres blodsukker (og andre data) mere bekvemt end kun på telefonen (på et ur, i bilen _osv._), eller som ønsker, at deres nærmeste også kan følge dataene. Dette afsnit vejleder også i brugen af Android Auto, så du kan se dine glukoseværdier i bilen.

Afsnit **7) [Wear OS-smarture](./WearOS/BuildingAapsWearOS.md)** giver information og fremgangsmåder til at bruge et Android **Wear OS**-smartur med de særlige **AAPS**-urskiver eller brugerdefinerede urskiver, enten som fjernbetjening til din telefon eller bare som visning.


Afsnit **8) [Vedligeholdelse af AAPS](./Maintenance/ExportImportSettings.md)** handler om, hvordan du eksporterer og sikkerhedskopierer dine indstillinger (det er meget vigtigt, hvis du mister eller ødelægger din telefon), giver de seneste versionsnoter, beskriver, hvordan du opdaterer **AAPS**, og forklarer, hvad der sker, når en version ikke længere får support. Du kan regne med én ny version og 2-3 nødvendige opdateringer om året. Du skal lave disse opdateringer, som med al anden software, fordi små fejl bliver rettet, og **AAPS** bliver forbedret. Der er et særligt afsnit om fejlfinding ved »opdatering« med de almindelige spørgsmål.

Afsnit **9) [Hjælp og fejlfinding](GettingHelp/WhereCanIGetHelp.md)** viser dig de bedste steder at få generel hjælp med **AAPS**. Det er det ene sted at gå hen, når noget ikke virker: [Fejlfinding](GettingHelp/GeneralTroubleshooting.md) samler løsningerne på de mest almindelige problemer efter emne, og [Ofte stillede spørgsmål](UsefulLinks/FAQ.md) besvarer de hyppige spørgsmål. Det er meget vigtigt, så du hurtigt kan komme i kontakt med andre, få svar på spørgsmål og løse de typiske problemer. Mange bruger allerede **AAPS** med succes, men alle har på et tidspunkt et spørgsmål, som de ikke kunne løse selv. Da der er mange brugere, kommer svarene på spørgsmål normalt meget hurtigt, typisk inden for få timer. Vær ikke bange for at bede om hjælp – der findes ingen dumme spørgsmål! Vi opfordrer alle brugere, uanset erfaring, til at stille så mange spørgsmål, som de har brug for, så de kan komme sikkert i gang. Dette afsnit indeholder generel fejlfinding for **AAPS** og **AAPSClient** (en app til at følge med) og forklarer, hvordan du sender dine **AAPS**-data (logfiler) til udviklerne, hvis du mener, at et teknisk problem med **AAPS** skal undersøges.

Afsnit **10)** handler om **[Avancerede AAPS-indstillinger](./AdvancedOptions/FullClosedLoop.md)**, f.eks. hvordan du går fra at bruge **AAPS** som hybrid lukket loop (bolus til måltider _osv._) til fuldt lukket loop (ingen bolus), hvordan du [justerer din profil](./GettingHelp/ProfileTuning.md) og bruger Autotune, og beskriver udviklings- og teknik-tilstande. De fleste brugere klarer sig fint med den almindelige »Master«-version af **AAPS** uden at se på disse muligheder. Dette afsnit er til brugere, som allerede har god kontrol og vil forbedre deres opsætning yderligere.

I afsnit **11) [Sådan støtter du AAPS](SupportingAaps/HowCanIHelp.md)** giver vi information, så du kan støtte dette projekt. Du kan donere penge, udstyr eller ekspertise. Du kan selv foreslå eller lave ændringer i dokumentationen, hjælpe med [oversættelse af dokumentationen](SupportingAaps/Translations.md) og dele dine data via Open Humans-projektet.

Afsnit **12) Ressourcer** indeholder arkiveret eller ekstra dokumentation, bl.a. et underafsnit til [sundhedspersonale](UsefulLinks/ClinicianGuideToAaps.md), som er interesseret i open source-teknologi til kunstig bugspytkirtel som **AAPS**, eller til patienter, der vil dele sådan information med deres behandlere. Emnet bliver også behandlet i introduktionen. Dette afsnit indeholder også flere referencer og ressourcer om diabetes og loop. Det indeholder [Ordliste](./UsefulLinks/Glossary.md), en liste over de forkortelser (eller korte navne), der bruges overalt i **AAPS**. Her finder du f.eks. ud af, hvad forkortelserne ISF eller TT står for.


 ### Vil du gerne i gang med **AAPS**? Læs mere om **AAPS** i [Introduktion til APS og AAPS](Getting-Started/Introduction.md).

```{admonition} SAFETY NOTICE
:class: danger
Sikkerheden i **AAPS** afhænger af sikkerhedsfunktionerne i dit udstyr (telefon, pumpe, CGM). Brug kun en fuldt fungerende FDA/CE-godkendt insulinpumpe og CGM. Brug ikke ødelagte, ændrede eller selvbyggede insulinpumper eller CGM-modtagere. Brug kun originale forbrugsvarer (indstiksapparater, kanyler og insulinreservoirer), som producenten har godkendt til brug med din pumpe og CGM. Brug af utestede eller ændrede forbrugsvarer kan give unøjagtighed og fejl i insulindoseringen og dermed en stor risiko for brugeren. 

Brug ikke **AAPS**, hvis du tager SGLT-2-hæmmere (gliflozin), da de sænker blodsukkeret. Du øger risikoen for diabetisk ketoacidose (DKA) på grund af mindre insulintilførsel og for hypoglykæmi på grund af lavere blodsukker. 
```

```{admonition} Disclaimer
:class: note

- Al information og kode, der beskrives her, er kun til information og undervisning. Brug [Nightscout](https://nightscout.github.io/) og **AAPS** på egen risiko, og brug ikke informationen eller koden til at træffe medicinske beslutninger. Nightscout forsøger i øjeblikket ikke at overholde HIPAA-reglerne om privatliv. 
- Brug af kode fra github.com sker uden garanti eller formel support af nogen art. Læs dette repositorys LICENSE for detaljer.
- Alle produkt- og firmanavne, varemærker, servicemærker, registrerede varemærker og registrerede servicemærker tilhører deres respektive ejere. De bruges kun til information og betyder ikke, at der er en forbindelse til dem, eller at de anbefaler produktet.

**AAPS** har ingen tilknytning til og er ikke godkendt af: [SOOIL](http://www.sooil.com/eng/), [Dexcom](https://www.dexcom.com/), [Accu-Chek, Roche Diabetes Care](https://www.accu-chek.com/), [Insulet](https://www.insulet.com/), [Medtronic](https://www.medtronic.com/), [Diaconn](https://www.diaconn.com/en/index.html), [EOFlow](http://www.eoflow.com/), [MicroTech Medical (Equil)](https://www.microtechmd.com/), [Medtrum](https://www.medtrum.com/), [Senseonics (Eversense)](https://www.senseonics.com/), [i-SENS (CareSens)](https://i-sens.com/), [POCTech](https://poctechcorp.com/en/), [Ottai](https://ottai.com/) eller [Syai](https://www.syai.com/).

```

(index-aaps-documentation-index)=

## AAPS-dokumentationens indeks

### Sådan bruger du denne dokumentation

```{toctree}
:titlesonly:

./NavigateDoc/ChangeLanguageVersion.md
./NavigateDoc/SearchDoc.md
./Maintenance/DocumentationUpdate.md
```

### 1) Kom godt i gang

```{toctree}
./Getting-Started/Introduction.md
./Getting-Started/PreparingForAaps.md
./Getting-Started/ComponentOverview.md
- <./Getting-Started/CompatiblePumps.md>
- <./Getting-Started/CompatiblesCgms.md>
- <./Getting-Started/Phones.md>
- <./Getting-Started/Watches.md>
```

### 2) Byg appen

```{toctree}
./UsefulLinks/DedicatedGoogleAccountForAaps.md
./SettingUpAaps/BuildingAaps.md
- <./SettingUpAaps/BrowserBuild.md>
- <./SettingUpAaps/ComputerBuild.md>
- <./SettingUpAaps/CLIBuild.md>
./SettingUpAaps/TransferringAndInstallingAaps.md
```

### 3) Opsætning af rapporteringsserveren

```{toctree}
./SettingUpAaps/SettingUpTheReportingServer.md
- <./SettingUpAaps/Nightscout.md>
- <./SettingUpAaps/Tidepool.md>
```

### 4) Konfigurer AAPS

```{toctree}
./SettingUpAaps/SetupWizard.md
./SettingUpAaps/YourAapsProfile.md
./SettingUpAaps/ChangeAapsConfiguration.md
- <./SettingUpAaps/ConfigBuilder.md>
- <./SettingUpAaps/Preferences.md>
./SettingUpAaps/CompletingTheObjectives.md
```

### 5) Hverdagen med AAPS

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

### 6) AAPS-fjernfunktioner

```{toctree}
./RemoteFeatures/RemoteMonitoring.md
./RemoteFeatures/FollowingOnly.md
./RemoteFeatures/AndroidAuto.md
./RemoteFeatures/RemoteControl.md
./RemoteFeatures/AapsClient.md
./RemoteFeatures/ClientMasterControl.md
./RemoteFeatures/SMSCommands.md
```

### 7) Wear OS-smarture

```{toctree}
./WearOS/BuildingAapsWearOS.md
./WearOS/WearOsSmartwatch.md
./RemoteFeatures/RemoteControlWearOS.md
./ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md
./ExchangeSiteCustomWatchfaces/index.md
```

### 8) Vedligeholdelse af AAPS

```{toctree}
./Maintenance/ExportImportSettings.md
./Maintenance/ReleaseNotes.md
./Maintenance/V4Changes.md
./Maintenance/UpdateToNewVersion.md
- <./Maintenance/UpdateBrowserBuild.md>
- <./Maintenance/UpdateComputerBuild.md>
./Maintenance/EndOfLife.md
```

### 9) Hjælp og fejlfinding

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

### 10) Avancerede AAPS-indstillinger

```{toctree}
./AdvancedOptions/FullClosedLoop.md
./GettingHelp/ProfileTuning.md
./AdvancedOptions/Autotune.md
./AdvancedOptions/InsulinConcentration.md
./AdvancedOptions/DevBranch.md
./AdvancedOptions/BrowserBuildCherryPick.md
```

### 11) Sådan støtter du AAPS

```{toctree}
./SupportingAaps/HowCanIHelp.md
./SupportingAaps/HowToEditTheDocs.md
./SupportingAaps/Translations.md
./SupportingAaps/StateOfTranslations.md
./SupportingAaps/OpenHumans.md
```

### 12) Ressourcer

```{toctree}
./UsefulLinks/Glossary.md
./UsefulLinks/BackgroundReading.md
./UsefulLinks/ClinicianGuideToAaps.md
```
