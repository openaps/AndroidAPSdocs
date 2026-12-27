(v4-changes)=
# Co zmieniło się w AAPS v4

Ta strona zbiera ważne **zmiany w działaniu** między **AAPS** v3 i v4 – rzeczy, które działają inaczej, zostały przeniesione lub usunięte – aby obecni użytkownicy wiedzieli, czego się spodziewać po aktualizacji. Zobacz też [Informacje o wersji](ReleaseNotes.md) i [instrukcję aktualizacji](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 został usunięty

**AAPS** v3 miał **dwie** wtyczki do synchronizacji z Nightscout:

- **NSClient** – stary klient (stare API Nightscout REST / socket.io, nazywane też *„v1”*) oraz
- **NSClientV3** – klient dla nowszego **API v3** Nightscout.

W **AAPS** v4 stara wtyczka **NSClient (v1)** została **usunięta**. Do synchronizacji z Nightscout zostaje tylko **NSClientV3**.

```{admonition} What you need to do
:class: important
Jeśli dane były nadal synchronizowane przez starą wtyczkę **NSClient (v1)** (u Ciebie lub u obserwującego w **AAPSClient**), przełącz się na **NSClientV3** przed aktualizacją lub po niej:

- Otwórz **[Konfiguracja](../SettingUpAaps/ConfigBuilder.md) → Komunikacja → NSClientV3**.
- Wpisz **Adres URL strony Nightscout** i **token dostępu** (NSClientV3 używa tokena dostępu, *nie* starego API secret – zobacz [tworzenie tokena](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Twoja strona Nightscout musi obsługiwać **API v3** (Nightscout 15 lub nowszy). Od **AAPS** 4.0.2 musi to być Nightscout **15.0.9** lub nowszy, zobacz [Żywność jest udostępniana przez Nightscout](#v4changes-food-sync).
- Websockety są **obowiązkowe** do zdalnego sterowania z **AAPSClient**, na obu telefonach. Od **AAPS** 4.0.2 nie ma dla nich ustawienia, zobacz [Główny telefon tylko wysyła dane do Nightscout](#v4changes-nightscout-upload-only).
- Dane, które **NSClient (v1)** zapisał w Nightscout, nie są pobierane przez funkcję **Pełna synchronizacja**, zobacz [Główny telefon tylko wysyła dane do Nightscout](#v4changes-nightscout-upload-only).
```

Zmienia to tylko sposób, w jaki aplikacja komunikuje się z Nightscout. Twoje dane w Nightscout się nie zmieniają.

---

## Dolny pasek nawigacji: Leczenie, Sceny i Zarządzaj

W **AAPS** v3 poruszałeś się po aplikacji za pomocą rzędu **zakładek** (Przegląd, Akcje, Leczenie, …), a kilka funkcji było **wtyczkami**, które włączałeś w Konfiguracji (**Akcje**, **Automatyzacja**, **Żywność**, …).

W **AAPS** v4 nie ma już zakładek. Nie ma też pola wyboru z okiem w Konfiguracji, które pokazywało wtyczkę jako zakładkę. Ekranem głównym jest **Przegląd** (Overview), a **dolny pasek nawigacji** daje Ci trzy panele. **Akcje, Automatyzacja i Żywność nie są już wtyczkami** – w [Konfiguracji](../SettingUpAaps/ConfigBuilder.md) (nowa nazwa Config Builder) nie trzeba niczego włączać. Ich funkcje są teraz w tych panelach.

(v4changes-treatments)=
### Leczenie – wprowadzanie i podawanie

Panel **Leczenie** służy do zapisywania lub podawania leczenia: **Kalkulator bolusa**, **Insulina** (ręczny bolus), **Węglowodany**, **Bolus i węglowodany** (insulina i węglowodany razem), **Kalibracja**, **CGM** (otwiera Twoją aplikację CGM, jeśli jest skonfigurowana) oraz Twoje **[Szybkie kalkulatory](../DailyLifeWithAaps/QuickWizards.md)**.

![Panel Leczenie na dole ekranu](../images/v4/BehavioralChanges/treatments_sheet.png)

Na **zegarku z Wear OS** te same rodzaje leczenia wprowadzasz z **menu AAPS** na zegarku (Kalkulator bolusa / Kalkulator, eCarbs, Terapia, …):

![Akcje leczenia w menu AAPS na zegarku](../images/v4/BehavioralChanges/treatments_watch.png)

### Sceny

Twoje ustawienia dla różnych sytuacji – zobacz [Sceny (ustawienia dla sytuacji)](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Zarządzaj – zarządzanie i aktywacja

Panel **Zarządzaj** służy do zarządzania i aktywacji wszystkiego innego: **[Profil](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Ustawienia insuliny** (Twoje konfiguracje insuliny), **[Cel tymczasowy](../DailyLifeWithAaps/TempTargets.md)**, ustawienia **[Szybki kalkulator](../DailyLifeWithAaps/QuickWizards.md)**, **[Sceny](../DailyLifeWithAaps/Scenes.md)**, **Automatyzacja**, **Żywność**, **Zmiana miejsca**, **Pompa**, **[Autoryzowani opiekunowie](../RemoteFeatures/ClientMasterControl.md)** – oraz akcje pompy, które wcześniej były na zakładce *Akcje* (**Bolus Przedłużony**, **Anuluj bazę tymczasową**, **Napełnij/Wypełnij**, **Założenie sensora**, **Zmiana baterii pompy**).

![Panel Zarządzaj na dole ekranu](../images/v4/BehavioralChanges/manage_sheet.png)

Wszystkie Twoje reguły automatyzacji i wpisy żywności zostają zachowane. Zmienił się tylko sposób, w jaki do nich docierasz.

(screens-action-tab)=
#### Gdzie jest zakładka Akcje?

**AAPS** 3.x miał zakładkę „Akcje”. W **AAPS** 4 jej funkcje są w innych miejscach:

* **Zmiana profilu** i **Procent profilu**: dotknij [nazwy profilu](#aaps-screens-profile--target) na ekranie głównym albo wybierz **Zarządzaj → Profil**. Zobacz [Zmiana procentu profilu](#ProfileSwitch-change-percentage).
* **Cel tymczasowy**: naciśnij [cel](#aaps-screens-profile--target) na ekranie głównym albo wybierz **Zarządzaj → Cel tymczasowy**.
* **Napełnij/Wypełnij**, **Założenie sensora**, **Sprawdź BG** i inne wpisy portalu opieki: w rozwiniętym [panelu stanu](#aaps-screens-careportal), w **Zarządzaj** lub jako przyciski [QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md).
* **Przegląd historii**, **Statystyki** (TDD): w **menu** (☰).

```{admonition} Profile switch and profile percentage
:class: note
W **AAPS** v3 długie naciśnięcie nazwy profilu otwierało okno zmiany profilu (procent, czas trwania, cel tymczasowy Ćwiczenia). W **AAPS** v4 **dotknij** nazwy profilu (lub wybierz **Zarządzaj → Profil**), a potem dotknij okrągłego przycisku **▶** w prawym dolnym rogu, aby otworzyć te same ustawienia. Zobacz [Zmiana procentu profilu](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## Ochrona ustawień blokuje teraz także ekrany zarządzania

W **AAPS** v3 [Ochrona ustawień](#Preferences-settings-protection) pytała o hasło tylko przy otwieraniu ustawień. Bez hasła mogłeś nadal dodawać lub edytować profile na zakładce **Profil lokalny**.

W **AAPS** v4 Ochrona ustawień obejmuje też edycję na ekranach zarządzania: **Profil**, **Ustawienia insuliny**, **Cel tymczasowy** i **Szybki kalkulator**. Jeśli Twoje ustawienia są zablokowane, te ekrany otwierają się **tylko do odczytu**:

- Możesz przeglądać wpisy i używać ich (lub nacisnąć **▶ Aktywuj**).
- Przyciski **Dodaj / Edytuj / Sklonuj / Usuń** są **ukryte**. Tylko **✏️ ołówek** na górnym pasku pokazuje, że możesz odblokować edycję.

![Ekran Profil tylko do odczytu – na dole tylko Aktywuj, ołówek na górnym pasku](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
Aby dodać, edytować, sklonować lub usunąć wpis, dotknij **✏️ ołówka** na górnym pasku i wpisz hasło do ustawień (lub użyj biometrii). Pojawią się przyciski.

Jeśli nie potrzebujesz chronić ustawień, możesz wyłączyć Ochronę ustawień w **Ustawienia → Ochrona aplikacji**.
```

---

(v4changes-active-insulin)=
## Używanej insuliny nie można edytować

W **AAPS** v3 mogłeś w każdej chwili zmienić DIA używanej insuliny.

W **AAPS** v4 insulina oznaczona jako **AKTYWNY** w **Zarządzaj → Ustawienia insuliny** jest wyszarzona: nie możesz jej edytować ani usunąć.

Po aktualizacji **AAPS** zachowuje insulinę i DIA, które zapisały już Twoje zmiany profilu z v3. Jeśli znajdzie starsze wpisy ze znaną insuliną, ale bez DIA, użyje dla nich domyślnego DIA i raz pokaże komunikat, na przykład *Starsze wpisy nie miały czasu aktywności insuliny (DIA), więc dla Lyumjev zastosowano 9,0 godziny. Sprawdź ustawienia insuliny - wpisy, które zostały już zmigrowane, nie są później aktualizowane.* Gdy zobaczysz ten komunikat, sprawdź swoje ustawienia insuliny.

Gdy [importujesz ustawienia](#ExportImportSettings-import-from-aaps-3) wyeksportowane z **AAPS** 3.x, insulina z tej kopii zapasowej nie jest importowana. Po imporcie sprawdź insulinę oznaczoną jako **AKTYWNY** w **Zarządzaj → Ustawienia insuliny**.

```{admonition} What you need to do
:class: important
Aby zmienić DIA lub szczyt, dodaj nową insulinę przyciskiem **+**, dostosuj ją, zapisz i **▶ Aktywuj**. Zobacz [Zmiana używanej insuliny](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## Zdalne sterowanie z AAPSClient wymaga sparowania

W **AAPS** v3 **AAPSClient** sterował **AAPS** przez zapisywanie wpisów portalu opieki w Nightscout i nie mógł podać bolusa.

W **AAPS** v4 urządzenie opiekuna i główny telefon są raz **parowane**, a każde polecenie jest podpisane. Główny telefon sprawdza i potwierdza każde polecenie, a urządzenie opiekuna może teraz także podać bolus.

- Każde urządzenie opiekuna ma **[rolę](#client-master-control-roles)**, która ogranicza, co może robić.
- Wpisy leczenia i zmiany wpisane bezpośrednio w Nightscout (strona internetowa, inne aplikacje) nie są już stosowane, zobacz [Główny telefon tylko wysyła dane do Nightscout](#v4changes-nightscout-upload-only).
- Każde urządzenie opiekuna dostaje **[własny token Nightscout](#client-master-control-own-token)** tylko z potrzebnymi uprawnieniami.

```{admonition} What you need to do
:class: important
Na głównym telefonie włącz **Zezwalaj na sterowanie z urządzenia opiekuna** (domyślnie jest wyłączone). Sparuj każdy **AAPSClient** z głównym telefonem: zobacz [Sterowanie Master ↔ Client](#client-master-control). Jeśli główny telefon ma token administratora, pokazuje kod QR, który jednym skanem konfiguruje i paruje urządzenie opiekuna. Jeśli wcześniej wpisywałeś leczenie na stronie Nightscout, wpisuj je teraz na sparowanym urządzeniu opiekuna.
```

---

(v4changes-nightscout-upload-only)=
## Główny telefon tylko wysyła dane do Nightscout

{bdg-info}`AAPS 4.0.2+`

Do **AAPS** 4.0.1 można było wybrać w ustawieniach NSClient, co **AAPS** wysyła do Nightscout i co z niego pobiera. Gdy sterowanie z urządzenia opiekuna było włączone, główny telefon działał w *trybie silniejszych zabezpieczeń* i nie przyjmował żadnych zmian z Nightscout.

Od **AAPS** 4.0.2 główny telefon działa tylko w ten sposób:

- Główny telefon **wysyła** do Nightscout wszystkie swoje dane, także BG. Ustawienia „**Przesyłaj dane do NS**”, „**Przekaż glikemię do NS**” (w źródle BG), wszystkie ustawienia „**Odbieraj ... z NS**” oraz „**Użyj websockets**” zostały usunięte.
- Pobiera z Nightscout tylko BG (gdy jego źródłem BG jest **NSClient BG**), listę żywności oraz dane z **Pełnej synchronizacji**. Wpisy leczenia, cele tymczasowe, zmiany profilu, zmiany trybu pracy i usunięcia wykonane na stronie Nightscout lub w innych aplikacjach nie są stosowane.
- **Zezwalaj na sterowanie z urządzenia opiekuna** jest domyślnie **wyłączone**, także w trybie uproszczonym. Znajduje się w **Zarządzaj → Autoryzowani opiekunowie** oraz w ustawieniach NSClient w sekcji **Zdalne sterowanie**. Na głównym telefonie, który ma już sparowane urządzenia opiekuna, pozostaje ono włączone.
- Główny telefon utrzymuje otwarty websocket tylko wtedy, gdy włączone jest **Zezwalaj na sterowanie z urządzenia opiekuna** albo Nightscout jest jego źródłem BG. W przeciwnym razie sprawdza Nightscout co 5 minut, a alarmy i ogłoszenia Nightscout nie są pokazywane.
- **Pełna synchronizacja** pobiera tylko dane, które zapisało w Nightscout urządzenie pacjenta (master) z **AAPS**. Dane z innych aplikacji oraz dane zapisane przez stare API v1 Nightscout (na przykład przez **NSClient (v1)** lub edytor profilu Nightscout) nie są pobierane. Aby jednorazowo pobrać wszystko, umieść pusty plik o nazwie `full_sync_all` w `AAPS/extra`, zanim uruchomisz **Pełna synchronizacja**. Zobacz [Co urządzenie pacjenta pobiera z Nightscout](#client-master-control-hardened-mode).
- **AAPSClient** pobiera z Nightscout wszystko, tak jak dotąd.

Po aktualizacji **AAPS** i **AAPSClient** pokazują jeden raz powiadomienie, które wyjaśnia tę zmianę. Nowa instalacja go nie pokazuje.

```{admonition} What you need to do
:class: important
Jeśli wcześniej wprowadzałeś wpisy leczenia, cele tymczasowe lub zmiany profilu na stronie Nightscout albo w innych aplikacjach, używaj zamiast tego sparowanego **AAPSClient**: włącz **Zezwalaj na sterowanie z urządzenia opiekuna** na głównym telefonie i sparuj urządzenie opiekuna, zobacz [Sterowanie Master ↔ Client](#client-master-control).
```

---

(v4changes-food-sync)=
## Żywność jest udostępniana przez Nightscout

{bdg-info}`AAPS 4.0.2+`

Do wersji **AAPS** 4.0.1 lista produktów była pobierana z Nightscout tylko przez funkcję **Pełna synchronizacja**, a zmiana produktu w **AAPS** nie trafiała do Nightscout.

Od **AAPS** 4.0.2:

- Produkt dodany lub zmieniony w Nightscout trafia do **AAPS** bez użycia funkcji **Pełna synchronizacja**.
- Główny telefon wysyła swoje zmiany żywności do Nightscout. To jedyny telefon, który zapisuje żywność w Nightscout.
- Sparowany **AAPSClient** z rolą **Opiekun** lub wyższą zmienia żywność przez główny telefon, tak samo jak inne wpisy. Gdy urządzenie opiekuna nie jest sparowane, nie może połączyć się z głównym telefonem lub ma niższą rolę, jego lista produktów jest tylko do odczytu.
- Produkt usunięty w Nightscout (a nie w **AAPS**) może pozostać na głównym telefonie. Usuwaj produkty w **AAPS**.
- **AAPS** wymaga Nightscout **15.0.9** lub nowszego. Przy starszym Nightscout zmiana z **AAPS** może się nie udać dla produktu utworzonego w edytorze żywności Nightscout, a edytor żywności nadal pokazuje produkty, które **AAPS** usunął. **AAPS** pokazuje wtedy powiadomienie *„Nightscout … nie jest obsługiwany”*. Synchronizacja działa dalej.

```{admonition} What you need to do
:class: important
Zaktualizuj swoją stronę Nightscout do wersji 15.0.9 lub nowszej, zanim zaktualizujesz **AAPS**, zobacz [aktualizacja twojej strony](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Zduplikowane dane BG przełączają teraz pętlę w tryb zawieszenia przy niskiej glikemii

Gdy **AAPS** otrzyma ten sam odczyt BG dwa razy (czerwony znak ostrzeżenia na skrócie źródła BG na dolnym pasku), nie może wiarygodnie obliczyć trendu, więc przestaje podawać insulinę korekcyjną.

W **AAPS** v3 działo się to po cichu w tle: pętla nadal była pokazywana jako **Zamknięta pętla**, chociaż nie mogła już korygować.

W **AAPS** v4 ta zmiana jest widoczna. Zamknięta pętla przełącza się w tryb **Zawieszenie przy niskiej glikemii**, a okno pętli podaje powód: *„Tryb LGS z powodu zduplikowanych wartości w źródle glikemii”*. **AAPS** nadal może zmniejszyć lub wstrzymać bazę, aby chronić Cię przed niedocukrzeniem.

```{admonition} What you need to do
:class: important
Znajdź i usuń zduplikowane odczyty – zobacz [Znak ostrzeżenia BG](#aaps-screens-bg-warning-sign).

Gdy znikną, **AAPS** zostaje w trybie **Zawieszenie przy niskiej glikemii**. Pętla nie wraca sama do trybu **Zamknięta pętla**: dotknij koła BG na ekranie głównym i ponownie wybierz **Zamknięta pętla**.
```

---

(v4changes-tidepool)=
## Tidepool: dane są teraz pokazywane pod nazwą urządzenia AAPS

W **AAPS** v3 dane wysłane do [Tidepool](../SettingUpAaps/Tidepool.md) były pokazywane w Tidepool pod inną nazwą urządzenia.

W **AAPS** v4 dane są pokazywane pod nazwą urządzenia **AAPS**. Po aktualizacji **AAPS** zaczyna w Tidepool nowy zestaw danych. Twoje starsze dane zostają w Tidepool pod starą nazwą urządzenia.

```{admonition} What you need to do
:class: important
Zwykle nic: nowe dane po prostu pojawiają się pod **AAPS**.

**Nie** uruchamiaj „**Pełna synchronizacja**”, gdy stare dane są nadal w Tidepool: te same dane byłyby wtedy dwa razy. Jeśli chcesz mieć wszystkie dane pod nową nazwą, najpierw użyj przycisku „**Wyczyść wszystkie dane**” na [ekranie Tidepool](#tidepool-menu) (usuwa on też stare dane wysłane przez **AAPS**), a potem uruchom „**Pełna synchronizacja**”. Tylko dane, które są nadal zapisane w **AAPS** na Twoim telefonie, można wysłać ponownie.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
