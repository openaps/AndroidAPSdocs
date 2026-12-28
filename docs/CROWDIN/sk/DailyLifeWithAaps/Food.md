(food)=

(food-your-food-database)=
# Databáza jedál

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

{bdg-info}`AAPS 4.0.2+` **AAPS** pred vymazaním jedla požiada o potvrdenie. Vymazanie sa nedá vrátiť späť. (**AAPS** 4.0.1 a starší vymaže jedlo hneď a zobrazí akciu **Krok späť**.)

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

Zoznam jedál sa zdieľa cez **Nightscout**, a to **oboma smermi**:

- **Z Nightscoutu:** jedlo pridané alebo zmenené v Nightscoute sa do **AAPS** dostane samo. **Úplná synchronizácia** nie je potrebná.
- **Do Nightscoutu:** hlavný telefón nahráva jedlá, ktoré v **AAPS** pridáte, zmeníte alebo vymažete. Je to jediný telefón, ktorý zapisuje jedlá do Nightscoutu.
- **Na spárovanom AAPSClient:** klient s rolou **Opatrovateľ** alebo vyššou mení jedlá cez hlavný telefón. Ak klient nie je spárovaný, nemôže sa spojiť s hlavným telefónom alebo má nižšiu rolu, jeho zoznam jedál je iba na čítanie a obrazovka ukáže dôvod. V zozname môžete naďalej hľadať a používať tlačidlo kalkulačky.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Jedlo, ktoré vymažete v Nightscoute, môže v hlavnom telefóne zostať. Vymažte ho v **AAPS**, tým sa odstráni aj z Nightscoutu.
```

Na to je potrebný Nightscout **15.0.9** alebo novší, pozrite [Jedlá sa zdieľajú cez Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Zoznam jedál sa načíta z Nightscoutu iba pri **úplnej synchronizácii**. Jedlá, ktoré pridáte alebo zmeníte v **AAPS**, zostanú iba v tomto telefóne. Ak chcete mať vo všetkých telefónoch rovnaký zoznam, upravujte ho v editore jedál v Nightscoute.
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
