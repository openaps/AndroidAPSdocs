(food)= (food-your-food-database)=
# Food database

Databasen **Mad** er din personlige liste over gemte madvarer. Hver post gemmer en madvares **kulhydrater** (og, hvis du vil, dens fedt, protein, energi og en kategori). Så kan du have det, du ofte spiser, samlet ét sted og starte en bolus fra en gemt madvare, hvor kulhydraterne allerede er udfyldt.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Åbn maddatabasen

Åbn skærmen **Administrer** (navigationen nederst), og vælg **Mad** (*»Administrer poster i maddatabasen«*). I **AAPS** v4 er Mad **ikke længere et plugin** — der er intet at aktivere; det er en selvstændig skærm, som du åbner fra [arket Administrer](#v4changes-manage).

---

## Madlisten

Dine madvarer vises som en liste, du kan rulle i. Hver række viser madvarens **navn**, dens **portion / enhed / kategori** og dens **kulhydrater**:

![Listen i maddatabasen med søgning og knappen Tilføj](../images/v4/Food/food_list.png)

- **🔍 Søg** (øverst) — filtrer listen efter **navn** (store og små bogstaver er lige meget).
- **Kategorifilter** — med chips kan du begrænse listen til en **kategori**; når en kategori er valgt, vises chips for dens **underkategorier**. (Tryk på en valgt chip igen for at fjerne den.)
- **➕** (nederst til højre) — tilføj en ny madvare (se nedenfor).
- Tryk på en række for at **redigere** den madvare.

Hvis listen (eller det aktuelle filter) ikke har nogen poster, viser skærmen **Ingen data**.

---

## Tilføj og rediger en madvare

Tryk på **➕** for at tilføje, eller tryk på en eksisterende række for at redigere. En editor åbner som et ark nederst (**Tilføj mad** / **Rediger mad**):

![Madeditoren — navn, kategori, portion, kulhydrater og makronæringsstoffer](../images/v4/Food/food_editor.png)

Felterne er:

- **Navn** — skal udfyldes (du kan ikke gemme uden).
- **Kategori** og **Underkategori** — valgfrie, bruges til at gruppere/filtrere madvarer.
- **Portion** og **Enhed** — den normale portionsstørrelse; **Enhed** er som standard **g**.
- **Kulhydrater (g)** — mængden af kulhydrater i madvaren.
- **Fedt (g)**, **Protein (g)**, **Energi (kJ)** — valgfrie næringsværdier.

Tryk på **Gem** for at gemme, eller på **Annuller** for at kassere. Når du redigerer en eksisterende madvare, har editoren også en knap **Slet**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Brug en madvare til en bolus

Hver række i madlisten har en knap til **beregneren**. Et tryk på den åbner **bolusberegneren** med madvarens **kulhydrater** allerede udfyldt og madvarens **navn** tilføjet som notat til behandlingen — så du bare bekræfter og giver bolus uden at skrive kulhydraterne igen.

```{admonition} The carbs value is used as-is
:class: note
Madvarens gemte tal for **kulhydrater** sendes direkte til beregneren — **AAPS** ganger det ikke med portionen eller med, hvor meget du spiste. Hvis du har en anden mængde, så juster kulhydraterne i beregneren, før du bekræfter. (Der er ingen madvælger *inde i* bolusberegneren eller dialogen for kulhydrater; du starter fra madvarens række her.)
```

---

## Hvor madvarerne kommer fra (synkronisering med Nightscout)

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

## Ikke på uret

Maddatabasen er en funktion på **telefonen** — der er ingen madbrowser, intet felt og ingen menu på et **Wear OS-ur**.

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
