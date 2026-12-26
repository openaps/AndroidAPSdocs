# Bine ați venit la documentația AAPS

![imagine](./images/basic-outline-of-AAPS.png)

```{admonition} Latest Release
:class: note

30 noiembrie 2026: Versiunea 4.0.1 este disponibilă. Consultați [Notele de lansare](#latestrelease) pentru a vedea ce este nou și urmați instrucțiunile din [ghidul de actualizare](./Maintenance/UpdateToNewVersion.md) pentru a actualiza.

```

Android APS (**AAPS**) este un program cu sursă deschisă pentru persoanele care trăiesc cu diabet de tip insulino-dependent. Este un sistem de tip pancreas artificial (APS) care rulează pe telefoanele inteligente cu Android. **AAPS** folosește algoritmul software OpenAPS și are ca scop preluarea sarcinilor unui pancreas adevărat; menținerea nivelului de zahăr din sânge în limite sănătoase prin utilizarea de doze automate de insulină. Pentru a folosi **AAPS**, aveți nevoie de **trei** dispozitive compatibile: **(1)** un telefon Android, **(2)** un monitor continuu al glicemiei (CGM) și **(3)** o pompă de insulină aprobată FDA/CE. Puteți adăuga și **(4)** servicii cloud pentru a controla **AAPS** de la distanță, pentru a vă partaja datele și a le stoca pe un server de raportare, precum și **(5)** un ceas inteligent.

Această documentație explică cum se configurează și se folosește **AAPS**. Puteți naviga prin documentația **AAPS** fie din meniul din stânga (și cu ajutorul funcției **Căutare în documentație**), fie folosind [indexul](#index-aaps-documentation-index) de la finalul acestei pagini.

## Prezentare generală a documentației AAPS

Secțiunea **1) Primii pași**: pagina [Introducere în APS și AAPS](Getting-Started/Introduction.md) explică ideea generală a ceea ce trebuie să facă un sistem de pancreas artificial (APS). Acesta subliniază informațiile generale ale sistemului de tip buclă închisă, de ce **AAPS** a fost dezvoltat, compară **AAPS** cu alte sisteme, și adresează problematica de siguranță. Vă dă sugestii despre cum să vorbiți cu medicul curant despre **AAPS**, explică de ce trebuie să construiți aplicația **AAPS** singur/ă în loc să o descărcați pur și simplu, și oferă o privire de ansamblu despre conectivitatea tipică a sistemului **AAPS**. De asemenea abordează tematica accesibilității și discută despre cine ar putea să beneficieze de pe urma **AAPS**.

[Pregătirea pentru AAPS](./Getting-Started/PreparingForAaps.md) oferă mai multe detalii despre elementele ce țin de siguranță, și despre telefoanele, senzorii de monitorizare continuă a glicemiei (CGM) și pompele de insulină compatibile cu **AAPS**. Oferă o privire de ansamblu despre procesul prin care veți trece, și oferă o cronologie aproximativă pentru obținerea unei funcționalități complete **AAPS**. Această secțiune vă pregătește din punct de vedere tehnic să vă puneți la punct configurarea **AAPS** cât mai repede și eficient posibil. Subsecțiunea [CGM-uri compatibile](./Getting-Started/CompatiblesCgms.md) explică cum să vă optimizați configurarea CGM și ce opțiuni de netezire sunt cele mai bune.

Acum că aveți o înțelegere solidă a procesului, puteți începe să faceți sistemul de buclă închisă **AAPS**.

Secțiunea **2) Construirea aplicației** explică de ce trebuie să construiți singur aplicația **AAPS**, în loc să o descărcați pur și simplu, și vă ghidează pas cu pas prin [construirea ei](./SettingUpAaps/BuildingAaps.md) (într-un browser, cu Android Studio sau din linia de comandă), apoi prin transferul și instalarea ei pe telefon. Începe cu un pas opțional: configurarea unui [cont Google special](./UsefulLinks/DedicatedGoogleAccountForAaps.md) pentru păstrarea versiunilor construite și a copiilor de rezervă. Explică și [verificarea dezvoltatorilor Android](#android-developer-verification), o schimbare pe care Google o introduce din septembrie 2026 și care afectează modul de instalare a aplicațiilor construite chiar de utilizator.

Secțiunea **3) Configurarea serverului de raportare** prezintă alegerea și [configurarea serverului de raportare](./SettingUpAaps/SettingUpTheReportingServer.md) (Nightscout sau Tidepool), astfel încât să vă puteți examina și partaja datele.

