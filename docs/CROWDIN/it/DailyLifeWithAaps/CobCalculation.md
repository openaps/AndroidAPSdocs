# Calcolo COB

## Come calcola AAPS il valore COB?

Quando inserisci dei carboidrati, con un pasto o con una correzione, **AAPS** li aggiunge ai CHO attivi (**COB**) del momento. **AAPS** calcola poi l'assorbimento dei carboidrati in base alle differenze osservate nei valori di **glicemia**. La velocità di assorbimento dipende dal fattore di sensibilità ai carboidrati (**CSF**). Non è una funzione del tuo **Profilo**: **AAPS** la calcola dalle impostazioni **ISF/I:C** e dipende da quanti mg/dL alza la tua **glicemia** 1 g di carboidrati.

## Fattore di sensibilità ai carboidrati

La formula usata da **AAPS** è:

- absorbed_carbs = deviation * ic / isf.

Effetto sul tuo **Profilo**:

- _aumentare_ l'**IC** - aumenta i carboidrati assorbiti ogni 5 minuti e quindi accorcia il tempo totale di assorbimento;

- _aumentare_ **ISF**: riduce i carboidrati assorbiti ogni 5 minuti, quindi allunga il tempo totale di assorbimento;

- _cambiare_ la **Percentuale profilo** - aumenta/diminuisce entrambi i valori e quindi non ha effetto sul tempo di assorbimento dei carboidrati.

Per esempio, se nel tuo **Profilo** l'**ISF** è 100 e l'**I:C** è 5, il tuo fattore di sensibilità ai carboidrati sarà 20. Ogni volta che la tua **glicemia** sale di 20 mg/dL, **AAPS** calcola come assorbito 1 g di carboidrati. Anche l'**IOB** positivo influisce sul calcolo dei **COB**. Quindi, se **AAPS** prevede che la tua **glicemia** scenda di 20 mg/dL a causa dell'**IOB** e invece resta stabile, **AAPS** calcola comunque come assorbito 1 g di carboidrati.

I carboidrati vengono assorbiti anche con i metodi descritti qui sotto, a seconda dell'algoritmo di sensibilità scelto in **AAPS**.

(cob-calculation-oref1)=
## Sensibilità ai carboidrati - Oref1

I carboidrati non assorbiti vengono tagliati dopo il tempo indicato:

![Oref1](../images/cob_oref0_orange_II.png)

