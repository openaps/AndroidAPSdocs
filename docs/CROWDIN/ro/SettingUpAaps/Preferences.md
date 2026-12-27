# Setări

În **AAPS** v4, preferințele se găsesc pe ecranul **Setări**. Există trei căi de a ajunge la ele — consultați [Modificarea configurației AAPS](../SettingUpAaps/ChangeAapsConfiguration.md) pentru detalii:

1. Apăsați pictograma **Setări** (roată) din colțul din dreapta sus al ecranului principal: toate setările, grupate în secțiuni care se extind.
2. În **Configurație**, apăsați „**Setări**” sub un modul activ: doar setările acelui modul.
3. Folosiți **bara de căutare** din partea de sus a ecranului principal: începeți pur și simplu să scrieți o parte din textul căutat. Aceasta găsește setări individuale (chiar și pe cele care nu sunt vizibile pe ecranul Setări), dialoguri și documentație.

![Rezultatele căutării pentru "țintă"](../images/preferences/settings_search.png)

- **Secțiunile** se deschid și se închid apăsându-le. Secțiunile pe care le vedeți depind de modulele activate și de [Modul simplu](#preferences-simple-mode).

![Ecranul Setări, cu secțiunile sale extensibile](../images/v4/Configuration/settings_overview.png)

```{contents}
:backlinks: entry
:depth: 2
```

(Preferences-general)=
## General

![Setări > General](../images/preferences/settings_general.png)

**Unități**

- Setați unitățile la mmol/L sau mg/dL, în funcție de preferința dumneavoastră.

**Limbă**

- Implicit, **AAPS** urmează limba telefonului (recomandat).

- Dacă doriți **AAPS** într-o altă limbă decât cea a telefonului, alegeți-o aici. Pe Android 13 și versiuni mai noi, **AAPS** o înregistrează în Android ca limbă proprie a aplicației, astfel încât toate ecranele lui, ecranul principal, widgeturile și modul de scriere a numerelor o urmează.
- Setarea se numește întotdeauna **Language**, iar fiecare limbă este afișată cu numele ei în limba respectivă (de exemplu *Deutsch*, *Français* sau *Polski*). Astfel vă puteți găsi din nou limba, chiar și când **AAPS** este setat pe o limbă pe care nu o puteți citi.

- Când schimbați limba, textele **AAPS** trec imediat în noua limbă. Dacă unele texte arată în continuare limba veche, reporniți **AAPS**.
- Pe Android 12 această setare nu este afișată: **AAPS** folosește întotdeauna limba telefonului.
- Setare ascunsă în [modul simplu](#preferences-simple-mode).

(preferences-simple-mode)=

**Mod simplu**

**Modul simplu** este activat implicit când instalați prima dată **AAPS**. În **modul simplu**, o parte importantă a setărilor este ascunsă, iar preferințele sunt înlocuite cu valori predefinite. Ar trebui să dezactivați modul simplu după ce vă familiarizați cu interfața și setările **AAPS**.

Cât timp Modul simplu ascunde ceva într-o listă de setări, un banner din partea de sus a listei spune „*Modul simplu este activat, astfel încât unele setări sunt ascunse*”. Apăsați bannerul pentru a ajunge la comutatorul din **General**.

**Suport pentru concentrația insulinei**

- Activează suportul pentru diferite concentrații de insulină (U50, U200, ...). Activați această opțiune doar dacă folosiți cu adevărat o altă concentrație decât U100 și citiți cu atenție avertismentele.
- Setare ascunsă în [modul simplu](#preferences-simple-mode).

**Păstrați ecranul aprins**

- Forțează Android să țină ecranul aprins tot timpul. Acest lucru este folositor pentru prezentări șamd. Dar consumă repede bateria. Ca urmare e recomandabil sa conectați telefonul inteligent la un încărcător.

**Nume instanță**

- Numele persoanei care folosește acest telefon. Distinge această instanță **AAPS** în rapoarte și în sincronizare, de exemplu dacă doi copii cu diabet de tip 1 din familia dumneavoastră folosesc **AAPS**.
- Este folosit în numele fișierelor de setări exportate.
- Afișat în [Dual Watchface](../WearOS/WearOsSmartwatch.md).

(Preferences-skin)=
### Piele

Selecția de teme (skin) din **AAPS** 3.x (Original, Rezoluție joasă, Afișaj mare...) nu mai există în **AAPS** 4. Noua interfață se adaptează automat ecranului dumneavoastră, iar schema de culori poate fi schimbată în [Aspect](#preferences-appearance).

(preferences-appearance)=
## Aspect

![Setări > Aspect](../images/preferences/settings_appearance.png)

(Preferences-range-for-visualization)=
### Intervalul pentru vizualizare

Alegeți limitele superioară și inferioară pentru graficul glicemiei de pe ecranul principal al **AAPS** și de pe ceasul inteligent. Este doar pentru vizualizare, nu este intervalul țintă al glicemiei. Exemplu: 70 - 180 mg/dL sau 3,9 - 10 mmol/L

(Preferences-show-notes-field-in-treatments-dialogs)=
### Afișați notele în dialoguri

Oferă posibilitatea sa adaugi texte scurte la tratament (ajutor la bolusare, carbohidrați, insulină...)

Setare ascunsă în [modul simplu](#preferences-simple-mode).

### Schema de culori a aplicației

Alegeți între tema luminoasă, tema întunecată sau urmărirea setării sistemului telefonului.

(Preferences-protection)=
## Protecție

![Setări > Protecție](../images/preferences/settings_protection.png)

Indiferent de protecția aleasă (parolă personalizată, PIN sau biometrică), solicitarea acceptă și **parola principală**. Dacă uitați o parolă personalizată sau un PIN, introduceți în schimb parola principală.

O parolă personalizată sau un PIN pe care nu le-ați setat niciodată contează ca lipsă de protecție: **AAPS** nu le cere.

(Preferences-master-password)=
### Parola principală

Obligatorie pentru a putea [exporta setările](../Maintenance/ExportImportSettings.md), deoarece acestea sunt criptate începând cu versiunea 2.7.

Dacă ați uitat parola principală, consultați [Cum resetez parola principală?](#FAQ-reset-master-password)

**Protecția biometrică poate să nu funcționeze pe telefoanele OnePlus. Aceasta este o problemă cunoscută a OnePlus pe unele telefoane.**

![Setați parola principală](../images/preferences/master_password_dialog.png)

(Preferences-settings-protection)=
### Protecție setări

- Protejați-vă setările cu o parolă sau cu autentificarea biometrică a telefonului (de exemplu [copilul folosește **AAPS**](../RemoteFeatures/RemoteMonitoring.md)). Dacă activați această funcție, vi se va cere autentificarea de fiecare dată când doriți să accesați orice vizualizare legată de Setări.

- Ecranele de gestionare (**Profil**, **Setări insulină**, **Țintă temporară**, **Asistent Rapid**) se deschid apoi **doar pentru citire**. Puteți totuși activa sau folosi o înregistrare, dar adăugarea, editarea, clonarea și ștergerea sunt ascunse până când vă deblocați setările. Consultați [Protecția setărilor blochează acum și ecranele de gestionare](#v4changes-read-only-management).

- Parola personalizată trebuie folosită dacă doriți să folosiți parola principală doar pentru securizarea [setărilor exportate](../Maintenance/ExportImportSettings.md) și să folosiți una diferită pentru editarea setărilor.

- Dacă folosiți o parolă personalizată, apăsați pe rândul „Parolă setări” pentru a seta parola, așa cum este descris [mai sus](#Preferences-master-password).

### Protecție aplicație

Dacă aplicația este protejată, trebuie să introduceți parola sau să folosiți autentificarea biometrică a telefonului pentru a deschide **AAPS**, și din nou când reveniți la ea după [timpul de expirare a protecției](#Preferences-password-and-pin-retention). Până când faceți acest lucru, ecranul rămâne acoperit: glicemia, IOB și graficele nu pot fi citite în spatele solicitării.

Dacă anulați solicitarea sau autentificarea eșuează, **AAPS** afișează *Autorizarea a eșuat* și își închide ecranul. Aplicația rulează în continuare în fundal, dacă a fost deschisă cu succes înainte.

### Protecție bolus

- Protecția bolusului poate fi utilă dacă **AAPS** este folosit de un copil mic și [bolusați prin SMS](../RemoteFeatures/SMSCommands.md).

- **Protecția bolusului** poate fi selectată doar după ce este setată **Protecția setărilor** (nivelul 2).

- În exemplul de mai jos, protecția bolusului folosește **Parola principală**: **AAPS** o cere înainte de a deschide un dialog de tratament, cum ar fi **Insulină**. Cu **Biometric**, dacă autentificarea biometrică nu funcționează, puteți introduce în schimb parola principală.

![Mesajul Autentificarea este obligatorie, care cere parola principală](../images/preferences/bolus_protection_prompt.png)

(Preferences-password-and-pin-retention)=
### Păstrarea parolei și a PIN-ului

**Timpul de expirare a protecției** definește cât timp (în secunde) rămân deblocate funcțiile de setări sau de bolus după ce ați introdus cu succes parola.

## Siguranța tratamentului

![Setări > Siguranță](../images/preferences/settings_safety.png)

(preferences-patient-type)=
### Vârsta pacientului

- Limitele de siguranță sunt stabilite în baza vârstei selectate în această setare.
- Dacă începeți să vă loviți de aceste limite dure (cum ar fi bolusul maxim) este timpul să vă mutați cu un pas mai sus.
- Nu este o idee bună să alegeți o vârstă mai mare decât cea reală, deoarece poate duce la supradozare dacă introduceți o valoare greșită în dialogul de insulină (de exemplu, dacă omiteți separatorul zecimal).
- Dacă doriți să cunoașteți valorile reale ale acestor limite de siguranță codate dur, derulați până la funcția de algoritm pe care o folosiți, pe [această pagină](../DailyLifeWithAaps/KeyAapsFeatures.md).

(Preferences-maximum-bolus)=
### Bolus maxim

- Definește cantitatea maximă de insulină bolus, în unități de insulină, pe care **AAPS** are voie să o administreze deodată.
- Această setare are rațiunea de a fi o limită de siguranță pentru a preveni administrarea unor bolusuri masive, datorită unor greșeli de introducere sau din eroarea utilizatorului.
- Se recomandă să setați o valoare rezonabilă, care corespunde aproximativ cantității maxime de insulină bolus de care ați putea avea vreodată nevoie pentru o masă sau pentru o doză de corecție.
- Restricția este, de asemenea, aplicată și rezultatele calculatorului de bolus.

### Maximul de carbohidrați permis

- Definește cantitatea maximă de carbohidrați, în grame, pentru care calculatorul de bolus **AAPS** are voie să dozeze.
- Această setare are rațiunea de a fi o limită de siguranță pentru a preveni administrarea unor bolusuri masive, datorită unor greșeli de introducere sau din eroarea utilizatorului.
- Se recomandă să stabiliți această setare la o valoare de bun simț, care să corespundă, în linii mari, cantității maxime de carbohidrați pe care ați putea-o ingera la o masă.

## Sursă glicemie

Setările [sursei de glicemie](#Config-Builder-bg-source) selectate apar ca o secțiune separată. De exemplu, cu **Glicemie xDrip+**:

![Setări > Glicemie xDrip+](../images/preferences/settings_xdrip.png)

- **Înregistrați schimbarea senzorului**: creează automat un eveniment de terapie de schimbare a senzorului când senzorul este introdus.

## Ecranul principal

În **AAPS** 3.x aceste setări erau grupate într-o secțiune „Overview”. În **AAPS** 4 ele se configurează direct din elementele ecranului principal cărora le aparțin.

(Preferences-buttons)=
### Butoanele Lansare rapidă

Definiți ce butoane de acțiune sunt vizibile pe ecranul principal: apăsați mica **roată** din centrul de jos al ecranului principal („Configurați Lansarea Rapidă”) și **adăugați** acțiunile la care doriți acces rapid (tratamente, acțiuni CGM, înregistrări în careportal...).

![Configurați Lansarea Rapidă](../images/preferences/quicklaunch_config.png)

(Preferences-quick-wizard)=
### Asistent Rapid

Creați butoane personalizate pentru anumite mese sau gustări standard, care vor fi afișate pe ecranul principal. Util pentru mesele standard consumate frecvent.

Pentru fiecare buton definiți carbohidrații și metoda de calcul pentru bolus. Apoi definiți în ce interval de timp va fi vizibil butonul pe ecranul principal - doar un buton pe interval. Butonul nu va fi vizibil în afara intervalului de timp specificat sau dacă aveți suficient IOB pentru a acoperi carbohidrații definiți în butonul Asistent Rapid. Dacă specificați ore diferite pentru mesele diferite, veți avea întotdeauna pe ecranul principal butonul potrivit pentru masa standard, în funcție de ora din zi.

Pentru a gestiona presetările Asistentului Rapid, scrieți „Asistent Rapid” în bara de căutare a ecranului principal și deschideți **Asistent Rapid - Gestionați presetările asistentului rapid**.

Dacă apăsați butonul Asistent Rapid, **AAPS** va calcula și va propune un bolus pentru acei carbohidrați, pe baza raporturilor dumneavoastră actuale (ținând cont de glicemie sau de insulina activă, dacă sunt configurate).

Propunerea trebuie confirmată înainte de a se administra insulină.

(Preferences-default-temp-targets)=
### Ținte temporare implicite

[Țintele temporare (TT)](../DailyLifeWithAaps/TempTargets.md) vă permit să schimbați ținta glicemiei pentru o anumită perioadă de timp. Când setați o TT implicită, vă puteți schimba ușor ținta pentru activitate fizică, mănânc în curând etc.

Apăsați **intervalul țintă** de pe ecranul principal pentru a deschide ecranul **Țintă temporară**. Glisați printre cardurile presetate (Mănânc în curând, Exercițiu fizic, Hipo) și schimbați ținta și durata fiecărei presetări în **Setări presetare**. Valorile prestabilite sunt:

* Mănânc în curând: țintă 90 mg/dL / 5,0 mmol/L, durată 45 min
* Exercițiu fizic: țintă 140 mg/dL / 7,8 mmol/L, durată 90 min
* Hipo: țintă 160 mg/dL / 8,9 mmol/L, durată 60 min

![Presetări de țintă temporară](../images/preferences/temp_target_presets.png)

Aflați cum să [activați țintele temporare aici](#TempTargets-where-can-i-select-a-temp-target).

### Umplere/Amorsare cantități standard de insulină

Dacă doriți să umpleți tubul sau să amorsați canula prin **AAPS**, puteți face acest lucru cu butoanele **Amorsare/Umplere** din panoul de stare extins al ecranului principal.

Cantitățile implicite ale celor trei butoane de umplere pot fi definite în setările **Amorsare/Umplere**, în funcție de lungimea cateterului dumneavoastră. Scrieți „amorsare” în bara de căutare a ecranului principal pentru a le deschide.

![Cantități standard Amorsare/Umplere](../images/preferences/settings_prime_fill.png)

(Preferences-status-lights)=
### Lumini de stare

Luminile de stare oferă un avertisment vizual pentru:

- Vechime senzor
- Vechimea insulinei (de câte zile este utilizat rezervorul)
- Nivelul rezervorului (unități)
- Vechime canulă
- Vechime baterie pompă
- Nivel baterie pompă (%)

Dacă pragul de avertizare este depășit, valorile vor fi afișate în galben. Dacă pragul critic este depășit, valorile vor fi afișate în roșu.

Pentru a schimba pragurile, extindeți panoul de stare de pe ecranul principal (săgeata din dreapta rândului de stare) și apăsați mica pictogramă **Setări** de lângă „Stare”:

![Lumini de stare](../images/preferences/status_lights.png)

Apăsați un element (**Canulă**, **Insulină**, **Senzor** sau **Baterie pompă**) pentru a deschide pragurile lui de avertizare și critice:

![Pragurile luminilor de stare pentru canulă](../images/preferences/status_lights_cannula.png)

Ultima opțiune vă permite să importați aceste setări din Nightscout, dacă sunt definite acolo. Consultați [documentația Nightscout](https://nightscout.github.io/nightscout/setup_variables/#age-pills) pentru mai multe informații.

(Preferences-deliver-this-part-of-bolus-wizard-result)=
### Setările asistentului de bolusare

Scrieți „bolus” în bara de căutare a ecranului principal pentru a deschide setările **Asistent bolusare**:

![Setările asistentului de bolusare](../images/preferences/settings_bolus_wizard.png)

**Procentaj bolus** setează [procentul implicit](#AapsScreens-section-j) din bolusul calculat când folosiți asistentul de bolusare.

Valoarea implicită este 100%: fără corecție. Chiar dacă setați aici o altă valoare, o puteți schimba de fiecare dată când folosiți asistentul de bolusare. Dacă această setare este 75 % și ar fi trebuit să faceți un bolus de 10 U, asistentul de bolusare va propune un bolus pentru masă de numai 7,5 unități.

Când folosiți [SMB](#objectives-objective9), mulți oameni nu fac bolus pentru masă cu 100% din insulina necesară, ci doar cu o parte din ea (de exemplu 75 %) și lasă SMB cu UAM (detectarea meselor nedeclarate) să facă restul. Folosirea aici a unei valori sub 100% poate fi utilă:
* pentru persoanele cu digestie lentă: administrarea întregului bolus dintr-o dată poate provoca hipoglicemie, deoarece insulina acționează mai repede decât digestia.
* pentru a lăsa mai mult loc ca **AAPS** să gestioneze singur **creșterea glicemiei**. În ambele cazuri, **AAPS** va compensa partea lipsă a bolusului cu SMB-uri, dacă și când consideră că este adecvat.

**Utilizați calculatorul de bolus**

Când este activat, dacă folosiți asistentul de bolusare în hiperglicemie, veți primi un avertisment care vă întreabă dacă doriți să faceți un pre-bolus și să mâncați mai târziu, când **glicemia** revine în țintă.

(Preferences-advanced-settings-overview)=
### Superbolus

Opțiunea Superbolus din **AAPS** 3.x nu este disponibilă ca setare în **AAPS** 4.

## Buclă

Consultați [Ecranele AAPS > Ecranul principal > Stare buclă](#AapsScreens-loop-status) pentru a schimba acum modul buclei.

(Preferences-minimal-request-change)=
### Schimbare minimă în modul deschis

Când folosiți **Buclă deschisă**, veți primi notificări de fiecare dată când **AAPS** recomandă ajustarea ratei bazale. Pentru a reduce numărul de notificări, puteți fie să folosiți un [interval țintă al glicemiei mai larg](#profile-glucose-targets), fie să măriți procentul setării „**Schimbare minimă în modul deschis**”. Aceasta definește modificarea relativă necesară pentru a declanșa o notificare.

![Setări > Buclă](../images/preferences/settings_loop.png)

## Asistent avansat la masă (AMA) sau Super Micro bolus (SMB)

În funcție de setările din [Configurație > APS](../SettingUpAaps/ConfigBuilder.md), puteți alege între doi algoritmi:

- [Asistent avansat la masă (OpenAPS AMA)](#Open-APS-features-advanced-meal-assist-ama) - starea algoritmului în 2017
- [Super Micro Bolus (OpenAPS SMB)](#Open-APS-features-super-micro-bolus-smb) - cel mai recent algoritm, recomandat începătorilor

Începând cu [**AAPS** versiunea 3.3](#version3300), funcția [ISF dinamic](../DailyLifeWithAaps/DynamicISF.md) a fost mutată în OpenAPS SMB.

### OpenAPS AMA

Toate setările pentru OpenAPS AMA sunt descrise în secțiunea dedicată din [Funcții cheie AAPS > Asistent avansat la masă (AMA)](#Open-APS-features-advanced-meal-assist-ama).

(Preferences-openaps-smb-settings)=
### OpenAPS SMB

Toate setările pentru OpenAPS SMB sunt descrise în secțiunea dedicată din [Funcții cheie AAPS > Super Micro Bolus (SMB)](#Open-APS-features-super-micro-bolus-smb).

Lista setărilor pe care le vedeți depinde de progresul dumneavoastră în [Obiective](../SettingUpAaps/CompletingTheObjectives.md) și de [Modul simplu](#preferences-simple-mode). La o instalare nouă este afișat doar **Utilizați sensibilitatea dinamică**. După ce obiectivele sunt îndeplinite, secțiunea arată astfel:

![Setări > OpenAPS SMB, prima parte](../images/preferences/settings_openaps_smb_1.png)

![Setări > OpenAPS SMB, opțiuni SMB](../images/preferences/settings_openaps_smb_2.png)

![Setări > OpenAPS SMB, UAM și carbohidrați necesari](../images/preferences/settings_openaps_smb_3.png)

**Setări avansate**, din partea de jos a secțiunii, conține valori pe care în mod normal nu trebuie să le schimbați:

![Setări > OpenAPS SMB > Setări avansate](../images/preferences/settings_openaps_smb_advanced.png)

![Setări > OpenAPS SMB > Setări avansate, continuare](../images/preferences/settings_openaps_smb_advanced_2.png)

## Setări absorbție

![Setări > Setări absorbție](../images/preferences/settings_absorption.png)

(Preferences-min_5m_carbimpact)=
### Impactul minim al carbohidraților pe 5 minute (SMB) (min_5m_carbimpact)

Setare ascunsă în [modul simplu](#preferences-simple-mode).

Algoritmul folosește BGI (impactul asupra glicemiei) pentru a determina când sunt [absorbiți carbohidrații](../DailyLifeWithAaps/CobCalculation.md).

În momentele în care absorbția carbohidraților nu poate fi stabilită dinamic pe baza reacțiilor glicemiei dumneavoastră, **AAPS** introduce o degradare implicită a carbohidraților. Practic, este un sistem de siguranță. Cât timp aveți COB, **AAPS** compară, la fiecare 5 minute, efectul carbohidraților pe care îl vede în glicemia dumneavoastră cu acest minim și folosește valoarea mai mare dintre cele două.

Pentru a spune mai simplu: Algoritmul "știe" cum *ar trebui* să se comporte glicemia ta atunci când este afectată de doza actuală de insulină șamd. Ori de câte ori există o abatere pozitivă față de comportamentul așteptat, o parte din carbohidrați este absorbită/degradată. Schimbare mare=mulți carbohidrați etc.

min_5m_carbimpact este efectul minim al carbohidraților asupra glicemiei dumneavoastră, în mg/dL la 5 minute (și atunci când folosiți mmol/L). Cât timp aveți COB, **AAPS** scade din COB cel puțin această cantitate la fiecare 5 minute, chiar și când glicemia dumneavoastră nu arată acest lucru.

Pentru a vedea ce înseamnă valoarea în grame de carbohidrați, împărțiți-o la sensibilitatea dumneavoastră la carbohidrați și înmulțiți cu 12. Sensibilitatea la carbohidrați este ISF împărțit la IC: ea arată cu cât ridică glicemia 1 g de carbohidrați. Rezultatul este cantitatea minimă de carbohidrați care iese din COB pe oră.

De exemplu, cu un ISF de 40 mg/dL pe unitate și un IC de 10 g pe unitate, 1 g de carbohidrați ridică glicemia cu 4 mg/dL. O valoare de 8 înseamnă atunci că COB scade cu cel puțin 8 ÷ 4 × 12 = 24 g pe oră.

De unde provine minimul depinde de [modulul de sensibilitate](../DailyLifeWithAaps/SensitivityDetectionAndCob.md):

- **Sensibilitate Oref1** folosește setarea fixă **Impactul minim al carbohidraților pe 5 minute (SMB)**. Valoarea implicită este 8, iar setarea acceptă valori de la 1 la 12. Carbohidrații rămași după timpul din **Limită de absorbție** sunt eliminați.
- **Sensibilitate AAPS** și **Sensibilitate estimată prin mediere** nu folosesc o valoare fixă. Pentru fiecare masă, **AAPS** împarte carbohidrații la **Timpul maxim de absorbție**, astfel încât COB ajunge la zero cel târziu la sfârșitul acestui timp.

Setarea **Impactul minim al carbohidraților pe 5 minute (Advanced Meal Assist - AMA)** (implicit 3) aparține algoritmului OpenAPS AMA. Acest calcul COB nu o folosește.

Nu trebuie să schimbați manual nicio setare când schimbați modulul de sensibilitate sau algoritmul. Valorile implicite au fost alese de dezvoltatorii algoritmului ca măsură de siguranță. Ele nu sunt valori testate clinic. Sursa este [documentația OpenAPS despre preferințe și setări de siguranță](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html?highlight=carbimpact#min-5m-carbimpact).

Pentru ce înseamnă acest lucru pentru COB de la o masă, vedeți [Calcul COB](#cob-calculation-oref1). Pentru ce este de făcut când COB ajunge la zero prea devreme, vedeți [Ghid de ajustare a profilului](#profiletuning-cob-zero-early).

Graficul COB de pe ecranul principal indică momentele în care se folosește min_5m_carbimpact prin puncte portocalii de-a lungul părții de sus a curbei COB.

![Grafic COB](../images/main/cob_graph_min_5m_carbimpact.png)

### Limită de absorbție

Momentul în care orice masă este considerată absorbită; carbohidrații rămași vor fi eliminați. Dacă mâncați în mod obișnuit mâncăruri grase sau cu proteine multe, va trebui să creșteți timpul de absorbție.

### Setări avansate - raport autosens

![Setări avansate de absorbție](../images/preferences/settings_absorption_advanced.png)

- Definiți raportul minim și maxim [autosens](#Open-APS-features-autosens).
- În mod normal, valorile standard (max. 1,2 și min. 0,7) nu trebuie schimbate.

## Pompă

![Setări > Pompă](../images/preferences/settings_pump.png)

### BT Watchdog

Activați BT watchdog dacă este necesar (de exemplu pentru pompele Dana). Oprește Bluetooth-ul timp de o secundă dacă nu este posibilă nicio conexiune la pompă. Acest lucru poate ajuta pe unele telefoane la care stiva Bluetooth se blochează.

## Setări pompă

Opțiunile de aici vor varia în funcție de driverul de pompă pe care l-ați selectat în [Configurație > Pompă](#Config-Builder-pump). Asociați și configurați pompa conform [instrucțiunilor legate de pompă](../Getting-Started/CompatiblePumps.md).

De exemplu, cu **Pompa virtuală**, secțiunea se numește **Setări pompă virtuală**. Dumneavoastră alegeți **Tip pompă**, adică pompa pe care o imită pompa virtuală. Starea pompei este întotdeauna încărcată în Nightscout, așa că comutatorul „Încărcați starea pompei în NS” a dispărut:

![Setări > Setări pompă virtuală](../images/preferences/settings_virtual_pump.png)

## Tidepool

Mai multe informații pe pagina dedicată [Tidepool](../SettingUpAaps/Tidepool.md).

(Preferences-nsclient)=
## NSClientV3

![Setări > NSClientV3](../images/preferences/settings_nsclient.png)

Modulul NSClient (afișat ca **NSClientV3** în meniul de configurare) sincronizează datele dumneavoastră cu Nightscout. Folosește API-ul Nightscout v3.

```{admonition} Data uploaders
:class: warning

Când folosiți NSClientV3, toate programele de încărcare trebuie să folosească API-ul Nightscout v3. Dacă un alt program de încărcare (de exemplu aplicația CGM) nu este compatibil cu API v3, **lăsați AAPS să încarce toate datele** (glicemie, tratamente, ...) în Nightscout și dezactivați acel program de încărcare.
```

- Setați *Adresa Nightscout* (de exemplu <https://yoursitename.yourplatform.dom>).
- **Aveți grijă ca adresa URL să fie FĂRĂ /api/v1/ la sfârșit.**
- În Nightscout, creați un *[cod de administrator](https://nightscout.github.io/nightscout/security/#create-a-token)* (necesită [Nightscout 15](https://nightscout.github.io/update/update/) pentru a folosi API V3, iar **AAPS** 4.0.2 are nevoie de Nightscout 15.0.9 sau mai nou) și introduceți-l în **Cod de acces Nightscout** (nu API Secret!). Pe **AAPSClient** puteți scana în schimb codul QR al telefonului principal, care configurează un token propriu al clientului. Un client asociat cu PIN primește un token propriu de la telefonul principal după asociere. Consultați [Tokenul Nightscout propriu al clientului](#client-master-control-own-token).
- Verificați temeinic să nu existe greșeli de scriere în aceste setări, în cazul în care nu puteți îndeplini Obiectivul 1.

(Preferences-nsclient-synchronization)=
### Sincronizare

De la **AAPS** 4.0.2 nu există setări de sincronizare. **AAPS** încarcă toate datele sale în Nightscout și preia din el numai glicemia (când Nightscout este sursa dumneavoastră de glicemie), lista de mâncare și datele unei **Sincronizări complete**. Vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode).

Un websocket păstrează deschisă conexiunea cu Nightscout, astfel încât datele și comenzile sosesc imediat. **AAPSClient** folosește întotdeauna unul. Telefonul principal folosește unul numai cât timp **Permiteți controlul clientului** este activat sau Nightscout este sursa lui de glicemie; altfel verifică Nightscout la fiecare 5 minute.

### Opțiuni alarme

![Opțiuni alarme](../images/preferences/settings_nsclient_alarms.png)

- Opțiunile de alarmare vă permit să alegeți ce alarme Nightscout se folosesc prin aplicație. **AAPS** va suna alarma când se declanșează o alarmă Nightscout.
- Pentru ca alarmele să sune, trebuie să setați valorile alarmelor Urgent High, High, Low și Urgent Low în [variabilele Nightscout](https://nightscout.github.io/nightscout/setup_variables/#alarms).
- Vor funcționa doar cât timp aveți o conexiune la Nightscout și sunt destinate părinților/îngrijitorilor.
- Pe telefonul principal ele funcționează numai cât timp **Permiteți controlul clientului** este activat sau Nightscout este sursa de glicemie, deoarece numai atunci telefonul păstrează un websocket deschis.
- Dacă aveți sursa **CGM** pe telefon (de exemplu xDrip sau BYODA), folosiți acele alarme în loc de alarmele Nightscout.
- Anunțuri NS va repeta [anunțurile](https://nightscout.github.io/nightscout/discover/#announcement) Nightscout în notificările **AAPS**.
- Alarmele și anunțurile Nightscout sosesc prin conexiunea websocket. Pe un telefon principal ele funcționează numai cât timp **Permiteți controlul clientului** este activat sau Nightscout este sursa de glicemie; altfel, o notă sub ambele comutatoare spune acest lucru.
- Puteți schimba pragurile alarmelor pentru date vechi și date vechi urgente, atunci când nu se primesc date de la Nightscout după un anumit timp.

### Control de la distanță

**Permiteți controlul clientului** permite telefoanelor **AAPSClient** asociate să trimită comenzi către acest telefon. Este dezactivat în mod implicit, și în Modul simplu. Același comutator se află în partea de sus a ecranului **Gestionați → Clienți autorizați**, unde sunt gestionați clienții asociați. Cât timp este activat, telefonul păstrează un websocket deschis către Nightscout, ceea ce consumă puțin mai multă baterie. Comutatorul nu este afișat în **AAPSClient**. Vedeți pagina dedicată [Controlul dispozitiv principal ↔ client](../RemoteFeatures/ClientMasterControl.md).

### Setări conexiune

![NSClient setări de conexiune](../images/preferences/settings_nsclient_connection.png)

- Setările de conexiune definesc când este activată conexiunea la Nightscout.
- Restricționați încărcarea Nightscout doar prin Wi-Fi sau doar prin anumite rețele Wi-Fi.
- Dacă doriți să folosiți doar o anumită rețea Wi-Fi, puteți introduce SSID-ul ei Wi-Fi.
- Rețele SSID multiple pot fi separate prin punct și virgulă.
- Pentru a șterge toate rețelele SSID introduceți un spațiu gol în câmp.

(Preferences-advanced-settings-nsclient)=
### Setări avansate (NSClientV3)

![Setări avansate NSClient](../images/preferences/settings_nsclient_advanced.png)

Opțiunile din setările avansate se explică de la sine.

## Comunicator SMS

Mai multe informații pe pagina dedicată [Comenzi prin mesaje SMS](../RemoteFeatures/SMSCommands.md).

(preferences-wear)=
## Ceas

Această secțiune este afișată când modulul **Ceas** este activat în [Configurație > Comunicare](#Config-Builder-wear). Mai multe informații pe paginile dedicate [Configurarea AAPS pe ceasul dumneavoastră Wear OS](../WearOS/WearOsSmartwatch.md) și [Operarea AAPS prin intermediul ceasului inteligent Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

![Setări > Ceas](../images/preferences/settings_wear.png)

- **Control Wear**: permite trimiterea tratamentelor și a altor acțiuni de pe ceas. Fără el, ceasul afișează doar date: telefonul refuză orice comandă de la ceas, iar apăsarea unei complicații care ar deschide un ecran de control deschide în schimb meniul **AAPS** de pe ceas.

**Setări Asistent Wear** definește ce calcule sunt incluse în rezultatul asistentului de bolusare de pe ceas. Pe ceas introduceți doar carbohidrații; aceste comutatoare înlocuiesc alegerile pe care le-ați face în asistentul de bolusare de pe telefon:

- **Includeți glicemia în asistent**: adaugă o corecție pentru diferența dintre glicemia curentă și ținta dumneavoastră.
- **Includeți ținta temporară în asistent**: folosește ținta temporară activă în loc de ținta din profil pentru această corecție.
- **Includeți tendința în asistent**: ia în considerare tendința curentă a glicemiei.
- **Includeți COB în asistent**: adaugă insulină pentru carbohidrații care sunt încă activi.
- **Includeți IOB în asistent**: scade insulina care este încă activă.

![Setări > Ceas > Setări Asistent Wear](../images/preferences/settings_wear_wear_wizard.png)

**Setări cadran personalizat** conține **Autorizați cadrane de ceas personalizate**. Un fișier de cadran personalizat poate include valori pentru unele setări ale ceasului. Când acest comutator este activat, încărcarea unui astfel de cadran poate schimba acele setări pe ceas; când este dezactivat, cadranul este încărcat, dar setările rămân neschimbate:

![Setări > Ceas > Setări cadran personalizat](../images/preferences/settings_wear_custom_watchface.png)

**Setări generale** conține **Notificați despre SMB**, pentru a primi o notificare pe ceas de fiecare dată când este administrat un SMB:

![Setări > Ceas > Setări generale](../images/preferences/settings_wear_general.png)

## Autotune

Această secțiune este afișată când modulul **Autotune** este activat în [Configurație > General](#Config-Builder-autotune). Setările sunt descrise pe pagina dedicată [Autotune](../AdvancedOptions/Autotune.md).

![Setări > Autotune](../images/preferences/settings_autotune.png)

## Automatizare

![Setări > Automatizare](../images/preferences/settings_automation.png)

Selectați ce serviciu de localizare va fi folosit:

- Utilizați localizarea pasivă: **AAPS** preia locații doar dacă alte aplicații le solicită
- Folosiți locația de rețea: Locația Wi-Fi
- Utilizați localizarea GPS (Atenție! Poate cauza un consum excesiv de baterie!)

## Alerte locale

![Setări > Alerte locale](../images/preferences/settings_local_alerts.png)

Setările ar trebui să fie de la sine înțelese.

**Suprascrieți modul Nu Deranjați** (activat implicit): alarmele **AAPS** sună chiar și când telefonul este în modul silențios sau Nu Deranjați. Dezactivați-l dacă **AAPS** trebuie să respecte aceste moduri: atunci alarmele nu sună, iar în modul Nu Deranjați doar vibrează, pe telefon și pe ceas. Sugestiile buclei care sosesc în timpul modului Nu Deranjați sunt afișate fără sunet.

Când sună o alarmă, ecranul alarmei oferă **Amuțiți pentru 5 minute**, **Opriți sunetul** (ecranul rămâne deschis, ca să puteți citi mesajul) și **Opriți sunetul și închideți**. Dacă ștergeți notificarea alarmei din panoul de notificări, alarma este oprită. Când deschideți **AAPS** mai târziu, o alarmă la care nu ați răspuns este afișată din nou.

(preferences-alarm-sound-volume-vibration)=
### Sunetul, volumul și vibrația alarmei

- **Sunet**: sunetele alarmelor **AAPS** sunt incluse în aplicație și nu pot fi schimbate.
- **Volum**: **AAPS** nu are o setare proprie pentru volum. Cu **Suprascrieți modul Nu Deranjați** activat, alarmele urmează volumul alarmelor telefonului. Când este dezactivat, ele urmează volumul notificărilor.
- **Creșteți treptat volumul notificărilor** (activat implicit): alarma începe încet și devine tot mai puternică. Dezactivați-l pentru ca alarma să sune imediat la volum maxim.
- **Vibrație**: în setările telefonului, mergeți la **Aplicații** > **AAPS** > **Notificări**. Lista **Alarme AAPS** apare acolo după prima alarmă. Apăsați pe o alarmă pentru a-i activa sau dezactiva **Vibrația**. Păstrați aceste alarme activate.

![Alarmele AAPS în setările de notificări ale telefonului](../images/preferences/settings_alarm_channels.png) ![Setarea de vibrație a unei alarme AAPS](../images/preferences/settings_alarm_channel.png)

- Alarmele de glicemie (mare, mică, fără date) vin de la aplicația CGM sau de la Nightscout: setați sunetul și vibrația lor acolo.

(preferences-maintenance-settings)=
## Setări mentenanță

![Setări > Mentenanță](../images/preferences/settings_maintenance.png)

**Destinatar email**: destinatarul standard al jurnalelor este <logs@aaps.app>.

**Numărul de jurnale de trimis**: câte dintre cele mai recente fișiere de jurnal sunt atașate când trimiteți jurnale.

**Opțiuni de date**

![Opțiuni de date](../images/preferences/settings_data_choices.png)

Puteți ajuta la dezvoltarea în continuare a **AAPS** trimițând rapoarte de eroare dezvoltatorilor.

**Exportare nesupravegheată a setărilor**<br/> Activând această funcție, permiteți **AAPS** să execute exporturi de setări fără intervenția utilizatorului. Pentru aceasta, parola principală este salvată în siguranță pe telefon (doar acolo) la următorul export manual. Parola stocată va fi folosită timp de până la 4 săptămâni. După 4 săptămâni veți fi notificat că parola este pe punctul de a expira. Pe durata unei perioade de grație de 1 săptămână, parola poate fi reîmprospătată prin exportarea manuală a setărilor din meniul de mentenanță.

După trecerea perioadei de grație de 1 săptămână, parola stocată expiră, iar orice export automat al setărilor se va opri, notificându-vă și cerându-vă să introduceți din nou parola. [(**Exporturile automate de setări**)](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export) vor fi înregistrate în listele „Careportal” și „Înregistrare utilizator” din **AAPS**, sub Tratamente.

După activarea acestei opțiuni, aveți grijă să faceți un export manual al setărilor, în care vi se va cere parola, astfel încât **AAPS** să o poată stoca.

### Fișiere jurnal

AAPS va salva jurnale pentru depanare.

Nu dezactivați această funcție: vă va ajuta să înțelegeți motivele dacă ceva nu merge bine.

Dacă trebuie să trimiteți jurnalele dezvoltatorilor, aveți grijă să descrieți exact problema în email. Este preferabil să trimiteți jurnalele doar la cerere, în urma unui [raport de problemă pe GitHub](https://github.com/nightscout/AndroidAPS/issues).

Puteți găsi jurnalele AAPS în memoria telefonului -> Android -> data -> info.nightscout.androidaps -> files.

Gestionarea jurnalelor (setările jurnalelor, trimiterea și ștergerea lor) și gestionarea fișierelor se găsesc pe ecranul **Mentenanță**, deschis din **meniul** (☰) din colțul din stânga sus al ecranului principal:

![Ecranul Mentenanță](../images/preferences/maintenance_file_management.png)

(preferences-maintenance-logdirectory)=

### Setarea dosarului local AAPS

Ecranul **Mentenanță** include și **Dosar AAPS**. Această setare permite utilizatorului să aleagă un dosar din telefon în care **AAPS** va stoca preferințele, jurnalele și alte fișiere. După ce este ales un dosar, calea lui (de exemplu `Documents/AAPS`) este afișată sub **Dosar AAPS**, astfel încât să puteți vedea oricând unde sunt salvate fișierele.

Se recomandă insistent să folosiți un dosar direct în rădăcina memoriei telefonului. Implicit este AAPS.

![Locația dosarului local](../images/preferences/maintenance_settings_directory.png)

Dacă selectați un subdosar al AAPS, veți vedea un mesaj de eroare. Apăsați „OK” și încercați din nou, selectând dosarul corect (cel de deasupra). Nu selectați „DISMISS” decât dacă știți clar ce faceți.

![Locația dosarului local](../images/preferences/maintenance_settings_wrongdirectory.png)

Android poate retrage discret permisiunea pentru dosar, de exemplu după ce reinstalați **AAPS** sau îi ștergeți spațiul de stocare. Când se întâmplă acest lucru, **AAPS** afișează o notificare persistentă **Access to the AAPS directory was lost** (Accesul la dosarul AAPS a fost pierdut), iar exportul local al setărilor nu mai funcționează până când reveniți aici și selectați din nou dosarul. Faceți acest lucru cât mai repede, altfel copiile de rezervă de pe telefon nu mai sunt reîmprospătate.

(preferences-maintenance-cloud)=

### Setarea unui dosar cloud

Puteți exporta setările, jurnalele și datele CSV într-un serviciu cloud.

1. Deschideți **meniul** (☰), selectați **Mentenanță** și apăsați **Dosar Cloud** (sub **Gestionarea fișierelor**).

   ![Dosar Cloud în meniul Mentenanță](../images/preferences/maintenance_settings_cloud.png)

2. În **Alegeți tipul de stocare**, selectați **Google Drive**.

   ![Dialogul Alegeți tipul de stocare](../images/preferences/maintenance_cloud_select_storage.png)

3. Se deschide o pagină de conectare Google. Alegeți contul Google care va păstra copiile dumneavoastră de rezervă (puteți folosi un [cont Google special](../UsefulLinks/DedicatedGoogleAccountForAaps.md)).

   ![Pagina de conectare Google: alegerea unui cont](../images/preferences/maintenance_cloud_google_account.png)

4. Verificați că este contul potrivit și apăsați **Continuați** pentru a da acces la **AAPS**. Dacă ați configurat anterior dosarul cloud, pagina spune că **AAPS** are deja un anumit acces.

   ![Pagina Google care cere acordarea accesului pentru AAPS, cu butonul Continuați](../images/preferences/maintenance_cloud_google_access.png)

5. Înapoi în **AAPS**, mesajul **Autentificare reușită în stocarea din cloud** apare în partea de jos a ecranului principal:

   ![Mesajul Autentificare reușită în stocarea din cloud](../images/preferences/maintenance_cloud_auth_success.png)

   În meniul **Mentenanță**, **Dosar Cloud** are acum un punct verde, iar butoanele **Cloud** de lângă **Trimiteți jurnale**, **Exportați setările**, **Importați setări** și **Exportați înregistrările utilizatorului în Excel (csv)** sunt disponibile.

   ![Meniul Mentenanță cu stocarea în cloud configurată: butoanele Cloud disponibile și pictograma de ștergere la Dosar Cloud](../images/preferences/maintenance_settings_cloud_ready.png)

Pentru a opri exportul în cloud, apăsați pictograma **✕** (**Ștergeți setările**) de la sfârșitul rândului **Dosar Cloud** din meniul **Mentenanță** (apare după ce un serviciu cloud este configurat) și confirmați **Ștergeți setările Cloud**. Aceasta revine la stocarea locală și șterge autorizarea.

## Open Humans

Poți ajuta comunitatea prin donarea datelor tale către proiecte de cercetare! Detaliile sunt descrise pe pagina [Încărcător Open Humans](../SupportingAaps/OpenHumans.md).

În **Setări → Open Humans** puteți defini când se încarcă datele
- doar dacă este conectat la Wi-Fi
- doar când se încarcă
