# Schimbarea fusului orar și ora de vară

Când se schimbă fusul orar al telefonului, **AAPS** recalculează de la zero **IOB**, bazala și sensibilitatea din trecut, la aproximativ 10 secunde după schimbare. Cât timp se execută acest calcul, graficele și valorile de pe ecranul principal pot avea nevoie de un moment pentru a se actualiza.

(timezone-traveling-with-pumps)=

## Schimbarea fusului orar pentru Omnipod Dash

* Actualizați starea pompei în **Gestionați → Pompă**
* Selectați temporar un alt **profil**, apoi reveniți la **profilul** inițial sau dorit

## Schimbarea fusului orar pentru DanaR, DanaR coreeană

Schimbarea fusului orar pe telefon nu este o problemă, deoarece pompa nu folosește istoricul

(timezone-traveling-danarv2-danars)=

## Schimbarea fusului orar pentru DanaRv2, DanaRS, Dana-i

Aceste pompe necesită o atenție specială, deoarece **AAPS** folosește istoricul din pompă, dar înregistrările din pompă nu au marcă de fus orar. **Aceasta înseamnă că, dacă schimbați fusul orar pe telefon, înregistrările vor fi citite cu alt fus orar și vor fi dublate.**

Pentru a se evita acest lucru, există două posibilități:

### Opțiunea 1: păstrați ora de acasă și decalați profilul

* Dezactivați „Data și ora automate” în setările telefonului dumneavoastră (schimbare manuală a fusului orar).

* Telefonul dumneavoastră trebuie să păstreze ora standard de acasă pe toată durata călătoriei.

