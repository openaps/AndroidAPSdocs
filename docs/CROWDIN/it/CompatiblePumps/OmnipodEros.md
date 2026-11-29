# Omnipod Eros

Queste istruzioni servono per configurare il micro Omnipod di generazione Eros (**NON Omnipod Dash**).

```{admonition} Omnipod Eros is being phased out
:class: note

L'[Omnipod System](https://www.omnipod.com/current-podders/resources/omnipod-system) (l'Omnipod originale, composto dal Personal Diabetes Manager (PDM) e dal pod) sta per essere ritirato dal mercato, e la data di fine varia da paese a paese. Per esempio, in Canada non sarà più disponibile dopo il 30 giugno 2026. Se usi il micro Eros, pianifica per tempo il passaggio a un micro supportato.
```

**Questo software fa parte di una soluzione fai-da-te per il pancreas artificiale e non è un prodotto: richiede che TU legga, impari e comprenda il sistema, compreso il modo di usarlo. Sei l'unico responsabile di quello che farai con questo software.**

```{contents} Table of contents
:depth: 1
:local: true
```

## Requisiti hardware e software

- **Dispositivo di comunicazione con il pod**

> Componente che collega il tuo telefono con AAPS ai pod di generazione Eros.
> 
> > - ![OrangeLink](../images/omnipod/OrangeLink.png)  [Sito web di OrangeLink](https://getrileylink.org/product/orangelink)
> > - ![RileyLink](../images/omnipod/RileyLink.png) [RileyLink 433MHz](https://getrileylink.org/product/rileylink433)
> > - ![EmaLink](../images/omnipod/EmaLink.png)  [Sito web di Emalink](https://github.com/sks01/EmaLink) - [Contatti](mailto:getemalink@gmail.com)
> > - ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [Contatti](mailto:Boshetyn@ukr.net)
> > - ![LoopLink](../images/omnipod/LoopLink.png)  [Sito web di LoopLink](https://www.getlooplink.org/) - [Contatti](https://jameswedding.substack.com/) - Non testato

- ![Android_phone](../images/omnipod/Android_phone.png)  **Telefono**

> Componente che esegue AAPS e invia i comandi di controllo al dispositivo di comunicazione con il pod.
> 
> > - Un [telefono Android](#Phones-list-of-tested-phones) supportato, con **AAPS** e i componenti collegati già configurati.

- ![Omnipod_Pod](../images/omnipod/Omnipod_Pod.png)  **Dispositivo di erogazione dell'insulina**

> Componente che interpreta i comandi ricevuti dal dispositivo di comunicazione con il pod, che arrivano dal tuo telefono con AAPS.
> 
> > - Un nuovo pod Omnipod (generazione Eros - **NON DASH**)

Queste istruzioni presuppongono che tu stia iniziando una nuova sessione con un pod nuovo. Se non è così, abbi pazienza e inizia questa procedura al prossimo cambio del pod.

In questa pagina, **RileyLink** indica uno qualsiasi dei dispositivi di comunicazione con il pod elencati sopra.

## Prima di iniziare

**PRIMA LA SICUREZZA** - non provare questa procedura in un posto dove non puoi rimediare a un errore (pod di scorta, insulina, RileyLink carico e telefoni di riserva sono indispensabili).

**Il tuo PDM Omnipod non funzionerà più dopo che il driver Omnipod di AAPS avrà attivato il tuo pod**. In precedenza usavi il PDM Omnipod per inviare i comandi al tuo pod Omnipod Eros. Un pod Omnipod Eros accetta comandi da un solo dispositivo. Il dispositivo che attiva il pod con successo è l'unico autorizzato a comunicare con lui da quel momento in poi. Questo significa che, una volta attivato un pod Omnipod Eros con il tuo RileyLink tramite il driver Omnipod di AAPS, **non potrai più usare il tuo PDM con quel pod**. Il driver Omnipod di AAPS con il RileyLink ora fa da PDM. *Questo NON significa che devi buttare via il tuo PDM: ti consigliamo di tenerlo come riserva e per le emergenze, quando AAPS non funziona bene.*

**Un solo RileyLink alla volta può comunicare con un pod.** **AAPS** ricorda un solo RileyLink accoppiato. Se ne accoppi un altro, sostituisce quello precedente.

**Il tuo pod non si spegne quando il RileyLink è fuori portata.** Quando il RileyLink è fuori portata o il segnale non riesce a raggiungere il pod attivo, il pod continua a erogare insulina basale. Quando attivi un pod, il profilo basale definito in AAPS viene programmato nel nuovo pod. Se perdi il contatto con il pod, tornerà a questo profilo basale. Non potrai inviare nuovi comandi finché il RileyLink non torna in portata e la connessione non viene ristabilita.

**I profili basali con intervalli di 30 minuti NON sono supportati in AAPS.** Se sei nuovo in AAPS e stai impostando per la prima volta il tuo profilo basale, tieni presente che le velocità basali che iniziano a mezz'ora non sono supportate: devi modificare il profilo in modo che ogni velocità inizi all'ora piena. Per esempio, se hai una velocità basale di 1,1 unità che inizia alle 09:30 e dura 2 ore fino alle 11:30, non funzionerà.  Dovrai cambiare questa velocità basale di 1,1 unità in una fascia oraria che va dalle 9:00 alle 11:00 oppure dalle 10:00 alle 12:00.  Anche se l'hardware Omnipod supporta da solo gli intervalli basali di 30 minuti, AAPS al momento non riesce a tenerne conto nei suoi algoritmi.

## Abilitare il driver Omnipod in AAPS

Puoi abilitare il driver Omnipod in AAPS in **due modi**:

### Opzione 1: la Configurazione guidata

Dopo aver installato una nuova versione di AAPS, la **Configurazione guidata** parte automaticamente. Se hai già esportato le impostazioni da un'installazione precedente, puoi importarle nella procedura guidata. Per le nuove installazioni, continua qui sotto.

Segui la [Configurazione guidata di AAPS](../SettingUpAaps/SetupWizard.md) fino al passo **Micro**, poi seleziona **Omnipod Eros** (la descrizione dice "Pump integration for Omnipod Eros").

![Il passo Micro della configurazione guidata con Omnipod Eros](../images/setup-wizard/Wizard-Pump-Omnipod.png)

La Configurazione guidata non accoppia il tuo RileyLink. Dopo aver finito la procedura guidata, apri la schermata del micro Omnipod e accoppia il RileyLink come descritto nella [sezione Configurazione del RileyLink](#OmnipodEros-rileylink-setup).

**OPPURE**

### Opzione 2: la schermata Configurazione

Apri il **menu** in alto a sinistra (☰) > **Configurazione** > **Micro** e seleziona il **pulsante di opzione** di **Omnipod Eros**.

Dopo averlo selezionato, la scheda **Omnipod Eros** mostra due pulsanti, **Impostazioni** e **Apri plugin**:

![Il plugin Omnipod Eros selezionato in Configurazione > Micro](../images/v4/Pumps/omnipod_enabled.png)

**Impostazioni** apre le impostazioni del driver Omnipod (vedi [Impostazioni di Omnipod](#OmnipodEros-omnipod-settings)):

![Impostazioni del driver Omnipod](../images/v4/Pumps/omnipod_settings.png)

**Apri plugin** apre la schermata del micro Omnipod. Puoi aprirla in qualsiasi momento anche dalla schermata principale con **Gestisci** > **Micro**. In questa pagina la chiamiamo **schermata del micro Omnipod**. Prima di accoppiare un RileyLink e attivare un pod, si presenta così:

![Schermata del micro Omnipod prima dell'accoppiamento](../images/v4/Pumps/omnipod_pump_screen.png)

### Verifica della selezione del driver Omnipod

Per verificare di aver abilitato il driver Omnipod, apri **Gestisci** > **Micro** dalla schermata principale. Dovresti vedere la schermata del micro **Omnipod Eros** mostrata sopra. Se non hai ancora accoppiato un RileyLink, **Stato RileyLink** mostra **Non avviato** e **Stato pod** mostra **Nessun pod attivo**.

## Configurazione di Omnipod

Tutte le funzioni del pod e del RileyLink sono pulsanti nella [schermata del micro Omnipod](#OmnipodEros-omnipod-pod-tab) (**Gestisci** > **Micro**). Alcuni pulsanti compaiono solo in certe situazioni, per esempio quando un pod è attivo.

> ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png) Aggiornare la connessione e lo stato del pod
> 
> ![pod_management](../images/omnipod/ICONS/omnipod_overview_pod_management.png) Gestione del pod (Attiva, Disattiva, Esegui BIP di prova, Statistiche RileyLink e Storico pod)

```{admonition} Older screenshot
:class: note
Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 non c'è il pulsante **POD MGMT** né il menu Gestione pod: **Aggiorna** e tutte le azioni di gestione del pod sono pulsanti nella schermata del micro Omnipod.
```

(OmnipodEros-rileylink-setup)=

### Configurazione del RileyLink

Se hai già accoppiato il tuo RileyLink, continua con la [sezione Attivare un pod](#OmnipodEros-activating-a-pod) qui sotto.

*Nota: un buon indicatore visivo che il RileyLink non è connesso è che nella schermata principale mancano i pulsanti dei trattamenti (barra QuickLaunch). Questo succede anche per circa i primi 30 secondi dopo l'avvio di AAPS, perché si sta connettendo al RileyLink.*

1. Assicurati che il tuo RileyLink sia completamente carico e acceso.

2. Metti il RileyLink [vicino al telefono](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) (~30 cm o meno).

3. Apri la schermata del micro Omnipod (**Gestisci** > **Micro**) e premi **Associa RileyLink**.

4. La schermata **Accoppia RileyLink** inizia subito la scansione dei dispositivi Bluetooth. Tocca il tuo RileyLink nell'elenco dei dispositivi trovati.

   ![La schermata Accoppia RileyLink mentre cerca i dispositivi](../images/omnipod/eros_pair_rileylink_scanning.png)

5. Quando compare **RileyLink associato con successo** con il nome e l'indirizzo del tuo dispositivo, premi **OK**.

6. Tornato nella schermata del micro Omnipod, controlla che **Stato RileyLink** passi a **Connesso**. **Stato pod** dovrebbe mostrare **Nessun pod attivo**. Se il RileyLink non si connette, premi **Reset RileyLink**, oppure riavvia **AAPS**.

![RileyLink_Setup_1](../images/omnipod/RileyLink_Setup_1.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_3](../images/omnipod/RileyLink_Setup_3.png) ![RileyLink_Setup_4](../images/omnipod/RileyLink_Setup_4.png)

![RileyLink_Setup_5](../images/omnipod/RileyLink_Setup_5.png)

![RileyLink_Setup_6](../images/omnipod/RileyLink_Setup_6.png)

```{admonition} Older screenshot
:class: note
I sei screenshot qui sopra (dopo il passo 6) sono di una versione precedente di **AAPS**. In **AAPS** 4 accoppi il RileyLink con il pulsante **Accoppia RileyLink** nella schermata del micro Omnipod, invece di **Configurazione RileyLink** nelle impostazioni di Omnipod, e la scansione parte in automatico.
```

```{note}
Per passare a un altro RileyLink (per esempio un dispositivo di riserva), premi di nuovo **Associa RileyLink** e seleziona il nuovo dispositivo. Sostituisce quello accoppiato prima. Non devi rimuovere prima il vecchio dispositivo.
```

(OmnipodEros-activating-a-pod)=

### Attivare un pod

Prima di poter attivare un pod, assicurati che il tuo RileyLink sia accoppiato e che **Stato RileyLink** mostri **Connesso**. Il pulsante **Attiva pod** resta disabilitato finché il RileyLink non è pronto.

*PROMEMORIA: per motivi di sicurezza, durante l'attivazione e l'accoppiamento il pod comunica solo a distanza ravvicinata. Prima dell'accoppiamento il segnale radio del pod è più debole, ma dopo l'accoppiamento funziona a piena potenza. Durante queste procedure, assicurati che il pod sia* [a breve distanza](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) *(~30 cm o meno) ma non sopra il RileyLink né proprio accanto a lui.*

01. Apri la schermata del micro Omnipod (**Gestisci** > **Micro**) e premi **Attiva pod**.

    Se non hai mai attivato un profilo, prima compare un passo **Profilo richiesto**. Seleziona il profilo da applicare all'attivazione.

    > ![Activate_Pod_1](../images/omnipod/Activate_Pod_1.png) ![Activate_Pod_2](../images/omnipod/Activate_Pod_2.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 **Attiva pod** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu **POD MGMT**.
    > ```

02. Viene mostrata la schermata **Riempi pod**. Riempi un pod nuovo con insulina sufficiente per 3 giorni e ascolta i due bip. Significano che è stata riempita la quantità minima di 80 unità. Svuota completamente la siringa di riempimento, anche dopo aver sentito i due bip. Quando calcoli la quantità totale di insulina che ti serve per 3 giorni, tieni conto che il riempimento del pod usa da 12 a 15 unità. Non togliere ancora il cappuccio dell'ago del pod.

    > ![Activate_Pod_3](../images/omnipod/Activate_Pod_3.png)
    > 
    > Assicurati che il pod nuovo e il RileyLink siano vicini tra loro (~30 cm o meno) e premi **Avanti**.

03. **Seleziona Insulina** (compare solo se hai configurato più di un'insulina): seleziona l'insulina con cui stai riempiendo il pod e premi **Avanti**. Dopo l'attivazione viene applicato un cambio profilo con questa insulina.

04. Nella schermata **Inizializza pod** il pod inizia il riempimento (sentirai un clic seguito da una serie di ticchettii mentre il pod si riempie). Se il RileyLink è fuori portata rispetto al pod da attivare, ricevi il messaggio di errore **Nessuna risposta dal pod**. Se succede, [avvicina il RileyLink](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) (~30 cm o meno) al pod, ma non sopra né proprio accanto a lui, e premi **Riprova**.

    > ![Activate_Pod_4](../images/omnipod/Activate_Pod_4.png) ![Activate_Pod_5](../images/omnipod/Activate_Pod_5.png)

05. Quando il riempimento riesce, compare un segno di spunta verde e il pulsante **Avanti** si abilita. Premi **Avanti**.

    > ![Activate_Pod_6](../images/omnipod/Activate_Pod_6.png)

06. **Posizione del sito** (compare solo se **Gestisci la rotazione del sito del micro** è abilitato in [Rotazione del Sito](#Aapsscreens-site-rotation)): seleziona dove metti il pod sul corpo e premi **Avanti**.

07. Viene mostrata la schermata **Collega pod**. Prepara il sito di infusione per il nuovo pod. Togli il cappuccio di plastica dell'ago e la carta bianca dall'adesivo del pod, poi applica il pod sul punto del corpo che hai scelto. Se la cannula sporge, premi **Annulla** e scarta il pod. Quando hai finito, premi **Avanti**.

    > ![Activate_Pod_7](../images/omnipod/Activate_Pod_7.png)

08. Compare una finestra di conferma: "When you press OK, the cannula will be inserted" (Quando premi OK, la cannula verrà inserita). **Premi OK SOLO se sei pronto a inserire la cannula**.

    > ![Activate_Pod_8](../images/omnipod/Activate_Pod_8.png)

09. Nella schermata **Inserisci cannula** l'Omnipod può impiegare un po' di tempo a rispondere e a inserire la cannula (1-2 minuti al massimo): abbi pazienza.

    > Se il RileyLink è fuori portata rispetto al pod da attivare, ricevi il messaggio di errore **Nessuna risposta dal pod**. Se succede, avvicina il RileyLink (~30 cm o meno) al pod, ma non sopra né proprio accanto a lui, e premi **Riprova**.
    > 
    > Se il RileyLink è fuori dalla portata Bluetooth o non ha una connessione attiva con il telefono, ricevi il messaggio di errore **Nessuna risposta da RileyLink**. Se succede, avvicina il RileyLink al telefono e premi **Riprova**.
    > 
    > *NOTA: prima di inserire la cannula, è buona pratica pizzicare la pelle vicino al punto di inserimento. Così l'ago entra con più facilità e diminuiscono le probabilità di occlusioni.*
    > 
    > ![Activate_Pod_9](../images/omnipod/Activate_Pod_9.png)
    > 
    > ![Activate_Pod_10](../images/omnipod/Activate_Pod_10.png) ![Activate_Pod_11](../images/omnipod/Activate_Pod_11.png)

10. Appare un segno di spunta verde e il pulsante **Avanti** si abilita quando la cannula è stata inserita con successo. Premi **Avanti**.

    > ![Activate_Pod_12](../images/omnipod/Activate_Pod_12.png)

11. Viene mostrata la schermata **Pod attivato**. Controlla che la cannula sia stata inserita correttamente e cambia il pod se pensi che non lo sia. Premi **Termina**. Congratulazioni! Hai avviato una nuova sessione con un pod attivo.

    > ![Activate_Pod_13](../images/omnipod/Activate_Pod_13.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     Gli screenshot dei passi da 2 a 11 sono di una versione precedente di **AAPS** e in **AAPS** 4 possono essere diversi. I passi **Seleziona Insulina** e **Posizione del sito** non sono mostrati nelle immagini.
    > ```

12. Torni alla schermata del micro Omnipod. Il pulsante **Attiva pod** viene sostituito da **Disattiva pod**, perché non puoi attivare un altro pod senza prima disattivare quello attivo.

    La schermata del micro ora mostra le informazioni sul pod attivo, tra cui la velocità basale attuale, il livello del serbatoio, l'insulina erogata, gli errori e gli avvisi del pod. Per maggiori dettagli, vedi la sezione [Schermata del micro Omnipod](#OmnipodEros-omnipod-pod-tab).

    ![Activate_Pod_14](../images/omnipod/Activate_Pod_14.png) ![Activate_Pod_15](../images/omnipod/Activate_Pod_15.png)

    ```{admonition} Older screenshot
    :class: note
    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 non c'è il menu Gestione pod: torni direttamente alla schermata del micro Omnipod, dove **Disattiva pod** sostituisce **Attiva pod**.
    ```

```{note}
Se l'attivazione è stata interrotta dopo il riempimento (per esempio perché l'app è stata chiusa), premi di nuovo **Attiva pod**. La procedura guidata riprende dai passi di inserimento della cannula.
```

### Disattivare un pod

In circostanze normali, un pod dura tre giorni (72 ore) più altre 8 ore dopo l'avviso di scadenza, per un totale di 80 ore di utilizzo.

Per disattivare un pod (per scadenza o per guasto del pod):

1. Apri la schermata del micro Omnipod (**Gestisci** > **Micro**) e premi **Disattiva pod**.

   > ![Deactivate_Pod_1](../images/omnipod/Deactivate_Pod_1.png) ![Deactivate_Pod_2](../images/omnipod/Deactivate_Pod_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 **Disattiva pod** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu **POD MGMT**.
   > ```

2. Nella schermata **Disattiva pod**, assicurati prima che il RileyLink sia a breve distanza dal pod, ma non sopra né proprio accanto al pod. Poi premi **Avanti**. Una finestra chiede *Un pod disattivato non può essere riutilizzato. Disattivare questo pod adesso?* Premi **OK** per iniziare a disattivare il pod, oppure **Annulla** per tenerlo. La disattivazione sospende tutta l'erogazione di insulina e non si può annullare.

   > ![Deactivate_Pod_3](../images/omnipod/Deactivate_Pod_3.png)

3. Compare la schermata **Disattivazione pod** e il pod emette un bip di conferma che la disattivazione è riuscita.

   > ![Deactivate_Pod_4](../images/omnipod/Deactivate_Pod_4.png)
   > 
   > **SE la disattivazione fallisce** e non senti il bip di conferma, potresti ricevere il messaggio **Nessuna risposta da RileyLink** oppure **Nessuna risposta dal pod**. Premi **Riprova** per tentare di nuovo la disattivazione. Se la disattivazione continua a fallire, premi **Scarta pod** e conferma. **AAPS** a quel punto dimentica il pod. L'erogazione di insulina **non** è stata sospesa, quindi togli il pod dal corpo. Se il tuo pod emette l'allarme continuo, potresti doverlo silenziare a mano (con uno spillo o una graffetta), perché **Scarta pod** non lo silenzia.
   > 
   > > ![Deactivate_Pod_5](../images/omnipod/Deactivate_Pod_5.png)  ![Deactivate_Pod_6](../images/omnipod/Deactivate_Pod_6.png)

4. Quando la disattivazione riesce, compare un segno di spunta verde. Premi **Avanti** per vedere la schermata **Pod disattivato**. Ora puoi togliere il pod, perché la sessione attiva è stata disattivata.

   > ![Deactivate_Pod_7](../images/omnipod/Deactivate_Pod_7.png)

5. Premi **Termina** per tornare alla schermata del micro Omnipod.

   > ![Deactivate_Pod_8](../images/omnipod/Deactivate_Pod_8.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot dei passi da 2 a 5 sono di una versione precedente di **AAPS** e in **AAPS** 4 possono essere diversi.
   > ```

6. Nella schermata del micro Omnipod, controlla che **Stato RileyLink** mostri **Connesso** e **Stato pod** mostri **Nessun pod attivo**.

   > ![Deactivate_Pod_9](../images/omnipod/Deactivate_Pod_9.png)  ![Deactivate_Pod_10](../images/omnipod/Deactivate_Pod_10.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 **Termina** ti riporta direttamente alla schermata del micro Omnipod; non ci sono il menu Gestione pod né la scheda **Omnipod (POD)**.
   > ```

### Sospendere e riprendere l'erogazione di insulina

La procedura qui sotto mostra come sospendere e riprendere l'erogazione di insulina.

*NOTA - se non vedi il pulsante **Sospendi***, è nascosto per impostazione predefinita. Attiva **Mostra il tasto "Sospendi erogazione" nella schermata del micro** nelle [impostazioni Omnipod](#OmnipodEros-omnipod-settings), sotto **Altro**.

#### Sospendere l'erogazione di insulina

Usa questo comando per mettere il pod attivo in stato di sospensione. In questo stato il pod non eroga più insulina. Questo comando imita la funzione di sospensione che il PDM Omnipod originale invia a un pod attivo.

1. Apri la schermata del micro Omnipod (**Gestisci** > **Micro**) e premi **Sospendi**. Il comando di sospensione viene inviato al pod attivo tramite il RileyLink.

2. Quando il pod ha sospeso tutta l'erogazione di insulina, **Stato pod** mostra **Sospeso** e il pulsante **Sospendi** viene sostituito da **Riprendi erogazione**.

   > ![Suspend_Insulin_Delivery_1](../images/omnipod/Suspend_Insulin_Delivery_1.png) ![Suspend_Insulin_Delivery_2](../images/omnipod/Suspend_Insulin_Delivery_2.png)
   > 
   > ![Suspend_Insulin_Delivery_3](../images/omnipod/Suspend_Insulin_Delivery_3.png)
   > 
   > ![Suspend_Insulin_Delivery_4](../images/omnipod/Suspend_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 questi passi si fanno nella schermata del micro Omnipod invece che nella scheda **Omnipod (POD)**, e il risultato si vede in **Stato pod**.
   > ```

Se il comando fallisce, una finestra di **Avviso** mostra "Impossibile sospendere l'erogazione" con il motivo. Controlla la connessione del RileyLink e riprova.

#### Riprendere l'erogazione dell'insulina

Usa questo comando per dire al pod attivo, che è sospeso, di riprendere l'erogazione di insulina. Dopo che il comando è stato elaborato con successo, l'insulina riprende a essere erogata normalmente con la velocità basale prevista per l'ora attuale nel profilo basale attivo. Il pod tornerà ad accettare i comandi di bolo, TBR e SMB.

1. Apri la schermata del micro Omnipod e controlla che **Stato pod** mostri **Sospeso**. Premi **Riprendi erogazione**.

2. Quando il comando riesce, **Stato pod** mostra di nuovo **In esecuzione** e il pulsante **Riprendi erogazione** scompare (il pulsante **Sospendi** torna visibile se lo hai abilitato).

   > ![Resume_Insulin_Delivery_1](../images/omnipod/Resume_Insulin_Delivery_1.png) ![Resume_Insulin_Delivery_2](../images/omnipod/Resume_Insulin_Delivery_2.png)
   > 
   > ![Resume_Insulin_Delivery_3](../images/omnipod/Resume_Insulin_Delivery_3.png)
   > 
   > ![Resume_Insulin_Delivery_4](../images/omnipod/Resume_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 questi passi si fanno nella schermata del micro Omnipod invece che nella scheda **Omnipod (POD)**, e il risultato si vede in **Stato pod**.
   > ```

Se il comando fallisce, una finestra di **Avviso** mostra "Impossibile riprendere l'erogazione" con il motivo. Controlla la connessione del RileyLink e riprova.

### Silenziare gli avvisi del pod

*NOTA - Il pulsante **Silenzia avvisi** compare nella schermata del micro Omnipod solo mentre il pod ha un avviso attivo (per esempio l'avviso di scadenza del pod o di serbatoio basso), e solo se **Silenzia automaticamente avvisi pod** è disabilitato.*

La procedura qui sotto mostra come silenziare i bip del pod che iniziano quando il pod raggiunge l'ora di avviso prima della scadenza. Questa ora di avviso si imposta con **Allarme orario prima dello spegnimento (80 ore)** nelle impostazioni **Avvisi** di Omnipod. La durata massima di un pod è di 80 ore (3 giorni e 8 ore), ma Insulet consiglia di non superare il limite di 72 ore (3 giorni).

*NOTA - Se hai abilitato **Silenzia automaticamente avvisi pod** nelle impostazioni **Avvisi** di Omnipod, **AAPS** silenzia l'avviso in automatico alla prossima comunicazione con il pod e NON devi farlo a mano.*

1. Quando si raggiunge l'ora di avviso, il pod emette dei bip per dirti che sta per scadere e va cambiato. Nella schermata del micro Omnipod, **Scadenza pod** mostra l'ora esatta in cui scade il pod (72 ore dopo l'attivazione); diventa **gialla** 4 ore prima. **Fine definitiva pod** mostra quando il pod smette di erogare insulina. **Avvisi pod attivi** mostra **Il pod scadrà presto** e compare il pulsante **Silenzia avvisi**. **AAPS** mostra anche una notifica sulla scadenza imminente del pod.

   > ![Acknowledge_Alerts_1](../images/omnipod/Acknowledge_Alerts_1.png) ![Acknowledge_Alerts_2](../images/omnipod/Acknowledge_Alerts_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 il pulsante **ACK ALERTS** si chiama **Silenzia avvisi** ed è nella schermata del micro Omnipod.
   > ```

2. Premi **Silenzia avvisi**. Il RileyLink invia al pod il comando di fermare i bip di avviso di scadenza.

   > ![Acknowledge_Alerts_3](../images/omnipod/Acknowledge_Alerts_3.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 il pulsante si chiama **Silenzia avvisi**.
   > ```

3. Quando gli avvisi sono silenziati, il pod emette due bip. **Avvisi pod attivi** non mostra più l'avviso, il pulsante **Silenzia avvisi** scompare e il pod smette di emettere i bip di avviso di scadenza.

   > ![Acknowledge_Alerts_4](../images/omnipod/Acknowledge_Alerts_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 il risultato si vede nella schermata del micro Omnipod: l'avviso scompare da **Avvisi pod attivi**.
   > ```

Se il comando fallisce (per esempio perché il RileyLink è fuori portata rispetto al pod), una finestra di **Avviso** mostra "Impossibile silenziare gli avvisi" con il motivo. Avvicina il RileyLink al pod e riprova.

![Acknowledge_Alerts_5](../images/omnipod/Acknowledge_Alerts_5.png)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 la finestra di **Avviso** mostra "Impossibile silenziare gli avvisi" con il motivo.
```

(OmnipodEros-view-pod-history)=

### Vedere lo storico del pod

Questa sezione ti mostra come controllare lo storico del pod attivo e filtrarlo per categorie di azioni. Lo strumento dello storico pod ti permette di vedere le azioni e i risultati registrati dal pod attivo durante i suoi tre giorni di vita (72 - 80 ore).

È utile per verificare boli, TBR e modifiche della basale che sono stati erogati ma di cui non sei sicuro che siano stati completati. Le altre categorie sono utili in generale per risolvere i problemi e per capire in che ordine sono successe le cose prima di un guasto.

*NOTA:* I comandi **incerti** compaiono nello storico del pod, ma per la loro natura non puoi essere sicuro che siano accurati.

1. Apri la schermata del micro Omnipod (**Gestisci** > **Micro**) e premi **Storico pod**.

   > ![Pod_History_1](../images/omnipod/Pod_History_1.png) ![Pod_History_2](../images/omnipod/Pod_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 **Storico pod** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu **POD MGMT**.
   > ```

2. La schermata **Storico pod** elenca tutte le azioni del pod e i loro risultati, dalla più recente, raggruppate per giorno. Per impostazione predefinita è selezionato **Tutto**. Tocca uno dei pulsanti di filtro in alto per vedere solo una categoria. Usa la freccia indietro in alto a sinistra per tornare alla schermata del micro Omnipod.

   > ![Schermata Storico pod con i pulsanti di filtro](../images/omnipod/Pod_History_3.png)

   > ![Pod_History_4](../images/omnipod/Pod_History_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Il secondo screenshot è di una versione precedente di **AAPS** e in **AAPS** 4 può essere diverso.
   > ```

### Vedere le impostazioni e lo storico del RileyLink

La schermata **Statistiche RileyLink** mostra le impostazioni del tuo RileyLink e del pod attivo, e lo storico delle comunicazioni di entrambi. Ha due schede: **Impostazioni** e **Storico**.

Il pulsante **Statistiche RileyLink** è nascosto per impostazione predefinita. Per mostrarlo nella schermata del micro Omnipod, abilita **Mostra tasto "statistiche RileyLink" nel menu gestione pod** nelle [impostazioni di Omnipod](#OmnipodEros-omnipod-settings), sotto **Altro**.

#### Ristabilire manualmente la comunicazione Bluetooth con il dispositivo di comunicazione con il pod

Se il tuo dispositivo di comunicazione con il pod è rimasto per un po' fuori dalla portata Bluetooth del telefono, **Stato RileyLink** può mostrare **RileyLink irraggiungibile** nella schermata del micro Omnipod. **AAPS** di solito si riconnette da solo quando il dispositivo torna in portata. Se non succede:

1. Assicurati che il RileyLink sia acceso, carico e vicino al telefono.

2. Nella schermata del micro Omnipod premi **Reset RileyLink**. Un messaggio conferma **Reset configurazione RileyLink**. Vedi le [note su Reset RileyLink](#OmnipodEros-reset-rileylink-config-notes) qui sotto.

3. Se la **connessione Bluetooth** non si ristabilisce, prova a **disattivare** e poi **riattivare** il Bluetooth sul telefono.

4. Se continua a non riconnettersi, premi **Accoppia RileyLink** e seleziona di nuovo il tuo RileyLink.

5. Dopo una riconnessione riuscita, **Stato RileyLink** mostra **Connesso**. Puoi controllare anche **Stato connessione** nella scheda **Impostazioni** della schermata **Statistiche RileyLink**. Complimenti, hai ricollegato ad AAPS il tuo dispositivo di comunicazione con il pod!

![RileyLink_Bluetooth_Reset_1](../images/omnipod/RileyLink_Bluetooth_Reset_1.png) ![RileyLink_Bluetooth_Reset_2](../images/omnipod/RileyLink_Bluetooth_Reset_2.png)

![RileyLink_Bluetooth_Reset_3](../images/omnipod/RileyLink_Bluetooth_Reset_3.png)

![RileyLink_Bluetooth_Reset_4](../images/omnipod/RileyLink_Bluetooth_Reset_4.png)

![RileyLink_Bluetooth_Reset_5](../images/omnipod/RileyLink_Bluetooth_Reset_5.png)

```{admonition} Older screenshot
:class: note
Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 ti riconnetti con **Reset RileyLink** o **Accoppia RileyLink** nella schermata del micro Omnipod, invece del pulsante di aggiornamento nella schermata Impostazioni RileyLink.
```

#### Impostazioni del dispositivo di comunicazione con il pod e del pod attivo

Questa schermata mostra le informazioni e lo stato sia del dispositivo di comunicazione con il pod attualmente accoppiato, sia del pod Omnipod Eros attualmente attivo. Le informazioni si aggiornano automaticamente.

1. Apri la schermata del micro Omnipod (**Gestisci** > **Micro**) e premi **Statistiche RileyLink**. La scheda **Impostazioni** mostra il **RileyLink** attualmente accoppiato e il pod attivo (**Dispositivo**).

   > ![RileyLink_Statistics_Settings_1](../images/omnipod/RileyLink_Statistics_Settings_1.png) ![RileyLink_Statistics_Settings_2](../images/omnipod/RileyLink_Statistics_Settings_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 **Statistiche RileyLink** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu **POD MGMT**.
   > ```

   > ![RileyLink_Statistics_Settings_3](../images/omnipod/RileyLink_Statistics_Settings_3.png)

##### Campi del RileyLink

> - **Indirizzo:** indirizzo MAC del dispositivo di comunicazione con il pod accoppiato.
> - **Nome:** nome Bluetooth del dispositivo di comunicazione con il pod accoppiato.
> - **Livello batteria:** il livello attuale della batteria del dispositivo di comunicazione con il pod connesso. Compare solo quando **Mostra livello batteria riportato da OrangeLink/EmaLink/DiaLink** è abilitato.
> - **Stato connessione**: lo stato attuale della connessione Bluetooth tra il dispositivo di comunicazione con il pod e il telefono con AAPS.
> - **Errore connessione:** se c'è un errore nella connessione Bluetooth del dispositivo di comunicazione con il pod, i dettagli vengono mostrati qui.
> - **Versione firmware:** la versione del firmware installata sul dispositivo di comunicazione con il pod connesso.

##### Campi del dispositivo - con un pod attivo

> - **Tipo dispositivo:** il tipo di dispositivo che comunica con il dispositivo di comunicazione con il pod (Omnipod (Eros)).
> - **Modello dispositivo configurato:** il modello del dispositivo configurato per comunicare con il dispositivo di comunicazione con il pod.
> - **Modello dispositivo connesso:** il modello del dispositivo che sta comunicando in questo momento con il dispositivo di comunicazione con il pod.
> - **Numero seriale micro:** numero seriale del pod attualmente attivato.
> - **Frequenza micro:** frequenza radio usata per comunicare con il pod.
> - **Ultima frequenza usata:** ultima frequenza radio nota usata dal pod per comunicare con il dispositivo di comunicazione con il pod.
> - **Ultimo contatto dispositivo:** data e ora dell'ultimo contatto tra il pod e il dispositivo di comunicazione con il pod.

(omnipod-eros-rileylink-and-active-pod-history)=
#### RileyLink e storico del pod attivo

Questa scheda elenca, dal più recente, ogni stato o azione del RileyLink o del pod attualmente connesso. Lo storico è disponibile solo per il pod attualmente attivo. Dopo un cambio del pod, questo storico viene cancellato e vengono registrati e mostrati solo gli eventi del pod appena attivato.

1. Apri la schermata del micro Omnipod (**Gestisci** > **Micro**), premi **Statistiche RileyLink** e poi tocca la scheda **Storico**.

   > ![RileyLink_Statistics_History_1](../images/omnipod/RileyLink_Statistics_History_1.png) ![RileyLink_Statistics_History_2](../images/omnipod/RileyLink_Statistics_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 **Statistiche RileyLink** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu **POD MGMT**.
   > ```

   > ![RileyLink_Statistics_History_3](../images/omnipod/RileyLink_Statistics_History_3.png)

##### Campi

Ogni voce mostra:

> - **Dispositivo:** il dispositivo a cui si riferisce l'azione o lo stato.
> - **Ora:** l'ora dell'evento.
> - **Stato o azione:** lo stato del dispositivo o l'azione che ha eseguito.

(OmnipodEros-omnipod-pod-tab)=

## Schermata del micro Omnipod

Qui sotto trovi la spiegazione dei campi di stato e dei pulsanti della **schermata del micro Omnipod** (**Gestisci** > **Micro**, oppure **Configurazione** > **Micro** > **Apri plugin**).

L'icona a forma di ingranaggio in alto a destra apre le [impostazioni di Omnipod](#OmnipodEros-omnipod-settings).

*NOTA: se un campo di stato mostra (incerto), premi **Aggiorna** per aggiornare lo stato del pod e cancellare l'indicazione.*

![Schermata del micro Omnipod](../images/v4/Pumps/omnipod_pump_screen.png)

![Omnipod_Tab](../images/omnipod/Omnipod_Tab.png)

```{admonition} Older screenshot
:class: note
Lo screenshot qui sopra è di una versione precedente di **AAPS**, in cui questa schermata era la scheda **Omnipod (POD)**. In **AAPS** 4 è la schermata del micro Omnipod, e alcuni nomi di campi e pulsanti sono diversi.
```

### Campi

- **Stato RileyLink:** mostra lo stato attuale della connessione del RileyLink. Gli errori sono mostrati in rosso.

- *Non avviato* - nessun RileyLink è ancora accoppiato, oppure la connessione non è partita.
- *RileyLink irraggiungibile* - il dispositivo di comunicazione con il pod è fuori dalla portata Bluetooth del telefono, è spento o ha un guasto che impedisce la comunicazione Bluetooth.
- *RileyLink pronto* - il dispositivo di comunicazione con il pod è acceso e sta avviando la connessione Bluetooth.
- *Connesso* - il dispositivo di comunicazione con il pod è acceso, connesso e in grado di comunicare via Bluetooth.

- **ID univoco:** mostra l'indirizzo del pod attivo.

- **Numero LOT:** mostra il numero LOT del pod attivo.

- **Numero sequenza:** mostra il numero seriale (TID) del pod.

- **Versione firmware:** mostra la versione del firmware del pod attivo.

- **Ora nel pod:** mostra l'ora attuale del pod attivo. Viene evidenziata quando differisce dall'ora del telefono per più di 5 minuti.

- **Scadenza pod:** mostra la data e l'ora in cui scade il pod attivo. Il testo diventa giallo nelle ultime 4 ore prima di questo momento. Non diventa mai rosso, perché il pod continua a erogare insulina anche dopo.

- **Fine definitiva pod:** mostra la fine del periodo di tolleranza del pod (8 ore dopo **Scadenza pod**, per una durata massima del pod di 80 ore). Il testo diventa giallo quando inizia il periodo di tolleranza (a **Scadenza pod**) e rosso nelle ultime 4 ore prima della fine definitiva. Durante il periodo di tolleranza mostra anche il tempo rimasto, per esempio *(17m remaining)*. Alla fine definitiva il pod smette di erogare insulina e va cambiato.

- **Stato pod:** mostra lo stato del pod attivo (per esempio **Nessun pod attivo**, **In esecuzione** o **Sospeso**).

- **Ultima connessione:** mostra l'ultima volta in cui è stata raggiunta la comunicazione con il pod attivo. Il testo diventa rosso quando viene superata la [soglia di micro irraggiungibile](#OmnipodEros-troubleshooting).

- *Pochi istanti fa* - meno di 20 secondi fa.
- *Meno di un minuto fa* - più di 20 secondi ma meno di 60 secondi fa.
- *1 minuto fa* - più di 60 secondi ma meno di 120 secondi (2 min)
- *XX minuti fa* - più di 2 minuti fa, come indicato dal valore di XX

- **Ultimo bolo:** mostra la dose dell'ultimo bolo inviato al pod attivo e, tra parentesi, quanto tempo fa è stato dato.

- **Velocità basale originale:** mostra la velocità basale programmata per l'ora attuale nel profilo basale.

- **Velocità basale temporanea:** compare solo mentre è in corso una basale temporanea. La mostra nel formato seguente:

- Unità / ora @ ora in cui è stato dato il TBR (minuti trascorsi / minuti totali del TBR)
- *Esempio:* 0.00U/h @18:25 ( 90/120 minuti)

- **Serbatoio:** mostra **Oltre 50 U rimaste** quando nel serbatoio restano più di 50 unità. Sotto questo valore viene mostrato il numero approssimato di unità. Il testo diventa rosso sotto la soglia di serbatoio basso impostata nelle [impostazioni Avvisi](#OmnipodEros-omnipod-settings).

- **Totale erogato:** mostra il numero totale di unità di insulina erogate dal serbatoio. *Nota: è un valore approssimato, perché il riempimento del pod non è un processo esatto.*

- **Avvisi pod attivi:** riservato agli avvisi attualmente in corso sul pod attivo. Di solito si usa quando sono passate più di 72 ore dalla scadenza del pod e i bip di avviso del pod sono attivi.

- **Errori:** mostra l'ultimo errore riscontrato (in rosso). Controlla lo [storico del pod](#OmnipodEros-view-pod-history), lo [storico del RileyLink](#omnipod-eros-rileylink-and-active-pod-history) e i file di log per trovare errori passati e informazioni più dettagliate.

### Pulsanti

I pulsanti in fondo alla schermata del micro cambiano in base alla situazione. I pulsanti che non si possono usare in questo momento sono grigi, per esempio mentre il RileyLink non è connesso.

**Pulsanti di stato del pod** (compaiono quando un pod è attivo):

- **Aggiorna:** invia un comando di aggiornamento al pod attivo per aggiornarne lo stato. Usalo per aggiornare lo stato del pod e cancellare i campi di stato che contengono il testo (incerto). Per altre informazioni, vedi la [sezione Risoluzione problemi](#OmnipodEros-troubleshooting) qui sotto.

  ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 è un pulsante di testo chiamato **Aggiorna** nella schermata del micro Omnipod.
  ```

- **Silenzia avvisi:** silenzia i bip e le notifiche di scadenza del pod e di serbatoio basso. Compare solo quando il pod ha un avviso attivo e **Silenzia automaticamente avvisi pod** è disabilitato. Dopo che gli avvisi sono stati silenziati, il pulsante scompare.

  ![ack_alerts](../images/omnipod/ICONS/omnipod_overview_ack_alerts.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 questo pulsante si chiama **Silenzia avvisi**.
  ```

- **Imposta ora:** aggiorna l'ora del pod con l'ora attuale del tuo telefono. Compare solo quando l'ora del pod differisce dall'ora del telefono per più di 5 minuti.

  ![set_time](../images/omnipod/ICONS/omnipod_overview_set_time.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 è un pulsante di testo chiamato **Imposta ora** nella schermata del micro Omnipod.
  ```

- **Sospendi:** sospende l'erogazione di insulina sul pod attivo. Compare solo se è attivato nelle impostazioni (**Mostra il tasto "Sospendi erogazione" nella schermata del micro**).

  ![suspend](../images/omnipod/ICONS/omnipod_overview_suspend.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 è un pulsante di testo chiamato **Sospendi** nella schermata del micro Omnipod.
  ```

- **Riprendi erogazione:** riprende l'erogazione di insulina sul pod attivo che è attualmente sospeso. Compare solo mentre il pod è sospeso.

  ![resume](../images/omnipod/ICONS/omnipod_overview_resume.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 è un pulsante di testo chiamato **Riprendi erogazione** nella schermata del micro Omnipod.
  ```

**Pulsanti di gestione del pod e del RileyLink:**

![Omnipod_Tab_Pod_Management](../images/omnipod/Omnipod_Tab_Pod_Management.png)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 non c'è il menu Gestione pod: queste azioni sono pulsanti direttamente nella schermata del micro Omnipod.
```

- **Attiva pod:** riempie e attiva un pod nuovo. Compare quando non c'è nessun pod attivo. È abilitato solo quando il RileyLink è connesso.

  ![activate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_activate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 **Attiva pod** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu Gestione pod.
  ```

- **Disattiva pod:** disattiva il pod attualmente attivo. Compare appena un pod è accoppiato, anche quando un'attivazione si è fermata a metà (per esempio perché il pod si è guastato durante l'attivazione). È abilitato solo quando il RileyLink è connesso. **AAPS** ti chiede di confermare prima di disattivare il pod.

- Usa questo comando per disattivare un pod che emette l'allarme continuo (errore 49).
- Se la disattivazione fallisce, la procedura guidata di disattivazione offre l'opzione **Scarta pod**.

  ![deactivate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_deactivate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 **Disattiva pod** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu Gestione pod.
  ```

- **Esegui BIP di prova:** quando lo premi, il pod emette un solo bip di prova. Compare quando un pod è accoppiato.

  ![play_test_beep](../images/omnipod/ICONS/omnipod_overview_pod_management_play_test_beep.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 **Esegui BIP di prova** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu Gestione pod.
  ```

- **Storico pod:** mostra lo storico delle attività del pod attivo. Vedi [Vedere lo storico del pod](#OmnipodEros-view-pod-history).

  ![pod_history](../images/omnipod/ICONS/omnipod_overview_pod_management_pod_history.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 **Storico pod** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu Gestione pod.
  ```

- **Accoppia RileyLink:** cerca il tuo dispositivo di comunicazione con il pod e lo accoppia. Vedi [Configurazione del RileyLink](#OmnipodEros-rileylink-setup).

- **Statistiche RileyLink:** apre la schermata Statistiche RileyLink con due schede. Compare solo se è abilitato nelle impostazioni (**Mostra tasto "statistiche RileyLink" nel menu gestione pod**).

- **Impostazioni** - mostra le informazioni sulle impostazioni del RileyLink e del pod attivo
- **Storico** - mostra lo storico delle comunicazioni del RileyLink e del pod

  ![rileylink_stats](../images/omnipod/ICONS/omnipod_overview_pod_management_rileylink_stats.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 **Statistiche RileyLink** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu Gestione pod.
  ```

- **Reset RileyLink:** reimposta la configurazione del dispositivo di comunicazione con il pod attualmente connesso. Quando la comunicazione parte, al RileyLink vengono inviati e impostati dati specifici:

- Vengono impostati i registri di memoria
- Vengono impostati i protocolli di comunicazione
- Viene impostata la radiofrequenza regolata
  > 
  > Vedi le [note aggiuntive](#OmnipodEros-reset-rileylink-config-notes) qui sotto.

  ![reset_rileylink_config](../images/omnipod/ICONS/omnipod_overview_pod_management_reset_rileylink_config.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 questo pulsante si chiama **Reset RileyLink** ed è nella schermata del micro Omnipod.
  ```

- **Scarta pod:** scarta lo stato di un pod che non risponde, dopo una conferma. Compare solo quando un pod è stato avviato ma non è del tutto accoppiato, perché una disattivazione corretta non è più possibile:

- Un **pod non è accoppiato del tutto** e quindi ignora i comandi di disattivazione.
- Un **pod si blocca** durante l'accoppiamento tra un passo e l'altro.
- Un **pod semplicemente non si accoppia.**
  > 
  > Dopo aver scartato un pod, **AAPS** non può più comunicare con lui. Togli il pod dal corpo.

  ![discard_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_discard_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Lo screenshot qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 **Scarta pod** è un pulsante nella schermata del micro Omnipod, invece di stare nel menu Gestione pod.
  ```

(OmnipodEros-reset-rileylink-config-notes)=

#### *Note su Reset RileyLink*

- Si usa soprattutto quando il dispositivo di comunicazione con il pod attivo non risponde e la comunicazione è bloccata.
- Se il dispositivo di comunicazione con il pod viene spento e poi riacceso, premi **Reset RileyLink** in modo che questi parametri di comunicazione vengano impostati di nuovo nel dispositivo.
- Se NON lo fai, dovrai riavviare AAPS dopo aver spento e riacceso il dispositivo di comunicazione con il pod.
- Questo pulsante **NON** va premuto quando passi da un dispositivo di comunicazione con il pod a un altro.

(OmnipodEros-omnipod-settings)=

## Impostazioni di Omnipod

Per aprire le impostazioni del driver Omnipod, puoi:

- premere l'icona a forma di ingranaggio in alto a destra nella schermata del micro Omnipod (**Gestisci** > **Micro**), oppure
- aprire il **menu** in alto a sinistra (☰) > **Configurazione** > **Micro** e premere **Impostazioni** sulla scheda **Omnipod Eros**.

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 apri le impostazioni con **Impostazioni** sulla scheda **Omnipod Eros** o con l'icona a forma di ingranaggio nella schermata del micro Omnipod, invece dell'ingranaggio in **Configurazione** o del menu a 3 puntini.
```

Le impostazioni sono raggruppate come elencato qui sotto. Tocca un gruppo per espanderlo. La maggior parte delle voci sono interruttori che puoi abilitare o disabilitare:

![Impostazioni del driver Omnipod](../images/v4/Pumps/omnipod_settings.png)

*NOTA: un asterisco (\*) indica che per quell'impostazione il valore predefinito è abilitato.*

### RileyLink

Impostazioni per il dispositivo di comunicazione con il pod. Il dispositivo si accoppia con il pulsante **Accoppia RileyLink** nella schermata del micro (vedi [Configurazione del RileyLink](#OmnipodEros-rileylink-setup)).

- **Usa scansione:** esegue una scansione prima di connettersi all'OrangeLink. Questo può migliorare le connessioni. Se serve, si può usare anche con altri cloni del RileyLink.

- **Mostra livello batteria riportato da OrangeLink/EmaLink/DiaLink:** mostra il livello reale della batteria dell'OrangeLink/EmaLink/DiaLink. È **fortemente consigliato** che tutti gli utenti di OrangeLink/EmaLink/DiaLink abilitino questa impostazione.

- NON funziona con il RileyLink originale.
- Potrebbe non funzionare con le alternative al RileyLink.
- Abilitato - mostra il livello della batteria per i dispositivi di comunicazione con il pod che lo supportano.
- Disabilitato - mostra il valore N.D.

- **Abilita log cambio batteria in "Azioni":** disponibile solo quando l'impostazione di indicazione della batteria qui sopra è abilitata. Alcuni dispositivi di comunicazione con il pod usano normali batterie che puoi cambiare. Con questa impostazione abilitata, puoi registrare un **Cambio batteria micro** come [voce del Careportal](#aaps-screens-careportal) per annotare il cambio e azzerare l'età della batteria.

### BIP di conferma

Fornisce bip di conferma dal pod per le erogazioni e le modifiche di bolo, basale, SMB e TBR.

- **\*BIP bolo abilitato:** abilita o disabilita i bip di conferma quando viene erogato un bolo.
- **BIP basale abilitato:** abilita o disabilita i bip di conferma quando viene impostata una nuova velocità basale, viene annullata la velocità basale attiva o viene modificata la velocità basale attuale.
- **\*BIP SMB abilitato:** abilita o disabilita i bip di conferma quando viene erogato un SMB.
- **BIP TBR abilitato:** abilita o disabilita i bip di conferma quando un TBR viene impostato o annullato.

### Avvisi

Fornisce avvisi di AAPS e annunci di Nightscout per la scadenza e lo spegnimento del pod e per il livello basso del serbatoio, in base alla soglia in unità che hai definito.

*Nota: una notifica di AAPS viene SEMPRE emessa per ogni avviso, dopo la prima comunicazione con il pod successiva all'attivazione dell'avviso. Chiudere la notifica NON silenzia l'avviso, A MENO CHE non sia abilitato **Silenzia automaticamente avvisi pod**. Per silenziare l'avviso A MANO, apri la schermata del micro Omnipod e premi **Silenzia avvisi**.*

- **\*Promemoria scadenza abilitato:** quando è abilitato, il pod emette dei bip quando viene raggiunta l'ora impostata qui sotto.
- **Allarme orario prima dello spegnimento (80 ore):** il numero di ore prima dello spegnimento del pod (80 ore dopo l'attivazione) a cui scatta il promemoria di scadenza (da 1 a 8 ore, predefinito 8).
- **\*Avviso livello serbatoio basso abilitato:** abilita o disabilita un avviso quando le unità rimaste nel pod raggiungono il limite di serbatoio basso definito nel campo Numero di unità.
- **Numero di unità:** il numero di unità a cui scatta l'avviso di serbatoio basso del pod (da 5 a 50, predefinito 20).
- **Silenzia automaticamente avvisi pod:** quando è abilitato, viene comunque emessa una notifica, ma l'avviso viene silenziato in automatico alla prima comunicazione con il pod dopo l'inizio dell'avviso.

### Notifiche

Fornisce notifiche di AAPS e avvisi sonori sul telefono quando non è certo se gli eventi TBR, SMB o bolo sono andati a buon fine.

*NOTA: sono solo notifiche, non vengono emessi bip di avviso.*

- **\*Suono notifiche TBR incerto abilitato:** abilita o disabilita questa impostazione per ricevere un avviso sonoro e una notifica visiva quando AAPS non è certo che un TBR sia stato impostato con successo.
- **\*Suono notifiche SMB incerto abilitato:** abilita o disabilita questa impostazione per ricevere un avviso sonoro e una notifica visiva quando AAPS non è certo che un SMB sia stato erogato con successo.
- **\*Suono notifiche bolo incerto abilitato:** abilita o disabilita questa impostazione per ricevere un avviso sonoro e una notifica visiva quando AAPS non è certo che un bolo sia stato erogato con successo.

### Altro

Fornisce impostazioni avanzate per aiutare il debug.

- **Mostra il tasto "Sospendi erogazione" nella schermata del micro:** nasconde o mostra il tasto **Sospendi** nella schermata del micro Omnipod.
- **Mostra tasto "log impulsi" nel menu gestione pod:** questa impostazione è ancora presente, ma la versione attuale della schermata del micro non ha un pulsante **Log impulsi**.

- **Mostra tasto "statistiche RileyLink" nel menu gestione pod:** nasconde o mostra il pulsante **Statistiche RileyLink** nella schermata del micro Omnipod.
- **\*Rilevamento ora legale/fuso orario abilitato:** permette di rilevare automaticamente i cambi di fuso orario se usi il telefono in una zona dove vige l'ora legale.

### Cambiare o rimuovere il dispositivo di comunicazione con il pod attivo (RileyLink)

Poiché esistono molte alternative al RileyLink originale (come OrangeLink o EmaLink), o può servirti avere più dispositivi di comunicazione con il pod o uno di riserva, potresti dover passare a un altro dispositivo.

Per cambiare, apri la schermata del micro Omnipod (**Gestisci** > **Micro**), premi **Associa RileyLink** e seleziona il nuovo dispositivo, come descritto in [Configurazione del RileyLink](#OmnipodEros-rileylink-setup). Il nuovo dispositivo sostituisce quello accoppiato prima.

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_Add_1](../images/omnipod/RileyLink_Setup_Add_1.png)

![RileyLink_Setup_Add_2](../images/omnipod/RileyLink_Setup_Add_2.png)

![RileyLink_Setup_Add_3](../images/omnipod/RileyLink_Setup_Add_3.png) ![RileyLink_Setup_Add_4](../images/omnipod/RileyLink_Setup_Add_4.png)

```{admonition} Older screenshot
:class: note
Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 aggiungi un dispositivo con **Accoppia RileyLink** nella schermata del micro Omnipod, invece di **Configurazione RileyLink** nelle impostazioni di Omnipod, e la scansione parte in automatico.
```

Non c'è un pulsante separato per rimuovere un dispositivo accoppiato. Se smetti di usare un RileyLink, accoppia semplicemente quello nuovo quando ti serve.

![RileyLink_Setup_Remove_1](../images/omnipod/RileyLink_Setup_Remove_1.png)

![RileyLink_Setup_Remove_2](../images/omnipod/RileyLink_Setup_Remove_2.png)

![RileyLink_Setup_Remove_3](../images/omnipod/RileyLink_Setup_Remove_3.png)

![RileyLink_Setup_Remove_4](../images/omnipod/RileyLink_Setup_Remove_4.png)

```{admonition} Older screenshot
:class: note
Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 non c'è il pulsante **Rimuovi**: accoppiando un nuovo RileyLink si sostituisce il precedente.
```

## Riga di stato e Careportal

Ci sono alcuni punti specifici in cui l'Omnipod si differenzia dai micro con tubo, soprattutto dopo l'applicazione di un nuovo pod.

Le età di **insulina** e **cannula** nella [riga di stato](#screens-sensor-level-battery) della schermata principale vengono **azzerate** a 0 giorni e 0 ore **a ogni cambio del pod**. Questo succede per come è costruito e funziona il micro Omnipod. La **batteria del micro** e il **serbatoio dell'insulina** sono contenuti dentro ogni pod. Poiché il pod inserisce la cannula direttamente nella pelle, nel punto in cui viene applicato, nei micro Omnipod non c'è un tubo tradizionale. *Per questo, dopo ogni cambio del pod l'età di ciascuno di questi valori si azzera automaticamente.* L'**età della batteria del micro** non viene indicata, perché la batteria del pod dura sempre più della vita del pod (massimo 80 ore).

![Pannello di stato esteso di un micro patch: età della cannula e dell'insulina a 0h dopo un cambio del pod, nessuna riga della batteria del micro](../images/omnipod/Actions_Tab.png)

### Livelli

**Livello insulina**

L'indicazione della quantità di insulina nel pod Omnipod Eros non è esatta. Questo perché non si sa esattamente quanta insulina sia stata messa nel pod: si sa solo che, quando suonano i 2 bip durante il riempimento del pod, sono state riempite almeno 80 unità. Un pod può contenere al massimo 200 unità. Anche il riempimento può introdurre una variazione, perché non è un processo esatto. Per questi due motivi, il driver Omnipod è stato scritto per dare la migliore stima possibile dell'insulina rimasta nel serbatoio.

> - **Sopra 50 unità** - indica 50+U quando nel serbatoio ci sono più di 50 unità.
> - **Sotto 50 unità** - indica un valore calcolato approssimato dell'insulina rimasta nel serbatoio.
> - **SMS** - restituisce il valore o 50+U nelle risposte SMS
> - **Nightscout** - carica il valore 50 su Nightscout quando ci sono più di 50 unità (versione 14.07 e precedenti).  Le versioni più recenti indicano 50+ quando ci sono più di 50 unità.

**Livello della batteria**

L'indicazione del livello della batteria è un'impostazione che puoi abilitare per ottenere il livello attuale della batteria dei dispositivi di comunicazione con il pod, come OrangeLink, EmaLink o DiaLink.  L'hardware RileyLink non è in grado di indicare il livello della sua batteria.  Il livello della batteria viene indicato dopo ogni comunicazione con il pod, quindi durante la ricarica potresti non vedere un aumento lineare.  Un aggiornamento manuale aggiorna il livello attuale della batteria.  Quando un dispositivo di comunicazione con il pod supportato è scollegato, viene indicato il valore 0%.

> - **L'hardware RileyLink NON è in grado di indicare il livello della batteria**
> - **Per vedere i valori del livello della batteria, nelle impostazioni di Omnipod DEVE essere abilitata l'opzione "Mostra livello batteria riportato da OrangeLink/EmaLink/DiaLink"**
> - **L'indicazione del livello della batteria funziona SOLO con i dispositivi OrangeLink, EmaLink e DiaLink**
> - **L'indicazione del livello della batteria POTREBBE funzionare con altri dispositivi (escluso RileyLink)**
> - **SMS** - restituisce il livello attuale della batteria come risposta quando esiste un livello reale; il valore N.D. non viene restituito
> - **Nightscout** - il livello della batteria viene indicato quando esiste un livello reale; il valore N.D. non viene indicato

(OmnipodEros-troubleshooting)=

## Risoluzione problemi

### Guasti del pod

Ogni tanto i pod si guastano per vari motivi, compresi problemi hardware del pod stesso. La buona pratica è non chiamare Insulet per questi casi, perché AAPS non è un uso approvato. Puoi trovare un elenco dei codici di guasto [qui](https://github.com/openaps/openomni/wiki/Fault-event-codes), per aiutarti a capire la causa.

### Prevenire i guasti 49 del pod

Questo guasto è legato a uno stato del pod non corretto per un comando, oppure a un errore durante un comando di erogazione dell'insulina. Ti consigliamo di impostare la sincronizzazione con Nightscout su *solo caricamento*: lascia disabilitate tutte le opzioni "Ricevi ... da NS" nelle impostazioni di sincronizzazione del client Nightscout (vedi [Nightscout](../SettingUpAaps/Nightscout.md)) per evitare possibili errori.

### Avvisi di micro irraggiungibile

Ti consigliamo di impostare gli avvisi di micro irraggiungibile a **120 minuti**. Premi l'icona **Impostazioni** (ingranaggio) in alto a destra nella schermata principale, seleziona **Avvisi locali** > **Soglia micro irraggiungibile** e imposta **120**.

(OmnipodEros-import-settings-from-previous-aaps)=
### Importare le impostazioni da una versione precedente di AAPS

```{admonition} Importing settings can end your active Pod
:class: warning
Sul telefono che sta già usando il pod, lascia **Sostituisci anche le impostazioni del micro** senza spunta: la sessione del pod viene mantenuta e vengono importate solo le altre impostazioni. Spuntala solo con un file esportato durante il pod che stai indossando adesso. Vedi [Micro tubeless](#ExportImportSettings-tubeless-pumps).
```

Il modo più sicuro per reinstallare **AAPS** è tra due pod:

1. Disattiva la sessione del tuo pod. Verifica di non avere una sessione pod attiva.
2. Esporta le tue impostazioni e conserva una copia in un posto sicuro.
3. Disinstalla la versione precedente di AAPS e riavvia il telefono.
4. Installa la nuova versione di AAPS e verifica di non avere una sessione pod attiva.
5. Importa le tue impostazioni e attiva il nuovo pod.

### Avvisi del driver Omnipod

Tieni presente che il driver Omnipod mostra vari avvisi particolari nella **schermata principale**: la maggior parte sono informativi e si possono chiudere, mentre alcuni indicano un'azione da fare per risolvere la causa dell'avviso. Qui sotto trovi un riepilogo dei principali avvisi che puoi incontrare:

#### Nessun pod attivo

Nessuna sessione pod attiva rilevata. Puoi chiudere temporaneamente questo avviso premendo **SNOOZE**, ma continuerà a ripresentarsi finché non attivi un nuovo pod. Quando il pod viene attivato, questo avviso si silenzia automaticamente.

#### Pod sospeso

Avviso informativo: il pod è stato sospeso.

#### Impostazione profilo basale fallita. L'erogazione potrebbe essere sospesa! Aggiorna manualmente lo stato del pod nella schermata del micro e riprendi l'erogazione se necessario.

Avviso informativo: l'impostazione del profilo basale del pod è fallita. Apri la schermata del micro Omnipod e premi **Aggiorna**, poi **Riprendi erogazione** se serve.

#### Impossibile verificare se il bolo SMB è riuscito. Se sei sicuro che il bolo non sia riuscito, devi eliminare manualmente l'inserimento SMB da Trattamenti.

Avviso: non è stato possibile verificare se il bolo SMB è riuscito. Controlla il campo **Ultimo bolo** nella schermata del micro Omnipod per vedere se l'SMB è riuscito. Se non è riuscito, elimina la voce dai trattamenti.

#### Non è certo che "task bolus/TBR/SMB" sia stato completato: verifica manualmente se è andato a buon fine.

Per il modo in cui RileyLink e Omnipod comunicano, possono capitare situazioni in cui *non è certo* che un comando sia stato elaborato con successo. Era necessario avvisare l'utente di questa incertezza.

Qui sotto trovi alcuni esempi di quando può comparire una notifica di incertezza.

- **Boli** - i boli incerti non possono essere verificati automaticamente. La notifica resta fino al bolo successivo, ma un aggiornamento manuale del pod la cancella. *Per impostazione predefinita, i bip di avviso sono abilitati per questo tipo di notifica, perché dovrai verificarli manualmente.*
- **TBR, stati del pod, cambi profilo, cambi dell'ora** - un aggiornamento manuale del pod cancella il messaggio.
- **Deviazione dell'ora del pod -** quando l'ora del pod e quella del telefono differiscono troppo, il loop di AAPS fatica a funzionare e a fare previsioni e raccomandazioni di dose accurate. Se la differenza di ora tra il pod e il telefono è superiore a 5 minuti, nella schermata del micro Omnipod compare un pulsante **Imposta ora**. Premi **Imposta ora** per sincronizzare l'ora del pod con quella del telefono. Se dopo **Stato pod** mostra **Sospeso**, premi **Riprendi erogazione** per riprendere il normale funzionamento del pod.

## Buone pratiche

(OmnipodEros-optimal-omnipod-and-rileylink-positioning)=

### Posizione ottimale di Omnipod e RileyLink

L'antenna usata dal RileyLink per comunicare con un pod Omnipod è un'antenna elicoidale a spirale a 433 MHz. Per come è costruita, irradia un segnale omnidirezionale a forma di ciambella tridimensionale, con l'asse z che rappresenta l'antenna in posizione verticale. Questo significa che ci sono posizioni ottimali in cui mettere il RileyLink, soprattutto durante le procedure di attivazione e disattivazione del pod.

![Toroid_w_CS](../images/omnipod/Toroid_w_CS.png)

> *(Fig. 1 Grafico dell'antenna elicoidale a spirale con diagramma omnidirezionale*)

Per motivi di sicurezza, l'*attivazione* del pod deve avvenire a una distanza *più ravvicinata (~30 cm o meno)* rispetto ad altre operazioni, come dare un bolo, impostare un TBR o semplicemente aggiornare lo stato del pod. Per come il RileyLink trasmette il segnale, NON è consigliato mettere il pod direttamente sopra o proprio accanto al RileyLink.

L'immagine qui sotto mostra come posizionare al meglio il RileyLink durante le procedure di attivazione e disattivazione del pod. Il pod può attivarsi anche in altre posizioni, ma avrai più successo con la posizione mostrata nell'immagine qui sotto.

*Nota: se la comunicazione con il RileyLink fallisce anche con il pod nella posizione ottimale, la causa può essere una batteria scarica, che riduce la portata dell'antenna del RileyLink. Per evitare il problema, assicurati che il RileyLink sia ben carico o collegato direttamente a un cavo di ricarica durante la procedura.*

![Omnipod_pod_and_RileyLink_Position](../images/omnipod/Omnipod_pod_and_RileyLink_Position.png)

## Dove trovare aiuto

Tutto lo sviluppo del driver Omnipod viene fatto dalla community su base volontaria: ti chiediamo di essere rispettoso e di seguire queste indicazioni quando chiedi aiuto:

- **Livello 0:** leggi la sezione pertinente di questa documentazione, per essere sicuro di aver capito come dovrebbe funzionare la funzione con cui hai difficoltà.
- **Livello 1:** se hai ancora problemi che non riesci a risolvere con questo documento, vai sul canale *#androidaps* di **Discord** usando [questo link di invito](https://discord.gg/4fQUWHZ4Mw).
- **Livello 2:** cerca tra le segnalazioni esistenti per vedere se il tuo problema è già stato segnalato; se non c'è, crea una nuova [segnalazione (issue)](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).
- **Sii paziente: la maggior parte dei membri della nostra comunità sono volontari di buon cuore, e risolvere i problemi richiede spesso tempo e pazienza sia da parte degli utenti sia degli sviluppatori.**
