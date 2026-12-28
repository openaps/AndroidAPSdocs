(tweaking-the-aaps-profile)=
# Ghid de ajustare a profilului

```{admonition} This is NOT a medical advice
:class: warning
Vă rugăm să lucrați cu echipa dumneavoastră de îngrijire pentru a primi sprijin și sfaturi cu privire la managementul diabetului dumneavoastră.</br>
Utilizați acest ghid numai după ce [ați configurat corect **profilul**](https://androidaps.readthedocs.io/en/latest/SettingUpAaps/YourAapsProfile.md), urmând toate obiectivele **AAPS**.
```

Acest ghid explică logica rezultatelor algoritmului OpenAPS pentru un anumit __profil__ și oferă informații despre ce valori din **AAPS** pot fi ajustate atunci când se observă anumite situații sau tipare. Sugestiile de mai jos despre testarea bazalei pot fi diferite de ceea ce vă recomandă echipa dumneavoastră de îngrijire.

Folosirea **buclei închise** poate face testarea bazalei mai ușoară și poate reduce semnificativ riscul de hipoglicemie dacă bazala din __profil__ este prea puternică.

## Modificarea setărilor profilului, cum procedați

1. Asigurați-vă că ați citit și ați înțeles setările și sfaturile recomandate de __AAPS__ de mai jos. Dacă nu urmați aceste sfaturi, procesul de ajustare poate deveni dificil și este mai puțin probabil să obțineți un __profil__ bine reglat
2. Observați și comparați cu atenție, **pe parcursul mai multor zile**, ce se întâmplă cu __glicemia__ și cu __IOB__ dumneavoastră.
3. Căutați tipare în **AAPS** care apar aproximativ la aceeași oră (aproape) în fiecare zi.
4. Este important să faceți acest lucru pe parcursul mai multor zile. Rezultatele slabe apar de obicei când deciziile de ajustare a __profilului__ se iau pe baza datelor observate într-o singură zi.
5. După ce ați observat un tipar care se repetă, de exemplu la ora 13 apare un vârf al __glicemiei__ sau o valoare negativă a __IOB__, abia atunci începeți să faceți mici modificări în __profilul__ dumneavoastră.
6. Este important să limitați modificările la un singur lucru odată. De exemplu mărește bazala cu 10% în jurul orei 13.
7. După fiecare modificare, este important să urmăriți impactul asupra __glicemiei__ și a __IOB__ în următoarele câteva zile.
8. Repetați acest tipar: observați, decideți, ajustați din nou dacă este nevoie

Nu vă grăbiți, mergeți încet!

## Setări și sfaturi recomandate în timpul ajustării bazalei

