(generaltroubleshooting)=

# Risoluzione problemi

**Parti da qui quando qualcosa non funziona.** Le informazioni per risolvere i problemi sono sparse in molte pagine della documentazione. Questa pagina le raccoglie: è un unico elenco di link, ordinato per argomento, per aiutarti a risolvere i problemi più comuni.

Se qui sotto non trovi la risposta, controlla anche:

* le [Domande frequenti (FAQ)](../UsefulLinks/FAQ.md), per le risposte ai dubbi più comuni, e
* la [guida alla messa a punto del profilo](ProfileTuning.md), se il loop funziona ma devi migliorare il controllo della glicemia.

```{admonition} Still stuck?
:class: tip
Se nessuno dei link risolve il problema, vedi [Dove posso trovare aiuto](WhereCanIGetHelp.md) per chiedere alla community (Facebook, Discord), oppure invia i tuoi [file di log](AccessingLogFiles.md) agli sviluppatori.
```

---

(generaltroubleshooting-aaps-app)=

## App AAPS

### Compilazione e aggiornamento

* Se la compilazione non riesce, vedi [Se la compilazione non riesce](#building-aaps-troubleshooting): elenca la sezione di risoluzione problemi per ogni metodo di compilazione:
  * [AAPS Builder](#aaps-builder-troubleshooting)
  * [Build da browser](#aaps-ci-troubleshooting)
  * [Android Studio](TroubleshootingAndroidStudio.md)
* Keystore perso o nuovo keystore: [Reinstallare AAPS](#reinstall-aaps)
* Aggiornare **AAPS**: [con AAPS Builder](#aaps-builder-updates), [con una compilazione dal browser (fork)](#update-browser-build-troubleshooting), [con Android Studio](#update-computer-build-troubleshooting)

### Installazione

* [Avviso di Google Play Protect](#transferring-installing-play-protect-warning): l'app viene segnalata come non sicura.
* Installazione **bloccata** con un messaggio su uno sviluppatore non verificato: vedi [Verifica degli sviluppatori Android](#android-developer-verification) per i metodi di installazione gratuiti.

### Impostazioni

* [Profilo: "Basal rate is not compatible with the current pump"](#your-aaps-profile-basal-not-compatible)
* [Micro: "Data is coming from different pump"](#config-builder-wrong-pump-data)
* [Nightscout Client](TroubleshootingNsClient.md)
* **"Le impostazioni AAPS non possono essere lette"** all'avvio: le impostazioni sono cifrate con una chiave che Android conserva per **AAPS**, e questa chiave non le apre più, per esempio dopo un ripristino dell'archivio chiavi del telefono. Finché questa schermata è visibile, **AAPS** non è in esecuzione e non controlla il micro. Tocca **Riprova**: **AAPS** si chiude e si riavvia. Se non basta, riavvia il telefono. Usa **Ricomincia da capo** solo se nient'altro funziona: il file di impostazioni illeggibile viene messo da parte (viene rinominato e conservato) e **AAPS** si avvia con impostazioni vuote. Poi importa la tua ultima [esportazione delle impostazioni](../Maintenance/ExportImportSettings.md).

### Uso

* [Valori dei carboidrati errati (assorbimento lento dei carboidrati)](#CobCalculation-detection-of-wrong-cob-values)
* [Automazioni](#automations-troubleshooting)
* [Full closed loop](#full-closed-loop-troubleshooting)

---

(generaltroubleshooting-bluetooth-related-issues)=


## Problemi legati al Bluetooth

Per i problemi noti con le connessioni Bluetooth, le cadute di connessione di micro/pod, o i problemi di attivazione e connessione, vedi [Risoluzione problemi Bluetooth](../GettingHelp/BluetoothTroubleshooting.md)

---

(generaltroubleshooting-android-related-issues)=

## Problemi legati ad Android

### Ottimizzazione della batteria

**AAPS** può aiutarti a trovare le impostazioni giuste per il tuo telefono: apri il **menu** (☰) > **Informazioni** e tocca **Non terminare l'app?**. Si apre la guida per la marca del tuo telefono sul sito [Don't kill my app](https://dontkillmyapp.com/). Anche la [configurazione guidata](#setup-wizard-bluetooth-battery-optimisation) ti chiede di disattivare l'ottimizzazione della batteria per **AAPS** e per il Bluetooth.

Android ha impostazioni di risparmio batteria attive per impostazione predefinita. Queste impostazioni sospendono in automatico le app che non servono al funzionamento del sistema. Così si risparmia la batteria usata dalle app che non devono restare sempre in esecuzione.

Se è attiva, molto probabilmente causa problemi ad **AAPS** e alle altre app di supporto, come **xDrip**.

È importante disattivare l'ottimizzazione della batteria, in modo che **AAPS** e le altre app di supporto restino sempre attive.

A seconda del modello e della marca del telefono, può esserci più di un punto in cui disattivarla.

***NOTA:** segui i passaggi qui sotto per disattivare l'ottimizzazione della batteria per il servizio Bluetooth, se il tuo telefono ha questa opzione. Gli stessi passaggi valgono per **AAPS** e per le altre app, ma le immagini mostrano solo il caso del servizio Bluetooth.*

#### Telefoni Pixel (Android puro)

* Vai nelle impostazioni di Android e seleziona "App".

  ![Impostazioni Android¦App](../images/troubleshooting/pixel/01_androidsettings.png)

* Seleziona "Visualizza tutte le app"

  ![Visualizza tutte le app](../images/troubleshooting/pixel/02_apps.png)

* Nel menu a destra, seleziona "Mostra app di sistema".

  ![Mostra app di sistema](../images/troubleshooting/pixel/03_allapps.png)

* Ora cerca e seleziona l'app "Bluetooth".

  ![App Bluetooth](../images/troubleshooting/pixel/03_bluetooth.png)

* Tocca "Utilizzo batteria app" e seleziona "Senza limitazioni" (in alcune versioni di Android più vecchie si chiama "Non ottimizzata").

  ![Ottimizzazione della batteria per il Bluetooth](../images/troubleshooting/pixel/04_btunrestricted.png)


#### Telefoni Samsung

* Vai nelle impostazioni di Android e seleziona "App"

* Tocca l'icona che di solito cambia l'ordinamento (1) e seleziona "Mostra app di sistema" (2).

  ![Filtro app](../images/troubleshooting/samsung/Samsung01_Apps.png)

  ![Mostra app di sistema](../images/troubleshooting/samsung/Samsung02_ShowSystemApps.png)

* Ora cerca l'app Bluetooth e selezionala per vedere le sue impostazioni.

  ![App Bluetooth](../images/troubleshooting/samsung/Samsung03_BtApp.png)

* Seleziona "Batteria".

  ![Batteria](../images/troubleshooting/samsung/Samsung04_Battery.png)

* Impostala su "Senza limitazioni" (in alcune versioni di Android più vecchie si chiama "Non ottimizzata").

  ![Senza limitazioni](../images/troubleshooting/samsung/Samsung05_NotOptimized.png)

#### Telefoni Huawei

Vedi questa guida: [Bluetooth e ottimizzazione della batteria su Huawei](../CompatiblePhones/Huawei.md)

---

(generaltroubleshooting-cgm)=

## Sensore di glicemia (CGM)

Link utili a problemi noti e ai passaggi per risolverli per i CGM.

* [Generale](#general-cgm-troubleshooting)
* [Dexcom G6](#DexcomG6-troubleshooting-g6)
* [Libre 2 con Minimal Looper](#minimallooper-troubleshooting)
* [Libre 3](#libre3-experiences-and-troubleshooting)
* [xDrip - nessun dato CGM](#xdrip-identify-receiver)
* [xDrip - risoluzione problemi Dexcom](#xdrip-troubleshooting-dexcom-g5-g6-and-xdrip)

---

(generaltroubleshooting-pumps)=

## Micro

Link utili a problemi noti e ai passaggi per risolverli per i micro

* [Accu-Chek Combo](#combov2-tips-for-basic-usage)
* [Accu-Chek Insight](#Accu-Chek-Insight-Pump-insight-specific-errors)
* [CareLevo](#carelevo-alarms-and-notifications)
* [DanaRS](#DanaRS-Insulin-Pump-dana-rs-specific-errors)
* [Diaconn G8](#diaconn-g8-bluetooth-troubleshooting)
* [EOPatch2](#eopatch2-alarms-and-warnings)
* [Medtronic + RileyLink](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)
* [Medtrum Nano](#medtrum-nano-troubleshooting)
* [Omnipod DASH](#omnipod-dash-troubleshooting)
* [Omnipod Eros](#OmnipodEros-troubleshooting)

---

(generaltroubleshooting-phones)=

## Telefoni

Link utili a problemi noti e ai passaggi per risolverli per i telefoni

* [Elenco di telefoni e dispositivi testati](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true)
* [Jelly](../CompatiblePhones/Jelly.md)
* [Bluetooth e ottimizzazione della batteria su Huawei](../CompatiblePhones/Huawei.md)

---

(generaltroubleshooting-remote-control)=

## Controllo remoto

* [AAPSClient e controllo remoto (accoppiamento, comandi non ricevuti)](#client-master-control-troubleshooting)
* [Problemi con il "Token di accesso Nightscout"](#remotecontrol-nightscout-access-token)
* [Comandi SMS](#SMSCommands-troubleshooting)
* [Android Auto](#android-auto-troubleshooting)

---

(generaltroubleshooting-smartwatches)=

## Smartwatch

Link utili a problemi noti e ai passaggi per risolverli per gli smartwatch

* [Risoluzione problemi dell'app Wear](#Watchfaces-troubleshooting-the-wear-app)
* [Smartwatch e telefono non comunicano](#wear-os-watch-phone-communication)
* [Wear OS 5](#wear-os-5-troubleshooting)
* [Compilare l'app Wear](#building-aaps-wear-os-troubleshooting)
