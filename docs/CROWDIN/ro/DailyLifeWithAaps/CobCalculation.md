# Calcul COB

## Cum calculează AAPS valoarea COB?

Când utilizatorul introduce carbohidrați ca parte a unei mese sau a unei corecții cu carbohidrați, **AAPS** adaugă această valoare la carbohidrații activi (**COB**) curenți. **AAPS** calculează apoi absorbția carbohidraților utilizatorului pe baza abaterilor observate ale valorilor **glicemiei** utilizatorului. Viteza de absorbție depinde de factorul de sensibilitate la carbohidrați (**CSF**). Aceasta nu este o setare din **profilul** utilizatorului, ci este calculată de **AAPS** pe baza configurării **ISF/I:C** și depinde de câți mg/dL crește **glicemia** utilizatorului la 1 g de carbohidrați.

## Factorul de sensibilitate la carbohidrați

Formula folosită de **AAPS** este:

- absorbed_carbs = deviation * ic / isf.

Efectul asupra **profilului** utilizatorului va fi:

- _creșterea_ **IC** - crește cantitatea de carbohidrați absorbiți la fiecare 5 minute și astfel scurtează timpul total de absorbție;

- _creșterea_ **ISF** - scade cantitatea de carbohidrați absorbiți la fiecare 5 minute și astfel prelungește timpul total de absorbție; și

- _schimbarea_ **Procentajului profilului** - crește/scade ambele valori și astfel nu are niciun efect asupra timpului de absorbție a carbohidraților.

De exemplu, dacă în **Profilul** utilizatorului **ISF** este 100 și **I:C** este 5, factorul de sensibilitate la carbohidrați al utilizatorului este 20. La fiecare creștere cu 20 mg/dL a **glicemiei** utilizatorului, **AAPS** consideră absorbit 1 g de carbohidrați. **IOB** pozitiv influențează și el calculul **COB**. Astfel, dacă **AAPS** prevede că **glicemia** utilizatorului va scădea cu 20 mg/dL din cauza **IOB**, iar ea a rămas stabilă, **AAPS** va considera tot 1 g de carbohidrați absorbit.

Carbohidrații vor fi absorbiți și prin metodele descrise mai jos, în funcție de algoritmul de sensibilitate selectat în **AAPS**-ul utilizatorului.

(cob-calculation-oref1)=
## Sensibilitate la carbohidrați - Oref1

Carbohidrații neabsorbiți sunt ignorați după timpul specificat:

![Oref1](../images/cob_oref0_orange_II.png)

