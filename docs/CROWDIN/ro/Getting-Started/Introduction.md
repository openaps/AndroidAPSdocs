# Introducere în APS și AAPS

```{contents} In this page
:backlinks: entry
:depth: 2
```

## Ce este un sistem de pancreas artificial?

Un pancreas uman face multe alte lucruri în afară de reglarea glicemiei. Cu toate acestea, termenul **"Sistem artificial de pancreas" (APS)** se referă de obicei la un sistem care acționează pentru a menține automat nivelul zahărului din sânge în limite sănătoase.

Cea mai simplă metodă de a face asta este prin detectarea **nivelurilor glicemiei**, folosirea acestor valori pentru **calcule**, și apoi administrarea cantității corecte (prezise) de **insulină** corpului. Calculul se repetă, la fiecare câteva minute, timp de 24/7. Folosiți **alarme** și **alerte** pentru a informa utilizatorul dacă este nevoie de intervenție sau atenție. Acest sistem este alcătuit de obicei dintr-un **senzor de glucoză**, o **pompă de insulină** și un **controler** care face calculele. În **AAPS** și în alte sisteme open-source, controlerul este o aplicație de pe telefon. În majoritatea sistemelor comerciale este un software integrat în pompa însăși, iar o aplicație de telefon este folosită mai ales pentru afișare și control.

Pentru informații de fond despre cum s-au dezvoltat și cum funcționează sistemele de buclă închisă, acest articol de sinteză din 2022 este un bun punct de plecare. Rețineți că este anterior majorității sistemelor disponibile astăzi, deci nu este un ghid despre ce se găsește în prezent pe piață:

