# Pompa insulinowa AP550

_Pompa insulinowa uAP 550S_

_Ta instrukcja opisuje, jak skonfigurować AAPS i pompę, jeśli używasz uAP 550S. Sterownik komunikuje się z pompą przez Bluetooth LE._

Pompa działa na zwykłych **bateriach AAA**.

(AP550-Insulin-Pump-pairing-pump)=
## Parowanie pompy

* Na ekranie głównym AAPS naciśnij menu (ikona z trzema kreskami) w lewym górnym rogu i przejdź do **Konfiguracja** (Config Builder).
* W sekcji pompy wybierz **AP550**. ![AAPS AP550 – Konfiguracja (Config Builder)](../images/AP550/configureBuilder.jpg)
* Otworzy się ekran przeglądu AP550. Dotknij karty połączenia z napisem **„Pompa insulinowa nie jest sparowana”**. Możesz też kliknąć przycisk na dole **„Sparuj”**

  ![AAPS AP550 – ekran przeglądu, pompa niesparowana](../images/AP550/unbound.jpg)

* Uruchomi się kreator parowania. Pompę możesz znaleźć na dwa sposoby:

  1. **Skanuj** — kreator przez 15 sekund szuka pomp w pobliżu i pokazuje je z nazwą i numerem seryjnym (numer seryjny pompy jest na naklejce z tyłu). Dotknij swojej pompy na liście.
  2. **Kod QR** — dotknij „Skanuj kod QR” i skieruj aparat na kod QR z **tyłu pompy**. Kod QR zawiera model i numer seryjny. Następnie AAPS szuka pompy, aż znajdzie tę z tym numerem seryjnym.

  ![Kreator parowania AP550, skanowanie](../images/AP550/pair.jpg)

* AAPS łączy się z pompą („Łączenie z Bluetooth...”).
* **Wpisz 6-cyfrowy kod parowania pokazany na pompie.** Musisz też potwierdzić kod na pompie. Działa to jak zwykłe parowanie Bluetooth, na przykład telefonu z radiem samochodowym. ![AP550 – wpisz kod parowania](../images/AP550/Enter_pairing_code.jpg)
* Jeśli kod jest błędny, możesz spróbować jeszcze raz. Po drugim błędnym kodzie połączenie zostanie przerwane i zaczniesz od nowa od kroku skanowania.
* Gdy parowanie się uda, zobaczysz „Pompa sparowana pomyślnie”. Naciśnij OK, aby wrócić do ekranu przeglądu.

## Obsługa pompy

Domyślne hasło do menu na pompie to **211**.


### Odblokowanie pompy

1. **Dotknij dwa razy koła na ekranie**, aby wybudzić ekran.
2. Dotknij **przycisku odblokowania**.
3. **Przesuń w górę**, aby odblokować. ![AP550 – odblokowanie pompy](../images/AP550/unlock_the_pump.jpg)

### Przyciski pompy

Tabela poniżej pokazuje najczęstsze przyciski na pompie AP550 i to, co robi każdy z nich. Jeden zrzut ekranu może pokazywać kilka przycisków naraz; wtedy obraz zajmuje kilka wierszy, a każdy przycisk ma własny wiersz z opisem.

<table>
  <tr>
    <th>Przycisk</th>
    <th>Opis</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="przyciski"></td>
    <td>1: Zatrzymanie podawania insuliny</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: baza</td></tr>
  <tr><td>4: Wymiana zestawu infuzyjnego</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="przyciski"></td>
    <td>1: Ustawienia</td>
  </tr>
  <tr><td>2: Historia</td></tr>
  <tr><td>3: Informacje o urządzeniu</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="menu bazy"></td>
    <td>1: Normalna dawka bazowa</td>
  </tr>
  <tr><td>2: Tymczasowa dawka bazowa</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="przyciski"></td>
    <td>1: Ustaw tymczasową dawkę bazową w procentach.</td>
  </tr>
  <tr><td>2: Ustaw tymczasową dawkę bazową jako wartość dawki</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="przyciski"></td>
    <td>1: Bolus ręczny</td>
  </tr>
  <tr><td>2: Zapisany bolus (preset)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="przyciski"></td>
    <td>1: Alarm</td>
  </tr>
  <tr><td>2: Czas</td></tr>
  <tr><td>3: Infuzja</td></tr>
  <tr><td>4: Łączność bezprzewodowa</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="przyciski"></td>
    <td>1: Ustawienia bolusa</td>
  </tr>
  <tr><td>2: Próg niskiego poziomu w zbiorniku</td></tr>
  <tr><td>3: Maks. baza</td></tr>
  <tr><td>4: Maks. bolus</td></tr>

</table>

### Wymiana zbiornika i zestawu infuzyjnego

Przycisk **Wymiana zestawu infuzyjnego** w menu głównym jest używany zawsze, gdy trzeba otworzyć linię podawania insuliny. Są dwie sytuacje:

* insulina w zbiorniku się skończyła i trzeba wymienić zbiornik na nowy:

  ![AP550 – wymiana zbiornika, kroki 1–3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 – wymiana zbiornika, kroki 4–6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 – wymiana zbiornika, kroki 7–9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 – wymiana zbiornika, kroki 10–12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 – wymiana zbiornika, kroki 13 i 14](../images/AP550/rewind_change_reservoir_5.jpg)

* trzeba wymienić zestaw infuzyjny (dren i kaniulę):

  ![AP550 – tylko napełnianie drenu, kroki 1–3](../images/AP550/prime_only_1.jpg)

  ![AP550 – tylko napełnianie drenu, kroki 4–6](../images/AP550/prime_only_2.jpg)

  ![AP550 – tylko napełnianie drenu, kroki 7–9](../images/AP550/prime_only_3.jpg)

  ![AP550 – tylko napełnianie drenu, kroki 10–12](../images/AP550/prime_only_4.jpg)


### Alarmy pompy

Pompa pokazuje ekran alarmu, gdy coś wymaga twojej uwagi. Obraz poniżej pokazuje alarmy tak, jak wyglądają na pompie, razem z przyciskami, które możesz nacisnąć. Każdy alarm jest wyjaśniony w tabeli.


<table>
  <tr>
    <th>Alarm</th>
    <th>Znaczenie / co zrobić</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmy pompy"></td>
    <td><strong>H1 Pump battery empty</strong> (bateria pompy wyczerpana) — baterie AAA są rozładowane. Wymień je natychmiast.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (usterka silnika pompy) — pompa wykryła usterkę silnika. Przestań używać pompy i skontaktuj się z dostawcą.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (insulina wyczerpana) — insulina się skończyła. Nie można dokończyć podawania.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (zatkanie) — dren lub kaniula są zatkane. Sprawdź zestaw infuzyjny i w razie potrzeby go wymień.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (brak zbiornika) — nie wykryto zbiornika.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (odłączenie drenu) — dren się odłączył. Podłącz ponownie lub wymień zestaw infuzyjny.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (słaba bateria) — baterie są prawie rozładowane. Wymień je wkrótce.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (za mało insuliny) — pozostała ilość insuliny jest poniżej progu alarmu.</td></tr>
</table>

### Komunikaty pompy

Oprócz alarmów pompa pokazuje też **komunikaty**: krótkie ekrany, które proszą o potwierdzenie czynności albo informują o stanie pompy. Tabela poniżej pokazuje każdy ekran komunikatu i wyjaśnia, co oznacza.


<table>
  <tr>
    <th>Komunikat</th><th>Znaczenie</th>
    <th>Komunikat</th><th>Znaczenie</th>
    <th>Komunikat</th><th>Znaczenie</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="komunikat 1"></td>
    <td>Urządzenie było wyłączone zbyt długo. Ustaw ponownie czas.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="komunikat 2"></td>
    <td>Wartość przekracza maksimum. Wpisz ją ponownie.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="komunikat 3"></td>
    <td>Podano ** U ** minut temu.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="komunikat 4"></td>
    <td>Dla tego bolusa można podać maksymalnie ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="komunikat 5"></td>
    <td>Osiągnięto 4-godzinny limit bolusa: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="komunikat 6"></td>
    <td>Osiągnięto dzienny limit bolusa: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="komunikat 7"></td>
    <td>Bolus przerwany. Sprawdź zapis w historii.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="komunikat 8"></td>
    <td>Nie można wznowić podawania przy obecnym alarmie.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="komunikat 9"></td>
    <td>Trwa bolus. Wymiana zestawu infuzyjnego jest niedozwolona.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="komunikat 10"></td>
    <td>Trwa tymczasowa dawka bazowa. Wymiana zestawu infuzyjnego jest niedozwolona.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="komunikat 11"></td>
    <td>Trwa bolus. Edycja jest niedozwolona.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="komunikat 12"></td>
    <td>Trwa tymczasowa dawka bazowa. Edycja jest niedozwolona.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="komunikat 13"></td>
    <td>Dawka wynosi 0. Nie można ustawić.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="komunikat 14"></td>
    <td>Podawanie wstrzymane. Przejdź do ekranu głównego, aby wznowić podawanie.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="komunikat 15"></td>
    <td>Całe podawanie jest wstrzymane. Edycja jest niedozwolona.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="komunikat 16"></td>
    <td>To nie jest nowa bateria.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="komunikat 17"></td>
    <td>Wymień baterię.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="komunikat 18"></td>
    <td>Ustaw ponownie czas.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="komunikat 19"></td>
    <td>Ustaw ponownie parametry pompy insulinowej.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="komunikat 20"></td>
    <td>Jest niedokończona operacja.</td>
  </tr>
</table>

## Ekran przeglądu

Ekran przeglądu AP550 pokazuje stan pompy:

* Karta połączenia u góry: dotknij jej, aby **połączyć** lub **rozłączyć**.
* Wiersze z informacjami: numer seryjny, bateria, ostatnie połączenie, dzienna liczba jednostek, zbiornik, podstawowa dawka bazowa, krok bazy, krok bolusa, firmware, maks. bolus, maks. baza.
* **Historia pompy** — bolusy, bazy tymczasowe, alarmy, napełnienia i inne. Ta historia pochodzi z samej pompy i zostaje w telefonie.
* **Zatrzymaj podawanie / Wznów podawanie** — wstrzymaj lub wznów pracę pompy. AAPS najpierw prosi o potwierdzenie.
* **Stan połączenia** — lista wcześniejszych połączeń i rozłączeń.
* **Włącz/wyłącz dźwięk pompy** — wycisz pompę lub włącz jej dźwięk. AAPS najpierw prosi o potwierdzenie.

