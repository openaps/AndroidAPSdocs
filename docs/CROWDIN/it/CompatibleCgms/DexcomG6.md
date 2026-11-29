# Dexcom G6 e ONE

## Prima le basi

-   Follow general CGM hygiene and setting sensor recommendation [here](../CompatibleCgms/GeneralCGMRecommendation.md).

## General hints for looping with G6 and ONE

- Recent transmitters are called Firefly. Sensors cannot be restarted without removing the transmitter, which itself cannot be reset, they also do not generate raw data.

- If you are restarting sensors, ensure you are ready to calibrate and keep an eye on variation.

- Pre-soaking of the G6/ONE with factory calibration is likely to give variation in results. If you do pre-soak, then to get best results, you will probably need to calibrate the sensor.

Leggi di più nell'[articolo](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/) pubblicato da Tim Street su [www.diabettech.com](https://www.diabettech.com).

## Se usi G6 o ONE con xDrip

- If not already set up, download [xDrip](https://github.com/NightscoutFoundation/xDrip) and adjust its settings following the [xDrip settings page](../CompatibleCgms/xDrip.md).
- Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).
- The Dexcom G6 and ONE transmitters can simultaneously be connected to the Dexcom receiver (or alternatively the t:slim pump) and one app on your phone.
- Se usi xDrip come ricevitore, disinstalla prima l'app Dexcom. **Non puoi collegare xDrip e l'app Dexcom al trasmettitore nello stesso momento!**
- If you need Clarity and want to profit from xDrip alarms use the [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (only G6) with local broadcast to xDrip.
- Puoi anche usare xDrip come app companion dell'app Dexcom ufficiale, ma le letture di glicemia potrebbero arrivare in ritardo. Per leggere le notifiche dell'app Dexcom senza xDrip, come origine dati affidabile, usa il [Lettore Notifiche](#DexcomG6-notification-reader).
- xDrip always uses the transmitter's [native algorithm](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) with current transmitters; there is no reason to disable it. [Preemptive restarts](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) only function on old transmitters (firmware 1.6.5.25 or earlier), where they are needed to prevent the sensor stopping after 10 days; recent (Firefly) transmitters ignore them. See [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) before attempting any restart.
- Everything related to the sensor and transmitter themselves is documented on the [xDrip Dexcom page](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## Se usi il G6 con Build Your Own Dexcom App

```{admonition} Old app version
:class: warning
Dexcom BYODA is now a very old version of the app and cannot be updated.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) supports local broadcast to AAPS and/or xDrip

-   Questa app ti permette di usare il tuo Dexcom G6 con qualsiasi smartphone Android.
-   Uninstall the original Dexcom app or patched Dexcom app if you used one of those previously (**do not stop** the currently running sensor)
-   Installa l'apk scaricato
-   Inserisci il codice del sensore e il numero di serie del trasmettitore nell'app modificata.
-   Nelle impostazioni del telefono vai su app > Dexcom G6 > autorizzazioni > autorizzazioni aggiuntive e premi 'Access Dexcom app'.
-   Dopo poco tempo BYODA dovrebbe ricevere il segnale del trasmettitore.

### Impostazioni per AAPS

-   Seleziona **BYODA** in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).

-   If you don't receive any values select any other data source, then re-select **BYODA** to trigger the demand for permissions to establish the connection between AAPS and BYODA-broadcast.

### Impostazioni per xDrip

-   Select '640G/Eversense' as data source.
-   Command 'start sensor' must be performed in xDrip in order to receive values. This will not affect your current sensor controlled by Build Your Own Dexcom App.

(DexcomG6-notification-reader)=
## Se usi G6 o ONE con il Lettore Notifiche

L'app ufficiale Dexcom G6 o ONE resta collegata al trasmettitore. **AAPS** legge il valore della glicemia direttamente dalla notifica dell'app Dexcom, senza nessun'altra app in mezzo.

```{admonition} Trusted data source
:class: note
Le letture delle app Dexcom G6 e ONE sono una [origine dati di glicemia affidabile](#GettingStarted-TrustedBGSource): gli SMB possono essere permessi sempre.
```

Rispetto a BYODA o xDrip, il Lettore Notifiche ha dei limiti:

- **Nessuna freccia di tendenza** e **nessun backfill**: le letture mancate mentre il telefono era spento o fuori portata vanno perse.
- Ogni lettura riceve l'ora in cui è comparsa la notifica, non l'ora esatta della lettura del sensore.
- Vengono letti solo i valori tra 40 e 405 mg/dL (tra 2,2 e 22,5 mmol/L). "LOW" e "HIGH" non vengono letti.

### Configura l'app Dexcom

-   Lascia l'app Dexcom installata e collegata al trasmettitore.
-   Controlla che l'app Dexcom mostri il valore attuale di glicemia nella sua notifica. Le sue notifiche devono restare visibili: non silenziarle e non nasconderle.
-   Usa nell'app Dexcom la stessa unità di misura della glicemia (mg/dL o mmol/L) di **AAPS**. Altrimenti **AAPS** non può leggere il valore.

### Configurazione in AAPS

-   Seleziona **Lettore Notifiche** in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source) e conferma il cambio.

    ![Sorgente Glicemia: Lettore Notifiche selezionato](../images/NotificationReader_BgSource.png)

-   Di nuovo nella schermata principale, **AAPS** mostra **Permessi richiesti**. Accanto ad **Accesso notifiche**, tocca **Concedi**.

    ![Permessi richiesti: Accesso notifiche](../images/NotificationReader_Permissions.png)

-   Android apre il suo elenco dell'accesso alle notifiche (il nome dipende dalla tua versione di Android, per esempio *Notification read, reply & control*). Seleziona **AAPS**, attiva **Allow notification access** e conferma con **Allow**.

    ![Android chiede di consentire l'accesso alle notifiche per AAPS](../images/NotificationReader_AllowDialog.png)

    Android avvisa che **AAPS** potrebbe leggere tutte le tue notifiche. **AAPS** legge solo le notifiche delle app CGM supportate e ignora tutte le altre.

    ![Accesso alle notifiche consentito per AAPS](../images/NotificationReader_AccessOn.png)

-   Se **Allow notification access** è grigio (*Controlled by Restricted Setting*), Android lo blocca perché **AAPS** non è stato installato dal Play Store. Apri le info dell'app **AAPS** (tieni premuta l'icona di **AAPS** > **App info**), tocca il menu con i tre puntini in alto a destra e seleziona **Allow restricted settings**. Poi torna alla schermata dell'accesso alle notifiche e consentilo.
-   Le letture compaiono in **AAPS** quando l'app Dexcom mostra un nuovo valore.

```{warning}
Se la notifica dell'app Dexcom mostra più di un valore di glicemia, o nessuno, **AAPS** ignora quella notifica.
```


(DexcomG6-troubleshooting-g6)=
## Troubleshooting G6 and ONE

### Dexcom G6/ONE specific troubleshooting

-   Scroll down to **Troubleshooting** [here](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### General troubleshooting

General Troubleshooting for CGMs can be found [here](#general-cgm-troubleshooting).

### New transmitter with running sensor

If you happen to change transmitter during a running sensor session you might try to remove the transmitter without damaging the sensor mount. A video can be found [here](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). If you opt for [this solution](https://youtu.be/tx-kTsrkNUM) instead, you must be careful to avoid [damaging sensor contacts](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html) with the strip.
