# Configurare AAPS sul tuo orologio Wear OS

Le istruzioni qui sotto valgono per l'apk **AAPS Wear** che devi creare. Se non l'hai ancora creato, vedi la guida [qui](../WearOS/BuildingAapsWearOS.md). Quando lo crei, assicurati di usare lo stesso file keystore che hai usato per l'apk **AAPS** del telefono.

Puoi usare in parte queste informazioni anche per l'apk **Wear** di **AAPSClient** e di **PumpControl**. Ogni app **Wear** comunica con la corrispondente app del telefono. Per esempio: l'app **AAPSClient Wear** può essere usata per mostrare i dati di **AAPSClient** e non quelli di **AAPS**. Quando sono installati insieme più versioni del client (**AAPSClient**, **AAPSClient2**, **AAPSClient3**), i riquadri di ognuna hanno una piccola intestazione nel colore della versione, così le distingui mentre scorri.

## Versioni di Wear OS e compatibilità

(wearos-watchface-changes)=

### Modifiche ai quadranti Wear OS (effetto sui quadranti AAPS)

```{admonition} Why newer Wear OS watches break AAPS watchfaces
:class: warning

A giugno 2025 Google ha [annunciato modifiche](https://android-developers.googleblog.com/2025/06/upcoming-changes-to-wear-os-watch-faces.html) che eliminano gradualmente il vecchio motore dei quadranti (quello basato su AndroidX / Wearable Support Library, o "WSL") a favore del nuovo formato dichiarativo **Watch Face Format**. I quadranti personalizzati di **AAPS** sono costruiti sul vecchio motore: più nuova è la versione di Wear OS, più è probabile che un quadrante AAPS funzioni male o smetta di funzionare.

Questo riguarda in particolare i **quadranti**: le **complicazioni** di AAPS, i riquadri (tile) e le funzioni di controllo remoto non sono interessati. È anche il motivo per cui **un aggiornamento del firmware/sistema di un orologio Wear OS può rompere i quadranti AAPS**, e poi non si può tornare a una versione precedente di Wear OS. Se il tuo quadrante AAPS funziona ora, **disattiva gli aggiornamenti automatici dell'orologio**.
```

La tabella qui sotto riassume come la modifica di Google influisce sui quadranti AAPS (vecchio motore) in base alla versione di Wear OS:

| Versione di Wear OS     | Android di base | Livello API | Effetto sui quadranti AAPS (vecchi)                                                                                                                                                                                                      |
| ----------------------- | --------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wear OS 6               | Android 16      | 36          | **I vecchi quadranti non sono più disponibili** — AAPS installa invece un [quadrante in Watch Face Format](#wearos-aaps-v4-watchface): il tuo quadrante personalizzato, il quadrante con complicazioni AAPS V4 o il quadrante Panoramica |
| Wear OS 5               | Android 14      | 34          | **Grave** — la modalità attiva (interattiva) spesso non funziona, le complicazioni si bloccano, le animazioni si fermano                                                                                                                 |
| Wear OS 4               | Android 13      | 33          | **Moderato** — rallentamenti, aggiornamenti persi, guasti parziali                                                                                                                                                                       |
| Wear OS 3.0 / 3.2 / 3.5 | Android 11      | 30          | **Basso** — il vecchio motore è ancora supportato                                                                                                                                                                                        |

Se sul tuo orologio i quadranti AAPS non sono affidabili, puoi invece mostrare i dati di AAPS con le **complicazioni** di un quadrante compatibile, oppure usare [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) con una complicazione, alimentato dal plugin [App companion esterne](#external-companion-apps) di **AAPS**. Con **Wear OS 6 e successivi**, AAPS installa un quadrante sostitutivo costruito nel nuovo formato — vedi sotto.

(wearos-aaps-v4-watchface)=

### Wear OS 6 e successivi — il quadrante che installa AAPS

Gli orologi con **Wear OS 6 o successivo** non possono usare i quadranti AAPS classici come quadranti. Per questi orologi l'app AAPS dell'orologio porta tre quadranti creati nel nuovo **Watch Face Format** di Google. Wear OS permette a un'app di installare **un solo** quadrante, quindi scegli tu quale mettere sull'orologio:

- **Watchface personalizzata** (predefinita): mostra il quadrante personalizzato che hai caricato dal telefono con **Carica watchface** (vedi [Passare a un quadrante AAPS](#WearOS_changing-to-AAPS-watchface)). L'orologio disegna il tuo design come un'immagine, quindi funzionano tutti i quadranti personalizzati esistenti. Gli slot di complicazione che un quadrante personalizzato può definire **non sono disponibili** in questa immagine, perché Wear OS invia i dati delle complicazioni solo a un vero quadrante. Tieni premuto il quadrante per aprire la sua unica impostazione: se lo schermo sempre attivo mostra un semplice orologio o il tuo design, attenuato.
- **Watchface con complicazioni** (il quadrante **AAPS V4**): i suoi **sette slot di complicazione** sono **già configurati con i dati di AAPS**: valore BG, IOB, COB, la [complicazione Grafico BG](#Watchfaces-complications), velocità basale / target temporaneo e l'icona **Modalità di esecuzione** nello slot in alto a sinistra (toccala per cambiare la modalità del loop dall'orologio). Tocca l'ora in alto per aprire l'app sveglia dell'orologio. Puoi cambiare cosa mostra ogni slot nell'editor del quadrante.
- **Panoramica watchface** {bdg-info}`AAPS 4.0.2+`: un quadrante semplice, facile da leggere, che assomiglia alla panoramica sul telefono. Mostra il cerchio della glicemia, IOB, COB e una riga per ciò che il loop fa con l'insulina ora. Vedi [Panoramica watchface](#wearos-overview-watchface).

Scegli sul telefono: apri il plugin **Smartwatch** e guarda sotto **Watchface installata sull'orologio**. Questa scheda compare solo quando è connesso un orologio con Wear OS 6 o successivo.

{bdg-info}`AAPS 4.0.2+` Ogni quadrante ha una scheda con un'immagine di anteprima e una breve descrizione. Scorri di lato per vedere le altre schede. La scheda del quadrante che è sull'orologio ha una cornice e il testo **Sull'orologio**. Per cambiare quadrante, tocca **Usa sull'orologio** su un'altra scheda. (**AAPS** 4.0.1 e precedenti mostrano un elenco con i primi due quadranti.)

![Il plugin Smartwatch con le schede dei quadranti, il quadrante Panoramica è sull'orologio](../images/wearos/wear_plugin_watchface_cards.png)

**AAPS** ti chiede conferma, perché l'orologio sostituisce subito il suo quadrante. Quando passi dal **Watchface con complicazioni** o dal **Panoramica watchface** a un altro quadrante, le complicazioni che hai cambiato nell'editor del quadrante tornano ai valori predefiniti. La conferma lo dice. I pulsanti per un quadrante personalizzato (**Carica watchface** e gli altri) sono mostrati solo mentre la scheda **Watchface personalizzata** è visibile. Se carichi un quadrante personalizzato mentre sull'orologio c'è un altro quadrante, **AAPS** ti ricorda di selezionare **Watchface personalizzata**.

Una scheda può mostrare **Aggiorna AAPS sull'orologio per utilizzare questa watchface** al posto del pulsante. Allora l'app **AAPS** sull'orologio è più vecchia di quella sul telefono. Installa la stessa versione di **AAPS Wear** sull'orologio.

- Il quadrante selezionato viene **installato e attivato automaticamente** la prima volta che l'app AAPS dell'orologio gira su un orologio di questo tipo, e viene **aggiornato automaticamente** insieme all'app dell'orologio.
- Se hai rimosso il quadrante, in fondo al **menu principale** di AAPS sull'orologio compare la voce **Installa watchface**: toccala per reinstallarlo.

Quando è connesso un orologio con Wear OS 5 o precedente, la scheda **Watchface installata sull'orologio** non compare affatto (il meccanismo su cui si basa richiede Wear OS 6); i quadranti classici funzionano come prima.

(wearos-complications-watchface-setup)=

### Watchface con complicazioni — configurazione consigliata

La **Watchface con complicazioni** ha sette slot di complicazione. Tieni premuto il quadrante, tocca **Personalizza** e scegli una sorgente di dati per ogni slot. Gli slot sono numerati come nell'editor del quadrante: **1** sinistra, **2** centro, **3** destra, **4** il grafico, **5** in basso, **6** in alto a sinistra e **7** in alto a destra.

| Configurazione predefinita                                                                                       | Configurazione alternativa                                                                                           |
| ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| ![Watchface con complicazioni, configurazione predefinita](../images/wearos/complications_watchface_default.png) | ![Watchface con complicazioni, configurazione alternativa](../images/wearos/complications_watchface_alternative.png) |

| Slot | Posizione          | Predefinita                                                                          | Alternativa                                   |
| ---- | ------------------ | ------------------------------------------------------------------------------------ | --------------------------------------------- |
| 1    | Sinistra           | Icona IoB                                                                            | CoB e IoB                                     |
| 2    | Centro             | Glicemia                                                                             | Glicemia                                      |
| 3    | Destra             | Icona CoB                                                                            | Basale e Target                               |
| 4    | Grafico            | Grafico BG                                                                           | Grafico BG                                    |
| 5    | In basso           | Basale e Target                                                                      | Batteria uploader/telefono                    |
| 6    | In alto a sinistra | Modalità esecuzione                                                                  | Modalità esecuzione                           |
| 7    | In alto a destra   | Batteria uploader/telefono, oppure una scorciatoia all'app **Posticipa avviso AAPS** | Scorciatoia all'app **Posticipa avviso AAPS** |

La scorciatoia **Posticipa avviso AAPS** si sceglie tra le complicazioni **Scorciatoia app** dell'orologio. Toccandola si posticipa l'allarme che sta suonando sul telefono.

```{tip}
Attiva **Schermo sempre attivo** sull'orologio (**Impostazioni** > **Schermo**). Così il quadrante continua a mostrare la tua glicemia anche con il polso abbassato, invece di uno schermo vuoto o di un semplice orologio.
```

```{admonition} No complication data while the watch is locked
:class: note
Se sotto **Impostazioni** > **Sicurezza e privacy** è impostato un **Tipo di blocco**, l'orologio nasconde i dati delle complicazioni quando è bloccato, e il quadrante mostra slot vuoti finché non lo sblocchi. Per tenere i dati visibili, disattiva **Nascondi informazioni** nello stesso menu.
```

(wearos-overview-watchface)=

### Panoramica watchface

{bdg-info}`AAPS 4.0.2+`

Il **Panoramica watchface** è un quadrante semplice, facile da leggere. Assomiglia alla panoramica sul telefono, così non devi imparare due immagini diverse. Per metterlo sull'orologio, vedi [il quadrante che AAPS installa](#wearos-aaps-v4-watchface).

| Quadrante                                                        | Carboidrati per dopo                                                                                  | Display always-on                                                                                |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| ![Panoramica watchface](../images/wearos/overview_watchface.png) | ![Quadrante Panoramica con carboidrati per dopo](../images/wearos/overview_watchface_carbs_later.png) | ![Quadrante Panoramica sul display always-on](../images/wearos/overview_watchface_always_on.png) |

Cosa mostra:

- **Il cerchio della glicemia** della panoramica: il valore della glicemia, il delta, l'età della lettura e la tendenza. La freccia della modalità di esecuzione e il segno SMB sono sull'anello, come sul telefono. Il segno SMB è un piccolo triangolo. È pieno quando l'ultima esecuzione del loop ha permesso gli SMB. È solo un contorno quando l'esecuzione del loop non ha permesso gli SMB, per esempio con un target temporaneo alto. Non c'è nessun triangolo quando gli SMB sono disattivati. Per i motivi, vedi [il triangolo SMB](#aaps-screens-smb-triangle) della schermata principale sul telefono.
- **IOB** e **COB** sotto il cerchio. I carboidrati che hai inserito per un momento successivo compaiono al posto del nome **COB**, per esempio "32 g più tardi".
- **Insulina ora**: una riga per ciò che il loop fa con l'insulina ora. Mostra la basale temporanea in % e l'ultimo SMB. Mentre il loop non è in funzione (sospeso, disconnesso o disabilitato), mostra il tempo che resta. Per una modalità senza una fine mostra il nome della modalità.
- **Due barre laterali** sul bordo dello schermo. Per impostazione predefinita la barra sinistra mostra la batteria del telefono con **AAPS** e la barra destra mostra l'insulina rimasta nel serbatoio. Puoi cambiare che cosa mostra ogni barra, per esempio per vedere il tuo target, vedi [Barre laterali](#wearos-overview-watchface-side-bars).

Un tocco apre la schermata corrispondente dell'app dell'orologio:

| Tocco su                                | Apre                                     |
| --------------------------------------- | ---------------------------------------- |
| Il cerchio della glicemia               | _Grafico BG_                             |
| La freccia della modalità di esecuzione | _Selettore della modalità di esecuzione_ |
| IOB                                     | _Bolo_                                   |
| COB                                     | _Calcolatore_                            |
| La riga insulina ora                    | _Stato loop_                             |

Questi sono i tocchi con **Azione al tocco della complicazione** lasciata su **Default**, vedi [Impostazioni delle complicazioni](#WearOsSmartwatch-complication-settings). Mentre **Controllo dello smartwatch** è disattivato sul telefono, la freccia della modalità di esecuzione, IOB e COB aprono il menu principale.

(wearos-overview-watchface-side-bars)=

**Barre laterali.** Tieni premuto il quadrante, tocca **Personalizza** e scegli una sorgente di dati per **A sinistra del cerchio** e **A destra del cerchio**. Solo le due barre laterali possono essere cambiate. Le altre parti del quadrante sono fisse.

Una barra laterale ha un'icona sopra la barra e un valore sotto. Queste sorgenti di dati sono adatte a una barra laterale:

- **Batteria uploader/telefono** e **Serbatoio** di **AAPS**. Sono quelle predefinite.
- **Target** di **AAPS**: il tuo target, oppure il target temporaneo e il suo tempo rimasto.
- Sorgenti di dati dell'orologio e di altre app, per esempio la batteria dell'orologio, i passi o la frequenza cardiaca.

La barra si riempie quando la sorgente di dati invia un valore con un intervallo o un traguardo, per esempio i passi verso il tuo traguardo giornaliero. Una sorgente di dati che invia solo un testo mostra la sua icona e il suo valore, senza una barra. Un tocco su una barra laterale apre la schermata della sua sorgente di dati. Per le sorgenti di dati di **AAPS**, vedi [Complicazioni](#Watchfaces-complications).

**Il target in una barra laterale.** Scegli **Target** per vedere il tuo target sul quadrante.

| Nessun target temporaneo                                                                                          | È attivo un target temporaneo                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| ![Quadrante Panoramica con il target nella barra laterale destra](../images/wearos/overview_watchface_target.png) | ![Quadrante Panoramica con un target temporaneo nella barra laterale destra](../images/wearos/overview_watchface_temp_target.png) |

- **Nessun target temporaneo:** l'icona del target è sopra la barra e il tuo target è sotto. La barra è vuota.
- **È attivo un target temporaneo:** il tempo rimasto è sopra la barra, al posto dell'icona. Il target temporaneo è sotto la barra. La barra mostra quanto tempo resta: è piena all'inizio e vuota alla fine.
- **Un target temporaneo senza una fine**, per esempio da una [scena](#scenes) senza durata: la barra è piena e non c'è nessun tempo.

Nella seconda immagine il triangolo SMB è solo un contorno. Il target temporaneo è alto e **Abilita SMB con target temporanei "alti"** è disattivato, quindi il loop non eroga SMB.

Un tocco su questa barra laterale apre il [selettore del Target Temporaneo](#WearOsSmartwatch-temp-target-picker). Mentre **Controllo dello smartwatch** è disattivato sul telefono, apre il menu principale.

**Display always-on.** Il display always-on mostra l'ora e lo stesso cerchio della glicemia, attenuato, con la lettura in bianco. Due interruttori nell'editor del quadrante mostrano o nascondono le altre parti: **Always-on: IOB e COB** e **Always-on: insulina ora**. Entrambi sono attivi per impostazione predefinita. Le barre laterali non sono mostrate sul display always-on. L'età della lettura aumenta da sola, anche mentre l'orologio è a riposo.

**Dati vecchi.** Una lettura più vecchia di 12 minuti è barrata. Quando l'orologio non ha ricevuto dati dal telefono per 12 minuti, la freccia della modalità di esecuzione e il segno SMB spariscono. La riga insulina ora è allora vuota, e IOB e COB mostrano "--".

### Wear OS 3

Installa l'apk **AAPS Wear** con [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV), Easy Fire Tools (descritto sotto) oppure ADB.  
Nessuna limitazione nel funzionamento di **AAPS Wear**.

(BuildingAapsWearOs-WearOS5)=

### Wear OS 4 e Wear OS 5

Esempio: Galaxy Watch 4, 5, 6, 7 e Ultra o Pixel Watch che **non** sono ancora stati aggiornati a Wear OS 6. Controlla la versione in **Impostazioni** > **Informazioni sull'orologio** > **Software**.

Installa l'apk **AAPS Wear** con [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) (per Wear OS 5 segui [questo video](https://www.youtube.com/watch?v=yef_qGvcCnk)). Tutte le funzioni di **AAPS Wear** funzionano, ma i quadranti **AAPS** classici sono limitati come descritto nella tabella sopra: rallentati con Wear OS 4, spesso non funzionanti con Wear OS 5.

```{admonition} Wear OS 5
:class: warning
Con Wear OS 5 il quadrante AAPS va selezionato con Wear Installer 2 subito dopo aver installato l'app Wear: alla fine dell'installazione l'installer offre il quadrante **AAPS (Personalizzato)**. Se per sbaglio passi a un altro quadrante, ripeti l'installazione. Potrebbe non essere possibile cambiare le impostazioni del quadrante (Scuro, Divisore abbinato, ecc.).

Se il quadrante classico ora funziona per te, **disattiva gli aggiornamenti automatici dell'orologio**: il prossimo aggiornamento del firmware probabilmente lo romperà. Se aggiorni comunque a Wear OS 6, leggi la sezione sopra: **AAPS** installa allora un suo quadrante nel nuovo formato.
```

Se il quadrante è troppo poco affidabile, valuta invece [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) con una complicazione. Richiede il plugin [App companion esterne](#external-companion-apps) abilitato in **AAPS**.

### Wear OS 6 e successivi

Esempio: Galaxy Watch 4 e successivi con One UI 8 Watch, Pixel Watch dopo l'aggiornamento del 2025. La maggior parte degli orologi Galaxy e Pixel ha ricevuto questo aggiornamento.

Installa l'apk **AAPS Wear** con [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV). I quadranti classici non sono disponibili; **AAPS** installa in automatico il quadrante selezionato sul telefono, vedi [il quadrante che installa AAPS](#wearos-aaps-v4-watchface). Nessuna limitazione nel funzionamento di **AAPS Wear**.

## Come configurare uno smartwatch Samsung Galaxy Watch 4 con **AAPS**

Questa sezione parte dal presupposto che tu non abbia mai usato uno smartwatch. Ti dà un orientamento di base su un orologio molto diffuso, il **Galaxy Watch 4**, e poi una guida passo passo per configurare **AAPS** sull'orologio.

_Questa guida è stata scritta per un Galaxy Watch con Wear OS 3._ Con Wear OS 4 e successivi l'orologio chiede un **codice di accoppiamento** quando un telefono o un computer si connette via ADB. Wear Installer 2 e la procedura da terminale [qui sotto](#BuildingAapsWearOs-WearOS5-TShoot) lo supportano entrambi.

Qui trovi guide di base per la configurazione del [Galaxy Watch 5](https://www.youtube.com/watch?v=Y5upzOIxwTU) e del [Galaxy Watch 6](https://www.youtube.com/watch?v=D6bq20KzPW0)

## Per iniziare con lo smartwatch

Dopo la configurazione di base dell'orologio come nel video sopra, apri il Play Store sul telefono e scarica queste app: "Galaxy Wearable", “Samsung” e “Easy Fire tools” oppure "Wear Installer 2".

Ci sono molti video di terze parti su YouTube che ti aiutano a prendere confidenza con il tuo nuovo smartwatch, per esempio:

[https://www.youtube.com/watch?v=tSVkqWNmO2c](https://www.youtube.com/watch?v=tSVkqWNmO2c)

Anche l'app “Galaxy Wearable” ha una sezione con il manuale di istruzioni. Apri Galaxy Wearable sul telefono, cerca l'orologio e prova ad accoppiare l'orologio con il telefono. A seconda della versione, potrebbe chiederti di installare dal Play Store un'altra app, “galaxy watch 4 plugin” (il download richiede un po' di tempo). Installala sul telefono, poi prova di nuovo ad accoppiare orologio e telefono nell'app Wearable. Passa attraverso una serie di menu e seleziona le varie preferenze.

## Creare un account Samsung

Devi assicurarti che l'account email che usi per creare l'account Samsung abbia una data di nascita che indichi un utente di almeno 13 anni, altrimenti è davvero difficile approvare le autorizzazioni Samsung. Se hai dato a tuo figlio sotto i 13 anni un account Gmail e usi quell'indirizzo email, non puoi semplicemente trasformarlo in un account per adulti. Una soluzione è modificare la data di nascita attuale in modo che l'età risulti di 12 anni e 364 giorni. Il giorno dopo l'account sarà convertito in un account per adulti e potrai continuare con la configurazione dell'account Samsung.

(remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)=

## Trasferire l'app **AAPS** Wear sul telefono con **AAPS**

Puoi caricare Wear.apk da Android Studio al telefono in uno di questi modi:

a)  usando un cavo USB per copiare il file apk wear di **AAPS** sul telefono, e poi installarlo sull'orologio con il “side-load”. Trasferisci Wear.apk al telefono via USB nella cartella Download; oppure

b)  copia e incolla Wear.apk da Android Studio nel tuo Google Drive.


Per installare AAPS sull'orologio con il side-load puoi usare: 1) Wear Installer 2 2) Easy Fire tools 3) Android Debug Bridge (ADB) Qui consigliamo Wear Installer 2, perché le istruzioni e la procedura nel video sono molto chiare e ben spiegate. Se Wear Installer 2 non funziona per te, prova Easy Fire Tools o ADB, entrambi descritti sotto.

### Usare Wear Installer 2 per installare **AAPS** Wear dal telefono all'orologio con il side-load

 ![Icona dell'app Wear Installer 2](../images/wearos/wear_installer2_icon.png)

Wear Installer 2, sviluppato da [Malcolm Bryant](https://www.youtube.com/@Freepoc), si scarica da Google Play sul telefono e serve a installare l'app AAPS wear sull'orologio con il side-load. L'app include un utile [video](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) su come fare il side-load.

```{tip}
Per gli orologi con Wear OS 5 segui [questo video](https://www.youtube.com/watch?v=yef_qGvcCnk).
Vedi i consigli per risolvere i problemi [sotto](#BuildingAapsWearOs-WearOS5-TShoot).
```

Qui trovi tutti i dettagli necessari (conviene aprire il video su un altro dispositivo, così puoi guardarlo mentre configuri il telefono).

Come spiegato nel video, quando hai finito disattiva il debug ADB sull'orologio, per non scaricare la batteria dello smartwatch.

In alternativa, ma non per Wear OS 5, puoi:

### Usare Easy Fire tools per installare **AAPS** wear sull'orologio con il side-load

1)   Scarica _[Easy Fire Tools](https://play.google.com/store/apps/details?id=de.agondev.easyfiretools&hl=en)_ dal Play Store sul telefono

![immagine](../images/wearos/easyfire01.png)

2)  Diventa sviluppatore sull'orologio (dopo averlo configurato e collegato al telefono):

Vai in **Impostazioni** > **Sistema** > **Informazioni** > **Versioni** (i nomi dei menu cambiano da marca a marca — su alcuni orologi è **Informazioni sull'orologio** > **Informazioni sul software** > **Versione software**).

![immagine](../images/wearos/easyfire02.png)

Tocca rapidamente **Numero build** (o **Versione software**) più volte, finché un messaggio ti dice che ora sei uno sviluppatore.

![immagine](../images/wearos/easyfire03.png)

Torna in **Impostazioni** > **Sistema**: ora compare un nuovo menu **Opzioni sviluppatore**.

In **Opzioni sviluppatore** attiva **Debug ADB** e **Debug wireless**, e conferma le richieste. Il debug wireless mostra poi **indirizzo IP e porta** dell'orologio, qualcosa come: **192.168.1.214** : 5555. Ti serve solo l'indirizzo IP (qui **192.168.1.214**), non il numero di porta dopo i due punti. Nota che l'indirizzo IP può cambiare, per esempio ogni volta che cambi telefono per AAPS.

![immagine](../images/wearos/easyfire04.png)

PASSO 3)     Inserisci l'indirizzo IP, _ad es._ **192.168.1.214**, in Easy Fire tools sul telefono (apri il menu hamburger a sinistra, vai nelle impostazioni e inserisci l'indirizzo IP).

![immagine](../images/wearos/easyfire05.png)

Poi tocca l'icona della presa in alto a destra. Diventerà verde quando è connesso.

![immagine](../images/wearos/easyfire06.png)


PASSO 4) Segui le istruzioni [qui](https://wearablestouse.com/blog/2022/01/04/install-apps-apk-samsung-galaxy-watch-4/?utm_content=cmp-true) per installare con il side-load (cioè trasferire) aaps-wear.apk sullo smartwatch usando Easy Fire tools


![immagine](../images/wearos/easyfire07.png)


(BuildingAapsWearOs-WearOS5-TShoot)=

### Usare il terminale
Collega lo smartwatch e il computer alla stessa rete Wi-Fi.

- Per installare ADB scaricalo da: https://developer.android.com/tools/releases/platform-tools
- Apri un terminale.
- Su Windows, crea una nuova cartella chiamata `adb` nel disco `C:`. Apri il file `platform-tools-latest-windows.zip` che hai scaricato sopra. Copia tutti i file di `platform-tools` in `C:\adb` e apri questa cartella con un prompt dei comandi (clic destro e Apri nel Terminale). Scrivi il comando qui sotto per impostare il percorso della cartella dove si trova ADB: `setx PATH "%PATH%;C:\adb"`
- Su Mac, invece di installarlo a mano, puoi usare homebrew: `brew install android-platform-tools`

Sull'orologio:
- Vai in Impostazioni → Informazioni sull'orologio → **Informazioni sul software**
- Tocca 7 volte Versione software finché compare Modalità sviluppatore abilitata.
- Vai in Impostazioni → Opzioni sviluppatore. Abilita **Debug ADB**
- Vai in Impostazioni → Opzioni sviluppatore → Debug wireless → **Associa nuovo dispositivo**

Vedrai comparire un codice di accoppiamento Wi-Fi, un indirizzo IP e una porta:

![Schermo dell'orologio con il codice di accoppiamento Wi-Fi, l'indirizzo IP e la porta](../images/wearos/watch_wifi_pairing_code.png)

- Nel terminale: `adb pair ipaddress:port` Ad es. `adb pair 10.10.1.125:36299`
- Ti verrà chiesto il codice di accoppiamento. Inseriscilo.
- Vedrai una risposta:<br> `Successfully paired to 10.10.1.125:36299 [guid=adb-RXXXW20LMKJY-eh5zBj]`<br>
- Nel terminale scrivi: <br>`adb devices`.<br> Dovresti vedere qualcosa come:<br> `List of devices attached`<br> `10.10.1.125:36299  offline`<br> `adb-RFAW20LMKJY-eh5zBj._adb-tls-connect._tcp   device`<br>

- Ora vai nella cartella del computer dove si trova l'apk Wear e scrivi<br> `adb install wear-full.apk` <br>sostituendo wear-full.apk con il nome del tuo file apk.
- Vedrai:<br> `Performing Streamed Install`<br> `Success`


(wear-os-5-troubleshooting)=

### Consigli generali per risolvere i problemi con Wear OS 5

- Non usare la condivisione di connessione Wi-Fi (tethering). Non funzionerà.
- Non serve abilitare il debug ADB sul telefono (solo sull'orologio). Disattiva il debug ADB sul telefono.
- Assicurati di essere connesso alla tua rete locale, dove telefono e orologio possono vedersi (non usare la rete Wi-Fi ospiti).
- Assicurati che orologio e telefono siano sulla stessa rete e sullo stesso dispositivo Wi-Fi. In particolare, ripetitori Wi-Fi e access point possono creare problemi.
- Stai vicino al router principale, poi riavvia sia il telefono sia l'orologio.

**Accoppiamento:**

- Orologio: Debug wireless: annota l'indirizzo IP.
- Wear Installer: inserisci l'IP nell'app Wear Installer.
- Seleziona Associa nuovo, annota il codice di accoppiamento e il numero di porta mostrati.
- Wear Installer: inserisci il codice di accoppiamento + spazio + numero di porta.
- Wear Installer dovrebbe segnalare che l'accoppiamento è riuscito. Se non succede, esci da Wear Installer e riprova.

Dopo l'accoppiamento dovresti poter installare l'apk AAPS wear:

- Esci/chiudi Wear Installer, poi riavvialo.
- In Debug wireless annota IP e numero di porta, e controlla/inserisci IP e numero di porta in Wear Installer.
- Nota: il numero di porta è diverso da quello usato per l'accoppiamento!

## Configurare la connessione tra l'orologio e il telefono da **AAPS**

L'ultimo passo è configurare **AAPS** sul telefono perché comunichi con **Wear.apk** sull'orologio. Per farlo, abilita il plugin Smartwatch:

* Vai nell'app **AAPS** sul telefono

* Apri il **menu** (☰) in alto a sinistra e vai in **Configurazione** > **Comunicazione**

* Seleziona la casella **Smartwatch**

![Configurazione > Comunicazione con Smartwatch attivata](../images/v4/Configuration/configuration_communication_wear.png)

Per erogare un bolo o fare altre azioni dall'orologio, attiva anche **Controllo dello smartwatch** in [Impostazioni > Smartwatch](#preferences-wear).

Per passare a un altro quadrante di **AAPS**, tieni premuto il quadrante sulla schermata principale dell'orologio e tocca **Personalizza**. Poi scorri verso destra fino a vedere tutti i quadranti **AAPS**.

Se Wear.apk di **AAPS** è stato installato correttamente sull'orologio con il side-load, avrà questo aspetto:


![Il plugin Smartwatch con l'orologio Galaxy connesso, e l'app AAPS sull'orologio](../images/wearos/wear_apk_installed.png)


Per alcuni smartwatch, come i Samsung Galaxy, per usare **Wear.apk** e **AAPS** da remoto via Wi-Fi bisogna **attivare** 'Connessione remota' nelle Funzioni avanzate di Samsung Galaxy.

![Galaxy Wearable, Funzioni avanzate, Connessione remota attivata](../images/wearos/galaxy_wearable_remote_connection.png)

(wear-os-watch-phone-communication)=

### Risolvere i problemi di comunicazione tra l'orologio con **AAPS** e il telefono con **AAPS**

1.  Se EasyFire tools non si connette o ricevi ‘authorisation failed’ > controlla di aver inserito correttamente l'indirizzo IP.
2.  Controlla che lo smartwatch sia connesso a internet (e non solo al telefono via Bluetooth).
3.  Controlla che il telefono con **AAPS** e lo smartwatch siano accoppiati o collegati nell'app Samsung.
4.  Può aiutare anche un riavvio completo di telefono e smartwatch (cioè spegnerli e riaccenderli)
5.  Se sei riuscito a scaricare Wear.apk sul telefono ma non ricevi nessun dato BG, _controlla_ di aver installato sull'orologio con il side-load l'apk **AAPS** Wear giusto: l'app dell'orologio di una build da browser è il file `aaps-wear-….apk`, vedi [Creare AAPS per Wear OS](../WearOS/BuildingAapsWearOS.md). Se il file che hai installato è uno di questi: a) un apk Wear di **AAPSClient** (mentre il telefono usa **AAPS**); b) un file `.aab`; oppure c) un file con la parola ‘debug’ nel nome, durante la build non hai scelto l'apk Wear OS corretto.
6.  Controlla che il router non isoli i dispositivi l'uno dall'altro.

Altri consigli per risolvere i problemi si trovano [qui](https://freepoc.org/wear-installer-help-page/#:~:text=If%20you%20are%20having%20problems,your%20phone%20and%20your%20watch.)

(WearOS_changing-to-AAPS-watchface)=

## Passare a un quadrante AAPS sul tuo orologio Wear OS

Nella build standard dell'APK AAPS per Wear OS sono disponibili diversi quadranti. Dopo aver installato l'APK AAPS Wear sull'orologio, saranno disponibili. Ecco i passi per sceglierne uno:

1. Sul tuo orologio (con Wear OS), tieni premuto il quadrante attuale per aprire la schermata di selezione dei quadranti, scorri fino in fondo a destra finché vedi il pulsante "Aggiungi quadrante" e selezionalo

![Selettore dei quadranti con il pulsante Aggiungi quadrante](../images/wearos/watchface_add.png)

2. Scorri l'elenco finché trovi "AAPS (Personalizzato)" (a seconda dell'orologio, i quadranti delle app installate sono sotto una sezione "Scaricati" o raggruppati per app) e tocca il centro dell'immagine per aggiungerlo all'elenco dei quadranti attuali. Non preoccuparti dell'aspetto attuale del quadrante "AAPS (Personalizzato)": sceglieremo la tua skin preferita al passo successivo.

![Elenco dei quadranti AAPS, con AAPS (Personalizzato)](../images/wearos/watchface_list_aaps.png)

3. Ora apri AAPS sul telefono e apri il plugin Smartwatch: **Configurazione** > **Comunicazione** > **Smartwatch** > **Apri plugin** (seleziona prima **Smartwatch** se non è abilitato).

![Il plugin Smartwatch con la scheda Watchface personalizzata](../images/wearos/wear_plugin_custom_watchface.png)

4. Tocca il pulsante "Carica watchface" e seleziona il quadrante che ti piace

![Elenco Seleziona watchface personalizzata](../images/wearos/select_custom_watchface.png)

5. Controlla l'orologio: il quadrante "AAPS (Personalizzato)" dovrebbe mostrare la skin che hai scelto. Dagli qualche secondo per aggiornarsi. La schermata **Smartwatch** sul telefono ora mostra il nome della watchface caricata e un'anteprima. **Informazioni watchface** elenca i suoi dettagli e i campi che contiene, e **Più quadranti** apre il [sito di scambio per quadranti personalizzati](../ExchangeSiteCustomWatchfaces/index.md) dove puoi scaricare altri quadranti personalizzati. Ora puoi personalizzare le complicazioni ecc. tenendo premuto il quadrante e toccando il pulsante "Personalizza" sull'immagine del quadrante.

```{admonition} Complications on a custom watchface
:class: note
Le watchface personalizzate create con la versione 3.0 o successiva del formato possono contenere fino a cinque slot di complicazione, con posizione e dimensione definite dalla watchface (**Layout di complicazioni**). Sull'orologio tieni premuto il quadrante, tocca **Personalizza** e tocca da **Complicazione 1** a **Complicazione 5** per scegliere la sorgente di dati mostrata in ogni slot. Le stesse righe sono elencate nell'app AAPS dell'orologio sotto **Impostazioni** > **AAPS(Personalizzato)**; toccandone una si apre lo stesso selettore. **Priorità tipo di complicazione** decide se uno slot preferisce un valore o indicatore, un testo o un'icona, quando la sorgente di dati ne offre diversi. Una priorità modificata vale solo la prossima volta che scegli una sorgente di dati per quello slot.

Questi slot funzionano solo su orologi con **Wear OS 5 o precedente**, dove il quadrante personalizzato gira come un vero quadrante. Con **Wear OS 6 e successivi** il quadrante personalizzato viene mostrato come un'immagine senza i suoi slot di complicazione, e i passi 1 e 2 sopra non servono: assicurati che sia selezionata **Watchface personalizzata** sotto **Watchface installata sull'orologio** nel plugin **Smartwatch** del telefono (vedi [il quadrante che installa AAPS](#wearos-aaps-v4-watchface)).
```

## Quadrante AAPSv2 - Legenda

![Legenda del quadrante AAPSv2](../images/wearos/Watchface_Legend.png)

A - tempo dall'ultima esecuzione del loop

B - valore del CGM

C - minuti dall'ultimo valore del CGM

D - variazione rispetto all'ultimo valore del CGM (in mmol o mg/dL)

E - variazione media del valore del CGM negli ultimi 15 minuti

F - batteria del telefono

G - velocità basale (in U/h con la basale standard e in % durante una TBR)

H - BGI (blood glucose impact, effetto sulla glicemia) -> quanto la glicemia “dovrebbe” salire o scendere solo in base all'attività dell'insulina.

I - carboidrati (CHO attivi | eCarbs futuri)

J - insulina attiva (da bolo | da basale)
