(food)=

(food-your-food-database)=
# Baza podataka o hrani

Baza podataka **Hrana** vaš je osobni popis spremljenih namirnica. Svaki unos sprema **ugljikohidrate** namirnice (i po želji masti, proteine, energiju i kategoriju). Tako namirnice koje često jedete možete držati na jednom mjestu i pokrenuti bolus iz spremljene namirnice s već upisanim ugljikohidratima.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Otvaranje baze podataka o hrani

Otvorite zaslon **Upravljanje** (donja navigacija) i odaberite **Hrana** (*„Upravljajte unosima u bazi hrane“*). U **AAPS-u** v4 Hrana **više nije dodatak** — ništa ne treba omogućiti; to je samostalan zaslon koji otvarate s [ploče Upravljanje](#v4changes-manage).

---

## Popis hrane

Vaše namirnice prikazane su na popisu koji se može pomicati. Svaki redak prikazuje **naziv** namirnice, njezinu **porciju / jedinicu / kategoriju** i njezine **ugljikohidrate**:

![Popis baze podataka o hrani, s pretraživanjem i gumbom za dodavanje](../images/v4/Food/food_list.png)

- **🔍 Traži** (gore) — filtrira popis po **nazivu** (ne razlikuje velika i mala slova).
- **Filtar kategorija** — oznake (chipovi) omogućuju sužavanje popisa na jednu **kategoriju**; kada odaberete kategoriju, za nju se pojavljuju oznake **podkategorija**. (Ponovno dodirnite odabranu oznaku kako biste je poništili.)
- **➕** (dolje desno) — dodaje novu namirnicu (pogledajte ispod).
- Dodirnite redak kako biste **uredili** tu namirnicu.

Ako popis (ili trenutačni filtar) nema unosa, zaslon prikazuje **Nema podataka**.

---

## Dodavanje i uređivanje namirnice

Dodirnite **➕** za dodavanje ili dodirnite postojeći redak za uređivanje. Uređivač se otvara kao ploča na dnu zaslona (**Dodaj hranu** / **Uredi hranu**):

![Uređivač hrane — naziv, kategorija, porcija, ugljikohidrati i makronutrijenti](../images/v4/Food/food_editor.png)

Polja su:

- **Naziv** — obavezno (bez njega ne možete spremiti).
- **Kategorija** i **Podkategorija** — neobavezno, služe za grupiranje/filtriranje namirnica.
- **Porcija** i **Jedinica** — uobičajena veličina obroka; **Jedinica** je prema zadanim postavkama **g**.
- **Ugljikohidrati (g)** — količina ugljikohidrata u namirnici.
- **Masti (g)**, **Proteini (g)**, **Energija (kJ)** — neobavezne prehrambene vrijednosti.

Dodirnite **Spremi** za spremanje ili **Otkaži** za odbacivanje. Kod uređivanja postojeće namirnice uređivač ima i gumb **Izbriši**.

{bdg-info}`AAPS 4.0.2+` **AAPS** traži potvrdu prije nego što izbriše namirnicu. Brisanje ne možete poništiti. (**AAPS** 4.0.1 i starije verzije odmah brišu namirnicu i prikazuju radnju **Poništi**.)

---

## Korištenje namirnice za bolus

Svaki redak namirnice ima gumb **kalkulatora**. Dodir na njega otvara **bolus kalkulator** s već upisanim **ugljikohidratima** te namirnice i **nazivom** namirnice kao bilješkom tretmana — tako samo potvrdite i isporučite, bez ponovnog upisivanja ugljikohidrata.

```{admonition} The carbs value is used as-is
:class: note
Spremljeni broj **ugljikohidrata** namirnice prenosi se izravno u kalkulator — **AAPS** ga ne množi s porcijom ni s količinom koju ste pojeli. Ako imate drugu količinu, prilagodite ugljikohidrate u kalkulatoru prije potvrde. (*Unutar* bolus kalkulatora ili dijaloga za ugljikohidrate nema izbora hrane; počinjete ovdje, od retka namirnice.)
```

---

## Odakle dolaze namirnice (sinkronizacija s Nightscoutom)

{bdg-info}`AAPS 4.0.2+`

Popis hrane dijeli se putem **Nightscouta** u **oba smjera**:

- **Iz Nightscouta:** hrana koja je dodana ili promijenjena u Nightscoutu sama dolazi u **AAPS**. **Potpuna sinkronizacija** nije potrebna.
- **U Nightscout:** glavni telefon prenosi hranu koju dodate, promijenite ili izbrišete u **AAPS-u**. To je jedini telefon koji zapisuje hranu u Nightscout.
- **Na uparenom AAPSClientu:** klijent s ulogom **Njegovatelj** ili višom mijenja hranu putem glavnog telefona. Ako klijent nije uparen, ne može doći do glavnog telefona ili ima nižu ulogu, njegov je popis hrane samo za čitanje, a zaslon prikazuje razlog. I dalje možete pretraživati popis i koristiti gumb kalkulatora.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Hrana koju izbrišete u Nightscoutu može ostati na glavnom telefonu. Izbrišite je u **AAPS-u**, pa će se ukloniti i iz Nightscouta.
```

Za to je potreban Nightscout **15.0.9** ili noviji, pogledajte [Hrana se dijeli putem Nightscouta](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Popis hrane dolazi iz Nightscouta samo uz **potpunu sinkronizaciju**. Hrana koju dodate ili promijenite u **AAPS-u** ostaje na tom telefonu. Ako želite dijeliti jedan popis između svojih telefona, uređujte ga u Nightscoutovu uređivaču hrane.
```

---

## Nije dostupno na satu

Baza podataka o hrani je značajka **telefona** — na **Wear OS satu** nema preglednika hrane, pločice ni izbornika.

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
