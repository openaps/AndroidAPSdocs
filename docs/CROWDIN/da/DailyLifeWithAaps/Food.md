(food)=

(food-your-food-database)=
# Maddatabase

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

{bdg-info}`AAPS 4.0.2+` **AAPS** beder dig bekræfte, før en madvare bliver slettet. Du kan ikke fortryde det. (**AAPS** 4.0.1 og ældre sletter madvaren med det samme og viser handlingen **Fortryd**.)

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

Madlisten deles via **Nightscout** i **begge retninger**:

- **Fra Nightscout:** en madvare, der bliver tilføjet eller ændret i Nightscout, kommer automatisk til **AAPS**. Du behøver ikke en **Fuld synkronisering**.
- **Til Nightscout:** den primære telefon uploader de madvarer, du tilføjer, ændrer eller sletter i **AAPS**. Det er den eneste telefon, der skriver mad til Nightscout.
- **På en parret AAPSClient:** en klient med rollen **Omsorgsperson** eller højere ændrer mad via den primære telefon. Hvis klienten ikke er parret, ikke kan nå den primære telefon eller har en lavere rolle, er dens madliste skrivebeskyttet, og skærmen viser årsagen. Du kan stadig søge i listen og bruge knappen til beregneren.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
En madvare, som du sletter i Nightscout, kan blive på den primære telefon. Slet den i **AAPS**, så bliver den også fjernet fra Nightscout.
```

Det kræver Nightscout **15.0.9** eller nyere, se [Mad deles via Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Madlisten kommer kun fra Nightscout med en **Fuld synkronisering**. Madvarer, som du tilføjer eller ændrer i **AAPS**, bliver på den telefon. Hvis du vil dele én liste mellem dine telefoner, skal du redigere den i Nightscouts madeditor.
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
