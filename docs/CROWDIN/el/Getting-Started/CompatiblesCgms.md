# Συμβατά CGM

Αυτή η ενότητα δίνει μια σύντομη επισκόπηση όλων των **CGM/FGM** που είναι συμβατά με το **AAPS**.

*Συμβουλή*: Αν μπορείτε να δείτε τα δεδομένα γλυκόζης σας στην εφαρμογή xDrip, μπορείτε να επιλέξετε το xDrip ως πηγή **BG** στο **AAPS**.

<!-- List of hidden pages to avoid overcrowding the table of contents -->

```{toctree}
:hidden:

../CompatibleCgms/GeneralCGMRecommendation.md
../CompatibleCgms/SmoothingBloodGlucoseData.md
../CompatibleCgms/xDrip.md
../CompatibleCgms/CgmNightscoutUpload.md
../CompatibleCgms/DexcomG6.md
../CompatibleCgms/DexcomG7.md
../CompatibleCgms/Juggluco.md
../CompatibleCgms/Libre1.md
../CompatibleCgms/Libre2.md
../CompatibleCgms/Libre2MinimalL00per.md
../CompatibleCgms/Libre3.md
../CompatibleCgms/Eversense.md
../CompatibleCgms/MM640g.md
../CompatibleCgms/PocTech.md
../CompatibleCgms/OttaiM8.md
../CompatibleCgms/SyaiTagX1.md
../CompatibleCgms/Instara.md
../CompatibleCgms/Caresens.md
```

