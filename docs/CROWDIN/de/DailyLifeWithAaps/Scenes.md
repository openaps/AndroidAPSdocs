(scenes)=
# Szenen (Voreinstellungen für bestimmte Situationen)

Eine **Szene** ist eine benannte Voreinstellung, die **mehrere Aktionen auf einmal** ausführt – zum Beispiel eine Voreinstellung *Schlaf*, *Bewegung* oder *Krankheitstag*, die mit einem einzigen Tippen Dein Profil wechselt, ein temporäres Ziel setzt, SMB ein- oder ausschaltet und eine Careportal-Notiz einträgt, auf Wunsch für eine festgelegte Dauer.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Was ist eine Szene

Statt jedes Mal mehrere Dinge von Hand zu ändern, wenn eine wiederkehrende Situation eintritt, richtest Du sie einmal als Szene ein und aktivierst sie mit einem Tippen. Eine Szene kann jede dieser Aktionen bündeln:

- **Profilwechsel** – das Profil wechseln und/oder es prozentual anpassen (z. B. 70 %).
- **Temporäres Ziel** – ein temporäres Ziel setzen (z. B. *Aktivität*, *Bald essen* oder einen eigenen Wert).
- **SMB ein/aus** — Super-Mikro-Boli ein- oder ausschalten, solange die Szene aktiv ist. Die Szene ändert Deine Einstellung **SMB aktivieren** nicht: Solange sie läuft, entscheidet die Szene. Wenn die Szene endet, gilt wieder die Einstellung.
- **AAPS-Modus** – den AAPS-Modus ändern (z. B. auf einen vorsichtigeren Modus).
- **Careportal-Notiz** – ein Ereignis eintragen (z. B. *Bewegung*, *Krankheit*), damit es im Diagramm und in Nightscout erscheint.

Eine Szene hat außerdem eine **Dauer** – eine feste Zeit (Minuten/Stunden/Tage) oder *Unbegrenzt (manuelles Ende)* – und eine **Aktion am Ende**, die ausgeführt wird, wenn sie endet: entweder eine **Benachrichtigung**, oder sie kann in eine andere Szene **übergehen** (zum Beispiel *Krankheitstag → Bewegung*).

---

## Szenen verwalten

Öffne **Verwalten → Szenen**, um Deine Szenen anzusehen, zu erstellen, zu bearbeiten, ein- oder auszuschalten und neu zu ordnen.

![The Scenes management screen](../images/v4/Scenes/scenes_list.png)

Jede Szenen-Karte zeigt:

- ein **Kästchen**, um die Szene ein- oder auszuschalten,
- ein **Symbol** und einen **Namen**,
- eine Zusammenfassung – *„N Aktionen, Dauer“* – und die **→ Folgeszene**, wenn sie in eine andere übergeht,
- und drei Knöpfe: **▶ aktivieren**, **✏️ bearbeiten**, **🗑️ löschen**.

Tippe auf den Knopf **+**, um eine neue Szene zu erstellen.

---

## Eine Szene erstellen oder bearbeiten

### Mit einer Vorlage beginnen

Um eine Szene zu **erstellen**, tippe im Bildschirm Szenen auf den Knopf **+**. Der erste Schritt ist **Mit einer Vorlage beginnen**: Wähle eine fertige Szene für eine typische Situation – *Bewegung*, *Krankheitstag*, *Krankheitstag — Erbrechen*, *Schlaf*, *Nach der Bewegung (Nacht)*, *Vor der Mahlzeit*, *Alkohol*, *Autofahren*, *Baden*, *Lutealphase*, *Heißes Wetter*, *Medizinischer Eingriff* – oder beginne mit einer *Leeren Vorlage*. Jede Vorlage **füllt die empfohlenen Aktionen vor**, und Du kannst in den folgenden Schritten alles anpassen. Die Vorlage *Schlaf* dauert zum Beispiel 8 Stunden und setzt ein temporäres Ziel: Sie wählt Deine Vorlage *Benutzerdefiniert* für temporäre Ziele, falls Du eine hast; sonst wählst Du im Schritt *Temporäres Ziel* eine Vorlage aus.

![“Start from template” — pick a starting point](../images/v4/Scenes/templates_picker.png)

Nachdem Du eine Vorlage gewählt hast, wird ihr Zweck erklärt – *wann* und *warum* Du sie verwendest –, bevor es weitergeht:

![A template's explanation](../images/v4/Scenes/template_explanation.png)

### Die Aktionen Schritt für Schritt durchgehen

Der Rest des Editors ist ein kurzer Assistent, der Dich **Schritt für Schritt** führt. Jeder Schritt ist eine Art von Aktion mit einem Schalter *„… in die Szene aufnehmen“* – schalte ihn nur bei den Aktionen ein, die diese Szene ausführen soll, und lass die übrigen aus.

![The scene editor — the Profile switch step](../images/v4/Scenes/scene_editor.png)

Gehe die Schritte mit **Weiter**/**Zurück** durch: *Profilwechsel*, *Temporäres Ziel*, *SMB*, *AAPS-Modus*, *Careportal-Notiz*, dann die **Dauer**, die **Aktion am Ende** (benachrichtigen oder in eine andere Szene übergehen) und zum Schluss **Name und Symbol** der Szene. Speichere, wenn Du fertig bist. (Um eine vorhandene Szene zu **bearbeiten**, tippe auf ihren Knopf **✏️** – Du landest direkt in diesen Schritten.)

Jeder Schritt beginnt mit einer kurzen Erklärung, was die Aktion bewirkt. So sehen die Schritte aus, hier mit der Vorlage *Bewegung*:

**Temporäres Ziel** — gib den Zielwert ein. Die Knöpfe **Lade Ziel von** darunter kopieren das Ziel einer Deiner Vorlagen für temporäre Ziele. Die Szene behält ihren eigenen Wert: Wenn Du die Vorlage später änderst, ändert sich die Szene nicht.

![The Temporary target step](../images/v4/Scenes/scene_editor_step3.png)

**SMB** – SMB aktivieren oder deaktivieren, solange die Szene aktiv ist:

![The SMB step](../images/v4/Scenes/scene_editor_step4.png)

**AAPS-Modus** – den AAPS-Modus optional ändern:

![The Running mode step](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** – Ereignistyp und Notiz, die eingetragen werden:

![The Careportal step](../images/v4/Scenes/scene_editor_step6.png)

**Dauer** – wie lange die Szene aktiv bleibt; 0 bedeutet, bis Du sie selbst beendest:

![The Duration step](../images/v4/Scenes/scene_editor_step7.png)

**Folgeszene** – optional die Szene, die startet, wenn diese endet:

![The Follow-up scene step](../images/v4/Scenes/scene_editor_followup.png)

**Szene** – Name und Symbol. Tippe zum Speichern auf **Fertigstellen**:

![The name and icon step](../images/v4/Scenes/scene_editor_step9.png)

---

## Eine Szene aktivieren

Aktiviere eine Szene in der Liste **Szenen** (Knopf **▶**) oder über den Eintrag **Szenen** in der unteren Navigationsleiste. Im Fenster **Szenen** der unteren Navigationsleiste zeigt jede Szene dieselbe Zusammenfassung wie in der Liste der Szenen, und der **Stift** oben im Fenster öffnet **Verwalten → Szenen**, um Deine Szenen zu erstellen oder zu bearbeiten.

![The Scenes sheet of the bottom navigation](../images/v4/Scenes/scenes_sheet.png)

Ist der [Bolus-Schutz](#Preferences-protection) eingeschaltet, fragt **AAPS** danach, bevor eine Szene startet oder endet. Zum Ändern einer Szene ist dagegen der [Schutz der Einstellungen](#Preferences-settings-protection) nötig.

Bevor irgendetwas übernommen wird, bekommst Du eine **Bestätigung**, die genau auflistet, was die Szene tun wird, damit Du es prüfen kannst:

![Scene activation confirmation, listing the bundled actions](../images/v4/Scenes/scene_confirmation.png)

Geht die Szene in eine andere über, endet die Bestätigung mit **→** und dem Namen dieser Folgeszene, genauso wie in der Liste der Szenen.

Startest Du die Szene über den Eintrag **Szenen** der unteren Navigationsleiste, ist die Bestätigung ein einfacherer Dialog mit derselben Liste von Aktionen. Tippe zum Aktivieren auf **OK**:

![Scene confirmation when started from the bottom navigation](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Nach Deiner Bestätigung werden die Aktionen ausgeführt, und die **aktive Szene** wird oben in der Übersicht mit einem Knopf **Szene beenden** angezeigt. Geht die Szene in eine andere über, nennt der Hinweis auch diese Folgeszene:

![The active-scene banner on the overview, with the End Scene button](../images/v4/Scenes/scene_active_banner.png)

Die Aktionen der Szene bleiben wirksam, bis:

- ihre **Dauer** abläuft (dann wird die **Aktion am Ende** ausgeführt – eine Benachrichtigung oder der Übergang in die nächste Szene), oder
- Du auf **Szene beenden** tippst, um sie von Hand zu beenden. Geht die Szene in eine andere über, hast Du zwei Möglichkeiten: **Zu … springen**, also zur Folgeszene (die aktive Szene endet, und die Folgeszene startet sofort), oder **Szene beenden** (die aktive Szene endet, und die Folgeszene startet nicht).

Eine Szene ohne Folgeszene fragt nur nach Deiner Bestätigung:

![End Scene dialog](../images/v4/Scenes/scene_end_dialog.png)

Beim Beenden einer Szene werden ihre Änderungen **rückgängig gemacht** (zum Beispiel der Profilwechsel und das temporäre Ziel, die sie gestartet hat). Der Dialog **Szene beenden** listet auf, was rückgängig gemacht wird, zum Beispiel *Temporäres Ziel beenden*, *Profiländerung rückgängig machen*, *SMB wieder aktivieren* oder *Überschreibung des AAPS-Modus aufheben*. Careportal-Einträge, die die Szene angelegt hat, bleiben bestehen: Der Dialog zeigt dann *Careportal-Einträge werden nicht rückgängig gemacht*. Die Bestätigung fragt *Szene "..." beenden und Änderungen rückgängig machen?* und listet auf, was rückgängig gemacht wird, eine Zeile pro Änderung: zum Beispiel *Temporäres Ziel beenden*, *Profiländerung rückgängig machen*, *SMB wieder aktivieren* oder *Überschreibung des AAPS-Modus aufheben*. Careportal-Notizen bleiben bestehen: Die Liste endet dann mit *Careportal-Einträge werden nicht rückgängig gemacht*. Du erhältst dieselbe Bestätigung, egal ob Du die Szene über den Hinweis auf dem Startbildschirm oder über den Bildschirm Szenen beendest.

Solange eine Szene aktiv ist, bleibt das Fenster **Szenen** der unteren Navigationsleiste verfügbar, um eine andere Szene zu starten:

![The Scenes sheet while a scene is active](../images/v4/Scenes/scenes_sheet_active.png)

Läuft die Dauer von selbst ab, werden die Änderungen sofort rückgängig gemacht, und der Hinweis wechselt zu **Szene beendet** mit einem Knopf **Schließen**. Schließen entfernt nur den Hinweis vom Bildschirm – die Szene selbst ist schon vorbei, deshalb laufen Automatisierungsregeln und eine Folgeszene weiter, ohne darauf zu warten.

(scenes-change-running)=
### Die laufende Szene ändern

Du musst eine Szene nicht beenden, um sie anzupassen. Solange eine Szene läuft, zeigt eine Karte oben im Fenster **Szenen**, was sie gerade macht: den **Profil-Prozentsatz**, das **Ziel**, **SMB** und die **End**zeit. Um das Fenster zu öffnen, tippe in der unteren Navigationsleiste auf **Szenen** oder tippe auf dem Startbildschirm auf den Szenen-Hinweis.

- Ändere einen Wert mit **−** und **+**. Der Profil-Prozentsatz ändert sich in Schritten von 5. Ein geänderter Wert wird in der Akzentfarbe angezeigt.
- Tippe auf **Anwenden**. Wie beim Starten einer Szene bekommst Du eine Bestätigung, die die Änderung auflistet, bevor etwas angewendet wird.
- **Ende** beendet die Szene.

Ein Wert, den die Szene nicht setzt, zeigt, was gerade gilt. Wenn Du ihn änderst, wird er Teil der Szene und endet mit ihr. Eine Szene ohne Ende zeigt *bis Du sie beendet hast*: Ihr Ende kann nicht verschoben werden. Das Ändern des Endes sendet nichts Neues an die Pumpe. Eine Folgeszene verschiebt sich mit dem neuen Ende.

(scenes-ongoing)=
### Die fortlaufende Szene

Wenn keine Szene läuft, heißt die Karte oben im Fenster **Szenen** **Fortlaufend** (*Ändere den Profil-Prozentsatz, das Ziel oder SMB für eine Weile*). Tippe darauf, um sie zu öffnen, stelle die gewünschten Werte und die Endzeit ein und tippe dann auf **Start**. Das startet eine Szene, die nur aus diesen Werten besteht:

- Sie wird nicht in Deiner Liste der Szenen gespeichert.
- Sie hat immer ein Ende. Die Karte schlägt eine Stunde ab jetzt vor. Verschiebe das Ende nach Bedarf.
- Sobald sie läuft, verhält sie sich wie jede andere Szene: Du kannst sie über dieselbe Karte ändern oder beenden.

Wegen der fortlaufenden Szene ist der Knopf **Szenen** der unteren Navigationsleiste auch dann da, wenn Du noch keine Szene erstellt hast.

(scenes-locks)=
### Was Du nicht ändern kannst, solange eine Szene läuft

Eine laufende Szene besitzt das temporäre Ziel und das Profil, damit ihr Ende rückgängig machen kann, was sie gesetzt hat. Solange eine Szene läuft:

- Ein einzelner **Profilwechsel** oder ein einzelnes **temporäres Ziel** wird abgelehnt, mit der Meldung *Szene „…“ wird ausgeführt. Nimm eine Änderung in der Szene vor oder beende die Szene zuerst.* Das gilt genauso für das Smartphone, **AAPSClient**, SMS-Befehle und die Smartwatch. Ändere stattdessen den Wert in der Szene (siehe oben) oder beende die Szene.
- Auf dem Startbildschirm öffnet ein Tippen auf das Profil oder auf das Ziel das Fenster **Szenen** statt des Bildschirms Profil oder Temporäres Ziel.
- Ein temporäres Ziel **Hypo** ist immer erlaubt, ebenso sein Beenden. Solange ein temporäres Ziel Hypo läuft, öffnet das Ziel auf dem Startbildschirm wie gewohnt den Bildschirm Temporäres Ziel.
- Ein Bolus mit einem temporären Ziel *Bald essen* wird trotzdem abgegeben. Nur das temporäre Ziel wird weggelassen, und die Bestätigung meldet *Temp Ziel nicht gesetzt: Szene „…“ wird ausgeführt*.
- [Autotune](../AdvancedOptions/Autotune.md) behält sein optimiertes Profil, wartet aber mit dem Profilwechsel, bis die Szene beendet ist.
- Der **AAPS-Modus** und die Einstellung **SMB aktivieren** sind nicht gesperrt. Unter **SMB aktivieren** sagt Dir ein Hinweis, wenn eine Szene über SMB entscheidet, zum Beispiel *Szene Sport schaltet SMB aus. Diese Einstellung gilt erneut, wenn die Szene endet.* Wenn eine Szene SMB ausschaltet, meldet das Loop-Ergebnis *SMB deaktiviert durch Szene …*. Eine Szene kann SMB auch einschalten, aber Deine Ziele (Objectives), Deine Pumpe, der AAPS-Modus und das maximale IOB können SMB trotzdem verbieten.

---

## Szenen über Automatisierungen auslösen

Eine Szene muss nicht von Hand gestartet werden – die **Automatisierung** kann das für Dich erledigen. Fügst Du einer Automatisierungsregel eine Aktion hinzu (**Verwalten → Automatisierung**), hat die Auswahl der Aktionen eine Kategorie **Szenen**:

- **Szene ausführen** – aktiviert eine Szene, wenn die Bedingungen der Regel erfüllt sind (zum Beispiel zu einer bestimmten Uhrzeit, wenn Du irgendwo ankommst oder wenn die Glukose eine Schwelle überschreitet).
- **Szene stoppen** — eine Szene beenden, bevor ihre Dauer abläuft, zum Beispiel wenn Du einen Ort verlässt. Die Aktion beendet die gewählte Szene nur, wenn genau diese Szene gerade läuft, und sie startet die Folgeszene nicht.
- **Szene aktivieren** / **Szene deaktivieren** – macht eine Szene verfügbar (oder nicht verfügbar), ohne sie zu starten.

![The “Scenes” actions in the Automation action picker](../images/v4/Scenes/automation_scene_action.png)

Die Automatisierung kann auch **auf eine Szene reagieren**: Die Liste der Bedingungen enthält eine Bedingung **Szene**, sodass eine Regel nur ausgeführt wird, solange eine bestimmte Szene aktiv ist. Zusammen mit der **Aktion am Ende** einer Szene (rückgängig machen, benachrichtigen oder in eine andere Szene übergehen) können Szenen so automatisch starten, aufeinander folgen und enden.

Solange eine Szene läuft, werden die Automatisierungs-Aktionen nicht ausgeführt, die ein temporäres Ziel starten oder stoppen, das Profil wechseln oder den Profil-Prozentsatz ändern, weil diese Werte der Szene gehören. Damit eine Regel von einer Szene zur nächsten wechseln oder nach einer Szene ein temporäres Ziel setzen kann, setze **Szene stoppen** an die erste Stelle in der Liste der Aktionen der Regel — siehe [Die Reihenfolge der Aktionen](#Automations-order-of-actions).

---

## Szenen mit Master/Client und Smartwatch

**Die aktive Szene wird auf allen gekoppelten Geräten abgeglichen** – aktivierst Du sie auf einem Smartphone, zeigen die anderen sie auch an.

Ein gekoppelter **Client** (**AAPSClient**) kann eine Szene ebenfalls aktivieren, ändern oder beenden und die fortlaufende Szene starten: Die Anfrage wird an den **Master** gesendet. Er formuliert die Bestätigung und wendet sie auf seinen eigenen Zustand an. Das erfordert die [Rolle](#client-master-control-roles) *Betreuer* oder höher und dieselbe **AAPS**-Version auf beiden Smartphones. Wie das funktioniert, steht unter [Master ↔ Client-Steuerung](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### Von einer Wear OS-Smartwatch

Szenen gibt es auf einer **Wear OS-Smartwatch** als **Szenen-Kachel**. Wische im Kachel-Karussell der Smartwatch zur Kachel **Szene** (füge sie zuerst aus der Kachel-Liste des Karussells hinzu, falls sie noch nicht da ist) und tippe auf die Szene, die Du starten willst:

![The Scene tile on a Wear OS watch](../images/v4/Scenes/scene_watch_tile.png)

Die Kachel hat vier Plätze. Standardmäßig füllt sich jeder Platz **automatisch** mit der nächsten Deiner eingeschalteten Szenen, in der Reihenfolge, die sie auf dem Smartphone haben. Um selbst zu wählen, **drücke lange auf die Kachel** und öffne ihre Einstellungen: Für jeden der vier Plätze kannst Du **Automatisch** beibehalten, eine **bestimmte Szene** festlegen oder **Kein(e)** wählen, um den Platz leer zu lassen. Ein Platz, der auf eine inzwischen gelöschte oder ausgeschaltete Szene festgelegt ist, zeigt **Nicht verfügbar** – wähle dafür eine andere Szene.

Die Smartwatch zeigt dann eine Bestätigung – tippe auf **✓**, um zu aktivieren, oder wische zurück, um abzubrechen:

![Confirming a scene on the watch](../images/v4/Scenes/scene_watch_confirm.png)

Genau wie bei einem Client **formuliert der Master die Bestätigung und führt die Szene aus**; die Smartwatch leitet die Anfrage nur weiter (über das Client-Smartphone, wenn die Smartwatch mit einem Client gekoppelt ist).

Solange eine Szene läuft – oder ihr Hinweis **Szene beendet** noch auf dem Smartphone steht –, zeigt die Kachel einen Knopf **Ende** mit dem Namen der Szene darunter. Tippe darauf, um die aktive Szene zu beenden oder den übrig gebliebenen Hinweis zu entfernen, direkt vom Handgelenk aus.

Geht die laufende Szene in eine andere über, zeigt die Kachel außerdem einen Knopf **Überspringen** mit dem Namen der Folgeszene darunter. Das sind dieselben zwei Möglichkeiten wie auf dem Smartphone:

- **Ende** – die aktive Szene endet. Die Bestätigung weist darauf hin, dass die Folgeszene nicht startet.
- **Überspringen** – die aktive Szene endet, und die Folgeszene startet sofort. Die Bestätigung nennt beide Szenen.

Der [Bildschirm Loop-Status](#WearOsSmartwatch-loop-status) der Smartwatch zeigt ebenfalls die aktive Szene, ihre verbleibende Zeit und ihre Folgeszene.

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