Secțiunea **4) [Configurarea AAPS](./SettingUpAaps/SetupWizard.md)** prezintă configurarea aplicației **AAPS** cu ajutorul asistentului de configurare, conectarea ei la aplicația CGM și la o pompă de insulină reală sau virtuală, precum și conectarea **AAPS** la serverul de raportare. Apoi vi se prezintă tot ce poate face **AAPS**, printr-un proces sigur, atent dozat, pas cu pas. Astfel vă asigurați că dumneavoastră (sau copilul dumneavoastră) vă familiarizați bine și vă simțiți confortabil cu toate nivelurile și configurațiile de meniu, înainte de a trece la faza următoare, numită de obicei următorul „obiectiv”. Continuați astfel până când aveți destulă experiență pentru a începe să folosiți opțiunile mai avansate ale aplicației. Aceste Obiective sunt special concepute astfel încât să deblocheze treptat mai multe posibilități din cadrul **AAPS** și să treacă de la Bucla Deschisă la Bucla Închisă.

Secțiunea **5) [Viața zilnică cu AAPS](./DailyLifeWithAaps/AapsScreens.md)** prezintă funcțiile principale ale **AAPS**, pentru a vă ajuta să folosiți (și să personalizați) **AAPS**. Aceasta include înțelegerea ecranelor, a carbohidraților activi (COB), a sensibilității, ISF dinamic, schimbarea de profil, ținte temporare, carbohidrați extinși (sau eCarbs), automatizări și [revizuirea datelor dumneavoastră](./Maintenance/Reviewing.md) în istoric și în statistici. Tratează și subiecte frecvente, precum gestionarea diferitelor tipuri de mese, schimbarea canulei și a senzorului, actualizările telefonului, trecerea la ora de vară sau de iarnă, [călătoriile cu AAPS](DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) și sportul. Întrebările obișnuite și răspunsurile sunt localizate în secțiunea de depanare.

Secțiunea **6) [Funcțiile AAPS de la distanță](./RemoteFeatures/RemoteControl.md)** prezintă unul dintre marile puncte forte ale **AAPS**. Există o gamă largă de posibilități pentru trimiterea de la distanță a comenzilor către sau pur și simplu urmărirea datelor din **AAPS**. Acest lucru este la fel de util pentru îngrijitorii care doresc să folosească **AAPS** pentru minori, și pentru adulții cu diabet, care fie doresc să își monitorizeze mai ușor nivelurile de zahăr (și alte metrice) și pe alte dispozitive (pe ceas, în mașină _șamd_) decât pe telefon, sau care au persoane apropiate care doresc să-i monitorizeze. Acestă secțiune oferă, de asemenea, ghidaj pentru utilizarea Android Auto astfel încât să puteți vedea nivelurile glicemiei în autoturism.

Secțiunea **7) [Ceasuri inteligente Wear OS](./WearOS/BuildingAapsWearOS.md)** oferă informații și proceduri pentru a folosi un ceas inteligent Android **Wear OS** cu fețele de ceas dedicate **AAPS** sau cu fețe de ceas personalizate, fie ca telecomandă pentru telefon, fie doar ca indicator de afișare.


Secțiunea **8) [Mentenanța AAPS](./Maintenance/ExportImportSettings.md)** explică cum se exportă și se salvează setările (foarte important în cazul în care vă pierdeți sau vă stricați telefonul), prezintă notele ultimei versiuni, detaliază cum se actualizează **AAPS** și explică ce se întâmplă când o versiune ajunge la sfârșitul duratei de viață. Te poți aștepta la o nouă versiune și 2-3 actualizări necesare pe an. Este necesar să faci aceste actualizări ca în cazul tuturor aplicațiilor software, deoarece erorile minore sunt eliminate, și apar îmbunătățiri ale **AAPS**. Există o secțiune dedicată depanării aspectelor ce țin de "actualizare" cu întrebările comune.

Secțiunea **9) [Ajutor și depanare](GettingHelp/WhereCanIGetHelp.md)** vă îndrumă către cele mai bune locuri unde puteți găsi ajutor general pentru **AAPS**. Este locul unde mergeți când ceva nu funcționează: centrul [Depanare](GettingHelp/GeneralTroubleshooting.md) adună, pe teme, soluțiile pentru cele mai frecvente probleme, iar pagina [FAQ](UsefulLinks/FAQ.md) răspunde la întrebările frecvente. Acest lucru e foarte important pentru a putea intra în contact cu ceilalți cât mai repede posibil, pentru a clarifica întrebările și a rezolva capcanele obișnuite. O mulțime de persoane deja folosesc **AAPS** cu succes, dar cu toții avem la un moment dat o întrebare pe care nu o putem rezolva singuri. Datorită numărului mare de utilizatori, timpii de răspuns ai întrebărilor sunt de obicei foarte rapizi, de obicei doar câteva ore. Nu-ți face griji în legătură cu cerutul de ajutor, nu există nicio întrebare care să fie proastă! Încurajăm utilizatorii de orice/toate nivelurile de experiență să pună cât de multe întrebări sunt de părere că este necesar pentru a-i ajuta să pună în funcțiune sistemul în condiții de siguranță. Această secțiune include depanarea generală pentru **AAPS** și **AAPSClient** (o aplicație companion de urmărire) precum și explicarea felului în care se trimit datele **AAPS** (jurnalele) către dezvoltatori pentru investigații, dacă crezi că există o problemă tehnică cu **AAPS** ce necesită inspecție.

