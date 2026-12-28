(transferring-and-installing-aaps-on-your-smartphone)=

# Trasferire e installare AAPS

Nella sezione precedente, [Creare **AAPS**](../SettingUpAaps/BuildingAaps.md), hai creato su un computer l'app **AAPS** (un file .apk).

I prossimi passi sono **trasferire** il file APK di **AAPS** (e le altre app che possono servirti, come BYODA, xDrip o un'altra app ricevitore CGM) sul tuo smartphone Android, e poi **installare** le app. Dopo aver installato **AAPS** sullo smartphone, potrai passare alla [**configurazione del loop di AAPS**](../SettingUpAaps/SetupWizard.md).

Questa pagina spiega anche la [verifica degli sviluppatori Android](#android-developer-verification), una novità che Google introduce da settembre 2026 e che riguarda l'installazione di app create da te, e i [metodi di installazione gratuiti](#android-developer-verification-free-methods) che continuano a funzionare dopo la novità.

```{contents} Table of contents
:depth: 1
:local: true
```

## Installare AAPS toccando il file APK

Oggi installi **AAPS** trasferendo il file APK sul telefono e aprendolo ("toccandolo"). Ci sono diversi modi per trasferire il file APK di **AAPS** dal computer allo smartphone. Qui spieghiamo due modi diversi:

* Opzione 1 -  Usare il tuo Google Drive (Gdrive)
* Opzione 2 -  Usare un cavo USB

Nota che il trasferimento via email può dare problemi ed è sconsigliato.

```{admonition} Android developer verification
:class: warning
Google introduce la [verifica degli sviluppatori Android](#android-developer-verification) da settembre 2026 (a partire da Brasile, Indonesia, Singapore e Thailandia; in tutto il mondo nel 2027). Dove la verifica è obbligatoria, l'installazione di un APK toccando il file — come descritto in entrambe le opzioni qui sotto — viene bloccata. In quel caso usa uno dei [metodi di installazione gratuiti](#android-developer-verification-free-methods) più avanti in questa pagina.
```

### Opzione 1. Usare Google Drive per trasferire i file

Apri [Google.com](https://www.google.com/) nel browser e accedi al tuo account Google.

In alto a destra seleziona l'app Drive nel menu Google.

![Avvia l'app Drive](../images/install/GoogleDriveInWebbrowser.png)

Fai clic su **Nuovo** in alto a sinistra (oppure clic destro su un'area vuota sotto i tuoi file e cartelle) e seleziona **Caricamento file**.

![Carica il file apk con l'app Google Drive](../images/install/GoogleDriveUploadFile.png)

Ora il file apk dovrebbe essere caricato su Google Drive.

#### Usa l'app Google Drive per aprire il file apk e installarlo

Passa al telefono e avvia l'app Google Drive. È un'app preinstallata: la trovi dove si trovano le altre app Google, oppure cercandone il nome.

![avvia l'app Google Drive](../images/install/GoogleDriveMobileAPPLaunch.png)

Avvia l'installazione dell'apk toccando il nome del file nell'app Google Drive sul telefono.

![avvia l'installazione dell'apk](../images/install/GoogleDriveMobileUploadedAPK.png)

Se compare un avviso di sicurezza che dice che al momento non puoi installare app da Google Drive, tocca "Impostazioni" e consentilo solo per quel breve momento. Poi vietalo di nuovo, perché lasciarlo sempre attivo è un rischio per la sicurezza.

![Avviso di sicurezza di Google Drive](../images/install/GoogleDriveMobileMissingSecuritySetting.png)

![Avviso di sicurezza di Google Drive](../images/install/GoogleDriveMobileSettingSecuritySetting.png)

Quando l'installazione è finita, hai concluso questo passo.

Dovresti vedere l'icona di **AAPS** e poter aprire l'app.

```{warning}
**AVVERTENZA IMPORTANTE DI SICUREZZA**
Ti sei ricordato di vietare di nuovo l'installazione da Google Drive?
```

Continua con la [configurazione del loop di AAPS](../SettingUpAaps/SetupWizard.md).

### Opzione 2. Usare un cavo USB per trasferire i file

Il secondo modo per trasferire il file apk di AAPS è con un [cavo USB](https://support.google.com/android/answer/9064445?hl=en).

Trasferisci il file dalla sua posizione sul computer alla cartella "Download" del telefono.

Sul telefono dovrai consentire l'installazione da origini sconosciute. Trovi online le spiegazioni su come farlo (_ad es._ [qui](https://www.expressvpn.com/de/support/vpn-setup/enable-apk-installs-android/) o [qui](https://www.androidcentral.com/unknown-sources)).

Dopo aver trasferito il file trascinandolo, apri la cartella "Download" sul telefono e premi il file apk di AAPS:

![Il file apk nella cartella Download](../images/install/install_01_downloads_apk.png)

La prima volta, Android ti dice che il telefono non può installare app sconosciute da questa fonte. Premi "**Impostazioni**":

![Avviso di sicurezza per le app sconosciute](../images/install/install_02_unknown_apps_notice.png)

Attiva "**Consenti da questa fonte**", poi torna indietro:

![Consenti da questa fonte attivato](../images/install/install_04_unknown_apps_allowed.png)

Premi di nuovo il file apk e seleziona "**Installa**":

![Richiesta di installazione](../images/install/install_05_install_prompt.png)

Quando l'installazione è finita, premi "**Apri**" per avviare **AAPS**, oppure "**Fatto**" per aprirla più tardi:

![App installata](../images/install/install_07_app_installed.png)

```{warning}
**AVVERTENZA IMPORTANTE DI SICUREZZA**
Ricordati di disattivare di nuovo "Consenti da questa fonte" dopo l'installazione, perché lasciarlo sempre attivo è un rischio per la sicurezza.
```

Continua con la [configurazione del loop di AAPS](../SettingUpAaps/SetupWizard.md).

(transferring-installing-play-protect-warning)=
## Avviso di Google Play Protect

Quando installi **AAPS**, Google Play Protect può avvisarti che l'app non è sicura, che è stata creata per una versione precedente di Android e non include le ultime protezioni della privacy.

![Avviso di Google Play Protect](../images/troubleshooting/InstallGPP.png)

È normale per un'app che hai creato tu. Tocca **Altri dettagli**, poi **Installa comunque**.

Se l'installazione è **bloccata** con un messaggio su uno sviluppatore non verificato (e non solo un avviso), vedi qui sotto [Verifica degli sviluppatori Android](#android-developer-verification).

(android-developer-verification)=

## Verifica degli sviluppatori Android

Google introduce la **verifica degli sviluppatori Android**: sulla maggior parte dei telefoni Android, le app si installeranno solo se sono state registrate presso Google da uno sviluppatore verificato. Questo vale anche per le app installate da un file APK ("sideloading"), ed è così che installi l'app **AAPS** creata da te.

### Cosa cambia

Quando installi **AAPS** su un telefono con i servizi Google (un dispositivo Android "certificato": praticamente ogni telefono venduto con il Play Store), Android controlla se l'app arriva da uno sviluppatore registrato presso Google. Se non è così, la normale installazione toccando il file APK viene bloccata.

**Il controllo avviene quando un'app viene installata o aggiornata.** Non rimuove le app già installate e in funzione.

Google lo introduce gradualmente:

| Quando            | Cosa succede                                                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Agosto 2026       | Gli account sviluppatore gratuiti a "distribuzione limitata" sono aperti in tutto il mondo e il "flusso avanzato" inizia ad arrivare sui telefoni |
| 30 settembre 2026 | La verifica è obbligatoria in **Brasile, Indonesia, Singapore e Thailandia**, per le app installate da Google Play e da alcuni altri app store    |
| 2027              | L'obbligo si estende al **resto del mondo** e a **tutte le installazioni**, compresi i file APK                                                   |

Google pubblica i dettagli nelle pagine sulla [verifica degli sviluppatori Android](https://developer.android.com/developer-verification), comprese le [domande frequenti](https://developer.android.com/developer-verification/guides/faq). Google può ancora cambiare date e dettagli; questa pagina sarà aggiornata man mano che l'introduzione procede.

### Mi riguarda?

- **Creare AAPS non è interessato per niente.** La [build da browser](#browser-build), la [build con Android Studio](ComputerBuild.md) e la [build da riga di comando](CLIBuild.md) funzionano esattamente come prima e il tuo keystore non cambia.
- **Il tuo AAPS attuale continua a funzionare.** La verifica viene controllata solo quando installi o aggiorni un'app.
- **Se vivi in Brasile, Indonesia, Singapore o Thailandia:** dal 30 settembre 2026 la verifica è obbligatoria per le app installate da Google Play e da alcuni altri app store. Google dichiara che l'installazione diretta di un file APK non è coperta da questo primo passo, quindi **AAPS** dovrebbe installarsi come al solito. Comunque, prepara fin da ora uno dei [metodi di installazione gratuiti](#android-developer-verification-free-methods) qui sotto, così non sarai colto di sorpresa se qualcosa cambia.
- **Se vivi altrove:** prima del 2027 per te non cambia nulla, e non fare niente per ora è una scelta legittima. Ma configura uno dei [metodi di installazione gratuiti](#android-developer-verification-free-methods) qui sotto finché tutto funziona: scoprire il blocco il giorno in cui un aggiornamento viene rifiutato, con davanti l'attesa di 24 ore del [flusso avanzato](#android-developer-verification-advanced-flow), è il momento sbagliato.
- **Vecchi telefoni:** la verifica vale per i telefoni con Android 7 o successivo, cioè ogni telefono in grado di far girare **AAPS**.

(android-developer-verification-free-methods)=

## Modi gratuiti per installare AAPS

**Non** devi pagare nulla a Google per continuare a usare **AAPS**. Ci sono diversi metodi gratuiti: scegli quello adatto alla tua situazione.

```{admonition} Which method should I use?
:class: tip
- Hai un **computer** (in qualunque modo tu abbia creato **AAPS**): usa [ADB](#android-developer-verification-adb) oppure, se preferisci evitare la riga di comando, il [web installer](#android-developer-verification-web). Entrambi sono esenti dalla verifica, non hanno limiti e non richiedono un account Google.
- Non hai **nessun computer**: usa il [flusso avanzato](#android-developer-verification-advanced-flow) sul telefono.
- Preferisci registrarti presso Google, così la normale installazione "tocca l'APK" continua a funzionare: esiste un [account gratuito a distribuzione limitata](#android-developer-verification-limited-account), ma non è stato provato con **AAPS**.
```

(android-developer-verification-adb)=

### Opzione 1: installare con ADB (serve un computer)

ADB (Android Debug Bridge) è lo strumento ufficiale di Google per installare app da un computer su un telefono con un cavo USB. Google ha confermato che **le app installate con ADB non richiedono la verifica**: nessun periodo di attesa, nessun limite di dispositivi e nessuna registrazione.

Preparazione una tantum:

1. Sul telefono, attiva le opzioni sviluppatore nascoste: vai su **Impostazioni** > **Info sul telefono** (su alcuni telefoni **Informazioni sul software**) e tocca sette volte **Numero build**, finché il telefono conferma che sei uno sviluppatore.
1. Torna alle **Impostazioni** principali, apri la nuova voce **Opzioni sviluppatore** e attiva **Debug USB**.
1. Sul computer, assicurati che ADB sia disponibile:
   - Se usi **Android Studio**, ADB è già installato con esso.
   - Altrimenti scarica gli [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) gratuiti di Google e decomprimi la cartella. Non serve installare nulla; ADB è il programma `adb` dentro quella cartella.

Installare (e poi aggiornare) **AAPS**:

1. Collega il telefono al computer con un cavo USB. Non serve trasferire prima il file APK sul telefono: ADB lo invia direttamente dal computer.
1. Sul telefono, accetta la richiesta **Consentire il debug USB?** (solo la prima volta).
1. Sul computer, apri un terminale (prompt dei comandi) nella cartella che contiene ADB e il file APK di **AAPS**, ed esegui:

   ```
   adb install -r app-full-release.apk
   ```

   Sostituisci `app-full-release.apk` con il nome reale del tuo file APK. L'opzione `-r` aggiorna un **AAPS** già installato mantenendo tutti i suoi dati e le sue impostazioni.

1. Aspetta che venga mostrato `Success`. Ora **AAPS** è installata sul tuo telefono.

Lo stesso comando si usa per ogni aggiornamento futuro. Le [pagine su Wear OS](../WearOS/WearOsSmartwatch.md) usano già ADB allo stesso modo per installare l'app per l'orologio.

Se preferisci non usare il cavo: su Android 11 e successivi, il **debug wireless** (anche questo in **Opzioni sviluppatore**) fa lo stesso via Wi-Fi, dopo un accoppiamento una tantum con un codice mostrato sul telefono.

(android-developer-verification-web)=

### Opzione 2: installare da una pagina web (computer, senza riga di comando)

Se la riga di comando non fa per te, una pagina web può fare esattamente quello che fa ADB, direttamente dal browser. Poiché parla con il telefono con lo stesso meccanismo di ADB, ha la **stessa esenzione dalla verifica**, ma non c'è nulla da scaricare, nessuna cartella da decomprimere e nessun comando da digitare.

È la strada più facile se hai usato la [build da browser](#browser-build) e non hai mai aperto una riga di comando.

1. Attiva il **Debug USB** sul telefono (passi 1 e 2 del [metodo ADB](#android-developer-verification-adb) qui sopra — si fa una volta sola).
1. Apri nel browser il **[web installer di AAPS](#web-installer)**.
1. Collega il telefono con un cavo USB e segui le istruzioni nella pagina: connetti, scegli il tuo file APK e installa.

Tre cose da sapere:

- Funziona solo con **Chrome, Edge o Opera**. Firefox e Safari non possono comunicare con i dispositivi USB.
- Solo un programma alla volta può usare la connessione ADB del telefono, quindi **chiudi Android Studio** (o qualsiasi altra cosa che usa ADB) prima di collegare.
- Una pagina web collegata in questo modo ottiene il pieno controllo del tuo telefono. **Usa solo l'indirizzo indicato sopra**, preso dalla documentazione di **AAPS** — mai una pagina di installazione trovata con un motore di ricerca. Il web installer di **AAPS** gira interamente nel tuo browser: il tuo file APK non viene caricato da nessuna parte.

```{admonition} No computer? A second phone works too
:class: tip
Il web installer funziona anche da **Chrome su un altro telefono Android** con un cavo da USB-C a USB-C: così un genitore può installare **AAPS** sul telefono di un figlio senza avere un computer in casa.
```

(android-developer-verification-advanced-flow)=

### Opzione 3: il "flusso avanzato" sul telefono (non serve un computer)

Google offre una via d'uscita per gli utenti esperti che capiscono i rischi di installare app non verificate, chiamata **flusso avanzato**. Google ha iniziato a distribuirla sui telefoni ad agosto 2026, prima dell'obbligo, quindi puoi configurarla già adesso. È una configurazione una tantum sul telefono stesso, che **richiede 24 ore** per essere completata:

1. Attiva le opzioni sviluppatore nascoste (vedi il passo 1 del metodo ADB qui sopra), poi apri **Impostazioni** > **Opzioni sviluppatore** > **App di sviluppatori non verificati**.
1. Attiva **Consenti app di sviluppatori non verificati**. Il telefono chiede il blocco schermo per confermare che sei tu.
1. Il telefono chiede se qualcuno ti sta chiedendo di attivare questa impostazione e spiega che banche, enti pubblici o polizia non te lo chiederebbero mai. Leggi l'avviso e conferma che nessuno ti sta facendo pressione o guidando (è una protezione contro i truffatori).
1. **Riavvia il telefono.** Inizia così un **periodo di attesa di 24 ore**, una tantum.
1. Dopo 24 ore, torna in **Impostazioni** > **Opzioni sviluppatore** > **App di sviluppatori non verificati** per finire la configurazione.
1. Scegli se consentire le app non verificate per **7 giorni** o **a tempo indeterminato**. Per **AAPS** scegli **a tempo indeterminato**, altrimenti il tuo prossimo aggiornamento sarà bloccato dopo i 7 giorni.

Dopo questa configurazione, installare o aggiornare l'APK di **AAPS** funziona come oggi, con un avviso in più che dice che l'app è di uno sviluppatore non verificato: tocca **Installa comunque**.

Da sapere:

- Dopo puoi disattivare di nuovo le **Opzioni sviluppatore**: il flusso avanzato resta attivo. Inoltre Google non dà alle app (come quelle delle banche) alcun modo per rilevare che il flusso avanzato è attivo.
- Se disattivi il flusso avanzato, installare **o aggiornare** **AAPS** viene bloccato di nuovo (la tua **AAPS** installata continua a funzionare). Hai una finestra di 10 minuti per riattivarlo; dopo, il periodo di attesa di 24 ore ricomincia.
- Cambiare l'orologio del telefono non accorcia il periodo di attesa, e ADB non può saltarlo.
- Google dichiara che la tua scelta segue il tuo account Google sugli altri dispositivi, quindi con un telefono nuovo non dovresti dover aspettare altre 24 ore.
- Se nelle opzioni sviluppatore non trovi **App di sviluppatori non verificati**, il tuo telefono non ha ancora ricevuto la funzione. La fornisce un componente di sistema chiamato **Android Developer Verifier**, che Google distribuisce gradualmente tramite il Play Store. Puoi accelerare aprendo **Android Developer Verifier** nel Play Store.

```{note}
Google la descrive come una prima versione e può ancora cambiare schermate e passaggi; questa sezione sarà aggiornata con gli screenshot quando sarà disponibile la versione finale.
```

(android-developer-verification-limited-account)=

### Opzione 4: registrarsi presso Google (account gratuito a distribuzione limitata)

Google offre un tipo di account sviluppatore **gratuito** per hobbisti e uso personale, chiamato **account a distribuzione limitata**, aperto a tutti da agosto 2026:

- **Nessun documento d'identità** e **nessun costo** (a differenza dell'account sviluppatore a pagamento, che non serve per l'uso personale di **AAPS**). Ti servono però un account Google con la verifica in due passaggi, un profilo pagamenti Google con il tuo nome e indirizzo legali e un indirizzo email di contatto.
- Registri il nome del pacchetto della tua app nella Android Developer Console di Google e autorizzi i telefoni su cui può essere installata, fino a **20 dispositivi**, con uno scambio tramite un codice QR o un link tra il telefono e la console.
- Dopo la registrazione, la normale installazione (toccando il file APK) funziona di nuovo sui telefoni autorizzati, senza ADB e senza il flusso avanzato.
- Un account a distribuzione limitata può essere promosso in seguito ad account completo, ma non il contrario.

```{warning}
Google non ha spiegato come funziona la registrazione quando molte persone creano la stessa app open source: ogni **AAPS** creata da te usa lo stesso nome di pacchetto (`info.nightscout.androidaps`) con una chiave di firma diversa, e le FAQ di Google dicono che un nome di pacchetto già usato da altri non può essere rivendicato subito e richiede un'ulteriore verifica. L'esito di questa verifica non si conosce e l'account sviluppatore a pagamento (25 $ e un documento d'identità) qui non aiuta: pagare toglie solo il limite di 20 dispositivi, non la verifica del nome del pacchetto.

Per questo motivo, non si possono ancora scrivere istruzioni passo passo. Questa sezione sarà completata quando la registrazione sarà stata provata con **AAPS**. Nel frattempo, ADB, il web installer e il flusso avanzato descritti sopra sono alternative affidabili.
```

## Cosa non cambia

- Creare **AAPS** da solo, con uno qualsiasi dei tre [metodi di build](BuildingAaps.md).
- Il tuo account GitHub, il tuo repository di build (AAPS Builder) o fork, e il tuo keystore.
- La tua app **AAPS** installata, le tue impostazioni e i tuoi [obiettivi](CompletingTheObjectives.md).
- I telefoni senza servizi Google e, in generale, le [installazioni con ADB](#android-developer-verification-adb).

## Dove trovare aiuto

1. **Leggi** le [FAQ di Google sulla verifica degli sviluppatori](https://developer.android.com/developer-verification/guides/faq) per le domande sulla verifica in sé.
2. **Chiedi** sul canale *#AAPS* di [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md), se un'installazione è bloccata.
3. Quando chiedi aiuto, indica marca e modello del telefono, la versione di Android, il tuo paese e il messaggio esatto mostrato quando l'installazione fallisce.

```{toctree}
:hidden:

Web installer di AAPS <WebInstaller.md>
```
