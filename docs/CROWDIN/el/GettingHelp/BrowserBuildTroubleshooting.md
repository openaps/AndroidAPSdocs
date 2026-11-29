(aaps-ci-troubleshooting)=

# Δημιουργία μέσω browser: αντιμετώπιση προβλημάτων

```{note}
Αυτή η σελίδα συγκεντρώνει συμβουλές για την αντιμετώπιση προβλημάτων στη [Δημιουργία μέσω browser](../SettingUpAaps/BrowserBuild.md).
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### Βήμα 1: το αποθετήριο

(aaps-builder-ts-repo-exists)=

#### "my-aaps already exists in this account"

![Το αποθετήριο υπάρχει ήδη](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

Έχετε ήδη αυτό το αποθετήριο, για παράδειγμα από μια προηγούμενη προσπάθεια. Κλείστε την καρτέλα του GitHub, κρατήστε αυτό το όνομα στο βήμα 1 της σελίδας ρύθμισης και συνεχίστε. Αν έχετε κάνει ήδη τα βήματα 2 και 3 για αυτό, το κλειδί σας είναι ακόμα μέσα: συνεχίστε με το [βήμα 4](#aaps-builder-step4). Αν φτιάχτηκε με παλιότερη έκδοση της σελίδας ρύθμισης, ενημερώστε μία φορά το workflow του, όπως εξηγείται στην [Ενημέρωση AAPS](#aaps-builder-updates). Προτιμάτε να ξεκινήσετε από την αρχή; Πληκτρολογήστε άλλο όνομα, για παράδειγμα `my-aaps-2`, και χρησιμοποιήστε το ίδιο keystore στο βήμα 2.

(aaps-builder-ts-user-not-found)=

#### "No GitHub user with this name"

![Δεν υπάρχει χρήστης GitHub](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- **"No GitHub user with this name"** στο βήμα 1: πληκτρολογήστε το όνομα χρήστη σας στο GitHub, όπως φαίνεται στο προφίλ σας στο GitHub, όχι το e-mail σας.
- **Δεν υπάρχει κουμπί "Build AAPS" ή "Run workflow", ή το αποθετήριο είναι άδειο**: το αποθετήριο δεν δημιουργήθηκε από το πρότυπο (template). Διαγράψτε το (**Settings** → κάτω μέρος της σελίδας → **Delete this repository**) και κάντε ξανά το [βήμα 1](#aaps-builder-step1) με το κουμπί **Create my private repository**.

### Βήμα 3: το secret

(aaps-builder-ts-404)=

#### "Page not found" (404)

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **"Page not found" (404) όταν η σελίδα ρύθμισης ανοίγει το GitHub**: συνδεθείτε στο github.com στον ίδιο browser (το GitHub δείχνει 404 για ιδιωτικά αποθετήρια όταν δεν είστε συνδεδεμένοι). Αν είστε συνδεδεμένοι, το όνομα χρήστη ή το όνομα του αποθετηρίου στο βήμα 1 της σελίδας ρύθμισης δεν ταιριάζει με το αποθετήριό σας. Πληκτρολογήστε ακριβώς τα ονόματα.

### Βήμα 4: το build

(aaps-builder-ts-workflow-not-found)=

#### "This workflow does not exist"

![This workflow does not exist (το workflow δεν υπάρχει)](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

Αμέσως μετά τη δημιουργία του αποθετηρίου, το GitHub μπορεί να μην έχει διαβάσει ακόμα το αρχείο workflow του: το **Build AAPS** λείπει από την καρτέλα **Actions** και δεν υπάρχει κουμπί **Run workflow**. Κάθε μικρή αλλαγή στο αρχείο κάνει το GitHub να το διαβάσει:

1. Στο αποθετήριό σας, ανοίξτε **Code**, μετά τον φάκελο `.github`, μετά `workflows` και μετά το αρχείο `build.yml`.
2. Πατήστε το μενού **⋯** πάνω δεξιά στο αρχείο και μετά **Edit file… In place** (σε υπολογιστή, κάντε κλικ στο μολύβι).

   ![Μενού αρχείου](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. Πατήστε στο τέλος του κειμένου και προσθέστε μια κενή γραμμή (Enter). Πατήστε **Commit changes…** στο πάνω μέρος.

   ![Επεξεργαστής](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. Πατήστε ξανά **Commit changes**.

   ![Commit changes](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. Ανοίξτε ξανά την καρτέλα **Actions**: το **Build AAPS** είναι τώρα στη λίστα των workflow (σε τηλέφωνο, η λίστα ανοίγει με το εικονίδιο αριστερά από το **All workflows**). Πατήστε το και μετά **Run workflow**.

   ![Λίστα των workflow](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### Το build απέτυχε (κόκκινος σταυρός)

1. Στη σελίδα ρύθμισης, πατήστε **Open my builds** (άνοιγμα των builds μου) και πατήστε το build με τον κόκκινο σταυρό.

   ![Build που απέτυχε](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. Η σελίδα του build δείχνει **Failure** και ποιο μέρος απέτυχε: **AAPS / Check** (το αποθετήριο, το secret, η έκδοση ή η παραλλαγή: δεν δημιουργήθηκε τίποτα) ή **AAPS / Build AAPS**.

   ![Σελίδα του build: Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. Κάντε κύλιση προς τα κάτω μέχρι το **Annotations**, με το δάχτυλο πάνω στο κείμενο, όχι πάνω στο διάγραμμα. Οι κόκκινες γραμμές εξηγούν το πρόβλημα: πατήστε **Show more** για να διαβάσετε όλο το μήνυμα και μετά βρείτε το παρακάτω.

   ![Annotations](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **"Secret KEYSTORE_SET is missing"**: κάντε το βήμα 3 της σελίδας ρύθμισης.
- **Το build σταματά με το μήνυμα "This repository is PUBLIC"**: στο αποθετήριό σας, ανοίξτε **Settings** → **General** → **Danger Zone** → **Change visibility** → **Private** και μετά κάντε ξανά build.
- **"Version … does not exist"**: μπορείτε να κάνετε build μόνο εκδόσεις του **AAPS** που έχουν κυκλοφορήσει, αυτές στη [σελίδα tags](https://github.com/nightscout/AndroidAPS/tags) του nightscout/AndroidAPS, όπως η `3.3.2.0`. Ένα όνομα κλάδου, όπως `dev`, δεν λειτουργεί. Χρησιμοποιήστε `latest` ή πληκτρολογήστε ένα tag ακριβώς όπως είναι στη λίστα.
- **"Variant … is not supported"**: το αρχείο workflow σας είναι παλιότερη έκδοση. Αντικαταστήστε το όπως εξηγείται στην [Ενημέρωση AAPS](#aaps-builder-updates).
- **"The secret is too short"**, **"The secret is not a valid code"** ή **"The secret does not contain a keystore"**: επικολλήθηκε λάθος κείμενο στο secret, συχνά η ίδια η λέξη `KEYSTORE_SET` ή μόνο ένα μέρος του κωδικού. Στο αποθετήριό σας, ανοίξτε **Settings** → **Secrets and variables** → **Actions**, επεξεργαστείτε το `KEYSTORE_SET` και επικολλήστε ξανά τον μεγάλο κωδικό από το **Copy secret** (αν κλείσατε τη σελίδα ρύθμισης, κάντε πρώτα ξανά το βήμα 2).
- **"Keystore, password or alias is wrong"**: ελέγξτε τον κωδικό και το alias του keystore σας και μετά κάντε ξανά τα βήματα 2 και 3 της σελίδας ρύθμισης.
- **"Google Drive access has expired or was revoked"**: κάντε ξανά το [βήμα 6](#aaps-builder-google-drive) και ενημερώστε το secret `GDRIVE_OAUTH2`.
- **"Process completed with exit code 1" και μια κόκκινη γραμμή με μόνο έναν σύνδεσμο προς το `services.gradle.org`**, μετά από λιγότερο από ένα λεπτό: το build δεν μπόρεσε να κατεβάσει το Gradle, ένα εργαλείο που χρειάζεται για να δημιουργήσει την εφαρμογή. Ο ιστότοπος του Gradle δεν απαντούσε. Το αποθετήριο και οι ρυθμίσεις σας είναι εντάξει. Περιμένετε μισή ώρα και μετά [τρέξτε ξανά το build](#aaps-ci-rerun).
- **Άλλο σφάλμα**: [διαβάστε το log του build](#aaps-ci-read-the-logs) και μετά [τρέξτε ξανά το build](#aaps-ci-rerun). Αν αποτύχει ξανά με τον ίδιο τρόπο, ζητήστε βοήθεια και δώστε το όνομα του βήματος που απέτυχε και τις γραμμές του σφάλματος. Μη μοιράζεστε ποτέ το περιεχόμενο των secrets σας.

### Βήμα 5: η εφαρμογή

- **Δεν υπάρχει σύνδεσμος Download ή άνοιξε η εφαρμογή GitHub**: η εφαρμογή GitHub δεν μπορεί να κατεβάσει builds. Ανοίξτε το build στο Chrome όπως εξηγείται στο [βήμα 5](#aaps-builder-step5). Για να μην ανοίγουν οι σύνδεσμοι του GitHub στην εφαρμογή: στο Android **Ρυθμίσεις** → **Εφαρμογές** → **GitHub** → **Άνοιγμα από προεπιλογή** → απενεργοποιήστε το **Άνοιγμα υποστηριζόμενων συνδέσμων**.

## Αντιμετώπιση προβλημάτων AAPS-CI

(aaps-ci-read-the-logs)=
### Πρώτα: βρείτε τι πήγε στραβά

Όταν ένα build αποτυγχάνει, το GitHub κρατά ένα αρχείο καταγραφής (log) για κάθε βήμα. Το log σάς λέει ποιο βήμα απέτυχε και γιατί. Διαβάστε το πριν δοκιμάσετε οτιδήποτε άλλο: το μήνυμα σφάλματος είναι αυτό που ψάχνετε σε αυτή τη σελίδα, και αυτό που θα σας ζητήσουν όσοι σας βοηθούν.

1. Στο αντίγραφο του AndroidAPS στο GitHub σας, ανοίξτε το **Actions**. Ένα build που απέτυχε έχει κόκκινο σταυρό. Πατήστε το όνομά του.

   ![Αποτυχημένη εκτέλεση στη λίστα Actions](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. Η σύνοψη της εκτέλεσης δείχνει **Failure** (αποτυχία) και, από κάτω, την εργασία που απέτυχε (**Build AAPS**, με κόκκινο σταυρό).

   ![Σύνοψη εκτέλεσης](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. Κάντε κύλιση προς τα κάτω στο **Annotations** και πατήστε την κόκκινη γραμμή **Build AAPS**.

   ![Annotations](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. Η εργασία ανοίγει. Τα βήματα με γκρι τικ πέτυχαν. Το βήμα με τον κόκκινο σταυρό είναι αυτό που απέτυχε: το GitHub το ανοίγει για εσάς. Τα βήματα μετά από αυτό παραλείφθηκαν (γκρι κύκλος).

   ![Βήματα της εργασίας](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. Διαβάστε τις γραμμές ακριβώς πάνω από το `Error: Process completed with exit code 1.`: εξηγούν το πρόβλημα. Σε αυτό το παράδειγμα, το βήμα **Retrieving Google Drive access token** απέτυχε με `invalid_grant` και `Token has been expired or revoked.`, δείτε [Το Google Refresh Token έληξε](#aaps-ci-google-token-expired).

   ![Σφάλμα στο log](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
Ζητάτε βοήθεια; Δώστε το όνομα του βήματος που απέτυχε και τις γραμμές του σφάλματος (ένα στιγμιότυπο οθόνης όπως το παραπάνω είναι αρκετό). Μη μοιράζεστε ποτέ το περιεχόμενο των secrets σας.
```

