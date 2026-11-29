# Aggiornamento ad AAPS 3.2.0.4

(update-aaps-3204)=

## Crea l'app tu stesso invece di scaricarla

**L'app AAPS (un file apk) non è disponibile per il download, a causa delle norme sui dispositivi medici. È legale creare l'app per uso personale, ma non devi dare una copia ad altri!**

Per i dettagli vedi la [pagina delle Domande frequenti (FAQ)](../UsefulLinks/FAQ.md).

## Specifiche del computer e del software per creare AAPS 3.2.0.4

* Per creare l'apk può servire una versione specifica di **[Android Studio](https://developer.android.com/studio/)**.

| Versione AAPS           | Versione di<br/>Android Studio<br/>consigliata | Versione di<br/>Android Studio<br/>alternativa | Gradle | JVM |
| ----------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ------ |:--- |
| [3.2.0.4](#version3204) | Hedgehog (2023.1.1)                                        | fino a Meerkat                                             | 8.2    | 17  |

La "versione consigliata" include già la versione corretta di JVM. La versione consigliata è anche la versione minima che puoi usare per creare **AAPS**. **NON** potrai creare AAPS con una versione più vecchia di quella "consigliata". Se usi una versione diversa, potresti avere problemi legati alla versione di JVM. Per risolvere questi problemi, vedi la pagina [Risoluzione problemi di Android Studio](#incompatible-gradle-jvm). Se la tua versione di Android Studio non è nella tabella, devi prima aggiornarla.

La versione di Gradle è legata al codice sorgente: scaricando o aggiornando il codice sorgente ottieni sempre la versione corretta di Gradle. È indicata qui solo come riferimento, non devi fare nulla.

* I [sistemi Windows a 32 bit](#troubleshooting_androidstudio-unable-to-start-daemon-process) non sono supportati da Android Studio. Ricorda che sono obbligatori sia una **CPU a 64 bit sia un sistema operativo a 64 bit.** Se il tuo sistema NON soddisfa questa condizione, devi cambiare l'hardware o il software interessato, oppure tutto il sistema.

<table class="tg">
<tbody>
  <tr>
    <th class="tg-baqh">Sistema operativo (solo 64 bit)</th>
    <td class="tg-baqh">Windows 8 o successivo</td>
    <td class="tg-baqh">Mac OS 10.14 o successivo</td>
    <td class="tg-baqh">Qualsiasi Linux che supporta Gnome, KDE o Unity DE;&nbsp;&nbsp;GNU C Library 2.31 o successiva</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">CPU (solo 64 bit)</th>
    <td class="tg-baqh">Architettura CPU x86_64; Intel Core di seconda generazione o più recente, oppure CPU AMD con supporto per <br><a href="https://developer.android.com/studio/run/emulator-acceleration#vm-windows" target="_blank" rel="noopener noreferrer"><span style="text-decoration:var(--devsite-link-text-decoration,none)">Windows Hypervisor</span></a></td>
    <td class="tg-baqh">Chip basati su ARM, oppure Intel Core di seconda generazione o più recente con supporto per <br><a href="https://developer.android.com/studio/run/emulator-acceleration#vm-mac" target="_blank" rel="noopener noreferrer"><span style="text-decoration:var(--devsite-link-text-decoration,none)">Hypervisor.Framework</span></a></td>
    <td class="tg-baqh">Architettura CPU x86_64; Intel Core di seconda generazione o più recente, oppure processore AMD con supporto per AMD Virtualization (AMD-V) e SSSE3</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">RAM</th>
    <td class="tg-baqh" colspan="3"><p align="center">8 GB o più</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Disco</th>
    <td class="tg-baqh" colspan="3"><p align="center">Almeno 30 GB di spazio libero. È consigliato un SSD.</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Risoluzione</th>
    <td class="tg-baqh" colspan="3"><p align="center">Minimo 1280 x 800<br></td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Internet</th>
    <td class="tg-baqh" colspan="3"><p align="center">Banda larga</td>
  </tr>
</tbody>
</table>

**Ti consigliamo caldamente (ma non è obbligatorio) di usare un SSD (Solid State Disk) invece di un HDD (Hard Disk Drive), perché la creazione dell'apk di AAPS richiede meno tempo.** Puoi comunque usare un HDD per creare l'apk di **AAPS**. Se lo fai, la build può richiedere molto tempo, ma una volta avviata puoi lasciarla andare senza controllarla.

## Aiuto e supporto durante la creazione della 3.2.0.4

Se hai difficoltà durante la creazione dell'app **AAPS**, c'è una sezione dedicata alla [**risoluzione dei problemi di Android Studio**](https://androidaps.readthedocs.io/en/3.2/GettingHelp/TroubleshootingAndroidStudio.html): consultala per prima.

Se pensi che qualcosa nelle istruzioni di creazione sia sbagliato, mancante o poco chiaro, o se hai ancora difficoltà, chiedi agli altri utenti di **AAPS** nel gruppo [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) o su [Discord](https://discord.gg/4fQUWHZ4Mw). Se vuoi cambiare qualcosa tu stesso (aggiornare gli screenshot _ecc._), invia una [pull request (PR)](../SupportingAaps/HowToEditTheDocs.md).

```{note}
Questa pagina mostra immagini di esempio sia per la **nuova** interfaccia di Android Studio sia per quella vecchia (**Classic**).
```

## Panoramica dell'aggiornamento da 3.2.0.x a 3.2.0.4

```{contents} Steps for updating to 3.2.0.4
:depth: 1
:local: true
```

### Esporta le tue impostazioni attuali

Esporta le impostazioni dalla versione di **AAPS** che hai sul telefono. Forse non ti servirà, ma meglio essere prudenti.

Se non ricordi come fare, vedi la pagina [Creare e ripristinare i backup](ExportImportSettings.md).

### Aggiorna la tua copia locale di AAPS

* Apri il tuo progetto AAPS esistente con Android Studio. Forse devi selezionare il tuo progetto. Fai clic (doppio clic) sul progetto AAPS.

![Android Studio - Seleziona progetto](../images/update/01_ProjectSelection.png)

<br>

![Android Studio - Seleziona progetto](https://androidaps.readthedocs.io/en/3.1/_images/01_ProjectSelection.png)

* Nella barra dei menu di Android Studio, seleziona Git -> Fetch

![Menu di Android Studio - Git - Fetch](../images/update/02_GitFetch.png)

<br>

![Menu di Android Studio - Git - Fetch](https://androidaps.readthedocs.io/en/3.1/_images/02_GitFetch.png)

* In basso a destra vedrai un messaggio che dice che il Fetch è riuscito.

![Menu di Android Studio - Git - Fetch riuscito](../images/update/03_GitFetchSuccessful.png)

<br>

![Menu di Android Studio - Git - Fetch riuscito](https://androidaps.readthedocs.io/en/3.1/_images/03_GitFetchSuccessful.png)

* Nella barra dei menu, seleziona ora Git -> Pull

![Menu di Android Studio - Git - Pull](../images/update/04_GitPull.png)

<br>

![Menu di Android Studio - Git - Pull](https://androidaps.readthedocs.io/en/3.1/_images/04_GitPull.png)

* Lascia tutte le opzioni come sono (origin/master) e seleziona Pull

![Android Studio - Finestra di Git - Pull](../images/update/05_GitPullOptions.png)

<br>

![Android Studio - Finestra di Git - Pull](https://androidaps.readthedocs.io/en/3.1/_images/05_GitPullOptions.png)

* Aspetta che il download finisca: vedrai le informazioni nella barra in basso. Quando ha finito, vedrai un messaggio di successo.

  ```{note}
  I file aggiornati possono essere diversi! Questo non indica un problema.
  ```


![Android Studio - Pull riuscito](../images/update/06_GitPullSuccess.png)

<br>

![Android Studio - Pull riuscito](https://androidaps.readthedocs.io/en/3.1/_images/06_GitPullSuccess.png)

* Gradle Sync scaricherà alcune dipendenze. Aspetta che finisca.

![Android Studio - Gradle Sync](../images/studioSetup/40_BackgroundTasks.png)

<br>

![Android Studio - Gradle Sync](https://androidaps.readthedocs.io/en/3.1/_images/40_BackgroundTasks.png)

### Seleziona la versione 17 di JVM

- Apri la vista Gradle cliccando sull'elefante (1) sul lato destro di Android Studio, apri le impostazioni (2) e seleziona **Gradle Settings** (3):

![Apri le impostazioni di Gradle (Gradle Settings)](../images/studioTroubleshooting/161_GradleSettings.png)

<br>

![Apri le impostazioni di Gradle (Gradle Settings)](../images/studioTroubleshooting/09_GradleSettings.png)

- Nel campo **Gradle JDK** (1) controlla che sia selezionata la versione giusta: **jbr-17**. Se non lo è, fai clic sul campo e controlla se è già nell'elenco. Se non è nell'elenco (lo screenshot qui sotto mostra un computer dove è disponibile solo **jbr-21**), seleziona **Download JDK...** (2).

![Seleziona Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)



- In Version (1) seleziona **17**. In Vendor (2) seleziona JetBrains Runtime o un altro Vendor qualsiasi. Location (3): non cambiarla.

![Seleziona JDK 17](https://androidaps.readthedocs.io/en/3.2/_images/163_JDKSelection.png)

- Chiudi la finestra **Settings** con **OK**.

### Seleziona il branch AAPS 3.2.0.4

- In basso a sinistra seleziona il simbolo di Git, fai clic con il tasto destro su 3.2.0.4 e scegli Checkout.

![Seleziona Download JDK](../images/studioTroubleshooting/17_Checkout.png)

<br>

![Seleziona Download JDK](../images/studioTroubleshooting/17_CheckoutOld.png)

### Sincronizza il progetto con Gradle

```{admonition} WARNING!
:class: warning
**Non aggiornare mai Gradle.** Sincronizzalo sempre con il progetto.
```

Con la nuova interfaccia, usa l'icona dell'elefante e Sync Project with Gradle Files (oppure segui [questa procedura](#gradle-resync)).

![Sync Project with Gradle Files](../images/studioTroubleshooting/06_GradleResyncElephant.png)

Per l'interfaccia Classic, usa invece [questa procedura](https://androidaps.readthedocs.io/en/3.2/GettingHelp/TroubleshootingAndroidStudio.html#gradle-resync).

![Sync Project with Gradle Files](../images/studioTroubleshooting/06_GradleResyncElephantOld.png)

### Crea l'APK firmato della 3.2.0.4

Il tuo codice sorgente ora è l'ultima versione rilasciata e hai controllato tutti i prerequisiti. È ora di creare l'apk firmato, come descritto nella [sezione sulla creazione dell'apk firmato](#Building-APK-generate-signed-apk).

### Trasferisci e installa l'APK della 3.2.0.4

Devi trasferire l'apk sul telefono per poterlo installare.

```{note}
Se hai completato la build con lo stesso keystore già usato in Android Studio, non devi rimuovere l'app esistente dal telefono. Quando installi l'apk, segui le indicazioni per installare gli aggiornamenti.
In altri casi, per esempio se hai creato un nuovo keystore in Android Studio per l'apk firmato, devi eliminare la vecchia app prima di installare l'apk. **Esporta le tue impostazioni!**
```

Vedi le istruzioni per [trasferire e installare AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md)

### Controlla la versione 3.2.0.4 di AAPS sul telefono

Dopo aver installato il nuovo apk, puoi controllare la versione di AAPS sul telefono: tocca il menu dei tre puntini in alto a destra e poi Informazioni su. Dovresti vedere la versione attuale.

