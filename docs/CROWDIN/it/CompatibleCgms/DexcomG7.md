# Dexcom G7, ONE+ e Stelo


## Fundamental in advance

Noteworthy is the fact that the G7, ONE+ and Stelo systems, compared to the G6, do not smooth the values, neither in the app, nor in the reader. More details about this [here](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app).

```{admonition} Smoothing method 
Read [Smoothing method](../CompatibleCgms/SmoothingBloodGlucoseData.md) suggestions to use for Dexcom G7/ONE+/Stelo
```

## 1. xDrip (direct connection to G7, ONE+ or Stelo)

- xDrip connects to the sensor itself: uninstall the Dexcom app, as only one app can connect to the sensor. To keep the Dexcom app, use [xDrip Companion App](#DexcomG7-xdrip-companion-app) instead.
- Segui le istruzioni qui: [xDrip G7, ONE+ e Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html). A recent xDrip release is required — see the linked page for the minimum version.
- Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).

- Adjust the xDrip settings according to the explanations on the xDrip settings page [xDrip settings](../CompatibleCgms/xDrip.md).

## 2. Build Your Own Dexcom App (solo G7)

```{admonition} Old app version
:class: warning
Dexcom BYODA is now a very old version of the app and cannot be updated. Non disponibile per ONE+ o Stelo.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) supports local broadcast to AAPS

-   Questa app ti permette di usare il tuo Dexcom G7 con qualsiasi smartphone Android.
-   Disinstalla l'app Dexcom originale
-   Installa l'apk scaricato
-   Inserisci il codice del sensore nell'app modificata
-   Dopo poco tempo BYODA dovrebbe ricevere il segnale del sensore.

(DexcomG7-xdrip-companion-app)=

## 3. xDrip Companion App (G7, ONE+ e Stelo)

The official Dexcom app stays connected to the sensor. xDrip reads the glucose values from the notifications of the Dexcom app and sends them to **AAPS**.

```{admonition} Not a trusted data source
:class: note
**AAPS** non considera xDrip in modalità Companion App una [origine dati di glicemia affidabile](#GettingStarted-TrustedBGSource): gli SMB non sono permessi sempre.

Per leggere le notifiche dell'app Dexcom senza xDrip, come origine dati affidabile, usa il [Lettore Notifiche](#DexcomG7-notification-reader).
```

### Leggere le notifiche dell'app Dexcom

- Tieni l'app Dexcom installata e collegata al sensore. Le sue notifiche devono restare visibili: non silenziarle e non nasconderle.
- Scarica e installa [xDrip](https://github.com/NightscoutFoundation/xDrip). Use the same glucose units in xDrip as in the Dexcom app.
- In xDrip vai su **Settings** > **Hardware Data Source** e seleziona **Companion App**.

  ![xDrip Hardware Data Source: Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip chiede l'autorizzazione a leggere le notifiche. Tap **OK**, then select **xDrip** in the list and turn on **Allow notification access**.

  ![Elenco dell'accesso alle notifiche](../images/xDrip_Companion_NotificationAccess1.png)

- If **Allow notification access** is greyed out (*Controlled by Restricted Setting*), Android blocks it because xDrip was not installed from the Play Store:

  ![Accesso alle notifiche controllato da un'impostazione con restrizioni](../images/xDrip_Companion_Restricted.png)

  Open the xDrip app info (long press the xDrip icon > **App info**), tap the three dots menu at the top right and select **Allow restricted settings**. Poi torna alla schermata dell'accesso alle notifiche e consentilo.

  ![App info: Allow restricted settings](../images/xDrip_Companion_AllowRestricted.png)

  ![Accesso alle notifiche consentito per xDrip](../images/xDrip_Companion_NotificationAccess2.png)

- Le letture compaiono in xDrip quando l'app Dexcom mostra un nuovo valore. Se non compare nulla, potresti dover avviare un sensore in xDrip: questo non ha effetto sul sensore reale. In questa modalità Stelo dà una lettura ogni 15 minuti.

### Companion Bluetooth (G7)

When the Dexcom app is connected to a G7 sensor, xDrip can also listen to the readings the sensor sends to the Dexcom app over Bluetooth. xDrip does not pair with the sensor and you do not need to enter the sensor code: the Dexcom app stays in control.

With **Companion Bluetooth**, xDrip gets the exact time and trend of each reading from the sensor, instead of the time the notification appeared, and fills gaps when the phone was out of range (backfill).

- In xDrip vai su **Settings** > **Less common settings** > **Bluetooth Settings** e attiva **Companion Bluetooth**.

  ![xDrip Bluetooth Settings: Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- This does not work on all phones and Android versions. Disable it if you see problems.
- If an old Dexcom sensor is still in the phone's Bluetooth list, xDrip might listen to the wrong one: in Android **Settings** > **Connected devices**, forget sensors you no longer use.
- Companion Bluetooth is made for the G7. With ONE+ and Stelo, rely on notifications.

### Configurazione in AAPS

- Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).
- Adjust the xDrip settings according to the explanations on the xDrip settings page [xDrip settings](../CompatibleCgms/xDrip.md).

## 4. Juggluco (G7 e ONE+)

Version 9.0+ required

- Disable the app previously connected to the sensor: Uninstall the app or use "Force Stop." Disattiva l'autorizzazione "Dispositivi nelle vicinanze" nelle impostazioni dell'app. Restrict the app's battery usage.

- Forget the sensor in Bluetooth settings: In Android settings, find the sensor in bonded devices and select "Forget." I nomi dei sensori Dexcom G7 iniziano con DXCM.

- Avoid interference from other sensors: Keep old Dexcom sensors out of Bluetooth range.

- Collega il sensore G7 a Juggluco: apri Juggluco → menu a sinistra → Photo. Scan the data matrix on the G7 sensor's applicator. Wait up to 5 minutes for Juggluco to find the sensor.

- Pairing requirements: Agree to pair the sensor with Juggluco. Ensure the screen isn’t locked during pairing. If pairing fails, wait 5 minutes before trying again.

- Exception: Wear OS watches can bond without pressing an agree button.

(DexcomG7-notification-reader)=

## 5. Lettore Notifiche (G7, ONE+ e Stelo)

The official Dexcom app stays connected to the sensor. **AAPS** legge il valore della glicemia direttamente dalla notifica dell'app Dexcom, senza nessun'altra app in mezzo.

```{admonition} Trusted data source
:class: note
Le letture delle app Dexcom G7, ONE+ e Stelo sono una [origine dati di glicemia affidabile](#GettingStarted-TrustedBGSource): gli SMB possono essere permessi sempre.
```

Rispetto agli altri metodi di questa pagina, il Lettore Notifiche ha dei limiti:

- **Nessuna freccia di tendenza** e **nessun backfill**: le letture mancate mentre il telefono era spento o fuori portata vanno perse.
- Ogni lettura riceve l'ora in cui è comparsa la notifica, non l'ora esatta della lettura del sensore.
- Vengono letti solo i valori tra 40 e 405 mg/dL (tra 2,2 e 22,5 mmol/L). "LOW" e "HIGH" non vengono letti.
- Stelo dà una lettura ogni 15 minuti.

### Configura l'app Dexcom

- Tieni l'app Dexcom installata e collegata al sensore.
- Controlla che l'app Dexcom mostri il valore attuale di glicemia nella sua notifica. Le sue notifiche devono restare visibili: non silenziarle e non nasconderle.
- Usa nell'app Dexcom la stessa unità di misura della glicemia (mg/dL o mmol/L) di **AAPS**. Altrimenti **AAPS** non può leggere il valore.

### Configurazione in AAPS

- Seleziona **Lettore Notifiche** in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source) e conferma il cambio.

  ![Sorgente Glicemia: Lettore Notifiche selezionato](../images/NotificationReader_BgSource.png)

- Di nuovo nella schermata principale, **AAPS** mostra **Permessi richiesti**. Accanto ad **Accesso notifiche**, tocca **Concedi**.

  ![Permessi richiesti: Accesso notifiche](../images/NotificationReader_Permissions.png)

- Android apre il suo elenco dell'accesso alle notifiche (il nome dipende dalla tua versione di Android, per esempio *Notification read, reply & control*). Seleziona **AAPS**, attiva **Allow notification access** e conferma con **Allow**.

  ![Android chiede di consentire l'accesso alle notifiche per AAPS](../images/NotificationReader_AllowDialog.png)

  Android avvisa che **AAPS** potrebbe leggere tutte le tue notifiche. **AAPS** legge solo le notifiche delle app CGM supportate e ignora tutte le altre.

  ![Accesso alle notifiche consentito per AAPS](../images/NotificationReader_AccessOn.png)

- Se **Allow notification access** è grigio (*Controlled by Restricted Setting*), Android lo blocca perché **AAPS** non è stato installato dal Play Store. Apri le info dell'app **AAPS** (tieni premuta l'icona di **AAPS** > **App info**), tocca il menu con i tre puntini in alto a destra e seleziona **Allow restricted settings**. Poi torna alla schermata dell'accesso alle notifiche e consentilo.
- Le letture compaiono in **AAPS** quando l'app Dexcom mostra un nuovo valore.

```{warning}
Se la notifica dell'app Dexcom mostra più di un valore di glicemia, o nessuno, **AAPS** ignora quella notifica.
```
