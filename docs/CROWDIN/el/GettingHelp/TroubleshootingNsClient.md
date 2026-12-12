(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Αντιμετώπιση προβλημάτων του NSClient

Το NSClient χρειάζεται σταθερή επικοινωνία με το Nightscout. Μια ασταθής σύνδεση προκαλεί σφάλματα συγχρονισμού και μεγάλη χρήση δεδομένων.

Αν κανείς δεν σας παρακολουθεί στο Nightscout, μπορείτε να θέσετε σε παύση το NSClient για να εξοικονομήσετε μπαταρία. Μπορείτε επίσης να ρυθμίσετε το NSClient ώστε να συνδέεται μόνο σε Wi-Fi και/ή μόνο κατά τη φόρτιση.

* Πώς να εντοπίσετε μια ασταθή σύνδεση;

Ανοίξτε την οθόνη του NSClient (**Διαμόρφωση** > **Επικοινωνία** > **NSClientV3** > **Άνοιγμα πρόσθετου**) και παρακολουθήστε την **Κατάσταση** και το αρχείο καταγραφής. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Αν βλέπετε πολλές επανασυνδέσεις, τότε υπάρχει πρόβλημα.

* Επανεκκίνηση

Ως πρώτο βήμα, κάντε επανεκκίνηση του Nightscout και μετά του τηλεφώνου σας, για να δείτε αν το πρόβλημα παραμένει.

Αν το Nightscout σας φιλοξενείται στο Heroku, μπορείτε να κάνετε επανεκκίνηση του Nightscout ως εξής: συνδεθείτε στο Heroku, πατήστε στο όνομα της εφαρμογής nightscout σας, πατήστε στο μενού 'More' και μετά 'Restart all dynos'.

Για άλλους παρόχους φιλοξενίας, ακολουθήστε τις οδηγίες του παρόχου σας.

* Θέματα τηλεφώνου

Το Android μπορεί να βάλει το τηλέφωνό σας σε κατάσταση ύπνου. Ελέγξτε αν έχετε εξαίρεση για το AAPS στις ρυθμίσεις ενέργειας του τηλεφώνου σας, ώστε να μπορεί να τρέχει στο παρασκήνιο συνέχεια.

Ελέγξτε ξανά το NSClient σε ένα σημείο με ισχυρό σήμα δικτύου.

Δοκιμάστε ένα άλλο τηλέφωνο.

* Nightscout

Αν ο ιστότοπός σας φιλοξενείται στο Azure, πολλοί χρήστες βρήκαν ότι τα προβλήματα σύνδεσης βελτιώθηκαν μετά τη μεταφορά στο Heroku.

Μια λύση για τα προβλήματα σύνδεσης στο Azure: στα Application settings ορίστε το HTTP protocol σε 2.0 και τα Websockets σε ON

    {admonition} Ο απομακρυσμένος έλεγχος χρειάζεται websockets
    :class: important
    Τα websockets είναι **υποχρεωτικά** για τον απομακρυσμένο έλεγχο από το **AAPSClient**, και στα δύο τηλέφωνα. The main phone uses one only while **Allow client control** is on. Αν η σύνδεση websocket διακόπτεται συνέχεια, ο απομακρυσμένος έλεγχος δεν λειτουργεί. Ο συγχρονισμός των δεδομένων λειτουργεί ακόμα, αλλά πιο αργά. Ο διακομιστής (host) του Nightscout σας πρέπει να υποστηρίζει websockets.

* Δεν υπάρχει μέτρηση BG από το Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Εάν εξακολουθείτε να έχετε κάποιο σφάλμα...

Ελέγξτε το μέγεθος της βάσης δεδομένων σας στο MongoDB (ή μέσω του πρόσθετου database size στο nightscout). Αν χρησιμοποιείτε το δωρεάν πακέτο του MongoDB, τα 496MB σημαίνουν ότι η βάση είναι γεμάτη και πρέπει να καθαριστεί. [Ακολουθήστε αυτές τις οδηγίες του Nightscout για να ελέγξετε το μέγεθος της βάσης δεδομένων σας και να διαγράψετε δεδομένα](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Πριν διαγράψετε δεδομένα από τη βάση δεδομένων σας, και αν δεν το έχετε ήδη ρυθμίσει, σκεφτείτε να δωρίσετε τα δεδομένα σας από το AAPS στο έργο Open Humans (για έρευνα). Οι οδηγίες βρίσκονται στη [σελίδα ρύθμισης του OpenHumans](../SupportingAaps/OpenHumans.md).