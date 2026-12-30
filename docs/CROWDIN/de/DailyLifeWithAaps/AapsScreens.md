# AAPS-Bildschirme

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)=

(AapsScreens-the-homescreen)=

## Der Startbildschirm

![Main screen](../images/main/Home_Homescreen.png)

Wenn Du **AAPS** öffnest, ist dies die erste Ansicht. Sie enthält die meisten der täglich benötigten Informationen.

### Abschnitt A - Obere Leiste

* Das **Menü** (☰) links öffnet die Navigationsleiste mit **Behandlungsverlauf**, **Historie**, **Statistiken**, **Profil-Helfer**, **Wartung**, **Einrichtungsassistent**, **Konfiguration** und mehr.
* Die **Suchleiste** findet Einstellungen, Dialoge und Dokumentation – fang einfach an zu tippen (siehe [Globale Suche](../DailyLifeWithAaps/GlobalSearch.md)).
* Das Symbol **Einstellungen** (Zahnrad) rechts öffnet alle [Einstellungen](../SettingUpAaps/Preferences.md).

Die obere Leiste ist zu sehen, wenn **AAPS** startet. Danach wird sie ausgeblendet, damit mehr Platz für Deinen BZ und die Diagramme bleibt:

* **Nach unten ziehen** am oberen Bildschirmrand zeigt sie wieder an, **nach oben schieben** blendet sie aus. Sie bleibt sichtbar, solange eine Suche geöffnet ist.
* Solange sie ausgeblendet ist, bleibt links von der Profil-Pille ein kleiner **Menü**-Knopf (☰) und rechts von ihr ein kleiner **Einstellungen**-Knopf (Zahnrad). Tippe auf den Menü-Knopf, um das Menü zu öffnen: Die obere Leiste erscheint wieder hinter dem Menü. So ist die Suche da, wenn Du das Menü schließt.
* Das Menü öffnet sich nur über die Menü-Schaltfläche. Wischen vom linken Bildschirmrand öffnet es nicht. So kannst Du das Diagramm in der Zeit zurückziehen, ohne das Menü versehentlich zu öffnen.

