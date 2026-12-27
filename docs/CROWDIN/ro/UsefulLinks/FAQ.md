# FAQ pentru cei care folosesc bucla

Cum să adăugați întrebări la FAQ: urmați aceste [instrucțiuni](../SupportingAaps/HowToEditTheDocs.md)

## General

### Pot descărca direct fișierul de instalare AAPS?

Nu. Nu există niciun fișier apk descărcabil pentru AAPS. Trebuie să-l [construiți](../SettingUpAaps/BuildingAaps.md) chiar voi. Iată de ce:

AAPS este utilizat pentru a vă controla pompa și a administra insulină. În conformitate cu reglementările actuale din Europa, toate sistemele din clasa IIa sau IIb sunt dispozitive medicale care necesită aprobare din partea autorităților de reglementare (un marcaj CE), pentru care sunt necesare diferite studii și aprobări. Distribuirea unui dispozitiv nereglementat este ilegală. Reglementări similare există și în alte părți ale lumii.

Acest regulament nu se limitează doar la vânzări (în sensul obținerii de bani pentru ceva), ci se aplică oricărui mod de distribuire (chiar și acordarea gratuită). Construirea unui dispozitiv medical pentru propriul uz este singura modalitate de a nu fi afectat de aceste reglementări.

De aceea fișierele apk nu sunt disponibile.

(FAQ-how-to-begin)=

### Cum se pornește?

Începeți cu [Pregătirea pentru începerea cu AAPS](../Getting-Started/PreparingForAaps.md): vă ghidează pas cu pas prin tot ce urmează, mai în detaliu.

În primul rând, trebuie să **aveți componentele fizice compatibile pentru buclă**:

* O pompă de insulină [acceptată](../Getting-Started/CompatiblePumps.md), 
* un telefon inteligent [Android](../Getting-Started/Phones.md) (Apple iOS nu este acceptat de AAPS - puteți verifica [iOS Loop](https://loopkit.github.io/loopdocs/)) și
* un [sistem de monitorizare continuă a glicemiei](../Getting-Started/CompatiblesCgms.md). 

În al doilea rând, trebuie **să vă pregătiți componentele software**: [AAPS](../SettingUpAaps/BuildingAaps.md), [sursa CGM/FGM](../Getting-Started/CompatiblesCgms.md) și [un server de raportare](../SettingUpAaps/SettingUpTheReportingServer.md).

În al treilea rând, trebuie să învățați și **să înțelegeți designul de referință OpenAPS pentru a vă verifica factorii de tratament**. Principiul fundamental al buclei închise este că [rata bazală și raportul insulină carbohidrați](../SettingUpAaps/YourAapsProfile.md), ale dumneavoastră, sunt exacte. Toate recomandările presupun că nevoile dumneavoastră bazale sunt îndeplinite și orice creșteri sau scăderi bruște pe care le vedeți sunt un rezultat al altor factori care necesită, prin urmare, unele ajustări punctuale (exercițiu, stres șamd). Ajustările pe care le poate face bucla sunt limitate pentru siguranță (a se vedea bazala temporară maximă permisă în [designul de referință al OpenAPS](https://openaps.org/reference-design/)), ceea ce înseamnă că nu veți dori să pierdeți doza permisă pe corecții necesare pentru a repara greșelile bazalei. Dacă, de exemplu, ajungeți în mod frecvent la rate bazale temporare joase atunci când se apropie o masă, atunci este foarte probabil că sunt necesare ajustări ale bazalei. Puteți folosi [Autotune](#autotune-how-autotune-calculates-adjustments) pentru a analiza o cantitate mare de date și a sugera dacă și cum trebuie ajustate bazalele și/sau ISF, precum și dacă trebuie modificat raportul de carbohidrați. Sau puteți testa și stabili ratele bazale [folosind metoda tradițională](https://integrateddiabetes.com/basal-testing/).

### Care sunt aspectele practice ale utilizării unui sistem de tip buclă?

#### Protecția prin parolă

Dacă nu doriți ca setările dumneavoastră să fie schimbate cu ușurință, le puteți proteja cu o parolă, un cod PIN sau cu autentificarea biometrică a telefonului (amprentă, față). Deschideți **Setări** > **Protecție** > **Protecție setări** și alegeți tipul de protecție. În același loc puteți proteja și întreaga aplicație sau doar bolusurile. Pentru detalii, vedeți [Protecție setări](#Preferences-settings-protection).

#### Ceasuri inteligente cu Android Wear

Dacă folosiți aplicația AAPS de pe ceas pentru a face un bolus sau a schimba setări, fiecare cerere trebuie confirmată pe ceas: după ce o trimiteți, ceasul afișează un rezumat cu un buton **CONFIRMAȚI**. Vedeți [Operarea AAPS prin intermediul ceasului inteligent Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

(FAQ-disconnect-pump)=

#### Deconectați pompa

Dacă vă scoateți pompa pentru duș, băi, înot, sporturi sau alte activități, trebuie să aduceți la cunoștință programului AAPS că nu s-a administrat insulină, pentru a menține IOB corect.

Pompa poate fi deconectată folosind [pictograma buclei](#AapsScreens-loop-status) de pe ecranul principal AAPS: apăsați-o și selectați **Deconectați pompa** cu durata de care aveți nevoie. Dacă activitatea durează mai mult decât ați planificat, apăsați din nou pictograma și alegeți o durată nouă: nu trebuie să reconectați mai întâi pompa. Vedeți [Deconectarea pompei pentru duș sau activitate](#pumps-cannulas-disconnecting) pentru a evita lipsa de insulină în timpul deconectărilor lungi.

#### Recomandări care se bazează nu doar pe o singură citire CGM

Pentru siguranță, recomandările se bazează nu doar pe o singură citire a CGM, ci pe variația medie. Prin urmare, dacă pierdeți unele citiri, ar putea dura ceva timp după ce începeți să primiți din nou date înainte ca AAPS să facă din nou bucla.

#### Referințe suplimentare

Există mai multe bloguri cu sfaturi bune care vă ajută să înțelegeți aspectele practice ale utilizării buclei. Unele dintre ele nu mai sunt online: linkurile de mai jos marcate „copie arhivată” deschid o copie salvată pe Internet Archive.

    * [Fine-tuning Settings](https://web.archive.org/web/20171029031305/http://seemycgm.com/2017/10/29/fine-tuning-settings/) See my CGM (copie arhivată)
    * [Why DIA matters](https://web.archive.org/web/20231130035027/http://seemycgm.com/2017/08/09/why-dia-matters/) See my CGM (copie arhivată)
    * [Limiting meal spikes](https://diyps.org/2016/07/11/picture-this-how-to-do-eating-soon-mode/) #DIYPS
    * [Hormones and autosens](https://web.archive.org/web/20170902081839/http://seemycgm.com/2017/06/06/hormones-2/) See my CGM (copie arhivată)
    

(what-emergency-equipment-is-recommended-to-take-with-me)= (FAQ-emergency-equipment)=

### Ce echipamente pentru situații de urgență se recomandă să aveți la dumneavoastră întotdeauna?

Trebuie să aveți cu dumneavoastră același echipament de urgență ca oricare altă persoană cu DZ1 ce folosește tratamentul cu pompă de insulină. Când folosiți bucla în AAPS, este recomandat cu tărie să aveți următorul echipament suplimentar cu sau în apropierea dumneavoastră:

* Un pachet de baterii și cabluri pentru a încărca telefonul inteligent, ceasul și (dacă este necesar) cititorul Bluetooth sau dispozitivul de tip RileyLink
* Baterii pentru pompă
* Acces la copiile dumneavoastră de rezervă, atât pe telefon, cât și în cloud (de exemplu Google Drive, Dropbox), pentru a putea configura din nou AAPS pe un alt telefon (vedeți [Crearea și restaurarea copiilor de rezervă](../Maintenance/ExportImportSettings.md)): 
  * [apk-ul](../SettingUpAaps/BuildingAaps.md) curent al AAPS și al oricăror alte aplicații pe care le folosiți (de exemplu xDrip, Juggluco, BYODA).
  * fișierul dumneavoastră keystore (de la construirea apk-ului) și parola acestuia,
  * cele mai recente fișiere de export al setărilor din AAPS și din celelalte aplicații,
  * parola principală **AAPS**: fără ea nu puteți importa fișierul de setări. Dacă ați uitat-o, consultați [Cum resetez parola principală?](#FAQ-reset-master-password)

(FAQ-organize-backups)=

#### Cum îmi organizez copiile de rezervă?

Exportați setările foarte regulat: după fiecare schimbare de pod sau de rezervor, după modificarea profilului, când ați validat un obiectiv, dacă schimbați pompa… Chiar dacă nu se schimbă nimic, exportați o dată pe lună. Păstrați câteva fișiere vechi de export.

**AAPS** poate face acest lucru pentru dumneavoastră: poate exporta automat setările (de exemplu cu o [Automatizare](#ExportImportSettings-Automating-Settings-Export) după fiecare schimbare de pod) și poate salva exportul direct într-un dosar din cloud (Google Drive). Vedeți [Crearea și restaurarea copiilor de rezervă](../Maintenance/ExportImportSettings.md).

### Cum pot atașa în siguranță și în mod securizat dispozitivul CGM/FGM?

Puteți să-l lipiți cu o bandă. Există mai mulți plasturi de fixare pre-perforați, disponibili pentru sistemele CGM obișnuite (căutați pe Google, eBay sau Amazon). Unii utilizatori de bucle folosesc banda simplă kinesiologică sau rocktape.

Îl puteți repara. Puteți, de asemenea, să achiziționați benzi pentru braț care fixează senzorul CGM/FGM cu o bandă elastică (căutați pe Google, eBay sau Amazon).

## Algoritm APS

### De ce arată OpenAPS AMA „dia: 3”, deși în profilul meu am un alt DIA?

Cu **OpenAPS AMA** selectat în **Configurație** > **APS**, **Deschideți modulul** afișează datele trimise către algoritm. În secțiunea sa **Profil**, `dia` este întotdeauna 3,0 sau mai puțin:

![Ecranul modulului OpenAPS AMA cu dia 3,0 în datele profilului](../images/screens/openaps_ama_plugin.png)

În AMA, DIA nu înseamnă de fapt "durata de acțiune a insulinei". Este un parametru care era anterior conectat la DIA. Acum, înseamnă "în care timp ar trebui să se termine corecția". Nu are nicio legătură cu calcularea IOB. În OpenAPS SMB, acest parametru nu mai este necesar.

## Alte setări

### Setări Nightscout

(FAQ-nsclient-blocked)=

#### AAPSClient (sau AAPS) nu încarcă date: „Blocat de…”. Ce pot face?

Starea NSClient arată de ce nu se trimit date:

* **Blocat de opțiunile de conectivitate**: setările de conexiune nu permit conexiunea curentă. De exemplu, folosiți datele mobile, dar este permis doar Wi-Fi, sau nu sunteți conectat la una dintre rețelele Wi-Fi permise (SSID-uri).
* **Blocat de opțiunile de încărcare**: setările de conexiune permit sincronizarea doar în timpul încărcării telefonului (sau doar pe baterie), iar în acest moment nu este cazul.
* **Fără conexiune**: telefonul nu are conexiune la internet.

Verificați [setările de conexiune NSClient](#Preferences-nsclient): **Utilizați datele mobile**, **Utilizați roaming**, **Utilizați WiFi**, **SSID WiFi**, **Sincronizați la baterie** și **Sincronizați în timpul încărcării**.

### Setări CGM

(FAQ-advanced-filtering)=

#### De ce spune AAPS „SMB întotdeauna și după carbohidrați sunt dezactivate, deoarece sursa activă de glicemie nu acceptă filtrarea avansată”?

**Activați SMB întotdeauna** și **Activați SMB după carbohidrați** pot fi folosite doar cu o [sursă de date de glicemie de încredere](#GettingStarted-TrustedBGSource): un senzor și o aplicație CGM care pot spune **AAPS** de la ce senzor provin citirile. Cu orice altă sursă de glicemie, **AAPS** dezactivează aceste două opțiuni și afișează acest mesaj. Verificați lista surselor de încredere și, dacă senzorul dumneavoastră este în listă, asigurați-vă că folosiți una dintre aplicațiile CGM indicate pentru el. Vedeți și [Netezirea datelor de glicemie](../CompatibleCgms/SmoothingBloodGlucoseData.md).

### Pompă

#### Baterii

Funcționarea în buclă poate consuma bateria pompei mai repede decât utilizarea normală, deoarece sistemul comunică prin Bluetooth mult mai mult decât un utilizator care folosește pompa manual. Se recomandă să schimbați bateriile la 25%, deoarece comunicația devine problematică sub această valoare. Puteți seta alarme de avertizare pentru bateria pompei folosind variabila PUMP_WARN_BATT_P în site-ul dumneavoastră Nightscout. Sfaturi pentru îmbunătățirea vieții bateriilor:

* reduceți perioada de timp cât ecranul pompei stă aprins (din setările pompei)
* reduceți perioada de timp cât iluminarea ecranului pompei este pornită (din setările pompei)
* selectați notificarea să fie prin intermediul unui sunet mai degrabă decât prin vibrație (în setările pompei)
* apăsați butoanele pompei doar pentru revenirea pistonului, folosiți AAPS pentru a verifica istoricul, nivelul bateriilor și volumul rezervorului.
* Aplicația AAPS poate fi adesea închisă pentru a economisi energie sau pentru a elibera memoria RAM pe unele telefoane. Când AAPS este reinițializat la fiecare pornire, se stabilește o conexiune Bluetooth cu pompa și apoi sunt recitite rata bazală curentă și istoricul de bolusuri. Acest lucru consumă baterie. Pentru a vedea dacă se întâmplă acest lucru, activați **Înregistrați evenimentul de pornire al aplicației** în **Setări avansate** NSClient: Nightscout va primi un eveniment la fiecare repornire a AAPS, ceea ce face ușoară urmărirea problemei. Pentru a reduce această problemă, dezactivați optimizarea bateriei pentru AAPS, astfel încât telefonul să nu îl mai închidă: vedeți [economisirea bateriei](#FAQ-battery-savings) mai jos.
* curățați bornele bateriei cu tampon cu alcool, pentru a vă asigura că nu a rămas ceară/unsoare.
* la [pompele Dana R/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md), procedura de pornire trage un curent mare din baterie pentru a sparge intenționat pelicula de pasivizare (care previne pierderea de energie în timpul depozitării), dar nu reușește întotdeauna să o spargă 100%. Fie scoateți și reintroduceți bateria de 2-3 ori până când se afișează 100% pe ecran, fie utilizați cheia bateriei pentru o scurtcircuitare rapidă înainte de a fi introdusă, prin aplicarea sa la ambele borne pentru o fracțiune de secundă.
* vedeți de asemenea mai multe sfaturi pentru [tipuri speciale de baterie](#Accu-Chek-Combo-Tips-for-Basic-usage-battery-type-and-causes-of-short-battery-life)

#### Schimbarea rezervoarelor și a canulelor

Rezervorul trebuie schimbat direct pe pompă, apoi schimbarea este înregistrată în **AAPS**. Urmați [ghidul pas cu pas pentru schimbarea rezervorului și a canulei pompei](#pumps-cannulas-changing-reservoir-and-cannula).

### Fundal

Puteți găsi imaginea de fundal AAPS pentru telefonul dumneavoastră pe [pagina de telefoane](#Phones-phone-wallpaper).

### Utilizare zilnică

Multe dintre situațiile de mai jos pot fi pregătite o singură dată ca un [scenariu](#scenes): o presetare care schimbă profilul, ținta temporară și alte setări cu o singură apăsare. **AAPS** oferă șabloane gata făcute, de exemplu *Activitate fizică*, *Somn*, *Alcool* sau *Baie sau duș*.

#### Igienă

(what-to-do-when-taking-a-shower-or-bath)=

##### Ce trebuie făcut când se face duș sau baie?

Puteți îndepărta pompa în timp ce faceți duș sau baie. Pentru această perioadă scurtă de timp s-ar putea să nu aveți nevoie de ea, dar ar trebui să anunțați AAPS că v-ați deconectat astfel încât calculele IOB să fie corecte. Vedeți [descrierea de mai sus](#FAQ-disconnect-pump). Șablonul de [scenariu](#scenes) *Baie sau duș* face acest lucru pentru dumneavoastră.

#### Serviciu

În funcție de tipul locului de muncă, veți putea alege să folosiți diferiți factori de tratament în zilele lucrătoare. Ca persoană care folosește o buclă, ar trebui să luați în considerare o [schimbare de profil](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) pentru ziua tipică de muncă. De exemplu, puteți trece la un profil mai mare de 100% dacă aveți o activitate mai puțin solicitantă (spre exemplu statul la un birou), sau mai puțin de 100% dacă sunteți activ și în picioare toată ziua. Puteți lua în considerare și o țintă temporară mare sau mică ori o [deplasare în timp a profilului](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile), atunci când lucrați mult mai devreme sau mai târziu decât de obicei sau dacă lucrați în ture diferite. Puteți crea și un al doilea profil (de exemplu „acasă” și „zi lucrătoare”) și puteți face zilnic o schimbare de profil la profilul de care aveți nevoie sau puteți salva setările pentru ziua lucrătoare ca [scenariu](#scenes).

### Activități de agrement

(FAQ-sports)=

#### Sporturi

Trebuie să vă adaptați vechile obiceiuri sportive din vremurile dinaintea buclei. Dacă doar ați consuma mai mulți carbohidrați la fel ca înainte, sistemul de buclă închisă îi va recunoaște și îi va corecta în mod corespunzător.

Deci, ați avea mai mulți carbohidrați la bord, dar în același timp bucla ar contracara și va elibera insulina.

Când folosiți bucla ar trebui să încercați acești pași:

* Faceți o [schimbare de profil](#ProfileSwitch-change-percentage) sub 100%: apăsați numele profilului pe ecranul principal, apăsați butonul rotund **▶**, apoi setați **Procentaj** și **Durată**.
* Setați o [țintă temporară de activitate](#TempTargets-activity-temp-target) peste ținta standard. Cu un procentaj sub 100 % și cu o durată, același ecran **Activați** oferă un comutator **Țintă temporară / Exercițiu fizic** care le pornește pe ambele deodată.
* Dacă utilizați SMB, asigurați-vă că ["Activați SMB cu ținte temporare ridicate"](#Open-APS-features-enable-smb-with-high-temp-targets) și ["Activați SMB întotdeauna"](#Open-APS-features-enable-smb-always) sunt dezactivate.

Pre- și post-procesarea acestor setări sunt importante. Faceți schimbările la timp, înainte de sport si luați în considerare efectul de umplere cu glucoză a mușchilor.

Șabloanele de [scenariu](#scenes) *Activitate fizică* și *Noapte după efort fizic* grupează aceste setări, astfel încât să le puteți porni cu o singură apăsare. Dacă faceți sport regulat la aceeași oră (de exemplu la un curs de sport într-o sală), puteți lua în considerare folosirea unei [automatizări](../DailyLifeWithAaps/Automations.md) pentru a porni schimbarea de profil și ținta temporară sau scenariul. Automatizarea bazată pe locație ar putea fi de asemenea o idee, dar face preprocesarea mai dificilă.

Procentul de schimbare a profilului, valoarea pentru ținta temporară a activității tale și momentul cel mai bun pentru modificări sunt setări individuale. Începeți pe partea sigură dacă sunteți în căutarea valorii corecte pentru dumneavoastră (începeți cu un procent mai mic și cu o țintă temporară mai mare).

#### Sex

Puteți îndepărta pompa pentru a fi „liber”, dar trebuie să anunțați AAPS astfel încât calculele IOB să fie corecte. Vedeți [descrierea de mai sus](#FAQ-disconnect-pump).

#### Consumul de alcool

Consumul de alcool este riscant în modul de buclă închisă deoarece algoritmul nu poate prezice corect dacă alcoolul a influențat glicemia. Trebuie să vă verificați propria metodă de tratare în acest caz, prin folosirea următoarelor funcții în AAPS:

* Dezactivarea modului de buclă închisă și tratarea manuală a diabetului sau
* stabilirea unor ținte temporare ridicate și dezactivarea UAM pentru a evita ca bucla să crească IOB din cauza unei mese neanunțate sau
* faceți o [schimbare de profil](#ProfileSwitch-change-percentage) la un procentaj vizibil sub 100% 

Șablonul de [scenariu](#scenes) *Alcool* este un punct de plecare pe care îl puteți adapta propriei metode.

Atunci când consumați alcool, trebuie să fiți întotdeauna atent la CGM pentru a evita manual o hipoglicemie prin consumul de carbohidrați.

#### Dormitul

##### Cum pot folosi bucla pe timpul nopții, fără radiații mobile și Wi-Fi?

Mulți utilizatori activează modul avion pe timp de noapte. Dacă doriți ca bucla să vă ajute în timpul somnului, procedați astfel (acest lucru funcționează doar dacă aplicația dumneavoastră CGM rulează pe același telefon cu AAPS, de exemplu xDrip, Juggluco sau BYODA; NU funcționează dacă primiți valorile glicemiei prin Nightscout):

1. Activați modul avion în telefon.
2. Așteptați până când modul avion este activ.
3. Activați Bluetooth.

Acum nu mai primiți apeluri și nici nu sunteți conectat la internet. Dar bucla încă rulează.

Unele persoane au descoperit probleme cu transmisia locală (AAPS nu primește valorile de glicemie de la xDrip) când telefonul este în modul avion. În xDrip, mergeți la Settings > Inter-app settings > Identify receiver și introduceți `info.nightscout.androidaps`.

![Setări xDrip: Basic Inter-app Settings, Identify receiver (identificarea receptorului)](../images/xDrip_InterApp_NS.png)

Dacă doriți setări diferite pe timpul nopții (de exemplu o țintă mai mare), șablonul de [scenariu](#scenes) *Somn* este un bun punct de plecare.

#### Călătorii

##### Cum să facem față schimbărilor de fus orar?

Cu Dana R și Dana R Korean nu trebuie să faceți nimic. Pentru alte pompe, consultați pagina [Schimbarea fusului orar și ora de vară](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) pentru mai multe detalii.

### Subiecte medicale

#### Spitalizare

Dacă doriți să partajați unele informații despre AAPS și bucla artizanală cu medicii dumneavoastră, puteți să tipăriți [ghidul AAPS pentru medici](../UsefulLinks/ClinicianGuideToAaps.md).

#### Programare medicală la endocrinologul dumneavoastră

##### Raportare

Puteți afișa rapoartele Nightscout (https://YOUR-NS-SITE.com/report) sau să verificați [Nightscout Reporter](https://nightscout-reporter.zreptil.de/).

## Întrebări frecvente pe Discord și răspunsurile lor...

### Problema mea nu este enumerată aici.

Vedeți [Unde pot primi ajutor?](../GettingHelp/WhereCanIGetHelp.md). Dacă ați găsit singur soluția, **amintiți-ne să o adăugăm la această listă!**

### Construire și instalare

(FAQ-build-errors)=

#### Am probleme, erori în construirea aplicației.

Vă rugăm să consultați pagina de depanare pentru metoda prin care construiți **AAPS** (vedeți [Construire AAPS](../SettingUpAaps/BuildingAaps.md)):

* construire cu un browser: [Construirea în browser: depanare](#aaps-ci-troubleshooting),
* construire cu Android Studio: [Depanare Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md).

(FAQ-build-error-file-name-too-long)=

#### Eroare de construcție: numele fișierului este prea lung

Această eroare poate apărea la construirea cu Android Studio: construirea se oprește cu o eroare care spune că numele fișierului este prea lung. Soluții posibile: Mutați sursele într-un director mai aproape de directorul rădăcină al unității dumneavoastră (de exemplu "C:\src\AndroidAPS").

Din Android Studio: Asigurați-vă că "Gradle" a terminat de sincronizat și indexat după deschiderea proiectului și extragerea din GitHub. Executați o comandă Construiți->Curățați proiectul înainte de a face Reconstruiți proiectul. Executați File->Invalidate Caches și reporniți Android Studio.

(FAQ-running-dev-version)=

#### Alertă: Se folosește versiunea dev. Bucla închisă este dezactivată

**AAPS** afișează acest mesaj când rulați o versiune de dezvoltare (dev) fără modul de inginerie: într-o versiune dev, bucla închisă funcționează doar în modul de inginerie.

Versiunea dev este destinată testării, nu utilizării reale în buclă: citiți [Ramura de dezvoltare](../AdvancedOptions/DevBranch.md) înainte de a merge mai departe.

Pentru a activa modul de inginerie:

1. Puneți un fișier numit `engineering_mode` în subdosarul `extra` al dosarului dumneavoastră AAPS (dosarul ales în asistentul de configurare, de obicei `AAPS/extra`). Orice fișier este potrivit atâta timp cât este corect denumit.
2. Reporniți **AAPS** pentru ca acesta să găsească fișierul.

Sugestie: Faceți o copie a unui fișier de jurnal existent și redenumiți-l în "engineering_mode" (notă: fără extensia de fișier!).

### Obiective

#### Sunt blocat la un obiectiv și am nevoie de ajutor.

Citiți mai întâi [Obiective](../SettingUpAaps/CompletingTheObjectives.md). Dacă tot nu reușiți, faceți o captură de ecran a întrebării și a răspunsurilor și postați-o pe canalul AAPS de pe Discord. Nu uitați să spuneți care sunt opțiunile pe care le alegeți (sau nu) și de ce. Veți primi sugestii și ajutor, dar va trebui să găsiți răspunsurile.

### Setări, parole și copii de rezervă

(FAQ-reset-master-password)=

#### Cum resetez parola principală?

Dacă ați uitat parola principală, o puteți reseta la numărul de serie al pompei dumneavoastră:

1. Creați un fișier gol numit `PasswordReset` (fără extensie de fișier) în subdosarul `extra` al dosarului dumneavoastră AAPS (de obicei `AAPS/extra`).
2. Reporniți **AAPS**. Pompa trebuie să fie conectată: **AAPS** afișează „Se așteaptă pompa…” și trebuie să citească numărul de serie al pompei în 30 de secunde.
  
  Pentru a reporni, închideți **AAPS** din **meniu** (☰) > **Ieșiți**, apoi deschideți-l din nou. **AAPS** caută fișierul doar când pornește de la zero. Nu este suficient să închideți ecranul sau să glisați aplicația, deoarece **AAPS** continuă să ruleze în fundal. Dacă nu apare „Se așteaptă pompa…”, folosiți **Oprire forțată** din **Informații despre aplicație** pentru **AAPS** în Android sau reporniți telefonul. Funcționează și reinstalarea apk-ului **AAPS** pe care îl folosiți acum peste aplicația instalată: setările dumneavoastră se păstrează.

3. **AAPS** afișează „Parola a fost setată!”: parola dumneavoastră principală este acum **numărul de serie al pompei**. Fișierul `PasswordReset` este șters automat.

4. Deschideți **Setări** > **Protecție** > **Parola principală** și setați o parolă nouă.

Dacă pompa nu este găsită la timp, nu se schimbă nimic: verificați conexiunea cu pompa și încercați din nou.

Aceasta resetează doar parola principală. O parolă sau un PIN pentru setări, aplicație sau bolus nu este resetat, dar puteți oricând folosi parola principală în locul lor.

    {admonition} Fișiere de setări vechi
    :class: warning
    Fișierele de setări exportate cu vechea parolă principală pot fi importate doar cu acea parolă veche.

(FAQ-where-are-settings-files)=

#### Unde pot găsi fișierele de setări?

Fișierele de setări sunt stocate în subdosarul `preferences` al dosarului AAPS ales în [asistentul de configurare](#SetupWizard-StoragePermission) (de exemplu `/internal storage/AAPS/preferences`). Dacă ați configurat un dosar în cloud (Google Drive), exporturile dumneavoastră pot fi salvate și acolo. Vedeți [Crearea și restaurarea copiilor de rezervă](../Maintenance/ExportImportSettings.md).

AVERTISMENT: Asigurați-vă că nu vă pierdeți parola, deoarece fără ea nu veți putea importa un fișier de setări criptat!

(FAQ-import-settings-earlier-versions)=

#### Cum import setările din versiuni mai vechi ale AAPS în AAPS v3 sau v4?

Puteți importa (în AAPS v3 sau v4) doar setări care au fost exportate cu AAPS v2.8x sau o versiune mai nouă. Dacă ați folosit o versiune AAPS mai veche decât v2.8x sau trebuie să folosiți exporturi de setări mai vechi decât v2.8x, trebuie să instalați mai întâi AAPS v2.8. Importați setările mai vechi din v2.x în v2.8. După ce verificați că totul este în regulă, puteți exporta setările din v2.8. Instalați versiunea curentă AAPS și importați în ea setările din v2.8.

Dacă folosiți aceeași cheie pentru a construi versiunea veche și pe cea nouă, nu va fi nevoie nici măcar să importați setările. Puteți instala versiunea nouă peste cea veche.

Au fost adăugate câteva obiective noi. Va trebui să le validați.

(FAQ-delete-treatments)=

#### Unde pot șterge tratamentele?

Deschideți **meniul** (☰) și selectați **Istoricul tratamentelor**. Apăsați lung o intrare pentru a o selecta, apăsați alte intrări dacă este nevoie, apoi apăsați pictograma **coș de gunoi** și confirmați. Vedeți [Istoricul tratamentelor](#aaps-screens-treatments).

### Probleme cu telefonul și cu conexiunea

(FAQ-aaps-stops)=

#### AAPS se oprește zilnic cam la aceeași oră.

* Google Play Protect poate opri **AAPS** în fiecare dimineață pe unele telefoane. Dacă se întâmplă acest lucru, mergeți la opțiunile Google Play și dezactivați **Google Play Protect**.
* Verificați de aplicațiile de "curățare" (spre exemplu CCleaner șamd) și dezinstalați-le.
* Dezactivați toate optimizările bateriei pentru **AAPS** (vedeți [economisirea bateriei](#FAQ-battery-savings) mai jos).

(FAQ-battery-savings)=

#### Cum să configurați economisirea bateriei?

Telefonul dumneavoastră poate suspenda **AAPS** și aplicațiile asociate (aplicația CGM, Bluetooth) atunci când nu îl folosiți. **AAPS** nu își mai poate face atunci treaba, iar conexiunile Bluetooth cu senzorul și cu pompa (sau cu RileyLink) pot fi oprite, ceea ce provoacă alerte „pompă indisponibilă” și erori de comunicare.

Dezactivați optimizarea bateriei pentru **AAPS**, pentru aplicația dumneavoastră CGM (de exemplu xDrip) și pentru aplicația de sistem Bluetooth. Modul de a face acest lucru depinde de marca, modelul și versiunea Android a telefonului:

* vedeți [Optimizarea bateriei](#generaltroubleshooting-android-related-issues) pentru telefoanele Pixel, Samsung și Huawei,
* în **AAPS**, deschideți **meniul** (☰) > **Despre** și apăsați **Nu-mi opriți aplicația?** sau vizitați [Don't kill my app](https://dontkillmyapp.com/) pentru alte mărci.

Dacă nu sunteți sigur că problema dumneavoastră este cauzată de economisirea bateriei, puteți dezactiva temporar toate funcțiile de economisire a bateriei de pe telefon: bateria se va consuma mai repede, dar veți vedea rapid dacă problema dispare.

(FAQ-pump-unreachable-alerts)=

#### Alerte „Pompă indisponibilă” de mai multe ori pe zi sau noaptea.

Telefonul dumneavoastră poate suspenda **AAPS** sau chiar Bluetooth, ceea ce face să se piardă conexiunea cu pompa sau cu RileyLink (vedeți [economisirea bateriei](#FAQ-battery-savings) mai sus).

Puteți schimba și momentul în care apare alerta: apăsați pictograma **Setări** (roată dințată) din dreapta sus a ecranului principal, apoi selectați **Alerte locale** > **Prag pompă inaccesibilă** (între 30 și 300 de minute). Verificați pagina pompei dumneavoastră: unele recomandă o valoare, de exemplu 120 de minute pentru [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md).

(FAQ-link-unresponsive)=

#### Dispozitivul de tip RileyLink/pompa nu răspund (RL/OL/EmaLink…)

Cu unele telefoane, apar deconectări Bluetooth de la dispozitivele de legătură (RL/OL/EmaLink).

Unele au și dispozitive de legătură care nu răspund (AAPS arată că sunt conectate, dar dispozitivele de legătură nu pot ajunge la pompă sau nu o pot comanda).

Încercați mai întâi butonul **Resetați RileyLink** de pe ecranul pompei (vedeți pagina pompei dumneavoastră: [Medtronic](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump), [Omnipod Eros](#OmnipodEros-reset-rileylink-config-notes)). Dacă acest lucru nu ajută, cel mai simplu mod de a face ca toate aceste componente să funcționeze din nou împreună este:

1. Opriți dispozitivul de legătură (Link).
2. Închideți **AAPS** (**meniul** (☰) > **Ieșire**).
3. Apăsați lung pictograma **AAPS**, deschideți **Informații despre aplicație** din Android, apăsați **Oprire forțată**, apoi **Stocare** > **Ștergeți memoria cache** (NU ștergeți stocarea/datele!).
4. Rareori, unele telefoane pot necesita o repornire în acest moment. Puteți încerca fără repornire.
5. Porniți dispozitivul de legătură (Link).
6. Porniți **AAPS**.
7. Pe ecranul pompei, apăsați **Asociați RileyLink** și selectați din nou dispozitivul dumneavoastră Link.

### Control de la distanță

(FAQ-aapsclient)=

#### Configurarea și utilizarea aplicației la distanță AAPSClient

**AAPSClient** este o aplicație separată care permite unui îngrijitor să urmărească și să controleze **AAPS** de la distanță. Începând cu **AAPS** v4, controlul **AAPS** din AAPSClient necesită o asociere unică între cele două aplicații. Vedeți:

* [Aplicația AAPSClient](#aapsclient-app): instalare, prima pornire și asociere,
* [Controlul dispozitiv principal ↔ client](#client-master-control): ce se poate controla și cum funcționează asocierea,
* [AAPSClient pe un ceas inteligent](#remotecontrol-smartwatches).

(FAQ-hardened-mode)=

#### Tratamentele pe care le introduc pe site-ul Nightscout nu sunt aplicate

**AAPS** preia modificări numai de la clienții asociați, nu de pe site-ul Nightscout sau din alte aplicații (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)). Introduceți-le în schimb pe un **AAPSClient** asociat.

### Alerte și avertismente

#### Am o insignă roșie de avertizare (triunghi roșu) / AAPS nu activează bucla închisă / Bucla rămâne în LGS / Am avut un triunghi galben

Insigna roșie de avertizare de pe comanda rapidă a sursei de glicemie este o funcție de siguranță din AAPS. Vedeți [Semnul de avertizare glicemie](#aaps-screens-bg-warning-sign) pentru explicația completă.

O insignă roșie de avertizare pe comanda rapidă a sursei de glicemie din bara de jos (triunghiul roșu din versiunile mai vechi) înseamnă că aveți valori de glicemie duplicate și AAPS nu poate calcula precis variațiile. O buclă închisă este trecută în modul **Suspendare la glicemie scăzută**: reduce sau suspendă în continuare bazala pentru a vă proteja de hipoglicemii, dar nu administrează insulină de corecție. Trebuie să ștergeți câte o valoare de glicemie din fiecare pereche duplicată pentru a elimina avertismentul. Apăsați comanda rapidă pentru a deschide [ecranul Sursă glicemie](#aaps-screens-bg-source): duplicatul este evidențiat cu roșu. Apăsați lung un rând pe care doriți să îl ștergeți, bifați câte unul din fiecare rând dublat și apăsați pictograma coș de gunoi. Poate fi necesar să resetați bazele de date AAPS dacă există prea multe valori de glicemie duplicate. În acest caz, veți pierde și statisticile, IOB, COB și profilul selectat.

După ce avertismentul dispare, AAPS nu revine de la sine la **Buclă închisă**. Apăsați pictograma buclei de pe ecranul principal și selectați din nou **Buclă închisă**.

Posibila origine a problemei: xDrip și/sau Nightscout completează retroactiv valorile de glicemie.

Triunghiul galben din versiunile mai vechi însemna un interval instabil între citirile de glicemie (valori de glicemie care nu sunt primite regulat la fiecare 5 minute sau valori lipsă), ceea ce se întâmplă frecvent cu Libre sau după schimbarea unui transmițător G6. **AAPS** 4 nu îl mai afișează: recalculează valorile în fundal, iar bucla funcționează corect.

### Omnipod DASH

(FAQ-move-dash-pod)=

#### Pot muta un Pod DASH activ pe alt telefon?

Starea Pod-ului este inclusă în setările exportate, deci un Pod activ poate fi mutat pe alt telefon exportând setările chiar înainte de mutare și importându-le pe celălalt telefon. Acest lucru nu este acceptat oficial și există riscul de a pierde Pod-ul: dacă este posibil, încercați atunci când Pod-ul dumneavoastră este aproape de expirare.

Citiți mai întâi aceste secțiuni:

* [Exportul și importul setărilor](#omnipod-dash-export-import) pe pagina Omnipod DASH și [Pompe fără tub](#ExportImportSettings-tubeless-pumps): pe telefonul nou, bifați **Înlocuiți și setările pompei** și folosiți un fișier exportat în timp ce purtați pompa (Pod) actuală,
* [Eliminarea unui Pod](#omnipod-dash-discard-pod), pentru a elimina ulterior Pod-ul de pe telefonul vechi. Păstrați telefonul vechi în modul avion până când Pod-ul este eliminat, astfel încât cele două telefoane să nu comunice niciodată cu Pod-ul în același timp.