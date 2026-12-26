(scenes)=
# Sceny (ustawienia dla sytuacji)

**Scena** to nazwany zestaw ustawień, który wykonuje **kilka akcji naraz** — na przykład zestaw *Sen*, *Ćwiczenia* lub *Choroba*, który jednym dotknięciem zmienia profil, ustawia cel tymczasowy, włącza lub wyłącza SMB i dodaje wpis w portalu opieki, opcjonalnie na ustalony czas.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Czym jest scena

Zamiast zmieniać kilka rzeczy ręcznie za każdym razem, gdy powtarza się ta sama sytuacja, ustawiasz je raz jako scenę i aktywujesz ją jednym dotknięciem. Scena może łączyć dowolne z tych akcji:

- **Zmiana profilu** — przełącza profil i/lub zmienia go o procent (np. 70%).
- **Cel tymczasowy** — ustawia cel tymczasowy (np. *Aktywność*, *Wkrótce posiłek* lub własną wartość).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Tryb pętli** — zmienia tryb pracy (np. na bardziej ostrożny tryb).
- **Wpis w portalu opieki** — zapisuje zdarzenie (np. *Ćwiczenia*, *Choroba*), aby było widoczne na wykresie i w Nightscout.

Scena ma też **czas trwania** — stały czas (minuty/godziny/dni) albo *Bezterminowo (ręczne zakończenie)* — oraz **akcję końcową**, która wykonuje się po jej zakończeniu: jest to **powiadomienie** albo scena może **przejść** w inną scenę (na przykład *Choroba → Ćwiczenia*).

---

## Zarządzanie scenami

Otwórz **Zarządzaj → Sceny**, aby przeglądać, tworzyć, edytować, włączać/wyłączać sceny i zmieniać ich kolejność.

![Ekran zarządzania scenami](../images/v4/Scenes/scenes_list.png)

Każda karta sceny pokazuje:

- **pole wyboru** do włączania/wyłączania sceny,
- **ikonę** i **nazwę**,
- podsumowanie — *„Akcje: N, czas trwania”* oraz **→ następną scenę**, jeśli scena przechodzi w inną,
- oraz trzy przyciski: **▶ aktywuj**, **✏️ edytuj**, **🗑️ usuń**.

Dotknij przycisku **+**, aby utworzyć nową scenę.

---

## Tworzenie lub edycja sceny

### Zacznij od szablonu

Aby **utworzyć** scenę, dotknij przycisku **+** na ekranie Sceny. Pierwszy krok to **Zacznij od szablonu**: wybierz gotową scenę dla częstej sytuacji — *Ćwiczenia*, *Choroba*, *Choroba — wymioty*, *Sen*, *Noc po treningu*, *Przed posiłkiem*, *Alkohol*, *Prowadzenie pojazdu*, *Kąpiel*, *Faza lutealna*, *Upał*, *Zabieg medyczny* — albo zacznij od sceny *Pusta*. Każdy szablon **wstępnie wypełnia zalecane akcje**, a w kolejnych krokach możesz wszystko zmienić. Na przykład szablon *Sen* trwa 8 godzin i ustawia cel tymczasowy: wybiera Twój preset celu tymczasowego *Niestandardowe*, jeśli go masz, a w przeciwnym razie wybierasz preset w kroku *Cel tymczasowy*.

![„Zacznij od szablonu” — wybierz punkt startowy](../images/v4/Scenes/templates_picker.png)

Po wybraniu szablonu zobaczysz wyjaśnienie jego celu — *kiedy* i *dlaczego* go używać — zanim przejdziesz dalej:

![Wyjaśnienie szablonu](../images/v4/Scenes/template_explanation.png)

### Przejdź przez kolejne akcje

Reszta edytora to krótki kreator **krok po kroku**. Każdy krok to jeden typ akcji z przełącznikiem *„Uwzględnij … w scenie”* — włącz go tylko dla akcji, które ta scena ma wykonać, a resztę zostaw wyłączoną.

![Edytor sceny — krok Zmiana profilu](../images/v4/Scenes/scene_editor.png)

