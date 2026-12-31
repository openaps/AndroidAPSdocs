(aaps-builder-setup)=

# Σελίδα ρύθμισης του AAPS Builder

Δημιουργήστε τη δική σας εφαρμογή **AAPS** στο GitHub. Χωρίς εγκατάσταση προγραμμάτων, χωρίς τερματικό. Την πρώτη φορά χρειάζεται περίπου 10 λεπτά. Μετά ξεκινάτε κάθε build μόνοι σας.

Κάθε βήμα εξηγείται πιο αναλυτικά, με στιγμιότυπα οθόνης, στη σελίδα [Δημιουργία μέσω browser με το AAPS Builder](#aaps-builder). Κρατήστε αυτή τη σελίδα ανοιχτή σε άλλη καρτέλα.

Τα παρακάτω κουμπιά ανοίγουν το GitHub σε νέα καρτέλα του Chrome. Για να επιστρέψετε σε αυτή τη σελίδα, πατήστε το κουμπί καρτελών δίπλα στη γραμμή διευθύνσεων του Chrome (το τετράγωνο με έναν αριθμό) και επιλέξτε αυτή τη σελίδα.

(aaps-builder-setup-step1)=

## Βήμα 1 – Δημιουργήστε το ιδιωτικό αποθετήριο build

Αυτό δημιουργεί το δικό σας ιδιωτικό αντίγραφο του AAPS Builder στον λογαριασμό σας στο GitHub: ένα αποθετήριο που έχει ήδη μέσα το build workflow. Μόνο εσείς μπορείτε να δείτε το αποθετήριο και τις εφαρμογές που δημιουργεί. **Δεν** χρειάζεται να κάνετε fork το AndroidAPS: ο πηγαίος κώδικας του AAPS κατεβαίνει από το επίσημο αποθετήριο AndroidAPS σε κάθε build.

<label class="aapsb-label" for="aapsb-user">Your GitHub username (το όνομα χρήστη σας στο GitHub)</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

Συνδεθείτε πρώτα στο github.com σε αυτόν τον browser (δεν έχετε λογαριασμό; δημιουργήστε έναν δωρεάν). Μετά επιστρέψτε εδώ. Γράψτε το όνομα χρήστη σας (φαίνεται στο προφίλ σας στο GitHub), όχι το email σας: η σελίδα ρωτά το GitHub αν υπάρχει αυτό το όνομα χρήστη.

<label class="aapsb-label" for="aapsb-repo">Name of your repository (το όνομα του αποθετηρίου σας)</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

Κρατήστε το προτεινόμενο όνομα. Έχετε ήδη δημιουργήσει το αποθετήριό σας με άλλο όνομα; Γράψτε εδώ ακριβώς αυτό το όνομα.

```{note}
**Έχετε ήδη ένα αποθετήριο AAPS Builder** (φτιαγμένο με παλαιότερη έκδοση αυτής της σελίδας); Μη δημιουργήσετε νέο: γράψτε εδώ το ακριβές όνομά του, παραλείψτε το παρακάτω κουμπί και ενημερώστε μία φορά το workflow του: δείτε **Updating your copy** (ενημέρωση του αντιγράφου σας) στο τέλος αυτού του βήματος. Τα secrets σας μένουν όπως είναι.

Αν θέλετε παρ' όλα αυτά νέο αποθετήριο, διαλέξτε ένα όνομα που δεν έχετε ακόμα, για παράδειγμα `my-aaps-2`, και χρησιμοποιήστε το ίδιο keystore στο βήμα 2.

Μη γράψετε το όνομα του fork σας του AndroidAPS: ένα fork είναι δημόσιο και κάνει ήδη build με το δικό του workflow **AAPS CI**.
```

Your repository:<code class="aapsb-repoUrl"></code>

Ελέγξτε αυτό το όνομα πριν χρησιμοποιήσετε τα παρακάτω κουμπιά: η σελίδα θυμάται το όνομα από την τελευταία σας επίσκεψη.

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">Create my private repository</a>

Στη σελίδα του GitHub που ανοίγει, όλα είναι ήδη συμπληρωμένα: το πρότυπο `nightscout/aaps-builder`, ο λογαριασμός σας ως κάτοχος (owner), το όνομα του αποθετηρίου σας και το **Private** (ιδιωτικό). Μην αλλάξετε τίποτα και αφήστε το **Include all branches** χωρίς τικ.

1. Πατήστε το πράσινο κουμπί **Create repository**.
2. Το GitHub δείχνει το νέο σας αποθετήριο με έναν φάκελο `.github` και ένα αρχείο `README.md`: εκεί μέσα είναι το build workflow. Επιστρέψτε σε αυτή τη σελίδα για το βήμα 2.

```{admonition} Your new repository is empty (no files)?
:class: warning

Δεν δημιουργήθηκε από το πρότυπο. Διαγράψτε το (**Settings** → κάτω μέρος της σελίδας → **Delete this repository**) και μετά πατήστε ξανά **Create my private repository**.
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

Έχετε ήδη το αποθετήριό σας: κλείστε την καρτέλα του GitHub και συνεχίστε σε αυτή τη σελίδα. Αν το κλειδί σας είναι ήδη μέσα, συνεχίστε με το [βήμα 4](#aaps-builder-setup-step4). Δείτε την [αντιμετώπιση προβλημάτων](#aaps-builder-ts-repo-exists).
```

<div class="admonition dropdown">
<p class="admonition-title">Ενημέρωση του αντιγράφου σας (υπάρχον αποθετήριο AAPS Builder)</p>

Τα βήματα του build ενημερώνονται για εσάς: σε κάθε build, το αποθετήριό σας τρέχει την έκδοση που κυκλοφορούν οι προγραμματιστές του AAPS στο nightscout/aaps-builder, και τίποτα δεν αλλάζει στο αποθετήριό σας. Αντικαθιστάτε το αρχείο workflow μόνο όταν το ανακοινώνουν οι [Ενημερώσεις και αλλαγές της τεκμηρίωσης](../Maintenance/DocumentationUpdate.md) (για παράδειγμα για μια νέα παραλλαγή build), ή μία φορά αν το αποθετήριό σας δημιουργήθηκε με παλαιότερη έκδοση αυτής της σελίδας ή από το παλιό πρότυπο. Το secret σας `KEYSTORE_SET` μένει όπως είναι.

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">Open the newest workflow</a>

   Σε υπολογιστή, πατήστε το **εικονίδιο αντιγραφής** ("Copy raw file") πάνω δεξιά στο αρχείο. Σε τηλέφωνο, ανοίξτε αντί γι' αυτό την <a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">έκδοση απλού κειμένου</a>, πατήστε παρατεταμένα το κείμενο → **Select all** (Επιλογή όλων) → **Copy** (Αντιγραφή).
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">Open my workflow file</a>

   Ανοίγει το `.github/workflows/build.yml` στο <code class="aapsb-repoUrl"></code>. Πατήστε το μενού **⋯** πάνω δεξιά στο αρχείο και μετά **Edit file… In place** (σε υπολογιστή, πατήστε το μολύβι).
3. Αντικαταστήστε όλο το κείμενο με το workflow που αντιγράψατε (σε τηλέφωνο: παρατεταμένο πάτημα → **Select all** (Επιλογή όλων) → **Paste** (Επικόλληση)) και μετά πατήστε δύο φορές **Commit changes…**. Η πρώτη γραμμή του αρχείου δείχνει την έκδοσή του.

</div>

(aaps-builder-setup-step2)=

## Βήμα 2 – Το κλειδί υπογραφής σας

Η εφαρμογή πρέπει να υπογραφεί με το δικό σας κλειδί. Χρησιμοποιείτε πάντα το ίδιο κλειδί. Αλλιώς, για να ενημερώσετε, πρέπει να απεγκαταστήσετε το AAPS (και να χάσετε τις ρυθμίσεις του). Επιλέξτε μία από τις δύο καρτέλες.

`````{tab-set}

````{tab-item} I already have a keystore (έχω ήδη keystore)
Για παράδειγμα από το Android Studio (.jks).

<label class="aapsb-label" for="aapsb-ksFile">Keystore file</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">Keystore password</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">Key alias</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> Key password is the same as the keystore password</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">Key password</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">Check and continue</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
````

````{tab-item} Create a new key (δημιουργία νέου κλειδιού)
Δημιουργείτε το AAPS για πρώτη φορά; Ένα νέο κλειδί δημιουργείται εδώ, στον browser σας. Δεν στέλνεται τίποτα πουθενά.

<label class="aapsb-label" for="aapsb-newPass">Choose a password (at least 8 characters, no accented letters) – επιλέξτε κωδικό (τουλάχιστον 8 χαρακτήρες, χωρίς γράμματα με τόνους)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">Repeat the password (επαναλάβετε τον κωδικό)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">Create key</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**Αποθηκεύστε ένα αντίγραφο ασφαλείας του κλειδιού σας!**

Κατεβάστε το αρχείο. Κρατήστε αυτά τα τρία μαζί, σε ασφαλές μέρος εκτός του τηλεφώνου σας (π.χ. στον δικό σας χώρο αποθήκευσης στο cloud):

- το αρχείο `aaps-keystore.jks`
- τον κωδικό σας
- το alias του κλειδιού: **`key0`**

Θα χρειαστείτε και τα τρία, αν ποτέ δημιουργήσετε το AAPS με άλλον τρόπο, π.χ. με το Android Studio.

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">Download backup (aaps-keystore.jks)</button>

</div>
````

`````
(aaps-builder-setup-step3)=
## Βήμα 3 – Δώστε το κλειδί στο αποθετήριό σας
<span id="aapsb-s3wait">Finish step 2 first.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Open the secrets page</a>

   Opens: <code class="aapsb-repoUrl"></code>

   Getting "Page not found" (404)? Ελέγξτε πρώτα ότι είστε συνδεδεμένοι στο github.com σε αυτόν τον browser: το GitHub δείχνει 404 για ιδιωτικά αποθετήρια όταν δεν είστε συνδεδεμένοι. Αλλιώς, το όνομα χρήστη ή το όνομα αποθετηρίου στο βήμα 1 δεν ταιριάζει με το αποθετήριό σας: ελέγξτε τα στο github.com και γράψτε τα στο βήμα 1.
2. Tap "Copy name", then paste it into the small "Name" field: `KEYSTORE_SET`

<button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copy name</button>
3. Tap "Copy secret", then paste the long code into the big "Secret" box: <code id="aapsb-secretPreview"></code>

<button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copy secret</button>
<span class="aapsb-msg" id="aapsb-copyMsg"></span>
The secret is a very long code (thousands of characters), NOT the word KEYSTORE_SET. Αντιγράψτε και επικολλήστε πρώτα το όνομα και μετά τον μακρύ κώδικα. 4. Πατήστε "Add secret". Έτοιμο. Δεν χρειάζεται να το κάνετε ποτέ ξανά.
(aaps-builder-setup-step4)=
## Βήμα 4 – Δημιουργήστε την εφαρμογή

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">Open the build page</a>

   Ανοίγει: <code class="aapsb-repoUrl"></code>

   Βλέπετε "Page not found" (404); Ελέγξτε πρώτα ότι είστε συνδεδεμένοι στο github.com σε αυτόν τον browser: το GitHub δείχνει 404 για ιδιωτικά αποθετήρια όταν δεν είστε συνδεδεμένοι. Αλλιώς, το όνομα χρήστη ή το όνομα αποθετηρίου στο βήμα 1 δεν ταιριάζει με το αποθετήριό σας: ελέγξτε τα στο github.com και γράψτε τα στο βήμα 1. Άνοιξε αντί γι' αυτό η εφαρμογή GitHub; Πατήστε "RUN WORKFLOW", ελέγξτε την έκδοση και την παραλλαγή (variant) και πατήστε ξανά "RUN WORKFLOW". Αν η εφαρμογή δείχνει ακόμα "Nothing to see here", τραβήξτε τη λίστα προς τα κάτω για να δείτε το build σας.
2. Αν σας ζητηθεί, πατήστε το πράσινο κουμπί για να ενεργοποιήσετε τα workflows.
Η λίστα των workflows δείχνει δύο εγγραφές: χρησιμοποιήστε το "Build AAPS". Αγνοήστε το "AAPS Builder": περιέχει τα βήματα του build και δεν έχει κουμπί "Run workflow".
3. Πατήστε "Run workflow" και μετά το πράσινο κουμπί "Run workflow". Το "latest" δημιουργεί την πιο νέα έκδοση του AAPS. ***συμβουλή:*** *μπορείτε να δημιουργήσετε άλλη έκδοση γράφοντας το όνομα του [tag](https://github.com/nightscout/AndroidAPS/tags) της αντί για "latest"*
4. Περιμένετε περίπου 15–30 λεπτά. Ένα πράσινο τικ σημαίνει ότι τελείωσε.
Θέλετε ένα email όταν τελειώσει το build; Το GitHub σας στέλνει email μόνο όταν ένα build αποτύχει. Για να παίρνετε email και όταν πετύχει: στο github.com, ανοίξτε την εικόνα του προφίλ σας → Settings → Notifications → System → Actions και αποεπιλέξτε το "Only notify for failed workflows".

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. Ανοίξτε το αποθετήριό σας και ελέγξτε ότι έχει έναν φάκελο `.github` με το αρχείο `workflows/build.yml`. Αν το αποθετήριο είναι κενό, δεν δημιουργήθηκε από το πρότυπο: διαγράψτε το (**Settings** → κάτω μέρος της σελίδας → **Delete this repository**) και κάντε ξανά το [βήμα 1](#aaps-builder-setup-step1) με το κουμπί.
2. Το αρχείο υπάρχει, αλλά το GitHub δείχνει "This workflow does not exist": δείτε την [αντιμετώπιση προβλημάτων](#aaps-builder-ts-workflow-not-found).
3. Ανοίξτε την καρτέλα Actions. Αν λέει ότι τα workflows είναι απενεργοποιημένα, πατήστε το πράσινο κουμπί για να τα ενεργοποιήσετε. Μετά πατήστε "Build AAPS" στη λίστα.
```

(aaps-builder-setup-step5)=

## Βήμα 5 – Εγκατάσταση στο τηλέφωνό σας

```{admonition} Before every update: back up your settings!
:class: warning

1. Στο AAPS: Συντήρηση → Εξαγωγή ρυθμίσεων. (Κάντε το έτσι κι αλλιώς τακτικά, π.χ. μετά από μια αλλαγή προφίλ ή μία φορά τον μήνα.)
2. Αντιγράψτε το αρχείο της εξαγωγής ΕΞΩ από το τηλέφωνο, π.χ. στο Google Drive ή στο Dropbox. Ένα αντίγραφο ασφαλείας που υπάρχει μόνο στο τηλέφωνο χάνεται μαζί με το τηλέφωνο.
3. Κρατήστε εκεί και τα αρχεία APK και αρκετές παλαιότερες εξαγωγές. Έτσι μπορείτε πάντα να επιστρέψετε σε προηγούμενη κατάσταση.

[Πώς να κάνετε εξαγωγή ρυθμίσεων](#ExportImportSettings-Settings-Export) · [Συχνές Ερωτήσεις AAPS: πώς να οργανώσετε τα αντίγραφα ασφαλείας](#FAQ-organize-backups)
```

1. Ανοίξτε αυτή τη σελίδα στο τηλέφωνό σας, στον browser (Chrome). Συνδεθείτε στο github.com αν σας ζητηθεί.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">Open my builds</a>

   Άνοιξε αντί γι' αυτό η εφαρμογή GitHub; Δεν μπορεί να κατεβάσει builds. Στην εφαρμογή, ανοίξτε το πιο νέο build και πατήστε "Artifacts ↗" ή πατήστε το εικονίδιο κοινοποίησης και επιλέξτε Chrome (ή "Copy link" και μετά επικολλήστε τον σύνδεσμο στη γραμμή διευθύνσεων του Chrome). Συνεχίστε στο Chrome.

   Βλέπετε "Page not found" (404); Ελέγξτε πρώτα ότι είστε συνδεδεμένοι στο github.com σε αυτόν τον browser: το GitHub δείχνει 404 για ιδιωτικά αποθετήρια όταν δεν είστε συνδεδεμένοι. Αλλιώς, το όνομα χρήστη ή το όνομα αποθετηρίου στο βήμα 1 δεν ταιριάζει με το αποθετήριό σας: ελέγξτε τα στο github.com και γράψτε τα στο βήμα 1.

   Για να μην ανοίγουν οι σύνδεσμοι του GitHub στην εφαρμογή: Ρυθμίσεις Android → Εφαρμογές → GitHub → Άνοιγμα από προεπιλογή → απενεργοποιήστε το "Άνοιγμα υποστηριζόμενων συνδέσμων" (Open supported links).
3. Πατήστε το πιο νέο build με πράσινο τικ ✅.
4. Κάντε κύλιση προς τα κάτω στη σύνοψη του build και πατήστε τον μεγάλο σύνδεσμο "📱 Download AAPS …" (ή κάντε κύλιση πιο κάτω στο "Artifacts" και πατήστε το aaps-….apk). Κάντε κύλιση με το δάχτυλο πάνω στο κείμενο, όχι πάνω στο διάγραμμα με τα βήματα του build.
5. Όταν τελειώσει η λήψη, πατήστε το αρχείο και επιλέξτε Εγκατάσταση (Install). Αν σας ζητηθεί, επιτρέψτε την εγκατάσταση εφαρμογών από αυτή την πηγή.
6. Το aaps-wear-….apk είναι για έξυπνο ρολόι. Παραλείψτε το αν δεν χρησιμοποιείτε ρολόι.

Το APK δεν φαίνεται στο "Code" του αποθετηρίου σας, μόνο στη σελίδα του build. Φυλάσσεται για 14 ημέρες.

Νέα έκδοση του AAPS; Κάντε αντίγραφο ασφαλείας των ρυθμίσεών σας και μετά δημιουργήστε τη με το [βήμα 4](#aaps-builder-setup-step4). Το αποθετήριό σας δεν δημιουργεί ποτέ τίποτα μόνο του.

(aaps-builder-setup-step6)=

## Βήμα 6 – Προαιρετικά: η εφαρμογή στο Google Drive

Θέλετε το APK να εμφανίζεται στο Google Drive σας (και να μένει εκεί για πάντα); Προσθέστε ένα ακόμα secret, το GDRIVE_OAUTH2. Αυτή η σελίδα το παίρνει από την Google για εσάς. Τότε το AAPS μπορεί να βλέπει και να αλλάζει μόνο τα αρχεία που δημιουργεί το ίδιο στο Google Drive σας, τίποτα άλλο.

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">Connect Google Drive</a>

   Η Google ανοίγει σε νέα καρτέλα. Επιλέξτε τον λογαριασμό σας Google και επιτρέψτε στο AAPS να βλέπει και να αλλάζει τα δικά του αρχεία. Αν η Google πει ότι η εφαρμογή δεν είναι επαληθευμένη, πατήστε "Advanced" (Σύνθετες ρυθμίσεις) και μετά "Go to …" (Μετάβαση σε …).
2. Μετά η νέα καρτέλα δείχνει ένα σφάλμα όπως **"This site can't be reached"** ή **"127.0.0.1 refused to connect"**. **Αυτό είναι αναμενόμενο.** Η απάντηση της Google είναι στη διεύθυνση αυτής της καρτέλας.

   Πατήστε τη γραμμή διευθύνσεων αυτής της καρτέλας και μετά το εικονίδιο αντιγραφής δίπλα στη διεύθυνση (σε υπολογιστή: επιλέξτε ολόκληρη τη διεύθυνση και αντιγράψτε την). Ξεκινά με `http://127.0.0.1:47913/`. Επιστρέψτε σε αυτή τη σελίδα μέσα σε λίγα λεπτά: η απάντηση ισχύει μόνο για λίγο χρόνο.
3. <label class="aapsb-label" for="aapsb-googleUrl">Paste the copied address here (επικολλήστε εδώ τη διεύθυνση που αντιγράψατε)</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">Get GDRIVE_OAUTH2</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">Open the secrets page</a>

   Ανοίγει: <code class="aapsb-repoUrl"></code>

   Βλέπετε "Page not found" (404); Ελέγξτε πρώτα ότι είστε συνδεδεμένοι στο github.com σε αυτόν τον browser: το GitHub δείχνει 404 για ιδιωτικά αποθετήρια όταν δεν είστε συνδεδεμένοι. Αλλιώς, το όνομα χρήστη ή το όνομα αποθετηρίου στο βήμα 1 δεν ταιριάζει με το αποθετήριό σας: ελέγξτε τα στο github.com και γράψτε τα στο βήμα 1.
5. Πατήστε "Copy name" και μετά επικολλήστε το στο μικρό πεδίο "Name": `GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">Copy name</button>
6. Πατήστε "Copy secret" και μετά επικολλήστε τον κώδικα στο μεγάλο πλαίσιο "Secret": <code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">Copy secret</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. Πατήστε "Add secret".

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

Λειτουργεί και μια τιμή από τη σελίδα προετοιμασίας του AAPS της άλλης δημιουργίας μέσω browser: ανοίξτε τη σελίδα των secrets, προσθέστε το όνομα `GDRIVE_OAUTH2` και επικολλήστε την τιμή σας. Δείτε [Αποθήκευση των builds στο Google Drive](#aaps-builder-google-drive).
```

Από το επόμενο build, τα APK αποθηκεύονται και στο Google Drive, στον φάκελο AAPS/&lt;version&gt;.

Αν δεν κάνετε build για 6 μήνες ή αν αλλάξετε τον κωδικό σας στο Google, η Google σταματά την πρόσβαση. Τότε το build σας το λέει: κάντε ξανά αυτό το βήμα.

----

Όλα σε αυτή τη σελίδα εκτελούνται στον browser σας. Το κλειδί και οι κωδικοί σας δεν στέλνονται ποτέ πουθενά, εκτός από εκεί όπου τα επικολλάτε εσείς. Μόνο το όνομα χρήστη σας στο GitHub στέλνεται στο GitHub, για να ελεγχθεί ότι υπάρχει. Στο βήμα 6, η απάντηση της Google στέλνεται μόνο στην Google, για να πάρετε το GDRIVE_OAUTH2. Το build workflow συντηρείται από τους προγραμματιστές του AAPS στο [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) και βασίζεται στο AAPS Builder (AGPL-3.0).

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">Ο μακρύς κώδικας αντιγράφηκε: επικολλήστε τον στο μεγάλο πλαίσιο "Secret" και μετά πατήστε "Add secret".</span>
- <span data-aapsb-msg="copiedName">Το όνομα αντιγράφηκε: επικολλήστε το στο μικρό πεδίο "Name".</span>
- <span data-aapsb-msg="userOk">✓ Ο χρήστης GitHub βρέθηκε.</span>
- <span data-aapsb-msg="userBad">✗ Δεν υπάρχει χρήστης GitHub με αυτό το όνομα. Γράψτε το όνομα χρήστη σας (φαίνεται στο προφίλ σας στο GitHub), όχι το email σας.</span>
- <span data-aapsb-msg="copiedShort">Αντιγράφηκε ✓</span>
- <span data-aapsb-msg="needUser">Γράψτε πρώτα το όνομα χρήστη σας στο GitHub στο βήμα 1.</span>
- <span data-aapsb-msg="errPipe">Οι κωδικοί και το alias δεν μπορούν να περιέχουν τον χαρακτήρα |</span>
- <span data-aapsb-msg="errNoFile">Επιλέξτε το αρχείο keystore σας.</span>
- <span data-aapsb-msg="errEmpty">Συμπληρώστε τον κωδικό και το alias.</span>
- <span data-aapsb-msg="errPass">Λάθος κωδικός keystore.</span>
- <span data-aapsb-msg="errKeyPass">Λάθος κωδικός κλειδιού.</span>
- <span data-aapsb-msg="errAlias">Το alias δεν βρέθηκε στο keystore. Διαθέσιμα: {aliases}</span>
- <span data-aapsb-msg="errFormat">Αυτό δεν μοιάζει με αρχείο keystore.</span>
- <span data-aapsb-msg="okHave">Keystore OK! Συνεχίστε με το βήμα 3.</span>
- <span data-aapsb-msg="okHaveUnchecked">Το keystore διαβάστηκε. Ο κωδικός θα ελεγχθεί κατά το build. Συνεχίστε με το βήμα 3.</span>
- <span data-aapsb-msg="errShort">Ο κωδικός πρέπει να έχει τουλάχιστον 8 χαρακτήρες.</span>
- <span data-aapsb-msg="errAscii">Χρησιμοποιήστε μόνο a–z, A–Z, 0–9 και σύμβολα όπως ! ? # – χωρίς κενά, χωρίς γράμματα με τόνους και όχι |</span>
- <span data-aapsb-msg="errMatch">Οι κωδικοί δεν είναι ίδιοι.</span>
- <span data-aapsb-msg="working">Δημιουργία κλειδιού…</span>
- <span data-aapsb-msg="okNew">Το κλειδί δημιουργήθηκε. Κατεβάστε το αντίγραφο ασφαλείας παρακάτω και μετά συνεχίστε με το βήμα 3.</span>
- <span data-aapsb-msg="gNoUrl">Επικολλήστε πρώτα ολόκληρη τη διεύθυνση της καρτέλας της Google.</span>
- <span data-aapsb-msg="gNoCode">Αυτή η διεύθυνση δεν έχει απάντηση από την Google. Αντιγράψτε ολόκληρη τη διεύθυνση της καρτέλας που δείχνει το σφάλμα, που ξεκινά με http://127.0.0.1:47913/</span>
- <span data-aapsb-msg="gDenied">Η πρόσβαση στην Google δεν επιτράπηκε. Πατήστε ξανά "Connect Google Drive" και επιτρέψτε την πρόσβαση.</span>
- <span data-aapsb-msg="gOldUrl">Αυτή η διεύθυνση είναι από μια παλαιότερη προσπάθεια. Πατήστε ξανά "Connect Google Drive" και χρησιμοποιήστε τη νέα διεύθυνση.</span>
- <span data-aapsb-msg="gWorking">Ερώτηση στην Google…</span>
- <span data-aapsb-msg="gFailed">Η Google δεν το δέχτηκε ({error}). Η απάντηση ισχύει μόνο για λίγα λεπτά και μόνο μία φορά: πατήστε ξανά "Connect Google Drive".</span>
- <span data-aapsb-msg="gNoRefresh">Η Google δεν έστειλε μόνιμη πρόσβαση. Πατήστε ξανά "Connect Google Drive".</span>
- <span data-aapsb-msg="gOk">Το GDRIVE_OAUTH2 είναι έτοιμο. Προσθέστε το ως secret παρακάτω.</span>
- <span data-aapsb-msg="gCopied">Ο κώδικας αντιγράφηκε: επικολλήστε τον στο μεγάλο πλαίσιο "Secret" και μετά πατήστε "Add secret".</span>

</div>

<style>
  .rst-content .aapsb-label { display: block; font-weight: 700; margin: 14px 0 4px; }
  .rst-content .aapsb-input { display: block; width: 100%; max-width: 480px; padding: 8px 10px; font: inherit; border: 1px solid #ccc; border-radius: 4px; }
  .rst-content .aapsb-check { display: flex; gap: 8px; align-items: center; margin-top: 10px; }
  .rst-content .aapsb-btn, .rst-content a.aapsb-btn:visited {
    display: inline-block; margin: 4px 0; padding: 8px 16px; border-radius: 4px; border: 1px solid #2980b9; cursor: pointer;
    background: #2980b9; color: #fff; font: inherit; font-weight: 700; text-decoration: none;
  }
  .rst-content .aapsb-btn:hover { background: #1f6391; color: #fff; }
  .rst-content .aapsb-btn.aapsb-secondary, .rst-content a.aapsb-btn.aapsb-secondary:visited { background: transparent; color: #2980b9; }
  .rst-content .aapsb-btn.aapsb-secondary:hover { background: #e7f2fa; }
  .rst-content .aapsb-btn:disabled { opacity: .45; cursor: not-allowed; }
  .rst-content .aapsb-msg { display: inline-block; margin-left: 6px; }
  .rst-content .aapsb-msg.ok { color: #1a7f37; } .rst-content .aapsb-msg.err { color: #cf222e; } .rst-content .aapsb-msg.warn { color: #9a6700; }
  .rst-content .aapsb-box { background: #e7f2fa; border-radius: 4px; padding: 12px 14px; margin: 12px 0; }
  .rst-content section.aapsb-done > h2::after { content: " ✓"; color: #1a7f37; }
  .rst-content [hidden] { display: none !important; }
</style>

<script src="../_static/aaps-builder/aaps-builder.forge.min.js"></script>
<script>
// AAPS Builder setup page logic. Walks the user through creating a private copy of the
// github.com/nightscout/aaps-builder template (the build workflow is in it) and creating the
// KEYSTORE_SET secret. The repository then builds AAPS from the official source,
// github.com/nightscout/AndroidAPS, with GitHub Actions.
//
// The keystore and passwords never leave this browser. The only requests are asking GitHub's
// public API whether the typed username exists (only the name is sent) and, in the optional
// Google Drive step, sending Google's one-time answer to Google's token endpoint. The page's
// Content-Security-Policy (set in docs/shared.conf.py) allows only the AAPS documentation site
// itself, https://api.github.com and https://oauth2.googleapis.com/token.
//
// Based on AAPS Builder by the AAPS Builder authors (github.com/dio99/aaps-builder), GNU Affero
// General Public License v3.0 (AGPL-3.0). Modified for the AAPS documentation: texts in the page
// so they can be translated, workflow maintained in github.com/nightscout/aaps-builder.
// Vendor library: _static/aaps-builder/aaps-builder.forge.min.js = node-forge 1.3.1
// (BSD-3-Clause or GPL-2.0), https://github.com/digitalbazaar/forge, the unmodified
// dist/forge.min.js of the npm package node-forge@1.3.1.
(() => {
  const TEMPLATE = { owner: 'nightscout', name: 'aaps-builder' };
  const REPO_NAME = 'my-aaps';
  const WORKFLOW_PATH = '.github/workflows/build.yml';       // where the template puts it

  const $ = id => document.getElementById('aapsb-' + id);
  // The texts are in the page (hidden list above), so they are translated with it.
  const M = {};
  document.querySelectorAll('[data-aapsb-msg]').forEach(el => { M[el.dataset.aapsbMsg] = el.textContent.trim(); });
  const t = (key, vars = {}) => M[key].replace(/\{(\w+)\}/g, (all, k) => k in vars ? vars[k] : all);
  const store = {
    get: k => { try { return localStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { localStorage.setItem(k, v); } catch {} }
  };
  const done = step => { const el = document.getElementById('aaps-builder-setup-step' + step); if (el) el.closest('section').classList.add('aapsb-done'); };

  // ---------- step 1: links ----------
  const userInput = $('user');
  userInput.value = store.get('ghUser') || '';
  const user = () => userInput.value.trim().replace(/^@/, '');
  const repoInput = $('repo');
  repoInput.value = store.get('ghRepo') || REPO_NAME;
  const repo = () => repoInput.value.trim() || REPO_NAME;

  const LINKS = [
    ['openWorkflowFile', '/blob/HEAD/' + WORKFLOW_PATH],
    ['openSecrets', '/settings/secrets/actions/new'],
    ['openSecrets2', '/settings/secrets/actions/new'],
    ['openActions', '/actions/workflows/build.yml'],
    ['openRuns', '/actions/workflows/build.yml']
  ];

  function updateLinks() {
    const u = user();
    store.set('ghUser', u);
    store.set('ghRepo', repo());
    // GitHub's own "Use this template" page, with its documented prefill parameters: the copy is
    // private and contains the build workflow. owner=@me is the signed-in user.
    const p = new URLSearchParams({ template_owner: TEMPLATE.owner, template_name: TEMPLATE.name,
                                    owner: '@me', name: repo(), visibility: 'private' });
    $('createRepo').href = 'https://github.com/new?' + p;
    document.querySelectorAll('.aapsb-repoUrl').forEach(el => { el.textContent = `github.com/${u || '…'}/${repo()}`; });
    const base = `https://github.com/${encodeURIComponent(u)}/${encodeURIComponent(repo())}`;
    for (const [id, path] of LINKS) $(id).href = u ? base + path : '#aaps-builder-setup-step1';
  }
  userInput.addEventListener('input', updateLinks);
  // Check that the username exists (GitHub's public API, sends only the name)
  let userTimer;
  async function checkUser() {
    const u = user();
    if (!u) { $('userMsg').textContent = ''; return; }
    try {
      const r = await fetch(`https://api.github.com/users/${encodeURIComponent(u)}`);
      if (u !== user()) return;
      if (r.status === 200) msg('userMsg', t('userOk'), 'ok');
      else if (r.status === 404) msg('userMsg', t('userBad'), 'err');
      else $('userMsg').textContent = '';
    } catch { $('userMsg').textContent = ''; }
  }
  userInput.addEventListener('input', () => { clearTimeout(userTimer); userTimer = setTimeout(checkUser, 600); });
  repoInput.addEventListener('input', updateLinks);
  for (const [id] of LINKS) {
    $(id).addEventListener('click', e => { if (!user()) { e.preventDefault(); userInput.focus(); alert(t('needUser')); } });
  }
  $('createRepo').addEventListener('click', () => done(1));

  // ---------- helpers ----------
  const utf8 = s => new TextEncoder().encode(s);
  function bytesToB64(bytes) {
    let s = '';
    for (let i = 0; i < bytes.length; i += 0x8000) s += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
    return btoa(s);
  }
  const binStrToBytes = s => Uint8Array.from(s, c => c.charCodeAt(0));
  const sha1 = async (...parts) => {
    const all = new Uint8Array(parts.reduce((n, p) => n + p.length, 0));
    let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
    return new Uint8Array(await crypto.subtle.digest('SHA-1', all));
  };
  const eq = (a, b) => a.length === b.length && a.every((v, i) => v === b[i]);
  // JKS uses the password as UTF-16BE bytes
  const utf16be = s => { const b = new Uint8Array(s.length * 2); for (let i = 0; i < s.length; i++) { b[2*i] = s.charCodeAt(i) >> 8; b[2*i+1] = s.charCodeAt(i) & 255; } return b; };

  async function copyText(text) {
    try { await navigator.clipboard.writeText(text); }
    catch {
      const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta);
      ta.select(); document.execCommand('copy'); ta.remove();
    }
  }
  function msg(id, text, cls) { const el = $(id); el.className = 'aapsb-msg ' + cls; el.textContent = text; }

  // Step 3 stays hidden until the key is ready. It is a plain list, not a <div>: Crowdin breaks a list
  // in a <div> that stands directly after a heading.
  const step3List = $('openSecrets').closest('ol');
  if (step3List) step3List.hidden = true;

  let secretValue = null;
  function setSecret(ksBytes, storePass, alias, keyPass) {
    const raw = [bytesToB64(ksBytes), storePass, alias, keyPass].join('|');
    secretValue = bytesToB64(utf8(raw));
    $('secretPreview').textContent = secretValue.slice(0, 16) + '…';
    done(2);
    $('s3wait').hidden = true;
    if (step3List) step3List.hidden = false;
  }

  // ---------- step 2a: existing keystore ----------
  function parseJks(bytes) {
    const v = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength);
    if (v.getUint32(0) !== 0xFEEDFEED) return null;
    let o = 12; const n = v.getUint32(8); const entries = [];
    const readUtf = () => { const len = v.getUint16(o); o += 2; const s = new TextDecoder().decode(bytes.subarray(o, o + len)); o += len; return s; };
    const skipCert = () => { if (v.getUint32(4) === 2) readUtf(); const len = v.getUint32(o); o += 4 + len; };
    for (let i = 0; i < n; i++) {
      const tag = v.getUint32(o); o += 4;
      const alias = readUtf(); o += 8;
      if (tag === 1) {
        const len = v.getUint32(o); o += 4;
        const key = bytes.subarray(o, o + len); o += len;
        const chain = v.getUint32(o); o += 4;
        for (let c = 0; c < chain; c++) skipCert();
        entries.push({ alias, key });
      } else { skipCert(); }
    }
    return { entries, body: bytes.subarray(0, o), digest: bytes.subarray(o, o + 20) };
  }

  // Sun JKS KeyProtector: verify key password without fully decrypting
  async function jksKeyPassOk(encKeyInfo, pass) {
    // EncryptedPrivateKeyInfo: SEQ { AlgId, OCTET STRING data }
    const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, encKeyInfo)));
    const data = binStrToBytes(asn.value[1].value);
    const salt = data.subarray(0, 20), enc = data.subarray(20, data.length - 20), check = data.subarray(data.length - 20);
    const pw = utf16be(pass);
    const plain = new Uint8Array(enc.length);
    let d = salt;
    for (let off = 0; off < enc.length; off += 20) {
      d = await sha1(pw, d);
      for (let j = 0; j < 20 && off + j < enc.length; j++) plain[off + j] = enc[off + j] ^ d[j];
    }
    return eq(await sha1(pw, plain), check);
  }

  let haveBytes = null, haveKind = null, haveJks = null;
  $('ksFile').addEventListener('change', async () => {
    const f = $('ksFile').files[0]; $('haveMsg').textContent = '';
    if (!f) return;
    haveBytes = new Uint8Array(await f.arrayBuffer());
    haveJks = null; haveKind = null;
    try { haveJks = parseJks(haveBytes); } catch { haveJks = null; }
    if (haveJks) {
      haveKind = 'jks';
      const sel = $('ksAliasSel');
      sel.innerHTML = '';
      haveJks.entries.forEach(e => sel.add(new Option(e.alias, e.alias)));
      if (haveJks.entries.length > 0) {
        sel.hidden = false; $('ksAlias').hidden = true; $('ksAlias').value = haveJks.entries[0].alias;
        sel.onchange = () => { $('ksAlias').value = sel.value; };
      }
    } else if (haveBytes[0] === 0x30) {
      haveKind = 'p12';
      $('ksAliasSel').hidden = true; $('ksAlias').hidden = false;
    } else {
      msg('haveMsg', t('errFormat'), 'err');
    }
  });
  $('samePass').addEventListener('change', () => { $('keyPassWrap').hidden = $('samePass').checked; });

  $('haveGo').addEventListener('click', async () => {
    const pass = $('ksPass').value, alias = $('ksAlias').value.trim();
    const keyPass = $('samePass').checked ? pass : $('keyPass').value;
    if (!haveBytes) return msg('haveMsg', t('errNoFile'), 'err');
    if (!haveKind) return msg('haveMsg', t('errFormat'), 'err');
    if (!pass || !alias || !keyPass) return msg('haveMsg', t('errEmpty'), 'err');
    if ([pass, alias, keyPass].some(s => s.includes('|'))) return msg('haveMsg', t('errPipe'), 'err');

    try {
      if (haveKind === 'jks') {
        const d = await sha1(utf16be(pass), utf8('Mighty Aphrodite'), haveJks.body);
        if (!eq(d, haveJks.digest)) return msg('haveMsg', t('errPass'), 'err');
        const entry = haveJks.entries.find(e => e.alias.toLowerCase() === alias.toLowerCase());
        if (!entry) return msg('haveMsg', t('errAlias', { aliases: haveJks.entries.map(e => e.alias).join(', ') }), 'err');
        if (!(await jksKeyPassOk(entry.key, keyPass))) return msg('haveMsg', t('errKeyPass'), 'err');
        setSecret(haveBytes, pass, entry.alias, keyPass);
        return msg('haveMsg', t('okHave'), 'ok');
      }
      // PKCS12
      let p12;
      try {
        const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, haveBytes)));
        p12 = forge.pkcs12.pkcs12FromAsn1(asn, pass);
      } catch (e) {
        if (/password|MAC/i.test(String(e && e.message))) return msg('haveMsg', t('errPass'), 'err');
        // Could not parse locally; let the build validate it
        setSecret(haveBytes, pass, alias, keyPass);
        return msg('haveMsg', t('okHaveUnchecked'), 'warn');
      }
      const names = [...new Set(p12.safeContents.flatMap(sc => sc.safeBags.flatMap(b => (b.attributes.friendlyName || []))))];
      if (names.length && !names.some(n => n.toLowerCase() === alias.toLowerCase())) {
        return msg('haveMsg', t('errAlias', { aliases: names.join(', ') }), 'err');
      }
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHave'), 'ok');
    } catch (e) {
      console.error(e);
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHaveUnchecked'), 'warn');
    }
  });

  // ---------- step 2b: new keystore ----------
  // Use the browser's cryptographic RNG for everything forge needs (salts, IVs, serial)
  forge.random.getBytesSync = n => String.fromCharCode.apply(null, crypto.getRandomValues(new Uint8Array(n)));
  forge.random.getBytes = (n, cb) => cb ? cb(null, forge.random.getBytesSync(n)) : forge.random.getBytesSync(n);
  let newKsBytes = null;
  $('newGo').addEventListener('click', async () => {
    const p1 = $('newPass').value, p2 = $('newPass2').value;
    if (p1.length < 8) return msg('newMsg', t('errShort'), 'err');
    if (p1 !== p2) return msg('newMsg', t('errMatch'), 'err');
    if (!/^[\x21-\x7e]+$/.test(p1) || p1.includes('|')) return msg('newMsg', t('errAscii'), 'err');
    $('newGo').disabled = true;
    msg('newMsg', t('working'), '');
    try {
      const kp = await crypto.subtle.generateKey(
        { name: 'RSASSA-PKCS1-v1_5', modulusLength: 2048, publicExponent: new Uint8Array([1, 0, 1]), hash: 'SHA-256' },
        true, ['sign', 'verify']);
      const pkcs8 = new Uint8Array(await crypto.subtle.exportKey('pkcs8', kp.privateKey));
      const key = forge.pki.privateKeyFromAsn1(forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, pkcs8))));
      const cert = forge.pki.createCertificate();
      cert.publicKey = forge.pki.setRsaPublicKey(key.n, key.e);
      cert.serialNumber = '01' + forge.util.bytesToHex(forge.random.getBytesSync(8));
      cert.validity.notBefore = new Date();
      cert.validity.notAfter = new Date(); cert.validity.notAfter.setFullYear(cert.validity.notBefore.getFullYear() + 50);
      const subject = [{ name: 'commonName', value: 'AAPS' }];
      cert.setSubject(subject); cert.setIssuer(subject);
      cert.sign(key, forge.md.sha256.create());
      const asn = forge.pkcs12.toPkcs12Asn1(key, [cert], p1, { algorithm: '3des', friendlyName: 'key0', generateLocalKeyId: true });
      newKsBytes = binStrToBytes(forge.asn1.toDer(asn).getBytes());
      setSecret(newKsBytes, p1, 'key0', p1);
      $('backupBox').hidden = false;
      msg('newMsg', t('okNew'), 'ok');
    } catch (e) {
      console.error(e);
      msg('newMsg', String(e), 'err');
      $('newGo').disabled = false;
    }
  });
  $('downloadKs').addEventListener('click', () => {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([newKsBytes], { type: 'application/octet-stream' }));
    a.download = 'aaps-keystore.jks';
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
  });

  // ---------- step 6: Google Drive access (GDRIVE_OAUTH2) ----------
  // The same Google OAuth client, scope and PKCE flow as the AAPS preparation page
  // (github.com/nightscout/aaps-ci-preparation), so the build workflow reads the value the same
  // way: base64(client_id|refresh_token). Google sends the browser to a loopback address where
  // nothing listens: the tab shows an error, but its address holds the answer. The user copies that
  // address here, and this page sends the code to Google's token endpoint, and nowhere else.
  // The PKCE verifier stays in this tab, so the code is useless to anything else that sees it.
  const GOOGLE_CLIENT_ID = '705061051276-5ssikkg2ag39l7hj9t63saq549n3s2n5.apps.googleusercontent.com';
  const GOOGLE_REDIRECT = 'http://127.0.0.1:47913/aaps-builder';
  const session = {
    get: k => { try { return sessionStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { sessionStorage.setItem(k, v); } catch {} }
  };
  const randomHex = n => [...crypto.getRandomValues(new Uint8Array(n))].map(b => b.toString(16).padStart(2, '0')).join('');
  const b64url = bytes => bytesToB64(bytes).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

  // The link is ready before the tap, so the browser opens it as a normal link and does not
  // block it as a pop-up.
  async function setGoogleLink(verifier, state) {
    const challenge = b64url(new Uint8Array(await crypto.subtle.digest('SHA-256', utf8(verifier))));
    const p = new URLSearchParams({
      client_id: GOOGLE_CLIENT_ID, redirect_uri: GOOGLE_REDIRECT, response_type: 'code',
      scope: 'https://www.googleapis.com/auth/drive.file', access_type: 'offline',
      // consent: Google sends a refresh token only when the user is asked, also after an earlier grant
      prompt: 'consent', code_challenge_method: 'S256', code_challenge: challenge, state
    });
    $('googleAuth').href = 'https://accounts.google.com/o/oauth2/v2/auth?' + p;
  }
  // A new attempt: new verifier and state
  function newGoogleAttempt() {
    const verifier = randomHex(32), state = randomHex(16);
    session.set('gVerifier', verifier);
    session.set('gState', state);
    return setGoogleLink(verifier, state);
  }
  // Keep the attempt of this tab if the page is reloaded while the user is in the Google tab
  if (session.get('gVerifier') && session.get('gState')) setGoogleLink(session.get('gVerifier'), session.get('gState'));
  else newGoogleAttempt();

  let gdriveValue = null;
  $('googleGo').addEventListener('click', async () => {
    const text = $('googleUrl').value.trim();
    if (!text) return msg('googleMsg', t('gNoUrl'), 'err');
    let params;
    try { params = new URL(text).searchParams; } catch { return msg('googleMsg', t('gNoCode'), 'err'); }
    if (params.get('error')) return msg('googleMsg', t('gDenied'), 'err');
    const code = params.get('code');
    if (!code) return msg('googleMsg', t('gNoCode'), 'err');
    if (params.get('state') !== session.get('gState')) return msg('googleMsg', t('gOldUrl'), 'err');
    $('googleGo').disabled = true;
    msg('googleMsg', t('gWorking'), '');
    try {
      const r = await fetch('https://oauth2.googleapis.com/token', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams({
          client_id: GOOGLE_CLIENT_ID, code, code_verifier: session.get('gVerifier'),
          grant_type: 'authorization_code', redirect_uri: GOOGLE_REDIRECT
        })
      });
      const data = await r.json().catch(() => ({}));
      if (!r.ok) {
        msg('googleMsg', t('gFailed', { error: data.error || r.status }), 'err');
        await newGoogleAttempt();
        return;
      }
      if (!data.refresh_token) { msg('googleMsg', t('gNoRefresh'), 'err'); await newGoogleAttempt(); return; }
      gdriveValue = bytesToB64(utf8(GOOGLE_CLIENT_ID + '|' + data.refresh_token));
      $('gdrivePreview').textContent = gdriveValue.slice(0, 16) + '…';
      $('gdriveReady').hidden = false;
      $('googleUrl').value = '';
      msg('googleMsg', t('gOk'), 'ok');
      done(6);
      await newGoogleAttempt();      // the code is used up; a new tap starts a new attempt
    } catch (e) {
      console.error(e);
      msg('googleMsg', t('gFailed', { error: String(e) }), 'err');
    } finally {
      $('googleGo').disabled = false;
    }
  });

  // ---------- step 3 / 6: copy secret names and values ----------
  document.querySelectorAll('[data-aapsb-copy]').forEach(b => b.addEventListener('click', async () => {
    const kind = b.dataset.aapsbCopy;
    const values = { name: 'KEYSTORE_SET', gdrive: 'GDRIVE_OAUTH2', secret: secretValue, gdriveValue };
    await copyText(values[kind]);
    if (kind === 'secret') msg('copyMsg', t('copied'), 'ok');
    if (kind === 'name') msg('copyMsg', t('copiedName'), 'ok');
    if (kind === 'gdriveValue') msg('gdriveCopyMsg', t('gCopied'), 'ok');
    const label = b.textContent;
    b.textContent = t('copiedShort');
    setTimeout(() => { b.textContent = label; }, 2000);
  }));

  updateLinks();
  checkUser();
})();
</script>
