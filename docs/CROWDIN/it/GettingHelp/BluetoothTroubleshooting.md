(bluetoothtroubleshooting-bluetooth-related-issues)=

(bluetooth-related-issues)=

# Risoluzione dei problemi Bluetooth

Alcuni utenti hanno avuto problemi con errori di attivazione di Omnipod DASH, problemi di connessione di Medtrum Nano e altri errori del pod legati al Bluetooth. Molti di questi problemi hanno una delle cause seguenti.

Alcuni di questi problemi riguardano probabilmente anche altri micro Bluetooth. Medtrum Nano ha problemi noti con il permesso "Dispositivi nelle vicinanze", come Omnipod DASH.

---

(bluetoothtroubleshooting-cannot-start-omnipod-with-android-16)=

## Impossibile avviare Omnipod con Android 16
- Con Android 16 l'Omnipod DASH funziona correttamente solo con **AAPS** versione 3.3.2.1 o più recente, perché questa versione contiene correzioni pensate proprio per i problemi noti che Android 16 ha introdotto per Omnipod.

---

(bluetoothtroubleshooting-bluetooth-battery-optimisation)=

## Ottimizzazione della batteria per il Bluetooth

Le versioni più recenti di Android hanno l'ottimizzazione della batteria attiva per l'app Bluetooth di sistema. Si sa che può causare problemi ai micro e ai CGM Bluetooth.

Se hai seguito la [Configurazione guidata](../SettingUpAaps/SetupWizard.md) e le impostazioni della sezione [Ottimizzazione della batteria per il Bluetooth](#setup-wizard-bluetooth-battery-optimisation), questa impostazione dovrebbe essere corretta. Se invece hai seguito una versione più vecchia di questa guida, è possibile che tu non l'abbia cambiata.

Controlla che sia configurata correttamente se il micro e il CGM si disconnettono.

---

(bluetoothtroubleshooting-apps-using-nearby-device-permission)=

## Le app che usano il permesso Android "Dispositivi nelle vicinanze" possono causare cadute di connessione e problemi di attivazione del pod

Android ti permette di controllare cosa può fare o a cosa può accedere ogni app sul telefono, tramite un sistema di permessi. Per ogni app installata puoi consentire o negare permessi specifici, per esempio accedere ai file del dispositivo, usare il Bluetooth, cercare dispositivi nelle vicinanze e così via.

**AAPS** richiede vari permessi specifici per funzionare. Uno di quelli necessari per far funzionare i pod è il permesso "Dispositivi nelle vicinanze". Molte altre app richiedono questo permesso. La community ha notato che alcune app, quando hanno questo permesso, possono causare problemi nell'attivazione di nuovi pod su certi dispositivi.

(bluetoothtroubleshooting-apps-using-nearby-device-permission-known-apps)=

### App che usano il permesso "Dispositivi nelle vicinanze" e che sono note per aver causato problemi:

Le app di questo elenco sono state indicate in vari punti della community come causa di problemi per i dispositivi Omnipod DASH e, in alcuni casi, anche per Medtrum Nano.

```{admonition} Updating the list
:class: note
Scrivi a @XiTatiON sul canale Discord #omnipod-dash per parlare delle app da aggiungere a questo elenco.
```

- **myBMW** MyBMW ha interrotto Medtrum Nano e Omnipod DASH. L'app MyBMW chiede il permesso "trova dispositivi nelle vicinanze" una sola volta. Se non lo concedi, funziona benissimo lo stesso

- **Amazon Alexa**  Togliere l'autorizzazione "Nearby devices" (Dispositivi nelle vicinanze) all'app Alexa ha risolto il problema per alcune persone, ma impedisce di associare dispositivi IoT Matter

- **App MINI** Sembra basata sull'app myBMW e potrebbe quindi comportarsi allo stesso modo

- **BM2** App di monitoraggio della batteria solare, usata in alcuni camper e impianti solari da campeggio: quando l'app era in esecuzione, impediva l'attivazione di un nuovo pod. Una soluzione temporanea è forzare l'arresto dell'app durante l'attivazione di un nuovo pod. Avviare l'app dopo non sembrava disturbare il funzionamento di Dash (su un Pixel 8 Pro con Android 16).

(bluetoothtroubleshooting-revoke-nearby-device-permission)=

### Come revocare il permesso "Dispositivi nelle vicinanze" ad altre app:
Se hai problemi ad attivare un nuovo pod e usi la versione di **AAPS** corretta e supportata per la tua versione di Android, può essere necessario revocare il permesso ad altre app durante l'attivazione di un nuovo pod.

Segui questa procedura per revocare il permesso "Dispositivi nelle vicinanze" a tutte le app tranne **AAPS**:

```{admonition} Menus and settings
:class: note
Le immagini e le istruzioni di questa guida vengono da un'installazione di Android 16 pura su un Google Pixel 8 Pro. Su altri produttori e dispositivi questi menu e queste impostazioni probabilmente non saranno uguali: adatta i passi al tuo dispositivo e, se ti blocchi, leggi la sezione [Dove trovare aiuto per il Dash](#omnipod-dash-where-to-get-help-for-dash) per sapere come chiedere supporto alla community.
```

1. Apri le impostazioni di Android sul telefono, scorri in basso e tocca **Sicurezza e privacy (1)**.

    ![android_settings_sec_priv](../images/android_16/android_settings_sec_priv.png)

2. Scorri in basso e tocca **Controlli sulla privacy (1)**.

   ![android_sec_priv](../images/android_16/android_sec_priv.png)

3. Tocca **Gestione autorizzazioni (1)**.

   ![android_priv_control](../images/android_16/android_priv_control.png)

3. Scorri in basso e tocca **Dispositivi nelle vicinanze (1)**.

   ![android_perm_man_nearby_dev](../images/android_16/android_perm_man_nearby_dev.png)

4. Scorri l'elenco delle app e tocca l'app a cui vuoi revocare il permesso **Dispositivi nelle vicinanze**.

   In questa guida, l'app a cui revochiamo il permesso è **Android Auto (1)**.

   Per evitare di rovinare altri pod, ti consigliamo di revocare all'inizio il permesso a tutte le app tranne **AAPS**.

```{admonition} Which app to select?
:class: tip
Se non sai quale app ti causa il problema, disattivale tutte (ricorda di controllare anche l'elenco delle app problematiche note e di iniziare da quelle). Se puoi permetterti di perdere qualche pod, riattiva il permesso a una nuova app prima di ogni nuova attivazione del pod, finché non individui quale app causa il problema. Se individui nuove app problematiche, faccelo sapere sul canale Discord #omnipod-dash.
```

   ![android_nearby_dev](../images/android_16/android_nearby_dev.png)

5. Per revocare il permesso, tocca **Non consentire (1)**, poi tocca **Non consentire comunque (2)**. Se hai fatto tutto bene, vedrai **Non consentire (3)** come opzione selezionata. Ora puoi tornare al menu **Dispositivi nelle vicinanze** toccando la **freccia indietro (4)** e cambiare questa impostazione per altre app, se serve.

   ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dev.png) ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow_anyway.png)  ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow.png)

