(Insulin-Concentration)=
# Concentrația insulinei

```{warning}
Toate pompele comerciale sunt concepute pentru a fi folosite **EXCLUSIV** cu insulină U100. Folosirea unei alte concentrații de insulină într-o pompă poate fi periculoasă. Deși tot mai mulți utilizatori folosesc AAPS cu alte concentrații, conversia trebuie întotdeauna gestionată și duce adesea la erori (chiar și în cazul utilizatorilor foarte experimentați!).
```

## Recapitularea noțiunilor de bază despre insulină

Acest capitol prezintă conceptele esențiale privind măsurarea și administrarea insulinei.

### Unitatea de insulină: o măsură a acțiunii

Insulina se măsoară în **unități internaționale (UI)**, care exprimă activitatea sa biologică (capacitatea de a scădea glicemia), nu doar masa sa fizică.

- **Definiție:** 1 UI corespunde activității unei cantități precise de insulină, standardizată la **aproximativ 0,04167 mg**.
- **Aspect esențial:** o „unitate” înseamnă același efect biologic pentru toate tipurile de insulină, ceea ce asigură o dozare consecventă.

### Concentrațiile insulinei

Insulina există în concentrații diferite, definite prin numărul de unități pe mililitru (ml).

- **U100:** standardul global, care conține **100 UI/ml**.
- **U200-U500:** insuline mai concentrate (de exemplu, U200 are 200 UI/ml), pentru volume mai mici de injectare.
- **U40/U50:** concentrații istorice, mai puțin frecvente (40 UI/ml și 50 UI/ml). **U40 necesită seringi special concepute pentru U40.**
- **Diluare manuală:** o practică medicală prin care se obține insulină foarte diluată (de exemplu, U50, U10), pentru cazuri rare, precum folosirea la nou-născuți sau sensibilitate extremă. Aceasta necesită o preparare riguroasă, făcută în farmacie.

```{admonition} Critical Warning
:class: danger
Folosirea unei concentrații cu un dispozitiv necorespunzător este extrem de periculoasă și poate provoca o supradoză sau o subdoză gravă. **Verificați de trei ori că concentrația insulinei corespunde specificațiilor seringii, stiloului sau pompei.**
```

## Când se folosește o concentrație nestandard?

Deși pompele de insulină sunt concepute pentru insulina U100, anumite situații medicale speciale necesită concentrații nestandard. Aceste situații necesită prudență extremă și o gestionare riguroasă.

### Cazul de utilizare 1: insulină diluată pentru doze foarte mici

- **Situație:** gestionarea diabetului de tip 1 la sugari și copii foarte mici.
- **Problemă:** necesarul lor de insulină este atât de mic încât doza minimă pe care o poate administra pompa (de exemplu, 0,05 U) poate fi încă prea mare, ceea ce face dificil un control glicemic precis și crește riscul de hipoglicemie.
- **Soluție:** folosirea insulinei foarte diluate (de exemplu, U10, adică 10 UI/ml).
- **Efect:** crește volumul de lichid administrat pentru fiecare unitate de insulină. Prin faptul că „pachetele” de insulină au un volum mai mare, dar o concentrație mai mică, se pot face ajustări mult mai fine și se obține o precizie mai mare a dozării, cu setările existente ale pompei.

```{admonition} Critical Safety Note on Dilution
:class: danger
Diluarea insulinei este o procedură cu risc ridicat, care nu trebuie încercată niciodată acasă fără instruire specifică și supraveghere medicală. Aceasta trebuie efectuată de un cadru medical sau de un aparținător instruit, folosind un diluant steril conceput special pentru tipul respectiv de insulină. **Nu folosiți niciodată apă de la robinet, ser fiziologic sau alt lichid**, deoarece acestea pot dezactiva insulina, îi pot modifica acțiunea și pot introduce contaminanți periculoși.
```

### Cazul de utilizare 2: insulină concentrată pentru necesar mare de insulină sau rezistență importantă la insulină

- **Situație:** gestionarea adulților sau adolescenților cu rezistență importantă la insulină sau a persoanelor care simt durere locală din cauza aditivilor din insulina standard.
- **Problemă:**
  1. **Necesar mare:** un necesar zilnic foarte mare de insulină poate depăși limitele maxime de bolus sau de administrare zilnică ale pompei.
  1. **Durere:** conservanții din insulină pot provoca înțepături sau iritații în timpul infuziei.
