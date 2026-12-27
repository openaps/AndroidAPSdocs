(food)=

(food-your-food-database)=
# Baza de date cu alimente

Baza de date **Mâncare** este lista dumneavoastră personală de alimente salvate. Fiecare intrare păstrează **carbohidrații** unui aliment (și, opțional, grăsimile, proteinele, energia și o categorie). Astfel puteți păstra într-un singur loc alimentele pe care le consumați des și puteți porni un bolus dintr-un aliment salvat, cu carbohidrații deja completați.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Deschiderea bazei de date cu alimente

Deschideți ecranul **Gestionați** (navigarea de jos) și alegeți **Mâncare** (*„Gestionați baza de date cu alimente”*). În **AAPS** v4, Mâncare **nu mai este un plugin** — nu trebuie activat nimic; este un ecran separat, la care ajungeți din [meniul Gestionați](#v4changes-manage).

---

## Lista de alimente

Alimentele dumneavoastră sunt afișate într-o listă derulantă. Fiecare rând arată **numele** alimentului, **porția / unitatea / categoria** și **carbohidrații**:

![Lista bazei de date cu alimente, cu căutare și butonul de adăugare](../images/v4/Food/food_list.png)

- **🔍 Căutați** (sus) — filtrați lista după **nume** (fără diferență între litere mari și mici).
- **Filtru de categorie** — cu ajutorul etichetelor puteți restrânge lista la o **categorie**; după alegerea unei categorii apar etichete pentru **subcategoriile** ei. (Apăsați din nou pe o etichetă selectată pentru a o anula.)
- **➕** (jos, în dreapta) — adăugați un aliment nou (vezi mai jos).
- Apăsați pe un rând pentru a **edita** alimentul respectiv.

Dacă lista (sau filtrul curent) nu are intrări, ecranul afișează **Lipsă date**.

---

## Adăugarea și editarea unui aliment

Apăsați pe **➕** pentru a adăuga sau apăsați pe un rând existent pentru a edita. Se deschide un editor ca foaie în partea de jos (**Adăugați mâncare** / **Editați mâncarea**):

![Editorul de alimente — nume, categorie, porție, carbohidrați și macronutrienți](../images/v4/Food/food_editor.png)

Câmpurile sunt:

- **Nume** — obligatoriu (nu puteți salva fără el).
- **Categorie** și **Subcategorie** — opționale, folosite pentru gruparea și filtrarea alimentelor.
- **Porție** și **Unitate** — mărimea obișnuită a unei porții; **Unitate** este implicit **g**.
- **Carbohidrați (g)** — cantitatea de carbohidrați a alimentului.
- **Grăsimi (g)**, **Proteine (g)**, **Energie (kJ)** — valori nutriționale opționale.

Apăsați pe **Salvați** pentru a-l păstra sau pe **Renunțați** pentru a renunța. Când editați un aliment existent, editorul are și un buton **Ștergeți**.

{bdg-info}`AAPS 4.0.2+` **AAPS** vă cere confirmarea înainte de a șterge un aliment. Ștergerea nu poate fi anulată. (**AAPS** 4.0.1 și versiunile mai vechi șterg alimentul imediat și afișează acțiunea **Anulați**.)

---

## Folosirea unui aliment pentru bolus

Fiecare rând de aliment are un buton **calculator**. Apăsarea lui deschide **asistentul de bolusare** cu **carbohidrații** alimentului deja completați și cu **numele** alimentului adăugat ca notă a tratamentului — astfel confirmați și administrați fără a reintroduce carbohidrații.

```{admonition} The carbs value is used as-is
:class: note
Numărul de **carbohidrați** salvat pentru aliment este transmis direct asistentului — **AAPS** nu îl înmulțește cu porția sau cu cantitatea pe care ați mâncat-o. Dacă mâncați o cantitate diferită, ajustați carbohidrații în asistent înainte de confirmare. (Nu există un selector de alimente *în interiorul* asistentului de bolusare sau al dialogului de carbohidrați; porniți de la rândul alimentului de aici.)
```

---

## De unde provin alimentele (sincronizarea cu Nightscout)

{bdg-info}`AAPS 4.0.2+`

Lista de alimente este partajată prin **Nightscout**, în **ambele direcții**:

- **Din Nightscout:** un aliment adăugat sau modificat în Nightscout ajunge automat în **AAPS**. Nu aveți nevoie de o **Sincronizare completă**.
- **Către Nightscout:** telefonul principal încarcă alimentele pe care le adăugați, le modificați sau le ștergeți în **AAPS**. Este singurul telefon care scrie alimente în Nightscout.
- **Pe un AAPSClient asociat:** un client cu rolul **Îngrijitor** sau mai mare modifică alimentele prin telefonul principal. Dacă clientul nu este asociat, nu poate contacta telefonul principal sau are un rol mai mic, lista sa de alimente este doar pentru citire, iar ecranul arată motivul. Puteți în continuare să căutați în listă și să folosiți butonul calculator.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Un aliment pe care îl ștergeți în Nightscout poate rămâne pe telefonul principal. Ștergeți-l în **AAPS** și atunci este eliminat și din Nightscout.
```

Pentru aceasta este nevoie de Nightscout **15.0.9** sau mai nou, vedeți [Alimentele sunt partajate prin Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Lista de alimente vine din Nightscout doar cu o **Sincronizare completă**. Alimentele pe care le adăugați sau le modificați în **AAPS** rămân pe acel telefon. Pentru a avea o singură listă pe toate telefoanele, editați-o în editorul de alimente din Nightscout.
```

---

## Nu pe ceas

Baza de date cu alimente este o funcție a **telefonului** — nu există un navigator de alimente, un tile sau un meniu pe un **ceas Wear OS**.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - food_list.png    (Manage → Food: list row, search, add button)
       - food_editor.png  ("Add Food" editor: name/category/subcategory/portion/unit/carbs/fat/protein/energy)
     No food was created or deleted (the editor was cancelled).
     Sync facts checked in the code of AAPS 4.0.2: LoadFoodsRunner (download), DataSyncSelectorV3 (upload),
     FoodManagementViewModel (when a client can change food, delete with confirmation).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
