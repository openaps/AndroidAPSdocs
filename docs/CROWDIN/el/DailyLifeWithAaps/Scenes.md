(scenes)=
# Σενάρια (έτοιμες ρυθμίσεις για καταστάσεις)

Ένα **σενάριο** είναι μια αποθηκευμένη ρύθμιση με όνομα που εκτελεί **πολλές ενέργειες μαζί**. Για παράδειγμα, ένα σενάριο *Ύπνος*, *Άσκηση* ή *Ημέρα ασθένειας* αλλάζει το προφίλ σας, ορίζει έναν προσωρινό στόχο, ενεργοποιεί ή απενεργοποιεί το SMB και προσθέτει μια σημείωση careportal με ένα πάτημα, αν θέλετε για ορισμένη διάρκεια.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Τι είναι ένα σενάριο

Αντί να αλλάζετε πολλά πράγματα με το χέρι κάθε φορά που επαναλαμβάνεται μια κατάσταση, τα ρυθμίζετε μία φορά ως σενάριο και το ενεργοποιείτε με ένα πάτημα. Ένα σενάριο μπορεί να περιέχει οποιαδήποτε από αυτές τις ενέργειες:

- **Αλλαγή Προφίλ** — αλλάζει το προφίλ ή/και το προσαρμόζει με ένα ποσοστό (π.χ. 70%).
- **Προσωρινός στόχος** — ορίζει έναν προσωρινό στόχο (π.χ. *Άσκηση*, *Γεύμα Σύντομα* ή μια δική σας τιμή).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Τρόπος λειτουργίας κυκλώματος** — αλλάζει τον τρόπο λειτουργίας (π.χ. σε έναν πιο συντηρητικό τρόπο).
- **Σημείωση careportal** — καταγράφει ένα συμβάν (π.χ. *Άσκηση*, *Ασθένεια*), ώστε να φαίνεται στο γράφημα και στο Nightscout.

Ένα σενάριο έχει επίσης **διάρκεια** — σταθερό χρόνο (λεπτά/ώρες/ημέρες) ή *Χωρίς όριο (χειροκίνητος τερματισμός)* — και μια **ενέργεια λήξης** που εκτελείται όταν τελειώνει: είτε μια **ειδοποίηση**, είτε μπορεί να **συνεχίσει** σε ένα άλλο σενάριο (για παράδειγμα *Ημέρα ασθένειας → Άσκηση*).

---

## Διαχείριση σεναρίων

Ανοίξτε **Διαχείριση → Σενάρια** για να δείτε, να δημιουργήσετε, να αλλάξετε, να ενεργοποιήσετε/απενεργοποιήσετε και να αλλάξετε τη σειρά των σεναρίων σας.

![Η οθόνη διαχείρισης σεναρίων](../images/v4/Scenes/scenes_list.png)

Κάθε κάρτα σεναρίου δείχνει:

- ένα **πλαίσιο επιλογής** για να ενεργοποιήσετε/απενεργοποιήσετε το σενάριο,
- ένα **εικονίδιο** και ένα **όνομα**,
- μια σύνοψη — *«N ενέργειες, διάρκεια»* — και το **→ επόμενο σενάριο**, αν συνεχίζει σε άλλο σενάριο,
- και τρία κουμπιά: **▶ ενεργοποίηση**, **✏️ επεξεργασία**, **🗑️ διαγραφή**.

Πατήστε το κουμπί **+** για να δημιουργήσετε ένα νέο σενάριο.

---

## Δημιουργία ή επεξεργασία σεναρίου

### Έναρξη από πρότυπο