Secțiunea **10)** tratează **[Opțiuni avansate AAPS](./AdvancedOptions/FullClosedLoop.md)**, cum ar fi trecerea de la utilizarea **AAPS** în buclă hibrid-închisă (bolusare pentru mese _etc._) la bucla complet închisă (fără bolusare), cum să [ajustați profilul](./GettingHelp/ProfileTuning.md) și să folosiți Autotune, precum și detalii despre modurile de dezvoltare și de inginerie. Majoritatea utilizatorilor se descurcă bine cu versiunea principală sau "Master" de **AAPS** fără să se mai uite la aceste opțiuni, această secțiune este pentru utilizatorii care au deja un control bun și caută să își îmbunătățească în continuare configurarea.

În secțiunea **11) [Cum să susțineți AAPS](SupportingAaps/HowCanIHelp.md)** găsiți informații despre cum puteți sprijini acest proiect. Puteți dona bani, echipamente sau expertiză. Puteți sugera sau face chiar dumneavoastră modificări în documentație, puteți ajuta la [traducerea documentației](SupportingAaps/Translations.md) și vă puteți dona datele prin proiectul Open Humans.

Secțiunea **12) Resurse** conține documentație arhivată sau suplimentară, inclusiv o subsecțiune pentru [medici](UsefulLinks/ClinicianGuideToAaps.md) interesați de tehnologia de pancreas artificial cu sursă deschisă, cum este **AAPS**, sau pentru pacienții care doresc să împărtășească astfel de informații cu medicii lor; acest subiect este tratat și în introducere. Mai multe referințe și resurse pentru diabet și sisteme buclă închisă sunt conținute, de asemenea, în această secțiune. Include [Glosarul](./UsefulLinks/Glossary.md), o listă cu acronimele (sau denumirile scurte) folosite în **AAPS**. Aici trebuie venit pentru a afla ce înseamnă termenii ISF sau TT, spre exemplu.


 ### Doriți să începeți cu **AAPS**? Citiți mai multe despre **AAPS** în [Introducere](Getting-Started/Introduction.md).

```{admonition} SAFETY NOTICE
:class: pericol
Siguranța **AAPS** se bazează pe caracteristicile de siguranță ale hardware-ului dumneavoastră (telefon, pompă, CGM). Utilizați numai o pompă de insulină și un senzor de monitorizare continuă a glicemiei (CGM) care sunt complet funcționale și aprobate de către FDA/CE. Nu utilizați echipamente, pompe de insulină și CGM, stricate, modificate sau auto-construite. Utilizați doar materialele consumabile originale (inseratoare, canule și rezervoare de insulină) aprobate de către producător pentru a fi utilizate cu pompa și cu senzorul dumneavoastră. Utilizarea unor materiale netestate sau modificate poate cauza inexactitate și erori în dozarea insulinei, ceea ce duce la riscuri semnificative pentru utilizator. 

Nu utilizați **AAPS** dacă iei inhibitori SGLT-2 (glifozine), deoarece aceștia scad concentrația de zahăr din sânge. Creșteți riscul de cetoacidoză diabetică (DKA) din cauza administrării reduse de insulină și riscul de hipoglicemie din cauza scăderii nivelului de zahăr din sânge. 
```

