# Ρύθμιση του AAPS στο ρολόι Wear OS σας

Οι παρακάτω οδηγίες αφορούν το apk του **AAPS Wear** που πρέπει να δημιουργήσετε (build). Αν δεν το έχετε δημιουργήσει ακόμα, δείτε τον σχετικό οδηγό [εδώ](../WearOS/BuildingAapsWearOS.md). Κατά τη δημιουργία, χρησιμοποιήστε το ίδιο αρχείο keystore που χρησιμοποιήσατε για το apk του **AAPS** στο τηλέφωνο.

Μπορείτε επίσης να χρησιμοποιήσετε μερικές από τις πληροφορίες για τα **Wear** apk του **AAPSClient** και του **PumpControl**. Κάθε εφαρμογή **Wear** επικοινωνεί με την αντίστοιχη εφαρμογή τηλεφώνου. Για παράδειγμα: η εφαρμογή **AAPSClient Wear** μπορεί να χρησιμοποιηθεί για την εμφάνιση δεδομένων του **AAPSClient** και όχι δεδομένων του **AAPS**. Όταν είναι εγκατεστημένες μαζί πολλές εκδόσεις πελάτη (**AAPSClient**, **AAPSClient2**, **AAPSClient3**), τα πλακίδια της καθεμιάς έχουν μια μικρή κεφαλίδα στο χρώμα της έκδοσης, ώστε να τις ξεχωρίζετε όταν σύρετε την οθόνη.

## Εκδόσεις Wear OS και συμβατότητα

(wearos-watchface-changes)=

### Αλλαγές στα watchface του Wear OS (επίπτωση στα watchface του AAPS)

```{admonition} Why newer Wear OS watches break AAPS watchfaces
:class: warning

Τον Ιούνιο του 2025 η Google [ανακοίνωσε αλλαγές](https://android-developers.googleblog.com/2025/06/upcoming-changes-to-wear-os-watch-faces.html) που καταργούν σταδιακά την παλιά μηχανή watchface (τη μηχανή AndroidX / Wearable Support Library ή «WSL») και την αντικαθιστούν με τη νεότερη δηλωτική μορφή **Watch Face Format**. Τα προσαρμοσμένα watchface του **AAPS** βασίζονται στην παλιά μηχανή. Έτσι, όσο νεότερη είναι η έκδοση του Wear OS, τόσο πιο πιθανό είναι ένα watchface του AAPS να μη λειτουργεί σωστά ή να σταματήσει να λειτουργεί.

Αυτό αφορά μόνο τα **watchface** — οι **επιπλοκές** του AAPS, τα πλακίδια και οι λειτουργίες απομακρυσμένου ελέγχου δεν επηρεάζονται. Γι' αυτό επίσης **μια ενημέρωση υλικολογισμικού/συστήματος σε ρολόι Wear OS μπορεί να χαλάσει τα watchface του AAPS**, και μετά δεν μπορείτε να επιστρέψετε το ρολόι σε παλαιότερη έκδοση Wear OS. Αν το watchface του AAPS λειτουργεί τώρα, **απενεργοποιήστε τις αυτόματες ενημερώσεις του ρολογιού**.
```

Ο παρακάτω πίνακας δείχνει πώς η αλλαγή της Google επηρεάζει τα watchface του AAPS (παλιάς μηχανής) ανά έκδοση Wear OS:

| Έκδοση Wear OS          | Βασική έκδοση Android | Επίπεδο API | Επίπτωση στα (παλιά) watchface του AAPS                                                                                                                                                                            |
| ----------------------- | --------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Wear OS 6               | Android 16            | 36          | **Legacy watchfaces no longer available** — AAPS installs a [Watch Face Format watchface](#wearos-aaps-v4-watchface) instead: your custom watchface, the AAPS V4 complications watchface or the Overview watchface |
| Wear OS 5               | Android 14            | 34          | **Σοβαρή** — η ενεργή (διαδραστική) λειτουργία συχνά αποτυγχάνει, οι επιπλοκές παγώνουν, τα κινούμενα σχέδια σταματούν                                                                                             |
| Wear OS 4               | Android 13            | 33          | **Μέτρια** — περιορισμός ταχύτητας (throttling), χαμένες ενημερώσεις, μερικές αποτυχίες                                                                                                                            |
| Wear OS 3.0 / 3.2 / 3.5 | Android 11            | 30          | **Χαμηλή** — η παλιά μηχανή υποστηρίζεται ακόμα                                                                                                                                                                    |

Αν το ρολόι σας έχει μια έκδοση όπου τα watchface του AAPS δεν είναι αξιόπιστα, μπορείτε αντί γι' αυτό να εμφανίσετε τα δεδομένα του AAPS μέσω **επιπλοκών** σε ένα συμβατό watchface ή να χρησιμοποιήσετε το [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) με μια επιπλοκή, που παίρνει δεδομένα από το πρόσθετο [Εξωτερικές συνοδευτικές εφαρμογές](#external-companion-apps) του **AAPS**. Σε **Wear OS 6 και νεότερο**, το AAPS εγκαθιστά ένα watchface αντικατάστασης φτιαγμένο στη νέα μορφή — δείτε παρακάτω.

(wearos-aaps-v4-watchface)=

### Wear OS 6 και νεότερο — το watchface που εγκαθιστά το AAPS

Τα ρολόγια με **Wear OS 6 ή νεότερο** δεν μπορούν να τρέξουν τα κλασικά watchface του AAPS ως watchface. For these watches the AAPS watch app brings three watchfaces built in Google's new **Watch Face Format**. Wear OS lets an app install only **one** watchface, so you choose which one is on the watch:

- **Προσαρμοσμένο Watchface** (προεπιλογή): δείχνει το προσαρμοσμένο watchface που φορτώσατε από το τηλέφωνο με το **Φόρτωση Watchface** (δείτε [Αλλαγή σε watchface του AAPS](#WearOS_changing-to-AAPS-watchface)). Το ρολόι σχεδιάζει το σχέδιό σας ως εικόνα, οπότε κάθε υπάρχον προσαρμοσμένο watchface λειτουργεί. Οι θέσεις επιπλοκών που μπορεί να ορίζει ένα προσαρμοσμένο watchface **δεν είναι διαθέσιμες** σε αυτή την εικόνα, γιατί το Wear OS στέλνει δεδομένα επιπλοκών μόνο σε πραγματικό watchface. Πατήστε παρατεταμένα το watchface για να φτάσετε στη μοναδική του ρύθμιση: αν η οθόνη πάντα ενεργή (always-on) δείχνει ένα απλό ρολόι ή το δικό σας σχέδιο, με χαμηλή φωτεινότητα.
- **Watchface με Complications** (το watchface **AAPS V4**): οι **επτά θέσεις επιπλοκών** του είναι **ήδη ρυθμισμένες με δεδομένα του AAPS**: τιμή γλυκόζης αίματος (BG), IOB, COB, η [επιπλοκή Γράφημα BG](#Watchfaces-complications), βασικός ρυθμός / προσωρινός στόχος, και το εικονίδιο **Τρόπος λειτουργίας** στην πάνω αριστερή θέση (πατήστε το για να αλλάξετε τον τρόπο λειτουργίας του κυκλώματος από το ρολόι). Πατήστε την ώρα στο πάνω μέρος για να ανοίξει η εφαρμογή ξυπνητηριού του ρολογιού. Μπορείτε να αλλάξετε τι δείχνει κάθε θέση στον επεξεργαστή watchface του ρολογιού.
- **Overview watchface** {bdg-info}`AAPS 4.0.2+`: a simple watchface that is easy to read and looks like the overview on the phone. It shows the BG circle, IOB, COB and one line for what the loop does with insulin now. See [Overview watchface](#wearos-overview-watchface).

You choose on the phone: open the **Wear** plugin and look under **Watchface installed on watch**. Αυτή η κάρτα εμφανίζεται μόνο όταν είναι συνδεδεμένο ένα ρολόι με Wear OS 6 ή νεότερο.

{bdg-info}`AAPS 4.0.2+` Each watchface has a card with a preview picture and a short description. Swipe sideways to see the other cards. The card of the watchface that is on the watch has a frame and the text **On the watch**. To change the watchface, tap **Use on watch** on another card. (**AAPS** 4.0.1 and older show a list with the first two watchfaces.)

![Wear plugin with the watchface cards, the Overview watchface is on the watch](../images/wearos/wear_plugin_watchface_cards.png)

Το **AAPS** σας ζητά επιβεβαίωση, γιατί το ρολόι αλλάζει αμέσως watchface. When you change from the **Complications watchface** or the **Overview watchface** to another watchface, the complications you changed in the watch face editor go back to the defaults. The confirmation says so. The buttons for a custom watchface (**Load Watchface** and the others) are shown only while the **Custom watchface** card is in view. If you load a custom watchface while another watchface is on the watch, **AAPS** reminds you to select **Custom watchface**.

A card can show **Update AAPS on the watch to use this watchface** in the place of the button. Then the **AAPS** app on the watch is older than the one on the phone. Install the same version of **AAPS Wear** on the watch.

- Το επιλεγμένο watchface **εγκαθίσταται και ενεργοποιείται αυτόματα** την πρώτη φορά που η εφαρμογή ρολογιού του AAPS τρέχει σε τέτοιο ρολόι, και **ενημερώνεται αυτόματα** μαζί με την εφαρμογή ρολογιού.
- Αν αφαιρέσατε το watchface, εμφανίζεται η επιλογή **Εγκατάσταση watchface** στο κάτω μέρος του **κύριου μενού** της εφαρμογής AAPS στο ρολόι — πατήστε την για να το εγκαταστήσετε ξανά.

Όσο είναι συνδεδεμένο ένα ρολόι με Wear OS 5 ή παλαιότερο, η κάρτα **Watchface εγκατεστημένο στο ρολόι** δεν εμφανίζεται καθόλου (ο μηχανισμός της χρειάζεται Wear OS 6)· τα κλασικά watchface λειτουργούν εκεί όπως πριν.

(wearos-complications-watchface-setup)=

### Watchface με Complications — προτεινόμενη ρύθμιση

Το **Watchface με Complications** έχει επτά θέσεις επιπλοκών. Πατήστε παρατεταμένα το watchface, πατήστε **Προσαρμογή** (Customize) και διαλέξτε μια πηγή δεδομένων για κάθε θέση. Οι θέσεις είναι αριθμημένες όπως στον επεξεργαστή watchface: **1** αριστερά, **2** στο κέντρο, **3** δεξιά, **4** το γράφημα, **5** κάτω, **6** πάνω αριστερά και **7** πάνω δεξιά.

| Προεπιλεγμένη ρύθμιση                                                                                      | Εναλλακτική ρύθμιση                                                                                          |
| ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| ![Watchface με Complications, προεπιλεγμένη ρύθμιση](../images/wearos/complications_watchface_default.png) | ![Watchface με Complications, εναλλακτική ρύθμιση](../images/wearos/complications_watchface_alternative.png) |

| Θέση | Θέση          | Προεπιλογή                                                                              | Εναλλακτική                                               |
| ---- | ------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1    | Αριστερά      | Εικονίδιο IoB                                                                           | CoB & IoB                                                 |
| 2    | Κέντρο        | Γλυκόζη αίματος                                                                         | Γλυκόζη αίματος                                           |
| 3    | Δεξιά         | Εικονίδιο CoB                                                                           | BR & Στόχος                                               |
| 4    | Γράφημα       | Γράφημα BG                                                                              | Γράφημα BG                                                |
| 5    | Κάτω          | BR & Στόχος                                                                             | Μπαταρία uploader/τηλεφώνου                               |
| 6    | Πάνω αριστερά | Τρόπος λειτουργίας                                                                      | Τρόπος λειτουργίας                                        |
| 7    | Πάνω δεξιά    | Μπαταρία uploader/τηλεφώνου ή συντόμευση εφαρμογής για την **Αναβολή Ειδοποίησης AAPS** | Συντόμευση εφαρμογής για την **Αναβολή Ειδοποίησης AAPS** |

Η συντόμευση **Αναβολή Ειδοποίησης AAPS** επιλέγεται από τις επιπλοκές **Συντόμευση εφαρμογής** (App shortcut) του ίδιου του ρολογιού. Αν την πατήσετε, γίνεται αναβολή του συναγερμού που ηχεί στο τηλέφωνο.

```{tip}
Ενεργοποιήστε την **Οθόνη πάντα ενεργή** (Always-on display) στο ρολόι (**Ρυθμίσεις** > **Οθόνη**). Τότε το watchface συνεχίζει να δείχνει τη γλυκόζη σας όταν ο καρπός είναι κάτω, αντί για κενή οθόνη ή ένα απλό ρολόι.
```

```{admonition} No complication data while the watch is locked
:class: note
Αν έχει οριστεί **Τύπος κλειδώματος** (Lock type) στις **Ρυθμίσεις** > **Ασφάλεια και απόρρητο**, το ρολόι κρύβει τα δεδομένα των επιπλοκών όσο είναι κλειδωμένο, και το watchface δείχνει κενές θέσεις μέχρι να το ξεκλειδώσετε. Για να μένουν ορατά τα δεδομένα, απενεργοποιήστε την **Απόκρυψη πληροφοριών** (Hide information) στο ίδιο μενού.
```

(wearos-overview-watchface)=

### Overview watchface

{bdg-info}`AAPS 4.0.2+`

The **Overview watchface** is a simple watchface that is easy to read. It looks like the overview on the phone, so you do not have to learn two pictures. To put it on the watch, see [the watchface AAPS installs](#wearos-aaps-v4-watchface).

| Watchface                                                      | Carbs for later                                                                                 | Always-on display                                                                                 |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| ![Overview watchface](../images/wearos/overview_watchface.png) | ![Overview watchface with carbs for later](../images/wearos/overview_watchface_carbs_later.png) | ![Overview watchface on the always-on display](../images/wearos/overview_watchface_always_on.png) |

What it shows:

- **The BG circle** of the overview: the glucose value, the delta, the age of the reading and the trend. The running mode arrow and the SMB mark are on the ring, as on the phone.
- **IOB** and **COB** below the circle. Carbs that you entered for a later time show in the place of the name **COB**, for example "32 g later".
- **Insulin now**: one line for what the loop does with insulin now. It shows the temp basal in % and the last SMB. While the loop does not run (suspended, disconnected or disabled), it shows the time left. For a mode without an end it shows the name of the mode.
- **Two side bars** at the edge of the screen. By default the left bar shows the battery of the **AAPS** phone and the right bar shows the insulin left in the reservoir.

A tap opens the related screen of the watch app:

| Tap on                 | Opens                 |
| ---------------------- | --------------------- |
| The BG circle          | _Γράφημα BG_          |
| The running mode arrow | _Running mode picker_ |
| IOB                    | _Bolus_               |
| COB                    | _Wizard_              |
| The insulin now line   | _Loop Status_         |

These are the taps with **Complication Tap Action** left at **Default**, see [Complication related settings](#WearOsSmartwatch-complication-settings). While **Wear control** is off on the phone, the running mode arrow, IOB and COB open the main menu.

**Side bars.** Long-press the watchface, tap **Customize** and pick a data source for **Left of the circle** and **Right of the circle**. A side bar shows a complication that has a gauge, such as [Uploader/Phone Battery or Reservoir](#Watchfaces-complications). A gauge of the watch itself, for example the watch battery, also works. Only the two side bars can be changed. The other parts of the watchface are fixed.

**Always-on display.** The always-on display shows the time and the same BG circle, dimmer, with the reading in white. Two switches in the watch face editor show or hide the other parts: **Always-on: IOB and COB** and **Always-on: insulin now**. Both are on by default. The side bars are not shown on the always-on display. The age of the reading counts up by itself, also while the watch sleeps.

**Old data.** A reading that is older than 12 minutes has a line through it. When the watch got no data from the phone for 12 minutes, the running mode arrow and the SMB mark go. The insulin now line is then empty, and IOB and COB show "--".

### Wear OS 3

Εγκαταστήστε το apk του **AAPS Wear** με το [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV), το Easy Fire Tools (περιγράφεται παρακάτω) ή το ADB.  
Κανένας περιορισμός στις λειτουργίες του **AAPS Wear**.

(BuildingAapsWearOs-WearOS5)=

### Wear OS 4 και Wear OS 5

Παράδειγμα: Galaxy Watch 4, 5, 6, 7 και Ultra ή Pixel Watch που **δεν** έχουν ενημερωθεί ακόμα σε Wear OS 6. Ελέγξτε την έκδοση στις **Ρυθμίσεις** > **Πληροφορίες ρολογιού** > **Λογισμικό**.

Εγκαταστήστε το apk του **AAPS Wear** με το [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) (για Wear OS 5 ακολουθήστε [αυτό το βίντεο](https://www.youtube.com/watch?v=yef_qGvcCnk)). Όλες οι λειτουργίες του **AAPS Wear** δουλεύουν, αλλά τα κλασικά watchface του **AAPS** έχουν περιορισμούς, όπως περιγράφεται στον πίνακα παραπάνω: περιορισμένη ταχύτητα (throttling) στο Wear OS 4, συχνές αποτυχίες στο Wear OS 5.

```{admonition} Wear OS 5
:class: warning
Στο Wear OS 5 το watchface του AAPS πρέπει να επιλεγεί με το Wear Installer 2 αμέσως μετά την εγκατάσταση της εφαρμογής Wear: στο τέλος της εγκατάστασης το πρόγραμμα εγκατάστασης προτείνει το watchface **AAPS(Προσαρμοσμένο)**. Αν κατά λάθος αλλάξετε σε άλλο watchface, επαναλάβετε την εγκατάσταση. Η αλλαγή των ρυθμίσεων του watchface (Σκούρο, Ταίριασμα διαχωριστικού κ.λπ.) μπορεί να μην είναι δυνατή.

Αν το κλασικό watchface λειτουργεί τώρα για εσάς, **απενεργοποιήστε τις αυτόματες ενημερώσεις του ρολογιού**: η επόμενη ενημέρωση υλικολογισμικού πιθανότατα θα το χαλάσει. Αν παρόλα αυτά ενημερώσετε σε Wear OS 6, διαβάστε την παραπάνω ενότητα: τότε το **AAPS** εγκαθιστά το δικό του watchface στη νέα μορφή.
```

Αν το watchface δεν είναι αρκετά αξιόπιστο, σκεφτείτε να χρησιμοποιήσετε αντί γι' αυτό το [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) με μια επιπλοκή. Χρειάζεται να είναι ενεργοποιημένο το πρόσθετο [Εξωτερικές συνοδευτικές εφαρμογές](#external-companion-apps) στο **AAPS**.

### Wear OS 6 και νεότερο

Παράδειγμα: Galaxy Watch 4 και νεότερα με One UI 8 Watch, Pixel Watch μετά την ενημέρωση του 2025. Τα περισσότερα ρολόγια Galaxy και Pixel έχουν λάβει αυτή την ενημέρωση.

Εγκαταστήστε το apk του **AAPS Wear** με το [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV). Τα κλασικά watchface δεν είναι διαθέσιμα· το **AAPS** εγκαθιστά αυτόματα το watchface που επιλέχθηκε στο τηλέφωνο, δείτε [το watchface που εγκαθιστά το AAPS](#wearos-aaps-v4-watchface). Κανένας περιορισμός στις λειτουργίες του **AAPS Wear**.

## Πώς να ρυθμίσετε ένα έξυπνο ρολόι Samsung Galaxy Watch 4 με το **AAPS**

Αυτή η ενότητα υποθέτει ότι είστε εντελώς νέοι στα έξυπνα ρολόγια. Σας δίνει έναν βασικό προσανατολισμό σε ένα δημοφιλές ρολόι, το **Galaxy Watch 4**, και στη συνέχεια έναν οδηγό βήμα προς βήμα για να ρυθμίσετε το **AAPS** στο ρολόι.

_Αυτός ο οδηγός γράφτηκε για Galaxy Watch με Wear OS 3._ Σε Wear OS 4 και νεότερα, το ρολόι ζητά **κωδικό σύζευξης** όταν ένα τηλέφωνο ή ένας υπολογιστής συνδέεται μέσω ADB. Το Wear Installer 2 και η διαδικασία με το τερματικό [παρακάτω](#BuildingAapsWearOs-WearOS5-TShoot) το υποστηρίζουν και τα δύο.

Εδώ υπάρχουν βασικοί οδηγοί ρύθμισης για το [Galaxy Watch 5](https://www.youtube.com/watch?v=Y5upzOIxwTU) και το [Galaxy Watch 6](https://www.youtube.com/watch?v=D6bq20KzPW0)

## Βασική εξοικείωση με το έξυπνο ρολόι

Μετά τη βασική ρύθμιση του ρολογιού σας σύμφωνα με το παραπάνω βίντεο, ανοίξτε το Play Store στο τηλέφωνο και κατεβάστε τις εξής εφαρμογές: «Galaxy Wearable», «Samsung» και είτε «Easy Fire tools» είτε «Wear Installer 2».

Υπάρχουν πολλά βίντεο τρίτων στο YouTube που θα σας βοηθήσουν να εξοικειωθείτε με το νέο σας έξυπνο ρολόι, για παράδειγμα:

[https://www.youtube.com/watch?v=tSVkqWNmO2c](https://www.youtube.com/watch?v=tSVkqWNmO2c)

Η εφαρμογή «Galaxy Wearable» έχει επίσης μια ενότητα με εγχειρίδιο οδηγιών. Ανοίξτε το Galaxy Wearable στο τηλέφωνο, αναζητήστε το ρολόι και προσπαθήστε να κάνετε σύζευξη του ρολογιού με το τηλέφωνο. Ανάλογα με την έκδοσή σας, μπορεί να σας ζητηθεί να εγκαταστήσετε και μία ακόμα εφαρμογή, το «galaxy watch 4 plugin», από το Play Store (η λήψη διαρκεί λίγη ώρα). Εγκαταστήστε το στο τηλέφωνο και μετά προσπαθήστε ξανά να κάνετε σύζευξη ρολογιού και τηλεφώνου στην εφαρμογή Wearable. Περάστε από μια σειρά μενού και επιλέξτε διάφορες προτιμήσεις.

## Δημιουργία λογαριασμού Samsung

Ο λογαριασμός email που χρησιμοποιείτε για τον λογαριασμό Samsung πρέπει να έχει ημερομηνία γέννησης που δίνει ηλικία 13 ετών και άνω. Αλλιώς οι άδειες της Samsung είναι πολύ δύσκολο να εγκριθούν. Αν έχετε δώσει στο παιδί σας, που είναι κάτω από 13 ετών, λογαριασμό Gmail και χρησιμοποιείτε αυτή τη διεύθυνση email, δεν μπορείτε απλώς να τον αλλάξετε σε λογαριασμό ενήλικα. Ένας τρόπος να το παρακάμψετε είναι να αλλάξετε την ημερομηνία γέννησης, ώστε η ηλικία να είναι 12 ετών και 364 ημερών. Την επόμενη ημέρα ο λογαριασμός θα μετατραπεί σε λογαριασμό ενήλικα και μπορείτε να συνεχίσετε με τη ρύθμιση του λογαριασμού Samsung.

(remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)=

## Μεταφορά της εφαρμογής **AAPS** Wear στο τηλέφωνο **AAPS** σας

Η μεταφορά του Wear.apk από το Android Studio στο τηλέφωνό σας μπορεί να γίνει με έναν από τους εξής τρόπους:

α)  με ένα καλώδιο USB μεταφέρετε το αρχείο apk του **AAPS** Wear στο τηλέφωνο και μετά το εγκαθιστάτε («side-load») στο ρολόι. Μεταφέρετε το Wear.apk στο τηλέφωνο μέσω USB, στον φάκελο λήψεων (Downloads), ή

β)  κάντε αποκοπή και επικόλληση του Wear.apk από το Android Studio στο Google Drive σας.


Για να εγκαταστήσετε (side-load) το AAPS στο ρολόι, μπορείτε να χρησιμοποιήσετε ένα από τα εξής: 1) Wear Installer 2 2) Easy Fire tools 3) Android Debug Bridge (ADB) Εδώ προτείνουμε το Wear Installer 2, γιατί οι οδηγίες και η διαδικασία στο βίντεο είναι πολύ σαφείς και καλά εξηγημένες. Αν το Wear Installer 2 δεν λειτουργεί για εσάς, δοκιμάστε το Easy Fire Tools ή το ADB, που περιγράφονται και τα δύο παρακάτω.

### Χρήση του Wear Installer 2 για εγκατάσταση (side-load) του **AAPS** Wear από το τηλέφωνο στο ρολόι

 ![Εικονίδιο της εφαρμογής Wear Installer 2](../images/wearos/wear_installer2_icon.png)

Το Wear Installer 2, από τον [Malcolm Bryant](https://www.youtube.com/@Freepoc), μπορεί να ληφθεί από το Google Play στο τηλέφωνό σας. Με αυτό μπορείτε να εγκαταστήσετε (side-load) την εφαρμογή AAPS Wear στο ρολόι. Η εφαρμογή περιέχει ένα χρήσιμο [βίντεο](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) «how to sideload» (πώς να κάνετε sideload).

```{tip}
Για ρολόγια Wear OS 5 ακολουθήστε [αυτό το βίντεο](https://www.youtube.com/watch?v=yef_qGvcCnk).
Δείτε τις συμβουλές αντιμετώπισης προβλημάτων [παρακάτω](#BuildingAapsWearOs-WearOS5-TShoot).
```

Εδώ υπάρχουν όλες οι απαραίτητες λεπτομέρειες (καλύτερα ανοίξτε το βίντεο σε άλλη συσκευή, ώστε να το βλέπετε ενώ ρυθμίζετε το τηλέφωνο).

Όπως αναφέρεται στο βίντεο, όταν τελειώσετε, απενεργοποιήστε τον εντοπισμό σφαλμάτων ADB (ADB debugging) στο ρολόι, ώστε να μην αδειάζει η μπαταρία του.

Εναλλακτικά, αλλά όχι για Wear OS 5, μπορείτε:

### Χρήση του Easy Fire tools για εγκατάσταση (side-load) του **AAPS** Wear στο ρολόι

1)   Κατεβάστε το _[Easy Fire Tools](https://play.google.com/store/apps/details?id=de.agondev.easyfiretools&hl=en)_ από το Play Store στο τηλέφωνο

![image](../images/wearos/easyfire01.png)

2)  Κάντε τον εαυτό σας προγραμματιστή (developer) στο ρολόι (αφού ρυθμιστεί και συνδεθεί με το τηλέφωνο):

Πηγαίνετε στις **Ρυθμίσεις** > **Σύστημα** > **Πληροφορίες** > **Εκδόσεις** (τα ονόματα των μενού διαφέρουν ανάλογα με τη μάρκα του ρολογιού — σε κάποια ρολόγια είναι **Πληροφορίες ρολογιού** > **Πληροφορίες λογισμικού** > **Έκδοση λογισμικού**).

![image](../images/wearos/easyfire02.png)

Πατήστε γρήγορα αρκετές φορές τον **Αριθμό έκδοσης** (ή την **Έκδοση λογισμικού**), μέχρι ένα μήνυμα να σας πει ότι είστε πλέον προγραμματιστής.

![image](../images/wearos/easyfire03.png)

Επιστρέψτε στις **Ρυθμίσεις** > **Σύστημα**: εμφανίζεται τώρα ένα νέο μενού **Επιλογές προγραμματιστή**.

Στις **Επιλογές προγραμματιστή**, ενεργοποιήστε τον **Εντοπισμό σφαλμάτων ADB** και τον **Ασύρματο εντοπισμό σφαλμάτων** και επιβεβαιώστε τα μηνύματα. Ο ασύρματος εντοπισμός σφαλμάτων δείχνει τότε τη **Διεύθυνση IP και θύρα** του ρολογιού, κάτι σαν: **192.168.1.214** : 5555. Χρειάζεστε μόνο τη διεύθυνση IP (εδώ **192.168.1.214**), όχι τον αριθμό θύρας μετά την άνω και κάτω τελεία. Η διεύθυνση IP μπορεί να αλλάξει, για παράδειγμα κάθε φορά που αλλάζετε σε νέο τηλέφωνο για το AAPS.

![image](../images/wearos/easyfire04.png)

ΒΗΜΑ 3)     Εισάγετε τη διεύθυνση IP, _π.χ._ **192.168.1.214**, στο Easy Fire tools στο τηλέφωνο (ανοίξτε το μενού αριστερά (☰), μετά τις ρυθμίσεις, και εισάγετε τη διεύθυνση IP).

![image](../images/wearos/easyfire05.png)

Μετά πατήστε το εικονίδιο της πρίζας πάνω δεξιά. Θα γίνει πράσινο όταν συνδεθεί.

![image](../images/wearos/easyfire06.png)


ΒΗΜΑ 4) Ακολουθήστε τις οδηγίες [εδώ](https://wearablestouse.com/blog/2022/01/04/install-apps-apk-samsung-galaxy-watch-4/?utm_content=cmp-true) για να εγκαταστήσετε (side-load, δηλαδή να μεταφέρετε) το aaps-wear.apk στο έξυπνο ρολόι με το Easy Fire tools


![image](../images/wearos/easyfire07.png)


(BuildingAapsWearOs-WearOS5-TShoot)=

### Χρήση του τερματικού
Συνδέστε το έξυπνο ρολόι και τον υπολογιστή σας στο ίδιο δίκτυο Wi-Fi.

- Για να εγκαταστήσετε το ADB, κατεβάστε το από: https://developer.android.com/tools/releases/platform-tools
- Ανοίξτε ένα τερματικό.
- Σε Windows, δημιουργήστε έναν νέο φάκελο με όνομα `adb` στον δίσκο `C:`. Ανοίξτε το αρχείο `platform-tools-latest-windows.zip` που κατεβάσατε παραπάνω. Αντιγράψτε όλα τα αρχεία μέσα στο `platform-tools` στο `C:\adb` και ανοίξτε αυτόν τον φάκελο σε γραμμή εντολών (δεξί κλικ και Open in Terminal). Πληκτρολογήστε την παρακάτω εντολή για να ορίσετε τη διαδρομή (path) προς τον φάκελο όπου βρίσκεται το ADB: `setx PATH "%PATH%;C:\adb"`
- Σε Mac, αντί για χειροκίνητη εγκατάσταση, μπορείτε να χρησιμοποιήσετε το homebrew: `brew install android-platform-tools`

Στο ρολόι:
- Πηγαίνετε στις Ρυθμίσεις → Πληροφορίες ρολογιού → **Πληροφορίες λογισμικού** (Settings → About watch → Software Information)
- Πατήστε 7 φορές την Έκδοση λογισμικού (Software version), μέχρι να δείτε ότι η λειτουργία προγραμματιστή ενεργοποιήθηκε (Developer mode enabled).
- Πηγαίνετε στις Ρυθμίσεις → Επιλογές προγραμματιστή (Developer options). Ενεργοποιήστε τον **Εντοπισμό σφαλμάτων ADB** (ADB debugging)
- Πηγαίνετε στις Ρυθμίσεις → Επιλογές προγραμματιστή → Ασύρματος εντοπισμός σφαλμάτων (Wireless debugging) → **Σύζευξη νέας συσκευής** (Pair new device)

Θα δείτε να εμφανίζονται ένας κωδικός σύζευξης Wi-Fi, η διεύθυνση IP και η θύρα:

![Οθόνη ρολογιού με τον κωδικό σύζευξης Wi-Fi, τη διεύθυνση IP και τη θύρα](../images/wearos/watch_wifi_pairing_code.png)

- Στο τερματικό: `adb pair ipaddress:port` Π.χ. `adb pair 10.10.1.125:36299`
- Θα σας ζητηθεί ο κωδικός σύζευξης. Πληκτρολογήστε τον.
- Θα δείτε την απάντηση:<br> `Successfully paired to 10.10.1.125:36299 [guid=adb-RXXXW20LMKJY-eh5zBj]`<br>
- Στο τερματικό πληκτρολογήστε: <br>`adb devices`.<br> Θα δείτε κάτι σαν:<br> `List of devices attached`<br> `10.10.1.125:36299  offline`<br> `adb-RFAW20LMKJY-eh5zBj._adb-tls-connect._tcp   device`<br>

- Τώρα πηγαίνετε στον φάκελο του υπολογιστή όπου βρίσκεται το Wear apk και πληκτρολογήστε<br> `adb install wear-full.apk` <br>αντικαθιστώντας το wear-full.apk με το όνομα του δικού σας αρχείου apk.
- Θα δείτε:<br> `Performing Streamed Install`<br> `Success`


(wear-os-5-troubleshooting)=

### Γενικές συμβουλές αντιμετώπισης προβλημάτων για Wear OS 5

- Μη χρησιμοποιείτε Wi-Fi Tethering (σημείο πρόσβασης Wi-Fi από το τηλέφωνο). Αυτό δεν θα λειτουργήσει.
- Δεν χρειάζεται να ενεργοποιήσετε τον εντοπισμό σφαλμάτων adb (adb debugging) στο τηλέφωνο (μόνο στο ρολόι). Απενεργοποιήστε τον εντοπισμό σφαλμάτων adb (adb debugging) στο τηλέφωνο.
- Βεβαιωθείτε ότι συνδέεστε στο τοπικό σας δίκτυο, όπου το τηλέφωνο και το ρολόι «βλέπουν» το ένα το άλλο (μη χρησιμοποιείτε το δίκτυο Wi-Fi επισκεπτών).
- Βεβαιωθείτε ότι το ρολόι και το τηλέφωνο είναι στο ίδιο δίκτυο και στην ίδια συσκευή Wi-Fi. Ιδιαίτερα οι επαναλήπτες Wi-Fi (repeaters) ή τα σημεία πρόσβασης (access points) μπορεί να δημιουργούν προβλήματα.
- Να είστε κοντά στον κύριο δρομολογητή (router) σας και μετά κάντε επανεκκίνηση στο τηλέφωνο και στο ρολόι.

**Σύζευξη :**

- Ρολόι: Ασύρματος εντοπισμός σφαλμάτων (Wireless Debugging): σημειώστε τη διεύθυνση IP.
- Wear Installer: εισάγετε την IP στην εφαρμογή Wear Installer.
- Επιλέξτε Σύζευξη νέας συσκευής (Pair new) και σημειώστε τον κωδικό σύζευξης και τον αριθμό θύρας που εμφανίζονται.
- Wear Installer: εισάγετε τον κωδικό σύζευξης + κενό + αριθμό θύρας.
- Το Wear Installer πρέπει να αναφέρει ότι η σύζευξη έγινε επιτυχώς. Αν όχι, κλείστε το Wear Installer και δοκιμάστε ξανά.

Μετά τη σύζευξη θα μπορείτε να εγκαταστήσετε το apk του AAPS Wear:

- Βγείτε/κλείστε και μετά ανοίξτε ξανά το Wear Installer.
- Στον ασύρματο εντοπισμό σφαλμάτων (wireless debug) σημειώστε την IP και τον αριθμό θύρας και βεβαιωθείτε ότι ελέγχετε/εισάγετε την IP και τον αριθμό θύρας στο Wear Installer.
- Σημείωση: ο αριθμός θύρας είναι διαφορετικός από αυτόν που χρησιμοποιήθηκε για τη σύζευξη!

## Ρύθμιση της σύνδεσης ρολογιού και τηλεφώνου από το **AAPS**

Το τελευταίο βήμα είναι να ρυθμίσετε το **AAPS** στο τηλέφωνο ώστε να επικοινωνεί με το **Wear.apk** στο ρολόι. Για αυτό, ενεργοποιήστε το πρόσθετο Wear:

* Ανοίξτε την εφαρμογή **AAPS** στο τηλέφωνο

* Ανοίξτε το **μενού** (☰) πάνω αριστερά και πηγαίνετε στο **Διαμόρφωση** > **Επικοινωνία**

* Επιλέξτε το κουτί **Wear**

![Διαμόρφωση > Επικοινωνία με το Wear ενεργοποιημένη](../images/v4/Configuration/configuration_communication_wear.png)

Για να κάνετε bolus ή άλλες ενέργειες από το ρολόι, ενεργοποιήστε επίσης το **Έλεγχος από ρολόι** στις [Ρυθμίσεις > Wear](#preferences-wear).

Για να αλλάξετε σε άλλο watchface του **AAPS**, πατήστε παρατεταμένα το watchface στην αρχική οθόνη του ρολογιού και πατήστε **Προσαρμογή** (Customize). Μετά σύρετε προς τα δεξιά μέχρι να φτάσετε σε όλα τα watchface του **AAPS**.

Αν το **AAPS** Wear.apk έχει εγκατασταθεί σωστά στο έξυπνο ρολόι, θα μοιάζει έτσι:


![Το πρόσθετο Wear με το συνδεδεμένο Galaxy Watch και η εφαρμογή AAPS στο ρολόι](../images/wearos/wear_apk_installed.png)


Σε ορισμένα έξυπνα ρολόγια, όπως το Samsung Galaxy, η ρύθμιση «Remote Connection» (Απομακρυσμένη σύνδεση) στις Advanced Features (Προηγμένες λειτουργίες) του Samsung Galaxy πρέπει να είναι **ενεργοποιημένη** για να χρησιμοποιείτε το **Wear.apk** και το **AAPS** απομακρυσμένα μέσω Wi-Fi.

![Galaxy Wearable, Προηγμένες λειτουργίες, Απομακρυσμένη σύνδεση ενεργοποιημένη](../images/wearos/galaxy_wearable_remote_connection.png)

(wear-os-watch-phone-communication)=

### Αντιμετώπιση προβλημάτων στην επικοινωνία ρολογιού **AAPS** - τηλεφώνου **AAPS**

1.  Αν το EasyFire tools δεν συνδέεται ή αν λαμβάνετε «authorisation failed» > ελέγξτε ότι η διεύθυνση IP έχει εισαχθεί σωστά.
2.  Ελέγξτε ότι το έξυπνο ρολόι είναι συνδεδεμένο στο διαδίκτυο (και όχι μόνο με το τηλέφωνο μέσω Bluetooth).
3.  Ελέγξτε ότι το τηλέφωνο **AAPS** και το έξυπνο ρολόι είναι σε σύζευξη ή συνδεδεμένα στην εφαρμογή της Samsung.
4.  Μπορεί επίσης να βοηθήσει μια πλήρης επανεκκίνηση του τηλεφώνου και του ρολογιού (δηλαδή απενεργοποίηση και ενεργοποίηση του τηλεφώνου)
5.  Αν καταφέρατε να κατεβάσετε το Wear.apk στο τηλέφωνο αλλά δεν λαμβάνετε δεδομένα BG, _ελέγξτε_ ότι εγκαταστήσατε (side-load) το σωστό apk του **AAPS** Wear στο ρολόι: η εφαρμογή ρολογιού ενός build μέσω browser είναι το αρχείο `aaps-wear-….apk`, δείτε [Δημιουργία της εφαρμογής AAPS για Wear](../WearOS/BuildingAapsWearOS.md). Αν το αρχείο που εγκαταστήσατε είναι ένα από τα εξής: α) ένα apk Wear του **AAPSClient** (ενώ το τηλέφωνο τρέχει το **AAPS**)· β) ένα αρχείο `.aab`· ή γ) ένα αρχείο με τη λέξη «debug» στο όνομά του, τότε δεν επιλέξατε το σωστό apk Wear OS κατά το build.
6.  Ελέγξτε ότι ο δρομολογητής (router) σας δεν απομονώνει τις συσκευές μεταξύ τους.

Περισσότερες συμβουλές αντιμετώπισης προβλημάτων θα βρείτε [εδώ](https://freepoc.org/wear-installer-help-page/#:~:text=If%20you%20are%20having%20problems,your%20phone%20and%20your%20watch.)

(WearOS_changing-to-AAPS-watchface)=

## Αλλαγή σε watchface του AAPS στο ρολόι σας WearOS

Η τυπική έκδοση του AAPS Wear OS APK περιέχει αρκετά watchface. Αφού εγκαταστήσετε το AAPS Wear APK στο ρολόι σας, θα είναι διαθέσιμα. Τα βήματα για να επιλέξετε ένα:

1. Στο ρολόι σας (αν είναι WearOS), πατήστε παρατεταμένα το τρέχον watchface για να ανοίξει η οθόνη επιλογής watchface. Κάντε κύλιση τέρμα δεξιά μέχρι να δείτε το κουμπί «Add Watch Face» (Προσθήκη watchface) και επιλέξτε το

![Οθόνη επιλογής watchface με το κουμπί Add watch face (Προσθήκη watchface)](../images/wearos/watchface_add.png)

2. Κάντε κύλιση στη λίστα μέχρι να βρείτε το «AAPS(Προσαρμοσμένο)» (ανάλογα με το ρολόι, τα watchface των εγκατεστημένων εφαρμογών εμφανίζονται στην ενότητα «Downloaded» (Ληφθέντα) ή ομαδοποιημένα ανά εφαρμογή) και πατήστε στη μέση της εικόνας για να το προσθέσετε στη σύντομη λίστα με τα τρέχοντα watchface σας. Μην ανησυχείτε για την τρέχουσα εμφάνιση του watchface «AAPS(Προσαρμοσμένο)». Θα επιλέξετε την εμφάνιση (skin) που προτιμάτε στο επόμενο βήμα.

![Λίστα των watchface του AAPS, με το AAPS(Προσαρμοσμένο)](../images/wearos/watchface_list_aaps.png)

3. Τώρα ανοίξτε το AAPS στο τηλέφωνο και ανοίξτε το πρόσθετο Wear: **Διαμόρφωση** > **Επικοινωνία** > **Wear** > **Άνοιγμα πρόσθετου** (επιλέξτε πρώτα το **Wear** αν δεν είναι ενεργοποιημένο).

![Το πρόσθετο Wear με την κάρτα Προσαρμοσμένο Watchface](../images/wearos/wear_plugin_custom_watchface.png)

4. Πατήστε το κουμπί «Φόρτωση Watchface» και επιλέξτε το watchface που σας αρέσει

![Η λίστα «Επιλογή προσαρμοσμένου Watchface»](../images/wearos/select_custom_watchface.png)

5. Ελέγξτε το ρολόι σας: το watchface «AAPS(Προσαρμοσμένο)» πρέπει τώρα να δείχνει την εμφάνιση που επιλέξατε. Περιμένετε λίγα δευτερόλεπτα να γίνει ανανέωση. Η οθόνη **Wear** στο τηλέφωνο δείχνει τώρα το όνομα του watchface που φορτώθηκε και μια προεπισκόπησή του. Το **Πληροφορίες Watchface** δείχνει τις λεπτομέρειές του και τα πεδία που περιέχει, και το **Περισσότερα Watchface** ανοίγει τον [ιστότοπο ανταλλαγής](../ExchangeSiteCustomWatchfaces/index.md), όπου μπορείτε να κατεβάσετε άλλα προσαρμοσμένα watchface. Τώρα μπορείτε να προσαρμόσετε τις επιπλοκές κ.λπ.: πατήστε παρατεταμένα το watchface και μετά πατήστε το κουμπί «Προσαρμογή» (Customize) στην εικόνα του watchface.

```{admonition} Complications on a custom watchface
:class: note
Τα προσαρμοσμένα watchface που φτιάχτηκαν με την έκδοση 3.0 ή νεότερη της μορφής custom watchface μπορούν να έχουν έως πέντε θέσεις επιπλοκών, με θέση και μέγεθος που ορίζει το ίδιο το watchface (**Διάταξη επιπλοκών**). Στο ρολόι, πατήστε παρατεταμένα το watchface, πατήστε **Προσαρμογή** (Customize) και πατήστε **Επιπλοκή 1** έως **Επιπλοκή 5** για να επιλέξετε την πηγή δεδομένων που εμφανίζεται σε κάθε θέση. Οι ίδιες γραμμές εμφανίζονται στην εφαρμογή AAPS του ρολογιού, στις **Ρυθμίσεις** > **AAPS(Προσαρμοσμένο)**· αν πατήσετε μία από αυτές εκεί, ανοίγει η ίδια λίστα επιλογής. Η **Προτεραιότητα τύπου επιπλοκής** ορίζει αν μια θέση προτιμά τιμή ή μετρητή (gauge), κείμενο ή εικονίδιο, όταν η πηγή δεδομένων προσφέρει πολλά από αυτά. Μια αλλαγμένη προτεραιότητα ισχύει μόνο την επόμενη φορά που θα επιλέξετε πηγή δεδομένων για αυτή τη θέση.

Αυτές οι θέσεις λειτουργούν μόνο σε ρολόγια με **Wear OS 5 ή παλαιότερο**, όπου το προσαρμοσμένο watchface τρέχει ως πραγματικό watchface. Σε **Wear OS 6 και νεότερο**, το προσαρμοσμένο watchface εμφανίζεται ως εικόνα χωρίς τις θέσεις επιπλοκών του, και τα βήματα 1 και 2 παραπάνω δεν χρειάζονται: βεβαιωθείτε ότι το **Προσαρμοσμένο Watchface** είναι επιλεγμένο στο **Watchface εγκατεστημένο στο ρολόι** στο πρόσθετο **Wear** του τηλεφώνου (δείτε [το watchface που εγκαθιστά το AAPS](#wearos-aaps-v4-watchface)).
```

## Watchface AAPSv2 - Υπόμνημα

![Υπόμνημα του watchface AAPSv2](../images/wearos/Watchface_Legend.png)

A - χρόνος από την τελευταία εκτέλεση του κυκλώματος

B - μέτρηση του CGM

C - λεπτά από την τελευταία μέτρηση του CGM

D - μεταβολή σε σχέση με την τελευταία μέτρηση του CGM (σε mmol ή mg/dl)

E - μέση μεταβολή της μέτρησης του CGM τα τελευταία 15 λεπτά

F - μπαταρία τηλεφώνου

G - βασικός ρυθμός (εμφανίζεται σε U/h με τον κανονικό ρυθμό και σε % κατά τη διάρκεια του TBR)

H - BGI (blood glucose impact, επίδραση στη γλυκόζη αίματος) -> πόσο «θα έπρεπε» να ανεβαίνει ή να πέφτει η γλυκόζη αίματος (BG) μόνο με βάση τη δράση της ινσουλίνης.

I - υδατάνθρακες (ενεργοί υδατάνθρακες | e-carbs στο μέλλον)

J - ενεργή ινσουλίνη (από bolus | από βασικό ρυθμό)
