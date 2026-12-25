(food)= (food-your-food-database)=
# Baza de date cu alimente

Baza de date **Mâncare** este lista dumneavoastră personală de alimente salvate. Each entry stores a food's **carbs** (and, optionally, its fat, protein, energy and a category), so you can keep the things you eat often in one place and start a bolus from a saved food with its carbs already filled in.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Deschiderea bazei de date cu alimente

Open the **Manage** screen (bottom navigation) and choose **Food** (*“Manage food database entries”*). In **AAPS** v4 Food is **no longer a plugin** — there is nothing to enable; it is a standalone screen reached from the [Manage sheet](#v4changes-manage).

---

## Lista de alimente

Your foods are shown as a scrollable list. Fiecare rând arată **numele** alimentului, **porția / unitatea / categoria** și **carbohidrații**:

![Lista bazei de date cu alimente, cu căutare și butonul de adăugare](../images/v4/Food/food_list.png)

- **🔍 Search** (top) — filter the list by **name** (case-insensitive).
- **Category filter** — chips let you narrow the list to a **category**; once a category is picked, **subcategory** chips appear for it. (Tap a selected chip again to clear it.)
- **➕** (bottom-right) — add a new food (see below).
- Tap a row to **edit** that food.

If the list (or the current filter) has no entries, the screen shows **No data**.

---

## Adăugarea și editarea unui aliment

Tap **➕** to add, or tap an existing row to edit. An editor opens as a bottom sheet (**Add Food** / **Edit Food**):

![Editorul de alimente — nume, categorie, porție, carbohidrați și macronutrienți](../images/v4/Food/food_editor.png)

Câmpurile sunt:

- **Nume** — obligatoriu (nu puteți salva fără el).
- **Category** and **Subcategory** — optional, used to group/filter foods.
- **Portion** and **Unit** — the typical serving size; **Unit** defaults to **g**.
- **Carbohidrați (g)** — cantitatea de carbohidrați a alimentului.
- **Fat (g)**, **Protein (g)**, **Energy (kJ)** — optional nutrition values.

Tap **Save** to store it, or **Cancel** to discard. Când editați un aliment existent, editorul are și un buton **Ștergeți**.

{bdg-info}`AAPS 4.0.2+` **AAPS** vă cere confirmarea înainte de a șterge un aliment. Ștergerea nu poate fi anulată. (**AAPS** 4.0.1 și versiunile mai vechi șterg alimentul imediat și afișează acțiunea **Anulați**.)

---

## Using a food for a bolus

Fiecare rând de aliment are un buton **calculator**. Tapping it opens the **bolus wizard** with that food's **carbs** already filled in and the food's **name** added as the treatment note — so you confirm and deliver without re-typing the carbs.

```{admonition} The carbs value is used as-is
:class: note
The food's stored **carbs** number is passed straight to the wizard — **AAPS** does not multiply it by the portion or by how much you ate. If you have a different amount, adjust the carbs in the wizard before confirming. (There is no food picker *inside* the bolus wizard or the carbs dialog; you start from the food row here.)
```

---

## Where foods come from (Nightscout sync)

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

## Not on the watch

The food database is a **phone** feature — there is no food browser, tile or menu on a **Wear OS watch**.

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
