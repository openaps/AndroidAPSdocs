(food)=

(food-your-food-database)=
# Baza produktów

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

{bdg-info}`AAPS 4.0.2+` **AAPS** prosi o potwierdzenie, zanim usunie produkt. Usunięcia nie można cofnąć. (**AAPS** 4.0.1 i starsze wersje usuwają produkt od razu i pokazują akcję **Cofnij zmianę**.)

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

Lista produktów jest udostępniana przez **Nightscout** w **obu kierunkach**:

- **Z Nightscout:** produkt dodany lub zmieniony w Nightscout sam trafia do **AAPS**. **Pełna synchronizacja** nie jest potrzebna.
- **Do Nightscout:** główny telefon wysyła produkty, które dodajesz, zmieniasz lub usuwasz w **AAPS**. To jedyny telefon, który zapisuje żywność w Nightscout.
- **Na sparowanym AAPSClient:** urządzenie z rolą **Opiekun** lub wyższą zmienia żywność przez główny telefon. Jeśli urządzenie opiekuna nie jest sparowane, nie może połączyć się z głównym telefonem lub ma niższą rolę, jego lista produktów jest tylko do odczytu, a ekran pokazuje przyczynę. Nadal możesz przeszukiwać listę i używać przycisku kalkulatora.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Produkt, który usuniesz w Nightscout, może pozostać na głównym telefonie. Usuń go w **AAPS**, wtedy zniknie także z Nightscout.
```

Wymaga to Nightscout **15.0.9** lub nowszego, zobacz [Żywność jest udostępniana przez Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Lista produktów jest pobierana z Nightscout tylko przez funkcję **Pełna synchronizacja**. Produkty, które dodajesz lub zmieniasz w **AAPS**, pozostają na tym telefonie. Aby mieć jedną wspólną listę na swoich telefonach, edytuj ją w edytorze żywności w Nightscout.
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
