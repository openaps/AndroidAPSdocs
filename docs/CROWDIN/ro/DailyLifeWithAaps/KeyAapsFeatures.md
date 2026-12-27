# Funcții cheie AAPS

## Modul buclei

Starea buclei este afișată pe ecranul principal cu una dintre pictogramele de mai jos.

**AAPS** oferă mai multe moduri de buclă, precum Buclă închisă (1), Suspendare la glicemie scăzută (LGS - 2) și Buclă deschisă (3).

Consultați [Ecranele AAPS > Ecranul principal > Stare buclă](#AapsScreens-loop-status) pentru informații despre cum se selectează modul buclei și despre celelalte pictograme din imagine (4 până la 6).

![Stare buclă](../images/main/main_loop_status.png)

(KeyAapsFeatures-OpenLoop)=

### Buclă deschisă

**AAPS** evaluează continuu toate datele disponibile (IOB, COB, glicemie...) și face sugestii de tratament (rate bazale temporare) despre cum să vă ajustați terapia, dacă este necesar.

Sugestiile nu vor fi executate automat (ca în bucla închisă). Sugestiile trebuie aplicate manual de către utilizator în pompă (dacă se folosește pompa virtuală) sau cu ajutorul unui buton, dacă **AAPS** este conectat la o pompă reală.

Când **AAPS** are o sugestie, în navigarea de jos a ecranului principal apare o intrare **Buclă** cu un punct verde. Apăsați-o pentru a citi sugestia („Acceptați noua bazală temporară”) cu rata, durata și motivul ei, apoi apăsați **Efectuați** pentru a o executa:

![Sugestie de buclă deschisă cu butonul Efectuați](../images/screens/loop_tab.png)

O sugestie este valabilă doar câteva minute. Dacă are mai mult de aproximativ 9 minute sau dacă între timp bucla a fost suspendată ori pompa deconectată, **AAPS** o refuză și nu se trimite nimic către pompă (*„Această sugestie este prea veche. Nu s-a trimis nimic către pompă. Așteptați următoarea sugestie.”*). Așteptați următoarea sugestie.

Această opțiune este pentru a vă familiariza cu modul de funcționare a **AAPS** sau dacă folosiți o pompă neacceptată. Veți fi în buclă deschisă, indiferent de alegerea făcută aici, până la sfârșitul **[Obiectivului 5](#objectives-objective5)**.

(KeyAapsFeatures-LGS)=

### Suspendare la glicemie scăzută (LGS)

În acest mod, [maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) este setat la zero.

Aceasta înseamnă că, dacă glicemia scade, **AAPS** poate reduce bazala pentru dumneavoastră. Dar dacă glicemia crește, nu se face nicio corecție automată. Ratele dumneavoastră bazale rămân cele definite în **Profilul** curent. Doar dacă IOB este negativ (de la o Suspendare la glicemie scăzută anterioară) se va administra insulină suplimentară pentru a scădea **glicemia**.

Acest mod este disponibil începând cu **[Obiectivul 6](#objectives-objective6)**.

Pe lângă selectarea manuală, **AAPS** poate trece singur la acest mod: cât timp lucrați la **[Obiectivul 6](#objectives-objective6)** și oricând detectează valori duplicate ale glicemiei (vezi [Semnul de avertizare glicemie](#aaps-screens-bg-warning-sign)).

(KeyAapsFeatures-ClosedLoop)=

### Buclă închisă

**AAPS** evaluează continuu toate datele disponibile (IOB, COB, glicemie...) și ajustează automat tratamentul, dacă este necesar (*adică* fără intervenția dumneavoastră), pentru a atinge [intervalul sau valoarea țintă](#profile-glucose-targets) setată (administrare de bolus, rată bazală temporară, oprirea insulinei pentru a evita hipoglicemia etc.).

Bucla închisă funcționează în limitele a numeroase restricții de siguranță, care pot fi setate individual.

Bucla închisă este posibilă doar dacă vă aflați la **[Obiectivul 7](#objectives-objective7)** sau mai sus și folosiți o pompă acceptată.

(autosens)= (Open-APS-features-autosens)=

## Autosens

- Autosens este un algoritm care analizează deviațiile glicemiei (pozitive/negative/neutre).
- Va încerca să stabilească cât de sensibil/rezistent sunteți, pe baza acestor deviații.
- Implementarea oref din **OpenAPS** funcționează cu o combinație de date din ultimele 24 și 8 ore. Folosește varianta care este mai sensibilă.
- Dacă ați venit de la oref1, probabil veți observa că sistemul poate reacționa mai puțin dinamic la schimbări, din cauza alternării între 24 sau 8 ore de sensibilitate.
- Schimbarea unei canule sau a unui profil va readuce raportul Autosens la 100% (o schimbare procentuală de profil cu durată nu resetează Autosens).
- Autosens ajustează bazala și ISF (adică imită ceea ce face o deplasare a profilului).
- Dacă mâncați continuu carbohidrați o perioadă îndelungată, Autosens va fi mai puțin eficient în acea perioadă, deoarece carbohidrații sunt excluși din calculele diferenței **glicemiei**.
- Deviațiile sunt convertite într-un **raport de sensibilitate** (un procent): un raport sub 100% înseamnă că AAPS consideră că sunteți mai sensibil la insulină decât presupune **Profilul** dumneavoastră (deci scade bazala efectivă și crește valoarea ISF), în timp ce un raport peste 100% înseamnă că sunteți mai rezistent (deci crește bazala și scade valoarea ISF).
- Implicit, acest raport este menținut între 0,7 (70%, mai sensibil) și 1,2 (120%, mai rezistent), astfel încât o serie de date neobișnuite să nu poată îndepărta prea mult dozarea de **Profilul** dumneavoastră. Aceste limite pot fi ajustate în setările avansate ale detectării sensibilității.
- Autosens și [Autotune](../AdvancedOptions/Autotune.md) abordează aceeași problemă de fond la scări de timp diferite: Autosens ajustează dozarea *în timp real*, minut cu minut, pe baza ultimelor 8-24 de ore, în timp ce Autotune rescrie lent chiar *Profilul*, pe baza istoricului din ultimele săptămâni. Folosirea ambelor este normală și de așteptat: se completează reciproc, nu se dublează.

*Pentru tratarea tehnică completă a algoritmului Autosens, vezi [documentația Autosens a OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autosens.html).*

(Open-APS-features-super-micro-bolus-smb)=

## Super Micro Bolus (SMB)

**SMB**, prescurtarea de la **Super micro bolus**, este o funcție OpenAPS introdusă începând cu 2018, în cadrul algoritmului Oref1. Spre deosebire de **AMA**, **SMB** nu folosește rate bazale temporare pentru a controla nivelul glicemiei, ci în principal **super micro bolusuri mici**. În situațiile în care **AMA** ar adăuga 1,0 UI de insulină printr-o rată bazală temporară, **SMB** administrează mai multe super micro bolusuri în pași mici, la **intervale de 5 minute**, de exemplu 0,4 UI, 0,3 UI, 0,2 UI și 0,1 UI. În același timp (din motive de siguranță), rata bazală reală este setată la 0 U/h pentru o anumită perioadă, pentru a preveni supradozajul (**„zero-temping”**). Astfel, sistemul poate corecta glicemia mai rapid decât prin creșterea ratei bazale temporare din **AMA**.

Datorită SMB, în cazul meselor care conțin doar carbohidrați „lenți”, poate fi suficient să informați sistemul despre cantitatea de carbohidrați planificată și să lăsați restul în seama **AAPS**. Totuși, aceasta poate duce la vârfuri postprandiale (după masă) mai mari, deoarece prebolusarea nu este posibilă. Sau puteți administra, dacă este necesar cu prebolusare, un **bolus de pornire** care acoperă **doar parțial** carbohidrații (de exemplu 2/3 din cantitatea estimată) și să lăsați **SMB** să administreze restul insulinei.

![SMB pe graficul IOB](../images/SMBs.png)

SMB sunt afișate pe [graficul IOB](#aaps-screens-iob) cu triunghiuri albastre. [Apăsați lung](#aaps-screens-graph-press-and-hold) pe grafic, la un triunghi, pentru a vedea câtă insulină a fost administrată, sau folosiți [Istoricul tratamentelor](#aaps-screens-treatments).

Funcțiile **SMB** conțin mai multe mecanisme de siguranță:

1. **Cea mai mare doză unică de SMB**  
  Cea mai mare doză de SMB poate fi doar cea mai mică valoare din:
  
        * valoarea corespunzătoare ratei bazale curente (așa cum este ajustată de Autosens) pentru durata setată la „Minute maxime de bazală la care să se limiteze SMB”, de exemplu cantitatea de bazală pentru următoarele 30 de minute, sau
        * jumătate din cantitatea de insulină necesară în prezent, sau
        * partea rămasă din valoarea maxIOB din setări.
      

2. **Rate bazale temporare mici**  
  Ratele bazale temporare mici (numite „low temps”) sau ratele bazale temporare de 0 U/h (numite „zero-temps”) sunt activate mai des în **SMB**. Acest lucru este intenționat, din motive de siguranță, și nu are efecte negative dacă **Profilul** este setat corect. Pe graficul principal, curba IOB (linia galbenă subțire) este mai relevantă decât evoluția ratelor bazale temporare.

3. **Mese neanunțate**  
  Calcule suplimentare pentru a prezice evoluția glicemiei, de exemplu prin **UAM** (mese neanunțate). Chiar și fără introducerea manuală a carbohidraților de către utilizator, **UAM** poate detecta automat o creștere semnificativă a glicemiei cauzată de mese, adrenalină sau alte influențe și poate încerca să o corecteze cu **SMB**. Pentru siguranță, funcționează și invers și poate opri SMB mai devreme dacă apare o scădere neașteptat de rapidă a glicemiei. De aceea UAM ar trebui să fie întotdeauna activ la SMB.

SMB nu decide singur că este nevoie de insulină: se bazează pe aceleași predicții combinate ale glicemiei (glicemia finală, zero-temp, COB, UAM) descrise în [cum transformă AAPS predicțiile într-o decizie de dozare](#aaps-screens-how-predictions-become-a-dosing-decision). SMB și zero-temping sunt pur și simplu cele două instrumente prin care AAPS pune în practică această decizie.

**Trebuie să fi început [obiectivul 9](#objectives-objective9) pentru a folosi SMB.**

Vezi și [documentația oref1/SMB a OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html#understanding-super-micro-bolus-smb) pentru tratarea tehnică completă sau [informațiile lui Tim despre SMB](https://www.diabettech.com/artificial-pancreas/understanding-smb-and-oref1/) pentru o prezentare din comunitate.

Setările pentru OpenAPS SMB sunt descrise mai jos.

(Open-APS-features-max-u-h-a-temp-basal-can-be-set-to)=

### Rată bazală maximă

Această setare de siguranță determină rata bazală temporară maximă pe care o poate administra pompa de insulină. Este cunoscută și ca **max-basal**.

Această valoare se măsoară în unități pe oră (U/h). Se recomandă setarea unei valori de bun simț. O recomandare bună pentru setarea acestui parametru este:

**MAX-BASAL = CEA MAI MARE RATĂ BAZALĂ x 4**

De exemplu, dacă cea mai mare rată bazală din profilul tău a fost 0,5 U/h puteți multiplica cu 4 pentru a obține o valoare de 2 U/h.

**AAPS** limitează această valoare printr-o „limită strictă” în funcție de [Setări > Siguranță > Vârsta pacientului](#preferences-patient-type). Limitele stricte sunt următoarele:

- Copil: 2
- Adolescent: 5
- Adult: 10
- Adult cu rezistență la insulină: 12
- Gravidă: 25

*Vezi și [prezentarea generală a limitelor fixe (stabilite în cod)](#Open-APS-features-overview-of-hard-coded-limits).*

(Open-APS-features-maximum-total-iob-openaps-cant-go-over)=

### IOB maxim pentru SMB

Această valoare determină **Insulina activă** maximă (IOB bazal și bolus) sub care va rămâne **AAPS** cât timp funcționează în buclă închisă. Este cunoscută și ca **maxIOB**.

Dacă IOB curent (de exemplu după un bolus de masă) este peste valoarea definită, bucla nu mai administrează insulină până când IOB scade sub valoarea dată.

Un bun punct de plecare pentru setarea acestui parametru este:

      maxIOB = medie bolus de masă + 3x maximul bazalei zilnice
    

Fiți atent și răbdător când ajustați **max-IOB**. Este diferit pentru fiecare persoană și poate depinde și de doza zilnică totală medie (TDD).

**AAPS** limitează această valoare printr-o „limită strictă” în funcție de [Setări > Siguranță > Vârsta pacientului](#preferences-patient-type). Limitele stricte sunt următoarele:

- Copil: 7
- Adolescent: 13
- Adult: 22
- Adult cu rezistență la insulină: 30
- Gravidă: 70

*Vezi și [prezentarea generală a limitelor fixe (stabilite în cod)](#Open-APS-features-overview-of-hard-coded-limits).*

Notă: când folosiți **SMB**, **max-IOB** este calculat diferit față de AMA. În **AMA**, maxIOB este un parametru de siguranță pentru **IOB** bazal, în timp ce în modul SMB include și IOB al bolusului.

### Utilizați sensibilitatea dinamică

Aceasta este funcția [ISF dinamic](../DailyLifeWithAaps/DynamicISF.md). Când este activată, devin disponibile setări noi. Setările sunt explicate pe pagina [ISF dinamic](#dyn-isf-preferences).

### Utilizați Autosens

Aceasta este funcția [Autosens](#Open-APS-features-autosens). Când folosiți DynamicISF, Autosens nu poate fi folosit, deoarece sunt doi algoritmi diferiți care modifică aceeași variabilă (sensibilitatea).

Autosens analizează deviațiile glicemiei (pozitive/negative/neutre). Pe baza acestor deviații va încerca să-și dea seama cât de sensibil/rezistent sunteți și va ajusta rata bazală și ISF pe baza lor.

Când este activată, devin disponibile setări noi.

#### Sensibilitatea ridică ținta

Dacă această opțiune este activată, detectarea sensibilității (Autosens) poate ridica ținta atunci când este detectată sensibilitate (sub 100%). În acest caz, ținta dumneavoastră va fi ridicată cu procentul sensibilității detectate.

Dacă ținta este modificată din cauza detectării sensibilității, va fi afișată cu fundal verde pe ecranul principal.

![Țintă modificată de autosens](../images/main/main_target_modified_by_autosens.png)

Această setare este disponibilă când este activată una dintre opțiunile „Utilizați sensibilitatea dinamică” sau „Utilizați Autosens”.

#### Rezistența la insulină coboară ținta

Dacă această opțiune este activată, detectarea sensibilității (Autosens) poate coborî ținta atunci când este detectată rezistență (peste 100%). În acest caz, ținta dumneavoastră va fi coborâtă cu procentul rezistenței detectate.

Această setare este disponibilă când este activată una dintre opțiunile „Utilizați sensibilitatea dinamică” sau „Utilizați Autosens”.

### Activați SMB

Activați aceasta pentru a folosi funcția SMB. Dacă este dezactivată, nu se vor administra **SMB**. Cât timp rulează un [scenariu](Scenes.md) care setează SMB, scenariul decide, iar o notă de sub această setare spune acest lucru; setarea se aplică din nou când scenariul se încheie.

Când este activată, devin disponibile setări noi.

(Open-APS-features-enable-smb-with-high-temp-targets)=

#### Activați SMB cu ținte temporare ridicate

Dacă această setare este activată, **SMB** vor fi administrate chiar dacă utilizatorul a selectat o **țintă temporară** ridicată (definită ca 100 mg/dL sau 5,6 mmol/L și peste, indiferent de ținta din **Profil**). Fiți precaut când o activați: **SMB** pot deveni prea agresive dacă setările dumneavoastră nu sunt bine reglate sau dacă **Profilul** dumneavoastră variază frecvent (de exemplu, la copii).

Când această setare este dezactivată, o **țintă temporară** ridicată dezactivează **SMB**. De exemplu, dacă această opțiune este dezactivată, **SMB** pot fi dezactivate prin setarea unei **ținte temporare** de 100 mg/dL sau 5,6 mmol/L și peste. Această opțiune va dezactiva **SMB** indiferent de ce altă condiție încearcă să le activeze, cu excepția unei **ținte temporare** joase, precum **Mănânc în curând** (sau orice **țintă temporară** de 98 mg/dL sau 5,4 mmol/L și sub), care poate administra totuși **SMB** pentru a aduce **glicemia** spre țintă.

Această setare nu activează **SMB** de una singură. Cu o țintă temporară ridicată, **SMB** este administrat doar dacă una dintre celelalte setări de mai jos (de exemplu **Activați SMB întotdeauna** sau **Activați SMB cu COB**) o permite.

(Open-APS-features-enable-smb-always)=

#### Activați SMB întotdeauna

Dacă această setare este activată, SMB este întotdeauna activat (independent de COB, ținte temporare sau bolusuri). Dacă această setare este activată, celelalte setări de activare de mai jos nu au niciun efect. Totuși, dacă **Activați SMB cu ținte temporare ridicate** este dezactivată și este setată o țintă temporară ridicată, SMB vor fi dezactivate.

Această setare este disponibilă doar dacă **AAPS** detectează că folosiți o [sursă de glicemie fiabilă](#GettingStarted-TrustedBGSource), cu filtrare avansată. FreeStyle Libre 1 nu este considerat o sursă fiabilă, din cauza riscului de a repeta la nesfârșit date vechi de glicemie în cazul defectării senzorului.

Datele cu zgomot ar putea face **AAPS** să creadă că glicemia crește foarte rapid, ducând la administrarea unor SMB inutile. Pentru mai multe informații despre zgomot și netezirea datelor, vezi [aici](../CompatibleCgms/SmoothingBloodGlucoseData.md).

#### Activați SMB cu COB

Dacă această setare este activată, SMB este activat când COB este mai mare decât 0.

Această setare nu este vizibilă dacă „Activați SMB întotdeauna” este activată.

#### Activați SMB cu ținte temporare joase

Dacă această setare este activată, SMB este activat când este setată o țintă temporară (mănânc în curând, activitate, hipo, personalizată). Dacă această setare este activată, dar **Activați SMB cu ținte temporare ridicate** este dezactivată, SMB va fi activat când este setată o țintă temporară joasă (98 mg/dL sau 5,4 mmol/L și sub), dar dezactivat când este setată o țintă temporară ridicată.

Această setare nu este vizibilă dacă „Activați SMB întotdeauna” este activată.

#### Activați SMB după carbohidrați

Dacă este activată, SMB este activat timp de 6 ore după anunțarea carbohidraților, chiar dacă COB a ajuns la 0.

Din motive de siguranță, această setare este disponibilă doar dacă **AAPS** detectează că folosiți o sursă de glicemie fiabilă. Nu este vizibilă dacă „Activați SMB întotdeauna” este activată.

Această setare este disponibilă doar dacă **AAPS** detectează că folosiți o [sursă de glicemie fiabilă,](#GettingStarted-TrustedBGSource) cu filtrare avansată. FreeStyle Libre 1 nu este considerat o sursă fiabilă, din cauza riscului de a repeta la nesfârșit date vechi de glicemie în cazul defectării senzorului.

Datele cu zgomot ar putea face **AAPS** să creadă că glicemia crește foarte rapid, ducând la administrarea unor SMB inutile. Pentru mai multe informații despre zgomot și netezirea datelor, vezi [aici](../CompatibleCgms/SmoothingBloodGlucoseData.md).  
Această setare nu este vizibilă dacă „Activați SMB întotdeauna” este activată.

#### Interval SMB

Această funcție limitează frecvența SMB. Această valoare determină timpul minim între două SMB. Rețineți că bucla rulează de fiecare dată când sosește o valoare a glicemiei (în general la 5 minute). Scădeți 2 minute pentru a-i da buclei timp suplimentar să termine. De exemplu, dacă doriți ca SMB să fie administrat la fiecare rulare a buclei, setați aceasta la 3 minute.

Valoare implicită: 3 minute.

(Open-APS-features-max-minutes-of-basal-to-limit-smb-to)=

#### Maximul de minute de bazală la care să se limiteze SMB

Aceasta este o setare de siguranță importantă. Această valoare determină cât SMB poate fi administrat, pe baza cantității de insulină bazală dintr-un interval dat, atunci când este acoperit de COB.

O valoare mai mare permite ca SMB să fie mai agresiv. Ar trebui să începeți cu valoarea implicită de 30 de minute. După o anumită experiență, măriți valoarea în pași de 15 minute și observați efectele pe parcursul mai multor mese.

Se recomandă să nu setați valoarea peste 90 de minute, deoarece s-ar ajunge într-un punct în care algoritmul poate să nu mai poată face față unei scăderi a glicemiei cu bazală de 0 U/h („zero-temp”). Ar trebui să setați și alarme, mai ales dacă încă testați setări noi, care să vă avertizeze cu mult înainte de o hipoglicemie.

Valoare implicită: 30 minute.

#### Maximul UAM de minute de bazală la care să se limiteze SMB

Această setare vă permite să ajustați intensitatea SMB în timpul UAM, când nu mai sunt carbohidrați.

Valoare implicită: aceeași cu **Maximul de minute de bazală la care să se limiteze SMB**.

Această setare este vizibilă doar dacă „Activați SMB” și „Activați UAM” sunt activate.

(enable-uam)=

### Activați UAM

Cu această opțiune activată, algoritmul SMB poate recunoaște mesele neanunțate. Este util dacă uitați să anunțați **AAPS** despre carbohidrați, dacă îi estimați greșit și cantitatea introdusă este incorectă, sau dacă o masă bogată în grăsimi și proteine durează mai mult decât v-ați așteptat. Fără nicio introducere de carbohidrați, UAM poate recunoaște o creștere rapidă a glicemiei cauzată de carbohidrați, adrenalină etc. și încearcă să o corecteze cu SMB. Funcționează și invers: dacă glicemia scade rapid, poate opri SMB mai devreme.

**Prin urmare, UAM trebuie activat întotdeauna când se utilizează SMB.**

(key-aaps-features-minimal-carbs-required-for-suggestion)=

### Pragul de carbohidrați necesari

Numărul minim de grame de carbohidrați pentru afișarea unei alerte cu sugestia de carbohidrați. Consumul de carbohidrați suplimentari va fi sugerat atunci când designul de referință detectează că acesta are nevoie de carbohidrați. În acest caz veți primi o notificare care poate fi amânată cu 5, 15 sau 30 de minute.

Notificările „Carbohidrați necesari” pot fi trimise către Nightscout, dacă doriți; în acest caz va fi afișat și difuzat un anunț.

În orice caz, carbohidrații necesari vor fi afișați în secțiunea COB de pe ecranul principal.

![Afișați carbohidrații necesari pe ecranul principal](../images/main/main_screen_carbs_required.png)

### Setări avansate

Pentru referința completă a parametrilor (inclusiv setările care nu sunt tratate aici), vezi [documentația OpenAPS despre preferințe și setări de siguranță](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html).

**Utilizați întotdeauna media scurtă a diferenței în loc de diferența simplă** Dacă activați această funcție, **AAPS** folosește media scurtă a diferenței/glicemiei din ultimele 15 minute, care este de obicei media ultimelor trei valori. Aceasta ajută **AAPS** să fie mai stabil cu surse de date cu zgomot, precum xDrip și Libre.

**Multiplicator maxim de siguranță zilnic** Aceasta este o limită de siguranță importantă. Setarea implicită (care probabil nu necesită ajustare) este 3. Aceasta înseamnă că **AAPS** nu va avea voie niciodată să seteze o rată bazală temporară mai mare de 3 ori decât cea mai mare rată bazală orară programată în pompa și/sau profilul utilizatorului. Exemplu: dacă cea mai mare rată bazală a dumneavoastră este 1,0 U/h și multiplicatorul maxim de siguranță zilnic este 3, atunci **AAPS** poate seta o rată bazală temporară maximă de 3,0 U/h (= 3 x 1,0 U/h).

Valoare implicită: 3 (nu trebuie schimbată decât dacă este cu adevărat necesar și știți ce faceți)

**Multiplicatorul de siguranță al bazalei curente** Aceasta este o altă limită de siguranță importantă. Setarea implicită (care probabil nici ea nu necesită ajustare) este 4. Aceasta înseamnă că **AAPS** nu va avea voie niciodată să seteze o rată bazală temporară mai mare de 4 ori decât rata bazală orară curentă programată în pompa și/sau profilul utilizatorului.

Valoare implicită: 4 (nu trebuie schimbată decât dacă este cu adevărat necesar și știți ce faceți)

* * *

(Open-APS-features-auto-isf)=

## Auto ISF

**Auto ISF** este un algoritm **experimental** pentru utilizatori avansați. Se bazează pe OpenAPS SMB și adaugă reguli care fac factorul de sensibilitate la insulină (ISF) mai puternic sau mai slab, în funcție de comportamentul glicemiei dumneavoastră.

Este o funcție de dezvoltare: poate fi activată doar într-o [versiune dev](../AdvancedOptions/DevBranch.md) cu **Modul de inginerie** activat. Într-o versiune release obișnuită rămâne forțat dezactivată și de aceea nu este afișată în **Configurație → APS**. [Îndeplinirea obiectivelor](../SettingUpAaps/CompletingTheObjectives.md) nu o deblochează.

După selectare, **Setările** ei conțin setările OpenAPS SMB plus un grup **Setări AutoISF**:

- **Activați AutoISF**: pornește ajustările ISF. Fără aceasta, algoritmul se comportă ca OpenAPS SMB.
- **AutoISF min** și **AutoISF max**: cât de slab și cât de puternic poate deveni ISF, în același mod ca limitele Autosens. Cu valoarea implicită 1,0 efectul este dezactivat.
- **Ponderi**: fiecare controlează o regulă, iar valoarea implicită 0,0 dezactivează regula. 
  - cât timp glicemia **accelerează**, ISF este întărit (mai multă insulină);
  - cât timp glicemia **încetinește**, ISF este slăbit (mai puțină insulină);
  - cât timp glicemia este **sub țintă**, ISF este slăbit;
  - cât timp glicemia este **peste țintă**, ISF este întărit;
  - o pondere **postprandială** și o pondere de **durată** acționează după mese și când glicemia rămâne ridicată o perioadă lungă.
- **Raportul administrării SMB** (cu un minim, un maxim și un interval de glicemie): ce parte din insulina necesară poate fi administrată ca SMB.
- **Extensia maximă a intervalului SMB**: de câte ori poate fi depășită limita obișnuită a mărimii SMB ([numărul maxim de minute de bazală](#Open-APS-features-max-minutes-of-basal-to-limit-smb-to), implicit 30 de minute). Valoarea implicită 1 nu schimbă nimic; este posibilă o valoare de până la 5. Creșteți această valoare experimentală încet și cu precauție.
- **Pragul procentual IOB**: procentul din IOB maxim peste care SMB sunt dezactivate.

    {admonition} Doar pentru utilizatori experimentați
    :class: danger
    Cu valorile implicite, Auto ISF nu schimbă nimic. Fiecare valoare pe care o măriți face **AAPS** mai agresiv. Schimbați o singură valoare o dată, în pași mici, și urmăriți rezultatul timp de mai multe zile. Fiți extrem de atent cu un **AutoISF max** peste 2,5.

(Open-APS-features-advanced-meal-assist-ama)=

## Asistență avansată a mesei (AMA)

AMA, prescurtarea de la „advanced meal assist” (asistență avansată a mesei), este o funcție OpenAPS din 2017 (oref0). OpenAPS Advanced Meal Assist (AMA) permite sistemului să crească mai rapid bazala temporară după un bolus de masă, dacă introduceți carbohidrații în mod fiabil.

Puteți găsi mai multe informații în [documentația OpenAPS](https://newer-docs.readthedocs.io/en/latest/docs/walkthrough/phase-4/advanced-features.html#advanced-meal-assist-or-ama).

### Rată bazală maximă (OpenAPS „max-basal”)

Această setare de siguranță împiedică **AAPS** să poată administra vreodată o rată bazală periculos de mare și limitează rata bazală temporară la x U/h. Se recomandă setarea unei valori de bun simț. O recomandare bună este să luați cea mai mare rată bazală din profilul dumneavoastră și să o înmulțiți cu 4, dar cu cel puțin 3. De exemplu, dacă cea mai mare rată bazală din profilul dumneavoastră este 1,0 U/h, o puteți înmulți cu 4 pentru a obține o valoare de 4 U/h și să setați 4 ca parametru de siguranță.

Nu puteți alege orice valoare: din motive de siguranță există o „limită strictă”, care depinde de vârsta pacientului. „Limita strictă” pentru maxIOB este mai mică în AMA decât în SMB. Pentru copii valoarea este cea mai mică, iar pentru adulții cu rezistență la insulină este cea mai mare.

Parametrii fixați în cod în **AAPS** sunt:

- Copil: 2
- Adolescent: 5
- Adult: 10
- Adult cu rezistență la insulină: 12
- Gravidă: 25

*Vezi și [prezentarea generală a limitelor fixe (stabilite în cod)](#Open-APS-features-overview-of-hard-coded-limits).*

### IOB maxim pentru AMA

Acest parametru limitează IOB bazal maxim până la care **AAPS** mai funcționează. Dacă IOB este mai mare, nu se mai administrează insulină bazală suplimentară până când IOB bazal scade sub limită.

Valoarea implicită este 2, dar ar trebui să creșteți acest parametru încet, pentru a vedea cât de mult vă afectează și ce valoare vi se potrivește cel mai bine. Este diferit pentru fiecare persoană și depinde și de doza zilnică totală medie (DZT). Din motive de siguranță, există o limită care depinde de vârsta pacientului. „Limita strictă” pentru maxIOB este mai mică în AMA decât în SMB.

- Copil: 3
- Adolescent: 5
- Adult: 7
- Adult cu rezistență la insulină: 12
- Gravidă: 25

*Vezi și [prezentarea generală a limitelor fixe (stabilite în cod)](#Open-APS-features-overview-of-hard-coded-limits).*

### Utilizați Autosens (AMA)

Aici puteți alege dacă doriți să folosiți sau nu Autosens din [detectarea sensibilității](../DailyLifeWithAaps/SensitivityDetectionAndCob.md).

### Autosens adaptează țintele

Dacă această opțiune este activată, Autosens poate ajusta și țintele (pe lângă bazală și ISF). Astfel **AAPS** poate lucra mai „agresiv” sau nu. Ținta reală poate fi atinsă mai repede în acest fel.

### Setări avansate

- În mod normal, nu trebuie să schimbați setările din acest dialog!
- Dacă totuși doriți să le schimbați, asigurați-vă că înțelegeți ce faceți; vezi referința completă a parametrilor în [documentația OpenAPS despre preferințe și setări de siguranță](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html).

**Utilizați întotdeauna media scurtă a diferenței în loc de diferența simplă** Dacă activați această funcție, **AAPS** folosește media scurtă a diferenței/glicemiei din ultimele 15 minute, care este de obicei media ultimelor trei valori. Aceasta ajută **AAPS** să lucreze mai stabil cu surse de date cu zgomot, precum xDrip și Libre.

**Multiplicator maxim de siguranță zilnic** Aceasta este o limită de siguranță importantă. Setarea implicită (care probabil nu necesită ajustare) este 3. Aceasta înseamnă că **AAPS** nu va avea voie niciodată să seteze o rată bazală temporară mai mare de 3 ori decât cea mai mare rată bazală orară programată în pompa utilizatorului. Exemplu: dacă cea mai mare rată bazală a dumneavoastră este 1,0 U/h și multiplicatorul maxim de siguranță zilnic este 3, atunci **AAPS** poate seta o rată bazală temporară maximă de 3,0 U/h (= 3 x 1,0 U/h).

Valoare implicită: 3 (nu trebuie schimbată decât dacă este cu adevărat necesar și știți ce faceți)

**Multiplicatorul de siguranță al bazalei curente** Aceasta este o altă limită de siguranță importantă. Setarea implicită (care probabil nici ea nu necesită ajustare) este 4. Aceasta înseamnă că **AAPS** nu va avea voie niciodată să seteze o rată bazală temporară mai mare de 4 ori decât rata bazală orară curentă programată în pompa utilizatorului.

Valoare implicită: 4 (nu trebuie schimbată decât dacă este cu adevărat necesar și știți ce faceți)

**Divizorul DIA pentru amânarea bolusului** Funcția „amânarea bolusului” acționează după un bolus de masă. **AAPS** nu setează rate bazale temporare mici după o masă, în intervalul egal cu DIA împărțit la parametrul „amânarea bolusului”. Valoarea implicită este 2. Aceasta înseamnă că, la un DIA de 5 ore, „amânarea bolusului” ar dura 5 ore : 2 = 2,5 ore.

Valoare implicită: 2

* * *

(Open-APS-features-overview-of-hard-coded-limits)=

## Prezentare generală a limitelor fixe (stabilite în cod)

|            | Copil | Adolescent | Adult | Adult cu rezistență la insulină | Gravidă |
| ---------- | ----- | ---------- | ----- | ------------------------------- | ------- |
| MAXBOLUS   | 5     | 10         | 17    | 25                              | 60      |
| MINDIA     | 5     | 5          | 5     | 5                               | 5       |
| MAXDIA     | 9     | 9          | 9     | 9                               | 10      |
| MINIC      | 2     | 2          | 2     | 2                               | 0,3     |
| MAXIC      | 100   | 100        | 100   | 100                             | 100     |
| MAXIOB_AMA | 3     | 5          | 7     | 12                              | 25      |
| MAXIOB_SMB | 7     | 13         | 22    | 30                              | 70      |
| MAXBASAL   | 2     | 5          | 10    | 12                              | 25      |