![Graficul COB cu limitarea Oref1](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS** — în **AAPS** 4 graficele arată puțin diferit, dar graficul **COB** conține aceleași informații.
```

Cu Oref1, **AAPS** scade din COB cel puțin [min_5m_carbimpact](#Preferences-min_5m_carbimpact) la fiecare 5 minute. Așadar, COB de la o masă ajunge la zero cel târziu după: carbohidrați × factorul de sensibilitate la carbohidrați ÷ min_5m_carbimpact × 5 minute.

De exemplu, cu 15 g de carbohidrați, un factor de sensibilitate la carbohidrați de 6,4 mg/dL pe gram și un min_5m_carbimpact de 8, COB ajunge la zero cel târziu după 15 × 6,4 ÷ 8 × 5 = 60 de minute. Dacă masa se absoarbe mai lent decât atât, COB arată 0 înainte ca toți carbohidrații să fie absorbiți.

## Sensibilitate la carbohidrați - WeightedAverage

Absorbția este calculată astfel încât COB = 0 după timpul specificat:

![AAPS, WeightedAverage](../images/cob_aaps2_orange_II.png)

Cu Sensibilitate AAPS și Sensibilitate estimată prin mediere, absorbția minimă de carbohidrați nu este o valoare fixă. **AAPS** împarte carbohidrații fiecărei mese la **Timpul maxim de absorbție**. De exemplu, când **Timpul maxim de absorbție** este de 6 ore, din 15 g de carbohidrați se scad cel puțin 2,5 g pe oră.

Dacă se folosește absorbția minimă de carbohidrați (min_5m_carbimpact) în loc de valoarea calculată din abaterile **glicemiei**, apare un punct portocaliu pe graficul **COB**.

(CobCalculation-detection-of-wrong-cob-values)=
## Detectarea unor valori COB greșite

**AAPS** va avertiza utilizatorul dacă acesta este pe cale să facă un bolus cu **COB** de la o masă anterioară, dacă algoritmul consideră că valoarea **COB** calculată acum este incorectă. În acest caz, utilizatorul primește un indiciu suplimentar pe ecranul de confirmare după folosirea asistentului de bolusare.

### Cum detectează AAPS valorile COB greșite?

În mod obișnuit, __AAPS__ detectează absorbția carbohidraților prin abaterile **glicemiei**. Dacă utilizatorul a introdus carbohidrați, dar **AAPS** nu poate detecta absorbția lor estimată prin abaterile **glicemiei**, va folosi în schimb metoda [min_5m_carbimpact](#Preferences-min_5m_carbimpact) pentru a calcula absorbția (așa-numita „soluție de rezervă”). Deoarece această metodă calculează doar absorbția minimă de carbohidrați, fără a ține cont de abaterile **glicemiei**, poate duce la valori COB incorecte.

![Sugestie despre o valoare COB greșită](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

În captura de ecran de mai sus, în 66% din timp absorbția carbohidraților a fost calculată cu min_5m_carbimpact, în loc de valoarea detectată din abateri. Aceasta arată că utilizatorul ar fi putut avea mai puțini **COB** decât cei calculați de algoritm.

### Cum să vă descurcați cu acest avertisment?

- Luați în considerare anularea tratamentului - apăsați pe „Renunțați”, nu pe OK.
- Calculați din nou masa următoare cu asistentul de bolusare, lăsând **COB** nebifat.
- Dacă aveți nevoie de un bolus de corecție, introduceți-l manual.
- Aveți grijă să nu supradozați și să nu acumulați insulină (insulin stacking)!


(cob-calculation-why-not-detected)=
### De ce algoritmul nu detectează corect COB?

Acest lucru se poate datora faptului că:
- Este posibil ca utilizatorul să fi supraestimat carbohidrații la introducere.
- Activitate / exerciții fizice după masa anterioară.
- Raportul carbohidrați insulină necesită ajustare.
- Masa se absoarbe mai lent decât absorbția minimă de carbohidrați (vedeți [Sensibilitate la carbohidrați - Oref1](#cob-calculation-oref1)).
- Valoarea pentru [min_5m_carbimpact](#Preferences-min_5m_carbimpact) este greșită (implicit este 8, folosită doar cu **Sensibilitate Oref1**).


## Corecție manuală a carbohidraților introduși

Dacă carbohidrații sunt supraestimați sau subestimați, se poate corecta din ecranul **Istoricul tratamentelor**, așa cum este descris [aici](#screens-bolus-carbs).


## Corecția carbohidraților - cum ștergeți o intrare de carbohidrați din Tratamente


Ecranul **Istoricul tratamentelor** poate fi folosit pentru a corecta o intrare greșită de carbohidrați prin ștergerea ei. Acest lucru se poate datora faptului că utilizatorul a supraestimat sau a subestimat carbohidrații introduși:

![Ștergerea unei intrări de carbohidrați din Istoricul tratamentelor](../images/treatments_history_delete_carbs.png)

1. Verificați și rețineți valorile actuale **COB** și **IOB** de pe ecranul principal **AAPS**.
2. Deschideți **Istoricul tratamentelor** (meniul lateral → *Istoricul tratamentelor*), fila **Carbohidrați și bolusuri**. În funcție de pompă, carbohidrații pot apărea pe același rând cu insulina sau ca intrare separată (de exemplu la Dana RS).
3. Apăsați **lung** pe intrarea de carbohidrați greșită — lista trece în **modul de selectare**, cu o casetă de bifare pe fiecare rând, iar intrarea este bifată (marcată cu **1** mai sus). Bifați și alte intrări pe care doriți să le eliminați.
4. Apăsați pictograma **🗑 Ștergeți** din bara de sus (marcată cu **2**) și confirmați — dialogul de confirmare enumeră exact ce va fi eliminat.
5. Asigurați-vă că carbohidrații au fost eliminați, verificând din nou **COB** pe ecranul principal **AAPS**.
6. Faceți la fel pentru **IOB** dacă există un singur rând care include carbohidrați și insulină.
7. Dacă carbohidrații nu sunt eliminați așa cum trebuie și se adaugă carbohidrați suplimentari, așa cum se explică în această secțiune, valoarea **COB** va fi prea mare și **AAPS** ar putea administra prea multă insulină.
8. Introduceți cantitatea corectă de carbohidrați prin dialogul **Carbohidrați** (**Tratamente** → **Carbohidrați**) și setați ora corectă a evenimentului.
9. Dacă a existat un singur rând care includea carbohidrați și insulină, utilizatorul ar trebui să adauge din nou și cantitatea de insulină. Setați ora corectă a evenimentului și verificați **IOB** pe ecranul principal după confirmarea noii intrări.

