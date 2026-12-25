(food)= (food-your-food-database)=
# Food database

Databáza **Jedlo** je váš osobný zoznam uložených jedál. Každý záznam obsahuje **sacharidy** jedla (a voliteľne aj tuky, bielkoviny, energiu a kategóriu). Jedlá, ktoré jete často, tak máte na jednom mieste a bolus môžete spustiť z uloženého jedla s už vyplnenými sacharidmi.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Otvorenie databázy jedál

Otvorte obrazovku **Spravovať** (spodná navigácia) a vyberte **Jedlo** (*„Spravuj databázu záznamov jedál“*). V **AAPS** v4 už Jedlo **nie je plugin** – nie je potrebné nič povoliť; je to samostatná obrazovka, na ktorú sa dostanete z [panela Spravovať](#v4changes-manage).

---

## Zoznam jedál

Vaše jedlá sa zobrazujú ako posúvateľný zoznam. Každý riadok zobrazuje **názov** jedla, jeho **porciu / jednotku / kategóriu** a jeho **sacharidy**:

![Zoznam databázy jedál s vyhľadávaním a tlačidlom na pridanie](../images/v4/Food/food_list.png)

- **🔍 Hľadať** (hore) – filtruje zoznam podľa **názvu** (bez ohľadu na veľké a malé písmená).
- **Filter kategórií** – pomocou štítkov (chips) môžete zoznam zúžiť na jednu **kategóriu**; po výbere kategórie sa pre ňu zobrazia štítky **podkategórií**. (Ak chcete výber zrušiť, ťuknite znova na vybraný štítok.)
- **➕** (vpravo dole) – pridá nové jedlo (pozrite nižšie).
- Ťuknutím na riadok jedlo **upravíte**.

Ak zoznam (alebo aktuálny filter) nemá žiadne záznamy, obrazovka zobrazí **Žiadne dáta**.

---

## Pridanie a úprava jedla

Ťuknutím na **➕** jedlo pridáte, ťuknutím na existujúci riadok ho upravíte. Editor sa otvorí ako spodný panel (**Pridať jedlo** / **Upraviť jedlo**):

![Editor jedla – názov, kategória, porcia, sacharidy a živiny](../images/v4/Food/food_editor.png)

Polia sú:

- **Názov** – povinné (bez neho sa jedlo nedá uložiť).
- **Kategória** a **Podkategória** – voliteľné, slúžia na zoskupenie a filtrovanie jedál.
- **Porcia** a **Jednotka** – bežná veľkosť porcie; **Jednotka** je predvolene **g**.
- **Sacharidy (g)** – množstvo sacharidov v jedle.
- **Tuky (g)**, **Bielkoviny (g)**, **Energia (kJ)** – voliteľné nutričné hodnoty.

Ťuknutím na **Uložiť** jedlo uložíte, ťuknutím na **Zrušiť** zmeny zahodíte. Pri úprave existujúceho jedla má editor aj tlačidlo **Vymazať**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Použitie jedla pre bolus

Každý riadok jedla má tlačidlo **kalkulačky**. Ťuknutím naň sa otvorí **bolusová kalkulačka** s už vyplnenými **sacharidmi** jedla a s **názvom** jedla pridaným ako poznámka k ošetreniu – stačí potvrdiť a podať bez opätovného zadávania sacharidov.

```{admonition} The carbs value is used as-is
:class: note
Uložené množstvo **sacharidov** jedla sa odovzdá priamo do kalkulačky – **AAPS** ho nenásobí porciou ani tým, koľko ste zjedli. Ak máte iné množstvo, pred potvrdením upravte sacharidy v kalkulačke. (*V* bolusovej kalkulačke ani v dialógu sacharidov nie je výber jedla; začínate tu z riadku jedla.)
```

---

## Odkiaľ jedlá pochádzajú (synchronizácia s Nightscoutom)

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

## Nie na hodinkách

Databáza jedál je funkcia **telefónu** – na **hodinkách s Wear OS** nie je žiadny prehliadač jedál, dlaždica ani menu.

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
