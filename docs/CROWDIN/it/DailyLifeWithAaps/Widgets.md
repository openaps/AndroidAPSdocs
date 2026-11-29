(widgets)=
# Widget nella schermata Home

**AAPS** offre dei widget che puoi aggiungere alla schermata iniziale del telefono. Un widget mostra i tuoi dati attuali senza aprire l'app. Tocca un widget per aprire **AAPS**.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Widget disponibili

Sono disponibili cinque widget. Li trovi sotto **AAPS** nel selettore dei widget di Android:

![Widget di AAPS nel selettore dei widget di Android](../images/widgets/widget_picker_aaps.png)

| Widget                             | Dimensione predefinita | Cosa mostra                                                                                                                                                                                                                                                                                                           |
| ---------------------------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Widget AAPS**                    | 5 × 2                  | Il blocco di stato della schermata principale: glicemia con tendenza e delta, la modalità del loop come icona accanto al nome del profilo, target, sensibilità (mostrata come nella schermata principale), IOB e COB. I testi si riducono per adattarsi alla dimensione che dai al widget, invece di essere tagliati. |
| **Cerchio glicemia AAPS**          | 2 × 2                  | Il cerchio della glicemia della schermata principale: un anello del colore della glicemia, l'arco della tendenza, il delta, il valore della glicemia e il tempo dall'ultima lettura.                                                                                                                                  |
| **AAPS Small**                     | 2 × 2                  | Nome del profilo, glicemia con freccia di tendenza, tempo dall'ultima lettura, delta, IOB e COB.                                                                                                                                                                                                                      |
| **AAPS BG + IOB + COB (compatto)** | 4 × 1                  | Una riga con glicemia e freccia di tendenza, IOB e COB.                                                                                                                                                                                                                                                               |
| **Grafico di glicemia AAPS**       | 3 × 1                  | Il valore della glicemia con un piccolo grafico delle ultime letture.                                                                                                                                                                                                                                                 |

Il **widget AAPS**, il **cerchio della glicemia** e il widget **Small** su una schermata iniziale:

![Widget AAPS, cerchio della glicemia e widget Small nella schermata iniziale](../images/widgets/home_widgets_full_circle_small.png)

Il widget **compatto** e il widget **Grafico glicemia**:

![Widget compatto e widget Grafico glicemia nella schermata iniziale](../images/widgets/home_widgets_compact_graph.png)

I valori di glicemia usano gli stessi colori di **AAPS**: verde nel range, giallo sopra il range, rosso sotto il range.

---

## Aggiungere un widget

I passaggi esatti dipendono dal telefono e dal suo launcher. Sulla maggior parte dei telefoni:

1. Tieni premuta un'area vuota della schermata iniziale e seleziona **Widget**.

   ![Il selettore dei widget](../images/widgets/widget_picker_list.png)

2. Apri **AAPS** nell'elenco e tocca il widget che vuoi.
3. Premi **Aggiungi** (oppure trascina il widget dove vuoi).

   ![Il pulsante Aggiungi sotto il widget selezionato](../images/widgets/widget_picker_add_button.png)

Il widget viene messo nella schermata iniziale. Subito dopo averlo aggiunto, viene mostrato con delle maniglie: trascina una maniglia per **ridimensionare** il widget, oppure trascina il widget per spostarlo. Il cerchio della glicemia può essere ridimensionato a qualsiasi dimensione.

![Un widget appena aggiunto, con le maniglie di ridimensionamento e il pulsante delle impostazioni](../images/widgets/widget_glucose_circle_added.png)

Se la pagina della schermata iniziale è piena, il telefono mette il widget in una nuova pagina.

---

## Configurazione widget

Tocca il pulsante a forma di **matita** mostrato sul widget subito dopo averlo aggiunto. Più tardi, tieni premuto il widget per far riapparire le maniglie e la matita.

La finestra **Configurazione widget** ha due impostazioni:

- **Configura opacità**: quanto è opaco lo sfondo del widget. Un valore basso lascia vedere lo sfondo del telefono.
- **Usa colore nero**: usa uno sfondo nero al posto di quello predefinito.

![Configurazione widget](../images/widgets/widget_configuration.png)

Ogni widget ha la sua configurazione.

---

## Da sapere

- Un widget **mostra** solo dati. Da un widget non puoi fare un bolo né cambiare nulla.
- Il widget viene aggiornato da **AAPS**. Se **AAPS** non è in esecuzione, o se Android lo limita in background, il widget può mostrare dati vecchi. Controlla il tempo dall'ultima lettura e assicurati che **AAPS** sia escluso dall'[ottimizzazione della batteria](#SetupWizard-StoragePermission).
- Con **AAPSClient**, **AAPSClient2** e **AAPSClient3** lo sfondo del widget è giallo, blu o verde, così puoi distinguere le app. Aumenta l'opacità nella configurazione del widget se il colore si vede male. Vedi [Informazioni su AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions).
