# Monitoraggio remoto

![Monitorare i bambini](../images/remote_control_and_following/KidsMonitoring.png)

__AAPS__ offre diverse funzioni per il monitoraggio remoto dei bambini con diabete di tipo 1, e rende possibili anche i comandi remoti, che inviano istruzioni ad __AAPS__ a distanza. Allo stesso modo, __AAPSClient__ si può usare per il monitoraggio remoto, per seguire __AAPS__ del tuo partner o di un amico.

## Funzioni

- Il micro del bambino è controllato dal telefono del bambino con __AAPS__.
- Chi segue può vedere da remoto tutti i dati importanti, come glicemia, CHO attivi, insulina attiva e altro, usando l'**apk di AAPSClient** sul suo telefono Android (una versione di **AAPSClient** per iPhone è in sviluppo, vedi [AAPSClient](AapsClient.md)). Le impostazioni modificate in __AAPS__ si sincronizzano con __AAPSClient__ e viceversa.
- Chi si prende cura del bambino può ricevere allarmi con l'**app xDrip in modalità follower** sul proprio telefono Android, se è configurata la modalità companion di xDrip.
- Il controllo remoto di __AAPS__ con i [Comandi SMS](../RemoteFeatures/SMSCommands.md) è protetto dall'autenticazione a due fattori.
- Il controllo remoto tramite __AAPSClient__ usa il canale di comandi firmati introdotto in **AAPS** 4: il client deve prima essere **accoppiato** con il master (con un codice QR o un PIN) e ogni comando viene confermato ed eseguito dal master. Ogni telefono di chi segue può avere un proprio [ruolo](#client-master-control-roles), dalla sola lettura al controllo completo. Vedi [Controllo Master ↔ Client](#client-master-control).

## Strumenti e app per il monitoraggio remoto

- [Nightscout](https://nightscout.github.io/) nel browser web (soprattutto per vedere i dati).
- [__AAPSClient__](AapsClient.md) è una versione ridotta di __AAPS__ in grado di seguire __AAPS__ del master e, una volta **accoppiata**, di inviare comandi remoti: carboidrati, __Target Temporanei__, __Cambi profilo__ e perfino boli (vedi [Controllo Master ↔ Client](#client-master-control)). Le app sono 3: [AAPSClient, AAPSClient2 e AAPSClient3 da scaricare](https://github.com/nightscout/AndroidAPS/releases/), così chi segue può seguire fino a tre persone diverse dallo stesso telefono (per esempio due bambini con diabete di tipo 1, ognuno con il proprio account Nightscout e il proprio __AAPS__ master).
- Dexcom Follow, se usi l'app Dexcom originale (solo valori di glicemia).
- [xDrip](../CompatibleCgms/xDrip.md) in modalità follower (soprattutto valori di glicemia e **allarmi**).
- [Sugarmate](https://sugarmate.io/) o [Spike](https://spike-app.com/) su iOS (soprattutto valori di glicemia e **allarmi**).
- Alcuni utenti trovano utile uno strumento di accesso remoto completo come [TeamViewer](https://www.teamviewer.com/) per la risoluzione di problemi avanzata a distanza.

## Opzioni per lo smartwatch

Uno smartwatch può essere molto utile per gestire __AAPS__ con i bambini con T1D. Ci sono diverse possibilità:

- Opzione 1: se __AAPSClient__ è installato sul telefono di chi segue, l'[app AAPSClient WearOS](https://github.com/nightscout/AndroidAPS/releases/) si può installare su uno smartwatch compatibile collegato al telefono di chi segue. Mostra la __glicemia__ attuale, lo stato del loop e la cronologia dei boli, e permette di inserire carboidrati e di cambiare __Target Temporanei__ e __Profilo__. Se il client è **accoppiato** con il master, l'orologio può anche avviare un **bolo**: il comando passa dal client al master, che lo conferma e lo eroga (vedi [Controllo Master ↔ Client](#client-master-control)).
- Opzione 2: l'[app AAPS WearOS](../WearOS/WearOsSmartwatch.md) si può anche creare e installare su uno smartwatch compatibile, collegato al telefono del bambino ma indossato da chi segue. Include tutte le funzioni elencate sopra e anche la possibilità di erogare un bolo direttamente, senza dover togliere il telefono al bambino.
- Opzione 3: solo visualizzazione. Un orologio che **AAPS** non supporta direttamente (Xiaomi, Amazfit o un orologio Wear OS con una complicazione) può mostrare glicemia, IOB, CHO attivi e stato del loop tramite un'app companion come WatchDrip+ o GlucoDataHandler, alimentata dal plugin **App companion esterne** di **AAPS** o del telefono con **AAPSClient** a cui è collegato. Vedi [App companion esterne](#watches-external-companion-apps).

## Cose da considerare

- Considera il ritardo tra master e follower, dovuto ai tempi di caricamento e scaricamento e al fatto che il telefono master con __AAPS__ carica i dati solo dopo l'esecuzione del loop.
- Qual è il tuo piano di emergenza per quando il controllo remoto non funziona (_ad es._ problemi di rete o connessione Bluetooth persa)? Pensa sempre a cosa succede con **AAPS** se all'improvviso non riesci a inviare un nuovo comando. **AAPS** sovrascrive basale, ISF e rapporto IC del micro con i valori del profilo attuale. Usa cambi di profilo temporanei (_cioè_ con una durata stabilita) solo se passi a un profilo con insulina più forte, nel caso la connessione remota si interrompa. Alla scadenza del tempo, il micro tornerà al profilo originale.
