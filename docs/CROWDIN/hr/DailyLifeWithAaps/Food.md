(food)= (food-your-food-database)=
# Food database

Baza podataka **Hrana** vaš je osobni popis spremljenih namirnica. Svaki unos sprema **ugljikohidrate** namirnice (i po želji masti, proteine, energiju i kategoriju). Tako namirnice koje često jedete možete držati na jednom mjestu i pokrenuti bolus iz spremljene namirnice s već upisanim ugljikohidratima.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Otvaranje baze podataka o hrani

Otvorite zaslon **Upravljanje** (donja navigacija) i odaberite **Hrana** (*„Upravljajte unosima u bazi hrane“*). U **AAPS-u** v4 Hrana **više nije dodatak** — ništa ne treba omogućiti; to je samostalan zaslon koji otvarate s [ploče Upravljanje](#v4changes-manage).

---

## Popis hrane

Vaše namirnice prikazane su na popisu koji se može pomicati. Svaki redak prikazuje **naziv** namirnice, njezinu **porciju / jedinicu / kategoriju** i njezine **ugljikohidrate**:

![Popis baze podataka o hrani, s pretraživanjem i gumbom za dodavanje](../images/v4/Food/food_list.png)

- **🔍 Traži** (gore) — filtrira popis po **nazivu** (ne razlikuje velika i mala slova).
- **Filtar kategorija** — oznake (chipovi) omogućuju sužavanje popisa na jednu **kategoriju**; kada odaberete kategoriju, za nju se pojavljuju oznake **podkategorija**. (Ponovno dodirnite odabranu oznaku kako biste je poništili.)
- **➕** (dolje desno) — dodaje novu namirnicu (pogledajte ispod).
- Dodirnite redak kako biste **uredili** tu namirnicu.

Ako popis (ili trenutačni filtar) nema unosa, zaslon prikazuje **Nema podataka**.

---

## Dodavanje i uređivanje namirnice

Dodirnite **➕** za dodavanje ili dodirnite postojeći redak za uređivanje. Uređivač se otvara kao ploča na dnu zaslona (**Dodaj hranu** / **Uredi hranu**):

![Uređivač hrane — naziv, kategorija, porcija, ugljikohidrati i makronutrijenti](../images/v4/Food/food_editor.png)

Polja su:

- **Naziv** — obavezno (bez njega ne možete spremiti).
- **Kategorija** i **Podkategorija** — neobavezno, služe za grupiranje/filtriranje namirnica.
- **Porcija** i **Jedinica** — uobičajena veličina obroka; **Jedinica** je prema zadanim postavkama **g**.
- **Ugljikohidrati (g)** — količina ugljikohidrata u namirnici.
- **Masti (g)**, **Proteini (g)**, **Energija (kJ)** — neobavezne prehrambene vrijednosti.

Dodirnite **Spremi** za spremanje ili **Otkaži** za odbacivanje. Kod uređivanja postojeće namirnice uređivač ima i gumb **Izbriši**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Korištenje namirnice za bolus

Svaki redak namirnice ima gumb **kalkulatora**. Dodir na njega otvara **bolus kalkulator** s već upisanim **ugljikohidratima** te namirnice i **nazivom** namirnice kao bilješkom tretmana — tako samo potvrdite i isporučite, bez ponovnog upisivanja ugljikohidrata.

```{admonition} The carbs value is used as-is
:class: note
Spremljeni broj **ugljikohidrata** namirnice prenosi se izravno u kalkulator — **AAPS** ga ne množi s porcijom ni s količinom koju ste pojeli. Ako imate drugu količinu, prilagodite ugljikohidrate u kalkulatoru prije potvrde. (*Unutar* bolus kalkulatora ili dijaloga za ugljikohidrate nema izbora hrane; počinjete ovdje, od retka namirnice.)
```

---

## Odakle dolaze namirnice (sinkronizacija s Nightscoutom)

{bdg-info}`AAPS 4.0.2+`

The food list is shared through **Nightscout**, in **both directions**:

- **From Nightscout:** a food that is added or changed in Nightscout comes to **AAPS** by itself. You do not need a **Full sync**.
- **To Nightscout:** the main phone uploads the foods that you add, change or delete in **AAPS**. It is the only phone that writes food to Nightscout.
- **On a paired AAPSClient:** a client with the role **Caregiver** or higher changes food through the main phone. If the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only and the screen shows the reason. You can still search the list and use the calculator button.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
A food that you delete in Nightscout can stay on the main phone. Delete it in **AAPS**, then it is also removed from Nightscout.
```

This needs Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
The food list comes from Nightscout only with a **Full sync**. Foods that you add or change in **AAPS** stay on that phone. To share one list between your phones, edit it in the Nightscout food editor.
```

---

## Nije dostupno na satu

Baza podataka o hrani je značajka **telefona** — na **Wear OS satu** nema preglednika hrane, pločice ni izbornika.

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