- Faceți toate testele cu [bucla închisă activată](#AapsScreens-loop-status).
- **Dezactivați <u>TOATE</u> [automatizările](../DailyLifeWithAaps/Automations.md)**
- **Dezactivați <u>TOATE</u> funcțiile [DynISF](#Open-APS-features-DynamicISF), [AutoISF](#Open-APS-features-auto-isf), [AutoSens](#Open-APS-features-autosens)**, astfel încât să nu încerce să vă adapteze profilul.
- Nu efectuați acțiuni manuale (bolus manual, ținte temporare etc.) în timpul testării: lăsați sistemul să folosească doar setările **profilului**.
- Pentru [graficele suplimentare](#AapsScreens-section-g-additional-graphs): pe graficul 1, folosiți Insulină activă și Bazală. Pe graficul 2, folosiți Carbohidrați la bord (și Modificarea sensibilității). Pe graficul 3, folosiți Deviații și Impactul asupra glicemiei. Când cereți sfaturi, includeți întotdeauna aceste grafice în capturile de ecran.
- COB=0[*](#profiletuning-cob-zero)

Alte aspecte care ar trebui evitate pe cât posibil, deoarece influențează datele și pot duce la concluzii greșite:
- Fără activitate fizică.
- Fără stres.
- Fără boală.
- Fără vreme extremă, cum ar fi temperaturi foarte mari sau foarte mici.
- Fără sesiuni de pompă sau de CGM eșuate.
- Fără carbohidrați neanunțați.

De reținut și:
- Dacă [profilul dumneavoastră de rate bazale](#your-aaps-profile-basal-rates) este corect, când sunteți în țintă cu COB=0[*](#profiletuning-cob-zero) și IOB=0, veți rămâne constant în țintă, indiferent de **ISF** (**ISF** se folosește doar când sunteți peste ținta **glicemiei**).
- Trebuie să verificați **IOB** actual, dar și graficul **IOB**, pentru a vedea cum a evoluat **IOB** în ultimele ore.

(profiletuning-cob-zero)=

***COB = 0**

Adică masa a fost digerată și nu mai sunt carbohidrați în corpul dumneavoastră.

**AAPS** poate indica [COB=0 deși mai aveți carbohidrați la bord](../DailyLifeWithAaps/CobCalculation.md).

(profiletuning-cob-zero-early)=

**COB ajunge la 0 prea devreme**

Dacă COB ajunge la 0 în timp ce glicemia dumneavoastră încă crește din cauza mesei și vedeți puncte portocalii pe graficul COB, **AAPS** a scăzut carbohidrații folosind [absorbția minimă de carbohidrați](#cob-calculation-oref1), mai repede decât i-ați absorbit.

- Verificați mai întâi I:C și ISF: vedeți [De ce algoritmul nu detectează corect COB?](#cob-calculation-why-not-detected).
- Pentru o masă care se absoarbe lent, [carbohidrații extinși](../DailyLifeWithAaps/ExtendedCarbs.md) distribuie carbohidrații pe mai multe ore.
- Puteți micșora valoarea **Impactul minim al carbohidraților pe 5 minute (SMB)** (vedeți [min_5m_carbimpact](#Preferences-min_5m_carbimpact)). Citiți mai întâi avertismentul de mai jos.
- **Sensibilitate AAPS** și **Sensibilitate estimată prin mediere** calculează minimul în funcție de mărimea fiecărei mese. Dar numai **Sensibilitate Oref1** detectează mesele neanunțate (UAM): vedeți [Detectare sensibilitate](../DailyLifeWithAaps/SensitivityDetectionAndCob.md).

```{admonition} Be careful when you change this value
:class: warning
- O valoare **prea mare** aduce COB la zero prea devreme. Bucla administrează atunci mai puțină insulină, iar glicemia dumneavoastră poate rămâne ridicată o vreme.
- O valoare **prea mică** păstrează COB ore întregi după ce carbohidrații au fost absorbiți. Bucla administrează atunci insulină pentru carbohidrați care nu mai există, ceea ce poate provoca hipoglicemie. Aceasta este partea mai periculoasă.

Schimbați valoarea în pași mici și urmăriți-vă COB și glicemia după mese timp de mai multe zile.
```

## Definiții ale [profilului](../SettingUpAaps/YourAapsProfile.md)

Un **profil prea puternic** indică o combinație dintre următoarele:

- Valoarea [ISF](#your-aaps-profile-insulin-sensitivity-factor) este prea mică.
- Valoarea [bazalei](#your-aaps-profile-basal-rates) este prea mare.
- Valoarea [I:C](#your-aaps-profile-insulin-to-carbs-ratio) este prea mică.

## Observații privind IOB

*Notă: puteți folosi și graficul IOB Loopalyzer din rapoartele Nightscout pentru a vedea IOB pe mai multe zile.*

Dacă observați următoarele tipare după câteva zile, luați în considerare următoarele modificări:

### IOB pozitiv

- Bazala din **profil** poate fi insuficientă (acest lucru se poate datora și unor situații precum alimente neanunțate, boală, absorbție slabă la locul de administrare etc.)

![IOB pozitiv](../images/troubleshooting/profiletuning/PositiveInsulin.png)

### IOB negativ

- Bazala implicită este prea puternică.
- Poate fi efectul unui exercițiu sau al unei activități fizice anterioare.

![IOB negativ](../images/troubleshooting/profiletuning/NegativeInsulin.png)

- Masa anterioară: prea mult bolus (care a dus la o bazală temporară zero foarte lungă)

![IOB negativ](../images/troubleshooting/profiletuning/NegativeInsulin2.png)

## Observații privind ținta glicemiei

### Rămâne la valori mari

- Valoarea __ISF__ este mare și nu este suficient de puternică (insulina calculată este prea slabă)

![Rămâne la valori mari](../images/troubleshooting/profiletuning/StuckHigh.png)

- Bazala din __profil__ poate fi insuficientă (**SMB**-urile nu au suficient „stoc de bazală” de folosit)
- Este posibil să fi intervenit o limită de siguranță ([MaxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over)?) care limitează administrarea insulinei. Verificați în ecranul modulului **APS** (**Configurație → APS → Deschideți modulul**); consultați [SMB](#Open-APS-features-super-micro-bolus-smb).
- Problemă tehnică: absorbția la locul de administrare, setul de perfuzie, ...

### Rămâne la valori mici

- __ISF__ prea puternic, iar valoarea trebuie crescută
- Bazala din __profil__ prea puternică (dacă și IOB este negativ)

### Montagne rusești (urcușuri și coborâșuri)

- **ISF** prea puternic? Consultați [profilul dumneavoastră AAPS](#your-aaps-profile-insulin-sensitivity-factor)

![Montagne rusești](../images/troubleshooting/profiletuning/StrongISF.png)

## Observații privind glicemia după mese

### Creștere rapidă, iar glicemia ajunge la valori mari

- Alimentele conțin carbohidrați rapizi (cum ar fi sucul de fructe).
- Luați în considerare un prebolus sau un prebolus puțin mai devreme.
- Bolusul (IC sau % injectat) nu este suficient de puternic.

![Creștere la valori mari](../images/troubleshooting/profiletuning/FastRise.png)

### Creștere rapidă, apoi glicemia scade la valori mici

- Luați în considerare un prebolus; **profilul** dumneavoastră poate fi prea agresiv (corectare excesivă a creșterii)
- Bolusul este prea puternic.



## [Cum se calculează I:C](#your-aaps-profile-insulin-to-carbs-ratio)

1. Mai întâi, aveți nevoie de setările corecte ale bazalei implicite în **profilul** dumneavoastră.
2. Începeți din țintă, de preferat fără IOB negativ.
3. Notați insulina totală administrată în **Gestionați → Pompă** (sau în istoricul pompei) și numiți-o insulina de la început. Măsurați foarte exact o porție cunoscută de carbohidrați și notați ora de început și IOB de la început. Apoi introduceți în **AAPS** informațiile despre carbohidrați și bolus folosind asistentul (cu I:C configurat în prezent). Nu uitați să mâncați carbohidrații ;)
4. După câteva ore, când COB=0[*](#profiletuning-cob-zero) și v-ați întors în țintă, notați ora de sfârșit și IOB de la sfârșit, verificați insulina totală administrată ca mai înainte și numiți-o insulina de la sfârșit. *NOTĂ: Intervalul de timp NU este important, atât timp cât este mai lung decât durata digestiei*
5. Din diferența dintre cantitatea de insulină de la început și cea de la sfârșit, scădeți/adăugați diferența IOB de la sfârșit - IOB de la început. Apoi scădeți insulina bazală calculată din setările **profilului** dumneavoastră.
6. Dacă __glicemia__ este în țintă, veți avea insulina totală folosită pentru a „digera” carbohidrații. Calculați **I:C**.

### Explicații pentru calculele I:C

- Cu un **profil** care are rata bazală implicită corectă, în orice interval de timp, ar trebui să rămâneți în țintă și să aveți un IOB apropiat de 0. Primiți doar bazala din **profil**.
- La aceasta adăugați carbohidrați și bolus. Așteptați până când corpul dumneavoastră digeră toți carbohidrații și **glicemia** revine în țintă. Consumul de insulină va fi suma dintre bazală și insulina necesară pentru carbohidrați. Calculați insulina folosită pentru bazală (folosind **profilul** dumneavoastră), iar surplusul va fi insulina folosită pentru a digera carbohidrații.
- Dacă intervalul de timp este prea scurt, vor rămâne carbohidrați nedigerați, deci „insulina necesară pentru carbohidrați” va fi greșită.
- Dacă intervalul de timp este prea lung, nu se întâmplă nimic rău. Veți folosi toți carbohidrații și veți primi mai multă bazală. La final, veți scădea bazala din insulina totală folosită, iar intervalul de timp prelungit (cu mai multă bazală) nu va afecta rezultatul.

Scris inițial de @Robby (Discord) cu sfaturi și trucuri pentru ajustarea **profilului AAPS**, revizuit și editat de comunitate (mulțumim!).
