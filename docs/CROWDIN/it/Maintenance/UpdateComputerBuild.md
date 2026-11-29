# Aggiornamento con Android Studio

## Crea l'app tu stesso invece di scaricarla

**AAPS** non è disponibile per il download, a causa delle norme sui dispositivi medici. È legale creare l'app per uso personale, ma non devi dare una copia ad altri! Per i dettagli vedi la [pagina delle Domande frequenti (FAQ)](../UsefulLinks/FAQ.md).

```{note}
Se vuoi fare la build di **AAPS** su un nuovo computer: copia il file di backup del tuo keystore sul nuovo computer. Poi segui la [procedura iniziale per creare **AAPS**](../SettingUpAaps/BuildingAaps.md) al posto di questa guida. L'unica differenza è che, invece di creare un nuovo keystore, puoi selezionare quello che hai copiato sul nuovo computer.
```

## Panoramica dell'aggiornamento a una nuova versione di AAPS con Android Studio

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

Se hai problemi, consulta la pagina separata di [risoluzione problemi di Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md).

### Esporta le tue impostazioni

Esporta le impostazioni dalla versione di **AAPS** che hai sul telefono. Forse non ti servirà, ma meglio essere prudenti.

Se non ricordi come fare, vedi la pagina [Creare e ripristinare i backup](ExportImportSettings.md).

### Controlla la versione di Android Studio

La versione minima richiesta è descritta nelle [istruzioni per la creazione](#Building-APK-recommended-specification-of-computer-for-building-apk-file). Se la tua versione è più vecchia, [aggiorna prima Android Studio](#Building-APK-install-android-studio)!

(Update-to-new-version-update-your-local-copy)=
### Aggiorna la tua copia locale

* Apri il tuo progetto AAPS esistente con Android Studio. Forse devi selezionare il tuo progetto. Fai clic (doppio clic) sul progetto AAPS.

  ![Android Studio - Seleziona progetto](../images/update/01_ProjectSelection.png)

* Nella barra dei menu di Android Studio, seleziona Git -> Fetch

   ![Menu di Android Studio - Git - Fetch](../images/update/02_GitFetch.png)

* In basso a destra vedrai un messaggio che dice che il Fetch è riuscito.

   ![Menu di Android Studio - Git - Fetch riuscito](../images/update/03_GitFetchSuccessful.png)

* Nella barra dei menu, seleziona ora Git -> Pull

   ![Menu di Android Studio - Git - Pull](../images/update/04_GitPull.png)

* Lascia tutte le opzioni come sono (origin/master) e seleziona Pull

   ![Android Studio - Finestra di Git - Pull](../images/update/05_GitPullOptions.png)

* Aspetta che il download finisca: vedrai le informazioni nella barra in basso. Quando ha finito, vedrai un messaggio di successo.

  ```{note}
  I file aggiornati possono essere diversi! Questo non indica un problema.
  ```

   ![Android Studio - Pull riuscito](../images/update/06_GitPullSuccess.png)

* Gradle Sync scaricherà alcune dipendenze. Aspetta che finisca.

  ![Android Studio - Gradle Sync](../images/studioSetup/40_BackgroundTasks.png)

### Controlla la versione di JVM

Questo controllo è particolarmente utile se hai già creato una versione precedente di **AAPS** sullo stesso computer.

Nelle [istruzioni per la creazione](#Building-APK-recommended-specification-of-computer-for-building-apk-file) trova la versione di JVM richiesta, che corrisponde alla versione di **AAPS** che stai creando ora. Poi segui i passaggi descritti in [JVM di Gradle incompatibile](#incompatible-gradle-jvm) per assicurarti di usare la versione corretta.

(Update-to-new-version-build-the-signed-apk)=
### Crea l'APK firmato

Il tuo codice sorgente ora è l'ultima versione rilasciata e hai controllato tutti i prerequisiti. È ora di creare l'apk firmato, come descritto nella [sezione sulla creazione dell'apk firmato](#Building-APK-generate-signed-apk).

(Update-to-new-version-transfer-and-install)=

### Trasferisci e installa l'APK
Devi trasferire l'apk sul telefono per poterlo installare.

```{note}
Se hai completato la build con lo stesso keystore già usato in Android Studio, non devi rimuovere l'app esistente dal telefono. Quando installi l'apk, segui le indicazioni per installare gli aggiornamenti.
In altri casi, per esempio se hai creato un nuovo keystore in Android Studio per l'apk firmato, devi eliminare la vecchia app prima di installare l'apk. **Esporta le tue impostazioni!**
```

Segui le istruzioni per [trasferire e installare AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md). Dove è in vigore la [verifica degli sviluppatori Android](#android-developer-verification) di Google (da settembre 2026, a seconda del tuo paese), installa con [ADB](#android-developer-verification-adb) invece di toccare il file APK.

Continua [qui](#Update-to-new-version-check-aaps-version-on-phone).

(update-computer-build-troubleshooting)=

## Risoluzione problemi

Se qualcosa va storto, niente panico.

Respira!

Poi controlla se il tuo problema è già descritto nella pagina separata [Risoluzione problemi di Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md).

Se hai bisogno di altro aiuto, chiedi agli altri utenti di **AAPS** su [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) o su [Discord](https://discord.gg/4fQUWHZ4Mw).