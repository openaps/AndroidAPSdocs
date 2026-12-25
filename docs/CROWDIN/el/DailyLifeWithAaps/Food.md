(food)= (food-your-food-database)=
# Food database

Η βάση **Τρόφιμα** είναι η προσωπική σας λίστα με αποθηκευμένα τρόφιμα. Κάθε εγγραφή αποθηκεύει τους **υδατάνθρακες** ενός τροφίμου (και, αν θέλετε, τα λιπαρά, την πρωτεΐνη, την ενέργεια και μια κατηγορία). Έτσι κρατάτε σε ένα σημείο ό,τι τρώτε συχνά και μπορείτε να ξεκινήσετε ένα bolus από ένα αποθηκευμένο τρόφιμο με τους υδατάνθρακες ήδη συμπληρωμένους.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Άνοιγμα της βάσης τροφίμων

Ανοίξτε την οθόνη **Διαχείριση** (κάτω μπάρα πλοήγησης) και επιλέξτε **Τρόφιμα** (*«Διαχείριση εγγραφών της βάσης τροφίμων»*). Στο **AAPS** v4 τα Τρόφιμα **δεν είναι πλέον πρόσθετο** — δεν χρειάζεται να ενεργοποιήσετε κάτι· είναι μια ξεχωριστή οθόνη που ανοίγει από το [μενού Διαχείριση](#v4changes-manage).

---

## Η λίστα τροφίμων

Τα τρόφιμά σας εμφανίζονται σε μια λίστα με κύλιση. Κάθε γραμμή δείχνει το **όνομα** του τροφίμου, τη **μερίδα / μονάδα / κατηγορία** και τους **υδατάνθρακές** του:

![Η λίστα της βάσης τροφίμων, με αναζήτηση και κουμπί προσθήκης](../images/v4/Food/food_list.png)

- **🔍 Αναζήτηση** (πάνω) — φιλτράρει τη λίστα με βάση το **όνομα** (χωρίς διάκριση πεζών-κεφαλαίων).
- **Φίλτρο κατηγορίας** — με τα κουμπιά (chips) περιορίζετε τη λίστα σε μια **κατηγορία**· όταν επιλέξετε κατηγορία, εμφανίζονται κουμπιά **υποκατηγορίας** για αυτήν. (Πατήστε ξανά ένα επιλεγμένο κουμπί για να το καταργήσετε.)
- **➕** (κάτω δεξιά) — προσθήκη νέου τροφίμου (δείτε παρακάτω).
- Πατήστε μια γραμμή για να **επεξεργαστείτε** αυτό το τρόφιμο.

Αν η λίστα (ή το τρέχον φίλτρο) δεν έχει εγγραφές, η οθόνη δείχνει **Δεν υπάρχουν δεδομένα**.

---

## Προσθήκη και επεξεργασία τροφίμου

Πατήστε **➕** για προσθήκη ή πατήστε μια υπάρχουσα γραμμή για επεξεργασία. Ανοίγει ένας επεξεργαστής από το κάτω μέρος της οθόνης (**Προσθήκη τροφίμου** / **Επεξεργασία τροφίμου**):

![Ο επεξεργαστής τροφίμου — όνομα, κατηγορία, μερίδα, υδατάνθρακες και μακροθρεπτικά](../images/v4/Food/food_editor.png)

Τα πεδία είναι:

- **Όνομα** — υποχρεωτικό (δεν μπορείτε να αποθηκεύσετε χωρίς αυτό).
- **Κατηγορία** και **Υποκατηγορία** — προαιρετικά, για ομαδοποίηση/φιλτράρισμα τροφίμων.
- **Μερίδα** και **Μονάδα** — το συνηθισμένο μέγεθος μερίδας· η **Μονάδα** είναι από προεπιλογή **g**.
- **Υδατάνθρακες (g)** — η ποσότητα υδατανθράκων του τροφίμου.
- **Λιπαρά (g)**, **Πρωτεΐνη (g)**, **Ενέργεια (kJ)** — προαιρετικές διατροφικές τιμές.

Πατήστε **Αποθήκευση** για να το αποθηκεύσετε ή **Ακύρωση** για να το απορρίψετε. Όταν επεξεργάζεστε ένα υπάρχον τρόφιμο, ο επεξεργαστής έχει επίσης κουμπί **Διαγραφή**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Χρήση τροφίμου για bolus

Κάθε γραμμή τροφίμου έχει ένα κουμπί **υπολογιστή**. Αν το πατήσετε, ανοίγει ο **Οδηγός Bolus** με τους **υδατάνθρακες** του τροφίμου ήδη συμπληρωμένους και το **όνομα** του τροφίμου ως σημείωση της θεραπείας — έτσι επιβεβαιώνετε και χορηγείτε χωρίς να πληκτρολογήσετε ξανά τους υδατάνθρακες.

```{admonition} The carbs value is used as-is
:class: note
Ο αποθηκευμένος αριθμός **υδατανθράκων** του τροφίμου περνά απευθείας στον οδηγό — το **AAPS** δεν τον πολλαπλασιάζει με τη μερίδα ή με το πόσο φάγατε. Αν φάγατε διαφορετική ποσότητα, διορθώστε τους υδατάνθρακες στον οδηγό πριν επιβεβαιώσετε. (Δεν υπάρχει επιλογή τροφίμου *μέσα* στον Οδηγό Bolus ή στο παράθυρο υδατανθράκων· ξεκινάτε από τη γραμμή του τροφίμου εδώ.)
```

---

## Από πού έρχονται τα τρόφιμα (συγχρονισμός με Nightscout)

{bdg-info}`AAPS 4.0.2+`

The food list is shared through **Nightscout**, in **both directions**:

- **From Nightscout:** a food that is added or changed in Nightscout comes to **AAPS** by itself. You do not need a **Full sync**.
- **To Nightscout:** the main phone uploads the foods that you add, change or delete in **AAPS**. It is the only phone that writes food to Nightscout.
- **On a paired AAPSClient:** a client with the role **Caregiver** or higher changes food through the main phone. If the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only and the screen shows the reason. You can still search the list and use the calculator button.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
A food that you delete in Nightscout can stay on the main phone. Delete it in **AAPS**, then it is also removed from Nightscout.
```

This needs Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
The food list comes from Nightscout only with a **Full sync**. Foods that you add or change in **AAPS** stay on that phone. To share one list between your phones, edit it in the Nightscout food editor.
```

---

## Όχι στο ρολόι

Η βάση τροφίμων είναι λειτουργία του **τηλεφώνου** — δεν υπάρχει περιήγηση τροφίμων, πλακίδιο ή μενού σε **ρολόι Wear OS**.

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
