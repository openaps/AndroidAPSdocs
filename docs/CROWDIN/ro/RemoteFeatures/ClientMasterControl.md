(client-master-control)=

(master-client-control-signed-remote-control)=
# Controlul dispozitiv principal ↔ client

Începând cu versiunea 4 a **AAPS**, un telefon urmăritor care rulează **AAPSClient** poate face mult mai mult decât să *anunțe* tratamente prin Nightscout: după ce a fost **asociat** cu telefonul principal, poate trimite **comenzi semnate** pe care telefonul principal (**dispozitivul principal**) le verifică, le confirmă și le execută, inclusiv administrarea unui **bolus de insulină** cu pompa dispozitivului principal.

Această pagină explică cum funcționează, cum se configurează și cum se folosește.

```{contents} Table of contents
:depth: 2
:local: true
```

```{admonition} Wording used on this page
:class: note
- **Dispozitivul principal** = telefonul **AAPS** principal, care deține pompa și rulează bucla (aplicația `full`).
- **Clientul** = un telefon cu **AAPSClient**, fără pompă, care urmărește dispozitivul principal și acum îl și *controlează*.
- Ambele telefoane trebuie să fie conectate la **același site Nightscout**. Toată comunicarea trece în continuare prin Nightscout: nu este nevoie de o conexiune directă între telefoane.
```

---

## Cum funcționează

```{admonition} Coming from AAPS v3?
:class: note
În **AAPS** v3, **AAPSClient** putea scrie în Nightscout doar tratamente nesemnate din care-portal și nu putea administra un bolus. Controlul de la distanță are acum nevoie de o [asociere](#client_master_master_setup) făcută o singură dată. Vedeți și [Ce s-a schimbat în AAPS v4](#v4changes-remote-control).
```

**AAPS** v4 folosește un canal dedicat **Client-Control**. Acesta merge tot prin site-ul dumneavoastră Nightscout (în colecția `settings`), dar fiecare mesaj este **semnat criptografic** cu un secret pe care îl cunosc doar cele două telefoane. Secretul este transmis o singură dată, în timpul **asocierii**, și este înlocuit cu unul nou imediat după aceea, deci nu circulă niciodată în text clar.

Principiul de bază este **dispozitivul principal decide**:

1. Clientul trimite o *intenție* („bolus 2 U”, „pornește scenariul Activitate fizică”, „setează această țintă temporară”…).
2. **Dispozitivul principal** recalculează și **limitează** acțiunea pe baza **propriilor** date actuale (profil, IOB, COB, ținta temporară curentă, pompă) și **redactează chiar el confirmarea** pe care o va vedea utilizatorul.
3. Clientul (sau ceasul) afișează textul de confirmare al **dispozitivului principal**; nu își creează niciodată propriul text.
4. După confirmare, dispozitivul principal **execută acțiunea o singură dată** și trimite rezultatul înapoi clientului.

Ce înseamnă acest lucru pentru dumneavoastră:

