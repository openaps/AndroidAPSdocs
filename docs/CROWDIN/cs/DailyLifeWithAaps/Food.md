(food)= (food-your-food-database)=
# Food database

Databáze **potravin** je váš osobní seznam uložených potravin. Každý záznam ukládá **sacharidy** potraviny (a volitelně také tuky, bílkoviny, energii a kategorii). Věci, které často jíte, tak máte na jednom místě a můžete z uložené potraviny spustit bolus s již vyplněnými sacharidy.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Otevření databáze potravin

Otevřete obrazovku **Spravovat** (spodní navigace) a vyberte **Potraviny** (*„Spravovat položky databáze potravin“*). V **AAPS** v4 už potraviny **nejsou plugin** – nic se nezapíná; je to samostatná obrazovka, na kterou se dostanete z [panelu Spravovat](#v4changes-manage).

---

## Seznam potravin

Vaše potraviny se zobrazují jako posouvatelný seznam. Každý řádek ukazuje **název** potraviny, její **porci / jednotku / kategorii** a její **sacharidy**:

![Seznam databáze potravin s vyhledáváním a tlačítkem pro přidání](../images/v4/Food/food_list.png)

- **🔍 Hledat** (nahoře) – filtruje seznam podle **názvu** (nezáleží na velikosti písmen).
- **Filtr kategorií** – pomocí štítků můžete seznam zúžit na jednu **kategorii**; po výběru kategorie se pro ni zobrazí štítky **podkategorií**. (Dalším klepnutím na vybraný štítek výběr zrušíte.)
- **➕** (vpravo dole) – přidá novou potravinu (viz níže).
- Klepnutím na řádek danou potravinu **upravíte**.

Pokud seznam (nebo aktuální filtr) neobsahuje žádné záznamy, obrazovka ukáže **Žádná data**.

---

## Přidání a úprava potraviny

Pro přidání klepněte na **➕**, pro úpravu klepněte na existující řádek. Otevře se editor jako spodní panel (**Přidat potravinu** / **Upravit potravinu**):

![Editor potraviny – název, kategorie, porce, sacharidy a makroživiny](../images/v4/Food/food_editor.png)

Pole jsou:

- **Název** – povinné (bez něj nelze uložit).
- **Kategorie** a **Podkategorie** – volitelné, slouží k seskupení/filtrování potravin.
- **Porce** a **Jednotka** – obvyklá velikost porce; výchozí **Jednotka** je **g**.
- **Sacharidy (g)** – množství sacharidů v potravině.
- **Tuky (g)**, **Bílkoviny (g)**, **Kalorie (kJ)** – volitelné nutriční hodnoty.

Klepnutím na **Uložit** ji uložíte, klepnutím na **Zrušit** změny zahodíte. Při úpravě existující potraviny má editor také tlačítko **Smazat**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Použití potraviny pro bolus

Každý řádek potraviny má tlačítko **kalkulačky**. Klepnutím na něj otevřete **bolusovou kalkulačku** s již vyplněnými **sacharidy** potraviny a s **názvem** potraviny přidaným jako poznámka k ošetření – stačí potvrdit a podat, bez nového zadávání sacharidů.

```{admonition} The carbs value is used as-is
:class: note
Uložené množství **sacharidů** potraviny se předá přímo do kalkulačky – **AAPS** ho nenásobí porcí ani tím, kolik jste snědli. Pokud máte jiné množství, upravte sacharidy v kalkulačce před potvrzením. (*Uvnitř* bolusové kalkulačky ani v dialogu sacharidů není výběr potravin; začínáte zde z řádku potraviny.)
```

---

## Odkud se potraviny berou (synchronizace s Nightscoutem)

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

## Ne na hodinkách

Databáze potravin je funkce **telefonu** – na **hodinkách s Wear OS** není žádný prohlížeč potravin, dlaždice ani nabídka.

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