* [Γενικές συστάσεις](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Εξομάλυνση δεδομένων](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [Ρυθμίσεις xDrip](../CompatibleCgms/xDrip.md)
* [Nightscout ως πηγή BG](../CompatibleCgms/CgmNightscoutUpload.md): Μπορείτε να χρησιμοποιήσετε το Nightscout ως πηγή BG για χορήγηση ινσουλίνης σε κλειστό κύκλωμα, αλλά **αυτή η μέθοδος δεν συνιστάται**, επειδή εξαρτάται από σταθερή σύνδεση δεδομένων κινητής ή Wi-Fi. Αυτό σημαίνει ότι το **AAPS** θα λαμβάνει τα δεδομένα του **CGM** μόνο όταν έχετε σύνδεση στο διαδίκτυο με τον ιστότοπο Nightscout σας. Για πιο αξιόπιστη ρύθμιση, είναι πολύ καλύτερο να χρησιμοποιείτε ένα CGM με τοπική μετάδοση (local broadcast) από τον δέκτη προς το **AAPS** (όπως στη λίστα παρακάτω).

| CGM                                                                                                              | Διαθέσιμες [πηγές BG](#Config-Builder-bg-source)                                                                                               |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                                       | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) ή [Ανάγνωση ειδοποιήσεων](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                                     | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) ή [Ανάγνωση ειδοποιήσεων](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                                    | [xDrip](../CompatibleCgms/xDrip.md) ή [Ανάγνωση ειδοποιήσεων](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                                       | BYODA, [xDrip](../CompatibleCgms/xDrip.md) ή [Ανάγνωση ειδοποιήσεων](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                                      | [xDrip](../CompatibleCgms/xDrip.md) ή [Ανάγνωση ειδοποιήσεων](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                                        | [Juggluco](../CompatibleCgms/Juggluco.md) (με ή χωρίς xDrip)                                                                                   |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                                        | [xDrip](../CompatibleCgms/xDrip.md) (μόνο ΕΕ) ή [Juggluco](../CompatibleCgms/Juggluco.md) (με ή χωρίς xDrip)                                   |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                                           | [xDrip](../CompatibleCgms/xDrip.md) (το Diabox στέλνει τις τιμές του μέσω της πηγής xDrip), Glimp ή Tomato (MiaoMiao). Χρειάζεται πομπό        |
| [Eversense](../CompatibleCgms/Eversense.md)                                                                      | [xDrip](../CompatibleCgms/xDrip.md), τροποποιημένη εφαρμογή ESEL/Eversense ή Ανάγνωση ειδοποιήσεων                                             |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                                            | [xDrip](../CompatibleCgms/xDrip.md) ή MM640g + εφαρμογή 600SeriesAndroidUploader                                                               |
| [PocTech](../CompatibleCgms/PocTech.md)                                                                          | Εφαρμογή PocTech                                                                                                                               |
| Glunovo                                                                                                          | Εφαρμογή Glunovo                                                                                                                               |
| Intelligo                                                                                                        | Εφαρμογή Intelligo                                                                                                                             |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                                    | Syai/Ottai (με την εφαρμογή Ottai ή Syai Tag)                                                                                                  |
| Sibionics CGM                                                                                                    | [Juggluco](../CompatibleCgms/Juggluco.md) ή SI App (με την τροποποιημένη SI App ή την εφαρμογή Sibionics)                                      |
| Sinocare                                                                                                         | Sino App (με την τροποποιημένη Sino App)                                                                                                       |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                               | Εφαρμογή MicroTech CGM                                                                                                                         |
| [Instara](../CompatibleCgms/Instara.md)                                                                          | Instara (με την εφαρμογή Instara)                                                                                                              |
| [Caresens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                                      | Εφαρμογή xDrip Companion ή [Juggluco](../CompatibleCgms/Juggluco.md)                                                                           |
| Κάθε CGM του οποίου η επίσημη εφαρμογή δείχνει την τιμή γλυκόζης σε ειδοποίηση (Dexcom, Medtronic, Eversense, …) | Ανάγνωση ειδοποιήσεων                                                                                                                          |

(GettingStarted-TrustedBGSource)=

## Αξιόπιστες πηγές δεδομένων BG

Τα **CGM** που έχουν έγκριση από τις ρυθμιστικές αρχές για εμπορικά υβριδικά συστήματα κλειστού κυκλώματος θεωρούνται αξιόπιστες πηγές δεδομένων **BG**.

Για να τα αναγνωρίζει σωστά το **AAPS**, η εφαρμογή που στέλνει τις τιμές **BG** πρέπει να μπορεί να δίνει πληροφορίες για τον αισθητήρα.

Οι αξιόπιστες πηγές δεδομένων επιτρέπουν τη χορήγηση **SMB** σε κάθε περίπτωση.

Το **AAPS** ελέγχει τον αισθητήρα που αναφέρεται στην τελευταία μέτρηση **BG** που έλαβε, όποια πηγή **BG** κι αν την έστειλε. Αφού αλλάξετε την πηγή **BG**, οι ρυθμίσεις «πάντα» για τα **SMB** εμφανίζονται μόνο όταν φτάσει η πρώτη μέτρηση από τη νέα πηγή.

| Αισθητήρας      |                                                                                 Εφαρμογή CGM                                                                                  |
| --------------- |:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                            BYODA, xDrip (**Direct, Native**), <br/>Εφαρμογή Dexcom ([Ανάγνωση ειδοποιήσεων](#DexcomG6-notification-reader))                             |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** χωρίς xDrip), <br/>Εφαρμογή Dexcom ([Ανάγνωση ειδοποιήσεων](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** χωρίς xDrip), <br/>Εφαρμογή Dexcom ([Ανάγνωση ειδοποιήσεων](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                                xDrip (**Direct, Native**), <br/>Εφαρμογή Dexcom ([Ανάγνωση ειδοποιήσεων](#DexcomG6-notification-reader))                                |
| Dexcom Stelo    |                                xDrip (**Direct, Native**), <br/>Εφαρμογή Dexcom ([Ανάγνωση ειδοποιήσεων](#DexcomG7-notification-reader))                                |
| Libre 2/2+ (EU) |                                       xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** χωρίς xDrip ή **Patched Libre** με xDrip)                                        |
| Libre 2/2+/3/3+ |                                                    Juggluco (**xDrip broadcast** χωρίς xDrip ή **Patched Libre** με xDrip)                                                    |
| Syai, Ottai     |                        Εφαρμογή Syai ή Ottai (πηγή **Syai/Ottai** ή **Ανάγνωση ειδοποιήσεων**), <br/>Juggluco (**xDrip broadcast** χωρίς xDrip)                         |

**Σημείωση: Οι εφαρμογές xDrip Companion, οι Medtronic, Eversense και όλοι οι άλλοι αισθητήρες δεν είναι αξιόπιστες πηγές δεδομένων.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
Μερικές πηγές που χρειάζονται σύνδεση στο internet μπορούν επίσης να είναι αξιόπιστες:
- xDrip **Dexcom Share follower** (κάθε αισθητήρας Dexcom)
- η πηγή BG **Nightscout** (**AAPSClient** ή **AAPS** που παρακολουθεί τον ιστότοπο Nightscout σας), όταν η εφαρμογή που ανεβάζει τα δεδομένα αναφέρει έναν από τους παραπάνω αισθητήρες

Αυτές οι πηγές **δεν συνιστώνται** για κλειστό κύκλωμα. Όταν το τηλέφωνό σας ή η εφαρμογή που ανεβάζει τα δεδομένα του CGM χάσει τη σύνδεση, το **AAPS** δεν λαμβάνει μετρήσεις **BG** και δεν μπορεί να λειτουργήσει σε κύκλωμα. Οι μετρήσεις επίσης φτάνουν αργότερα, μετά την καθυστέρηση της υπηρεσίας cloud. Όποτε είναι δυνατό, χρησιμοποιήστε μια εφαρμογή CGM που στέλνει τις μετρήσεις της στο **AAPS** απευθείας μέσα στο τηλέφωνο (όπως στον παραπάνω πίνακα).

Οι άλλες λειτουργίες follower (xDrip Nightscout ή Web follower, CareLink follower, Juggluco Nightscout) δεν είναι ποτέ αξιόπιστες.
```
