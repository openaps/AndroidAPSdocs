# Asistent de configurare AAPS

```{contents} In this page
:backlinks: entry
:depth: 2
```

Când porniți **AAPS** pentru prima dată, sunteți ghidat de „**Asistentul de configurare**”, pentru a stabili rapid, dintr-o singură trecere, toate configurările de bază ale aplicației. **Asistentul de configurare** vă ghidează pas cu pas, pentru a nu uita ceva esențial. De exemplu, **setările de permisiuni** sunt fundamentale pentru configurarea corectă a **AAPS**.

Totuși, nu este obligatoriu să configurați totul complet la prima rulare a **Asistentului de configurare**; puteți ieși cu ușurință din asistent și vă puteți întoarce la el mai târziu. După **Asistentul de configurare** există trei căi pentru a optimiza sau a schimba în continuare configurația. Acestea vor fi explicate în următoarea secțiune. Așa că este în regulă dacă săriți peste câteva puncte în asistentul de configurare, le puteți configura mai târziu.

În timpul și imediat după utilizarea **Asistentului de configurare**, este posibil să nu observați schimbări importante în **AAPS**. Pentru a activa bucla **AAPS**, trebuie să parcurgeți **Obiectivele**, care activează funcție după funcție. Veți începe **Obiectivul 1** la sfârșitul Asistentului de configurare. Dumneavoastră sunteți stăpânul **AAPS**, nu invers.

```{admonition} Preview Objectives
:class: note
Dacă doriți să cunoașteți structura obiectivelor, citiți [Obiective](../SettingUpAaps/CompletingTheObjectives.md), dar apoi reveniți aici pentru a rula mai întâi Asistentul de configurare.

```

Din experiența anterioară, știm că cei care încep își pun adesea presiune pentru a configura **AAPS** cât mai repede, ceea ce poate duce la frustrare, deoarece curba de învățare este mare.

Așadar, luați-vă timp pentru a vă configura bucla; beneficiile unei bucle **AAPS** care funcționează bine sunt uriașe.

```{admonition} Ask for Help
:class: nota
Dacă există o eroare în documentație sau aveți o idee mai bună despre cum se poate explica ceva, puteți cere ajutor din partea comunității așa cum este explicat la [Conectați-vă cu alți utilizatori](../GettingHelp/WhereCanIGetHelp.md).
```
## Mesaj de întâmpinare

Când se deschide Asistentul de configurare, vă întâmpină cu un scurt mesaj de bun venit și afișează imediat un panou „**Permisiuni necesare**” în partea de jos a ecranului (vedeți secțiunea următoare).

După ce ați acordat permisiunile, panoul se închide, iar ecranul de bun venit afișează un buton „**Următor**”. Apăsați „**URMĂTOR**” pentru a continua:

![Bine ați venit](../images/setup-wizard/Wizard-Welcome.png)

## Permisiunile necesare

**AAPS** are nevoie de câteva permisiuni pentru a funcționa corect. Asistentul le grupează într-un singur panou „**Permisiuni necesare**”, fiecare cu propriul buton „**Acordați**”. Acordați-le una câte una — pictograma de lângă fiecare element se transformă într-o bifă când este gata.

![Permisiuni](../images/setup-wizard/Wizard-Permissions.png)

### Optimizarea bateriei

Consumul bateriei pe telefoanele inteligente este o problemă, deoarece performanța bateriilor este încă destul de limitată. Din acest motiv, sistemul de operare Android de pe telefonul dumneavoastră este restrictiv în privința permiterii aplicațiilor să ruleze și să consume timp de procesor și, implicit, energia bateriei.

Totuși, **AAPS** trebuie să ruleze regulat, _de exemplu_ pentru a primi valorile glicemiei la fiecare câteva minute și apoi pentru a aplica algoritmul care decide cum să gestioneze nivelul glicemiei, pe baza specificațiilor dumneavoastră. Prin urmare, trebuie exclusă de la optimizarea bateriei.

Apăsați „**Acordați**” lângă „**Optimizarea bateriei**”, apoi selectați „**Permiteți**” în dialogul „Permiteți aplicației să ruleze mereu în fundal?”:

![Permiteți rularea în fundal](../images/setup-wizard/Wizard-Permissions-Battery.png)

(SetupWizard-StoragePermission)=

### Dosar AAPS

**AAPS** trebuie să-și stocheze setările și informațiile de jurnal în spațiul de stocare permanent al telefonului dumneavoastră inteligent. Stocarea permanentă înseamnă că va fi disponibilă chiar și după repornirea telefonului dumneavoastră inteligent. Alte informații se pierd, deoarece nu sunt salvate în spațiul de stocare permanent.

