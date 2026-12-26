# Dexcom G6 e ONE

## Prima le basi

-   Segui i consigli generali sull'igiene del CGM e sul posizionamento del sensore [qui](../CompatibleCgms/GeneralCGMRecommendation.md).

## Consigli generali per fare loop con G6 e ONE

- I trasmettitori più recenti si chiamano Firefly. I sensori non possono essere riavviati senza rimuovere il trasmettitore, che a sua volta non può essere resettato. Inoltre non generano dati grezzi.

- Se riavvii i sensori, assicurati di essere pronto a calibrare e tieni d'occhio le variazioni.

- Il pre-soak del G6/ONE con calibrazione di fabbrica può dare risultati variabili. Se fai il pre-soak, per ottenere i risultati migliori probabilmente dovrai calibrare il sensore.

Leggi di più nell'[articolo](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/) pubblicato da Tim Street su [www.diabettech.com](https://www.diabettech.com).

## Se usi G6 o ONE con xDrip

- Se non l'hai già fatto, scarica [xDrip](https://github.com/NightscoutFoundation/xDrip) e regola le sue impostazioni seguendo la [pagina delle impostazioni di xDrip](../CompatibleCgms/xDrip.md).
- Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).
- I trasmettitori Dexcom G6 e ONE possono essere collegati nello stesso momento al ricevitore Dexcom (oppure al micro t:slim) e a un'app sul tuo telefono.
- Se usi xDrip come ricevitore, disinstalla prima l'app Dexcom. **Non puoi collegare xDrip e l'app Dexcom al trasmettitore nello stesso momento!**
- Se ti serve Clarity e vuoi usare gli allarmi di xDrip, usa [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (solo G6) con broadcast locale verso xDrip.
- Puoi anche usare xDrip come app companion dell'app Dexcom ufficiale, ma le letture di glicemia potrebbero arrivare in ritardo. Per leggere le notifiche dell'app Dexcom senza xDrip, come origine dati affidabile, usa il [Lettore Notifiche](#DexcomG6-notification-reader).
- Con i trasmettitori attuali xDrip usa sempre l'[algoritmo nativo](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) del trasmettitore: non c'è motivo di disattivarlo. I [riavvii preventivi](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) funzionano solo sui trasmettitori vecchi (firmware 1.6.5.25 o precedente), dove servono a evitare che il sensore si fermi dopo 10 giorni. I trasmettitori recenti (Firefly) li ignorano. Leggi [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) prima di provare a riavviare un sensore.
- Tutto ciò che riguarda il sensore e il trasmettitore è descritto nella [pagina Dexcom di xDrip](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## Se usi il G6 con Build Your Own Dexcom App

```{admonition} Old app version
:class: warning
Dexcom BYODA è ormai una versione molto vecchia dell'app e non può essere aggiornata.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) supporta il broadcast locale verso AAPS e/o xDrip

-   Questa app ti permette di usare il tuo Dexcom G6 con qualsiasi smartphone Android.
-   Disinstalla l'app Dexcom originale o l'app Dexcom modificata, se ne hai usata una (**non fermare** il sensore in funzione)
-   Installa l'apk scaricato
-   Inserisci il codice del sensore e il numero di serie del trasmettitore nell'app modificata.
-   Nelle impostazioni del telefono vai su app > Dexcom G6 > autorizzazioni > autorizzazioni aggiuntive e premi 'Access Dexcom app'.
-   Dopo poco tempo BYODA dovrebbe ricevere il segnale del trasmettitore.

### Impostazioni per AAPS

-   Seleziona **BYODA** in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).

-   Se non ricevi nessun valore, seleziona un'altra origine dati e poi seleziona di nuovo **BYODA**. Così AAPS richiede di nuovo le autorizzazioni per stabilire la connessione tra AAPS e il broadcast di BYODA.

### Impostazioni per xDrip

-   Seleziona '640G/Eversense' come origine dati.
-   In xDrip devi eseguire il comando 'start sensor' per ricevere i valori. Questo non influisce sul tuo sensore attuale, controllato da Build Your Own Dexcom App.

(DexcomG6-notification-reader)=
## Se usi G6 o ONE con il Lettore Notifiche

L'app ufficiale Dexcom G6 o ONE resta collegata al trasmettitore. **AAPS** legge il valore della glicemia direttamente dalla notifica dell'app Dexcom, senza nessun'altra app in mezzo.

```{admonition} Trusted data source
:class: note
Le letture delle app Dexcom G6 e ONE sono una [origine dati di glicemia affidabile](#GettingStarted-TrustedBGSource): gli SMB possono essere permessi sempre.
```

Rispetto a BYODA o xDrip, il Lettore Notifiche ha dei limiti:

- **Nessuna freccia di tendenza dall'app**: **AAPS** calcola da solo la tendenza dalle tue letture degli ultimi 4-15 minuti. Subito dopo un vuoto, una lettura non ha la freccia di tendenza.
- **Nessun recupero dei dati mancanti (backfill)**: le letture perse mentre il telefono era spento o fuori portata vanno perse.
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
## Risoluzione problemi G6 e ONE

### Risoluzione problemi specifica per Dexcom G6/ONE

-   Scorri fino a **Troubleshooting** [qui](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### Risoluzione problemi generale

La risoluzione problemi generale per i CGM è [qui](#general-cgm-troubleshooting).

### Nuovo trasmettitore con sensore in funzione

Se cambi il trasmettitore mentre il sensore è in funzione, puoi provare a rimuovere il trasmettitore senza rovinare il supporto del sensore. Puoi trovare un video [qui](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). Se scegli invece [questa soluzione](https://youtu.be/tx-kTsrkNUM), fai attenzione a non [danneggiare i contatti del sensore](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html) con la striscia.