(bluetoothtroubleshooting-re-enable-nearby-device-permission)=

### Come riattivare il permesso "Dispositivi nelle vicinanze" per le app di sistema e le altre app:

1. Se serve, leggi la sezione **"Come togliere l'autorizzazione 'Nearby device' ad altre app"** per sapere come arrivare alle impostazioni della privacy delle app; poi, quando sei nella configurazione **Nearby device** (Dispositivi nelle vicinanze), vai al punto 2.

2. Scorri l'elenco delle app e tocca l'app a cui vuoi concedere il permesso **Dispositivi nelle vicinanze**.

   In questa guida, l'app a cui concediamo il permesso è **Android Auto (1)**.

   Noterai che **Android Auto (1)** non compare più nell'elenco delle app dopo la revoca del permesso. Succede perché l'app **Android Auto** è un' **app di sistema** e, per impostazione predefinita, le app di sistema sono nascoste.

   ![android_auto_nearby_dev_missing](../images/android_16/android_auto_nearby_dev_missing.png)

3. Per mostrare le app di sistema nascoste, tocca il **menu a tre puntini (⋮) (1)** in alto a destra, poi **"Mostra sistema" (2)**. Ora dovresti vedere nell'elenco l'app di sistema nascosta **Android Auto (3)**.

```{admonition} Find your app
:class: tip
Se hai revocato il permesso a un'app, scorri in basso fino a trovare l'elenco delle app revocate, più in fondo.
```

   ![android_auto_nearby_dev_missing_hamburger](../images/android_16/android_auto_nearby_dev_missing_hamburger.png) ![android_auto_nearby_show_system](../images/android_16/android_auto_nearby_show_system.png) ![android_nearby_dev_system](../images/android_16/android_nearby_dev_system.png)

5. Segui al contrario le istruzioni di **"Come togliere l'autorizzazione 'Nearby device' ad altre app"** per riattivare le autorizzazioni per ogni app.

---

(bluetoothtroubleshooting-android-15-bluetooth-connection-problems)=

## Android 15: frequenti problemi di connessione Bluetooth

Dopo un aggiornamento di Android o il passaggio a un telefono recente, **AAPS** perde spesso la connessione Bluetooth con il micro. Il problema sparisce per un po' quando riavvii il telefono. Se usi **Omnipod DASH** e il tuo telefono ha Android 15, attivare l'impostazione **Bonding Bluetooth** può aiutare a rendere più stabile la connessione Bluetooth. Per attivarla:

```{admonition} Android 16
:class: warning
Attiva **Bonding Bluetooth** solo con Android 15, e solo se hai problemi di connessione. NON attivare il bonding con Android 16.
```

1. Apri le [impostazioni di Dash](#omnipod-dash-settings): apri la schermata del micro DASH con **Gestisci** > **Micro** e tocca l'icona **Impostazioni** (ingranaggio) in alto a destra.

   ![La schermata del micro DASH](../images/v4/Pumps/dash_pump_screen.png)

2. Apri la sezione **Impostazioni avanzate** e attiva **Bonding Bluetooth**.

   ![Bonding Bluetooth nella sezione Impostazioni avanzate](../images/v4/Pumps/dash_settings_advanced.png)

3. Se il telefono mostra una richiesta di accoppiamento, accettala.

4. Riavvia il telefono.
