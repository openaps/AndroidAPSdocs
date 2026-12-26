# Nightscout

(Nightscout-security-considerations)=

## Kwestie bezpieczeństwa

Nightscout to serwer raportów i monitorowania dla **AAPS**: **AAPS** wysyła do niego Twoje dane, a Ty lub Twoi opiekunowie oglądacie je na stronie Nightscout albo w aplikacjach dla obserwujących. Przechowuje on Twoje dane medyczne, profile i leczenie, więc warto pomyśleć o zabezpieczeniu swojej strony Nightscout.

W **AAPS** 4 zdalne sterowanie nie odbywa się przez stronę Nightscout. Wpisy leczenia lub cele wpisane bezpośrednio w Nightscout **nie są stosowane** przez **AAPS** (zobacz [Co urządzenie pacjenta pobiera z Nightscout](#client-master-control-hardened-mode)). Zamiast tego zdalne polecenia przychodzą ze sparowanej aplikacji **AAPSClient** — zobacz [Sterowanie Master ↔ Client](#client-master-control).

Zachowaj największą ostrożność, jeśli używasz Nightscout jako źródła danych BG dla AAPS.

### Ustawienia Nightscout

Możesz zablokować publiczny dostęp do swojej strony Nightscout za pomocą [ról uwierzytelniania](https://nightscout.github.io/nightscout/security): udostępniaj swój adres URL tylko z tokenem `readable`, nigdy z tokenem `admin`.

`API_SECRET` Nightscout to główne hasło do Twojej strony: nie udostępniaj go publicznie.

(Nightscout-aaps-settings)=

### Ustawienia AAPS

Od **AAPS** 4.0.2 nie ma ustawień określających, co **AAPS** wysyła do Nightscout ani co z niego pobiera:

* **AAPS** wysyła do Nightscout wszystkie swoje dane, także BG. Jeśli Nightscout jest Twoim źródłem BG, BG nie jest wysyłana ponownie.
* **AAPS** pobiera z Nightscout tylko BG (gdy Nightscout jest Twoim źródłem BG), listę żywności oraz dane z **Pełnej synchronizacji** (tylko to, co zapisało urządzenie pacjenta (master) z **AAPS**). Zmiany profilu, wpisy leczenia i cele tymczasowe wprowadzone w Nightscout nie są używane.

Szczegóły znajdziesz w sekcji [Co urządzenie pacjenta pobiera z Nightscout](#client-master-control-hardened-mode).

### Dalsze ustawienia bezpieczeństwa

Aktualizuj swój telefon, jak opisano w części [Najpierw bezpieczeństwo](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Ręczna konfiguracja Nightscout

Zakładamy, że masz już stronę Nightscout. Jeśli nie, zobacz stronę [Nightscout](http://nightscout.github.io/nightscout/new_user/) z pełną instrukcją konfiguracji. Poniższe instrukcje to ustawienia, które musisz też dodać do swojej strony Nightscout. Twoja strona Nightscout musi mieć co najmniej wersję 15.0.9 (dla **AAPS** 4.0.2 i nowszych), więc sprawdź, czy używasz [najnowszej wersji](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version). W przeciwnym razie aplikacja AAPS pokaże komunikat o błędzie.

* [Edytuj swoje zmienne](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Dodaj lub edytuj zmienne w następujący sposób:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Możesz ustawić różne alarmy do [monitorowania pompy](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring), szczególnie zalecany jest alarm % baterii: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Zapisz zmiany. Twoja strona Nightscout powinna teraz pozwalać na wyświetlanie „pigułek” (pills). Możesz wymusić ich domyślne wyświetlanie, dodając je do `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![„Pigułki” Nightscout (pills)](../images/nightscout1.png)

## Nightscout jako płatna usługa SaaS (Software as a Service, oprogramowanie jako usługa)

Ustaw zmienne w interfejsie internetowym dostawcy. W razie potrzeby skontaktuj się z pomocą techniczną dostawcy.