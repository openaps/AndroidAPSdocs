# EOPatch2

La patch richiede insulina ad azione rapida U-100, come NovoRapid o Humalog. Usa l'insulina ad azione rapida che ti ha prescritto il tuo medico.

La dose più piccola che la patch può erogare è 0,05 U. Imposta ogni velocità basale nel tuo **Profilo** ad almeno 0,05 U/h, a passi di 0,05 U/h. Altrimenti **AAPS** arrotonda ogni velocità a 0,05 U/h più vicina (mai a 0) e usa le velocità che la patch eroga davvero, quindi l'insulina totale giornaliera differisce leggermente dal tuo **Profilo**. Allo stesso modo, i boli devono essere di almeno 0,05 U.

```{contents} Table of contents
:depth: 1
:local: true
```

## Funzioni del micro con AAPS

* Comunica con **AAPS** tramite il Bluetooth nativo del telefono, senza bisogno di un dispositivo di comunicazione aggiuntivo.
* I cambi di ora legale e di fuso orario vanno gestiti a mano.

## Configurazione del micro

1. Apri il **menu** (☰) in alto a sinistra nella schermata principale di **AAPS** e seleziona **Configurazione**.
1. Nella sezione **Micro**, seleziona **EOPatch2**.
1. Premi il tasto Indietro per tornare alla schermata principale.

![Il menu con la voce Configurazione](../images/v4/Configuration/configuration_menu.png) ![Configurazione > Micro con il plugin EOPatch2](../images/v4/Configuration/configuration_pump_list_3.png)

Dopo averlo selezionato, la scheda **EOPatch2** mostra due pulsanti, **Impostazioni** e **Apri plugin**:

![Il plugin EOPatch2 selezionato in Configurazione > Micro](../images/v4/Pumps/eopatch2_enabled.png)

## Impostazioni

Puoi aprire le impostazioni di EOPatch2 in due modi:

* premi **Impostazioni** sulla scheda **EOPatch2** in **Configurazione**, oppure
* apri la schermata del micro (**Gestisci** → **Micro**) e premi l'icona a forma di ingranaggio in alto a destra.

Ci sono tre impostazioni:

![Impostazioni di EOPatch2](../images/v4/Pumps/eopatch_settings.png)

### Avvisi livello serbatoio basso

Compare un avviso quando l'insulina rimasta nella patch scende a questa quantità o meno. Puoi impostarla da 10 a 50 U, a passi di 5 U. Il valore predefinito è 10 U.

### Promemoria scadenza patch

Ti ricorda quanto tempo manca alla scadenza della patch in uso. Puoi impostarlo da 1 a 24 ore, a passi di 1 ora. Il valore predefinito è 4 ore.

### Promemoria buzzer della patch

Quando è attivo, la patch emette un segnale acustico all'inizio e alla fine di un bolo, di un bolo esteso o di una basale temporanea. Non ha effetto sulla tua normale basale. Il valore predefinito è disattivato.

## Attivare una nuova patch

### Apri la procedura guidata di attivazione

Apri la schermata del micro con **Gestisci** → **Micro** (oppure premi **Apri plugin** sulla scheda **EOPatch2** in **Configurazione**). Quando nessuna patch è attiva, la schermata mostra **Non attivato** e un pulsante **Attiva patch** in basso.

Premi **Attiva patch** per avviare la procedura guidata.

![La schermata del micro EOPatch2 con il pulsante Attiva patch](../images/v4/Pumps/eopatch_pump_screen.png)

La procedura guidata ti accompagna in ogni passo. La riga di puntini in alto mostra a che punto sei.

```{note}
Se non hai mai attivato un **Profilo** in **AAPS**, la procedura guidata mostra prima una pagina **Profilo richiesto**. Seleziona il profilo da usare e premi **Attiva profilo**.
```

### Riempimento insulina

Inserisci l'ago della siringa nella porta di riempimento dell'insulina sulla patch. Spingi lentamente lo stantuffo per riempire la patch. Quando nella patch ci sono più di 80 U, emette un segnale acustico e si avvia (boot).

Quando senti il segnale, premi **Avvia accoppiamento**.

![Il passo Riempimento insulina con il pulsante Avvia accoppiamento](../images/v4/Pumps/eopatch_activate_filling.png)

```{warning}
- Non girare la leva di azione dell'ago finché la procedura guidata non te lo dice. Girarla troppo presto può causare gravi problemi durante il riempimento o il controllo di sicurezza.
- La patch contiene da 80 a 200 U. Se inserisci meno di 80 U, la patch non funziona.
- Togli l'insulina dal frigorifero 15-30 minuti prima del riempimento, così raggiunge la temperatura ambiente. L'insulina deve essere ad almeno 10°C.
```

