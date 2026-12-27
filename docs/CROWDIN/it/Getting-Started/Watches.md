(smartwatches-and-aaps)=
# Smartwatch e AAPS

Puoi usare vari smartwatch per vedere alcune delle informazioni di **AAPS** o per eseguire azioni da remoto.

Per controllare **AAPS** (micro e sensore) direttamente dallo smartwatch servono orologi Android completi (considerati come piccoli [smartphone](./Phones.md)).

Alcuni smartwatch ti permettono di inserire trattamenti, e altro, ma è comunque il telefono a gestire **AAPS**.

Gli smartwatch sono sempre più usati con **AAPS**, _sia_ da adulti con diabete sia da chi si prende cura di bambini con diabete (caregiver e genitori).

## Vantaggi generali di usare uno smartwatch con **AAPS**


A seconda del modello, puoi usare uno smartwatch con **AAPS** in molti modi diversi. Puoi usarlo per controllare **AAPS** in tutto o in parte, o semplicemente per vedere da remoto la glicemia, l'insulina attiva (IOB) e altri parametri.

Collegare uno smartwatch ad **AAPS** può essere utile in molte situazioni, per esempio quando guidi un'auto o una moto/bici e durante l'attività fisica. Per alcune persone guardare un orologio (in una riunione, a una festa, a tavola ecc.) è più discreto che guardare il telefono. Dal punto di vista della sicurezza, uno smartwatch può essere utile anche quando sei in giro: puoi tenere il telefono con **AAPS** fuori vista (per esempio in una borsa) e usare comunque lo smartwatch per il controllo remoto.

## Vantaggi specifici per genitori e caregiver che usano **AAPS**

Per un bambino, se il suo telefono **AAPS** è vicino, chi si prende cura di lui può usare uno smartwatch per controllare o fare modifiche senza dover usare il telefono **AAPS**. È utile, per esempio, se il telefono con **AAPS** è nascosto in una cintura porta-micro.

Uno smartwatch si può usare _in aggiunta_ alle opzioni basate sul TELEFONO per il controllo remoto o per [il solo monitoraggio](../RemoteFeatures/FollowingOnly.md), oppure come _alternativa_.

Inoltre, a differenza dei telefoni di genitori e caregiver (che dipendono dalla rete mobile o dal Wi-Fi), gli smartwatch collegati via Bluetooth possono essere utili in luoghi isolati, come una grotta, una barca o a metà di una montagna. Se i due dispositivi (telefono con **AAPS** e smartwatch) sono sulla stessa rete Wi-Fi, possono comunicare anche via Wi-Fi.

## Diversi tipi di interazione tra smartwatch e AAPS

Al momento ci sono cinque modi principali di usare gli smartwatch con **AAPS**. Li vedi nella tabella qui sotto: 