(aaps-ci-update-secret)=
#### Ενημέρωση ενός secret

Πολλές διορθώσεις σημαίνουν ότι αντικαθιστάτε την τιμή ενός secret. Στο αντίγραφο του AndroidAPS στο GitHub σας, πηγαίνετε στο **Settings** → **Secrets and variables** → **Actions** και πατήστε το μολύβι δίπλα στο secret.

![Λίστα secrets](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

Καταχωρήστε ή επικολλήστε τη νέα τιμή και πατήστε **Update secret**. Το GitHub δεν δείχνει ποτέ την παλιά τιμή: το πεδίο είναι πάντα κενό.

![Update secret](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### Τρέξτε ξανά το build μετά από μια διόρθωση

Όταν διορθώσετε την αιτία, δεν χρειάζεται να ξεκινήσετε από την αρχή: ανοίξτε την εκτέλεση που απέτυχε, πατήστε **...** (πάνω δεξιά) και μετά **Re-run failed jobs**.

![Μενού Re-run](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

Πατήστε **Re-run jobs**. Μπορείτε επίσης να ξεκινήσετε ένα νέο build από το **Run workflow** όπως συνήθως.

![Παράθυρο Re-run](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### Η ιστοσελίδα aaps-ci-preparation
  - Η σελίδα προετοιμασίας εμφανίζεται από έναν προσωρινό τοπικό διακομιστή (για παράδειγμα το Simple Web Server σε υπολογιστή), ο οποίος λαμβάνει επίσης το Google refresh token.
  - Αν δείτε την παρακάτω οθόνη, ο τοπικός διακομιστής έχει σταματήσει ή δεν είναι προσβάσιμος.
  - Κλείστε τη σελίδα προετοιμασίας, ελέγξτε ότι ο τοπικός διακομιστής τρέχει, μετά ανοίξτε ξανά το aaps-ci-preparation.html με τον ίδιο τρόπο όπως στο Βήμα 2 και ολοκληρώστε τα υπόλοιπα βήματα. Αυτό χρειάζεται κυρίως όταν δημιουργείτε την πρώτη σύνδεση με τη Google κατά τη ρύθμιση.

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### Το Google Refresh Token έληξε
  - Τα refresh token του Google OAuth2 λήγουν αν δεν χρησιμοποιηθούν για 6 μήνες, και μπορεί επίσης να γίνουν άκυρα και σε άλλες περιπτώσεις (π.χ. αν αλλάξατε τον κωδικό του λογαριασμού σας Google ή αφαιρέσατε χειροκίνητα την πρόσβαση). Για περισσότερες πληροφορίες, δείτε την [τεκμηρίωση του Google OAuth2](https://developers.google.com/identity/protocols/oauth2).
  - Στο [log του build](#aaps-ci-read-the-logs), το βήμα **Retrieving Google Drive access token** αποτυγχάνει με `invalid_grant` και `Token has been expired or revoked.`:

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - Αν το build σας αποτυγχάνει επειδή το Google refresh token έληξε ή ανακλήθηκε, πρέπει να κάνετε ξανά τα βήματα [Google Drive Auth](#aaps-ci-google-drive-auth) για να πάρετε ένα νέο token `GDRIVE_OAUTH2`, να [ενημερώσετε το secret](#aaps-ci-update-secret) στο αποθετήριό σας στο GitHub και μετά να [τρέξετε ξανά το build](#aaps-ci-rerun).
  - Αν η εξουσιοδότηση αποτύχει ξανά ή η Google δεν σας ζητά πια τη συγκατάθεσή σας, αφαιρέστε πρώτα την υπάρχουσα πρόσβαση του AAPS από τον λογαριασμό σας Google, δείτε [παρακάτω](#aaps-ci-google-remove-access).

(aaps-ci-google-remove-access)=
### Αφαιρέστε την πρόσβαση του AAPS από τον λογαριασμό σας Google και ξεκινήστε ξανά την εξουσιοδότηση
  - Αν η εξουσιοδότηση του Google Drive συνεχίζει να αποτυγχάνει ή θέλετε να ξεκινήσετε ξανά από την αρχή, αφαιρέστε πρώτα την πρόσβαση που είχατε δώσει στο AAPS και μετά κάντε ξανά την εξουσιοδότηση.
  - Στο τηλέφωνό σας, ανοίξτε το [https://myaccount.google.com](https://myaccount.google.com), πατήστε **Security** (Ασφάλεια), κάντε κύλιση προς τα κάτω στο **Your connections to third-party apps & services** (Οι συνδέσεις σας με εφαρμογές και υπηρεσίες τρίτων) και ανοίξτε τη λίστα με τις συνδεδεμένες εφαρμογές. Μπορείτε επίσης να πάτε απευθείας στο [https://myaccount.google.com/connections](https://myaccount.google.com/connections).
  - Πατήστε **AAPS** στη λίστα.

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - Η σελίδα δείχνει την πρόσβαση που δώσατε στο AAPS (τα αρχεία του Google Drive που χρησιμοποιούνται με την εφαρμογή). Πατήστε **Delete all** (Διαγραφή όλων) για να αφαιρέσετε τη σύνδεση ή πατήστε **See details** (Προβολή λεπτομερειών) για να τη δείτε πρώτα.

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - Στη σελίδα λεπτομερειών, πατήστε **Remove all access** (Κατάργηση όλης της πρόσβασης).

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - Πατήστε **Confirm** (Επιβεβαίωση).

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - Η Google επιβεβαιώνει ότι το AAPS δεν έχει πια πρόσβαση. Το AAPS δεν εμφανίζεται πια στη λίστα με τις συνδεδεμένες εφαρμογές.

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - Τώρα ξεκινήστε ξανά την εξουσιοδότηση από την αρχή: κλείστε **και** τη σελίδα προετοιμασίας και την εφαρμογή διαχείρισης αρχείων, ανοίξτε ξανά το aaps-ci-preparation.html από τη διαχείριση αρχείων και κάντε ξανά τα βήματα [Google Drive Auth](#aaps-ci-google-drive-auth). Η Google θα σας ζητήσει να δώσετε ξανά πρόσβαση και η σελίδα θα σας δώσει ένα νέο token `GDRIVE_OAUTH2`.
  - [Ενημερώστε το secret `GDRIVE_OAUTH2`](#aaps-ci-update-secret) στο αποθετήριό σας στο GitHub με το νέο token και μετά [τρέξτε ξανά το build](#aaps-ci-rerun).

(aaps-ci-disable-software)=
### Απενεργοποιήστε λογισμικό που μπορεί να εμποδίζει την επαλήθευση OAuth
  - Απενεργοποιήστε κάθε VPN ή εφαρμογή ασφαλείας (τείχος προστασίας, antimalware,...) στο τηλέφωνο πριν προσπαθήσετε να πάρετε το κλειδί OAuth.

(aaps-ci-actions-permission)=
### Ελέγξτε τις ρυθμίσεις αδειών του GitHub Actions
  - Βεβαιωθείτε ότι οι πολιτικές του GitHub Actions είναι ρυθμισμένες σε “Allow all actions and reusable workflows” (Settings → Actions → General). Αν το αλλάξετε, πατήστε **Save** κάτω από τις επιλογές.

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` and `actions/setup-java@v4` are not allowed to be used in `xxxxx/AndroidAPS`. Actions in this workflow must be: within a repository owned by `xxxxx`

(aaps-ci-workflow-permissions)=
### Ελέγξτε τις ρυθμίσεις Workflow permissions του GitHub
  - Αν το build αποτύχει αμέσως με ένα σφάλμα "Invalid workflow file" όπως το παρακάτω, τότε οι προεπιλεγμένες άδειες workflow του αποθετηρίου σας είναι πολύ αυστηρές:

```
Invalid workflow file
The workflow is not valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Error calling workflow 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
The nested job 'cleanup' is requesting 'actions: write', but is only allowed 'actions: none'.
```

  - Βεβαιωθείτε ότι τα Workflow permissions είναι ρυθμισμένα σε “Read and write permissions” (Settings → Actions → General → Workflow permissions), μετά αποθηκεύστε και τρέξτε ξανά το workflow του build.

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### Το build αποτυγχάνει στον έλεγχο του κωδικού του keystore
  - Στο [log του build](#aaps-ci-read-the-logs), το βήμα **Validating keystore, alias and password** αποτυγχάνει με `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect` και μετά `Keystore was tampered with, or password was incorrect`. Το build σταματά εκεί: το keystore και οι κωδικοί ελέγχονται πριν γίνει το build του AAPS.

  ![Λάθος κωδικός keystore στο log του build](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - Το workflow του build κρατά κάθε χαρακτήρα των κωδικών σας ακριβώς όπως είναι. Καταχωρήστε τα `KEYSTORE_PASSWORD` και `KEY_PASSWORD` ακριβώς όπως είναι, χωρίς να προσθέσετε ανάποδη κάθετο (backslash) ή άλλο χαρακτήρα διαφυγής. Αν προσθέσατε backslash, [ενημερώστε τα secrets](#aaps-ci-update-secret) με τον κωδικό ακριβώς όπως είναι. Το παρακάτω παράδειγμα είναι λάθος: ο κωδικός είναι `Example2026` και το backslash προστέθηκε.

  ![Κωδικός που καταχωρήθηκε με backslash που προστέθηκε](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - Αν το build αποτυγχάνει ακόμα κατά την υπογραφή του APK, αν και ο κωδικός σας είναι σωστός, και ο κωδικός περιέχει `$`, backtick, `"` ή `\`, τότε το αρχείο workflow στο fork σας είναι παλιότερο από τον Σεπτέμβριο του 2026 και ακόμα επεξεργάζεται αυτούς τους χαρακτήρες. [Συγχρονίστε το fork σας](#Update-to-new-version-update-your-repo) με το πιο πρόσφατο dev και μετά τρέξτε ξανά το workflow του build.
  - Η κάθετη γραμμή `|` είναι ειδική περίπτωση. Η σελίδα προετοιμασίας της [Επιλογής 1](#aaps-ci-option1) ενώνει το keystore, τους κωδικούς και το alias σε ένα secret `KEYSTORE_SET`, χωρισμένα με `|`, και το workflow τα χωρίζει ξανά σε αυτόν τον χαρακτήρα. Ο κωδικός που δημιουργεί η σελίδα προετοιμασίας περιέχει μόνο γράμματα και ψηφία, οπότε αυτό δεν μπορεί να συμβεί με την Επιλογή 1. Μπορεί να συμβεί μόνο αν φτιάξατε μόνοι σας ένα secret `KEYSTORE_SET` με κωδικό που περιέχει `|`. Σε αυτή την περίπτωση, διαγράψτε το `KEYSTORE_SET` και καταχωρήστε αντί για αυτό τα ξεχωριστά secrets της [Επιλογής 2](#aaps-ci-option2).