```{admonition} Disclaimer
:class: note

- Toate informațiile și codul descrise aici sunt destinate exclusiv scopurilor informative și educaționale. Folosiți [Nightscout](https://nightscout.github.io/) și **AAPS** pe propriul risc, și nu utilizați informațiile sau codul pentru a lua decizii medicale. În prezent, Nightscout nu face nicio încercare de respectare a confidențialității HIPAA. 
- Folosirea codului de pe github.com este fără garanție sau suport formal de orice fel. Vă rugăm să examinați fișierul LICENSE al acestui depozit pentru mai multe detalii.
- Toate numele produselor și firmelor, mărcile comerciale, mărcile de serviciu, mărcile înregistrate și mărcile de serviciu înregistrate sunt proprietatea titularilor lor. Utilizarea lor este în scop informativ și nu implică nicio afiliere sau aprobare din partea acestora.

**AAPS** nu are nicio legătură cu și nu este susținut de: [SOOIL](http://www.sooil.com/eng/), [Dexcom](https://www.dexcom.com/), [Accu-Chek, Roche Diabetes Care](https://www.accu-chek.com/), [Insulet](https://www.insulet.com/), [Medtronic](https://www.medtronic.com/), [Diaconn](https://www.diaconn.com/en/index.html), [EOFlow](http://www.eoflow.com/), [MicroTech Medical (Equil)](https://www.microtechmd.com/), [Medtrum](https://www.medtrum.com/), [Senseonics (Eversense)](https://www.senseonics.com/), [i-SENS (CareSens)](https://i-sens.com/), [POCTech](https://poctechcorp.com/en/), [Ottai](https://ottai.com/) sau [Syai](https://www.syai.com/).

```

(index-aaps-documentation-index)=

## Indexul documentației AAPS

### Utilizarea acestei documentații

```{toctree}
:titlesonly:

./NavigateDoc/ChangeLanguageVersion.md
./NavigateDoc/SearchDoc.md
./Maintenance/DocumentationUpdate.md
```

### 1) Primii pași

```{toctree}
./Getting-Started/Introduction.md
./Getting-Started/PreparingForAaps.md
./Getting-Started/ComponentOverview.md
- <./Getting-Started/CompatiblePumps.md>
- <./Getting-Started/CompatiblesCgms.md>
- <./Getting-Started/Phones.md>
- <./Getting-Started/Watches.md>
```

### 2) Construirea aplicației

```{toctree}
./UsefulLinks/DedicatedGoogleAccountForAaps.md
./SettingUpAaps/BuildingAaps.md
- <./SettingUpAaps/BrowserBuild.md>
- <./SettingUpAaps/ComputerBuild.md>
- <./SettingUpAaps/CLIBuild.md>
./SettingUpAaps/TransferringAndInstallingAaps.md
```

### 3) Configurarea serverului de raportare

```{toctree}
./SettingUpAaps/SettingUpTheReportingServer.md
- <./SettingUpAaps/Nightscout.md>
- <./SettingUpAaps/Tidepool.md>
```

### 4) Configurarea AAPS

```{toctree}
./SettingUpAaps/SetupWizard.md
./SettingUpAaps/YourAapsProfile.md
./SettingUpAaps/ChangeAapsConfiguration.md
- <./SettingUpAaps/ConfigBuilder.md>
- <./SettingUpAaps/Preferences.md>
./SettingUpAaps/CompletingTheObjectives.md
```

### 5) Viața de zi cu zi cu AAPS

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

### 6) Funcțiile AAPS de la distanță

```{toctree}
./RemoteFeatures/RemoteMonitoring.md
./RemoteFeatures/FollowingOnly.md
./RemoteFeatures/AndroidAuto.md
./RemoteFeatures/RemoteControl.md
./RemoteFeatures/AapsClient.md
./RemoteFeatures/ClientMasterControl.md
./RemoteFeatures/SMSCommands.md
```

### 7) Ceasuri inteligente Wear OS

```{toctree}
./WearOS/BuildingAapsWearOS.md
./WearOS/WearOsSmartwatch.md
./RemoteFeatures/RemoteControlWearOS.md
./ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md
./ExchangeSiteCustomWatchfaces/index.md
```

### 8) Mentenanța AAPS

```{toctree}
./Maintenance/ExportImportSettings.md
./Maintenance/ReleaseNotes.md
./Maintenance/V4Changes.md
./Maintenance/UpdateToNewVersion.md
- <./Maintenance/UpdateBrowserBuild.md>
- <./Maintenance/UpdateComputerBuild.md>
./Maintenance/EndOfLife.md
```

### 9) Ajutor & depanare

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

### 10) Opțiuni avansate AAPS

```{toctree}
./AdvancedOptions/FullClosedLoop.md
./GettingHelp/ProfileTuning.md
./AdvancedOptions/Autotune.md
./AdvancedOptions/InsulinConcentration.md
./AdvancedOptions/DevBranch.md
./AdvancedOptions/BrowserBuildCherryPick.md
```

### 11) Cum să susțineți AAPS

```{toctree}
./SupportingAaps/HowCanIHelp.md
./SupportingAaps/HowToEditTheDocs.md
./SupportingAaps/Translations.md
./SupportingAaps/StateOfTranslations.md
./SupportingAaps/OpenHumans.md
```

### 12) Resurse

```{toctree}
./UsefulLinks/Glossary.md
./UsefulLinks/BackgroundReading.md
./UsefulLinks/ClinicianGuideToAaps.md
```