### Accoppiamento patch

Ora **AAPS** cerca di accoppiarsi automaticamente con la patch. Durante l'accoppiamento compaiono due richieste di accoppiamento Bluetooth di Android. Premi **OK** sulla prima. Premi di nuovo **OK** sulla seconda, che mostra un codice di accesso.

```{warning}
- Tieni la patch e il telefono a meno di 30 cm l'uno dall'altra durante l'accoppiamento.
- Dopo l'avvio, la patch emette un segnale acustico ogni 3 minuti finché l'accoppiamento non è completato.
- Devi finire di attivare la patch entro 60 minuti dall'avvio. Se non ci riesci, scarta la patch.
```

![Passo Accoppiamento patch](../images/EOPatch/eopatch_pairing.png) ![Prima richiesta di accoppiamento Bluetooth](../images/EOPatch/eopatch_bluetooth_pairing_request.png) ![Seconda richiesta di accoppiamento Bluetooth con il codice di accesso](../images/EOPatch/eopatch_bluetooth_passkey.png)

```{admonition} Older screenshot
:class: note
I due screenshot dell'accoppiamento Bluetooth provengono da una versione precedente di **AAPS**: la schermata di **AAPS** dietro la richiesta di accoppiamento di Android è diversa in **AAPS** 4.
```

### Seleziona l'insulina

Seleziona l'insulina con cui hai riempito la patch e premi **Avanti**. Dopo l'attivazione **AAPS** applica un cambio profilo con questa insulina.

### Preparazione per il fissaggio della patch

Togli il nastro adesivo dalla patch, poi premi **Avanti**.

Se esce un ago, o se la patch è bagnata, sporca o il suo nastro adesivo è piegato, premi invece **Scarta** e usa una nuova patch.

![Passo Preparazione per il fissaggio della patch](../images/EOPatch/eopatch_prepare_attaching.png)

### Posizione del sito

Questo passo compare solo se **Gestisci la rotazione del sito del micro** è attivo nelle impostazioni della rotazione del sito. Tocca sul disegno del corpo il punto in cui applicherai la patch e premi **Avanti**, oppure premi **Salta**.

### Fissaggio della patch

L'insulina deve andare in una zona con tessuto adiposo sotto la pelle, ma con pochi nervi o vasi sanguigni. L'addome, il braccio o la coscia sono buone scelte. Pulisci e asciuga il sito, poi applica la patch sulla pelle.

Controlla il sito di infusione, poi premi **Avvia controllo di sicurezza**.

```{warning}
- Premi in modo uniforme i bordi del nastro della patch, così tutta la patch aderisce bene alla pelle.
- Se la patch non aderisce completamente, può entrare aria tra la patch e la pelle. Questo indebolisce l'adesivo e la resistenza all'acqua della patch.
```

![Passo Fissaggio della patch](../images/EOPatch/eopatch_attaching.png)

### Controllo di sicurezza

Il controllo di sicurezza dura circa 30 secondi. Quando è finito, la patch emette un segnale acustico. Se non riesce, premi **Riprova**.

```{warning}
Per un uso sicuro, non girare la leva di azione dell'ago finché il controllo di sicurezza non è completato.
```

![Passo Fissaggio della patch con il pulsante Avvia controllo di sicurezza](../images/EOPatch/eopatch_start_safety_check.png) ![Controllo di sicurezza in corso](../images/EOPatch/eopatch_safety_check_in_progress.png)

```{admonition} Older screenshot
:class: note
Gli screenshot da **Preparazione per il fissaggio della patch** a **Controllo di sicurezza** provengono da una versione precedente di **AAPS** e in **AAPS** 4 possono essere diversi.
```

### Inserimento dell'ago

Tieni ferma la patch. Gira la leva di azione dell'ago verso l'alto di più di 100° per inserire l'ago. La patch emette un segnale acustico quando l'ago è inserito correttamente. Poi continua a girare la leva fino in fondo per rimuoverla. Premi **Avanti**.

```{caution}
Se passi al passo successivo senza aver sentito il segnale acustico, compare un **Errore inserimento ago**. Controlla di aver sentito il segnale e premi **Riprova**. Se l'errore rimane, premi **Scarta** per disattivare la patch.
```

### Attivazione della patch completata

L'ultima pagina conferma che la patch è attiva e che ti avviserà quando si avvicina alla scadenza. Premi **Termina** per tornare alla schermata del micro.

