# Ecranele AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)=

(AapsScreens-the-homescreen)=

## Ecranul principal

![Ecranul principal](../images/main/Home_Homescreen.png)

Acesta este primul ecran peste care veți da când deschideți **AAPS**, și conține majoritatea informațiilor de care veți avea nevoie zi de zi.

### Secțiunea A - Bara de sus

* **Meniul** (☰) din stânga deschide meniul de navigare cu **Istoricul tratamentelor**, **Vizualizare istoric**, **Statistici**, **Ajutor de profil**, **Mentenanță**, **Asistent de configurare**, **Configurație** și altele.
* **Bara de căutare** găsește setări, dialoguri și documentație: începeți pur și simplu să tastați (vedeți [Căutare globală](../DailyLifeWithAaps/GlobalSearch.md)).
* Pictograma **Setări** (roată dințată) din dreapta deschide toate [setările](../SettingUpAaps/Preferences.md).

Bara de sus apare când pornește **AAPS**, apoi se ascunde pentru a lăsa mai mult loc glicemiei și graficelor:

* **Trageți în jos** din partea de sus a ecranului pentru a o afișa din nou, **împingeți în sus** pentru a o ascunde. Bara rămâne afișată cât timp este deschisă o căutare.
* Cât timp este ascunsă, un buton mic de **meniu** (☰) rămâne în stânga pastilei de profil, iar un buton mic de **setări** (roată dințată) în dreapta ei. Apăsați butonul de meniu pentru a deschide meniul: bara de sus revine în spatele meniului, astfel încât căutarea este acolo când îl închideți.
* Meniul se deschide numai cu butonul de meniu. Glisarea de la marginea stângă a ecranului nu îl deschide, așa că puteți trage graficul înapoi în timp fără să deschideți meniul din greșeală.