- **Soluție:** folosirea unei insuline mai concentrate, de exemplu U200 (200 UI/ml).
- **Efect:** doza necesară de insulină este administrată într-un volum la jumătate. Pentru utilizator, setările interne ale pompei trebuie ajustate (de exemplu, ratele bazale și bolusurile se înjumătățesc), pentru a ține cont de concentrația dublată și a se asigura că se administrează numărul corect de unități. Astfel scade și volumul de lichid potențial iritant administrat subcutanat.

## Cum se gestionează concentrația insulinei cu AAPS (AAPS 3 și versiunile anterioare)?

Folosirea insulinei non-U100 într-o buclă AAPS necesită o configurare riguroasă, pentru ca socotelile software-ului să corespundă insulinei administrate efectiv. O metodă frecventă este „Folosirea unui profil modificat”.

### Folosirea unui profil modificat

Această metodă constă în a „păcăli” AAPS să creadă că necesarul de insulină al pacientului este mai mic decât în realitate, pentru a compensa faptul că pompa administrează o insulină mai concentrată decât cea pentru care este concepută. Cazul de utilizare de mai jos se referă la concentrația U200 pusă într-o pompă concepută pentru U100.

- **Problema de bază:** o pompă concepută pentru U100 este calibrată să administreze **10 µL** pentru **1 unitate**. Dacă o umpleți cu U200 (1 unitate de U200 corespunde la **5 µL** de insulină), când selectați **1 unitate** pe pompă, aceasta administrează **10 µL** de insulină, dar acest volum conține acum **2 unități de insulină U200**. Aceasta duce la o supradoză de 100%.
- **Soluția „Schimbare de profil 50%”:** Pentru a corecta acest lucru, întregul profil de terapie al pacientului este scalat să fie „de două ori mai slab” în AAPS.
  1. Utilizatorul creează un profil nou pe baza profilului său standard U100, folosind funcția „Schimbare de profil **50%**”.
  1. Se creează astfel un profil nou în care:
     - **Ratele bazale** sunt înjumătățite.
     - **Raportul insulină-carbohidrați (IC)** este dublat (de exemplu, 1:10 g devine 1:20 g).
     - **Factorul de sensibilitate la insulină (ISF)** este dublat (de exemplu, dacă 1 unitate scade glicemia cu 50 mg/dL (2,8 mmol/L), devine 1 unitate scade glicemia cu 100 mg/dL (5,6 mmol/L)).
- **Rezultatul corectat:** AAPS crede acum că pacientul are nevoie doar de jumătate din insulină. Când calculează și comandă un bolus de **1 unitate**, pompa (concepută pentru U100, dar umplută cu U200) administrează cei **10 µL**, care conțin **2 unități reale de insulină U200**. Deoarece AAPS a calculat această doză pe baza unui profil „cu jumătate de putere”, această administrare de **2 unități reale** este doza corectă, dorită. Calculele „cu jumătate de putere” ale buclei se potrivesc cu administrarea „cu dublă putere” a pompei.

```{admonition} Critical Risks and Common Errors
:class: caution

Această metodă introduce riscuri importante, deoarece creează o nepotrivire permanentă între datele din aplicație și realitatea fizică.

**Eroarea principală: nepotrivirea „bolusului extern”**

Cea mai frecventă greșeală apare când insulina este administrată și înregistrată **în afara** sistemului AAPS-pompă.

- **Situația:** AAPS, folosind profilul modificat, calculează un bolus de **5 unități** pentru o masă. Utilizatorul îl injectează cu un stilou U200.
- **Dubla eroare:**
  1. **Alegerea greșită a dozei:** utilizatorul se gândește „AAPS calculează 5 unități” și, din cauza stiloului U200, se așteaptă să administreze **5 unități reale de U200**, fără nicio conversie. Totuși, deoarece profilul este înjumătățit, organismul are de fapt nevoie de **10 unități reale**. Aceasta este o **subdoză de 50%**, care poate duce la hiperglicemie.
  1. **Calcul greșit al insulinei active (IOB) (IOB supraestimat):** când utilizatorul înregistrează acest bolus extern în AAPS, introduce **5 unități**. Aceasta este incorect. Deoarece profilul AAPS este pentru U200, **1 unitate în AAPS echivalează cu 2 unități reale**. Prin urmare, cele 5 unități reale administrate cu stiloul trebuie înregistrate ca **2,5 unități** în aplicație. Prin înregistrarea a 5 unități, utilizatorul supraestimează IOB cu 100%. AAPS crede acum că există 5 „unități concentrate” active (echivalent cu 10 unități reale), când în realitate sunt active doar 5 unități reale. Acest lucru poate face ca bucla să reducă bazala sau să micșoreze bolusurile viitoare, ceea ce agravează riscul de hiperglicemie cauzat de subdoza inițială.

**Alte riscuri:**

- **Date și rapoarte înșelătoare:** toate datele din AAPS sau Nightscout - inclusiv IOB, doza zilnică totală (TDD) și rapoartele istorice - sunt exprimate în „unități concentrate”. Acest lucru oferă o imagine distorsionată utilizatorului și echipei sale medicale. Un medic care analizează un raport poate vedea o TDD de 30 de unități și poate să nu realizeze că pacientul a primit de fapt 60 de unități reale, ceea ce duce la evaluări greșite ale terapiei.
- **Model mental alterat:** după o utilizare îndelungată, utilizatorul începe să „gândească” în valorile înjumătățite din aplicație. Își fixează în minte că ISF este 100 mg/dL (5,6 mmol/L) sau că bazala este 0,5 U/h, uitând că aceste valori sunt „concentrate”. Se creează astfel o dependență periculoasă de sistem și o pierdere a legăturii cu necesarul real de insulină, ceea ce este esențial pentru siguranță în caz de defectare a pompei sau de probleme cu aplicația.

**Concluzie:** această metodă cere vigilență absolută și îl obligă pe utilizator să convertească permanent între o „lume concentrată” din aplicație și lumea fizică. Orice administrare externă de insulină sau analiză a datelor strică acest model mental și prezintă un risc grav. Ea schimbă fundamental semnificația fiecărui număr din sistem.
```

