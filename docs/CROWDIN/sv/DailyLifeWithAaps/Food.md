(food)= (food-your-food-database)=
# Food database

**Matdatabasen** är din personliga lista med sparade livsmedel. Varje post sparar ett livsmedels **kolhydrater** (och om du vill även fett, protein, energi och en kategori). Då kan du ha det du ofta äter på ett ställe och starta en bolus från ett sparat livsmedel där kolhydraterna redan är ifyllda.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Öppna matdatabasen

Öppna skärmen **Hantera** (navigeringen längst ner) och välj **Matdatabas** (*”Hantera matdatabasposter”*). I **AAPS** v4 är matdatabasen **inte längre en plugin**. Det finns inget att aktivera; det är en egen skärm som du når från [menyn Hantera](#v4changes-manage).

---

## Listan med livsmedel

Dina livsmedel visas i en lista som du kan rulla. Varje rad visar livsmedlets **namn**, dess **portion / enhet / kategori** och dess **kolhydrater**:

![Listan i matdatabasen, med sökning och knappen för att lägga till](../images/v4/Food/food_list.png)

- **🔍 Sök** (överst) - filtrera listan efter **namn** (skiftlägesokänsligt).
- **Kategorifilter** - med knappar (chips) kan du begränsa listan till en **kategori**. När du har valt en kategori visas knappar för dess **underkategorier**. (Tryck på en vald knapp igen för att ta bort valet.)
- **➕** (nere till höger) - lägg till ett nytt livsmedel (se nedan).
- Tryck på en rad för att **redigera** livsmedlet.

Om listan (eller det aktuella filtret) inte har några poster visar skärmen **Inga data**.

---

## Lägga till och redigera ett livsmedel

Tryck på **➕** för att lägga till, eller tryck på en befintlig rad för att redigera. En redigerare öppnas som ett ark längst ner (**Lägg till mat** / **Redigera mat**):

![Redigeraren för livsmedel - namn, kategori, portion, kolhydrater och makronäringsämnen](../images/v4/Food/food_editor.png)

Fälten är:

- **Namn** - krävs (du kan inte spara utan det).
- **Kategori** och **Underkategori** - valfria, används för att gruppera/filtrera livsmedel.
- **Portion** och **Enhet** - den vanliga portionsstorleken. **Enhet** är **g** som standard.
- **Kolhydrater (g)** - mängden kolhydrater i livsmedlet.
- **Fett (g)**, **Protein (g)**, **Energi (kJ)** - valfria näringsvärden.

Tryck på **Spara** för att spara, eller på **Avbryt** för att slänga ändringarna. När du redigerar ett befintligt livsmedel har redigeraren också knappen **Radera**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Använda ett livsmedel för en bolus

Varje rad med livsmedel har en knapp för **kalkylatorn**. Om du trycker på den öppnas **kalkylatorn** med livsmedlets **kolhydrater** redan ifyllda och livsmedlets **namn** som anteckning för behandlingen. Du bekräftar och ger bolusen utan att skriva kolhydraterna igen.

```{admonition} The carbs value is used as-is
:class: note
Det sparade antalet **kolhydrater** skickas direkt till kalkylatorn. **AAPS** multiplicerar det inte med portionen eller med hur mycket du åt. Om du har en annan mängd, justera kolhydraterna i kalkylatorn innan du bekräftar. (Det finns inget val av livsmedel *inne i* kalkylatorn eller dialogen för kolhydrater; du startar från raden med livsmedlet här.)
```

---

## Var livsmedlen kommer ifrån (synkronisering med Nightscout)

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

## Inte på klockan

Matdatabasen är en funktion i **telefonen**. Det finns ingen bläddring bland livsmedel, ingen bricka (tile) och ingen meny på en **Wear OS-klocka**.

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
