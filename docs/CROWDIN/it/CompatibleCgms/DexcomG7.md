# Dexcom G7, ONE+ e Stelo


## Cose fondamentali prima di iniziare

Da notare che i sistemi G7, ONE+ e Stelo, a differenza del G6, non applicano alcuno smoothing ai valori, né nell'app né nel lettore. Trovi più dettagli [qui](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app).

```{admonition} Smoothing method 
Leggi i consigli sul [metodo di smoothing](../CompatibleCgms/SmoothingBloodGlucoseData.md) da usare per Dexcom G7/ONE+/Stelo
```

## 1. xDrip (connessione diretta a G7, ONE+ o Stelo)

- xDrip si collega direttamente al sensore: disinstalla l'app Dexcom, perché al sensore può collegarsi una sola app. Se vuoi tenere l'app Dexcom, usa invece [xDrip Companion App](#DexcomG7-xdrip-companion-app).
- Segui le istruzioni qui: [xDrip G7, ONE+ e Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html). Serve una versione recente di xDrip: nella pagina collegata trovi la versione minima.
- Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).

- Regola le impostazioni di xDrip come spiegato nella pagina [impostazioni di xDrip](../CompatibleCgms/xDrip.md).

## 2. Build Your Own Dexcom App (solo G7)

```{admonition} Old app version
:class: warning
Dexcom BYODA è ormai una versione molto vecchia dell'app e non può essere aggiornata. Non disponibile per ONE+ o Stelo.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) supporta il broadcast locale verso AAPS

-   Questa app ti permette di usare il tuo Dexcom G7 con qualsiasi smartphone Android.
-   Disinstalla l'app Dexcom originale
-   Installa l'apk scaricato
-   Inserisci il codice del sensore nell'app modificata
-   Dopo poco tempo BYODA dovrebbe ricevere il segnale del sensore.

(DexcomG7-xdrip-companion-app)=

## 3. xDrip Companion App (G7, ONE+ e Stelo)

L'app Dexcom ufficiale resta collegata al sensore. xDrip legge i valori di glicemia dalle notifiche dell'app Dexcom e li invia ad **AAPS**.

```{admonition} Not a trusted data source
:class: note
**AAPS** non considera xDrip in modalità Companion App una [origine dati di glicemia affidabile](#GettingStarted-TrustedBGSource): gli SMB non sono permessi sempre.

Per leggere le notifiche dell'app Dexcom senza xDrip, come origine dati affidabile, usa il [Lettore Notifiche](#DexcomG7-notification-reader).
```

### Leggere le notifiche dell'app Dexcom

- Tieni l'app Dexcom installata e collegata al sensore. Le sue notifiche devono restare visibili: non silenziarle e non nasconderle.
- Scarica e installa [xDrip](https://github.com/NightscoutFoundation/xDrip). Usa in xDrip la stessa unità di misura della glicemia dell'app Dexcom.
- In xDrip vai su **Settings** > **Hardware Data Source** e seleziona **Companion App**.

  ![xDrip Hardware Data Source: Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip chiede l'autorizzazione a leggere le notifiche. Tocca **OK**, poi seleziona **xDrip** nell'elenco e attiva **Allow notification access**.

  ![Elenco dell'accesso alle notifiche](../images/xDrip_Companion_NotificationAccess1.png)

- Se **Allow notification access** è grigio (*Controlled by Restricted Setting*), Android lo blocca perché xDrip non è stato installato dal Play Store:

  ![Accesso alle notifiche controllato da un'impostazione con restrizioni](../images/xDrip_Companion_Restricted.png)

  Apri le info dell'app xDrip (tieni premuta l'icona di xDrip > **App info**), tocca il menu con i tre puntini in alto a destra e seleziona **Allow restricted settings**. Poi torna alla schermata dell'accesso alle notifiche e consentilo.

  ![Info app: Allow restricted settings](../images/xDrip_Companion_AllowRestricted.png)

  ![Accesso alle notifiche consentito per xDrip](../images/xDrip_Companion_NotificationAccess2.png)

- Le letture compaiono in xDrip quando l'app Dexcom mostra un nuovo valore. Se non compare nulla, potresti dover avviare un sensore in xDrip: questo non ha effetto sul sensore reale. In questa modalità Stelo dà una lettura ogni 15 minuti.

### Companion Bluetooth (G7)

Quando l'app Dexcom è collegata a un sensore G7, xDrip può anche ascoltare le letture che il sensore invia all'app Dexcom via Bluetooth. xDrip non si accoppia con il sensore e non devi inserire il codice del sensore: il controllo resta all'app Dexcom.

Con **Companion Bluetooth**, xDrip riceve dal sensore l'ora esatta e la tendenza di ogni lettura, invece dell'ora in cui è comparsa la notifica, e riempie i buchi quando il telefono era fuori portata (backfill).

- In xDrip vai su **Settings** > **Less common settings** > **Bluetooth Settings** e attiva **Companion Bluetooth**.

  ![xDrip Bluetooth Settings: Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- Non funziona su tutti i telefoni e su tutte le versioni di Android. Disattivalo se noti problemi.
- Se nell'elenco Bluetooth del telefono c'è ancora un vecchio sensore Dexcom, xDrip potrebbe ascoltare quello sbagliato: in Android **Settings** > **Connected devices** dimentica i sensori che non usi più.
- Companion Bluetooth è pensato per il G7. Con ONE+ e Stelo affidati alle notifiche.

### Configurazione in AAPS

- Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).
- Regola le impostazioni di xDrip come spiegato nella pagina [impostazioni di xDrip](../CompatibleCgms/xDrip.md).

## 4. Juggluco (G7 e ONE+)

Serve la versione 9.0 o successiva

- Disattiva l'app che era collegata al sensore: disinstalla l'app oppure usa "Forza arresto". Disattiva l'autorizzazione "Dispositivi nelle vicinanze" nelle impostazioni dell'app. Limita l'uso della batteria da parte dell'app.

- Dimentica il sensore nelle impostazioni Bluetooth: nelle impostazioni di Android trova il sensore tra i dispositivi associati e seleziona "Dimentica". I nomi dei sensori Dexcom G7 iniziano con DXCM.

- Evita interferenze da altri sensori: tieni i vecchi sensori Dexcom fuori dalla portata del Bluetooth.

- Collega il sensore G7 a Juggluco: apri Juggluco → menu a sinistra → Photo. Scansiona la data matrix sull'applicatore del sensore G7. Aspetta fino a 5 minuti perché Juggluco trovi il sensore.

- Requisiti per l'accoppiamento: accetta di accoppiare il sensore con Juggluco. Assicurati che lo schermo non sia bloccato durante l'accoppiamento. Se l'accoppiamento non riesce, aspetta 5 minuti prima di riprovare.

- Eccezione: gli orologi Wear OS possono collegarsi senza premere il pulsante di consenso.

(DexcomG7-notification-reader)=

## 5. Lettore Notifiche (G7, ONE+ e Stelo)

L'app Dexcom ufficiale resta collegata al sensore. **AAPS** legge il valore della glicemia direttamente dalla notifica dell'app Dexcom, senza nessun'altra app in mezzo.

```{admonition} Trusted data source
:class: note
Le letture delle app Dexcom G7, ONE+ e Stelo sono una [origine dati di glicemia affidabile](#GettingStarted-TrustedBGSource): gli SMB possono essere permessi sempre.
```

Rispetto agli altri metodi di questa pagina, il Lettore Notifiche ha dei limiti:

- **Nessuna freccia di tendenza dall'app**: **AAPS** calcola da solo la tendenza dalle tue letture degli ultimi 4-15 minuti. Subito dopo un vuoto, una lettura non ha la freccia di tendenza.
- **Nessun recupero dei dati mancanti (backfill)**: le letture perse mentre il telefono era spento o fuori portata vanno perse.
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