## Folosirea parametrului de concentrație (funcție nouă în AAPS 4.0)

Pentru a reduce riscurile folosirii unui profil modificat, o funcție nouă gestionează concentrația insulinei direct în AAPS. Această funcție face conversiile automat, astfel încât aplicația principală să lucreze întotdeauna în **unități internaționale (UI) reale**.

### Cum funcționează: conversia automată

Principiul de bază este o separare clară între logica aplicației și comunicarea cu pompa:

- **AAPS folosește unități internaționale:** baza de date principală AAPS, algoritmii, rapoartele și jurnalele **folosesc întotdeauna UI reale**. Aceasta înseamnă că IOB, TDD și setările de terapie (bazală, ISF, IC) reflectă unitățile biologice reale de insulină.
- **Driverul pompei folosește unități concentrate:** toate valorile trimise către driverul pompei sau primite de la acesta sunt convertite automat, pentru a gestiona „unități concentrate” în driverul pompei, în funcție de concentrația selectată.
  - **Exemplu cu U200:** când utilizatorul cere un **bolus de 1 unitate**, driverul pompei primește **0,5 CU (unități concentrate)** înainte de a-l trimite pompei. Pompa (setată pentru U100) administrează apoi **5 µL**, care conțin **1 UI de insulină U200**.

### Avantaje și riscuri rămase

**Avantaje:**

- Elimină nevoia unui profil modificat și a erorilor de conversie mentală asociate.
- Utilizatorii pot „gândi” întotdeauna în UI reale.
- Pentru un bolus extern cu stiloul, selectați pur și simplu cantitatea de insulină dorită pe stilou (indiferent de stiloul și de concentrația insulinei folosite). Nu este nevoie de conversie, deoarece stilourile U100 și U200 folosesc întotdeauna UI pentru selectarea unităților.
- Toate rapoartele și datele AAPS (TDD, IOB) sunt în UI reale, ceea ce oferă claritate utilizatorului și echipei sale medicale.
- Elimină riscul de calcul greșit al bolusurilor externe, deoarece sunt înregistrate în UI reale.

**Riscuri rămase:**

- **Tranziția modelului mental:** utilizatorii care renunță la metoda „profilului modificat” trebuie să revină la profilul real corect (adică de două ori mai puternic, dacă vin de la U200) și au nevoie de timp pentru a-și adapta **modelul mental**. După ce s-au obișnuit cu valorile „concentrate” din aplicație, trebuie să învețe din nou să aibă încredere în **valorile UI reale, nemodificate**, afișate peste tot. Această perioadă de adaptare prezintă un risc de interpretare greșită.
- **Bolus manual de la pompă:** folosirea funcției proprii de bolus a pompei (ocolind AAPS) duce la o supradoză de 100%, deoarece pompa administrează insulina U200 folosind calcule de volum pentru U100.
- **Avertisment general:** folosirea concentrațiilor nestandard rămâne o procedură avansată, cu riscuri, și nu este recomandată oficial.

