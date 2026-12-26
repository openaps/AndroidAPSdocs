# Dexcom G6 i ONE

## Najpierw podstawy

-   Postępuj zgodnie z ogólnymi zasadami higieny CGM i zaleceniami dotyczącymi zakładania sensora, które znajdziesz [tutaj](../CompatibleCgms/GeneralCGMRecommendation.md).

## Ogólne wskazówki dotyczące pętli z G6 i ONE

- Nowsze nadajniki nazywają się Firefly. Sensorów nie można zrestartować bez zdjęcia nadajnika, a samego nadajnika nie można zresetować. Te nadajniki nie dają też surowych danych (raw data).

- Jeśli restartujesz sensory, bądź gotowy do kalibracji i obserwuj różnice we wskazaniach.

- Namaczanie wstępne (pre-soak) G6/ONE z kalibracją fabryczną prawdopodobnie da różne wyniki. Jeśli pracujesz z namaczaniem wstępnym, aby uzyskać najlepsze wyniki, prawdopodobnie będziesz musiał skalibrować sensor.

Więcej przeczytasz w [artykule](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/) Tima Streeta na stronie [www.diabettech.com](https://www.diabettech.com).

## Jeśli używasz G6 lub ONE z xDrip

- Jeśli jeszcze tego nie zrobiłeś, pobierz [xDrip](https://github.com/NightscoutFoundation/xDrip) i dostosuj jego ustawienia według [strony z ustawieniami xDrip](../CompatibleCgms/xDrip.md).
- Wybierz xDrip w [**Konfiguracja → Źródło BG**](#Config-Builder-bg-source).
- Nadajniki Dexcom G6 i ONE mogą być połączone jednocześnie z odbiornikiem Dexcom (lub zamiast niego z pompą t:slim) i z jedną aplikacją na telefonie.
- Jeśli używasz xDrip jako odbiornika, najpierw odinstaluj aplikację Dexcom. **Nie możesz połączyć xDrip i aplikacji Dexcom z nadajnikiem w tym samym czasie!**
- Jeśli potrzebujesz Clarity i chcesz korzystać z alarmów xDrip, użyj [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (tylko G6) z lokalnym rozgłaszaniem (local broadcast) do xDrip.
- Możesz też używać xDrip jako aplikacji towarzyszącej (companion app) do oficjalnej aplikacji Dexcom, ale odczyty BG mogą przychodzić z opóźnieniem. Aby odczytywać powiadomienia aplikacji Dexcom bez xDrip, jako zaufane źródło danych, użyj źródła BG [Odczyt powiadomień](#DexcomG6-notification-reader).
- Z obecnymi nadajnikami xDrip zawsze używa [natywnego algorytmu](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) nadajnika. Nie ma powodu, aby go wyłączać. [Restarty wyprzedzające (preemptive restarts)](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) działają tylko na starych nadajnikach (oprogramowanie 1.6.5.25 lub starsze). Tam są potrzebne, aby sensor nie zatrzymał się po 10 dniach. Nowe nadajniki (Firefly) je ignorują. Zanim spróbujesz zrestartować sensor, przeczytaj [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html).
- Wszystko, co dotyczy samego sensora i nadajnika, opisano na [stronie xDrip o Dexcom](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## Jeśli używasz G6 z aplikacją Build Your Own Dexcom App (BYODA)

```{admonition} Old app version
:class: warning
Dexcom BYODA to teraz bardzo stara wersja aplikacji i nie można jej zaktualizować.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) obsługuje lokalne rozgłaszanie (local broadcast) do AAPS i/lub xDrip

-   Ta aplikacja pozwala używać Dexcom G6 z każdym smartfonem z Androidem.
-   Odinstaluj oryginalną aplikację Dexcom lub zmodyfikowaną aplikację Dexcom, jeśli używałeś jednej z nich wcześniej (**nie zatrzymuj** aktualnie działającego sensora)
-   Zainstaluj pobrany plik apk
-   Wpisz kod sensora i numer seryjny nadajnika w zmodyfikowanej aplikacji.
-   W ustawieniach telefonu przejdź do Aplikacje > Dexcom G6 > Uprawnienia > Dodatkowe uprawnienia i naciśnij 'Access Dexcom app'.
-   Po krótkim czasie BYODA powinna odebrać sygnał z nadajnika.

### Ustawienia w AAPS

-   Wybierz **BYODA** w [**Konfiguracja → Źródło BG**](#Config-Builder-bg-source).

-   Jeśli nie dostajesz żadnych wartości, wybierz dowolne inne źródło danych, a potem ponownie wybierz **BYODA**. Wtedy AAPS poprosi o uprawnienia, aby połączyć AAPS z rozgłaszaniem BYODA.

### Ustawienia w xDrip

-   Wybierz '640G/Eversense' jako źródło danych.
-   Aby otrzymywać wartości, musisz wykonać w xDrip polecenie 'start sensor'. Nie wpłynie to na Twój obecny sensor, którym steruje aplikacja Build Your Own Dexcom App.

(DexcomG6-notification-reader)=
## Jeśli używasz G6 lub ONE ze źródłem Odczyt powiadomień

Oficjalna aplikacja Dexcom G6 lub ONE pozostaje połączona z nadajnikiem. **AAPS** odczytuje wartość glukozy bezpośrednio z powiadomienia aplikacji Dexcom, bez żadnej innej aplikacji pośredniej.

```{admonition} Trusted data source
:class: note
Odczyty z aplikacji Dexcom G6 i ONE są [zaufanym źródłem danych BG](#GettingStarted-TrustedBGSource): SMB mogą być dozwolone przez cały czas.
```

W porównaniu z BYODA lub xDrip Odczyt powiadomień ma ograniczenia:

- **Brak strzałki trendu z aplikacji**: **AAPS** sam wylicza trend z Twoich odczytów z ostatnich 4–15 minut. Zaraz po przerwie w danych odczyt nie ma strzałki trendu.
- **Brak uzupełniania brakujących danych**: odczyty pominięte, gdy telefon był wyłączony lub poza zasięgiem, przepadają.
- Każdy odczyt dostaje czas pojawienia się powiadomienia, a nie dokładny czas odczytu z sensora.
- Odczytywane są tylko wartości od 40 do 405 mg/dl (od 2,2 do 22,5 mmol/l). „LOW” i „HIGH” nie są odczytywane.

### Skonfiguruj aplikację Dexcom

-   Pozostaw aplikację Dexcom zainstalowaną i połączoną z nadajnikiem.
-   Upewnij się, że aplikacja Dexcom pokazuje aktualną wartość glukozy w swoim powiadomieniu. Jej powiadomienia muszą być widoczne: nie wyciszaj ich i nie ukrywaj.
-   Używaj w aplikacji Dexcom tych samych jednostek glukozy (mg/dl lub mmol/l) co w **AAPS**. W przeciwnym razie **AAPS** nie odczyta wartości.

### Konfiguracja w AAPS

-   Wybierz **Odczyt powiadomień** w [**Konfiguracja → Źródło BG**](#Config-Builder-bg-source) i potwierdź zmianę.

    ![Źródło BG: wybrany Odczyt powiadomień](../images/NotificationReader_BgSource.png)

-   Po powrocie na ekran główny **AAPS** pokaże panel **Wymagane uprawnienia**. Obok **Dostęp do powiadomień** stuknij **Przyznaj**.

    ![Wymagane uprawnienia: Dostęp do powiadomień](../images/NotificationReader_Permissions.png)

-   Android otworzy swoją listę dostępu do powiadomień (jej nazwa zależy od wersji Androida, na przykład *Notification read, reply & control* – odczytywanie, odpowiadanie i sterowanie powiadomieniami). Wybierz **AAPS**, włącz **Zezwalaj na dostęp do powiadomień** (Allow notification access) i potwierdź przyciskiem **Zezwól**.

    ![Android prosi o zezwolenie na dostęp do powiadomień dla AAPS](../images/NotificationReader_AllowDialog.png)

    Android ostrzega, że **AAPS** może odczytywać wszystkie Twoje powiadomienia. **AAPS** odczytuje tylko powiadomienia obsługiwanych aplikacji CGM, a wszystkie inne ignoruje.

    ![Dostęp do powiadomień dozwolony dla AAPS](../images/NotificationReader_AccessOn.png)

-   Jeśli opcja **Zezwalaj na dostęp do powiadomień** jest wyszarzona (*Controlled by Restricted Setting* – kontrolowane przez ustawienie z ograniczeniami), Android ją blokuje, bo **AAPS** nie został zainstalowany ze Sklepu Play. Otwórz informacje o aplikacji **AAPS** (przytrzymaj ikonę **AAPS** > **Informacje o aplikacji**), stuknij menu z trzema kropkami w prawym górnym rogu i wybierz **Zezwól na ustawienia z ograniczeniami** (Allow restricted settings). Potem wróć do ekranu dostępu do powiadomień i zezwól na dostęp.
-   Odczyty pojawiają się w **AAPS**, gdy aplikacja Dexcom pokaże nową wartość.

```{warning}
Jeśli powiadomienie aplikacji Dexcom pokazuje więcej niż jedną wartość glukozy albo nie pokazuje żadnej, **AAPS** pomija to powiadomienie.
```


(DexcomG6-troubleshooting-g6)=
## Rozwiązywanie problemów z G6 i ONE

### Rozwiązywanie problemów specyficznych dla Dexcom G6/ONE

-   Przewiń w dół do sekcji **Troubleshooting** [tutaj](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### Ogólne rozwiązywanie problemów

Ogólne rozwiązywanie problemów z CGM znajdziesz [tutaj](#general-cgm-troubleshooting).

### Nowy nadajnik z działającym sensorem

Jeśli zmieniasz nadajnik w trakcie sesji sensora, możesz spróbować zdjąć nadajnik bez uszkodzenia mocowania sensora. Film znajdziesz [tutaj](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). Jeśli zamiast tego wybierzesz [to rozwiązanie](https://youtu.be/tx-kTsrkNUM), musisz uważać, aby paskiem nie [uszkodzić styków sensora](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html).