![Frontiers](../images/FRONTIERS_Logo_Grey_RGB.png) [Closed-Loop Insulin Delivery Systems: Past, Present, and Future Directions](https://www.frontiersin.org/journals/endocrinology/articles/10.3389/fendo.2022.919942/full) (Templer, _Frontiers in Endocrinology_, 2022).

Așa-numitele sisteme „cu doi hormoni” infuzează glucagon împreună cu insulina, cu scopul de a preveni hipoglicemiile severe și de a permite un control și mai strâns al glicemiei. Un prim sistem de acest fel a fost aprobat în Europa, dar este furnizat doar prin studii și proiecte, iar altele sunt încă în dezvoltare. Niciunul nu este încă de vânzare pe scară largă.

Putem să ne gândim la un pancreas artificial ca la un ["autopilot pentru diabetul dumneavoastră"](https://www.artificialpancreasbook.com/). Ce înseamnă acest lucru?

Într-o aeronavă, autopilotul nu poate face treaba completă a pilotului uman, pilotul nu poate dormi pe durata întregului zbor. Autopilotul ajută în munca pilotului. Îi scutește de povara de a trebui să conducă mereu aeronava, permițându-le să se concentreze pe o supraveghere mai amplă. Pilotul automat primește semnale de la diverși senzori, un computer evaluează datele împreună cu specificațiile pilotului și face ajustările necesare, avertizând pilotul despre orice problemă. Pilotul nu mai trebuie să se îngrijoreze că trebuie să ia în mod continuu decizii, iar această analogie poate fi aplicată la **AAPS**.

![imagine](../images/autopilot.png)

(Introduction-what-does-hybrid-closed-loop-mean)=
## Ce înseamnă buclă închisă hibridă?

Cea mai bună soluție pentru diabetul de tip 1 ar fi un „tratament funcțional” (probabil un implant de celule pancreatice protejate de sistemul imunitar). În timp ce comunitatea persoanelor cu diabet de tip 1 (T1D) așteaptă o vindecare, un pancreas artificial cu „buclă închisă completă” este probabil cel mai bun lucru de până acum. Ar fi un sistem tehnologic care nu are nevoie de nicio intervenție din partea utilizatorului (cum ar fi bolusarea insulinei pentru mese sau anunțarea efortului fizic), cu o bună reglare a glicemiei. Aproape fiecare sistem folosit în viața de zi cu zi este o buclă închisă „hibridă”, deoarece combină tehnologia automată cu intervenția utilizatorului. Primele sisteme de buclă închisă completă au fost aprobate în Europa în 2026, dar niciunul nu este încă larg disponibil.

## Cum și de ce a început utilizarea buclei?

Dezvoltarea tehnologiei comerciale pentru persoanele cu diabet de tip 1 (T1D) este foarte lentă. În 2013, comunitatea T1D a întemeiat mișcarea #WeAreNotWaiting. Membrii ei au dezvoltat singuri sisteme, folosind tehnologia aprobată existentă (pompe de insulină și senzori), pentru a îmbunătăți controlul glicemiei, siguranța și calitatea vieții. Acestea sunt cunoscute ca sisteme OS-AID (Open-Source Automated Insulin Delivery, administrare automată a insulinei open-source), fostele sisteme DIY, deoarece nu sunt aprobate oficial de organismele de sănătate (FDA, NHS etc.). Există patru sisteme OS-AID principale: [OpenAPS](https://openaps.org/what-is-openaps/), **AAPS**, [Loop](https://loopkit.github.io/loopdocs/#what-is-loop) și [Trio](https://triodocs.org).

O modalitate excelentă de a înțelege bazele buclei OS-AID este să citiți cartea lui Dana Lewis, „Automated Insulin Delivery”. Îl puteți accesa [aici](https://www.artificialpancreasbook.com/), gratuit (sau puteți cumpăra cartea tipărită). Dacă doriți să înțelegeți mai bine [OpenAPS](https://openaps.org/what-is-openaps/), din care s-a dezvoltat **AAPS**, [site-ul OpenAPS](https://openaps.org/what-is-openaps/) este o resursă excelentă.

Au fost lansate și mai multe sisteme comerciale de buclă închisă hibridă. Acestea sunt foarte diferite de sistemele OS-AID, în principal pentru că multe dintre ele includ un „algoritm de învățare” care ajustează cantitatea de insulină administrată în funcție de necesarul dumneavoastră de insulină din zilele anterioare. Multe persoane din comunitatea OS-AID au încercat deja sisteme comerciale și le-au comparat cu sistemul lor OS-AID. Puteți afla mai multe despre cum se compară diferitele sisteme întrebând în grupurile de Facebook dedicate acelor sisteme, în [grupul de Facebook AAPS](https://www.facebook.com/groups/AndroidAPSUsers/) sau pe [Discord](https://discord.com/invite/4fQUWHZ4Mw).

## Ce este Android APS (AAPS)?

![imagine](../images/basic-outline-of-AAPS.png)

**Figura 1**. Schema de bază a Android APS (sistem de pancreas artificial), AAPS.

Android APS (**AAPS**) este un sistem de buclă închisă hibridă, adică un sistem de pancreas artificial (APS). Calculează dozele de insulină folosind algoritmi [OpenAPS](https://openaps.org/) consacrați (un set de reguli) dezvoltați de comunitatea T1D #WeAreNotWaiting.

Deoarece OpenAPS este compatibil doar cu anumite pompe de insulină mai vechi, **AAPS** (care poate fi folosit cu o gamă mai largă de pompe de insulină) a fost dezvoltat inițial în 2016 pentru un membru al familiei cu diabet de tip 1. De la începuturi, **AAPS** a fost dezvoltat și perfecționat continuu de o echipă de dezvoltatori voluntari și de alți pasionați care au o legătură cu lumea diabetului de tip 1. Astăzi, **AAPS** este folosit de multe mii de oameni din toată lumea. Este un sistem foarte personalizabil și versatil și, fiind open-source, este compatibil cu ușurință cu multe alte programe și platforme open-source pentru diabet. Componentele de bază ale sistemului **AAPS** actual sunt prezentate în **Figura 1** de mai sus.



## Care sunt componentele de bază ale AAPS?

„Creierul” AAPS este o **aplicație** pe care o construiți dumneavoastră înșivă. Există instrucțiuni detaliate, pas cu pas, pentru aceasta. Apoi instalați **aplicația AAPS** pe un **telefon Android** [compatibil](../Getting-Started/Phones.md) (**1**). Mulți utilizatori preferă să aibă bucla pe un telefon separat de telefonul lor principal. Prin urmare, nu trebuie neapărat să folosiți un telefon Android pentru tot restul vieții dumneavoastră, ci doar pentru a rula bucla AAPS.

Pe **telefonul Android** trebuie instalată și o altă aplicație, pe lângă **AAPS**. Această [aplicație suplimentară](../Getting-Started/CompatiblesCgms.md) primește date de glucoză de la un senzor (**2**) prin Bluetooth, apoi trimite datele intern, în telefon, către **aplicația AAPS**.

**Aplicația AAPS** folosește un proces de luare a deciziilor (**algoritm**) din OpenAPS. Începătorii pornesc cu algoritmul de bază **oref0**, dar puteți trece la algoritmul mai nou **oref1** pe măsură ce avansați cu AAPS. Algoritmul pe care îl folosiți (oref0 sau oref1) depinde de care se potrivește mai bine situației dumneavoastră specifice.  În ambele cazuri, algoritmul ține cont de mai mulți factori și face calcule rapide la fiecare valoare nouă primită de la senzor. Apoi algoritmul trimite pompei de insulină (**3**), prin Bluetooth, instrucțiuni despre cât de multă insulină să administreze. Toate informațiile pot fi trimise prin date mobile sau Wi-Fi pe internet (**4**). Aceste date pot fi partajate și cu urmăritori, dacă doriți, și/sau colectate pentru analiză. Opțional, puteți asocia cu telefonul și un [ceas inteligent](../Getting-Started/Watches.md) (**5**), pentru a vă vedea datele dintr-o privire și, cu unele ceasuri, pentru a trimite comenzi de bază către **AAPS**.

## Care sunt avantajele sistemului AAPS?

Algoritmul OpenAPS folosit de **AAPS** controlează glicemia fără intervenția utilizatorului, conform parametrilor definiți de utilizator (cei importanți fiind ratele bazale, factorii de sensibilitate la insulină, raporturile insulină-carbohidrați, durata de acțiune a insulinei etc.), reacționând la fiecare 5 minute la noile date de la senzor.

Unele dintre avantajele raportate ale folosirii **AAPS** sunt opțiunile numeroase care pot fi reglate fin, **automatizările** și transparența sporită a sistemului pentru pacient/îngrijitor. Acestea pot duce la un control mai bun al diabetului dumneavoastră (sau al celui al persoanei de care aveți grijă), ceea ce, la rândul lui, poate aduce o calitate a vieții mai bună și mai multă liniște.

Cu investiția timpului dumneavoastră, **AAPS** poate duce potențial la:

- reducerea stresului și a poverii gestionării diabetului de tip 1;

- reducerea multitudinii de decizii banale generate de diabetul de tip 1;

- dozarea personalizată și dinamică a insulinei, pe baza datelor în timp real, care poate reduce nevoia de tratare a hipoglicemiilor și poate scădea episoadele de hiperglicemie;

- o cunoaștere mai bună a managementului insulinei și mai multă încredere pentru a vă ajusta mai bine setările;

- posibilitatea de a crea setări automate (**automatizări**) adaptate stilului dumneavoastră de viață;

- o calitate mai bună a somnului și o reducere generală a frecvenței intervențiilor pe timpul nopții;

- monitorizarea și administrarea de la distanță a insulinei pentru îngrijitorii persoanelor cu diabet de tip 1; și

- reunirea întregului echipament portabil pentru diabet (receptorul de monitorizare continuă a glucozei și dispozitivele de control al insulinei) prin folosirea unui telefon Android controlat de **AAPS**.


În cele din urmă, **AAPS** poate oferi persoanelor posibilitatea de a-și gestiona mai bine diabetul, ceea ce duce la glicemii stabile și la rezultate mai bune pe termen lung pentru sănătate.

### Printre avantajele specifice se numără:

#### 1) Siguranță integrată
Pentru a citi despre funcțiile de siguranță ale algoritmilor, numiți oref0 și oref1, [faceți clic aici](https://openaps.org/reference-design/). Utilizatorul controlează propriile limite de siguranță.

#### 2) Flexibilitatea echipamentelor

**AAPS** funcționează cu o gamă largă de pompe de insulină și senzori și oferă flexibilitate pe măsură ce viața se schimbă. Așadar, de exemplu, dacă dezvoltați o alergie la adezivul plasturelui senzorului Dexcom, puteți trece la un senzor Libre. Utilizatorii nu trebuie să reconstruiască sau să reinstaleze aplicația **AAPS**; este suficient să selecteze o altă pompă sau o altă sursă de glicemie în **Configurație** pentru a-și schimba echipamentul. **AAPS** este independent de driverele unei anumite pompe și conține și o „pompă virtuală”, astfel încât utilizatorii pot experimenta în siguranță înainte de a o folosi pe ei înșiși.

#### 3) Foarte personalizabil, cu parametri largi

Utilizatorii pot adăuga sau elimina cu ușurință module sau funcții, iar **AAPS** poate fi folosit atât în modul de buclă deschisă, cât și în modul de buclă închisă. Iată câteva exemple de posibilități oferite de sistemul **AAPS**:

 a) Posibilitatea de a seta o țintă de **glicemie** mai mică cu 30 de minute înainte de masă; puteți seta ținta până la 72 mg/dL (4,0 mmol/L).

 b) Dacă aveți rezistență la insulină și glicemii mari, **AAPS** vă permite să setați o regulă de **automatizare** care se activează când glicemia crește peste 8 mmol/L (144 mg/dL) și trece (de exemplu) la un profil de 120% (rezultă o creștere cu 20% a bazalei și o întărire a celorlalți factori, comparativ cu setarea normală a **profilului** dumneavoastră). Automatizarea va dura conform intervalului de timp programat de dumneavoastră. O astfel de automatizare poate fi setată să fie activă doar în anumite zile ale săptămânii, la anumite ore și chiar în anumite locații.

 c) Dacă copilul dumneavoastră sare pe o trambulină fără să vă anunțe dinainte, **AAPS** permite suspendarea insulinei pentru o perioadă setată, direct din telefon.

 d) După reconectarea unei pompe cu tub care a fost deconectată pentru înot, **AAPS** va calcula insulina bazală pe care ați pierdut-o cât timp pompa a fost deconectată și o va administra cu grijă, în funcție de glicemia dumneavoastră actuală. Orice insulină care nu este necesară poate fi anulată simplu, prin „anularea” bazalei ratate.

 e) **AAPS** vă permite să setați profiluri diferite pentru situații diferite și să treceți ușor de la unul la altul. De exemplu, funcțiile care ajută algoritmul să scadă mai repede o glicemie mare (cum ar fi super-micro-bolusurile („**SMB**”) și mesele neanunțate („**UAM**”)) pot fi setate să funcționeze doar ziua, dacă vă îngrijorează hipoglicemiile din timpul nopții.

Acestea sunt doar exemple; gama completă de funcții oferă o flexibilitate uriașă pentru viața de zi cu zi, inclusiv pentru sport, boală, cicluri hormonale _etc_. În cele din urmă, utilizatorul decide cum folosește această flexibilitate și nu există o automatizare potrivită pentru toată lumea.

#### 4) Monitorizare la distanță
Există mai multe canale posibile de monitorizare (Sugarmate, Dexcom Follow, xDrip, Android Auto _etc._), utile pentru părinți/îngrijitori și pentru adulți în anumite situații (somn/condus) care au nevoie de alerte personalizabile. În unele aplicații (xDrip) puteți dezactiva complet și alarmele, ceea ce este foarte util dacă aveți un senzor nou care se „stabilizează” și cu care nu doriți încă să folosiți bucla.

#### 5) Control de la distanță
Un avantaj important al **AAPS** față de sistemele comerciale este că urmăritorii pot trimite o gamă largă de comenzi înapoi către sistemul **AAPS**, folosind comenzi text (SMS) autentificate sau o aplicație **AAPSClient** asociată. Această funcție este folosită intens de părinții copiilor cu diabet de tip 1 care folosesc **AAPS**.

Funcțiile de control de la distanță pot fi foarte utile: de exemplu, în locul de joacă, dacă vreți să faceți un pre-bolus pentru o gustare de pe propriul telefon, iar copilul dumneavoastră este ocupat cu jocul. Este posibil și să monitorizați sistemul de pe un ceas inteligent (_de ex._ Garmin) sau să trimiteți comenzi de bază de pe acesta (_de ex._ un ceas Wear OS, precum Samsung Galaxy Watch).

#### 6) Fără constrângeri comerciale, datorită interfețelor de aplicație deschise
Pe lângă abordarea open-source, care permite vizualizarea în orice moment a codului sursă al **AAPS**, principiul general de a oferi interfețe de programare deschise le dă și altor dezvoltatori ocazia să contribuie cu idei noi. **AAPS** este strâns integrat cu Nightscout. Aceasta accelerează dezvoltarea și le permite utilizatorilor să adauge funcții care fac viața cu diabet și mai comodă. Exemple bune de astfel de integrări sunt [Nightscout](https://nightscout.github.io/), [Nightscout Reporter](https://nightscout-reporter.zreptil.de/), xDrip, [M5 stack](https://github.com/mlukasek/M5_NightscoutMon/wiki) etc. Există un dialog continuu între dezvoltatorii open-source și cei care dezvoltă sisteme comerciale. Multe dintre inovațiile OS-AID sunt adoptate treptat de sistemele comerciale, unde evoluțiile sunt, de înțeles, mai lente, în parte pentru că interfețele dintre sistemele diferitelor companii (pompe, aplicații, senzori _etc_) trebuie negociate și licențiate cu atenție. Aceasta poate încetini și inovațiile comode pentru pacient (sau pentru un mic grup de pacienți cu o nevoie foarte specifică), dar care nu aduc un profit important.

#### 7) Interfață detaliată a aplicației
Cu **AAPS** este ușor să țineți evidența unor lucruri precum: nivelul de insulină din pompă, vechimea canulei, vechimea senzorului, vechimea bateriei pompei, insulina activă (IOB) _etc_. Multe acțiuni pot fi făcute prin aplicația **AAPS** (amorsarea pompei, deconectarea pompei _etc_.), în loc de pe pompa însăși, ceea ce înseamnă că pompa poate rămâne în buzunar sau la curea (sau ale persoanei de care aveți grijă).

#### 8) Accesibilitate și costuri accesibile
**AAPS** oferă persoanelor care în prezent nu își pot permite să se autofinanțeze sau nu au finanțare/asigurare acces la un sistem de buclă închisă hibridă care, conceptual, este cu ani înaintea sistemelor comerciale din punct de vedere al dezvoltării. În prezent aveți nevoie de un server de raportare (Nightscout sau Tidepool) pentru a configura **AAPS**, deși acesta nu este necesar pentru funcționarea zilnică a buclei **AAPS**. Multe persoane continuă să folosească Nightscout pentru colectarea datelor și pentru monitorizarea la distanță. Deși **AAPS** în sine este gratuit, configurarea Nightscout printr-una dintre diversele platforme poate implica o taxă (0 - 12 €), în funcție de nivelul de asistență dorit (consultați tabelul comparativ) și de dorința dumneavoastră de a continua sau nu să folosiți Nightscout după configurare. **AAPS** funcționează cu o gamă largă de [telefoane Android](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true) accesibile (începând de la aproximativ 150 €). Sunt disponibile versiuni diferite pentru anumite locații și limbi, iar AAPS poate fi folosit și de persoane [nevăzătoare](#accessibility-for-users-aaps-who-are-partially-or-completely-blind).

#### 9) Asistență
Niciun sistem automat de administrare a insulinei nu este perfect. Sistemele comerciale și cele open-source au multe defecțiuni comune, atât în comunicare, cât și prin defectări temporare ale echipamentului. Comunitatea utilizatorilor AAPS de pe Facebook, Discord și GitHub, care au conceput, dezvoltat și folosesc în prezent **AAPS** în toată lumea, oferă sprijin. Există și grupuri de asistență pe Facebook, precum și ajutor din partea clinicilor sau a companiilor comerciale pentru sistemele APS comerciale. Merită să vorbiți cu utilizatorii actuali sau foști ai acestor sisteme, pentru a afla care sunt defecțiunile frecvente, cât de bun este programul de instruire și ce nivel de asistență continuă este oferit.

#### 10) Predictibilitate, transparență și siguranță
**AAPS** este transparent, logic și predictibil, ceea ce poate face mai ușor de observat când o setare este greșită și de ajustat în consecință. Puteți vedea exact ce face sistemul și de ce o face și puteți stabili limitele lui de funcționare, ceea ce pune controlul (și responsabilitatea) în mâinile dumneavoastră. Aceasta le poate da utilizatorilor încredere și un somn mai liniștit.

#### 11) Acces la funcții avansate prin modurile de dezvoltare (dev), inclusiv bucla închisă completă
Această documentație **AAPS** se concentrează pe ramura principală **„master”** a **AAPS**. Cu toate acestea, cercetarea și dezvoltarea continuă tot timpul. Utilizatorii mai experimentați pot dori să exploreze funcțiile experimentale din ramura de **dezvoltare**. Inovațiile din dezvoltare se concentrează pe strategii pentru bucla închisă completă (fără a mai fi nevoie de bolus pentru mese _etc._) și, în general, pe încercarea de a face viața cu diabet de tip 1 cât mai comodă.

#### 12) Posibilitatea de a contribui personal la îmbunătățiri ulterioare
Diabetul de tip 1 poate fi foarte frustrant și izolant. Să aveți controlul asupra propriei tehnologii pentru diabet, cu posibilitatea de a „oferi mai departe” ajutor altora de îndată ce progresați, poate fi foarte satisfăcător. Vă puteți instrui singuri, puteți descoperi obstacolele, puteți căuta noutăți și chiar puteți contribui la dezvoltări noi și la documentație. În comunitate vor fi și alte persoane cu același scop, cu care puteți schimba idei și colabora. Aceasta este esența #WeAreNotWaiting.

## Cum se compară AAPS cu MDI și cu bucla deschisă?

Injecțiile zilnice multiple (MDI, (a) în **Figura 2** de mai jos) înseamnă de obicei o injecție de insulină cu acțiune lungă (_de ex._ Tresiba) o dată pe zi, plus injecții de insulină cu acțiune mai rapidă (_de ex._ Novorapid, Fiasp) la mese sau pentru corecții. Administrarea cu pompă fără buclă (b) înseamnă folosirea unei pompe pentru a administra bazala cu insulină cu acțiune rapidă la rate programate în prealabil, apoi bolusuri prin pompă la mese sau pentru corecții. Principiul unui sistem de buclă este că aplicația de buclă folosește datele de glucoză de la senzor pentru a comanda pompei să oprească administrarea insulinei când prezice că vă îndreptați spre o hipoglicemie și pentru a vă da insulină suplimentară când glicemia crește și se prevede că va ajunge prea sus (c). Deși această figură este simplificată excesiv față de viața reală, scopul ei este să arate diferențele esențiale dintre abordări. Se poate obține un control excepțional de bun al glicemiei cu oricare dintre aceste trei abordări.

![21-06-23 AAPS glicemie MDI etc](../images/basic-overview-mdi-open-and-closed-loop.png)


**Figura 2**. Prezentare generală a (a) MDI, (b) administrării cu pompă în buclă deschisă și (c) administrării cu pompă în buclă închisă hibridă.

## Cum se compară AAPS cu alte sisteme de buclă?

La 25 iunie 2023, existau patru sisteme majore open-source de buclă închisă: [OpenAPS](https://openaps.readthedocs.io/), **AAPS**, [Loop](https://loopkit.github.io/loopdocs/#what-is-loop) și [Trio](https://triodocs.org) (fostul FreeAPS X). Caracteristicile diferitelor sisteme sunt prezentate în tabelul de mai jos:


| Tip de dispozitiv | Nume                                                                        | [AAPS](https://wiki.aaps.app)              | [Buclă](https://loopkit.github.io/loopdocs/) | [Open APS](https://openaps.readthedocs.io/en/latest/) | [Trio](https://triodocs.org)               |
| ----------------- | --------------------------------------------------------------------------- | ------------------------------------------ | -------------------------------------------- | ----------------------------------------------------- | ------------------------------------------ |
| Telefon           | Android                                                                     | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| Telefon           | iPhone                                                                      | ![indisponibil](../images/unavailable.png) | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| Rig               | minicomputer (1)                                                            | ![indisponibil](../images/unavailable.png) | ![indisponibil](../images/unavailable.png)   | ![disponibil](../images/available.png)                | ![indisponibil](../images/unavailable.png) |
| PUMP              | [Dana I](../CompatiblePumps/DanaRS-Insulin-Pump.md)                         | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| PUMP              | [Dana RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)                        | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| PUMP              | [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)                          | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| PUMP              | [Omnipod (Dash)](../CompatiblePumps/OmnipodDASH.md)                         | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| PUMP              | [Omnipod (Eros)](../CompatiblePumps/OmnipodEros.md)                         | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| PUMP              | [Diaconn G8](../CompatiblePumps/DiaconnG8.md)                               | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| PUMP              | [EOPatch 2](../CompatiblePumps/EOPatch2.md)                                 | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| PUMP              | [Medtrum TouchCare Nano 200U](../CompatiblePumps/MedtrumNano.md)            | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| PUMP              | [Medtrum TouchCare 300U](../CompatiblePumps/MedtrumNano.md)                 | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| PUMP              | [Roche Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)                | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| PUMP              | [Roche Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)               | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| PUMP              | [Medtronic mai vechi](../CompatiblePumps/MedtronicPump.md)                  | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![disponibil](../images/available.png)                | ![disponibil](../images/available.png)     |
| PUMP              | [Equil 5.3](../CompatiblePumps/Equil5.3.md)                                 | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| PUMP              | [CareLevo](../CompatiblePumps/CareLevo.md)                                  | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| PUMP              | [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)                           | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| CGM               | [Dexcom G7/One+/Stelo](../CompatibleCgms/DexcomG7.md)                       | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| CGM               | [Dexcom One](../CompatibleCgms/DexcomG6.md)                                 | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| CGM               | [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                  | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![disponibil](../images/available.png)                | ![disponibil](../images/available.png)     |
| CGM               | [Libre 3/3+](../CompatibleCgms/Libre3.md)                                   | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| CGM               | [Libre 2/2+](../CompatibleCgms/Libre2.md)                                   | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| CGM               | [Libre 1](../CompatibleCgms/Libre1.md)                                      | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| CGM               | [Eversense](../CompatibleCgms/Eversense.md)                                 | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![indisponibil](../images/unavailable.png)            | ![disponibil](../images/available.png)     |
| CGM               | [MM640g/MM630g](../CompatibleCgms/MM640g.md)                                | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| CGM               | [PocTech](../CompatibleCgms/PocTech.md)                                     | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| CGM               | [Ottai](../CompatibleCgms/OttaiM8.md)                                       | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| CGM               | [Syai Tag](../CompatibleCgms/SyaiTagX1.md)                                  | ![disponibil](../images/available.png)     | ![indisponibil](../images/unavailable.png)   | ![indisponibil](../images/unavailable.png)            | ![indisponibil](../images/unavailable.png) |
| CGM               | [Nightscout ca sursă de glicemie](../CompatibleCgms/CgmNightscoutUpload.md) | ![disponibil](../images/available.png)     | ![disponibil](../images/available.png)       | ![disponibil](../images/available.png)                | ![disponibil](../images/available.png)     |

_Note la tabel:_
1. Un **rig** este un computer mic pe care îl purtați la dumneavoastră, fără monitor. Un tip de dispozitiv acceptat este Intel Edison + Explorer Board, iar celălalt este Raspberry Pi + Explorer HAT sau Adafruit RFM69HCW Bonnet. Primele sisteme APS s-au bazat pe această configurație, deoarece telefoanele mobile nu erau capabile să ruleze algoritmii necesari. Folosirea acestor sisteme a scăzut, deoarece configurarea pe telefoanele mobile a devenit mai ușoară, iar telefoanele au deja un ecran. De asemenea, Intel a oprit vânzarea Intel Edison. Excelenții algoritmi OpenAPS **oref0** și **oref1** sunt acum încorporați în AAPS și în Trio.


O declarație de consens internațională, evaluată de experți, cu îndrumări practice privind bucla open-source, a fost scrisă de și pentru profesioniștii din domeniul sănătății și publicată într-o revistă medicală de prim rang în 2022: [_Lancet Diabetes Endocrinol_, 2022; 10: 58–74](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8720075/)(_1_). Merită citit (inclusiv de clinica dumneavoastră de diabet) și rezumă principalele diferențe tehnice dintre diferitele sisteme open-source de buclă închisă hibridă.

Este greu să vă faceți o idee despre un sistem fără să îl folosiți sau fără să discutați cu alte persoane care îl folosesc, așa că nu ezitați să le contactați pe Facebook/Discord și să le întrebați. Majoritatea persoanelor consideră că **AAPS** este incredibil de sofisticat în comparație cu alte sisteme de buclă închisă hibridă (în special cu cele comerciale), cu un număr mare de setări și funcții potențial personalizabile, discutate mai sus. Unele persoane pot găsi acest lucru puțin copleșitor la început, dar nu este nevoie să vă grăbiți să investigați toate posibilitățile deodată. Puteți avansa cât de lent sau cât de repede doriți și aveți ajutor la fiecare pas.


## Folosește AAPS inteligență artificială sau vreun algoritm de învățare?

Versiunea curentă a **AAPS** (4.0) nu are algoritmi de învățare automată, modele de răspuns la insulină cu mai mulți parametri și nici inteligență artificială. Astfel, sistemul este deschis și transparent în modul de funcționare și poate fi înțeles nu doar de experți, ci și de medici și de pacienți. Aceasta înseamnă și că, dacă aveți un program foarte variabil (de exemplu, treceți de la o săptămână stresantă la serviciu la o vacanță relaxantă) și probabil veți avea nevoie de o cantitate semnificativ diferită de insulină, puteți trece imediat **AAPS** la un profil personalizat mai slab/mai puternic. Un „sistem cu învățare” face acest reglaj automat în locul dumneavoastră, dar probabil că îi ia mai mult timp să ajusteze administrarea insulinei.

(which-system-is-right-for-me-or-my-dependent)=
## Care sistem este potrivit pentru mine sau pentru persoana de care am grijă?

În practică, alegerea sistemului este adesea limitată de pompa pe care o aveți deja sau pe care o puteți obține de la furnizorul dumneavoastră medical, precum și de alegerea telefonului (Apple sau Android). Dacă nu aveți încă o pompă, aveți cea mai largă alegere de sisteme. Tehnologia evoluează continuu, unele pompe sunt retrase de pe piață, iar pompe și senzori noi sunt lansați. Majoritatea sistemelor open-source funcționează cu senzorii principali (Libre și Dexcom) sau sunt adaptate rapid pentru senzori noi, la aproximativ un an după lansarea lor (cu o mică întârziere pentru testele de siguranță și stabilitate).

Majoritatea utilizatorilor **AAPS** raportează mai mult timp în interval, scăderea HbA1c și o calitate a vieții mai bună datorită unui sistem care poate ajusta automat ratele bazale în timpul nopții, în somn, iar acest lucru este valabil pentru majoritatea sistemelor de buclă închisă hibridă. Unele persoane preferă un sistem foarte simplu, care nu este prea personalizabil (ceea ce înseamnă că ați putea prefera un sistem comercial), iar altele găsesc această lipsă de control foarte frustrantă (ați putea prefera un sistem open-source). Dacă dumneavoastră (sau persoana de care aveți grijă) ați fost diagnosticat recent, un traseu obișnuit este să vă obișnuiți mai întâi cu MDI plus un senzor de glucoză, apoi să treceți la o pompă care are potențialul de a lucra în buclă, apoi la **AAPS**, dar unele persoane (în special copiii mici) pot trece direct la o pompă.

Este important de reținut că utilizatorul **AAPS** trebuie să fie proactiv în depanarea și remedierea problemelor, cu ajutorul comunității. Aceasta este o mentalitate foarte diferită de cea necesară atunci când folosiți un sistem comercial. Cu **AAPS**, utilizatorul are mai mult control, dar și responsabilitate, și trebuie să se simtă confortabil cu aceasta.

## Este sigur să folosiți sisteme open-source precum AAPS?

### Siguranța sistemului AAPS
O întrebare mai exactă este probabil „este sigur **în comparație** cu sistemul meu actual de administrare a insulinei?”, deoarece nicio metodă de administrare a insulinei nu este lipsită de riscuri. **AAPS** are multe mecanisme de verificare și echilibrare. O [lucrare](https://www.liebertpub.com/doi/epub/10.1089/dia.2019.0375) recentă a analizat folosirea **AAPS** într-o configurație simulată pe computer, ceea ce a fost o modalitate eficientă de a testa obiectiv cât de sigur și eficient este sistemul. Mai general, multe mii de persoane din întreaga lume folosesc sisteme open-source de administrare automată a insulinei, iar adoptarea continuă să crească la nivel global.

Orice dispozitiv care folosește comunicații radio poate fi piratat, iar acest lucru este valabil și pentru o pompă de insulină fără buclă. În prezent, nu cunoaștem pe nimeni care să încerce să facă rău altor persoane prin piratarea echipamentelor lor medicale pentru diabet. Cu toate acestea, există mai multe modalități de a vă proteja împotriva unor astfel de riscuri:

1.  În setările pompei, limitați atât bolusul maxim permis, cât și bazala temporară maximă la valori pe care le considerați cele mai sigure. Acestea sunt limite stricte despre care credem că niciun pirat rău intenționat nu le poate ocoli.

2.  Activați alarmele CGM atât pentru valori mari, cât și pentru valori mici.

3.  Monitorizați online administrarea insulinei. Utilizatorii Nightscout pot seta alarme suplimentare pentru o gamă largă de situații, inclusiv situații mult mai probabile decât un atac rău intenționat. Pe lângă valorile mari și mici, Nightscout poate afișa date de diagnosticare utile pentru a verifica dacă pompa funcționează conform dorinței, inclusiv IOB curentă, istoricul bazalelor temporare ale pompei și istoricul bolusurilor pompei. Poate fi configurat și să avertizeze proactiv utilizatorii despre situații nedorite, cum ar fi glicemii mari sau mici prevăzute, nivel scăzut de insulină în rezervor și baterie scăzută a pompei.

Dacă s-ar face un atac rău intenționat asupra pompei dumneavoastră de insulină, aceste strategii ar reduce semnificativ riscul. Fiecare potențial utilizator **AAPS** trebuie să cântărească riscurile asociate cu folosirea **AAPS** față de riscurile folosirii unui alt sistem.

#### Considerații de siguranță privind îmbunătățirea prea rapidă a controlului glicemiei

O scădere rapidă a HbA1c și un control mai bun al glicemiei sună atrăgător. Totuși, scăderea _prea rapidă_ a glicemiei medii prin pornirea oricărui sistem de buclă închisă poate provoca leziuni permanente, inclusiv la ochi, și neuropatie dureroasă care nu dispare niciodată. Aceste leziuni pot fi evitate pur și simplu prin scăderea mai lentă a valorilor. Dacă aveți în prezent HbA1c crescută și treceți la AAPS (sau la orice alt sistem de buclă închisă), discutați acest risc potențial cu echipa dumneavoastră medicală înainte de a începe și stabiliți împreună un calendar. Informații mai generale despre cum să vă reduceți glicemia în siguranță, inclusiv linkuri către literatura medicală, găsiți în secțiunea despre siguranță [aici](#preparing-safety-first).

#### Siguranță medicală privind dispozitivele, consumabilele și alte medicamente

Folosiți o pompă de insulină și un CGM testate, complet funcționale și aprobate FDA sau CE pentru o buclă de pancreas artificial. Modificările hardware sau software ale acestor componente pot cauza dozări neașteptate de insulină, ce provoacă riscuri semnificative pentru utilizator. Dacă găsiți sau vi se oferă pompe de insulină sau receptoare CGM defecte, modificate sau făcute în casă, nu le folosiți pentru a crea un sistem AAPS.

Folosiți consumabile originale, precum dispozitivele de inserare, canulele și recipientele de insulină aprobate de producătorul pompei și al CGM. Utilizarea unor materiale netestate sau modificate poate cauza inexactitate CGM și erori de dozare a insulinei. Insulina este foarte periculoasă când este dozată greșit - vă rugăm să nu vă jucați cu viața dumneavoastră modificând consumabilele.

Nu luați inhibitori SGLT-2 (gliflozine) când folosiți **AAPS**, deoarece scad glicemia în mod imprevizibil. Combinarea acestui efect cu un sistem care reduce ratele bazale pentru a crește glicemia este periculoasă; mai multe detalii despre aceasta găsiți în [secțiunea principală despre siguranță](#preparing-safety-first).

(introduction-how-can-i-approach-discussing-aaps-with-my-clinical-team)=
## Cum pot discuta despre AAPS cu echipa mea medicală?

Utilizatorii sunt încurajați să discute cu medicii lor despre intenția de a folosi **AAPS**. Vă rugăm să nu vă temeți să purtați o discuție sinceră cu echipa dumneavoastră de diabet dacă intenționați să folosiți **AAPS** (sau orice altă buclă OS-AID, de altfel). Transparența și încrederea dintre pacient și medic sunt esențiale.

### Abordare sugerată:
Începeți o discuție cu medicul dumneavoastră pentru a afla cât de bine cunoaște și ce atitudine are față de tehnologia pentru diabet, precum CGM, pompele, buclele hibride și buclele comerciale. Medicul sau endocrinologul dumneavoastră ar trebui să cunoască tehnologia de bază și să fie dispus să discute cu dumneavoastră despre progresele recente ale produselor comerciale cu buclă disponibile în regiunea sa.

#### Precedent local

Aflați părerea medicilor/endocrinologilor dumneavoastră despre bucla OS-AID _față de_ bucla comercială și evaluați cât de bine cunosc acest domeniu. Cunosc **AAPS** și pot împărtăși cu dumneavoastră vreo experiență utilă de lucru cu pacienți care folosesc bucla OS-AID?

Întrebați dacă echipa dumneavoastră are pacienți în grijă care folosesc deja bucla OS-AID. Din cauza confidențialității pacienților, medicii nu vă pot transmite datele altor pacienți fără consimțământul acestora. Totuși, dacă doriți, puteți să le cereți **să** transmită **datele dumneavoastră** de contact unui pacient care folosește bucla OS-AID, dacă medicul consideră că v-ați „înțelege bine” cu el, sugerând că ați fi bucuros ca pacientul să vă contacteze pentru a discuta despre bucla OS-AID. Medicii nu sunt obligați să facă acest lucru, dar unii o fac bucuros, deoarece înțeleg importanța sprijinului între colegi în managementul diabetului de tip 1. Ar putea fi util să cunoașteți și persoane prietenoase din zona dumneavoastră care folosesc bucla OS-AID. Aceasta depinde, desigur, de dumneavoastră și nu este absolut necesară.

#### Precedent național și internațional

Dacă simțiți că echipa dumneavoastră nu vă sprijină să folosiți bucla cu **AAPS**, următoarele argumente vă pot ajuta:

a) Sistemul **AAPS** a fost conceput DE pacienți și de îngrijitorii lor. A fost conceput în primul rând pentru siguranță, dar și pe baza unei experiențe aprofundate a pacienților. Există multe mii de utilizatori **AAPS** în toată lumea. Este deci probabil că și printre pacienții clinicii dumneavoastră sunt alți pacienți care folosesc bucla OS-AID (indiferent dacă medicii știu sau nu).

b) Ghidul recent publicat și evaluat de experți în revista medicală de prim rang [The Lancet](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8720075/pdf/nihms-1765784.pdf)(_1_) a confirmat că buclele OS-AID sunt **sigure** și **eficiente în îmbunătățirea controlului diabetului**, inclusiv a timpului în interval. Există articole regulate în reviste de top precum [Nature](https://doi.org/10.1038/d41586-023-02648-9)(_3_), care evidențiază progresele comunității buclei OS-AID.

c) Începerea cu **AAPS** înseamnă o trecere _treptată_ de la administrarea cu pompă în buclă „deschisă”, prin suspendarea la glicemie mică, până la bucla „închisă” hibridă, prin îndeplinirea mai multor obiective. Există, prin urmare, un program structurat, care cere utilizatorului să demonstreze un anumit nivel de competență la fiecare etapă și să își ajusteze fin setările de bază (bazală, ISF și ICR) înainte de a putea închide bucla.

d) Asistență tehnică vă este oferită de comunitatea OS-AID prin GitHub, Discord și grupurile închise de Facebook.

e) Veți putea oferi **informații despre CGM și despre administrarea insulinei în buclă/cu pompa** sub formă de rapoarte combinate la întâlnirile de la clinică (prin Nightscout sau Tidepool), tipărite sau pe ecran (dacă aduceți un laptop/o tabletă). Reunirea datelor CGM și a celor despre insulină va permite folosirea mai eficientă a timpului medicului pentru a vă analiza rapoartele și îl va ajuta în discuțiile despre evaluarea progresului dumneavoastră.

f) Dacă echipa dumneavoastră continuă să se opună cu fermitate, dați medicului dumneavoastră copii tipărite ale articolelor de referință legate în acest text și oferiți-i linkul către secțiunea **AAPS** pentru medici: [Pentru medici – o introducere generală și un ghid despre **AAPS**](../UsefulLinks/ClinicianGuideToAaps.md)

#### Sprijinul pentru bucla OS-AID din partea altor medici

Articolul publicat în [Lancet Diabetes Endocrinology](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8720075/)(_1_) (coordonat de King’s și Guy’s and St Thomas’ NHS Foundation Trust, și coordonat de Dr Sufyan Hussain, medic diabetolog consultant și lector onorific senior la King’s din Londra) oferă:

a) **Asigurarea** profesioniștilor că sistemele de pancreas artificial OS-AID/open-source sunt o opțiune de „tratament sigur și eficient” pentru diabetul de tip 1 și oferirea de îndrumări privind recomandările, discuțiile, sprijinul și documentarea;

b) **Recunoașterea** faptului că sistemele open-source de administrare automată a insulinei („AID”) pot crește timpul în interval (TIR), reducând în același timp variabilitatea glicemiei și numărul episoadelor de hipoglicemie și hiperglicemie, la diferite grupe de vârstă, genuri și comunități;

c) **Recomandarea** ca personalul medical să **sprijine** pacienții cu diabet de tip 1 sau îngrijitorii lor care aleg să își gestioneze diabetul cu un sistem AID open-source;

d) Recomandarea ca personalul medical să încerce să afle despre toate opțiunile de tratament care ar putea fi benefice pentru pacienți, inclusiv sistemele AID open-source disponibile.  Dacă profesioniștii din sănătate nu au resurse pentru a se instrui singuri sau au rezerve legale sau de reglementare, ar trebui să ia în considerare **cooperarea sau colaborarea cu alți profesioniști din sănătate** care le au;

