(smartwatches-and-aaps)=
# Ceasurile inteligente și AAPS

Diverse ceasuri inteligente pot fi utilizate pentru a afișa unele dintre informațiile disponibile în **AAPS** sau pentru a efectua acțiuni la distanță.

Utilizare unui ceas inteligent care controlează direct **AAPS** (pompă și senzor) se realizează folosind ceasuri cu Android complet (care sunt considerate a fi mici [telefoane inteligente](./Phones.md)).

Unele ceasuri inteligente vă pot permite să introduceți tratamente, sau chiar mai multe, dar cu telefonul în continuare care gestionează **AAPS**.

Ceasurile inteligente devin din ce în ce mai utilizate cu **AAPS** _ambele_ pentru adulții cu diabet și îngrijitorii/părinții copiilor cu diabet.

## Avantajele generale ale utilizării ceasurilor inteligente cu **AAPS**


Ceasurile inteligente - în funcție de model - pot fi utilizate în multe moduri diferite cu **AAPS**. Acestea pot fi folosite pentru a controla total sau parțial **AAPS** sau pur și simplu pentru a verifica nivelurile de glicemie, insulina la bord și alți parametri.

Integrarea unui ceas inteligent cu **AAPS** poate fi utilă în multe situații, inclusiv la condusul unei mașini sau al unei motociclete/biciclete și în timpul exercițiilor fizice. Unele persoane consideră că a te uita la un ceas (într-o ședință, la o petrecere, la masă etc.) este mai discret decât a te uita la telefon. Din perspectiva securității, un ceas inteligent poate fi util și în deplasare, permițând utilizatorului să țină telefonul cu **AAPS** ascuns (de exemplu într-o geantă), folosind în continuare ceasul inteligent pentru controlul de la distanță.

## Avantajele specifice pentru părinți/îngrijitori ce folosesc **AAPS**

Pentru un copil, dacă telefonul său cu **AAPS** este în apropiere, un îngrijitor poate folosi un ceas inteligent pentru a monitoriza sau a face modificări fără să folosească telefonul cu **AAPS**. Acest lucru poate fi util, de exemplu, dacă telefonul cu **AAPS** este ascuns într-o curea pentru pompă.

Un ceas inteligent poate fi folosit fie _în plus față de_, fie ca _alternativă la_ opțiunile bazate pe TELEFON pentru controlul de la distanță sau pentru [doar urmărire](../RemoteFeatures/FollowingOnly.md).

În plus, spre deosebire de telefoanele urmăritorilor (părinte/îngrijitor), care depind de rețeaua mobilă sau de conexiunea Wi-Fi, ceasurile inteligente conectate prin Bluetooth pot fi utile în locuri izolate, cum ar fi o peșteră, o barcă sau la jumătatea unui munte. Dacă ambele dispozitive (telefonul cu **AAPS** și ceasul inteligent) sunt în aceeași rețea Wi-Fi, pot folosi și Wi-Fi.

## Tipuri diferite de interacțiune între ceasul inteligent și AAPS

În prezent există cinci moduri principale în care ceasurile inteligente sunt folosite împreună cu **AAPS**. Acestea sunt prezentate în tabelul de mai jos: 

