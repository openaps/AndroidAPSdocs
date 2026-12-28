(Extended-Carbs-extended-carbs-ecarbs)=
# Carboidrati estesi (eCarbs)

## Cosa sono gli eCarbs e quando sono utili?

Nella terapia con un normale micro, i boli estesi sono un buon modo per gestire i pasti grassi o comunque ad assorbimento lento, che alzano la glicemia più a lungo di quanto duri l'effetto dell'insulina. Con un loop, però, i boli estesi hanno meno senso (e creano difficoltà tecniche): sono in pratica una basale temporanea alta e fissa, e questo va contro il modo di lavorare del loop, che regola la basale in modo dinamico. Per i dettagli vedi [bolo esteso](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment) qui sotto.

Ma il bisogno di gestire questi pasti resta. Per questo AAPS supporta i cosiddetti carboidrati estesi, o eCarbs.

Gli eCarbs sono carboidrati distribuiti su più ore. Per i pasti normali, con più carboidrati che grassi/proteine, di solito basta inserire subito tutti i carboidrati (e, se serve, ridurre il bolo iniziale) per evitare di erogare insulina troppo presto.  Per i pasti ad assorbimento più lento, in cui inserire subito tutti i carboidrati porta a troppa IOB a causa degli SMB, si possono usare gli eCarbs: simulano meglio come vengono assorbiti i carboidrati (e gli equivalenti in carboidrati che inserisci per gli altri macronutrienti) e come influenzano la glicemia. Con questa informazione il loop può erogare gli SMB in modo più graduale per questi carboidrati: è come un bolo esteso dinamico (dovrebbe funzionare anche senza SMB, ma probabilmente è meno efficace).

**Nota:** gli eCarbs non sono limitati ai pasti ricchi di grassi o proteine: si possono usare in ogni situazione in cui qualcosa fa salire la glicemia, per esempio altri farmaci come i corticosteroidi.

## Come funzionano gli eCarbs

Per inserire gli eCarbs, apri la finestra **Carboidrati** (**Trattamenti** → **Carboidrati**), inserisci i carboidrati totali, imposta una **Durata** e, se vuoi, sposta l'inizio con **Tempo Carbo** (*i numeri qui sotto sono solo esempi: dovrai provare i tuoi valori per ottenere una risposta glicemica soddisfacente nei tuoi casi*):

![Inserisci carboidrati](../images/eCarbs_Dialog.png)

Gli eCarbs nella schermata principale: il numero tra parentesi nel campo **COB** mostra i carboidrati ancora da arrivare, e il grafico dei **COB** mostra ogni futuro inserimento di eCarbs come un indicatore arancione. Se non vedi un grafico dei **COB**, aggiungilo con **Aggiungi grafico** sotto i grafici (vedi [Le schermate di AAPS](../DailyLifeWithAaps/AapsScreens.md)).

![Gli eCarbs nel campo COB e nel grafico dei COB](../images/eCarbs_Graph.png)

(AapsScreens-carbs-type)=
## Tipo di carboidrati nel Calcolatore: pane, dolce o pizza