Apăsați „**Acordați**” lângă „**Dosar AAPS**”. Se deschide sistemul de fișiere al telefonului și puteți alege unde stochează **AAPS** informațiile sale.

```{tip}
Se recomandă alegerea dosarului implicit AAPS.</br>
**Nu** selectați un subdosar al AAPS.
```

Dosarul implicit este **AAPS**, dar puteți folosi orice alt dosar dedicat, la alegere. Creați dosarul, dacă este necesar, intrați în el și alegeți „**UTILIZAȚI ACEST DOSAR**”:

![Selectați dosarul](../images/setup-wizard/Wizard-Permissions-Directory.png)

Confirmați cu „**PERMITEȚI**” că doriți să acordați **AAPS** acces la dosarul selectat:

![Permiteți accesul la dosar](../images/setup-wizard/Wizard-Permissions-Directory-Allow.png)

### Notificări

Android necesită permisiuni speciale pentru aplicații dacă acestea doresc să vă trimită notificări.

Deși este util să dezactivați notificările, _de exemplu_ de la aplicațiile de socializare, este esențial să permiteți **AAPS** să vă trimită notificări.

Apăsați „**Acordați**” lângă „**Notificări**” și selectați „**Permiteți**” în solicitarea sistemului:

![Permiteți notificările](../images/setup-wizard/Wizard-Permissions-Notifications.png)

### Alarme și mementouri

Pe **Android 14 și mai nou**, **AAPS** are nevoie de permisiunea „**Alarme și mementouri**”, astfel încât alarmele să poată activa ecranul cât timp **AAPS** rulează în fundal și mementourile (de exemplu dintr-o **Automatizare**) să sune la timp.

Acest element este afișat doar cât timp este necesar. După ce **AAPS** este exclus de la optimizarea bateriei (vedeți mai sus), Android acordă automat alarmele exacte, iar elementul dispare. Dacă mai apare în listă, apăsați „**Acordați**” lângă „**Alarme și mementouri**”. Se deschide un ecran de setări de sistem pentru **AAPS**; activați comutatorul și reveniți la **AAPS**. Pe Android 13 și mai vechi, acest element nu apare și nu trebuie să faceți nimic.

Când toate permisiunile afișează o bifă (trei, sau patru pe Android 14 și mai nou), panoul „**Permisiuni necesare**” se închide singur și puteți apăsa „**URMĂTOR**” pe ecranul de bun venit pentru a continua.

(setup-wizard-bluetooth-battery-optimisation)=
### Optimizarea bateriei pentru Bluetooth

```{admonition} Extra Android setting, not part of the Wizard
:class: note
Ceea ce urmează este o configurare suplimentară a Android, făcută în afara Asistentului de configurare. Nu este unul dintre butoanele „Acordați” de mai sus, dar este important pentru o conexiune fiabilă cu pompa.
```

Versiunile mai noi de Android au adăugat optimizarea bateriei și pentru aplicația de sistem Bluetooth.

Pe lângă dezactivarea optimizării bateriei pentru **AAPS**, probabil va trebui să o dezactivați și pentru aplicația de sistem Bluetooth. Dacă nu faceți acest lucru, pot apărea întreruperi ale conexiunii cu pompa și alte probleme.

