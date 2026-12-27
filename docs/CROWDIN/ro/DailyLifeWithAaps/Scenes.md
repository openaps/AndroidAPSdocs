(scenes)=
# Scenarii (presetări pentru situații)

Un **scenariu** este o presetare cu nume care aplică **un set de acțiuni deodată** — de exemplu, o presetare *Somn*, *Activitate fizică* sau *Zi de boală* care schimbă profilul, setează o țintă temporară, pornește sau oprește SMB și adaugă o notă în careportal, cu o singură apăsare, opțional pentru o durată stabilită.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Ce este un scenariu

În loc să schimbați manual mai multe lucruri de fiecare dată când apare o situație care se repetă, le setați o singură dată ca scenariu și îl activați cu o singură apăsare. Un scenariu poate include oricare dintre aceste acțiuni:

- **Schimbare de profil** — schimbați profilul și/sau îl modificați procentual (de ex. 70 %).
- **Țintă temporară** — setați o țintă temporară (de ex. *Exercițiu fizic*, *Mănânc în curând* sau o valoare personalizată).
- **SMB pornit/oprit** — activați sau dezactivați super-micro-bolusurile cât timp scenariul este activ.
- **Modul buclei** — schimbați modul de funcționare (de ex. într-un mod mai prudent).
- **Notă în careportal** — înregistrați un eveniment (de ex. *Activitate fizică*, *Boală*) astfel încât să apară pe grafic și în Nightscout.

Un scenariu are și o **durată** — un timp fix (minute/ore/zile) sau *Nedefinit (sfârșit manual)* — și o **acțiune de final** care rulează când se termină: fie o **notificare**, fie poate **continua** cu alt scenariu (de exemplu *Zi de boală → Activitate fizică*).

---

## Gestionarea scenariilor

Deschideți **Gestionați → Scenarii** pentru a vedea, crea, edita, activa/dezactiva și reordona scenariile.

![Ecranul de gestionare a scenariilor](../images/v4/Scenes/scenes_list.png)

Fiecare card de scenariu arată:

- o **casetă de bifare** pentru a activa/dezactiva scenariul,
- o **pictogramă** și un **nume**,
- un rezumat — *„N acțiuni, durată”* — și **→ scenariul de continuare**, dacă scenariul continuă cu altul,
- și trei butoane: **▶ activare**, **✏️ editare**, **🗑️ ștergere**.

Apăsați butonul **+** pentru a crea un scenariu nou.

---

## Crearea sau editarea unui scenariu

### Porniți de la un șablon

Pentru a **crea** un scenariu, apăsați butonul **+** de pe ecranul Scenarii. Primul pas este **Porniți de la șablon**: alegeți un scenariu gata făcut pentru o situație obișnuită — *Activitate fizică*, *Zi de boală*, *Zi de boală - Vărsături*, *Somn*, *Noapte după efort fizic*, *Înainte de masă*, *Alcool*, *Șofat*, *Baie sau duș*, *Faza luteală*, *Vreme fierbinte*, *Procedură medicală* — sau porniți de la un scenariu *Necompletat*. Fiecare șablon **completează în prealabil acțiunile recomandate**, iar în pașii următori puteți ajusta orice. De exemplu, șablonul *Somn* durează 8 ore și setează o țintă temporară: selectează presetarea dumneavoastră de țintă temporară *Personalizat*, dacă aveți una, altfel alegeți o presetare în pasul *Țintă temporară*.

![„Porniți de la șablon” — alegeți un punct de plecare](../images/v4/Scenes/templates_picker.png)

După ce alegeți un șablon, este explicat scopul lui — *când* și *de ce* se folosește — înainte de a continua:

![Explicația unui șablon](../images/v4/Scenes/template_explanation.png)

### Parcurgeți acțiunile pas cu pas

Restul editorului este un asistent scurt, **pas cu pas**. Fiecare pas este un tip de acțiune, cu un comutator *„Includeți … în scenariu”* — activați-l doar pentru acțiunile pe care doriți să le execute acest scenariu și lăsați-l oprit pentru restul.

![Editorul de scenarii — pasul Schimbare de profil](../images/v4/Scenes/scene_editor.png)