Για να **δημιουργήσετε** ένα σενάριο, πατήστε το κουμπί **+** στην οθόνη Σενάρια. Το πρώτο βήμα είναι **Έναρξη από πρότυπο**: διαλέξτε ένα έτοιμο σενάριο για μια συνηθισμένη κατάσταση — *Άσκηση*, *Ημέρα ασθένειας*, *Ημέρα ασθένειας — Έμετος*, *Ύπνος*, *Νύχτα μετά την άσκηση*, *Πριν το γεύμα*, *Αλκοόλ*, *Οδήγηση*, *Μπάνιο*, *Ωχρινική φάση*, *Ζέστη*, *Ιατρική επέμβαση* — ή ξεκινήστε από ένα *Κενό* σενάριο. Κάθε πρότυπο **συμπληρώνει από πριν τις προτεινόμενες ενέργειες** και μπορείτε να αλλάξετε τα πάντα στα επόμενα βήματα. Για παράδειγμα, το πρότυπο *Ύπνος* διαρκεί 8 ώρες και ορίζει έναν προσωρινό στόχο: επιλέγει την προεπιλογή προσωρινού στόχου *Προσαρμογή* αν την έχετε, αλλιώς επιλέγετε μια προεπιλογή στο βήμα *Προσωρινός στόχος*.

![«Έναρξη από πρότυπο» — διαλέξτε ένα σημείο εκκίνησης](../images/v4/Scenes/templates_picker.png)

Αφού διαλέξετε ένα πρότυπο, εξηγείται ο σκοπός του — *πότε* και *γιατί* να το χρησιμοποιήσετε — πριν συνεχίσετε:

![Η εξήγηση ενός προτύπου](../images/v4/Scenes/template_explanation.png)

### Περάστε από τις ενέργειες βήμα προς βήμα

Το υπόλοιπο του επεξεργαστή είναι ένας σύντομος οδηγός **βήμα προς βήμα**. Κάθε βήμα είναι ένας τύπος ενέργειας με έναν διακόπτη *«Συμπερίληψη … στο σενάριο»*. Ενεργοποιήστε τον μόνο για τις ενέργειες που θέλετε να εκτελεί αυτό το σενάριο και αφήστε τις υπόλοιπες ανενεργές.

![Ο επεξεργαστής σεναρίου — το βήμα Αλλαγή Προφίλ](../images/v4/Scenes/scene_editor.png)