| Configurarea ceasului          | Funcții                                                 | Cerințe                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------ | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Independent                    | AAPS fără telefon                                       | Ceas inteligent cu Android complet (verificați versiunea minimă de Android)</br> Rulează **app-fullRelease**                                                                                                                                                                                                                                              |
| Control complet de la distanță | Majoritatea funcțiilor AAPS                             | Ceas **Wear OS** Android (verificați Android/API)</br>Rulează **wear-fullRelease**                                                                                                                                                                                                                                                                        |
| Control de la distanță         | Funcții AAPSClient                                      | Ceas **Wear OS** Android (verificați Android/API)</br>Rulează **[wear-aapsclientRelease](https://github.com/nightscout/AndroidAPS/releases)**                                                                                                                                                                                                             |
| Control de la distanță         | Unele funcții AAPSClient                                | Ceasuri Garmin</br>(doar configurații mai vechi Samsung Tizen și Fitbit, nerecomandate)</br>Vezi mai jos.                                                                                                                                                                                                                                                 |
| Afișaj                         | Glicemie, tendință, IOB, COB, starea buclei și a pompei | Multe ceasuri inteligente, printr-o aplicație companion de pe telefonul cu **AAPS**, alimentată de transmisia [Aplicațiilor tip companion externe](#watches-external-companion-apps): [WatchDrip+](https://bigdigital.home.blog/) (Xiaomi, Amazfit), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (Wear OS), G-Watch</br>Vezi mai jos. |

## Înainte de a cumpăra un ceas inteligent…

Modelul exact de ceas inteligent pe care îl cumpărați depinde de funcțiile dorite. Puteți găsi informații utile pe [pagina Telefoane](#Phones-list-of-tested-phones), inclusiv o listă de telefoane testate care conține și unele ceasuri inteligente.

Mărcile populare de ceasuri includ Samsung Galaxy, Garmin, Fossil și Mi band. Opțiunile diferite rezumate în tabelul de mai sus sunt explicate mai detaliat mai jos, pentru a vă ajuta să decideți ce ceas inteligent se potrivește situației dumneavoastră.

Dacă integrați un ceas inteligent cu **AAPS** de pe un telefon cu intenția de a interacționa de la distanță cu **AAPS**, trebuie să luați în considerare și dacă cele două dispozitive sunt compatibile între ele, mai ales dacă aveți un telefon mai vechi sau neobișnuit.

În general, dacă doriți doar să urmăriți valorile glicemiei și nu să interacționați cu **AAPS**, puteți folosi o gamă mai largă de ceasuri accesibile și mai simple.

Cea mai bună metodă de a alege un ceas inteligent este să căutați postări despre „watch” (ceas) în grupurile **AAPS** de pe Discord sau Facebook. Citiți experiențele altora și postați întrebările dumneavoastră specifice dacă nu găsiți răspunsul în postările mai vechi.

## Android complet

Sună ca o opțiune atractivă, nu-i așa? Totuși, în prezent, doar câțiva entuziaști experimentează cu **AAPS** pe un ceas independent. Există un număr limitat de ceasuri inteligente cu o interfață rezonabilă, care funcționează bine și cu utilizarea independentă a **AAPS** și a aplicației dumneavoastră CGM. Modelele populare includ LEMFO LEM 15 Pro și 16. Va trebui să încărcați pe ceas apk-ul „full” **AAPS** (apk-ul care se instalează de obicei pe un telefon inteligent), nu apk-ul „wear” **AAPS**.

Deși nu există o specificație clară care să indice dacă un ceas va funcționa bine pentru utilizarea independentă a **AAPS**, următorii parametri vă pot ajuta:

1)  Android 12 sau mai nou. 2)  Posibilitatea de a scoate fața ceasului din modul „pătrat”, pentru ca textul să fie mai mare și mai ușor de citit. 3)  Autonomie foarte bună a bateriei. 4)  Rază bună Bluetooth.

Majoritatea frustrărilor legate de ceasurile cu **AAPS** independent provin din interacțiunea cu un ecran foarte mic și din faptul că interfața actuală a aplicației AAPS complete nu a fost proiectată pentru un ceas. Din cauza dimensiunii reduse a ecranului, este posibil să preferați să folosiți un stylus pentru a modifica setările **AAPS** pe ceas, iar unele butoane AAPS s-ar putea să nu fie vizibile pe ecranul ceasului.

Alte dificultăți sunt că este greu de obținut o autonomie suficientă a bateriei, iar ceasurile cu baterie suficientă sunt adesea voluminoase și groase. Utilizatorii raportează probleme cu sistemul de operare și cu setările de economisire a energiei, dificultăți la pornirea senzorilor pe ceas, rază Bluetooth slabă (pentru menținerea conexiunii atât cu senzorul, cât și cu pompa) și rezistență la apă îndoielnică. Exemple sunt prezentate în fotografiile de mai jos.

![imagine](../images/watches/watch_standalone_aaps_and_xdrip.png)

Dacă doriți să configurați un ceas independent, citiți postările și comentariile din grupul de Facebook **AAPS** (căutări utile: „standalone” și „Lemfo”) și de pe Discord pentru mai multe informații.

## Wear OS

