(food)= (food-your-food-database)=
# Food database

De database **Voeding** is je eigen lijst met opgeslagen voedingsmiddelen. Elk item bewaart de **koolhydraten** van een voedingsmiddel (en eventueel ook vet, eiwit, energie en een categorie). Zo heb je wat je vaak eet op één plek, en kun je een bolus starten vanuit een opgeslagen voedingsmiddel waarbij de koolhydraten al zijn ingevuld.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## De voedingsdatabase openen

Open het scherm **Beheren** (navigatie onderaan) en kies **Voeding** (*“Voedingsmiddelen beheren”*). In **AAPS** v4 is Voeding **geen plugin meer** — je hoeft niets in te schakelen; het is een apart scherm dat je opent via het [menu Beheren](#v4changes-manage).

---

## De lijst met voedingsmiddelen

Je voedingsmiddelen staan in een lijst waarin je kunt scrollen. Elke regel toont de **naam** van het voedingsmiddel, de **portie / eenheid / categorie** en de **koolhydraten**:

![De lijst van de voedingsdatabase, met zoeken en de knop voor toevoegen](../images/v4/Food/food_list.png)

- **🔍 Zoeken** (bovenaan) — filter de lijst op **naam** (hoofdletters maken niet uit).
- **Filter op categorie** — met chips kun je de lijst beperken tot één **categorie**; als je een categorie kiest, verschijnen er chips voor de **subcategorie**. (Tik nog een keer op een gekozen chip om hem te wissen.)
- **➕** (rechtsonder) — voeg een nieuw voedingsmiddel toe (zie hieronder).
- Tik op een regel om dat voedingsmiddel te **bewerken**.

Als de lijst (of het huidige filter) leeg is, toont het scherm **Geen data**.

---

## Een voedingsmiddel toevoegen en bewerken

Tik op **➕** om toe te voegen, of tik op een bestaande regel om die te bewerken. Er opent een editor onderaan het scherm (**Voedingsmiddel toevoegen** / **Voedingsmiddel bewerken**):

![De editor voor voedingsmiddelen — naam, categorie, portie, koolhydraten en macro's](../images/v4/Food/food_editor.png)

De velden zijn:

- **Naam** — verplicht (zonder naam kun je niet opslaan).
- **Categorie** en **Subcategorie** — optioneel, om voedingsmiddelen te groeperen of te filteren.
- **Portie** en **Eenheid** — de gebruikelijke portiegrootte; **Eenheid** is standaard **g**.
- **Koolhydraten (g)** — de hoeveelheid koolhydraten van het voedingsmiddel.
- **Vet (g)**, **Eiwit (g)**, **Energie (kJ)** — optionele voedingswaarden.

Tik op **Opslaan** om het op te slaan, of op **Annuleren** om het te negeren. Als je een bestaand voedingsmiddel bewerkt, heeft de editor ook een knop **Verwijderen**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Een voedingsmiddel gebruiken voor een bolus

Elke regel heeft een knop **Calculator**. Als je erop tikt, opent de **Bolus wizard** met de **koolhydraten** van dat voedingsmiddel al ingevuld en de **naam** als notitie bij de behandeling — zo bevestig en geef je de bolus zonder de koolhydraten opnieuw in te typen.

```{admonition} The carbs value is used as-is
:class: note
Het opgeslagen aantal **koolhydraten** gaat direct naar de wizard — **AAPS** vermenigvuldigt het niet met de portie of met hoeveel je hebt gegeten. Eet je een andere hoeveelheid, pas dan de koolhydraten in de wizard aan voordat je bevestigt. (Er is geen keuzelijst voor voedingsmiddelen *in* de Bolus wizard of in het venster Koolhydraten; je start vanaf de regel van het voedingsmiddel hier.)
```

---

## Waar de voedingsmiddelen vandaan komen (Nightscout-synchronisatie)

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

## Niet op het horloge

De voedingsdatabase is een functie van de **telefoon** — er is geen voedingslijst, tegel of menu op een **Wear OS-horloge**.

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