Nel [Calcolatore](#aaps-screens-bolus-wizard), tre pulsanti sotto il campo **Carboidrati** ti permettono di scegliere quanto velocemente viene assorbito il tuo pasto. Scegline uno prima di confermare. In base al tipo, **AAPS** considera come carboidrati normali una parte di quelli che hai scritto, e più tardi aggiunge [carboidrati estesi ("eCarbs")](#Extended-Carbs-extended-carbs-ecarbs) per i pasti lenti e ricchi. Premi l'icona **(i)** accanto ai pulsanti per vedere gli alimenti tipici del tipo selezionato e cosa fa ai tuoi carboidrati.

| Tipo                   | Cibi tipici (esempi dall'app)                                                                                                   | Carboidrati subito, usati per il bolo | eCarbs aggiunti                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------- |
| **Pane** (predefinito) | Pane, prodotti da forno salati, yogurt, frutta, patate, riso, fiocchi d'avena, verdure                                          | 100 %                                 | Nessuno                                                 |
| **Dolce**              | Gnocchi, pasta, piatti asiatici ricchi di carboidrati e grassi, dolci e prodotti da forno lievitati, cereali, miele, marmellata | 90 %                                  | 20 %, a partire da 60 minuti dopo, distribuiti su 2 ore |
| **Pizza**              | Lasagne, pizza, hamburger, patatine fritte, patate al forno, chips                                                              | 80 %                                  | 35 %, a partire da 60 minuti dopo, distribuiti su 3 ore |

**Esempio**: scrivi 100 g e scegli **Pizza**. Il bolo viene calcolato su 80 g, registrati subito. 35 g di eCarbs iniziano 1 ora dopo e sono distribuiti su 3 ore.

Da sapere:
* Non è una semplice divisione: con **Dolce** e **Pizza** i carboidrati registrati sommano **più di quelli che hai scritto** (110 % e 115 %). Il di più è solo negli eCarbs.
* Il bolo copre solo i carboidrati assunti subito. **AAPS** non fa il bolo subito per gli eCarbs: il loop li prende in considerazione quando iniziano, come qualsiasi altro [eCarbs](#Extended-Carbs-extended-carbs-ecarbs).
* Se imposti un **Tempo carboidrati**, gli eCarbs iniziano 60 minuti dopo quell'ora.
* La finestra di conferma mostra gli eCarbs su una riga a parte, _per es._ "eCarbs 35g / 3h (+60min)".
* I grammi vengono arrotondati per difetto a numeri interi.
* Le percentuali, i ritardi e le durate sono fissi: non si possono cambiare nelle impostazioni.
* La scelta non viene ricordata: il calcolatore si apre ogni volta su **Pane**.

______________________________________________________________________

Un modo per gestire grassi e proteine con questa funzione è descritto qui: [https://adriansloop.blogspot.com/2018/04/page-margin-0.html](https://adriansloop.blogspot.com/2018/04/page-margin-0.html)

______________________________________________________________________

## Configurazione consigliata, esempio e note importanti

La configurazione consigliata è usare il plugin APS OpenAPS SMB, con gli SMB attivi e con l'opzione *Abilita SMB con COB* attiva.

Per esempio, per una pizza puoi fare un bolo (parziale) subito con il *Calcolatore* e poi usare la finestra *Carboidrati* per inserire i carboidrati restanti con una durata di 4-6 ore, a partire da 1 o 2 ore dopo.

Per iniziare più in fretta, il *Calcolatore* può aggiungere gli eCarbs per te: scegli il [tipo di carboidrati](#AapsScreens-carbs-type) **Dolce** o **Pizza** sotto il campo **Carboidrati** (vedi sopra). Quantità e tempi sono fissi: se vuoi altri valori, usa invece la finestra *Carboidrati*.

**Note importanti:** naturalmente dovrai provare per vedere quali valori concreti funzionano per te. Puoi anche regolare con cautela l'impostazione *max minutes of basal to limit SMB to* per rendere l'algoritmo più o meno aggressivo. Con pasti poveri di carboidrati e ricchi di grassi/proteine può bastare usare solo gli eCarbs, senza boli manuali (vedi l'articolo del blog sopra). Quando vengono creati gli eCarbs, viene creata anche una nota nel Careportal che documenta tutti i dati inseriti, così è più facile fare prove e migliorarli.

(extended-bolus-and-why-they-wont-work-in-closed-loop-environment)=
## Boli estesi: perché non funzionano in un loop chiuso

Come detto sopra, i boli estesi o multionda non funzionano davvero con il loop chiuso. [Vedi sotto](#why-extended-boluses-won-t-work-in-a-closed-loop-environment) per i dettagli

(Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)=
### Bolo esteso e passaggio al loop aperto: solo per i micro Dana e Insight

Alcune persone hanno chiesto comunque un'opzione per usare il bolo esteso in AAPS, per trattare alimenti particolari come sono abituate a fare.

Per questo **AAPS** offre un bolo esteso agli utenti dei micro Dana e Insight: apri **Gestisci** e seleziona **Bolo esteso**.

**AAPS** ti avvisa subito che il loop chiuso verrà fermato mentre il bolo esteso è in corso. Premi **OK** per continuare:

![Avviso: il bolo esteso ferma la modalità loop chiuso](../images/extended_bolus_stops_loop.png)

Inserisci la quantità di **Insulina** e la **Durata**, poi premi il pulsante di conferma in basso e **OK**:

![Finestra del bolo esteso con 2 U in 60 minuti](../images/extended_bolus_dialog.png)

Con il micro Insight, il bolo esteso *non è disponibile* se si usa l'[emulazione TBR](#Accu-Chek-Insight-Pump-settings-in-aaps).

Mentre il bolo esteso è in corso, il loop funziona in modalità **Loop aperto** (la schermata principale mostra **Loop aperto** nella pillola del profilo, e la freccia intorno al cerchio della glicemia diventa blu), e il loop chiuso viene riattivato automaticamente quando il bolo esteso termina:

![Icona Loop aperto nella schermata principale durante un bolo esteso](../images/extended_bolus_main_screen.png)

Il menu **Gestisci** mostra un pulsante **Annulla** con la velocità e il tempo trascorso / totale (per esempio **Annulla 2.00 U/h 1/60'**). Premilo per fermare prima il bolo esteso:

![Pulsante Annulla di un bolo esteso in corso nel menu Gestisci](../images/extended_bolus_running_manage.png)

(why-extended-boluses-won-t-work-in-a-closed-loop-environment)=
### Perché i boli estesi non funzionano con il loop chiuso

1. Il loop stabilisce che ora vanno erogate 1,55 U/h. Per l'algoritmo non importa se vengono erogate come bolo esteso o come TBR. In effetti, alcuni micro usano il bolo esteso. Cosa dovrebbe succedere allora? La maggior parte dei driver dei micro ferma il bolo esteso -> non serviva nemmeno avviarlo.

2. Se avessi inserito il bolo esteso, cosa dovrebbe succedere nel modello?

   1. Dovrebbe essere considerato neutro insieme alla basale, e il loop dovrebbe lavorarci sopra? Allora il loop dovrebbe poter ridurre anche il bolo se, per esempio, vai troppo in basso e tutta l'insulina "neutra" viene tolta?
   2. Il bolo esteso dovrebbe invece essere semplicemente sommato? Quindi il loop dovrebbe poter continuare come se niente fosse? Anche durante l'ipo più grave? Non credo sia una buona soluzione: si prevede un'ipo ma non la si può evitare?

3. L'IOB che il bolo esteso accumula si manifesta dopo 5 minuti, all'esecuzione successiva. Di conseguenza il loop darebbe meno basale. Quindi non cambia molto... tranne che si perde la possibilità di evitare l'ipo.
