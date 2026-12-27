(food)=

(food-your-food-database)=
# Lebensmittel-Datenbank

Die **Lebensmittel**-Datenbank ist Deine persönliche Liste gespeicherter Lebensmittel. Jeder Eintrag speichert die **Kohlenhydrate** eines Lebensmittels (und auf Wunsch Fett, Eiweiß, Energie und eine Kategorie), sodass Du das, was Du oft isst, an einem Ort sammeln und einen Bolus mit einem gespeicherten Lebensmittel starten kannst, bei dem die Kohlenhydrate schon eingetragen sind.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Die Lebensmittel-Datenbank öffnen

Öffne den Bildschirm **Verwalten** (untere Navigationsleiste) und wähle **Lebensmittel** (*„Einträge in der Lebensmittel-Datenbank verwalten“*). In **AAPS** v4 ist Lebensmittel **kein Modul mehr** – es muss nichts eingeschaltet werden; es ist ein eigener Bildschirm, den Du über das [Fenster Verwalten](#v4changes-manage) erreichst.

---

## Die Liste der Lebensmittel

Deine Lebensmittel werden als Liste zum Scrollen angezeigt. Jede Zeile zeigt den **Namen** des Lebensmittels, seine **Portion / Einheit / Kategorie** und seine **Kohlenhydrate**:

![The food database list, with search and the add button](../images/v4/Food/food_list.png)

- **🔍 Suchen** (oben) – filtert die Liste nach dem **Namen** (Groß- und Kleinschreibung spielt keine Rolle).
- **Kategorie-Filter** – mit Auswahlfeldern kannst Du die Liste auf eine **Kategorie** eingrenzen; ist eine Kategorie gewählt, erscheinen Auswahlfelder für ihre **Unterkategorien**. (Tippe erneut auf ein ausgewähltes Feld, um die Auswahl aufzuheben.)
- **➕** (unten rechts) – ein neues Lebensmittel hinzufügen (siehe unten).
- Tippe auf eine Zeile, um dieses Lebensmittel zu **bearbeiten**.

Hat die Liste (oder der aktuelle Filter) keine Einträge, zeigt der Bildschirm **Keine Daten**.

---

## Ein Lebensmittel hinzufügen und bearbeiten

Tippe auf **➕**, um eines hinzuzufügen, oder auf eine vorhandene Zeile, um es zu bearbeiten. Ein Editor öffnet sich als Fenster, das von unten hochklappt (**Lebensmittel hinzufügen** / **Lebensmittel bearbeiten**):

![The food editor — name, category, portion, carbs and macros](../images/v4/Food/food_editor.png)

Die Felder sind:

- **Name** – Pflichtfeld (ohne Namen kannst Du nicht speichern).
- **Kategorie** und **Unterkategorie** – optional, zum Gruppieren und Filtern der Lebensmittel.
- **Portion** und **Einheit** – die übliche Portionsgröße; **Einheit** ist standardmäßig **g**.
- **Kohlenhydrate (g)** – die Kohlenhydratmenge des Lebensmittels.
- **Fett (g)**, **Proteine (g)**, **Energie (kJ)** – optionale Nährwerte.

Tippe auf **Speichern**, um es zu speichern, oder auf **Abbrechen**, um es zu verwerfen. Beim Bearbeiten eines vorhandenen Lebensmittels hat der Editor außerdem einen Knopf **Löschen**.

{bdg-info}`AAPS 4.0.2+` **AAPS** bittet Dich um eine Bestätigung, bevor es ein Lebensmittel löscht. Du kannst das Löschen nicht rückgängig machen. (**AAPS** 4.0.1 und älter löscht das Lebensmittel sofort und zeigt die Aktion **Rückgängig machen**.)

---

## Ein Lebensmittel für einen Bolus verwenden

Jede Zeile hat einen Knopf **Rechner**. Ein Tippen darauf öffnet den **Bolus-Rechner** mit den **Kohlenhydraten** des Lebensmittels schon eingetragen und seinem **Namen** als Notiz der Behandlung – so bestätigst Du und gibst ab, ohne die Kohlenhydrate erneut einzutippen.

```{admonition} The carbs value is used as-is
:class: note
Die gespeicherte Zahl der **Kohlenhydrate** wird direkt an den Rechner übergeben – **AAPS** multipliziert sie nicht mit der Portion oder mit der Menge, die Du gegessen hast. Isst Du eine andere Menge, passe die Kohlenhydrate im Rechner an, bevor Du bestätigst. (Es gibt *im* Bolus-Rechner oder im Kohlenhydrat-Dialog keine Auswahl von Lebensmitteln; Du startest hier über die Zeile des Lebensmittels.)
```

---

## Woher die Lebensmittel kommen (Synchronisierung mit Nightscout)

{bdg-info}`AAPS 4.0.2+`

Die Liste der Lebensmittel wird über **Nightscout** in **beide Richtungen** geteilt:

- **Von Nightscout:** Ein Lebensmittel, das in Nightscout hinzugefügt oder geändert wird, kommt von selbst zu **AAPS**. Du brauchst keine **vollständige Synchronisierung**.
- **Zu Nightscout:** Das Haupt-Smartphone lädt die Lebensmittel hoch, die Du in **AAPS** hinzufügst, änderst oder löschst. Es ist das einzige Smartphone, das Lebensmittel in Nightscout schreibt.
- **Auf einem gekoppelten AAPSClient:** Ein Client mit der Rolle **Betreuer** oder höher ändert Lebensmittel über das Haupt-Smartphone. Wenn der Client nicht gekoppelt ist, das Haupt-Smartphone nicht erreichen kann oder eine niedrigere Rolle hat, ist seine Liste der Lebensmittel schreibgeschützt und der Bildschirm zeigt den Grund. Du kannst die Liste weiterhin durchsuchen und den Knopf für den Rechner benutzen.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Ein Lebensmittel, das Du in Nightscout löschst, kann auf dem Haupt-Smartphone bleiben. Lösche es in **AAPS**, dann wird es auch aus Nightscout entfernt.
```

Dafür ist Nightscout **15.0.9** oder neuer nötig, siehe [Lebensmittel werden über Nightscout geteilt](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Die Liste der Lebensmittel kommt nur mit einer **vollständigen Synchronisierung** aus Nightscout. Lebensmittel, die Du in **AAPS** hinzufügst oder änderst, bleiben auf diesem Smartphone. Um eine gemeinsame Liste auf Deinen Smartphones zu haben, bearbeite sie im Lebensmittel-Editor von Nightscout.
```

---

## Nicht auf der Smartwatch

Die Lebensmittel-Datenbank ist eine Funktion des **Smartphones** – auf einer **Wear OS-Smartwatch** gibt es keine Liste, keine Kachel und kein Menü für Lebensmittel.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - food_list.png    (Manage → Food: list row, search, add button)
       - food_editor.png  ("Add Food" editor: name/category/subcategory/portion/unit/carbs/fat/protein/energy)
     No food was created or deleted (the editor was cancelled).
     Sync facts checked in the code of AAPS 4.0.2: LoadFoodsRunner (download), DataSyncSelectorV3 (upload),
     FoodManagementViewModel (when a client can change food, delete with confirmation).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
