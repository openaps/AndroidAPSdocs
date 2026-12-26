# Comenzi prin mesaje SMS

```{contents} Table of contents
:depth: 2
```

După ce clientul este asociat, majoritatea ajustărilor de la distanță (ținte temporare, carbohidrați, schimbări de profil și bolusuri) pot fi făcute cu [aplicația **AAPSClient**](../RemoteFeatures/RemoteMonitoring.md) pe un telefon Android cu conexiune la internet, vedeți [Controlul dispozitiv principal ↔ client](#client-master-control) (o versiune pentru iPhone a **AAPSClient** este în dezvoltare, vedeți [AAPSClient](AapsClient.md)). Comenzile SMS rămân o alternativă care funcționează fără internet și singura opțiune de la distanță dacă folosiți un iPhone ca telefon de urmărire și nu aveți încă **AAPSClient**.

**Comenzile SMS sunt foarte utile:**
1. Pentru controlul de rutină de la distanță

2. Dacă doriți să administrați un bolus de insulină la distanță fără un **AAPSClient** asociat

3. Într-o zonă cu recepție slabă la internet, unde mesajele text pot ajunge, dar recepția datelor/internetului pe telefon este limitată. Acest lucru este foarte util în drumuri în zone izolate (de ex. camping, schi).

4. Dacă cealaltă metodă de control de la distanță (**AAPSClient**) nu funcționează temporar

## Siguranța pe primul loc

Dacă activați **Comunicator SMS** în **AAPS**, țineți cont că telefonul configurat pentru a da comenzi de la distanță poate fi furat și/sau folosit de altcineva. Blocați întotdeauna telefonul cu cel puțin un PIN. Se recomandă insistent o parolă puternică și/sau blocarea biometrică, diferită de parola principală APK (parola necesară pentru exportul setărilor **AAPS**).

În plus, se recomandă să permiteți un [al doilea număr de telefon](#SMSCommands-authorized-phone-numbers) pentru comenzile SMS. Astfel, puteți folosi al doilea număr pentru a [dezactiva](#SMSCommands-other) comunicatorul SMS, în cazul în care telefonul principal de control de la distanță este compromis.

Intervalul minim implicit dintre comenzile de bolus este de 15 minute, socotit din momentul în care pompa acceptă un bolus. Din motive de siguranță, trebuie să adăugați cel puțin două numere de telefon autorizate pentru a schimba aceasta la un interval de timp mai scurt. Dacă încercați să administrați din nou un bolus la distanță în decurs de 15 minute de la bolusul anterior, veți primi răspunsul „Remote bolus not available. Încercați din nou mai târziu.”

AAPS vă va informa prin mesaj text și dacă comenzile dumneavoastră de la distanță, cum ar fi un bolus sau o schimbare de profil, au fost executate. Este recomandabil să fie configurat astfel încât textele de confirmare să fie trimise la cel puțin două numere de telefon diferite, în cazul în care unul dintre telefoanele receptoare este furat.

**Dacă administrați un bolus prin comenzi SMS, trebuie să introduceți carbohidrații separat (al doilea SMS, AAPSClient...)!** Dacă nu o faceți, IOB va fi corect, dar COB prea mic, ceea ce poate duce la un bolus de corecție neadministrat, deoarece **AAPS** presupune că aveți prea multă insulină activă.

Pentru comenzile sensibile trebuie folosită o aplicație Authenticator cu parolă unică bazată pe timp, pentru a crește siguranța.

Dacă doriți să eliminați capacitatea unui telefon de îngrijitor de a trimite comenzi SMS, folosiți butonul de urgență „[Resetați autentificatorii](#sms-commands-authenticator-setup)” din **AAPS** sau trimiteți comanda SMS „[SMS stop](#SMSCommands-other)”. Prin resetarea autentificatorilor, TOATE telefoanele îngrijitorilor devin invalide. Va trebui să le setați din nou.

## Setare comenzi SMS

```{contents} The overall process is as follows
:depth: 1
:local: true
```

(sms-commands-authenticator-setup)=
### Setare Authenticator

Autentificarea cu doi factori este folosită pentru a îmbunătăți siguranța.

Pe telefonul îngrijitorului, descărcați (din App Store sau Google Play) și instalați o aplicație Authenticator. Aplicațiile gratuite populare sunt:
  - [Authy](https://authy.com/download/)
  - Google Authenticator - [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) / [iOS](https://apps.apple.com/de/app/google-authenticator/id388497605)
  - [LastPass Authenticator](https://lastpass.com/auth/)
  - [FreeOTP Authenticator](https://freeotp.github.io/)

Aceste aplicații Authenticator produc o parolă unică de 6 cifre, limitată în timp, similară cu cea folosită pentru operațiuni bancare sau cumpărături pe mobil. Puteți folosi o altă aplicație Authenticator, atât timp cât acceptă token-uri RFC 6238 TOTP. Microsoft Authenticator nu funcționează.

### Verificați setările telefonului

Pe telefon, mergeți la **Aplicații > AAPS > Permisiuni**. Asigurați-vă că **SMS** și **Telefon** sunt permise.

![imagine](../images/remote_control_and_following/remote-control-08.png)

```{admonition} "App was denied access to SMS"
:class: tip
Android poate bloca permisiunea **SMS** pentru aplicațiile care nu au fost instalate dintr-un magazin de aplicații, precum **AAPS**. Dacă vedeți acest mesaj când acordați permisiunea **SMS**, deschideți **Setări > Aplicații > AAPS** pe telefon, apăsați meniul **⋮** (dreapta sus) și selectați **Permiteți setările restricționate**. Apoi acordați din nou permisiunea **SMS**.
```

![Aplicației i s-a refuzat accesul la SMS](../images/remote_control_and_following/sms_permission_restricted.png)

### Sincronizarea datei și a orei

Timpul de pe ambele telefoane trebuie sa fie sincronizat. Cel mai bine este să le setați să preia timpul automat din rețea. Diferențele de timp pot duce la probleme de autentificare.

Atât pe telefonul **AAPS**, cât și pe telefonul îngrijitorului, verificați dacă data și ora sunt sincronizate. Modul exact depinde de dispozitivul dumneavoastră; poate fi nevoie să încercați mai multe setări.

Exemplu (pentru Samsung S23): **Setări > Administrare generală > Dată și oră**: asigurați-vă că **Dată și oră automată** este bifat.

Unele opțiuni pot fi estompate, deoarece necesită drepturi de administrator printr-un cont de familie, dacă telefonul a fost configurat ca cont de copil. Această setare de dată și oră se numește „set automatically” pe iPhone-ul îngrijitorului/părintelui. Dacă nu sunteți sigur că telefoanele sunt sincronizate, nu vă îngrijorați: puteți configura comenzile SMS și puteți depana mai târziu, dacă apar probleme (cereți ajutor dacă este nevoie).

### Setări AAPS

Acum că setările telefonului au fost verificate, în aplicația **AAPS** mergeți la [**Configurație** → **Comunicare**](../SettingUpAaps/ConfigBuilder.md) și activați modulul **Comunicator SMS**.

Deschideți setările **Comunicator SMS**.

Activați **Permiteți comenzi la distanță prin SMS**. Opțiunile **Cod PIN obligatoriu suplimentar la sfârșitul codului de acces** și **Setare Authenticator** apar abia după activarea acestei opțiuni:

![Setările Comunicator SMS](../images/remote_control_and_following/sms_communicator_settings.png)

(SMSCommands-authorized-phone-numbers)=
#### Numere de telefon permise

Introduceți numărul/numerele de telefon ale îngrijitorului. Includeți prefixul țării și omiteți primul „0” al numărului de telefon, ca în aceste exemple:
* Număr de telefon din Marea Britanie: +447976304596
* Număr de telefon din SUA: +11234567890
* Număr de telefon din Franța: +33612344567
* _etc._

Rețineți că „+” din fața numărului poate fi necesar sau nu, în funcție de locația dumneavoastră. Pentru a afla aceasta, trimiteți un text de probă, care va arăta formatul primit pe ecranul modulului **Comunicator SMS** (**Configurație** → **Comunicare** → **Comunicator SMS** → **Deschideți modulul**).

Dacă aveți de adăugat mai multe numere de telefon, separați-le prin punct și virgulă, **FĂRĂ spațiu între numere** (este esențial!). Selectați **OK**:

![Numere de telefon permise](../images/remote_control_and_following/sms_allowed_numbers.png)

#### Interval minim în minute pentru bolusurile de la distanță

- Puteți defini întârzierea minimă (în minute) dintre două bolusuri trimise prin SMS.
- Din motive de siguranță, trebuie să adăugați cel puțin două numere de telefon autorizate pentru a modifica această valoare.

#### Cod PIN obligatoriu suplimentar la sfârșitul codului de acces

Din motive de siguranță, codul de răspuns trebuie urmat de un PIN. Alegeți un PIN pe care dumneavoastră (și ceilalți îngrijitori) îl veți folosi la sfârșitul codului din aplicația Authenticator, atunci când este trimisă comanda SMS.

Cerințele pentru PIN sunt:

* cel puțin 6 cifre
* doar cifre

Pentru un PIN mai sigur, nu folosiți aceeași cifră de mai multe ori (_de ex._ 111111) și nici o secvență (_de ex._ 123456).

![Cod PIN obligatoriu suplimentar la sfârșitul codului de acces](../images/remote_control_and_following/sms_pin.png)

#### Setare Authenticator

* Apăsați **Setare Authenticator** și urmați instrucțiunile pas cu pas de pe ecran.
* Deschideți aplicația Authenticator instalată pe _telefonul îngrijitorului_, configurați o conexiune nouă și
* Folosiți telefonul îngrijitorului pentru a scana codul QR afișat sub **Scanați codul pentru configurarea codurilor OTP AAPS**.

![Setare Authenticator cu cod QR](../images/remote_control_and_following/sms_authenticator_setup.png)

* Sub **Testați parola unică**, introduceți parola unică din aplicația Authenticator de pe telefonul îngrijitorului, urmată de PIN-ul dumneavoastră, la **Cod de verificat**:

Exemplu:
* Codul din aplicația Authenticator este 457051
* Codul dumneavoastră PIN obligatoriu este 2401
* Cod de verificat: 4570512401

Dacă intrarea este corectă, textul roșu „WRONG PIN” se schimbă automat într-un „OK” verde. **Nu există niciun buton pe care să apăsați!** Procesul este acum încheiat; nu trebuie să apăsați niciun buton „OK” după introducerea codului:

![Testați parola unică și resetați autentificatorii](../images/remote_control_and_following/sms_authenticator_test.png)

Acum ar trebui să aveți comenzile SMS configurate.

Folosiți butonul **Resetați autentificatorii** din partea de jos a ecranului **Setare Authenticator** dacă doriți să eliminați autentificatorii configurați. (Prin resetarea autentificatorului, TOȚI autentificatorii deja configurați devin invalizi. Va trebui să îi setați din nou.)

## Utilizarea comenzilor SMS

### Primii pași în folosirea comenzilor SMS

1)  Pentru a verifica dacă ați configurat totul corect, testați conexiunea scriind „bg” într-un mesaj SMS de pe telefonul îngrijitorului către telefonul **AAPS**. Ar trebui să primiți un răspuns similar cu cel arătat aici:

![imagine](../images/remote_control_and_following/remote-control-06.png)

Dacă nu primiți niciun răspuns, consultați secțiunea [Depanare](#SMSCommands-troubleshooting) de mai jos.

2)  Acum încercați o comandă SMS care necesită autentificatorul, _de ex._ „target hypo”. Telefonul îngrijitorului va primi un text prin care vi se cere să introduceți **parola de șase cifre a autentificatorului** din aplicația Authenticator, urmată de **PIN**-ul secret suplimentar, cunoscut doar de îngrijitori/urmăritori (un șir de douăsprezece cifre în total, presupunând că PIN-ul are 6 cifre).

Când trimiteți pentru prima dată o comandă SMS, încercați în prezența telefonului **AAPS**, pentru a vedea cum funcționează:

![imagine](../images/remote_control_and_following/remote-control-16.png)

Telefonul îngrijitorului va primi un SMS de răspuns de la **AAPS**, care confirmă dacă comanda SMS de la distanță a fost executată cu succes.

Dacă comanda reușește, veți primi un răspuns care o confirmă. Dacă apare o problemă, veți primi un mesaj de eroare. Consultați [Depanare](#SMSCommands-troubleshooting) mai jos pentru erorile frecvente.

**Indiciu**: Poate fi util să aveți SMS nelimitat în abonamentul telefonului (pentru fiecare telefon folosit), dacă se vor trimite multe SMS-uri.

### Administrarea bolusurilor la masă prin comenzi SMS

Bolusul de insulină la distanță se poate administra prin **Comenzi SMS** sau printr-un **AAPSClient** asociat (vedeți [Controlul dispozitiv principal ↔ client](#client-master-control)); nu se poate face prin site-ul Nightscout. Carbohidrații pot fi anunțați și prin SMS sau prin **AAPSClient**. Prin SMS nu este posibil să trimiteți comenzile pentru carbohidrați și insulină într-un singur mesaj SMS. Aceste comenzi trebuie trimise separat, astfel:

1)  Trimiteți bolusul de insulină (_de ex._ „bolus 2” comandă un bolus de 2 unități) prin comenzi SMS; este echivalent cu **Tratamente** → **Insulină** în **AAPS**. 2)  Trimiteți carbohidrații (_de ex._ „carbs 20” anunță 20 g de carbohidrați). Este echivalent cu **Tratamente** → **Carbohidrați** în **AAPS**.

Pentru a evita hipoglicemiile, este bine să începeți prudent, administrând **mai puțină insulină** decât ar fi necesar conform raportului dumneavoastră de carbohidrați, deoarece nu se ține cont de nivelul curent al glicemiei sau de tendința glicemiei.

**Ordinea în care trimiteți aceste comenzi este importantă**. Dacă anunțați o cantitate mare de carbohidrați, pe orice cale, și aveți SMB activat, **AAPS** poate răspunde imediat administrând un bolus parțial de insulină. Așadar, dacă încercați apoi să trimiteți un bolus de insulină _după_ anunțarea carbohidraților, puteți avea o întârziere frustrantă și un mesaj „bolus în curs”, iar apoi trebuie să verificați ce s-a administrat ca SMB. Sau, dacă nu vă dați seama că se administrează un SMB, iar propriul bolus ulterior reușește și el, se poate administra prea multă insulină pentru masă, în total. Prin urmare, dacă administrați bolusuri la masă de la distanță, trimiteți întotdeauna bolusul de insulină _înainte_ de anunțarea carbohidraților. Dacă preferați, puteți combina **AAPSClient** cu comenzile SMS: carbohidrații introduși pe un **AAPSClient** asociat nu necesită cod de autentificare și sunt, prin urmare, mai rapizi decât comenzile SMS. Carbohidrații sau alte tratamente introduse pe site-ul Nightscout **nu** sunt aplicate de **AAPS** (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)).

(SMSCommands-commands)=
## Comenzi

```{contents} List of command groups
:depth: 1
:local: true
```

Comenzile trebuie trimise în engleză; răspunsul va fi în limba dumneavoastră, dacă textul răspunsului este deja [tradus](#translations-translate-strings-for-AAPS-app). Comenzile nu țin cont de majuscule, puteți folosi litere mici sau mari.

![Exemplu de comenzi SMS](../images/remote_control_and_following/SMSCommands.png)

**Tabelele de comenzi SMS** de mai jos arată toate comenzile SMS posibile. Sunt date _valori exemplu_, pentru a ușura înțelegerea. Comenzile au aceleași intervale de valori posibile (ținte, procent de profil etc.) ca cele permise în aplicația **AAPS** însăși.

(authentication-or-not)=
### Cu autentificare sau fără?

Unele comenzi SMS dau un răspuns imediat, iar altele necesită o **autentificare** puternică prin aplicația Authenticator. O interogare simplă, precum „**BG**” (care cere o actualizare a glicemiei curente), se scrie rapid, nu necesită autentificare și returnează informațiile de stare **AAPS** arătate mai jos:

![imagine](../images/remote_control_and_following/remote-control-06.png)

Comenzile care necesită mai multă securitate cer introducerea unui cod, de exemplu:

![SMS autentificat](../images/remote_control_and_following/remote-control-07.png)

Coloana *Autentificare* din tabelele de mai jos arată dacă fiecare comandă necesită o astfel de autentificare puternică.

### Date CGM

| Comandă    | Autentificare | Funcție & *Răspuns*                                                                                                                                                                                                                                                       |
| ---------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BG         | Nu            | Returnează: ultima glicemie, diferența, IOB (bolus și bazală), COB<br/>*Ultima glicemie: 5.6 acum 4 min, Diferență: -0,2 mmol, IOB: 0.20U (Bolus: 0.10U Bazală: 0.10U)*                                                                                             |
| CAL 5.6/90 | Da            | Calibrează CGM-ul cu valoarea 5.6/90<br/>(folosiți valoarea potrivită unităților dumneavoastră de glicemie)<br/>Funcționează doar dacă este configurat corect în **AAPS**.<br/>*Calibrare trimisă. Recepționarea trebuie să fie activată și în xDrip+.* |

### Pompă

| Comandă              | Autentificare | Funcție & *Răspuns*                                                                                  |
| -------------------- | ------------- | ---------------------------------------------------------------------------------------------------- |
| PUMP                 | Nu            | LastConn: 1 min ago<br/>Temp: 0.00U/h @11:38 5/30min<br/>IOB: 0.5U Reserv: 34U Batt: 100 |
| PUMP DISCONNECT *30* | Da            | Pentru a deconecta pompa timp de *30* de minute                                                      |
| PUMP CONNECT         | Da            | Pompă reconectată                                                                                    |

### Rate bazale

| Comandă           | Autentificare | Funcție & *Răspuns*                                   |
| ----------------- | ------------- | ----------------------------------------------------- |
| BASAL 0.3         | Da            | Pentru a porni bazala de 0,3 U/h timp de 30 de minute |
| BASAL 0.3 20      | Da            | Pentru a porni bazala de 0,3 U/h timp de 20 de minute |
| BASAL 30%         | Da            | Pentru a porni bazala de 30% timp de 30 de minute     |
| BASAL 30% 50      | Da            | Pentru a porni bazala de 30% timp de 50 de minute     |
| BASAL STOP/CANCEL | Da            | Pentru a opri bazala temporară                        |

Unele pompe acceptă o bazală temporară doar în procente, altele doar în U/h. Dacă folosiți cealaltă formă, **AAPS** răspunde *„This pump takes a temp basal only in percent, not in U/h.”* (sau invers) și nu setează nimic. Durata trebuie să fie un multiplu al pasului de durată a bazalei temporare a pompei dumneavoastră.


### Buclă

| Comandă           | Autentificare | Funcție & *Răspuns*                                                                                                                                                                                                                                                                                               |
| ----------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LOOP STATUS       | Nu            | Răspunsul depinde de starea reală:<br/> - *Bucla este dezactivată* dacă bucla este dezactivată<br/> - *Bucla este activată* dacă bucla este închisă, deschisă sau în LGS<br/> - *Pompă deconectată* dacă pompa este deconectată<br/> - *Suspendat (10 minute)* dacă bucla este suspendată |
| LOOP STOP/DISABLE | Da            | Pompa va reveni la rata bazală preprogramată.<br/>*Bucla a fost dezactivată*                                                                                                                                                                                                                                |
| LOOP SUSPEND 20   | Da            | *Buclă suspendată*                                                                                                                                                                                                                                                                                                |
| LOOP RESUME       | Da            | *Buclă reluată*                                                                                                                                                                                                                                                                                                   |
| LOOP CLOSED       | Da            | *Mod de funcționare curent: Buclă închisă*                                                                                                                                                                                                                                                                        |
| LOOP LGS          | Da            | *Mod de funcționare curent: Suspendare la glicemie scăzută*                                                                                                                                                                                                                                                       |

### Bolus

Bolusul de la distanță nu este permis în decurs de 15 minute (această valoare este modificabilă doar dacă se adaugă 2 numere de telefon) după ultimul bolus sau ultima comandă de la distanță! În acest caz, răspunsul ar fi *Remote bolus not available. Try again later.* Acest răspuns se trimite și când pompa administrează chiar în acel moment un bolus.

| Comandă              | Autentificare | Funcție & *Răspuns*                                                                                                                                                                         |
| -------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BOLUS 1.2            | Da            |                                                                                                                                                                                             |
| BOLUS 0.60 MEAL      | Da            | Administrează bolusul specificat de 0,60 U<br/>**și** setează [ținta temporară Mănânc în curând](#TempTargets-eating-soon-temp-target)                                                |
| CARBS 5              | Da            | Pentru a introduce 5 g, fără bolus                                                                                                                                                          |
| CARBS 5 17:35/5:35PM | Da            | Pentru a introduce 5 g la 17:35.<br/>Formatul de oră acceptat depinde<br/> de setarea orei (12h/24h) de pe telefon.                                                             |
| EXTENDED 2 120       | Da            | Pentru a porni bolusul extins de 2 U timp de 120 de minute.<br/>Doar pentru [pompele compatibile](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only). |
| EXTENDED STOP/CANCEL | Da            | Pentru a opri bolusul extins                                                                                                                                                                |

### Profil

| Comandă        | Autentificare | Funcție & *Răspuns*                                                                                                                                                  |
| -------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PROFILE STATUS | Nu            | Profilul curent și procentajul                                                                                                                                       |
| PROFILE LIST   | Nu            | Lista curentă a profilurilor din **AAPS**, de ex.:<br/>1. Profile1<br/> 2. Profile2                                                                      |
| PROFILE 1      | Da            | Pentru a schimba profilul la profilul 1 din listă.<br/>Folosiți numerele returnate de **PROFILE LIST**,<br/>nu numele profilurilor așa cum le-ați salvat |
| PROFILE 2 30   | Da            | Pentru a schimba profilul la Profile2 30%                                                                                                                            |

Procentul trebuie să fie între 30 și 250 %, ca în aplicație. O valoare în afara acestui interval este refuzată înainte de a vi se cere codul de autentificare.

### Ținte temporare

| Comandă                   | Autentificare | Funcție & *Răspuns*                              |
| ------------------------- | ------------- | ------------------------------------------------ |
| TARGET MEAL/ACTIVITY/HYPO | Da            | Pentru a seta ținta temporară MEAL/ACTIVITY/HYPO |
| TARGET STOP/CANCEL        | Da            | Pentru a anula ținta temporară                   |


(SMSCommands-other)=
### Altele

| Comandă          | Autentificare | Funcție & *Răspuns*                                                                                                                                                                                                                                                                              |
| ---------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| RESTART          | Da            | Repornește AAPS. Util dacă aveți probleme care se rezolvă de obicei prin repornire.                                                                                                                                                                                                              |
| SMS DISABLE/STOP | Da            | Pentru a dezactiva serviciul SMS de la distanță, răspundeți cu codul.<br/>Rețineți că îl veți putea reactiva doar direct<br/>de pe telefonul principal **AAPS**.                                                                                                                     |
| HELP             | Nu            | Returnează toate funcțiile disponibile pentru interogare:<br/>BG, LOOP, PUMP, BASAL, BOLUS, EXTENDED, CAL, PROFILE, TARGET, SMS, CARBS, HELP, RESTART<br/>Trimiteți apoi comanda ***HELP ***FUNCTION****** pentru a lista<br/>toate opțiunile disponibile în această secțiune. |
| HELP BOLUS       |               | *BOLUS 1.2<br/>BOLUS 1.2 MEAL*                                                                                                                                                                                                                                                             |

(SMSCommands-troubleshooting)=
## Depanare și întrebări frecvente

```{contents} List of questions and issues
:depth: 1
:local: true
```

### Ce _nu_ putem face cu comenzile SMS?

1)  **Nu puteți seta o schimbare de profil _temporară_** (de exemplu, setarea „profile exercise” pentru 60 de minute), deși puteți trece permanent la „profile exercise”. Schimbările temporare de profil pot fi setate în schimb prin **AAPSClient**.

2)  **Nu puteți anula automatizările** și nici **seta ținte definite de utilizator**, dar există soluții aproximative: De exemplu, presupuneți că ținta normală a profilului este 5,5. Ați setat în AAPS o automatizare care setează întotdeauna o țintă înaltă de 7,0 între 14:30 și 15:30, din cauza unei ore de sport la școală, iar o condiție a automatizării este „nu există nicio țintă temporară”. În această săptămână ați aflat în ultimul moment că ora de sport este anulată și înlocuită cu o sesiune de mâncat pizza, dar copilul dumneavoastră este deja la școală cu telefonul **AAPS**. Dacă ținta temporară înaltă de 7,0 este pornită de automatizare și o anulați (pe telefonul **AAPS** sau de la distanță), condițiile automatizării sunt în continuare îndeplinite, iar **AAPS** va seta pur și simplu din nou ținta înaltă, un minut mai târziu.

**Dacă aveți acces la telefonul AAPS**, puteți debifa/modifica automatizarea sau, dacă nu doriți aceasta, puteți seta pur și simplu o nouă țintă temporară de 5,6 pentru 60 de minute apăsând pe țintă pe ecranul principal sau prin **Gestionați** → **Țintă temporară**. Aceasta ar împiedica automatizarea să seteze ținta înaltă de 7,0.

**Dacă nu aveți acces la telefonul AAPS**, comenzile SMS pot fi folosite pentru o soluție aproximativă: de exemplu, comanda „target meal” setează o țintă de 5,0 pentru 45 de minute (celelalte ținte implicite sunt 8,0 pentru activitate sau hipo, vedeți tabelul). Totuși, cu comenzile SMS nu puteți specifica o valoare _anume_ a țintei (de exemplu 5,6 pentru 60 de minute); pentru aceasta ar trebui să folosiți **AAPSClient**.

### Ce se întâmplă dacă mă răzgândesc în privința unei comenzi pe care tocmai am trimis-o?

**AAPS** va executa doar cea mai recentă comandă. Așadar, dacă scrieți „bolus 1.5” și apoi, fără autentificare, trimiteți o nouă comandă „bolus 1”, comanda anterioară 1.5 va fi ignorată. **AAPS** va trimite întotdeauna telefonului îngrijitorului un răspuns care confirmă comanda SMS înainte să vi se ceară codul de autentificare, precum și un răspuns după executarea acțiunii.

### De ce nu am primit răspuns la o comandă SMS?

Poate fi din unul dintre aceste motive:

1)  Mesajul nu a ajuns la telefon (probleme de rețea). 2)  **AAPS** încă procesează cererea (_de ex._ un bolus, a cărui administrare poate dura în funcție de rata bolusului). 3)  Telefonul **AAPS** nu are o conexiune Bluetooth bună cu pompa când este primită comanda, iar comanda a eșuat (de obicei aceasta generează o alarmă pe telefonul **AAPS**).

### Niciun răspuns la comenzile SMS

Pe telefonul îngrijitorului și/sau pe telefonul **AAPS**, încercați să dezactivați următoarele opțiuni :
* **Trimitere ca mesaj de chat** ![Dezactivați SMS ca mesaj de chat](../images/remote_control_and_following/SMSdisableChat.png)
* Dacă folosiți aplicația Android Messages sau Google Messages, dezactivați mesageria RCS:
  - deschideți conversația SMS respectivă în Mesaje
  - Selectați meniul cu trei puncte din colțul din dreapta sus
  - selectați „Detalii”
  - Activați "Trimiteți doar mesaje SMS și MMS" ![Dezactivați RCS ca mesaj de chat](../images/remote_control_and_following/SMSdisableRCS.png)

### Erori la executarea comenzilor

Există mai multe motive posibile pentru care comanda poate eșua:

* Configurarea comenzilor SMS nu este completă/corectă
* Ați trimis o comandă cu format incorect (de exemplu „disconnect pump 45” în loc de „pump disconnect 45”)
* Ați folosit un cod de autentificare incorect sau expirat (de obicei este bine să așteptați câteva secunde un cod nou, dacă cel curent este pe cale să expire)
* Codul și PIN-ul au fost corecte, dar a existat o întârziere la trimiterea/primirea SMS-ului, ceea ce a făcut **AAPS** să calculeze că codul de autentificare a expirat
* Telefonul **AAPS** este în afara razei de acțiune/contactului cu pompa
* Sistemul este deja ocupat cu administrarea unui bolus

Erorile frecvente sunt arătate în exemplele de mai jos:

![imagine](../images/remote_control_and_following/remote-control-17.png)

### Cum pot opri o comandă după ce a fost autentificată?

Nu puteți. Totuși, puteți anula un bolus trimis prin SMS chiar pe telefonul **AAPS**, prin anulare în fereastra de bolus, dacă sunteți suficient de rapid. Multe comenzi SMS (în afară de bolusuri și anunțarea carbohidraților) pot fi ușor anulate sau se pot lua măsuri pentru a atenua efectele nedorite, dacă s-a făcut o greșeală.

Chiar și pentru greșelile de bolus și de anunțare a carbohidraților puteți lua măsuri. De exemplu, dacă ați anunțat 20 g de carbohidrați, dar copilul mănâncă doar 10 g, iar dumneavoastră (sau un îngrijitor aflat la îndemână) nu puteți șterge tratamentul direct în telefonul **AAPS**, puteți seta o țintă temporară înaltă sau un profil redus, pentru a încuraja **AAPS** să fie mai puțin agresiv.

### SMS-uri multiple

Dacă primiți în mod repetat același mesaj (_de ex._ o schimbare de profil), este posibil să fi creat accidental o condiție de buclă cu alte aplicații. Aceasta ar putea fi xDrip, de exemplu. Dacă da, asigurați-vă că xDrip (sau orice altă aplicație) nu încarcă tratamente în NightScout.

În cazul în care cealaltă aplicație este instalată pe mai multe telefoane, asigurați-vă că dezactivați încărcarea pe toate.

(sms-commands-too-many-messages)=
### Primesc mult prea multe mesaje text de la comenzile SMS. Pot reduce frecvența sau pot opri mesajele?

Folosirea comenzilor SMS poate genera multe mesaje automate de la telefonul **AAPS** către telefonul îngrijitorului. Veți primi mesaje și, de exemplu, „basal profile in pump updated” dacă aveți automatizări configurate în **AAPS**. Poate fi util să aveți SMS nelimitat în abonamentul telefonului **AAPS** (și pentru fiecare telefon de îngrijitor folosit), dacă se vor trimite multe SMS-uri, și să dezactivați notificările, alarmele sau vibrațiile SMS pe toate telefoanele. Nu este posibil să folosiți comenzile SMS fără a primi aceste actualizări. Din acest motiv, poate doriți o altă modalitate de a comunica direct cu copilul dumneavoastră (dacă are vârsta potrivită), în loc de SMS. Aplicațiile alternative de comunicare folosite des de îngrijitorii care folosesc **AAPS** includ WhatsApp, LINE, Telegram și Facebook Messenger.

Este posibil să dezactivați SMS-ul „Profilul bazal din pompă a fost actualizat” atunci când schimbarea de profil a venit din Nightscout. Pentru aceasta, creați un fișier numit **exact** `do_not_send_sms_on_profile_change` în dosarul `extra` din dosarul AAPS.