```{admonition} Never use the pump's own interface (tube pump users) to deliver a bolus manually
:class: danger
Lipiți pe pompă o notă permanentă **„Insulină U200”**, ca reamintire, pentru a nu uita niciodată!
```

### Afișarea în interfața utilizatorului

Pentru claritate, interfața utilizatorului arată atât unitățile reale, cât și cele concentrate, acolo unde este relevant. Rețineți că interfața utilizatorului rămâne neschimbată dacă insulina curentă este U100.

**Exemple de afișare:**

- **Dialogul Progres bolus:**
  - Dialogul Progres bolus face parte din aplicația principală AAPS, deci se afișează doar informația în UI (în concordanță cu selecția utilizatorului): **`2,50 U / 10,00 U administrate`**
- **Interfața driverului pompei (stare curentă):**
  - În prezentarea generală a pompei, cantitatea administrată este afișată în ambele unități; de exemplu, dacă este selectat `U200`: **`Ultimul bolus: 10 U (5 CU) (10')`**

**Rețineți:** ambele unități (U și CU) sunt vizibile doar în prezentarea generală principală a pompei. În funcție de pompa dumneavoastră, pot exista și alte ecrane în care sunt afișate doar unitățile concentrate. Datele istorice din driverele pompelor rămân, de regulă, în „unități concentrate”.

### Activarea funcției

Din cauza riscurilor de siguranță inerente, acest parametru nu este activat implicit. Pentru a-l activa, finalizați Obiectivul 3 și activați **Suport pentru concentrația insulinei** în Setări generale.

### Crearea unei insuline noi cu altă concentrație

Pentru a crea o insulină cu altă concentrație, deschideți mai întâi **Gestionați → Setări insulină**.

- Apăsați pictograma „+” din partea de jos a ecranului.
- Selectați noua concentrație dorită din meniul derulant (sunt disponibile U10, U20, U50, U100, U200).
  - Concentrațiile diluate precum U10, U20 sau U50 sunt pentru copii cu rate bazale foarte mici.
  - U200 este mai potrivită pentru adulții cu necesar mare de insulină.

  ![Lista derulantă a concentrației în Setări insulină](../images/v4/Insulin/insulin_concentration_dropdown.png)

- Ajustați timpul de vârf, Durata de Acțiune a Insulinei (DIA) și personalizați porecla insulinei (opțional).
- Folosiți butonul de salvare din dreapta sus a ecranului.

În acest moment insulina a fost creată, dar nu poate fi selectată direct din **Setări insulină**.

### Trecerea de la concentrația U100 la Uxxx (AAPS 4)

```{admonition} Switching concentration is only allowed during a reservoir or patch/pod change
:class: warning
Din motive de siguranță, AAPS înregistrează o schimbare de concentrație doar la o schimbare a rezervorului sau a patch-ului/pod-ului.
```

Când porniți de la insulina U100, tot profilul, datele istorice și rapoartele dumneavoastră sunt consecvente cu standardul unităților internaționale, deci trecerea este foarte „simplă”:

- Pentru o pompă patch/pod, aveți un pas dedicat la schimbarea pompei, în care selectați insulina pe care o puneți în ea.
- Pentru o pompă cu tub, apăsați butonul Amorsare/Umplere (pentru schimbarea insulinei) din ecranul Prezentare generală (vizualizarea extinsă a barei de stare), apoi apăsați butonul „Schimbați”.

1. Selectați concentrația țintă din meniul derulant (de exemplu, `U200`).
1. Apoi selectați mai jos insulina potrivită. Până la confirmare, textul de deasupra numelui spune **Va fi activată** (în loc de **Activ în prezent**).

   ![O insulină aleasă, dar neconfirmată încă: Va fi activată](../images/v4/Insulin/insulin_will_be_activated.png)

1. **Important:** schimbarea concentrației este înregistrată în AAPS doar după ce Schimbarea de profil este aplicată pompei.
   - Acest pas este obligatoriu pentru toate pompele patch/pod.
   - Pentru pompele cu tub, așteptați ca Schimbarea de profil să fie aplicată pompei, sau în **Gestionați → Profil** ori **Setări insulină**.

Asta e tot!