## Ustawienia

Ustawienia pompy otworzysz przez Config Builder (koło zębate obok AP550):

* **Pokaż bazę w procentach** — pompa używa procentowych baz tymczasowych (10%–300%). Gdy ta opcja jest włączona, AAPS wysyła i pokazuje bazy tymczasowe w procentach zamiast w U/h.
* **Alert ryzyka hipoglikemii** — pompa ostrzega, gdy niska glikemia jest prawdopodobna w najbliższym czasie. AAPS sprawdza ryzyko raz dziennie i po każdym bolusie.
* **Rozparuj** — sterownik zapomina pompę.

## Limity bolusa

Pompa i sterownik ograniczają, ile insuliny można podać:

* Maksymalny pojedynczy bolus — ustawiany na pompie.
* **Limit sumy bolusów w ciągu 4 godzin** — 2× maks. bolus pompy.
* **Dzienny limit sumy bolusów** — 4× maks. bolus pompy.

AAPS blokuje bolus, który przekroczyłby jeden z tych limitów.

## Błędy i alarmy

### Błędy podczas podawania insuliny

Jeśli połączenie zostanie przerwane w trakcie bolusa (na przykład odejdziesz od telefonu), AAPS pokaże komunikat o utracie komunikacji z pompą i poprosi o **sprawdzenie na pompie, ile bolusa naprawdę podano**. Rzeczywista ilość zostanie odczytana z pompy przy następnym połączeniu.

### Kody błędów podawania

Gdy podawanie się nie uda, pompa zgłasza kod. Najważniejsze z nich:

| Kod | Znaczenie                                                       |
| --- | --------------------------------------------------------------- |
| 01  | Podawanie wstrzymane ręcznie                                    |
| 03  | Usterka silnika pompy                                           |
| 04  | Bateria pompy wyczerpana                                        |
| 05  | Osiągnięto dzienny limit dawki                                  |
| 06  | Zatkanie (blokada drenu pompy)                                  |
| 07  | Zbiornik w pompie jest pusty                                    |
| 08  | Odłączenie drenu                                                |
| 09  | Bolus powyżej maksimum pompy                                    |
| 10  | Słaba bateria — albo na pompie trwa już bolus / baza tymczasowa |
| 12  | Błąd komunikacji, połącz ponownie pompę                         |

### Problemy z połączeniem

Gdy AAPS próbuje połączyć się z pompą, co kilka minut przypomina:

1. Upewnij się, że pompa jest w zasięgu.
2. Upewnij się, że Bluetooth w pompie i w telefonie jest włączony.

Jeśli AAPS nie otrzymuje danych glikemii przez ponad 10 minut, pokazuje powiadomienie („AAPS utracił dane glikemii”), aby można było sprawdzić połączenie.

### Niezgodny profil bazy

Jeśli profil bazy w pompie nie zgadza się z profilem w AAPS, pompa zgłasza własną dawkę (na przykład „baza pompy: 0,80 U/h, ustaw ponownie profil”). Wyślij ponownie profil z AAPS.

## Rozparowanie i zmiana telefonu

* **Rozparuj** — w ustawieniach pompy naciśnij „Rozparuj” i potwierdź. Sterownik zapomina adres i numer seryjny pompy. Pompa pozostaje sparowana w ustawieniach Bluetooth Androida; jeśli chcesz, możesz ją tam też usunąć.
* **Sparuj inną pompę** — po prostu uruchom ponownie kreator parowania. Sparowanie nowej pompy zastępuje starą rejestrację, a historia starej pompy nie jest łączona z nową.
* **Zmiana telefonu** — rozparuj pompę na starym telefonie (albo po prostu sparuj ją ponownie), potem [wyeksportuj ustawienia](../Maintenance/ExportImportSettings.md) na starym telefonie, zainstaluj AAPS na nowym telefonie i [zaimportuj ustawienia](../Maintenance/ExportImportSettings.md). Jeśli połączenie nie wróci, sparuj pompę ponownie, jak opisano [powyżej](#AP550-Insulin-Pump-pairing-pump).

## Podróże między strefami czasowymi z AP550

AP550 nie obsługuje zmian czasu większych niż 24 godziny. Jeśli podróżujesz przez strefy czasowe, AAPS aktualizuje czas pompy przy następnym połączeniu po zmianie czasu w telefonie. Jeśli różnica przekracza 24 godziny, AAPS prosi najpierw o sprawdzenie czasu w telefonie i w pompie.

Pamiętaj, że przesunięcia czasu w pompie mogą powodować błędne wpisy bazy w historii pompy. Zobacz też [Podróże między strefami czasowymi z pompami](#timezone-traveling-with-pumps).