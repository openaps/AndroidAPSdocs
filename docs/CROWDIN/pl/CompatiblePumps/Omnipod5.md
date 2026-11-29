(omnipod5)=
# Omnipod 5

Ta instrukcja opisuje używanie Podów **Omnipod 5** z **AAPS**.

```{admonition} In development
:class: warning
Sterownik Omnipod 5 jest w trakcie tworzenia. Nie jest jeszcze częścią wydanej wersji **AAPS** i działa tylko w wersjach testowych. Ekrany i kroki na tej stronie mogą się jeszcze zmienić przed wydaniem.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Jak AAPS używa Omnipod 5

Sterownik Omnipod 5 działa prawie tak samo jak [sterownik Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** łączy się z Podem przez Bluetooth telefonu. Nie jest potrzebny RileyLink ani inne urządzenie pośredniczące (mostek).
- **AAPS** łączy się tylko po to, aby wysłać polecenie (na przykład bolus albo **TBR**) lub odczytać status Poda, i zaraz potem się rozłącza.
- **AAPS** steruje Podem jak zwykłą pompą: ustawia dawki bazowe, **TBR**, bolusy i **SMB**. Własny tryb automatyczny Poda nigdy nie jest używany.
- Dawki i ograniczenia są takie same jak w DASH: bolusy co 0,05 U, dawki bazowe co 0,05 U/h (minimum 0,05 U/h), **TBR** do 30 U/h na maksymalnie 12 godzin.
- Bolusy przedłużone nie są obsługiwane.

Główna różnica w porównaniu z DASH to **certyfikat osobisty**. **AAPS** potrzebuje go, aby sparować się z Podem Omnipod 5. Otrzymujesz go jeden raz, przed aktywacją pierwszego Poda, logując się swoim kontem GitHub (zobacz [Pobierz certyfikat Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Wymagania

- Pody Omnipod 5.
- Kompatybilny telefon z Androidem z Bluetooth Low Energy (zobacz [Telefony](../Getting-Started/Phones.md)).
- Wersja **AAPS**, która zawiera sterownik Omnipod 5.
- [Konto GitHub](#omnipod5-github-account) z potwierdzonym adresem e-mail, założone co najmniej 7 dni temu.
- Połączenie z internetem w telefonie przy pierwszej aktywacji Poda.
- Obsługiwany [system ciągłego monitorowania glikemii (CGM)](../Getting-Started/CompatiblesCgms.md), połączony z **AAPS** jak zwykle.

### Najważniejsze jest bezpieczeństwo

Nie łącz **AAPS** z Podem po raz pierwszy, jeśli nie masz:

1. Zapasowych Podów (3 lub więcej).
2. Zapasowej insuliny i sprzętu do wstrzyknięć.
3. Działającego kontrolera lub aplikacji Omnipod 5 na wypadek, gdyby **AAPS** zawiódł.

### Pod komunikuje się tylko z AAPS

Urządzenie, które aktywuje Poda, jest jedynym urządzeniem, które może nim sterować. Gdy **AAPS** aktywuje Poda, nie możesz używać z tym Podem kontrolera ani aplikacji Omnipod 5. Mimo to zachowaj kontroler lub aplikację jako zapas dla następnego Poda.

### Pod podaje insulinę dalej także bez AAPS

Przy aktywacji **AAPS** zapisuje w Podzie dawki bazowe z Twojego aktywnego [**Profilu**](../SettingUpAaps/YourAapsProfile.md). **TBR** ustawione przez **AAPS** działają przez ograniczony czas. Jeśli telefon straci kontakt z Podem, Pod wraca do tych dawek bazowych, gdy **TBR** się skończy.

### Ograniczenia profilu

Obowiązują te same ograniczenia co w DASH:

- Profile **AAPS** obsługują tylko dawki bazowe, które zaczynają się o pełnej godzinie. Dawkę zaczynającą się o 09:30 trzeba przesunąć na 09:00 albo 10:00.
- Dawki bazowe 0 U/h nie są obsługiwane w **Profilu**. Zamiast tego użyj zerowej **TBR**, **Odłącz pompę** albo **Wstrzymaj pętlę**.

(omnipod5-select)=
## Wybierz Omnipod 5 w AAPS

1. Otwórz **menu** (☰) w lewym górnym rogu ekranu głównego i wybierz **Konfiguracja**.
2. Dotknij **Pompa** i wybierz **Omnipod 5** (*"Integracja dla pompy Omnipod 5."*).
3. Karta **Omnipod 5** pokazuje teraz dwa przyciski:
   - **Ustawienia** otwiera [ustawienia Omnipod 5](#omnipod5-settings).
   - **Otwórz wtyczkę** otwiera [ekran pompy Omnipod 5](#omnipod5-pump-screen).

![Wtyczka Omnipod 5 wybrana w Konfiguracja > Pompa](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Ekran pompy Omnipod 5

Otwórz go przez **Zarządzaj** > **Pompa** albo przyciskiem **Otwórz wtyczkę** na karcie **Omnipod 5**. Tutaj aktywujesz i odłączasz Pody, odświeżasz status Poda i przeglądasz historię Poda.

Bez aktywnego Poda pole **Status Poda** pokazuje **Brak akt. Poda** i widoczny jest przycisk **Aktywuj Poda**:

![Ekran pompy Omnipod 5 bez aktywnego Poda](../images/v4/Pumps/omnipod5_pump_screen.png)

Z aktywnym Podem ekran pokazuje informacje o Podzie i przycisk **Odłącz Poda**:

![Ekran pompy Omnipod 5 z aktywnym Podem](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Pola i przyciski są takie same jak na ekranie pompy DASH: zobacz [Pola](#omnipod-dash-tab) i listę przycisków pod nimi. Kilka uwag:

- **Status podania** jest widoczny tylko w wersjach z trybem inżynierskim.
- **Zbiornik** pokazuje *Pozostało ponad 50,00 U*, dopóki w Podzie nie zostanie mniej niż 50 jednostek. Potem pokazuje dokładną ilość.
- Po błędzie Poda pole **Powiadomienie PDM** pokazuje błąd tak, jak pokazałaby go aplikacja Omnipod 5, na przykład *Wykryto zatkanie*, *Brak insuliny w Podzie*, *Pod wygasł*, *Pod wyłączony* albo *Błąd Poda*.
- Nie ma przycisku do wstrzymania Poda. Aby na jakiś czas zatrzymać podawanie insuliny, ustaw zerową **TBR**.

Ikona **Ustawienia** (koło zębate) w prawym górnym rogu otwiera [ustawienia Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Pobierz certyfikat Omnipod 5

**AAPS** potrzebuje certyfikatu osobistego, aby sparować się z Podami Omnipod 5. Otrzymujesz go jeden raz, logując się przez GitHub. Potem możesz aktywować nowe Pody bez połączenia z internetem.

Nie musisz sam rozpoczynać tego kroku: gdy naciśniesz **Aktywuj Poda**, a certyfikat nie jest jeszcze zainstalowany, **AAPS** najpierw otworzy ekran **Importuj certyfikat**.

(omnipod5-github-account)=
### Twoje konto GitHub

Użyj konta GitHub, którego używasz do budowania **AAPS**. Konto musi:

- mieć **potwierdzony adres e-mail**: musisz kliknąć link potwierdzający, który wysłał Ci GitHub,
- istnieć co najmniej **7 dni**.

Jeśli nie masz jeszcze konta GitHub, zobacz [Budowanie AAPS](../SettingUpAaps/BuildingAaps.md). Załóż je co najmniej tydzień przed planowanym rozpoczęciem używania Omnipod 5.

### Kroki

1. Upewnij się, że telefon jest połączony z internetem. Otwórz ekran pompy Omnipod 5 i naciśnij **Aktywuj Poda**.

   Jeśli nie ma połączenia z internetem, **AAPS** pokaże *Nie można się połączyć. Do pobrania certyfikatu Omnipod 5 potrzebne jest połączenie z internetem.* Połącz telefon z internetem i naciśnij **Spróbuj ponownie**.

   ![Ekran Importuj certyfikat bez połączenia z internetem](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Otworzy się ekran **Importuj certyfikat** i załaduje stronę **Connect O5 to AAPS**. Przeczytaj ją i naciśnij **Sign in with GitHub** (zaloguj się przez GitHub).

   Twoje dane logowania do GitHub są używane tylko w tym kroku. **AAPS** ich nie zapisuje.

   ![Strona Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Otworzy się strona logowania GitHub: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager to usługa, która wydaje Twój certyfikat. Wpisz swoją nazwę użytkownika GitHub lub adres e-mail i hasło, a potem naciśnij **Sign in**.

   ![Strona logowania GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Jeśli używasz na GitHub uwierzytelniania dwuskładnikowego, potwierdź logowanie tak jak zwykle. Na przykład otwórz aplikację GitHub Mobile i wpisz cyfry pokazane na telefonie.

   ![Strona uwierzytelniania dwuskładnikowego GitHub](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Przez chwilę widoczny jest komunikat *You are being redirected to the authorized application* (przekierowanie do autoryzowanej aplikacji). Poczekaj: nie musisz dotykać linku.

   ![Strona przekierowania](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** pokaże *Certyfikat Omnipod 5 zaimportowany* i otworzy kreator aktywacji na kroku **Wypełnij Poda**. Przejdź dalej do [Aktywuj Poda](#omnipod5-activate-pod), krok 2.

GitHub wyśle Ci e-mail z informacją, że aplikacja zewnętrzna (*OSAID Keymanager*) z zakresem *user:email* została autoryzowana dla Twojego konta. To jest normalne: usługa odczytuje tylko Twój adres e-mail, aby sprawdzić konto.

![E-mail od GitHub po zalogowaniu](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Certyfikat jest zapisany w telefonie w postaci zaszyfrowanej. Nie jest częścią eksportowanych ustawień. Po ponownej instalacji **AAPS** albo na nowym telefonie **AAPS** poprosi Cię o ponowne zalogowanie się przez GitHub, gdy następnym razem naciśniesz **Aktywuj Poda**. Upewnij się, że telefon ma wtedy połączenie z internetem.
```