Auf einem hochkant gehaltenen Smartphone bleiben Dein BZ, die Werte daneben, die [AAPSClient](../RemoteFeatures/AapsClient.md)-Statuskarte und die [Statusanzeigen](#aaps-screens-status-lights) oben auf dem Bildschirm. Nur die Diagramme scrollen darunter.

Im Querformat oder in einem kleinen Fenster (geteilter Bildschirm) wird auch die obere Leiste nach einer Weile von selbst ausgeblendet. Ziehe oben in einer Spalte nach unten, um sie wieder anzuzeigen.

(aaps-screens-profile--target)=

### Abschnitt B - Statusbereich

Der Statusbereich ist der obere Teil des Startbildschirms:

* Die **Profil-Pille** ganz oben zeigt den [AAPS-Modus](#AapsScreens-loop-status) und Dein [aktuelles Profil](#aaps-screens-current-profile).
* Der **BZ-Kreis** zeigt Deinen letzten BZ-Wert. Um seine linke Seite ist der AAPS-Modus gezeichnet.
* Neben dem BZ stehen **IOB** und **COB** als große Zahlen.
* Darunter zeigen kleinere Chips, was der Loop gerade mit dem [Insulin jetzt](#aaps-screens-iob-cob-basal-sens) macht, das [Ziel](#aaps-screens-target) und die [Empfindlichkeit](#aaps-screens-iob-cob-basal-sens).

Auf einem schmalen Bildschirm oder mit großer Systemschrift rücken IOB, COB und die Chips unter den BZ-Kreis. Die Chips behalten immer ihren ganzen Text: Wenn sie nicht neben den BZ passen, rücken sie in die Zeile darunter.

#### Aktueller Blutzucker

Der letzte Glukosewert Deines CGM wird im großen Kreis links angezeigt, zusammen mit der Differenz zum vorherigen Wert (Delta) und dem Alter des Werts. Wenn der Messwert zu alt ist, ist der BZ-Wert durchgestrichen.

Der Ring um den Wert zeigt den Trend: Er läuft in der Richtung, in die sich der BZ bewegt, zu einer Spitze aus. Ein schneller Anstieg oder Abfall (Doppel- oder Dreifachpfeil) wird mit zwei Linien gezeichnet.

Wenn ein neuer Wert ankommt, wächst ein dünner grauer Ring im BZ-Ring von oben im Uhrzeigersinn, während **AAPS** rechnet. Wenn er vollständig ist, sind IOB, COB und die Vorhersagen mit diesem Wert auf dem aktuellen Stand.

Die Farbe des Glukosewertes zeigt wie sich der Wert zum definierten [Zielbereich](#Preferences-range-for-visualization) verhält.

* grün = innerhalb des Bereichs
* rot = unterhalb des Zielbereichs
* gelb = oberhalb des Zielbereichs

![BG circle in range, green](../images/main/Home_Delta.png) ![BG circle above range, yellow](../images/main/Home_Delta_high.png) ![BG circle below range, red](../images/main/Home_Delta_low.png)

(loop-status)=

(AapsScreens-loop-status)=

#### Loop Status

![Loop Status](../images/main/main_loop_status.png)

Der AAPS-Modus des Loops wird an zwei Stellen angezeigt:

* **Um den BZ-Kreis**: Ein Pfeil aus Strichen läuft an der linken Seite des Kreises nach oben, in der Farbe des Modus. Wenn der Loop nicht läuft (pausiert, Pumpe getrennt oder deaktiviert), ersetzt ein Pausenzeichen die Pfeilspitze. Während **AAPS** nach einem neuen Messwert rechnet, wandert ein Licht den Pfeil entlang.
* **Am Anfang der Profil-Pille**: Im [Closed Loop](#KeyAapsFeatures-ClosedLoop) zeigt die Pille nur Dein Profil, weil der BZ-Kreis den Loop schon zeigt. In jedem anderen Modus siehst Du den Namen des Modus, seine Restzeit, falls er eine hat, und eine [Szenen](../DailyLifeWithAaps/Scenes.md)-Markierung, falls eine Szene ihn gestartet hat. Ein pausierter Loop oder eine getrennte Pumpe wird auf farbigem Hintergrund angezeigt.

Die Farben der AAPS-Modi:

1. Grün = [Closed Loop](#KeyAapsFeatures-ClosedLoop), Loop läuft
2. Lila = [Unterbrechung bei niedrigem BZ (LGS)](#KeyAapsFeatures-LGS)
3. Blau = [Open Loop](#KeyAapsFeatures-OpenLoop)
4. Rot = Loop deaktiviert (dauerhaft außer Betrieb)
5. Rot, mit Pausenzeichen = Loop pausiert (vorübergehend angehalten, aber Basalinsulin wird abgegeben) - die Restzeit steht in der Pille
6. Grau, mit Pausenzeichen = Pumpe getrennt (vorübergehend gar keine Insulinabgabe) - die Restzeit steht in der Pille

(aaps-screens-smb-triangle)=

{bdg-info}`AAPS 4.0.2+` Im Closed Loop zeigt ein kleines Dreieck am unteren Ende des Pfeils um den BZ-Kreis den Zustand von [SMB](#Open-APS-features-super-micro-bolus-smb). Es ist dasselbe Dreieck wie bei den SMBs im Diagramm:

* **gefülltes** Dreieck: SMB ist eingeschaltet, und der letzte Loop-Durchlauf hat ihn erlaubt. Das Dreieck ist auch dann gefüllt, wenn der Loop keinen SMB abgegeben hat, weil kein Insulin nötig war.
* **nur umrandetes** Dreieck: SMB ist in Deinen Einstellungen eingeschaltet, aber der letzte Loop-Durchlauf hat ihn nicht erlaubt
* **kein** Dreieck: SMB ist ausgeschaltet, oder der Algorithmus hat keinen SMB (AMA)

Das Dreieck zeigt, was der letzte Loop-Durchlauf entschieden hat. Es kann sich also mit jedem Durchlauf ändern. Das sind Beispiele dafür, warum ein Loop-Durchlauf keinen SMB erlaubt:

* ein hohes temporäres Ziel, während [SMB bei hohen temporärem Zielen aktivieren](#Open-APS-features-enable-smb-with-high-temp-targets) ausgeschaltet ist
* keine der Einstellungen **SMB aktivieren** trifft gerade zu, zum Beispiel gibt es keine aktiven Kohlenhydrate (COB), während [SMB immer aktivieren](#Open-APS-features-enable-smb-always) ausgeschaltet ist
* Dein Glukosewert ist niedrig, oder die Vorhersage geht zu tief
* Dein Glukosewert steigt sehr schnell, um mehr als 20% seines Wertes in 5 Minuten
* ein Ziel (Objective) ist noch nicht erreicht, oder die Pumpe kann keine SMBs abgeben

Das Dreieck ist auch dann nur umrandet, wenn der Loop in den letzten 10 Minuten nicht gelaufen ist. Ein gekoppelter **AAPSClient** und das [Zifferblatt Übersicht](#wearos-overview-watchface) zeigen dasselbe Dreieck wie das Haupt-Smartphone.

Tippe auf den **BZ-Kreis** oder auf den AAPS-Modus am Anfang der Pille, um den Loop-Dialog zu öffnen. Was der Dialog anbietet, hängt vom aktuellen Zustand ab:

* Solange der Loop **läuft** (Closed Loop, Open Loop oder LGS), kannst Du den AAPS-Modus wechseln (Closed Loop, Unterbrechung bei niedrigem BZ, Open Loop oder Loop deaktivieren), den Loop für eine gewählte Dauer **pausieren** oder die Pumpe **trennen**.
* Ist der Loop **deaktiviert**, kannst Du ihn wieder einschalten, indem Du einen AAPS-Modus wählst, oder die Pumpe trennen.
* Ist der Loop **pausiert**, kannst Du ihn **fortsetzen**, die Pumpe trennen oder unter **Loop pausieren** eine neue Dauer wählen, um die Pause zu verlängern.
* Ist die Pumpe **getrennt**, kannst Du sie **erneut verbinden** oder unter **Pumpe trennen** eine neue Dauer wählen, um die Trennung zu verlängern.

Verlängerst Du eine Pause oder eine Trennung, **beginnt die neue Dauer jetzt**: Sie ersetzt die verbleibende Zeit und wird nicht dazugezählt. Du musst vorher weder fortsetzen noch erneut verbinden.

Der Dialog, wenn der Loop als Closed Loop läuft:

![Loop dialog in closed loop](../images/loop/loop_dialog_closed_loop.png)

Der Dialog bei pausiertem Loop, mit **Loop fortsetzen** und den Zeiten, um die Pause zu verlängern:

![Loop dialog while the loop is suspended](../images/loop/loop_dialog_suspended.png)

Der Dialog bei getrennter Pumpe, mit **Pumpe erneut verbinden** und den Zeiten, um die Trennung zu verlängern:

![Loop dialog while the pump is disconnected](../images/loop/loop_dialog_disconnected.png)

Bei Unterbrechung bei niedrigem BZ, im Open Loop und bei deaktiviertem Loop unterscheidet sich der Dialog nur in den angebotenen AAPS-Modi:

![Loop dialog in Low Glucose Suspend](../images/loop/loop_dialog_lgs.png)

![Loop dialog in open loop](../images/loop/loop_dialog_open_loop.png)

![Loop dialog while the loop is disabled](../images/loop/loop_dialog_disabled.png)

So sieht der Startbildschirm in jedem Modus aus. Das Farbband oben im Diagramm wechselt zum Zeitpunkt der Umschaltung.

Unterbrechung bei niedrigem BZ:

![Main screen in Low Glucose Suspend](../images/main/main_screen_loop_lgs.png)

Open Loop:

![Main screen in open loop](../images/main/main_screen_loop_open.png)

Loop deaktiviert:

![Main screen with the loop disabled](../images/main/main_screen_loop_disabled.png)

Loop pausiert — die Restzeit steht in der Pille:

![Main screen with the loop suspended](../images/main/main_screen_loop_suspended.png)

Pumpe getrennt — die Restzeit steht in der Pille. Die Knöpfe für Behandlungen bleiben in der Schnellstart-Leiste. So kannst Du weiterhin mit einem Pen gegebenes Insulin oder Kohlenhydrate eintragen:

![Main screen with the pump disconnected](../images/main/main_screen_pump_disconnected.png)

Nach jeder Auswahl ist eine Bestätigung nötig.

```{warning}
**Alarm: Die Pumpe hat die temporäre Null-Basalrate nicht akzeptiert**

Solange die Pumpe getrennt ist, behält **AAPS** eine temporäre Basalrate von null auf der Pumpe und setzt sie erneut, wenn sie fehlt. Klappt das nach 10 Minuten immer noch nicht, löst **AAPS** einen dringenden Alarm aus: *„Die Pumpe hat die temporäre Null-Basalrate nicht akzeptiert. Möglicherweise wird weiterhin Basalinsulin abgegeben. Überprüfe die Pumpe.“* Der Alarm wiederholt sich alle 15 Minuten, bis die temporäre Basalrate von null gesetzt ist oder die Trennung endet. Wenn Du ihn siehst, prüfe Deine Pumpe: Sie gibt möglicherweise Basalinsulin ab, obwohl **AAPS** sie als getrennt anzeigt.
```

Hinweis: Welche Modi angeboten werden, hängt von Deinem Fortschritt bei den [Zielen](../SettingUpAaps/CompletingTheObjectives.md) ab – Closed Loop und LGS werden erst verfügbar, wenn Du die entsprechenden Ziele abgeschlossen hast.

(aaps-screens-bg-warning-sign)=

#### BZ-Warnzeichen

Erkennt **AAPS** ein Problem mit den empfangenen BZ-Werten, erscheint in der unteren Leiste des Startbildschirms eine Verknüpfung zu Deiner BZ-Quelle (nach ihr benannt, zum Beispiel **xDrip+ BG**) mit einem roten Warnzeichen. Tippe darauf, um den [Bildschirm der BZ-Quelle](#aaps-screens-bg-source) zu öffnen.

##### Doppelte BZ-Daten

Das rote Warnzeichen bedeutet, dass Du sofort aktiv werden solltest: Du bekommst **doppelte BZ-Daten**, die den Loop daran hindern, seine Arbeit richtig zu machen. Aus doppelten Werten kann **AAPS** den BZ-Verlauf nicht zuverlässig berechnen und korrigiert deshalb nicht mehr.

War Dein Loop geschlossen, schaltet **AAPS** ihn in den Modus [Unterbrechung bei niedrigem BZ (LGS)](#KeyAapsFeatures-LGS): Der Pfeil um den BZ-Kreis wird lila und die Pille zeigt **LGS**.

![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)

Tippe auf den BZ-Kreis: Die Karte **Beschränkungen** ganz oben nennt Dir den Grund: „BgQualityCheck: LGS-Modus wegen doppelter Werte in der BZ-Quelle“.

![Running mode dialog: LGS due to doubled values](../images/main/bg_doubled_constraint.png)

```{note}
**Dein Loop läuft im Modus Unterbrechung bei niedrigem BZ**

Dein Loop läuft weiter, aber nur, um Dich vor Unterzuckerungen zu schützen: **AAPS** kann Deine Basalrate weiterhin senken oder aussetzen, gibt aber kein Korrekturinsulin, bis Du das Problem behoben hast!
```

Du musst herausfinden, warum Du doppelte Glukosewert-Daten erhältst:

* Ist die Dexcom-Bridge auf Deiner Nightscout-Seite aktiviert? Deaktiviere die Bridge, indem Du in das Administrations-Menü Deiner Nightscout-Instanz gehst, bearbeite die „enable“-Variable und entferne dort den „bridge“-Teil. (Für Heroku [findest Du die Details hier](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Laden mehrere Quellen Deine Glukosewerte zu Nightscout hoch? **AAPS** lädt Deinen BZ immer hoch. Aktiviere den Upload deshalb nicht in xDrip oder in anderen Apps.
* Hast Du Follower, die Deine Glukosewerte erhalten und sie erneut auf Deine Nightscout-Seite hochladen?

Um die Warnung sofort zu entfernen und Deinen Loop wieder korrigieren zu lassen, lösche die doppelten Einträge im Bildschirm der BZ-Quelle: Tippe auf die Verknüpfung in der unteren Leiste. Der doppelte Wert ist rot hervorgehoben. Drücke lange auf einen Wert, um die Auswahl zu starten, hake die doppelten Werte an und tippe oben rechts auf das Papierkorb-Symbol.

![BG source screen: duplicates selected for deletion](../images/main/bg_source_delete_duplicates.png)

Wenn es jedoch viele Duplikate gibt, könnte es einfacher sein,

* [Sichere Deine Einstellungen](../Maintenance/ExportImportSettings.md),
* setze deine Datenbank im Wartungsmenü zurück und
* [importiere Deine Einstellungen](../Maintenance/ExportImportSettings.md) erneut

```{important}
**Schalte selbst zurück auf Closed Loop**

**AAPS** kehrt nicht von selbst zum **Closed Loop** zurück, wenn die doppelten Werte weg sind. Tippe auf dem Startbildschirm auf den BZ-Kreis und wähle wieder **Closed Loop**.
```

##### Gleichbleibende BZ-Daten

Bei manchen BZ-Quellen (Libre 1, AiDEX, Glutec, Medtronic und Quellen, die ihren Sensortyp nicht melden) prüft **AAPS** auch, ob sich die Werte nicht verändern: Hat sich Dein BZ 45 Minuten lang um weniger als 2 mg/dl (0,1 mmol/l) verändert, gelten die Daten als falsch. Die Verknüpfung zur BZ-Quelle zeigt dann ein rotes Symbol für einen flachen Verlauf. Der Loop beendet jede erhöhte temporäre Basalrate und gibt kein Korrekturinsulin, bis sich die Werte wieder ändern. Prüfe Deinen Sensor und die App, die die Werte sendet.

##### Unregelmäßige BZ-Daten

Kommen die Werte in unregelmäßigen Abständen oder fehlen einige, berechnet **AAPS** aus den vorhandenen Werten 5-Minuten-Werte neu. Das passiert zum Beispiel nach einem Sensorwechsel oder bei Libre-Sensoren, deren Zeitpunkt sich alle paar Stunden um ein bis zwei Minuten verschiebt. Der Loop arbeitet weiter, und Du musst nichts tun. **AAPS** 4 zeigt dafür kein gelbes Warnzeichen mehr an.

(aaps-screens-current-profile)=

#### Aktuelles Profil

Das aktuelle Profil steht in der Pille ganz oben, neben dem Stern-Symbol.

Tippe auf den Profilnamen, um den [Profil-Bildschirm](#aaps-screens-profile) zu öffnen. Dort kannst Du die Details des Profils ansehen und [zwischen verschiedenen Profilen wechseln](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Solange eine [Szene](../DailyLifeWithAaps/Scenes.md) läuft, öffnet das Tippen stattdessen das Fenster **Szenen**. Dort änderst Du den Profil-Prozentsatz der Szene (siehe [Die laufende Szene ändern](#scenes-change-running)).

Um **den Prozentsatz des Profils zu ändern** (und die Dauer), tippe auf den Profilnamen und dann unten rechts im Profil-Bildschirm auf den runden Knopf **▶** (Aktivieren). In **AAPS** 3.x öffnete sich dieser Bildschirm mit einem langen Druck auf den Profilnamen. In **AAPS** 4 bewirkt ein langer Druck nichts. Schritt für Schritt: [Den Prozentsatz des Profils ändern](#ProfileSwitch-change-percentage).

![Profile with an active profile switch](../images/main/main_profile_switch.png)

1. Normale Anzeige mit einer Standardprofil-Aktivierung.
2. Profilwechsel mit einem festgelegten Prozentsatz von 90% und einer Restdauer von 9 Minuten — der Stern und der Profilname werden gelb, solange ein temporärer Profilwechsel läuft, und mit der Zeit wächst ein dunklerer Farbton über die Pille.
3. Profilwechsel mit einer Zeitverschiebung von 1 Stunde und einer verbleibenden Dauer von 9 Minuten.

(aaps-screens-target)=

#### Ziel

![Temp target remaining duration](../images/main/main_temp_target.png)

Der aktuelle BZ-Zielwert steht im Ziel-Chip, unter IOB und COB.

Tippe auf den Ziel-Chip, um den Bildschirm **[Temporäres Ziel](../DailyLifeWithAaps/TempTargets.md)** zu öffnen. Solange eine [Szene](../DailyLifeWithAaps/Scenes.md) läuft, öffnet das Tippen stattdessen das Fenster **Szenen**. Dort änderst Du das Ziel der Szene (siehe [Die laufende Szene ändern](#scenes-change-running)).

1. Normale Anzeige: der in Deinem Profil festgelegte Zielbereich.
2. Wenn ein temporäres Ziel gesetzt ist, zeigt der Chip das Symbol der verwendeten Voreinstellung in ihrer Farbe und in Klammern die Restzeit in Minuten.

Die Chips haben keinen farbigen Hintergrund. Der Chip für das temporäre Ziel bekommt eine blasse Spur, solange ein temporäres Ziel läuft, und mit der Zeit wächst ein dunklerer Farbton darüber, wie bei einem Fortschrittsbalken.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Anzeige der dynamischen Ziel-Anpassung

Wenn Du den [SMB-Algorithmus](#Config-Builder-aps) und [Autosens](#Open-APS-features-autosens) nutzt, kann **AAPS** Dein Ziel dynamisch auf Basis Deiner Insulin-Empfindlichkeit anpassen.

Aktiviere eine oder beide der folgenden Optionen in den [OpenAPS SMB-Einstellungen](#Preferences-openaps-smb-settings):

* „Sensibilität erhöht den Zielwert“ und/oder
* „Resistenz senkt den Zielwert“

Erkennt **AAPS** eine Resistenz oder Empfindlichkeit, weicht das Ziel von dem im Profil festgelegten Wert ab, und der angezeigte Zielwert ändert seine Farbe, um die Anpassung zu zeigen.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, Basal und Empfindlichkeit

![IOB, COB, Basal und Empfindlichkeit](../images/main/main_iob_cob_basal_sensitivity.png)

1. **Restinsulin (IOB)**: Insulin on Board (aktives Insulin) - Menge des aktiven Insulins in Deinem Körper, als große Zahl neben dem BZ angezeigt  
    Der Wert für das aktive Insulin wäre null, wenn nur Deine Standard-Basalrate liefe und kein Insulin aus früheren Boli mehr übrig wäre. 
    * IOB kann negativ sein, wenn zuvor die Basalrate reduziert worden ist.
    * Tippe auf IOB, um die Aufteilung in Bolus- und Basalinsulin zu sehen (erster Dialog im Bild — hier mit negativem IOB nach einer Zeit mit reduzierter Basalrate)
2. **COB**: [Carbs on Board (aktive Kohlenhydrate)](../DailyLifeWithAaps/CobCalculation.md) - Kohlenhydrate, die Du gegessen hast und die noch nicht aufgenommen sind, als große Zahl neben IOB angezeigt 
    * Kohlenhydrate, die Du für einen späteren Zeitpunkt eingegeben hast, zählen noch nicht zum COB. Sie stehen an der Stelle der Bezeichnung COB, zum Beispiel **50 g später**.
    * **langsame Kohlenhydrat-Aufnahme** unter dem COB-Wert bedeutet: Deine Kohlenhydrate wurden während mehr als einem Viertel der letzten Stunde langsamer aufgenommen, als **AAPS** erwartet. COB kann daher zu hoch sein. Es ist dieselbe Regel wie bei der [Warnung des Bolus-Rechners](#AapsScreens-wrong-cob-detection).
3. Der Chip **Insulin jetzt** zeigt, was der Loop gerade mit dem Insulin macht: ein kleines Symbol, die temporäre Basalrate in Prozent Deiner Profil-Basalrate (**100%**, wenn die Profil-Basalrate läuft) und den SMB, den der letzte Loop-Durchlauf abgegeben hat, zum Beispiel **0% +0,4 IE**. Das Symbol ist eine kleine IOB-Fläche mit einem Pfeil daneben. Wenn der Loop Insulin hinzufügt (mehr Basal oder ein SMB), steigt die Fläche an und der Pfeil zeigt nach **oben**. Wenn der Loop Insulin wegnimmt (weniger Basal), fällt die Fläche ab und der Pfeil zeigt nach **unten**. Ohne Änderung ist die Fläche flach und blass, und ein Gleichheitszeichen ersetzt den Pfeil.
4. Der Chip **Empfindlichkeit** zeigt das Ergebnis von [Autosens](#Open-APS-features-autosens) in Worten: **Resistent +5%**, wenn das Insulin schwächer wirkt, als Dein Profil erwartet (der Loop verwendet mehr), **Empfindlich −10%**, wenn es stärker wirkt (der Loop verwendet weniger), **Normal**, wenn es weniger als 5% von Deinem Profil abweicht, und **Aus**, wenn Autosens ausgeschaltet ist oder noch kein Ergebnis hat. Tippe darauf, um die Details zu sehen (zweiter Dialog im Bild): Der Dialog beginnt mit einem einfachen Satz, zum Beispiel *Das Insulin wirkt ca. 5% schwächer, als Dein Profil es erwartet. Der Loop verwendet ca. 5% mehr.*, und zeigt dann den Autosens-Wert sowie den ISF des Profils und den wirksamen ISF. Mit [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) erinnert er Dich daran, dass sich der verwendete ISF auch mit Deinem BZ ändert. Arbeitet der Loop mit einem anderen Wert als dem letzten Autosens-Ergebnis (zum Beispiel, weil ein temporäres Ziel Deine Empfindlichkeit verändert), zeigt der Dialog diesen Wert zusätzlich als **Autosens im Algorithmus** an.

Der IOB-Dialog, der sich durch Tippen auf IOB öffnet:

![IOB dialog with bolus IOB and basal IOB](../images/main/main_chip_iob.png)

Tippe auf den Chip Insulin jetzt, um die laufende temporäre Basalrate zu sehen, wann sie gestartet wurde und wie lange sie schon läuft:

![Temp basal dialog](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Kohlenhydrat-Vorschlag

![Benötigte Kohlenhydrate, über dem COB-Wert angezeigt](../images/main/main_screen_carbs_required.png)

Wenn der Algorithmus erkennt, dass Du etwas essen solltest, damit Dein BZ nicht zu tief fällt, wird die Menge der empfohlenen Kohlenhydrate angezeigt. Die Menge, zum Beispiel **45 g erforderlich**, steht an der Stelle der Bezeichnung COB über dem COB-Wert. Wenn Du auch Kohlenhydrate für einen späteren Zeitpunkt eingegeben hast, werden die erforderlichen Kohlenhydrate angezeigt, denn sie sind das, was jetzt zu tun ist.

Dies ist der Fall, wenn der Algorithmus davon ausgeht, dass ein Absenken der Basalrate auf Null nicht ausreicht und Du daher Kohlenhydrate zu Dir nehmen solltest.

Diese Benachrichtigungen des Kohlenhydrat-Vorschlags sind deutlich ausgeklügelter als die Berechnungen des Bolusrechners. Es kann sein, dass Dir hier Kohlenhydrate vorgeschlagen werden, obwohl der Bolus-Rechner keine fehlenden Kohlenhydrate anzeigt.

Auf Wunsch können die Kohlenhydrat-Vorschläge an Nightscout gesandt werden. In diesem Fall wird eine Ankündigung angezeigt und verteilt.

(aaps-screens-status-lights)=

### Abschnitt C - Statuszeile

![Status row](../images/main/main_status_row.png)

Die Statuszeile warnt optisch bei

* Kanülenalter
* Insulinalter (Tage, die das Reservoir in Gebrauch ist) und Füllstand des Reservoirs (Einheiten)
* Sensoralter
* Alter und Ladezustand der Pumpenbatterie (%)

Bei Überschreitung der Warnschwelle werden die Werte gelb angezeigt.

Wenn die kritische Schwelle überschritten wird, werden die Werte rot angezeigt.

Das Alter wird unabhängig von der Bildschirmgröße immer in Kurzform angezeigt: *4h* am ersten Tag, später *3d4h*.

Die Schwellwerte lassen sich über das kleine Symbol **Einstellungen** ändern, das erscheint, wenn die Statuszeile **aufgeklappt** ist (Pfeil rechts) – siehe [Statusanzeige](#Preferences-status-lights).

Im aufgeklappten Statusbereich gibt es am Ende mancher Zeilen außerdem einen Knopf, um einen Wechsel einzutragen. Damit wird das jeweilige Alter zurückgesetzt: **Hinzufügen** in der Zeile **Sensor** trägt einen Sensorwechsel ein. Wenn Deine Pumpe es unterstützt, erscheint **Nadelwechsel/Füllen** in den Zeilen **Kanüle** (oder **Patch-Pumpe**) und **Insulin** sowie **Hinzufügen** in der Zeile **Pumpenbatterie**.

![Expanded status panel with Prime/Fill on the Cannula and Insulin rows and Add on the Sensor and Pump battery rows](../images/main/main_status_row_expanded.png)

Abhängig von der verwendeten Pumpe, kann es sein, dass Du nicht alle diese Symbole angezeigt bekommst.

(screens-sensor-level-battery)=

#### Sensor Level (Batterie)

Verfügbar für CGM-Systeme mit zusätzlichem Transmitter wie z.B. MiaoMiao 2. (Technisch gesehen muss der Sensor Informationen zum Batteriestand an xDrip+ senden.)

Die Schwellwerte können unter [Statusanzeige](#Preferences-status-lights) eingestellt werden.

(aaps-screens-main-graph)=

### Abschnitt D - Hauptdiagramm

![Main graph](../images/main/main_graph.png)

Die Grafik zeigt Deinen Blutzucker (BZ), so wie er von Deinem Sensor (CGM) gemessen wurde.

Mit Wisch- und Zoom-Gesten auf dem Diagramm änderst Du den angezeigten Zeitraum.

Die grüne Fläche zeigt Deinen [Zielbereich für die Grafikanzeige](#Preferences-range-for-visualization), zwischen der Niedrig- und der Hoch-Markierung. Das Raster wird als blasse Punkte gezeichnet. Ein BZ-Wert, der als Ring und nicht als gefüllter Punkt gezeichnet ist, ist ein Schätzwert, den **AAPS** eingefügt hat, um eine Lücke zwischen zwei Messwerten zu füllen. Seine Farbe zeigt trotzdem niedrig, im Zielbereich oder hoch an.

Diese Informationen werden auch in diesem Graph angezeigt:

* Basal: unten im Diagramm gezeichnet, unter der Niedrig-Markierung (siehe [Basalraten](#aaps-screens-basals) unten)
* Manuelle Boli: blaues Dreieck knapp über der BZ-Kurve, das auf den Wert zu diesem Zeitpunkt nach unten zeigt, mit der Insulinmenge
* Kohlenhydrat-Einträge: oranges Dreieck knapp unter der BZ-Kurve, das nach oben auf den Wert zeigt, mit der Kohlenhydratmenge. Eine Mahlzeit, die zusammen mit ihrem Bolus eingegeben wurde, sieht wie eine Markierung aus, die durch den Wert geteilt wird.
* Die Dreiecke gibt es in drei Größen (klein, mittel, groß), je nach Menge im Vergleich zur größten des Tages. Gibt es zu diesem Zeitpunkt keinen BZ-Wert (Sensorlücke), wird das Dreieck unten im Diagramm gezeichnet.
* Die Menge eines Bolus steht über seinem Dreieck, die Menge der Kohlenhydrate unter ihrem Dreieck. Wenn Markierungen zu dicht beieinander liegen, kann eine Menge weggelassen werden: Halte das Diagramm gedrückt, um sie zu sehen.
* [SMBs](#Open-APS-features-super-micro-bolus-smb): kleine, blassere blaue Dreiecke, die auf dem unteren Rand des Diagramms stehen und nach oben zeigen
* BZ-Tests und Kalibrierungen: an ihrem eigenen gemessenen Wert gezeichnet, mit ihrem Wert und einer gepunkteten Linie zur Sensorkurve, damit Du sie vergleichen kannst
* Ziel, wie im Profil festgelegt oder durch ein temporäres Ziel geändert: zartes graues Band
* Profilwechsel: Stern-Symbole oben im Diagramm

Ein schmaler Streifen über dem BZ-Diagramm zeigt:

* Loop-Status: eine helle Farbe, wenn der [AAPS-Modus](#AapsScreens-loop-status) etwas anderes als Closed Loop ist: blau = Open Loop, lila = LGS, rot = Loop deaktiviert, gelb = Loop pausiert, grau = Pumpe getrennt, orange = Superbolus. Die Historie dieser Wechsel steht unter [AAPS-Modus](#AapsScreens-running-mode)
* Ereignisse wie Ankündigungen, Bewegung oder Notizen als graue Symbole. Symbole, die sich überlappen würden, werden zu einem Symbol mit der Anzahl der Ereignisse. Tippe auf ein Symbol oder eine Farbe, um zu sehen, was es ist.

Die Punkte, die zeigen, wo **AAPS** die Kohlenhydrat-Aufnahme schätzen musste (COB-Failover, siehe [Berechnung der aktiven Kohlenhydrate (COB)](../DailyLifeWithAaps/CobCalculation.md)), liegen auf der COB-Linie des COB-Diagramms.

Tippe im Diagramm auf einen **BZ-Test**, um seinen Wert und, falls Du eine geschrieben hast, seine Notiz zu sehen.

(aaps-screens-graph-press-and-hold)=

#### Die Werte zu einem bestimmten Zeitpunkt ansehen

**Halte** das BZ-Diagramm einen Moment gedrückt, um die Werte zu einem Messwert zu sehen. Ein Punkt markiert den nächstgelegenen Wert, in allen Diagrammen wird zu diesem Zeitpunkt eine gestrichelte Linie gezeichnet, und ein Fenster oben im Diagramm zeigt:

* die Uhrzeit und den BZ-Wert
* IOB, COB (nur wenn über 0 g) und die Basalrate zu diesem Zeitpunkt – das Basal-Symbol zeigt wie auf dem Startbildschirm, ob eine temporäre Basalrate lief
* jeden Bolus, SMB oder Kohlenhydrate zu diesem Zeitpunkt, mit denselben Dreiecken wie in den Diagrammen

Lass den Finger auf dem Bildschirm und bewege ihn nach links oder rechts, um von einem Wert zum nächsten zu gehen. Bei jedem Wert spürst Du ein leichtes Ticken, und das Diagramm scrollt dabei nicht. Das Fenster bleibt 2 Sekunden stehen, nachdem Du den Finger hebst.

Das funktioniert genauso bei den [zusätzlichen Diagrammen](#aaps-screens-additional-graphs) unter dem BZ-Diagramm (IOB, COB …): Halte einfach eines davon gedrückt.

![Press and hold the BG graph: the pop-up shows time, BG, IOB and basal](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Zeitumstellungen

Ist die Uhr des Smartphones gesprungen, bei einer Zeitumstellung oder in einer neuen Zeitzone, markiert eine gestrichelte senkrechte Linie diesen Moment im BZ-Diagramm, mit einem kleinen Uhr-Symbol an ihrem Fuß. Dieselbe gestrichelte Linie läuft durch die [zusätzlichen Diagramme](#aaps-screens-additional-graphs) darunter.

![The clock-change marker: a dashed line with a clock icon, next to the now line](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Aktiviere optionale Informationen

Tippe oben rechts im Diagramm auf das **Stift**-Symbol, um die Einstellungen des Diagramms zu öffnen:

![Main graph setting](../images/main/main_graph_settings.png)

* **Diagrammhöhe** stellt ein, wie hoch das Diagramm gezeichnet wird.
* **ACT** blendet die Kurve der Insulinaktivität ein: eine durchgezogene gelbgrüne Linie <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (nicht zu verwechseln mit der gepunkteten gelben UAM-Vorhersage)
* **PRED** blendet die [Vorhersagelinien](#aaps-screens-prediction-lines) ein (siehe unten)

(aaps-screens-prediction-lines)=

#### Vorhersage Kurven

Ist **PRED** eingeschaltet, zeichnet AAPS seine Vorhersagen als **gepunktete Linien** rechts von der „Jetzt“-Linie. Jede Vorhersage hat ihre eigene Farbe. Das dunkle Design verwendet hellere Töne derselben Farben, und eine Linie im grünen Zielbereich kann etwas grüner wirken.

| Linie                  | Helles Design                                                                                                                     | Dunkles Design                                                                                                                     | Was sie vorhersagt                    |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| **IOB** (blau)         | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | nur Insulin                           |
| **COB** (orange)       | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | carbs on board (aktive Kohlenhydrate) |
| **UAM** (gelb)         | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | nicht angekündigte Mahlzeit           |
| **ZT** (cyan)          | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | Zero-Temp (Insulin gestoppt)          |
| **aCOB** (blassorange) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | nur älterer AMA-Algorithmus           |

Ergeben zwei Vorhersagen dieselben Werte, überlagern sich ihre Punkte, und Du siehst nur eine der Farben (zum Beispiel UAM über IOB, wenn der BZ flach ist).

* **COB**-Linie (orange): [Kohlenhydrate an Bord](CobCalculation.md) (orange steht in AAPS durchgehend für COB und Kohlenhydrate)
    
    Die Prognosekurve zeigt, wohin sich der Glukosewert (nicht die COB selbst!) auf der Grundlage der aktuellen **Profil**-Einstellungen und unter der Annahme, dass die Abweichungen aufgrund der Kohlenhydratresorption konstant bleiben, entwickeln wird. Diese Linie erscheint nur, wenn es bekannte COB gibt.

* **IOB**-Linie (blau): Insulin an Bord (blau steht in AAPS durchgehend für IOB und Insulin)
    
    Die Prognoselinie zeigt, was passieren würde, wenn nur der Einfluss des Insulins berücksichtigt wird. Zum Beispiel, wenn Du Insulin abgegeben hast und dann keine Kohlenhydrate zu Dir genommen hast.

* **ZT**-Linie (cyan): Zero-Temp (BZ-Vorhersage, wenn eine temporäre Basalrate von 0 % gesetzt würde)
    
    Die Prognoselinie (Vorhersagelinie) zeigt, wie sich der Glukosewert-Verlauf ändern würde, wenn die Pumpe die Insulinabgabe komplett stoppen würde (0 % TBR). Die Linie endet, sobald sie über Deinen Zielwert steigt.
    
    *Diese Zeile ist nur zu sehen, wenn der [SMB](#Config-Builder-aps)-Algorithmus genutzt wird.*

* **UAM**-Linie (gelb): [nicht angekündigte Mahlzeiten](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Unannounced meals (nicht angekündigte Mahlzeiten) bedeutet, dass ein signifikanter Anstieg des Glukosespiegels durch Mahlzeiten, Adrenalin oder andere Einflüsse festgestellt wird. Die Prognoselinie ähnelt der **orangenen COB-Linie**, geht aber davon aus, dass die Abweichungen mit konstanter Rate abnehmen werden (durch Verlängerung der aktuellen Reduktionsrate).
    
    *Diese Linie erscheint nur, wenn der [SMB](#Config-Builder-aps)-Algorithmus verwendet wird, **UAM aktivieren** in den OpenAPS SMB-Einstellungen eingeschaltet ist und der BZ stärker steigt, als sich allein durch das Insulin erklären lässt.*

* **aCOB**-Linie (blasses, durchscheinendes Orange): beschleunigte Kohlenhydrat-Resorption
    
    Ähnlich wie COB, aber mit einer festen Kohlenhydrat-Absorptionsrate von 10 mg/dl/5m (0,555 mmol/l/5m). Veraltet und nur begrenzt nützlich.
    
    *Diese Linie ist nur sichtbar, wenn der ältere [AMA](#Config-Builder-aps)-Algorithmus genutzt wird.*

Deine tatsächliche BZ-Kurve wird normalerweise in der Mitte dieser Prognoselinien oder in der Nähe der Linie, die Annahmen macht, die Deiner Situation am nächsten kommen, liegen.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Wie AAPS aus Vorhersagen eine Dosierungsentscheidung macht

AAPS dosiert Insulin nicht nur anhand Deines aktuellen BZ – bei jedem Loop-Durchlauf (etwa alle 5 Minuten) betrachtet es alle oben genannten Vorhersagelinien zusammen und ermittelt das sicherste Vorgehen.

Die Grundregel lautet **Sicherheit zuerst**: Fällt *irgendeine* Vorhersagelinie zu irgendeinem Zeitpunkt unter Deine untere Sicherheitsschwelle, setzt AAPS eine Zero-Temp (temporäre Basalrate von 0 %) und hält weiteres Insulin zurück, selbst wenn Dein aktueller BZ hoch ist. Erst wenn jede Vorhersagelinie über dieser Schwelle bleibt, zieht AAPS in Betracht, mehr Insulin zu geben.

Ist mehr Insulin sicher, schaut AAPS, wo der BZ laut den kombinierten Vorhersagen am Ende landen wird (der **eventual BG**), und berechnet, wie viel Korrektur nötig ist, um diesen Wert zurück zum Ziel zu bringen – abgegeben entweder als erhöhte temporäre Basalrate oder (wenn der oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)-Algorithmus eingeschaltet ist) als kleiner sofortiger Bolus. Ist der BZ jetzt hoch, fällt aber schon von selbst ausreichend, wartet AAPS ab oder senkt sogar die Basalrate, statt Insulin zu geben, das ein späteres Tief nur noch tiefer machen würde.

Ausgearbeitete Beispiele dieser Entscheidungslogik mit echten Screenshots findest Du in den [Dosierungsbeispielen im Leitfaden für Ärzte](#clinicianguide-dosing-scenarios) – sie wurden für Ärzte geschrieben, gelten aber für alle AAPS-Anwender.

*Die vollständige technische Beschreibung, wie diese Vorhersagen und die daraus folgende Dosierungsentscheidung berechnet werden, findest Du in der [determine-basal-Dokumentation von OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Basal

Die Basalrate wird unten im BZ-Diagramm in einem blasseren Blau gezeichnet, so dass sie unter der Niedrig-Markierung bleibt: Die höchste sichtbare Basalrate reicht etwas über die halbe Höhe der Niedrig-Markierung.

Die **durchgezogene blaue** Kurve zeigt die Basalabgabe Deiner Pumpe an und spiegelt die tatsächliche Abgabe über die Zeit wider. Die Fläche darunter ist leicht gefüllt.

Die **gestrichelte blaue** Linie zeigt, wie die Basalrate ohne temporäre Basalraten-Anpassungen (TBRs) wäre.

#### Aktivität

Die **dünne gelbe** Linie zeigt die Insulinaktivität.

Sie basiert auf dem erwarteten Rückgang des BZ gemäß aktivem Insulin. Weitere Faktoren (wie z.B. Kohlenhydrate) werden NICHT berücksichtigt.

(AapsScreens-section-g-additional-graphs)=

(aaps-screens-additional-graphs)=

### Abschnitt E - Zusätzliche Diagramme

Unter dem Hauptdiagramm kannst Du zusätzliche Diagramme einblenden. Im [Einfachen Modus](#preferences-simple-mode) sind die zusätzlichen Diagramme voreingestellt und können nicht geändert werden. Wenn Du eine eigene Konfiguration in den zusätzlichen Diagrammen nutzen möchtest, deaktiviere zuerst den **Einfachen Modus**.

Die zusätzlichen Diagramme folgen dem Hauptdiagramm: Wenn Du im BZ-Diagramm scrollst oder zoomst, bewegen sie sich mit. Ziehst Du seitlich über ein zusätzliches Diagramm, scrollen ebenfalls alle Diagramme. Sie haben keine eigene Zeitachse – lies die Uhrzeit am BZ-Diagramm ab.

Um ein zusätzliches Diagramm einzustellen, tippe oben rechts darin auf das **Stift**-Symbol:

![Additional graph settings](../images/main/main_additional_graph_settings.png)

Wähle die Anzeigen für die Daten, die Du in diesem Diagramm sehen möchtest. Der Knopf **Entfernen** löscht das Diagramm.

Eine neue Installation von **AAPS** startet ohne Diagramm unter dem BZ-Diagramm, da das BZ-Diagramm bereits Basalrate, Boli, SMBs und Kohlenhydrate zeigt. Wenn Du **AAPS** schon vorher genutzt hast, bleiben Deine Diagramme erhalten: IOB (mit Aktivität) und COB werden nach dem Update weiterhin unter dem BZ-Diagramm gezeigt.

Für ein weiteres Diagramm tippe unter dem letzten Diagramm auf **Diagramm hinzufügen** und wähle die Anzeigen auf dieselbe Weise:

![Add graph](../images/main/graph_add.png)

Das neue Diagramm wird unter den anderen eingefügt – hier ein zweites zusätzliches Diagramm mit **SENS%** und **DEV**:

![Main screen with a second additional graph](../images/main/main_screen_additional_graph.png)

Viele kommen mit der folgenden Konfiguration zusätzlicher Diagramme gut zurecht:

* Diagramm 1 mit „Aktives Insulin“, Basal
* Diagramm 2 mit „Aktive Kohlenhydrate“, „Sensitivität“
* Diagramm 3 mit „Abweichungen“ und „Blutzuckerwirkung“.

#### Absolute Insulinmenge (ABS)

Aktives Insulin einschließlich Boli **und Basal**.

(aaps-screens-iob)=

#### Aktives Insulin (IOB)

Zeigt das Insulin, das an Bord ist (= aktives Insulin im Körper). Es enthält Insulin aus Bolus und temporärem Basal (** schließt aber Basalraten aus deinem Profil aus**).

Wenn es während der Insulinwirkdauer (DIA) keine [SMBs](#Open-APS-features-super-micro-bolus-smb), keine Boli und keine TBRs gäbe, wäre der Wert hier Null.

SMBs werden im [BZ-Diagramm](#aaps-screens-main-graph) als kleine blaue Dreiecke an dessen unterem Rand gezeigt, in drei Größen je nach Menge im Vergleich zum größten SMB des Tages.

Wenn Du längere Zeit keinen verbleibenden Bolus und keine oder nur eine niedrige Basalrate hattest, kann IOB kann negativ sein.

Der Abbau hängt von Deinen [Einstellungen für DIA und Insulintyp](#Config-Builder-insulin-dia) ab.

#### Kohlenhydrate an Bord (COB)

Zeigt die Kohlenhydrate, die Du an Bord hast (= aktive, noch nicht resorbierte Kohlenhydrate in Deinem Körper).

Der Abbau hängt davon ab, was der [Algorithmus anhand der Glukosewert-Abweichungen](../DailyLifeWithAaps/CobCalculation.md) erkennt.

Falls der Kohlenhydratabbau höher ausfällt als erwartet, wird Insulin abgegeben und dies erhöht Dein IOB (je nach Deinen Sicherheitseinstellungen mehr oder weniger).

#### Änderung der Empfindlichkeit (SENS%)

Zeigt die Empfindlichkeit (Sensitivität) an, die [Autosens](#Open-APS-features-autosens) erkannt hat.

Die Sensitivität ist die Berechnung der Insulinempfindlichkeit, die auf Grund von Bewegung, Hormonen etc. schwankt.

Hinweis: Du musst im [Ziel 8](#objectives-objective8) sein, um durch die Empfindlichkeitserkennung [Autosens](#Open-APS-features-autosens) die abzugebende Insulinmenge automatisch anpassen zu lassen. Vor dem Erreichen dieses Ziels wird die Linie in Deiner Diagramm nur zur Information angezeigt.

### Variable Empfindlichkeit (VSENS)

Zeigt die Empfindlichkeit an, so wie sie der [dynamische ISF](../DailyLifeWithAaps/DynamicISF.md) berechnet hat. Sie wird nur angezeigt, wenn diese Funktion genutzt wird.

(screen-heart-rate-steps)=

#### Herzfrequenz (HR) & Schritte

Diese Informationen sind möglicherweise dann verfügbar, wenn Du eine [Wear Smartwatch](../WearOS/WearOsSmartwatch.md) verwendest. Aktiviere sie in der **AAPS**-Wear-App und erteile die Berechtigung für den Zugriff auf die Gesundheitsdaten.

Schritte werden als Säulen gezeichnet, die Herzfrequenz als geschwungene Linie, die dort unterbrochen ist, wo die Smartwatch keine Daten gesendet hat.

#### Abweichungen (DEV)

* **Graue** Balken zeigen eine Abweichung aufgrund von Kohlenhydraten.
* **Grüne** Balken zeigen, dass der Glukosewert höher ist, als der Algorithmus es erwartet. Grüne Balken werden genutzt, um die Resistenz in [Autosens](#Open-APS-features-autosens) zu erhöhen.
* **Rote** Balken zeigen, dass der Glukosewert niedriger ist, als der Algorithmus es erwartet. Rote Balken werden genutzt, um die Empfindlichkeit in [Autosens](#Open-APS-features-autosens) zu erhöhen.
* **Gelbe** Balken zeigen eine Abweichung aufgrund von UAM an.
* **Schwarze** Balken zeigen kleine Abweichungen, die bei der Berechnung der Sensitivität nicht berücksichtigt werden.

#### Auswirkung auf den Blutzucker (-BGI)

Diese Linie zeigt den Grad an, in dem der Glukosewert nur aufgrund der Insulinaktivität steigen oder fallen sollte.

![Deviations and BGI](../images/main/graph_dev_bgi.png)

Es ergibt eine gute Kombination diese Linie zusammen mit den Balken für Abweichungen anzuzeigen. Sie haben dieselbe Skala, die sich aber von der der übrigen optionalen Daten unterscheidet. Daher ist es sinnvoll, sie wie oben gezeigt in einem eigenen Diagramm anzuzeigen. Die Linie der Blutzuckerwirkung (BGI) mit den Balken der Abweichungen zu vergleichen, ist ein weiterer Weg zu verstehen, wie und warum **Glukosewerte** schwanken. Hier, zum Zeitpunkt **1**, liegen die Balken der Abweichung deutlich über der BGI-Linie: Der BZ steigt stärker, als sich allein durch die Insulinaktivität erklären lässt (zum Beispiel nach Kohlenhydraten). Zum Zeitpunkt **2** liegen die Balken der Abweichung unter null (rot): Der BZ ist niedriger, als der Algorithmus erwartet hat.

### Abschnitt F - Schnellstart-Leiste

![QuickLaunch toolbar](../images/main/main_quicklaunch_toolbar.png)

Die schwebende Leiste unten auf dem Bildschirm enthält Deine **[Schnellstart](../DailyLifeWithAaps/QuickLaunch.md)**-Aktionen. Das kleine **Zahnrad** öffnet die Schnellstart-Konfiguration. Dort wählst Du, welche Knöpfe angezeigt werden (Behandlungen, Careportal-Einträge, CGM-Aktionen, die Bildschirme aus dem Fenster **Verwalten**, [QuickWizard](../DailyLifeWithAaps/QuickWizards.md)-Knöpfe, [Szenen](../DailyLifeWithAaps/Scenes.md) und mehr).

Oben ist eine typische Konfiguration zu sehen: **Insulin**, **Kohlenhydrate** und der **Bolus-Rechner**.

Solange die Pumpe **getrennt** ist, bleiben die Knöpfe für Behandlungen in der Leiste, zum Beispiel um mit einem Pen gegebenes Insulin einzutragen (siehe [Insulin](#aaps-screens-buttons-insulin) unten). Dieselben Aktionen gibt es auch im [Fenster Behandlungen](#aaps-screens-treatments-sheet) der unteren Navigationsleiste.

(aaps-screens-buttons-insulin)=

#### Insulin

![Insulin dialog](../images/v4/Screens/insulin_dialog.png)

Um einen Bolus abzugeben, ohne den [Bolus-Rechner](#aaps-screens-bolus-wizard) zu nutzen.

Mit **Starte Essens-TT** kannst Du automatisch Dein [temporäres Ziel „Bald essen“](#TempTargets-eating-soon-temp-target) starten.

Wenn Du keinen Bolus über die Pumpe abgeben, sondern eine Insulinmenge erfassen möchtest (z. B. per Pen gespritztes Insulin), aktiviere „**Bolus wird nur aufgezeichnet (Die Pumpe gibt kein Insulin ab!)**“. Eine zusätzliche Zeile **Zeit**, eingestellt auf **Jetzt**, erlaubt es, eine frühere Insulingabe einzutragen: Ändere sie mit **-** / **+** oder tippe auf den Pfeil, um die Minuten einzutippen oder Datum und Uhrzeit auszuwählen.

![The Time row, folded](../images/v4/Screens/insulin_dialog_record_only_time.png) ![The Time row, opened with the chevron](../images/v4/Screens/insulin_dialog_time_open.png)

Mit den Knöpfen **+0.5 / +1.0 / +2.0** kannst Du die Insulinmenge schnell erhöhen. Die Schritte lassen sich in den [Einstellungen des Bolus-Rechners](#Preferences-deliver-this-part-of-bolus-wizard-result) ändern.

Der Insulin-Dialog kann auch verwendet werden, wenn die Pumpe pausiert oder getrennt ist, z. B. um mit einem Pen gespritztes Insulin einzutragen. In diesem Fall ist „**Bolus wird nur aufgezeichnet (Die Pumpe gibt kein Insulin ab!)**“ fest eingeschaltet (rot angezeigt), und es erscheinen zusätzliche Felder, um den Insulintyp und eine **Zeit**-Verschiebung für eine bereits erfolgte Injektion auszuwählen:

![Insulin dialog with pump disconnected](../images/main/insulin_dialog_pump_disconnected.png)

#### Kohlenhydrate

![Carbs dialog](../images/v4/Screens/carbs_dialog.png)

Kohlenhydrate ohne Bolus dokumentieren.

Bestimmte [vordefinierte temporäre Ziele](#TempTargets-hypo-temp-target) (Hypo, Bald essen, Aktivität) lassen sich direkt mit den Schaltern oben starten.

**Kohlenhydrat Zeit**: Wann wirst Du die Kohlenhydrate essen bzw. wann hast Du sie gegessen.

**Dauer**: Wird für [„eCarbs“](ExtendedCarbs.md) (dt. verzögerte Kohlenhydrate) genutzt. Diese Zeile ist eingeklappt, damit Du nicht versehentlich die Gramm hier eintippst: Ändere sie mit **-** / **+** oder tippe auf den Pfeil, um sie zu öffnen und einen Wert einzutippen.

Mit den Knöpfen **+5 / +10 / +20** kannst Du die Kohlenhydratmenge schnell erhöhen.

#### Quick Wizard

Gib die Kohlenhydratmenge ganz einfach ein und lege die Grundlagen der Berechnung mit einem einzigen, vorab eingerichteten Knopf fest.

Die Details werden unter [QuickWizard](../DailyLifeWithAaps/QuickWizards.md) eingerichtet.

(aaps-screens-treatments-sheet)=

### Abschnitt G - Untere Navigationsleiste

Die untere Navigationsleiste führt zu:

* **Behandlungen** – ein Fenster mit Schnellaktionen für Deine Behandlungen:
    
    ![Treatments sheet](../images/v4/Screens/treatments_sheet.png)

* **Szenen** — öffnet ein Fenster mit der laufenden Szene oder der [fortlaufenden Szene](#scenes-ongoing) ganz oben, darunter Deine [Szenen](../DailyLifeWithAaps/Scenes.md) und die **Automatisierungs**-Regeln, die als **Benutzeraktion** markiert sind. Du startest sie von hier aus. Einträge, die gerade nicht gestartet werden können, sind ausgegraut, mit Angabe des Grundes. Der **Stift** oben im Fenster öffnet **Verwalten → Szenen**.

* **Verwalten** – die zentrale Stelle für alles, was Du in **AAPS** verwaltest: Profil, Insulineinstellungen, Temporäres Ziel, QuickWizard, Szenen, Automatisierung, Lebensmittel, Wechsel der Setzstellen, Pumpe und Autorisierte Clients. Darunter stehen Aktionen für Geräte und Basal wie Sensor gesetzt und Temporäre Basalrate. Manche Einträge erscheinen nur, wenn sie zu Deiner Ausstattung passen – zum Beispiel hängen Nadelwechsel/Füllen und Batteriewechsel von Deiner Pumpe ab, und Temporäre Basalrate, Verzögerter Bolus und die Careportal-Einträge sind im [Einfachen Modus](#preferences-simple-mode) ausgeblendet:
    
    ![Manage sheet](../images/v4/Screens/manage_sheet.png)

* **Ziele** – Dein Fortschritt bei den [Zielen](../SettingUpAaps/CompletingTheObjectives.md); eine Markierung zeigt, wie viele abgeschlossen sind. Dieser Eintrag verschwindet, sobald alle Ziele abgeschlossen sind, und fehlt in **AAPSClient**.

(aaps-screens-notifications)=

#### Benachrichtigungen

Über der unteren Leiste kann rechts eine **Benachrichtigungsblase** erscheinen. Sie sammelt die aktiven Benachrichtigungen von **AAPS**. Die kleine Zahl zeigt, wie viele es sind. Ihre Farbe richtet sich nach der wichtigsten: rot für eine dringende Meldung, grün für eine einfache Information.

![Main screen with the notification bubble](../images/main/main_screen_notification_bubble.png)

Tippe auf die Blase, um das Fenster **Benachrichtigung** zu öffnen. Bei jeder Meldung steht, wann sie ausgelöst wurde. Tippe unter einer Meldung auf **Schließen**, um sie zu entfernen. Manche Meldungen haben stattdessen einen anderen Knopf, der Dich zu der Einstellung bringt, um die Du Dich kümmern musst.

![Notification panel with one message and its Dismiss button](../images/main/main_notification_panel.png)

(bolus-wizard)=

(aaps-screens-bolus-wizard)=

## Bolus-Rechner

![Bolus wizard](../images/v4/Screens/bolus_wizard.png)

Ein Mahlzeiten-Bolus wird normalerweise über den Bolus-Rechner abgegeben.

### Abschnitt I

Die Überschrift **Berechnung** zeigt den berechneten Bolus. Falls IOB (Insulin on bord) den berechneten Bolus bereits übersteigt, wird nur die Menge der fehlenden Kohlenhydrate angezeigt.

Der Bolus-Rechner kann bei jedem aktuellen **BZ** verwendet werden, auch wenn er zu hoch oder zu niedrig ist. Liegt der **BZ** über dem Zielwert, wird dem Mahlzeitenbolus eine Korrektur hinzugefügt. Liegt der **BZ** unter dem Zielwert, wird der Bolus verringert. Ist schon mehr Insulin aktiv als nötig, zeigt der Rechner statt eines Insulinvorschlags an, wie viele Kohlenhydrate noch nötig sind.

Die Symbolzeile unter der Überschrift zeigt, welche Werte in die Berechnung eingehen (BZ, Trend, IOB, temporäres Ziel, COB). Tippe auf ein Symbol, um den Wert in die Berechnung aufzunehmen oder herauszunehmen. Das Symbol **(i)** zeigt die genauen Zahlen hinter der Berechnung.

#### Kombinationen von COB und IOB und deren Bedeutung

* Aus Sicherheitsgründen kann IOB nicht abgewählt werden, wenn COB ausgewählt ist. Es bestünde sonst das Risiko, dass bereits abgegebenes Insulin von **AAPS** nicht berücksichtigt und daher zu viel Insulin abgegeben würde.
* Wenn Du COB und IOB auswählst, werden noch nicht resorbierte Kohlenhydrate, die nicht bereits mit Insulin abgedeckt sind, sowie alles Insulin, das als TBR oder SMB abgegeben wurde, berücksichtigt.
* Wenn Du IOB ohne COB auswählst, berücksichtigt **AAPS** das bereits abgegebene Insulin, verrechnet es aber nicht mit Kohlenhydraten, die noch resorbiert werden. Das kann auch zur "Fehlend x g" (fehlende Kohlenhydrate führen).
* Wenn Du kurz nach einem Mahlzeitenbolus einen Bolus für **zusätzliches Essen** abgibst (z. B. einen zusätzlichen Nachtisch), kann es hilfreich sein, **alle Werte abzuwählen**. Dadurch wird die Insulinmenge nur auf Basis der neuen Kohlenhydrate berechnet.
* Aus Sicherheitsgründen geht ein **temporäres Ziel** nur in die Berechnung ein, wenn Du es selbst auswählst.

(AapsScreens-section-j)=

### Abschnitt J - Eingabefelder

Im Feld **Kohlenhydrate** gibst Du Deine Schätzung der Kohlenhydratmenge **in Gramm** ein, für die Du einen Bolus abgeben möchtest. Mit den Knöpfen **+** darunter fügst Du schnell Kohlenhydrate hinzu. **AAPS** rechnet nur in Gramm: Wenn Du in Broteinheiten oder Austauscheinheiten zählst (*z. B.* DAFNE-„CHO“-Einheiten), rechne sie vor der Eingabe in Gramm um. Siehe den [Hinweis zu Broteinheiten](#your-aaps-profile-insulin-to-carbs-ratio) auf der Profil-Seite.

#### Art der Kohlenhydrate: Brot, Kuchen oder Pizza

Unter dem Feld **Kohlenhydrate** sagen die Knöpfe **Brot**, **Kuchen** und **Pizza** **AAPS**, wie schnell die Mahlzeit resorbiert wird. Mit **Kuchen** und **Pizza** deckt der Bolus jetzt nur einen Teil der Kohlenhydrate ab, der Rest wird später als eCarbs hinzugefügt. Die Prozentsätze und Zeiten findest Du unter [Art der Kohlenhydrate: Brot, Kuchen oder Pizza](#AapsScreens-carbs-type) auf der Seite zu den verzögerten Kohlenhydraten.

Die Zeile **Korrektur** ist dafür da, die endgültige Dosis aus irgendeinem Grund zu ändern.

Nur das Feld **Kohlenhydrate** ist immer offen. Die anderen Zeilen (**Korrektur**, **Kohlenhydrat Zeit**, **BZ** und **Prozentsatz verwenden**) sind eingeklappt: Sie zeigen ihren Wert mit den Knöpfen **-** / **+**, sodass Du ihn in kleinen Schritten ändern kannst. Tippe auf den Pfeil, um eine Zeile zu öffnen und einen Wert einzutippen, und tippe erneut darauf, um sie zu schließen. So tippst Du nicht versehentlich Gramm in das Feld **Korrektur** ein.

![Folded rows in the bolus wizard](../images/v4/Screens/bolus_wizard_bottom.png)

Tippe irgendwo auf die Zeile **Profil**, um die Liste Deiner Profile zu öffnen, und tippe dann auf einen Namen, um dieses Profil für diese Berechnung zu verwenden.

![The list of profiles in the bolus wizard](../images/v4/Screens/bolus_wizard_profile_list.png)

Das Feld „**Zeitpunkt der KH-Aufnahme**“ ist für einen Spritz-Ess-Abstand gedacht, so dass Du dem System mitteilen kannst, dass die Kohlenhydrate erst später gegessen werden. Gib einen negativen Wert ein, wenn Du nach dem Essen spritzt, die Kohelnhydrate also schon zu Dir genommen hast.

**Erinnerung einstellen** (Essenserinnerung): Wenn ein Zeitpunkt für Kohlenhydrate in der Zukunft eingegeben wird, erscheint ein Schalter „**Erinnerung einstellen**“, damit Du zur angegebenen Zeit daran erinnert wirst, die in **AAPS** eingegebenen Kohlenhydrate zu essen:

![Set alarm for future carbs](../images/v4/Screens/bolus_wizard_set_alarm.png)

Die Erinnerung startet, wenn der Bolus abgegeben wurde. Solange sie läuft, zählt auf dem Startbildschirm eine Leiste **Zeit zum Essen** herunter, mit **Stopp** und **+5 Min.**. **+5 Min.** verschiebt das Ende der Wartezeit um fünf Minuten nach hinten, und die Leiste zeigt die gesamte Wartezeit. Ist es so weit, klingelt die Erinnerung mit einem eigenen Ton, einer sanften Küchenuhr. Neben **Alarm stummschalten** (der Bildschirm bleibt offen) und **Stummschalten und schließen** bietet der Alarm-Bildschirm **+5 Min.** an, womit eine neue Wartezeit von fünf Minuten beginnt. Hat sie geklingelt, zeigt die Leiste *Die Wartezeit ist abgelaufen* mit **+5 Min.** und **Schließen**. **Stummschalten und schließen** entfernt auch die Leiste. Solange sie läuft, zeigt eine Benachrichtigung auf dem Smartphone an, wann die Erinnerung klingelt, zum Beispiel *Alarm um 19:25*, und in ihrer Kopfzeile die verbleibende Zeit; die Smartwatch zeigt diese Benachrichtigung nicht noch einmal an. Die Leiste und der Alarm werden auch in **AAPSClient** und auf der [Smartwatch](#WearOsSmartwatch-wizard-carb-time) angezeigt. Die Erinnerung legt keinen Timer in der Uhr-App Deines Smartphones an. Wenn Android **AAPS** keine Alarme erlaubt, bittet Dich der Assistent, für **AAPS** in den Android-Einstellungen *Alarme und Erinnerungen* zu erlauben. Für einen Kohlenhydrat-Zeitpunkt in der Vergangenheit wird die Glocke nicht angeboten.

![The Time to eat bar on the main screen, with +5 min and Stop](../images/main/main_eat_reminder_bar.png)

![The Time to eat alarm screen: +5 min, Silence alarm, Silence and close](../images/main/eat_reminder_alarm.png)

Das Feld **BZ** ist normalerweise schon mit dem letzten Wert Deines CGM ausgefüllt. Falls Du keine aktuellen CGM-Werte hast, ist das Feld leer. Ist der Wert aktuell, bleibt die Zeile **BZ** eingeklappt. Das Feld übernimmt neue Werte, solange der Rechner geöffnet ist, bis Du es selbst änderst.

Der Ergebnis-Knopf unten zeigt den vorgeschlagenen Bolus. Tippst Du darauf, wirst Du um Bestätigung gebeten, bevor Insulin abgegeben wird. Solange die Bestätigung offen ist, gibt der Loop keinen SMB ab. Der Bolus, den Du bestätigst, stimmt also noch. Wird in diesem Moment ein SMB abgegeben, wartet **OK**, bis er abgeschlossen ist.

Gut zu wissen:

* Liegt der berechnete Bolus über Deinem **[maximalen Bolus](#Preferences-maximum-bolus)**, wird er auf den maximalen Bolus verringert, und die Bestätigung zeigt die Warnung „Bolus Einschränkung angewendet“. Ein [QuickWizard](../DailyLifeWithAaps/QuickWizards.md) wird stattdessen abgelehnt.
* Wird der Bolus nur aufgezeichnet (zum Beispiel, während die Pumpe getrennt ist), bleibt der Hinweis „**Bolus wird nur aufgezeichnet (Die Pumpe gibt kein Insulin ab!)**“ oben im Dialog stehen, auch wenn Du scrollst.
* Ein Bolus, den Du selbst abgibst, hat Vorrang vor einem [SMB](#Open-APS-features-super-micro-bolus-smb), der noch auf die Abgabe wartet: Der SMB wird verworfen, und der Loop rechnet neu. Wird gerade ein SMB abgegeben, wird Dein Bolus mit der Meldung „Ein SMB wird gerade abgegeben. Versuche es erneut, sobald die Abgabe abgeschlossen ist.“ abgelehnt. Es wird kein Insulin abgegeben, und mit diesem Bolus eingegebene Kohlenhydrate werden nicht gespeichert: Warte einen Moment und gib sie erneut ein.

(AapsScreens-wrong-cob-detection)=

#### Fehlerhafte Erkennung der aktiven Kohlenhydrate (COB)

![Slow carb absorption](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Wenn Du nach Verwendung des Bolus-Rechners, die oben gezeigte Warnung siehst, hat **AAPS** erkannt, dass die aktiven Kohlenhydrate (COB) möglicherweise falsch berechnet wurden. Wenn Du kurz nach einer vorangegangenen Mahlzeit (mit noch aktiven Kohlenhydraten) erneut einen Bolus abgeben willst, solltest Du Dir der Gefahr einer Überdosierung bewusst sein!

Für mehr Details, schaue bitte in den Hinweisen auf der Seite [Berechnung der aktiven Kohlenhydrate (COB)](#CobCalculation-detection-of-wrong-cob-values) nach.

Du suchst den Reiter **Aktionen** aus **AAPS** 3.x? Seine Funktionen sind auf den Startbildschirm, in das Fenster **Verwalten** und in die Schnellstart-Leiste umgezogen: siehe [Wo ist der Reiter Aktionen geblieben?](#screens-action-tab).

(aaps-screens-careportal)=

## Careportal-Einträge

Die Alter und Füllstände in der [Statuszeile](#screens-sensor-level-battery) (Sensor, Insulin, Kanüle, Pumpenbatterie) beruhen auf Careportal-Einträgen: **Nadelwechsel/Füllen** (erfasst Wechsel von Setzstelle und Insulinpatrone), **Sensor gesetzt** und **Pumpenbatterie-Wechsel**.

Du kannst sie im aufgeklappten Statusbereich auf dem Startbildschirm, im Fenster **Verwalten** oder mit [Schnellstart](../DailyLifeWithAaps/QuickLaunch.md)-Knöpfen eintragen.

**Nadelwechsel/Füllen** erfasst einen Wechsel der Setzstelle und/oder der Insulinpatrone und kann eine Füllmenge abgeben:

![Prime/Fill dialog](../images/dialogs/prime_fill.png)

**Sensor gesetzt** und **Pumpenbatterie-Wechsel** fragen nur nach dem Zeitpunkt des Ereignisses:

![Sensor Insert dialog](../images/dialogs/sensor_insert.png)

![Pump Battery Change dialog](../images/dialogs/pump_battery_change.png) Die Einträge Bewegung, Ankündigung, Frage und Notiz entsprechen dem Careportal von Nightscout und sind besondere Formen von Notizen.

Scrolle im Fenster **Verwalten** nach unten und tippe auf **Careportal**, um diese Einträge anzuzeigen: **BZ-Test**, **Notiz**, **Bewegung**, **Frage** und **Ankündigung**.

![Careportal section of the Manage sheet](../images/v4/Screens/manage_sheet_careportal.png)

Bei **BZ-Test**, **Frage** und **Ankündigung** kannst Du einen Glukosewert (vom Messgerät, vom Sensor oder aus einer anderen Quelle), eine Notiz und den Zeitpunkt des Ereignisses eingeben. Bei **Frage** und **Ankündigung** ist die Glukose-Zeile eingeklappt und zeigt neben dem Wert die Art der Messung: Änderst Du den Wert, wechselt die Art von **Sensor** zu **Messgerät**.

![Question with the folded glucose row](../images/dialogs/careportal_question.png)

![BG Check dialog](../images/dialogs/careportal_bg_check.png)

Bei **Notiz** und **Bewegung** kannst Du eine Dauer (eingeklappte Zeile: **-** / **+** verwenden oder auf den Pfeil tippen, um sie einzutippen), eine Notiz und den Zeitpunkt des Ereignisses eingeben:

![Exercise dialog](../images/dialogs/careportal_exercise.png)

In allen diesen Dialogen (**Nadelwechsel/Füllen**, **Sensor gesetzt**, **Pumpenbatterie-Wechsel** und die Careportal-Einträge) verwendet der Zeitpunkt des Ereignisses dieselbe Zeile **Zeit** wie der [Insulin-Dialog](#aaps-screens-buttons-insulin) und der Bolus-Rechner: Verschiebe die Zeit mit **-** / **+** in 5-Minuten-Schritten (bis zu einer Woche zurück und 12 Stunden voraus) oder tippe auf den Pfeil, um ein beliebiges Datum und eine Uhrzeit auszuwählen.

## Wechsel der Setzstellen (Site Rotation)

**Verwalten → Wechsel der Setzstellen** erfasst auf einer Körperkarte, wo jede Kanüle und jeder Sensor gesetzt wurde, damit Du die Setzstellen wechseln kannst: siehe [Wechsel der Setzstellen](#Aapsscreens-site-rotation) auf der Seite Pumpen und Kanülen.

**TDD** (Tagesgesamtdosis) und die Faustregel für das Verhältnis von Basal zu Bolus werden beim [Reiter Insulin der Statistiken](#reviewing-tdd) erklärt.

(AapsScreens-insulin-profile)=

## Insulin

![Insulin screen](../images/manage/insulin_profile.png)

**Verwalten → Insulineinstellungen** zeigt und verwaltet Deine Insulinkonfigurationen. Jede Konfiguration wird auf einer Karte mit ihrem **Wirkmaximum** und der **[DIA](#Config-Builder-insulin-dia)** angezeigt; die verwendete ist mit **AKTIV** markiert. Unter der Karte siehst Du die Aktivitätskurve. Kurzbezeichnung, Wirkmaximum und DIA kannst Du bei jeder Konfiguration außer der aktiven bearbeiten. Um das verwendete Insulin zu wechseln, [füge eine neue Konfiguration hinzu und aktiviere sie](#Config-Builder-insulin-change-active).

Unter [Insulinwirkdauer](#Config-Builder-insulin-dia) erfährst Du mehr darüber, was sie ist und wie Du sie einstellst.

## Status der Pumpe

![Virtual Pump status screen](../images/v4/Pumps/virtual_pump_screen.png)

**Verwalten → Pumpe** (oder **Konfiguration → Pumpe → Modul öffnen**) zeigt den Status Deiner Pumpe: letzte Verbindung, Basis-Basalrate, Batterie, Reservoir …

* Die angezeigten Informationen hängen von Deinem Pumpenmodell ab.
* Zu den Details schaue bitte auf die [Pumpen-Seite](../Getting-Started/CompatiblePumps.md).

## Loop, AMA / SMB

**Konfiguration → Loop → Modul öffnen** (und **Konfiguration → APS → Modul öffnen**) zeigen Details zu den Berechnungen des Algorithmus und warum **AAPS** so handelt, wie es handelt: letzter Lauf, die daraus folgende Anforderung und die Beschränkungen. Der Bildschirm **Loop** listet nur die Beschränkungen auf, die die abgegebene temporäre Basalrate oder den SMB tatsächlich begrenzt haben (und, falls das so ist, warum Closed Loop nicht erlaubt ist). Der Bildschirm **APS** listet jede Beschränkung auf, die in die Berechnung eingegangen ist.

Die Berechnung erfolgt jedes Mal, wenn das System einen neuen CGM-Wert erhält.

Weitere Details findest Du im [APS-Abschnitt der Seite Konfiguration](#Config-Builder-aps).

(aaps-screens-profile)=

## Profil

![Profil](../images/screens/Screenshots_Profile.png)

**Verwalten → Profil** (oder ein Tippen auf den Profilnamen auf dem Startbildschirm) öffnet den Profil-Bildschirm: Deine Profile als Karten zum Durchwischen, mit Knöpfen zum Hinzufügen, Bearbeiten, Klonen, Löschen und **Aktivieren** eines Profils.

Das Profil enthält Informationen zu Deinen individuellen Diabetes-Einstellungen. Die eigene Seite zum Thema **[Profil](../SettingUpAaps/YourAapsProfile.md)** enthält tiefergehende Informationen dazu.

## Automatisierung

![Automatisierung](../images/v4/Screens/automation_overview.png)

**Verwalten → Automatisierung** listet Deine Automatisierungsregeln auf. Schaue Dir die [eigene Seite](../DailyLifeWithAaps/Automations.md) hierzu an.

## Nightscout-Client

![Nightscout-Client](../images/screens/Screenshots_NSClient.png)

**Konfiguration → Kommunikation → NSClientV3 → Modul öffnen** zeigt den Status der Verbindung zu Deiner Nightscout-Seite: URL, Websocket-Status, Warteschlange und ein Protokoll der Synchronisierung.

Einstellungen können in den [NSClient-Einstellungen](#Preferences-nsclient) geändert werden.

Für die Fehlerbehebung schlage auf der [dieser Seite](../GettingHelp/TroubleshootingNsClient.md) nach.

(aaps-screens-bg-source)=

## BZ-Quelle - xDrip+, BYODA …

![BG Source screen](../images/screens/Screenshots_BGSource.png)

**Konfiguration → BZ-Quelle → Modul öffnen** zeigt die Historie der CGM-Werte und bietet die Möglichkeit, Werte bei Fehlern (z. B. Kompressionstief) oder doppelte Werte zu entfernen.

## Behandlungsverlauf

Öffne das **Menü** (☰) und wähle **Behandlungsverlauf**, um alles anzusehen, zu prüfen und zu korrigieren, was **AAPS** aufgezeichnet hat: Kohlenhydrate und Boli, temporäre Basalraten, temporäre Ziele, Profilwechsel, Careportal-Einträge, Wechsel des Loop-Modus und Benutzereinträge. Siehe [Behandlungsverlauf](#aaps-screens-treatments) auf der Seite zur Auswertung Deiner Daten.

## Historie

![History browser](../images/v4/Screens/history_browser.png)

Öffne das **Menü** (☰) und wähle **Historie**.

Zeigt die **AAPS**-Historie (d. h. die historischen Verläufe) an. Siehe dazu auch [Deine Daten reviewen > AAPS-Historie](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Statistics

![Statistics](../images/v4/Screens/statistics.png)

Öffne das **Menü** (☰) und wähle **Statistiken**.

Zeigt Dir auf vier Reitern Statistiken zu Deiner Tagesgesamtdosis, zur Zeit im Zielbereich, zu Deinem Glukoseprofil über den Tag (AGP) und zu Deinem Insulinzyklus. Siehe dazu auch [Deine Daten reviewen > AAPS-Statistiken](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Profile Helper

Öffne das **Menü** (☰) und wähle **Profil-Helfer**.

![Profile helper](../images/screens/profile_helper.png)

Mit dem Profil-Helfer kannst Du Profile vergleichen und Startprofile für Kinder erstellen. Siehe [Dein AAPS-Profil](../SettingUpAaps/YourAapsProfile.md) – Abschnitte [Ein Profil für ein Kind neu erstellen](#your-aaps-profile-profile-from-scratch-for-a-kid) und [Zwei Profile vergleichen](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Widgets für den Startbildschirm

**AAPS** bietet fünf Widgets, die Du auf dem Startbildschirm Deines Smartphones einfügen kannst, um Deine Daten zu sehen, ohne die App zu öffnen. Siehe die eigene Seite [Widgets für den Startbildschirm](../DailyLifeWithAaps/Widgets.md).

![AAPS widgets on the home screen](../images/widgets/home_widgets_full_circle_small.png)