
# Σημειώσεις έκδοσης

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Ακολουθήστε τις οδηγίες στον [οδηγό ενημέρωσης](UpdateToNewVersion.md) για να ενημερώσετε σε νέα έκδοση. Η ενότητα αντιμετώπισης προβλημάτων στη σελίδα με τις οδηγίες ενημέρωσης καλύπτει επίσης τις πιο συχνές δυσκολίες κατά την ενημέρωση του **AAPS**.

```{admonition} Upgrading from AAPS v3?
:class: tip
Δείτε [Τι άλλαξε στο AAPS v4](V4Changes.md) για τις σημαντικές αλλαγές στη συμπεριφορά — λειτουργίες που μετακινήθηκαν, μετονομάστηκαν ή αφαιρέθηκαν.
```

Όταν υπάρχει νέα ενημέρωση, θα λάβετε μια ειδοποίηση σαν αυτή:

![Πληροφορίες ενημέρωσης](../images/AAPS_LoopDisable90days.png)

Αν δεν κάνετε ενημέρωση μέχρι την ημερομηνία λήξης, το **AAPS** θα περάσει σε Ανοιχτό Κύκλωμα.

Δείτε [Τέλος υποστήριξης](EndOfLife.md) για τις ημερομηνίες λήξης των εκδόσεων του AAPS.

**Μην αγνοείτε την ειδοποίηση.** Οι νέες εκδόσεις του **AAPS** φέρνουν σημαντικές διορθώσεις ασφάλειας. Γι' αυτό, κάθε χρήστης του **AAPS** πρέπει να ενημερώνει στην τελευταία έκδοση το συντομότερο δυνατό. Αυτή είναι μια προσπάθεια να βελτιωθεί η ασφάλεια για κάθε χρήστη του **AAPS** και για την κοινότητα DIY. Σας ευχαριστούμε για την κατανόηση.

(maintenance-android-version-aaps-version)=

## Έκδοση Android και έκδοση AAPS

Αν το smartphone σας έχει έκδοση Android παλαιότερη από το Android 12, δεν θα μπορείτε να χρησιμοποιήσετε το AAPS v3.4 και νεότερο, γιατί απαιτεί τουλάχιστον Android 12.

Για να μπορούν οι χρήστες με παλαιότερο Android να χρησιμοποιούν παλαιότερη έκδοση του AAPS, κυκλοφόρησαν νέες εκδόσεις που αλλάζουν μόνο τον έλεγχο της έκδοσης. Δεν περιλαμβάνονται άλλες βελτιώσεις.

Βρείτε την έκδοση Android σας στον παρακάτω πίνακα και χρησιμοποιήστε την αντίστοιχη έκδοση του **AAPS**. Ο κώδικας κατεβαίνει από το <https://github.com/nightscout/AndroidAPS> με τον κλάδο που φαίνεται.

| Η έκδοση Android σας   | Έκδοση AAPS που πρέπει να χρησιμοποιήσετε | Κλάδος για λήψη                                                  |
| ---------------------- | ----------------------------------------- | ---------------------------------------------------------------- |
| Android 12 και νεότερο | Τελευταία έκδοση                          | [master](https://github.com/nightscout/AndroidAPS) (προεπιλογή)  |
| Android 11             | **3.3.2.1**                               | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9, 10          | **3.2.0.4**                               | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8              | **2.8.2.1**                               | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7              | **2.6.2**                                 | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)     |

## Έκδοση WearOS

- Το AAPS απαιτεί WearOS 3.0, 3.2 ή 3.5 (Android 11, API level 30) ή νεότερο. Τα ρολόγια WearOS 2 δεν υποστηρίζονται.

```{tip}
Το WearOS 5, API level 34 (Android 14) έχει [περιορισμούς](#BuildingAapsWearOs-WearOS5).
```

Οι εκδόσεις με επικεφαλίδα είναι η τελευταία έκδοση για κάθε έκδοση Android (δείτε τον παραπάνω πίνακα). Οι άλλες εκδόσεις ακολουθούν ενδιάμεσα, με τις σημειώσεις τους ή με σύνδεσμο προς αυτές στο GitHub.

(latestrelease)=

(version402)=

## Έκδοση 4.0.2

Ημερομηνία κυκλοφορίας: XX-12-2026

