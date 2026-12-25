(food)= (food-your-food-database)=
# Food database

Baza **Żywność** to Twoja osobista lista zapisanych produktów. Każdy wpis zapisuje **węglowodany** produktu (i opcjonalnie jego tłuszcz, białko, energię i kategorię). Dzięki temu produkty, które często jesz, masz w jednym miejscu i możesz zacząć bolus od zapisanego produktu z już wpisanymi węglowodanami.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Otwieranie bazy produktów

Otwórz ekran **Zarządzaj** (dolny pasek nawigacji) i wybierz **Żywność** (*„Zarządzaj wpisami w bazie produktów spożywczych”*). W **AAPS** v4 Żywność **nie jest już wtyczką** — nie trzeba nic włączać; to osobny ekran, który otwierasz z [panelu Zarządzaj](#v4changes-manage).

---

## Lista produktów

Twoje produkty są pokazane jako przewijana lista. Każdy wiersz pokazuje **nazwę** produktu, jego **porcję / jednostkę / kategorię** oraz **węglowodany**:

![Lista bazy produktów z wyszukiwaniem i przyciskiem dodawania](../images/v4/Food/food_list.png)

- **🔍 Szukaj** (na górze) — filtruje listę według **nazwy** (wielkość liter nie ma znaczenia).
- **Filtr kategorii** — elementy pozwalają zawęzić listę do jednej **kategorii**; gdy wybierzesz kategorię, pojawiają się elementy jej **podkategorii**. (Naciśnij wybrany element jeszcze raz, aby go wyczyścić.)
- **➕** (w prawym dolnym rogu) — dodaje nowy produkt (zobacz poniżej).
- Naciśnij wiersz, aby **edytować** ten produkt.

Jeśli lista (lub obecny filtr) nie ma wpisów, ekran pokazuje **Brak danych**.

---

## Dodawanie i edycja produktu

Naciśnij **➕**, aby dodać produkt, lub naciśnij istniejący wiersz, aby go edytować. Edytor otwiera się jako panel od dołu ekranu (**Dodaj produkt** / **Edytuj produkt**):

![Edytor produktu — nazwa, kategoria, porcja, węglowodany i makroskładniki](../images/v4/Food/food_editor.png)

Pola to:

- **Nazwa** — wymagana (bez niej nie można zapisać).
- **Kategoria** i **Podkategoria** — opcjonalne, służą do grupowania i filtrowania produktów.
- **Wielkość porcji** i **Jednostka** — typowa wielkość porcji; domyślna **Jednostka** to **g**.
- **Węglowodany (g)** — ilość węglowodanów w produkcie.
- **Tłuszcz (g)**, **Białko (g)**, **Energia (kJ)** — opcjonalne wartości odżywcze.

Naciśnij **Zachowaj**, aby zapisać, lub **Anuluj**, aby odrzucić zmiany. Gdy edytujesz istniejący produkt, edytor ma też przycisk **Usuń**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Użycie produktu do bolusa

Każdy wiersz produktu ma przycisk **kalkulatora**. Naciśnięcie go otwiera **Kalkulator bolusa** z już wpisanymi **węglowodanami** produktu, a **nazwa** produktu zostaje dodana jako notatka do leczenia — wystarczy potwierdzić i podać bolus bez ponownego wpisywania węglowodanów.

```{admonition} The carbs value is used as-is
:class: note
Zapisana liczba **węglowodanów** produktu jest przekazywana do kalkulatora bez zmian — **AAPS** nie mnoży jej przez porcję ani przez to, ile zjadłeś. Jeśli masz inną ilość, popraw węglowodany w kalkulatorze przed potwierdzeniem. (Nie ma wyboru produktu *wewnątrz* kalkulatora bolusa ani okna węglowodanów; zaczynasz tutaj, od wiersza produktu.)
```

---

## Skąd pochodzą produkty (synchronizacja z Nightscout)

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

## Nie na zegarku

Baza produktów to funkcja **telefonu** — na **zegarku z Wear OS** nie ma przeglądarki produktów, kafelka ani menu.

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