(omnipod5-activate-pod)=
## Aktywuj Poda

1. Otwórz ekran pompy Omnipod 5 (**Zarządzaj** > **Pompa**) i naciśnij **Aktywuj Poda**.

   Za pierwszym razem **AAPS** najpierw poprosi Cię, aby [pobrać certyfikat](#omnipod5-certificate).

   Jeśli nigdy wcześniej nie aktywowałeś **Profilu** w **AAPS**, kreator najpierw pokaże krok **Wymagany profil**: wybierz profil, który ma zostać użyty przy aktywacji, i kontynuuj.

2. Na kroku **Wypełnij Poda** napełnij nowego Poda insuliną na 3 dni, **co najmniej 80 jednostek**. Poczekaj na dwa sygnały dźwiękowe z Poda: oznaczają, że wlano minimalną ilość 80 jednostek. Opróżnij strzykawkę do napełniania do końca, także po dwóch sygnałach. Nie zdejmuj jeszcze osłonki igły Poda.

   ***UWAGA:** Napełnianie Poda zużywa około 3–10 jednostek. Pamiętaj o tym, gdy obliczasz ilość insuliny potrzebną na 3 dni.*

   Trzymaj nowego Poda blisko telefonu i naciśnij **Dalej**.

   ![Krok Wypełnij Poda](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Jeśli używasz w **AAPS** więcej niż jednej insuliny, pojawi się krok **Wybierz insulinę**. **Zostanie aktywowana** pokazuje insulinę, której **AAPS** będzie używał. Jeśli napełniłeś Poda inną insuliną, naciśnij **Zmień** i ją wybierz. Po zakończeniu aktywacji **AAPS** wykona **Zmianę profilu** z tą insuliną. Naciśnij **Dalej**.

   ![Krok Wybierz insulinę](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. W kroku **Zainicjalizuj Poda** **AAPS** paruje się z nowym Podem i go napełnia. Usłyszysz kliknięcie, a potem serię tyknięć, gdy Pod sam się napełnia. Gdy to się skończy, pojawi się przycisk **Dalej**. Naciśnij **Dalej**.

   ![Krok Zainicjalizuj Poda w trakcie parowania](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Krok Zainicjalizuj Poda po zakończeniu](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Jeśli pojawi się błąd, na przykład *Skanowanie nie powiodło się* albo *Znaleziono zbyt wiele Podów*, naciśnij **Ponów**. Przy *Znaleziono zbyt wiele Podów* najpierw odejdź od innych Podów, które czekają na aktywację.

5. Jeśli zarządzasz zmianą miejsca wkłucia pompy w **AAPS** (**Zarządzaj zmianą miejsca wkłucia pompy** w ustawieniach [Zmiana miejsca](#Aapsscreens-site-rotation)), pojawi się krok **Miejsce wkłucia**. Dotknij na schemacie ciała miejsca, w którym umieścisz Poda, i naciśnij **Dalej** albo naciśnij **Pomiń**.

   ![Krok Miejsce wkłucia](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Przygotuj miejsce wkłucia: umyj ręce, oczyść skórę wodą z mydłem lub wacikiem nasączonym alkoholem i poczekaj, aż całkiem wyschnie.

   Na kroku **Zamocuj Poda** zdejmij osłonkę igły Poda. Jeśli kaniula albo coś innego wystaje z Poda, **STOP**: naciśnij **Anuluj** i zacznij od nowa z nowym Podem. Jeśli wszystko wygląda normalnie, zdejmij zabezpieczenie plastra i przyklej Poda w wybranym miejscu. Naciśnij **Dalej**.

   ![Krok Zamocuj Poda](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Okno prosi o potwierdzenie: *Po naciśnięciu OK zostanie wprowadzona kaniula.* **Naciśnij OK dopiero wtedy, gdy Pod jest przymocowany do ciała.**

   ![Potwierdzenie przed wprowadzeniem kaniuli](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. W kroku **Załóż wkłucie** **AAPS** ustawia Twój harmonogram dawek bazowych, a Pod wprowadza kaniulę. Może to potrwać 1–2 minuty. Gdy kaniula zostanie wprowadzona, pojawi się przycisk **Dalej**. Naciśnij **Dalej**.

   ***UWAGA:** Ściśnięcie skóry obok Poda przed wprowadzeniem kaniuli pomaga kaniuli gładko wejść.*

   ![Krok Załóż wkłucie w trakcie](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Krok Załóż wkłucie po zakończeniu](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Pojawi się krok **Pod aktywowany**. Sprawdź, czy kaniula została wprowadzona poprawnie. Jeśli uważasz, że nie, wymień Poda. Naciśnij **Zakończ**.

   ![Krok Pod aktywowany](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Ekran pompy pokazuje teraz Twojego aktywnego Poda, a **Status Poda** to *W działaniu*. Przycisk **Aktywuj Poda** zostaje zastąpiony przyciskiem **Odłącz Poda**: musisz odłączyć aktywnego Poda, zanim aktywujesz nowego.

    ***UWAGA:** Po każdej aktywacji Poda wyeksportuj ustawienia i skopiuj plik w bezpieczne miejsce poza telefonem (zobacz [Eksport ustawień](../Maintenance/ExportImportSettings.md)).*

Jeśli aktywacja została przerwana po napełnieniu Poda, naciśnięcie **Aktywuj Poda** wznowi ją od kroku **Zamocuj Poda**.

(omnipod5-daily-use)=
## Odłączanie, alerty i historia Poda

Działają tak samo jak w DASH:

- [Odłącz Poda](#omnipod-dash-deactivate-pod) oraz [Usuwanie Poda](#omnipod-dash-discard-pod), gdy Pod już nie odpowiada.
- [Wznowienie podawania insuliny](#omnipod-dash-resuming-insulin-delivery), gdy podawanie pozostało wstrzymane po **Zmianie profilu**.
- [Wyciszanie alarmów Poda](#omnipod-dash-silencing-pod-alerts) dla alertów o upływie ważności i niskim poziomie w zbiorniku.
- [Wyświetlanie historii Poda](#omnipod-dash-view-pod-history), w tym małe bolusy *Korekta bazowa*, które sterownik wysyła sam.

Pod traci ważność 72 godziny po aktywacji (**Pod traci ważność**). Podaje insulinę dalej przez 8-godzinny okres dodatkowy i zatrzymuje się w chwili **Twardy koniec Poda**, 80 godzin po aktywacji.

(omnipod5-settings)=
## Ustawienia Omnipod 5

Otwórz je ikoną **Ustawienia** (koło zębate) na ekranie pompy Omnipod 5 albo przyciskiem **Ustawienia** na karcie **Omnipod 5** w **Konfiguracja** > **Pompa**.

Ustawienia są takie same jak ustawienia DASH, w trzech częściach:

- [Dźwięki potwierdzenia](#omnipod-dash-settings): sygnały dźwiękowe Poda dla bolusa, bazy, **SMB** i **TBR**.
- **Alerty**: przypomnienie o upływie ważności, alert o upływie ważności i alert o niskim poziomie w zbiorniku. Gdy zmienisz je, kiedy Pod jest aktywny, **AAPS** wyśle nowe ustawienia alertów do Poda.
- **Powiadomienia**: czy **AAPS** odtwarza dźwięk, gdy nie jest pewny, czy **TBR**, **SMB** lub bolus zostały podane, oraz gdy podawanie jest zawieszone.

Nie ma części **Ustawienia zaawansowane**: parowanie Bluetooth nie jest dostępne dla Omnipod 5.

(omnipod5-troubleshooting)=
## Rozwiązywanie problemów

Większość problemów jest taka sama jak w DASH: zobacz [Rozwiązywanie problemów](#omnipod-dash-troubleshooting) i [Rozwiązywanie problemów z Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Poniższe dotyczą tylko Omnipod 5.

### Problemy z certyfikatem

- *Nie można się połączyć. Do pobrania certyfikatu Omnipod 5 potrzebne jest połączenie z internetem.*: połącz telefon z internetem i naciśnij **Spróbuj ponownie**.
- Logowanie do GitHub zostało odrzucone: sprawdź, czy adres e-mail Twojego konta GitHub jest potwierdzony i czy konto istnieje co najmniej 7 dni.
- *Błąd importu certyfikatu* albo *Nie udało się zaimportować certyfikatu. Proszę spróbować ponownie.*: wróć do ekranu pompy i ponownie naciśnij **Aktywuj Poda**.
- *WebView tego urządzenia nie obsługuje mostka certyfikatu.*: zaktualizuj **Android System WebView** ze Sklepu Google Play i spróbuj ponownie.

### Niepewne polecenia

Jeśli telefon straci kontakt z Podem podczas wysyłania polecenia, **AAPS** może nie wiedzieć, czy polecenie zostało wykonane. Wtedy pokazuje powiadomienie, na przykład *Nie można sprawdzić, czy bolus SMB (0,55 U) został podany. Odśwież status Poda, aby potwierdzić lub odrzucić to polecenie.*

Naciśnij **Odśwież** na ekranie pompy Omnipod 5, gdy Pod będzie w zasięgu. Dopóki niepewne polecenie nie zostanie potwierdzone lub odrzucone, **AAPS** nie wysyła nowych bolusów ani **TBR** (*Wcześniejszej dawki nie udało się potwierdzić w Podzie, więc nowa nie została wysłana.*).

### Błędy Poda

Gdy Pod ulegnie awarii, przestaje podawać insulinę i wydaje sygnały dźwiękowe. **AAPS** pokazuje powiadomienie z kodem błędu. Pole **Powiadomienie PDM** na ekranie pompy mówi, co się stało, tak jak aplikacja Omnipod 5, na przykład *Wykryto zatkanie. Podawanie insuliny zostało zatrzymane. Zmień Poda teraz. Sprawdź swoją glikemię.*

Sprawdź poziom glukozy, a potem [dezaktywuj Poda](#omnipod-dash-deactivate-pod) i aktywuj nowy. Pod, który uległ awarii, nie może być użyty ponownie.

(omnipod5-help)=
## Gdzie uzyskać pomoc

Sterownik Omnipod 5 tworzą wolontariusze. Najpierw przeczytaj tę stronę i [stronę Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Potem zapytaj na kanale *#AAPS* na **Discordzie** ([link z zaproszeniem](https://discord.gg/4fQUWHZ4Mw)) albo zobacz [Gdzie mogę uzyskać pomoc?](../GettingHelp/WhereCanIGetHelp.md). Zgłaszaj błędy w [zgłoszeniach GitHub (issues)](https://github.com/nightscout/AndroidAPS/issues) razem ze swoimi [plikami logów](../GettingHelp/AccessingLogFiles.md).
