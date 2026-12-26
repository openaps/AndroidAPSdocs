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
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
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

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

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

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![The Scenes sheet while a scene is active](../images/v4/Scenes/scenes_sheet_active.png)

Läuft die Dauer von selbst ab, werden die Änderungen sofort rückgängig gemacht, und der Hinweis wechselt zu **Szene beendet** mit einem Knopf **Schließen**. Schließen entfernt nur den Hinweis vom Bildschirm – die Szene selbst ist schon vorbei, deshalb laufen Automatisierungsregeln und eine Folgeszene weiter, ohne darauf zu warten.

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

## Szenen über Automatisierungen auslösen

Eine Szene muss nicht von Hand gestartet werden – die **Automatisierung** kann das für Dich erledigen. Fügst Du einer Automatisierungsregel eine Aktion hinzu (**Verwalten → Automatisierung**), hat die Auswahl der Aktionen eine Kategorie **Szenen**:

- **Szene ausführen** – aktiviert eine Szene, wenn die Bedingungen der Regel erfüllt sind (zum Beispiel zu einer bestimmten Uhrzeit, wenn Du irgendwo ankommst oder wenn die Glukose eine Schwelle überschreitet).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Szene aktivieren** / **Szene deaktivieren** – macht eine Szene verfügbar (oder nicht verfügbar), ohne sie zu starten.

![The “Scenes” actions in the Automation action picker](../images/v4/Scenes/automation_scene_action.png)

Die Automatisierung kann auch **auf eine Szene reagieren**: Die Liste der Bedingungen enthält eine Bedingung **Szene**, sodass eine Regel nur ausgeführt wird, solange eine bestimmte Szene aktiv ist. Zusammen mit der **Aktion am Ende** einer Szene (rückgängig machen, benachrichtigen oder in eine andere Szene übergehen) können Szenen so automatisch starten, aufeinander folgen und enden.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Szenen mit Master/Client und Smartwatch

**Die aktive Szene wird auf allen gekoppelten Geräten abgeglichen** – aktivierst Du sie auf einem Smartphone, zeigen die anderen sie auch an.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Wie das funktioniert, steht unter [Master ↔ Client-Steuerung](../RemoteFeatures/ClientMasterControl.md).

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
