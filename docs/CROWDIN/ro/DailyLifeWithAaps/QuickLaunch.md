(quicklaunch)=
# Lansare rapidă (bara de acțiuni rapide din vederea de ansamblu)

**Lansare rapidă** este mica **bară de acțiuni rapide** care plutește în partea de jos a vederii de ansamblu **AAPS**, chiar deasupra navigării de jos. Este un rând personalizabil de butoane cu o singură apăsare: dumneavoastră decideți ce acțiuni conține și în ce ordine, astfel încât lucrurile pe care le faceți cel mai des să fie mereu la o apăsare distanță pe ecranul principal.

```{contents} Table of contents
:depth: 2
:local: true
```

![Bara Lansare rapidă din vederea de ansamblu](../images/v4/QuickLaunch/quicklaunch_toolbar.png)

---

## Folosirea barei

Bara se află în **vederea de ansamblu**, între grafice și navigarea de jos:

![Bara Lansare rapidă la locul ei, în vederea de ansamblu](../images/v4/QuickLaunch/quicklaunch_overview.png)

- **Apăsați** o pictogramă pentru a rula acțiunea ei — exact ca și cum ați fi deschis-o din ecranul ei obișnuit (un bolus sau un tratament afișează totuși mai întâi confirmarea obișnuită).
- **Apăsați lung** o pictogramă pentru a vedea un **indiciu** cu numele acțiunii și o scurtă descriere.
- Dacă adăugați **mai multe butoane decât încap** pe ecran, cele în plus trec într-un **meniu suplimentar** (butonul **⋮** de la capătul barei).
- Fiecare pictogramă păstrează **culoarea** acțiunii ei (de ex. insulină, carbohidrați, țintă temporară), astfel încât să poată fi recunoscută dintr-o privire.

```{admonition} The toolbar is always there
:class: note
Ultimul buton este întotdeauna **Configurați Lansarea Rapidă** (roata dințată **⚙️**). Nu poate fi eliminat, deci puteți ajunge oricând la ecranul de configurare direct din bară. Implicit, bara conține doar două butoane — **Asistent bolusare** și această roată dințată.
```

---

## Configurarea Lansării rapide

Apăsați roata dințată **⚙️** din bară (sau deschideți **[Configurație](../SettingUpAaps/ConfigBuilder.md) → … → Configurați Lansarea Rapidă**) pentru a deschide ecranul **Configurați Lansarea Rapidă** (*„Personalizați butoanele cu acțiune rapidă în vederea de ansamblu”*).

![Configurați Lansarea Rapidă — Acțiuni selectate, apoi catalogul de acțiuni de adăugat](../images/v4/QuickLaunch/quicklaunch_config.png)

Ecranul are două părți:

- **Acțiuni selectate** (în partea de sus) — butoanele aflate acum în bara dumneavoastră, în ordinea din bară.
- Dedesubt, un **catalog** — toate acțiunile pe care le puteți adăuga, grupate pe categorii. Fiecare intrare din catalog are un buton **➕** pentru a o adăuga.

### Acțiuni selectate — reordonare, editare, eliminare

Fiecare acțiune selectată are:

- un **⠿ mâner de tragere** — apăsați și trageți pentru a **reordona** butoanele (ordinea de aici este ordinea din bară),
- un buton **−** — o **elimină** din bară,
- și, doar pentru o scurtătură **Profil**, un buton **✏️** pentru a-i edita procentajul/durata (vezi [Scurtături de profil](#profile-shortcuts)).

Modificările intră în vigoare **imediat** — nu există un buton *Salvați* separat. O acțiune adăugată ajunge la sfârșitul barei; reordonați-o de acolo.

---

## Categoriile de acțiuni

Catalogul grupează tot ce puteți adăuga în următoarele categorii, în această ordine. Categoriile care nu au nimic de oferit (de ex. nu aveți scenarii) pur și simplu nu sunt afișate.

### Tratament

Dialogurile obișnuite pentru tratamente și CGM:

- **Insulină** — administrați manual un bolus.
- **Carbohidrați** — înregistrați carbohidrați fără insulină.
- **Asistent bolusare** — deschideți calculatorul de bolus.
- **Tratament** — înregistrați împreună insulina și carbohidrații.
- **CGM** — deschideți aplicația CGM (de ex. xDrip).
- **Calibrare** — calibrați senzorul CGM.

### Careportal

Evenimentele din careportal și înregistrările de întreținere a dispozitivelor:

- **Verificare glicemie**, **Notă**, **Activitate fizică**, **Întrebare**, **Anunț**,
- **Inserare senzor**, **Schimbare baterie pompă**, **Schimbare canulă/loc infuzie**, **Amorsare/Umplere**, **Rotație loc**.

**Amorsare/Umplere** și **Schimbare baterie pompă** sunt oferite doar când pompa dumneavoastră le folosește. Pompele plasture, de exemplu, se umplu și își schimbă bateria în propriii pași de activare, deci aceste intrări nu sunt afișate pentru ele (ca în foaia **Gestionați**).

![Categoria Careportal din catalog](../images/v4/QuickLaunch/quicklaunch_categories_2.png)

Acestea sunt aceleași intrări pe care altfel le-ați accesa prin foile **[Tratamente](#v4changes-treatments)** și **[Gestionați](#v4changes-manage)** — Lansare rapidă doar le pune în vederea de ansamblu pe cele pe care le folosiți.

### Gestionați

Ecranele din foaia **[Gestionați](#v4changes-manage)**, în aceeași ordine, astfel încât să puteți deschide din bară pe cel pe care îl folosiți cel mai des:

- **Profil**, **Setări insulină** (gestionați și activați configurațiile de insulină — denumit diferit de **Insulină** în mod intenționat, deoarece acel buton administrează un bolus), **Țintă temporară**, **Asistent Rapid**, **Scenarii**, **Automatizare**, **Mâncare**,
- **Mod de funcționare** — închideți sau deschideți bucla, suspendați-o sau deconectați pompa,
- **Clienți autorizați** — doar pe un dispozitiv principal sau pe un client asociat.

Aceste butoane deschid ecranul; nu pornesc nimic singure. Pentru a porni un scenariu sau un Asistent Rapid cu o singură apăsare, adăugați-l din categoria **Scenarii** sau **Asistent Rapid** de mai jos.

![Categoria Gestionați din catalog](../images/v4/QuickLaunch/quicklaunch_categories_manage.png) ![Categoria Gestionați, continuare](../images/v4/QuickLaunch/quicklaunch_categories_manage_2.png)

### Asistent Rapid

Fiecare dintre presetările dumneavoastră **[Asistent Rapid](QuickWizards.md)** poate fi adăugată ca buton, astfel încât o masă recurentă să fie la o apăsare distanță în vederea de ansamblu. Butonul poartă numele presetării și arată cantitatea de carbohidrați/insulină; apăsarea lui rulează Asistentul Rapid cu confirmarea obișnuită.

Asistenții Rapizi setați să apară doar pe ceas nu sunt oferiți. Un buton Asistent Rapid din bară urmează aceleași reguli ca în foaia **Tratamente**: este ascuns în afara [intervalului de timp valid](#quickwizard_validity) și pentru scurt timp după folosire. Rămâne în configurația barei dumneavoastră și reapare când Asistentul Rapid poate fi folosit din nou.

### Scenarii

Fiecare **[scenariu](Scenes.md)** activat poate fi adăugat ca buton. Apăsarea lui cere confirmare, apoi activează scenariul (același set de acțiuni pe care l-ați obține din ecranul Scenarii). Această categorie apare doar dacă aveți cel puțin un scenariu.

Indiciul și catalogul arată același rezumat ca **Gestionați → Scenarii**, de exemplu *„3 acțiuni, 2 h → Cooldown”*, unde numele de după săgeată este scenariul de continuare.

### Automatizare

Regulile dumneavoastră de automatizare **acțiune a utilizatorului** (cele pe care le declanșați manual) pot fi adăugate ca butoane. Apăsarea uneia cere confirmare, apoi rulează acțiunile regulii respective.

```{admonition} Automation buttons run on the master
:class: note
Automatizarea se execută pe **dispozitivul principal**, deci scurtăturile de automatizare sunt oferite și rulează doar pe dispozitivul principal. Ele nu sunt disponibile pe un **[client](../RemoteFeatures/ClientMasterControl.md)** asociat.
```

### Ținte Temporare Presetate

Fiecare dintre presetările dumneavoastră de **[țintă temporară](TempTargets.md)** poate fi adăugată ca buton (sunt afișate numele, ținta și durata ei, de exemplu *„Mănânc în curând — 5,0 mmol/L, 45 min”*). Apăsarea lui cere confirmare, apoi pornește ținta temporară respectivă.

![Categoriile dinamice — Asistent Rapid și Ținte Temporare Presetate (Scenarii și Automatizare apar când aveți)](../images/v4/QuickLaunch/quicklaunch_dynamic.png)

(profile-shortcuts)=
### Profil

Fiecare **[profil](ProfileSwitch-ProfilePercentage.md)** poate fi adăugat ca **scurtătură** care execută o **schimbare de profil** cu o singură apăsare. Spre deosebire de majoritatea scurtăturilor, o scurtătură de profil are propriul **procentaj** și propria **durată**, pe care le setați după adăugare cu butonul **✏️**:

- **Procentaj** (30–250 %, în pași de 5 %) — modifică proporțional profilul când este aplicat. 100 % îl folosește ca atare.
- **Durată** (0–10080 min, adică până la 7 zile, în pași de 10 min) — cât durează schimbarea. **0 = Permanent** (până faceți o nouă schimbare).

![Scurtături de profil și categorii de module în catalog](../images/v4/QuickLaunch/quicklaunch_categories.png)

Astfel puteți păstra mai multe butoane pentru **același** profil, cu intensități diferite — de exemplu *„Profil 100 %”* și *„Profil 70 % timp de 2 h”* — și îl puteți aplica pe oricare cu o singură apăsare. (Puteți adăuga același profil de mai multe ori, cu setări diferite.)

### Module

![Scurtături de module în catalog](../images/v4/QuickLaunch/quicklaunch_categories_6.png)

În sfârșit, orice **modul activat** care are propriul ecran poate fi adăugat ca scurtătură pentru a-l deschide direct. Acestea sunt grupate după tipul modulului — **Pompă**, **Sursă glicemie**, **APS**, **Buclă**, **Detectare sensibilitate**, **Netezire**, **Calibrare**, **Constrângeri**, **Comunicare** și **General** — astfel încât, de exemplu, să puteți sări direct la ecranul pompei sau al buclei din vederea de ansamblu.

---

## Lansare rapidă și dispozitivul principal/client

Spre deosebire de majoritatea setărilor, **bara Lansare rapidă este configurată separat pentru fiecare dispozitiv** — este stocată **local și nu este sincronizată** între dispozitivul principal și clienții asociați, deci fiecare dispozitiv își păstrează propriul set de butoane. (*Este* inclusă în **copia de rezervă/exportul** setărilor, deci o restaurare o aduce înapoi pe același dispozitiv.)

Ce poate pune fiecare dispozitiv în bara lui depinde totuși de ce are: Asistenții Rapizi, scenariile, presetările de ținte temporare și profilurile se sincronizează toate, deci catalogul unui client oferă aceleași elemente — pur și simplu le alegeți separat pentru fiecare dispozitiv. Câteva detalii de știut:

- Butoanele a căror țintă nu mai există (un Asistent Rapid, un scenariu sau o presetare ștearsă, o regulă dezactivată) sunt **omise automat**.
- Scurtăturile **Automatizare** sunt oferite și rulează doar pe **dispozitivul principal** (automatizarea se execută pe dispozitivul principal). Butoanele pentru scenarii, Asistenți Rapizi, ținte temporare și profiluri sunt disponibile pe un client.
- Când apăsați pe un client un buton care trebuie să ruleze pe dispozitivul principal (un bolus, o țintă temporară, o schimbare de profil sau un scenariu), **dispozitivul principal** îl execută și creează confirmarea. Vezi [Controlul dispozitiv principal ↔ client](../RemoteFeatures/ClientMasterControl.md).

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - quicklaunch_toolbar.png    (cropped close-up of the overview toolbar pill)
       - quicklaunch_overview.png   (full overview showing the toolbar in place)
       - quicklaunch_config.png     (Configure QuickLaunch: Selected actions + Treatment + start of Manage)
       - quicklaunch_dynamic.png    (catalog: Quick Wizard / Scenes / Automation / Temp Target Presets)
       - quicklaunch_categories.png (catalog: Profile shortcuts + plugin categories)
     No QuickLaunch action was actually run (nothing delivered; only scrolled).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
