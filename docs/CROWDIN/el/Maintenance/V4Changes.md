(v4-changes)=
# Τι άλλαξε στο AAPS v4

Αυτή η σελίδα συγκεντρώνει τις σημαντικές **αλλαγές στη συμπεριφορά** μεταξύ των εκδόσεων v3 και v4 του **AAPS** — πράγματα που λειτουργούν διαφορετικά, έχουν μετακινηθεί ή έχουν αφαιρεθεί — ώστε οι υπάρχοντες χρήστες να ξέρουν τι να περιμένουν όταν κάνουν την ενημέρωση. Δείτε επίσης τις [Σημειώσεις έκδοσης](ReleaseNotes.md) και τις [οδηγίες ενημέρωσης](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Το NSClient v1 αφαιρέθηκε

Το **AAPS** v3 είχε **δύο** πρόσθετα (plugins) συγχρονισμού με το Nightscout:

- **NSClient** — τον παλιό client (το παλιό Nightscout REST / socket.io API, που λέγεται επίσης *«v1»*), και
- **NSClientV3** — τον client για το νεότερο **API v3** του Nightscout.

Στο **AAPS** v4 το παλιό πρόσθετο **NSClient (v1)** έχει **αφαιρεθεί**. Για τον συγχρονισμό με το Nightscout υπάρχει πλέον μόνο το **NSClientV3**.

```{admonition} What you need to do
:class: important
Αν εσείς (ή ο ακόλουθός σας με το **AAPSClient**) συγχρονίζατε ακόμα με το παλιό πρόσθετο **NSClient (v1)**, αλλάξτε σε **NSClientV3** πριν ή μετά την ενημέρωση:

- Ανοίξτε **[Διαμόρφωση](../SettingUpAaps/ConfigBuilder.md) → Επικοινωνία → NSClientV3**.
- Εισάγετε τη **Διεύθυνση Nightscout** και ένα **διακριτικό πρόσβασης (access token)** (το NSClientV3 χρησιμοποιεί access token, *όχι* το παλιό API secret — δείτε [δημιουργία token](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Ο ιστότοπος Nightscout σας πρέπει να υποστηρίζει το **API v3** (Nightscout 15 ή νεότερο). Από το **AAPS** 4.0.2 πρέπει να είναι Nightscout **15.0.9** ή νεότερο, δείτε [Τα τρόφιμα μοιράζονται μέσω του Nightscout](#v4changes-food-sync).
- Τα websockets είναι **υποχρεωτικά** για τον απομακρυσμένο έλεγχο από το **AAPSClient**, και στα δύο τηλέφωνα. From **AAPS** 4.0.2 there is no setting for them, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Data that **NSClient (v1)** wrote to Nightscout is not taken by **Full sync**, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
```

Αυτό αλλάζει μόνο τον τρόπο που η εφαρμογή επικοινωνεί με το Nightscout. Τα δεδομένα σας στο Nightscout δεν αλλάζουν.

---

## Η κάτω γραμμή πλοήγησης: Θεραπείες, Σενάρια και Διαχείριση

Στο **AAPS** v3 μετακινούσασταν στην εφαρμογή με μια σειρά από **καρτέλες** (Επισκόπηση, Ενέργειες, Θεραπείες, …), και αρκετές λειτουργίες ήταν **πρόσθετα** που ενεργοποιούσατε στο Config Builder (**Ενέργειες**, **Αυτοματισμός**, **Τρόφιμα**, …).

Στο **AAPS** v4 οι καρτέλες δεν υπάρχουν πια, ούτε το κουτάκι με το μάτι στο Config Builder που έδειχνε ένα πρόσθετο ως καρτέλα. Η κύρια οθόνη είναι η **Επισκόπηση**, και μια **κάτω γραμμή πλοήγησης** σας δίνει τρία φύλλα (sheets). **Οι Ενέργειες, ο Αυτοματισμός και τα Τρόφιμα δεν είναι πια πρόσθετα** — δεν χρειάζεται να ενεργοποιήσετε τίποτα στη [Διαμόρφωση](../SettingUpAaps/ConfigBuilder.md) (το Config Builder με νέο όνομα). Οι λειτουργίες τους βρίσκονται τώρα σε αυτά τα φύλλα.

(v4changes-treatments)=
### Θεραπείες — καταχώριση και χορήγηση

Στο φύλλο **Θεραπείες** καταγράφετε ή χορηγείτε μια θεραπεία: **Οδηγός Bolus**, **Ινσουλίνη** (χειροκίνητο bolus), **Υδατάνθρακες**, **Θεραπεία** (ινσουλίνη + υδατάνθρακες μαζί), **Βαθμονόμηση**, **CGM** (ανοίγει την εφαρμογή CGM σας, αν έχει ρυθμιστεί) και οι **[Γρήγοροι Οδηγοί](../DailyLifeWithAaps/QuickWizards.md)** σας.

![Το φύλλο Θεραπείες στο κάτω μέρος της οθόνης](../images/v4/BehavioralChanges/treatments_sheet.png)

Σε ένα **ρολόι Wear OS** οι ίδιες θεραπείες καταχωρίζονται από το **μενού AAPS** του ρολογιού (Οδηγός Bolus / Υπολογιστής, eCarbs, Θεραπεία, …):

![Οι ενέργειες θεραπείας στο μενού AAPS του ρολογιού](../images/v4/BehavioralChanges/treatments_watch.png)

### Σενάρια

Οι έτοιμες ρυθμίσεις σας για διάφορες καταστάσεις — δείτε [Σενάρια](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Διαχείριση — διαχείριση και ενεργοποίηση

Στο φύλλο **Διαχείριση** διαχειρίζεστε και ενεργοποιείτε όλα τα υπόλοιπα: **[Προφίλ](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Ρυθμίσεις ινσουλίνης** (οι διαμορφώσεις ινσουλίνης σας), **[Προσωρινός στόχος](../DailyLifeWithAaps/TempTargets.md)**, έτοιμες ρυθμίσεις **[Γρήγορου Οδηγού](../DailyLifeWithAaps/QuickWizards.md)**, **[Σενάρια](../DailyLifeWithAaps/Scenes.md)**, **Αυτοματισμός**, **Τρόφιμα**, **Εναλλαγή σημείων**, **Αντλία**, **[Εξουσιοδοτημένοι πελάτες](../RemoteFeatures/ClientMasterControl.md)** — καθώς και οι ενέργειες της αντλίας που ήταν παλιά στην καρτέλα *Ενέργειες* (**Εκτεταμένο Bolus**, **ακύρωση προσωρινού βασικού ρυθμού**, **Πλήρωση/Γέμισμα**, **Τοποθέτηση αισθητήρα**, **Αλλαγή Μπαταρίας Αντλίας**).

![Το φύλλο Διαχείριση στο κάτω μέρος της οθόνης](../images/v4/BehavioralChanges/manage_sheet.png)

Όλοι οι υπάρχοντες κανόνες αυτοματισμού και οι καταχωρίσεις τροφίμων σας διατηρούνται. Άλλαξε μόνο ο τρόπος που φτάνετε σε αυτές τις λειτουργίες.

(screens-action-tab)=
#### Πού πήγε η καρτέλα Ενέργειες;

Το **AAPS** 3.x είχε μια καρτέλα «Ενέργειες». Στο **AAPS** 4 οι λειτουργίες της βρίσκονται σε άλλα σημεία:

* **Αλλαγή Προφίλ** και **Ποσοστό προφίλ**: πατήστε το [όνομα του προφίλ](#aaps-screens-profile--target) στην κύρια οθόνη, ή **Διαχείριση → Προφίλ**. Δείτε [Αλλαγή του ποσοστού προφίλ](#ProfileSwitch-change-percentage).
* **Προσωρινός στόχος**: πατήστε τον [στόχο](#aaps-screens-profile--target) στην κύρια οθόνη, ή **Διαχείριση → Προσωρινός στόχος**.
* **Πλήρωση/Γέμισμα**, **Τοποθέτηση αισθητήρα**, **Έλεγχος BG** και οι άλλες καταχωρίσεις careportal: στον ανοιγμένο [πίνακα κατάστασης](#aaps-screens-careportal), στη **Διαχείριση**, ή ως κουμπιά [QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md).
* **Εξερεύνηση ιστορικού**, **Στατιστικά** (TDD): στο **μενού** (☰).

```{admonition} Profile switch and profile percentage
:class: note
Στο **AAPS** v3, ένα παρατεταμένο πάτημα στο όνομα του προφίλ άνοιγε το παράθυρο αλλαγής προφίλ (ποσοστό, διάρκεια, προσωρινός στόχος Άσκησης). Στο **AAPS** v4, **πατήστε** το όνομα του προφίλ (ή **Διαχείριση → Προφίλ**) και μετά πατήστε το στρογγυλό κουμπί **▶** κάτω δεξιά για να ανοίξουν οι ίδιες ρυθμίσεις. Δείτε [Αλλαγή του ποσοστού προφίλ](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## Η Προστασία ρυθμίσεων κλειδώνει τώρα και τις οθόνες διαχείρισης

Στο **AAPS** v3, η [Προστασία ρυθμίσεων](#Preferences-settings-protection) ζητούσε τον κωδικό σας μόνο όταν ανοίγατε τις ρυθμίσεις. Μπορούσατε ακόμα να προσθέσετε ή να επεξεργαστείτε προφίλ στην καρτέλα **Τοπικό προφίλ** χωρίς αυτόν.

Στο **AAPS** v4, η Προστασία ρυθμίσεων καλύπτει και την επεξεργασία στις οθόνες διαχείρισης: **Προφίλ**, **Ρυθμίσεις ινσουλίνης**, **Προσωρινός στόχος** και **Γρήγορος Οδηγός**. Αν οι ρυθμίσεις σας είναι κλειδωμένες, αυτές οι οθόνες ανοίγουν σε λειτουργία **μόνο ανάγνωσης**:

- Μπορείτε να δείτε τις καταχωρίσεις και να πατήσετε **▶ Ενεργοποίηση** ή να τις χρησιμοποιήσετε.
- Τα κουμπιά **Προσθήκη / Επεξεργασία / Κλώνος / Διαγραφή** είναι **κρυμμένα**. Μόνο το **✏️ μολύβι** στην πάνω γραμμή δείχνει ότι μπορείτε να ξεκλειδώσετε την επεξεργασία.

![Η οθόνη Προφίλ σε λειτουργία μόνο ανάγνωσης — μόνο Ενεργοποίηση στο κάτω μέρος, μολύβι στην πάνω γραμμή](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
Για να προσθέσετε, να επεξεργαστείτε, να κλωνοποιήσετε ή να διαγράψετε μια καταχώριση, πατήστε το **✏️ μολύβι** στην πάνω γραμμή και εισάγετε τον κωδικό των ρυθμίσεων (ή χρησιμοποιήστε βιομετρικά στοιχεία). Τα κουμπιά εμφανίζονται.

Αν δεν χρειάζεται να προστατεύσετε τις ρυθμίσεις σας, μπορείτε να απενεργοποιήσετε την Προστασία ρυθμίσεων στο **Ρυθμίσεις → Προστασία**.
```

---

(v4changes-active-insulin)=
## Η ινσουλίνη που χρησιμοποιείται δεν μπορεί να αλλάξει

Στο **AAPS** v3, μπορούσατε να αλλάξετε τη DIA της ινσουλίνης που χρησιμοποιούσατε οποιαδήποτε στιγμή.

Στο **AAPS** v4, η ινσουλίνη με την ένδειξη **ΕΝΕΡΓΟ** στο **Διαχείριση → Ρυθμίσεις ινσουλίνης** είναι γκριζαρισμένη: δεν μπορείτε να την επεξεργαστείτε ή να τη διαγράψετε.

Όταν κάνετε την αναβάθμιση, το **AAPS** κρατά την ινσουλίνη και τη DIA που είχαν ήδη αποθηκεύσει οι αλλαγές προφίλ σας στη v3. Αν βρει παλαιότερα αρχεία όπου η ινσουλίνη είναι γνωστή αλλά η DIA όχι, χρησιμοποιεί μια προεπιλεγμένη DIA για αυτά και δείχνει ένα μήνυμα μία φορά, για παράδειγμα *Τα παλαιότερα αρχεία δεν είχαν διάρκεια δράσης ινσουλίνης, επομένως χρησιμοποιήθηκαν 9,0 ώρες για το Lyumjev. Ελέγξτε τις ρυθμίσεις ινσουλίνης σας — τα αρχεία που έχουν ήδη μετεγκατασταθεί δεν ενημερώνονται αργότερα.* Ελέγξτε τις ρυθμίσεις ινσουλίνης σας όταν το δείτε.

When you [import settings](#ExportImportSettings-import-from-aaps-3) exported from **AAPS** 3.x, the insulin of that backup is not imported. After the import, check the insulin marked **ACTIVE** in **Manage → Insulin settings**.

```{admonition} What you need to do
:class: important
Για να αλλάξετε τη DIA ή την κορύφωση (peak), προσθέστε μια νέα ινσουλίνη με το **+**, προσαρμόστε την, αποθηκεύστε την και πατήστε **▶ Ενεργοποίηση**. Δείτε [Αλλαγή της ινσουλίνης που χρησιμοποιείται](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## Ο απομακρυσμένος έλεγχος με το AAPSClient χρειάζεται σύζευξη

Στο **AAPS** v3, το **AAPSClient** έλεγχε το **AAPS** γράφοντας θεραπείες careportal στο Nightscout, και δεν μπορούσε να χορηγήσει bolus.

Στο **AAPS** v4, ο πελάτης (client) και το κύριο τηλέφωνο κάνουν **σύζευξη** μία φορά, και κάθε εντολή είναι υπογεγραμμένη. Το κύριο τηλέφωνο ελέγχει και επιβεβαιώνει κάθε εντολή, και ένας πελάτης μπορεί τώρα να χορηγήσει και bolus.

- Κάθε πελάτης έχει έναν **[ρόλο](#client-master-control-roles)** που περιορίζει τι μπορεί να κάνει.
- Treatments and changes typed directly into Nightscout (the website, other apps) are no longer applied, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Κάθε πελάτης παίρνει ένα **[δικό του διακριτικό Nightscout](#client-master-control-own-token)**, μόνο με τα δικαιώματα που χρειάζεται.

```{admonition} What you need to do
:class: important
On the main phone, turn on **Allow client control** (it is off by default). Pair each **AAPSClient** with the main phone: see [Master ↔ Client control](#client-master-control). Με ένα admin token στο κύριο τηλέφωνο, το κύριο τηλέφωνο δείχνει έναν κωδικό QR που ρυθμίζει τον πελάτη και κάνει τη σύζευξη με μία σάρωση. Αν καταχωρίζατε θεραπείες στον ιστότοπο Nightscout, καταχωρίστε τις τώρα σε έναν πελάτη με σύζευξη.
```

---

(v4changes-nightscout-upload-only)=
## The main phone only uploads to Nightscout

{bdg-info}`AAPS 4.0.2+`

Up to **AAPS** 4.0.1 you could choose in the NSClient settings what **AAPS** uploads to Nightscout and what it takes from it. While client control was on, the main phone was in *hardened mode* and took no changes from Nightscout.

From **AAPS** 4.0.2 this is the only way the main phone works:

- The main phone **uploads** all its data to Nightscout, BG included. The settings "**Upload data to NS**", "**Upload BG data to NS**" (in the BG source), all "**Receive ... from NS**" settings and "**Use websockets**" are removed.
- It takes from Nightscout only BG (when **NSClient BG** is its BG source), the food list, and the data of a **Full sync**. Treatments, temp targets, profile changes, running mode changes and deletes made on the Nightscout website or in other apps are not applied.
- **Allow client control** is **off** by default, also in Simple Mode. It is in **Manage → Authorized clients** and in the NSClient settings under **Remote control**. A main phone that already has paired clients keeps it on.
- The main phone keeps a websocket open only while **Allow client control** is on or Nightscout is its BG source. Otherwise it checks Nightscout every 5 minutes, and Nightscout alarms and announcements are not shown.
- **Full sync** takes only the data that an **AAPS** master wrote to Nightscout. Data from other apps, and data written through the old Nightscout API v1 (for example by **NSClient (v1)** or the Nightscout profile editor), is not taken. To take everything once, put an empty file named `full_sync_all` in `AAPS/extra` before you start **Full sync**. See [What the master takes from Nightscout](#client-master-control-hardened-mode).
- **AAPSClient** takes everything from Nightscout, as before.

After the update, **AAPS** and **AAPSClient** show a notification once that explains the change. A new install does not show it.

```{admonition} What you need to do
:class: important
If you used to enter treatments, temp targets or profile changes on the Nightscout website or in other apps, use a paired **AAPSClient** instead: turn on **Allow client control** on the main phone and pair the client, see [Master ↔ Client control](#client-master-control).
```

---

(v4changes-food-sync)=
## Τα τρόφιμα μοιράζονται μέσω του Nightscout

{bdg-info}`AAPS 4.0.2+`

Μέχρι το **AAPS** 4.0.1, η λίστα τροφίμων ερχόταν από το Nightscout μόνο με **Πλήρη συγχρονισμό**, και μια αλλαγή τροφίμου που γινόταν στο **AAPS** δεν πήγαινε στο Nightscout.

Από το **AAPS** 4.0.2:

- Ένα τρόφιμο που προστίθεται ή αλλάζει στο Nightscout έρχεται στο **AAPS** χωρίς **Πλήρη συγχρονισμό**.
- Το κύριο τηλέφωνο ανεβάζει τις δικές του αλλαγές τροφίμων στο Nightscout. Είναι το μόνο τηλέφωνο που γράφει τρόφιμα στο Nightscout.
- Ένα συζευγμένο **AAPSClient** με τον ρόλο **Φροντιστής** ή υψηλότερο αλλάζει τα τρόφιμα μέσω του κύριου τηλεφώνου, όπως αλλάζει και τις άλλες εγγραφές. Όταν ο πελάτης δεν έχει σύζευξη, δεν μπορεί να φτάσει το κύριο τηλέφωνο ή έχει χαμηλότερο ρόλο, η λίστα τροφίμων του είναι μόνο για ανάγνωση.
- Ένα τρόφιμο που διαγράφεται στο Nightscout (και όχι στο **AAPS**) μπορεί να μείνει στο κύριο τηλέφωνο. Να αφαιρείτε τα τρόφιμα στο **AAPS**.
- Το **AAPS** χρειάζεται Nightscout **15.0.9** ή νεότερο. Με παλαιότερο Nightscout, μια αλλαγή από το **AAPS** μπορεί να αποτύχει για ένα τρόφιμο που δημιουργήθηκε στον επεξεργαστή τροφίμων του Nightscout, και ο επεξεργαστής τροφίμων δείχνει ακόμα τρόφιμα που αφαίρεσε το **AAPS**. Το **AAPS** εμφανίζει τότε την ειδοποίηση *«Το Nightscout … δεν υποστηρίζεται»*. Ο συγχρονισμός συνεχίζεται.

```{admonition} What you need to do
:class: important
Ενημερώστε τον ιστότοπο Nightscout σας στην έκδοση 15.0.9 ή νεότερη πριν ενημερώσετε το **AAPS**, δείτε [ενημέρωση του ιστότοπού σας](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Διπλά δεδομένα BG αλλάζουν τώρα το κύκλωμα σε Αναστολή Χαμηλής Γλυκόζης

Όταν το **AAPS** λαμβάνει την ίδια τιμή BG δύο φορές (ένα κόκκινο σήμα προειδοποίησης στη συντόμευση της πηγής BG στην κάτω γραμμή), δεν μπορεί να υπολογίσει σωστά την τάση σας, και έτσι σταματά να δίνει ινσουλίνη διόρθωσης.

Στο **AAPS** v3 αυτό γινόταν αθόρυβα στο παρασκήνιο: το κύκλωμα εμφανιζόταν ακόμα ως **Κλειστό Κύκλωμα**, αν και δεν μπορούσε πια να κάνει διορθώσεις.

Στο **AAPS** v4 η αλλαγή φαίνεται. Ένα κλειστό κύκλωμα αλλάζει σε λειτουργία **Αναστολή Χαμηλής Γλυκόζης**, και το παράθυρο του κυκλώματος σας λέει τον λόγο: *«Λειτουργία LGS λόγω διπλών τιμών στην πηγή γλυκόζης»*. Το **AAPS** μπορεί ακόμα να μειώσει ή να σταματήσει τον βασικό ρυθμό σας για να σας προστατέψει από υπογλυκαιμίες.

```{admonition} What you need to do
:class: important
Βρείτε και αφαιρέστε τις διπλές τιμές — δείτε [Σήμα προειδοποίησης BG](#aaps-screens-bg-warning-sign).

Όταν αφαιρεθούν, το **AAPS** μένει σε **Αναστολή Χαμηλής Γλυκόζης**. Δεν επιστρέφει μόνο του σε **Κλειστό Κύκλωμα**: πατήστε παρατεταμένα το εικονίδιο του κυκλώματος και επιλέξτε ξανά **Κλειστό Κύκλωμα**.
```

---

(v4changes-tidepool)=
## Tidepool: τα δεδομένα εμφανίζονται τώρα με το όνομα συσκευής AAPS

Στο **AAPS** v3, τα δεδομένα που ανέβαιναν στο [Tidepool](../SettingUpAaps/Tidepool.md) εμφανίζονταν στο Tidepool με άλλο όνομα συσκευής.

Στο **AAPS** v4, τα δεδομένα εμφανίζονται με το όνομα συσκευής **AAPS**. Μετά την ενημέρωση, το **AAPS** ξεκινά ένα νέο σύνολο δεδομένων στο Tidepool. Τα παλαιότερα δεδομένα σας μένουν στο Tidepool με το παλιό όνομα συσκευής.

```{admonition} What you need to do
:class: important
Συνήθως τίποτα: τα νέα δεδομένα απλώς εμφανίζονται με το όνομα **AAPS**.

**Μην** εκτελέσετε «**Πλήρης συγχρονισμός**» όσο τα παλιά δεδομένα είναι ακόμα στο Tidepool: τότε τα ίδια δεδομένα θα υπήρχαν δύο φορές. Αν θέλετε όλα τα δεδομένα σας με το νέο όνομα, πατήστε πρώτα το κουμπί «**Διαγραφή όλων των δεδομένων**» στην [οθόνη Tidepool](#tidepool-menu) (διαγράφει επίσης τα παλιά δεδομένα που ανέβασε το **AAPS**) και μετά εκτελέστε «**Πλήρης συγχρονισμός**». Μόνο τα δεδομένα που είναι ακόμα αποθηκευμένα στο **AAPS** στο τηλέφωνό σας μπορούν να ανέβουν ξανά.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