Pe un telefon ținut vertical, glicemia, valorile de lângă ea, cardul de stare [AAPSClient](../RemoteFeatures/AapsClient.md) și [luminile de stare](#aaps-screens-status-lights) rămân în partea de sus a ecranului. Numai graficele se derulează sub ele.

În modul peisaj sau într-o fereastră mică (ecran împărțit), bara de sus se ascunde și ea singură după un timp. Trageți în jos în partea de sus a unei coloane pentru a o afișa din nou.

(aaps-screens-profile--target)=

### Secțiunea B - Blocul de stare

Blocul de stare este partea de sus a ecranului principal:

* **Pastila de profil** din partea de sus arată [modul de funcționare](#AapsScreens-loop-status) și [profilul curent](#aaps-screens-current-profile).
* **Cercul glicemiei** arată ultima glicemie, cu modul de funcționare desenat în jurul părții lui stângi.
* Lângă glicemie, **IOB** și **COB** sunt afișate ca numere mari.
* Sub ele, etichete mai mici arată ce face bucla cu [insulina acum](#aaps-screens-iob-cob-basal-sens), [ținta](#aaps-screens-target) și [sensibilitatea](#aaps-screens-iob-cob-basal-sens).

Pe un ecran îngust sau cu un font de sistem mare, IOB, COB și etichetele se mută sub cercul glicemiei. Etichetele își păstrează întotdeauna textul întreg: când nu încap lângă glicemie, trec pe rândul de sub ea.

#### Valoarea actuală a glicemiei

Ultima citire a glicemiei de la CGM este afișată în cercul mare din stânga, împreună cu diferența față de citirea anterioară (delta) și vechimea citirii. Când citirea este prea veche, valoarea glicemiei este tăiată cu o linie.

Inelul din jurul valorii arată tendința: se ridică într-un vârf în direcția în care se mișcă glicemia. O creștere sau o scădere rapidă (săgeată dublă sau triplă) este desenată cu două linii.

Când sosește o citire nouă, un inel gri subțire din interiorul inelului glicemiei crește în sensul acelor de ceasornic, pornind de sus, cât timp **AAPS** calculează. Când inelul este complet, IOB, COB și predicțiile sunt actualizate cu această citire.

Culoarea valorii glicemiei indică starea curentă în raport cu [intervalul](#Preferences-range-for-visualization) definit.

* verde = în interval
* roșu = sub interval
* galben = peste interval

![Cercul glicemiei în interval, verde](../images/main/Home_Delta.png) ![Cercul glicemiei peste interval, galben](../images/main/Home_Delta_high.png) ![Cercul glicemiei sub interval, roșu](../images/main/Home_Delta_low.png)

(loop-status)=

(AapsScreens-loop-status)=

#### Stare buclă

![Stare buclă](../images/main/main_loop_status.png)

Modul de funcționare al buclei este afișat în două locuri:

* **În jurul cercului glicemiei**: o săgeată din liniuțe urcă pe partea stângă a cercului, în culoarea modului. Când bucla nu funcționează (suspendată, deconectată sau dezactivată), un semn de pauză înlocuiește vârful săgeții. Cât timp **AAPS** calculează după o citire nouă, o lumină se mișcă de-a lungul săgeții.
* **La începutul pastilei de profil**: în [buclă închisă](#KeyAapsFeatures-ClosedLoop) pastila nu arată nimic altceva decât profilul dumneavoastră, deoarece cercul glicemiei arată deja bucla. În orice alt mod vedeți numele modului, timpul rămas, dacă are unul, și o insignă de [scenariu](../DailyLifeWithAaps/Scenes.md), dacă modul a fost pornit de un scenariu. O buclă suspendată sau o pompă deconectată este afișată pe un fundal colorat.

Culorile modurilor de funcționare:

1. Verde = [buclă închisă](#KeyAapsFeatures-ClosedLoop), bucla funcționează
2. Violet = [suspendare la glicemie scăzută (LGS)](#KeyAapsFeatures-LGS)
3. Albastru = [buclă deschisă](#KeyAapsFeatures-OpenLoop)
4. Roșu = buclă dezactivată (nu funcționează permanent)
5. Roșu, cu un semn de pauză = buclă suspendată (întreruptă temporar, dar insulina bazală va fi administrată) - timpul rămas este afișat în pastilă
6. Gri, cu un semn de pauză = pompă deconectată (temporar nu se administrează deloc insulină) - timpul rămas este afișat în pastilă

(aaps-screens-smb-triangle)=

{bdg-info}`AAPS 4.0.2+` În buclă închisă, un triunghi mic la capătul de jos al săgeții din jurul cercului glicemiei arată starea [SMB](#Open-APS-features-super-micro-bolus-smb). Este același triunghi ca al SMB-urilor din grafic:

* triunghi **plin**: SMB este activat, iar ultima rulare a buclei l-a permis. Triunghiul este plin și atunci când bucla nu a administrat niciun SMB pentru că nu era nevoie de insulină.
* triunghi **conturat**: SMB este activat în setările dumneavoastră, dar ultima rulare a buclei nu l-a permis
* **niciun** triunghi: SMB este dezactivat sau algoritmul nu are SMB (AMA)

Triunghiul arată ce a decis ultima rulare a buclei, deci se poate schimba la fiecare rulare. Acestea sunt exemple de motive pentru care o rulare a buclei nu permite SMB:

* o țintă temporară ridicată, în timp ce [Activați SMB cu ținte temporare ridicate](#Open-APS-features-enable-smb-with-high-temp-targets) este dezactivat
* niciuna dintre setările **Activați SMB** nu se aplică acum, de exemplu nu există carbohidrați activi, în timp ce [Activați SMB întotdeauna](#Open-APS-features-enable-smb-always) este dezactivat
* glicemia dumneavoastră este scăzută sau predicția coboară prea mult
* glicemia dumneavoastră crește foarte repede, cu mai mult de 20% din valoarea ei în 5 minute
* un obiectiv nu a fost încă atins sau pompa nu poate administra SMB-uri

Triunghiul este doar un contur și atunci când bucla nu a rulat în ultimele 10 minute. Un **AAPSClient** asociat și [Cadranul cu prezentare generală](#wearos-overview-watchface) arată același triunghi ca telefonul principal.

Apăsați **cercul glicemiei** sau modul de funcționare de la începutul pastilei pentru a deschide dialogul Buclă. Conținutul dialogului depinde de starea curentă:

* Cât timp bucla **funcționează** (închisă, deschisă sau LGS), puteți schimba modul de funcționare (Buclă închisă, Suspendare la glicemie scăzută, Buclă deschisă sau Dezactivați bucla), puteți **suspenda** bucla sau puteți **deconecta** pompa pentru o durată aleasă.
* Cât timp bucla este **dezactivată**, o puteți activa din nou selectând un mod de funcționare sau puteți deconecta pompa.
* Cât timp bucla este **suspendată**, o puteți **relua**, puteți deconecta pompa sau puteți alege o durată nouă la **Suspendați bucla** pentru a prelungi suspendarea.
* Cât timp pompa este **deconectată**, o puteți **reconecta** sau puteți alege o durată nouă la **Deconectați pompa** pentru a prelungi deconectarea.

Când prelungiți o suspendare sau o deconectare, noua durată **începe din acest moment**: ea înlocuiește timpul rămas, nu se adaugă la acesta. Nu trebuie să reluați sau să reconectați mai întâi.

Dialogul când bucla funcționează în buclă închisă:

![Dialogul Buclă în buclă închisă](../images/loop/loop_dialog_closed_loop.png)

Dialogul când bucla este suspendată, cu **Reluați** și duratele pentru prelungirea suspendării:

![Dialogul Buclă când bucla este suspendată](../images/loop/loop_dialog_suspended.png)

Dialogul când pompa este deconectată, cu **Reconectați pompa** și duratele pentru prelungirea deconectării:

![Dialogul Buclă când pompa este deconectată](../images/loop/loop_dialog_disconnected.png)

Dialogul în modul Suspendare la glicemie scăzută, în buclă deschisă și când bucla este dezactivată diferă doar prin modurile de funcționare oferite:

![Dialogul Buclă în modul Suspendare la glicemie scăzută](../images/loop/loop_dialog_lgs.png)

![Dialogul Buclă în buclă deschisă](../images/loop/loop_dialog_open_loop.png)

![Dialogul Buclă când bucla este dezactivată](../images/loop/loop_dialog_disabled.png)

Așa arată ecranul principal în fiecare mod. Banda de culoare din partea de sus a graficului se schimbă în momentul comutării.

Suspendare la glicemie scăzută:

![Ecranul principal în modul Suspendare la glicemie scăzută](../images/main/main_screen_loop_lgs.png)

Buclă deschisă:

![Ecranul principal în buclă deschisă](../images/main/main_screen_loop_open.png)

Buclă dezactivată:

![Ecranul principal cu bucla dezactivată](../images/main/main_screen_loop_disabled.png)

Buclă suspendată — timpul rămas este afișat în pastilă:

![Ecranul principal cu bucla suspendată](../images/main/main_screen_loop_suspended.png)

Pompă deconectată — timpul rămas este afișat în pastilă. Butoanele pentru tratamente rămân în bara QuickLaunch, astfel încât puteți înregistra în continuare insulina administrată cu stiloul sau carbohidrații:

![Ecranul principal cu pompa deconectată](../images/main/main_screen_pump_disconnected.png)

După fiecare selecție este necesară o validare.

```{warning}
**Alarmă: pompa nu a acceptat bazala temporară zero**

Cât timp pompa este deconectată, **AAPS** menține o bazală temporară zero pe pompă și o setează din nou dacă lipsește. Dacă aceasta tot nu reușește după 10 minute, **AAPS** declanșează o alarmă urgentă: *„Pompa nu a acceptat bazala temporară zero. Este posibil să administreze încă insulină bazală. Verificați pompa.”* Alarma se repetă la fiecare 15 minute până când bazala temporară zero este setată sau deconectarea se încheie. Dacă o vedeți, verificați pompa: este posibil să administreze insulină bazală, deși **AAPS** o arată ca fiind deconectată.
```

Notă: modurile oferite depind de progresul dumneavoastră în [Obiective](../SettingUpAaps/CompletingTheObjectives.md) - Buclă închisă și Suspendare la glicemie scăzută devin disponibile pe măsură ce le îndepliniți.

(aaps-screens-bg-warning-sign)=

#### Semnul de avertizare pentru glicemie

Dacă **AAPS** detectează o problemă cu citirile glicemiei primite, în bara de jos a ecranului principal apare o scurtătură către sursa glicemiei dumneavoastră (care poartă numele ei, de exemplu **Glicemie xDrip+**), cu o insignă roșie de avertizare. Apăsați-o pentru a deschide [ecranul sursei glicemiei](#aaps-screens-bg-source).

##### Date duplicate de glicemie

Semnul roșu de avertizare vă anunță să acționați imediat: primiți **date duplicate de glicemie**, ceea ce împiedică bucla să lucreze corect. **AAPS** nu poate calcula în mod fiabil tendința glicemiei din citiri duplicate, așa că oprește corecțiile.

Dacă bucla dumneavoastră era închisă, **AAPS** o trece în modul [Suspendare la glicemie scăzută (LGS)](#KeyAapsFeatures-LGS): săgeata din jurul cercului glicemiei devine violet, iar pastila afișează **LGS**.

![Date de glicemie duplicate: pictograma buclei LGS și scurtătura sursei de glicemie cu o insignă roșie de avertizare](../images/bg_warn_red.png)

Apăsați cercul glicemiei: cardul **Constrângeri** din partea de sus vă spune de ce: „BgQualityCheck: Modul Suspendare la glicemie scăzută din cauza valorilor dublate în sursa de glicemie”.

![Dialogul modului de funcționare: LGS din cauza valorilor dublate](../images/main/bg_doubled_constraint.png)

```{note}
**Bucla dumneavoastră funcționează în modul Suspendare la glicemie scăzută**

Bucla dumneavoastră continuă să funcționeze, dar numai pentru a vă proteja împotriva hipoglicemiei: **AAPS** poate în continuare să reducă sau să suspende bazala și nu va administra nicio insulină de corecție până când nu rezolvați această problemă!
```

Trebuie să aflați de ce primiți glicemii duplicat:

* Este activată puntea Dexcom pe site-ul Nightscout? Dezactivați puntea în panoul de administrare al instanței Nightscout, editați variabila "enable" și eliminați partea "bridge" de acolo. (Pentru Heroku [detaliile pot fi găsite aici](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Sunt multiple surse care încarcă glicemia în Nightscout? **AAPS** încarcă întotdeauna glicemia dumneavoastră, deci nu activați încărcarea în xDrip sau în alte aplicații.
* Aveți vreo persoană care ar putea primi glicemia, dar care o încarcă din nou pe site-ul dumneavoastră Nightscout?

Pentru a elimina imediat avertismentul și a face ca bucla să corecteze din nou, ștergeți intrările duplicate din ecranul sursei glicemiei: apăsați scurtătura din bara de jos. Citirea duplicată este evidențiată cu roșu. Apăsați lung o citire pentru a începe selectarea, bifați duplicatele și apăsați pictograma coșului de gunoi din dreapta sus.

![Ecranul sursei glicemiei: duplicate selectate pentru ștergere](../images/main/bg_source_delete_duplicates.png)

Cu toate acestea, atunci când există multe duplicate, ar putea fi mai ușor să

* [faceți copii de rezervă setărilor](../Maintenance/ExportImportSettings.md),
* resetați baza de date în meniul de întreținere și
* [importați setările](../Maintenance/ExportImportSettings.md) din nou

```{important}
**Reveniți chiar dumneavoastră la Buclă închisă**

**AAPS** nu revine singur la **Buclă închisă** după ce duplicatele au dispărut. Apăsați cercul glicemiei de pe ecranul principal și selectați din nou **Buclă închisă**.
```

##### Date plate de glicemie

Pentru unele surse de glicemie (Libre 1, AiDEX, Glutec, Medtronic și surse care nu raportează tipul senzorului), **AAPS** verifică și citirile care nu se schimbă: dacă glicemia dumneavoastră s-a modificat cu mai puțin de 2 mg/dL (0,1 mmol/L) timp de 45 de minute, datele sunt considerate greșite. Scurtătura sursei glicemiei afișează atunci o insignă roșie de tendință plată, iar bucla oprește orice bazală temporară mare și nu administrează insulină de corecție până când citirile se schimbă din nou. Verificați senzorul și aplicația care trimite citirile.

##### Date neregulate de glicemie

Când citirile sosesc la intervale neregulate sau unele lipsesc, **AAPS** recalculează valori la 5 minute din citirile pe care le are. Acest lucru se întâmplă, de exemplu, după schimbarea senzorului sau la senzorii Libre, a căror sincronizare întârzie cu un minut sau două la fiecare câteva ore. Bucla continuă să funcționeze și nu trebuie să faceți nimic. **AAPS** 4 nu mai afișează un semn galben de avertizare pentru aceasta.

(aaps-screens-current-profile)=

#### Profil curent

Profilul curent este afișat în pastila din partea de sus, lângă pictograma stea.

Apăsați numele profilului pentru a deschide [ecranul Profil](#aaps-screens-profile), unde puteți vedea detaliile profilului și [puteți comuta între diferite profiluri](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Cât timp rulează un [scenariu](../DailyLifeWithAaps/Scenes.md), apăsarea deschide în schimb foaia **Scenarii**, unde schimbați procentajul de profil al scenariului (vedeți [Schimbarea scenariului care rulează](#scenes-change-running)).

Pentru a **schimba procentajul profilului** (și durata acestuia), apăsați numele profilului, apoi apăsați butonul rotund **▶** (Activați) din dreapta jos al ecranului Profil. În **AAPS** 3.x acest ecran se deschidea printr-o apăsare lungă pe numele profilului; în **AAPS** 4 o apăsare lungă nu face nimic. Pas cu pas: [Schimbarea procentajului profilului](#ProfileSwitch-change-percentage).

![Profil cu o schimbare de profil activă](../images/main/main_profile_switch.png)

1. Afișaj normal cu activare standard a profilului.
2. Schimbare de profil cu un procentaj specific de 90% și o durată rămasă de 9 minute — steaua și numele profilului devin galbene cât timp este activă o schimbare temporară de profil, iar o nuanță mai închisă crește peste pastilă pe măsură ce timpul trece.
3. Schimbare de profil cu o decalare de timp de 1 oră și o durată rămasă de 9 minute.

(aaps-screens-target)=

#### Țintă

![Durata rămasă pentru ținta temporară](../images/main/main_temp_target.png)

Ținta curentă a glicemiei este afișată în eticheta țintei, sub IOB și COB.

Apăsați eticheta țintei pentru a deschide ecranul **[Țintă temporară](../DailyLifeWithAaps/TempTargets.md)**. Cât timp rulează un [scenariu](../DailyLifeWithAaps/Scenes.md), apăsarea deschide în schimb foaia **Scenarii**, unde schimbați ținta scenariului (vedeți [Schimbarea scenariului care rulează](#scenes-change-running)).

1. Afișare normală: intervalul țintă definit în profilul dumneavoastră.
2. Dacă este setată o țintă temporară, eticheta afișează pictograma presetării folosite, în culoarea ei, și timpul rămas în minute, între paranteze.

Etichetele nu au fundal colorat. Eticheta țintei temporare primește o bandă ștearsă cât timp este activă o țintă temporară, iar o nuanță mai închisă crește peste ea pe măsură ce timpul trece, ca o bară de progres.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Vizualizarea ajustare dinamică a țintei

Când se utilizează funcționalitatea [SMB](#Config-Builder-aps) și [Autosens](#Open-APS-features-autosens), **AAPS** vă poate ajusta dinamic ținta în funcție de sensibilitate.

Activați una dintre următoarele opțiuni sau pe amândouă în [setările OpenAPS SMB](#Preferences-openaps-smb-settings):

* „Sensibilitatea ridică ținta” și/sau
* „Rezistența la insulină coboară ținta”

Dacă **AAPS** detectează rezistență sau sensibilitate, ținta se va schimba față de cea setată în profil, iar ținta afișată își schimbă culoarea pentru a indica ajustarea.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, bazală și sensibilitate

![IOB, COB, bazală și sensibilitate](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulina la bord - cantitatea de insulină activă din corpul dumneavoastră, afișată ca un număr mare lângă glicemie  
    Valoarea insulinei la bord ar fi zero dacă ar funcționa doar bazala dumneavoastră standard și nu ar mai rămâne insulină din bolusurile anterioare. 
    * IOB poate fi negativ dacă s-au înregistrat recent perioade de bazală redusă.
    * Apăsați IOB pentru a vedea împărțirea între insulina din bolus și cea bazală (primul dialog din imagine — aici cu un IOB negativ după o perioadă de bazală redusă)
2. **COB**: [carbohidrați la bord](../DailyLifeWithAaps/CobCalculation.md) - carbohidrații pe care i-ați mâncat mai devreme și care nu au fost încă absorbiți, afișați ca un număr mare lângă IOB 
    * Carbohidrații pe care i-ați introdus pentru o oră ulterioară nu sunt încă numărați în COB. Ei sunt afișați în locul numelui COB, de exemplu **50 g mai târziu**.
    * **absorbție lentă** sub valoarea COB înseamnă că, timp de mai mult de un sfert din ultima oră, carbohidrații dumneavoastră au fost absorbiți mai lent decât se așteaptă **AAPS**, deci COB poate fi prea mare. Este aceeași regulă ca la [avertismentul calculatorului de bolus](#AapsScreens-wrong-cob-detection).
3. Eticheta **insulina acum** arată ce face bucla cu insulina acum: o pictogramă mică, bazala temporară ca procent din bazala profilului dumneavoastră (**100%** când funcționează bazala din profil) și SMB-ul administrat la ultima rulare a buclei, de exemplu **0% +0,4 U**. Pictograma este o mică zonă IOB cu o săgeată lângă ea. Când bucla adaugă insulină (mai multă bazală sau un SMB), zona urcă și săgeata arată în **sus**. Când bucla scoate insulină (mai puțină bazală), zona coboară și săgeata arată în **jos**. Fără nicio schimbare, zona este plată și ștearsă, iar un semn egal înlocuiește săgeata.
4. Eticheta de **sensibilitate** arată în cuvinte rezultatul [Autosens](#Open-APS-features-autosens): **Rezistent +5%** când insulina acționează mai slab decât se așteaptă profilul dumneavoastră (bucla folosește mai multă), **Sensibil –10%** când acționează mai puternic (bucla folosește mai puțină), **Normal** când este la mai puțin de 5% distanță de profilul dumneavoastră și **Oprit** când Autosens este oprit sau nu are încă un rezultat. Apăsați-o pentru detalii (al doilea dialog din imagine): dialogul începe cu o propoziție simplă, de exemplu *Insulina acționează cu 5% mai slab decât se așteaptă profilul dumneavoastră. Bucla folosește cu aproximativ 5% mai mult.*, apoi arată valoarea Autosens, ISF-ul din profil și ISF-ul efectiv. Cu [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) vă amintește că ISF-ul folosit se schimbă și odată cu glicemia dumneavoastră. Dacă bucla lucrează cu o valoare diferită de ultimul rezultat Autosens (de exemplu, pentru că o țintă temporară schimbă sensibilitatea dumneavoastră), dialogul arată și acea valoare ca **Autosens în algoritm**.

Dialogul IOB, deschis prin apăsarea IOB:

![Dialogul IOB cu IOB de bolus și IOB bazal](../images/main/main_chip_iob.png)

Apăsați eticheta insulina acum pentru a vedea rata bazală temporară care funcționează, când a început și de cât timp funcționează:

![Dialogul Bazală temporară](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Carbohidrați necesari

![Carbohidrați necesari afișați deasupra valorii COB](../images/main/main_screen_carbs_required.png)

Sunt oferite sugestii pentru carbohidrați atunci când designul de referință detectează că este nevoie de carbohidrați. Cantitatea, de exemplu **Necesar: 45 g**, ia locul numelui COB deasupra valorii COB. Dacă ați introdus și carbohidrați pentru o oră ulterioară, sunt afișați carbohidrații necesari, deoarece ei sunt ceea ce trebuie făcut acum.

Acesta este momentul în care algoritmul oref crede că nu te poate salva cu o bazală temporară zero și vei avea nevoie de carbohidrați pentru ca soluție.

Notificările pentru carbohidrați sunt mult mai sofisticate decât cele ale calculatorului pentru bolus. Este posibil să vedeți o sugestie de carbohidrați, în timp ce calculatorul de bolus nu arată carbohidrați lipsă.

Notificările „Carbohidrați necesari” pot fi trimise către Nightscout, dacă doriți; în acest caz va fi afișat și difuzat un anunț.

(aaps-screens-status-lights)=

### Secțiunea C - Rândul de stare

![Rândul de stare](../images/main/main_status_row.png)

Rândul de stare oferă un avertisment vizual pentru

* Vechime canulă
* Vechimea insulinei (zilele de utilizare a rezervorului) și nivelul rezervorului (unități)
* Vechime senzor
* Vechimea și nivelul bateriei pompei (%)

În cazul în care pragul de avertizare este depășit, valorile vor fi afișate în galben.

Dacă pragul critic este depășit, valorile vor fi evidențiate cu roșu.

Vârsta este afișată întotdeauna în forma scurtă, indiferent de dimensiunea ecranului: *4h* în prima zi, *3d4h* după aceea.

Pragurile pot fi modificate prin pictograma mică **Setări** afișată când rândul de stare este **extins** (săgeata din dreapta) - vedeți [Lumini de stare](#Preferences-status-lights).

Panoul de stare extins are și un buton la sfârșitul unor rânduri pentru a înregistra o schimbare, care resetează vechimea corespunzătoare: **Adăugați** pe rândul **Senzor** înregistrează o inserare de senzor. Dacă pompa dumneavoastră o permite, **Amorsare/Umplere** apare pe rândurile **Canulă** (sau **Pompă plasture**) și **Insulină**, iar **Adăugați** pe rândul **Baterie pompă**.

![Panoul de stare extins cu Amorsare/Umplere pe rândurile Canulă și Insulină și Adăugați pe rândurile Senzor și Baterie pompă](../images/main/main_status_row_expanded.png)

În funcție de pompa pe care o utilizați, este posibil să nu aveți toate aceste pictograme.

(screens-sensor-level-battery)=

#### Nivel senzor (baterie)

Funcționează pentru senzorul de monitorizare continuă a glicemiei (CGM) cu un transmițător suplimentar, cum ar fi MiaoMiao 2. (Din punct de vedere tehnic, senzorul trebuie să trimită informații despre nivelul bateriei către xDrip.)

Pragurile pot fi setate în [Lumini de stare](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Secțiunea D - Graficul principal

![Graficul principal](../images/main/main_graph.png)

Graficul indică glicemia dumneavoastră așa cum este citită de la senzorul dumneavoastră de monitorizare continuă a glicemiei (CGM).

Folosiți gesturile de derulare și de ciupire pentru mărire (pinch-zoom) pe grafic pentru a schimba intervalul de timp vizibil.

Zona verde arată [intervalul dumneavoastră pentru vizualizare](#Preferences-range-for-visualization), între marcajele HIPO și HIPER. Grila este desenată cu puncte șterse. O valoare a glicemiei desenată ca un inel, nu ca un punct plin, este o estimare pe care **AAPS** a adăugat-o pentru a umple un gol între două citiri; culoarea ei arată în continuare dacă este scăzută, în interval sau ridicată.

Aceste informații sunt, de asemenea, prezentate în acest grafic:

* Bazală: desenată în partea de jos a graficului, sub marcajul HIPO (vedeți [Bazale](#aaps-screens-basals) mai jos)
* Bolusuri manuale: triunghi albastru chiar deasupra curbei glicemiei, cu vârful în jos spre citirea din acel moment, cu cantitatea de insulină
* Intrări de carbohidrați: triunghi portocaliu chiar sub curba glicemiei, cu vârful în sus spre citire, cu cantitatea de carbohidrați. O masă introdusă împreună cu bolusul ei arată ca un singur marcaj, tăiat de citire.
* Triunghiurile au trei mărimi (mic, mediu, mare), în funcție de cantitate comparativ cu cea mai mare din ziua respectivă. Dacă nu există nicio citire a glicemiei la acel moment (pauză a senzorului), triunghiul este desenat în partea de jos a graficului.
* Cantitatea unui bolus este scrisă deasupra triunghiului său, iar cantitatea de carbohidrați sub triunghiul lor. Când marcajele sunt prea apropiate, o cantitate poate fi omisă: apăsați lung graficul pentru a o vedea.
* [SMB-uri](#Open-APS-features-super-micro-bolus-smb): triunghiuri mici, de un albastru mai pal, așezate pe marginea de jos a graficului, cu vârful în sus
* Verificări ale glicemiei și calibrări: desenate la propria valoare măsurată, cu valoarea lor și o linie punctată până la curba senzorului, ca să le puteți compara
* Ținta definită în profil sau modificată de o țintă temporară: bandă gri pal
* Schimbări de profil: pictograme stea în partea de sus a graficului

O fâșie subțire deasupra graficului glicemiei arată:

* Stare buclă: o culoare deschisă când [modul de funcționare](#AapsScreens-loop-status) este altul decât bucla închisă: albastru = buclă deschisă, violet = LGS, roșu = buclă dezactivată, galben = buclă suspendată, gri = pompă deconectată, portocaliu = superbolus. Istoricul acestor schimbări este listat în [Mod de funcționare](#AapsScreens-running-mode)
* Evenimente precum anunțuri, activitate fizică sau note, ca pictograme gri. Pictogramele care s-ar suprapune devin o singură pictogramă cu numărul de evenimente. Apăsați o pictogramă sau o culoare pentru a vedea ce este.

Punctele care arată unde **AAPS** a trebuit să estimeze absorbția carbohidraților (soluția de rezervă COB, vedeți [Calcul COB](../DailyLifeWithAaps/CobCalculation.md)) se află pe linia COB a graficului COB.

Apăsați o **verificare a glicemiei** din grafic pentru a vedea valoarea ei și nota ei, dacă ați scris una.

(aaps-screens-graph-press-and-hold)=

#### Vedeți valorile la un anumit moment

**Apăsați lung** graficul glicemiei, preț de un moment, pentru a vedea valorile unei citiri. Un punct marchează cea mai apropiată citire, o linie întreruptă este trasată la acel moment în toate graficele, iar o fereastră pop-up din partea de sus a graficului arată:

* ora și valoarea glicemiei
* IOB, COB (numai când este peste 0 g) și rata bazală la acel moment - pictograma bazală arată dacă rula o rată bazală temporară, ca pe ecranul principal
* orice bolus, SMB sau carbohidrați de la acel moment, cu aceleași triunghiuri ca în grafice

Țineți degetul pe ecran și mișcați-l la stânga sau la dreapta pentru a trece de la o citire la următoarea. Simțiți o ușoară vibrație la fiecare citire, iar graficul nu se derulează cât timp faceți acest lucru. Fereastra pop-up rămâne 2 secunde după ce ridicați degetul.

Acest lucru funcționează la fel pe [graficele suplimentare](#aaps-screens-additional-graphs) de sub graficul glicemiei (IOB, COB...): apăsați lung oricare dintre ele.

![Apăsați lung graficul glicemiei: fereastra pop-up arată ora, glicemia, IOB și bazala](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Schimbări de oră

Când ceasul telefonului a făcut un salt, la trecerea la ora de vară/iarnă sau într-un fus orar nou, o linie verticală întreruptă marchează acel moment în graficul glicemiei, cu o mică pictogramă de ceas la bază. Aceeași linie întreruptă trece prin [graficele suplimentare](#aaps-screens-additional-graphs) de mai jos.

![Marcajul schimbării de oră: o linie întreruptă cu o pictogramă de ceas, lângă linia momentului actual](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Activați informații opționale

Apăsați pictograma **creion** din colțul din dreapta sus al graficului pentru a deschide setările graficului:

![Setările graficului principal](../images/main/main_graph_settings.png)

* **Înălțimea graficului** ajustează cât de înalt este desenat graficul.
* **ACT** suprapune curba activității insulinei: o linie solidă galben-verzuie <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (a nu se confunda cu predicția UAM galbenă, punctată)
* **PRED** suprapune [liniile de predicție](#aaps-screens-prediction-lines) (vedeți mai jos)

(aaps-screens-prediction-lines)=

#### Linii de predicție

Când **PRED** este activat, AAPS desenează predicțiile sub formă de **linii punctate** în dreapta liniei „acum”. Fiecare predicție are propria culoare. Tema întunecată folosește nuanțe mai deschise ale acelorași culori, iar o linie din interiorul intervalului țintă verde poate părea puțin mai verde.

| Linie                     | Temă luminoasă                                                                                                                    | Temă întunecată                                                                                                                    | Ce prezice                              |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **IOB** (albastru)        | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | doar insulina                           |
| **COB** (portocaliu)      | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | carbohidrați la bord                    |
| **UAM** (galben)          | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | masă neanunțată                         |
| **ZT** (cyan)             | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | bazală temporară zero (insulina oprită) |
| **aCOB** (portocaliu pal) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | numai algoritmul AMA mai vechi          |

Când două predicții dau aceleași valori, punctele lor se suprapun și vedeți doar una dintre culori (de exemplu, UAM deasupra IOB când glicemia este stabilă).

* Linia **COB** (portocalie): [carbohidrați la bord](CobCalculation.md) (portocaliul este folosit în tot AAPS pentru COB și carbohidrați)
    
    Această linie de predicție arată unde va evolua glicemia dumneavoastră (nu unde va evolua COB!) pe baza setărilor curente ale **Profilului**, presupunând că deviațiile datorate absorbției carbohidraților rămân constante. Această linie apare numai dacă există COB cunoscuți.

* Linia **IOB** (albastră): insulină activă (albastrul este folosit peste tot în AAPS pentru IOB și insulină)
    
    Această linie de predicție arată ce s-ar întâmpla doar sub influența insulinei. De exemplu, dacă ați administrat insulină și apoi nu ați mâncat niciun carbohidrat.

* Linia **ZT** (cyan): bazală temporară zero (glicemia prezisă dacă ar fi setată o rată bazală temporară de 0%)
    
    Această linie de predicție arată cum se va schimba linia de traiectorie a glicemiei dacă pompa ar opri administrarea insulinei (RBT 0%). Linia se oprește când urcă peste ținta dumneavoastră.
    
    *Această linie apare numai când se folosește algoritmul [SMB](#Config-Builder-aps).*

* Linia **UAM** (galbenă): [mese neanunțate](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Mesele inopinate (neanunțate) înseamnă că se detectează o creștere semnificativă a nivelului glicemiei din cauza meselor, a adrenalinei sau a altor influențe. Linia de predicție este similară cu linia **portocalie COB**, dar presupune că devierile vor scădea în ritm constant (prin extinderea ratei actuale de reducere).
    
    *Această linie apare numai când este folosit algoritmul [SMB](#Config-Builder-aps), **Activați UAM** este activat în setările OpenAPS SMB, iar glicemia crește mai mult decât explică doar insulina.*

* Linia **aCOB** (portocalie pală, transparentă): absorbție accelerată a carbohidraților
    
    Similară cu COB, dar presupune o rată fixă de absorbție a carbohidraților de 10 mg/dL/5m (0,555 mmol/L/5m). Învechită și de utilitate limitată.
    
    *Această linie apare doar când este folosit algoritmul [AMA](#Config-Builder-aps).*

De obicei, curba reală a glicemiei ajunge în mijlocul acestor linii, sau aproape de cea care face presupuneri care se apropie cel mai mult de situația dumneavoastră.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Cum transformă AAPS predicțiile într-o decizie de dozare

AAPS nu dozează insulina doar pe baza glicemiei dumneavoastră curente: la fiecare ciclu al buclei (aproximativ la 5 minute) se uită împreună la toate liniile de predicție de mai sus și stabilește cea mai sigură linie de acțiune.

Regula de bază este **siguranța pe primul loc**: dacă *oricare* linie de predicție, în orice interval de timp, coboară sub pragul dumneavoastră de siguranță pentru glicemie scăzută, AAPS setează o bazală temporară zero (rată bazală temporară de 0%) și reține orice insulină suplimentară, chiar dacă glicemia dumneavoastră curentă este mare. Numai după ce fiecare linie de predicție rămâne peste acest prag, AAPS va lua în considerare administrarea de insulină suplimentară.

Când este sigur să se administreze mai multă insulină, AAPS se uită unde este prezis că ajunge în final glicemia (**glicemia finală**) în predicțiile combinate și calculează cât de mare este corecția necesară pentru a readuce această glicemie finală la țintă - administrată fie ca o rată bazală temporară mărită, fie (dacă este activat algoritmul oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)) ca un bolus mic imediat. Dacă glicemia este mare acum, dar scade deja suficient de mult de la sine, AAPS va aștepta sau poate chiar reduce rata bazală, în loc să adauge insulină care ar împinge și mai jos o hipoglicemie ulterioară.

Pentru exemple detaliate ale acestei logici de decizie, cu capturi de ecran reale, vedeți [scenariile de dozare din Ghidul pentru medic](#clinicianguide-dosing-scenarios) - au fost scrise pentru medici, dar se aplică oricărui utilizator AAPS.

*Pentru o descriere tehnică completă a modului în care sunt calculate aceste predicții și decizia de dozare rezultată, vedeți [documentația determine-basal a OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Bazale

Bazala este desenată în partea de jos a graficului glicemiei, într-un albastru mai pal, astfel încât să rămână sub marcajul HIPO: cea mai mare bazală vizibilă ajunge puțin peste jumătatea marcajului HIPO.

Linia **albastră continuă** afișează administrarea bazală a pompei și reflectă administrarea efectivă de-a lungul timpului. Zona de sub ea este umplută ușor.

Linia **albastră întreruptă** arată care ar fi rata bazală dacă nu ar exista ajustări temporare ale bazalei (TBR).

#### Activitatea insulinei

Linia **galbenă subțire** arată activitatea Insulinei.

Se bazează pe scăderea așteptată a glicemiei produsă de insulina din organism, dacă nu ar exista alți factori (cum ar fi carbohidrații).

(AapsScreens-section-g-additional-graphs)=

(aaps-screens-additional-graphs)=

### Secțiunea E - Grafice suplimentare

Puteți activa grafice suplimentare sub graficul principal. În [Modul simplu](#preferences-simple-mode), graficele suplimentare sunt presetate și nu pot fi schimbate. Dezactivați **Modul simplu** dacă doriți să setați propria configurație de grafice suplimentare.

Graficele suplimentare urmează graficul principal: când derulați sau măriți graficul glicemiei, ele se mișcă împreună cu acesta. O tragere laterală pe un grafic suplimentar derulează și toate celelalte grafice. Ele nu au etichete de timp proprii - citiți ora pe graficul glicemiei.

Pentru a configura un grafic suplimentar, apăsați pictograma **creion** din colțul lui din dreapta sus:

![Setări grafice suplimentare](../images/main/main_additional_graph_settings.png)

Selectați etichetele corespunzătoare datelor pe care doriți să le vedeți în acest grafic; butonul **Eliminați** șterge graficul.

O instalare nouă a **AAPS** pornește fără niciun grafic sub graficul glicemiei, deoarece graficul glicemiei arată deja bazala, bolusurile, SMB-urile și carbohidrații. Dacă ați folosit **AAPS** înainte, graficele dumneavoastră sunt păstrate: IOB (cu Activitatea insulinei) și COB sunt afișate în continuare sub graficul glicemiei după actualizare.

Pentru a crea încă un grafic, apăsați **Adăugați grafic** sub ultimul grafic și selectați etichetele lui în același mod:

![Adăugați grafic](../images/main/graph_add.png)

Noul grafic este adăugat sub celelalte - aici un al doilea grafic suplimentar cu **SENS%** și **DEV**:

![Ecranul principal cu un al doilea grafic suplimentar](../images/main/main_screen_additional_graph.png)

Majoritatea utilizatorilor găsesc următoarea configurație a graficelor suplimentare ca adecvată:

* Graficul 1 cu IOB, BAZ
* Graficul 2 cu COB, Modificarea sensibilității
* Graficul 3 cu abateri și impactul glicemiei.

#### Insulină absolută (ABS)

Insulina activă, inclusiv bolusuri **și bazală**.

(aaps-screens-iob)=

#### Insulină activă (IOB)

Arată insulina pe care o aveți la bord (= insulină activă în corpul dumneavoastră). Include insulina din bolus și bazala temporară (**dar exclude ratele bazale stabilite în profilul dumneavoastră**).

Dacă nu ar exista [SMB](#Open-APS-features-super-micro-bolus-smb), fără bolusuri și fără RBT în timpul DIA acesta ar fi zero.

SMB-urile sunt afișate pe [graficul glicemiei](#aaps-screens-main-graph) ca triunghiuri albastre mici pe marginea lui de jos, în trei mărimi, în funcție de cantitate comparativ cu cel mai mare SMB al zilei.

IOB poate fi negativ dacă nu mai aveți insulină din bolusuri și bazală temporară zero sau scăzută de o perioadă mai lungă de timp.

Descompunerea depinde de [setările DIA și tipul de insulină](#Config-Builder-insulin-dia).

#### Carbohidrați la bord (COB)

Arată carbohidrații pe care îi aveți la bord (= activi, nu sunt încă dezintegrați în corpul dumneavoastră).

Descompunerea depinde de deviațiile [pe care algoritmul le detectează](../DailyLifeWithAaps/CobCalculation.md).

Dacă algoritmul detectează o absorbție de carbohidrați mai mare decât cea așteptată, se administrează insulină, iar aceasta crește cantitatea de IOB (mai mult sau mai puțin, în funcție de condițiile dumneavoastră de siguranță).

#### Modificarea sensibilității (SENS%)

Arată sensibilitatea detectată de [Autosens](#Open-APS-features-autosens).

Sensibilitatea este un calcul al sensibilității la insulină ca rezultat al exercițiilor fizice, hormonilor șamd.

Notă, trebuie să fiți în [Obiectivul 8](#objectives-objective8) pentru a permite Detectării Sensibilității /[Autosens](#Open-APS-features-autosens) să ajusteze automat cantitatea de insulină administrată. Înainte de a atinge acel obiectiv, linia din grafic este afișată doar pentru informații.

### Sensibilitate variabilă (VSENS)

Afișează sensibilitatea calculată de [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Populat numai dacă folosiți această caracteristică.

(screen-heart-rate-steps)=

#### Frecvență cardiacă (HR) & Pași

Aceste date pot fi disponibile atunci când utilizați un [ceas inteligent Wear](../WearOS/WearOsSmartwatch.md). Activați-le în aplicația Wear **AAPS** și acordați permisiunea pentru date de sănătate.

Pașii sunt desenați ca coloane, iar frecvența cardiacă ca o linie curbă care se întrerupe acolo unde ceasul nu a trimis date.

#### Deviații (DEV)

* Barele **gri** afișează o abatere datorată carbohidraților.
* Barele **verzi** arată că glicemia este mai mare decât era așteptat de către algoritm să fie. Barele verzi sunt folosite pentru a crește rezistența în [Autosens](#Open-APS-features-autosens).
* Barele **roșii** arată că glicemia este mai mică decât se aștepta algoritmul să fie. Barele roșii sunt folosite pentru a crește sensibilitatea în [Autosens](#Open-APS-features-autosens).
* Barele **galbene** afișează o abatere cauzată de UAM.
* Barele **negre** arată mici abateri care nu sunt luate în considerare pentru sensibilitate

#### Impactul asupra glicemiei (-BGI)

Această linie arată nivelul până la care glicemia "ar trebui" să crească sau să scadă, numai în funcție de activitatea insulinei.

![Deviații și BGI](../images/main/graph_dev_bgi.png)

Este o combinație bună să afișați această linie împreună cu barele de deviație. Ele împart aceeași scară, dar aceasta este diferită de cea a celorlalte date opționale, deci este o idee bună să le afișați pe un grafic separat, așa cum se arată mai sus. Compararea liniei de impact al glicemiei cu barele de deviație este o altă modalitate de a înțelege cum fluctuează **glicemia**. Aici, la momentul marcat **1**, barele de deviație sunt mult peste linia BGI: glicemia crește mai mult decât explică doar activitatea insulinei (de exemplu, după carbohidrați). La momentul marcat **2**, barele de deviație sunt sub zero (roșii): glicemia este mai mică decât se aștepta algoritmul.

### Secțiunea F - Bara QuickLaunch

![Bara QuickLaunch](../images/main/main_quicklaunch_toolbar.png)

Bara plutitoare din partea de jos a ecranului conține acțiunile dumneavoastră **[QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md)**. **Roata dințată** mică deschide configurarea QuickLaunch, unde alegeți ce butoane sunt afișate (tratamente, intrări careportal, acțiuni CGM, ecranele din foaia **Gestionați**, butoane [Asistent Rapid](../DailyLifeWithAaps/QuickWizards.md), [Scenarii](../DailyLifeWithAaps/Scenes.md) și altele).

O configurație tipică este afișată mai sus: **Insulină**, **Carbohidrați** și **Asistent bolusare**.

Cât timp pompa este **deconectată**, butoanele pentru tratamente rămân în bară, de exemplu pentru a înregistra insulina administrată cu stiloul (vedeți [Insulină](#aaps-screens-buttons-insulin) mai jos). Aceleași acțiuni sunt disponibile și în [foaia Tratamente](#aaps-screens-treatments-sheet) din navigarea de jos.

(aaps-screens-buttons-insulin)=

#### Insulină

![Dialogul Insulină](../images/v4/Screens/insulin_dialog.png)

Pentru a administra o anumită cantitate de insulină fără a utiliza [ calculatorul de bolus](#aaps-screens-bolus-wizard).

Activând **Porniți ținta temporară pentru mâncare în curând**, puteți porni automat [ținta temporară pentru mâncare în curând](#TempTargets-eating-soon-temp-target).

Dacă nu doriți să faceți bolusul prin pompă, ci doar să înregistrați o cantitate de insulină (de exemplu, insulină administrată cu stiloul), activați „**Bolusul doar va fi înregistrat (nu va fi administrat de pompă)**”. Un rând suplimentar **Timp**, setat pe **Acum**, vă permite să înregistrați o injecție de insulină făcută în trecut: folosiți **-** / **+** pentru a-l schimba sau apăsați săgeata pentru a tasta minutele ori pentru a alege o dată și o oră.

![Rândul Timp, restrâns](../images/v4/Screens/insulin_dialog_record_only_time.png) ![Rândul Timp, deschis cu săgeata](../images/v4/Screens/insulin_dialog_time_open.png)

Puteți folosi butoanele **+0,5 / +1,0 / +2,0** pentru a mări rapid cantitatea de insulină. Valorile incrementelor pot fi schimbate în [setările Asistentului bolusare](#Preferences-deliver-this-part-of-bolus-wizard-result).

Dialogul de insulină poate fi folosit și când pompa este suspendată sau deconectată, de exemplu pentru a înregistra insulina injectată cu stiloul. În acest caz, „**Bolusul doar va fi înregistrat (nu va fi administrat de pompă)**” este activat obligatoriu (afișat cu roșu) și apar câmpuri suplimentare pentru a selecta tipul de insulină și o decalare de **Timp** pentru o injecție făcută în trecut:

![Dialogul Insulină cu pompa deconectată](../images/main/insulin_dialog_pump_disconnected.png)

#### CH

![Dialogul Carbohidrați](../images/v4/Screens/carbs_dialog.png)

Pentru a înregistra carbohidrați fără bolusare.

Anumite [ținte temporare presetate](#TempTargets-hypo-temp-target) (Hipo, Mănânc în curând, Activitate) pot fi pornite direct cu comutatoarele din partea de sus.

**Timp carbohidrați**: când veți mânca / ați mâncat carbohidrații.

**Durată**: se folosește pentru [„carbohidrați extinși”](ExtendedCarbs.md). Acest rând este restrâns, pentru ca să nu tastați din greșeală grame în el: folosiți **-** / **+** pentru a-l schimba sau apăsați săgeata pentru a-l deschide și a tasta o valoare.

Puteți folosi butoanele **+5 / +10 / +20** pentru a mări rapid cantitatea de carbohidrați.

#### Asistent Rapid

Introduceți ușor cantitatea de carbohidrați și setați bazele calculului cu un singur buton preconfigurat.

Detaliile sunt setate în [Asistent Rapid](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Secțiunea G - Navigarea de jos

Bara de navigare de jos oferă acces la:

* **Tratamente** - o foaie cu acțiuni rapide pentru tratamentele dumneavoastră:
    
    ![Foaia Tratamente](../images/v4/Screens/treatments_sheet.png)

* **Scenarii** — deschide o foaie cu scenariul care rulează sau cu [scenariul În desfășurare](#scenes-ongoing) în partea de sus, apoi [scenariile](../DailyLifeWithAaps/Scenes.md) dumneavoastră și regulile de **Automatizare** marcate ca **Acțiunea utilizatorului**. Le porniți de aici; elementele care nu pot porni chiar acum sunt estompate, cu motivul afișat. **Creionul** din partea de sus a foii deschide **Gestionați → Scenarii**.

* **Gestionați** - centrul pentru tot ce gestionați în **AAPS**: Profil, Setări insulină, Țintă temporară, Asistent Rapid, Scenarii, Automatizare, Mâncare, Rotație loc, Pompă și Clienți autorizați. Sub acestea se află acțiuni pentru dispozitive și bazală, precum Inserare senzor și Bazală temporară. Unele elemente apar numai când se aplică configurației dumneavoastră - de exemplu, Amorsare/Umplere și schimbarea bateriei depind de pompa dumneavoastră, iar Bazală temporară, Bolus extins și intrările Careportal sunt ascunse în [Modul simplu](#preferences-simple-mode):
    
    ![Foaia Gestionați](../images/v4/Screens/manage_sheet.png)

* **Obiective** - progresul dumneavoastră în [Obiective](../SettingUpAaps/CompletingTheObjectives.md); o insignă arată câte sunt îndeplinite. Acest element dispare după ce toate obiectivele sunt terminate și nu este prezent în **AAPSClient**.

(aaps-screens-notifications)=

#### Notificări

Deasupra barei de jos, în dreapta, poate apărea un **balon de notificări**. Acesta adună notificările active ale **AAPS**; numărul mic arată câte sunt. Culoarea lui urmează cea mai importantă notificare: roșu pentru un mesaj urgent, verde pentru o simplă informare.

![Ecranul principal cu balonul de notificări](../images/main/main_screen_notification_bubble.png)

Apăsați balonul pentru a deschide panoul **Notificare**. Fiecare mesaj arată ora la care a fost generat. Apăsați **Renunțați** sub un mesaj pentru a-l elimina; unele mesaje au în loc un alt buton, care vă duce la setarea care necesită atenția dumneavoastră.

![Panoul de notificări cu un mesaj și butonul lui Renunțați](../images/main/main_notification_panel.png)

(bolus-wizard)=

(aaps-screens-bolus-wizard)=

## Asistent bolusare

![Asistent bolusare](../images/v4/Screens/bolus_wizard.png)

Când doriți să faceți un bolus pentru o masă, în mod normal de aici veți face asta.

### Secțiunea I

Antetul **Calcul** arată bolusul calculat. În cazul în care cantitatea de insulină la bord depășește bolusul calculat, atunci aceasta va afișa doar cantitatea de carbohidrați care mai sunt necesari.

Calculatorul de bolus poate fi folosit indiferent de **glicemia** dumneavoastră curentă, inclusiv când este prea mare sau prea mică. Dacă **glicemia** este peste țintă, la bolusul de masă se adaugă o corecție. Dacă **glicemia** este sub țintă, bolusul este redus și, dacă insulina deja activă este mai multă decât este necesar, calculatorul vă spune câți carbohidrați mai sunt necesari, în loc să propună insulină.

Rândul de pictograme de sub antet arată ce date intră în calcul (glicemie, tendință, IOB, țintă temporară, COB). Apăsarea unei pictograme activează / dezactivează acea dată din calcul; pictograma **(i)** arată numerele detaliate din spatele calculului.

#### Combinații de COB și IOB și ce înseamnă acestea

* Din motive de siguranță, datele IOB nu pot fi dezactivate când COB este activat, deoarece ați putea risca o cantitate prea mare de insulină, întrucât **AAPS** nu ar ține cont de ceea ce a fost deja administrat.
* Dacă activați COB și IOB, se vor lua în considerare carbohidrații neabsorbiți care nu sunt deja acoperiți cu insulină + toată insulina administrată ca bazală temporară sau SMB.
* Dacă activați IOB fără COB, **AAPS** ține cont de insulina deja administrată, dar nu o compensează cu carbohidrații care încă trebuie absorbiți. Acest lucru conduce la o notiță "carbohidrați lipsă".
* Dacă faceți bolus pentru **mâncare suplimentară** la scurt timp după un bolus de masă (de ex. un desert în plus), poate fi util să **dezactivați toate datele de intrare**. În acest fel, doar noii carbohidrați sunt adăugați deoarece masa principală nu va fi absorbită astfel încât IOB nu se potrivește cu precizie cu COB la scurt timp după un bolus de masă.
* Din motive de siguranță, o **țintă temporară** este inclusă în calcul numai dacă îi activați manual intrarea.

(AapsScreens-section-j)=

### Secțiunea J - Câmpuri de introducere

În câmpul **Carbohidrați** adăugați estimarea cantității de carbohidrați, **în grame**, pentru care doriți să faceți bolus; butoanele **+** de sub el adaugă rapid carbohidrați. **AAPS** lucrează numai cu grame: dacă numărați în unități de pâine sau în echivalențe (*de ex.* echivalențele „CHO” DAFNE), convertiți-le în grame înainte de a le introduce. Vedeți [nota despre unitățile de pâine](#your-aaps-profile-insulin-to-carbs-ratio) de pe pagina Profil.

#### Tipul de carbohidrați: pâine, prăjitură sau pizza

Sub câmpul **Carbohidrați**, butoanele **Pâine**, **Prăjitură** și **Pizza** îi spun lui **AAPS** cât de repede este absorbită masa. La **Prăjitură** și **Pizza**, bolusul acoperă acum doar o parte din carbohidrați, iar restul este adăugat mai târziu ca eCarbs. Vedeți [Tipul de carbohidrați: pâine, prăjitură sau pizza](#AapsScreens-carbs-type) de pe pagina Carbohidrați extinși pentru procente și momente.

Rândul **Corecție** este pentru cazul în care doriți să modificați din vreun motiv doza finală.

Numai câmpul **Carbohidrați** este întotdeauna deschis. Celelalte rânduri (**Corecție**, **Timp carbohidrați**, **Glicemie** și **Utilizați procentul**) sunt restrânse: își arată valoarea cu butoanele **-** / **+**, astfel încât o puteți schimba în pași mici. Apăsați săgeata pentru a deschide un rând și a tasta o valoare, apoi apăsați-o din nou pentru a închide rândul. Astfel evitați să tastați din greșeală grame în câmpul **Corecție**.

![Rânduri restrânse în asistentul de bolusare](../images/v4/Screens/bolus_wizard_bottom.png)

Apăsați oriunde pe rândul **Profil** pentru a deschide lista profilurilor dumneavoastră, apoi apăsați un nume pentru a folosi acel profil la acest calcul.

![Lista profilurilor din asistentul de bolusare](../images/v4/Screens/bolus_wizard_profile_list.png)

Câmpul **Timp carbohidrați** este pentru pre-bolusare astfel încât să puteți spune sistemului că va exista o întârziere înainte ca carbohidrații să fie așteptați. Puteți să puneți un număr negativ în acest câmp dacă bolusați pentru carbohidrați anteriori.

**Setați alarma** (memento pentru mâncare): când este introdusă o oră viitoare pentru carbohidrați, apare un comutator „**Setați alarma**” pentru a fi reamintit la ora indicată să mâncați carbohidrații pe care i-ați introdus în **AAPS**:

![Setarea alarmei pentru carbohidrați viitori](../images/v4/Screens/bolus_wizard_set_alarm.png)

Mementoul pornește după ce bolusul a fost administrat. Cât timp rulează, pe ecranul principal o bară **Este timpul să mâncați** face numărătoarea inversă, cu **Stop** și **+5 min**. **+5 min** mută sfârșitul așteptării cu cinci minute mai târziu, iar bara arată așteptarea totală. Când a venit momentul, mementoul sună cu propriul sunet, un cronometru de bucătărie discret. Pe lângă **Opriți sunetul** (ecranul rămâne deschis) și **Opriți sunetul și închideți**, ecranul alarmei oferă **+5 min**, care pornește o nouă așteptare de cinci minute. După ce a sunat, bara arată *Timpul a expirat* cu **+5 min** și **Renunțați**; **Opriți sunetul și închideți** elimină și bara. Cât timp memento-ul rulează, o notificare pe telefon arată când sună, de exemplu *Sună la 19:25*, și afișează timpul rămas în antetul ei; ceasul nu mai afișează această notificare a doua oară. Bara și alarma sunt afișate și în **AAPSClient** și pe [ceas](#WearOsSmartwatch-wizard-carb-time). Mementoul nu creează un temporizator în aplicația ceas a telefonului. Dacă Android nu permite ca **AAPS** să seteze alarme, asistentul vă cere să permiteți *Alarme și mementouri* pentru **AAPS** în setările Android. Clopoțelul nu este oferit pentru o oră a carbohidraților din trecut.

![Bara Este timpul să mâncați pe ecranul principal, cu +5 min și Stop](../images/main/main_eat_reminder_bar.png)

![Ecranul alarmei Este timpul să mâncați: +5 min, Opriți sunetul, Opriți sunetul și închideți](../images/main/eat_reminder_alarm.png)

Câmpul **Glicemie** este în mod normal deja completat cu ultima citire de la CGM. Dacă nu aveți un CGM funcțional, atunci acesta va fi gol. Când citirea este recentă, rândul **Glicemie** rămâne restrâns. Câmpul urmează citirile noi cât timp asistentul este deschis, până când îl modificați chiar dumneavoastră.

Butonul de rezultat din partea de jos arată bolusul propus; apăsarea lui cere confirmare înainte ca orice insulină să fie administrată. Cât timp confirmarea așteaptă, bucla nu dă niciun SMB, astfel încât bolusul pe care îl confirmați rămâne corect. Dacă în acel moment se administrează un SMB, **OK** așteaptă până când acesta s-a terminat.

Bine de știut:

* Dacă bolusul calculat depășește **[Bolusul maxim](#Preferences-maximum-bolus)**, el este redus la bolusul maxim, iar confirmarea afișează avertismentul „Este aplicată limitarea bolusului”. Un [Asistent Rapid](../DailyLifeWithAaps/QuickWizards.md) este însă refuzat.
* Când bolusul este doar înregistrat (de exemplu, cât timp pompa este deconectată), avertismentul „**Bolusul doar va fi înregistrat (nu va fi administrat de pompă)**” rămâne în partea de sus a dialogului, și când derulați.
* Un bolus pe care îl administrați manual are prioritate față de un [SMB](#Open-APS-features-super-micro-bolus-smb) care așteaptă să fie administrat: SMB-ul este abandonat, iar bucla calculează din nou. Dacă un SMB este în curs de administrare chiar acum, bolusul dumneavoastră este refuzat cu mesajul „Chiar acum se administrează un SMB. Încercați din nou după ce s-a terminat.” Nu se administrează nicio insulină, iar carbohidrații introduși cu acel bolus nu sunt salvați: așteptați un moment și introduceți-i din nou.

(AapsScreens-wrong-cob-detection)=

#### Detectare greșită a COB

![Absorbție lentă a carbohidraților](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Dacă vedeți avertismentul de mai sus după ce ați folosit asistentul de bolusare, **AAPS** a detectat că valoarea COB calculată poate fi greșită. Prin urmare, dacă doriți să faceți din nou un bolus după o masă anterioară cu COB, fiți atenți la riscul de supradozare!

Pentru detalii, consultați indicațiile de pe pagina [Calcul COB](#CobCalculation-detection-of-wrong-cob-values).

Căutați fila **Acțiuni** din **AAPS** 3.x? Funcțiile ei s-au mutat pe ecranul principal, în foaia **Gestionați** și în bara QuickLaunch: vedeți [Unde a dispărut fila Acțiuni?](#screens-action-tab).

(aaps-screens-careportal)=

## Intrări Careportal

Vechimile și nivelurile afișate în [rândul de stare](#screens-sensor-level-battery) (senzor, insulină, canulă, baterie pompă) se bazează pe intrările careportal: **Amorsare/Umplere** (înregistrează schimbările locului pompei și ale cartușului de insulină), **Inserare senzor** și **Schimbare baterie pompă**.

Le puteți înregistra din panoul de stare extins de pe ecranul principal, din foaia **Gestionați** sau cu butoanele [QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md).

**Amorsare/Umplere** înregistrează o schimbare a locului pompei și/sau a cartușului de insulină și poate administra o cantitate de amorsare:

![Dialogul Amorsare/Umplere](../images/dialogs/prime_fill.png)

**Inserare senzor** și **Schimbare baterie pompă** cer doar ora evenimentului:

![Dialogul Inserare senzor](../images/dialogs/sensor_insert.png)

![Dialogul Schimbare baterie pompă](../images/dialogs/pump_battery_change.png) Intrările de tip activitate fizică, anunț, întrebare și notă reflectă careportalul Nightscout și sunt forme speciale de note.

În foaia **Gestionați**, derulați în jos și apăsați **Careportal** pentru a afișa aceste intrări: **Verificare glicemie**, **Notă**, **Activitate fizică**, **Întrebare** și **Anunț**.

![Secțiunea Careportal din foaia Gestionați](../images/v4/Screens/manage_sheet_careportal.png)

**Verificare glicemie**, **Întrebare** și **Anunț** vă permit să introduceți o valoare a glicemiei (de la un glucometru, de la senzor sau din altă sursă), o notă și ora evenimentului. La **Întrebare** și **Anunț**, rândul glicemiei este restrâns și arată tipul de măsurare lângă valoare: dacă schimbați valoarea, tipul se schimbă din **Senzor** în **Glucometru**.

![Întrebare cu rândul glicemiei restrâns](../images/dialogs/careportal_question.png)

![Dialogul Verificare glicemie](../images/dialogs/careportal_bg_check.png)

**Notă** și **Activitate fizică** vă permit să introduceți o durată (un rând restrâns: folosiți **-** / **+** sau apăsați săgeata pentru a o tasta), o notă și ora evenimentului:

![Dialogul Activitate fizică](../images/dialogs/careportal_exercise.png)

În toate aceste dialoguri (**Amorsare/Umplere**, **Inserare senzor**, **Schimbare baterie pompă** și intrările careportal), ora evenimentului folosește același rând **Timp** ca [dialogul de insulină](#aaps-screens-buttons-insulin) și asistentul de bolusare: folosiți **-** / **+** pentru a muta ora în pași de 5 minute (până la o săptămână în urmă și 12 ore înainte) sau apăsați săgeata pentru a alege orice dată și oră.

## Rotație loc

**Gestionați → Rotație loc** înregistrează unde a fost plasată fiecare canulă și fiecare senzor pe o hartă a corpului, astfel încât să puteți roti locurile: vedeți [Rotație loc](#Aapsscreens-site-rotation) pe pagina Pompe și canule.

**TDD** (doza zilnică totală) și regula orientativă a raportului bazal/bolus sunt explicate la [fila Insulină din Statistici](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Insulină

![Ecranul Insulină](../images/manage/insulin_profile.png)

**Gestionați → Setări insulină** afișează și gestionează configurațiile dumneavoastră de insulină. Fiecare configurație este afișată pe un card cu **timpul de vârf** și **[DIA](#Config-Builder-insulin-dia)**; cea folosită este marcată **ACTIV**. Sub card vedeți curba de activitate. Puteți edita porecla, vârful și DIA ale oricărei configurații, cu excepția celei active: pentru a schimba insulina pe care o folosiți, [adăugați o configurație nouă și activați-o](#Config-Builder-insulin-change-active).

Vedeți [Durata de acțiune a insulinei](#Config-Builder-insulin-dia) pentru a afla mai multe despre ce este și cum se setează.

## Stare pompă

![Ecranul de stare Pompă virtuală](../images/v4/Pumps/virtual_pump_screen.png)

**Gestionați → Pompă** (sau **Configurație → Pompă → Deschideți modulul**) arată starea pompei dumneavoastră: ultima conectare, rata bazală de bază, bateria, rezervorul...

* Informațiile afișate depind de modelul pompei dumneavoastră.
* Vedeți pagina [Pompele compatibile](../Getting-Started/CompatiblePumps.md) pentru detalii.

## Buclă, AMA / SMB

**Configurație → Buclă → Deschideți modulul** (și **Configurație → APS → Deschideți modulul**) arată detalii despre calculele algoritmului și motivul pentru care **AAPS** acționează așa cum o face: ultima rulare, cererea rezultată și constrângerile. Ecranul **Buclă** listează numai constrângerile care au limitat efectiv rata bazală temporară sau SMB-ul administrat (și motivul pentru care bucla închisă nu este permisă, dacă este cazul); ecranul **APS** listează fiecare constrângere care a intrat în calcul.

Calculele sunt efectuate de fiecare dată când sistemul primește o nouă citire de la CGM.

Pentru mai multe detalii, vedeți [secțiunea APS de pe pagina Configurație](#Config-Builder-aps).

(aaps-screens-profile)=

## Profil

![Profil](../images/screens/Screenshots_Profile.png)

**Gestionați → Profil** (sau o atingere pe numele profilului de pe ecranul principal) deschide ecranul Profil: profilurile dumneavoastră ca un carusel de carduri care se derulează, cu butoane pentru a adăuga, edita, clona, șterge și **activa** un profil.

Profilul conține informații despre setările dumneavoastră individuale pentru diabet; pentru mai multe informații, consultați pagina detaliată **[Profil](../SettingUpAaps/YourAapsProfile.md)**.

## Automatizare

![Automatizare](../images/v4/Screens/automation_overview.png)

**Gestionați → Automatizare** listează regulile dumneavoastră de automatizare. Vedeți pagina dedicată [aici](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Configurație → Comunicare → NSClientV3 → Deschideți modulul** afișează starea conexiunii cu site-ul dumneavoastră Nightscout: URL, starea websocket, coada și un jurnal al activității de sincronizare.

Setările pot fi modificate în [setările NSClient](#Preferences-nsclient).

Pentru depanare, consultați această [pagină](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Sursă glicemie - xDrip, BYODA...

![Ecranul Sursă glicemie](../images/screens/Screenshots_BGSource.png)

**Configurație → Sursă glicemie → Deschideți modulul** arată istoricul citirilor CGM și oferă opțiunea de a elimina citiri în caz de defecțiune (de ex. compresie cu valori scăzute) sau citiri duplicate.

## Istoricul tratamentelor

Deschideți **meniul** (☰) și selectați **Istoricul tratamentelor** pentru a vedea, verifica și corecta tot ce a înregistrat **AAPS**: carbohidrați și bolusuri, bazale temporare, ținte temporare, schimbări de profil, intrări careportal, schimbări ale modului buclei și intrări ale utilizatorului. Vedeți [Istoricul tratamentelor](#aaps-screens-treatments) pe pagina Revizuirea datelor dumneavoastră.

## Vizualizare istoric

![Vizualizare istoric](../images/v4/Screens/history_browser.png)

Deschideți **meniul** (☰) și selectați **Vizualizare istoric**.

Vă permite să vedeți înapoi în istoricul **AAPS**. Vedeți pagina dedicată [Revizuirea datelor dumneavoastră > Vizualizare istoric](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Statistici

![Statistici](../images/v4/Screens/statistics.png)

Deschideți **meniul** (☰) și selectați **Statistici**.

Vă oferă statistici despre doza zilnică totală, timpul în țintă, profilul glicemiei pe parcursul zilei (AGP) și modelul ciclului de insulină, pe patru file. Vedeți pagina dedicată [Revizuirea datelor dumneavoastră > Statistici](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Ajutorul de profil

Deschideți **meniul** (☰) și selectați **Ajutor de profil**.

![Ajutor de profil](../images/screens/profile_helper.png)

Ajutorul de profil vă permite să comparați profiluri și să generați profiluri de pornire pentru copii. Vedeți [Profilul dumneavoastră AAPS](../SettingUpAaps/YourAapsProfile.md) - secțiunile [Construirea unui profil de la zero pentru un copil](#your-aaps-profile-profile-from-scratch-for-a-kid) și [Compararea a două profiluri](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Widgeturi pentru ecranul principal al telefonului

**AAPS** oferă cinci widgeturi pe care le puteți adăuga pe ecranul principal al telefonului, pentru a vă vedea datele fără a deschide aplicația. Vedeți pagina dedicată [Widgeturi pentru ecranul principal al telefonului](../DailyLifeWithAaps/Widgets.md).

![Widgeturile AAPS pe ecranul principal](../images/widgets/home_widgets_full_circle_small.png)