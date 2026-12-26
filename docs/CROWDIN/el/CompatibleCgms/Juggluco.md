# Ρυθμίσεις Juggluco

Το Juggluco είναι μια εναλλακτική εφαρμογή αντί για BYODA, xDrip κ.λπ. Διαβάζει τα δεδομένα **BG** από τον αισθητήρα σας μέσω Bluetooth και τα στέλνει στο **AAPS**.

Το Juggluco μπορεί να χρησιμοποιηθεί με τους παρακάτω αισθητήρες:

- FreeStyle Libre: 2, 2+, 3 και 3+
- Dexcom: G7 και ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 και GS3
- Linx / Lumiflex / Aidex X

Το Dexcom G6, το αρχικό Dexcom ONE και οι αισθητήρες Medtronic δεν είναι στη λίστα συμβατών αισθητήρων του Juggluco.

Αν δεν το έχετε ήδη ρυθμίσει, κατεβάστε το [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Ακολουθήστε τις [οδηγίες](https://www.juggluco.nl/Jugglucohelp/introhelp.html) για να συνδέσετε τον αισθητήρα σας με το Juggluco.

Υπάρχουν 2 τρόποι να συνδέσετε το Juggluco με το **AAPS**

1. Juggluco > **AAPS** - ενεργοποιήστε το xDrip broadcast στο Juggluco. Παρά το όνομα αυτής της λειτουργίας, η ρύθμιση στέλνει τα δεδομένα **BG** στο **AAPS** και όχι στην εφαρμογή xDrip+
2. Juggluco > xDrip > **AAPS** - ενεργοποιήστε το 'patched libre' (μπορεί να χρησιμοποιηθεί και για άλλους αισθητήρες, όπως το G7). Το πλεονέκτημα αυτής της λειτουργίας με τους αισθητήρες Libre: οι μετρήσεις κάθε λεπτού γίνονται, με μέσο όρο και εξομάλυνση, μετρήσεις ανά πέντε λεπτά.

## Βασικές ρυθμίσεις για όλα τα συστήματα CGM

### Απενεργοποιήστε την αποστολή στο Nightscout

ΜΗΝ αφήνετε άλλη εφαρμογή να ανεβάζει δεδομένα **BG** (γλυκόζη αίματος και θεραπείες) στο Nightscout.

Απενεργοποιήστε στο Juggluco κάθε ενεργό ανέβασμα στο Nightscout, για να μην υπάρχουν διπλά δεδομένα.

![Απενεργοποίηση αποστολής στο Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco προς AAPS

Το Juggluco μπορεί να στέλνει τα δεδομένα **BG** απευθείας στο **AAPS**, ώστε τα **SMB** στο **AAPS** να επιτρέπονται πάντα, αν χρησιμοποιείτε [αξιόπιστο αισθητήρα](#GettingStarted-TrustedBGSource) και θέλετε κλειστό κύκλωμα.

Με αισθητήρα Libre 2/2+/3/3+, οι μετρήσεις κάθε λεπτού θα στέλνονται στο **AAPS**, αλλά το **AAPS** δεν θα κάνει υπολογισμούς κάθε λεπτό.

Ενεργοποιήστε το xDrip broadcast στο Juggluco (μην ενεργοποιήσετε το Patched Libre), επιβεβαιώστε και αποθηκεύστε τις πληροφορίες πακέτου του **AAPS**. Επιλέξτε την πηγή δεδομένων **BG** xDrip στη «Διαμόρφωση» του **AAPS**.

Εφαρμόστε επαρκή [εξομάλυνση](./SmoothingBloodGlucoseData.md) στο **AAPS**, στη «Διαμόρφωση» του **AAPS**.

![Juggluco προς AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco προς xDrip

Το Juggluco μπορεί να στέλνει τα δεδομένα **BG** στο **xDrip**, το οποίο μετά στέλνει αυτά τα δεδομένα στο **AAPS**.

Ενεργοποιήστε το Patched Libre στο Juggluco (μην ενεργοποιήσετε το xDrip broadcast), επιβεβαιώστε και αποθηκεύστε τις πληροφορίες πακέτου του dexdrip. Επιλέξτε την πηγή δεδομένων BG xDrip στο **AAPS**.

Αν χρειάζεται, εφαρμόστε επαρκή [εξομάλυνση](./SmoothingBloodGlucoseData.md) στο **AAPS**. Με αισθητήρα Libre 2/2+/3/3+, το xDrip υπολογίζει τον μέσο όρο των μετρήσεων κάθε λεπτού και εξομαλύνει τις τιμές σε μετρήσεις ανά 5 λεπτά, [δείτε εδώ](#libre2-value-smoothing-raw-values).

![Juggluco προς xDrip](../images/juggluco/Juggluco-xDrip+.png)
