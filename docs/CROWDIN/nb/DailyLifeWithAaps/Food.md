(food)=

(food-your-food-database)=
# Matdatabase

**Mat**-databasen er din personlige liste over lagrede matvarer. Hver oppføring lagrer **karbohydratene** til en matvare (og eventuelt fett, protein, energi og en kategori), slik at du kan holde det du spiser ofte på ett sted og starte en bolus fra en lagret matvare med karbohydratene allerede fylt inn.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Åpne matdatabasen

Åpne skjermen **Administrer** (navigasjonslinjen nederst) og velg **Mat** (*«Administrer oppføringer i matdatabasen»*). I **AAPS** v4 er Mat **ikke lenger en plugin** — det er ingenting å aktivere; det er en egen skjerm som du når fra [Administrer-arket](#v4changes-manage).

---

## Matlisten

Matvarene dine vises som en rullbar liste. Hver rad viser matvarens **navn**, **porsjon / enhet / kategori** og **karbohydrater**:

![Listen i matdatabasen, med søk og legg til-knappen](../images/v4/Food/food_list.png)

- **🔍 Søk** (øverst) — filtrer listen etter **navn** (skiller ikke mellom store og små bokstaver).
- **Kategorifilter** — med brikker kan du begrense listen til en **kategori**; når en kategori er valgt, vises brikker for **underkategori** for den. (Trykk på en valgt brikke igjen for å fjerne valget.)
- **➕** (nederst til høyre) — legg til en ny matvare (se nedenfor).
- Trykk på en rad for å **redigere** den matvaren.

Hvis listen (eller det gjeldende filteret) ikke har noen oppføringer, viser skjermen **Ingen data**.

---

## Legge til og redigere en matvare

Trykk på **➕** for å legge til, eller trykk på en eksisterende rad for å redigere. Et redigeringsvindu åpnes som et ark nederst (**Legg til mat** / **Rediger mat**):

![Redigering av matvare — navn, kategori, porsjon, karbohydrater og makronæringsstoffer](../images/v4/Food/food_editor.png)

Feltene er:

- **Navn** — obligatorisk (du kan ikke lagre uten).
- **Kategori** og **Underkategori** — valgfrie, brukes til å gruppere/filtrere matvarer.
- **Porsjon** og **Enhet** — den vanlige porsjonsstørrelsen; **Enhet** er **g** som standard.
- **Karbo (g)** — mengden karbohydrater i matvaren.
- **Fett (g)**, **Protein (g)**, **Energi (kJ)** — valgfrie næringsverdier.

Trykk på **Lagre** for å lagre, eller **Avbryt** for å forkaste. Når du redigerer en eksisterende matvare, har redigeringsvinduet også en **Slett**-knapp.

{bdg-info}`AAPS 4.0.2+` **AAPS** ber deg bekrefte før en matvare slettes. Du kan ikke angre slettingen. (**AAPS** 4.0.1 og eldre sletter matvaren med en gang og viser en **Angre**-handling.)

---

## Bruke en matvare til en bolus

Hver matrad har en **kalkulator**-knapp. Trykker du på den, åpnes **boluskalkulatoren** med matvarens **karbohydrater** allerede fylt inn og matvarens **navn** lagt til som merknad på behandlingen — så du bekrefter og gir bolusen uten å skrive inn karbohydratene på nytt.

```{admonition} The carbs value is used as-is
:class: note
Matvarens lagrede **karbohydrat**-tall sendes rett til kalkulatoren — **AAPS** ganger det ikke med porsjonen eller med hvor mye du spiste. Hvis du har en annen mengde, justerer du karbohydratene i kalkulatoren før du bekrefter. (Det finnes ingen matvelger *inne i* boluskalkulatoren eller Karbo-dialogen; du starter fra matraden her.)
```

---

## Hvor matvarene kommer fra (Nightscout-synkronisering)

{bdg-info}`AAPS 4.0.2+`

Matlisten deles gjennom **Nightscout** i **begge retninger**:

- **Fra Nightscout:** mat som legges til eller endres i Nightscout, kommer til **AAPS** av seg selv. Du trenger ikke **Full synkronisering**.
- **Til Nightscout:** hovedtelefonen laster opp maten du legger til, endrer eller sletter i **AAPS**. Den er den eneste telefonen som skriver mat til Nightscout.
- **På en sammenkoblet AAPSClient:** en klient med rollen **Omsorgsperson** eller høyere endrer mat gjennom hovedtelefonen. Hvis klienten ikke er sammenkoblet, ikke når hovedtelefonen eller har en lavere rolle, kan matlisten bare leses, og skjermen viser årsaken. Du kan fortsatt søke i listen og bruke kalkulator-knappen.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Mat som du sletter i Nightscout, kan bli liggende på hovedtelefonen. Slett den i **AAPS**, så fjernes den også fra Nightscout.
```

Dette krever Nightscout **15.0.9** eller nyere, se [Mat deles gjennom Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Matlisten kommer fra Nightscout bare med **Full synkronisering**. Mat som du legger til eller endrer i **AAPS**, blir værende på den telefonen. Hvis du vil dele én liste mellom telefonene dine, må du redigere den i mateditoren i Nightscout.
```

---

## Ikke på klokken

Matdatabasen er en **telefon**-funksjon — det finnes ingen matliste, flis eller meny på en **Wear OS-klokke**.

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