e) Accentul pus pe faptul că toți utilizatorii de CGM ar trebui să aibă acces în timp real și deschis la **propriile date de sănătate** în orice moment

f) Accentul pus pe faptul că aceste sisteme open-source nu au trecut prin aceleași evaluări de reglementare ca tehnologiile medicale disponibile comercial și nu există asistență tehnică comercială. Cu toate acestea, **este disponibil un sprijin extins din partea comunității**; și

g) O recomandare ca **reglementările și cadrele legale** să fie actualizate pentru a asigura claritate în ceea ce privește permiterea unui tratament etic și eficient cu astfel de sisteme open-source.

Un alt articol din [Medical Law International, 2021](http://pure-oai.bham.ac.uk/ws/files/120241375/0968533221997510.pdf)(_4_) subliniază de asemenea că „ghidul privind consimțământul” al Consiliului Medical General din Marea Britanie pune un accent puternic pe luarea deciziilor în comun de către medici și pacienți. Medicul trebuie să explice posibilele beneficii, riscuri, poveri și efecte secundare ale unui APS OS-AID și poate recomanda o anumită opțiune fără a face presiuni asupra pacientului.

În cele din urmă, pacientul este cel care trebuie să cântărească acești factori, împreună cu eventualele aspecte nemedicale relevante pentru el, și să decidă ce opțiune de tratament acceptă, dacă o acceptă pe vreuna.

Dacă un medic descoperă la clinică faptul că pacientul său folosește un sistem de buclă OS-AID, nu este scutit de obligația de a monitoriza pacientul doar pentru că nu a prescris respectiva tehnologie; medicii trebuie să continue să monitorizeze pacienții.

Medicilor (cel puțin în Marea Britanie) nu li se interzice să prescrie medicamente neautorizate și pot folosi discreția lor clinică. Prin urmare, ei ar trebui să își folosească judecata clinică pentru a decide dacă un APS OS-AID este potrivit pentru un anumit pacient și să discute cu pacientul ce consideră a fi avantajele și dezavantajele.

#### Articolele menționate mai sus, precum și alte linkuri utile și declarații de poziție, sunt enumerate mai jos:

1. Open-source automated insulin delivery: international consensus statement and practical guidance for health-care professionals [_Lancet Diabetes Endocrinol_, (2022) _10_, 58–74](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8720075/)
2. [In Silico Trials of an Open-Source Android-Based Artificial Pancreas: A New Paradigm to Test Safety and Efficacy of Do-It-Yourself Systems, 2020](https://www.liebertpub.com/doi/epub/10.1089/dia.2019.0375)
3. Un 'pancreas bionic' schimbă îngrijirea pentru diabet — ce urmează? [_Nature_ (2023), _620_, 940-941](https://doi.org/10.1038/d41586-023-02648-9)
4. Prescrierea dispozitivelor medicale neaprobate? The case of DIY artificial pancreas systems [_Medical law international_, (2021), _21_, 42-68](http://pure-oai.bham.ac.uk/ws/files/120241375/0968533221997510.pdf)
5. [Berlin Institute of Health position statement, 2022](https://www.bihealth.org/en/notices/do-it-yourself-solutions-for-people-with-diabetes-are-safe-and-recommended)
6. Do-It-Yourself Automated Insulin Delivery: A Health-care Practitioner User’s Guide (poziția și ghidul Diabetes Canada) [_Canadian Journal of Diabetes_ (2023), _47_, E8, 389-397](https://www.canadianjournalofdiabetes.com/article/S1499-2671(23)00138-7/fulltext)
7.  Țările de Jos (EN/NL) - pentru medici - [how to help people on open source automated insulin delivery systems](https://www.diabetotech.com/blog/how-to-help-people-on-open-source-automated-insulin-delivery-systems)
8. First Use of Open-Source Automated Insulin Delivery AndroidAPS in Full Closed-Loop Scenario: Pancreas4ALL Randomized Pilot Study [_Diabetes Technol. Ther._, 25, _5_, 2023](https://www.liebertpub.com/doi/pdf/10.1089/dia.2022.0562?casa_token=D13eFx5vCwwAAAAA:MYvO8hChbViXVJFgov1T11RXBPx2N_wOMThLHwl3TVUxbCuANegPrIFRC5R5VXx_S71FoQYW-qg)
9. Pre-school and school-aged children benefit from the switch from a sensor-augmented pump to an AndroidAPS hybrid closed loop: A retrospective analysis [_Pediatr. Diabetes_ 2021, _22_, 594-604. 2021](https://onlinelibrary.wiley.com/doi/epdf/10.1111/pedi.13190)
10. Outcomes of the OPEN project, an EU-funded project into the Outcomes of Patient’s Evidence with Novel, Do-it-Yourself Artificial Pancreas Technology (https://www.open-diabetes.eu/publications)



## De ce nu pot pur și simplu să descarc AAPS și să îl folosesc imediat?

Aplicația **AAPS** nu este disponibilă în Google Play - din motive legale, trebuie să o construiți singur din codul sursă. **AAPS** nu are licență, ceea ce înseamnă că nu este aprobat de nicio autoritate de reglementare din nicio țară. Folosirea **AAPS** este considerată un experiment medical efectuat asupra dumneavoastră înșivă și se face pe propriul risc al utilizatorului.

Configurarea sistemului necesită răbdare, determinare și dobândirea treptată a cunoștințelor tehnice. Toate informațiile și tot sprijinul se găsesc în aceste documente, în altă parte pe internet sau la persoane care au făcut deja acest lucru. Multe mii de persoane au construit cu succes și folosesc în prezent **AAPS** în toată lumea.

Dezvoltatorii **AAPS** iau siguranța extrem de în serios și doresc ca și alte persoane să aibă o experiență bună cu **AAPS**. De aceea este esențial ca fiecare utilizator (sau îngrijitor, dacă utilizatorul este un copil) să:

- construiască singur sistemul AAPS și să parcurgă **obiectivele**, astfel încât să aibă setări personalizate rezonabil de bune și să înțeleagă elementele de bază ale funcționării **AAPS** până când „închide bucla”;

- facă copii de siguranță ale sistemului prin exportarea și salvarea fișierelor importante (precum keystore și fișierul .json cu setările) într-un loc sigur, pentru a vă putea reconfigura rapid, dacă este nevoie;

- treacă la versiuni master mai noi atunci când acestea devin disponibile; și

- să mențină și monitorizeze sistemul pentru a se asigura că funcționează corect.

## Care este conectivitatea sistemului AAPS?

**Figura 3 (mai jos)** arată un exemplu de sistem **AAPS** pentru un utilizator care nu are nevoie ca urmăritori să interacționeze cu sistemul. Pot fi integrate și alte programe și platforme open-source care nu sunt afișate.

![21-06-23 AAPS conectivitate fără urmăritori](../images/AAPS-connectivity-no-followers.png)


**Figura 4 (mai jos)** arată potențialul complet al sistemului **AAPS** pentru un utilizator care are urmăritori și trebuie să monitorizeze și să ajusteze sistemul de la distanță (de exemplu, un copil cu diabet de tip 1). Pot fi integrate și alte programe și platforme open-source care nu sunt afișate.

![21-06-23 AAPS prezentare generală cu urmăritori](../images/AAPS-overview-with-followers.png)

## Cum este dezvoltat și îmbunătățit continuu AAPS?

Majoritatea utilizatorilor **AAPS** folosesc versiunea **master**, testată complet, a AAPS, care a fost verificată pentru erori și probleme înainte de a fi lansată pentru comunitate. În culise, dezvoltatorii încearcă îmbunătățiri noi și le testează în versiuni „pentru dezvoltatori” (**dev**) ale **AAPS**, împreună cu o comunitate de utilizatori care acceptă să facă actualizări pentru remedierea erorilor într-un timp scurt. Dacă îmbunătățirile funcționează bine, ele sunt apoi lansate ca versiune master nouă a **AAPS**. Orice lansare master nouă este anunțată în grupul de Facebook, astfel încât utilizatorii obișnuiți **AAPS** să poată citi despre ea și să treacă la noua versiune master.

Unii utilizatori **AAPS** experimentați și încrezători fac experimente cu tehnologii emergente și cu versiuni dev ale aplicației **AAPS**, despre care poate fi interesant de citit pentru utilizatorii mai puțin aventuroși, fără să fie nevoiți să le facă ei înșiși! Oamenii au tendința de a împărtăși aceste experimente și în grupul de Facebook.

Puteți citi mai multe despre unele dintre aceste experimente și discuții despre tehnologiile emergente aici:

Tim Street [https://www.diabettech.com/](https://www.diabettech.com/)

David Burren [https://bionicwookie.com/](https://bionicwookie.com/)

## Cine poate beneficia de AAPS?

| Tip de utilizator                                             |
| ------------------------------------------------------------- |
| ✔️ persoană cu diabet de tip 1                                |
| ✔️ îngrijitor sau părinte al unei persoane cu diabet de tip 1 |
| ✔️ utilizatori nevăzători cu diabet de tip 1                  |
| ✔️ *medici și personal medical                                |

Tabelul de mai sus presupune că utilizatorul are acces atât la un sistem de monitorizare continuă a glucozei (CGM), cât și la o pompă de insulină.

*Toate datele din **AAPS** pot fi puse la dispoziția personalului medical prin platforme de partajare a datelor, inclusiv Nightscout, care oferă înregistrare și monitorizare în timp real a datelor CGM, a administrării insulinei, a carbohidraților introduși, a predicțiilor și a setărilor. Înregistrările Nightscout includ rapoarte zilnice și săptămânale, care pot ajuta discuțiile personalului medical cu pacienții cu diabet de tip 1, oferind date mai exacte despre controlul glicemiei și despre eventuale aspecte comportamentale.

(accessibility-for-users-aaps-who-are-partially-or-completely-blind)=

### Accesibilitate pentru utilizatorii AAPS nevăzători sau cu deficiențe grave de vedere

#### Utilizarea zilnică a AAPS:
AAPS poate fi folosit de persoane nevăzătoare. Pe dispozitivele Android, sistemul de operare are un program numit TalkBack. Acesta permite orientarea pe ecran prin ieșire vocală, ca parte a sistemului de operare. Folosind TalkBack, puteți utiliza atât telefonul, cât și AAPS fără a fi nevoie să vedeți.

#### Construirea aplicației AAPS:
Ca utilizator, veți construi aplicația AAPS în Android Studio. Mulți oameni folosesc Microsoft Windows în acest scop, unde există un cititor de ecran similar cu TalkBack. Deoarece Android Studio este o aplicație Java, componenta „Java Access Bridge” trebuie activată în Panoul de control (Control Panel). În caz contrar, cititorul de ecran al PC-ului nu va citi nimic în Android Studio.

Modul de activare depinde de sistemul de operare; mai jos sunt descrise două metode:

1) În meniul Start din Windows, introduceți „Control Panel” în câmpul de căutare și deschideți cu Enter. Se deschide: „All Control Panel Items”.

Deschideți „Ease of Access Centre” (Centrul de accesibilitate).

Apoi deschideți „Use computer without a display” cu Enter.

Sub **Hear text read aloud**, selectați **turn on narrator** și **turn on audio display**, apoi faceți clic pe **apply**.

sau:

2) Apăsați tasta Windows și introduceți „Control Panel” în câmpul de căutare, apoi deschideți cu Enter. Se deschide: „All Control Panel Items”.

Apăsați litera E pentru a ajunge la „Ease of Access Centre” (Centrul de accesibilitate) și deschideți cu Enter.

Apoi deschideți „Use computer without a display” cu Enter.

Acolo, în partea de jos, veți găsi caseta „Enable Java Access Bridge”; bifați-o.

Gata, închideți doar fereastra! Cititorul de ecran ar trebui să funcționeze acum.



Doriți să aflați cum să începeți configurarea AAPS? Consultați secțiunea [pregătire](../Getting-Started/PreparingForAaps.md).
