(Open-APS-features-DynamicISF)=
# ISF dinamic (DynISF)

Până acum, cu **AMA** și **SMB**, **ISF** a fost definit în **Profil** și a fost static pentru fiecare perioadă definită din zi. În realitate însă, **ISF** al unei persoane nu este atât de static și variază în funcție de nivelul **glicemiei**: la o glicemie mare, utilizatorul va avea nevoie de mai multă insulină pentru a-și scădea **glicemia** cu 50 mg/dL / 3 mmol/L decât la o **glicemie** mai mică. [Autosens](#Open-APS-features-autosens) a fost primul algoritm care a încercat să rezolve această problemă, prin ajustarea **ISF** între mese.

**ISF dinamic** (numit și **DynISF**) servește aceluiași scop, dar este mai avansat, deoarece poate fi utilizat în orice moment. Este recomandat doar pentru utilizatorii avansați care au stăpânire bună pe controalele și monitorizarea **AAPS**. Citiți mai jos [Lucruri de luat în considerare la activarea ISF dinamic](#dyn-isf-things-to-consider-when-activating-dynamicisf) înainte de a-l încerca.

```{admonition} CAUTION - Automations or Profile Percentage change
:class: warning

**Automatizările** ar trebui folosite întotdeauna cu grijă. Mai ales cu **ISF dinamic**.

Când folosiți **ISF dinamic**, dezactivați orice modificare temporară a **Profilului** ca regulă de **Automatizare**, deoarece acest lucru ar determina ca **ISF dinamic** să fie excesiv de agresiv în bolusurile de corecție și ar duce la hipoglicemie. Acesta este scopul exact al **ISF dinamic** și de aceea nu este necesar ca **AAPS** să fie informat să furnizeze insulină suplimentară prin automatizare în cazul în care sunt **glicemii** mari.

```

Pentru a **ISF dinamic**, baza de date a **AAPS** necesită minimum 7 zile de date **AAPS** ale utilizatorului.

## Ce face ISF dinamic?

**ISF dinamic** adaptează dinamic factorul de sensibilitate la insulină (**ISF**) pe baza următoarelor date ale utilizatorului:

- Doza zilnică totală de insulină (**TDD**); și
- valorile curente și prezise ale glicemiei.

Când folosiți **ISF dinamic**, valorile **ISF** introduse în **Profil** nu mai sunt folosite deloc, cu excepția situației în care nu există suficiente date DZT în baza de date **AAPS** (*de ex.* după o reinstalare nouă a aplicației); atunci sunt folosite ca valori de rezervă.

**SMB/AMA** - un exemplu de **profil** al unui utilizator cu **ISF** static, setat de utilizator și folosit de **SMB** și **AMA**.

![ISF static](../images/DynamicISF/profile_viewer_isf.png)

**ISF dinamic** - un exemplu de **ISF** al unui utilizator, care se modifică după cum stabilește **ISF dinamic**.

![ISF dinamic](../images/DynamicISF/DynISF2.png)

Secțiunea încercuită cu roșu arată: `profile ISF` -> `ISF as calculated by DynISF`. <br/> Apăsarea pe această secțiune afișează un dialog cu informații suplimentare, cum ar fi **ISF** folosit pentru calculator și pentru absorbția carbohidraților (vedeți [Alte utilizări ale ISF](#dynisf-other-usages-of-isf) mai jos).

Valoarea **DynISF** poate fi afișată și într-un grafic: apăsați **Adăugați grafic** sub graficele de pe ecranul principal și selectați **VSENS** (sensibilitate variabilă). Apare ca o linie albă (în partea de jos a imaginii de mai sus).

## Cum se calculează ISF dinamic?

**ISF dinamic** folosește modelul lui Chris Wilson pentru a determina **ISF**, în loc de valoarea **ISF** statică setată de utilizator în **profil**. O explicație detaliată se găsește aici: [Chris Wilson despre sensibilitatea la insulină (factorul de corecție) cu Loop and Learn, 2/6/2022](https://www.youtube.com/watch?v=oL49FhOts3c).

Ecuația **ISF dinamic** implementată este: `ISF = 1800 / ((TDD * DynISF Adjust Factor) * Ln (( current BG / insulin divisor) + 1 ))`

Variabilele folosite în această ecuație sunt detaliate mai jos.<br/> Notă: `Ln` reprezintă logaritm natural, o funcție matematică.

Implementarea folosește ecuația de mai sus pentru a calcula **ISF** curent și în [predicțiile oref1 pentru **IOB**, **ZT** (zero-temping) și **UAM**](#aaps-screens-prediction-lines). Este folosită și pentru **COB** și în asistentul de bolusare (vedeți [Alte utilizări ale ISF](#dynisf-other-usages-of-isf) mai jos).

### TDD (doza zilnică totală)
TDD va folosi o combinație a următoarelor valori:
1.  media **TDD** pe 7 zile;
2.  **TDD** din ziua precedentă; și
3.  o medie ponderată a insulinei folosite în ultimele opt (8) ore, extrapolată pe 24 de ore.

**TDD** folosit în ecuația de mai sus are ponderea unei treimi din fiecare dintre valorile de mai sus.

### Factor de ajustare ISF dinamic

Aceasta se setează în **Setările** utilizatorului și servește pentru a face **ISF dinamic** mai agresiv sau mai puțin agresiv. Vedeți mai jos secțiunea [Preferințe](#dyn-isf-preferences).

### Divizor de insulină
Divizorul de insulină depinde de vârful de acțiune al insulinei folosite și este invers proporțional cu timpul până la vârf. Pentru Lyumjev această valoare este 75, pentru Fiasp 65, iar pentru insulina rapidă obișnuită 55.

### ISF pe baza glicemiei prezise pentru deciziile de dozare

Sensibilitatea dinamică este calculată cu valoarea **glicemiei curente** și este afișată ca ISF curent în **AAPS**. Însă la calculele de dozare, algoritmul oref1 calculează și folosește în schimb **ISF viitor**.

Acest lucru se face pentru a preveni administrarea unei cantități prea mari de insulină atunci când **glicemia** este scăzută sau se prevede că va scădea.

**ISF viitor** folosește aceeași formulă ca cea descrisă mai sus, cu deosebirea că poate folosi **glicemia minimă prezisă** în loc de **glicemia curentă**. **Glicemia minimă prezisă**, [așa cum este calculată în oref1](#aaps-screens-how-predictions-become-a-dosing-decision), este valoarea minimă la care se prevede că va ajunge glicemia pe tot parcursul predicțiilor.

* Dacă **glicemia** actuală este peste țintă<br/> **și** dacă valorile **glicemiei** sunt constante, în limita a +/- 3 mg/dL:<br/>glicemia este folosită în formulă astfel: `average(minimum predicted BG, current BG)`.
* Dacă **glicemia** finală este peste țintă și valorile glicemiei cresc,<br/> **sau** **glicemia** finală este peste **glicemia** actuală:<br/>glicemia este folosită în formulă astfel: `current BG`.
* În caz contrar:<br/>glicemia este folosită în formulă astfel: `minimum predicted BG`.

Pentru o explicație simplificată, consultați captura de ecran de mai jos, care ilustrează situația de mai sus. Punctele portocalii folosesc **glicemia prezisă**, punctele violete folosesc **media (glicemia prezisă, glicemia curentă)**, iar punctele albastre folosesc **glicemia curentă**.

![DynISF_BGValue.png](../images/DynamicISF/DynISF_BGValue.png)

(dynisf-other-usages-of-isf)=
## Alte utilizări ale ISF

### ISF și absorbția COB

Așa cum se descrie în pagina [Calcul COB](../DailyLifeWithAaps/CobCalculation.md), absorbția COB se calculează de obicei cu această formulă:   
`absorbed_carbs = deviation * ic / isf`  
Când folosiți **ISF dinamic**, **ISF** folosit aici este media valorilor ISF dinamic din ultimele 24 de ore.

### ISF în Asistentul bolusare

Când folosiți [Asistentul bolusare](#aaps-screens-bolus-wizard), **ISF** este folosit pentru a adăuga o corecție dacă **glicemia** este peste țintă.

Când folosiți **ISF dinamic**, **ISF** folosit aici este media valorilor ISF dinamic din ultimele 24 de ore.

(dyn-isf-preferences)=
## Setări

Bifați **Utilizați sensibilitatea dinamică** în [Setări > OpenAPS SMB](#Preferences-openaps-smb-settings) pentru a activa. Setările noi devin disponibile după ce sunt selectate.

![Setări ISF dinamic](../images/preferences/settings_dynamic_isf.png)

(dyn-isf-adjustment-factor)=
### Factor de ajustare DynamicISF
**ISF dinamic** funcționează pe baza unei singure reguli, care se presupune că se aplică tuturor, ceea ce înseamnă că persoanele cu același **TDD** ar avea aceeași sensibilitate. Deoarece fiecare utilizator are propria sensibilitate, **Factorul de ajustare** îi permite să stabilească dacă este mai sensibil sau mai puțin sensibil la insulină decât persoana „standard”.

**Factorul de ajustare** este o valoare între 1% și 300%. Acționează ca un multiplicator al valorii **TDD**.

* Creșterea acestei valori peste 100 % face **DynISF** mai agresiv: valorile **ISF** devin *mai mici* (_adică_ este nevoie de mai multă insulină pentru a scădea puțin nivelul **glicemiei**)
* Scăderea acestei valori sub 100% face **DynISF** mai puțin agresiv: valorile **ISF** devin mai mari (_adică_ este nevoie de mai puțină insulină pentru a scădea puțin nivelul **glicemiei**).

**Factorul de ajustare** se modifică și la activarea unei [**Schimbări de profil** cu procentaj](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Un **Procentaj de profil** mai mic va reduce **Factorul de ajustare**, iar un **Procentaj de profil** mai mare îl va crește.

De exemplu, dacă **Factorul de ajustare** este 80% și se activează o **Schimbare de profil** la 80%, **Factorul de ajustare** rezultat va fi `0.8*0.8=0.64`.

Aceasta înseamnă că, atunci când folosiți **DynISF**, puteți folosi **Procentajul de profil** pentru a vă ajusta manual și temporar sensibilitatea. Acest lucru poate fi util pentru activitate fizică (procentaj mai mic), boală (procentaj mai mare) etc.

### Pragul LGS (Suspendare la glicemie scăzută)

Valoarea **glicemiei** sub care insulina este suspendată (suspendare la glicemie scăzută). Valoarea implicită folosește modelul standard pentru țintă. Utilizatorul poate seta această valoare între 60 mg/dL (3,3 mmol/L) și 100 mg/dL (5,5 mmol/L). Valorile sub 65/3,6 duc la folosirea modelului implicit.

### DynamicISF ajustează sensibilitatea

Cu DynamicISF, **ISF** este calculat întotdeauna dinamic din **TDD** și din glicemia curentă, indiferent dacă această setare este activată sau dezactivată.

Această setare (*„Reglați calculele de sensibilitate atunci când utilizați DynamicISF”*) înlocuiește Autosens numai pentru bazală și țintă. Ea folosește raportul dintre **TDD** din ultimele 24 de ore și **TDD** mediu pe 7 zile pentru a crește sau a scădea rata bazală, la fel cum face Autosens. Dacă opțiunile de ajustare a țintei în funcție de sensibilitate sunt activate, acest raport ajustează și ținta.

Raportul nu se aplică la **ISF**, deoarece formula DynamicISF folosește deja **TDD**. Aplicarea lui încă o dată ar număra de două ori aceeași schimbare a sensibilității.

Când această setare este dezactivată, nici bazala, nici ținta nu sunt ajustate în funcție de sensibilitate. Autosens rămâne dezactivat cât timp DynamicISF este activ.

Dacă nu s-a administrat insulină în ultimele 24 de ore (de exemplu, pompa a fost oprită sau pe o bazală temporară zero o zi întreagă), **TDD** pe 24 de ore este 0. În acest caz nu se face nicio ajustare și bucla continuă să funcționeze.

```{admonition} High-carb days
:class: note
O zi cu mai mulți carbohidrați decât de obicei crește **TDD** pe 24 de ore. Raportul interpretează atunci acest lucru ca rezistență și crește bazala, chiar dacă sensibilitatea dumneavoastră nu s-a schimbat de fapt.
```

(dyn-isf-things-to-consider-when-activating-dynamicisf)=
## Lucruri de luat în considerare la activarea ISF dinamic

* **ISF dinamic** este recomandat doar utilizatorilor avansați, care își stăpânesc bine controalele și monitorizarea din **AAPS**. Ideal ar fi ca utilizatorii să fi obținut un control bun cu **SMB** înainte de a trece la **ISF dinamic**.
* Așa cum s-a menționat mai sus, dezactivați toate [**Automatizările**](../DailyLifeWithAaps/Automations.md) care activează un **Procentaj de profil** în funcție de **glicemie**, deoarece vor fi prea agresive și pot administra prea multă insulină! Acest lucru face deja parte din algoritmul **ISF dinamic**.
* [Procentajul de profil](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) este luat în considerare la calculul ISF dinamic (vedeți mai sus [Factorul de ajustare ISF dinamic](#dyn-isf-adjustment-factor)). Nu este o practică bună să folosiți mult timp un **Procentaj de profil** diferit de 100%. Dacă stabiliți că **profilul** dumneavoastră s-a schimbat, creați un nou **profil** cu valorile revizuite, în loc să reproduceți **profilul** cu un anumit procentaj.
* **ISF dinamic** poate să nu funcționeze pentru toată lumea. Mai exact, este posibil să obțineți rezultate neașteptate dacă se aplică una dintre aceste situații:
  * Stil de viață variabil (tipare neregulate de alimentație sau activitate fizică)
  * TDD sau sensibilitate neregulată de la o zi la alta.
* Nu există un ghid precis pentru stabilirea valorii inițiale a **Factorului de ajustare**. Totuși, ca punct de pornire: dacă valorile din **profil** sunt corecte, atunci când **glicemia** este în țintă și constantă, valoarea **DynISF** ar trebui să fie aproximativ aceeași cu cea pe care o aveați înainte în **profil**.<br/>Dacă vedeți că **ISF dinamic** este prea agresiv, scădeți **Factorul de ajustare** și invers.
* Chiar dacă **DynISF** nu folosește deloc **ISF din profil**, dacă observați că sensibilitatea dumneavoastră este foarte diferită de ce era salvat anterior în **profil**, ar trebui să luați în considerare actualizarea acestuia. Acest lucru poate fi util dacă pierdeți datele **AAPS** (_de ex._ telefon nou, versiune nouă **AAPS**…), deoarece **ISF din profil** va fi folosit ca valoare de rezervă în următoarele 7 zile.