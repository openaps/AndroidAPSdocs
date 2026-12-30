(operation-of-aaps-via-your-wear-os-smartwatch)=

# Controlul de la distanță de pe un ceas Wear OS

(Watchfaces-aaps-watchfaces)=

## Cadrane AAPS

```{warning}
Cadranele clasice **AAPS** funcționează numai pe Wear OS 5 și versiuni mai vechi, iar Wear OS 5 le limitează deja. Pe **Wear OS 6 și versiuni mai noi**, aplicația de pe ceas instalează în schimb un singur cadran în formatul Watch Face Format de la Google: cadranul dumneavoastră personalizat sub formă de imagine sau **Cadranul cu complicații**. Consultați [Modificările cadranelor Wear OS](#wearos-watchface-changes) pentru ce nu mai funcționează pe fiecare versiune de Wear OS și [cadranul instalat de AAPS](#wearos-aaps-v4-watchface) pentru Wear OS 6.
```

Pe Wear OS 5 și versiuni mai vechi, mai multe cadrane clasice sunt incluse în aplicația **AAPS** de pe ceas. Ele afișează valoarea glicemiei cu variația, IOB, rata bazală activă și un grafic al valorilor citite. Pe ele funcționează două atingeri:

* Apăsați de două ori valoarea glicemiei pentru a deschide meniul principal **AAPS**
* Apăsați de două ori graficul pentru a schimba intervalul de timp al acestuia

