(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Wskazówki dotyczące rozwiązywania problemów z NSClient

NSClient potrzebuje stabilnego połączenia z Nightscout. Niestabilne połączenie powoduje błędy synchronizacji i duże zużycie danych.

Jeśli nikt nie obserwuje Cię w Nightscout, możesz wstrzymać NSClient, aby oszczędzać baterię. Możesz też ustawić NSClient tak, aby łączył się tylko przez Wi-Fi i/lub podczas ładowania.

* Jak rozpoznać niestabilne połączenie?

Otwórz ekran NSClient (**Konfiguracja** > **Komunikacja** > **NSClientV3** > **Otwórz wtyczkę**) i obserwuj **Status** oraz log. Gdy używany jest websocket (zawsze w **AAPSClient**; na głównym telefonie, gdy włączone jest **Zezwalaj na sterowanie z urządzenia opiekuna** albo Nightscout jest źródłem BG), stan powinien pozostawać „connected” (połączono), prawie bez komunikatów o ponownym łączeniu w logu. Bez websocketu główny telefon sprawdza Nightscout co 5 minut. Jeśli widzisz wiele ponownych połączeń, jest problem.

* Restart

Najpierw uruchom ponownie Nightscout, a potem telefon. Sprawdź, czy problem nadal występuje.

Jeśli Twój Nightscout działa na Heroku, możesz go uruchomić ponownie tak: zaloguj się do Heroku, kliknij nazwę swojej aplikacji Nightscout, kliknij menu 'More', a potem 'Restart all dynos'.

Dla innych usług hostingowych postępuj według dokumentacji Twojego dostawcy.

* Problemy z telefonem

Android może przełączyć telefon w tryb uśpienia. Sprawdź, czy w ustawieniach zasilania telefonu AAPS ma wyjątek, który pozwala mu cały czas działać w tle.

Sprawdź NSClient ponownie w miejscu z silnym sygnałem sieci.

Spróbuj z innym telefonem.

* Nightscout

Jeśli Twoja strona działa na Azure, wiele osób zauważyło, że problemy z połączeniem zmniejszyły się po przeniesieniu na Heroku.

Obejście problemów z połączeniem w Azure: w Application settings ustaw HTTP protocol na 2.0 i Websockets na ON

    {admonition} Zdalne sterowanie wymaga websocketów
    :class: important
    Websockety są **obowiązkowe** do zdalnego sterowania z **AAPSClient**, na obu telefonach. Główny telefon używa go tylko wtedy, gdy włączone jest **Zezwalaj na sterowanie z urządzenia opiekuna**. Jeśli połączenie websocket ciągle się zrywa, zdalne sterowanie nie działa. Synchronizacja danych nadal działa, ale wolniej. Twój serwer Nightscout musi obsługiwać websockety.

* Brak odczytów BG z Nightscout

Jeśli **AAPS** łączy się z Nightscout poprawnie, ale BG wyświetla się jako N/A: sprawdź, czy w **Konfiguracja** → **Źródło BG** wybrano **NSClient BG**. **AAPS** pobiera BG z Nightscout tylko wtedy.

(troubleshooting-nsclient-full-sync-nothing)=

* Pełna synchronizacja nie pobiera nic albo pobiera tylko żywność

**Pełna synchronizacja** pobiera tylko dane, które zapisało w Nightscout urządzenie pacjenta (master) z **AAPS** (zobacz [Co urządzenie pacjenta pobiera z Nightscout](#client-master-control-hardened-mode)). Jeśli nie znajdzie takich danych, log NSClient pokazuje „*No records of an AAPS master found, only food is taken*” (nie znaleziono wpisów urządzenia pacjenta z AAPS, pobierana jest tylko żywność). Dzieje się tak, gdy Twoje dane zapisały inne aplikacje albo zostały zapisane przez stare API v1 Nightscout. Aby pobrać wszystko, co jest w Nightscout, umieść pusty plik o nazwie `full_sync_all` (bez rozszerzenia) w podfolderze `extra` katalogu AAPS (zwykle `AAPS/extra`) i uruchom **Pełna synchronizacja** jeszcze raz. **AAPS** używa tego pliku tylko do tej jednej pełnej synchronizacji, a potem go usuwa.

* Jeśli nadal masz błąd...

Sprawdź rozmiar swojej bazy danych w MongoDB (lub przez wtyczkę rozmiaru bazy danych w Nightscout). Jeśli używasz darmowego planu MongoDB, 496 MB oznacza, że baza jest pełna i trzeba ją wyczyścić. [Postępuj według tych instrukcji Nightscout, aby sprawdzić rozmiar bazy danych i usunąć dane](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Zanim usuniesz dane z bazy, a jeszcze tego nie zrobiłeś, rozważ przekazanie swoich danych AAPS do projektu Open Humans (do badań naukowych). Instrukcje są na stronie [Open Humans Uploader](../SupportingAaps/OpenHumans.md).