***NOTĂ: Documentația xDrip explică cum se face acest lucru aici: [documentația xDrip](https://navid200.github.io/xDrip/docs/BluetoothBatteryOpt.html)***

Urmați acești pași pe Android 16; alte versiuni diferă ușor față de capturile de ecran furnizate:

1. Deschideți setările Android, căutați **Aplicații** și deschideți setările pentru aplicații.

   ![settings_apps](../images/setup-wizard/settings_apps.png)

2. Veți vedea setările aplicațiilor, dar trebuie să le extindeți pentru a vedea toate aplicațiile; apăsați **Afișați toate aplicațiile** pentru a extinde.

   ![settings_apps](../images/setup-wizard/apps_not_expanded.png)

3. Deoarece aplicația Bluetooth este o aplicație de sistem, este ascunsă implicit, deci trebuie să afișăm aplicațiile de sistem. Apăsați pe cele **trei puncte** (⋮) din dreapta sus (1). Apoi apăsați **Afișați sistemul** (2).

   ![settings_apps](../images/setup-wizard/show_system.png)

4. Căutați aplicația `Bluetooth` și apăsați pe `Bluetooth` și/sau pe `Legacy Bluetooth`; dacă sunt prezente ambele, urmați procedura pentru amândouă.

   ***NOTĂ: Puteți ignora fără probleme `Bluetooth MIDI Service`, deoarece nu este folosit de AAPS***

   ![settings_apps_1](../images/setup-wizard/apps_search_blue_13-14.png)    ![settings_apps_2](../images/setup-wizard/apps_search_blue_12.png)    ![settings_apps_3](../images/setup-wizard/apps_search_blue_15.png)

   1. Pe Android 12 apăsați pe `Battery` (Baterie), pe Android 13+ apăsați pe `App battery usage` (Utilizarea bateriei de către aplicație).

   ![settings_apps_16](../images/setup-wizard/app_bluetooth.png)   ![settings_apps_12](../images/setup-wizard/app_bluetooth_12.png)

5. Pe Android 12+ selectați opțiunea `Nerestricționat`; pe Android 15+ trebuie să extindeți setarea `Permiteți utilizarea în fundal`: apăsați secțiunea marcată cu roșu, apoi urmați pasul 6 pentru a încheia.

   ![bluetooth_settings_apps_12](../images/setup-wizard/app_bluetooth_unrestricted_12-14.png)    ![bluetooth_settings_apps_15](../images/setup-wizard/app_bluetooth_allow_background.png)

6. Pe Android 16 selectați `Nerestricționat`

   ![settings_apps](../images/setup-wizard/app_bluetooth_allow_background_unrestrict.png)

## Acord de licențiere

În acordul de licență pentru utilizatorul final se găsesc informații importante despre aspectele legale ale utilizării **AAPS**. Vă rugăm să o citiți cu atenție.

Dacă nu înțelegeți acordul de licență pentru utilizatorul final sau nu puteți fi de acord cu el, nu folosiți deloc **AAPS**!

Dacă înțelegeți și sunteți de acord, apăsați butonul „**ÎNȚELEG ȘI SUNT DE ACORD**” și urmați Asistentul de configurare:

![EULA](../images/setup-wizard/Wizard-EULA.png)

După ce ați fost de acord, apare un buton „**Următor**”. Apăsați „**URMĂTOR**”.

Ecranul următor, „**Permisiuni**”, listează din nou permisiunile. Toate ar trebui să afișeze o bifă, deoarece le-ați acordat la început. Dacă lipsește una, apăsați „**Acordați**” lângă ea. Apăsați „**URMĂTOR**” pentru a continua:

![Permisiuni acordate](../images/setup-wizard/Wizard-Permissions-Granted.png)

## Parola principală

Deoarece configurația **AAPS** conține date sensibile (_de exemplu_ codul de acces pentru serverul dumneavoastră Nightscout), ea este criptată cu o parolă pe care o stabiliți aici.

Asistentul afișează „**Parola nu a fost setată**”. Apăsați „**Setați**”:

![Parola principală nu este setată](../images/setup-wizard/Wizard-MasterPassword-NotSet.png)

Se deschide ecranul „**Protecție**”. Apăsați „**Parola principală**” (afișată ca „Parola nu a fost setată”):

![Protecție](../images/setup-wizard/Wizard-Protection.png)

Introduceți aceeași parolă în ambele câmpuri și apăsați „**OK**”:

![Parolă](../images/setup-wizard/Wizard-Password.png)

Reveniți cu săgeata din colțul din stânga sus. Asistentul afișează acum „**Parola a fost setată!**”:

![Parola principală setată](../images/setup-wizard/Wizard-MasterPassword-Set.png)

```{admonition} Do not lose your Master Password
:class: danger
Vă rugăm să **NU PIERDEȚI PAROLA PRINCIPALĂ**. Notați-o _de exemplu_ în Google Drive, care este un loc bun, deoarece este salvat de Google pentru dumneavoastră. Calculatorul sau telefonul dumneavoastră inteligent se pot defecta și este posibil să nu aveți nicio copie. Dacă uitați parola principală, vă poate fi dificil să vă recuperați configurația profilului și să progresați prin **Obiective** la o dată ulterioară. Consultați [Cum resetez parola principală?](#FAQ-reset-master-password)
```

Când ați terminat, apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

(setup-wizard-import-settings)=
## Importați setările

Acest ecran este afișat doar când **AAPS** găsește în dosarul **AAPS** setări exportate anterior („Setări salvate găsite”), de exemplu când reinstalați aplicația sau treceți la un telefon nou.

- Pentru a restaura configurația anterioară, apăsați „**Importați setări**” — vedeți [Exportarea și importarea setărilor](../Maintenance/ExportImportSettings.md). După un import reușit, Asistentul de configurare se închide: setările importate înlocuiesc pașii rămași.
- Pentru a începe cu o configurație nouă, apăsați „**URMĂTOR**” și continuați cu Asistentul.

![Importați setările](../images/setup-wizard/Wizard-ImportSettings.png)

## Unități (mg/dL <-> mmol/L)

Selectați dacă valorile glicemiei sunt în mg/dL sau mmol/L, apoi apăsați butonul „**URMĂTOR**”:

![Unități](../images/setup-wizard/Wizard-Units.png)

## Setări afișare

Aici stabiliți „**Marcajul HIPO**” și „**Marcajul HIPER**” pentru afișarea glicemiei senzorului. Valorile glicemiei dintre aceste două marcaje sunt afișate ca „în țintă”. Puteți lăsa deocamdată valorile implicite (72 și 180 mg/dL) și le puteți modifica mai târziu.

Valorile pe care le alegeți afectează doar prezentarea grafică a diagramei și nimic altceva.

Ținta dumneavoastră de glicemie este configurată separat, _de exemplu_ în profilul dumneavoastră.

Intervalul dumneavoastră de analizare a TIR (timpul în interval) este configurat separat în serverul dumneavoastră de raportare.

Reglați marcajele cu butoanele „−” / „+”, dacă este necesar, apoi apăsați butonul „**URMĂTOR**”:

![Setări afișare](../images/setup-wizard/Wizard-Display.png)

(SetupWizard-synchronization-with-the-reporting-server-and-more)=
## Comunicare

Ecranul „**Comunicare**” listează modulele folosite pentru a încărca, sincroniza și transmite datele dumneavoastră:

- **Comunicator SMS** – controlul de la distanță al **AAPS** prin comenzi SMS
- **NSClientV3** – sincronizează datele dumneavoastră cu Nightscout folosind API-ul v3
- **Tidepool** – încarcă datele în Tidepool
- **xDrip** – trimite datele către xDrip
- **Open Humans** – încărcați și donați datele dumneavoastră despre diabet pentru proiecte științifice
- **Ceas** – monitorizați și controlați **AAPS** de pe un ceas WearOS
- **Aplicații tip companion externe** – transmiterea datelor către diverse aplicații externe
- **Garmin** – conectarea la un dispozitiv Garmin

![Comunicare](../images/setup-wizard/Wizard-Communication.png)

Derulați în jos pentru a vedea restul listei:

![Comunicare, mai multe](../images/setup-wizard/Wizard-Communication-More.png)

Ați putea configura acum mai multe dintre acestea, dar la prima rulare ne vom concentra doar pe serverul de raportare. Dacă nu îl puteți configura acum, săriți peste el deocamdată — îl puteți configura mai târziu.

În acest exemplu folosim Nightscout ca server de raportare. Bifați căsuța din dreapta lui „**NSClientV3**” pentru a-l activa. Pentru Tidepool este chiar mai simplu, deoarece aveți nevoie doar de informațiile dumneavoastră personale de autentificare.

După activare, apăsați „**Setări**” sub NSClientV3 pentru a-l configura:

![NSClientV3](../images/setup-wizard/Wizard-Communication-NSClient.png)

Aici configurați serverul de raportare Nightscout. Setările NSClientV3 sunt afișate pe o singură pagină derulabilă:

![Setări NSClientV3](../images/setup-wizard/Wizard-NSClientV3.png)

Apăsați „**Adresa Nightscout**” și introduceți adresa personală a serverului dumneavoastră Nightscout (adresa URL pe care ați configurat-o singur sau pe care ați primit-o de la furnizorul dumneavoastră de servicii). Confirmați cu „**OK**”.

Apăsați „**Cod de acces Nightscout**” și introduceți codul de acces pentru serverul dumneavoastră Nightscout. Fără acest jeton, accesul nu va funcționa. Dacă nu îl aveți încă, consultați documentația pentru configurarea serverului de raportare.

Celelalte secțiuni pot rămâne deocamdată la valorile implicite. Ele sunt descrise aici ca să știți unde le găsiți mai târziu:

**Opțiuni alarmare** — alarmele Nightscout, anunțurile și pragurile pentru date vechi. Lăsați deocamdată comutatoarele dezactivate; le deschidem doar ca să cunoașteți opțiunile.

**Setări conexiune** — alegeți cum sunt transferate datele. Îngrijitorii trebuie să activeze „**Utilizați datele mobile**”, altfel telefonul persoanei de care au grijă (_de exemplu_ un copil) nu poate încărca date în afara razei Wi-Fi, _de exemplu_ pe drumul spre școală. Ceilalți utilizatori pot dezactiva transferul prin date mobile pentru a economisi date sau baterie. Dacă aveți dubii, lăsați totul activat.

![Setări conexiune](../images/setup-wizard/Wizard-NSClientV3-Connection.png)

**Setări avansate** — activați „**Înregistrați evenimentul de pornire al aplicației**” dacă doriți să vedeți în Nightscout când aplicația repornește (util pentru îngrijitori). Păstrați activate „**Creați anunțuri din erori**” și „**Creați anunțuri din carbohidrații necesari**”. Lăsați „**Utilizați sincronizare lentă**” dezactivat; l-ați folosi doar dacă serverul Nightscout procesează lent o cantitate mare de date.

![Setări avansate](../images/setup-wizard/Wizard-NSClientV3-Advanced.png)

Reveniți la lista de module și apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

## Control client

Începând cu **AAPS** versiunea 4, dispozitivele client care rulează **AAPSClient** pot fi **asociate** cu acest telefon (**dispozitivul principal**) și îl pot controla cu comenzi semnate, trimise prin Nightscout. Aceasta este noua metodă recomandată pentru controlul de la distanță al **AAPS** — vedeți [Controlul dispozitiv principal ↔ client](../RemoteFeatures/ClientMasterControl.md) pentru explicația completă și configurare.

Nu trebuie să configurați nimic pe acest ecran acum; puteți asocia clienți oricând mai târziu, din **Gestionați → Clienți autorizați**. Controlul clientului este dezactivat până când activați acolo **Permiteți controlul clientului**. Apoi adăugați un client cu un **cod QR** (acesta configurează și Nightscout pe client) sau cu un **PIN** și îi dați un **rol**.

- „**Clienți autorizați**” — gestionați dispozitivele client asociate, care au voie să controleze acest dispozitiv principal.

Ecranul explică și ce face acest telefon cu Nightscout: preia modificări de la alte telefoane numai prin controlul clientului, nu de pe site-ul Nightscout sau din alte aplicații, și încarcă toate datele sale în Nightscout. Pentru a încărca istoricul pe un telefon nou, folosiți **Sincronizare completă** în NSClient. Vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode).