![Grafico dei COB con taglio Oref1](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
Lo screenshot qui sopra è di una versione precedente di **AAPS**: in **AAPS** 4 i grafici sono leggermente diversi, ma il grafico dei **COB** mostra le stesse informazioni.
```

Con Oref1, **AAPS** toglie dai COB almeno il [min_5m_carbimpact](#Preferences-min_5m_carbimpact) ogni 5 minuti. Quindi i COB di un pasto arrivano a zero al più tardi dopo: carboidrati × fattore di sensibilità ai carboidrati ÷ min_5m_carbimpact × 5 minuti.

Per esempio, con 15 g di carboidrati, un fattore di sensibilità ai carboidrati di 6,4 mg/dL per grammo e un min_5m_carbimpact di 8, i COB arrivano a zero al più tardi dopo 15 × 6,4 ÷ 8 × 5 = 60 minuti. Se il pasto viene assorbito più lentamente di così, i COB mostrano 0 prima che tutti i carboidrati siano assorbiti.

## Sensibilità ai carboidrati - WeightedAverage

L'assorbimento viene calcolato in modo da avere COB = 0 dopo il tempo indicato:

![AAPS, WeightedAverage](../images/cob_aaps2_orange_II.png)

Con Sensibilità AAPS e Sensibilità WeightedAverage, l'assorbimento minimo dei carboidrati non è un valore fisso. **AAPS** divide i carboidrati di ogni pasto per il **Tempo massimo di assorbimento**. Per esempio, 15 g di carboidrati con un **Tempo massimo di assorbimento** di 6 ore calano di almeno 2,5 g all'ora.

Se si usa l'assorbimento minimo dei carboidrati (min_5m_carbimpact) al posto del valore calcolato dalle differenze di **glicemia**, nel grafico dei **COB** compare un punto arancione.

(CobCalculation-detection-of-wrong-cob-values)=
## Rilevamento di valori COB errati

**AAPS** ti avvisa se stai per fare un bolo con **COB** di un pasto precedente e l'algoritmo ritiene errato il calcolo attuale dei **COB**. In questo caso, dopo aver usato il Calcolatore, ti mostra un suggerimento in più nella schermata di conferma.

### Come rileva AAPS i valori COB errati?

Di solito __AAPS__ rileva l'assorbimento dei carboidrati dalle differenze di **glicemia**. Se hai inserito dei carboidrati ma **AAPS** non riesce a rilevarne l'assorbimento stimato dalle differenze di **glicemia**, calcola l'assorbimento con il metodo [min_5m_carbimpact](#Preferences-min_5m_carbimpact) (il cosiddetto "fallback"). Questo metodo calcola solo l'assorbimento minimo dei carboidrati, senza considerare le differenze di **glicemia**, e può quindi dare valori COB sbagliati.

![Suggerimento su un valore COB errato](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Nello screenshot qui sopra, per il 66% del tempo l'assorbimento dei carboidrati è stato calcolato con min_5m_carbimpact invece che con il valore rilevato dalle differenze. Significa che i tuoi **COB** potrebbero essere meno di quelli calcolati dall'algoritmo.

### Come comportarsi con questo avviso?

- Valuta di annullare il trattamento: premi 'Annulla' invece di OK.
- Calcola di nuovo il pasto in arrivo con il Calcolatore, lasciando i **COB** senza spunta.
- Se ti serve un bolo di correzione, inseriscilo a mano.
- Attenzione a non fare un sovradosaggio e a non accumulare insulina!


(cob-calculation-why-not-detected)=
### Perché l'algoritmo non rileva correttamente i COB?

Può succedere perché:
- Forse hai sovrastimato i carboidrati quando li hai inseriti.
- Attività fisica dopo il pasto precedente.
- Il rapporto I:C va regolato.
- Il pasto viene assorbito più lentamente dell'assorbimento minimo dei carboidrati (vedi [Sensibilità ai carboidrati - Oref1](#cob-calculation-oref1)).
- Il valore di [min_5m_carbimpact](#Preferences-min_5m_carbimpact) è sbagliato (il valore predefinito è 8, usato solo con **Sensibilità Oref1**).


## Correzione manuale dei carboidrati inseriti

Se i carboidrati sono sovrastimati o sottostimati, puoi correggerli dalla schermata **Cronologia trattamenti**, come descritto [qui](#screens-bolus-carbs).


## Correzione dei carboidrati: come cancellare un inserimento di carboidrati da Trattamenti


Nella schermata **Cronologia trattamenti** puoi correggere un inserimento errato di carboidrati cancellandolo. Può succedere perché hai sovrastimato o sottostimato i carboidrati inseriti:

![Cancellare un inserimento di carboidrati dalla Cronologia trattamenti](../images/treatments_history_delete_carbs.png)

1. Controlla e annota i **COB** e l'**IOB** attuali nella schermata principale di **AAPS**.
2. Apri la **Cronologia trattamenti** (menu laterale → *Cronologia trattamenti*), scheda **CHO e boli**. A seconda del micro, i carboidrati possono comparire insieme all'insulina in una riga o come inserimento separato (per esempio con Dana RS).
3. Premi a lungo **l'inserimento errato**: l'elenco passa alla **modalità di selezione**, con una casella su ogni riga, e l'inserimento è selezionato (indicato con **1** sopra). Seleziona anche gli altri inserimenti che vuoi rimuovere.
4. Premi l'icona **🗑 Cancella** nella barra in alto (indicata con **2**) e conferma: la finestra di conferma elenca esattamente cosa verrà rimosso.
5. Controlla di nuovo i **COB** nella schermata principale di **AAPS** per essere sicuro che i carboidrati siano stati rimossi.
6. Fai lo stesso con l'**IOB** se c'è una sola riga con carboidrati e insulina.
7. Se i carboidrati non vengono rimossi come previsto e ne aggiungi altri come spiegato in questa sezione, il valore dei **COB** sarà troppo alto e **AAPS** potrebbe erogare troppa insulina.
8. Inserisci i carboidrati corretti con la finestra **Carboidrati** (**Trattamenti** → **Carboidrati**) e imposta l'ora corretta dell'evento.
9. Se c'era una sola riga con carboidrati e insulina, inserisci di nuovo anche la quantità di insulina. Imposta l'ora corretta dell'evento e, dopo aver confermato il nuovo inserimento, controlla l'**IOB** nella schermata principale.