| Configurazione dello smartwatch | Funzioni                                                 | Requisiti                                                                                                                                                                                                                                                                                                                       |
| ------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Autonomo                        | AAPS senza telefono                                      | Smartwatch Android completo (controlla la versione minima di Android)</br> con **app-fullRelease**                                                                                                                                                                                                                              |
| Controllo remoto completo       | La maggior parte delle funzioni di AAPS                  | Smartwatch **Wear OS** Android (controlla Android/API)</br>con **wear-fullRelease**                                                                                                                                                                                                                                             |
| Controllo remoto                | Funzioni di AAPSClient                                   | Smartwatch **Wear OS** Android (controlla Android/API)</br>con **[wear-aapsclientRelease](https://github.com/nightscout/AndroidAPS/releases)**                                                                                                                                                                                  |
| Controllo remoto                | Alcune funzioni di AAPSClient                            | Orologi Garmin</br>(solo vecchie configurazioni Samsung Tizen e Fitbit, sconsigliate)</br>Vedi sotto.                                                                                                                                                                                                                           |
| Visualizzazione                 | Glicemia, tendenza, IOB, COB, stato del loop e del micro | Molti smartwatch, tramite un'app companion sul telefono con **AAPS** che riceve il broadcast delle [App companion esterne](#watches-external-companion-apps): [WatchDrip+](https://bigdigital.home.blog/) (Xiaomi, Amazfit), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (Wear OS), G-Watch</br>Vedi sotto. |

## Prima di comprare uno smartwatch…

Il modello di smartwatch da comprare dipende dalle funzioni che vuoi. Puoi trovare informazioni utili nella [pagina Telefoni](#Phones-list-of-tested-phones), che include un elenco di telefoni testati con anche alcuni smartwatch.

Tra le marche di orologi più usate ci sono Samsung Galaxy, Garmin, Fossil e Mi band. Le diverse opzioni riassunte nella tabella qui sopra sono spiegate meglio qui sotto, per aiutarti a decidere quale smartwatch è giusto per te.

Se colleghi uno smartwatch ad **AAPS** su un telefono per interagire con **AAPS** da remoto, devi anche controllare che i due dispositivi siano compatibili, soprattutto se hai un telefono vecchio o poco comune.

In generale, se vuoi solo seguire i valori di glicemia senza interagire con **AAPS**, puoi scegliere tra una gamma più ampia di orologi economici e più semplici.

Il modo migliore per scegliere uno smartwatch è cercare i post sugli "watch" nei gruppi Discord o Facebook di **AAPS**. Leggi le esperienze degli altri e, se i vecchi post non rispondono alla tua domanda, scrivi la tua.

## Android completo

Sembra un'opzione interessante, vero? Però al momento solo pochi appassionati stanno facendo prove con **AAPS** su un orologio autonomo. Esiste un numero limitato di smartwatch con un'interfaccia accettabile che funzionano bene anche con l'uso autonomo di **AAPS** e della tua app CGM. I modelli più usati includono LEMFO LEM 15 Pro e 16. Devi caricare sull'orologio l'apk "full" di **AAPS** (quello che di solito si installa su uno smartphone) e non l'apk "wear" di **AAPS**.

Non esiste una specifica chiara che dica se un orologio funzionerà bene per usare **AAPS** in modo autonomo, ma questi parametri ti aiutano:

1)  Android 12 o successivo. 2)  Poter togliere il quadrante dalla modalità "quadrata", per avere un testo più grande e più facile da leggere. 3)  Ottima autonomia della batteria. 4)  Buona portata del Bluetooth.

La maggior parte dei problemi degli orologi con **AAPS** autonomo nasce dallo schermo minuscolo e dal fatto che l'interfaccia attuale dell'app AAPS completa non è stata progettata per un orologio. Per lo schermo piccolo potresti preferire usare un pennino per modificare le impostazioni di **AAPS** sull'orologio, e alcuni pulsanti di AAPS potrebbero non essere visibili sullo schermo dell'orologio.

Altre difficoltà: è difficile ottenere un'autonomia sufficiente, e gli orologi con batteria adeguata sono spesso ingombranti e spessi. Gli utenti segnalano problemi con il sistema operativo e le impostazioni di risparmio energetico, difficoltà ad avviare i sensori sull'orologio, scarsa portata del Bluetooth (per mantenere la connessione sia con il sensore sia con il micro) e resistenza all'acqua dubbia. Nelle foto qui sotto vedi alcuni esempi.

![immagine](../images/watches/watch_standalone_aaps_and_xdrip.png)

Se ti interessa configurare un orologio autonomo, leggi i post e i commenti nel gruppo Facebook di **AAPS** (buone parole di ricerca sono “standalone” e “Lemfo”) e su Discord per avere più informazioni.

## Wear OS