## Scartare la patch

Sostituisci la patch quando l'insulina sta per finire, quando scade o se è difettosa. Consigliamo di usare ogni patch per non più di 84 ore dopo l'avvio.

1. Apri la schermata del micro (**Gestisci** → **Micro**). Mentre una patch è attiva, premi **Scarta patch**.
1. La pagina **Scarta patch** mostra il tempo e l'insulina rimasti nella patch. Premi **Scarta patch**.
1. Una finestra ti chiede di confermare. Premi di nuovo **Scarta patch**.
1. Quando la patch è stata disattivata, la procedura guidata mostra **Lo scarto della patch è completato.** Togli la patch dal corpo e premi **Conferma**.

Poi la procedura guidata prosegue direttamente con l'attivazione di una nuova patch (vedi sopra). Premi la freccia indietro se vuoi fermarti qui.

Finché nessuna patch è attiva, **AAPS** mostra il micro come sospeso e registra una basale temporanea di 0 U/h, così nessuna insulina basale viene contata nell'IOB fino all'attivazione della patch successiva.

![La schermata del micro EOPatch2 con il pulsante DISCARD/CHANGE PATCH](../images/EOPatch/eopatch_pump_screen_discard.png) ![Pagina Scarta patch](../images/EOPatch/eopatch_discard_patch.png) ![Finestra di conferma di Scarta patch](../images/EOPatch/eopatch_discard_confirm.png) ![Lo scarto della patch è completato](../images/EOPatch/eopatch_discard_completed.png)

```{admonition} Older screenshot
:class: note
Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 la schermata del micro si apre da **Gestisci** → **Micro**, e il pulsante si chiama **Scarta patch**.
```

```{admonition} If the patch does not respond
:class: warning
Se **AAPS** non riesce a raggiungere la patch, può mostrare una pagina sullo spegnimento manuale dell'allarme della patch: togli la patch dal corpo, stacca il nastro adesivo e con una clip premi con decisione nel foro accanto alla porta di riempimento dell'insulina.

La pagina **Scarta patch** ha anche un pulsante **Forza Reset**. Cancella la patch solo da **AAPS**, senza inviare alcun comando alla patch. La patch continua a erogare insulina finché la batteria non si esaurisce o finché non la spegni a mano. Usalo solo se uno scarto normale non riesce, e togli la patch dal corpo.
```

## Sospendere e riprendere l'erogazione di insulina

Sospendere l'erogazione di insulina annulla anche qualsiasi bolo esteso e basale temporanea. Quando riprendi, questi **non** vengono riavviati. Mentre l'erogazione di insulina è sospesa, la patch emette un segnale acustico ogni 15 minuti.

### Sospendere l'erogazione di insulina

1. Apri la schermata del micro (**Gestisci** → **Micro**) e premi **Sospendi micro**.
1. Una finestra spiega cosa verrà sospeso. Premi **Conferma**.
1. Nella finestra **Tempo sospensione basale**, scegli per quanto tempo sospendere: 30 min, 1 ora, 1 ora 30 min o 2 ore. Premi **Conferma**.

L'erogazione di insulina è sospesa per il tempo che hai scelto.

![La schermata del micro EOPatch2 con il pulsante SUSPEND](../images/EOPatch/eopatch_pump_screen_suspend.png) ![Finestra di conferma della sospensione](../images/EOPatch/eopatch_suspend_confirm.png) ![Finestra Tempo sospensione basale](../images/EOPatch/eopatch_suspend_duration.png)

```{admonition} Older screenshot
:class: note
Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 la schermata del micro si apre da **Gestisci** → **Micro**, e il pulsante si chiama **Sospendi micro**.
```

### Riprendere l'erogazione di insulina

1. Apri la schermata del micro (**Gestisci** → **Micro**) e premi **Riprendi micro**.
1. Nella finestra **Riprendi erogazione insulina**, premi **Conferma**.

![La schermata del micro EOPatch2 con il pulsante RESUME](../images/EOPatch/eopatch_pump_screen_resume.png) ![Finestra Riprendi erogazione insulina](../images/EOPatch/eopatch_resume_confirm.png)

```{admonition} Older screenshot
:class: note
Gli screenshot qui sopra sono di una versione precedente di **AAPS**. In **AAPS** 4 la schermata del micro si apre da **Gestisci** → **Micro**, e il pulsante si chiama **Riprendi micro**.
```

```{warning}
Quando il tempo di sospensione finisce, **AAPS** mostra un avviso **Fine sospensione insulina**. L'erogazione di insulina **non** riparte finché non la confermi. Se non lo fai, potresti avere un'iperglicemia.
```

