<!-- Android Studio Build, FKA Computer Build. Preserve filenames to avoid breaking URLs. -->

# Build con Android Studio

Questo è il metodo tradizionale per fare la build dell'app AAPS.

Puoi creare l'app senza computer con il metodo [Build da browser](./BrowserBuild.md).

## Crea l'app tu stesso invece di scaricarla

**L'app AAPS (un file apk) non è disponibile per il download, a causa delle norme sui dispositivi medici. È legale creare l'app per uso personale, ma non devi dare una copia ad altri!**

Per i dettagli vedi la [pagina delle Domande frequenti (FAQ)](../UsefulLinks/FAQ.md).

---

(Building-APK-recommended-specification-of-computer-for-building-apk-file)=
## Requisiti del computer e del software per fare la build di AAPS

* Per creare l'apk può servire una versione specifica di **[Android Studio](https://developer.android.com/studio/)**. Vedi la tabella qui sotto:

| Versione AAPS           | Versione di<br/>Android Studio<br/>consigliata | Versione di<br/>Android Studio<br/>alternativa | Gradle | JVM |
| ----------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ------ |:--- |
| 2.6.2                   | 3.6.1                                                      |                                                            | 5.6.4  | 11  |
| 2.8.2.1                 | 4.1.1                                                      |                                                            | 6.1.1  | 13  |
| [3.1.0.3](#version3100) | 2020.3.1                                                   | testato fino a Quail 4                                     | 7.3.3  | 17  |
| [3.2.0.4](#version3204) | Hedgehog (2023.1.1)                                        | testato fino a Quail 4                                     | 8.2    | 17  |
| [3.3.1.3](#version3300) | Ladybug Feature Drop (2024.2.2)                            | testato fino a Quail 4                                     | 8.10   | 21  |
| [3.3.2](#version3300)   | Meerkat (2024.3.1)                                         | testato fino a Quail 4                                     | 8.11.1 | 21  |
| [3.3.2.1](#version3321) | Narwhal (2025.1.2)                                         | testato fino a Quail 4                                     | 8.13   | 21  |
| [3.4.2.6](#version3426) | Panda 2 (2025.3.2)                                         | testato fino a Quail 4                                     | 9      | 21  |
| [4.0.0](#version400)    | Rabbit 2 (2026.2.2)                                        | Rabbit 2 (2026.2.2)                                        | 9.8    | 21  |
| [4.0.1](#version401)    | Rabbit 2 (2026.2.2)                                        | Ultima                                                     | 9.9    | 21  |

La "versione consigliata" include già la versione corretta di JVM. La versione consigliata è anche la versione minima che puoi usare per creare **AAPS**. **NON** potrai creare AAPS con una versione più vecchia di quella "consigliata". Se usi una versione diversa, potresti avere problemi legati alla versione di JVM. Per aiuto con questi problemi, vedi la pagina [Risoluzione problemi di Android Studio](#troubleshooting_androidstudio-uncommitted-changes). Se la tua versione di Android Studio non è nella tabella, devi prima aggiornarla.

La versione di Gradle è legata al codice sorgente: scaricando o aggiornando il codice sorgente ottieni sempre la versione corretta di Gradle. È indicata qui solo come riferimento, non devi fare nulla.

* I [sistemi Windows a 32 bit](#troubleshooting_androidstudio-unable-to-start-daemon-process) non sono supportati da Android Studio. Ricorda che sono obbligatori sia una **CPU a 64 bit sia un sistema operativo a 64 bit.** Se il tuo sistema NON soddisfa questa condizione, devi cambiare l'hardware o il software interessato, oppure tutto il sistema.

<table class="tg">
<tbody>
  <tr>
    <th class="tg-baqh">Sistema operativo (solo 64 bit)</th>
    <td class="tg-baqh">Windows 10 o successivo</td>
    <td class="tg-baqh">macOS 12 o successivo</td>
    <td class="tg-baqh">Qualsiasi distribuzione Linux che supporti Gnome, KDE o Unity DE;&nbsp;&nbsp;GNU C Library (glibc) 2.31 o successiva</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">CPU (solo 64 bit)</th>
    <td class="tg-baqh">CPU x86_64 del 2017 o più recente (Intel Core i5 di 8ª generazione, AMD Ryzen o più recenti) con <a href="https://developer.android.com/studio/install" target="_blank" rel="noopener noreferrer">supporto alla virtualizzazione</a> (Intel VT-x o AMD-V) attivato nel BIOS</td>
    <td class="tg-baqh">Apple Silicon (M1 o più recente), oppure Intel Core di 6ª generazione o più recente (il supporto ai Mac Intel sta finendo)</td>
    <td class="tg-baqh">CPU x86_64 del 2017 o più recente (Intel Core i5 di 8ª generazione, AMD Ryzen o più recenti) con supporto alla virtualizzazione (Intel VT-x o AMD-V) attivato nel BIOS</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">RAM</th>
    <td class="tg-baqh" colspan="3"><p align="center">16GB o più (8GB è il minimo assoluto per il solo Android Studio, si consigliano 32GB)</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Disco</th>
    <td class="tg-baqh" colspan="3"><p align="center">Almeno 32GB di spazio libero. È consigliato un SSD.</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Risoluzione</th>
    <td class="tg-baqh" colspan="3"><p align="center">1280 x 800 minimo (consigliato 1920 x 1080)<br></td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Internet</th>
    <td class="tg-baqh" colspan="3"><p align="center">Banda larga</td>
  </tr>
</tbody>
</table>

**Ti consigliamo caldamente (ma non è obbligatorio) di usare un SSD (Solid State Disk) invece di un HDD (Hard Disk Drive), perché la creazione dell'apk di AAPS richiede meno tempo.** Puoi comunque usare un HDD per creare l'apk di **AAPS**. Se lo fai, la build può richiedere molto tempo, ma una volta avviata puoi lasciarla andare senza controllarla.

## Aiuto e supporto durante la build

Se hai difficoltà durante la build dell'app **AAPS**, c'è una sezione dedicata, [**Risoluzione problemi di Android Studio**](../GettingHelp/TroubleshootingAndroidStudio.md): consultala prima di tutto.

Se pensi che qualcosa nelle istruzioni di creazione sia sbagliato, mancante o poco chiaro, o se hai ancora difficoltà, chiedi agli altri utenti di **AAPS** nel gruppo [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) o su [Discord](https://discord.gg/4fQUWHZ4Mw). Se vuoi cambiare qualcosa tu stesso (aggiornare gli screenshot _ecc._), invia una [pull request (PR)](../SupportingAaps/HowToEditTheDocs.md).

## Guida passo passo per fare la build dell'app AAPS

```{admonition} WARNING
:class: warning
Se hai già fatto la build di AAPS in passato, non devi rifare tutti i passi che seguono.
Vai direttamente alla [guida all'aggiornamento](../Maintenance/UpdateToNewVersion.md)!
```

```{contents} The overall steps for building the **AAPS** apk file
:depth: 1
:local: true
```

In questa guida trovi schermate _di esempio_ della build del file apk di **AAPS**. **Android Studio**, il programma che usiamo per fare la build dell'apk di **AAPS**, viene aggiornato spesso. Perciò queste schermate possono essere diverse dalla tua installazione, ma dovresti riuscire a seguirle lo stesso.

Poiché **Android Studio** gira su Windows, Mac OS X e Linux, i passi possono avere piccole differenze tra le varie piattaforme.

(install-git-if-you-dont-have-it)=
### Installare Git

```{admonition} Why Git? 
:class: dropdown

Git è noto come "_sistema di controllo di versione_" (VCS).\
Git è un programma che ti permette di tenere traccia delle modifiche al codice e di collaborare con altre persone. Userai Git per copiare il codice sorgente di **AAPS** dal sito GitHub al tuo computer. Poi userai Android Studio sul tuo computer per fare la build dell'applicazione (apk) **AAPS**. 
```

(BuildingAaps-steps-for-installing-git)=
#### Passi per installare Git

1.  Controlla di non avere già installato **Git**. Puoi farlo scrivendo “git” nella barra di ricerca di Windows: se vedi **“Git bash”** o un'altra voce di Git, è già installato e puoi passare direttamente a [installare Android Studio](#Building-APK-install-android-studio):


![Git_installed](../images/Building-the-App/001_check_git_installed.png)

2. Se Git non è installato, scarica e installa l'ultima versione per il tuo sistema dalla sezione "Download" [**qui**](https://git-scm.com/downloads). Va bene qualsiasi versione recente di Git: scegli la versione giusta per il tuo sistema, Mac, Windows o Linux.

**Nota per gli utenti Mac:** la pagina web di Git ti guida anche a installare un programma in più, chiamato "homebrew", che aiuta l'installazione. Se installi Git con homebrew, non serve cambiare nessuna preferenza.

(Make_a_note_of_Git_path)=

* Durante l'installazione, quando ti viene chiesto di "selezionare la cartella di destinazione", annota _dove_ viene installato Git (il "**percorso di installazione**"): ti servirà controllarlo nel passo successivo. Sarà qualcosa di simile a "C:\Program Files\Git\cmd\git.exe"

*  Durante i vari passi dell'installazione di Git, accetta semplicemente tutte le opzioni predefinite.

*  Se dopo l'installazione hai dimenticato di annotare dove è stato installato Git, puoi trovarlo così: scrivi "git" nella barra di ricerca del PC, fai clic con il tasto destro su "Git bash", seleziona "Apri percorso file" e passa con il mouse sopra l'icona "Git bash": vedrai dove è installato.

* Riavvia il computer prima del passo successivo.

(Building-APK-install-android-studio)=
### Installare Android Studio

- **Per tutti i passi seguenti devi restare sempre online, perché Android Studio scarica vari aggiornamenti**

```{admonition} What is Android Studio?
:class: dropdown
Android Studio è un programma che gira sul tuo computer. Ti permette di scaricare il codice sorgente da internet (usando Git) e di fare la build di app per smartphone (e smartwatch). Se fai la build di un'app nuova o aggiornata sul PC con Android Studio, non puoi "rovinare" una versione di **AAPS** già in funzione su uno smartphone: sono due processi completamente separati. 
```

Una delle cose più importanti quando installi Android Studio è **avere pazienza!** Durante l'installazione e la configurazione, Android Studio scarica molti file e ci vuole tempo.

```{admonition} Different UI
:class: warning
Nota importante: Android Studio ha cambiato la sua interfaccia nelle ultime versioni. Questa guida mostra i passi con la *nuova interfaccia*. Le schermate sono state fatte con "Ladybug", quindi le versioni più recenti possono avere un aspetto leggermente diverso. Se usi ancora la vecchia interfaccia, cambia prima Android Studio e passa alla nuova interfaccia seguendo [queste istruzioni](#computerbuild-NewUI).
```

La versione di Android Studio è molto importante. Vedi le [istruzioni qui sopra](#Building-APK-recommended-specification-of-computer-for-building-apk-file) per scegliere la versione giusta di Android Studio.

Scarica la [versione attuale di Android Studio](https://developer.android.com/studio) oppure una versione precedente dagli [**Archives**](https://developer.android.com/studio/archive) (archivio) e accetta i contratti di download.

![DownloadAndroidStudio](../images/Building-the-App/010_DownloadLadybug.png)

Quando il download è finito, avvia l'applicazione scaricata per installarla sul computer. Potresti dover accettare/confermare alcuni avvisi di Windows sulle app scaricate!

Installa Android Studio facendo clic su "Next" (avanti), come mostrato nelle schermate seguenti. **Non** devi cambiare nessuna impostazione!

![Welcome_to_Android_Studio_Setup](../images/Building-the-App/011_InstallLadybug.png)

Se vuoi risparmiare spazio sul disco, puoi togliere la spunta ad Android Virtual Device: non serve per fare la build di **AAPS**.

![Choose_components](../images/Building-the-App/012_InstallLadybug.png)

![Configuration_Settings](../images/Building-the-App/013_InstallLadybug.png)

Ora fai clic su "Install" (installa):

![Choose_start_Menu_Folder](../images/Building-the-App/014_InstallLadybug.png)

Quando ha finito, premi "Next" (avanti)

![Installation_Complete](../images/Building-the-App/015_InstallLadybug.png)

Nell'ultimo passaggio, clicca su "Finish" (fine) per avviare Android Studio per la prima volta.

![Completing_Android_Studio_Setup](../images/Building-the-App/016_InstallLadybug.png)

Ti verrà chiesto se vuoi aiutare a migliorare Android Studio. Scegli l'opzione che preferisci: non cambia nulla per i passi successivi.

![Help_improve_Android_Studio](../images/Building-the-App/020_ImproveAS.png)

La schermata di benvenuto ti accoglie nell'installazione di Android Studio. Premi "Next" (avanti).

![Benvenuto](../images/Building-the-App/022_WelcomeAndroidStudioInstallation.png)

Seleziona "Standard" come tipo di installazione.

![Install_Type](../images/Building-the-App/023_DefaultInstallation.png)

Controlla le impostazioni facendo di nuovo clic su "Next" (avanti).

![Verify_Settings](../images/Building-the-App/024_DefaultInstallation.png)

Ora devi accettare i contratti di licenza. A sinistra ci sono due sezioni (1 + 3): selezionale una dopo l'altra e per ognuna seleziona "Accept" (accetta) (2 + 4) a destra.

Poi puoi fare clic sul pulsante "Finish" (fine) (5).

![License_Agreement](../images/Building-the-App/025_LicenseAgreement.png)

Ora verranno scaricati e installati alcuni pacchetti Android. Abbi pazienza e aspetta.

Quando ha finito, vedrai la schermata seguente, dove puoi selezionare di nuovo "Finish" (fine).

![Downloading_Components](../images/Building-the-App/026_DownloadFinished.png)

Ora vedrai la schermata di benvenuto di Android Studio.

![Welcome_to_Android_Studio](../images/Building-the-App/031_WelcomeAndroidStudio.png)


(Building-APK-download-AAPS-code)=
### Scaricare il codice di AAPS

```{admonition} Why can it take a long time to download the AAPS code?
:class: dropdown

La prima volta che scarichi **AAPS**, Android Studio si collega tramite internet al sito GitHub per scaricare il codice sorgente di **AAPS**. Ci vuole circa 1 minuto. 

Poi Android Studio usa **Gradle** (uno strumento di sviluppo per app Android) per individuare gli altri componenti necessari per la build sul tuo computer. 
```

Nella schermata di benvenuto di Android Studio, controlla che a sinistra sia evidenziato "**Projects**" (1).

Poi fai clic su "**Clone Repository**" (2) a destra:

![Get_from_VCS](../images/Building-the-App/032_GetVCS.png)

Ora diciamo ad Android Studio da dove prendere il codice:

![Get from Version Control](../images/Building-the-App/033_CloneGit.png)

* A sinistra deve essere selezionato (di default) "Repository URL" (1).
* Come controllo di versione deve essere selezionato (di default) "Git" (2).
* Ora copia questo URL:
    ```
    https://github.com/nightscout/AndroidAPS.git
    ```
    e incollalo nella casella di testo URL (3).

* Controlla che la cartella (predefinita) dove salvare il codice clonato non esista già sul tuo computer (4). Puoi cambiarla con un'altra cartella, ma ricordati dove l'hai salvato!
* Ora fai clic sul pulsante "Clone" (clona) (5).

```{admonition} INFORMATION
:class: note
Annota la cartella. È qui che viene salvato il tuo codice sorgente!
```

Ora vedrai una schermata che ti dice che il repository viene clonato:

![cloning_repository](../images/Building-the-App/034_CloningProgress.png)

A un certo punto Android Studio si chiude e si riavvia. Potrebbe esserti chiesto se vuoi fidarti del progetto. Fai clic su "Trust project" (fidati del progetto):

  ![Trust project](../images/Building-the-App/035_TrustProject.png)


Solo per gli utenti Windows: se il firewall chiede l'autorizzazione, consenti l'accesso:

 ![Firewall permission java](../images/Building-the-App/AndroidStudio361_18.png)

Quando il repository è stato clonato, Android Studio apre il progetto clonato.

(computerbuild-NewUI)=
```{admonition} New UI
:class: note
Android Studio ha cambiato da poco la sua interfaccia. Le nuove installazioni di Android Studio usano di default la nuova interfaccia (new UI)!

Solo se il tuo Android Studio ha un aspetto diverso, potresti dover passare alla nuova interfaccia:
Fai clic sul menu hamburger in alto a sinistra, poi seleziona **Settings** (o **Preferences** sui computer Apple).
In **Appearance & Behavior**, vai su **New UI** e spunta **Enable new UI**. Poi riavvia Android Studio per iniziare a usarla.

Se non trovi l'opzione **New UI**, non preoccuparti: la stai già usando!
```


Quando Android Studio si è aperto, aspetta con pazienza (può volerci qualche minuto) e, soprattutto, **non** aggiornare il progetto come suggerito nel pop-up.

Android Studio avvia da solo una "Gradle project sync" (sincronizzazione del progetto Gradle), che richiede un paio di minuti. Puoi vederla (ancora) in corso:

![AS_download_dependencies](../images/Building-the-App/036_GradleSyncing.png)

```{admonition} NEVER UPDATE GRADLE!
:class: warning

Android Studio potrebbe consigliarti di aggiornare il sistema gradle. **Non aggiornare mai gradle!** Ti causerebbe difficoltà.
```

Solo sui computer Windows: potresti ricevere una notifica su Windows Defender in esecuzione. Fai clic su **Automatically** (automaticamente) e conferma: la build sarà più veloce!

![Windows Defender](../images/Building-the-App/037_WindowsDefender.png)


Puoi lasciare la sincronizzazione Gradle in corso e seguire già i passi successivi.

(Building-APK-set-git-path-in-preferences)=
### Impostare il percorso di Git nelle preferenze di Android Studio

Ora diciamo ad Android Studio dove trovare Git, che hai installato [prima](#install-git-if-you-dont-have-it).

* Solo per gli utenti Windows: assicurati di aver riavviato il computer dopo aver [installato Git](#install-git-if-you-dont-have-it). Se non l'hai fatto, riavvia ora e apri di nuovo Android Studio

In alto a sinistra in **Android Studio**, apri il menu hamburger e vai su **File** > **Settings** (su Windows) oppure **Android Studio** > **Preferences** (su Mac). Si apre la finestra seguente: fai clic per espandere il menu a tendina **Version Control** (1) e seleziona **Git** (2)

![Version_control_Git](../images/Building-the-App/038_SettingsGit.png)

Controlla se **Android Studio** riesce a trovare da solo il **Path to Git executable** (percorso dell'eseguibile di Git) corretto, cliccando il pulsante "Test" (1):

![Git Executable](../images/Building-the-App/039_GitTest.png)


Se l'impostazione automatica riesce, accanto al percorso viene mostrata la versione attuale di **Git**.

   ![Git_version_displayed](../images/Building-the-App/039_GitTestSuccess.png)


Se **git.exe** non viene trovato in automatico, o se facendo clic su "Test" compare un errore, puoi
* inserisci a mano il percorso che hai annotato [prima](#BuildingAaps-steps-for-installing-git), oppure
* fai clic sull'icona della cartella (1) e vai a mano nella cartella dove **git.exe** è stato installato [prima](#BuildingAaps-steps-for-installing-git)
* Controlla le tue impostazioni con il pulsante **Test**!

  ![Git not found](../images/Building-the-App/039_GitTestError.png)

(Building-APK-generate-signed-apk)=
### Fare la build dell'APK "firmato" di AAPS

```{admonition} Why does the AAPS app need to be "signed"?
:class: dropdown

Android richiede che ogni app sia _firmata_, per garantire che in seguito possa essere aggiornata solo dalla stessa fonte fidata che ha rilasciato l'app originale. Per maggiori informazioni su questo argomento, segui [questo link](https://developer.android.com/studio/publish/app-signing.html#generate-key). 

Per i nostri scopi, significa solo che generiamo un file di firma, o "keystore", e lo usiamo quando facciamo la build dell'app **AAPS**.
```


**Importante: prima di continuare, assicurati che la sincronizzazione di gradle sia finita con successo!**


Fai clic sul menu ad hamburger in alto a sinistra per aprire la barra dei menu. Seleziona **Build** (1), poi seleziona **Generate Signed App Bundle / APK** (2)

![Build apk](../images/Building-the-App/040_GenerateSignedAPK.png)

Seleziona "APK" (1) invece di "Android App Bundle" e fai clic su "Next" (avanti) (2):

![APK instead of bundle](../images/Building-the-App/041_APK.png)

Nella schermata successiva, controlla che "Module" sia impostato su "AndroidAPS.app" (1). La parte prima di ".app" è il nome della cartella in cui hai clonato il codice.

(Building-APK-wearapk)=
```{admonition} INFORMATION!
:class: note
Se vuoi creare l'apk per il tuo orologio, ora devi selezionare AndroidAPS.wear!
```
![Create_key_store](../images/Building-the-App/042_CreateNewKey.png)

Fai clic su "Create new..." (crea nuovo) (2) per iniziare a creare il tuo keystore.

```{admonition} INFORMATION!
:class: note
Devi creare il keystore una sola volta.
Se hai già fatto la build di AAPS in passato, NON creare un nuovo keystore: seleziona quello che hai già e inserisci le sue password!
```

**_Nota:_** il keystore è un file in cui sono salvate le informazioni per firmare l'app. È cifrato e le informazioni sono protette da password.

![Create key store](../images/Building-the-App/043_Keystore.png)

* Fai clic sul simbolo della "cartella" (1) per scegliere sul computer un percorso per il tuo keystore.

  **Non** usare la cartella dove hai salvato il codice sorgente, ma una cartella che trasferiresti anche su un nuovo computer.

```{admonition} WARNING!
:class: warning
Annota per te dove è salvato il tuo keystore. Ti servirà quando farai la build del prossimo aggiornamento di AAPS!
```

* Ora scegli una password semplice (e annotala), inseriscila nel campo della password (2) e confermala (2).

  Le password del keystore e della chiave non devono essere complicate. Se in futuro perdi la password, vedi [Reinstallare AAPS con un nuovo keystore](#reinstall-aaps).

```{warning}
**Evita i caratteri speciali nelle password.** Per le password del keystore e della chiave usa solo lettere e cifre. In particolare, non usare `$`, un apice inverso (backtick), `"` o `\`. Se in seguito passi alla [Build da browser](#aaps-ci-option2) e riusi questo keystore, questi caratteri possono far fallire il passo della firma: vedi [Build da browser: risoluzione problemi](#aaps-ci-password-special-characters).
```

* L'alias predefinito (3) della chiave è "key0": lascialo così.

* Ora ti serve una password per la chiave. Per semplicità, se vuoi, puoi usare la stessa password che hai usato sopra per il keystore. Inserisci una password (4) e confermala.

```{admonition} WARNING!
:class: warning
Annota queste password! Ti serviranno quando farai la build del prossimo aggiornamento di AAPS!
```

* La validità è di 25 anni di default: lasciala così.

* Inserisci nome e cognome (5). Non serve aggiungere altre informazioni, ma puoi farlo se vuoi (6-7).

* Fai clic su "OK" (8) per continuare:


Nella pagina **Generate signed App Bundle or APK** ora viene mostrato il percorso del tuo keystore. Ora inserisci di nuovo Key Store password (password del keystore) (1) e Key password (password della chiave) (2) e spunta la casella (3) per ricordare le password, così non dovrai inserirle di nuovo la prossima volta che fai la build dell'apk (cioè quando aggiorni a una nuova versione di AAPS). Fai clic su "Next" (avanti) (4):

![Remember passwords](../images/Building-the-App/044_RememberPwd.png)


Nella schermata successiva, seleziona la build variant "fullRelease" (1) e fai clic su "Create" (3). Ricorda la cartella di destinazione mostrata in (2): più tardi troverai lì il tuo file apk!

   ![Select build variant](../images/Building-the-App/045_BuildPath.png)

Ora Android Studio fa la build dell'apk di **AAPS**. In basso a destra comparirà "Gradle Build running" (2). Il processo richiede un po' di tempo, in base al tuo computer e alla tua connessione internet: **abbi pazienza!** Se vuoi seguire l'avanzamento della build, fai clic sul piccolo martello "build" (1) in basso in Android Studio:

![Gradle Running](../images/Building-the-App/046_BuildRunning.png)

Ora puoi seguire l'avanzamento della build:

![Android_Studio_building](../images/Building-the-App/047_BuildDetails.png)

Quando la build è finita, Android Studio mostra il messaggio "BUILD SUCCESSFUL". Potresti vedere una notifica a comparsa: puoi fare clic su di essa e selezionare "locate" (trova). Se non l'hai notata, fai clic sull'icona delle notifiche (1) per aprire le Notifications, poi su **locate** (2):

![Build finished](../images/Building-the-App/049_ReopenNotification.png)

**_Se la build non è riuscita, vai alla [sezione Risoluzione problemi di Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)._**

Nel riquadro Notifications (notifiche) fai clic sul link blu "locate" (trova):

![Locate build](../images/Building-the-App/048_BuildFinished.png) Si apre il tuo file manager e ti mostra il file apk che hai appena creato.

   ![File location apk](../images/Building-the-App/050_LocateAPK.png)

Congratulazioni! Ora che hai creato il file apk di **AAPS**, nella prossima sezione della documentazione lo trasferirai sul tuo smartphone.

```{tip}
Se pensi di voler usare in futuro uno smartwatch Android Wear, questo è il momento migliore per fare la build dell'app AAPS Wear, così sarà sicuramente sincronizzata con il tuo apk di AAPS.
```

Passa alla fase successiva: [Trasferire e installare **AAPS** sul telefono](../SettingUpAaps/TransferringAndInstallingAaps.md).