Il codice di **AAPS** contiene un'estensione dell'app che puoi installare sugli [smartwatch **Wear OS**](https://wearos.google.com/#oem-carousel).

![Configurazione > Comunicazione con Smartwatch attivata](../images/v4/Configuration/configuration_communication_wear.png)

Verifica che il tuo smartwatch soddisfi i [requisiti](#maintenance-android-version-aaps-version) di **AAPS**.

### Che cos'_è_ Wear OS?

Le prime tre opzioni per smartwatch richiedono che sull'orologio sia installato **Wear OS**.

**Wear OS** è il sistema operativo di alcuni smartwatch Android moderni. Se la descrizione dello smartwatch indica solo _compatibilità_ con Android e iOS, non significa che usi Wear OS. Potrebbe avere un altro sistema operativo del produttore, non compatibile con **AAPS**. Per installare e usare qualsiasi versione di **AAPS** o **AAPSClient**, lo smartwatch deve avere **Wear OS 3.0, 3.2 o 3.5** (Android 11, API level 30) **o successivo**. Ogni versione di Wear OS segue la versione di Android su cui si basa: **Wear OS 3** è Android 11 (API level 30), **Wear OS 4** è Android 13 (API level 33), **Wear OS 5** è Android 14 (API level 34) e **Wear OS 6** è Android 16 (API level 36). Gli orologi con Wear OS 2 non possono usare **AAPS**.

Se installi il wear.apk di **AAPS** su un orologio **Wear OS**, puoi scegliere tra vari quadranti personalizzati di **AAPS**. Oppure puoi usare un normale quadrante per smartphone, con le informazioni di **AAPS** mostrate in piccoli riquadri chiamati "complicazioni". Una complicazione è qualsiasi elemento mostrato sul quadrante oltre all'ora.

```{note}
Le recenti modifiche a **Wear OS** rendono sempre meno funzionanti i quadranti personalizzati di **AAPS** (più alta è la versione di Wear OS, più gravi sono i problemi), mentre le **complicazioni** continuano a funzionare. Prima di comprare o aggiornare un orologio, leggi [Modifiche ai quadranti Wear OS](#wearos-watchface-changes).
```


### Come potrebbe apparire il mio smartwatch?

Dopo aver [installato **AAPS** sul tuo orologio](../WearOS/WearOsSmartwatch.md), puoi scegliere automaticamente il tuo quadrante preferito tra quelli dedicati ad **AAPS**. Sulla maggior parte degli orologi, basta tenere premuto sulla schermata principale finché la schermata si rimpicciolisce, poi scorrere verso destra per scegliere un altro quadrante:

![immagine](../images/watches/watchfaces_aaps_selection.png)

Questi sono i quadranti di base inclusi in **AAPS**. Ce ne sono [altri](#WearOS_changing-to-AAPS-watchface) e puoi usare anche le [complicazioni](#Watchfaces-complications).

### Come uso ogni giorno un orologio Wear OS?

Trovi altri dettagli sui quadranti e sull'uso quotidiano, compreso come creare (e condividere) un quadrante personalizzato, nella sezione [AAPS su smartwatch Wear OS](../WearOS/WearOsSmartwatch.md).

(Watchfaces-tizen)=

(watches-external-companion-apps)=

## App companion esterne

**AAPS** può trasmettere il suo stato ad altre app installate sullo stesso telefono: glicemia e tendenza, IOB, COB, basale e basale temporanea, nome del profilo, stato del loop, batteria del telefono e del micro, livello del serbatoio e avanzamento del bolo. Diverse app companion per orologi leggono questo broadcast e mostrano i dati su orologi che **AAPS** non supporta direttamente. Per inviare i dati, attiva **App companion esterne** in **Configurazione** > **Comunicazione** (vedi [App companion esterne](#external-companion-apps) nella pagina Configurazione). Il broadcast viene inviato a ogni nuova lettura e non si può richiedere: un pulsante di aggiornamento nell'app companion non ha alcun effetto su **AAPS**.

![Configurazione > Comunicazione: la scheda App companion esterne](../images/v4/Configuration/configuration_external_companion_apps.png)

App companion che usano questo broadcast:

- [WatchDrip+](https://bigdigital.home.blog/) per gli orologi Xiaomi e Amazfit, vedi [Orologi Xiaomi e Amazfit](#watches-xiaomi-amazfit) più sotto.
- [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) per orologi Wear OS, come complicazione o widget. È un'alternativa utile sulle versioni di Wear OS dove i quadranti di **AAPS** non sono affidabili, vedi [AAPS su smartwatch Wear OS](../WearOS/WearOsSmartwatch.md). La sua app companion GlucoDataAuto mostra gli stessi dati in auto con Android Auto.
- [App G-Watch](https://play.google.com/store/apps/details?id=sk.trupici.g_watch) per gli orologi Samsung Tizen e il suo successivo port per Wear OS. Nelle versioni precedenti di **AAPS** il plugin si chiamava **Samsung Tizen**, dal nome di questa app.

```{warning}
L'**app G-Watch** e il suo port per **Wear OS** non sono più mantenuti, e Samsung ha spostato i suoi smartwatch da Tizen a Wear OS. G-Watch è utile solo per configurazioni esistenti e più vecchie e non è consigliato per una nuova installazione. Per le ultime novità consulta il [gruppo Facebook](https://www.facebook.com/groups/gwatchapp) dedicato.
```

(Watchfaces-garmin)=

## Garmin

Nello store Garmin ConnectIQ ci sono alcuni quadranti per Garmin che si integrano con [AAPS](https://apps.garmin.com/search?keywords=androidaps).

![Configurazione > Comunicazione: la scheda Garmin](../images/v4/Configuration/configuration_garmin.png)

[AAPS Glucose Watch](https://apps.garmin.com/apps/3d163641-8b13-456e-84c3-470ecd781fb1) si integra direttamente con **AAPS**. Mostra lo stato del loop (insulina attiva, basale temporanea) oltre alle letture della glicemia, e invia ad **AAPS** le letture della frequenza cardiaca. È disponibile nello store ConnectIQ; attiva il plugin **Garmin** in **Configurazione → Comunicazione**. ![Quadrante AAPS Glucose Watch con campi numerati](../images/watches/Garmin_WF-annotated.png)

1. Valori di glicemia più alto e più basso nel grafico
2. Variazione della glicemia al minuto
3. Insulina attiva (IOB)
4. Tempo dall'ultima lettura della glicemia (minuti:secondi)
5. Basale temporanea, come percentuale della basale del profilo
6. Grafico della glicemia delle ultime 2 ore
7. Valore attuale della glicemia



## Fitbit

```{warning}
Google sta spostando Fitbit in Google Health e sta rimuovendo app e quadranti di terze parti dagli orologi Fitbit nell'UE. I quadranti Fitbit quindi **non sono più un'opzione consigliata**, e comprare un Fitbit da usare con **AAPS** è sconsigliato.
```

Per gli orologi Fitbit che hai già, le [pagine web di Nightscout](https://nightscout.github.io/nightscout/wearable/#fitbit) elencano alcune opzioni solo per il monitoraggio, come [Glance](https://glancewatchface.com/). Anche questi sono quadranti di terze parti, quindi vale la stessa restrizione dell'UE.

## Solo monitoraggio

Questi smartwatch mostrano alcune informazioni di **AAPS**; alcuni richiedono altre app.

Esistono molti smartwatch economici che possono solo mostrare i dati. Se usi Nightscout, trovi una buona panoramica di tutte le opzioni [qui](https://nightscout.github.io/nightscout/wearable/#)

Ecco alcuni orologi per il solo monitoraggio, molto usati dagli utenti di **AAPS**:

(watches-xiaomi-amazfit)=
### Orologi Xiaomi e Amazfit

**WatchDrip+** è un'app companion sviluppata dalla community che mostra i dati di glicemia e del loop su vari modelli di smartwatch, soprattutto delle marche Xiaomi (_ad es._ Mi Band) e Amazfit:

![immagine](../images/watches/watch_watchdrip_plus.png)

Dalla versione 0.5, **WatchDrip+** legge i dati direttamente da **AAPS**, senza xDrip+ come intermediario. Sul telefono con **AAPS**:

1. Attiva **App companion esterne** in **Configurazione** > **Comunicazione**, vedi [sopra](#watches-external-companion-apps). Fornisce glicemia attuale, delta, freccia di tendenza, IOB e stato del micro.
2. Attiva il plugin **xDrip** in **Configurazione** > **Comunicazione** e attiva **Invia lo status a xDrip+** nelle sue impostazioni. Fornisce la riga di stato IOB/COB, e il grafico della glicemia sull'orologio si riempie dopo qualche lettura.
3. Se xDrip+ è installato sul telefono, disattiva il suo **Broadcast Service API** (xDrip+ > Settings > Inter-app settings), così l'orologio non riceve i dati due volte. Se xDrip+ serviva solo a inoltrare i dati all'orologio, puoi disinstallarlo.

Il pulsante di aggiornamento di WatchDrip+ non ha alcun effetto con **AAPS**: i dati arrivano a ogni nuova lettura.


Puoi saperne di più su di loro, compreso come configurarli, sul [sito di WatchDrip+](https://bigdigital.home.blog/). Il vantaggio di questi orologi è che sono piccoli e relativamente economici. Sono un'opzione molto usata, soprattutto per i bambini e per chi ha polsi più piccoli.

### Orologio Pebble

![immagine](../images/watches/watch_pebble.png)

![immagine](../images/watches/watch_pebble_watchface.png)


Gli orologi Pebble ([ora fuori produzione](https://en.wikipedia.org/wiki/Pebble_(watch))) sono stati in vendita dal 2013 al 2016 e potresti ancora trovarli di seconda mano. Fitbit ha rilevato le attività di Pebble. Gli utenti Pebble possono usare il quadrante Urchin per vedere i dati di Nightscout. I dati che puoi mostrare includono IOB, la basale temporanea attiva e le previsioni. Se usi il loop aperto, puoi usare IFTTT per creare un'applet che, quando riceve una notifica da **AAPS**, invia un SMS o una notifica pushover.

### [Orologi Bluejay](https://bluejay.website/)


![Orologio BlueJay U3](../images/watches/bluejay_u3.png)


Sono dispositivi particolari che possono ricevere i dati della glicemia **direttamente** dal trasmettitore Dexcom. Non tutti sanno che i trasmettitori Dexcom G6/G7 trasmettono in realtà i dati della glicemia attuale su _due_ canali separati: un canale per il telefono e un canale medico. Gli orologi Bluejay si possono impostare per ricevere i dati della glicemia su uno dei due canali. Se **AAPS** usa il canale del telefono, gli orologi Bluejay possono usare il canale medico.

Il vantaggio principale è che l'orologio è indipendente sia dal telefono sia dal sistema di loop. Così, per esempio, se al mare o al parco divertimenti scolleghi il micro e il telefono con **AAPS** e sei fuori portata dal telefono con **AAPS**, puoi comunque ricevere le letture dal tuo Dexcom direttamente sull'orologio Bluejay.

Il **Bluejay GTS** originale è fuori produzione e non può leggere il Dexcom G7. I modelli successivi (U1, poi l'attuale **U3**, venduto in accesso anticipato al momento della stesura) sono orologi Android completi con xDrip, che raccolgono i dati direttamente dal Dexcom G6 e G7. Il produttore descrive l'orologio come uno strumento di ricerca, non per uso medico. Gli svantaggi segnalati sono che non sempre riceve una lettura ogni 5 minuti e che la batteria va ricaricata spesso. Consulta il [sito di Bluejay](https://bluejay.website/) per il modello attuale e la disponibilità.

### Apple Watch

Guarda [Nightscout sul tuo orologio](https://nightscout.github.io/nightscout/wearable/#).

Ora l'Apple Watch supporta la connessione diretta con il G7 e si può usare insieme ad **AAPS**.

