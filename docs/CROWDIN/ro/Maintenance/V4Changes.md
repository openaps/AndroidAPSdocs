(v4-changes)=
# Ce s-a schimbat în AAPS v4

Această pagină adună **schimbările de comportament** importante dintre **AAPS** v3 și v4 — lucruri care funcționează diferit, au fost mutate sau au fost eliminate — pentru ca utilizatorii existenți să știe la ce să se aștepte când actualizează. Consultați și [Note de lansare](ReleaseNotes.md) și [manualul de actualizare](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 a fost eliminat

**AAPS** v3 includea **două** pluginuri de sincronizare cu Nightscout:

- **NSClient** — clientul vechi (vechiul API REST / socket.io al Nightscout, numit și *„v1”*) și
- **NSClientV3** — clientul pentru noul **API v3** al Nightscout.

În **AAPS** v4, pluginul vechi **NSClient (v1)** a fost **eliminat**. Pentru sincronizarea cu Nightscout a rămas doar **NSClientV3**.

```{admonition} What you need to do
:class: important
Dacă dumneavoastră (sau dispozitivul urmăritor **AAPSClient**) încă sincronizați cu pluginul vechi **NSClient (v1)**, treceți la **NSClientV3** înainte sau după actualizare:

- Deschideți **[Configurație](../SettingUpAaps/ConfigBuilder.md) → Comunicare → NSClientV3**.
- Introduceți **Adresa Nightscout** și un **token de acces** (NSClientV3 folosește un token de acces, *nu* vechiul API secret — consultați [crearea unui token](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Site-ul dumneavoastră Nightscout trebuie să accepte **API v3** (Nightscout 15 sau mai nou). Începând cu **AAPS** 4.0.2, trebuie să fie Nightscout **15.0.9** sau mai nou, vedeți [Alimentele sunt partajate prin Nightscout](#v4changes-food-sync).
- Websockets sunt **obligatorii** pentru controlul de la distanță din **AAPSClient**, pe ambele telefoane. De la **AAPS** 4.0.2 nu mai există o setare pentru ele, vedeți [Telefonul principal doar încarcă în Nightscout](#v4changes-nightscout-upload-only).
- Datele pe care **NSClient (v1)** le-a scris în Nightscout nu sunt preluate de **Sincronizare completă**, vedeți [Telefonul principal doar încarcă în Nightscout](#v4changes-nightscout-upload-only).
```

Aceasta afectează doar modul în care aplicația comunică cu Nightscout; datele dumneavoastră din Nightscout rămân neschimbate.

---

## Navigarea de jos: Tratamente, Scenarii și Gestionați

În **AAPS** v3 vă deplasați prin aplicație cu un rând de **file** (Prezentare generală, Acțiuni, Tratamente, …), iar mai multe funcții erau **pluginuri** pe care le activați în Config Builder (**Acțiuni**, **Automatizare**, **Mâncare**, …).

În **AAPS** v4 filele nu mai există, nici caseta cu ochi din Config Builder care afișa un plugin ca filă. Ecranul principal este **Prezentare generală**, iar o **navigare de jos** vă oferă trei foi. **Acțiuni, Automatizare și Mâncare nu mai sunt pluginuri** — nu mai este nimic de activat în [Configurație](../SettingUpAaps/ConfigBuilder.md) (Config Builder redenumit); funcțiile lor se găsesc acum în aceste foi.

(v4changes-treatments)=
### Tratamente — introducere și administrare

Foaia **Tratamente** este locul unde înregistrați sau administrați un tratament: **Asistent bolusare**, **Insulină** (bolus manual), **Carbohidrați**, **Tratament** (insulină + carbohidrați împreună), **Calibrare**, **CGM** (deschide aplicația CGM, când este configurată una) și **[Asistent Rapid](../DailyLifeWithAaps/QuickWizards.md)**.

![Foaia de jos Tratamente](../images/v4/BehavioralChanges/treatments_sheet.png)

Pe un **ceas Wear OS**, aceleași tratamente se introduc din **meniul AAPS** al ceasului (Asistent bolusare / Calculator, eCarbs, Tratament, …):

![Acțiunile pentru tratamente din meniul AAPS al ceasului](../images/v4/BehavioralChanges/treatments_watch.png)

### Scenarii

Presetările dumneavoastră pentru situații — consultați [Scenarii](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Gestionați — gestionare și activare

Foaia **Gestionați** este locul unde gestionați și activați tot restul: **[Profil](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Setări insulină** (configurațiile dumneavoastră de insulină), **[Țintă temporară](../DailyLifeWithAaps/TempTargets.md)**, presetările **[Asistent Rapid](../DailyLifeWithAaps/QuickWizards.md)**, **[Scenarii](../DailyLifeWithAaps/Scenes.md)**, **Automatizare**, **Mâncare**, **Rotație loc**, **Pompă**, **[Clienți autorizați](../RemoteFeatures/ClientMasterControl.md)** — plus acțiunile pompei care erau înainte în fila *Acțiuni* (**Bolus extins**, **anulare bazală temporară**, **Amorsare/Umplere**, **Inserare senzor**, **Schimbare baterie pompă**).

![Foaia de jos Gestionați](../images/v4/BehavioralChanges/manage_sheet.png)

Toate regulile de automatizare și toate intrările de alimente existente sunt păstrate; s-a schimbat doar modul în care ajungeți la aceste funcții.

(screens-action-tab)=
#### Unde a dispărut fila Acțiuni?

**AAPS** 3.x avea o filă „Acțiuni”. În **AAPS** 4, funcțiile ei se găsesc în alte locuri:

* **Schimbare de profil** și **Procentaj**: apăsați [numele profilului](#aaps-screens-profile--target) pe ecranul principal sau **Gestionați → Profil**. Vedeți [Schimbarea procentajului profilului](#ProfileSwitch-change-percentage).
* **Țintă temporară**: apăsați [ținta](#aaps-screens-profile--target) pe ecranul principal sau **Gestionați → Țintă temporară**.
* **Amorsare/Umplere**, **Inserare senzor**, **verificare glicemie** și celelalte intrări din careportal: în [panoul de stare](#aaps-screens-careportal) extins, în **Gestionați** sau ca butoane [Lansare rapidă](../DailyLifeWithAaps/QuickLaunch.md).
* **Vizualizare istoric**, **Statistici** (TDD): în **meniu** (☰).

```{admonition} Profile switch and profile percentage
:class: note
În **AAPS** v3, o apăsare lungă pe numele profilului deschidea dialogul de schimbare a profilului (procentaj, durată, țintă temporară Exercițiu fizic). În **AAPS** v4, **apăsați** numele profilului (sau **Gestionați → Profil**), apoi apăsați butonul rotund **▶** din dreapta jos pentru a deschide aceleași setări. Consultați [Modificarea procentajului profilului](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## Protecția setărilor blochează acum și ecranele de gestionare

În **AAPS** v3, [Protecția setărilor](#Preferences-settings-protection) cerea parola doar când deschideați setările. Puteați totuși să adăugați sau să editați profiluri în fila **Profil local** fără ea.

În **AAPS** v4, Protecția setărilor acoperă și editarea pe ecranele de gestionare: **Profil**, **Setări insulină**, **Țintă temporară** și **Asistent Rapid**. Dacă setările dumneavoastră sunt blocate, aceste ecrane se deschid **doar pentru citire**:

- Puteți parcurge intrările și le puteți **▶ Activați** sau folosi.
- Butoanele **Adăugați / Editați / Clonați / Ștergeți** sunt **ascunse**. Doar **✏️ creionul** din bara de sus arată că puteți debloca editarea.

![Ecranul Profil doar pentru citire — doar Activați în partea de jos, creion în bara de sus](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
Pentru a adăuga, edita, clona sau șterge o intrare, apăsați **✏️ creionul** din bara de sus și introduceți parola setărilor (sau folosiți biometria). Butoanele apar.

Dacă nu aveți nevoie să vă protejați setările, puteți dezactiva Protecția setărilor în **Setări → Protecție**.
```

---

(v4changes-active-insulin)=
## Insulina în uz nu poate fi editată

În **AAPS** v3 puteați modifica oricând DIA pentru insulina pe care o foloseați.

În **AAPS** v4, insulina marcată **ACTIV** în **Gestionați → Setări insulină** este estompată: nu o puteți edita sau șterge.

La actualizare, **AAPS** păstrează insulina și DIA pe care le memorau deja schimbările de profil din v3. Dacă găsește înregistrări mai vechi la care insulina este cunoscută, dar DIA nu, folosește pentru ele un DIA implicit și afișează o singură dată un mesaj, de exemplu *Înregistrările mai vechi nu aveau durata de acțiune a insulinei, așa că pentru Lyumjev s-au folosit 9,0 ore. Verificați setările de insulină — înregistrările deja migrate nu sunt actualizate ulterior.* Când îl vedeți, verificați setările de insulină.

Când [importați setări](#ExportImportSettings-import-from-aaps-3) exportate din **AAPS** 3.x, insulina din acea copie de rezervă nu este importată. După import, verificați insulina marcată **ACTIV** în **Gestionați → Setări insulină**.

```{admonition} What you need to do
:class: important
Pentru a modifica DIA sau vârful, adăugați o insulină nouă cu **+**, ajustați-o, salvați-o și **▶ Activați**-o. Consultați [Schimbarea insulinei în uz](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## Controlul de la distanță prin AAPSClient necesită asociere

În **AAPS** v3, **AAPSClient** controla **AAPS** scriind tratamente de tip careportal în Nightscout și nu putea administra un bolus.

În **AAPS** v4, clientul și telefonul principal sunt **asociate** o singură dată, iar fiecare comandă este semnată. Telefonul principal verifică și confirmă fiecare comandă, iar un client poate acum să administreze și un bolus.

- Fiecare client are un **[rol](#client-master-control-roles)** care limitează ce are voie să facă.
- Tratamentele și modificările introduse direct în Nightscout (site-ul web, alte aplicații) nu mai sunt aplicate, vedeți [Telefonul principal doar încarcă în Nightscout](#v4changes-nightscout-upload-only).
- Fiecare client primește **[propriul token Nightscout](#client-master-control-own-token)**, cu doar drepturile de care are nevoie.

```{admonition} What you need to do
:class: important
Pe telefonul principal, activați **Permiteți controlul clientului** (este dezactivat în mod implicit). Asociați fiecare **AAPSClient** cu telefonul principal: vedeți [Controlul dispozitiv principal ↔ client](#client-master-control). Cu un token de administrator pe telefonul principal, acesta afișează un cod QR care configurează și asociază clientul dintr-o singură scanare. Dacă obișnuiați să introduceți tratamente pe site-ul Nightscout, introduceți-le în schimb pe un client asociat.
```

---

(v4changes-nightscout-upload-only)=
## Telefonul principal doar încarcă în Nightscout

{bdg-info}`AAPS 4.0.2+`

Până la **AAPS** 4.0.1 puteați alege în setările NSClient ce încarcă **AAPS** în Nightscout și ce preia din el. Cât timp controlul clientului era activat, telefonul principal era în *mod securizat* și nu prelua nicio modificare din Nightscout.

De la **AAPS** 4.0.2 acesta este singurul mod în care funcționează telefonul principal:

- Telefonul principal **încarcă** toate datele sale în Nightscout, inclusiv glicemia. Setările „**Încărcați date în NS**”, „**Încărcați datele de glicemie în NS**” (în sursa de glicemie), toate setările „**Primiți ... din NS**” și „**Utilizați websockets**” sunt eliminate.
- El preia din Nightscout numai glicemia (când **Glicemie NSClient** este sursa lui de glicemie), lista de mâncare și datele unei **Sincronizări complete**. Tratamentele, țintele temporare, schimbările de profil, schimbările modului de funcționare și ștergerile făcute pe site-ul Nightscout sau în alte aplicații nu sunt aplicate.
- **Permiteți controlul clientului** este **dezactivat** în mod implicit, și în Modul simplu. Se află în **Gestionați → Clienți autorizați** și în setările NSClient, la **Control de la distanță**. Un telefon principal care are deja clienți asociați îl păstrează activat.
- Telefonul principal păstrează un websocket deschis numai cât timp **Permiteți controlul clientului** este activat sau Nightscout este sursa lui de glicemie. Altfel verifică Nightscout la fiecare 5 minute, iar alarmele și anunțurile Nightscout nu sunt afișate.
- **Sincronizare completă** preia numai datele pe care un dispozitiv principal **AAPS** le-a scris în Nightscout. Datele din alte aplicații și datele scrise prin vechiul Nightscout API v1 (de exemplu de **NSClient (v1)** sau de editorul de profil Nightscout) nu sunt preluate. Pentru a prelua totul o singură dată, puneți un fișier gol numit `full_sync_all` în `AAPS/extra` înainte de a porni **Sincronizare completă**. Vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode).
- **AAPSClient** preia totul din Nightscout, ca înainte.

După actualizare, **AAPS** și **AAPSClient** afișează o singură dată o notificare care explică schimbarea. O instalare nouă nu o afișează.

```{admonition} What you need to do
:class: important
Dacă obișnuiați să introduceți tratamente, ținte temporare sau schimbări de profil pe site-ul Nightscout sau în alte aplicații, folosiți în schimb un **AAPSClient** asociat: activați **Permiteți controlul clientului** pe telefonul principal și asociați clientul, vedeți [Controlul dispozitiv principal ↔ client](#client-master-control).
```

---

(v4changes-food-sync)=
## Alimentele sunt partajate prin Nightscout

{bdg-info}`AAPS 4.0.2+`

Până la **AAPS** 4.0.1, lista de alimente venea din Nightscout doar cu **Sincronizare completă**, iar o modificare a alimentelor făcută în **AAPS** nu ajungea în Nightscout.

De la **AAPS** 4.0.2:

- Un aliment adăugat sau modificat în Nightscout ajunge în **AAPS** fără **Sincronizare completă**.
- Telefonul principal încarcă în Nightscout modificările sale de alimente. Este singurul telefon care scrie alimente în Nightscout.
- Un **AAPSClient** asociat, cu rolul **Îngrijitor** sau mai mare, modifică alimentele prin telefonul principal, la fel cum modifică celelalte înregistrări. Când clientul nu este asociat, nu poate contacta telefonul principal sau are un rol mai mic, lista sa de alimente este doar pentru citire.
- Un aliment șters în Nightscout (nu în **AAPS**) poate rămâne pe telefonul principal. Eliminați alimentele în **AAPS**.
- **AAPS** are nevoie de Nightscout **15.0.9** sau mai nou. Cu un Nightscout mai vechi, o modificare din **AAPS** poate eșua pentru un aliment creat în editorul de alimente Nightscout, iar editorul de alimente afișează în continuare alimentele pe care **AAPS** le-a eliminat. În acest caz, **AAPS** afișează avertismentul *„Nightscout … nu este acceptat”*. Sincronizarea continuă.

```{admonition} What you need to do
:class: important
Actualizați site-ul Nightscout la versiunea 15.0.9 sau mai nouă înainte de a actualiza **AAPS**, vedeți [actualizarea site-ului](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Datele de glicemie duplicate trec acum bucla în Suspendare la glicemie scăzută

Când **AAPS** primește de două ori aceeași valoare a glicemiei (o insignă roșie de avertizare pe comanda rapidă a sursei de glicemie din bara de jos), nu poate calcula fiabil tendința, așa că nu mai administrează insulină de corecție.

În **AAPS** v3 acest lucru se întâmpla discret, în fundal: bucla dumneavoastră apărea în continuare ca **Buclă închisă**, deși nu mai putea corecta.

În **AAPS** v4 schimbarea este vizibilă. O buclă închisă este trecută în modul **Suspendare la glicemie scăzută**, iar dialogul buclei vă spune de ce: *„Modul Suspendare la glicemie scăzută din cauza valorilor dublate în sursa de glicemie”*. **AAPS** poate totuși să reducă sau să suspende bazala pentru a vă proteja împotriva hipoglicemiilor.

```{admonition} What you need to do
:class: important
Găsiți și eliminați valorile duplicate — consultați [Semnul de avertizare glicemie](#aaps-screens-bg-warning-sign).

După ce au dispărut, **AAPS** rămâne în **Suspendare la glicemie scăzută**. Nu revine singură la **Buclă închisă**: apăsați cercul glicemiei de pe ecranul principal și selectați din nou **Buclă închisă**.
```

---

(v4changes-tidepool)=
## Tidepool: datele apar acum sub numele de dispozitiv AAPS

În **AAPS** v3, datele încărcate în [Tidepool](../SettingUpAaps/Tidepool.md) apăreau în Tidepool sub un alt nume de dispozitiv.

În **AAPS** v4, datele apar sub numele de dispozitiv **AAPS**. După actualizare, **AAPS** începe un set nou de date în Tidepool. Datele dumneavoastră mai vechi rămân în Tidepool sub vechiul nume de dispozitiv.

```{admonition} What you need to do
:class: important
De obicei nu trebuie să faceți nimic: datele noi apar pur și simplu sub **AAPS**.

**Nu** rulați „**Sincronizare completă**” cât timp datele vechi sunt încă în Tidepool: aceleași date ar apărea atunci de două ori. Dacă doriți toate datele sub noul nume, folosiți mai întâi butonul „**Ștergeți toate datele**” de pe [ecranul Tidepool](#tidepool-menu) (acesta șterge și datele vechi încărcate de **AAPS**), apoi rulați „**Sincronizare completă**”. Pot fi încărcate din nou doar datele aflate încă în **AAPS** pe telefonul dumneavoastră.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
