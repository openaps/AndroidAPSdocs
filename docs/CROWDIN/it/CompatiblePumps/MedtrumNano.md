(medtrum-nano-300u)=
# Medtrum Nano 200U / 300U

Queste istruzioni servono a configurare il micro per insulina Medtrum.

```{contents} Table of contents
:depth: 1
:local: true
```

## Funzioni del micro con AAPS
* Sono supportate tutte le funzioni del loop (SMB, TBR ecc.)
* Gestione automatica di ora legale e fuso orario
* Il bolo esteso non è supportato dal driver di AAPS

## Requisiti hardware e software
* **Basi del micro e patch con serbatoio Medtrum compatibili**
    - Attualmente supportati:
        - Medtrum TouchCare Nano 200U con basi del micro rif.: **MD0201** e **MD8201**.
        - Medtrum TouchCare 300U con base del micro rif.: **MD8301**.
        - Se hai un modello non supportato e vuoi donare hardware o aiutarci con i test, contattaci su discord [qui](https://discordapp.com/channels/629952586895851530/1076120802476441641).
* **AAPS creato e installato** seguendo le istruzioni di [Creare AAPS](../SettingUpAaps/BuildingAaps.md).
* **Telefono Android compatibile** con connessione Bluetooth BLE
    - Vedi le [Note di rilascio](../Maintenance/ReleaseNotes.md) di AAPS

## Prima di iniziare

**PRIMA DI TUTTO LA SICUREZZA** Non provare questa procedura in un ambiente in cui non puoi rimediare a un errore (patch di scorta, insulina e dispositivi per controllare il micro sono indispensabili).

**Il PDM e l'app Medtrum non funzionano con un patch attivato da AAPS.** Prima potevi usare il PDM o l'app Medtrum per inviare comandi al micro. Per motivi di sicurezza, puoi usare il patch attivato solo con il dispositivo o l'app con cui è stato attivato.

*Questo NON significa che devi buttare il PDM. Ti consigliamo di tenerlo in un posto sicuro come riserva per le emergenze, per esempio se perdi il telefono o AAPS non funziona bene.*

**Il tuo micro non smette di erogare insulina quando non è connesso ad AAPS** Le velocità basali predefinite sono programmate sul micro come definito nel profilo attivo. Finché AAPS è operativo, invia comandi di velocità basale temporanea che durano al massimo 120 minuti. Se per qualche motivo il micro non riceve nuovi comandi (per esempio perché la comunicazione si è interrotta per la distanza tra micro e telefono), quando la velocità basale temporanea finisce il micro torna alla velocità basale predefinita programmata su di esso.

**Il Profilo di AAPS non supporta fasce orarie basali di 30 minuti** Se sei nuovo in AAPS e stai impostando per la prima volta il profilo basale, tieni presente che le velocità basali che iniziano a metà ora non sono supportate: devi adattare il profilo basale in modo che inizi all'ora esatta. Per esempio, se hai una velocità basale di 1,1 unità che inizia alle 09:30 e dura 2 ore fino alle 11:30, non funzionerà. Dovrai cambiare questa basale di 1,1 unità in una fascia oraria dalle 9:00 alle 11:00 oppure dalle 10:00 alle 12:00. Anche se l'hardware del micro Medtrum supporta incrementi di 30 minuti nel profilo basale, al momento AAPS non è in grado di considerarli nei suoi algoritmi.

**Le velocità basali del profilo di 0 U/h NON sono supportate in AAPS** Il micro Medtrum supporta una velocità basale pari a zero, ma AAPS usa multipli della velocità basale del profilo per decidere i trattamenti automatici, quindi non può funzionare con una basale a zero. La velocità basale minima del profilo è 0,05 U/h.

Puoi ottenere una basale temporanea a zero con la funzione "Disconnetti micro", oppure combinando Disabilita loop/Velocità basale temporanea o Sospendi loop/Velocità basale temporanea.

## Configurazione

```{caution}
Quando attivi un patch con **AAPS**, **DEVI** spegnere tutti gli altri dispositivi che possono comunicare con la base del micro Medtrum, per esempio un PDM attivo o l'app Medtrum.
```

### Passo 1: Seleziona il micro Medtrum

#### Opzione 1: nuove installazioni

Se installi **AAPS** per la prima volta, la **Configurazione guidata** ti accompagna nella configurazione. Quando arrivi al passo **Micro**, seleziona **Medtrum**.

Se hai dubbi, puoi anche selezionare **Micro virtuale** e scegliere **Medtrum** più tardi, dopo aver configurato **AAPS** (vedi opzione 2).

![Passo Micro della Configurazione guidata](../images/setup-wizard/Wizard-Pump.png)

#### Opzione 2: la schermata Configurazione

In un'installazione esistente puoi selezionare il micro **Medtrum** in [Configurazione > Micro](#Config-Builder-pump):

Apri il **menu** (☰) in alto a sinistra, tocca **Configurazione** > **Micro** e seleziona la scheda **Medtrum**. Può essere attivo un solo micro alla volta.

![Configurazione > Micro con il plugin Medtrum](../images/v4/Configuration/configuration_pump_list_4.png)

Dopo averla selezionata, la scheda **Medtrum** mostra due pulsanti, **Impostazioni** e **Apri plugin**:

![Il plugin Medtrum selezionato in Configurazione > Micro](../images/v4/Pumps/medtrum_enabled.png)

**Apri plugin** (oppure **Gestisci → Micro**) apre la schermata del micro Medtrum. La usi per cambiare i patch e per vedere lo stato del micro. Prima che un patch sia attivato appare così:

![Schermata del micro Medtrum prima dell'accoppiamento](../images/v4/Pumps/medtrum_pump_screen.png)

(medtrum-step-2)=
### Passo 2: Cambia le impostazioni di Medtrum

Tocca **Impostazioni** sulla scheda **Medtrum** in **Configurazione** > **Micro**. Puoi anche toccare l'icona a forma di ingranaggio in alto a destra nella schermata del micro Medtrum. Si aprono le **Impostazioni micro Medtrum**:

![Impostazioni del driver Medtrum](../images/v4/Pumps/medtrum_settings.png)

```{note}
Non c'è più l'impostazione **Numero seriale**. **AAPS** trova la base del tuo micro con una scansione Bluetooth la prima volta che attivi un patch (vedi [Passo 3](#medtrum-activate-patch)) e ne ricorda il numero seriale. Per usare una base del micro diversa, vedi [Disaccoppia](#medtrum-unpair).
```

#### Impostazioni allarmi

***Predefinito: Suono.***

Questa impostazione cambia il modo in cui il micro ti avvisa quando c'è un avvertimento o un errore.

- **Suono**: il patch emette un suono per gli allarmi e gli avvertimenti.
- **Silenzioso**: il patch non ti avvisa per gli allarmi e gli avvertimenti.

Nota: in modalità silenziosa **AAPS** fa comunque suonare l'allarme, in base alle impostazioni del volume del telefono. Se non rispondi all'allarme, alla fine il patch emette un suono.

#### Notifica di avviso del micro

***Predefinito: Abilitato.***

Questa impostazione cambia il modo in cui **AAPS** mostra le notifiche per gli avvertimenti non critici del micro. Se abilitata, sul telefono compare una notifica quando c'è un avvertimento del micro, tra cui:
- Batteria scarica
- Serbatoio quasi vuoto (20 unità)
- Il patch sta per scadere

Ti consigliamo di lasciarla abilitata quando gli allarmi del micro sono impostati su **Silenzioso**. In entrambi i casi questi avvertimenti sono mostrati anche nella schermata del micro Medtrum, in [Allarmi attivi](#medtrum-active-alarms).

(medtrum-patch-expiration)=
#### Scadenza patch

***Predefinito: Abilitato.***

Questa impostazione cambia il comportamento del patch. Se abilitata, il patch scade dopo 3 giorni e dà un avviso sonoro se hai il suono attivo. Dopo 3 giorni e 8 ore il patch smette di funzionare.

Se questa impostazione è disabilitata, il patch non ti avvisa prima di fermarsi. Con il firmware recente della base del micro, un patch dura al massimo 5 giorni.

#### Avviso di scadenza micro [ore]

***Predefinito: 72 ore.***

Questa impostazione cambia l'orario dell'avviso di scadenza. Quando [Scadenza patch](#medtrum-patch-expiration) è abilitata, **AAPS** mostra una notifica dopo questo numero di ore dall'attivazione.

#### Insulina massima oraria [Unità]

***Predefinito: 25 U.***

Questa impostazione cambia la quantità massima di insulina che può essere erogata in un'ora. Se questo limite viene superato, il patch si sospende e dà un allarme. Puoi resettare l'allarme con il pulsante **Reset allarmi** nella schermata del micro, vedi [Reset allarmi](#nano-reset-alarms).

Impostala su un valore adatto al tuo fabbisogno di insulina.

#### Insulina massima giornaliera [Unità]

***Predefinito: 80 U.***

Questa impostazione cambia la quantità massima di insulina che può essere erogata in un giorno. Se questo limite viene superato, il patch si sospende e dà un allarme. Puoi resettare l'allarme con il pulsante **Reset allarmi** nella schermata del micro, vedi [Reset allarmi](#nano-reset-alarms).

Impostala su un valore adatto al tuo fabbisogno di insulina.

I due massimi sono in unità di insulina (U), anche quando usi un'insulina concentrata come U200. **AAPS** li converte per il patch. Il valore più alto che puoi impostare dipende dal patch e dalla concentrazione: con insulina U100, un patch Nano 200U accetta fino a 40 U all'ora e 180 U al giorno.

Se usi insulina U200 e hai impostato questi valori in **AAPS** 4.0.1 o precedente: il patch si fermava al doppio del valore che avevi impostato. Ora si ferma al valore che vedi. Controlla che i due valori siano ancora adatti alle tue esigenze.

#### Scansione in caso di errore di connessione

***Predefinito: Disattivato.***

Si trova in **Impostazioni avanzate**.

Abilitala solo se hai problemi di connessione. Se abilitata, il driver cerca di nuovo il micro prima di provare a riconnettersi. Controlla che il permesso Posizione per **AAPS** sia impostato su "Consenti sempre".

### Passo 2b: Impostazioni degli avvisi di AAPS

Queste impostazioni non fanno parte del driver Medtrum. Aprili dall'icona **Impostazioni** (ingranaggio) in alto a destra nella schermata principale. Per saperne di più vedi [Impostazioni](../SettingUpAaps/Preferences.md).

#### BT Watchdog

Apri **Impostazioni** > **Micro**:

![Impostazioni > Micro](../images/preferences/settings_pump.png)

**BT Watchdog** spegne il Bluetooth del telefono per un secondo se **AAPS** non riesce a connettersi al micro. Può essere utile su alcuni telefoni in cui il Bluetooth si blocca.

Abilita questa impostazione se hai spesso problemi di connessione con il micro.

#### Avvisi locali

Apri **Impostazioni** > **Avvisi locali**:

![Impostazioni > Avvisi locali](../images/preferences/settings_local_alerts.png)

##### Avviso se il micro è irraggiungibile

***Predefinito: Abilitato.***

Questa impostazione è forzata quando il driver Medtrum è abilitato. Ti avvisa quando il micro è irraggiungibile. Può succedere quando il micro è fuori portata, o quando non risponde per un patch o una base del micro difettosi, per esempio se c'è una perdita d'acqua tra la base del micro e il patch.

Per motivi di sicurezza questa impostazione non può essere disattivata.

##### Soglia micro irraggiungibile

***Predefinito: 30 min.***

Questa impostazione cambia per quanto tempo **AAPS** aspetta prima di avvisarti che il micro è irraggiungibile.

Puoi cambiare questa impostazione quando usi il micro Medtrum, ma per sicurezza ti consigliamo di lasciarla a 30 minuti.

(medtrum-activate-patch)=
### Passo 3: Attiva il patch

**Prima di continuare:**
- Tieni pronte la base del micro Medtrum e un nuovo patch con serbatoio.
- Spegni gli altri dispositivi che possono comunicare con il micro Medtrum (PDM e app Medtrum).
- Idealmente, controlla che **AAPS** sia configurato e che sia [attivato un profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Se non c'è nessun profilo attivo, l'attivazione inizia con un passo **Profilo richiesto**, in cui scegli il profilo da attivare.

#### Avvia l'attivazione

Apri la [schermata del micro Medtrum](#nano-overview) (**Gestisci → Micro**) e tocca **Cambia patch**. Se hai impostato la [protezione delle impostazioni](#Preferences-protection), devi prima inserire la password o il PIN.

Se un patch è già attivo, ti viene chiesto di disattivarlo prima, vedi [Disattiva patch](#nano-deactivate-patch).

L'attivazione è una procedura guidata passo per passo. Segui le istruzioni per caricare e attivare un nuovo patch. Tocca **Annulla** in qualsiasi passo per interromperla.

```{important}
Applica il patch al corpo e inserisci la cannula solo quando la procedura guidata te lo dice (dopo che il riempimento è completato).
```

I primi passi che vedi dipendono dalla tua configurazione:

1. **Profilo richiesto**: solo se non c'è nessun profilo attivo. Seleziona il profilo da applicare, poi continua.
2. **Trova Micro**: solo la prima volta, oppure dopo aver usato [Disaccoppia](#medtrum-unpair). Collega la base del micro a un patch nuovo per accenderla. **AAPS** cerca le basi dei micro Medtrum nelle vicinanze (i loro nomi iniziano con `MT`). Tocca la tua nell'elenco. **AAPS** salva il suo numero seriale, poi passa subito al caricamento del patch.

   ![Passo Trova Micro durante la scansione di una base del micro Medtrum](../images/medtrum/activation/FindPump.png)

3. **Attiva patch**: solo quando **AAPS** conosce già la base del tuo micro. La schermata dice "Nessun patch attivo. Premi **Avanti** per iniziare il processo di attivazione." Controlla che la base del micro **non** sia ancora collegata al patch, poi tocca **Avanti**.

![Avvia attivazione](../images/medtrum/activation/StartActivation.png)

#### Collega e carica il patch

![Carica il patch](../images/medtrum/activation/FillPatch.png)

Collega la base del micro al patch, elimina l'aria residua e riempi il patch di insulina. Per l'attivazione servono almeno 70 unità. La schermata mostra il livello del serbatoio. Non applicare ancora il patch al corpo.

Quando il patch viene rilevato e caricato, compare il pulsante **Avanti**. Toccalo.

#### Seleziona l'insulina

Questo passo compare solo se in **AAPS** hai impostato più di un'insulina. Seleziona l'insulina con cui riempi il patch, poi tocca **Avanti**. Se hai scelto un'insulina diversa da quella in uso, **AAPS** passa a questa insulina ora, prima del riempimento. Se **AAPS** non può fare il cambio, la procedura guidata resta su questo passo e un messaggio ti dice perché.

#### Riempimento del patch

![Mezza pressione](../images/medtrum/activation/HalfPress.png)

**Non** togliere il blocco di sicurezza. Premi a metà il pulsante dell'ago sul patch, poi tocca **Avanti** per avviare il riempimento.

![Avanzamento del riempimento](../images/medtrum/activation/PrimeProgress.png)

Aspetta che il riempimento sia completato.

![Riempimento completato](../images/medtrum/activation/PrimeComplete.png)

Quando il riempimento è completato, tocca **Avanti** per continuare.

#### Rotazione del Sito

Questo passo compare solo se gestisci i siti del micro con la [Rotazione del Sito](#Aapsscreens-site-rotation) (impostazione **Gestisci la rotazione del sito del micro**). Scegli dove applichi il patch sul corpo, oppure salta questo passo.

#### Applica il patch

![Applica il patch](../images/medtrum/activation/AttachPatch.png)

Pulisci la pelle e togli gli adesivi di protezione. Togli il blocco di sicurezza, applica il patch al corpo e premi il pulsante dell'ago per inserire la cannula.

Tocca **Avanti** per attivare il patch.

#### Attiva il patch

![Attiva il patch](../images/medtrum/activation/ActivatePatch.png)

**AAPS** attiva il micro e imposta la velocità basale iniziale. Attendi. Quando l'attivazione è completata, compare questa schermata:

![Attivazione completata](../images/medtrum/activation/ActivationComplete.png)

```{admonition} Older screenshot
:class: note
A parte **Trova Micro**, gli screenshot dell'attivazione qui sopra sono di una versione precedente di **AAPS** e in **AAPS** 4 possono avere un aspetto diverso.
```

Mostra quante unità restano nel patch. Tocca **OK** per tornare alla schermata del micro.

Se il patch ha fermato da solo l'erogazione di insulina durante l'attivazione, questa schermata lo dice in rosso, con il motivo, per esempio *sospensione per massimo giornaliero*. Il patch è attivo. Cerca la causa, per esempio un'impostazione di insulina massima troppo bassa, poi tocca **Reset allarmi** nella schermata del micro, vedi [Reset allarmi](#nano-reset-alarms).

```{tip}
Dopo una nuova attivazione, [esporta le tue impostazioni](../Maintenance/ExportImportSettings.md). Così potrai recuperare in seguito questa sessione del patch, per esempio su un telefono nuovo.
```

(nano-deactivate-patch)=

### Disattiva patch

Per disattivare il patch attivo, apri la [schermata del micro Medtrum](#nano-overview) (**Gestisci → Micro**) e tocca **Cambia patch**.

![Disattiva patch](../images/medtrum/activation/DeactivatePatch.png)

Ti viene chiesto di confermare che vuoi disattivare il patch attuale. **Questa azione non si può annullare.** Tocca **Avanti** per disattivare, oppure **Annulla** per tornare alla schermata del micro.

![Avanzamento della disattivazione](../images/medtrum/activation/DeactivateProgress.png)

Se **AAPS** non riesce a disattivare il patch (per esempio perché la base del micro è già stata tolta dal patch), tocca **Scarta** per dimenticare la sessione del patch attuale. Poi potrai attivare un nuovo patch.

![Disattivazione completata](../images/medtrum/activation/DeactivateComplete.png)

Quando la disattivazione è completata, ritira l'ago e togli il patch dal corpo. Stacca la base del micro e butta il patch usato. Tocca **OK** per tornare alla schermata del micro, oppure **Avanti** per iniziare ad attivare un nuovo patch.

(nano-resume-interrupted-activation)=

### Riprendi un'attivazione interrotta

Se l'attivazione di un patch viene interrotta, per esempio perché si scarica la batteria del telefono, puoi riprenderla. Apri la [schermata del micro Medtrum](#nano-overview) (**Gestisci → Micro**) e tocca **Cambia patch**.

![Riprendi un'attivazione interrotta](../images/medtrum/activation/ActivationInProgress.png)

Tocca **Avanti** per riprendere l'attivazione. Tocca **Scarta** per resettare lo stato di attivazione, così potrai attivare un nuovo patch.

![Lettura dello stato di attivazione](../images/medtrum/activation/ReadingActivationStatus.png)

```{admonition} Older screenshot
:class: note
Gli screenshot di **Disattiva patch** e **Riprendi un'attivazione interrotta** sono di una versione precedente di **AAPS** e in **AAPS** 4 possono avere un aspetto diverso.
```

Il driver legge lo stato di attivazione dal micro. Se funziona, la procedura guidata continua dal passo in cui si era fermata.

(nano-overview)=

## Schermata del micro

La schermata del micro Medtrum (**Gestisci → Micro**) mostra lo stato attuale del patch Medtrum. Ha anche i pulsanti per cambiare il patch, resettare gli allarmi e aggiornare lo stato. Un banner in alto mostra gli stati importanti, per esempio **Patch non attivata** o **Il micro è sospeso**.

![Schermata del micro Medtrum con un patch attivo](../images/v4/Pumps/medtrum_pump_screen_active.png)

La schermata può mostrare queste righe. Alcune righe compaiono solo quando hanno un valore.

- **Ultima connessione**: quanto tempo fa **AAPS** si è connesso per l'ultima volta al micro.
- **Ultimo bolo**: l'ultimo bolo erogato.
- **Batteria**: la tensione attuale della batteria del patch.
- **Serbatoio**: il livello attuale del serbatoio.
- **Numero seriale**: il numero seriale della base del tuo micro.
- **Stato micro**: lo stato attuale del micro. Per esempio **Attivo** (il patch è attivato e funziona normalmente) o **Fermato** (il patch non è attivato).
- **Velocità basale originale**: la velocità basale del tuo profilo che è in corso adesso.
- **Basale temporanea**: la velocità basale temporanea, se ce n'è una in corso.
- **Bolo attivo**: il bolo che è in corso di erogazione in questo momento.
- **Allarmi attivi**: vedi [sotto](#medtrum-active-alarms).
- **Tipo micro**: il modello della base del tuo micro.
- **Versione FW**: la versione del firmware della base del micro.
- **Patch n.**: il numero progressivo del patch attivato. Aumenta di uno ogni volta che attivi un nuovo patch.
- **Attivazione**: la data e l'ora in cui il patch è stato attivato, e quanto tempo fa.
- **Scadenza patch**: la data e l'ora in cui il patch scade. Mostra **Non abilitato** se [Scadenza patch](#medtrum-patch-expiration) è disattivata.

(medtrum-active-alarms)=
### Allarmi attivi

Questa riga mostra gli allarmi attivi in questo momento, per esempio serbatoio quasi vuoto o patch in scadenza.

### Aggiorna

Questo pulsante aggiorna lo stato del patch. È disponibile solo quando un patch è attivo e **AAPS** in quel momento non è connesso al micro.

### Cambia patch

Questo pulsante avvia la procedura guidata per cambiare il patch. Per maggiori informazioni vedi [Attiva patch](#medtrum-activate-patch).

(medtrum-unpair)=
### Disaccoppia

Questo pulsante compare solo quando **AAPS** conosce una base del micro. Cancella il numero seriale salvato della base del micro e disconnette. La prossima volta che attivi un patch, **AAPS** cerca di nuovo una base del micro (il passo **Trova Micro**). Usalo se passi a un'altra base del micro. Fallo solo quando non c'è nessun patch attivo.

(nano-reset-alarms)=

### Reset allarmi

Il pulsante **Reset allarmi** compare nella schermata del micro solo quando il patch si è sospeso da solo, per esempio dopo un allarme di insulina massima giornaliera. Toccalo per resettare gli allarmi e riprendere l'erogazione di insulina.

![Reset allarmi](../images/medtrum/ResetAlarms.png)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 la schermata del micro ha un aspetto diverso, ma il pulsante **Reset allarmi** funziona allo stesso modo.
```

## Cambio telefono, esportazione/importazione delle impostazioni

Quando passi a un telefono nuovo, fai così:
* [Esporta le impostazioni](../Maintenance/ExportImportSettings.md) sul telefono vecchio.
* Trasferisci il file delle impostazioni dal telefono vecchio a quello nuovo e importalo in **AAPS**. Spunta **Sostituisci anche le impostazioni del micro** nella schermata di importazione, altrimenti la sessione del patch non viene trasferita sul telefono nuovo.

Il file delle impostazioni importato deve essere quello della sessione del patch che stai usando adesso, altrimenti il patch non si connette (vedi [Micro tubeless](#ExportImportSettings-tubeless-pumps)).

Dopo l'importazione delle impostazioni, il driver sincronizza lo storico con il micro. Può richiedere un po' di tempo, in base all'età del file delle impostazioni. L'avanzamento ("Syncing records, ... left") è mostrato nella schermata principale:

![Avanzamento della sincronizzazione](../images/medtrum/SyncProgress.png)

(medtrum-nano-troubleshooting)=

## Risoluzione problemi

### Problemi di connessione

Se hai timeout o altri problemi di connessione:
- Nelle impostazioni app di Android per **AAPS**, imposta il permesso Posizione su "Consenti sempre".
- Prova ad abilitare **Scansione in caso di errore di connessione** (impostazioni Medtrum > **Impostazioni avanzate**) e **BT Watchdog** (**Impostazioni** > **Micro**), vedi il [Passo 2](#medtrum-step-2).

### Problemi di Bluetooth
Per i problemi noti con le connessioni Bluetooth, le cadute di connessione di micro/pod, o i problemi di attivazione e connessione, vedi [Risoluzione problemi Bluetooth](../GettingHelp/BluetoothTroubleshooting.md)

### Attivazione interrotta

Se l'attivazione viene interrotta, per esempio da una batteria del telefono scarica o da un blocco del telefono, puoi riprenderla. Tocca **Cambia patch** nella schermata del micro e segui i passi di [Riprendi un'attivazione interrotta](#nano-resume-interrupted-activation).

### Come evitare i guasti del patch

Il patch può dare vari errori. Per evitare errori frequenti:
- Controlla che la base del micro sia inserita bene nel patch e che non ci siano fessure visibili.
- Quando carichi il patch, non fare troppa forza sullo stantuffo. Non provare a caricare il patch oltre il massimo previsto per il tuo modello.

## Dove trovare aiuto

Tutto il lavoro di sviluppo del driver Medtrum è svolto dalla comunità su base **volontaria**. Ti chiediamo di ricordarlo e di seguire queste indicazioni prima di chiedere assistenza:

-  **Livello 0:** leggi la sezione pertinente di questa documentazione, per essere sicuro di aver capito come dovrebbe funzionare la funzione con cui hai difficoltà.
-  **Livello 1:** se hai ancora problemi che non riesci a risolvere con questo documento, vai sul canale *#Medtrum* di **Discord** con [questo link di invito](https://discord.gg/4fQUWHZ4Mw).
-  **Livello 2:** Cerca tra le segnalazioni esistenti per vedere se il tuo problema è già stato segnalato in [Issues](https://github.com/nightscout/AAPS/issues). Se esiste, conferma/commenta/aggiungi informazioni sul tuo problema. Se non è così, crea una [nuova segnalazione (issue)](https://github.com/nightscout/AndroidAPS/issues) e allega [i tuoi file di log](../GettingHelp/AccessingLogFiles.md).
-  **Sii paziente: la maggior parte dei membri della nostra comunità sono volontari di buon cuore, e risolvere i problemi richiede spesso tempo e pazienza sia da parte degli utenti sia degli sviluppatori.**