Η 4.0.2 αλλάζει τον τρόπο με τον οποίο το κύριο τηλέφωνο χρησιμοποιεί το Nightscout. Παρακαλούμε διαβάστε το [Το κύριο τηλέφωνο μόνο ανεβάζει στο Nightscout](#v4changes-nightscout-upload-only) πριν ενημερώσετε.

Η έκδοση 4.0.2 χρειάζεται **Nightscout 15.0.9** ή νεότερο. Ενημερώστε πρώτα το Nightscout, δείτε [Τα τρόφιμα μοιράζονται μέσω του Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
Το κύριο τηλέφωνο δεν παίρνει πια θεραπείες, προσωρινούς στόχους, αλλαγές προφίλ ή αλλαγές του τρόπου λειτουργίας που καταχωρίστηκαν στον ιστότοπο του Nightscout ή σε άλλες εφαρμογές. Για να κάνετε αλλαγές από άλλο τηλέφωνο, χρησιμοποιήστε ένα συζευγμένο [AAPSClient](../RemoteFeatures/ClientMasterControl.md) και ενεργοποιήστε το **Να επιτρέπεται ο έλεγχος από πελάτες** στο κύριο τηλέφωνο.
```

**Νέα**

- Wear OS 6 @olorinmaia @t1dude:
  - [Overview watchface](#wearos-overview-watchface): a simple watchface that looks like the overview on the phone
  - The watchfaces are cards with a preview on the **Wear** screen of the phone ([the watchface AAPS installs](#wearos-aaps-v4-watchface))
  - New complication **Reservoir** ([Complications](#Watchfaces-complications))

**Τροποποίηση**

- Nightscout @MilosKozak:
  - Το κύριο τηλέφωνο ανεβάζει πάντα όλα τα δεδομένα του, μαζί και το BG. Οι ρυθμίσεις για το ανέβασμα, για τη λήψη δεδομένων από το Nightscout και για τα websockets αφαιρέθηκαν ([Ρυθμίσεις](#Preferences-nsclient-synchronization))
  - Το κύριο τηλέφωνο παίρνει από το Nightscout μόνο το BG (όταν το Nightscout είναι η πηγή BG), τη λίστα τροφίμων και τα δεδομένα ενός πλήρους συγχρονισμού. Αυτό που λεγόταν ενισχυμένη λειτουργία είναι τώρα πάντα ενεργό ([Τι παίρνει η κύρια συσκευή από το Nightscout](#client-master-control-hardened-mode))
  - Το **Να επιτρέπεται ο έλεγχος από πελάτες** είναι ανενεργό από προεπιλογή, και στην Απλή λειτουργία. Βρίσκεται στο **Διαχείριση → Εξουσιοδοτημένοι πελάτες** και στις ρυθμίσεις του NSClient. Ένα κύριο τηλέφωνο με συζευγμένους πελάτες το κρατά ενεργό
  - Το κύριο τηλέφωνο κρατά ένα websocket ανοιχτό μόνο όσο ο έλεγχος από πελάτες είναι ενεργός ή το Nightscout είναι η πηγή BG· αλλιώς ελέγχει το Nightscout κάθε 5 λεπτά
  - Ο πλήρης συγχρονισμός παίρνει μόνο τα δεδομένα που έγραψε μια κύρια συσκευή AAPS. Το αρχείο `full_sync_all` στο `AAPS/extra` κάνει έναν πλήρη συγχρονισμό να πάρει τα πάντα ([Αντιμετώπιση προβλημάτων του NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - Μια ειδοποίηση εξηγεί την αλλαγή μία φορά μετά την ενημέρωση, στο κύριο τηλέφωνο και στο AAPSClient
  - Απαιτείται Nightscout 15.0.9 ή νεότερο. Με παλαιότερο Nightscout, το AAPS εμφανίζει μια ειδοποίηση ([Τα τρόφιμα μοιράζονται μέσω του Nightscout](#v4changes-food-sync))
- Τρόφιμα @MilosKozak:
  - Ένα τρόφιμο που προστίθεται ή αλλάζει στο Nightscout έρχεται στο AAPS χωρίς Πλήρη συγχρονισμό (#5675)
  - Το κύριο τηλέφωνο ανεβάζει τις δικές του αλλαγές τροφίμων στο Nightscout. Ένα συζευγμένο AAPSClient με τον ρόλο Φροντιστής αλλάζει τα τρόφιμα μέσω του κύριου τηλεφώνου ([Τα τρόφιμα μοιράζονται μέσω του Nightscout](#v4changes-food-sync))
- [Scenes](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - A running scene owns the temp target and the profile: they cannot be changed outside the scene, except a Hypo temp target ([What you cannot change while a scene runs](#scenes-locks))
  - The running scene can be changed while it runs; its profile percentage moves in steps of 5 ([Changing the running scene](#scenes-change-running))
  - A scene can run with no end time ([Ongoing scenes](#scenes-ongoing))
  - A scene keeps its own target value. **Load target from** copies the target of a temp target preset
- [Automation](../DailyLifeWithAaps/Automations.md): new action **Stop scene** @olorinmaia
- Main screen @MilosKozak:
  - New status block: the running mode is drawn around the BG circle, and chips show what the loop does with insulin now and the sensitivity in words ([Status block](#aaps-screens-profile--target))
  - The top bar hides in every layout. A menu button and a settings button stay beside the profile pill
  - The [widgets](../DailyLifeWithAaps/Widgets.md) **AAPS widget** and **AAPS glucose circle** look like the status block of the main screen
- [Configuration](#configuration-v4): one card per category. A tap on a plugin opens it, the swap button changes it @MilosKozak
- Settings: a banner tells when Simple mode hides settings ([Simple mode](#preferences-simple-mode)) @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): AAPS checks the serial number and firmware of the pump at pairing @MilosKozak
- Settings export by [Automation](../DailyLifeWithAaps/Automations.md): the action waits for the cloud upload and fails when a chosen place fails @MilosKozak
- Profile helper: an age above 18 gets the profile of age 18 (#5689) @MilosKozak

**Συνεισφέροντες**

@MilosKozak @olorinmaia @t1dude

Πλήρης λίστα αλλαγών: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Έκδοση 4.0.1

Ημερομηνία κυκλοφορίας: 30-11-2026

Η 4.0.1 είναι κυρίως έκδοση διορθώσεων για την 4.0.0. Παρακαλούμε ενημερώστε.

**Νέα**

- [Κύρια οθόνη](#the-homescreen): πιο ήρεμος σχεδιασμός. Το BG μένει στο επάνω μέρος, ο βασικός ρυθμός, τα SMB και οι θεραπείες σχεδιάζονται στο γράφημα BG, πιο διακριτικές γραμμές και πλέγμα με τελείες @MilosKozak
- [Καθολική αναζήτηση](../DailyLifeWithAaps/GlobalSearch.md): πρόσφατες αναζητήσεις, καθεμία μπορεί να διαγραφεί @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (εκτός των ΗΠΑ) μέσω της Ανάγνωσης ειδοποιήσεων @BernhardRo
- xDrip: η πηγή Libre 3 αναγνωρίζεται ως Libre 3 @ahaarrestad
- [Στατιστικά](../Maintenance/Reviewing.md): eA1c και GMI και σε mmol/mol· το PGR χρησιμοποιεί τον τύπο της δημοσίευσης @MilosKozak
- Αντλίες: μια αντλία που δεν απαντά πια μπορεί να αφαιρεθεί @MilosKozak
- DanaR: επιλογή χαμηλής δεξαμενής @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): το Πλήρωση/Γέμισμα επέστρεψε @MilosKozak
- [Σενάρια](../DailyLifeWithAaps/Scenes.md): προσωρινός στόχος στο πρότυπο Ύπνος @MilosKozak
- Γλώσσα: προστέθηκαν τα Εβραϊκά @MilosKozak

**Διορθώσεις**

- Αντλίες @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: ένα bolus, ένας προσωρινός βασικός ρυθμός ή ένα εκτεταμένο bolus που η απάντησή του χάθηκε ελέγχεται στην αντλία, και ένα bolus που σταμάτησε μετρά μόνο όσο χορηγήθηκε
  - Dana RS/i: η σύζευξη δεν αποτυγχάνει πια εξαιτίας παλιάς δέσμευσης (bonding) ή δεύτερης απάντησης στον έλεγχο της αντλίας
  - Omnipod DASH: ένα bolus 16,15 U δεν απορρίπτεται πια
  - Εγγραφή προφίλ: μια εγγραφή που η αντλία δεν έκανε δεν αναφέρεται ως ολοκληρωμένη
  - [Αλλαγή ινσουλίνης](../AdvancedOptions/InsulinConcentration.md): συναγερμός, και καμία δόση, μέχρι η αντλία να έχει τη νέα συγκέντρωση
  - Combo: κάθε κλείδωμα μετά από σφάλμα της αντλίας τελειώνει όταν περάσει ο χρόνος του
- [Carelevo](../CompatiblePumps/CareLevo.md): ο οδηγός γεμίσματος ινσουλίνης χρησιμοποιεί 1 mL, όπως στην επίσημη εφαρμογή @Kisu-Choi
- Κύκλωμα και υπολογισμός @MilosKozak:
  - [Δυναμική ISF](../DailyLifeWithAaps/DynamicISF.md): ένα TDD ίσο με 0 δεν σταματά πια το κύκλωμα
  - Ένα σφάλμα σε βήμα γραφήματος ή στο αρχείο καταγραφής AMA δεν παραλείπει πια την εκτέλεση του κυκλώματος
  - AutoISF: το Εύρος γλυκόζης λόγου χορήγησης SMB εμφανίζεται στη μονάδα του προφίλ
  - Autotune: διορθώσεις για εκτεταμένα bolus, ημέρες χωρίς γλυκόζη και σημεία ISF χωρίς ενεργή ινσουλίνη
- Nightscout και πελάτες @MilosKozak:
  - Μία λανθασμένη θεραπεία δεν σταματά πια τον συγχρονισμό, και οι διάρκειες «χωρίς λήξη» διατηρούνται
  - Ένα κενό στη διεύθυνση Nightscout δεν προκαλεί πια κατάρρευση της εφαρμογής
  - Ένα AAPSClient που αναβαθμίστηκε διατηρεί το DIA των εγγραφών του
  - Ένας πελάτης που σταμάτησε να ανεβάζει δεδομένα δεν δείχνει πια το τελευταίο του επίπεδο μπαταρίας
  - Η δεξαμενή μπορεί να είναι «άγνωστη», αντί για 0, στο Nightscout, στο ρολόι και στον αυτοματισμό
- Προστασία και ρυθμίσεις @MilosKozak:
  - Ένα μήνυμα για όλα τα αιτήματα, ο κύριος κωδικός λειτουργεί πάντα, το δακτυλικό αποτύπωμα ζητείται ξανά όταν το σύστημα το διέκοψε
  - Αποθήκη ρυθμίσεων: ασφαλέστερες εγγραφές και χειρισμός του Keystore
  - Η εναλλαγή ενός πρόσθετου ζητά τον κωδικό ρυθμίσεων, και από την αναζήτηση (δείτε [Διαμόρφωση](../SettingUpAaps/ConfigBuilder.md))
  - Η Επικοινωνία με SMS μένει ενεργή μετά από αναβάθμιση από την 3.x
  - Εισαγωγή: η ινσουλίνη ενός αντιγράφου ασφαλείας 3.x προστίθεται στη λίστα ινσουλινών
- Ειδοποιήσεις: ο ήχος σταματά όταν ένας επείγων συναγερμός χωρίς ενέργειες απορριφθεί με σύρσιμο @jbr7rr
- Αυτοματισμός: μια νέα συνθήκη γλυκόζης ξεκινά από τη χαμηλότερη τιμή, και μια επιλογή στον επεξεργαστή σκανδάλης εμφανίζεται αμέσως @sashasochka @olorinmaia
- Γραφήματα: τα γραφήματα κάτω από το BG ακολουθούν το ζουμ του BG και όταν το ιστορικό είναι μικρό @olorinmaia· η πιο πρόσφατη μέτρηση δεν λείπει πια @MilosKozak
- Επιλογή σημείου: τα ονόματα των θέσεων είναι μεταφρασμένα @olorinmaia
- Κύρια οθόνη: χρώματα επιπέδων κατάστασης, κουμπιά εισαγωγής με κύλιση, κείμενο στο Samsung Now bar @premnirmal
- Χωρίς λευκή αναλαμπή ανάμεσα στις οθόνες @mcnelson
- Τρόφιμα NS: μια δεκαδική τιμή δεν προκαλεί πια απώλεια ολόκληρης της λίστας τροφίμων @Philoul
- Γλώσσες από δεξιά προς τα αριστερά: τα γραφήματα μένουν από αριστερά προς τα δεξιά, η διαφορά (delta) κρατά το πρόσημό της μπροστά @MilosKozak
- Οι τιμές BG στρογγυλοποιούνται, δεν αποκόπτονται @MilosKozak
- Πολλές μικρότερες διορθώσεις στις οθόνες: χαμηλά παράθυρα, μεγάλα ονόματα, οριζόντιος προσανατολισμός, φωτεινό θέμα @MilosKozak
- Μεταφράσεις: ευχαριστούμε όλους τους μεταφραστές στο Crowdin

**Συνεισφέροντες**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Πλήρης λίστα αλλαγών: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Έκδοση 4.0.0**

Ημερομηνία κυκλοφορίας: 31-10-2026

**Νέες λειτουργίες**

- Νέο περιβάλλον χρήσης: η εφαρμογή τηλεφώνου ξαναφτιάχτηκε σε Jetpack Compose @MilosKozak
- [Καθολική αναζήτηση](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Μετάβαση σε Kotlin Multiplatform, client για Windows, Mac, Linux desktop και iOS @MilosKozak
- [Σενάρια](../DailyLifeWithAaps/Scenes.md): αποθηκεύστε μια ομάδα ενεργειών και εκτελέστε τες μαζί @MilosKozak
- [Έλεγχος κύριας συσκευής ↔ πελάτη](../RemoteFeatures/ClientMasterControl.md): αποστολή εντολών από ένα τηλέφωνο-πελάτη στην κύρια συσκευή @MilosKozak
  - [Ρόλοι πελατών](#client-master-control-roles): Μόνο ανάγνωση, Γεύματα, Φροντιστής ή Διαχειριστής για κάθε πελάτη @MilosKozak
  - [Ενισχυμένη λειτουργία](#client-master-control-hardened-mode): όταν ο έλεγχος από πελάτες είναι ενεργός, η κύρια συσκευή δέχεται αλλαγές μόνο από συζευγμένους πελάτες @MilosKozak
  - Σύζευξη με κωδικό QR, που ρυθμίζει επίσης το Nightscout στον πελάτη, ή με PIN· το μυστικό σύζευξης αντικαθίσταται αμέσως μετά τη σύζευξη @MilosKozak
  - [Δικό του διακριτικό Nightscout](#client-master-control-own-token) για κάθε πελάτη, μόνο με τα δικαιώματα που χρειάζεται ένας πελάτης @MilosKozak
- Υποστήριξη [συγκέντρωσης ινσουλίνης](../AdvancedOptions/InsulinConcentration.md) (U200, U500) σε αντλίες, οδηγό και προφίλ @Philoul @MilosKozak
- Διαχείριση ινσουλίνης: κατάλογος ινσουλινών, ψευδώνυμα, επιλογή στο προφίλ και στον οδηγό @Philoul
- Πρόσθετο βαθμονόμησης @MilosKozak
- [Εξομάλυνση](../CompatibleCgms/SmoothingBloodGlucoseData.md): Unscented Kalman Filter (UKF) @piecycle
- Νέες [ενέργειες αυτοματισμού](#automations-automation-action): **Αλλαγή εξομάλυνσης** @olorinmaia, και **Εκτέλεση**, **Ενεργοποίηση** ή **Απενεργοποίηση σεναρίου** @MilosKozak
- [Εναλλαγή σημείων](#Aapsscreens-site-rotation): καταγραφή και εναλλαγή των σημείων έγχυσης @Philoul @MilosKozak
- Ανανέωση του [Autotune](../AdvancedOptions/Autotune.md) @Philoul
- Νέα [widgets](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- Προσβασιμότητα: η εφαρμογή τηλεφώνου λειτουργεί με αναγνώστη οθόνης - στοιχεία ελέγχου με ονόματα, εκφώνηση της κατάστασης, περιγραφές γραφημάτων και επικεφαλίδες για γρήγορη πλοήγηση @MilosKozak
- [Εισαγωγή ρυθμίσεων](../Maintenance/ExportImportSettings.md): μπορεί να κρατήσει τις ρυθμίσεις της αντλίας @MilosKozak
- Η μόνιμη ειδοποίηση χρησιμοποιεί τις ζωντανές ενημερώσεις (live updates) του Android, με υποστήριξη για το Samsung Now bar και το delta @premnirmal
- Γράφημα γλυκόζης: [πατήστε παρατεταμένα](#aaps-screens-graph-press-and-hold) για να δείτε τις τιμές σε μια μέτρηση, σε κάθε γράφημα της επισκόπησης @t1dude @olorinmaia
- Βελτιώσεις απόδοσης @MilosKozak
- Αυτόματοι e-carbs στον Οδηγό Bolus @MilosKozak

**Νέες συσκευές**

- **CareLevo**: νέος [οδηγός αντλίας](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**: υποστήριξη @MilosKozak
- **Instara**: νέα πηγή CGM @leohunt

**Βελτιώσεις στους οδηγούς αντλιών**

- Οι οθόνες επισκόπησης αντλίας ξαναφτιάχτηκαν για Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn και Equil @MilosKozak
- **Omnipod DASH**: κωδικοί Ref όπως στο PDM και κατανοητές περιγραφές σφαλμάτων, αντιστάθμιση απόκλισης (drift) πάντα ενεργή, καλύτερη αναφορά του τύπου bolus @nl-ruud
- **Omnipod**: τελική ημερομηνία λήξης για Dash και Eros @mcnelson
- **DanaR, RS**: εξομοιωτής αντλίας για δοκιμές @MilosKozak
- **Equil**: εξομοιωτής αντλίας για δοκιμές @MilosKozak
- Πολλές διορθώσεις σε αντλίες και στο κύκλωμα @MilosKozak και άλλοι

**Wear OS**

- Η [εφαρμογή ρολογιού](../WearOS/WearOsSmartwatch.md) ξαναφτιάχτηκε σε Compose, νέα πλακίδια και επιπλοκές, αυτόματη εγκατάσταση watchface (Watch Face Push) σε Wear OS 6+ @olorinmaia @Philoul
- Το CustomWatchface είναι διαθέσιμο για WearOS 6.0 (GW7, GW8, GW9...) με ένα ειδικό watchface WFF @Philoul @olorinmaia
- Το CustomWatchface μπορεί τώρα να περιέχει 5 θέσεις επιπλοκών που μπορείτε να προσαρμόσετε (νέα λειτουργία διαθέσιμη μόνο για παλαιότερα ρολόγια) @Philoul
- Νέο [watchface WFF βασισμένο στις επιπλοκές του AAPS](#wearos-complications-watchface-setup) @olorinmaia
- Διορθώσεις στο αποτέλεσμα του Οδηγού Bolus και του Γρήγορου Οδηγού @olorinmaia
- Νέα δραστηριότητα γραφήματος γλυκόζης και τρόπου λειτουργίας στο κύριο μενού @olorinmaia
- Οδηγός Bolus: σελίδα [τύπου γεύματος](#WearOsSmartwatch-wizard-meal-type) που χωρίζει τους υδατάνθρακες όπως ο οδηγός του τηλεφώνου, και [χρόνος υδατανθράκων](#WearOsSmartwatch-wizard-carb-time) με την υπενθύμιση *Ώρα για φαγητό* στο ρολόι @olorinmaia
- [Συναγερμοί του τηλεφώνου στο ρολόι](#WearOsSmartwatch-phone-alarms): το ρολόι δείχνει τον συναγερμό και προσφέρει Αθόρυβο και Σίγαση 5 λεπ. @olorinmaia

**Build**

- Workflows CI για builds από tag/κλάδο, αντιστοίχιση εκδόσεων JDK @Angus-repo

**Συνεισφέροντες**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Πλήρης λίστα αλλαγών: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Έκδοση 3.4.2.6

- Equil: βελτίωση της σταθερότητας @MilosKozak

---

(version3425)=

**Έκδοση 3.4.2.5**

- Equil: διόρθωση race condition @MilosKozak

---

(version3424)=

**Έκδοση 3.4.2.4**

- Διορθώσεις στο Equil @MilosKozak
- Διόρθωση του συγχρονισμού προφίλ με το NS @MilosKozak

---

(version3423)=

**Έκδοση 3.4.2.3**

- Dash: επίλυση της απόκλισης (drift) @nl-ruud
- NSClientV3: διόρθωση του κενού μετά την επανασύνδεση @MilosKozak
- Αυτοματισμός: διόρθωση της αποσειριοποίησης (deserialization) @MilosKozak
- Equil: διόρθωση της αναφοράς μπαταρίας @MilosKozak
- Workflow καθαρισμού @vanelsberg
- Equil: βελτίωση της ανάκαμψης από σφάλματα @MilosKozak
- DanaRS: διόρθωση της επικοινωνίας με την εγχώρια αντλία @MilosKozak
- Insight: διόρθωση του συγχρονισμού TBR @MilosKozak
- Dash: διόρθωση σφάλματος ενεργοποίησης @nl-ruud

---

(version3422)=

**Έκδοση 3.4.2.2**

- Διόρθωση προβλημάτων με τις Equil και Medtronic
- Βελτίωση της ασφάλειας του Medtrum

---

(version3421)=

**Έκδοση 3.4.2.1**

- Equil: διόρθωση της σύζευξης και του παραθύρου προόδου @MilosKozak

---

(version3420)=

**Έκδοση 3.4.2.0**

Ημερομηνία κυκλοφορίας: 02-04-2026

- Equil: διόρθωση της αντίστασης για διάφορα μοντέλα @hhfcvmars
- Tidepool: διόρθωση της σύνδεσης (session) @MilosKozak
- Medtrum: διόρθωση της διαδικασίας ενεργοποίησης, ώστε να μη γίνεται διπλό γέμισμα @MilosKozak
- COB: διόρθωση του υπολογισμού COB (καλύπτει μια επικίνδυνη ακραία περίπτωση) @MilosKozak

---

(version3410)=

**Έκδοση 3.4.1.0**

Ημερομηνία κυκλοφορίας: 08-03-2026

**Πυρήνας**

- Διόρθωση του χειρισμού της θερινής ώρας (DST) @MilosKozak
- Βελτίωση και ενοποίηση της αναγνώρισης κανονικού στόχου (mgdl > 99, mmol > 5,5) @MilosKozak
- SMS: προστασία της εντολής RESTART με PIN @MilosKozak
- Συντήρηση: προειδοποίηση αν επιλεγεί λάθος φάκελος @MilosKozak

**Βελτιώσεις στους οδηγούς αντλιών**

- **Omnipod DASH**: ο κώδικας του οδηγού BLE μεταφέρθηκε στην ενότητα omnipod/common @jwoglom
- **Omnipod DASH**: προσπάθεια διόρθωσης της κατάστασης σύνδεσης @MilosKozak
- **Omnipod**: έλεγχος του προφίλ πριν από την ενεργοποίηση του pod, για να μη χάνονται pods (#4534) @brianV
- **Medtronic**: διόρθωση του ίδιου τύπου κωδικοποίησης που εμφανιζόταν στο παράθυρο ρυθμίσεων @mifi100
- **Medtronic**: προετοιμασία κοινών κλάσεων αντλιών (προετοιμασία για Tandem) @andy-rozman
- **RileyLink**: διόρθωση κωδικοποίησης (#4519) @mifi100
- **Equil**: διεύρυνση της συμβατότητας αντλιών ινσουλίνης με βάση το πρόθεμα του σειριακού αριθμού (#4510) @hhfcvmars
- **Equil**: προσθήκη καταγραφής (logging) @MilosKozak
- **Diaconn G8**: διόρθωση σφάλματος στον συγχρονισμό καταγραφής και υποστήριξη υλικολογισμικού 3.58+ @miyeongkim
- **Diaconn**: διόρθωση της μετατροπής μονάδας διάρκειας TBR @miyeongkim
- **Diaconn**: χρήση του commandQueue.loadEvents() για τον συγχρονισμό ιστορικού @miyeongkim
- Δυνατότητα χορήγησης ινσουλίνης όταν το κύκλωμα είναι σε αναστολή αλλά η αντλία είναι διαθέσιμη @cschuijt

**Cloud / Αντίγραφα ασφαλείας**

- Προσθήκη αντιγράφων ασφαλείας στο Google Drive @Angus-repo
- Ειδοποίηση του περιβάλλοντος χρήσης όταν αλλάζει η κατάσταση σφάλματος της αποθήκευσης cloud @Angus-repo
- Δυνατότητα τοπικής αποθήκευσης και αποθήκευσης cloud ταυτόχρονα @Angus-repo

**Tidepool**

- Βελτίωση της μετάβασης σε Tidepool OAuth2 @MilosKozak
- Διόρθωση της αόριστης κατάστασης BLOCKED του Tidepool, διόρθωση της απόρριψης κενών SSID @michaeln-synapse

**NSClient**

- NSCv3: βελτίωση της επανασύνδεσης @MilosKozak

**Wear OS**

- Εμφάνιση του νέου IOB στο αποτέλεσμα του Οδηγού, αν το IOB χρησιμοποιείται στους υπολογισμούς @olorinmaia
- Διόρθωση του BolusProgress στο ρολόι με τη συνολική ποσότητα @Philoul

**Περιβάλλον χρήσης (UI)**

- Βελτίωση του εικονιδίου ic_none για την Εναλλαγή σημείων @Philoul
- Διόρθωση: η ρύθμιση διαχείρισης αντλίας στην Εναλλαγή σημείων δεν χρησιμοποιούνταν @samfundev

**Συνεισφέροντες**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Έκδοση 3.4.0.0**

Ημερομηνία κυκλοφορίας: 31-12-2025

**Πριν από την αναβάθμιση:**

* Αυτή η έκδοση απαιτεί Google Android 12.0 ή νεότερο. Ελέγξτε την έκδοση του τηλεφώνου σας πριν προσπαθήσετε να κάνετε την ενημέρωση.
* Ενημερώστε στο τελευταίο Android Studio ή, καλύτερα, χρησιμοποιήστε τη δημιουργία μέσω browser.

**Νέες λειτουργίες**

* Τρόπος λειτουργίας @MilosKozak
  * Εμφάνιση του [ιστορικού κατάστασης του κυκλώματος](#AapsScreens-running-mode) στις καρτέλες θεραπειών
  * Εμφάνιση και δυνατότητα αλλαγής της [κατάστασης του κυκλώματος από το AAPSClient](#RemoteControl_aapsclient).<br>Σημείωση: χρειάζεται η ρύθμιση [NSClient > Συγχρονισμός > Λήψη τρόπου λειτουργίας από το NS](#Preferences-nsclient-synchronization)
* [Νέα CGM](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* Υποστήριξη της [Εναλλαγής σημείων](#Aapsscreens-site-rotation) @Philoul
* Νέα [ενέργεια αυτοματισμού](#automations-automation-action): ενεργοποίηση ή απενεργοποίηση των SMB @MilosKozak
* Το CGM Syai είναι [αξιόπιστη πηγή](#GettingStarted-TrustedBGSource) και υποστηρίζει προηγμένο φιλτράρισμα @MilosKozak

**Βελτιώσεις στο Wear OS**

* πολύ μικρότερη κατανάλωση μπαταρίας @MilosKozak
* βελτιώσεις και διορθώσεις στο περιβάλλον χρήσης (UI) @olorinmaia
* ο κώδικας ξαναγράφτηκε σχεδόν όλος για να ταιριάζει με τις τρέχουσες βιβλιοθήκες (πριν ήταν WearOS 2) @MilosKozak
* 2 νέες επιπλοκές για επιπλέον δεδομένα @Philoul
* Μετάβαση σε σύγχρονο πάροχο επιπλοκών με DataStore @MilosKozak

**Διορθώσεις διαρροών μνήμης**

* Διορθώθηκαν διαρροές μνήμης στον κώδικα @MilosKozak
* Προστέθηκε αναφορά διαρροών μνήμης με LeakCanary στο Firebase Crashlytics @MilosKozak

**Βελτιώσεις στους οδηγούς αντλιών**

* **DanaI**: διορθώθηκαν προβλήματα αποσύνδεσης @MilosKozak
* **RileyLink**: ταχύτερη επικοινωνία με λιγότερες καθυστερήσεις @mifi100
* **Medtrum**: προστέθηκε εμφάνιση του χρόνου ενεργοποίησης και της ηλικίας του patch @vanelsberg, διόρθωση κεφαλαίων γραμμάτων στον κωδικό @MilosKozak
* **Combo**: διορθώθηκαν race conditions στα tests @MilosKozak @dv1
* **Equil**: βελτιωμένη συνδεσιμότητα, μικρότερη κατανάλωση μπαταρίας @MilosKozak

**Συγχρονισμός Nightscout**

* Βελτιωμένη αφαίρεση διπλών εγγραφών σε αποτυχία του NS @MilosKozak

**Βελτιώσεις UI/UX**

* διάφορες βελτιώσεις @MilosKozak @Philoul @olorinmaia

**Αυτοματισμός**

* Νέα ενέργεια ελέγχου SMB - ενεργοποίηση/απενεργοποίηση SMB μέσω αυτοματισμού @MilosKozak

**Δοκιμές**

* Προστέθηκαν πλήρη unit tests για τις αντλίες Equil, Eopatch, Dana και Medtronic @MilosKozak
* Βελτιωμένη σταθερότητα και κάλυψη των tests σε πολλές ενότητες (modules) @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (υποστήριξη για τη νέα πιστοποίηση του Tidepool) @MilosKozak

---

(version3321)=

## Έκδοση 3.3.2.1

Ημερομηνία κυκλοφορίας: 13-08-2025

- Διορθώθηκε η σύνδεση Bluetooth του Omnipod στο Android 16
- Διαδικασία CI (δημιουργία μέσω browser)
- Διόρθωση της μετατροπής mmol-mgdl
- Διόρθωση λάθος επιλογής ώρας στα παράθυρα διαλόγου σε κάποιες ζώνες ώρας
- Διόρθωση της ανάγνωσης κλειδιών στην απλή λειτουργία
- Διόρθωση των προβλέψεων που έλειπαν στο ρολόι
- Βελτιωμένη Διαμόρφωση
- Βελτιωμένος πλήρης συγχρονισμός NSCv3

---

(version3300)=

**Έκδοση 3.3.2.0**

Ημερομηνία κυκλοφορίας: 27-03-2025

**Πώς να κάνετε την αναβάθμιση**

* Για το build αυτής της έκδοσης απαιτείται η [έκδοση του Android Studio με το όνομα "Meerkat"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ή νεότερη. Αν έχετε ήδη κάνει build μιας έκδοσης 3.3.x, πρέπει να αναβαθμίσετε ξανά το Android Studio.

(version-enforcement)=

**Από αυτή την έκδοση, οι ειδοποιήσεις και η επιβολή εκδόσεων έγιναν πιο απλές και πιο ήπιες και λειτουργούν ως εξής:**

*  Καμία λήξη όταν η συσκευή είναι εκτός σύνδεσης (αν δεν υπάρχει σύνδεση στο internet). Αυτό σημαίνει ότι δεν υπάρχουν πια περίοδοι χάριτος 60 και 90 ημερών.
*  Μετά τη λήξη επιβάλλεται η λειτουργία LGS
*  Θα λαμβάνετε προειδοποιήσεις/ειδοποιήσεις λιγότερο συχνά:
   - απομένουν 28+ ημέρες: κάθε 7 ημέρες
   - απομένουν 27-14 ημέρες: κάθε 3 ημέρες
   - μετά μία φορά την ημέρα
   - Η ειδοποίηση δημιουργείται μετά το μεσημέρι, ώστε να μη σας ενοχλεί τη νύχτα
* Υπάρχουν μόνο 2 είδη ειδοποίησης
   - Νέα έκδοση διαθέσιμη (δεν επηρεάζει το AAPS)
   - Η εφαρμογή λήγει σε κάποια μελλοντική ημερομηνία (ακόμη δεν επηρεάζει το AAPS) / έχει λήξει (το AAPS θα περάσει σε λειτουργία LGS)

**Νέα**

* Εντολή SMS RESTART @MilosKozak
* Παράμετροι αλλαγής προφίλ από το ρολόι @olorinmaia
* Σκούρο θέμα για το watchface AAPS V2 @olorinmaia
* Βελτιώσεις στην ανταλλαγή δεδομένων του G7 @olorinmaia
* Διαμόρφωση widget @MilosKozak
* Βελτιώσεις στο περιβάλλον των Radiobuttons @olorinmaia
* Αυτοματισμός: επιλογή θέσης από χάρτη @MilosKozak
* Η έκδοση φαίνεται στις κύριες οθόνες @MilosKozak
* Επιβάλλεται η μεταγλώττιση με το υπάρχον σύστημα git (όχι λήψεις zip)
* Εμφάνιση της έκδοσης στην κύρια οθόνη @MilosKozak
* Βελτιώσεις στην αποστολή στο Tidepool @ConstantinMatheis

**Διορθώσεις σφαλμάτων**

* Διόρθωση του unbonding στο Dash @Andreas
* Διορθώσεις στο Garmin @robertbuessow @suside
* Διόρθωση της εμφάνισης του IOB στα παράθυρα διαλόγου @olorinmaia
* Βελτιώσεις στην ορθογραφία και στον έλεγχο των Βημάτων @MilosKozak
* Διορθώθηκε η εμφάνιση των εξομοιωμένων TBR @MilosKozak
* Διορθώθηκε η παράκαμψη της ασφάλειας @tdrkDev

---

**Έκδοση 3.3.1.3**

Ημερομηνία κυκλοφορίας: 21-01-2025

**Διορθώσεις σφαλμάτων**

* Dash: το bonding είναι προαιρετικό (από προεπιλογή απενεργοποιημένο) @MilosKozak
* Equil: διορθώθηκε το bolus 10+U, βελτιώσεις στους συναγερμούς @EquilHack
* Garmin: βελτιώσεις στο ρολόι @swissalpine
* Βελτιώσεις στο ρολόι @olorinmaia
* Έλεγχος της κατάστασης του κυκλώματος από το ρολόι @tdrkDev
* Βελτιώσεις σταθερότητας

*  **Ίσως χρειαστεί νέα [ρύθμιση του Authenticator](#sms-commands-authenticator-setup).**

---

**Έκδοση 3.3.1.2**

Ημερομηνία κυκλοφορίας: 15-01-2025

**Πώς να κάνετε την αναβάθμιση**

* Για το build αυτής της έκδοσης απαιτείται η [έκδοση του Android Studio με το όνομα "Ladybug Feature Drop"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ή νεότερη. **Δεν είναι το ίδιο με το απλό "Ladybug".** Αν έχετε ήδη κάνει build μιας έκδοσης 3.3.x, πρέπει να αναβαθμίσετε ξανά το Android Studio.

**Διορθώσεις σφαλμάτων**

* Dash: χρήση bonding στο Android 15+
* Επαναφέρθηκε το κουμπί Dexcom στην Επισκόπηση
* Equil: δυνατότητα αφαίρεσης αντλίας που δεν λειτουργεί
* Προειδοποίηση όταν ο Συντελεστής προσαρμογής DynISF είναι μηδέν
* NSCv3: λύση για την επικοινωνία websocket σε τηλέφωνα με λίγο διαφορετική ώρα
* Εντολές SMS: διόρθωση του OneTimePassword. **Ίσως χρειαστεί νέα [ρύθμιση του Authenticator](#sms-commands-authenticator-setup).**
* Διόρθωση προβλήματος όπου κάποιες ρυθμίσεις δεν μπορούσαν πια να αλλάξουν.
* Διόρθωση της επαναφοράς του κύριου κωδικού με την εικονική αντλία.
* Διορθώθηκε η εισαγωγή μεγάλων αρχείων αντιγράφων ασφαλείας ρυθμίσεων.

---

**Έκδοση 3.3.1.0**

Ημερομηνία κυκλοφορίας: 06-01-2025

**Αλλαγές στο περιβάλλον χρήσης (UI)**

* [Προστέθηκαν χρώματα για να ξεχωρίζουν το AAPSClient και το AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Βελτιωμένη διάταξη και εικονίδια στις ενέργειες χρήστη

**Άλλες λειτουργίες**

* Νέα συνθήκη αυτοματισμού: [αριθμός βημάτων](#screen-heart-rate-steps) @Roman Rihter
* Δυνατότητα λήψης όλων των δεδομένων στον πλήρη συγχρονισμό NSCv3 (μαζί με δεδομένα που δεν συγχρονίζονταν πριν, όπως TBR) @MilosKozak
* NSClient v3: η Ανακοίνωση λειτουργεί (_δηλ._ από το AAPSClient στο AAPS) @MilosKozak

**Τεχνικές αλλαγές και διορθώσεις σφαλμάτων**

* Διόρθωση κατάρρευσης του Insight @philoul
* Διόρθωση της δημιουργίας υπερβολικά πολλών καταχωρήσεων deviceStatus στο Nightscout @MilosKozak
* Διόρθωση της απορρόφησης υδατανθράκων @MilosKozak
* Διορθώθηκε το χρώμα των RadioButtons και CheckBoxes @MilosKozak
* Διορθώθηκε σφάλμα στη μετάβαση του ποσοστού DynISF @MilosKozak
* Διορθώθηκε η ειδοποίηση DynISF που εμφανιζόταν σε λάθος σημείο @MilosKozak
* Διορθώθηκε σφάλμα στα watchface @philoul

---

**Έκδοση 3.3.0.0**

Ημερομηνία κυκλοφορίας: 29-12-2024

**Κύρια χαρακτηριστικά**

* Η λειτουργία **[Δυναμική ISF](../DailyLifeWithAaps/DynamicISF.md)** δεν είναι πια ξεχωριστό πρόσθετο, αλλά περιλαμβάνεται τώρα ως επιλογή του πρόσθετου [OpenAPS SMB](#Config-Builder-aps), με κάποιες αλλαγές στη συμπεριφορά της:
  * Η **Αλλαγή Προφίλ** και το **Ποσοστό προφίλ** λαμβάνονται τώρα υπόψη στη **Δυναμική ISF** για την ένταση της δυναμικής ευαισθησίας
  * Υπολογίζεται η μέση **ISF** των τελευταίων 24 ωρών και αυτή η τιμή χρησιμοποιείται για τον Οδηγό Bolus και τον υπολογισμό του **COB**. Η τιμή **ISF του προφίλ** δεν χρησιμοποιείται καθόλου (εκτός ως εφεδρική λύση όταν δεν υπάρχουν δεδομένα ιστορικού)
  * Η σελίδα τεκμηρίωσης του DynamicISF ξαναγράφτηκε. Διαβάστε τη σημαντική ενότητα [Τι πρέπει να λάβετε υπόψη όταν ενεργοποιείτε τη Δυναμική ISF](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [Ενεργοποίηση SMB πάντα και Ενεργοποίηση SMB μετά από υδατάνθρακες](#Open-APS-features-enable-smb-always) για χρήστες FreeStyle Libre 2 και Libre 3
  * Σημείωση: Απαιτεί την τελευταία έκδοση του xDrip+ ή του Juggluco.
* Νέες συνθήκες **Αυτοματισμού**
* Αυτοματοποιημένες εξαγωγές ρυθμίσεων

**Πώς να κάνετε την αναβάθμιση**

* Πριν από την αναβάθμιση:
  * **<span style="color:red">Αυτή η έκδοση απαιτεί Google Android 11.0 ή νεότερο</span>**. Ελέγξτε την έκδοση του τηλεφώνου σας πριν προσπαθήσετε να κάνετε την ενημέρωση.
  * Αν χρησιμοποιείτε τον «παλιό» οδηγό Combo με τη συσκευή ruffy, μεταβείτε στον [εγγενή οδηγό Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) πριν από την ενημέρωση
  * Κατά την αναβάθμιση θα χάσετε τα [πρόσθετα γραφήματα](#AapsScreens-section-g-additional-graphs) στην αρχική οθόνη: αν χρειάζεται, σημειώστε την τρέχουσα διαμόρφωσή σας, ώστε να τα δημιουργήσετε ξανά μετά την αναβάθμιση.
  * Τα [προβλήματα σύνδεσης Bluetooth που έχουν κάποιοι στο Android 15](../Getting-Started/Phones.md) **ΔΕΝ** λύνονται με αυτή την έκδοση (είναι πρόβλημα του Android, όχι του **AAPS**). Υπάρχει διόρθωση στην έκδοση 3.3.1.2.
  * Το κουμπί BYODA στην αρχική οθόνη δεν είναι πλέον διαθέσιμο λόγω περιορισμών του Android. Αυτό διορθώθηκε στην έκδοση 3.3.1.2.
* Οδηγίες ενημέρωσης: ακολουθήστε τον οδηγό [Ενημέρωση σε νέα έκδοση ή κλάδο](../Maintenance/UpdateToNewVersion.md).
  * Για το build αυτής της έκδοσης απαιτείται η [έκδοση του Android Studio με το όνομα "Ladybug"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ή νεότερη. Αν έχετε ήδη εγκατεστημένη μια παλαιότερη έκδοση του Android Studio, ίσως χρειαστεί να <span style="color:red">ρυθμίσετε την έκδοση JVM σε 21</span>. Δείτε [Αντιμετώπιση προβλημάτων του Android Studio > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Συμβουλή - αν δεν θέλετε να χάσετε το ιστορικό του **AAPS**, κάνετε ΠΑΝΤΑ ΕΝΗΜΕΡΩΣΗ και ΟΧΙ ΑΠΕΓΚΑΤΑΣΤΑΣΗ/ΕΓΚΑΤΑΣΤΑΣΗ. Για ασφάλεια, κρατήστε αντίγραφο ασφαλείας των τρεχουσών ρυθμίσεων του **AAPS** και του παλιού APK, ώστε να μπορείτε να γυρίσετε σε παλιά έκδοση αν κάτι πάει στραβά.
* Μετά την αναβάθμιση:
  * Ορίστε τη νέα [ρύθμιση «Φάκελος AAPS»](#preferences-maintenance-logdirectory) στην καρτέλα Συντήρηση.

**Αναλυτικές αλλαγές**

**CGM και αντλίες**

* [Ενεργοποίηση SMB πάντα και Ενεργοποίηση SMB μετά από υδατάνθρακες](#Open-APS-features-enable-smb-always) για χρήστες FreeStyle Libre 2 και Libre 3 @MilosKozak
* Βελτιώσεις στον [οδηγό Medtrum](../CompatiblePumps/MedtrumNano.md) @jbr77rr
  * Βελτιώσεις στην επικοινωνία, μαζί με νέα ρύθμιση για να παρακάμπτονται προβλήματα σε κάποια smartphone
  * Εμφάνιση του επιπέδου της δεξαμενής στην αρχή της ενεργοποίησης
  * Διόρθωση σφάλματος όπου η ενεργοποίηση επέστρεφε στην αρχή και ο χρήστης δεν μπορούσε να την ολοκληρώσει
  * Ενημέρωση για την κατάσταση συγχρονισμού και άλλες διευκρινίσεις
* Νέα υποστηριζόμενη αντλία: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* Νέα υποστηριζόμενα CGM: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer και [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Ο οδηγός Insight ξαναγράφτηκε σε kotlin @Philoul
* Αφαιρέθηκε ο παλιός οδηγός Combo που εξαρτιόταν από το ruffy

**Αλλαγές στο περιβάλλον χρήσης (UI)**

* Η [Απλή λειτουργία](#preferences-simple-mode) είναι ενεργή από προεπιλογή σε νέα εγκατάσταση @MilosKozak
* Νέες επιλογές για τον [Γρήγορο Οδηγό](#Preferences-quick-wizard) @radicalb
  * Ο Γρήγορος Οδηγός χρησιμοποιεί τώρα την ίδια λογική για τον υπολογισμό και την εμφάνιση του bolus με τον υπολογιστή. Τώρα μπορείτε να χρησιμοποιήσετε το πεδίο «Χρόνος υδατανθράκων» στον Γρήγορο Οδηγό για pre-bolus (bolus πριν από το φαγητό).
* Νέο [μενού κλίμακας γραφήματος](#aaps-screens-main-graph)· βελτιώσεις στο [μενού πρόσθετων γραφημάτων](#AapsScreens-activate-optional-information) @Philoul
* [Βελτίωση της διάταξης της Διαμόρφωσης](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * Οι ενότητες είναι τώρα κλειστές από προεπιλογή. Χρησιμοποιήστε το βέλος για να τις ανοίξετε.
* Η μεταβλητή ευαισθησία εμφανίζεται στο AAPSClient
* Βελτιώσεις στο περιβάλλον του Οδηγού Bolus @kenzo44
* Διόρθωση της εμφάνισης κειμένου στις καρτέλες αντλίας με το φωτεινό θέμα @jbr77rr

**Άλλες λειτουργίες**

* [Αυτοματοποιημένες εξαγωγές ρυθμίσεων](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* Νέα [συνθήκη Αυτοματισμού](#automations-automation-triggers) @vanelsberg
  * Ενεργοποίηση Pod (μόνο για αντλίες patch)
* Νέες [συνθήκες Αυτοματισμού](#automations-automation-triggers) @jbr77rr
  * Ηλικία καθετήρα, Ηλικία ινσουλίνης, Ηλικία μπαταρίας, Ηλικία αισθητήρα, Επίπεδο δεξαμενής, Επίπεδο μπαταρίας αντλίας
* Δυνατότητα καταχώρησης αρνητικών υδατανθράκων @MilosKozak
* Νέα παράμετρος [«Φάκελος AAPS»](#preferences-maintenance-settings) για να επιλέξετε φάκελο αποθήκευσης διαφορετικό από τον προεπιλεγμένο.
* Δυνατότητα [καταγραφής ινσουλίνης όταν η αντλία είναι σε αναστολή](#aaps-screens-buttons-insulin) @jbr77rr
* Ενημερώθηκε το [Βήμα 2](#objectives-objective2) @MilosKozak
  * Ελέγχει ότι ο κύριος κωδικός έχει οριστεί και είναι γνωστός
* Τυχαίοι υδατάνθρακες σε λειτουργία δοκιμής @MilosKozak
* Διορθώθηκε σφάλμα στον υπολογισμό της TDD @MilosKozak
* Εντολές SMS: δυνατότητα να [**μην** στέλνονται SMS για αλλαγή προφίλ](#sms-commands-too-many-messages) που έρχεται από το NS @MilosKozak

**Έξυπνα ρολόγια**

* βελτιώσεις στο ρολόι (wear) και στα watchface @Philoul @MilosKozak @olorinmaia
* Πλακίδια ρολογιού από ενέργειες Αυτοματισμού @Philoul
* Συνδυασμένα watchface από AAPS, AAPSClient και AAPSClient2 για παρακολούθηση περισσότερων ασθενών @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Τεχνικές αλλαγές**

* [αλλαγή της θέσης των αρχείων καταγραφής](#Accessing-logfiles-accessing-logfiles)
* νέα εσωτερική δομή ενοτήτων (modules) @MilosKozak
* το επίπεδο αποθήκευσης δεδομένων (persistence) διαχωρίστηκε από τον κύριο κώδικα @MilosKozak
* τα αρχεία build ξαναγράφτηκαν σε kts @MilosKozak
* οι αλγόριθμοι ξαναγράφτηκαν σε kotlin για καλύτερη απόδοση @MilosKozak
* πάρα πολλά νέα unit tests @MilosKozak και άλλοι
* περισσότερος κώδικας μετατράπηκε σε kotlin @MilosKozak
* νέα διαχείριση ρυθμίσεων, xml \-\> kotlin @MilosKozak
* νέα διαμόρφωση CI, το CI τρέχει σε δικούς μας διακομιστές @MilosKozak
* οι βιβλιοθήκες ενημερώθηκαν στην τελευταία έκδοση, toml @MilosKozak
* μετάβαση σε kotlin 2.0, java 21 @MilosKozak

---

(version3204)=

## [Έκδοση 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Ημερομηνία κυκλοφορίας: 27-02-2024

Αυτή η έκδοση είναι η τελευταία που υποστηρίζει Android 10. Αν δεν μπορείτε να αναβαθμίσετε σε Android 11, [ενημερώστε το AAPS στην 3.2.0.4](#update-aaps-3204).

**Αλλαγές**

- Υποστήριξη G7 μέσω xDrip
- Διορθώσεις στο Medtrum
- Διόρθωση του εικονιδίου Αυτοματισμού
- Διόρθωση για την ολοκλήρωση του βήματος 1

---

(version3200)=

**Η έκδοση 3.2.0.0 είναι αφιερωμένη στον @Philoul**

Ημερομηνία κυκλοφορίας: 23-10-2023

**Σημαντικές υποδείξεις**

- Απαιτείται NS 15
- Όταν χρησιμοποιείτε websockets στο πρόσθετο NS v3, οι θεραπείες που καταχωρούνται από το περιβάλλον του NS (κουμπί συν) και από άλλες εφαρμογές που χρησιμοποιούν το API v1 δεν στέλνονται στο AAPS. Αυτό θα διορθωθεί σε μελλοντική έκδοση του NS. Χρησιμοποιείτε πάντα τον ίδιο client (v1 ή v3) στο AAPS και στο AAPSClient, μέχρι το NS να περάσει πλήρως στο v3 εσωτερικά. Το ίδιο ισχύει και για το ίδιο το AAPS και το AAPSClient.
- Τα websockets στο πρόσθετο v3 λειτουργούν με παρόμοιο τρόπο όπως στο πρόσθετο v1. Χωρίς ενεργά websockets, το AAPS προγραμματίζει τακτικές λήψεις από το NS. Αυτό πρέπει να μειώνει την κατανάλωση ενέργειας, γιατί το NS δεν είναι συνεχώς συνδεδεμένο. Από την άλλη πλευρά, αυτό σημαίνει καθυστερήσεις στην ανταλλαγή δεδομένων. Διαβάστε [εδώ](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) τα σημαντικά σχόλια της ομάδας ανάπτυξης πριν το χρησιμοποιήσετε!
- Αν χρησιμοποιείτε το xdrip ως πηγή CGM, πρέπει να το επιλέξετε ξανά μετά την ενημέρωση, λόγω εσωτερικών αλλαγών
- Το Tidepool μπορεί να χρησιμοποιηθεί αντί για το NS για να περάσετε το πρώτο βήμα
- Αν στέλνετε δεδομένα στο xDrip+, πρέπει να ρυθμίσετε το πρόσθετο συγχρονισμού του xDrip. Για να λαμβάνετε τιμές γλυκόζης από το AAPS στο xDrip, πρέπει να επιλέξετε ως πηγή το “xDrip+ Sync Follower”
- Αν θέλετε να αλλάξετε στον οδηγό ComboV2, πρέπει να απεγκαταστήσετε το Ruffy και να κάνετε ξανά σύζευξη της αντλίας με το AAPS
- Για να χρησιμοποιήσετε το πρόσθετο DynISF, πρέπει να ξεκινήσετε το Βήμα 11 (όλα τα προηγούμενα πρέπει να έχουν ολοκληρωθεί για να μπορεί να ξεκινήσει το 11)

**Αλλαγές**

- Οδηγός αντλίας EOPatch2 / GlucomenDay @jungsomyeonggithub @MilosKozak
- Οδηγός αντλίας ComboV2 (δεν χρειάζεται το Ruffy) @dv1
- Οδηγός Medtrum Nano @jbr7rr
- Υποστήριξη του κορεατικού DanaI @MilosKozak
- Υποστήριξη του CGM Glunovo @christinadamianou
- Υποστήριξη του G7 @MilosKozak @rICTx-T1D @khskekec
- Πρόσθετο NSClient v3 @MilosKozak
- Υποστήριξη του Tidepool @MilosKozak
- Πρόσθετο εξομάλυνσης @MilosKozak, @justmara, Εκθετική εξομάλυνση @nichi (Tsunami), Μέση εξομάλυνση @jbr7rr
- Πρόσθετο DynamicISF @Chris Wilson, @tim2000s
- Υποστήριξη watchface Garmin και καρδιακού ρυθμού (HeartRate) @buessow
- Νέο λογότυπο @thiagomsoares
- Νέο watchface @Philoul
- διορθώθηκαν πάρα πολλά προβλήματα της έκδοσης 3.1
- δυνατότητα προσθήκης σημειώσεων σε περισσότερα σημεία @Sergey Zorchenko
- Διορθώσεις στο περιβάλλον χρήσης (UI) @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- νέες εντολές SMS LOOP LGS/CLOSED @pzadroga
- μεταφράσεις για το ρολόι (wear) @Andries-Smit
- η επικοινωνία με το xdrip μεταφέρθηκε σε ξεχωριστή ενότητα (module) @MilosKozak
- εσωτερικές αλλαγές: ενημερωμένες εκδόσεις βιβλιοθηκών, μετάβαση σε rx3, νέα δομή ενοτήτων (modules) @MilosKozak
- Διορθώσεις στον οδηγό Diaconn @miyeongkim
- περισσότερες επιλογές συντήρησης της βάσης δεδομένων @MilosKozak
- Το AAPSClient δείχνει αν το κύριο τηλέφωνο είναι συνδεδεμένο στο ρεύμα @MilosKozak
- Αλλαγή στον Οδηγό Bolus. Αν το CGM δεν είναι διαθέσιμο, το ποσοστό αγνοείται (δηλ. χρησιμοποιείται 100%)
- μετάβαση στο σύστημα build kts @MilosKozak
- βελτιωμένη ενσωμάτωση CI @MilosKozak @buessow
- καθαρισμός των tests @ryanhaining @MilosKozak
- νέες 110k+ γραμμές κώδικα, 240k γραμμές άλλαξαν, 6884 αρχεία άλλαξαν

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)= **Σημαντικά σχόλια για τη χρήση του API v3 αντί του v1 για το Nightscout με το AAPS**

Το v1 είναι το παλιό πρωτόκολλο για την ανταλλαγή δεδομένων ανάμεσα στον ιστότοπο του NS και τον διακομιστή του NS. Έχει πολλούς περιορισμούς
- το v1 στέλνει μόνο δεδομένα 2 ημερών
- το v1 στέλνει όλα τα δεδομένα των 2 ημερών σε κάθε επανασύνδεση
- η χρήση websockets είναι υποχρεωτική = μόνιμη σύνδεση, μεγαλύτερη κατανάλωση μπαταρίας
- όταν η σύνδεση με το NS διακόπτεται συχνά, η σύνδεση σταματά για 15 λεπτά για να αποφευχθεί μεγάλη χρήση δεδομένων

Το v3 είναι νέο πρωτόκολλο. Πιο ασφαλές και αποδοτικό
- με τη χρήση διακριτικών (tokens) μπορείτε να ορίσετε καλύτερα τα δικαιώματα πρόσβασης
- το πρωτόκολλο είναι πιο αποδοτικό και στις δύο πλευρές (AAPS και NS)
- Μπορεί να διαβάσει δεδομένα έως 3 μηνών από το NS
- μπορείτε να επιλέξετε αν θα χρησιμοποιείτε websockets σε κάθε συσκευή (με χρήση έχετε πιο γρήγορες ενημερώσεις, χωρίς χρήση έχετε μικρότερη κατανάλωση ενέργειας αλλά πιο αργές ενημερώσεις, δηλ. λεπτά)
- Το NSClient δεν σταματά όταν διακόπτεται η σύνδεση

ΠΕΡΙΟΡΙΣΜΟΙ
- Με το AAPS 3.2 πρέπει να χρησιμοποιείται το NS 15
- το v3 δεν βλέπει ενημερώσεις που έγιναν με το πρωτόκολλο v1 (πιθανότατα θα λυθεί σε κάποια μελλοντική έκδοση του NS)
- στην αντίθετη κατεύθυνση, λόγω της παλιάς αναποτελεσματικής μεθόδου παρακολούθησης αλλαγών, το v1 βλέπει τις αλλαγές που έγιναν από το v3
- θυμηθείτε ότι το NS χρησιμοποιεί ακόμη εσωτερικά το v1, οπότε δεν μπορείτε να καταχωρήσετε δεδομένα από το περιβάλλον ιστού του NS αν χρησιμοποιείτε το v3. Πρέπει να χρησιμοποιείτε το AAPSClient ή SMS αν θέλετε να καταχωρείτε δεδομένα από απόσταση

ΣΥΝΙΣΤΩΜΕΝΗ ΡΥΘΜΙΣΗ
- λόγω όλων των παραπάνω, πρέπει να επιλέξετε μόνο μία μέθοδο και να τη χρησιμοποιείτε σε όλες τις συσκευές (θυμηθείτε ότι όλες οι άλλες εφαρμογές αποστολής, τη στιγμή που γράφεται αυτό, χρησιμοποιούν το v1). Αν αποφασίσετε να περάσετε στο v3, επιλέξτε v3 στο AAPS και σε όλα τα AAPSClient
- το v3 προτιμάται λόγω αποδοτικότητας
- η χρήση ή όχι των websockets με το v3 εξαρτάται από την προτίμησή σας
- συνιστάται ΙΔΙΑΙΤΕΡΑ να αφήνετε το AAPS να συλλέγει όλα τα δεδομένα και μετά να τα ανεβάζει στο NS ως μοναδική εφαρμογή ανεβάσματος. Όλες οι άλλες συσκευές/εφαρμογές πρέπει μόνο να διαβάζουν από το NS. Έτσι αποφεύγετε συγκρούσεις και σφάλματα συγχρονισμού. Αυτό ισχύει και για τη μεταφορά δεδομένων γλυκόζης στο NS με το Dexcom Share connector κ.λπ.

---

(version3100)=

**Έκδοση 3.1.0**

Ημερομηνία κυκλοφορίας: 19-07-2022

[Σημειώσεις έκδοσης](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Έκδοση 3.0.0**

Ημερομηνία κυκλοφορίας: 31-01-2022

[Σημειώσεις έκδοσης](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Έκδοση 2.8.2.1

Ημερομηνία κυκλοφορίας: 05-10-2021

Αυτή η έκδοση είναι η τελευταία που υποστηρίζει Android 8. [Σημειώσεις έκδοσης](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Έκδοση 2.8.2**

Ημερομηνία κυκλοφορίας: 23-01-2021

[Σημειώσεις έκδοσης](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)= (important-hints-2-8-1-1)=

**Έκδοση 2.8.1.1**

Ημερομηνία κυκλοφορίας: 12-01-2021

[Σημειώσεις έκδοσης](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Έκδοση 2.8.0**

Ημερομηνία κυκλοφορίας: 01-01-2021

[Σημειώσεις έκδοσης](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Έκδοση 2.7.0**

Ημερομηνία κυκλοφορίας: 24-09-2020

[Σημειώσεις έκδοσης](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Έκδοση 2.6.1.4**

Ημερομηνία κυκλοφορίας: 04-05-2020

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Έκδοση 2.6.1.3**

Ημερομηνία κυκλοφορίας: 03-05-2020

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Έκδοση 2.6.1.2**

Ημερομηνία κυκλοφορίας: 19-04-2020

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Έκδοση 2.6.1.1**

Ημερομηνία κυκλοφορίας: 06-04-2020

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Έκδοση 2.6.1**

Ημερομηνία κυκλοφορίας: 21-03-2020

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Έκδοση 2.6.0**

Ημερομηνία κυκλοφορίας: 29-02-2020

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Έκδοση 2.5.1**

Ημερομηνία κυκλοφορίας: 31-10-2019

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Έκδοση 2.5.0**

Ημερομηνία κυκλοφορίας: 26-10-2019

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Έκδοση 2.3**

Ημερομηνία κυκλοφορίας: 25-04-2019

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Έκδοση 2.2.2**

Ημερομηνία κυκλοφορίας: 07-04-2019

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Έκδοση 2.2**

Ημερομηνία κυκλοφορίας: 29-03-2019

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Έκδοση 2.1**

Ημερομηνία κυκλοφορίας: 03-03-2019

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Έκδοση 2.0**

Ημερομηνία κυκλοφορίας: 03-11-2018

[Σημειώσεις έκδοσης](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Έκδοση 1.0**

```{admonition} First version of **AAPS**
:class: note

Η πρώτη δοκιμαστική έκδοση ξεκίνησε το 2015 και η πρώτη κυκλοφορία έγινε το 2016.

Η ακριβής χρονολογία αυτών των εκδόσεων δεν είναι διαθέσιμη αυτή τη στιγμή, αλλά επειδή η ερώτηση έχει γίνει αρκετές φορές, την καταγράφουμε εδώ.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