![Control client](../images/setup-wizard/Wizard-ClientControl.png)

Apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

(setup-wizard-instance-name)=
## Cine folosește acest telefon?

Aici introduceți numele persoanei care folosește acest telefon. Acesta deosebește această instanță **AAPS** de altele în rapoarte și la sincronizare, de exemplu dacă doi copii din familia dumneavoastră folosesc **AAPS**. Este folosit și în numele fișierelor cu setări exportate și afișat pe ceas.

Poate fi orice. Îl puteți schimba mai târziu din **Setări → General → Nume instanță**.

Apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

![Nume](../images/setup-wizard/Wizard-Name.png)

## Tip de pacient

Aici selectați „Tipul de pacient”, care este important, deoarece software-ul **AAPS** are limite diferite în funcție de vârsta pacientului. Acest lucru este important din motive de securitate și siguranță.

Tot aici configurați **bolusul maxim permis** pentru o masă. Adică, cel mai mare bolus pe care trebuie să-l dați pentru a acoperi mesele obișnuite. Este o funcție de securitate care ajută la evitarea supradozării accidentale atunci când administrați un bolus pentru o masă.

A doua limită este similară din punct de vedere al conceptului, dar se referă la cantitatea maximă de carbohidrați pe care o așteptați.

După ce ați stabilit aceste valori, apăsați „**URMĂTOR**” pentru a trece la ecranul următor:

![Pacient](../images/setup-wizard/Wizard-PatientType.png)

## Insulină

Aici configurați insulina folosită în pompa dumneavoastră. Profilurile noi de insulină necesită un **DIA de cel puțin 5 h**.

Apăsați butonul „**Insulină**” pentru a deschide editorul de insulină:

![Insulină](../images/setup-wizard/Wizard-Insulin.png)

În editor, puteți da insulinei o **poreclă** și puteți seta **Vârful** (în minute) și **DIA** (în ore). Cea mai rapidă metodă este să încărcați o presetare cu „**Încărcați vârful de la**” — alegeți **Novorapid**, **Fiasp** sau **Lyumjev** — iar vârful este completat pentru dumneavoastră. Graficul de jos prezintă în avans curba rezultată a activității insulinei.

![Editorul de insulină](../images/setup-wizard/Wizard-Insulin-Novorapid.png)

Alegeți presetarea care se potrivește insulinei dumneavoastră, de exemplu **Fiasp**:

![Insulina Fiasp](../images/setup-wizard/Wizard-Insulin-Fiasp.png)

```{admonition} Use your insulin brand's preset peak
:class: danger
Nu schimbați vârful decât dacă sunteți expert — de obicei valorile presetate funcționează bine pentru fiecare insulină de marcă.
```