Przechodź przez kroki przyciskami **Dalej**/**Wstecz**: *Zmiana profilu*, *Cel tymczasowy*, *SMB*, *Tryb pętli*, *Wpis w portalu opieki*, potem **czas trwania**, **akcja końcowa** (powiadomienie lub przejście w inną scenę), a na końcu **nazwa i ikona** sceny. Na koniec zapisz scenę. (Aby **edytować** istniejącą scenę, dotknij jej przycisku **✏️** — przejdziesz od razu do tych kroków).

Każdy krok zaczyna się od krótkiego wyjaśnienia, co robi dana akcja. Kroki wyglądają tak, tutaj z szablonem *Ćwiczenia*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Krok Cel tymczasowy](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — włącz lub wyłącz SMB, gdy scena jest aktywna:

![Krok SMB](../images/v4/Scenes/scene_editor_step4.png)

**Tryb pracy** — opcjonalnie zmień tryb pętli:

![Krok Tryb pracy](../images/v4/Scenes/scene_editor_step5.png)

**Portal opieki** — typ zdarzenia i notatka do zapisania:

![Krok Portal opieki](../images/v4/Scenes/scene_editor_step6.png)

**Czas trwania** — jak długo scena jest aktywna; 0 oznacza: do czasu, aż sam ją zakończysz:

![Krok Czas trwania](../images/v4/Scenes/scene_editor_step7.png)

**Następna scena** — opcjonalnie scena, która zaczyna się po zakończeniu tej:

![Krok Następna scena](../images/v4/Scenes/scene_editor_followup.png)

**Scena** — nazwa i ikona. Naciśnij **Zakończ**, aby zapisać:

![Krok nazwa i ikona](../images/v4/Scenes/scene_editor_step9.png)

---

## Aktywacja sceny

Aktywuj scenę z listy **Sceny** (przycisk **▶**) albo z pozycji **Sceny** na dolnym pasku nawigacji. W panelu **Sceny** na dolnym pasku nawigacji każda scena pokazuje to samo podsumowanie co na liście scen, a **ołówek** na górze panelu otwiera **Zarządzaj → Sceny**, gdzie tworzysz lub edytujesz swoje sceny.

![Panel Sceny na dolnym pasku nawigacji](../images/v4/Scenes/scenes_sheet.png)

Jeśli włączona jest [ochrona bolusa](#Preferences-protection), **AAPS** prosi o nią przed rozpoczęciem lub zakończeniem sceny. Do zmiany sceny potrzebna jest natomiast [ochrona ustawień](#Preferences-settings-protection).

Zanim cokolwiek zostanie wykonane, zobaczysz **potwierdzenie** z dokładną listą tego, co zrobi scena, więc możesz to sprawdzić:

![Potwierdzenie aktywacji sceny z listą akcji](../images/v4/Scenes/scene_confirmation.png)

Jeśli scena przechodzi w inną, potwierdzenie kończy się znakiem **→** i nazwą następnej sceny, tak samo jak na liście scen.

Gdy uruchamiasz scenę z pozycji **Sceny** na dolnym pasku nawigacji, potwierdzenie jest prostszym oknem z tą samą listą akcji. Naciśnij **OK**, aby aktywować:

![Potwierdzenie sceny po uruchomieniu z dolnego paska nawigacji](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Po potwierdzeniu akcje są wykonywane, a **aktywna scena** jest pokazana na górze ekranu głównego z przyciskiem **Zakończ scenę**. Jeśli scena przechodzi w inną, baner pokazuje też nazwę następnej sceny:

![Baner aktywnej sceny na ekranie głównym z przyciskiem Zakończ scenę](../images/v4/Scenes/scene_active_banner.png)

Akcje sceny działają, dopóki:

- nie skończy się jej **czas trwania** (wykonuje się wtedy **akcja końcowa** — powiadomienie lub przejście do następnej sceny) albo
- nie dotkniesz **Zakończ scenę**, aby zakończyć ją ręcznie. Jeśli scena przechodzi w inną, masz dwie możliwości: **Pomiń i przejdź do** następnej sceny (aktywna scena się kończy, a następna zaczyna się od razu) albo **Zakończ scenę** (aktywna scena się kończy, a następna się nie zaczyna).

Scena bez następnej sceny prosi tylko o potwierdzenie:

![Okno Zakończ scenę](../images/v4/Scenes/scene_end_dialog.png)

Zakończenie sceny **cofa** zmiany, które zrobiła (na przykład zmianę profilu i cel tymczasowy, które uruchomiła). Okno **Zakończ scenę** pokazuje, co zostanie cofnięte, np. *Anuluj cel tymczasowy*, *Cofnij zmianę profilu*, *Ponownie włącz SMB* lub *Anuluj aktywne nadpisanie trybu*. Wpisy w portalu opieki utworzone przez scenę pozostają: okno pokazuje wtedy *Wpisy z portalu opieki nie zostaną cofnięte*. Potwierdzenie pyta *Czy na pewno zakończyć scenę „...” i cofnąć zmiany?* i wymienia, co zostanie cofnięte, jeden wiersz na każdą zmianę: na przykład *Anuluj cel tymczasowy*, *Cofnij zmianę profilu*, *Ponownie włącz SMB* lub *Anuluj aktywne nadpisanie trybu*. Wpisy w portalu opieki pozostają: lista kończy się wtedy wierszem *Wpisy z portalu opieki nie zostaną cofnięte*. Dostajesz to samo potwierdzenie niezależnie od tego, czy kończysz scenę z banera na ekranie głównym, czy z ekranu Sceny.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Panel Sceny, gdy scena jest aktywna](../images/v4/Scenes/scenes_sheet_active.png)

Gdy czas trwania sam się skończy, zmiany są od razu cofane, a baner zmienia się na **Scena zakończona** z przyciskiem **Zamknij**. Zamknięcie usuwa tylko baner z ekranu — sama scena już się skończyła, więc reguły automatyzacji i następna scena działają dalej i nie czekają na to.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## Uruchamianie scen z automatyzacji

Nie musisz uruchamiać sceny ręcznie — może to za Ciebie zrobić **Automatyzacja**. Gdy dodajesz akcję do reguły automatyzacji (**Zarządzaj → Automatyzacja**), lista akcji ma kategorię **Sceny**:

- **Uruchom scenę** — aktywuje scenę, gdy spełnią się wyzwalacze reguły (na przykład o ustalonej godzinie, gdy dotrzesz w jakieś miejsce albo gdy glukoza przekroczy próg).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Włącz scenę** / **Wyłącz scenę** — sprawia, że scena jest dostępna (lub niedostępna), bez jej aktywowania.

![Akcje „Sceny” na liście akcji automatyzacji](../images/v4/Scenes/automation_scene_action.png)

Automatyzacja może też **reagować na** scenę: lista wyzwalaczy zawiera wyzwalacz **Scena**, więc reguła może działać tylko wtedy, gdy aktywna jest określona scena. Razem z **akcją końcową** sceny (cofnięcie, powiadomienie lub przejście w inną scenę) pozwala to scenom zaczynać się, następować po sobie i kończyć automatycznie.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Sceny z Master/Client i zegarkiem

**Aktualnie aktywna scena jest synchronizowana** na wszystkich sparowanych urządzeniach — aktywuj ją na jednym telefonie, a pozostałe też ją pokażą.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Zobacz [Sterowanie Master ↔ Client](../RemoteFeatures/ClientMasterControl.md), aby dowiedzieć się, jak to działa.

(scenes-from-watch)=
### Ze smartwatcha z Wear OS

Sceny są dostępne na **zegarku z Wear OS** jako **kafelek Scena**. Przewiń do kafelka **Scena** w karuzeli kafelków zegarka (jeśli go tam jeszcze nie ma, najpierw dodaj go z listy kafelków karuzeli) i dotknij sceny, którą chcesz uruchomić:

![Kafelek Scena na zegarku z Wear OS](../images/v4/Scenes/scene_watch_tile.png)

Kafelek ma cztery miejsca. Domyślnie każde miejsce wypełnia się **automatycznie** kolejną z Twoich włączonych scen, w kolejności z telefonu. Aby wybrać samodzielnie, **przytrzymaj kafelek** i otwórz jego ustawienia: dla każdego z czterech miejsc możesz zostawić **Automatyczna**, przypiąć **konkretną scenę** albo wybrać **Brak**, aby zostawić miejsce puste. Miejsce przypięte do sceny, która została potem usunięta lub wyłączona, pokazuje **Niedostępna** — wybierz dla niego inną scenę.

Zegarek pokazuje wtedy potwierdzenie — dotknij **✓**, aby aktywować, albo przesuń palcem wstecz, aby anulować:

![Potwierdzenie sceny na zegarku](../images/v4/Scenes/scene_watch_confirm.png)

Tak samo jak w przypadku urządzenia opiekuna, **urządzenie pacjenta przygotowuje potwierdzenie i wykonuje scenę**; zegarek tylko przekazuje prośbę (przez telefon opiekuna, jeśli zegarek jest sparowany z urządzeniem opiekuna).

Gdy scena działa — albo jej baner **Scena zakończona** jest jeszcze widoczny na telefonie — kafelek pokazuje przycisk **Zakończ** z nazwą sceny pod spodem. Dotknij go, aby zakończyć aktywną scenę albo usunąć pozostały baner — prosto z nadgarstka.

Jeśli działająca scena przechodzi w inną, kafelek pokazuje też przycisk **Pomiń** z nazwą następnej sceny pod spodem. To te same dwie możliwości co na telefonie:

- **Zakończ** — aktywna scena się kończy. Potwierdzenie informuje, że następna scena się nie zacznie.
- **Pomiń** — aktywna scena się kończy, a następna scena zaczyna się od razu. Potwierdzenie pokazuje nazwy obu scen.

[Ekran Status pętli](#WearOsSmartwatch-loop-status) na zegarku też pokazuje aktywną scenę, pozostały czas i następną scenę.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
