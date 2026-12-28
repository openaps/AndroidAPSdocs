(food)=

(food-your-food-database)=
# Maisto duomenų bazė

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

{bdg-info}`AAPS 4.0.2+` Prieš ištrindama maisto produktą, **AAPS** prašo patvirtinti. Ištrynimo atšaukti negalima. (**AAPS** 4.0.1 ir senesnės versijos produktą ištrina iš karto ir rodo veiksmą **Anuliuoti**.)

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

Maisto sąrašas bendrinamas per **Nightscout** **abiem kryptimis**:

- **Iš Nightscout:** maisto produktas, pridėtas arba pakeistas Nightscout, į **AAPS** patenka savaime. **Pilnos sinchronizacijos** nereikia.
- **Į Nightscout:** pagrindinis telefonas įkelia maisto produktus, kuriuos pridedate, pakeičiate arba ištrinate **AAPS**. Tai vienintelis telefonas, kuris įrašo maistą į Nightscout.
- **Susietame AAPSClient:** klientas, kurio vaidmuo **Prižiūrintis asmuo** arba aukštesnis, keičia maistą per pagrindinį telefoną. Jei klientas nesusietas, negali pasiekti pagrindinio telefono arba jo vaidmuo žemesnis, jo maisto sąrašas skirtas tik peržiūrai, o ekrane rodoma priežastis. Vis tiek galite ieškoti sąraše ir naudoti skaičiuotuvo mygtuką.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Maisto produktas, kurį ištrinate Nightscout, gali likti pagrindiniame telefone. Ištrinkite jį **AAPS**, tada jis pašalinamas ir iš Nightscout.
```

Tam reikia Nightscout **15.0.9** arba naujesnės versijos, žr. [Maistas bendrinamas per Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Maisto sąrašas iš Nightscout gaunamas tik per **pilną sinchronizaciją**. Maisto produktai, kuriuos pridedate arba pakeičiate **AAPS**, lieka tame telefone. Jei norite bendrinti vieną sąrašą tarp savo telefonų, redaguokite jį Nightscout maisto redaktoriuje.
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
