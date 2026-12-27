(food)=

(food-your-food-database)=
# Voedingsdatabase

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

{bdg-info}`AAPS 4.0.2+` **AAPS** vraagt je om een bevestiging voordat het een voedingsmiddel verwijdert. Je kunt dit niet ongedaan maken. (**AAPS** 4.0.1 en ouder verwijdert het voedingsmiddel meteen en toont de actie **Ongedaan maken**.)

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

De lijst met voedingsmiddelen wordt gedeeld via **Nightscout**, in **beide richtingen**:

- **Van Nightscout:** een voedingsmiddel dat in Nightscout wordt toegevoegd of gewijzigd, komt vanzelf in **AAPS**. Je hebt geen **volledige synchronisatie** nodig.
- **Naar Nightscout:** de mastertelefoon uploadt de voedingsmiddelen die je in **AAPS** toevoegt, wijzigt of verwijdert. Het is de enige telefoon die voedingsmiddelen naar Nightscout schrijft.
- **Op een gekoppelde AAPSClient:** een client met de rol **Verzorger** of hoger wijzigt voedingsmiddelen via de mastertelefoon. Als de client niet gekoppeld is, de mastertelefoon niet kan bereiken of een lagere rol heeft, is zijn lijst met voedingsmiddelen alleen-lezen en toont het scherm de reden. Je kunt nog steeds in de lijst zoeken en de knop Calculator gebruiken.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Een voedingsmiddel dat je in Nightscout verwijdert, kan op de mastertelefoon blijven staan. Verwijder het in **AAPS**, dan wordt het ook uit Nightscout verwijderd.
```

Hiervoor is Nightscout **15.0.9** of nieuwer nodig, zie [Voeding wordt gedeeld via Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
De lijst met voedingsmiddelen komt alleen met een **volledige synchronisatie** uit Nightscout. Voedingsmiddelen die je in **AAPS** toevoegt of wijzigt, blijven op die telefoon. Wil je één lijst delen tussen je telefoons, bewerk die dan in de voedingseditor van Nightscout.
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