Pe orice versiune de Wear OS, [complicațiile](#Watchfaces-complications) și [panourile](#WearOsSmartwatch-wear-os-tiles) descrise pe această pagină funcționează cu orice cadran care are loc pentru ele.

## Configurare

Activați **Ceas** în [**Configurație** > **Comunicare**](#Config-Builder-wear).

Pentru a administra bolusuri sau a face alte acțiuni de pe ceas, activați **Control Wear**. Opțiunile asistentului de bolusare pentru ceas se setează în același loc: consultați [Setări > Ceas](#preferences-wear). Cât timp **Control Wear** este dezactivat, telefonul refuză orice tratament sau schimbare de mod trimisă de pe ceas, iar ceasul afișează *„Controlul Wear este dezactivat în setările Ceas de pe telefon.”*

Cu **Deschideți modulul** de pe cardul **Ceas** deschideți ecranul Ceas:

![Ecranul modulului Ceas](../images/screens/wear_plugin.png)

Primul rând afișează numele ceasului conectat sau **(Niciun ceas conectat)**. Din acest ecran puteți

* Retrimiteți toate datele. Ar putea fi de ajutor dacă ceasul nu a fost conectat de ceva timp, și doriți să transmiteți informația către ceas.
* Deschideți setările pe ceas direct de pe telefon.
* Alege ce cadran instalează **AAPS** pe ceas (**Cadran instalat pe ceas**: cadranul dumneavoastră personalizat sau cadranul cu complicații). Acest card este afișat numai cât timp este conectat un ceas cu **Wear OS 6** sau mai nou. Consultați [cadranul instalat de AAPS](#wearos-aaps-v4-watchface).
* Gestionați **Cadranul personalizat** (cardul este afișat cât timp este conectat un ceas): **Încărcați cadranul** trimite un cadran personalizat pe ceas, **Info cadran** afișează detaliile cadranului încărcat și câmpurile pe care le conține, **Mai multe cadrane de ceas** deschide [site-ul de schimb](../ExchangeSiteCustomWatchfaces/index.md) în browser, iar **Exportați șablonul** salvează un șablon pe care îl puteți modifica. Sub butoane este afișată o previzualizare a cadranului încărcat. Consultați [Trecerea la un cadran AAPS](#WearOS_changing-to-AAPS-watchface).

Asigurați-vă că notificările de la AAPS nu sunt blocate pe ceas. Confirmarea unei acțiuni (spre exemplu bolus, țintă temporară) vine printr-o notificare pe care va trebui să o glisați și să o bifați.

## Accesarea meniului principal al AAPS

![Meniul principal AAPS de pe ceas](../images/wearos/main_menu.png)

Pentru a deschide meniul principal **AAPS**, folosiți una dintre variante:

* deschideți **AAPS** din lista de aplicații a ceasului
* apăsați o complicație **AAPS** care deschide meniul, consultați [Setări legate de complicații](#WearOsSmartwatch-complication-settings)
* apăsați panoul **Grafic glicemie** cu **Acțiune la atingere** setată pe **Meniul principal**, consultați [Setări panouri](#WearOsSmartwatch-wear-os-tiles)
* pe un cadran clasic **AAPS**, apăsați de două ori valoarea glicemiei

(WearOsSmartwatch-loop-status)=

## Ecranul Stare buclă

Ecranul **Stare buclă** oferă un rezumat al activității buclei, fără să scoateți telefonul. Deschideți-l din meniul principal AAPS (**Stare buclă** sau **Stare → Buclă**) sau apăsând complicația **Glicemie**. Meniul **Stare** are și o pagină **Pompă** și o pagină **TDD** cu dozele zilnice totale.

![Meniul Stare: Pompă, Buclă și TDD](../images/wearos/status_menu.png)

![Ecranul Stare buclă](../images/wearos/loop_status.png)

Ecranul este o listă de carduri. Derulați în jos pentru a le vedea pe toate:

* **Mod de funcționare** — modul curent (buclă închisă, buclă deschisă, LGS, suspendat, deconectat…) și, pentru un mod temporar, cât timp mai rulează.
* **Rezultat buclă** — când a rulat bucla ultima dată și bazala temporară sau SMB-ul solicitat de aceasta.
* **Scenariu** — numai cât timp este activ un [scenariu](#scenes-from-watch): numele lui, timpul rămas (sau **Până este încheiat** pentru un scenariu fără oră de încheiere) și scenariul de **Continuare** care pornește când se termină acesta.
* **Ținte** — ținta dumneavoastră și ținta temporară, dacă rulează una.
* **Profil** — numele profilului activ, cu **Procentaj** și **Decalaj** atunci când nu au valorile implicite. O schimbare temporară de profil este evidențiată și arată cât timp mai rulează și profilul la care **Revenire la** când se termină.
* **Sensibilitate** — aceleași rânduri ca pe chipul de sensibilitate de pe ecranul principal al telefonului: valoarea autosens și ISF-ul din profil, variabil și efectiv.

O mică pictogramă de scenariu lângă un mod de funcționare, o țintă temporară sau o schimbare de profil înseamnă că acestea au fost **setate de scenariul activ**. Aceeași pictogramă este afișată în selectorul **Mod de funcționare**.

![Cardul Profil cu o schimbare temporară de profil setată de un scenariu](../images/wearos/loop_status_profile_scene.png)

(WearOsSmartwatch-bolus-calculator)=

## Calculatorul de bolus de pe ceas

Deschideți **Calculator** din meniul principal **AAPS**, din [panoul Acțiuni](#WearOsSmartwatch-wear-os-tiles) sau dintr-o complicație setată să deschidă asistentul. Parcurge câteva pagini; glisați de la dreapta la stânga pentru a merge mai departe:

| CH                                                                       | Solicitare                                                               | Rezultat                                                              | Calcul                                                                             | Confirmați                                                               |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| ![Pagina Carbohidrați](../images/wearos/calculator/calculator_carbs.png) | ![Pagina Solicitare](../images/wearos/calculator/calculator_request.png) | ![Pagina Rezultat](../images/wearos/calculator/calculator_result.png) | ![Detaliile calculului](../images/wearos/calculator/calculator_result_details.png) | ![Pagina Confirmare](../images/wearos/calculator/calculator_confirm.png) |

1. **Carbohidrați**: introduceți carbohidrații cu butoanele **+10**, **+5**, **−** și **+**.
2. **Solicitare**: ultima pagină înainte ca telefonul să preia controlul. Afișează ce ați introdus: carbohidrații și, dacă le folosiți, tipul de masă, timpul carbohidraților și procentajul, consultați [Pagini opționale](#WearOsSmartwatch-calculator-optional-pages). Apăsați bifa pentru a trimite datele către telefon, care execută calculul.
3. **Rezultat**: bolusul propus de **AAPS**, cu carbohidrații dedesubt: carbohidrații de acum și eCarbs de mai târziu, timpul carbohidraților și clopoțelul mementoului de masă. Ajustați doza cu **−** și **+**, consultați mai jos. Derulați în jos până la cardul **Calcul**: apăsați-l pentru a vedea fiecare rând al calculului, la fel ca pe telefon.
4. **Confirmare**: glisați la a doua pagină și apăsați bifa. Telefonul administrează bolusul și înregistrează carbohidrații.

(WearOsSmartwatch-calculator-optional-pages)=

### Pagini opționale

Trei setări ale ceasului adaugă fiecare câte o pagină după **Carbohidrați**. Sunt dezactivate în mod implicit. Deschideți meniul principal **AAPS**, apoi **Setări** > **Interfață** și activați-le pe cele dorite; când sunt active mai multe, paginile apar în ordinea **Tip masă**, **Timp carbohidrați**, **Procentaj**. Punctele din partea de jos a calculatorului arată câte pagini are.

| Setări                                                                                  | Tip masă                                                                 | Timp carbohidrați                                                                 | Procentaj                                                                  |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| ![Setările calculatorului pe ceas](../images/wearos/calculator/calculator_settings.png) | ![Pagina Tip masă](../images/wearos/calculator/calculator_meal_type.png) | ![Pagina Timp carbohidrați](../images/wearos/calculator/calculator_carb_time.png) | ![Pagina Procentaj](../images/wearos/calculator/calculator_percentage.png) |

* **Calculator tip masă**: **Pâine**, **Prăjitură** sau **Pizza**, care împarte carbohidrații unei mese cu absorbție lentă în carbohidrați de acum și eCarbs de mai târziu, consultați [Alegerea tipului de masă](#WearOsSmartwatch-wizard-meal-type).
* **Calculator timp carbohidrați**: minutele până când mâncați, cu un clopoțel **Setați alarma** pentru mementoul de masă, consultați [Timpul carbohidraților și mementoul de masă](#WearOsSmartwatch-wizard-carb-time).
* **Calculator Procentaj**: un procentaj din bolusul calculat, de exemplu 70 % când doriți o doză mai mică. Pornește de la **Procentaj bolus** din [Setări asistent bolusare](#Preferences-deliver-this-part-of-bolus-wizard-result) ale telefonului, 100 % dacă nu l-ați schimbat. Consultați și nota de la [Ajustarea bolusului pe pagina de rezultat](#WearOsSmartwatch-wizard-result).

(WearOsSmartwatch-wizard-result)=

### Ajustarea bolusului pe pagina de rezultat

Pagina de rezultat afișează bolusul propus de **AAPS**, împreună cu un buton **−** și un buton **+**. Folosiți-le pentru a ajusta doza înainte de a o confirma, fără a reveni la telefon.

| Propus                                                                        | Mai mult                                                                           | Mai puțin                                                                          |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| ![Bolusul propus](../images/wearos/calculator/calculator_result_proposed.png) | ![Bolusul majorat cu 0,20 U](../images/wearos/calculator/calculator_result_up.png) | ![Bolusul redus cu 0,10 U](../images/wearos/calculator/calculator_result_down.png) |

* Fiecare apăsare modifică bolusul cu **un pas al pompei dumneavoastră**, astfel încât cantitățile oferite corespund întotdeauna cu ce poate administra efectiv pompa.
* **Apăsați lung** un buton pentru a continua modificarea valorii. Cu cât țineți apăsat mai mult, cu atât merge mai repede.
* Nu puteți coborî sub **0 U** și nici depăși setarea **bolus maxim**.

Totalul curent este afișat pe pagina de rezultat, astfel încât vedeți mereu cantitatea pe care urmează să o confirmați. Modificarea este afișată după carbohidrați, de exemplu *(+0,20 U)*, iar butonul folosit devine verde pentru mai mult sau roșu pentru mai puțin.

Dacă **AAPS** a trebuit să limiteze doza, de exemplu pentru că bolusul calculat depășește setarea **bolus maxim**, un rând de avertizare de culoare chihlimbar, sub total, indică acest lucru (de exemplu *„Bolus constraint applied”*). Același lucru se aplică și unei cantități limitate de carbohidrați.

```{note}
**Aceasta nu este același lucru cu Calculator Procentaj**

Setarea **Calculator Procentaj** vă permite să introduceți un *procentaj* din bolusul calculat **înainte** de apariția paginii de rezultat. Butoanele **−** și **+** ajustează *cantitatea finală* **pe** pagina de rezultat. Le puteți folosi pe amândouă.
```

(WearOsSmartwatch-wizard-meal-type)=

### Alegerea tipului de masă

Calculatorul de pe ceas poate împărți carbohidrații unei mese cu absorbție lentă în carbohidrați de acum și eCarbs de mai târziu, ca [tipul de carbohidrați](#AapsScreens-carbs-type) din asistentul de pe telefon. Activați **Calculator tip masă** în **Setări** > **Interfață** de pe ceas. Setarea este dezactivată în mod implicit, iar pagina **Tip masă** este atunci omisă.

* După ce introduceți carbohidrații, o pagină **Tip masă** afișează trei pictograme: **Pâine**, **Prăjitură** și **Pizza**. Apăsați o pictogramă: numele ei și carbohidrații pe care îi dă apar sub pictograme, de exemplu *65 g* pentru pâine sau *52+22 g* pentru pizza (52 g acum și 22 g de eCarbs mai târziu). **Pâine** este opțiunea implicită și păstrează toți carbohidrații pentru acum.
* Paginile de solicitare și de confirmare afișează carbohidrații în același mod (*52+22 g*). Pagina de rezultat afișează și când încep eCarbs și cât durează.
* Bolusul este calculat numai pentru carbohidrații consumați acum. Împărțirea folosește aceleași valori ca asistentul de pe telefon.

(WearOsSmartwatch-wizard-carb-time)=

### Timpul carbohidraților și mementoul de masă

Cu **Calculator timp carbohidrați** activat în **Setări** > **Interfață** de pe ceas, o pagină **Timp carbohidrați** urmează după carbohidrați: minutele până când mâncați, ca [timpul carbohidraților](#aaps-screens-bolus-wizard) din asistentul de pe telefon. **Acum** este opțiunea implicită. **−** și **+** îl mută în pași de 5 minute, până la o oră înainte sau după momentul actual. Un moment din trecut este pentru carbohidrații pe care i-ați consumat deja.

Pentru un moment din viitor, apare sub valoare un clopoțel **Setați alarma**. Este activat în mod implicit; apăsați-l pentru a-l dezactiva. Paginile de solicitare și de rezultat afișează timpul carbohidraților, de exemplu *+30 min*, și clopoțelul. Telefonul înregistrează carbohidrații la acel moment, mută odată cu ei eCarbs ale tipului de masă și pornește mementoul **Este timpul să mâncați**.

| Rezultat                                                                                                         | Grafic glicemie                                                                          | Se rulează                                                                   | Este timpul să mâncați                                                    |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| ![Pagina de rezultat cu un timp al carbohidraților](../images/wearos/calculator/calculator_result_carb_time.png) | ![Mementoul în graficul glicemiei](../images/wearos/eat_reminder/eat_reminder_graph.png) | ![Mementoul în curs](../images/wearos/eat_reminder/eat_reminder_running.png) | ![Mementoul sună](../images/wearos/eat_reminder/eat_reminder_ringing.png) |

Mementoul se află și pe ceas, deci sună și când telefonul nu este la îndemână:

* Ecranul **Grafic glicemie**, panoul **Grafic glicemie** și graficul **Cadranului cu complicații** desenează o linie portocalie întreruptă acolo unde sună mementoul, cu minutele rămase lângă ea.
* Cât timp rulează, în fluxul de notificări se află o notificare silențioasă **Este timpul să mâncați** cu **Stop** și **+5 min**. Revine când o ștergeți prin glisare, până se încheie mementoul.
* Când sosește momentul, ceasul vibrează și apoi din nou la fiecare jumătate de minut, timp de cinci minute, până când răspundeți. Notificarea oferă **Opriți sunetul** și **+5 min**, iar ștergerea ei prin glisare oprește de asemenea sunetul.

**Stop**, **Opriți sunetul** și **+5 min** fac același lucru pe ceas, pe telefon și pe un **AAPSClient**, iar toate afișează același memento.

(Watchfaces-complications)=

## Complicații

*Complicația* este un termen din ceasornicăria tradițională, unde descrie un adaos la cadranul principal - o altă fereastră mică sau un sub-cadran (cu data, ziua săptămânii, faza lunii etc.). Wear OS 2.0 permite diverșilor furnizori de date, cum ar fi aplicația de vremea, notificările, contoarele de fitness și multe altele - să fie adăugate la orice față de ceas care acceptă complicații.

Aplicația AAPS Wear OS acceptă complicații începând cu versiunea `2.6` și permite oricărui cadran terț care acceptă complicații să fie configurat să afișeze date legate de AAPS (glicemie cu tendința, IOB, COB etc.).

Complicațiile servesc și ca **scurtătură** către funcțiile AAPS. Prin apăsarea pe ele puteți deschide meniurile și dialogurile legate de AAPS (în funcție de tipul de complicație și configurație).

![Cadranul cu complicații, fiecare spațiu umplut cu o complicație AAPS](../images/wearos/complications_on_watchface.png)

### Tipuri de complicații

Aplicația AAPS Wear OS oferă numai date brute, conform unor formate predefinite. Depinde de dezvoltatorul terț al feței de ceas să decidă unde și cum să afișeze complicațiile, inclusiv modul de prezentare, margine, culoare și font. Din multele tipuri de complicații Wear OS disponibile, AAPS folosește:

* `SHORT TEXT` - Conține două rânduri de text, de câte 7 caractere, uneori numite valoare și etichetă. De obicei, redat în interiorul unui cadran sau a unei mici buline - unul sub altul, sau lateral unul de altul. Este o complicație foarte limitată ca spațiu. AAPS încearcă să înlăture caracterele care nu sunt necesare pentru a se încadra: prin rotunjirea valorilor, înlăturarea zerourilor de la începutul și sfârșitul valorilor, șamd.
* `LONG TEXT` - Conține două rânduri de text, de câte aproximativ 20 de caractere. De obicei, redat în interiorul unui dreptunghi sau al unui cadran lung - unul sub altul. Este folosit pentru mai multe detalii și stare textuală.
* `RANGED VALUE` - Folosit pentru valori dintr-un interval predefinit, cum ar fi un procentaj. Conține o pictogramă și o etichetă și este de obicei afișată ca un indicator circular de progres.
* `LARGE IMAGE` - Imagine de fundal personalizată care poate fi folosită (când cadranul o acceptă) ca fundal.
* `SMALL IMAGE` / `MONOCHROMATIC IMAGE` - O pictogramă mică. Într-un spațiu `SMALL IMAGE`, AAPS o desenează în culorile proprii; într-un spațiu `MONOCHROMATIC IMAGE`, cadranul îi dă culoarea.

### Configurarea complicațiilor

Pentru a adăuga o complicație pe cadran, configurați-o apăsând lung și apoi apăsând pictograma roată dințată de dedesubt. În funcție de modul specific în care se configurează o față de ceas - fie apăsați pe înlocuitori fie intrați in meniul de configurare al fețelor de ceas pentru complicații. Complicațiile AAPS sunt grupate în meniul AAPS.

Când configurați complicații pe ceas, Wear OS va prezenta și va filtra lista de complicații care se pot potrivi în locul selectat pe ceas. Dacă anumite complicații nu pot fi găsite în listă, este probabil din cauza faptului că acel tip nu poate fi utilizat pentru locul respectiv.

### Complicații oferite de AAPS

AAPS oferă complicațiile de mai jos. „Deschide” este ce face o apăsare când **Acțiune la atingerea complicației** este lăsată pe **Implicit**, consultați [Setări legate de complicații](#WearOsSmartwatch-complication-settings).

**Glicemie**

* **Glicemie** (`SHORT TEXT`, deschide *Stare buclă*): valoarea glicemiei cu săgeata de tendință pe primul rând, vechimea valorii citite și variația pe al doilea.
* **Glicemia (mare)** (`SHORT TEXT`, deschide *Grafic glicemie*): numai valoarea glicemiei pe primul rând, astfel încât cadranul să o poată desena mare. Vechimea și săgeata de tendință sunt pe al doilea rând.
* **Grafic glicemie** (`SMALL IMAGE` / `LARGE IMAGE`, deschide *Grafic glicemie*): graficul glicemiei sub formă de imagine, pentru cadrane cu spațiu pentru imagine. Acesta este graficul de pe **Cadranul cu complicații**.
* **Stare completă** (`LONG TEXT`, deschide *Meniu*): majoritatea datelor pe un singur rând: valoarea glicemiei cu săgeata de tendință, variația și vechimea valorii citite, apoi carbohidrații activi, insulina activă și rata bazală.
* **Stare completă (întoarsă)** (`LONG TEXT`, deschide *Meniu*): la fel, cu cele două rânduri inversate, pentru cadranele care afișează numai unul dintre cele două rânduri ale unui spațiu `LONG TEXT`.

**Insulină și carbohidrați**

* **Pictogramă IoB** (`SHORT TEXT`, deschide *Bolus*): insulina activă cu o pictogramă de seringă.
* **IoB Detaliat** (`SHORT TEXT`, deschide *Bolus*): insulina activă totală pe primul rând, părțile de bolus și de bazală pe al doilea.
* **Pictogramă CoB** (`SHORT TEXT`, deschide *Asistent*): carbohidrații activi cu o pictogramă de carbohidrați.
* **CoB Detaliat** (`SHORT TEXT`, deschide *Asistent*): carbohidrații activi acum pe primul rând, carbohidrații care urmează încă (eCarbs) pe al doilea.
* **CoB & IoB** (`SHORT TEXT`, deschide *Asistent*): insulina activă pe primul rând, carbohidrații activi pe al doilea.

**Bazală și țintă**

* **Rată bazală** (`SHORT TEXT`, deschide *Meniu*): rata bazală curentă.
* **BR & IoB** (`SHORT TEXT`, deschide *Meniu*): insulina activă pe primul rând, rata bazală pe al doilea.
* **RB & Țintă** (`SHORT TEXT`, deschide *Selectorul Țintă temporară*): ținta pe primul rând, cu timpul rămas când rulează o țintă temporară, și rata bazală pe al doilea.
* **Țintă** (`RANGED VALUE` / `SHORT TEXT`, deschide *Selectorul Țintă temporară*): ținta pe primul rând și, cât timp rulează o țintă temporară, timpul ei rămas pe al doilea. {bdg-info}`AAPS 4.0.2+` Ca indicator, arată și cât timp a mai rămas din ținta temporară. Indicatorul este plin la început și gol la sfârșit. Fără o țintă temporară, este gol. Vedeți [Bare laterale](#wearos-overview-watchface-side-bars) la Cadranul cu prezentare generală.
* **BR, CoB & IoB** (`SHORT TEXT`, deschide *Meniu*): rata bazală pe primul rând, carbohidrații activi și insulina activă pe al doilea.

**Buclă și telefon**

* **Mod de funcționare** (`SMALL IMAGE` / `ICON`, deschide *selectorul Mod de funcționare*): modul curent al buclei sub formă de pictogramă: buclă închisă, buclă deschisă, suspendare la glicemie scăzută, suspendat, deconectat sau dezactivat. O apăsare deschide un selector cu schimbările de mod permise în acel moment, de exemplu **Suspendați bucla**, **Deconectați pompa**, **Reluați bucla** sau **Reconectați pompa**. Același selector se află în meniul principal **AAPS**, la **Mod de funcționare**.
* **Baterie dispozitiv/telefon** (`RANGED VALUE` / `SHORT TEXT` / `ICON`, deschide *Meniu*): bateria telefonului **AAPS**, ca indicator cu o pictogramă de baterie, ca număr sau doar ca pictogramă. Se actualizează odată cu celelalte date **AAPS**, de obicei la fiecare 5 minute, cu o nouă valoare citită.
* **Rezervor** {bdg-info}`AAPS 4.0.2+` (`RANGED VALUE` / `SHORT TEXT`, deschide *Meniu*): insulina rămasă în pompă, ca indicator cu o pictogramă de rezervor sau ca număr. O pompă plasture își măsoară rezervorul doar până la o limită. O pompă Omnipod afișează „50+ U” cu indicatorul plin până când are mai puțin de 50 U. Pentru alte pompe, indicatorul este plin la 200 U sau mai mult.

Selectorul **Mod de funcționare**, așa cum se deschide din complicație, din meniul principal sau din panoul Mod de funcționare:

![Selectorul modului de funcționare cu modurile la care puteți trece](../images/wearos/running_mode_picker.png)

(WearOsSmartwatch-temp-target-picker)=

### Selectorul Țintă temporară

{bdg-info}`AAPS 4.0.2+` Selectorul **Țintă temporară** este o listă a țintelor temporare pe care le puteți porni. O apăsare pe complicația **RB & Țintă** sau pe complicația **Țintă** îl deschide. Îl deschid și **Țintă temporară** din meniul principal, **Țintă temporară** de pe panoul Acțiuni și **Presetări** de pe panoul Țintă temporară. Înainte de 4.0.2, acestea deschideau dialogul pentru o țintă temporară personalizată.

| Rulează o țintă temporară                                                                                                     | Presetări pe care le-ați creat pe telefon                                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Selectorul Țintă temporară cu ținta temporară în curs, Anulați și prima presetare](../images/wearos/temp_target_picker.png) | ![Selectorul Țintă temporară cu două presetări ale utilizatorului și Țintă temporară personalizată](../images/wearos/temp_target_picker_own_presets.png) |

* **Partea de sus** afișează ținta folosită acum, cu unitatea ei. Pentru o țintă temporară cu sfârșit, afișează și timpul rămas. O pictogramă de scenariu lângă timp înseamnă că [scenariul](#scenes-from-watch) activ a setat ținta.
* **Anulați** oprește ținta temporară în curs. Apare numai cât timp rulează o țintă temporară.
* **Presetările de pe telefon**, în aceeași ordine ca pe telefon. Primele sunt **Mănânc în curând**, **Antrenament** și **Hipoglicemie**, apoi presetările create de dumneavoastră, cu un creion mov. Fiecare presetare își afișează ținta și durata. Pentru a adăuga sau a schimba o presetare, vedeți [Stabilirea și gestionarea țintelor temporare](#TempTargets-manage-v4).
* **Țintă temporară personalizată** deschide dialogul în care setați chiar dumneavoastră durata și ținta.

O apăsare pe un rând trimite solicitarea către telefon. Confirmați-o pe ceas, ca pentru orice altă acțiune.

Cât timp rulează un [scenariu](../DailyLifeWithAaps/Scenes.md), telefonul refuză o țintă temporară nouă, cu excepția **Hipoglicemie**, iar ceasul afișează mesajul telefonului. Vedeți [Ce nu puteți schimba cât timp rulează un scenariu](#scenes-locks).

Ceasul primește lista de presetări de la telefon. Un telefon cu un **AAPS** mai vechi de 4.0.2 nu trimite nicio listă. În acest caz, selectorul afișează cele trei presetări fixe **Mănânc**, **Antrenament** și **Hipoglicemie**, fără țintă și durată, și niciuna dintre presetările create de dumneavoastră.

(WearOsSmartwatch-complication-settings)=

### Setări legate de complicații

În meniul principal **AAPS** de pe ceas, deschideți **Setări** > **Complicație**:

![Setări > Complicație pe ceas](../images/wearos/settings_complication.png)

* **Acțiune la atingerea complicației** (implicit `Default`): ce deschide o apăsare pe o complicație **AAPS**, pentru toate complicațiile deodată: 
  * *Default*: ce deschide complicația însăși, consultați lista de mai sus
  * *Menu*: meniul principal **AAPS**
  * *Calculator*: calculatorul de bolus
  * *Treatment*: dialogul de tratament, insulină și carbohidrați
  * *eCarbs*: dialogul eCarbs
  * *Status*: meniul de stare
  * *Running mode*: selectorul modului de funcționare. Necesită **Control Wear** activat în setările Ceas de pe telefon; în caz contrar se deschide în schimb meniul principal.
  * *None*: o apăsare nu face nimic
* **Interval de timp grafic glicemie** (implicit `3 hours`): câte ore afișează complicația **Grafic glicemie**, 1, 3 sau 6. Panoul Grafic glicemie are propria setare.
* **Unicode în complicații** (implicit `On`): complicațiile folosesc simboluri Unicode precum `Δ` pentru variație, `⁞` ca separator și `⎍` pentru rata bazală. Aspectul lor depinde de fontul cadranului. Dezactivați această opțiune (`Off`) când un cadran le desenează ca pătrate sau spații goale.

(WearOsSmartwatch-wear-os-tiles)=

## Panouri Wear OS

Panourile sunt paginile la care ajungeți glisând de pe cadran. **AAPS** oferă șapte, fiecare fiind un set de până la patru butoane. O apăsare pe un buton deschide dialogul corespunzător pe ceas sau vă cere să confirmați, iar apoi telefonul face lucrarea. Un panou este o scurtătură, nu un afișaj de stare: nu păstrează starea aplicației de pe telefon.

Înainte de a folosi panourile, activați **Control Wear** în [Setări > Ceas](#preferences-wear).

### Adăugarea unui panou

Există două modalități, în funcție de ceas și de telefon:

1. Pe ceas: glisați de pe cadran dincolo de ultimul panou până la **Adăugare panou** și alegeți un panou **AAPS**. Pe majoritatea ceasurilor, o apăsare lungă pe un panou deschide și vizualizarea de adăugare și eliminare.
2. Pe telefon, în aplicația companion pentru ceasul dumneavoastră (**Galaxy Wearable** pentru Samsung, **Wear OS** pentru alte mărci): deschideți **Panouri**, apăsați **Adăugare** și alegeți panourile **AAPS** dorite. Ordinea panourilor poate fi schimbată prin tragere.

![Cele șapte panouri AAPS în aplicația companion](../images/wearos/tiles/tiles_list_companion_app.png)

### Setări panouri

Panourile **Acțiuni**, **Țintă temporară**, **Grafic glicemie** și **Scenariu** au setări pe ceas. Deschideți meniul principal **AAPS**, apoi **Setări** > **Panouri** și alegeți panoul. O apăsare lungă pe panou îi deschide și setările, cu excepția ceasurilor Pixel. Celelalte trei panouri sunt completate de pe telefon și nu au nimic de setat pe ceas.

| Meniul principal                                                                | Setări                                                                | Panouri                                                                    |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| ![Meniul principal AAPS, Setări](../images/wearos/tiles/tile_settings_menu.png) | ![Setări, Panouri](../images/wearos/tiles/tile_settings_settings.png) | ![Panouri, alegeți panoul](../images/wearos/tiles/tile_settings_tiles.png) |

Setările unui panou sunt o listă a celor patru locuri ale sale. Apăsați un loc pentru a alege ce afișează sau **Niciuna** pentru a-l lăsa gol.

| Apăsare lungă pe panou                                                                              | Setările panoului Țintă temporară                                                                                        |
| --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| ![Apăsare lungă pe un panou, apăsați creionul](../images/wearos/tiles/tile_settings_long_press.png) | ![Setările panoului Țintă temporară, o intrare pentru fiecare loc](../images/wearos/tiles/tile_settings_temp_target.png) |

Fiecare panou are patru locuri. Un panou cu mai multe intrări decât atât le afișează pe primele patru.

### Panoul Acțiuni

![Panoul Acțiuni](../images/wearos/tiles/tile_actions.png)

Scurtături către dialogurile aplicației **AAPS** de pe ceas. Alegeți până la patru dintre acestea în setările panoului:

* **Calculator**: calculatorul de bolus, cu introducerea carbohidraților, un procentaj opțional [1] și un tip de masă opțional [2]
* **Tratare**: insulină și carbohidrați dintr-o dată
* **Insulină**: un bolus, introdus în unități
* **Carbohidrați**: carbohidrați, inclusiv carbohidrați extinși. O cantitate **negativă** este acceptată, până la valoarea curentă a COB, pentru a corecta carbohidrații introduși mai devreme. Eliminările de carbohidrați sunt afișate în graficul glicemiei de pe ceas.
* **Carbohidrați extinși**: carbohidrați extinși
* **Țintă temporară**: [selectorul Țintă temporară](#WearOsSmartwatch-temp-target-picker), cu presetările de pe telefon și o țintă temporară personalizată. Înainte de **AAPS** 4.0.2, deschidea dialogul pentru o țintă și o durată personalizate.
* **Schimbare de profil**: o schimbare de profil cu procentaj, decalaj de timp și durată

![Setările panoului Acțiuni: o intrare pentru fiecare loc](../images/wearos/tiles/tile_settings_actions.png)

Dialogurile pe care le deschid butoanele. Glisați de la dreapta la stânga pentru a ajunge la pagina următoare a unui dialog și apăsați bifa de pe ultima pagină pentru a trimite solicitarea către telefon:

| Tratare                                                                                     | Insulină                                                          | CH                                                                  | eCarbs                                                                       | Țintă temporară personalizată                                                                  | Schimbare de profil                                                                 |
| ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| ![Dialogul de tratament, pagina de insulină](../images/wearos/dialogs/dialog_treatment.png) | ![Dialogul Insulină](../images/wearos/dialogs/dialog_insulin.png) | ![Dialogul Carbohidrați](../images/wearos/dialogs/dialog_carbs.png) | ![Dialogul Carbohidrați extinși](../images/wearos/dialogs/dialog_ecarbs.png) | ![Dialogul Țintă temporară, pagina de durată](../images/wearos/dialogs/dialog_temp_target.png) | ![Dialogul Schimbare de profil](../images/wearos/dialogs/dialog_profile_switch.png) |

[1] În **Setări** > **Interfață** de pe ceas, activați **Calculator Procentaj** pentru a afișa introducerea procentajului în calculatorul de bolus. Procentajul implicit vine din setarea telefonului [„Procentaj bolus”](#Preferences-deliver-this-part-of-bolus-wizard-result). Celelalte setări ale calculatorului sunt cele ale telefonului, la **Setări** > **Setări asistent bolusare**.

[2] În **Setări** > **Interfață** de pe ceas, activați **Calculator tip masă** pentru a afișa pagina **Tip masă**, unde alegeți **Pâine**, **Prăjitură** sau **Pizza** pentru a împărți carbohidrații unei mese cu absorbție lentă în carbohidrați de acum și eCarbs de mai târziu. Consultați [Alegerea tipului de masă](#WearOsSmartwatch-wizard-meal-type).

### Panoul Țintă temporară

![Panoul Țintă temporară](../images/wearos/tiles/tile_temp_target.png)

Ținte temporare din presetările telefonului. Setați durata și ținta fiecărei presetări pe telefon, la **Setări** > [Ținte temporare implicite](#Preferences-default-temp-targets). Alegeți până la patru dintre acestea în setările panoului:

* **Exercițiu fizic**: pentru sport
* **Mănânc**: mănânc în curând, o țintă mai mică pentru ca la masă să existe mai multă insulină activă
* **Hipo**: o țintă mai mare în timpul tratării unei hipoglicemii
* **Manual**: o țintă și o durată personalizate
* **Anulați**: oprește ținta temporară în curs
* **Presetări** {bdg-info}`AAPS 4.0.2+`: deschide [selectorul Țintă temporară](#WearOsSmartwatch-temp-target-picker) cu toate presetările de pe telefon.
* **Presetările pe care le-ați creat pe telefon** {bdg-info}`AAPS 4.0.2+`: fiecare poate avea un loc pe panou. Locul afișează numele presetării și un creion mov. Dacă ștergeți o presetare de pe telefon, locul ei de pe panou rămâne gol, iar setările panoului afișează **Indisponibil** pentru acel loc.

### Panoul Asistent Rapid

![Panoul Asistent Rapid](../images/wearos/tiles/tile_quick_wizard.png)

Intrările [Asistent Rapid](#quickwizards) de pe telefon care au **Afișați pe ceas** activat, în orele lor de valabilitate. O intrare de carbohidrați afișează carbohidrații în g, o intrare de insulină doza ei fixă în U. O apăsare execută intrarea după o confirmare pe ceas. Nu este nimic de setat pe ceas: modificați intrările pe telefon și activați **Afișați pe ceas** la **Selectare dispozitiv** pentru fiecare intrare dorită în panou. În afara orelor de valabilitate ale tuturor intrărilor dumneavoastră, panoul afișează **Nicio configurație disponibilă**.

![O intrare Asistent Rapid cu Afișați pe ceas activat și panoul în care apare](../images/wearos/quickwizard_watch_phone.png)

### Panoul Scenariu

![Panoul Scenariu](../images/wearos/tiles/tile_scene.png)

[Scenariile](#scenes-from-watch) de pe telefon. Fiecare dintre cele patru locuri este setat la **Automat**, **Niciuna** sau un scenariu, în setările panoului. Un loc **Automat** preia următorul scenariu din lista telefonului pe care nu l-a ocupat niciun alt loc. Un loc setat la un scenariu care nu mai există pe telefon afișează **Indisponibil**.

![Setările panoului Scenariu, patru locuri setate la Automat](../images/wearos/tiles/tile_settings_scene.png)

### Panoul Mod de funcționare

![Panoul Mod de funcționare](../images/wearos/tiles/tile_running_mode.png)

[Modurile de funcționare](#aaps-screens-running-mode) la care puteți trece din cel curent, cu aceleași pictograme ca pe telefon: buclă închisă, suspendare la glicemie scăzută, buclă deschisă, dezactivare buclă, suspendare buclă și deconectare pompă, sau reluare și reconectare cât timp rulează unul dintre acestea. **Suspendați bucla** și **Deconectați pompa** cer mai întâi o durată. Telefonul decide ce moduri sunt oferite; ceasul le afișează pe primele patru și omite **Dezactivați bucla** când **Suspendați bucla** este în listă.

### Panoul Acțiune utilizator

![Panoul Acțiune utilizator](../images/wearos/tiles/tile_user_action.png)

Un buton pentru fiecare [automatizare](#automations-automation-triggers) de pe telefon al cărei declanșator este **Acțiune utilizator**. O apăsare vă cere să confirmați, apoi telefonul execută acțiunile automatizării. Butoanele poartă numele automatizărilor, deci dați-le nume scurte. Nu este nimic de setat pe ceas.

### Panoul Grafic glicemie

![Panoul Grafic glicemie](../images/wearos/tiles/tile_bg_graph.png)

Valoarea glicemiei cu săgeată, variație și vechime, dedesubt IOB, COB, rata bazală și ținta, apoi graficul glicemiei cu predicții, bolusuri, carbohidrați și SMB-uri. Două setări pe ceas: **Interval de timp** (1, 3 sau 6 ore) și **Acțiune la atingere**, care deschide **Graficul glicemiei** complet, **Meniul principal** sau ecranul **Stare buclă**.

![Ecranul Grafic glicemie](../images/wearos/bg_graph.png)

![Setările panoului Grafic glicemie: Interval de timp și Acțiune la atingere](../images/wearos/tiles/tile_settings_bg_graph.png)

## Întotdeauna pornit

Această secțiune și următoarea se aplică cadranelor clasice **AAPS** de pe Wear OS 5 și versiuni mai vechi. Pe Wear OS 6, **Cadranul cu complicații** are propriul afișaj mereu activ, consultați [cadranul instalat de AAPS](#wearos-aaps-v4-watchface).

Durata lungă de viață a bateriei pentru ceasurile inteligente Android Wear OS reprezintă o provocare. Unele ceasuri inteligente pot ajunge până la 30 de ore înainte de reîncărcare. Afișajul ar trebui să fie oprit pentru o economisire optimă a energiei atunci când nu este utilizat. Cele mai multe ceasuri inteligente acceptă afișajul "Întotdeauna pornit".

De la versiunea 3 AAPS, putem folosi o "Interfață Simplificată" în modul "Întotdeauna pornit". Această interfață conține numai glicemia, direcția și timpul. Această interfață este optimizată din punctul de vedere al bateriei prin actualizări mai puțin frecvente, afișarea a mai puțină informație și iluminarea a mai puțini pixeli pentru a economisi energie pe ecranele OLED.

Modul de interfață simplificată este disponibil pentru cadranele Digital Style și personalizate. Interfața simplificată este opțională și se configurează din setările cadranului (apăsați lung cadranul și apăsați „editare” sau pictograma roată dințată). Selectați configurația „Simplificare interfață” și setați-o la „Modul mereu activ” sau „Mereu activ și încărcare”.

### Modul de noapte

În timpul încărcării, ar fi util ca afișajul să rămână „mereu activ” și să arate glicemia dumneavoastră pe parcursul nopții. Cu toate acestea, cadranele standard sunt prea luminoase și au prea multe informații, iar detaliile sunt greu de citit cu ochii somnoroși. Prin urmare, am adăugat o opțiune pentru ca interfața de ceas să simplifice interfața doar în timpul încărcării atunci când este stabilită în configurație.

Modul de interfață simplificată este disponibil pentru cadranele Digital Style și personalizate. Interfața simplificată este opțională și se configurează din setările cadranului (apăsați lung cadranul și apăsați „editare” sau pictograma roată dințată). Selectați configurația „Simplificare interfață” și setați-o la „În timpul încărcării” sau „Mereu activ și încărcare”.

Opțiunile de dezvoltator Android permit ceasului să rămână treaz în timpul încărcării. Pentru a face disponibile opțiunile pentru dezvoltatori, consultați [documentația oficială](https://developer.android.com/training/wearables/get-started/debugging). Setați „Stay awake when charging” (Rămâneți activ la încărcare) la „on” în opțiunile pentru dezvoltatori.

Notă: nu toate ecranele pot folosi modul mereu-aprins foarte bine. Poate cauza arderea ecranului, în special pe ecranele OLED mai vechi. În general, ceasurile vor estompa afișajul pentru a preveni arsurile; vă rugăm să verificați manualul, cu fabricantul sau internetul pentru recomandări.

![Cadran pentru noptieră](../images/wearos/Watchface_nightstand.jpg)

![Interfață simplificată](../images/wearos/Watchface_simplified_ui.png)

(WearOsSmartwatch-phone-alarms)=

## Alarmele telefonului pe ceas

![O alarmă a telefonului pe ceas](../images/wearos/alarm/phone_alarm_ringing.png)

Ceasul afișează alarmele telefonului, astfel încât vedeți de ce telefonul scoate un sunet și puteți răspunde de la încheietură. Ceasul vibrează și apoi din nou la fiecare jumătate de minut, timp de cinci minute, până când răspundeți. O notificare afișează titlul și textul alarmei, cu aceleași răspunsuri ca mementoul [Este timpul să mâncați](#WearOsSmartwatch-wizard-carb-time):

* **Opriți sunetul** sau o glisare: alarma se oprește, iar ecranul de alarmă de pe telefon se închide.
* **Amuțiți 5 min**: alarma se oprește și sună din nou după cinci minute, pe telefon și pe ceas.

Două tipuri de alarmă ajung pe ceas:

* Ecranul de alarmă al telefonului (erori ale pompei, alarme de automatizare, alarme de glicemie): **Opriți sunetul** și **Amuțiți 5 min**.
* Notificări urgente cu sunet, precum *Pompă indisponibilă* sau o alarmă Nightscout: numai **Opriți sunetul**. Telefonul are pentru acestea numai **Renunțați**, iar ele revin de la sine cât timp durează cauza lor.

Mementoul *Este timpul să mâncați* nu este trimis în acest mod: ceasul îl sună singur.

## Scurtătura Amânare alertă

Ceasul [afișează alarma](#WearOsSmartwatch-phone-alarms) însuși; scurtătura este o a doua modalitate de a o opri, dintr-o singură apăsare. Este posibil să creați o scurtătură pentru a amâna alertele/alarma AAPS. Amuțirea sunetului prin ceas este convenabilă și mai rapidă fără a ajunge la telefon. Notă: trebuie totuși să verificați mesajul de alarmă de pe telefon și să acționați corespunzător, dar puteți face acest lucru mai târziu. Când ceasul are două butoane, puteți atribui o tastă programului `AAPS Snooze Alert`.

Pentru a lega butonul pe Samsung Watch 4, mergeți la `Settings > Advanced Features > Customize Buttons > Double press > AAPS Snooze Alert`

Pe un cadran cu complicații, o complicație **App shortcut** setată la **AAPS Snooze Alert** face același lucru cu o apăsare. [Configurarea alternativă a Cadranului cu complicații](#wearos-complications-watchface-setup) folosește pentru aceasta spațiul din dreapta sus.

### Amânare xDrip

Când folosiți xDrip și aveți xDrip instalat pe ceas, scurtătura „AAPS Snooze Alert” amână și orice alarmă xDrip.

## Sfaturi pentru performanță și durata bateriei

Ceasurile Wear OS sunt dispozitive cu resurse de energie foarte limitate. Dimensiunea ceasului limitează capacitatea bateriei incluse. Chiar și cu progresele recente atât pe partea de hardware, cât și pe cea de software, ceasurile Wear OS necesită în continuare încărcare zilnică.

Dacă autonomia bateriei este mai scurtă de o zi (de la zori la apus), iată câteva sfaturi pentru a depana problemele.

Principalele zone care consumă bateria sunt:

* Afișajul activ cu lumină de fundal pornită (pentru LED) sau la intensitate maximă (pentru OLED)
* Randarea pe ecran
* Comunicarea radio prin Bluetooth

Deoarece nu putem face compromisuri la comunicare (avem nevoie de date actualizate) și dorim să fie afișate cele mai recente date, majoritatea optimizărilor se pot face în zona *timpului de afișare*:

* Cadranele standard sunt de obicei mai bine optimizate decât cele personalizate, descărcate din magazin.
* Este mai bine să folosiți cadrane care limitează cantitatea de date afișate în modul inactiv/estompat.
* Fiți atenți când combinați alte complicații, cum ar fi widgeturile meteo ale terților sau altele care folosesc date din surse externe.
* Începeți cu cadrane mai simple. Adăugați pe rând câte o complicație și observați cum afectează durata de viața a bateriei.
* Folosiți o temă întunecată pe cadran. Pe afișajele OLED, mai puține pixeli aprinși înseamnă mai puțină energie și mai puțină ardere a ecranului.
* Verificați ce funcționează mai bine pe ceasul dumneavoastră: cadranele standard AAPS sau alte cadrane cu complicații AAPS.
* Observați timp de câteva zile, cu diferite profiluri de activitate. Cele mai multe ceasuri activează afișarea la ridicarea încheieturii, mișcare și alți declanșatori legați de utilizare.
* Verificați setările globale ale sistemului care afectează performanța: notificările, luminozitatea/timpul de expirare al ecranului activ, când este activat GPS-ul.
* Consultați [lista telefoanelor și ceasurilor testate](#Phones-list-of-tested-phones) și [întrebați comunitatea](../GettingHelp/WhereCanIGetHelp.md) despre experiența altor utilizatori și durata raportată a bateriei.
* **Nu putem garanta că datele afișate pe cadran sau pe complicații sunt actuale**. În cele din urmă, depinde de Wear OS să decidă când actualizează fața de ceas sau complicațiile. Chiar și atunci când aplicația AAPS solicită actualizarea, Sistemul poate decide să amâne sau să ignore actualizările pentru a economisi bateria. Când aveți dubii și bateria ceasului este scăzută - verificați întotdeauna cu aplicația principală AAPS de pe telefon.

(Watchfaces-troubleshooting-the-wear-app)=

## Depanarea aplicației Wear

Dacă ceasul nu afișează date sau afișează date vechi, verificați mai întâi conexiunea dintre ceas și telefon, consultați [Depanarea comunicării dintre ceasul AAPS și telefonul AAPS](#wear-os-watch-phone-communication). Pentru un ceas cu Wear OS 5, consultați și [recomandările generale de depanare pentru Wear OS 5](#wear-os-5-troubleshooting). O complicație care nu se actualizează are aceleași cauze ca un panou sau un cadran care nu se actualizează, așa că verificați mai întâi acestea.

## Sunt disponibile și alte cadrane personalizate AAPS

[Aici](../ExchangeSiteCustomWatchfaces/index.md) puteți descărca fișiere Zip cu cadrane personalizate create de alți utilizatori.

## Creați-vă propriul cadran

Dacă doriți să creați propriul cadran, urmați [ghidul de aici](../ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md).

După ce ați creat un cadran personalizat, îl puteți împărtăși cu alții ca un cadran personalizat **AAPS**: fișierul zip poate fi încărcat în dosarul "ExchangeSiteCustomWatchfaces" printr-o propunere de modificare (Pull Request) pe GitHub. În timpul îmbinării propunerii de modificare (pull request), echipa de documentare va extrage fișierul CustomWatchface.png și îl va prefixa cu numele fișierului Zip.

(WearOsSmartwatch-complications-watchface-download)=

## Creați propria versiune a Cadranului cu complicații

**Cadranul cu complicații** pe care **AAPS** îl instalează pe Wear OS 6 (consultați [cadranul instalat de AAPS](#wearos-aaps-v4-watchface)) este creat cu **Watch Face Studio** de la Samsung. Fișierul său de proiect poate fi descărcat gratuit, astfel încât să îl puteți modifica după gustul dumneavoastră sau să îl folosiți pe un ceas cu Wear OS 5 sau mai vechi, unde **AAPS** nu îl instalează:

[Cadranul cu complicații (AAPS V4), zip](https://github.com/openaps/AndroidAPSdocs/raw/refs/heads/master/docs/_static/wearos/Complications_watchface_AAPS_V4.zip)

Arhiva zip conține patru fișiere:

* `AAPS V4_0_2.wfs`: proiectul. Deschideți-l în [Watch Face Studio](https://developer.samsung.com/watch-face-studio/download.html), modificați ce doriți și instalați-l de acolo pe ceas.
* `com.watchfacestudio.aapsv4.apk`: cadranul așa cum este, gata de instalat cu [adb](https://developer.android.com/tools/releases/platform-tools): `adb install com.watchfacestudio.aapsv4.apk`, cu ceasul conectat prin depanare ADB.
* `README.txt`: cele două configurări recomandate pentru complicații, la fel ca pe [pagina Wear OS](#wearos-complications-watchface-setup).
* `AAPS V4.png`: o previzualizare.

```{note}
**Acesta nu este un cadran personalizat**

Arhiva zip nu este un cadran personalizat pentru **Încărcați cadranul** din modulul **Ceas**, iar telefonul nu o poate instala. Trebuie dezarhivată și instalată pe ceas cu Watch Face Studio sau adb, ca mai sus.
```