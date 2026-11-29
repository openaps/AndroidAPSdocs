(troubleshooting_androidstudio-troubleshooting-android-studio)=

# Risoluzione problemi di Android Studio

```{contents} List of common issues
:depth: 2
:local: true
```

(troubleshooting_androidstudio-lost-keystore)=
## Keystore perso
Se hai perso il keystore o la sua password, un apk firmato con un nuovo keystore non può aggiornare il tuo **AAPS** attuale: devi disinstallarlo e installarlo di nuovo. Vedi [Reinstallare AAPS con un nuovo keystore](#reinstall-aaps).

## Sincronizzazione Gradle fallita (Gradle Sync failed)
La sincronizzazione di Gradle può fallire per vari motivi. Quando ricevi il messaggio 'gradle sync failed', apri la scheda "Build" (1) in basso in Android Studio e controlla quale messaggio di errore (2) viene mostrato.

![Gradle fallito](../images/studioTroubleshooting/07_GradleSyncFailed2.png)

```{contents} Likely reasons for gradle sync failures are:
:depth: 1
:local: true
```

*Importante*: Dopo aver seguito le istruzioni per il tuo problema specifico, devi avviare di nuovo la [sincronizzazione di Gradle](#gradle-resync).

(troubleshooting_androidstudio-uncommitted-changes)=
### Modifiche non committate (Uncommitted changes)

Se ricevi un messaggio di errore come questo:

![Gradle Uncommitted Changes](../images/studioTroubleshooting/02_GradleUncommitedChanges.png)

```
Build file 'C:\Data\50-Android\AndroidAPS\app\build.gradle.kts' line: 243

There are uncommitted changes.
Clona di nuovo i sorgenti come descritto nel wiki e non permettere l'aggiornamento di gradle
```

#### Passo 1 - Controlla l'installazione di git
  * Apri la scheda del terminale (1) in basso in Android Studio, copia il testo seguente e incollalo o scrivilo nel terminale (2).
    ```
    git --version
    ```

    ![Versione di Git in Gradle](../images/studioTroubleshooting/03_GitVersion.png)

    Nota: tra Git e version ci sono uno spazio e due trattini!

  * Devi ricevere un messaggio che indica quale versione di Git è installata, come vedi nello screenshot qui sopra. In questo caso vai al [Passo 2](#troubleshooting-android-studio-check-for-uncommitted-changes).

  * Se ricevi un messaggio che dice
    ```
    Git: command not found
    ```
    la tua installazione di Git non è corretta.

  * [Controlla l'installazione di git](#BuildingAaps-steps-for-installing-git)

  * Se usi Windows e Git è appena stato installato, riavvia il computer per rendere Git disponibile a livello globale dopo l'installazione

  * Se Git è installato, hai riavviato (se usi Windows) e Git non si trova ancora:

  * Cerca sul computer un file "git.exe".

    Annota la cartella in cui è salvato.

  * Vai alle variabili d'ambiente di Windows, seleziona la variabile "PATH" e fai clic su modifica. Aggiungi la cartella in cui hai trovato la tua installazione di Git.

  * Salva e chiudi.

  * Riavvia Android Studio.

(troubleshooting-android-studio-check-for-uncommitted-changes)=
#### Passo 2: Controlla se ci sono modifiche non committate.

  * In Android Studio apri la scheda 'Commit' (1) sul lato sinistro. ![Scheda Commit: modifiche non committate](../images/studioTroubleshooting/04_CommitTabWithChanges.png)
  * Puoi vedere "Changes" (chiamato "Default changeset" nelle versioni più vecchie di Android Studio) (2) oppure "Unversioned Files" (3):

    * Per "Changes", probabilmente hai aggiornato 'Gradle' o hai cambiato per errore il contenuto di qualche file.

    * Clicca con il tasto destro su "Changes" e seleziona "Rollback…" (1)

      ![Scheda Commit: annullamento delle modifiche (Rollback)](../images/studioTroubleshooting/05_CommitTabRollback.png)

    * I file vengono scaricati di nuovo dal server Git. Se nella scheda Commit non ci sono altre modifiche, vai al [Passo 3](#gradle-resync).

  * Se vedi "Unversioned Files", forse hai salvato per errore dei file nella cartella del codice sorgente. Forse sono file importanti, come il tuo file keystore, che va spostato altrove. Se non sai cosa sono quei file e non li hai creati tu, puoi eliminarli.

    * Con il normale file explorer del computer sposta o taglia e incolla quel file in un posto sicuro.

    * Torna ad Android Studio e clicca il pulsante Refresh (4) nella scheda Commit, per controllare che il file non sia più nella cartella di **AAPS**.

      Se nella scheda Commit non ci sono altre modifiche, vai al [Passo 3](#gradle-resync).


#### Passo 3: Risincronizza Gradle (di nuovo)

Segui le istruzioni di [Risincronizzazione di Gradle](#gradle-resync).

### Git Pull Failed - Please tell me who you are

Se vedi questo messaggio, Git ti chiede di identificarti.

![Identificazione in Git](../images/studioTroubleshooting/164_Git_Identify.png)

Apri il terminale e scrivi questi due comandi, uno dopo l'altro.

```
git config --global user.name "Your name here"
git config --global user.email your.email@here.com
```

Il tuo nome va scritto tra virgolette.

![Correzione dell'identificazione in Git](../images/studioTroubleshooting/164_Git_Identify2.png)

(troubleshooting_androidstudio-android-gradle-plugin-requires-java-11-to-run)=

(incompatible-gradle-jvm)=
### Gradle JVM incompatibile

![Gradle JVM incompatibile](../images/studioTroubleshooting/160_InkompatibelAndroidGradleJVM.png)

```
Your build is currently configured to use incompatible Java 21.0.3 and Gradle 8.2.
Cannot sync the project.

We recommend upgrading to Gradle version 8.9.

The minimum compatible Gradle version is 8.5.

The maximum compatible Gradle JVM version is 19.
```

Oppure:

```
Cause: error: invalid source release: 21
```

Se ricevi il messaggio di errore qui sopra, devi scaricare una versione corretta di JVM prima di provare di nuovo la build:

1.  Controlla nella [tabella dei requisiti](#Building-APK-recommended-specification-of-computer-for-building-apk-file) quale versione di JVM serve per la versione di **AAPS** che stai creando e annotala.

2. Apri la vista Gradle cliccando sull'elefante (1) sul lato destro di Android Studio, apri le impostazioni (2) e seleziona **Gradle Settings** (3):

![Apri le impostazioni di Gradle (Gradle Settings)](../images/studioTroubleshooting/161_GradleSettings.png)

3.  Nel campo **Gradle JDK** controlla se è selezionata la versione giusta (1). Se non lo è, clicca sul campo e guarda se è già disponibile nell'elenco. Nell'esempio qui sotto JVM 21 si chiama "jbr-21". Se la trovi, selezionala e hai finito. Se non è disponibile, seleziona **Download JDK** (2).


![Seleziona Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)

4. In Version (1) seleziona il JDK richiesto dalla tua versione di **AAPS** (quello che hai annotato quando hai controllato la tabella dei requisiti). In Vendor (2) seleziona un Vendor qualsiasi. Location (3): non cambiarla. Clicca **Download** (4).

![Seleziona JDK 17](../images/studioTroubleshooting/163_JDKSelection.png)

5.  Chiudi la finestra **Settings** con **OK**.
6. Ora devi riavviare la sincronizzazione di Gradle (Gradle Sync). Segui le istruzioni di [Risincronizzazione di Gradle](#gradle-resync).

(incompatible-version-of-android-gradle-plugin)=
### Versione incompatibile del plugin Android Gradle

  Se ricevi questo messaggio di errore

`The project is using an incompatible version (AGP x.x.x) of the Android Gradle plugin. Latest supported version is AGP x.x.x`

  ![Versione incompatibile del plugin Android Gradle](../images/studioTroubleshooting/15_InkompatibelAndroidGradlePlugin.png)

  Stai usando una versione obsoleta di Android Studio. Nel menu vai a Help > Check for updates e installa tutti gli aggiornamenti di Android Studio e dei suoi plugin che vengono trovati.

(troubleshooting_androidstudio-could-not-resolve-no-cached-version)=
### Could not resolve/No cached version

  Potresti ricevere questo messaggio di errore:

![Could not resolve... No cached version](../images/studioTroubleshooting/08_NoCachedVersion.png)

  * Sul lato destro, apri la scheda Gradle (1).

    Controlla che il pulsante indicato in (2) *NON* sia selezionato.

    ![Gradle Offline Mode](../images/studioTroubleshooting/10_GradleOfflineMode.png)

  * Ora devi avviare una [risincronizzazione di Gradle](#gradle-resync)

(troubleshooting_androidstudio-unable-to-start-daemon-process)=
### Unable to start daemon process

  Se vedi un messaggio di errore come quello qui sotto, probabilmente usi un sistema Windows 10 a 32 bit. Questo non è supportato da Android Studio 3.5.1 in poi e purtroppo gli sviluppatori di **AAPS** non possono farci niente!

  Su internet ci sono informazioni su come capire se hai un sistema operativo a 32 o a 64 bit, per esempio [questa](https://support.microsoft.com/en-us/windows/32-bit-and-64-bit-windows-frequently-asked-questions-c6ca9541-8dce-4d48-0415-94a3faa2e13d).

  ![Screenshot di Unable to start daemon process](../images/studioTroubleshooting/AndroidStudioWin10_32bitError.png)

(gradle-resync)=
### Risincronizzazione di Gradle

  Se vedi ancora il messaggio che la sincronizzazione di gradle è fallita, seleziona il link **Try again** (1). ![Modalità Gradle Sync Failed](../images/studioTroubleshooting/01_GradleSyncFailed.png)


  Se non vedi più il messaggio, puoi comunque avviarla a mano:

  * Apri la scheda Gradle (1) sul bordo destro di Android Studio.

    ![Ricarica di Gradle](../images/studioTroubleshooting/06_GradleResyncManually.png)

  * Clicca con il tasto destro su AAPS (2)

  * Clicca su "Reload Gradle Project" (3)

## Generate Signed APK generated successfully with 0 build variants

Quando generi l'apk firmato, potresti ricevere una notifica che dice che la generazione è riuscita ma sono state generate '0 build variants':

![APK generato con 0 build variants](../images/studioTroubleshooting/14_BuildWith0Variants.png)

È un falso avviso. Guarda la cartella che hai scelto come "Destination folder" per la generazione (passo [Generate Signed APK](#Building-APK-generate-signed-apk)): lì trovi l'apk generato!


## L'app è stata creata con avvisi del compilatore/kotlin

Se la build è stata completata con successo ma ricevi avvisi del compilatore o di kotlin (indicati da un punto esclamativo giallo o blu), puoi ignorarli.

 ![Gradle finished with warnings](../images/studioTroubleshooting/13_BuildWithWarnings.png)

Il tuo apk è stato creato con successo e puoi trasferirlo sul telefono!


## AAPS non riceve dati dal CGM

* Se usi l'app Dexcom G6 modificata (patched): questa app è obsoleta. Usa invece l'app [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).

* Se usi xDrip: identifica il ricevitore come descritto nella [pagina delle impostazioni di xDrip](#xdrip-identify-receiver).


## Apk non installato

![App del telefono non installata](../images/studioTroubleshooting/Update_AppNotInstalled.png)

* Controlla di aver trasferito il file "app-full-release.apk" sul tuo telefono.
* Questo errore di solito significa che il nuovo apk è firmato con un keystore diverso da quello del tuo **AAPS** installato. Se hai ancora il keystore precedente, selezionalo e crea di nuovo l'app. Altrimenti vedi [Reinstallare AAPS con un nuovo keystore](#reinstall-aaps).
* Se sul telefono compare "App not installed" (App non installata), segui questi passi:

1. [Esporta impostazioni](../Maintenance/ExportImportSettings.md) (nella versione di AAPS già installata sul telefono)
2. Disinstalla **AAPS** dal telefono.
3. Attiva la modalità aereo e spegni il Bluetooth.
4. Installa la nuova versione ("app-full-release.apk")
5. [Importa impostazioni](../Maintenance/ExportImportSettings.md)
6. Riaccendi il Bluetooth e disattiva la modalità aereo

## Apk installato ma versione vecchia

Se hai fatto la build dell'app con successo, l'hai trasferita sul telefono e installata con successo, ma il numero di versione resta lo stesso, forse hai dimenticato di [aggiornare la tua copia locale](#Update-to-new-version-update-your-local-copy)

## Nessuna delle soluzioni precedenti ha funzionato

Se nessuno dei consigli qui sopra ti ha aiutato, puoi provare a creare l'apk da zero:

1. [Esporta impostazioni](../Maintenance/ExportImportSettings.md) (nella versione di AAPS già installata sul telefono)

2. Tieni pronte la password della chiave (key password) e la password del keystore (key store password).

    Oppure usa semplicemente un nuovo keystore.

3. Crea l'apk da zero come descritto [qui](#Building-APK-download-AAPS-code).

4. Quando hai creato l'apk con successo, elimina l'apk esistente dal telefono, trasferisci il nuovo apk sul telefono e installalo.
5. [Importa impostazioni](../Maintenance/ExportImportSettings.md) di nuovo per ripristinare i tuoi obiettivi e le tue impostazioni.
6. Controlla le opzioni di ottimizzazione della batteria e disattivale di nuovo.

## Nel caso peggiore

Se quanto sopra non risolve il problema della build, puoi provare a disinstallare completamente Android Studio e ricreare tutto da zero.  Alcuni utenti hanno visto che così si risolve il problema della build.  Quando elimini Android Studio, non eliminare le impostazioni utente di Android e **assicurati di disinstallare tutti i file associati ad Android Studio.** Se non rimuovi completamente Android Studio con tutti i file nascosti, la disinstallazione può causare nuovi problemi invece di risolvere quelli esistenti. Le guide per la disinstallazione completa si trovano online, per esempio:

[https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10](https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10).

Installa Android Studio da zero come descritto [qui](#Building-APK-install-android-studio).