- **Comenzi semnate**: doar clienții pe care i-ați asociat pot trimite comenzi (secret de asociere și semnătură pentru fiecare client). Comenzile vechi sau retrimise sunt respinse.
- **Un rol pentru fiecare client**: dumneavoastră decideți ce poate face fiecare client, de la *Doar citire* la *Administrator*; vedeți [Rolurile clienților](#client-master-control-roles).
- **Bolus de insulină de pe un client**: dispozitivul principal îl administrează cu pompa sa, iar clientul afișează progresul administrării.
- **Dispozitivul principal decide**: limitează fiecare acțiune conform propriilor restricții și scrie confirmarea afișată pe client.
- **Numai clienții asociați schimbă terapia**: dispozitivul principal nu preia tratamente sau modificări introduse direct în Nightscout — vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode).
- **Fiecare client primește propriul cod de acces Nightscout**, cu doar drepturile de care are nevoie un client; vedeți [Codul de acces Nightscout propriu al clientului](#client-master-control-own-token).
- **Dispozitiv principal offline**: acțiunile sunt blocate, cu un mesaj clar.
- **Revocarea unui client** se face cu o singură apăsare (pentru fiecare client) sau puteți folosi comutatorul dispozitivului principal pentru a opri toți clienții.

Acțiuni care pot fi declanșate de pe un client: **bolus**, **carbohidrați / carbohidrați extinși (eCarbs)**, **țintă temporară** (setare și anulare), **schimbare de profil**, schimbarea **buclei / modului de funcționare**, **bazală temporară** (setare și anulare), **bolus extins** (setare și anulare), **selectarea insulinei** și **[scenarii](../DailyLifeWithAaps/Scenes.md)**. Un set de **preferințe** bidirecționale este de asemenea sincronizat între dispozitivul principal și clienți.

---

## Roluri și cerințe

```{admonition} Before you start
:class: important
- **Dispozitivul principal** rulează versiunea normală `full` a **AAPS** și este conectat la pompa dumneavoastră.
- **Dispozitivul principal** folosește **NSClientV3** cu Nightscout și afișează *conectat*. Dați-i un **cod de acces de administrator** al Nightscout: cu acesta, dispozitivul principal poate crea un cod de acces propriu pentru fiecare client și i-l poate afișa clientului ca cod QR.
- **Clientul** rulează **[AAPSClient](AapsClient.md)** (sau **AAPSClient2** / **AAPSClient3** pentru alți pacienți; vedeți [Despre AAPSClient, AAPSClient2 și AAPSClient3](#remotecontrol-aapsclient-versions)). Trebuie să folosească **același** Nightscout. Dacă îl configurați cu codul QR al dispozitivului principal, clientul primește de la acesta adresa și codul de acces Nightscout; în caz contrar, configurați mai întâi dumneavoastră **NSClientV3** pe el.
- Websockets sunt **obligatorii** pentru controlul de la distanță din **AAPSClient**, pe ambele telefoane. O comandă este validă doar câteva secunde: fără websockets, eșuează în loc să ajungă cu întârziere. Un client folosește întotdeauna un websocket. Dispozitivul principal folosește unul cât timp **Permiteți controlul clientului** este activat. Serverul (hostul) dumneavoastră Nightscout trebuie să accepte websockets.
```

Asocierea și sincronizarea sunt două lucruri diferite:

- **Sincronizarea** (datele: glicemie, tratamente, profil) se configurează ca înainte; vedeți [Sincronizare](#RemoteControl_aapsclient). Codul QR al dispozitivului principal o poate face în locul dumneavoastră pe client.
- **Asocierea** (controlul: canalul de comenzi semnate descris aici) este pasul nou de mai jos.

---

## Configurare

(client_master_master_setup)=
### 1. Pe dispozitivul principal: activați controlul și adăugați un client

Pe dispozitivul principal, deschideți ecranul **Gestionați** și alegeți **Clienți autorizați**.

Activați **Permiteți controlul clientului** (este **dezactivat** în mod implicit, și în [Modul simplu](#preferences-simple-mode)). Acesta este comutatorul de oprire al dispozitivului principal: cât timp este dezactivat, niciun client nu poate trimite comenzi, dar clienții asociați sunt păstrați, ca să îl puteți reactiva mai târziu. Același comutator se află și în setările NSClient, la **Control de la distanță**. Butonul **+** este afișat numai cât timp comutatorul este activat.

![Ecranul Clienți autorizați de pe dispozitivul principal](../images/v4/ClientMaster/authorized_clients_master.png)

Apăsați butonul **+** (jos, în dreapta) pentru a adăuga un client. În dialogul **Client nou**:

1. Introduceți un **nume de dispozitiv**, ca să îl puteți recunoaște în listă.
2. Alegeți **cum este configurat telefonul** (vedeți tabelul de mai jos).
3. Alegeți **[rolul](#client-master-control-roles)** lui. Nu este selectat nimic în locul dumneavoastră: rolul potrivit depinde de cine folosește telefonul.

![Dialogul Client nou pe dispozitivul principal: numele dispozitivului, cum este configurat telefonul și rolul său](../images/v4/ClientMaster/new_client_master.png)

| Metoda                             | Ce primește telefonul nou                                                                  | Folosiți-o când                                                                                                                |
| ---------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| **Cod QR: Nightscout și asociere** | adresa Nightscout, propriul cod de acces Nightscout și asocierea, printr-o singură scanare | telefonul nou are cameră: cea mai rapidă metodă, nu trebuie să tastați nimic                                                   |
| **Cod QR: doar Nightscout**        | adresa Nightscout și propriul cod de acces Nightscout, fără asociere                       | telefonul trebuie doar să **afișeze** date și să nu trimită niciodată comenzi                                                  |
| **PIN**                            | doar asocierea; păstrează setările Nightscout pe care le are deja                          | telefonul nu are cameră (sau dispozitivul principal nu poate crea coduri de acces); trebuie să fie deja conectat la Nightscout |

Cele două metode cu cod QR au nevoie de un **cod de acces de administrator** în setările **NSClientV3** ale dispozitivului principal, deoarece dispozitivul principal creează în Nightscout codul de acces al clientului. Fără el, opțiunile cu cod QR sunt afișate, dar nu pot fi alese, iar dialogul spune de ce; **PIN**-ul funcționează întotdeauna.

#### Cu un cod QR

Apăsați **OK**: dispozitivul principal creează codul de acces Nightscout al clientului și afișează un **cod QR**. Un cod care realizează și asocierea funcționează aproximativ **două minute**; ecranul numără invers și se închide singur după ce clientul s-a asociat. Scanați-l pe telefonul nou, așa cum este descris la [Pe client](#client_master_client_setup).

```{admonition} The QR code is a secret
:class: warning
Oricine vede codul QR poate citi Nightscout-ul dumneavoastră, iar un cod care asociază conține și asocierea. Arătați-l doar telefonului nou. **AAPS** blochează capturile de ecran cât timp codul este pe ecran.
```

![Ecranul cu codul QR al dispozitivului principal, cu numărătoarea inversă (codul este estompat)](../images/v4/ClientMaster/qr_code_master.png)

#### Cu un PIN

Apăsați **OK**: dispozitivul principal afișează un **PIN de asociere** din 8 cifre, în două grupuri de patru (de exemplu `1234 5678`). Acest PIN este **de unică folosință** și **expiră după aproximativ două minute**. La fel ca la codul QR, dispozitivul principal refuză un nume de client care se află deja în lista sa: fiecare client primește propriul cod de acces Nightscout, sub numele său.

![Ecranul de asociere al dispozitivului principal cu PIN-ul de unică folosință (PIN-ul afișat aici a expirat)](../images/v4/ClientMaster/pairing_pin_master.png)

```{admonition} The pairing PIN is a secret
:class: warning
PIN-ul protejează secretul de asociere care este schimbat prin Nightscout. Comunicați-l doar dispozitivului pe care îl asociați, nu îl publicați și lăsați-l să expire dacă nu îl folosiți. Puteți genera oricând un PIN nou apăsând din nou pe **+**.
```

(client_master_client_setup)=
### 2. Pe client: asocierea cu dispozitivul principal

#### Scanarea codului QR

Puteți scana codul QR al dispozitivului principal în două locuri:

- în **Asistentul de configurare** al clientului, la pasul „**Configurare de pe dispozitivul principal**”, care vine înaintea pasului Nightscout. O singură scanare configurează apoi Nightscout și, cu un cod care asociază, și asocierea, deci configurarea este terminată: asistentul se închide și se deschide ecranul principal;
- oricând mai târziu, din **Gestionați → Asociați cu dispozitivul principal → Scanați codul QR**.

Prima dată, **AAPSClient** cere permisiunea pentru **cameră**. Dacă o refuzați, ecranul spune că este necesară camera, iar o puteți permite cu **Încercați din nou** sau puteți asocia cu PIN-ul.

Îndreptați camera spre cod. Clientul arată ce face codul (adresa Nightscout și, pentru un cod care asociază, dispozitivul principal cu care se asociază) și întreabă „**Folosiți acest cod?**”. Apăsați **Folosiți**: clientul activează **NSClientV3** și își înlocuiește adresa Nightscout și codul de acces (token) cu cele din codul QR. Un cod care asociază asociază și telefonul; acesta îl salută pe dispozitivul principal imediat ce s-a conectat la Nightscout.

![Pasul „Configurare de pe dispozitivul principal” din asistentul clientului](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

```{admonition} Scanning is available on Android
:class: note
Un computer fără cameră: folosiți acolo PIN-ul.
```

#### Introducerea PIN-ului

Pe client, deschideți **Gestionați → Asociați cu dispozitivul principal** (sau pasul din asistent **Asociați cu dispozitivul principal**, după pasul Nightscout), **introduceți PIN-ul din 8 cifre** afișat pe dispozitivul principal și apăsați **Asociați**. Clientul folosește PIN-ul pentru a prelua în siguranță oferta de asociere prin Nightscout, apoi întreabă „**Asociați cu acest dispozitiv principal?**” și afișează identificatorul dispozitivului principal. Apăsați **Asociați** pentru a confirma (pentru o captură de ecran, vedeți [Asocierea cu dispozitivul principal](#aapsclient-pairing-with-the-master)).

![Ecranul de asociere cu dispozitivul principal pe client, înainte de asociere: introduceți aici PIN-ul](../images/v4/ClientMaster/pair_with_master_unpaired.png)

#### După asociere

După ce un client este asociat, trimite un **Hello** dispozitivului principal și apare în lista **Clienți autorizați** a dispozitivului principal ca **Activ**, cu ora „*văzut ultima dată*”. Clientul își cunoaște [rolul](#client-master-control-roles) din asociere, deci afișează imediat butoanele potrivite. O asociere făcută în Asistentul de configurare încheie asistentul. În același pas, cele două telefoane înlocuiesc secretul de asociere cu unul nou, care nu a circulat niciodată (vedeți [Note de securitate](#client-master-control-security)), iar un client configurat cu PIN primește propriul cod de acces Nightscout (vedeți [Codul de acces Nightscout propriu al clientului](#client-master-control-own-token)). Un client poate fi asociat cu **un singur** dispozitiv principal la un moment dat; pentru a-l asocia cu alt dispozitiv principal, **dezasociați**-l mai întâi.

![Ecranul de asociere cu dispozitivul principal pe client (stare deja asociată)](../images/v4/ClientMaster/pair_with_master_client.png)

### 3. Gestionarea clienților

Din ecranul **Clienți autorizați** al dispozitivului principal puteți oricând:

- **Să schimbați rolul** unui client cu ajutorul rândului de patru butoane de sub numele său. Noul rol se aplică imediat, fără o nouă asociere.
- **Să vedeți cu ce cod de acces Nightscout** scrie un client: „*Cod de acces Nightscout propriu*” este ceea ce doriți. O linie roșie „*Folosește codul de acces Nightscout …, care are mai multe drepturi decât îi trebuie unui client*” înseamnă că clientul folosește încă un cod de acces cu mai multe drepturi, de obicei codul dumneavoastră de administrator; vedeți [Codul de acces Nightscout propriu al clientului](#client-master-control-own-token).
- **Să revocați** un singur client: apăsați pictograma **coș de gunoi** de lângă el. Clientul nu mai poate trimite comenzi până când este asociat din nou. Și propriul său cod de acces Nightscout este șters, deci nici nu mai poate citi Nightscout-ul dumneavoastră.
- **Să opriți tot controlul** fără a pierde asocierile: dezactivați **Permiteți controlul clientului**.

Telefoanele configurate cu **Cod QR: doar Nightscout** sunt listate sub clienți, la „**Doar citire Nightscout**”. Pentru fiecare dintre ele puteți afișa din nou codul QR (pentru a configura din nou același telefon) sau puteți șterge codul de acces, ceea ce încheie accesul său la Nightscout.

![Clienți autorizați cu un client asociat (butoane de rol, cod de acces Nightscout propriu) și un telefon la Doar citire Nightscout](../images/v4/ClientMaster/authorized_clients_roles.png)

---

(client-master-control-roles)=
## Rolurile clienților

Fiecare client asociat are un **rol**. Dispozitivul principal îl verifică pentru fiecare comandă, iar clientul afișează doar ce permite rolul său. Un rol nou se aplică imediat, fără o nouă asociere. Rolurile se adaugă unul peste altul: fiecare poate face tot ce poate face cel dinaintea lui.

| Rol               | Clientul poate                                                                                                                                                                                                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Doar citire**   | doar să afișeze date. Rămâne asociat, deci este gata când îi dați un rol mai înalt.                                                                                                                                                                                                   |
| **Mese**          | să administreze un bolus, să folosească asistentul de bolusare și Asistentul Rapid, să introducă carbohidrați și să oprească un bolus în desfășurare. Carbohidrații introduși aici pot face bucla să administreze mai multă insulină.                                                 |
| **Îngrijitor**    | să facă tot ce face un utilizator în **AAPS**: ținte temporare, schimbări de profil și de insulină, modul buclei, bazală temporară, bolus extins, scenarii, evenimente Careportal, calibrări, lista de alimente și eliminarea înregistrărilor. Nu poate schimba setări sau presetări. |
| **Administrator** | să facă orice, inclusiv setări și presetări (Asistent Rapid, presetări de ținte temporare, scenarii, profiluri, automatizare, insulină).                                                                                                                                              |

**(i)** din partea de sus a ecranului **Clienți autorizați** arată aceeași explicație. Pe client, **Gestionați → Asociați cu dispozitivul principal** arată rolul propriu al telefonului.

---

(client-master-control-hardened-mode)=
## Ce preia dispozitivul principal din Nightscout

Dispozitivul principal preia modificări numai de la clienții asociați. **Nu** preia tratamente, ținte temporare, modificări de profil, schimbări ale modului de funcționare sau ștergeri făcute direct în Nightscout, de exemplu pe site-ul Nightscout sau în alte aplicații. Până la **AAPS** 4.0.1 acest lucru se numea **mod securizat** și era activ numai cât timp **Permiteți controlul clientului** era activat. De la **AAPS** 4.0.2 este singurul mod în care funcționează dispozitivul principal, deci nu există setări pentru el.

- Dispozitivul principal **încarcă** întotdeauna toate datele sale în Nightscout, inclusiv glicemia.
- Dacă dispozitivul principal își primește **glicemia din Nightscout** (sursa de glicemie **NSClient**), preia glicemia de acolo, dar nu și calibrările.
- Preia lista de **alimente** din Nightscout și încarcă propriile modificări de alimente. Este singurul telefon care scrie alimente în Nightscout: un client asociat modifică alimentele prin dispozitivul principal. Un aliment șters direct în Nightscout poate rămâne pe dispozitivul principal, așa că eliminați alimentele în **AAPS**. Vedeți [Alimentele sunt partajate prin Nightscout](#v4changes-food-sync).
- Pentru a încărca istoricul pe un dispozitiv principal **nou**, folosiți **Sincronizare completă** în **NSClientV3**. Aceasta preia numai datele pe care le-a scris un dispozitiv principal **AAPS**: glicemie, tratamente și profiluri. Nightscout știe ce cod de acces (token) a scris fiecare înregistrare, iar dispozitivul principal caută codurile de acces care au scris date de pompă. Datele din alte aplicații nu sunt preluate și nici datele salvate prin vechiul Nightscout API v1 (de exemplu un profil salvat în editorul de profil Nightscout).
- Dacă aveți nevoie de tot ce este în Nightscout, puneți un fișier gol numit `full_sync_all` (fără extensie) în subdosarul `extra` al dosarului AAPS (de obicei `AAPS/extra`), apoi porniți **Sincronizare completă**. Această singură sincronizare completă preia totul, iar **AAPS** șterge fișierul. Nu este nevoie să reporniți **AAPS**.
- Dispozitivul principal păstrează un **websocket** deschis numai cât timp **Permiteți controlul clientului** este activat sau își primește glicemia din Nightscout. Altfel verifică Nightscout la fiecare 5 minute, iar alarmele și anunțurile Nightscout nu sunt afișate în **AAPS**.
- [Comenzi prin mesaje SMS](SMSCommands.md) nu sunt afectate.

Un client preia totul din Nightscout, ca înainte. Un client neasociat doar afișează datele. Un client asociat schimbă ceva pe dispozitivul principal numai cu comenzi semnate.

```{admonition} Why
:class: note
Tot ce trimite un client asociat este semnat, verificat și confirmat de dispozitivul principal. Un tratament introdus pe site-ul Nightscout nu este: oricine are drept de scriere în Nightscout-ul dumneavoastră l-ar putea adăuga. Astfel, numai comenzile semnate pot schimba ce face dispozitivul principal.
```

---

(client-master-control-own-token)=
## Codul de acces Nightscout propriu al clientului

Un client nu are nevoie de un cod de acces de administrator. Doar citește Nightscout-ul dumneavoastră și își trimite prin el comenzile către dispozitivul principal; el nu încarcă nimic. De aceea dispozitivul principal dă fiecărui client un cod de acces Nightscout propriu, cu doar aceste drepturi:

- să citească tot,
- să scrie în colecția `settings`, canalul către dispozitivul principal,
- să amâne alarmele Nightscout.

Codul de acces aparține unui rol Nightscout numit **`aaps-client`**, pe care dispozitivul principal îl creează prima dată când are nevoie de el. Puteți vedea rolul și codurile de acces (numite `aaps-` și numele clientului) în **Admin tools** de pe site-ul dumneavoastră Nightscout. Dacă rolul este schimbat acolo, dispozitivul principal îl readuce la forma corectă data viitoare când creează un cod de acces sau când deschideți **Clienți autorizați**.

Cum primește un client codul de acces:

- **Configurat cu un cod QR**: codul de acces se află în cod.
- **Asociat cu PIN** (sau asociat înainte să existe această funcție): după asociere, dispozitivul principal îi trimite clientului propriul cod de acces prin canalul asociat, criptat. Clientul verifică mai întâi că o autentificare cu acesta funcționează, apoi îl folosește în locul codului de acces pe care îl avea. Pentru aceasta este nevoie de un cod de acces de administrator pe dispozitivul principal; fără el, clientul își păstrează codul, iar cardul său de pe dispozitivul principal afișează linia roșie.

**Un client își păstrează propriul cod de acces.** După ce dispozitivul principal a văzut un client scriind cu propriul cod de acces, preia comenzile acelui client doar cu acel cod. O comandă scrisă cu alt cod de acces (de exemplu un cod de administrator introdus ulterior în client sau codul altui client) este refuzată, chiar dacă clientul este asociat, iar clientul afișează „*Dispozitivul principal a refuzat-o: acest telefon scrie în Nightscout cu alt cod de acces decât cel propriu*”. Cardul său de pe dispozitivul principal spune asta în roșu. Clientul apare în continuare ca online, ca să puteți vedea ce nu este în regulă. Pentru a remedia, eliminați clientul de pe dispozitivul principal și adăugați-l din nou.

Dispozitivul principal nu șterge și nu schimbă niciodată un cod de acces Nightscout pe care nu l-a creat el (unul cu alte roluri decât `aaps-client`): acelea sunt ale dumneavoastră. Șterge codul de acces propriu al unui client când eliminați clientul.

---

## Folosirea controlului de la distanță

### Declanșarea unei acțiuni de pe client

Folosiți clientul exact ca pe telefonul principal: deschideți **Carbohidrați**, **Insulină**, **Țintă temporară**, **Profil**, **Scenarii**, foaia **Gestionați** etc. și completați valorile.

Când confirmați, clientul afișează scurt **„Se contactează dispozitivul principal…”**, **dispozitivul principal** calculează și limitează acțiunea, iar clientul afișează apoi **confirmarea proprie a dispozitivului principal**: exact aceleași rânduri, valori și culori pe care dispozitivul principal le-ar afișa pe propriul ecran. Verificați-le și apăsați **OK** pentru a continua.

![O confirmare de scenariu redactată de dispozitivul principal și afișată pe client](../images/v4/ClientMaster/confirmation_master_authored.png)

Același lucru se aplică și unei simple introduceri de carbohidrați: cantitatea afișată pentru confirmare este cea calculată de dispozitivul principal:

![Confirmare de carbohidrați redactată de dispozitivul principal](../images/v4/ClientMaster/carbs_confirmation_client.png)

După ce confirmați, dispozitivul principal execută acțiunea o singură dată, iar rezultatul este afișat înapoi pe client.

### Bolus de insulină de pe un client

Aceasta este principala capacitate nouă din v4. Un bolus pornit de pe un client este **administrat de dispozitivul principal cu pompa sa**; dispozitivul principal îl limitează conform propriilor restricții, iar clientul afișează **progresul administrării în timp real** cât timp rulează (și o alarmă dacă pompa raportează o defecțiune).

```{admonition} Boluses are always confirmed and capped on the master
:class: note
Un client nu decide niciodată singur cantitatea administrată. Dispozitivul principal o recalculează și o limitează, dumneavoastră confirmați cantitatea stabilită de dispozitivul principal și abia apoi este administrată.
```

(clientmastercontrol-when-the-master-is-offline)=
### Când dispozitivul principal este offline

Dacă dispozitivul principal nu poate fi contactat (telefonul lui este oprit sau în repaus, nu este conectat la Nightscout sau websockets sunt căzute), acțiunile de control de pe client sunt **blocate înainte de a se trimite ceva**, iar primiți un mesaj clar. Nimic nu este aplicat pe jumătate.

![Mesajul clientului când dispozitivul principal este offline](../images/v4/ClientMaster/master_offline_error.png)

Clientul verifică automat din nou dacă dispozitivul principal poate fi contactat și reactivează controlul imediat ce acesta este din nou online.

(clientmastercontrol-wear-os-on-a-client)=

### Wear OS (ceas) pe un client

Un ceas asociat cu un telefon **client** își transmite acțiunile prin client către dispozitivul principal (ceas → client → dispozitiv principal). Ceasul afișează rândurile de confirmare ale **dispozitivului principal** și rezultatul real, la fel ca telefonul. Configurarea ceasului nu s-a schimbat; vedeți [Configurarea AAPS pe ceasul dumneavoastră Wear OS](../WearOS/WearOsSmartwatch.md).


<!-- 📷 SCREENSHOT NEEDED (optional): watch confirmation screen relayed from the master,
     and/or the "Contacting master" state on the watch. Requires a paired Wear OS device. -->

---

(client-master-config-prefs)=
## Schimbarea configurației și a preferințelor

Asocierea face mai mult decât să transmită acțiuni singulare: ține aliniate între dispozitivul principal și clienții săi și **configurația**, și multe dintre **preferințe**.

### Configurație (ce pluginuri sunt active)

**Pluginurile** active (algoritmul APS, sensibilitatea, netezirea, …) se aleg pe **dispozitivul principal** și sunt **oglindite** pe fiecare client asociat. Pe un client, aceste selecții sunt marcate cu o mică **pictogramă de telefon mobil** în ecranul [Configurație](#configuration_sync_icon): le schimbați pe dispozitivul principal, iar clienții le urmează automat, și invers.

Pe un client, pictograma de telefon mobil apare la *Netezire*, *Calibrare*, *Detectare sensibilitate* și *APS* (sincronizate de la dispozitivul principal), dar nu la *Comunicare*:

![Lista Configurație pe un client: pictograma de telefon mobil marchează categoriile sincronizate cu dispozitivul principal](../images/v4/ClientMaster/configuration_client.png)

Detaliile de conexiune care sunt unice pentru fiecare dispozitiv, mai ales **adresa Nightscout / codul de acces al NSClient**, *nu* sunt sincronizate. Fiecare telefon o are pe a lui; pe un client provin din codul QR al dispozitivului principal sau le setați dumneavoastră.

### Profiluri

**Lista de profiluri** este de asemenea sincronizată între dispozitivul principal și clienții săi asociați. Pe un client asociat, **Gestionați → Profil** arată aceleași profiluri ca dispozitivul principal; puteți **edita** un profil sau puteți **activa** unul și, ca la orice altă comandă, schimbarea este trimisă **dispozitivului principal**, aplicată acolo și sincronizată înapoi.

Prima dată când activați un profil pe un client instalat recent, clientul poate afișa „*Nu este încă folosită nicio insulină*” și vă poate cere să **selectați insulina**. Alegeți insulina care este activă pe dispozitivul principal (o arată **Gestionați → Setări insulină** pe dispozitivul principal).

Pe un client care **nu este asociat**, ecranul Profil este în continuare disponibil, dar **numai pentru vizualizare**: clientul afișează profilurile pe care le primește prin Nightscout (are nevoie de ele pentru propriile calcule), dar nu există buton de editare sau de activare, deoarece nu există un dispozitiv principal căruia să i se trimită schimbarea.

### Preferințe

Un set de **preferințe** este **bidirecțional**: le puteți schimba pe **dispozitivul principal sau pe un client asociat**, iar schimbarea este sincronizată cu cealaltă parte. Când schimbați o astfel de preferință pe un client, aceasta este trimisă dispozitivului principal prin canalul semnat, aplicată acolo, iar valoarea autoritară este trimisă înapoi, deci ceea ce vedeți pe client este întotdeauna ceea ce a salvat dispozitivul principal. Dacă aceeași preferință este schimbată pe două dispozitive aproape în același timp, **câștigă modificarea cea mai recentă**. Pentru o setare cu cursor, valoarea nouă este trimisă când ridicați degetul.

În setări, aceeași mică **pictogramă de telefon mobil** marchează preferințele individuale care sunt sincronizate. În exemplul de mai jos, *Limită de absorbție* este sincronizată (pictograma de telefon mobil), în timp ce setările fără pictogramă sunt locale dispozitivului:

![Setările unui plugin: pictograma de telefon mobil marchează preferințele sincronizate](../images/v4/ClientMaster/preferences_synced_icon.png)

```{admonition} The master must be online to change synced settings from a client
:class: note
Deoarece dispozitivul principal este autoritatea pentru valoarea salvată, editarea unui element de configurație controlat de dispozitivul principal sau a unei preferințe bidirecționale de pe un client cere ca dispozitivul principal să poată fi **contactat**. Când dispozitivul principal este offline, aceste comenzi sunt dezactivate pe client (vedeți [Când dispozitivul principal este offline](#clientmastercontrol-when-the-master-is-offline)).
```

---

(client-master-control-security)=
## Note de securitate

```{admonition} How the channel is protected
:class: tip
- **Secretul de asociere**: dispozitivul principal îl transmite clientului o singură dată, protejat de PIN într-un document Nightscout sau în interiorul codului QR, iar ambele îl salvează criptat.
- **Un secret nou imediat după asociere**: primul mesaj al clientului după asociere pornește un schimb de chei și, de atunci, ambele telefoane folosesc un secret care nu a circulat niciodată. Un secret pe care l-ar fi putut vedea cineva (un cod QR fotografiat, o ofertă PIN citită din Nightscout) nu mai este util după aceea. Telefoanele asociate înainte să existe această funcție fac același lucru o dată, după actualizare.
- **Fiecare comandă este semnată** (HMAC). Dispozitivul principal respinge orice a cărei semnătură nu corespunde unui client asociat.
- **Retrimiterea este împiedicată** printr-un contor monoton pentru fiecare client, iar fiecare comandă **expiră** după o scurtă durată de viață.
- **Drepturi minime în Nightscout**: fiecare client are [propriul cod de acces Nightscout](#client-master-control-own-token), care poate doar să citească și să scrie în canalul de control al clientului. După ce clientul l-a folosit, dispozitivul principal preia comenzile lui doar cu acel cod. Eliminarea clientului îl șterge.
- **Numai modificări semnate**: dispozitivul principal ignoră modificările de terapie introduse direct în Nightscout (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)).
- **Dispozitivul principal semnează ce partajează**: setările, lista de clienți și semnalul „dispozitivul principal este activ”, pe care dispozitivul principal le pune în Nightscout pentru clienții săi, poartă semnătura dispozitivului principal. Un client le preia doar când semnătura este a dispozitivului principal, deci codul de acces al altui client nu le poate schimba. Clientul află cheia dispozitivului principal când se asociază sau din codul QR, pentru un telefon care doar citește Nightscout. Un document refuzat apare în jurnalul NSClient ca „*✕ SETTINGS … refused*”.
- **Rămâneți în control**: dați fiecărui client [rolul](#client-master-control-roles) de care are nevoie, revocați un client cu o singură apăsare sau dezactivați totul cu **Permiteți controlul clientului**.
```

```{admonition} After restoring a backup
:class: warning
Dacă un client este restaurat dintr-o copie de rezervă care întoarce înapoi contorul său de comenzi, dispozitivul principal va respinge următoarele lui comenzi ca retrimise. Pur și simplu **dezasociați și asociați din nou** pentru a remedia.
```

---

(client-master-control-troubleshooting)=

## Depanare

Pentru probleme cu Nightscout / sincronizarea, vedeți mai întâi [Depanare NSClient](../GettingHelp/TroubleshootingNsClient.md).

### Asociere

**Opțiunile cu cod QR nu pot fi alese în dialogul Client nou**

Dialogul spune de ce:

- *Nu este un cod de administrator*: dați dispozitivului principal un cod de acces de administrator al Nightscout sau adăugați clientul cu **PIN**.
- *Neconectat*: așteptați până când dispozitivul principal afișează *conectat* în **NSClientV3**.

**„Nightscout are deja un cod de acces cu acest nume și cu alte drepturi”**

Unul dintre propriile dumneavoastră coduri de acces Nightscout se numește `aaps-` și acest nume. Alegeți alt nume pentru client.

**„Un client cu acest nume este deja în listă”**

Alegeți alt nume sau eliminați mai întâi acel client.

**Clientul spune „Acest cod este de la o altă versiune AAPS”**

Dispozitivul principal și clientul trebuie să ruleze **aceeași** versiune de **AAPS**. Actualizați-l pe cel mai vechi.

**Clientul spune „Acest cod a expirat”**

Un cod care asociază funcționează aproximativ două minute. Adăugați din nou clientul pe dispozitivul principal pentru a obține un cod nou.

**Clientul spune „Acest telefon este deja asociat”**

Dezasociați-l mai întâi (**Gestionați → Asociați cu dispozitivul principal → Dezasociați**), apoi scanați din nou. Un cod **doar Nightscout** funcționează și pe un telefon asociat.

**Asocierea este anulată cu „Secretul de asociere nu a putut fi salvat”**

Nu s-a schimbat nimic. Porniți din nou asocierea. Dacă nu reușește în continuare, reporniți **AAPSClient** și încercați încă o dată.

**Clientul spune că nu este asociat**

Asociați din nou din **Gestionați → Asociați cu dispozitivul principal**. Verificați dacă clientul este **Activ** în lista **Clienți autorizați** a dispozitivului principal.

**Nu se întâmplă nimic după asociere**

Verificați că **Permiteți controlul clientului** este ACTIVAT pe dispozitivul principal și că dispozitivul principal este conectat la Nightscout.

### Comenzi

**Clientul spune că dispozitivul principal este offline sau comenzile nu reușesc**

Verificați dacă:

- telefonul principal nu este în repaus și **AAPS** rulează,
- ambele telefoane sunt conectate în **NSClientV3** la același site Nightscout,
- **Permiteți controlul clientului** este activat pe dispozitivul principal: numai atunci dispozitivul principal păstrează un websocket deschis.

Websockets sunt **obligatorii** pentru controlul de la distanță din **AAPSClient**. Dacă conexiunea websocket se întrerupe mereu, controlul de la distanță nu funcționează. Vedeți [Depanare NSClient](../GettingHelp/TroubleshootingNsClient.md).

**Dispozitivul principal refuză o comandă**

Dispozitivul principal verifică din nou fiecare comandă față de starea sa actuală: de exemplu, profilul ales nu mai există sau tipul pompei nu se potrivește. Verificați pe dispozitivul principal.

**Tratamentele introduse pe site-ul Nightscout nu sunt aplicate**

Acest lucru este de așteptat: dispozitivul principal nu preia modificări din Nightscout (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)). Introduceți-le în schimb pe un client asociat.

### Coduri de acces și setări Nightscout

**Clientul spune „Dispozitivul principal a refuzat-o: acest telefon scrie în Nightscout cu alt cod de acces decât cel propriu”**

Clientul a folosit înainte propriul cod de acces Nightscout și acum scrie cu altul, de exemplu după ce un cod de acces a fost introdus în setările sale Nightscout. Eliminați clientul de pe dispozitivul principal și adăugați-l din nou (vedeți [Codul de acces Nightscout propriu al clientului](#client-master-control-own-token)).

**Cardul clientului afișează în roșu „Folosește codul de acces Nightscout …”**

Clientul scrie în continuare cu un cod de acces care are mai multe drepturi decât îi trebuie. Dispozitivul principal îi trimite clientului, după asociere, codul de acces propriu al clientului, dar numai dacă dispozitivul principal are un cod de acces de administrator. Verificați codul de acces al dispozitivului principal sau configurați din nou clientul cu un cod QR.

**Jurnalul NSClient de pe client afișează „✕ SETTINGS … refused”, iar setările lui nu mai urmează dispozitivul principal**

Altcineva a scris documentul de setări al dispozitivului principal sau dispozitivul principal are o cheie nouă (de exemplu după ce datele lui au fost șterse). Un client asociat preia singur noua cheie data viitoare când se conectează la Nightscout. Un telefon care doar citește Nightscout are nevoie din nou de codul QR al dispozitivului principal (**Doar citire Nightscout → afișați codul**).

**Un client nu mai poate citi Nightscout**

Codul său de acces a fost șters, de exemplu pentru că clientul a fost eliminat pe dispozitivul principal. Adăugați-l din nou.

---


<!-- =====================================================================
     SCREENSHOTS STILL TO ADD:
       1. (optional) Wear OS confirmation relayed from the master
     Already included:
       - authorized_clients_master.png       (master: Allow client control, client card, + button)
       - authorized_clients_roles.png        (master: client card with roles, Read Nightscout only section)
       - new_client_master.png               (master: New client dialog, three ways and role row)
       - qr_code_master.png                  (master: pairing QR code with countdown, code blurred; console screenshot)
       - aapsclient_wizard_from_master.png   (client: Set up from the master wizard step)
       - pair_with_master_unpaired.png       (client: pairing screen, unpaired PIN entry)
       - pairing_pin_master.png              (master: one-time pairing PIN — expired demo PIN)
       - pair_with_master_client.png         (client: pairing screen, paired state)
       - confirmation_master_authored.png    (client: master-authored scene confirmation)
       - carbs_confirmation_client.png       (client: master-authored carbs confirmation)
       - master_offline_error.png            (client: master-offline message)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