Codul **AAPS** conține o extensie de aplicație care poate fi instalată pe [ceasuri inteligente **Wear OS**](https://wearos.google.com/#oem-carousel).

![Configurație > Comunicare cu Ceas activată](../images/v4/Configuration/configuration_communication_wear.png)

Verificați dacă ceasul dumneavoastră inteligent îndeplinește [cerințele](#maintenance-android-version-aaps-version) **AAPS**.

### Ce _este_ Wear OS?

Primele trei opțiuni de ceas inteligent necesită ca ceasul să aibă instalat **Wear OS**.

**Wear OS** este sistemul de operare care rulează pe unele ceasuri inteligente Android moderne. Dacă descrierea ceasului inteligent indică doar _compatibilitate_ cu Android și iOS, asta nu înseamnă că rulează Wear OS. Poate fi un alt sistem de operare specific producătorului, care nu este compatibil cu **AAPS**. Pentru a permite instalarea și utilizarea oricărei versiuni de **AAPS** sau **AAPSClient**, ceasul inteligent trebuie să ruleze **Wear OS 3.0, 3.2 sau 3.5** (Android 11, nivel API 30) **sau o versiune mai nouă**. Fiecare versiune Wear OS urmează versiunea de Android pe care se bazează: **Wear OS 3** este Android 11 (nivel API 30), **Wear OS 4** este Android 13 (nivel API 33), **Wear OS 5** este Android 14 (nivel API 34), iar **Wear OS 6** este Android 16 (nivel API 36). Ceasurile cu Wear OS 2 nu pot rula **AAPS**.

Dacă instalați wear.apk **AAPS** pe un ceas **Wear OS**, puteți selecta dintr-o serie de fețe de ceas **AAPS** personalizate. Alternativ, puteți folosi o față de ceas standard pentru telefon, cu informațiile dumneavoastră **AAPS** incluse în mici plăci numite „complicații” pe fața ceasului. O complicație este orice element afișat pe fața ceasului în plus față de oră.

```{note}
Modificările recente ale **Wear OS** strică progresiv fețele de ceas personalizate **AAPS** (cu cât versiunea Wear OS este mai nouă, cu atât mai grav), deși **complicațiile** continuă să funcționeze. Înainte de a cumpăra sau actualiza un ceas, citiți [Modificările fețelor de ceas Wear OS](#wearos-watchface-changes).
```


### Cum ar putea arăta ceasul meu inteligent?

După ce [instalați **AAPS** pe ceas](../WearOS/WearOsSmartwatch.md), veți putea selecta automat fața de ceas preferată dintre aceste fețe de ceas dedicate **AAPS**. Pe majoritatea ceasurilor, apăsați lung pe ecranul principal până când ecranul se micșorează, apoi glisați spre dreapta pentru a selecta un alt ecran:

![imagine](../images/watches/watchfaces_aaps_selection.png)

Acestea sunt ecranele de bază integrate în **AAPS**; există [mai multe fețe de ceas](#WearOS_changing-to-AAPS-watchface) și puteți folosi și [complicații](#Watchfaces-complications).

### Cum aș folosi un ceas Wear OS zi de zi?

Mai multe detalii despre fețele de ceas și utilizarea zilnică, inclusiv despre cum să creați (și să partajați) propria față de ceas personalizată, găsiți în secțiunea [Operarea AAPS Wear pe un ceas inteligent](../WearOS/WearOsSmartwatch.md).

(Watchfaces-tizen)=

(watches-external-companion-apps)=

## Aplicații tip companion externe

**AAPS** poate transmite starea sa către alte aplicații instalate pe același telefon: glicemia și tendința, IOB, COB, bazala și bazala temporară, numele profilului, starea buclei, bateria telefonului și a pompei, nivelul rezervorului și progresul bolusului. Mai multe aplicații companion pentru ceas citesc această transmisie și afișează datele pe ceasuri pe care **AAPS** nu le acceptă direct. Pentru a trimite datele, activați **Aplicații tip companion externe** în **Configurație** > **Comunicare** (consultați [Aplicații tip companion externe](#external-companion-apps) în pagina Configurație). Transmisia este trimisă la fiecare valoare nouă și nu poate fi solicitată: un buton de reîmprospătare din aplicația companion nu are niciun efect asupra **AAPS**.

![Configurație > Comunicare: cardul Aplicații tip companion externe](../images/v4/Configuration/configuration_external_companion_apps.png)

Aplicații companion cunoscute că folosesc această transmisie:

- [WatchDrip+](https://bigdigital.home.blog/) pentru ceasurile Xiaomi și Amazfit, consultați mai jos [Ceasuri Xiaomi și Amazfit](#watches-xiaomi-amazfit).
- [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) pentru ceasuri Wear OS, ca complicație sau widget. Este o soluție de rezervă utilă pe versiunile Wear OS în care fețele de ceas **AAPS** nu sunt fiabile, consultați [Configurarea AAPS pe ceasul dumneavoastră Wear OS](../WearOS/WearOsSmartwatch.md). Aplicația sa companion GlucoDataAuto afișează aceleași date în mașină, cu Android Auto.
- [Aplicația G-Watch](https://play.google.com/store/apps/details?id=sk.trupici.g_watch) pentru ceasuri Samsung Tizen și versiunea sa ulterioară pentru Wear OS. În versiunile anterioare ale **AAPS**, pluginul se numea **Samsung Tizen**, după această aplicație.

```{warning}
**Aplicația G-Watch** și versiunea sa pentru **Wear OS** nu mai sunt întreținute, iar Samsung a trecut ceasurile sale inteligente de la Tizen la Wear OS. G-Watch este relevant doar pentru configurații existente, mai vechi, și nu este recomandat pentru o instalare nouă. Consultați [grupul de Facebook](https://www.facebook.com/groups/gwatchapp) dedicat pentru ultimele noutăți.
```

(Watchfaces-garmin)=

## Garmin

Există câteva fețe de ceas pentru Garmin care se integrează cu [AAPS](https://apps.garmin.com/search?keywords=androidaps), în magazinul Garmin ConnectIQ.

![Configurație > Comunicare: cardul Garmin](../images/v4/Configuration/configuration_garmin.png)

[AAPS Glucose Watch](https://apps.garmin.com/apps/3d163641-8b13-456e-84c3-470ecd781fb1) se integrează direct cu **AAPS**. Afișează datele despre starea buclei (insulină activă, bazală temporară) pe lângă valorile glicemiei și trimite către **AAPS** valorile pulsului. Este disponibilă în magazinul ConnectIQ; activați pluginul **Garmin** în **Configurație → Comunicare**. ![Fața de ceas AAPS Glucose Watch cu câmpuri numerotate](../images/watches/Garmin_WF-annotated.png)

1. Cea mai mare și cea mai mică valoare a glicemiei pe grafic
2. Variația glicemiei pe minut
3. Insulină activă (IOB)
4. Timpul scurs de la ultima valoare a glicemiei (minute:secunde)
5. Rata bazală temporară, ca procent din rata bazală a profilului
6. Graficul glicemiei din ultimele 2 ore
7. Valoarea curentă a glicemiei



## Fitbit

```{warning}
Google mută Fitbit în Google Health și elimină aplicațiile și fețele de ceas ale terților de pe ceasurile Fitbit din UE. Prin urmare, fețele de ceas Fitbit **nu mai sunt o opțiune recomandată**, iar cumpărarea unui Fitbit pentru utilizarea cu **AAPS** nu este recomandată.
```

Pentru ceasurile Fitbit existente, [paginile web Nightscout](https://nightscout.github.io/nightscout/wearable/#fitbit) enumeră unele opțiuni doar pentru monitorizare, cum ar fi [Glance](https://glancewatchface.com/). Acestea sunt, de asemenea, fețe de ceas ale terților, deci se aplică aceeași restricție din UE.

## Doar urmărire

Aceste ceasuri inteligente vor afișa unele informații din **AAPS**; unele vor necesita alte aplicații.

Există o gamă largă de ceasuri inteligente accesibile care pot oferi doar afișare. Dacă folosiți Nightscout, o bună prezentare generală a tuturor opțiunilor se găsește [aici](https://nightscout.github.io/nightscout/wearable/#)

Mai jos sunt câteva dintre opțiunile de ceasuri doar pentru urmărire, populare printre utilizatorii **AAPS**:

(watches-xiaomi-amazfit)=
### Ceasuri Xiaomi și Amazfit

**WatchDrip+** este o aplicație companion dezvoltată de comunitate, care afișează datele despre glicemie și buclă pe diverse modele de ceasuri inteligente, în special mărcile Xiaomi (_de ex._ Mi Band) și Amazfit:

![imagine](../images/watches/watch_watchdrip_plus.png)

Începând cu versiunea 0.5, **WatchDrip+** citește datele direct din **AAPS**, fără xDrip+ ca releu. Pe telefonul cu **AAPS**:

1. Activați **Aplicații tip companion externe** în **Configurație** > **Comunicare**, consultați [mai sus](#watches-external-companion-apps). Oferă glicemia curentă, diferența, săgeata de tendință, IOB și starea pompei.
2. Activați pluginul **xDrip** în **Configurație** > **Comunicare** și activați **Trimiteți starea către xDrip+** în setările sale. Oferă linia de stare IOB/COB, iar graficul glicemiei de pe ceas se completează după câteva valori.
3. Dacă xDrip+ este instalat pe telefon, dezactivați **Broadcast Service API** (xDrip+ > Settings > Inter-app settings), astfel încât ceasul să nu primească datele de două ori. Dacă xDrip+ doar retransmitea datele către ceas, îl puteți dezinstala.

Butonul de reîmprospătare din WatchDrip+ nu are niciun efect cu **AAPS**: datele sosesc la fiecare valoare nouă.


Puteți citi mai multe despre ele, inclusiv despre cum să le configurați, pe [site-ul WatchDrip+](https://bigdigital.home.blog/). Avantajul acestor ceasuri este că sunt mici și relativ accesibile. Sunt o opțiune populară mai ales pentru copii și pentru persoanele cu încheieturi mai mici.

### Ceas Pebble

![imagine](../images/watches/watch_pebble.png)

![imagine](../images/watches/watch_pebble_watchface.png)


Ceasurile Pebble ([acum scoase din producție](https://en.wikipedia.org/wiki/Pebble_(watch))) au fost la vânzare generală din 2013 până în 2016 și este posibil să se mai găsească second-hand. Fitbit a preluat activele Pebble. Utilizatorii Pebble pot folosi fața de ceas Urchin pentru a vedea datele Nightscout. Datele afișate includ IOB, rata bazală temporară activă în prezent și predicțiile. Dacă folosiți bucla deschisă, puteți folosi IFTTT pentru a crea un applet care, când primește o notificare de la **AAPS**, trimite un SMS sau o notificare pushover.

### [Ceasuri Bluejay](https://bluejay.website/)


![Ceas BlueJay U3](../images/watches/bluejay_u3.png)


Acestea sunt echipamente unice, care pot primi datele glicemiei **direct** de la transmițătorul Dexcom. Nu este larg cunoscut faptul că transmițătoarele Dexcom G6/G7 transmit de fapt datele curente ale glicemiei pe _două_ canale separate, un canal pentru telefon și un canal medical. Ceasurile Bluejay pot fi setate să primească datele glicemiei pe oricare canal, deci, dacă **AAPS** folosește canalul pentru telefon, ceasurile Bluejay pot folosi canalul medical.

Avantajul principal este că ceasul este independent atât de telefon, cât și de sistemul de buclă. Astfel, de exemplu, dacă deconectați pompa și telefonul cu **AAPS** la plajă sau într-un parc de distracții și sunteți în afara razei telefonului cu **AAPS**, puteți primi în continuare valorile de la Dexcom direct pe ceasul Bluejay.

Modelul original **Bluejay GTS** este scos din producție și nu poate citi Dexcom G7. Modelele ulterioare (U1, apoi actualul **U3**, vândut în acces anticipat la momentul redactării) sunt ceasuri Android complete care rulează xDrip și colectează date direct de la Dexcom G6 și G7. Producătorul descrie ceasul ca instrument de cercetare, nu pentru uz medical. Dezavantajele raportate sunt că nu preia întotdeauna o valoare la fiecare 5 minute și că bateria trebuie încărcată frecvent. Consultați [site-ul Bluejay](https://bluejay.website/) pentru modelul actual și disponibilitate.

### Apple Watch

Consultați [Nightscout pe ceasul dumneavoastră](https://nightscout.github.io/nightscout/wearable/#).

Apple Watch acceptă acum conexiunea directă G7 și poate fi folosit simultan cu **AAPS**.

