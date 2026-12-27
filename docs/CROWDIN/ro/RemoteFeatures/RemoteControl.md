# Controlul AAPS de la distanță

```{contents} In this page
:backlinks: entry
:depth: 2
```

Există patru instrumente foarte eficiente pentru gestionarea de la distanță a **AAPS**:

1) [Comenzi SMS](#RemoteControl_SMS-Commands) (telefonul urmăritor poate fi Android sau iOS), 2) [AAPSClient](#RemoteControl_aapsclient) (dispozitivul urmăritor este un telefon sau o tabletă Android ori un computer Windows, Mac sau Linux; pe un iPhone [construiți singur aplicația](#aapsclient-iphone)) 3) [Nightscout](#RemoteControl_nightscout) (Android, iOS sau alt computer/dispozitiv), doar pentru urmărire: vedeți nota despre [controlul clientului](#client-master-control) din acea secțiune.  
4) [Ceasuri inteligente](#RemoteControl_smartwatches) (Android)

Primele trei sunt potrivite mai ales pentru îngrijitori/părinți, dar ceasurile inteligente sunt foarte utile atât pentru îngrijitori/părinți, **cât și** pentru adulții cu diabet.

![imagine](../images/remote_control_and_following/AAPS_overview_remote_control_01.png)

(RemoteControl_SMS-Commands)=

## 1) Comenzi prin SMS

Consultați pagina dedicată [Comenzi prin mesaje SMS](../RemoteFeatures/SMSCommands.md).

(RemoteControl_aapsclient)=
## 2) AAPSClient

**AAPSClient** arată foarte asemănător cu **AAPS** însuși, oferind îngrijitorului aceleași ecrane și butoane pentru a trimite comenzi de la distanță către **AAPS**:

![Ecranul principal AAPSClient](../images/v4/AapsClient/aapsclient_home.png)

(remotecontrol-aapsclient-versions)=
### Despre AAPSClient, AAPSClient2 și AAPSClient3

Există 3 versiuni ale aplicației client: **AAPSClient**, **AAPSClient2** și **AAPSClient3**. Funcționează în același mod. Singura diferență este că pot fi instalate una lângă alta pe același telefon de urmărire.

Un îngrijitor care urmărește o singură persoană are nevoie doar de **AAPSClient**. Pentru a urmări și a controla de la distanță o a doua persoană (cu propriul site **Nightscout** și propriul telefon **AAPS**), instalați și **AAPSClient2**, iar pentru o a treia persoană **AAPSClient3**. Fiecare aplicație este configurată și [asociată](#aapsclient-pairing-with-the-master) separat, cu site-ul **Nightscout** și cu telefonul **AAPS** ale persoanei pe care o urmărește.

Pentru a distinge aplicațiile, unele elemente au o culoare diferită: galben pentru **AAPSClient**, albastru pentru **AAPSClient2** și verde pentru **AAPSClient3**. Aceste elemente sunt pictograma aplicației, fundalul widgetului și secțiunea de stare **AAPS** de pe ecranul principal al aplicației. <br/> Notă: opacitatea fundalului widgetului poate fi setată în configurarea widgetului. La o opacitate mică, culoarea este greu de văzut.

![Culorile widgetului și ale secțiunii de stare pentru AAPSClient, AAPSClient2 și AAPSClient3](../images/remote_control_and_following/AAPSClient_and_AAPSClient2.png)

### Descărcare și instalare

**AAPSClient** poate fi instalat pe un singur telefon sau pe mai multe telefoane de urmărire (de ex. telefonul de urmărire al părintelui 1 și telefonul de urmărire al părintelui 2), astfel încât ambii îngrijitori să primească acces și să controleze de la distanță telefonul **AAPS** al pacientului.

Pentru a descărca **AAPSClient**, mergeți la [depozitul GitHub](https://github.com/nightscout/AndroidAPS/releases/) și apăsați pe fișierul **„app-AAPSClient-release_x.x.x.x”** (poate fi o versiune mai nouă decât cea din captura de ecran de mai jos):

![imagine](../images/remote_control_and_following/AAPSClient_download_02.png)

Apoi mergeți la _downloads_ pe computer. În Windows, _downloads_ apare în bara din dreapta:

![imagine](../images/remote_control_and_following/AAPSClient_download_folder_03.png)

După descărcare, apăsați _show in folder_ pentru a găsi fișierul.

Fișierul apk **AAPSClient** poate fi acum:

Transferat printr-un cablu USB pe telefonul de tip urmăritor; sau a fost adăugat în folderul Google, apoi adăugat pe telefonul urmăritorului, prin apăsarea pe fișierul "app-AAPSClient-releasse".

Dacă aveți nevoie de **AAPS** pentru dumneavoastră și de **AAPSClient** pentru a urmări pe altcineva, va trebui să construiți singur **AAPSClient**, în loc să îl descărcați din depozitul GitHub, așa cum este descris mai sus. Motivul este că nu puteți instala atât **AAPS**, cât și **AAPSClient** pe același telefon, dacă sunt semnate cu chei diferite. <br/> Pentru a construi singur **AAPSClient**, urmați același proces ca la [construirea obișnuită a AAPS](../SettingUpAaps/BuildingAaps.md). Pe pagina **Generate signed App Bundle or APK**, selectați **aapsclientRelease** în loc de **fullRelease**.

Aceeași regulă se aplică atunci când instalați mai multe aplicații client (**AAPSClient**, **AAPSClient2**, **AAPSClient3**) pe un telefon de urmărire: toate trebuie semnate cu **aceeași cheie**. În caz contrar, Android refuză să instaleze a doua aplicație (eroarea `INSTALL_FAILED_DUPLICATE_PERMISSION`).

### Sincronizare: configurarea AAPSClient și AAPS

După ce fișierul apk __AAPSClient__ este instalat pe telefonul de urmărire, asigurați-vă că **NSClientV3** este configurat în același mod pe ambele telefoane pentru Nightscout 15 (vedeți [notele de actualizare](../Maintenance/UpdateToNewVersion.md)). Exemplul de mai jos arată configurarea sincronizării cu NSClientV3 și Nightscout 15; în __AAPS__ sunt disponibile și alte surse de date (de ex. xDrip).

În **Configurație** > **Comunicare**, utilizatorul își sincronizează datele cu Nightscout prin __NSClientV3__ (folosind API v3), configurat în același mod atât pentru __AAPS__, cât și pentru telefonul de urmărire.

![Configurație > Comunicare cu NSClientV3 selectat](../images/v4/Configuration/configuration_communication.png)

Utilizatorul trebuie să se asigure că __ambele__ telefoane, AAPS și AAPS Client, sunt sincronizate, configurând NSClientV3 pe fiecare. Pe telefonul de urmărire, acest lucru se poate face în schimb scanând un cod QR afișat de **AAPS**, vedeți [Asocierea AAPSClient cu AAPS](#remotecontrol-pairing) mai jos:

- Introduceți **Adresa Nightscout** în **Setările** NSClientV3

- Introduceți **Codul de acces Nightscout** în aceleași setări. Urmați notele de [aici](https://nightscout.github.io/nightscout/security/#create-a-token). Pe telefonul **AAPS** folosiți un **token de administrator**: cu el, **AAPS** creează un token propriu pentru fiecare telefon de urmărire.

- Websockets sunt **obligatorii** pentru controlul de la distanță din **AAPSClient**. Nu există o setare pentru ele: **AAPSClient** folosește întotdeauna unul, iar telefonul **AAPS** folosește unul cât timp **Permiteți controlul clientului** este activat. Ele fac și sincronizarea mai rapidă, cu prețul unui consum de baterie puțin mai mare.

  Serverul (hostul) dumneavoastră Nightscout trebuie să accepte websockets. Dacă conexiunea websocket se întrerupe mereu, controlul de la distanță nu funcționează. Vedeți [Depanare NSClient](../GettingHelp/TroubleshootingNsClient.md).

![Setări > NSClientV3 cu Adresa Nightscout și Cod de acces Nightscout](../images/preferences/settings_nsclient.png)


Utilizatorul trebuie să se asigure că atât __AAPSClient__, cât și __AAPS__ afișează „conectat” în ecranul **NSClientV3** al fiecărui telefon. În acest moment, **AAPSClient** urmărește **AAPS** (glicemie, tratamente, profil), dar nu îl poate încă controla: asociați cele două telefoane, așa cum este descris mai jos.

(remotecontrol-pairing)=
### Asocierea AAPSClient cu AAPS (control de la distanță)

Începând cu **AAPS** versiunea 4, **AAPSClient** controlează **AAPS** printr-o conexiune sigură, **asociată**. Sincronizarea singură nu este suficientă: până când telefoanele sunt asociate, **AAPSClient** afișează doar **Gestionați** cu un **Profil** doar pentru vizualizare și **Asociați cu dispozitivul principal**.

1. Pe telefonul **AAPS**, deschideți **Gestionați → Clienți autorizați** și activați **Permiteți controlul clientului** (este dezactivat în mod implicit, și în Modul simplu).
2. Apăsați **+**, introduceți un nume pentru telefonul de urmărire, alegeți cum este configurat și alegeți **rolul** acestuia:
   - **Cod QR: Nightscout și asociere** — **AAPS** afișează un cod QR care configurează Nightscout pe telefonul de urmărire și îl asociază, dintr-o singură scanare. Aceasta necesită un token de administrator în setările NSClientV3 ale telefonului **AAPS**.
   - **PIN** — pentru un telefon de urmărire fără cameră, deja conectat la Nightscout: notați **PIN**-ul de unică folosință (valabil aproximativ două minute).
3. Pe telefonul **AAPSClient**, scanați codul (în Asistentul de configurare sau la **Gestionați → Asociați cu dispozitivul principal → Scanați codul QR**) sau deschideți **Gestionați → Asociați cu dispozitivul principal** și introduceți PIN-ul. Confirmați.

Telefonul de urmărire apare apoi ca **Activ** în lista **Clienți autorizați**, iar **AAPSClient** afișează **Tratamente**, **Scenarii** și **Gestionați**. Telefonul de urmărire primește un token Nightscout propriu, cu doar drepturile de care are nevoie. Procedura completă, cu capturi de ecran și depanare, se află la [Controlul dispozitiv principal ↔ client](#client_master_master_setup).

Verificați că configurarea funcționează: introduceți carbohidrați în **AAPSClient**, confirmați cantitatea afișată și verificați că intrarea apare la **Tratamente** pe ambele telefoane.

(remotecontrol-nightscout-access-token)=

### Depanarea problemelor de configurare a „Codului de acces Nightscout”

Configurarea exactă a „Codului de acces Nightscout” poate diferi în funcție de faptul că furnizorul Nightscout este un site găzduit contra cost sau nu.

Dacă întâmpinați dificultăți ca **AAPS** să accepte „Codul de acces Nightscout” și folosiți un site Nightscout găzduit contra cost, este recomandat să discutați mai întâi cu furnizorul Nightscout despre cum să rezolvați problemele legate de „Codul de acces Nightscout”. În caz contrar, contactați grupul **AAPS**, dar verificați mai întâi dacă ați urmat corect notele de [aici](https://nightscout.github.io/nightscout/security/#create-a-token).

### Ce oferă AAPSClient

După asociere, **AAPSClient** oferă îngrijitorului aproape aceleași ecrane ca **AAPS** însuși:

- **Tratamente**: bolus de insulină, carbohidrați și asistentul de bolusare.
- **Scenarii**: pornirea și oprirea [scenariilor](../DailyLifeWithAaps/Scenes.md).
- **Gestionați**: profiluri, setări de insulină, ținte temporare, Asistent Rapid, automatizare, alimente, rotirea locurilor de aplicare, asociere și bazala temporară în curs.
- **Meniul principal**: istoricul tratamentelor, navigator de istoric, statistici, mentenanță, configurație.

Pe **AAPSClient** nu există pompă și nici obiective. Pentru o descriere detaliată, consultați [Aplicația AAPSClient](AapsClient.md).

**AAPSClient** permite îngrijitorului să facă la distanță, prin rețeaua mobilă sau internet, majoritatea ajustărilor permise direct în **AAPS**, **inclusiv bolusuri de insulină**. Fiecare comandă este semnată și trimisă prin Nightscout către telefonul **AAPS**, care o verifică în raport cu propriile date, îi aplică o limită, vă afișează propria confirmare și abia apoi o execută. **AAPSClient** _poate_ fi mult mai rapid decât [Comenzi prin mesaje SMS](../RemoteFeatures/SMSCommands.md), mai ales pentru comenzile care ar necesita autentificare.

Tratamentele introduse în Nightscout prin alte mijloace (de exemplu site-ul Nightscout) nu sunt aplicate: **AAPS** preia modificări numai de la clienții asociați (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)).

### AAPSClient cu opțiuni pentru ceas inteligent

Un ceas inteligent poate fi un instrument foarte util pentru gestionarea **AAPS** în cazul copiilor. Sunt posibile câteva configurații diferite. Dacă **AAPSClient** este instalat pe telefonul îngrijitorului, aplicația [**AAPSClient WearOS**](https://github.com/nightscout/AndroidAPS/releases/) poate fi descărcată și instalată pe un ceas inteligent compatibil, conectat la telefonul părintelui. Aceasta va afișa glicemia curentă și starea buclei. După ce **AAPSClient** este asociat cu **AAPS**, acțiunile de pe ceas (inclusiv bolusuri, carbohidrați, ținte temporare și schimbări de profil) sunt transmise prin **AAPSClient** către **AAPS**, care le confirmă și le execută: consultați [Wear OS pe un client](#clientmastercontrol-wear-os-on-a-client). Puteți citi mai multe despre ceasurile inteligente [aici](#remotecontrol-smartwatches).

(RemoteControl_nightscout)=
## 3) Nightscout

Pe lângă faptul că Nightscout este un server în „cloud”, există și o aplicație **Nightscout** dedicată, care poate fi descărcată direct din App Store pe iPhone. Dacă aveți un telefon de urmărire Android, nu există o aplicație Nightscout dedicată și este mai bine să folosiți [**AAPSClient**](#RemoteControl_aapsclient) sau, dacă doriți doar să urmăriți și nu să trimiteți tratamente, puteți descărca și instala aplicația [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) din Play Store.

După ce ați instalat aplicația **Nightscout** pe iPhone, deschideți-o și urmați instrucțiunile de configurare, introducând adresa Nightscout (vedeți mai jos, în stânga). Forma acesteia poate varia în funcție de modul în care este găzduit Nightscout. (_de ex._ http://youraddresshere.herokuapp.com). Apoi introduceți secretul API Nightscout (vedeți mai jos, în dreapta). Dacă nu vi se cere parola API, trebuie să o introduceți apăsând pe lacătul din partea de sus a aplicației:

![imagine](../images/remote_control_and_following/remote-control-24.png)

Mai multe informații despre configurare găsiți direct la [Nightscout](https://nightscout.github.io/nightscout/discover/)

La prima autentificare veți avea o afișare foarte simplă. Personalizați opțiunile de afișare apăsând pe „hamburger” (meniul cu trei linii) din dreapta sus și derulând în jos:

![imagine](../images/remote_control_and_following/remote-control-25.png)

Derulați în jos până la „Settings”. Puteți schimba „scale” în „linear”, deoarece implicit afișarea glicemiei este logaritmică, iar la „render basal” selectați „default”, astfel încât bazala pompei să fie afișată.

![imagine](../images/remote_control_and_following/remote-control-25b.png)

Selectați opțiunile dorite. Debifați alarmele dacă folosiți o altă aplicație pentru alarme.

![imagine](../images/remote_control_and_following/remote-control-26.png)

Continuați să derulați în jos până ajungeți la „show plugins”.

Trebuie să vă asigurați că „careportal” este bifat. Puteți selecta și alte valori (cele mai utile sunt: IOB, care portal, pump, cannula age, insulin age, basal profile și OpenAPS).

Important: acum trebuie să apăsați „save” în partea de jos, pentru ca modificările să aibă efect.

![imagine](../images/remote_control_and_following/remote-control-27.png)

După ce apăsați „save”, aplicația revine la ecranul principal Nightscout, care va arăta cam așa:

1. Valoarea curentă a glicemiei
2. Informații despre starea sistemului AAPS - apăsați pe filele individuale de pe ecran pentru a afișa mai multe detalii. Adăugați sau eliminați aceste opțiuni de afișare folosind meniul hamburger.
3. Graficul recent al glicemiei, cu tratamentele (carbohidrați, bolusuri) afișate
4. Graficul glicemiei pe termen mai lung
5. Meniul „hamburger” pentru setarea opțiunilor de afișare, generarea rapoartelor, editarea profilurilor și instrumentele de administrare Nightscout
6. Meniul „**+**” pentru introducerea tratamentelor (**AAPS** nu le aplică, vedeți [mai jos](#RemoteControl_nightscout-treatments)).
7. Selectați o altă perioadă de timp de afișat
8. Profilul bazal de insulină
9. Linia verde = valoarea istorică a glicemiei Linii albastre = glicemia prognozată

![imagine](../images/remote_control_and_following/remote-control-28.png)

Priviți mai în detaliu meniul din stânga sus al aplicației Nightscout:

1. Editare retrospectivă în Careportal
2. Activarea/dezactivarea alarmelor
3. Hamburger - pentru setarea preferințelor
4. Careportal - Înregistrare tratament (**AAPS** nu le aplică, vedeți [mai jos](#RemoteControl_nightscout-treatments))

![Bara de sus Nightscout](../images/remote_control_and_following/remote-control-29.png)

Există o cantitate foarte mare de informații despre starea sistemului **AAPS** în filele gri (și chiar mai multe informații apar dacă apăsați pe o filă) de pe acest ecran:

1. Tendința glicemiei pe 5 minute
2. Previzualizare asistent bolusare
3. Apăsați pe Basal pentru a vedea profilul curent și informațiile despre bazală
4. Timpul scurs de la ultima citire CGM în AAPS
5. **Pompă**: insulină, baterie (%) și momentul ultimei conectări a AAPS la ea
6. Ultima actualizare a AAPS - dacă a trecut mai mult de 5 minute, poate indica o problemă de conexiune între telefonul AAPS și pompă/CGM
7. Apăsați pe IOB pentru a vedea împărțirea între insulina bazală și bolus
8. Vechimea insulinei din rezervor
9. Vechime canulă
10. Starea bateriei telefonului AAPS
11. Dimensiunea bazei de date. Dacă devine prea plină (doar pentru Nightscout instalat de dumneavoastră - serviciile găzduite pot ignora acest lucru), pot apărea probleme de conectivitate. Puteți șterge date pentru a reduce numărul în meniul instrumentelor de administrare (Admin tools), prin hamburger.

![imagine](../images/remote_control_and_following/remote-control-30.png)

![imagine](../images/remote_control_and_following/remote-control-31.png)

Apăsați „refresh” în partea de jos a paginii pentru a închide fereastra pop-up.

(RemoteControl_nightscout-treatments)=
### Tratamentele introduse în aplicația Nightscout nu sunt trimise către AAPS

În **AAPS** 4, modul acceptat de a controla **AAPS** de la distanță este un **AAPSClient asociat**, vedeți [Controlul dispozitiv principal ↔ client](#client-master-control): fiecare client are un [rol](#client-master-control-roles) care limitează ce poate face, iar fiecare comandă este semnată de client, apoi verificată și confirmată de telefonul cu **AAPS**. Tratamentele, țintele temporare și schimbările de profil introduse pe site-ul Nightscout sau în aplicația Nightscout **nu** sunt aplicate de **AAPS** (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)). Aplicația Nightscout este un instrument doar pentru urmărire.

Citiți mai multe despre opțiunile **Nightscout** [aici](https://nightscout.github.io/)

### Sfaturi pentru a folosi cât mai bine aplicația Nightscout

1). Dacă rămâneți „blocat” pe o pagină și doriți să vedeți din nou ecranul principal, apăsați „refresh” (jos, la mijloc) și veți reveni la pagina de start **Nightscout**, cu graficul glicemiei.

Pentru a vedea profilul curent care rulează pe telefon, apăsați pe diversele pictograme de pe ecran, deasupra graficului. Mai multe informații (raportul curent de carbohidrați, sensibilitatea, fusul orar etc.) pot fi văzute apăsând pe „basal”, iar „OpenAPS” oferă informații despre profil, ținta curentă etc. Se pot monitoriza atât bateria telefonului (%), cât și bateria pompei (%). BWP oferă informații despre ce crede algoritmul că se va întâmpla în viitor, pe baza IOB și COB.

#### Alte pictograme din meniu: ce înseamnă creionul (edit)?

Puteți (din punct de vedere tehnic) folosi creionul de editare pentru a muta sau a șterge bolusuri sau tratamente de corecție din ultimele 48 de ore.

Mai multe despre aceasta [aici](https://nightscout.github.io/nightscout/discover/#edit-mode-edit)

**AAPS** nu preia aceste modificări din Nightscout. Faceți astfel de modificări direct în aplicația **AAPS** sau pe un **AAPSClient** asociat.

(RemoteControl_smartwatches)=

(remotecontrol-smartwatches)=

## 4) Ceasuri inteligente

### Opțiunea 1) Controlul AAPS de pe un ceas Wear OS

![Telecomandă Wear 1](../images/remote_control_and_following/Wear_Remote1.png)

După ce ați [configurat **AAPS** pe ceas](../WearOS/BuildingAapsWearOS.md), găsiți detalii ample despre cadranele ceasului inteligent și funcțiile lor în [Operarea Wear AAPS pe un ceas inteligent](../WearOS/WearOsSmartwatch.md).

Ca scurtă prezentare, următoarele funcții pot fi declanșate de pe ceasul inteligent:

* setarea unei ținte temporare

* folosiți calculatorul de bolus (variabilele de calcul pot fi definite în setările de pe telefon)

* administrare carbohidrați extinși

* administrarea unui bolus (insulină + carbohidrați)

* setări ceas

* stare

* verificarea stării pompei

* verificarea stării buclei

* verificare și modificare profil, CPP (Profil Circadian procentual = decalaj timp + procentaj)

* afișați DZT (Doza zilnică totală = bolus + bazală pe zi)

* Bolus de la distanță, când îngrijitorul și copilul cu diabet de tip 1 se află în locuri diferite (posibil pentru ceasul **AAPS** și telefonul **AAPS**, cu condiția ca ambele dispozitive să fie conectate la rețea)

#### Comunicarea de la îngrijitori către ceas folosind alte aplicații (precum WhatsApp)

Se pot adăuga pe ceas aplicații suplimentare, precum WhatsApp, pentru mesaje (de exemplu) între îngrijitori și copii. Este important să existe un SINGUR cont Google asociat telefonului, altfel ceasul nu va transfera aceste date. Trebuie să aveți cel puțin 13 ani pentru a avea un cont Samsung, iar acesta trebuie creat cu aceeași adresă de e-mail folosită pe telefonul Android.

Un videoclip care explică cum se configurează WhatsApp pentru mesaje pe ceasul Galaxy 4 (nu se poate obține funcționalitatea completă a WhatsApp) este disponibil [aici](https://gorilla-fitnesswatches.com/how-to-get-whatsapp-on-galaxy-watch-4/)

Prin ajustări atât în aplicația **Galaxy wearable** de pe telefonul **AAPS**, cât și pe ceas, mesajele WhatsApp pot fi anunțate printr-o ușoară vibrație și pot fi afișate peste cadranul existent.

### Opțiunea 2) **AAPS** pe ceas, pentru controlul de la distanță al **AAPS** de pe un telefon

La fel ca la folosirea unui telefon de urmărire cu **AAPSClient** sau cu comenzi SMS (vedeți secțiunile de mai sus), un ceas inteligent poate fi folosit pentru a controla de la distanță **AAPS** și pentru a furniza date complete despre profil. O diferență esențială față de telefonul de urmărire este că legătura dintre ceasul inteligent și telefonul **AAPS** se face prin Bluetooth și nu necesită nici Nightscout, nici cod de autentificare. Ca observație, dacă ceasul inteligent și telefonul **AAPS**, legate prin Bluetooth, sunt conectate și la o rețea Wi-Fi/de date mobile, ceasul va interacționa și așa cu telefonul **AAPS**, oferind o rază mai mare de comunicare. Aceasta include administrarea la distanță a unui bolus, când îngrijitorul cu ceasul **AAPS** și copilul cu diabet de tip 1 (cu telefonul **AAPS**) se află în locuri diferite, ceea ce poate fi util când copilul este la școală.

Un ceas inteligent cu telecomandă este, prin urmare, adesea util în orice situație în care:

a)  comenzile **AAPSClient** sau **SMS** nu pot funcționa; sau

b)  utilizatorul dorește să evite introducerea unui cod de autentificare (necesar pentru comenzile SMS).

Un ceas inteligent are nevoie de **Wear OS 3 sau mai nou** pentru a putea controla **AAPS**. Verificați specificațiile tehnice ale ceasului și consultați [pagina Ceasurile inteligente și AAPS](../Getting-Started/Watches.md). Dacă aveți nelămuriri, căutați sau întrebați în grupurile **AAPS** de pe Facebook/Discord.

Ghiduri practice specifice pentru configurarea **AAPS** pe popularul Samsung Galaxy Watch 4 (40 mm) sunt prezentate mai jos. Ceasul [Garmin](https://apps.garmin.com/en-US/apps/a2eebcac-d18a-4227-a143-cd333cf89b55?fbclid=IwAR0k3w3oes-OHgFdPO-cGCuTSIpqFJejHG-klBTm_rmyEJo6gdArw8Nl4Zc#0) este, de asemenea, o alegere populară. Dacă aveți experiență în configurarea unui alt ceas inteligent despre care credeți că ar fi util altora, adăugați-o în aceste pagini ([editarea documentației](../SupportingAaps/HowToEditTheDocs.md)) pentru a vă împărtăși descoperirile cu comunitatea **AAPS** mai largă.

### Opțiunea 3) AAPSClient pe un ceas, pentru controlul de la distanță al **AAPS** de pe un telefon

![Telecomandă Wear 2](../images/remote_control_and_following/Wear_Remote2.png)

Programul pentru ceas, fișierul apk **AAPSClient** Wear, poate fi descărcat direct de pe [GitHub](https://github.com/nightscout/AndroidAPS/releases/).

Pentru a descărca programul, apăsați pe aplicația de ceas care corespunde aplicației client de pe telefon: **wear-aapsclient-release_**_versiune_ se potrivește cu **AAPSClient**, **wear-aapsclient2-release_**_versiune_ se potrivește cu **AAPSClient2** (vedeți [Despre AAPSClient, AAPSClient2 și AAPSClient3](#remotecontrol-aapsclient-versions)):

![imagine](../images/remote_control_and_following/github_release_wear_aapsclient_apk.png)


Apoi alegeți „save as” și salvați fișierul într-o locație convenabilă de pe computer:


![imagine](../images/remote_control_and_following/save_as_wear_aapsclient_apk.png)






Fișierul apk **AAPSClient** pentru ceas poate fi transferat pe telefon și instalat manual pe ceas în același mod ca aplicația Wear **AAPS**, așa cum este detaliat în [Transferul aplicației Wear pe telefonul AAPS](#remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)  









