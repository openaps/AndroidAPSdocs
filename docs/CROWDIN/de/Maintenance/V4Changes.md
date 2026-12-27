(v4-changes)=
# Änderungen mit AAPS Version 4

Diese Seite gibt einen Überblick über die wichtigsten **Verhaltensänderungen** zwischen **AAPS** v3 und v4 – Dinge, die anders funktionieren, verschoben oder entfernt wurden – damit Du weißt, was auf Dich zukommt. Siehe auch die [Release Notes](ReleaseNotes.md) und die [Update-Anleitung](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 wurde entfernt

**AAPS** v3 enthielt **zwei** Module zur Synchronisation mit Nightscout:

- **NSClient** – der bisherige Client (die alte REST- bzw. socket.io-API von Nightscout, auch *„v1“* genannt) und
- **NSClientV3** – der Client für die neuere **API v3** von Nightscout.

In **AAPS** v4 wurde das alte Modul **NSClient (v1)** **entfernt**. Für die Synchronisation mit Nightscout gibt es jetzt nur noch **NSClientV3**.

```{admonition} What you need to do
:class: important
Falls bei Dir (oder Deinem **AAPSClient**-Follower) noch das alte Modul **NSClient (v1)** für die Synchronisation lief, wechsle vor oder nach dem Update zu **NSClientV3**:

- Öffne **[Konfiguration](../SettingUpAaps/ConfigBuilder.md) → Kommunikation → NSClientV3**.
- Gib Deine **Nightscout-URL** und ein **Zugriffstoken** ein (NSClientV3 verwendet ein Zugriffstoken, *nicht* das alte API Secret – siehe [Token erstellen](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Deine Nightscout-Seite muss die **API v3** unterstützen (Nightscout 15 oder neuer). Ab **AAPS** 4.0.2 muss es Nightscout **15.0.9** oder neuer sein, siehe [Lebensmittel werden über Nightscout geteilt](#v4changes-food-sync).
- Websockets sind für die Remote-Steuerung auf beiden Smartphones **zwingend**. Ab **AAPS** 4.0.2 gibt es dafür keine Einstellung mehr, siehe [Das Haupt-Smartphone lädt nur noch zu Nightscout hoch](#v4changes-nightscout-upload-only).
- Daten, die **NSClient (v1)** in Nightscout geschrieben hat, werden von der **vollständigen Synchronisierung** nicht übernommen, siehe [Das Haupt-Smartphone lädt nur noch zu Nightscout hoch](#v4changes-nightscout-upload-only).
```

Das betrifft nur die Verbindung zwischen App und Nightscout. Deine Daten in Nightscout bleiben unverändert.

---

## Die untere Navigationsleiste: Behandlungen, Szenen und Verwalten

In **AAPS** v3 hast Du Dich über eine Reihe von **Reitern** (Übersicht, Aktionen, Behandlungen, …) durch die App bewegt. Mehrere Funktionen waren **Module**, die Du in der Konfiguration aktiviert hast (**Aktionen**, **Automatisierung**, **Essen**, …).

In **AAPS** v4 gibt es keine Reiter mehr und damit auch nicht mehr das Augen-Kästchen in der Konfiguration, mit dem ein Modul als Reiter angezeigt wurde. Der Hauptbildschirm ist die **Übersicht**. Über die **untere Navigationsleiste** öffnest Du drei Fenster, die von unten hochklappen. **Aktionen, Automatisierung und Essen sind keine Module mehr** – in der [Konfiguration](../SettingUpAaps/ConfigBuilder.md) musst Du dazu nichts aktivieren. Ihre Funktionen findest Du jetzt in diesen Fenstern.

(v4changes-treatments)=
### Behandlungen – eingeben und abgeben

Im Fenster **Behandlungen** erfasst Du eine Behandlung oder gibst sie ab: **Bolus-Rechner**, **Insulin** (manueller Bolus), **Kohlenhydrate**, **Behandlung** (Insulin und Kohlenhydrate zusammen), **Kalibrierung**, **CGM** (öffnet Deine CGM-App, wenn eine eingerichtet ist) und Deine **[QuickWizards](../DailyLifeWithAaps/QuickWizards.md)**.

![The Treatments bottom sheet](../images/v4/BehavioralChanges/treatments_sheet.png)

Auf einer **Wear OS-Smartwatch** gibst Du dieselben Behandlungen über das **AAPS-Menü** der Smartwatch ein (Bolus-Rechner / Rechner, eCarbs, Behandlung, …):

![The treatment actions in the watch's AAPS menu](../images/v4/BehavioralChanges/treatments_watch.png)

### Szenen

Deine Voreinstellungen für bestimmte Situationen – siehe [Szenen](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Verwalten – verwalten und aktivieren

Im Fenster **Verwalten** verwaltest und aktivierst Du alles andere: **[Profil](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Insulineinstellungen** (Deine Insulin-Konfigurationen), **[Temporäres Ziel](../DailyLifeWithAaps/TempTargets.md)**, Vorlagen für **[QuickWizard](../DailyLifeWithAaps/QuickWizards.md)**, **[Szenen](../DailyLifeWithAaps/Scenes.md)**, **Automatisierung**, **Essen**, **Wechsel der Setzstellen**, **Pumpe**, **[Autorisierte Clients](../RemoteFeatures/ClientMasterControl.md)** – dazu die Pumpenaktionen, die früher im Reiter *Aktionen* waren (**Verzögerter Bolus**, **Temporäre Basalrate abbrechen**, **Nadelwechsel/Füllen**, **CGM-Sensor gesetzt**, **Pumpenbatterie-Wechsel**).

![The Manage bottom sheet](../images/v4/BehavioralChanges/manage_sheet.png)

Deine bestehenden Automatisierungsregeln und Essenseinträge bleiben alle erhalten. Geändert hat sich nur der Weg zu diesen Funktionen.

(screens-action-tab)=
#### Wo ist der Reiter Aktionen geblieben?

**AAPS** 3.x hatte einen Reiter „Aktionen“. In **AAPS** 4 findest Du seine Funktionen an anderen Stellen:

* **Profilwechsel** und **Prozentsatz des Profils**: Tippe auf dem Hauptbildschirm auf den [Profilnamen](#aaps-screens-profile--target) oder wähle **Verwalten → Profil**. Siehe [Prozentsatz des Profils auf dem Startbildschirm ändern](#ProfileSwitch-change-percentage).
* **Temporäres Ziel**: Tippe auf dem Hauptbildschirm auf das [Ziel](#aaps-screens-profile--target) oder wähle **Verwalten → Temporäres Ziel**.
* **Nadelwechsel/Füllen**, **CGM-Sensor gesetzt**, **BZ-Test** und die anderen Careportal-Einträge: im aufgeklappten [Statusbereich](#aaps-screens-careportal), unter **Verwalten** oder als [Schnellstart](../DailyLifeWithAaps/QuickLaunch.md)-Knöpfe.
* **Historie**, **Statistiken** (TDD): im **Menü** (☰).

```{admonition} Profile switch and profile percentage
:class: note
In **AAPS** v3 hat ein langer Druck auf den Profilnamen den Dialog für den Profilwechsel geöffnet (Prozentsatz, Dauer, temporäres Ziel für Aktivität). In **AAPS** v4 **tippst** Du auf den Profilnamen (oder wählst **Verwalten → Profil**) und dann unten rechts auf den runden Knopf **▶**. Dort findest Du dieselben Einstellungen. Siehe [Prozentsatz des Profils ändern](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## Schutz der Einstellungen sperrt jetzt auch die Verwaltungsbildschirme

In **AAPS** v3 hat der [Schutz der Einstellungen](#Preferences-settings-protection) nur dann nach Deinem Passwort gefragt, wenn Du die Einstellungen geöffnet hast. Im Reiter **Lokales Profil** konntest Du Profile trotzdem ohne Passwort anlegen oder ändern.

In **AAPS** v4 gilt der Schutz der Einstellungen auch für das Bearbeiten auf den Verwaltungsbildschirmen: **Profil**, **Insulineinstellungen**, **Temporäres Ziel** und **QuickWizard**. Sind Deine Einstellungen gesperrt, öffnen sich diese Bildschirme **schreibgeschützt**:

- Du kannst die Einträge durchsehen, mit **▶ Aktivieren** aktivieren oder verwenden.
- Die Knöpfe **Hinzufügen / Bearbeiten / Klonen / Löschen** sind **ausgeblendet**. Nur der **✏️ Stift** in der oberen Leiste zeigt, dass Du das Bearbeiten freischalten kannst.

![The read-only Profile screen — only Activate at the bottom, pencil in the top bar](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
Um einen Eintrag hinzuzufügen, zu bearbeiten, zu klonen oder zu löschen, tippe auf den **✏️ Stift** in der oberen Leiste und gib Dein Passwort für die Einstellungen ein (oder nutze die Biometrie). Dann erscheinen die Knöpfe.

Wenn Du Deine Einstellungen nicht schützen musst, kannst Du den Schutz der Einstellungen unter **Einstellungen → Schutz** ausschalten.
```

---

(v4changes-active-insulin)=
## Das verwendete Insulin kann nicht bearbeitet werden

In **AAPS** v3 konntest Du die DIA des verwendeten Insulins jederzeit ändern.

In **AAPS** v4 ist das Insulin, das unter **Verwalten → Insulineinstellungen** als **AKTIV** markiert ist, ausgegraut. Du kannst es weder bearbeiten noch löschen.

Beim Update übernimmt **AAPS** das Insulin und die DIA, die in Deinen Profilwechseln aus v3 schon gespeichert sind. Findet es ältere Einträge, bei denen zwar das Insulin bekannt ist, die DIA aber nicht, verwendet es dafür eine Standard-DIA und zeigt einmalig eine Meldung an, zum Beispiel *Für ältere Einträge war keine Insulinwirkdauer gespeichert, daher wurden 9,0 Stunden für Lyumjev verwendet. Prüfe Deine Insulineinstellungen – bereits migrierte Einträge werden danach nicht mehr geändert.* Wenn Du diese Meldung siehst, prüfe Deine Insulineinstellungen.

Wenn Du aus **AAPS** 3.x exportierte [Einstellungen importierst](#ExportImportSettings-import-from-aaps-3), wird das Insulin dieser Sicherung nicht importiert. Prüfe nach dem Import das Insulin, das in **Verwalten → Insulineinstellungen** mit **AKTIV** markiert ist.

```{admonition} What you need to do
:class: important
Um den DIA oder das Wirkmaximum zu ändern, lege mit **+** ein neues Insulin an, passe es an, speichere es und aktiviere es mit **▶ Aktivieren**. Siehe [Das verwendete Insulin wechseln](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## AAPSClient remote zu steuern erfordert eine Kopplung

In **AAPS** v3 hat der **AAPSClient** **AAPS** gesteuert, indem es Careportal-Behandlungen in Nightscout geschrieben hat. Einen Bolus abgeben konnte es nicht.

In **AAPS** v4 werden Client und Haupt-Smartphone (Master) einmal miteinander **gekoppelt**, und jeder Befehl wird signiert. Das Haupt-Smartphone prüft und bestätigt jeden Befehl, und ein Client kann jetzt auch einen Bolus abgeben.

- Jeder Client hat eine **[Rolle](#client-master-control-roles)**, die festlegt, was er darf.
- Behandlungen und Änderungen, die direkt in Nightscout eingegeben werden (Website, andere Apps), werden nicht mehr übernommen, siehe [Das Haupt-Smartphone lädt nur noch zu Nightscout hoch](#v4changes-nightscout-upload-only).
- Jeder Client bekommt ein **[eigenes Nightscout-Token](#client-master-control-own-token)** mit genau den Rechten, die er braucht.

```{admonition} What you need to do
:class: important
Schalte auf dem Haupt-Smartphone **Client-Steuerung erlauben** ein (standardmäßig ist es aus). Kopple jeden **AAPSClient** mit dem Haupt-Smartphone: siehe [Master ↔ Client-Steuerung](#client-master-control). Ist auf dem Haupt-Smartphone ein Admin-Token hinterlegt, zeigt es einen QR-Code an. Damit richtest Du den Client mit einem einzigen Scan ein und koppelst ihn. Wenn Du Behandlungen bisher auf der Nightscout-Website eingegeben hast, gib sie stattdessen auf einem gekoppelten Client ein.
```

---

(v4changes-nightscout-upload-only)=
## Das Haupt-Smartphone lädt nur noch zu Nightscout hoch

{bdg-info}`AAPS 4.0.2+`

Bis **AAPS** 4.0.1 konntest Du in den NSClient-Einstellungen wählen, was **AAPS** zu Nightscout hochlädt und was es von dort übernimmt. Solange die Client-Steuerung eingeschaltet war, war das Haupt-Smartphone im *Geschützten Modus* (hardened mode) und übernahm keine Änderungen aus Nightscout.

Ab **AAPS** 4.0.2 arbeitet das Haupt-Smartphone nur noch so:

- Das Haupt-Smartphone sendet alle seine Daten als **Upload** an Nightscout, auch den BZ. Die Einstellungen „**Daten zu NS hochladen**“, „**Glukosewerte zu Nightscout hochladen**“ (in der BZ-Quelle), alle Einstellungen „**... von NS empfangen**“ und „**Websockets verwenden**“ wurden entfernt.
- Es übernimmt aus Nightscout nur den BZ (wenn **Nightscout-Client BZ** seine BZ-Quelle ist), die Liste der Lebensmittel und die Daten einer **vollständigen Synchronisierung**. Behandlungen, temporäre Ziele, Profiländerungen, Änderungen des Betriebsmodus und Löschungen, die auf der Nightscout-Website oder in anderen Apps gemacht werden, werden nicht übernommen.
- **Client-Steuerung erlauben** ist standardmäßig **aus**, auch im Einfachen Modus. Du findest es in **Verwalten → Autorisierte Clients** und in den NSClient-Einstellungen unter **Fernsteuerung**. Auf einem Haupt-Smartphone, das schon gekoppelte Clients hat, bleibt es eingeschaltet.
- Das Haupt-Smartphone hält einen Websocket nur offen, solange **Client-Steuerung erlauben** eingeschaltet ist oder Nightscout seine BZ-Quelle ist. Sonst fragt es Nightscout alle 5 Minuten ab, und Alarme und Ankündigungen von Nightscout werden nicht angezeigt.
- **Vollständige Synchronisierung** übernimmt nur die Daten, die ein **AAPS**-Master in Nightscout geschrieben hat. Daten aus anderen Apps und Daten, die über die alte Nightscout-API v1 geschrieben wurden (zum Beispiel von **NSClient (v1)** oder vom Nightscout-Profileditor), werden nicht übernommen. Um einmalig alles zu übernehmen, lege eine leere Datei mit dem Namen `full_sync_all` in `AAPS/extra`, bevor Du **Vollständige Synchronisierung** startest. Siehe [Was der Master aus Nightscout übernimmt](#client-master-control-hardened-mode).
- **AAPSClient** übernimmt wie bisher alles aus Nightscout.

Nach dem Update zeigen **AAPS** und **AAPSClient** einmalig eine Benachrichtigung, die die Änderung erklärt. Bei einer Neuinstallation wird sie nicht angezeigt.

```{admonition} What you need to do
:class: important
Wenn Du bisher Behandlungen, temporäre Ziele oder Profiländerungen auf der Nightscout-Website oder in anderen Apps eingegeben hast, nutze stattdessen einen gekoppelten **AAPSClient**: Schalte auf dem Haupt-Smartphone **Client-Steuerung erlauben** ein und kopple den Client, siehe [Master ↔ Client-Steuerung](#client-master-control).
```

---

(v4changes-food-sync)=
## Lebensmittel werden über Nightscout geteilt

{bdg-info}`AAPS 4.0.2+`

Bis **AAPS** 4.0.1 kam die Liste der Lebensmittel nur mit einer **vollständigen Synchronisierung** aus Nightscout, und eine Änderung an Lebensmitteln in **AAPS** ging nicht zu Nightscout.

Ab **AAPS** 4.0.2:

- Ein Lebensmittel, das in Nightscout hinzugefügt oder geändert wird, kommt ohne **vollständige Synchronisierung** zu **AAPS**.
- Das Haupt-Smartphone lädt seine Änderungen an Lebensmitteln zu Nightscout hoch. Es ist das einzige Smartphone, das Lebensmittel in Nightscout schreibt.
- Ein gekoppelter **AAPSClient** mit der Rolle **Betreuer** oder höher ändert Lebensmittel über das Haupt-Smartphone, so wie er auch die anderen Einträge ändert. Wenn der Client nicht gekoppelt ist, das Haupt-Smartphone nicht erreichen kann oder eine niedrigere Rolle hat, ist seine Liste der Lebensmittel schreibgeschützt.
- Ein Lebensmittel, das in Nightscout (nicht in **AAPS**) gelöscht wird, kann auf dem Haupt-Smartphone bleiben. Entferne Lebensmittel in **AAPS**.
- **AAPS** benötigt Nightscout **15.0.9** oder neuer. Bei einem älteren Nightscout kann eine Änderung aus **AAPS** fehlschlagen, wenn das Lebensmittel im Lebensmittel-Editor von Nightscout angelegt wurde. Außerdem zeigt der Lebensmittel-Editor weiterhin Lebensmittel an, die **AAPS** entfernt hat. **AAPS** zeigt dann den Hinweis *„Die Nightscout Version … wird nicht unterstützt“*. Die Synchronisierung läuft weiter.

```{admonition} What you need to do
:class: important
Aktualisiere Deine Nightscout-Seite auf Version 15.0.9 oder neuer, bevor Du **AAPS** aktualisierst, siehe [Deine Seite aktualisieren](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Doppelte BZ-Werte schalten den Loop jetzt auf Unterbrechung bei niedrigem BZ (LGS)

Wenn **AAPS** denselben Glukosewert zweimal erhält (zu erkennen an einem roten Warnzeichen auf der Verknüpfung zur BZ-Quelle in der unteren Leiste), kann es Deinen Trend nicht mehr zuverlässig berechnen und gibt deshalb kein Korrekturinsulin mehr ab.

In **AAPS** v3 geschah das unbemerkt im Hintergrund: Dein Loop wurde weiter als **Closed Loop** angezeigt, obwohl er nicht mehr korrigieren konnte.

In **AAPS** v4 siehst Du diesen Wechsel. Ein Closed Loop wird auf **Unterbrechung bei niedrigem BZ (LGS)** umgeschaltet, und der Loop-Dialog nennt Dir den Grund: *„LGS-Modus wegen doppelter Werte in der BZ-Quelle“*. **AAPS** kann Deine Basalrate aber weiterhin senken oder aussetzen, um Dich vor Unterzuckerungen zu schützen.

```{admonition} What you need to do
:class: important
Suche die doppelten Werte und entferne sie – siehe [BZ-Warnzeichen](#aaps-screens-bg-warning-sign).

Auch wenn sie entfernt sind, bleibt **AAPS** in **Unterbrechung bei niedrigem BZ (LGS)**. Er wechselt nicht von selbst zurück in den **Closed Loop**: Tippe auf dem Startbildschirm auf den BZ-Kreis und wähle wieder **Closed Loop**.
```

---

(v4changes-tidepool)=
## Tidepool: Daten erscheinen jetzt unter dem Gerätenamen AAPS

In **AAPS** v3 wurden die zu [Tidepool](../SettingUpAaps/Tidepool.md) hochgeladenen Daten dort unter einem anderen Gerätenamen angezeigt.

In **AAPS** v4 erscheinen die Daten unter dem Gerätenamen **AAPS**. Nach dem Update legt **AAPS** in Tidepool einen neuen Datensatz an. Deine älteren Daten bleiben in Tidepool unter dem alten Gerätenamen.

```{admonition} What you need to do
:class: important
Meist nichts: Neue Daten erscheinen einfach unter **AAPS**.

Starte **keine** „**Vollständige Synchronisierung**“, solange die alten Daten noch in Tidepool liegen. Sonst wären dieselben Daten dort doppelt. Wenn Du alle Daten unter dem neuen Namen haben möchtest, nutze zuerst den Knopf „**Alle Daten löschen**“ auf dem [Tidepool-Bildschirm](#tidepool-menu) (er löscht auch die alten, von **AAPS** hochgeladenen Daten) und starte dann „**Vollständige Synchronisierung**“. Hochladen lassen sich nur die Daten, die noch in **AAPS** auf Deinem Smartphone gespeichert sind.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
