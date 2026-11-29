(food)=
# Cibo (il tuo database di alimenti)

Il database **Cibo** è il tuo elenco personale di alimenti salvati. Ogni voce memorizza i **carboidrati** di un alimento (e, se vuoi, grassi, proteine, energia e una categoria). Così puoi tenere in un posto solo gli alimenti che mangi spesso e avviare un bolo da un alimento salvato, con i carboidrati già inseriti.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Aprire il database degli alimenti

Apri la schermata **Gestisci** (navigazione in basso) e scegli **Cibo** (*“Gestisci voci del database degli alimenti”*). In **AAPS** v4 Cibo **non è più un plugin**: non c'è nulla da attivare. È una schermata a sé, che si raggiunge dal [menu Gestisci](#v4changes-manage).

---

## L'elenco degli alimenti

I tuoi alimenti sono mostrati in un elenco scorrevole. Ogni riga mostra il **nome** dell'alimento, la sua **porzione / unità / categoria** e i suoi **carboidrati**:

![L'elenco del database degli alimenti, con la ricerca e il pulsante per aggiungere](../images/v4/Food/food_list.png)

- **🔍 Cerca** (in alto): filtra l'elenco per **nome** (senza distinguere maiuscole e minuscole).
- **Filtro per categoria**: con i chip puoi limitare l'elenco a una **categoria**. Dopo aver scelto una categoria, compaiono i chip delle **sottocategorie**. (Tocca di nuovo un chip selezionato per toglierlo.)
- **➕** (in basso a destra): aggiunge un nuovo alimento (vedi sotto).
- Tocca una riga per **modificare** quell'alimento.

Se l'elenco (o il filtro attuale) non ha voci, la schermata mostra **Nessun dato**.

---

## Aggiungere e modificare un alimento

Tocca **➕** per aggiungere, oppure tocca una riga esistente per modificarla. Si apre un editor come scheda dal basso (**Aggiungi cibo** / **Modifica cibo**):

![L'editor degli alimenti: nome, categoria, porzione, carboidrati e macronutrienti](../images/v4/Food/food_editor.png)

I campi sono:

- **Nome**: obbligatorio (senza non puoi salvare).
- **Categoria** e **Sottocategoria**: facoltative, servono a raggruppare e filtrare gli alimenti.
- **Porzione** e **Unità**: la dimensione tipica di una porzione. **Unità** è **g** per impostazione predefinita.
- **Carboidrati (g)**: la quantità di carboidrati dell'alimento.
- **Grassi (g)**, **Proteine (g)**, **Energia (kJ)**: valori nutrizionali facoltativi.

Tocca **Salva** per memorizzare l'alimento, oppure **Annulla** per scartarlo. Quando modifichi un alimento esistente, l'editor ha anche un pulsante **Cancella**.

```{admonition} Deleting is undoable
:class: note
Quando cancelli un alimento compare il messaggio **“Cibo eliminato”** con l'azione **Annulla**, così puoi rimediare facilmente a una cancellazione per errore.
```

---

## Usare un alimento per un bolo

Ogni riga ha un pulsante **calcolatrice**. Se lo tocchi, si apre il **Calcolatore** con i **carboidrati** dell'alimento già inseriti e con il **nome** dell'alimento aggiunto come nota del trattamento. Così confermi ed eroghi senza riscrivere i carboidrati.

```{admonition} The carbs value is used as-is
:class: note
Il numero di **carboidrati** salvato per l'alimento viene passato così com'è al calcolatore: **AAPS** non lo moltiplica per la porzione né per la quantità che hai mangiato. Se la quantità è diversa, modifica i carboidrati nel calcolatore prima di confermare. (Nel calcolatore e nella finestra dei carboidrati non c'è un selettore di alimenti: parti dalla riga dell'alimento, qui.)
```

---

## Da dove arrivano gli alimenti (sincronizzazione con Nightscout)

Il database degli alimenti è condiviso tramite **Nightscout**, ma **in una sola direzione**:

- **Download:** **AAPS** **legge** gli alimenti dal **database degli alimenti** del tuo sito Nightscout e tiene l'elenco locale sincronizzato. Succede durante la sincronizzazione di NSClient, quindi anche un **client/follower** accoppiato avrà gli stessi alimenti.
- **Upload:** **AAPS** **non** invia gli alimenti **a** Nightscout: NSClient non supporta l'upload delle voci degli alimenti. Gli alimenti che crei o modifichi **in AAPS** restano quindi **su quel dispositivo** e non passano a Nightscout né ai tuoi altri dispositivi.

```{admonition} Maintain your shared list in Nightscout
:class: important
Poiché il database degli alimenti è **solo in download**, per condividere un unico elenco tra il tuo telefono, il follower/[client](../RemoteFeatures/ClientMasterControl.md) e il resto del sistema devi gestirlo in **Nightscout** (con il suo editor di alimenti integrato). **AAPS** scaricherà quelle voci. Un alimento aggiunto solo in **AAPS** resta locale su quel dispositivo e non viene toccato: il download abbina le voci di Nightscout tramite il loro ID di Nightscout, quindi aggiunge e aggiorna quelle, ma non sovrascrive né rimuove mai un alimento creato in locale (un alimento viene rimosso solo quando la sua copia su Nightscout viene eliminata in Nightscout).

Nota che il database degli alimenti **non** fa parte nemmeno del canale di controllo firmato master ↔ client: viaggia solo come dato di Nightscout.
```

---

## Non sullo smartwatch

Il database degli alimenti è una funzione del **telefono**: sullo **smartwatch Wear OS** non ci sono un browser degli alimenti, un riquadro o un menu per gli alimenti.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - food_list.png    (Manage → Food: list row, search, add button)
       - food_editor.png  ("Add Food" editor: name/category/subcategory/portion/unit/carbs/fat/protein/energy)
     No food was created or deleted (the editor was cancelled).
     Sync facts code-verified: download via LoadFoodsWorker.getFoods(); upload disabled
     (DataSyncSelectorV3 processChangedFoods() commented out — "NSCv3 doesn't support food update").
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
