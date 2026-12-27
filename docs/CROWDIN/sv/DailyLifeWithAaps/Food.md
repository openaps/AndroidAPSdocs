(food)=

(food-your-food-database)=
# Matdatabas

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

{bdg-info}`AAPS 4.0.2+` **AAPS** ber dig bekräfta innan ett livsmedel tas bort. Du kan inte ångra borttagningen. (**AAPS** 4.0.1 och äldre tar bort livsmedlet direkt och visar åtgärden **Ångra**.)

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

Matlistan delas via **Nightscout** i **båda riktningarna**:

- **Från Nightscout:** ett livsmedel som läggs till eller ändras i Nightscout kommer till **AAPS** av sig självt. Du behöver ingen **Full synkronisering**.
- **Till Nightscout:** huvudtelefonen laddar upp de livsmedel som du lägger till, ändrar eller tar bort i **AAPS**. Det är den enda telefonen som skriver livsmedel till Nightscout.
- **På en parkopplad AAPSClient:** en klient med rollen **Vårdgivare** eller högre ändrar livsmedel via huvudtelefonen. Om klienten inte är parkopplad, inte kan nå huvudtelefonen eller har en lägre roll är dess matlista skrivskyddad och skärmen visar orsaken. Du kan fortfarande söka i listan och använda knappen för kalkylatorn.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Ett livsmedel som du tar bort i Nightscout kan finnas kvar på huvudtelefonen. Ta bort det i **AAPS**, så tas det också bort från Nightscout.
```

Detta kräver Nightscout **15.0.9** eller senare, se [Mat delas via Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Matlistan kommer från Nightscout bara med en **Full synkronisering**. Livsmedel som du lägger till eller ändrar i **AAPS** stannar på den telefonen. Om du vill dela en och samma lista mellan dina telefoner redigerar du den i Nightscouts livsmedelsredigerare.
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