Dacă sunteți un utilizator nou **AAPS**, setați **DIA** la 9 ore — vedeți [Durata de acțiune a insulinei (DIA) și vârful](#Config-Builder-insulin-dia) pentru a înțelege de ce.

```{admonition} "Insulin configuration changed" dialog
:class: note
Dacă un client asociat (_de exemplu_ un alt telefon) a modificat configurația insulinei, apare un dialog. Apăsați **OK** pentru a încărca modificările lui sau **Anulați** pentru a continua editarea (următoarea salvare le va suprascrie pe ale lui).
```

![Insulină modificată](../images/setup-wizard/Wizard-Insulin-Changed.png)

Apăsați pictograma de salvare (dreapta sus), apoi apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

## Sursa glicemiei

Aici selectați de unde primește **AAPS** datele despre glicemie. Citiți documentația pentru [sursa glicemiei](../Getting-Started/CompatiblesCgms.md) dumneavoastră.

Sunt disponibile multe surse — derulați lista și selectați-o pe cea pe care o folosiți:

![Sursă valoare glicemie](../images/setup-wizard/Wizard-BGSource.png)

După ce selectați o sursă, cardul ei se extinde și afișează „**Deschideți modulul**” pentru a deschide ecranul propriu al sursei. O sursă care are setări (de exemplu **xDrip+** sau **BYODA**) afișează și „**Setări**”. În exemplul de mai jos este selectat **BYODA**. Unele surse nu au nimic de configurat în această etapă, deci de obicei puteți trece direct la ecranul următor:

![Setările sursei de glicemie](../images/setup-wizard/Wizard-BGSource-Settings.png)

După ce ați făcut selecția, apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

(setup-wizard-profile)=
## Profil

Acum intrăm într-o parte foarte importantă a asistentului de configurare.

Citiți documentația despre [profiluri](../SettingUpAaps/YourAapsProfile.md) înainte de a încerca să introduceți detaliile profilului dumneavoastră pe ecranul următor.

```{admonition} Working profile required - no exceptions here !
:class: danger
Un profil precis este necesar pentru acțiunea sigură a **AAPS**.

Este necesar să vă fi stabilit și discutat profilul cu medicul dumneavoastră și să fi fost dovedit că funcționează, prin teste reușite ale ratei bazale, ISF și IC!

Dacă un robot primește date de intrare incorecte, va greși - în mod constant. **AAPS** poate lucra doar cu informațiile pe care le primește. Dacă profilul dumneavoastră este prea puternic, riscați hipoglicemia, iar dacă este prea slab, riscați hiperglicemia. 
```

Apăsați butonul „**Profil**” pentru a deschide editorul de profil:

![Profil](../images/setup-wizard/Wizard-Profile.png)

Editorul se deschide gol („Nicio înregistrare disponibilă”). Apăsați butonul „**+**” din partea de jos pentru a crea un profil nou:

![Profil gol](../images/setup-wizard/Wizard-Profile-Empty.png)

Puteți avea mai multe profiluri pe termen lung, dacă este necesar. Noi creăm doar unul aici.

```{admonition} Profile only for tutorial - not for your usage
:class: note
Profilul exemplu de aici are doar rolul de a vă arăta cum se introduc datele.

Nu este un profil precis sau foarte bine optimizat, deoarece nevoile fiecărei persoane sunt foarte diferite.

Nu îl folosiți pentru bucla reală!
```

Noul profil (de exemplu „**LocalProfile1**”) are patru file: **IC**, **ISF**, **BAZALĂ** și **ȚINTĂ**. Apăsați creionul de lângă numele profilului pentru a-l redenumi. Completați fiecare filă — o filă rămâne roșie și afișează un mesaj de eroare până când conține valori valide:

![Profil nou cu erori](../images/setup-wizard/Wizard-Profile-New-Error.png)

Apăsați „**IC**” și introduceți valorile dumneavoastră [IC](#your-aaps-profile-insulin-to-carbs-ratio). Folosiți butonul „**+**” pentru a adăuga mai multe blocuri de timp:

![IC](../images/setup-wizard/Wizard-Profile-IC.png)

Apăsați „**ISF**” și introduceți [valorile ISF](#your-aaps-profile-insulin-sensitivity-factor):

![ISF](../images/setup-wizard/Wizard-Profile-ISF.png)

Apăsați „**BAZALĂ**” și introduceți [valorile bazale](#your-aaps-profile-basal-rates):

![BAZALĂ](../images/setup-wizard/Wizard-Profile-BAS.png)

Apăsați „**ȚINTĂ**” și introduceți valorile țintă ale glicemiei.

Pentru bucla deschisă, această țintă poate fi un interval mai larg, altfel **AAPS** vă notifică permanent să schimbați rata bazală temporară sau altă setare, ceea ce poate fi obositor.

Mai târziu, pentru bucla închisă, veți avea, în general, o singură valoare pentru partea de sus și de jos. Astfel, îi este mai ușor **AAPS** să atingă ținta și să vă ofere un control general mai bun al diabetului.

![ȚINTĂ](../images/setup-wizard/Wizard-Profile-TARG.png)

Când toate cele patru file sunt valide, **pictograma de salvare** (dreapta sus) devine activă. Apăsați-o pentru a salva profilul:

![Pictograma de salvare](../images/setup-wizard/Wizard-Profile-SaveIcon.png)

Închideți editorul cu „**X**” din colțul din stânga sus. Rezumatul profilului afișează apoi numele acestuia, bazala zilnică totală (∑), unitățile și valorile IC și ISF cu graficele lor:

![Salvați](../images/setup-wizard/Wizard-Profile-Save.png)

```{admonition} Several defined but only one active profile
:class: note
Puteți defini mai multe profiluri, dar la un moment dat rulează un singur profil activat.
```

Apăsați butonul „**▶**” (activare) din dreapta jos. Se deschide ecranul „**Activați**”. Deoarece nu este încă folosită nicio insulină, mai întâi vi se cere să selectați insulina pe care o folosiți, pentru ca schimbarea de profil să o poată înregistra. Butonul „**Activați**” rămâne gri până când faceți acest lucru:

![Selectați mai întâi insulina](../images/setup-wizard/Wizard-Profile-Switch-NoInsulin.png)

Apăsați „**Selectați insulina**” și alegeți insulina pe care ați configurat-o mai devreme. Lăsați procentul la 100 % și apăsați „**Activați**”:

![Activați](../images/setup-wizard/Wizard-Profile-Activate.png)

Apare un dialog de schimbare de profil. În acest caz, lăsați-l așa cum este presetat și confirmați cu „**OK**”:

```{admonition} Profile switch dialog
:class: note
Veți învăța mai târziu cum să folosiți acest dialog general pentru a gestiona situații precum boala sau sportul, în care trebuie să schimbați profilul în funcție de circumstanțe.
```

![Comutare](../images/setup-wizard/Wizard-Profile-Switch.png)

Profilul dumneavoastră este acum activ. Apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

## Pompa de insulină

Acum selectați pompa de insulină. Citiți documentația pentru [pompa de insulină](../Getting-Started/CompatiblePumps.md) dumneavoastră.

Derulați lista și selectați pompa dumneavoastră. În acest exemplu folosim „**Pompă virtuală**”, utilă cât timp încă învățați și nu ați conectat încă o pompă reală:

![Pompă](../images/setup-wizard/Wizard-Pump.png)

Sunt acceptate multe pompe — derulați în jos pentru a o găsi pe a dumneavoastră:

![Pompe, mai multe](../images/setup-wizard/Wizard-Pump-More.png)

Când selectați o pompă reală, **AAPS** cere o confirmare, deoarece va copia ratele bazale din profilul dumneavoastră în pompă și va suprascrie ratele bazale stocate acolo. Apăsați „**OK**” doar dacă ratele bazale din profilul dumneavoastră **AAPS** sunt corecte; altfel apăsați „**Anulați**” și treceți la pompă mai târziu:

![Confirmarea la selectarea unei pompe fizice](../images/setup-wizard/Wizard-Pump-Confirmation.png)

Dacă pompa selectată comunică prin Bluetooth, **AAPS** cere permisiunea de a se conecta la dispozitivele din apropiere după ce terminați asistentul (vedeți [Permisiunea Bluetooth](#setup-wizard-bluetooth-permission)).

Dacă ați configurat deja profilul și știți cum să vă conectați pompa, o puteți conecta acum. Altfel, lăsați deocamdată **Pompă virtuală** — o puteți schimba oricând sau puteți ieși din Asistentul de configurare cu săgeata din colțul din stânga sus și puteți lăsa **AAPS** să vă arate mai întâi câteva valori ale glicemiei.

Apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

## Algoritm APS

Utilizați algoritmul OpenAPS SMB ca algoritm APS. În ciuda numelui, funcția SMB a algoritmului este dezactivată până când vă familiarizați cu AAPS și parcurgeți primele obiective. Oricum, OpenAPS SMB este mai nou și, în general, mai bun decât OpenAPS AMA.

SMB este dezactivat la început, deoarece funcția SMB reacționează mai repede la o creștere a glicemiei, folosind un Super Micro Bolus în loc să mărească procentul bazalei. Deoarece profilul dumneavoastră nu este, în general, la fel de bun la început ca după o anumită experiență, funcția este dezactivată la început.

```{admonition} Only use the older algorithm **OpenAPS AMA** if you know what you are doing
:class: note
OpenAPS AMA este cel mai simplu algoritm, care nu acceptă micro-bolusuri pentru corectarea valorilor mari. Pot exista situații în care este mai bine să folosiți acest algoritm, dar nu este recomandat.
```

Selectați „**OpenAPS SMB**”, apoi apăsați „**Setări**” pentru a vedea detaliile:

![APS](../images/setup-wizard/Wizard-APS.png)

Singura opțiune de aici este „**Utilizați sensibilitatea dinamică**”. Lăsați-o dezactivată și nu schimbați nimic deocamdată — doar citiți textul.

Din cauza limitărilor impuse de **Obiective**, oricum nu puteți folosi acum nici „bucla închisă”, nici „funcțiile SMB”.

Reveniți și apăsați „**URMĂTOR**” pentru a trece la ecranul următor:

![Setările APS](../images/setup-wizard/Wizard-APS-Settings.png)

## Detectare sensibilitate

Lăsați „**Sensibilitate Oref1**” selectat ca modul standard de sensibilitate:

![Sensibilitate](../images/setup-wizard/Wizard-Sensitivity.png)

Dacă apăsați „**Setări**”, puteți revizui setările de absorbție; valorile implicite (_de exemplu_ o limită de absorbție de 6 h) sunt bune deocamdată.

![Setările de sensibilitate](../images/setup-wizard/Wizard-Sensitivity-Settings.png)

Apăsați „**URMĂTOR**” pentru a trece la ecranul următor.

## Începeți Obiectivul 1

Acum intrați în Obiective — calificarea pentru accesul la alte funcții **AAPS**.

Apăsați „**Deschideți obiectivele**”:

![Obiective](../images/setup-wizard/Wizard-Objectives.png)

Aici începem Obiectivul 1, chiar dacă deocamdată configurația noastră nu este complet pregătită să finalizeze cu succes acest obiectiv. Dar acesta este începutul.

Apăsați butonul „**Start**” al **Obiectivului 1**:

![Lista de obiective](../images/setup-wizard/Wizard-Objectives-List.png)

Obiectivul se extinde și afișează verificările sale individuale. Puteți vedea că ați făcut deja unele progrese, în timp ce alte elemente mai trebuie făcute:

![Obiectiv pornit](../images/setup-wizard/Wizard-Objectives-Started.png)

Reveniți, apoi apăsați „**FINALIZAȚI**” pentru a încheia Asistentul de configurare:

![Finalizați](../images/setup-wizard/Wizard-Objectives-Finish.png)

După ce apăsați „**FINALIZAȚI**” ajungeți pe ecranul principal al **AAPS**. S-ar putea să se deschidă un panou „**Notificare**” cu mesaje informative, de exemplu despre schimbarea de profil pe care tocmai ați făcut-o — apăsați „**Renunțați**” sub fiecare mesaj pentru a-l șterge.

Dacă ieșiți accidental din Asistentul de configurare în orice moment, puteți fie să reporniți pur și simplu asistentul, fie să schimbați manual [configurația buclei AAPS](../SettingUpAaps/ChangeAapsConfiguration.md).

(setup-wizard-bluetooth-permission)=
## Bluetooth permission

Dacă selectați o pompă care se conectează prin Bluetooth (de exemplu **Omnipod Dash**), un banner vă reamintește că **AAPS** are nevoie de permisiunea Bluetooth. Puteți apăsa „**Renunțați**” deocamdată — permisiunea se acordă după ce încheiați Asistentul:

![Bluetooth necesar](../images/setup-wizard/Wizard-Pump-Bluetooth.png)

După ce Asistentul de configurare s-a încheiat, ecranul principal **AAPS** afișează un panou „**Permisiuni necesare**”. Celelalte permisiuni sunt deja acordate; apăsați „**Acordați**” lângă „**Bluetooth**”:

![Acordarea Bluetooth](../images/setup-wizard/Wizard-Bluetooth-Permission.png)

Selectați „**Permiteți**” pentru ca **AAPS** să poată găsi și conecta pompa dumneavoastră:

![Permiterea Bluetooth](../images/setup-wizard/Wizard-Bluetooth-Allow.png)

Dacă bucla dumneavoastră **AAPS** este acum complet configurată, treceți la secțiunea următoare, [„Obiective”](../SettingUpAaps/CompletingTheObjectives.md).
