(food)= (food-your-food-database)=
# Food database

Duomenų bazė **Maistas** yra jūsų asmeninis išsaugotų maisto produktų sąrašas. Kiekviename įraše saugomas maisto produkto **angliavandenių** kiekis (ir, jei norite, riebalai, baltymai, energija ir kategorija), todėl dažnai valgomus produktus galite laikyti vienoje vietoje ir pradėti bolusą iš išsaugoto produkto, kurio angliavandeniai jau įrašyti.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Maisto duomenų bazės atvėrimas

Atverkite ekraną **Valdymas** (apatinė navigacijos juosta) ir pasirinkite **Maistas** (*„Tvarkyti maisto duomenų bazės įrašus“*). **AAPS** v4 versijoje Maistas **nebėra įskiepis** – nieko nereikia įjungti; tai atskiras ekranas, kurį atveriate iš [lango Valdymas](#v4changes-manage).

---

## Maisto sąrašas

Jūsų maisto produktai rodomi slenkamame sąraše. Kiekvienoje eilutėje rodomas produkto **pavadinimas**, jo **porcija / vienetas / kategorija** ir **angliavandeniai**:

![Maisto duomenų bazės sąrašas su paieška ir pridėjimo mygtuku](../images/v4/Food/food_list.png)

- **🔍 Ieškoti** (viršuje) – filtruoja sąrašą pagal **pavadinimą** (didžiosios ir mažosios raidės nesvarbu).
- **Kategorijos filtras** – žymomis (chips) galite susiaurinti sąrašą iki vienos **kategorijos**; pasirinkus kategoriją, atsiranda jos **subkategorijų** žymos. (Norėdami panaikinti pasirinkimą, dar kartą paspauskite pasirinktą žymą.)
- **➕** (apačioje dešinėje) – pridėti naują maisto produktą (žr. toliau).
- Paspauskite eilutę, jei norite **redaguoti** tą produktą.

Jei sąraše (arba pagal dabartinį filtrą) įrašų nėra, ekrane rodoma **Nėra duomenų**.

---

## Maisto produkto pridėjimas ir redagavimas

Paspauskite **➕**, jei norite pridėti, arba paspauskite esamą eilutę, jei norite ją redaguoti. Redagavimo langas atsidaro ekrano apačioje (**Pridėti maistą** / **Redaguoti maistą**):

![Maisto redagavimo langas – pavadinimas, kategorija, porcija, angliavandeniai ir kitos maistinės medžiagos](../images/v4/Food/food_editor.png)

Laukai:

- **Pavadinimas** – privalomas (be jo išsaugoti negalima).
- **Kategorija** ir **Subkategorija** – neprivalomi, naudojami produktams grupuoti / filtruoti.
- **Porcija** ir **Vienetas** – įprastas porcijos dydis; numatytasis **Vienetas** yra **g**.
- **Angliavandeniai (g)** – produkto angliavandenių kiekis.
- **Riebalai (g)**, **Baltymai (g)**, **Energija (kJ)** – neprivalomos maistinės vertės.

Spauskite **Išsaugoti**, jei norite įrašyti, arba **Atšaukti**, jei norite atmesti pakeitimus. Redaguojant esamą produktą, lange taip pat yra mygtukas **Ištrinti**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Maisto produkto naudojimas bolusui

Kiekvienoje maisto eilutėje yra **skaičiuotuvo** mygtukas. Jį paspaudus, atsidaro **Boluso patarėjas**, kuriame jau įrašyti to produkto **angliavandeniai**, o produkto **pavadinimas** pridėtas kaip terapijos pastaba – taigi tereikia patvirtinti ir suleisti, angliavandenių iš naujo įvesti nereikia.

```{admonition} The carbs value is used as-is
:class: note
Išsaugotas produkto **angliavandenių** skaičius perduodamas tiesiai į patarėją – **AAPS** jo nedaugina iš porcijos ar iš to, kiek suvalgėte. Jei suvalgėte kitą kiekį, prieš patvirtindami pakoreguokite angliavandenius patarėjuje. (*Pačiame* Boluso patarėjuje ar angliavandenių lange maisto pasirinkimo nėra; pradėti reikia nuo maisto eilutės čia.)
```

---

## Iš kur atsiranda maisto produktai (Nightscout sinchronizavimas)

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

## Laikrodyje nėra

Maisto duomenų bazė yra **telefono** funkcija – **Wear OS laikrodyje** nėra nei maisto naršyklės, nei plytelės, nei meniu.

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
