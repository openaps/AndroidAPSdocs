(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Wskazówki dotyczące rozwiązywania problemów z NSClient

NSClient potrzebuje stabilnego połączenia z Nightscout. Niestabilne połączenie powoduje błędy synchronizacji i duże zużycie danych.

Jeśli nikt nie obserwuje Cię w Nightscout, możesz wstrzymać NSClient, aby oszczędzać baterię. Możesz też ustawić NSClient tak, aby łączył się tylko przez Wi-Fi i/lub podczas ładowania.

* Jak rozpoznać niestabilne połączenie?

Otwórz ekran NSClient (**Konfiguracja** > **Komunikacja** > **NSClientV3** > **Otwórz wtyczkę**) i obserwuj **Status** oraz log. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Jeśli widzisz wiele ponownych połączeń, jest problem.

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
    Websockety są **obowiązkowe** do zdalnego sterowania z **AAPSClient**, na obu telefonach. The main phone uses one only while **Allow client control** is on. Jeśli połączenie websocket ciągle się zrywa, zdalne sterowanie nie działa. Synchronizacja danych nadal działa, ale wolniej. Twój serwer Nightscout musi obsługiwać websockety.

* Brak odczytów BG z Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Jeśli nadal masz błąd...

Sprawdź rozmiar swojej bazy danych w MongoDB (lub przez wtyczkę rozmiaru bazy danych w Nightscout). Jeśli używasz darmowego planu MongoDB, 496 MB oznacza, że baza jest pełna i trzeba ją wyczyścić. [Postępuj według tych instrukcji Nightscout, aby sprawdzić rozmiar bazy danych i usunąć dane](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Zanim usuniesz dane z bazy, a jeszcze tego nie zrobiłeś, rozważ przekazanie swoich danych AAPS do projektu Open Humans (do badań naukowych). Instrukcje są na stronie [Open Humans Uploader](../SupportingAaps/OpenHumans.md).