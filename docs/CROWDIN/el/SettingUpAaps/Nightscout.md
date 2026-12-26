# Nightscout

(Nightscout-security-considerations)=

## Ζητήματα ασφάλειας

Το Nightscout είναι ο διακομιστής αναφορών και παρακολούθησης του **AAPS**: το **AAPS** στέλνει εκεί τα δεδομένα σας και εσείς ή οι φροντιστές σας τα βλέπετε στον ιστότοπο Nightscout ή σε εφαρμογές παρακολούθησης. Περιέχει τα ιατρικά σας δεδομένα, τα προφίλ και τις θεραπείες σας. Γι' αυτό αξίζει να σκεφτείτε πώς θα προστατέψετε τον ιστότοπο Nightscout σας.

Στο **AAPS** 4 ο απομακρυσμένος έλεγχος δεν γίνεται μέσω του ιστότοπου Nightscout. Οι θεραπείες ή οι στόχοι που πληκτρολογούνται απευθείας στο Nightscout **δεν εφαρμόζονται** από το **AAPS** (δείτε [Τι παίρνει η κύρια συσκευή από το Nightscout](#client-master-control-hardened-mode)). Οι απομακρυσμένες εντολές έρχονται αντί γι' αυτό από ένα συζευγμένο **AAPSClient** — δείτε [Έλεγχος κύριας συσκευής ↔ πελάτη](#client-master-control).

Να είστε πολύ προσεκτικοί αν χρησιμοποιείτε το Nightscout ως πηγή δεδομένων γλυκόζης (BG) για το AAPS.

### Ρυθμίσεις Nightscout

Μπορείτε να απαγορεύσετε τη δημόσια πρόσβαση στον ιστότοπο Nightscout σας με τους [ρόλους πιστοποίησης](https://nightscout.github.io/nightscout/security): μοιράζεστε τη διεύθυνση URL σας μόνο με ένα διακριτικό (token) `readable`, ποτέ με ένα διακριτικό `admin`.

Το `API_SECRET` του Nightscout είναι ο κύριος κωδικός του ιστότοπού σας: μην το μοιράζεστε δημόσια.

(Nightscout-aaps-settings)=

### Ρυθμίσεις του AAPS

Από το **AAPS** 4.0.2 δεν υπάρχουν ρυθμίσεις για το τι στέλνει το **AAPS** στο Nightscout ή τι παίρνει από αυτό:

* Το **AAPS** ανεβάζει όλα τα δεδομένα του στο Nightscout, μαζί και το BG. Αν το Nightscout είναι η πηγή BG σας, το BG δεν ανεβαίνει ξανά.
* Το **AAPS** παίρνει από το Nightscout μόνο το BG (όταν το Nightscout είναι η πηγή BG σας), τη λίστα τροφίμων και τα δεδομένα ενός **Πλήρους συγχρονισμού** (μόνο όσα έγραψε μια κύρια συσκευή **AAPS**). Οι αλλαγές προφίλ, οι θεραπείες και οι προσωρινοί στόχοι που καταχωρίζονται στο Nightscout δεν χρησιμοποιούνται.

Δείτε [Τι παίρνει η κύρια συσκευή από το Nightscout](#client-master-control-hardened-mode) για τις λεπτομέρειες.

### Περαιτέρω ρυθμίσεις ασφαλείας

Κρατάτε το τηλέφωνό σας ενημερωμένο, όπως περιγράφεται στην ενότητα [Πρώτα η ασφάλεια](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Χειροκίνητη ρύθμιση του Nightscout

Υποθέτουμε ότι έχετε ήδη έναν ιστότοπο Nightscout. Αν όχι, επισκεφθείτε τη σελίδα [Nightscout](http://nightscout.github.io/nightscout/new_user/) για πλήρεις οδηγίες εγκατάστασης. Οι παρακάτω οδηγίες είναι ρυθμίσεις που θα χρειαστεί επίσης να προσθέσετε στον ιστότοπο Nightscout σας. Ο ιστότοπος Nightscout σας πρέπει να έχει τουλάχιστον την έκδοση 15.0.9 (για το **AAPS** 4.0.2 και νεότερο). Γι' αυτό ελέγξτε ότι χρησιμοποιείτε την [τελευταία έκδοση](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), αλλιώς θα δείτε μήνυμα σφάλματος στην εφαρμογή AAPS.

* [Επεξεργαστείτε τις μεταβλητές σας](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Προσθέστε ή επεξεργαστείτε τις μεταβλητές ως εξής:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Μπορείτε να ορίσετε διάφορους συναγερμούς για την [παρακολούθηση της αντλίας](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring). Συνιστάται ιδιαίτερα ο συναγερμός για το ποσοστό (%) της μπαταρίας: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Αποθηκεύστε τις αλλαγές. Ο ιστότοπος Nightscout σας θα πρέπει τώρα να μπορεί να εμφανίσει τις ενδείξεις (pills). Μπορείτε να τις εμφανίζετε πάντα, αν τις προσθέσετε στο `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Ενδείξεις (pills) του Nightscout](../images/nightscout1.png)

## Το Nightscout ως πληρωμένη υπηρεσία SaaS (Software as a Service)

Ορίστε τις μεταβλητές στη διαδικτυακή σελίδα του παρόχου. Αν χρειάζεται, επικοινωνήστε με την υποστήριξη του παρόχου.