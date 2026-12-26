(global-search)=
# Căutare globală

**AAPS** v4 are o casetă de **căutare globală** în partea de sus a ecranului principal. Tastați un cuvânt și căutarea se face în toată aplicația deodată: module, dialoguri, ecrane de setări, preferințe individuale și, dacă sunteți online, și în **documentația AndroidAPS**. Este cea mai rapidă metodă de a ajunge la o setare sau la un ecran fără să vă amintiți unde se află.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Deschiderea căutării

Apăsați câmpul **🔍 Căutați** din partea de sus a ecranului **Prezentare generală** (lângă meniul ☰). Începeți să tastați și rezultatele apar pe măsură ce scrieți (după o scurtă pauză), grupate pe categorii:

![Rezultatele căutării globale, grupate pe categorii](../images/v4/Search/search_results.png)

Cât timp caseta este goală, **AAPS** afișează **Căutări recente**, cele mai noi primele (până la zece). Atingeți una pentru a relua căutarea respectivă sau atingeți **✕** de la capătul unui rând pentru a elimina din listă doar acea căutare. O căutare este adăugată în listă când deschideți unul dintre rezultatele ei, așa că nu se păstrează cuvintele scrise pe jumătate. Lista este salvată doar pe acest telefon: nu este inclusă într-un export al setărilor și nu este trimisă către **AAPSClient**.

Ștergeți caseta cu **✕** sau închideți căutarea cu butonul **Înapoi** al dispozitivului.

---

## Căutare în engleză *sau* în limba dumneavoastră

Acesta este lucrul important de știut: căutarea se face în **ambele** texte: cel din **limba selectată** **și** cel original în **engleză**.

- Dacă aplicația dumneavoastră este, de exemplu, în germană sau cehă, puteți tasta cuvântul **tradus** **sau** cuvântul în **engleză**: ambele găsesc setarea.
- O potrivire cu titlul **tradus** are cel mai bun loc în listă, apoi titlul în **engleză**, apoi **descrierile** traduse și cele în engleză.
- Căutarea ignoră **accentele/semnele diacritice** (astfel *ů* se potrivește cu *u*, iar *é* cu *e*) și **nu face diferența între majuscule și minuscule**.

Aceasta înseamnă că un ghid sau o postare de forum scrise în engleză vă duc la setarea potrivită chiar dacă telefonul dumneavoastră afișează totul tradus.

---

## Ce cuprinde căutarea

Rezultatele sunt grupate în aceste categorii:

- **Module**: toate modulele vizibile în versiunea dumneavoastră (aceleași care sunt listate la [Configurație](../SettingUpAaps/ConfigBuilder.md)). Fiecare rând de modul are propriul **comutator de activare**, deci puteți activa sau dezactiva un modul direct din rezultate. Apăsarea rândului unui modul dezactivat (care poate fi comutat) îl activează. Dacă setările dumneavoastră sunt [protejate](#Preferences-settings-protection), comutarea unui modul cere parola pentru setări.
- **Dialoguri**: ecranele de tratamente/acțiuni și de administrare (Asistent bolusare, Insulină, Bolus extins, Calibrare, Țintă temporară, Profil, …). Ecranele care nu se aplică versiunii dumneavoastră sunt omise (de exemplu *Asociați cu dispozitivul principal* pe un dispozitiv principal, *Clienți autorizați* pe un client).
- **Categorii de preferințe**: **ecranele** și subecranele de setări, atât cele încorporate (General, Aspect, Protecție, Alerte, Mentenanță, …), cât și cele ale modulelor, plus micile grupuri de setări la care se ajunge din dialoguri (butoanele Umplere, pașii butoanelor Insulină/Carbohidrați, pragurile luminilor de stare, setările asistentului, …).
- **Preferințe**: fiecare **setare individuală** care are un titlu. Acestea sunt filtrate în funcție de versiunea/modul dumneavoastră, deci vedeți doar setările care se aplică efectiv (APS / NSClient / controlul pompei).
- **Documentație**: pagini din **documentația online AndroidAPS** (vezi mai jos).

```{admonition} Settings that belong to a disabled plugin
:class: note
O preferință al cărei modul este în prezent **dezactivat** apare totuși în listă, **estompată** și neapăsabilă, cu o notă *„Modul … dezactivat”*. Astfel știți că setarea există și ce modul trebuie să activați pentru a ajunge la ea.

![O setare estompată a unui modul dezactivat](../images/v4/Search/search_disabled_plugin.png)
```

---

## Rezultate din documentație (online)

În timp ce se execută căutarea locală, **AAPS** interoghează în paralel și **documentația oficială AndroidAPS** (găzduită pe ReadTheDocs). Paginile potrivite apar într-un grup **Documentație** la final, fiecare cu o pictogramă 📖, titlul secțiunii și un scurt fragment:

![Rezultate din documentație (wiki), cu fragmente](../images/v4/Search/search_documentation.png)

- Dacă documentația este tradusă în limba aplicației dumneavoastră, **AAPS** caută în același timp în paginile traduse și în cele în engleză. Paginile în limba dumneavoastră apar primele, apoi paginile în engleză care nu au fost deja găsite.
- Apăsarea unui rezultat din documentație deschide pagina respectivă în **browser**.
- Căutarea în documentație necesită **internet**. Când sunteți offline, primiți în schimb nota *„Căutarea în documentație necesită o conexiune la internet”*, iar rezultatele locale (din aplicație) funcționează normal.

---

## Deschiderea unui rezultat

Apăsați un rezultat pentru a ajunge direct la el:

- **Modul** → deschide modulul respectiv.
- **Dialog** → deschide ecranul sau dialogul respectiv.
- **Categorie de preferințe** → deschide ecranul de setări respectiv.
- **Preferință** → deschide setarea **pe loc** (sare direct la ea în ecranul ei).
- **Documentație** → deschide pagina în browser.

Deschiderea setărilor și a acțiunilor protejate respectă în continuare **[protecția](#Preferences-protection)** (PIN/parolă), exact ca atunci când ați fi ajuns acolo manual. După ce ați acționat asupra unui rezultat, puteți apăsa **Înapoi** pentru a reveni la rezultatele căutării.

---

## Comenzi rapide pentru utilizatori avansați

Două interogări speciale listează o întreagă categorie deodată:

- `%PLUGINS%`: listează **toate** modulele.
- `%DIALOGS%`: listează **toate** dialogurile/ecranele de acțiune.

---

```{admonition} The index stays current
:class: note
Indexul de căutare este creat la prima căutare și rămâne apoi pregătit. Este reconstruit automat când **activați/dezactivați un modul** sau **schimbați limba aplicației**, astfel încât rezultatele reflectă întotdeauna configurația dumneavoastră actuală.
```

---


<!-- =====================================================================
     Screenshots captured from a real master device (query "bolus"):
       - search_results.png        (categorized local results: Dialogs / Preference categories / Preferences)
       - search_disabled_plugin.png (greyed-out preference from a disabled plugin)
       - search_documentation.png   (online ReadTheDocs results with 📖 icon + snippets)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