```{admonition} If the profile cannot be written to the pump
:class: warning
Insulina nouă este deja în pompă înainte ca profilul cu noua concentrație să fie scris în pompă. Până când profilul este scris, pompa administrează o cantitate greșită de insulină.

- Cât timp profilul nu este încă scris, **AAPS** refuză bolusurile, SMB-urile, TBR-urile și bolusurile extinse: *Profilul cu insulina nouă nu este încă scris în pompă. Insulina nu poate fi administrată până când profilul nu este scris.* Amorsarea și anularea funcționează în continuare.
- Dacă scrierea profilului eșuează, **AAPS** declanșează o alarmă **Schimbarea insulinei a eșuat** și o declanșează din nou la fiecare reîncercare, până când profilul este scris. **Deconectați sau scoateți pompa**, verificați glicemia și administrați insulina în alt mod, dacă aveți nevoie. Reconectați pompa doar după ce profilul a fost scris.
- Dacă amorsarea însăși eșuează, nici insulina nu este schimbată. Dacă insulina nouă este deja în pompă, nu conectați pompa și repetați schimbarea insulinei.
```

Dacă o **Schimbare de profil** temporară (cu durată) este activă atunci când schimbați insulina, noua insulină este atribuită și profilului care revine la încheierea schimbării temporare. Vechea insulină nu mai revine.

### Schimbarea concentrației pentru utilizatorii cu insulină U200 asociată cu un profil de 50% (AAPS 4)

Când porniți de la U200 deja folosită în pompă, dar asociată cu un profil de 50%, trebuie să faceți pași suplimentari față de trecerea standard de la insulina U100.

Rețineți că partea cea mai dificilă nu va fi probabil cum să gestionați corect trecerea în AAPS, ci cum să vă reantrenați mintea să gândească în „UI” și nu în „CU”. Toate valorile standard pentru bolusuri (mic dejun, prânz, cină...) vor fi de două ori mai mari, la fel TDD, ratele bazale etc. Trebuie să fiți foarte atenți să nu faceți greșeli în primele câteva săptămâni, până când „gândiți din nou” în unități internaționale.

- Mai întâi pregătiți un profil nou, cu toate valorile consecvente cu unitățile internaționale:
  - Faceți o Schimbare de profil temporară de 200% față de profilul standard activ.
  - Deschideți meniul (☰) → **Tratamente**, mergeți la fila **Schimbare de profil** și clonați noul profil de 200% (vedeți [Clonarea unei schimbări de profil](#your-aaps-profile-clone-profile-switch)).
  - Reveniți la profilul standard până la următoarea schimbare de rezervor sau de patch.
  - Mergeți la **Gestionați → Profil** și redenumiți acest profil nou cu un nume explicit (va fi viitorul dumneavoastră profil asociat insulinei U200 setate în AAPS 4).
- Dacă folosiți funcția ISF dinamic (DynISF), trebuie să o dezactivați cel puțin o săptămână:
  - Tot istoricul înregistrat în AAPS sau Nightscout este în unități greșite (CU), adică jumătate din valoarea reală în unități internaționale. Așteptați cel puțin o săptămână cu insulina U200 în uz, înainte de a o reactiva.
- Acum sunteți gata să schimbați insulina (cu o insulină U200 nouă definită în **Setări insulină**) la următoarea schimbare de insulină sau de pod.
- După ce noua insulină U200 este aplicată corect, nu uitați să aplicați noul profil standard definit la primul pas.

## Cum se gestionează bolusurile externe cu stilouri diferite?

### Cu insulină U200 asociată cu un profil de 50% (AAPS 3)

Rețineți că toate gradațiile stilourilor sunt în unități internaționale, deci indiferent de stiloul folosit (U100, U200), dacă folosiți un stilou pentru un bolus extern, trebuie să faceți conversia în ambele sensuri:

- De la AAPS la stilou: dacă Calculatorul propune un bolus sau dacă aveți în minte o cantitate anume, înmulțiți cu 2 când selectați cantitatea pe stilou, față de același bolus administrat din AAPS.
- De la stilou la AAPS: dacă ați selectat o cantitate pe stilou pentru un bolus extern, împărțiți această cantitate la 2 pentru a înregistra cantitatea corectă în AAPS (butonul Insulină, bolus extern), pentru a obține calculul corect al IOB în CU (unități concentrate).

### Cu insulină U200, folosind gestionarea concentrației inclusă în AAPS 4

Lucrurile sunt mult mai simple cu gestionarea internă a concentrației în AAPS: selectați pur și simplu cantitatea dorită pe stilou (indiferent de stiloul și de insulina folosite) și înregistrați-o în AAPS.

- În butonul Insulină, dacă selectați un bolus extern, puteți selecta orice tip de insulină definit în **Setări insulină** (în principal U100, U200 pentru stilouri). Astfel obțineți un IOB calculat foarte precis, chiar dacă vârful/DIA insulinei folosite cu stiloul este foarte diferit de vârful/DIA folosit în pompă.
