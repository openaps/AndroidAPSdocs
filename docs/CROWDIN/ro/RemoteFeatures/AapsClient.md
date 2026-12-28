(aapsclient-app)=
# Aplicația AAPSClient

**AAPSClient** este aplicația auxiliară a **AAPS**: o aplicație companion pentru un al doilea telefon — de obicei al unui îngrijitor — care **urmărește** persoana ce folosește **AAPS**. Începând cu **AAPS** versiunea 4, îngrijitorul poate și să **controleze** bucla de la distanță, prin comenzi semnate. Ambele telefoane comunică prin site-ul dumneavoastră **Nightscout**; nu este nevoie de o conexiune directă între telefoane.

```{admonition} Wording used on this page
:class: note
- **Client** = un telefon pe care rulează **AAPSClient**.
- **Dispozitiv principal** = telefonul principal **AAPS**, care deține pompa și rulează bucla.
```

```{admonition} Which devices can run AAPSClient?
:class: note
Începând cu **AAPS** versiunea 4, **AAPSClient** rulează pe telefoane și tablete Android, pe ceasuri Wear OS și pe computere (Windows, Mac și Linux). Pe un iPhone nu există o descărcare gata făcută: construiți singur aplicația. Vedeți [tabelul cu descărcările pentru fiecare dispozitiv](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## Ce este (și ce nu este) AAPSClient

**AAPSClient** arată și se folosește ca **AAPS**, dar **nu are o buclă proprie**:

- Nu conține **niciun algoritm APS**, nicio **funcție Obiective** și **niciun driver de pompă** — nu administrează niciodată insulină singur.
- Pluginurile folosite doar de aplicația principală (**Comunicator SMS**, **Tidepool**, **Open Humans**) nu sunt incluse nici ele.
- Ce *conține*: sincronizarea **NSClientV3**, pluginurile pentru sursa de glicemie, transmisia **xDrip+** și conectorii **Wear OS** / **Garmin** — tot ce este necesar pentru a urmări și a transmite comenzi. Un ceas **Garmin** conectat la un client poate afișa datele, dar carbohidrații pe care îi trimite nu sunt introduși și nu poate conecta sau deconecta pompa: clientul afișează un mesaj, iar dumneavoastră îi introduceți în schimb în **AAPS**.

Tot ce declanșați din **AAPSClient** este verificat, limitat, confirmat și **executat de dispozitivul principal** (telefonul cu pompa). Pagina dedicată [Controlul dispozitiv principal ↔ client](ClientMasterControl.md) explică cum funcționează: cum se asociază cele două telefoane, cum scrie dispozitivul principal textul de confirmare pe care îl vedeți, cum este administrat un bolus pornit de pe client și ce se întâmplă când dispozitivul principal este offline.

## Versiuni: AAPSClient, AAPSClient2 și AAPSClient3

Pe același telefon urmăritor pot fi instalate una lângă alta până la trei aplicații client, fiecare urmărind o persoană **diferită**: **AAPSClient** (pictogramă bufniță galbenă), **AAPSClient2** (bufniță albastră) și — nou în **AAPS** versiunea 4 — **AAPSClient3** (bufniță verde). Sunt identice ca funcționalitate. Diferă doar numele și culoarea (pictograma aplicației, fundalul widgetului și secțiunea de stare de pe ecranul principal), ca să le puteți deosebi. Fiecare aplicație este asociată cu propriul dispozitiv principal. Pentru detalii, consultați [Despre AAPSClient, AAPSClient2 și AAPSClient3](#remotecontrol-aapsclient-versions).

(aapsclient-platforms)=
## Obținerea aplicației

Toate fișierele gata făcute se află în lista *Assets* a celei mai noi versiuni de pe [GitHub](https://github.com/nightscout/AndroidAPS/releases/) (faceți clic pe *Assets* în partea de jos a versiunii pentru a extinde lista). În tabel, *x.y.z* înseamnă numărul versiunii. Alegeți fișierul potrivit pentru dispozitivul dumneavoastră:

| Dispozitiv                  | Fișier de descărcat                 | Note                                                                                                                                                                                                                                          |
| --------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Telefon sau tabletă Android | `app-aapsclient-release_x.y.z.apk`  | Instalați-l ca pe aplicația principală: vedeți [Descărcarea și instalarea AAPSClient](#RemoteControl_aapsclient) și [Transferul și instalarea AAPS pe telefonul dumneavoastră inteligent](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Ceas Wear OS                | `wear-aapsclient-release_x.y.z.apk` | Se folosește împreună cu aplicația AAPSClient de pe telefon. Vedeți [Ceas inteligent Wear OS](../WearOS/WearOsSmartwatch.md).                                                                                                                 |
| Computer cu Windows         | `AAPSClient-x.y.z.msi`              | Deschideți fișierul pentru a-l instala.                                                                                                                                                                                                       |
| Mac                         | `AAPSClient-x.y.z.dmg`              | Vedeți nota despre macOS de sub tabel.                                                                                                                                                                                                        |
| Linux (Debian, Ubuntu)      | `aapsclient_x.y.z_amd64.deb`        | Instalați-l cu managerul de pachete.                                                                                                                                                                                                          |
| iPhone                      | niciunul                            | Nu există o versiune în App Store și nici o descărcare. Construiți singur aplicația, vedeți [AAPSClient pe un iPhone](#aapsclient-iphone).                                                                                                    |

**Urmăriți două persoane?** Fiecare fișier de mai sus există și ca *aapsclient2* / *AAPSClient2*. Este o a doua aplicație client, care se instalează lângă prima, astfel încât un dispozitiv poate urmări două persoane (vedeți [Despre AAPSClient, AAPSClient2 și AAPSClient3](#remotecontrol-aapsclient-versions)). **AAPSClient3** nu se află printre fișierele versiunii: construiți-l singur ([variante de construire](#browserbuild-variant)).

**Fișiere de ignorat:** fișierele *pumpcontrol* (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) nu sunt un client. Nu le folosiți.

**Mac: prima pornire.** Aplicația nu este notarizată de Apple, de aceea macOS o blochează prima dată când o deschideți. Faceți clic pe *Done* (Gata), apoi deschideți *System Settings → Privacy & Security* (Setări sistem → Confidențialitate și securitate), derulați în jos și faceți clic pe *Open Anyway* (Deschide oricum).

**Computer: cum vă conectați.** Un computer nu are cameră, deci codul QR nu poate fi scanat. Configurați **Nightscout** în client, apoi pe dispozitivul principal adăugați clientul cu un **PIN** și introduceți în client PIN-ul din 8 cifre (**Asociați cu dispozitivul principal**). Vedeți [Asocierea cu dispozitivul principal](#aapsclient-pairing-with-the-master).

**Aceeași versiune peste tot.** Dispozitivul principal și toți clienții lui trebuie să ruleze aceeași versiune **AAPS**. Când actualizați dispozitivul principal, actualizați și clienții.

(aapsclient-iphone)=
### AAPSClient pe un iPhone

Nu există **AAPSClient** în App Store și nici un fișier gata făcut de descărcat, de aceea construiți singur aplicația:

- Aveți nevoie de un Mac cu **Xcode** și de un cont de dezvoltator Apple.
- Proiectul este dosarul `ios` din [depozitul AndroidAPS de pe GitHub](https://github.com/nightscout/AndroidAPS/tree/master/ios).
- O versiune construită pentru un iPhone real este semnată cu propria dumneavoastră echipă de dezvoltator Apple. O versiune construită pentru simulatorul de iPhone nu are nevoie de una.
- Încă nu există un ghid pas cu pas. Această pagină va fi actualizată când va exista unul.

Versiunea pentru iPhone se asociază cu dispozitivul principal la fel ca celelalte. Spre deosebire de versiunile pentru computer, iPhone-ul poate scana cu camera codul QR al dispozitivului principal.

## Prima pornire: un Asistent de configurare mai scurt

La prima pornire, **AAPSClient** rulează același **Asistent de configurare** pe care îl cunoașteți din **AAPS**, dar cu mult mai puțini pași — pe un dispozitiv urmăritor nu există configurare de profil, insulină, pompă, APS sau obiective:

1. **Bine ați venit**, **acordul de licență**, **permisiuni** și **parola principală** — identice cu aplicația principală, consultați [Asistent de configurare AAPS](../SettingUpAaps/SetupWizard.md).
2. Clientul **nu** cere **unitățile** sau **limitele inferioară/superioară**: le preia de pe telefonul principal imediat ce este conectat la Nightscout. Le puteți vedea ulterior în **Setări**, unde o mică **pictogramă de telefon** arată că sunt [sincronizate cu telefonul principal](#client-master-config-prefs). Pot fi editate doar cât timp dispozitivul principal este accesibil.
3. **Configurare de pe dispozitivul principal** — pe dispozitivul principal, deschideți **Gestionați → Clienți autorizați**, activați **Permiteți controlul clientului**, adăugați acest telefon cu un **cod QR** și apăsați aici **Scanați codul QR**. O singură scanare configurează Nightscout cu un token propriu al acestui telefon și, dacă este un cod care asociază, asociază și telefonul. Telefonul preia și numele cu care a fost adăugat pe dispozitivul principal ca nume al instanței (literele cu diacritice devin litere simple, „Miloš” devine „Milos”). **După scanare, configurarea este terminată**: asistentul se închide, deoarece pașii următori ar arăta doar ce a făcut codul. Dacă nu aveți un cod QR, săriți peste acest pas. (Nu și pe un computer: acesta nu are cameră, vedeți [Obținerea aplicației](#aapsclient-platforms).)

   ![Pasul Configurare de pe dispozitivul principal, cu butonul Scanați codul QR](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **Comunicare** — lista de pluginuri oferă doar ce are nevoie un dispozitiv urmăritor (NSClientV3, xDrip+, Ceas, Aplicații tip companion externe, Garmin). Dacă nu ați scanat un cod QR, activați **NSClientV3** și introduceți **aceeași adresă Nightscout** ca pe telefonul principal și un cod de acces (token) — exact cum este descris în [Sincronizare](#RemoteControl_aapsclient). **AAPSClient** folosește întotdeauna un websocket, de care controlul de la distanță are nevoie.

   ![Pasul Comunicare pe client](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Asociați cu dispozitivul principal** — acest pas există **doar** pe client. Conectează acest dispozitiv la dispozitivul principal prin canalul securizat de comenzi, cu ajutorul PIN-ului, și preia numele cu care telefonul a fost adăugat pe dispozitivul principal, ca în cazul codului QR. **După asociere, configurarea este terminată.** Îl puteți și sări și puteți face asocierea oricând mai târziu, din **Gestionați → Asociați cu dispozitivul principal**.

   ![Pasul Asociați cu dispozitivul principal în asistentul clientului](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Cine folosește acest telefon?** — doar dacă nu ați făcut asocierea în asistent: numele persoanei care folosește acest telefon. Deosebește această instanță în rapoarte și în sincronizare.

(aapsclient-pairing-with-the-master)=

## Asocierea cu dispozitivul principal

Pe **dispozitivul principal**, deschideți **Gestionați → Clienți autorizați**, activați **Permiteți controlul clientului** (este dezactivat în mod implicit) și adăugați un client. Există două moduri de asociere:

- **Cu un cod QR** (cel mai rapid, dacă telefonul are cameră): scanați codul în pasul din asistent „**Configurare de pe dispozitivul principal**” sau din **Gestionați → Asociați cu dispozitivul principal → Scanați codul QR** și confirmați cu „**Folosiți**”. Configurează și Nightscout.
- **Cu PIN-ul**: pe **client**, deschideți pasul din asistent de mai sus (sau **Gestionați → Asociați cu dispozitivul principal**), introduceți PIN-ul unic afișat pe dispozitivul principal și apăsați „**Asociați**”. Clientul afișează apoi pe cine este pe punctul de a avea încredere — confirmați cu „**Asociați**”:

![Confirmarea pe client înainte de finalizarea asocierii](../images/v4/AapsClient/aapsclient_pair_confirm.png)

Din asistent, o asociere reușită încheie configurarea și deschide ecranul principal. Pe dispozitivul principal, clientul apare ca **Activ** în lista [Clienți autorizați](#client_master_master_setup). După aceea, **Gestionați → Asociați cu dispozitivul principal** afișează „*Deja asociat*” și rolul telefonului:

![Gestionați → Asociați cu dispozitivul principal pe un client asociat: Deja asociat, Rol: Îngrijitor](../images/v4/ClientMaster/pair_with_master_client.png) Procedura completă de asociere, detaliile de securitate și depanarea se găsesc în [Controlul dispozitiv principal ↔ client](#client_master_client_setup).

După asociere, clientul primește de la dispozitivul principal un token Nightscout propriu (dacă dispozitivul principal are un token de administrator), cu doar drepturile de care are nevoie un client, și nu mai folosește tokenul pe care l-ați introdus eventual. **AAPSClient** nu scrie niciodată singur tratamente sau glicemie în Nightscout: tot ce face este trimis dispozitivului principal, care le scrie. Consultați [Tokenul Nightscout propriu al clientului](#client-master-control-own-token).

Dispozitivul principal decide ce are voie să facă acest telefon prin **[rolul](#client-master-control-roles)** său (Doar citire, Mese, Îngrijitor sau Administrator). **Gestionați → Asociați cu dispozitivul principal** afișează rolul telefonului.

## Ecranul principal

Ecranul principal al clientului reflectă bucla urmărită:

![Ecranul principal AAPSClient](../images/v4/AapsClient/aapsclient_home.png)

- **Glicemia, graficele, IOB/COB și profilul** provin din Nightscout, exact așa cum le-a încărcat dispozitivul principal.
- **Starea buclei** afișată este cea a **dispozitivului principal** (un client nu are o buclă proprie). Până când clientul primește din Nightscout modul de funcționare al dispozitivului principal, pastila de profil afișează un **semn de întrebare** (necunoscut) în locul modului de funcționare.
- **Cardul de stare** afișează rezervorul și bateria **pompei urmărite**, precum și bateria dispozitivului de încărcare, preluate din starea dispozitivului din Nightscout — un client nu are pompă, deci nu există stare locală a pompei și nici gestionare a pompei nicăieri în aplicație.
- Bara de jos oferă **Tratamente**, **Scenarii** și **Gestionați** după ce clientul este asociat (înainte de asociere doar **Gestionați**) — nu există file pentru pompă sau obiective.

## Tratamente și acțiuni

Tot ce se află sub **Gestionați** funcționează ca în aplicația principală, cu o diferență importantă: pe un client, acțiunile care ar schimba terapia (bolus, carbohidrați, ținte temporare, scenarii…) sunt **ascunse până când dispozitivul este asociat**, iar după asociere sunt **transmise dispozitivului principal** pentru confirmare și execuție — consultați [Utilizarea controlului de la distanță](#client-master-control).

Intrarea **Profil** este excepția: este afișată chiar și pe un client **neasociat**, dar se deschide **doar pentru vizualizare** — clientul afișează profilurile primite prin Nightscout (are nevoie de ele pentru propriile calcule), fără butoane de editare sau activare. După ce clientul este **asociat**, lista de profiluri este sincronizată cu dispozitivul principal și puteți edita și activa profiluri de pe client, ca orice altă acțiune la distanță.

Pe un client **neasociat**, **Gestionați** oferă doar **Profil** și **Asociați cu dispozitivul principal**:

![Ecranul Gestionați pe un client neasociat: doar Profil și Asociați cu dispozitivul principal](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

Bannerul roșu „*Dispozitivul principal nu este accesibil. Editarea este dezactivată până când conexiunea este restabilită.*” apare și pe un client neasociat. Este normal: nu există încă un dispozitiv principal de contactat. Bannerul dispare după ce clientul este asociat și dispozitivul principal este online.

După ce clientul este asociat, apar acțiunile de terapie:

![Ecranul Gestionați pe un client asociat, inclusiv intrarea Asociați cu dispozitivul principal](../images/v4/AapsClient/aapsclient_manage.png)

**Nu există intrarea Pompă** — un client nu are pompă.

Dacă dispozitivul principal nu este accesibil, același banner apare pe un client asociat: acțiunile de terapie sunt estompate, iar orice încercați este blocat înainte de a fi trimis. Clientul observă că dispozitivul principal este offline când încercați o acțiune și reactivează acțiunile când dispozitivul principal este din nou online.

![Ecranul Gestionați pe un client asociat cât timp dispozitivul principal este offline: acțiuni estompate sub banner](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Setări sincronizate cu dispozitivul principal

**Configurația** pluginurilor active și multe **preferințe** sunt ținute sincronizate între dispozitivul principal și clienții săi asociați; elementele sincronizate sunt marcate cu o mică **pictogramă de telefon** și sunt dezactivate (cu un banner „*Dispozitivul principal nu este accesibil*”) cât timp dispozitivul principal nu poate fi contactat. Acest lucru este descris în [Modificarea configurației și a preferințelor](#client-master-config-prefs).

## AAPSClient pe un ceas inteligent

Un ceas Wear OS poate fi asociat cu telefonul **client**; acțiunile sale sunt transmise prin client către dispozitivul principal. Consultați [Configurarea AAPS pe ceasul dumneavoastră Wear OS](../WearOS/WearOsSmartwatch.md) și [opțiunile pentru ceas inteligent din Controlul de la distanță](#RemoteControl_smartwatches).