* Decalați **profilul** în funcție de diferența dintre ora de acasă și ora de la destinație.
   
   * Apăsați numele **profilului** de pe ecranul principal pentru a deschide [ecranul Profil](#ProfileSwitch-manage-v4)
   * Selectați **profilul** dumneavoastră și apăsați **▶ Activați**
   * Setați „**Decalaj**” în funcție de destinația dumneavoastră și apăsați **Activați**.
   
   ![Schimbare de profil cu decalaj orar](../images/v4/Profiles/ProfileSwitchTimeShift2.png)
   
   * de ex. Viena -> New York: **schimbare de profil** +6 ore
   * de ex. Viena -> Sydney: **schimbare de profil** -8 ore

### Opțiunea 2: ștergeți istoricul pompei

* Dezactivați „Data și ora automate” în setările telefonului dumneavoastră (schimbare manuală a fusului orar)

Când coborâți din avion:

* opriți pompa
* schimbați fusul orar pe telefon
* opriți telefonul, porniți pompa
* ștergeți istoricul din pompă
* schimbați ora în pompă
* porniți telefonul
* lăsați telefonul să se conecteze la pompă și să ajusteze fin ora

(timezone-traveling-insight)=

## Schimbarea fusului orar pentru Insight

Driverul reglează automat ora pompei la data telefonului.

Insight înregistrează în istoric și intrările în care s-a schimbat ora, precum și de la ce oră (veche) la ce oră (nouă). Astfel, ora corectă poate fi determinată în **AAPS** în ciuda schimbării orei.

Poate provoca inexactități în **TDD**. Dar nu ar trebui să fie o problemă.

Astfel, utilizatorul Insight nu trebuie să își facă griji pentru schimbările de fus orar și de oră. Există o excepție de la această regulă: pompa Insight are o baterie internă mică, care alimentează ceasul etc. în timp ce schimbați bateria „reală”. Dacă schimbarea bateriei durează prea mult, această baterie internă se descarcă, ceasul este resetat și vi se cere să introduceți ora și data după ce introduceți o baterie nouă. În acest caz, toate intrările dinaintea schimbării bateriei sunt omise din calcul în AAPS, deoarece ora corectă nu poate fi identificată corect.

## Schimbarea fusului orar pentru Accu-Chek Combo

[Driverul Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) reglează automat ora pompei la ora telefonului. Combo nu poate stoca fusuri orare, ci doar ora locală, exact aceea pe care driverul o programează în pompă. În plus, stochează fusul orar în preferințele AAPS locale, pentru a putea converti ora locală a pompei într-o marcă de timp completă, cu decalaj de fus orar. Utilizatorul nu trebuie să facă nimic; dacă ora de pe Combo diferă prea mult de ora curentă a telefonului, ora pompei este ajustată automat.

Rețineți că acest lucru durează ceva timp, deoarece se poate face doar în modul terminal la distanță, care este în general lent. Aceasta este o limitare a Combo care nu poate fi depășită.

## Schimbarea fusului orar pentru Medtrum

Driverul reglează automat ora pompei la data telefonului.

Schimbările de fus orar păstrează istoricul intact; poate fi afectat doar TDD. Schimbarea manuală a orei pe telefon poate cauza probleme cu istoricul și cu **IOB**. Dacă schimbați ora manual, verificați de două ori **IOB**.

Când se schimbă fusul orar sau ora, **TBR** active sunt oprite.

(time-adjustment-daylight-savings-time-dst)=

## ORA DE VARĂ (DST)

Ajustarea orei pentru trecerea la ora de vară.

În funcție de configurația pompei și a CGM, salturile în timp pot duce la probleme de funcționare corectă a **AAPS**. Pentru unele pompe, este mai bine să faceți ajustările de fus orar în timp ce sunteți treaz, înainte de trecerea la DST, și nu în timpul nopții.

### Ajustare automată DST pentru majoritatea pompelor

* Totuși, **Bucla** va fi dezactivată timp de 3 ore DUPĂ trecerea la DST (de obicei de la ora 1:00) și **AAPS** va folosi implicit bazala de fond selectată în **profilul** dumneavoastră. Acest lucru se face din motive de siguranță — **IOB** poate fi prea mare din cauza bolusului dublat înainte de schimbarea DST.
* După trecerea la DST, efectuați o **schimbare de profil** la **profilul** dorit pentru a activa **Bucla**: apăsați numele profilului de pe ecranul principal, apoi butonul rotund **▶** (vedeți [Activarea unui profil](#ProfileSwitch-manage-v4)).
* Veți primi, de asemenea, o notificare pe ecranul principal **AAPS**, înainte de schimbarea DST, că **Bucla** a fost dezactivată temporar. Acest mesaj va apărea fără bip, vibrație sau alt sunet similar.

Dacă efectuați bolusul cu calculatorul **AAPS**, vă rugăm să nu folosiți datele **COB** și **IOB**, decât dacă sunteți sigur că aceste date sunt absolut corecte. Fiți precaut și nu folosiți această funcție timp de câteva ore după trecerea la DST.

### DST pentru Accu-Chek Insight

* Trecerea la ora de vară se face automat. Nu este necesară nicio acțiune.

### DST pentru Accu-Chek Combo

* Trecerea la ora de vară se face automat. Nu este necesară nicio acțiune.

### DST pentru Medtrum

* Trecerea la ora de vară se face automat. Nu este necesară nicio acțiune.

### DST pentru Omnipod Dash

* Fie lăsați **AAPS** să revină temporar la bazala de fond după trecerea la DST, așa cum s-a explicat mai sus.
* Altfel, dacă nu doriți ca **AAPS** să revină temporar la bazala de fond în timpul nopții, puteți schimba fusul orar cu o zi înainte de trecerea la DST, pentru a evita o perturbare în timpul nopții. REȚINEȚI CĂ ACEASTĂ OPȚIUNE POATE DETERMINA EXPIRAREA PREMATURĂ A POMPEI. AVEȚI CU DUMNEAVOASTRĂ ACCESORIILE NECESARE DACĂ ALEGEȚI FUNCȚIA DE MAI JOS.

#### Acțiuni de întreprins înainte de schimbarea orei

1. Dezactivați orice setare a telefonului care stabilește automat fusul orar al telefonului, astfel încât să puteți trece la un fus orar dorit care nu folosește DST. Modul de activare depinde de telefonul dumneavoastră și de versiunea Android.
   
   * Unele telefoane au două setări: una pentru setarea automată a orei (care ideal ar trebui să rămână activată) și una pentru setarea automată a fusului orar (pe care trebuie să o dezactivați: **Set automatically** sub **Time zone** în captura de ecran de mai jos).
   * Din păcate, unele versiuni Android au un singur comutator pentru setarea automată atât a orei, cât și a fusului orar. Va trebui să dezactivați această opțiune pentru moment.

![Screenshot_20260329-110315 (1)](../images/android_date_time_automatic.png)

2. Găsiți un fus orar care are aceeași oră ca locația dumneavoastră actuală, dar nu folosește DST.
   
   * O listă a acestor țări este disponibilă la [https://greenwichmeantime.com/countries](https://greenwichmeantime.com/countries/)
   * Pentru ora Europei Centrale (CET) aceasta poate fi „Brazzaville” (Congo). Schimbați fusul orar al telefonului dumneavoastră în Congo.

![Screenshot_20260329-111830](../images/android_date_time_manual.png)

3. În **AAPS**, actualizați pompa și treceți la **profilul** dorit.

4. Verificați **IOB** și **COB** din **AAPS**, iar dacă nu sunt corecte, dezactivați **Bucla** pentru cel puțin o durată DIA sau pentru timpul maxim de absorbție a carbohidraților (**Timpul maxim de absorbție**), oricare este mai lung.

5. Acțiuni care trebuie întreprinse după schimbarea ceasului. Un moment bun pentru revenirea la fusul orar local este atunci când **IOB** este scăzut. De exemplu, cu o oră înainte de o masă, cum ar fi micul dejun. În mod ideal, atât **COB**, cât și **IOB** ar trebui să fie aproape de zero.