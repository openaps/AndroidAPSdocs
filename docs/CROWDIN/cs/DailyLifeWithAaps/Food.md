(food)=

(food-your-food-database)=
# Databáze potravin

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

{bdg-info}`AAPS 4.0.2+` **AAPS** před smazáním potraviny požádá o potvrzení. Smazání nelze vrátit zpět. (**AAPS** 4.0.1 a starší smaže potravinu hned a zobrazí akci **Vrátit zpět**.)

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

Seznam potravin se sdílí přes **Nightscout**, a to **oběma směry**:

- **Z Nightscoutu:** potravina přidaná nebo změněná v Nightscoutu se do **AAPS** dostane sama. **Plná synchronizace** není potřeba.
- **Do Nightscoutu:** hlavní telefon nahrává potraviny, které v **AAPS** přidáte, změníte nebo smažete. Je to jediný telefon, který zapisuje potraviny do Nightscoutu.
- **Na spárovaném AAPSClient:** klient s rolí **Pečovatel** nebo vyšší mění potraviny přes hlavní telefon. Když klient není spárovaný, nemůže se spojit s hlavním telefonem nebo má nižší roli, je jeho seznam potravin jen pro čtení a obrazovka ukáže důvod. V seznamu můžete dál hledat a používat tlačítko kalkulačky.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Potravina, kterou smažete v Nightscoutu, může v hlavním telefonu zůstat. Smažte ji v **AAPS**, tím se odstraní i z Nightscoutu.
```

K tomu je potřeba Nightscout **15.0.9** nebo novější, viz [Potraviny se sdílejí přes Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Seznam potravin se načte z Nightscoutu jen při **plné synchronizaci**. Potraviny, které přidáte nebo změníte v **AAPS**, zůstanou jen v tomto telefonu. Pokud chcete mít ve všech telefonech stejný seznam, upravujte ho v editoru potravin v Nightscoutu.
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