(eopatch2-alarms-and-warnings)=

## Allarmi e avvisi

### Allarmi

Gli allarmi servono per situazioni urgenti, di massima priorità, e richiedono la tua azione immediata. **AAPS** emette un allarme che continua finché non lo confermi, e mostra il messaggio come notifica nella schermata **Panoramica**. Un allarme significa che c'è un problema con la patch in uso. In molti casi la patch va scartata e sostituita con una nuova.

Quando premi **Conferma** sulla notifica, **AAPS** gestisce l'allarme. Per la maggior parte degli allarmi, questo disattiva la patch. Per un allarme **Temperatura inadeguata**, il pulsante è **Riprova**.

![Allarme EOPatch2](../images/EOPatch/eopatch_alarm.png) ![Allarme EOPatch2 dopo la disattivazione della patch](../images/EOPatch/eopatch_alarm_patch_deactivated.png)

```{admonition} Older screenshot
:class: note
Gli screenshot degli allarmi provengono da una versione precedente di **AAPS** e in **AAPS** 4 possono essere diversi.
```

Qui sotto sono spiegati i diversi allarmi.

| Allarme                              | Spiegazione                                                                                                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Serbatoio vuoto                      | La patch ha finito l'insulina.                                                                                                                                           |
| Patch scaduta                        | Il tempo di utilizzo della patch è finito e non può più erogare insulina.                                                                                                |
| Occlusione                           | Il percorso dell'insulina della patch sembra bloccato.                                                                                                                   |
| Autotest all'accensione non riuscito | La patch ha rilevato un errore imprevisto durante l'autotest dopo l'avvio.                                                                                               |
| Temperatura inadeguata               | La patch è fuori dalla sua normale temperatura di funzionamento mentre la attivi o la usi. Sposta la patch in un posto con una temperatura adatta (da 4,4 a 37°C).       |
| Errore inserimento ago               | L'ago non è stato inserito correttamente durante l'attivazione. Controlla che il bordo di inserimento dell'ago della patch e la leva di azione dell'ago siano allineati. |
| Errore batteria patch                | La batteria interna della patch sta per esaurirsi e la patch si spegnerà.                                                                                                |
| Errore attivazione patch             | La patch non è stata attivata completamente entro 60 minuti dall'avvio.                                                                                                  |
| Errore patch                         | La patch ha rilevato un errore imprevisto durante l'attivazione o l'uso.                                                                                                 |

### Avvisi

Gli avvisi servono per situazioni di priorità media o bassa. Un avviso compare come notifica nella schermata **Panoramica**.

![Avviso EOPatch2 mostrato nella schermata Panoramica](../images/EOPatch/eopatch_warning_overview.png)

```{admonition} Older screenshot
:class: note
Questo screenshot proviene da una versione precedente di **AAPS**: in **AAPS** 4 l'avviso compare nella schermata principale, che è diversa.
```

Qui sotto sono spiegati i diversi avvisi.

| Avviso                               | Spiegazione                                                                                                                                        |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fine sospensione insulina            | Il tempo di sospensione che hai scelto è finito. Premi **Riprendi micro** sulla notifica per riavviare l'erogazione di insulina.                   |
| Serbatoio basso                      | L'insulina rimasta nel patch è sotto la quantità impostata in **Avvisi livello serbatoio basso**.                                                  |
| Durata operativa della patch scaduta | Il periodo di utilizzo della patch è finito.                                                                                                       |
| La patch scadrà presto               | La patch deve essere scartata entro 1 ora.                                                                                                         |
| Attivazione patch incompleta         | L'attivazione della patch è stata interrotta per più di 3 minuti dopo l'accoppiamento. Apri la schermata del micro e finisci di attivare la patch. |
| Batteria patch scarica               | La batteria della patch è scarica.                                                                                                                 |

## Dove trovare aiuto

Il driver EOPatch2 è sviluppato dalla community su base **volontaria**. Prima di chiedere aiuto, per favore:

1. **Leggi** la sezione corrispondente di questa documentazione per capire come dovrebbe funzionare la funzione.
2. **Chiedi** sul canale *#AAPS* di [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md).
3. **Segnala un bug** cercando tra i [problemi già aperti](https://github.com/nightscout/AndroidAPS/issues); se il tuo non c'è, apri una [nuova segnalazione](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).

Quando chiedi aiuto, indica marca e modello del telefono, versione di Android, versione di **AAPS**, e una descrizione semplice del problema (cosa è cambiato, quando ha funzionato l'ultima volta).