Parcurgeți pașii cu **Următor**/**Înapoi**: *Schimbare de profil*, *Țintă temporară*, *SMB*, *Modul buclei*, *Notă în careportal*, apoi **durata**, **acțiunea de final** (notificare sau continuare cu alt scenariu) și, în sfârșit, **numele și pictograma** scenariului. Salvați când ați terminat. (Pentru a **edita** un scenariu existent, apăsați butonul **✏️** al acestuia — ajungeți direct în acești pași.)

Fiecare pas începe cu o scurtă explicație a ceea ce face acțiunea. Pașii arată astfel, aici cu șablonul *Activitate fizică*:

**Țintă temporară** — alegeți una dintre presetările dumneavoastră de țintă temporară:

![Pasul Țintă temporară](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — activați sau dezactivați SMB cât timp scenariul este activ:

![Pasul SMB](../images/v4/Scenes/scene_editor_step4.png)

**Mod de funcționare** — opțional, schimbați modul buclei:

![Pasul Mod de funcționare](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — tipul de eveniment și nota de înregistrat:

![Pasul Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Durată** — cât timp rămâne activ scenariul; 0 înseamnă până îl încheiați dumneavoastră:

![Pasul Durată](../images/v4/Scenes/scene_editor_step7.png)

**Scenariu de continuare** — opțional, scenariul care pornește când se termină acesta:

![Pasul Scenariu de continuare](../images/v4/Scenes/scene_editor_followup.png)

**Scenariu** — numele și pictograma. Apăsați **Finalizați** pentru a salva:

![Pasul nume și pictogramă](../images/v4/Scenes/scene_editor_step9.png)

---

## Activarea unui scenariu

Activați un scenariu din lista **Scenarii** (butonul **▶**) sau din intrarea **Scenarii** din navigarea de jos. În foaia **Scenarii** din navigarea de jos, fiecare scenariu arată același rezumat ca în lista Scenarii, iar **creionul** din partea de sus a foii deschide **Gestionați → Scenarii** pentru a crea sau edita scenariile.

![Foaia Scenarii din navigarea de jos](../images/v4/Scenes/scenes_sheet.png)

Dacă [protecția bolusului](#Preferences-protection) este activată, **AAPS** o cere înainte ca un scenariu să înceapă sau să se încheie. Pentru modificarea unui scenariu este nevoie în schimb de [protecția setărilor](#Preferences-settings-protection).

Înainte de a se aplica ceva, primiți o **confirmare** care listează exact ce va face scenariul, pentru a o putea verifica:

![Confirmarea activării scenariului, cu lista acțiunilor incluse](../images/v4/Scenes/scene_confirmation.png)

Dacă scenariul continuă cu altul, confirmarea se termină cu **→** și numele scenariului de continuare, la fel ca în lista Scenarii.

Când porniți scenariul din intrarea **Scenarii** din navigarea de jos, confirmarea este un dialog mai simplu, cu aceeași listă de acțiuni. Apăsați **OK** pentru a activa:

![Confirmarea scenariului când este pornit din navigarea de jos](../images/v4/Scenes/scene_confirmation_from_sheet.png)

După ce confirmați, acțiunile sunt aplicate, iar **scenariul activ** este afișat în partea de sus a vederii de ansamblu, cu un buton **Încheiați scenariul**. Dacă scenariul continuă cu altul, bannerul indică și numele scenariului de continuare:

![Bannerul scenariului activ din vederea de ansamblu, cu butonul Încheiați scenariul](../images/v4/Scenes/scene_active_banner.png)

Acțiunile scenariului rămân în vigoare până când:

- se termină **durata** lui (rulează **acțiunea de final** — o notificare sau continuarea cu scenariul următor), sau
- apăsați **Încheiați scenariul** pentru a-l încheia manual. Dacă scenariul continuă cu altul, aveți două opțiuni: **Săriți la** scenariul de continuare (scenariul activ se încheie, iar cel de continuare pornește acum) sau **Încheiați scenariul** (scenariul activ se încheie, iar cel de continuare nu pornește).

Un scenariu fără continuare vă cere doar să confirmați:

![Dialogul Încheiați scenariul](../images/v4/Scenes/scene_end_dialog.png)

Încheierea unui scenariu **anulează** modificările făcute de el (de exemplu schimbarea de profil și ținta temporară pe care le-a pornit). Fereastra **Încheiați scenariul** afișează ce va fi anulat, de exemplu *Anulați ținta temporară*, *Reveniți la profilul de dinainte de schimbare*, *Reactivați SMB* sau *Anulați modificarea modului de funcționare*. Intrările Careportal create de scenariu rămân: în acest caz fereastra spune *Intrările din CarePortal nu vor fi readuse la starea anterioară*. Confirmarea întreabă *Încheiați scenariul "..." și anulați modificările?* și afișează ce va fi anulat, câte un rând pentru fiecare modificare: de exemplu *Anulați ținta temporară*, *Reveniți la profilul de dinainte de schimbare*, *Reactivați SMB* sau *Anulați modificarea modului de funcționare*. Notele din Careportal rămân: lista se încheie atunci cu *Intrările din CarePortal nu vor fi readuse la starea anterioară*. Primiți aceeași confirmare, fie că încheiați scenariul din bannerul de pe ecranul principal, fie din ecranul Scenarii.

Cât timp un scenariu este activ, profilul și ținta de pe ecranul principal au o mică pictogramă de scenariu, dacă scenariul le-a setat. Foaia **Scenarii** din navigarea de jos rămâne disponibilă pentru a porni alt scenariu:

![Foaia Scenarii cât timp un scenariu este activ](../images/v4/Scenes/scenes_sheet_active.png)

Când durata se termină de la sine, modificările sunt anulate imediat, iar bannerul se schimbă în **Scenariu încheiat**, cu un buton **Renunțați**. Renunțarea doar șterge bannerul de pe ecran — scenariul în sine s-a terminat deja, deci regulile de automatizare și un scenariu de continuare merg mai departe fără să aștepte.

---

## Declanșarea scenariilor din Automatizare

Un scenariu nu trebuie pornit neapărat manual — **Automatizarea** îl poate rula pentru dumneavoastră. Când adăugați o acțiune la o regulă de automatizare (**Gestionați → Automatizare**), selectorul de acțiuni are o categorie **Scenarii**:

- **Rulați scenariul** — activează un scenariu când se declanșează condițiile regulii (de exemplu la o oră stabilită, când ajungeți undeva sau când glicemia depășește un prag).
- **Activați scenariul** / **Dezactivați scenariul** — fac un scenariu disponibil (sau indisponibil) fără a-l activa.

![Acțiunile „Scenarii” din selectorul de acțiuni Automatizare](../images/v4/Scenes/automation_scene_action.png)

Automatizarea poate și să **reacționeze la** un scenariu: lista de condiții include o condiție **Scenariu**, astfel încât o regulă să ruleze doar cât timp este activ un anumit scenariu. Împreună cu **acțiunea de final** a unui scenariu (anulare, notificare sau continuare cu alt scenariu), aceasta permite scenariilor să pornească, să se succeadă și să se termine automat.

---

## Scenarii cu dispozitivul principal/client și cu un ceas

**Scenariul activ în prezent este sincronizat** pe toate dispozitivele dumneavoastră asociate — îl activați pe un telefon, iar celelalte îl afișează și ele.

Un **client** asociat (**AAPSClient**) poate de asemenea să activeze sau să încheie un scenariu: cererea este trimisă către **dispozitivul principal**, care creează confirmarea și aplică scenariul în starea proprie. Vezi [Controlul dispozitiv principal ↔ client](../RemoteFeatures/ClientMasterControl.md) pentru detalii despre cum funcționează.

(scenes-from-watch)=
### De pe un ceas Wear OS

Scenariile sunt disponibile pe un **ceas Wear OS** ca **panou (tile) Scenariu**. Glisați până la panoul **Scenariu** în caruselul de panouri al ceasului (adăugați-l mai întâi din lista de panouri a caruselului, dacă nu este încă acolo) și apăsați scenariul pe care doriți să îl porniți:

![Panoul Scenariu pe un ceas Wear OS](../images/v4/Scenes/scene_watch_tile.png)

Panoul are patru locuri. Implicit, fiecare loc se completează **automat** cu următorul dintre scenariile dumneavoastră activate, în ordinea din telefon. Pentru a alege dumneavoastră, **apăsați lung panoul** și deschideți setările lui: pentru fiecare dintre cele patru locuri puteți păstra **Automat**, fixa un **anumit scenariu** sau selecta **Niciunul** pentru a lăsa locul gol. Un loc fixat pe un scenariu care a fost între timp șters sau dezactivat afișează **Indisponibil** — alegeți alt scenariu pentru el.

Ceasul afișează apoi o confirmare — apăsați **✓** pentru a activa sau glisați înapoi pentru a anula:

![Confirmarea unui scenariu pe ceas](../images/v4/Scenes/scene_watch_confirm.png)

La fel ca pe un client, **dispozitivul principal creează confirmarea și rulează scenariul**; ceasul doar transmite cererea (prin telefonul client, dacă ceasul este asociat cu un client).

Cât timp un scenariu rulează — sau bannerul **Scenariu încheiat** încă apare pe telefon — panoul afișează un buton **Încheiați**, cu numele scenariului dedesubt. Apăsați-l pentru a încheia scenariul activ sau pentru a șterge bannerul rămas, de la încheietura mâinii.

Dacă scenariul care rulează continuă cu altul, panoul afișează și un buton **Omiteți**, cu numele scenariului de continuare dedesubt. Sunt aceleași două opțiuni ca pe telefon:

- **Încheiați** — scenariul activ se încheie. Confirmarea vă spune că scenariul de continuare nu va porni.
- **Omiteți** — scenariul activ se încheie, iar scenariul de continuare pornește acum. Confirmarea numește ambele scenarii.

[Ecranul Stare buclă](#WearOsSmartwatch-loop-status) al ceasului afișează și scenariul activ, timpul rămas și scenariul lui de continuare.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
