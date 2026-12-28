# Konfiguracja AAPS na zegarku z Wear OS

Poniższe instrukcje dotyczą apk **AAPS Wear**, który musisz zbudować. Jeśli jeszcze go nie zbudowałeś, zobacz instrukcję [tutaj](../WearOS/BuildingAapsWearOS.md). Podczas budowania użyj tego samego pliku magazynu kluczy (keystore), którego użyłeś dla apk **AAPS** na telefon.

Część tych informacji przyda się też dla apk **AAPSClient** i **PumpControl** **Wear**. Każda aplikacja **Wear** komunikuje się z pasującą do niej aplikacją na telefonie. Na przykład: aplikacji **AAPSClient Wear** możesz użyć do wyświetlania danych z **AAPSClient**, a nie z **AAPS**. Gdy obok siebie zainstalowanych jest kilka wersji klienta (**AAPSClient**, **AAPSClient2**, **AAPSClient3**), kafelki każdej z nich mają mały nagłówek w kolorze tej wersji, dzięki czemu odróżnisz je podczas przesuwania.

## Wersje Wear OS i zgodność

(wearos-watchface-changes)=

### Zmiany tarcz zegarka w Wear OS (wpływ na tarcze AAPS)

```{admonition} Why newer Wear OS watches break AAPS watchfaces
:class: warning

W czerwcu 2025 Google [ogłosił zmiany](https://android-developers.googleblog.com/2025/06/upcoming-changes-to-wear-os-watch-faces.html), które wycofują stary silnik tarcz zegarka (silnik AndroidX / Wearable Support Library, czyli „WSL”) na rzecz nowszego, deklaratywnego **Watch Face Format**. Własne tarcze **AAPS** są zbudowane na starym silniku, więc im nowsza wersja Wear OS, tym większa szansa, że tarcza AAPS będzie działać źle albo przestanie działać.

Dotyczy to tylko **tarcz zegarka** – **komplikacje**, kafelki i funkcje zdalnego sterowania AAPS nie są objęte zmianą. Dlatego też **aktualizacja oprogramowania/systemu na zegarku z Wear OS może zepsuć tarcze AAPS**, a zegarka nie da się potem cofnąć do starszej wersji Wear OS. Jeśli Twoja tarcza AAPS teraz działa, **wyłącz automatyczne aktualizacje zegarka**.
```

Tabela poniżej pokazuje, jak zmiana Google wpływa na tarcze AAPS (stary silnik) w poszczególnych wersjach Wear OS:

| Wersja Wear OS          | Bazowy Android | Poziom API | Wpływ na tarcze AAPS (stary silnik)                                                                                                                                                                                 |
| ----------------------- | -------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wear OS 6               | Android 16     | 36         | **Starsze tarcze nie są już dostępne** — AAPS instaluje zamiast nich [tarczę w formacie Watch Face Format](#wearos-aaps-v4-watchface): twoją własną tarczę, tarczę z komplikacjami AAPS V4 albo tarczę z przeglądem |
| Wear OS 5               | Android 14     | 34         | **Poważny** – tryb aktywny (interaktywny) często nie działa, komplikacje się zawieszają, animacje się zatrzymują                                                                                                    |
| Wear OS 4               | Android 13     | 33         | **Umiarkowany** – ograniczanie działania, pominięte aktualizacje, częściowe awarie                                                                                                                                  |
| Wear OS 3.0 / 3.2 / 3.5 | Android 11     | 30         | **Niski** – stary silnik jest nadal obsługiwany                                                                                                                                                                     |

Jeśli Twój zegarek ma wersję, na której tarcze AAPS działają niepewnie, możesz zamiast tego pokazywać dane AAPS przez **komplikacje** na zgodnej tarczy albo użyć [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) z komplikacją, zasilanego przez wtyczkę [Zewnętrzne aplikacje towarzyszące](#external-companion-apps) w **AAPS**. Na **Wear OS 6 i nowszych** AAPS instaluje zastępczą tarczę zbudowaną w nowym formacie – zobacz poniżej.

(wearos-aaps-v4-watchface)=

### Wear OS 6 i nowsze – tarcza instalowana przez AAPS

Zegarki z **Wear OS 6 lub nowszym** nie mogą używać klasycznych tarcz AAPS jako tarcz zegarka. Dla tych zegarków aplikacja AAPS na zegarek ma trzy tarcze zbudowane w nowym formacie Google **Watch Face Format**. Wear OS pozwala aplikacji zainstalować tylko **jedną** tarczę, więc wybierasz, która jest na zegarku:

- **Własna tarcza** (domyślnie): pokazuje własną tarczę załadowaną z telefonu przyciskiem **Załaduj Tarczę** (zobacz [Zmiana na tarczę AAPS](#WearOS_changing-to-AAPS-watchface)). Zegarek rysuje Twój projekt jako obrazek, więc każda istniejąca własna tarcza działa. Miejsca na komplikacje, które może mieć własna tarcza, **nie są dostępne** na tym obrazku, bo Wear OS przekazuje dane komplikacji tylko do prawdziwej tarczy zegarka. Przytrzymaj tarczę, aby dojść do jej jedynego ustawienia: czy wyświetlacz zawsze włączony (always-on) pokazuje zwykły zegar, czy Twój przyciemniony projekt.
- **Tarcza z komplikacjami** (tarcza **AAPS V4**): jej **siedem miejsc na komplikacje** jest **wstępnie ustawionych z danymi AAPS**: wartość glikemii, IOB, COB, [komplikacja Wykres glikemii](#Watchfaces-complications), dawka bazowa / cel tymczasowy oraz ikona **Tryb pracy** w lewym górnym miejscu (stuknij ją, aby zmienić tryb pętli z zegarka). Stuknij godzinę na górze, aby otworzyć aplikację alarmów zegarka. W edytorze tarczy możesz zmienić, co pokazuje każde miejsce.
- **Tarcza z przeglądem** {bdg-info}`AAPS 4.0.2+`: prosta, czytelna tarcza, która wygląda jak ekran główny na telefonie. Pokazuje koło BG, IOB, COB i jeden wiersz o tym, co pętla robi teraz z insuliną. Zobacz [Tarcza z przeglądem](#wearos-overview-watchface).

Wybierasz na telefonie: otwórz wtyczkę **Wear** i spójrz pod **Tarcza zainstalowana na zegarku**. Ta karta jest widoczna tylko wtedy, gdy połączony jest zegarek z Wear OS 6 lub nowszym.

{bdg-info}`AAPS 4.0.2+` Każda tarcza ma kartę z obrazkiem podglądu i krótkim opisem. Przesuń palcem w bok, aby zobaczyć pozostałe karty. Karta tarczy, która jest na zegarku, ma ramkę i tekst **Na zegarku**. Aby zmienić tarczę, dotknij **Użyj na zegarku** na innej karcie. (**AAPS** 4.0.1 i starsze pokazują listę z dwiema pierwszymi tarczami.)

![Wtyczka Wear z kartami tarcz, na zegarku jest Tarcza z przeglądem](../images/wearos/wear_plugin_watchface_cards.png)

**AAPS** prosi o potwierdzenie, bo zegarek od razu zmienia tarczę. Gdy zmieniasz **Tarczę z komplikacjami** lub **Tarczę z przeglądem** na inną tarczę, komplikacje zmienione w edytorze tarczy wracają do ustawień domyślnych. Potwierdzenie o tym informuje. Przyciski własnej tarczy (**Załaduj Tarczę** i pozostałe) są widoczne tylko wtedy, gdy widoczna jest karta **Własna tarcza**. Jeśli załadujesz własną tarczę, gdy na zegarku jest inna tarcza, **AAPS** przypomni ci, aby wybrać **Własna tarcza**.

Karta może pokazywać **Zaktualizuj AAPS na zegarku, aby używać tej tarczy** w miejscu przycisku. Wtedy aplikacja **AAPS** na zegarku jest starsza niż ta na telefonie. Zainstaluj na zegarku tę samą wersję **AAPS Wear**.

- Wybrana tarcza jest **instalowana i włączana automatycznie** przy pierwszym uruchomieniu aplikacji AAPS na takim zegarku i jest **aktualizowana automatycznie** razem z aplikacją na zegarek.
- Jeśli usuniesz tarczę, na dole **menu głównego** aplikacji AAPS na zegarku pojawi się pozycja **Zainstaluj tarczę** – stuknij ją, aby zainstalować tarczę ponownie.

Gdy połączony jest zegarek z Wear OS 5 lub starszym, karta **Tarcza zainstalowana na zegarku** w ogóle nie jest widoczna (mechanizm, z którego korzysta, wymaga Wear OS 6). Klasyczne tarcze działają tam jak wcześniej.

(wearos-complications-watchface-setup)=

### Tarcza z komplikacjami – zalecana konfiguracja

**Tarcza z komplikacjami** ma siedem miejsc na komplikacje. Przytrzymaj tarczę, stuknij **Customize** (Dostosuj) i wybierz źródło danych dla każdego miejsca. Miejsca mają numery jak w edytorze tarczy: **1** lewe, **2** środkowe, **3** prawe, **4** wykres, **5** dolne, **6** lewe górne i **7** prawe górne.

| Konfiguracja domyślna                                                                                  | Konfiguracja alternatywna                                                                                      |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| ![Tarcza z komplikacjami, konfiguracja domyślna](../images/wearos/complications_watchface_default.png) | ![Tarcza z komplikacjami, konfiguracja alternatywna](../images/wearos/complications_watchface_alternative.png) |

| Miejsce | Pozycja         | Domyślnie                                                                | Alternatywnie                            |
| ------- | --------------- | ------------------------------------------------------------------------ | ---------------------------------------- |
| 1       | Lewo            | Ikona IoB                                                                | CoB i IoB                                |
| 2       | Środek          | Glikemia                                                                 | Glikemia                                 |
| 3       | Prawo           | Ikona CoB                                                                | BR i Cel                                 |
| 4       | Wykres          | Wykres glikemii                                                          | Wykres glikemii                          |
| 5       | Dół             | BR i Cel                                                                 | Bateria uploadera/telefonu               |
| 6       | Lewy górny róg  | Tryb pracy                                                               | Tryb pracy                               |
| 7       | Prawy górny róg | Bateria uploadera/telefonu albo skrót do aplikacji **Wycisz Alarm AAPS** | Skrót do aplikacji **Wycisz Alarm AAPS** |

Skrót **Wycisz Alarm AAPS** wybierasz z własnych komplikacji zegarka typu **App shortcut** (Skrót do aplikacji). Stuknięcie go wycisza alarm, który dzwoni na telefonie.

```{tip}
Włącz na zegarku **Always-on display** (wyświetlacz zawsze włączony) w **Ustawienia** > **Wyświetlacz**. Wtedy tarcza dalej pokazuje glikemię, gdy opuścisz rękę, zamiast pustego ekranu lub zwykłego zegara.
```

```{admonition} No complication data while the watch is locked
:class: note
Jeśli w **Ustawienia** > **Bezpieczeństwo i prywatność** jest ustawiony **Typ blokady**, zegarek ukrywa dane komplikacji, gdy jest zablokowany, a tarcza pokazuje puste miejsca, dopóki go nie odblokujesz. Aby dane były widoczne, wyłącz **Ukryj informacje** (Hide information) w tym samym menu.
```

(wearos-overview-watchface)=

### Tarcza z przeglądem

{bdg-info}`AAPS 4.0.2+`

**Tarcza z przeglądem** to prosta, czytelna tarcza. Wygląda jak ekran główny na telefonie, więc nie musisz uczyć się dwóch różnych widoków. Jak umieścić ją na zegarku, zobacz [tarcza instalowana przez AAPS](#wearos-aaps-v4-watchface).

| Tarcza                                                          | Węglowodany na później                                                                                 | Ekran zawsze włączony                                                                                 |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| ![Tarcza z przeglądem](../images/wearos/overview_watchface.png) | ![Tarcza z przeglądem z węglowodanami na później](../images/wearos/overview_watchface_carbs_later.png) | ![Tarcza z przeglądem na ekranie zawsze włączonym](../images/wearos/overview_watchface_always_on.png) |

Co pokazuje:

- **Koło BG** z ekranu głównego: wartość glukozy, delta, wiek odczytu i trend. Strzałka trybu pracy i znacznik SMB są na pierścieniu, tak jak na telefonie. The SMB mark is a small triangle. It is filled when the last loop run allowed SMB. It is only an outline when the loop run did not allow SMB, for example with a high temporary target. There is no triangle when SMB is off. For the reasons, see [the SMB triangle](#aaps-screens-smb-triangle) of the main screen on the phone.
- **IOB** i **COB** pod kołem. Węglowodany wpisane na późniejszy czas są pokazane w miejscu nazwy **COB**, na przykład „32 g później”.
- **Insulina teraz**: jeden wiersz o tym, co pętla robi teraz z insuliną. Pokazuje bazę tymczasową w % i ostatni SMB. Gdy pętla nie działa (wstrzymana, odłączona lub wyłączona), pokazuje pozostały czas. Dla trybu bez końca pokazuje nazwę trybu.
- **Dwa paski boczne** przy krawędzi ekranu. Domyślnie lewy pasek pokazuje baterię telefonu z **AAPS**, a prawy pasek insulinę pozostałą w zbiorniku. You can change what each bar shows, for example to your target, see [Side bars](#wearos-overview-watchface-side-bars).

Dotknięcie otwiera odpowiedni ekran aplikacji na zegarku:

| Dotknięcie            | Otwiera                   |
| --------------------- | ------------------------- |
| Koło BG               | _Wykres glikemii_         |
| Strzałka trybu pracy  | _Okno wyboru trybu pracy_ |
| IOB                   | _Bolus_                   |
| Węgle                 | _Kreator_                 |
| Wiersz insulina teraz | _Status pętli_            |

Tak działają dotknięcia, gdy **Akcja po kliknięciu komplikacji** ma wartość **Domyślnie**, zobacz [Ustawienia komplikacji](#WearOsSmartwatch-complication-settings). Gdy **Sterowanie z zegarka** jest wyłączone w telefonie, strzałka trybu pracy, IOB i COB otwierają menu główne.

(wearos-overview-watchface-side-bars)=

**Paski boczne.** Przytrzymaj tarczę, dotknij **Dostosuj** i wybierz źródło danych dla **Po lewej stronie koła** i **Po prawej stronie koła**. Zmienić można tylko dwa paski boczne. Pozostałe części tarczy są stałe.

A side bar has an icon above the bar and a value below it. These data sources fit a side bar:

- **Uploader/Phone Battery** and **Reservoir** of **AAPS**. These are the defaults.
- **Target** of **AAPS**: your target, or the temporary target and its time left.
- Data sources of the watch and of other apps, for example the watch battery, steps or heart rate.

The bar is filled when the data source sends a value with a range or a goal, for example the steps toward your daily goal. A data source that sends only a text shows its icon and its value, without a bar. A tap on a side bar opens the screen of its data source. For the data sources of **AAPS**, see [Complications](#Watchfaces-complications).

**Target in a side bar.** Pick **Target** to see your target on the watchface.

| No temporary target                                                                                         | A temporary target runs                                                                                                  |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| ![Overview watchface with the target in the right side bar](../images/wearos/overview_watchface_target.png) | ![Overview watchface with a temporary target in the right side bar](../images/wearos/overview_watchface_temp_target.png) |

- **No temporary target:** the target icon is above the bar and your target is below it. The bar is empty.
- **A temporary target runs:** the time left is above the bar, in the place of the icon. The temporary target is below the bar. The bar shows how much of the time is left: it is full at the start and empty at the end.
- **A temporary target without an end**, for example from a [scene](#scenes) without a duration: the bar is full and there is no time.

In the second picture the SMB triangle is only an outline. The temporary target is high and **Enable SMB with high temp target** is off, so the loop gives no SMB.

A tap on this side bar opens the [Temp Target picker](#WearOsSmartwatch-temp-target-picker). While **Wear control** is off on the phone, it opens the main menu.

**Ekran zawsze włączony.** Ekran zawsze włączony pokazuje godzinę i to samo koło BG, przyciemnione, z odczytem w kolorze białym. Dwa przełączniki w edytorze tarczy pokazują lub ukrywają pozostałe części: **Zawsze włączony: IOB i COB** oraz **Zawsze włączony: insulina teraz**. Oba są domyślnie włączone. Paski boczne nie są pokazywane na ekranie zawsze włączonym. Wiek odczytu rośnie sam, także gdy zegarek śpi.

**Stare dane.** Odczyt starszy niż 12 minut jest przekreślony. Gdy zegarek przez 12 minut nie dostał danych z telefonu, strzałka trybu pracy i znacznik SMB znikają. Wiersz insulina teraz jest wtedy pusty, a IOB i COB pokazują „--”.

### Wear OS 3

Zainstaluj apk **AAPS Wear** przez [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV), Easy Fire Tools (opis poniżej) albo ADB.  
Brak ograniczeń w działaniu **AAPS Wear**.

(BuildingAapsWearOs-WearOS5)=

### Wear OS 4 i Wear OS 5

Przykład: Galaxy Watch 4, 5, 6, 7 i Ultra albo Pixel Watch, które **nie** zostały jeszcze zaktualizowane do Wear OS 6. Wersję sprawdzisz w **Ustawienia** > **Informacje o zegarku** > **Oprogramowanie**.

Zainstaluj apk **AAPS Wear** przez [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) (dla Wear OS 5 postępuj według [tego filmu](https://www.youtube.com/watch?v=yef_qGvcCnk)). Wszystkie funkcje **AAPS Wear** działają, ale klasyczne tarcze **AAPS** są ograniczone, jak opisano w tabeli powyżej: na Wear OS 4 ich działanie jest ograniczane, na Wear OS 5 często nie działają.

```{admonition} Wear OS 5
:class: warning
Na Wear OS 5 tarczę AAPS trzeba wybrać przez Wear Installer 2 zaraz po instalacji aplikacji Wear: na końcu instalacji instalator proponuje tarczę **AAPS (Custom)**. Jeśli przypadkiem przełączysz na inną tarczę, powtórz instalację. Zmiana ustawień tarczy (Tryb ciemny, Separator pod kolor itp.) może nie być możliwa.

Jeśli klasyczna tarcza teraz u Ciebie działa, **wyłącz automatyczne aktualizacje zegarka**: następna aktualizacja oprogramowania prawdopodobnie ją zepsuje. Jeśli mimo to zaktualizujesz do Wear OS 6, przeczytaj sekcję powyżej: **AAPS** zainstaluje wtedy własną tarczę w nowym formacie.
```

Jeśli tarcza działa zbyt niepewnie, rozważ zamiast niej [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) z komplikacją. Wymaga to włączonej w **AAPS** wtyczki [Zewnętrzne aplikacje towarzyszące](#external-companion-apps).

### Wear OS 6 i nowsze

Przykład: Galaxy Watch 4 i nowsze z One UI 8 Watch, Pixel Watch po aktualizacji z 2025 roku. Większość zegarków Galaxy i Pixel dostała już tę aktualizację.

Zainstaluj apk **AAPS Wear** przez [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV). Klasyczne tarcze nie są dostępne. **AAPS** automatycznie instaluje tarczę wybraną na telefonie, zobacz [tarcza instalowana przez AAPS](#wearos-aaps-v4-watchface). Brak ograniczeń w działaniu **AAPS Wear**.

## Jak skonfigurować smartwatch Samsung Galaxy Watch 4 z **AAPS**

Ta sekcja jest dla osób, które dopiero zaczynają ze smartwatchami. Najpierw przedstawia podstawy popularnego zegarka **Galaxy Watch 4**, a potem krok po kroku pokazuje, jak skonfigurować **AAPS** na zegarku.

_Ta instrukcja została napisana dla zegarka Galaxy Watch z Wear OS 3._ Na Wear OS 4 i nowszych zegarek prosi o **kod parowania**, gdy telefon lub komputer łączy się przez ADB. Wear Installer 2 i procedura w terminalu opisana [poniżej](#BuildingAapsWearOs-WearOS5-TShoot) obsługują to.

Tu znajdziesz podstawowe instrukcje konfiguracji dla [Galaxy Watch 5](https://www.youtube.com/watch?v=Y5upzOIxwTU) i [Galaxy Watch 6](https://www.youtube.com/watch?v=D6bq20KzPW0)

## Podstawowa znajomość smartwatcha

Po podstawowej konfiguracji zegarka według powyższego filmu otwórz Sklep Play na telefonie i pobierz te aplikacje: "Galaxy Wearable", „Samsung” oraz „Easy Fire tools” albo "Wear Installer 2".

Na YouTube jest wiele filmów innych autorów, które pomogą Ci poznać nowy smartwatch, na przykład:

[https://www.youtube.com/watch?v=tSVkqWNmO2c](https://www.youtube.com/watch?v=tSVkqWNmO2c)

Aplikacja „Galaxy Wearable” ma też sekcję z instrukcją obsługi. Otwórz Galaxy Wearable na telefonie, wyszukaj zegarek i spróbuj sparować zegarek z telefonem. Zależnie od wersji możesz zostać poproszony o instalację jeszcze jednej aplikacji, „galaxy watch 4 plugin”, ze Sklepu Play (pobieranie trwa chwilę). Zainstaluj ją na telefonie, a potem jeszcze raz spróbuj sparować zegarek z telefonem w aplikacji Wearable. Przejdź przez kilka menu i zaznacz różne ustawienia.

## Zakładanie konta Samsung

Upewnij się, że konto e-mail, którego używasz do założenia konta Samsung, ma taką datę urodzenia, że użytkownik ma co najmniej 13 lat. W przeciwnym razie bardzo trudno zatwierdzić uprawnienia Samsung. Jeśli Twoje dziecko poniżej 13 lat ma konto Gmail i używasz tego adresu e-mail, nie możesz po prostu zmienić go na konto dla dorosłych. Jednym z obejść jest zmiana obecnej daty urodzenia tak, aby wiek wynosił 12 lat i 364 dni. Następnego dnia konto zmieni się w konto dla dorosłych i możesz kontynuować zakładanie konta Samsung.

(remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)=

## Przenoszenie aplikacji **AAPS** Wear na telefon z **AAPS**

Plik Wear.apk z Android Studio możesz przenieść na telefon na dwa sposoby:

a)  kablem USB skopiuj plik apk **AAPS** Wear na telefon, a potem zainstaluj go na zegarku (side-load). Przenieś Wear.apk przez USB do folderu pobranych plików na telefonie; albo

b)  wytnij i wklej Wear.apk z Android Studio na swój Dysk Google.


Aby zainstalować AAPS na zegarku (side-load), możesz użyć: 1) Wear Installer 2 2) Easy Fire tools 3) Android Debug Bridge (ADB) Polecamy Wear Installer 2, bo instrukcje i cały proces w filmie są bardzo jasne i dobrze wyjaśnione. Jeśli Wear Installer 2 u Ciebie nie działa, spróbuj Easy Fire Tools albo ADB – oba opisane poniżej.

### Instalacja **AAPS** Wear z telefonu na zegarku za pomocą Wear Installer 2

 ![Ikona aplikacji Wear Installer 2](../images/wearos/wear_installer2_icon.png)

Wear Installer 2, napisany przez [Malcolma Bryanta](https://www.youtube.com/@Freepoc), możesz pobrać z Google Play na telefon i za jego pomocą zainstalować aplikację AAPS Wear na zegarku (side-load). Aplikacja zawiera przydatny [film](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) „how to sideload” (jak zainstalować aplikację z pliku).

```{tip}
Dla zegarków z Wear OS 5 postępuj według [tego filmu](https://www.youtube.com/watch?v=yef_qGvcCnk).
Wskazówki rozwiązywania problemów znajdziesz [poniżej](#BuildingAapsWearOs-WearOS5-TShoot).
```

Film podaje wszystkie potrzebne szczegóły (najlepiej otwórz go na innym urządzeniu, aby oglądać go podczas konfiguracji telefonu).

Jak mówi film, po zakończeniu wyłącz debugowanie ADB na zegarku, aby nie rozładowywać baterii smartwatcha.

Możesz też, ale nie na Wear OS 5:

### Instalacja **AAPS** Wear na zegarku za pomocą Easy Fire tools

1)   Pobierz _[Easy Fire Tools](https://play.google.com/store/apps/details?id=de.agondev.easyfiretools&hl=en)_ ze Sklepu Play na telefon

![image](../images/wearos/easyfire01.png)

2)  Włącz tryb programisty na zegarku (gdy zegarek jest już skonfigurowany i połączony z telefonem):

Przejdź do **Ustawienia** > **System** > **Informacje** > **Wersje** (nazwy menu różnią się zależnie od marki zegarka – na niektórych zegarkach jest to **Informacje o zegarku** > **Informacje o oprogramowaniu** > **Wersja oprogramowania**).

![image](../images/wearos/easyfire02.png)

Szybko stuknij kilka razy w **Numer kompilacji** (lub **Wersja oprogramowania**), aż pojawi się komunikat, że jesteś teraz programistą.

![image](../images/wearos/easyfire03.png)

Wróć do **Ustawienia** > **System**: widać tam teraz nowe menu **Opcje programisty**.

W **Opcje programisty** włącz **Debugowanie ADB** i **Debugowanie bezprzewodowe** i potwierdź komunikaty. Debugowanie bezprzewodowe pokaże wtedy **adres IP i port** zegarka, na przykład: **192.168.1.214** : 5555. Potrzebujesz tylko adresu IP (tutaj **192.168.1.214**), bez numeru portu po dwukropku. Pamiętaj, że adres IP może się zmienić, na przykład za każdym razem, gdy zmieniasz telefon dla AAPS na nowy.

![image](../images/wearos/easyfire04.png)

KROK 3)     Wpisz adres IP, _np._ **192.168.1.214**, w Easy Fire tools na telefonie (otwórz menu po lewej (hamburger), ustawienia i wpisz adres IP).

![image](../images/wearos/easyfire05.png)

Następnie kliknij ikonę gniazdka w prawym górnym rogu. Po połączeniu zmieni kolor na zielony.

![image](../images/wearos/easyfire06.png)


KROK 4) Postępuj według instrukcji [tutaj](https://wearablestouse.com/blog/2022/01/04/install-apps-apk-samsung-galaxy-watch-4/?utm_content=cmp-true), aby zainstalować (czyli przenieść) aaps-wear.apk na smartwatch za pomocą Easy Fire tools


![image](../images/wearos/easyfire07.png)


(BuildingAapsWearOs-WearOS5-TShoot)=

### Za pomocą terminala
Połącz smartwatch i komputer z tą samą siecią Wi-Fi.

- Aby zainstalować ADB, pobierz go ze strony: https://developer.android.com/tools/releases/platform-tools
- Otwórz terminal.
- W systemie Windows utwórz nowy folder o nazwie `adb` na dysku `C:`. Otwórz pobrany wcześniej plik `platform-tools-latest-windows.zip`. Skopiuj wszystkie pliki z `platform-tools` do `C:\adb` i otwórz ten folder w wierszu poleceń (prawy przycisk myszy i Otwórz w terminalu). Wpisz poniższe polecenie, aby ustawić ścieżkę do folderu z ADB: `setx PATH "%PATH%;C:\adb"`
- Na Macu zamiast ręcznej instalacji możesz użyć homebrew: `brew install android-platform-tools`

Na zegarku:
- Przejdź do Ustawienia → Informacje o zegarku → **Informacje o oprogramowaniu** (Software Information)
- Stuknij 7 razy w Wersja oprogramowania, aż zobaczysz, że tryb programisty jest włączony.
- Przejdź do Ustawienia → Opcje programisty. Włącz **Debugowanie ADB** (ADB debugging)
- Przejdź do Ustawienia → Opcje programisty → Debugowanie bezprzewodowe → **Paruj nowe urządzenie** (Pair new device)

Pojawi się kod parowania Wi-Fi oraz adres IP i port:

![Ekran zegarka z kodem parowania Wi-Fi oraz adresem IP i portem](../images/wearos/watch_wifi_pairing_code.png)

- W terminalu: `adb pair ipaddress:port` Np. `adb pair 10.10.1.125:36299`
- Pojawi się prośba o kod parowania. Wpisz go.
- Zobaczysz odpowiedź:<br> `Successfully paired to 10.10.1.125:36299 [guid=adb-RXXXW20LMKJY-eh5zBj]`<br>
- W terminalu wpisz: <br>`adb devices`.<br> Powinieneś zobaczyć coś takiego:<br> `List of devices attached`<br> `10.10.1.125:36299  offline`<br> `adb-RFAW20LMKJY-eh5zBj._adb-tls-connect._tcp   device`<br>

- Teraz przejdź do folderu na komputerze, w którym jest apk Wear, i wpisz<br> `adb install wear-full.apk` <br>zamieniając wear-full.apk na nazwę swojego pliku apk.
- Zobaczysz:<br> `Performing Streamed Install`<br> `Success`


(wear-os-5-troubleshooting)=

### Ogólne zalecenia rozwiązywania problemów dla Wear OS 5

- Nie używaj tetheringu Wi-Fi (udostępniania internetu przez Wi-Fi). To nie zadziała.
- Nie musisz włączać debugowania adb na telefonie (tylko na zegarku). Wyłącz debugowanie adb na telefonie.
- Upewnij się, że łączysz się z siecią lokalną, w której telefon i zegarek się widzą (nie łącz się przez sieć Wi-Fi dla gości).
- Upewnij się, że zegarek i telefon są w tej samej sieci i na tym samym urządzeniu Wi-Fi. Szczególnie wzmacniacze Wi-Fi lub punkty dostępu mogą sprawiać problemy.
- Bądź blisko głównego routera, a potem uruchom ponownie telefon i zegarek.

**Parowanie:**

- Zegarek: Debugowanie bezprzewodowe: zapisz adres IP.
- Wear Installer: wpisz adres IP w aplikacji Wear Installer.
- Wybierz parowanie nowego urządzenia, zapisz wyświetlony kod parowania i numer portu.
- Wear Installer: wpisz kod parowania + spację + numer portu.
- Wear Installer powinien zgłosić, że parowanie się udało. Jeśli nie, zamknij Wear Installer i spróbuj ponownie.

Po sparowaniu powinna być możliwa instalacja apk AAPS Wear:

- Wyjdź/zamknij, a potem ponownie uruchom Wear Installer.
- W debugowaniu bezprzewodowym zapisz adres IP i numer portu i upewnij się, że sprawdzasz/wpisujesz ten adres IP i numer portu w Wear Installer.
- Uwaga: ten numer portu jest inny niż port użyty do parowania!

## Konfiguracja połączenia między zegarkiem a telefonem w **AAPS**

Ostatni krok to konfiguracja **AAPS** na telefonie, aby współpracował z **Wear.apk** na zegarku. W tym celu włącz wtyczkę Wear:

* Otwórz aplikację **AAPS** na telefonie

* Otwórz **menu** (☰) w lewym górnym rogu i przejdź do **Konfiguracja** > **Komunikacja**

* Zaznacz pole **Oprogramowanie Wear (Smartwatch)**

![Konfiguracja > Komunikacja z włączonym Wear](../images/v4/Configuration/configuration_communication_wear.png)

Aby podawać bolus lub wykonywać inne akcje z zegarka, włącz też **Sterowanie z zegarka** w [Ustawienia > Wear](#preferences-wear).

Aby zmienić tarczę zegarka na inną tarczę **AAPS**, przytrzymaj tarczę na ekranie głównym zegarka i dotknij **Dostosuj**. Następnie przesuwaj w prawo, aż dojdziesz do wszystkich tarcz **AAPS**.

Jeśli plik **AAPS** Wear.apk został poprawnie zainstalowany na smartwatchu, będzie to wyglądać tak:


![Wtyczka Wear z połączonym zegarkiem Galaxy Watch oraz aplikacja AAPS na zegarku](../images/wearos/wear_apk_installed.png)


W niektórych smartwatchach, np. Samsung Galaxy, opcja „Remote Connection” (Połączenie zdalne) w Funkcjach zaawansowanych Samsung Galaxy musi być **włączona**, aby używać **Wear.apk** i **AAPS** zdalnie przez Wi-Fi.

![Galaxy Wearable, Funkcje zaawansowane, Połączenie zdalne włączone](../images/wearos/galaxy_wearable_remote_connection.png)

(wear-os-watch-phone-communication)=

### Rozwiązywanie problemów z komunikacją między zegarkiem z **AAPS** a telefonem z **AAPS**

1.  Jeśli EasyFire tools nie łączy się albo widzisz „authorisation failed” (autoryzacja nieudana) > sprawdź, czy adres IP jest wpisany poprawnie.
2.  Sprawdź, czy smartwatch jest połączony z internetem (a nie tylko z telefonem przez Bluetooth).
3.  Sprawdź, czy telefon z **AAPS** i smartwatch są sparowane lub połączone w aplikacji Samsung.
4.  Może też pomóc pełny restart telefonu i smartwatcha (czyli wyłączenie i włączenie telefonu).
5.  Jeśli udało Ci się pobrać Wear.apk na telefon, ale nie dostajesz danych BG, _sprawdź_, czy na zegarek zainstalowałeś właściwy apk **AAPS** Wear: aplikacja na zegarek z budowania w przeglądarce to plik `aaps-wear-….apk`, zobacz [Budowanie aplikacji AAPS na zegarek (Wear)](../WearOS/BuildingAapsWearOS.md). Jeśli zainstalowany plik jest jednym z poniższych: a) apk **AAPSClient** Wear (gdy na telefonie działa **AAPS**); b) plik `.aab`; albo c) plik ze słowem ‘debug’ w nazwie, to podczas budowania nie wybrałeś właściwego apk Wear OS.
6.  Sprawdź, czy router nie izoluje urządzeń od siebie.

Więcej wskazówek rozwiązywania problemów znajdziesz [tutaj](https://freepoc.org/wear-installer-help-page/#:~:text=If%20you%20are%20having%20problems,your%20phone%20and%20your%20watch.)

(WearOS_changing-to-AAPS-watchface)=

## Zmiana na tarczę AAPS na zegarku z WearOS

Standardowa wersja aplikacji AAPS Wear OS (APK) zawiera kilka tarcz zegarka. Będą dostępne, gdy zainstalujesz aplikację AAPS Wear APK na zegarku. Tak wybierzesz jedną z nich:

1. Na zegarku (zakładamy WearOS) przytrzymaj obecną tarczę, aby otworzyć ekran wyboru tarczy, przewiń maksymalnie w prawo, aż zobaczysz przycisk "Add Watch Face" (Dodaj tarczę), i wybierz go

![Ekran wyboru tarczy z przyciskiem Add watch face (Dodaj tarczę)](../images/wearos/watchface_add.png)

2. Przewiń listę, aż znajdziesz "AAPS (Custom)" (zależnie od zegarka tarcze zainstalowanych aplikacji są w sekcji "Downloaded" (Pobrane) albo pogrupowane według aplikacji), i kliknij środek obrazka, aby dodać ją do listy swoich obecnych tarcz. Nie przejmuj się obecnym wyglądem tarczy "AAPS (Custom)". W następnym kroku wybierzesz wygląd, który lubisz.

![Lista tarcz AAPS z AAPS (Custom)](../images/wearos/watchface_list_aaps.png)

3. Teraz otwórz AAPS na telefonie i otwórz wtyczkę Wear: **Konfiguracja** > **Komunikacja** > **Oprogramowanie Wear (Smartwatch)** > **Otwórz wtyczkę** (najpierw zaznacz **Oprogramowanie Wear (Smartwatch)**, jeśli nie jest włączone).

![Wtyczka Wear z kartą Własna tarcza](../images/wearos/wear_plugin_custom_watchface.png)

4. Kliknij przycisk "Załaduj Tarczę" (Load Watchface) i wybierz tarczę, która Ci się podoba

![Lista Wybierz niestandardową tarczę zegarka](../images/wearos/select_custom_watchface.png)

5. Sprawdź zegarek: tarcza "AAPS (Custom)" powinna teraz pokazywać wybrany przez Ciebie wygląd. Odczekaj kilka sekund na odświeżenie. Ekran **Wear** na telefonie pokazuje teraz nazwę załadowanej tarczy i jej podgląd. **O tarczy** pokazuje jej szczegóły i pola, które zawiera, a **Więcej tarcz zegarka** otwiera [stronę wymiany tarcz](../ExchangeSiteCustomWatchfaces/index.md), z której możesz pobrać inne własne tarcze. Teraz możesz dostosować komplikacje itp.: przytrzymaj tarczę, a potem naciśnij przycisk "Customize" (Dostosuj) na obrazku tarczy.

```{admonition} Complications on a custom watchface
:class: note
Własne tarcze zrobione w wersji 3.0 lub nowszej formatu własnych tarcz mogą mieć do pięciu miejsc na komplikacje, których położenie i rozmiar określa tarcza (**Układ komplikacji**). Na zegarku przytrzymaj tarczę, stuknij **Customize** (Dostosuj) i stuknij od **Komplikacja 1** do **Komplikacja 5**, aby wybrać źródło danych dla każdego miejsca. Te same pozycje są w aplikacji AAPS na zegarku w **Ustawienia** > **AAPS(niestandardowy)**; stuknięcie pozycji tam otwiera ten sam wybór. **Priorytet typu komplikacji** decyduje, czy miejsce woli wartość lub wskaźnik, tekst czy ikonę, gdy źródło danych oferuje kilka typów. Zmieniony priorytet działa dopiero przy następnym wyborze źródła danych dla tego miejsca.

Te miejsca działają tylko na zegarkach z **Wear OS 5 lub starszym**, gdzie własna tarcza działa jako prawdziwa tarcza zegarka. Na **Wear OS 6 i nowszych** własna tarcza jest pokazywana jako obrazek bez miejsc na komplikacje, a kroki 1 i 2 powyżej nie są potrzebne: upewnij się, że w sekcji **Tarcza zainstalowana na zegarku** we wtyczce **Wear** na telefonie wybrana jest **Własna tarcza** (zobacz [tarcza instalowana przez AAPS](#wearos-aaps-v4-watchface)).
```

## Tarcza AAPSv2 – legenda

![Legenda tarczy AAPSv2](../images/wearos/Watchface_Legend.png)

A - czas od ostatniego uruchomienia pętli

B - odczyt CGM

C - minuty od ostatniego odczytu CGM

D - zmiana w stosunku do ostatniego odczytu CGM (w mmol lub mg/dl)

E - średnia zmiana odczytu CGM z ostatnich 15 minut

F - bateria telefonu

G - dawka bazowa (w U/h przy standardowej dawce i w % przy TBR)

H - BGI (blood glucose impact, wpływ na glikemię) -> jak bardzo BG „powinna” rosnąć lub spadać tylko z powodu działania insuliny.

I - węglowodany (aktywne węglowodany | e-carbs w przyszłości)

J - aktywna insulina (z bolusa | z bazy)