Περάστε από τα βήματα με **Επόμενο**/**Πίσω**: *Αλλαγή Προφίλ*, *Προσωρινός στόχος*, *SMB*, *Τρόπος λειτουργίας κυκλώματος*, *Σημείωση careportal*, μετά τη **διάρκεια**, την **ενέργεια λήξης** (ειδοποίηση ή συνέχεια σε άλλο σενάριο) και τέλος το **όνομα και το εικονίδιο** του σεναρίου. Αποθηκεύστε όταν τελειώσετε. (Για να **αλλάξετε** ένα υπάρχον σενάριο, πατήστε το κουμπί **✏️** του — μπαίνετε κατευθείαν σε αυτά τα βήματα.)

Κάθε βήμα ξεκινά με μια σύντομη εξήγηση του τι κάνει η ενέργεια. Τα βήματα μοιάζουν έτσι, εδώ με το πρότυπο *Άσκηση*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Το βήμα Προσωρινός στόχος](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — ενεργοποιήστε ή απενεργοποιήστε το SMB όσο το σενάριο είναι ενεργό:

![Το βήμα SMB](../images/v4/Scenes/scene_editor_step4.png)

**Τρόπος λειτουργίας** — αν θέλετε, αλλάξτε τον τρόπο λειτουργίας του κυκλώματος:

![Το βήμα Τρόπος λειτουργίας](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — ο τύπος συμβάντος και η σημείωση για καταγραφή:

![Το βήμα Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Διάρκεια** — πόσο χρόνο μένει ενεργό το σενάριο· 0 σημαίνει μέχρι να το τερματίσετε εσείς:

![Το βήμα Διάρκεια](../images/v4/Scenes/scene_editor_step7.png)

**Επόμενο σενάριο** — αν θέλετε, το σενάριο που ξεκινά όταν τελειώσει αυτό:

![Το βήμα Επόμενο σενάριο](../images/v4/Scenes/scene_editor_followup.png)

**Σενάριο** — το όνομα και το εικονίδιο. Πατήστε **Τέλος** για αποθήκευση:

![Το βήμα όνομα και εικονίδιο](../images/v4/Scenes/scene_editor_step9.png)

---

## Ενεργοποίηση σεναρίου

Ενεργοποιήστε ένα σενάριο από τη λίστα **Σενάρια** (το κουμπί **▶**) ή από την επιλογή **Σενάρια** στην κάτω γραμμή πλοήγησης. Στο φύλλο **Σενάρια** της κάτω γραμμής πλοήγησης, κάθε σενάριο δείχνει την ίδια σύνοψη όπως στη λίστα Σενάρια. Το **μολύβι** στο πάνω μέρος του φύλλου ανοίγει τη **Διαχείριση → Σενάρια** για να δημιουργήσετε ή να αλλάξετε τα σενάριά σας.

![Το φύλλο Σενάρια της κάτω γραμμής πλοήγησης](../images/v4/Scenes/scenes_sheet.png)

Αν η [προστασία bolus](#Preferences-protection) είναι ενεργή, το **AAPS** τη ζητά πριν ξεκινήσει ή τελειώσει ένα σενάριο. Για την αλλαγή ενός σεναρίου χρειάζεται αντί για αυτήν η [προστασία ρυθμίσεων](#Preferences-settings-protection).

Πριν εφαρμοστεί οτιδήποτε, βλέπετε μια **επιβεβαίωση** που δείχνει ακριβώς τι θα κάνει το σενάριο, για να το ελέγξετε:

![Επιβεβαίωση ενεργοποίησης σεναρίου, με τη λίστα των ενεργειών](../images/v4/Scenes/scene_confirmation.png)

Αν το σενάριο συνεχίζει σε άλλο σενάριο, η επιβεβαίωση τελειώνει με **→** και το όνομα του επόμενου σεναρίου, όπως φαίνεται και στη λίστα Σενάρια.

Όταν ξεκινάτε το σενάριο από την επιλογή **Σενάρια** της κάτω γραμμής πλοήγησης, η επιβεβαίωση είναι ένα πιο απλό παράθυρο με την ίδια λίστα ενεργειών. Πατήστε **OK** για ενεργοποίηση:

![Επιβεβαίωση σεναρίου όταν ξεκινά από την κάτω γραμμή πλοήγησης](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Αφού επιβεβαιώσετε, οι ενέργειες εφαρμόζονται και το **ενεργό σενάριο** εμφανίζεται στο πάνω μέρος της επισκόπησης με ένα κουμπί **Τερματισμός σεναρίου**. Αν το σενάριο συνεχίζει σε άλλο σενάριο, η γραμμή δείχνει επίσης το όνομα του επόμενου σεναρίου:

![Η γραμμή ενεργού σεναρίου στην επισκόπηση, με το κουμπί Τερματισμός σεναρίου](../images/v4/Scenes/scene_active_banner.png)

Οι ενέργειες του σεναρίου μένουν σε ισχύ μέχρι:

- να τελειώσει η **διάρκειά** του (εκτελείται η **ενέργεια λήξης** — μια ειδοποίηση ή συνέχεια στο επόμενο σενάριο), ή
- να πατήσετε **Τερματισμός σεναρίου** για να το τερματίσετε χειροκίνητα. Αν το σενάριο συνεχίζει σε άλλο σενάριο, έχετε δύο επιλογές: **Μετάβαση σε** επόμενο σενάριο (το ενεργό σενάριο τελειώνει και το επόμενο ξεκινά τώρα) ή **Τερματισμός σεναρίου** (το ενεργό σενάριο τελειώνει και το επόμενο δεν ξεκινά).

Ένα σενάριο χωρίς επόμενο σενάριο σας ζητά μόνο επιβεβαίωση:

![Παράθυρο Τερματισμός σεναρίου](../images/v4/Scenes/scene_end_dialog.png)

Ο τερματισμός ενός σεναρίου **αναιρεί** τις αλλαγές που έκανε (για παράδειγμα την αλλαγή προφίλ και τον προσωρινό στόχο που ξεκίνησε). Ο διάλογος **Τερματισμός σεναρίου** δείχνει τι θα αναιρεθεί, για παράδειγμα *Ακύρωση προσωρινού στόχου*, *Αναίρεση αλλαγής προφίλ*, *Επανενεργοποίηση SMB* ή *Ακύρωση αλλαγής τρόπου λειτουργίας*. Οι καταχωρίσεις careportal που έκανε το σενάριο μένουν: ο διάλογος τότε λέει *Οι εγγραφές CarePortal δεν θα αναιρεθούν*. Η επιβεβαίωση ρωτά *Τερματισμός του σεναρίου "..." και αναίρεση των αλλαγών;* και δείχνει τι θα αναιρεθεί, μία γραμμή για κάθε αλλαγή: για παράδειγμα *Ακύρωση προσωρινού στόχου*, *Αναίρεση αλλαγής προφίλ*, *Επανενεργοποίηση SMB* ή *Ακύρωση αλλαγής τρόπου λειτουργίας*. Οι σημειώσεις careportal μένουν: η λίστα τότε τελειώνει με *Οι εγγραφές CarePortal δεν θα αναιρεθούν*. Βλέπετε την ίδια επιβεβαίωση είτε τερματίσετε το σενάριο από το banner στην κύρια οθόνη είτε από την οθόνη Σενάρια.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Το φύλλο Σενάρια όσο ένα σενάριο είναι ενεργό](../images/v4/Scenes/scenes_sheet_active.png)

Όταν η διάρκεια τελειώσει μόνη της, οι αλλαγές αναιρούνται αμέσως και η γραμμή αλλάζει σε **Το σενάριο τερματίστηκε** με ένα κουμπί **Παράβλεψη**. Η παράβλεψη απλώς αφαιρεί τη γραμμή από την οθόνη — το ίδιο το σενάριο έχει ήδη τελειώσει, οπότε οι κανόνες αυτοματισμού και ένα επόμενο σενάριο συνεχίζουν χωρίς να την περιμένουν.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## Εκκίνηση σεναρίων από τον Αυτοματισμό

Ένα σενάριο δεν χρειάζεται να ξεκινήσει με το χέρι — ο **Αυτοματισμός** μπορεί να το εκτελέσει για εσάς. Όταν προσθέτετε μια ενέργεια σε έναν κανόνα αυτοματισμού (**Διαχείριση → Αυτοματισμός**), η επιλογή ενεργειών έχει μια κατηγορία **Σενάρια**:

- **Εκτέλεση σεναρίου** — ενεργοποιεί ένα σενάριο όταν ενεργοποιηθούν οι συνθήκες του κανόνα (για παράδειγμα σε μια ορισμένη ώρα, όταν φτάνετε κάπου ή όταν η γλυκόζη περάσει ένα όριο).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Ενεργοποίηση σεναρίου** / **Απενεργοποίηση σεναρίου** — κάνει ένα σενάριο διαθέσιμο (ή μη διαθέσιμο) χωρίς να το ξεκινήσει.

![Οι ενέργειες «Σενάρια» στην επιλογή ενεργειών του Αυτοματισμού](../images/v4/Scenes/automation_scene_action.png)

Ο Αυτοματισμός μπορεί επίσης να **αντιδρά σε** ένα σενάριο: η λίστα συνθηκών περιέχει τη συνθήκη **Σενάριο**, ώστε ένας κανόνας να εκτελείται μόνο όσο ένα συγκεκριμένο σενάριο είναι ενεργό. Μαζί με την **ενέργεια λήξης** ενός σεναρίου (αναίρεση, ειδοποίηση ή συνέχεια σε άλλο σενάριο), έτσι τα σενάρια μπορούν να ξεκινούν, να συνεχίζουν το ένα μετά το άλλο και να τελειώνουν αυτόματα.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Σενάρια με Master/Client και ρολόι

Το **τρέχον ενεργό σενάριο συγχρονίζεται** σε όλες τις συνδεδεμένες συσκευές σας — αν το ενεργοποιήσετε σε ένα τηλέφωνο, το δείχνουν και τα άλλα.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Δείτε [Έλεγχος κύριας συσκευής ↔ πελάτη](../RemoteFeatures/ClientMasterControl.md) για το πώς λειτουργεί.

(scenes-from-watch)=
### Από ρολόι Wear OS

Τα σενάρια είναι διαθέσιμα σε **ρολόι Wear OS** ως **πλακίδιο Σενάριο**. Σαρώστε μέχρι το πλακίδιο **Σενάριο** στα πλακίδια του ρολογιού (αν δεν υπάρχει ακόμα, προσθέστε το πρώτα από τη λίστα πλακιδίων) και πατήστε το σενάριο που θέλετε να ξεκινήσετε:

![Το πλακίδιο Σενάριο σε ρολόι Wear OS](../images/v4/Scenes/scene_watch_tile.png)

Το πλακίδιο έχει τέσσερις θέσεις. Από προεπιλογή, κάθε θέση συμπληρώνεται **αυτόματα** με το επόμενο από τα ενεργά σενάριά σας, με τη σειρά που έχουν στο τηλέφωνο. Για να διαλέξετε εσείς, **πατήστε παρατεταμένα το πλακίδιο** και ανοίξτε τις ρυθμίσεις του: για καθεμία από τις τέσσερις θέσεις μπορείτε να κρατήσετε το **Αυτόματο**, να καρφιτσώσετε ένα **συγκεκριμένο σενάριο** ή να επιλέξετε **Κανένα** για να μείνει η θέση κενή. Μια θέση καρφιτσωμένη σε σενάριο που στο μεταξύ διαγράφηκε ή απενεργοποιήθηκε δείχνει **Μη διαθέσιμο** — διαλέξτε άλλο σενάριο για αυτήν.

Το ρολόι δείχνει μετά μια επιβεβαίωση — πατήστε **✓** για ενεργοποίηση ή σαρώστε προς τα πίσω για ακύρωση:

![Επιβεβαίωση σεναρίου στο ρολόι](../images/v4/Scenes/scene_watch_confirm.png)

Όπως και σε έναν πελάτη, **η κύρια συσκευή δημιουργεί την επιβεβαίωση και εκτελεί το σενάριο**· το ρολόι μόνο προωθεί το αίτημα (μέσω του τηλεφώνου-πελάτη, αν το ρολόι είναι συνδεδεμένο με πελάτη).

Όσο ένα σενάριο εκτελείται — ή η γραμμή **Το σενάριο τερματίστηκε** φαίνεται ακόμα στο τηλέφωνο — το πλακίδιο δείχνει ένα κουμπί **Τέλος** με το όνομα του σεναρίου από κάτω. Πατήστε το για να τερματίσετε το ενεργό σενάριο ή για να αφαιρέσετε τη γραμμή που έμεινε, από τον καρπό σας.

Αν το σενάριο που εκτελείται συνεχίζει σε άλλο σενάριο, το πλακίδιο δείχνει επίσης ένα κουμπί **Παράλειψη** με το όνομα του επόμενου σεναρίου από κάτω. Αυτές είναι οι ίδιες δύο επιλογές όπως στο τηλέφωνο:

- **Τέλος** — το ενεργό σενάριο τελειώνει. Η επιβεβαίωση σας λέει ότι το επόμενο σενάριο δεν θα ξεκινήσει.
- **Παράλειψη** — το ενεργό σενάριο τελειώνει και το επόμενο σενάριο ξεκινά τώρα. Η επιβεβαίωση αναφέρει και τα δύο σενάρια.

Η [οθόνη Κατάσταση κυκλώματος](#WearOsSmartwatch-loop-status) του ρολογιού δείχνει επίσης το ενεργό σενάριο, τον χρόνο που απομένει και το επόμενο σενάριο.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
