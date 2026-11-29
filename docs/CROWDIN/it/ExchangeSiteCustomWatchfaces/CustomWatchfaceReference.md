# Documento di riferimento di Custom Watchface

Questa pagina è per chi progetta nuovi quadranti. Elenca tutte le parole chiave e le funzioni disponibili quando vuoi creare o animare un nuovo quadrante.

- Le novità e le chiavi disponibili in Custom Watchface V2 (apk Wear 3.3.0 o superiore) si trovano [qui](#cwf-reference-new-v2-features)

## Formato Custom Watchface

Custom Watchface è un formato aperto, pensato per AAPS e associato al nuovo quadrante "AAPS (Custom)" disponibile sull'orologio.

Il file del quadrante è un semplice file zip, ma per essere riconosciuto come file di quadrante deve contenere i file seguenti:

- Un file immagine chiamato CustomWatchface (può essere un file bitmap `CustomWatchface.jpg`, `CustomWatchface.png` oppure un'immagine vettoriale `CustomWatchface.svg`). Questo file è la piccola icona usata per scegliere il quadrante quando premi il pulsante "Carica watchface", ed è anche l'immagine visibile nel plugin AAPS Wear.
- Un file chiamato `CustomWatchface.json` (vedi [Struttura JSON](#cwf-reference-json-structure) più sotto). Questo secondo file è il file principale: contiene tutte le informazioni necessarie per disegnare il quadrante. Questo file json deve essere valido (probabilmente è il punto più delicato quando lo modifichi a mano con un editor di testo, perché basta una virgola mancante o in più per rompere il formato json). Questo file JSON deve contenere anche un blocco `"metadata"` con una chiave `"name"` con valore non vuoto. Sarà il nome del tuo quadrante personalizzato (vedi [Impostazioni Metadata](#cwf-reference-metadata-settings) più sotto)
- la dimensione di questo zip deve essere la più piccola possibile (meno di circa 500kb). Se questo file è troppo grande, viene semplicemente bloccato e non viene trasmesso all'orologio.

Il file zip può contenere anche alcuni file di risorse aggiuntivi:

- Nomi di file predefiniti (hardcoded) per le immagini usate nelle viste standard del quadrante (come `Background`, `CoverChart`... vedi [Elenco dei file di risorse predefiniti](#cwf-reference-list-of-hardcoded-resource-files) più sotto). Tutti questi file possono essere in formato `jpg`, `png` o `svg`. Per la maggior parte di essi però devi usare `png` o `svg`, che gestiscono la trasparenza (i jpg sono più piccoli dei png, ma non hanno trasparenza). Nota che la migliore qualità con la dimensione più piccola si ottiene in genere con i file svg (formato vettoriale).
- File di risorse aggiuntivi con nomi liberi. Questi file aggiuntivi possono essere file immagine oppure file di font (per i font sono accettati i formati `ttf` e `otf`). Nota che per questi file aggiuntivi il `filename` (senza estensione) viene usato come keyValue, nel file JSON, per indicare dove o quando usare questi file.
  - i file immagine sono spesso usati come sfondo delle viste di testo o per animazioni dinamiche (come il livello della batteria da 0% a 100%)
  - i file di font ti permettono di usare font dedicati nel tuo quadrante

(cwf-reference-json-structure)=

## Struttura JSON

I file JSON si possono modificare con l'editor di testo Blocco note (o Notepad++; meglio Notepad++, che riconosce JSON e usa i colori nel testo)

- contiene chiavi di testo `"string_key":` e valori delle chiavi, che possono essere stringhe come `"key value"`, numeri interi, valori booleani come `true` o `false`, oppure blocchi di dati.
- ogni valore è separato da una virgola `,`
- Un blocco di dati inizia con `{`  e finisce con `}`
- il file json è un unico grande blocco, quindi inizia con `{`  e finisce con `}`, e al suo interno tutti i blocchi annidati sono associati a una `"key"` che deve essere unica nel blocco
- Per migliorare la leggibilità del file json, di solito si usa l'indentazione (ogni nuova chiave è su una nuova riga, ogni nuovo blocco è spostato a destra di 4 spazi)

(cwf-reference-metadata-settings)=

### Impostazioni Metadata

Questo blocco è il primo blocco del file json ed è obbligatorio. Contiene tutte le informazioni associate a questo quadrante, come il nome, l'autore, la data di creazione o di aggiornamento, la versione dell'autore o la versione del plugin.

Qui sotto trovi un esempio di blocco metadata:

```text
"metadata": {
    "name": "Default Watchface",
    "author": "myName",
    "created_at": "07\/10\/2023",
    "author_version": "1.0",
    "cwf_version": "1.0",
    "comment": "Default watchface, you can click on EXPORT WATCHFACE button to generate a template"
},
```

Nota che `/`, usato per la data, è un carattere speciale: per essere riconosciuto correttamente nel file json devi mettere prima un carattere di "escape" `\`

In alcuni file json puoi vedere una chiave in più, `"filename"`. Questa chiave viene creata o aggiornata automaticamente quando il quadrante personalizzato viene caricato in AAPS (serve a mostrare all'utente il nome del file zip nella cartella exports), quindi puoi rimuoverla dal blocco metadata.

(cwf-reference-general-parameter-settings)=

### Impostazioni dei parametri generali

Dopo il primo blocco con i metadata, imposti alcuni parametri generali (vedi [Elenco dei parametri generali](#cwf-reference-list-of-general-parameters) più sotto): servono a impostare i colori del grafico (CHO, Bolo, valori di glicemia...) e anche i colori predefiniti per un valore nell'intervallo, in iperglicemia o in ipoglicemia (colori predefiniti del valore della glicemia e delle frecce)

Qui sotto trovi un esempio di parametri generali

```text
"highColor": "#FFFF00",
"midColor": "#00FF00",
"lowColor": "#FF0000",
"lowBatColor": "#E53935",
"carbColor": "#FB8C00",
"basalBackgroundColor": "#0000FF",
"basalCenterColor": "#64B5F6",
"gridColor": "#FFFFFF",
"pointSize": 2,
"enableSecond": true,
```
(cwf-reference-imageview-settings)=

### Impostazioni di ImageView

Un'immagine personalizzata si regola usando il nome di file corretto associato a ogni ImageView del layout del quadrante personalizzato. Il blocco json serve solo a definire la posizione, la dimensione, se la vista è visibile o no e, se vuoi, a regolare il colore:

Qui sotto trovi un esempio di blocco Image per second_hand (in questo caso nel file zip non c'è nessuna immagine, quindi viene usata l'immagine predefinita della lancetta dei secondi, ma con un colore personalizzato).

```text
"second_hand": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "visibility": "visible",
    "color": "#BC906A"
}
```
Per avere second_hand colorata con il colore predefinito della glicemia (lowRange, midRange o highRange), devi solo modificare l'ultima riga con il keyValue `bgColor`

```json
    "color": "bgColor"
```

(cwf-reference-textview-settings)=

### Impostazioni di TextView

TextView ha più parametri disponibili rispetto a ImageView: puoi regolare la rotazione (valore intero in gradi), textsize (valore intero in pixel), gravity (per definire se il testo è centrato (valore predefinito) o allineato a sinistra o a destra), impostare font, fontStyle e fontColor, e anche il colore di sfondo della TextView

```text
"basalRate": {
    "width": 91,
    "height": 32,
    "topmargin": 133,
    "leftmargin": 249,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#BDBDBD"
},
```
Nota che se non vuoi gestire una vista nel tuo quadrante, metti la chiave `"visibility"` su `"gone"`, ma imposta anche dimensione e posizione fuori dall'area visibile, così:

```text
"second": {
    "width": 0,
    "height": 0,
    "topmargin": 0,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "gone",
    "textsize": 46,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#BDBDBD"
},
```
Se dimensione e posizione sono dentro l'area visibile, durante l'aggiornamento del quadrante potresti vedere un "lampo" del valore nascosto.

Se vuoi personalizzare l'immagine di sfondo di una vista di testo, puoi usare la chiave `"background":` e mettere come keyValue il nome del file dell'immagine inclusa nel file zip; puoi anche cambiare solo il colore di sfondo con la chiave `"color:"`.

```json
"background": "fileName"
```

Hai anche 4 textView specifiche (chiamate da freetext1 a freetext4) che hanno un parametro particolare `"textvalue":`, utile per esempio per impostare un'etichetta

(cwf-reference-chartview-settings)=

### Impostazioni di ChartView

La vista del grafico è una vista molto particolare, che può condividere alcuni parametri con ImageView o con TextView...

Le impostazioni standard di questa vista sono molto semplici:

```text
"chart": {
    "width": 400,
    "height": 170,
    "topmargin": 230,
    "leftmargin": 0,
    "visibility": "visible"
},
```
I 2 parametri aggiuntivi che puoi inserire per la vista del grafico sono un colore di sfondo (quello predefinito è trasparente), con la chiave `"color"`, oppure un'immagine di sfondo, con la chiave `"background"`.

(cwf-reference-how-to-build-watchface)=

## Come costruire il tuo primo quadrante

### Strumenti necessari

- Editor di testo: ti consiglio di usare NotePad++ (o equivalente), un semplice editor di testo che in più mostra il testo formattato con i colori, così è più facile trovare gli errori. va bene qualsiasi editor di testo semplice. Perché lo scopo è regolare le informazioni json.
- Editor di immagini (bitmap e/o vettoriali)
  - Se usi le bitmap
    - L'editor di immagini deve saper gestire la trasparenza (necessaria per tutte le immagini sopra lo sfondo) e il formato png (se usi immagini bitmap)
    - L'immagine di sfondo può essere in formato jpg (più piccolo del png)
    - L'editor di immagini deve permetterti di misurare in pixel gli oggetti grafici (può essere un semplice quadrato) (alto, sinistra, larghezza, altezza)
    - L'editor di immagini deve poterti mostrare i colori con il codice RRGGBB in esadecimale
    - L'editor di immagini deve poter ridimensionare le immagini a 400px x 400px (molto importante: si lavora con questa risoluzione)
  - Se usi immagini vettoriali
    - Le immagini vettoriali devono essere esportate in formato svg

### Scarica un modello per non partire da zero

Quando vuoi disegnare il tuo primo quadrante, la cosa migliore è partire dal quadrante predefinito (così hai la versione più recente, con tutte le viste disponibili ordinate correttamente)

- Puoi ottenere il file zip premendo il pulsante "Esporta template" nel plugin Wear: il file zip si trova nella cartella AAPS/exports
- Nota che devi avere un orologio collegato ad AAPS per vedere i pulsanti Custom Watchface (ma l'orologio serve comunque per controllare, provare e mettere a punto il tuo quadrante personalizzato)

Il quadrante predefinito è molto semplice e il file zip contiene solo 2 file:

- CustomWatchface.png (immagine del quadrante predefinito per la selezione del quadrante)
- CustomWatchface.json

### Organizza i file sul tuo computer

Il modo più semplice di lavorare è avere il telefono collegato al computer e lavorare con due cartelle specifiche:

- una finestra di Esplora file aperta su una cartella che contiene tutti i file (json, immagini bitmap, immagini vettoriali, font) e il file CustomWatchface.zip
- un'altra finestra (o un albero di navigazione già impostato) aperta sulla cartella Phone/AAPS/exports

In questo modo lavorare è molto facile: ogni volta che modifichi il file json con un editor di testo, o un'immagine con un editor di immagini (bitmap o vettoriale), devi solo:

1. salvare le modifiche in ogni app
2. trascinare tutti i file nel file CustomWatchface.zip
3. trascinare CustomWatchface.zip nella cartella AAPS/exports del telefono
4. inviare CustomWatchface all'orologio per controllare il risultato

### Avviare la personalizzazione del quadrante

Come primo passo devi definire il nome del quadrante (necessario per selezionarlo facilmente durante i test) e iniziare a regolare le chiavi metadata all'inizio del file json

Poi devi decidere quali informazioni vuoi mostrare, cioè quali viste devono essere visibili o nascoste.

- vuoi gestire i secondi o no?
- vuoi disegnare un orologio analogico o digitale (o entrambi...)

Ora puoi iniziare a modificare il file json: nella chiave `"visibility":` di ogni vista scrivi `"visible"` o `"gone"` (a seconda che tu voglia mantenere la vista o no)

Puoi anche iniziare a regolare in modo approssimativo i valori di margine superiore, margine sinistro, larghezza e altezza per iniziare a organizzare la watchface (questi valori verranno regolati dopo con l'editor di immagini)

Nota: tutto è disegnato dentro un **rettangolo di 400px x 400px**. Quindi tutto viene posizionato con coordinate assolute dentro queste dimensioni.

Quando disegni il tuo primo quadrante, devi sapere che tutto è organizzato a livelli, dal fondo alla cima. Quindi ogni vista (ImageView o TextView) può nascondere ciò che sta dietro...



![Livelli di CustomWatchface](../images/CustomWatchface_1.jpg)



Nel file json tutte le viste sono ordinate dal fondo alla cima (così ti è più facile ricordare cosa sta dietro a cosa...)

Se disegni o regoli il tuo primo quadrante personalizzato, parti da cose semplici: cambia la visibilità di alcune viste, inserisci un'immagine di sfondo dedicata senza cambiare il file json...

### Gestire i colori

Nel file json ci sono diverse chiavi per specificare i colori: `"color"` e `"fontColor"` per le viste, ma anche `"highColor"`, `"midColor"`, `"lowColor"`, ... (vedi [Elenco dei parametri generali](#cwf-reference-list-of-general-parameters))

I colori si specificano con un campo di testo che inizia con `#` seguito dai valori RRGGBB (Rosso, Verde, Blu) in formato esadecimale:

- `"#FFFFFF"` è bianco, `"#000000"` è nero, `"#FF0000"` è rosso...

Puoi anche aggiungere 2 valori per il livello alpha e specificare un livello di trasparenza (AARRGGBB):

- `"#00000000"` è completamente trasparente e `"#FF000000"` è completamente opaco (quindi `"#FF000000"` equivale a `"#000000"`)

Puoi anche usare il valore speciale `"bgColor"` per usare automaticamente `"highColor"`, `"midColor"`, `"lowColor"` indicati nei parametri generali, in base al valore della glicemia:

- `"fontColor": "bgColor",` imposta automaticamente il colore del font della vista in base al valore della glicemia
- Nota che le viste `sgv` (per il valore della glicemia) e `direction` (per la freccia di tendenza) applicano automaticamente i colori della glicemia impostati nei parametri generali (per queste 2 viste, se vuoi colori diversi, devi usare la funzione avanzata [dynData](#cwf-reference-dyndata-feature) con un colore a un solo passo...)

Per maggiori informazioni sulle ImageView e sulla chiave `"color":`, vedi il capitolo dedicato [Regolare il colore dell'immagine](#cwf-reference-tune-image-color) più sotto.

### Inserire immagini predefinite (Hardcoded)

il modo più semplice per iniziare a regolare il tuo quadrante è inserire nel file zip alcune immagini con nomi specifici (vedi [Elenco dei file di risorse predefiniti](#cwf-reference-list-of-hardcoded-resource-files))

- L'immagine deve essere in formato `.jpg`, `.png` o `.svg`. ma attenzione: jpg non gestisce la trasparenza, quindi va usato solo per il livello di sfondo. Per tutti i livelli intermedi (cover_chart, cover_plate, lancette) usa immagini `.png` o `.svg`

- Se hai un editor di immagini vettoriali (come per esempio Illustrator), preferisci questo formato: produce piccoli file di testo con estensione `.svg` e la migliore qualità.
- Fai attenzione a usare il nome di file esatto (comprese maiuscole e minuscole)

Ora, se vuoi un'immagine di sfondo dedicata, devi solo inserire nel file zip un file chiamato `Background.jpg` (senza cambiare nient'altro). Invia il file zip all'orologio e controlla il risultato!

Se vuoi personalizzare hour_hand, minute_hand o second_hand per un orologio analogico, inserisci semplicemente `HourHand.png` (o `HourHand.svg`), `MinuteHand.png` e `SecondHand.png`.

- queste immagini ruotano automaticamente intorno al centro dell'immagine, quindi devono essere impostate su 00:00:00 (e per un orologio analogico a "schermo intero", usa una dimensione di 400 x 400 px posizionata in alto 0 a sinistra 0)

Nell'[Elenco dei file di risorse predefiniti](#cwf-reference-list-of-hardcoded-resource-files) puoi anche notare che per ogni vista immagine ci sono due nomi di file predefiniti in più, `High` e `Low` (per esempio puoi inserire nel file zip altre immagini chiamate `BackgroundHigh.jpg` e `BackgroundLow.jpg`). poi l'immagine cambia automaticamente in base al tuo livello di glicemia (nell'intervallo, Iperglicemia o Ipoglicemia). Vedi il quadrante AIMICO come esempio.

(cwf-reference-tune-image-color)=

### Regolare il colore dell'immagine

La chiave `"color"` si può usare per regolare il colore predefinito dell'immagine:

- applicata alla vista background, imposta il colore di sfondo (predefinito nero)
- applicata a cover_plate (semplice quadrante) o alle lancette, cambia l'immagine predefinita (bianca) con il colore indicato (compreso `"bgColor"`)

Quando applichi la chiave `"color"` a un'immagine bitmap (`.jpg` o `.png`), il colore produce un effetto interessante sulla saturazione dei colori. Così riconoscerai comunque la tua bitmap.

Infine, sui file immagine `.svg` la chiave `"color"` non ha effetto: considera il colore dei file vettoriali come fisso nell'immagine. Se vuoi cambiare i colori, devi inserire più file `svg` e usare la funzione avanzata [dynData](#cwf-reference-dyndata-feature) per cambiarli

### Usare font aggiuntivi per i TextView

Nell'apk Wear sono già disponibili diversi font predefiniti (vedi le chiavi dei font nel capitolo [Valori delle chiavi](#cwf-reference-key-values)). Ma se vuoi usare font aggiuntivi che non sono disponibili di default, puoi inserirli nel file zip:

- i 2 formati di font accettati sono i file `.ttf` e `.otf`
- se inserisci un font personalizzato nel file zip, per esempio con un file chiamato `myCustomFont.ttf`, nel file json devi usare il nome del file per usarlo in un TextView:

```
"font": "myCustomFont",
```

Tieni presente che alcuni font possono essere contenuti in file grandi (e la dimensione massima del file zip è limitata). Quindi, se usi pochissimi caratteri (numeri, `.`, `,`), puoi usare strumenti gratuiti per togliere i caratteri inutilizzati (per esempio [qui](https://products.aspose.app/font/generator/ttf-to-ttf)) e ridurre così la dimensione del font.

(cwf-reference-advanced-features)=

## Funzioni avanzate

(cwf-reference-preference-feature)=

### Funzione Preferenze

CustomWatchface può regolare automaticamente alcune preferenze dell'orologio per avere la visualizzazione corretta del quadrante (se l'utente ha dato l'autorizzazione nelle preferenze di Wear).

Ma questa funzione va usata con cautela. Le preferenze sono comuni a tutti gli altri quadranti. Quindi ci sono alcune regole da rispettare con questa funzione:

- non impostare mai preferenze che riguardano viste nascoste
- cerca di rendere visibili più viste possibile
- senti libero di allargare la larghezza di certe viste:
  - Il TBR può essere mostrato come percentuale (larghezza ridotta) ma anche come valore assoluto (molto più largo)
  - delta o avg delta con informazioni dettagliate possono essere larghi
  - lo stesso vale per iob2: questa vista può mostrare l'IOB totale, ma se è selezionato l'IOB dettagliato, il testo può diventare molto lungo

Se ti servono comunque impostazioni molto specifiche per avere una visualizzazione corretta (nell'esempio qui sotto, se non c'è abbastanza spazio per l'IOB dettagliato, puoi "forzare" questo parametro a `false` sul tuo orologio), puoi inserire nel blocco metadata alcuni vincoli di impostazione come questo

```text
"metadata": {
    "name": "Default Watchface",
    "author": "myName",
    "created_at": "07\/10\/2023",
    "author_version": "1.0",
    "cwf_version": "1.0",
    "comment": "Default watchface, you can click on EXPORT WATCHFACE button to generate a template",
    "key_show_detailed_iob": false
},
```

Se l'utente autorizza il quadrante personalizzato a modificare i parametri dell'orologio (impostazione nel plugin Wear), allora "Mostra IOB dettagliato" viene impostato su "disable" e bloccato su disable (questo parametro non si può più modificare, finché l'autorizzazione non viene disattivata nei parametri del plugin Wear o non viene scelto un altro quadrante)

- Nota che quando un utente sceglie un quadrante, durante la selezione può vedere il numero di "parametri richiesti"

Nell'esempio qui sotto il quadrante Gota ha un parametro richiesto. Se l'autorizzazione non è stata data, il numero è mostrato in bianco; se invece è stata data, questo parametro viene impostato e bloccato sull'orologio (in questo caso il numero è in arancione)

![Parametri richiesti](../images/CustomWatchface_2.jpg)



(cwf-reference-twinview-feature)=

### Funzione TwinView

Le Twin view sono un modo semplice per regolare la posizione di una vista in base alle viste visibili. Non hanno la potenza di un layout fatto interamente di LinearLayout, ma gestiscono molti casi comuni.

Nell'esempio qui sotto vedi il quadrante AAPS (Cockpit) con tutte le viste visibili nelle impostazioni, e lo stesso quadrante con "Mostra batteria rig" disattivato e "Show avg delta" disattivato

![Twin View](../images/CustomWatchface_3.jpg)

Vedi che quando una delle twin view è nascosta, l'altra si sposta per restare centrata

in questo esempio vedi che nel blocco `"uploader_battery"` è stata aggiunta la chiave `"twinView":` per definire la vista `"rig_battery"`, e nel blocco `"rig_battery"` la chiave `"twinView":` definisce `"uploader_battery"` come gemella. Poi la chiave aggiuntiva `"leftOffsetTwinHidden":` definisce il numero di pixel di cui spostare la vista quando la gemella è nascosta.

Per calcolare questo numero, nota che la differenza tra i leftMargin delle due twin view è di 50 pixel, quindi lo spostamento per restare centrate è la metà, in una direzione o nell'altra.

Se le twin view sono posizionate in verticale, in questo caso devi usare la chiave `"topOffsetTwinHidden":`

```text
"uploader_battery": {
    "width": 49,
    "height": 30,
    "topmargin": 354,
    "leftmargin": 150,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "roboto_condensed_bold",
    "fontStyle": "bold",
    "fontColor": "#FFFFFF",
    "twinView": "rig_battery",
    "leftOffsetTwinHidden": 25
},
"rig_battery": {
    "width": 49,
    "height": 30,
    "topmargin": 354,
    "leftmargin": 200,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "roboto_condensed_bold",
    "fontStyle": "bold",
    "fontColor": "#FFFFFF",
    "twinView": "uploader_battery",
    "leftOffsetTwinHidden": -25
},
```
(cwf-reference-dyndata-feature)=

### Funzione DynData

DynData è la funzione più potente se vuoi inserire qualche animazione nel tuo quadrante, in base ad alcuni valori interni (come il valore della glicemia, il livello della glicemia, il delta, la % della batteria... vedi l'elenco dei dati disponibili [qui](#cwf-reference-dyndata-key-values))

Per illustrare questa funzione prendo come esempio il quadrante AAPS (SteamPunk):

![CustomWatchface_4](../images/CustomWatchface_4.png)

In questo quadrante dobbiamo gestire la [rotazione del valore della glicemia](#cwf-reference-background-management) (da 30 gradi a 330 gradi) sulla destra, l'[intervallo dinamico di avg_delta](#cwf-reference-avg-delta-management) (scala fino a 5 mgdl, 10 mgdl o 20 mgdl in base al valore), la [rotazione della lancetta](#cwf-reference-dynamic-rotation-management), che deve essere sincronizzata con la scala, e anche i diversi livelli delle viste...

Per poter gestire questo quadrante, qui sotto vedi tutte le immagini incluse nel file zip:

Nota: per far vedere la trasparenza, tutte queste immagini sono su sfondo giallo e circondate da un quadrato rosso

![Immagini Steampunk](../images/CustomWatchface_5.jpg)

- Nella prima riga, Background.jpg e CoverPlate.png vengono associati automaticamente alla vista corrispondente (nomi di file predefiniti delle viste), mentre steampunk_pointer.png viene gestita da dynData
- Nella seconda riga vedi le 3 scale di intervallo dinamico per avg_delta, che saranno gestite anch'esse da dynData
- Nella terza riga, chartBackground.jpg viene collegata manualmente alla vista del grafico, mentre i file HourHand.png e MinuteHand.png vengono associati automaticamente alle viste corrispondenti

(cwf-reference-background-management)=

#### Gestione dello sfondo

Prima di tutto, per l'immagine del valore della glicemia non c'è scelta: può stare solo nel livello di sfondo (altrimenti sarebbe davanti alla vista del grafico e il grafico non sarebbe visibile!). Quindi dobbiamo collegare il valore della glicemia allo sfondo, e poi ruotare l'immagine di sfondo in base al valore della glicemia.

Nel blocco `"background"` inseriamo 2 chiavi dedicate per fare questa rotazione:

```text
"background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "dynData": "rotateSgv",
    "rotationOffset": true,
    "visibility": "visible"
},
```
La chiave `"dynData":` definisce quale blocco usare per definire l'animazione (valore, intervallo, conversione...); qui questo blocco si chiama "rotateSgv" (scegli un nome esplicito quando usi questa funzione),

`"rotationOffset": true,` indica che l'animazione attesa in base al valore è una rotazione. (le altre chiavi disponibili sono `"leftOffset"` e `"topOffset"`, se vuoi creare uno slider)

Ora andiamo alla fine del file, dopo l'ultima vista:

```text
"second_hand": {
    "width": 120,
    "height": 120,
    "topmargin": 140,
    "leftmargin": 140,
    "visibility": "gone"
},
"dynData": {
    "rotateSgv": {
        "valueKey": "sgv",
        "minData": 30,
        "maxData": 330
    },
```
Vedi che dopo l'ultima vista (`"second_hand"`) abbiamo aggiunto un nuovo blocco `"dynData": { ... }` che conterrà tutte le animazioni:

Il blocco definito nella vista `"background"` si chiama `"rotateSgv"`: è il primo blocco che trovi dentro `"dynData"`!

Questo blocco è semplice: la prima chiave, `"valueKey":`, serve a definire quale valore usare. in questo caso `"sgv"` è un "keyValue" che indica il valore della glicemia (nota che nella maggior parte dei casi il keyValue ha lo stesso nome della vista che mostra quell'informazione).

Per quanto riguarda il valore della glicemia, il dato minimo predefinito è 39 mgdl e il dato massimo è 400 mgdl (vedi [Valori delle chiavi di riferimento DynData](#cwf-reference-dyndata-key-values) più sotto per tutti i keyValue disponibili e i relativi valori min/max).

Nel blocco `"rotateSgv"` le due chiavi aggiuntive (`"minData":` e `"maxData":`) servono a impostare i dati minimo e massimo a 30 e 330. Con questi valori minimo e massimo possiamo usare direttamente il valore del dato (senza nessuna conversione) per ruotare lo sfondo in gradi. In questa situazione tutti i valori di glicemia sopra 330 mg/dL vengono limitati a 330, il limite superiore dell'immagine.

#### Gestione del grafico

Lo sfondo predefinito del grafico è trasparente, quindi per nascondere la scala della glicemia inclusa nell'immagine di sfondo dobbiamo inserire un'immagine di sfondo dedicata (questa immagine include le ombre generali del quadrante Steampunk). Il collegamento al file chartBackground.jpg si fa con la chiave `"background":`

Naturalmente, dimensioni e posizione della vista devono essere precise al pixel!

```text
"chart": {
    "width": 216,
    "height": 107,
    "topmargin": 280,
    "leftmargin": 80,
    "visibility": "visible",
    "background": "chartBackground"
},
```
(cwf-reference-avg-delta-management)=

#### Gestione di avg delta

Per gestire l'intervallo dinamico di avg delta usiamo le quattro viste freetext. freetext1 serve a gestire la scala dell'immagine, mentre da freetext2 a freetext4 servono a gestire la rotazione della lancetta in base alla scala.

**freetext1**

Come spiegato prima, le viste freetext stanno davanti al grafico e davanti allo sfondo, per questo abbiamo inserito aree trasparenti per vedere queste immagini (lato destro e lato inferiore dell'immagine)

Nota che la parte inferiore tolta da queste immagini è stata usata come sfondo del grafico, per avere un'integrazione perfetta.

```text
"freetext1": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDeltaBackground"
},
```
Per questa vista inseriamo il collegamento a un altro blocco `"dynData"` chiamato `avgDeltaBackground`. Questo blocco gestisce la scala di avgDelta in base al valore di avgDelta.

```text
"avgDeltaBackground": {
    "valueKey": "avg_delta",
    "minData": -20,
    "maxData": 20,
    "invalidImage": "steampunk_gauge_mgdl_5",
    "image1": "steampunk_gauge_mgdl_20",
    "image2": "steampunk_gauge_mgdl_20",
    "image3": "steampunk_gauge_mgdl_10",
    "image4": "steampunk_gauge_mgdl_5",
    "image5": "steampunk_gauge_mgdl_5",
    "image6": "steampunk_gauge_mgdl_10",
    "image7": "steampunk_gauge_mgdl_20",
    "image8": "steampunk_gauge_mgdl_20"
},
```
- `"valueKey":` crea il collegamento con il valore `"avg_delta"`
- minData e maxData limitano anche l'intervallo al valore massimo disponibile in questo quadrante (da -20 mg/dl a 20 mg/dl). Per chi usa mmol: tieni presente che in AAPS tutti i valori interni sono sempre in mg/dl.

Vediamo ora come gestire l'immagine di sfondo dinamica in base al valore.

`"invalidImage":` è la chiave che gestisce l'immagine da mostrare quando il dato non è valido (o manca). Qui colleghiamo l'immagine aggiuntiva inclusa nel file zip, con scala di 5 mg/dl

Poi useremo una serie di immagini, da `"image1":` a `"image8":`. Il numero di immagini fornite definisce il numero di passi tra `minData` e `maxData`.

- `image1` definisce l'immagine da mostrare quando avg_delta è uguale o vicino a `minData`, mentre l'immagine con il numero più alto (qui `image8`) definisce l'immagine da mostrare quando avg_delta è uguale o vicino a `maxData`
- tra -20 mgdl e 20 mgdl l'intervallo totale è di 40 mgdl; diviso per 8 (il numero di immagini fornite), avremo 8 passi da 5 mgdl
- Ora possiamo collegare le immagini di sfondo al valore di avg_delta, partendo dai valori più bassi: tra -20 e -15, e anche tra -15 e -10, usiamo `steampunk_gauge_mgdl_20` per la scala; poi tra -10 e -5 usiamo `steampunk_gauge_mgdl_10`, e così via fino a +15 e +20, dove usiamo di nuovo l'immagine di sfondo `steampunk_gauge_mgdl_20`

(cwf-reference-dynamic-rotation-management)=

**da freetext2 a freetext4**

Per queste viste combiniamo le immagini dinamiche e la funzione di rotazione spiegata prima:

```text
"freetext2": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta5",
    "rotationOffset": true
},
"freetext3": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta10",
    "rotationOffset": true
},
"freetext4": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta20",
    "rotationOffset": true
},
```
Qui ogni vista è dedicata a una scala specifica (quindi è collegata a un blocco dynData dedicato); noterai anche che la chiave `"rotationOffset":` è attivata per queste 3 viste. Ora guardiamo il primo blocco dynData:

```text
"avgDelta5": {
    "valueKey": "avg_delta",
    "minData": -20,
    "maxData": 20,
    "rotationOffset": {
        "minValue": -120,
        "maxValue": 120
    },
    "invalidImage": "null",
    "image1": "null",
    "image2": "null",
    "image3": "null",
    "image4": "steampunk_pointer",
    "image5": "steampunk_pointer",
    "image6": "null",
    "image7": "null",
    "image8": "null"
},
```
Anche se l'intervallo dinamico sarà usato solo tra -5 e +5 di avg_delta, è importante mantenere l'intervallo totale da -20 a +20 mgdl, per essere sicuri che la lancetta resti sincronizzata con lo sfondo quando la scala cambia. Per questo manteniamo lo stesso intervallo totale di `avgDeltaBackground` e lo stesso numero di passi (8 immagini).

Nota che sia `"invalidImage"` sia diverse chiavi `"imagexx"` hanno il valore `"null"` (potrebbe essere qualsiasi stringa che non esiste come nome di file nel file zip). Quando un nome di file non viene trovato, l'immagine di sfondo della vista è trasparente. Quindi l'impostazione fa sì che la lancetta sia visibile solo per i passi 4 e 5 (avg delta tra -5 mg/dl e +5 mg/dl) e non sia visibile fuori da questo intervallo.

Ora vediamo un nuovo blocco `"rotationOffset":` che contiene due chiavi, `"minValue":` e `"maxValue":`. Questi valori servono a convertire i dati interni (in mgdl) nell'angolo di rotazione che vogliamo ottenere.

- Il quadrante Steampunk è disegnato per avere al massimo una rotazione da -30 a 30 gradi per la lancetta. Quindi, in base alla scala (qui da -5 mg/dL a 5 mg/dL), vogliamo avere 30 gradi per questi valori. Poiché `minData` e `maxData` sono 4 volte più grandi, i corrispondenti minValue e maxValue sono 4 * 30 gradi, quindi -120 e +120 gradi. Ma per ogni rotazione sopra o sotto +-30 gradi la lancetta viene nascosta (nessuna immagine visibile), e la lancetta è visibile solo per valori tra -5 e +5 mg/dl... Ed è esattamente ciò che ci serve qui.

Gli altri blocchi dynData sono definiti nello stesso modo per regolare `"avgDelta10"` e `"avgDelta20"`

#### vista loop

nel quadrante Steampunk le frecce verde e rossa del loop (per lo stato) sono disattivate; anche questo si gestisce con un blocco dynData dedicato, associato alla vista loop.

```text
    "loopArrows": {
        "invalidImage": "greyArrows",
        "image1": "greenArrows",
        "image2": "redArrows"
    }
```
Poiché questo blocco è richiamato solo dalla vista loop, e il dato predefinito gestito da questa vista è l'informazione del loop, la chiave `"valueKey":` è facoltativa.

I valori predefiniti di `minData` e `maxData` per il loop sono 0 min e 28 min: quindi con due immagini, tutti i valori sotto i 14 min vengono mostrati con lo sfondo `image1` e tutti i valori sopra i 14 min con `image2`. 14 min è esattamente la soglia per passare dalla freccia verde alla freccia rossa.

In questo esempio i file `greyArrows`, `greenArrows` e `redArrows` non sono inclusi nel file zip, quindi queste frecce vengono semplicemente rimosse (invisibili), ma puoi usare questo blocco "così com'è" se vuoi personalizzare le frecce di stato con immagini di sfondo tue.

#### viste rig_battery e uploader_battery

Per finire la panoramica della funzione dynData, vediamo la gestione della batteria. L'idea qui è personalizzare il colore del testo in base al livello della batteria (da 0 a 100%)

```text
"uploader_battery": {
    "width": 60,
    "height": 28,
    "topmargin": 100,
    "leftmargin": 170,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 20,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#00000000",
    "dynData": "batteryIcons",
    "twinView": "rig_battery",
    "topOffsetTwinHidden": -13
},
"rig_battery": {
    "width": 60,
    "height": 28,
    "topmargin": 74,
    "leftmargin": 170,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 20,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#00000000",
    "dynData": "batteryIcons",
    "twinView": "uploader_battery",
    "topOffsetTwinHidden": 13
},
```
Qui vedi che entrambe le viste condividono lo stesso blocco `dynData`, chiamato `batteryIcons`. È possibile perché, per impostazione predefinita, il dato collegato è quello della vista (quindi, senza specificare una chiave `"valueKey":` nel blocco `batteryIcons`, verrà applicato il dato di `uploader_battery` o di `rig_battery`, a seconda della vista).

Nota che queste due viste usano anche la funzione TwinView spiegata [qui](#cwf-reference-twinview-feature).

Ora diamo un'occhiata al blocco dynData:

```text
"batteryIcons": {
    "invalidFontColor": "#00000000",
    "fontColor1": "#A00000",
    "fontColor2": "#000000",
    "fontColor3": "#000000",
    "fontColor4": "#000000",
    "fontColor5": "#000000"
},
```
Qui usiamo esattamente la stessa logica dell'immagine di sfondo dinamica, ma con chiavi dedicate (`"invalidFontColor"` e da `"fontColor1"` a `"fontColor5"`, per specificare 5 passi da 20% ciascuno).

- `"fontColor1"` (rosso scuro) viene usato per tutti i valori sotto il 20%, e il bianco per tutti i valori sopra questa soglia.
- Se vuoi abbassare la soglia a "sotto il 10%", devi solo aggiungere altre 5 chiavi da `"fontColor6"` a `"fontColor10"`, ma puoi anche regolare ogni colore se vuoi una variazione progressiva dal verde al giallo, all'arancione e al rosso...

(cwf-reference-dynpref-feature)=

### Funzione DynPref

Prima di leggere questo capitolo devi capire come funziona [dynData](#cwf-reference-dyndata-feature), perché DynPref è un uso avanzato di DynData: ora potrai regolare ogni blocco DynData in base alle preferenze scelte dall'utente:

Per illustrare la funzione DynPref useremo due esempi:

- Il quadrante Steampunk (uso semplice: includere nello stesso quadrante la versione mgdl e quella mmol; il quadrante passa automaticamente dall'una all'altra in base all'unità scelta in AAPS).
- Il quadrante AAPS V2 combinerà preferenze diverse per gestire il colore del testo e dello sfondo in base alle preferenze dark e match divider.

#### Uso semplice di dynPref nel quadrante Steampunk

In Steampunk abbiamo due serie di immagini in base alle unità: l'immagine `background`, che contiene la scala della glicemia e ruota in base al valore della glicemia. e `freeText1`, che contiene la scala dinamica in base al valore di avgDelta. Per avere un solo quadrante che mostri automaticamente le unità corrette, dobbiamo scegliere l'immagine in base all'unità selezionata.

Per farlo sostituiamo la chiave `dynData` con una chiave `dynPref` nel blocco della vista:

```text
 "background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "dynPref": "rotateSgv",
    "rotationOffset": true,
    "visibility": "visible"
},
```
L'uso delle chiavi `dynPref` è molto simile a quello delle chiavi `dynData` spiegate nel capitolo precedente

Ora guardiamo la fine del file json, dopo il blocco `dynData`:

```text
"dynData": {
    ...
},
"dynPref": {
    "rotateSgv": {
        "prefKey": "key_units",
        "true": {
            "valueKey": "sgv",
            "minData": 30,
            "maxData": 330,
            "invalidImage": "Background_mgdl",
            "image1": "Background_mgdl"
        },
        "false": {
            "valueKey": "sgv",
            "minData": 30,
            "maxData": 330,
            "invalidImage": "Background_mmol",
            "image1": "Background_mmol"
        }
    },
    ...
}
```
Vedi che la chiave dynpref definita nel blocco della vista `background` (`"dynPref": "rotateSgv"`) esiste nel blocco json `dynPref` inserito alla fine del file json:

Questo blocco deve contenere una chiave `"prefKey"` che definisce quale preferenza usare. In questo esempio la chiave `"key_units"` è collegata all'unità scelta in AAPS sul telefono, e il valore è `"true"` se l'unità scelta è mgdl, `"false"` se è mmol.

Poi trovi due blocchi json in formato "dynData", che vengono usati in base alla preferenza scelta

Nota che il nome di file "HardCoded" per l'immagine di sfondo è ora sostituito da un'immagine dinamica che sarà la stessa qualunque sia il valore della glicemia (file `Background_mgdl.png` se key_units è "true", `Background_mmol.png` se key_units è false), e includiamo anche una chiave `"invalidImage"` per avere sempre un'immagine di sfondo anche se dal telefono non è stato ricevuto nessun dato.

#### Combinare preferenze diverse in dynPref con AAPS V2

Il più delle volte, quando imposti una preferenza non vuoi ottenere un "comportamento dinamico" ma solo il risultato in base a ciò che selezioni; tuttavia in dynPref viene considerata una funzione dinamica...

- quando in `dynData` specifichi un blocco completo di parametri (con immagini, fontColor, Color, ...), con `dynPref` puoi combinare ogni parametro in base a una preferenza specifica.
- Qui vediamo come la preferenza match divider viene associata alla preferenza dark per mostrare, quando è attiva (true), testo bianco su sfondo nero nel quadrante scuro (parametro dark true) o testo nero su sfondo bianco nel quadrante chiaro (dark false)...

Guardiamo prima l'inizio del file json:

```text
"dynPrefColor": "prefColorDark",
"pointSize": 2,
"enableSecond": false,
"background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "visibility": "visible",
    "dynPref": "dark"
},
```
`"dynPrefColor": "prefColorDark"` indica il blocco dynPref di tutti i colori predefiniti esterni alle viste. Questi colori vengono regolati in base al parametro dark nel blocco `"prefColorDark"`:

E alla fine, nel blocco `dynPref`, trovi un blocco dynPref specifico per i colori predefiniti:

```text
"prefColorDark": {
    "prefKey": "key_dark",
    "true": {
        "highColor": "#FFFF00",
        "midColor": "#00FF00",
        "lowColor": "#FF0000",
        "lowBatColor": "#E53935",
        "carbColor": "#FB8C00",
        "basalBackgroundColor": "#0000FF",
        "basalCenterColor": "#64B5F6",
        "gridColor": "#FFFFFF"
    },
    "false": {
        "highColor": "#A0A000",
        "midColor": "#00A000",
        "lowColor": "#A00000",
        "lowBatColor": "#E53935",
        "carbColor": "#D07C00",
        "basalBackgroundColor": "#0000A0",
        "basalCenterColor": "#64B5F6",
        "gridColor": "#303030"
    }
}
```
La differenza tra questo blocco dynPref e gli altri blocchi dynPref standard usati per le viste è che qui non c'è un blocco dynData per ogni valore del parametro `"key_dark"`, ma solo l'elenco dei colori principali (`highColor`, `midColor` , ...)

Guardiamo ora gli elementi inclusi nel "divider banner" (nell'esempio qui sotto la vista `"basalRate"` collegata alla vista dynPref `"matchDivider"`):

```text
"basalRate": {
    "width": 90,
    "height": 32,
    "topmargin": 127,
    "leftmargin": 242,
    "rotation": 0,
    ...
    "leftOffsetTwinHidden": 33,
    "dynPref": "matchDivider"
},
```
Poi, nel blocco dynPref, vedi che il parametro Match divider (chiave `key_match_divider`) include i 2 blocchi "true" e "false", ma questi due blocchi servono solo a definire se la vista userà il dynBlock "dark" (quindi esattamente lo stesso colore di sfondo e di testo delle altre viste fuori dal banner) oppure il dynBlock "white", che imposta colori opposti per sfondo e testo...

```text
"matchDivider": {
    "prefKey": "key_match_divider",
    "true": {
        "dynPref": "dark"
    },
    "false": {
        "dynPref": "white"
    }
},
"dark": {
    "prefKey": "key_dark",
    "true": {
        "color1": "#000000",
        "fontColor1": "#FFFFFF"
    },
    "false": {
        "color1": "#FFFFFF",
        "fontColor1": "#000000"
    }
},
```
Nota che qui sei dentro un blocco "dynData": per definire un color o un fontColor userai un dynData (non indicato qui) e un solo passo (si usano `"color1"` e `'fontColor1'`)

- per tutti i parametri diversi da `image`, il "valore non valido" predefinito (se non è impostato in modo specifico con le chiavi `"invalidColor"` o `"invalidFontColor"`) sarà `"color1"` e `"fontColor1"`.



Poi vedremo un terzo esempio con le viste iob (`iob1` e `iob2`), in cui useremo un testo più piccolo per l'IOB dettagliato e un testo più grande per l'IOB totale:

```text
"iob1": {
    "width": 125,
    "height": 33,
    "topmargin": 168,
    "leftmargin": 275,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 19,
    ...
    "dynPref": "prefIob1"
},
"iob2": {
    "width": 125,
    "height": 33,
    "topmargin": 196,
    "leftmargin": 275,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 24,
    ...
    "leftOffsetTwinHidden": -10,
    "dynPref": "prefIob2"
},
```
Nelle impostazioni predefinite della vista vedrai la dimensione del testo (19 su `iob1` e 24 su `iob2`) e i due diversi blocchi `dynPref` che regolano la dimensione del testo (in base al parametro dell'IOB dettagliato) e i colori (in base al parametro dark)

```text
"prefIob1": {
    "prefKey": "key_show_detailed_iob",
    "true": {
        "dynPref": "dark",
        "textsize1": 24
    },
    "false": {
        "dynPref": "dark"
    }
},
"prefIob2": {
    "prefKey": "key_show_detailed_iob",
    "true": {
        "dynPref": "dark",
        "textsize1": 19
    },
    "false": {
        "dynPref": "dark"
    }
},
```
Qui vedi che, in base al parametro dell'IOB dettagliato (chiave `"key_show_detailed_iob"`), quando è "true" la dimensione del testo viene definita con un valore fisso più grande di quello predefinito (24 invece di 19): questo si fa con la funzione "step" di textsize, con un solo valore, quindi un solo passo... (nota che per tutti i parametri diversi dalle immagini, se invalidTextSize non è impostato, per i dati non validi si usa textsize1)

Poi il blocco dynPref "dark" viene usato per impostare color e fontColor

In questo esempio il blocco dynData usato per la vista iob1, se l'IOB dettagliato è attivo e dark è attivo, sarà:

```text
{
    "color1": "#000000",
    "fontColor1": "#FFFFFF",
    "textsize1": 24
},
```

Quindi il testo sarà bianco su sfondo nero e la dimensione 24 sostituirà la dimensione predefinita di 19 impostata nella vista

Il blocco dynData usato per la stessa vista iob1, se l'IOB dettagliato è disattivato e dark è disattivato, sarà:

```text
{
    "color1": "#FFFFFF",
    "fontColor1": "#000000"
},
```

Ora il testo sarà nero su sfondo bianco, con dimensione 19

#### Trucchi e consigli per dynPref

- Puoi combinare tutte le preferenze che vuoi, ma attenzione: il numero di blocchi da descrivere può crescere molto in fretta (in modo esponenziale): se concateni 3 parametri e vuoi definire tutte le situazioni, avrai 8 blocchi da descrivere, anche se ogni parametro ha solo 2 valori...
- Fai attenzione a non costruire "cicli infiniti" (per esempio se il blocco dynpref1 deve essere completato dal blocco dynpref2, che deve essere completato dal blocco dynpref1...). In questo caso i blocchi dynpref verranno considerati non validi...
- Non dimenticare di includere l'indice numerico dopo la chiave (quando usi ad esempio la chiave `"textsize"` in una vista, nel blocco di valori dynPref devi usare `"textsize1"`, perché è un formato "dynData", quindi collegato al valore con un solo passo in questo caso)
- Per ogni vista va impostata una sola chiave `"valueKey"`: quindi, se il blocco `dynData` finale è costruito da più blocchi `dynPref`, non inserire più chiavi `"valueKey"` (e i relativi `"minData"`, `"maxData"`, ...)

(cwf-reference-new-v2-features)=

### Novità in CustomWatchface V2 (AAPS V3.3.0 o superiore)

Nota che i quadranti che usano queste nuove funzioni o viste richiedono l'ultimo apk Wear creato dalla versione 3.3.0 di AAPS.

Se usi uno zip "v2" con un orologio che ha CustomWatchface V1, avrai informazioni mancanti o contenuti errati nella watchface.

CustomWatchface V2 include queste nuove funzioni:

- [Nuova vista Status](#cwf-reference-new-status-feature)
- [Nuova vista TempTarget](#cwf-reference-new-temp-target-feature)
- [Nuova vista Livello del serbatoio](#cwf-reference-new-reservoir-level-feature)
- [Nuova funzione di formattazione](#cwf-reference-new-formating-feature)
- [Mostrare i dati esterni per il Follower](#cwf-reference-show-external-datas) (fino a 3 serie di dati in un solo quadrante, per AAPS, AAPSCLIENT e AAPSCLIENT2)

(cwf-reference-new-status-feature)=

#### Nuova vista Status

La chiave di questa vista è `"status"` e il blocco associato è incluso automaticamente nel modello esportato dall'apk Wear "Custom Watchface V2" (creato dalla versione 3.3.0 di AAPS o superiore)

Questa vista era inclusa nei quadranti precedenti AAPS (NoChart), AAPS (BigChart) e AAPS (Large) e contiene un valore di testo (creato nell'apk Wear).

Queste watchface precedenti sono state rimosse e sostituite da 3 nuove watchface personalizzate in AAPS 3.3.0.

- l'informazione minima è il valore IOB (sempre visibile, qualunque sia il parametro IOB nell'orologio)
- poi ci sono i valori IOB dettagliati (BolusIOB|BasalIOB) se attivati nelle preferenze
- e il valore BGI (anche questo se attivato nelle preferenze)

Questa vista `"status"` è associata alla chiave `"key_show_loop_status"` (in dynPref) per gestire la visibilità.

Questa vista si poteva gestire in V1 con le viste esistenti `"iob1"`, `"iob2"` e `"bgi"`, ma servivano impostazioni dynPref complesse per gestire la spaziatura di ogni informazione in base alle diverse impostazioni scelte sull'orologio.

(cwf-reference-new-temp-target-feature)=

#### Nuova vista TempTarget

La chiave di questa vista è `"tempTarget"` e il blocco associato è incluso automaticamente nel modello esportato dall'apk Wear "Custom Watchface V2" (creato dalla versione 3.3.0 di AAPS o superiore).

Mostra nel quadrante:

- Target del profilo (valore singolo o valori target min-max) (colore predefinito bianco)
- Target corretto dal loop (colore predefinito verde)
- Target Temporaneo definito dall'utente (colore predefinito giallo)

Questa vista `"tempTarget"` è associata alla chiave `"key_show_temp_target"` (in dynPref) per gestire la visibilità.

La chiave DynData (associata all'informazione sul colore) è `"tempTarget"` (la chiave DynData predefinita associata alla vista TempTarget)

Il valore DynData è uguale a:

- 0 (Target del profilo),
- 1 (Target del loop) oppure
- 2 (Target Temporaneo dell'utente)

Nota che questa vista è disponibile anche per i dati esterni (vedi [più sotto](#cwf-reference-show-external-datas)) con le chiavi `"tempTarget_Ext1"` e `"tempTarget_Ext2"` (View e DynData)

(cwf-reference-new-reservoir-level-feature)=

#### Nuova vista Livello del serbatoio

La chiave di questa vista è `"reservoir"` e il blocco associato è incluso automaticamente nel modello esportato dall'apk Wear "Custom Watchface V2" (creato dalla versione 3.3.0 di AAPS o superiore).

Questa vista mostra il livello del serbatoio (in `U`) con colore predefinito bianco, giallo se è al livello di avviso, rosso se è al livello urgente

Questa vista `"reservoir"` è associata alla chiave `"key_show_reservoir_level"` (in dynPref) per gestire la visibilità.

Le chiavi DynData associate al livello del serbatoio sono:

-  `"reservoir"`  (chiave DynData predefinita associata alla vista Livello del serbatoio), associata al livello di insulina in `U`
  - Il valore minimo è 0,0 U
  - Il valore massimo è 500,0 U
-  `"reservoirLevel"`
  - 0 (livello standard, colore bianco per impostazione predefinita)
  - 1 (livello di avviso, colore giallo per impostazione predefinita)
  - 2 (livello urgente, colore rosso per impostazione predefinita)

Nota che questa vista è disponibile anche per i dati esterni (vedi [più sotto](#cwf-reference-show-external-datas)) con le chiavi `"reservoir_Ext1"`, `"reservoir_Ext2"`, `"reservoirLevel_Ext1"` e `"reservoirLevel_Ext2"` (View e DynData).

(cwf-reference-new-formating-feature)=

#### Nuova funzione di formattazione per DynData o DynPref

Ora puoi gestire una formattazione personalizzata dei valori grezzi ricevuti dall'orologio e inclusi nella [tabella dei valori delle chiavi dyndata](#cwf-reference-dyndata-key-values) più sotto.

Per illustrare come funziona questa funzione, prendiamo come esempio il quadrante AAPS (Large) e guardiamo i risultati in base al valore "tempo trascorso" e alla nuova vista "status", visibile o no:

![AAPS (Large)](../images/CustomWatchface_6.jpg)

- Nel primo screenshot a sinistra la vista status è visibile (con IOB, IOB dettagliato e BGI), quindi per mostrare il timestamp è disponibile solo 1/3 della riga (informazione molto compatta con `1'`, e per la batteria dell'uploader `U: 55%`)
- Nel secondo screenshot la vista `status` è stata nascosta nei parametri dell'orologio, quindi hai molto spazio per mostrare l'etichetta completa del timestamp e della batteria dell'uploader (`1 minute ago` e `Uploader : 55%`)
- Nel terzo screenshot a destra le impostazioni dell'orologio sono esattamente le stesse, ma ora il timestamp è cambiato e si trova sopra "1". ora il quadrante personalizzato può mostrare l'etichetta aggiornata con la gestione del plurale (`2 minutes ago`)

Qui sotto non spiego come sono gestite tutte le viste nel file zip (il posizionamento di ogni vista in base alle diverse impostazioni), ma mi concentro solo sul modo in cui gestiamo la funzione di formattazione e il relativo valore dinamico nel quadrante AAPS (Large).



**Questa funzione richiede un "blocco dinamico"** (può essere un blocco `dynData` o un blocco `dynPref`)

- Per il quadrante AAPS (Large) volevamo regolare il formato in base ai parametri (formato breve o lungo in base alla visibilità della vista `status`), quindi abbiamo usato un blocco `dynPref`.

Iniziamo dalle viste:

```text
"uploader_battery": {
    "width": 200,
    "height": 50,
    "topmargin": 175,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 25,
    "gravity": "center",
    "font": "roboto_condensed_light",
    "fontStyle": "normal",
    "dynPref": "uploader",
    "dynValue": false,
    "fontColor": "#BDBDBD"
},

"timestamp": {
    "width": 200,
    "height": 50,
    "topmargin": 175,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 25,
    "gravity": "center",
    "font": "roboto_condensed_light",
    "fontStyle": "normal",
    "dynPref": "timestamp",
    "dynValue": false,
    "fontColor": "#FFFFFF"
},
```
qui la chiave più importante è `"dynValue"`: la sua presenza attiva la gestione dinamica del valore grezzo. il valore booleano che la segue (true o false) definisce se il valore deve essere "convertito o no"

- `false`: il valore grezzo viene usato così com'è, senza limiti né conversioni
- `true`: il valore grezzo viene convertito (usando le chiavi `minData` e `maxData` nel blocco dynData e i valori `minValue` e `maxValue` definiti in dynData)

Per questo quadrante i valori grezzi sono usati senza nessuna conversione, quindi per entrambe le viste la chiave `"dynValue"` è stata impostata su `false`.



Ora guardiamo il blocco `"uploader"` definito in `"dynPref"`:

```text
"uploader": {
    "prefKey": "key_show_loop_status",
    "true": {
        "dynPref": "uploader_true_ago",
        "invalidTextvalue": "U: --",
        "textvalue1": "U: %.0f%%"
    },
    "false": {
        "dynPref": "uploader_false_ago",
        "invalidTextvalue": "Uploader: --",
        "textvalue1": "Uploader: %.0f%%"
    }
},
```
Per impostazione predefinita la vista `"uploader_battery"` è collegata a `"uploader_battery"`, quindi non serve aggiungere una riga esplicita con

`"valueKey": "uploader_battery"` (valore minimo 0, valore massimo 100, e il valore grezzo è la percentuale della batteria del telefono)

La stringa di formato è inclusa nella chiave `"textvalue1"` (le chiavi `"textvalue1"`, `"textvalue2"`, ecc. sono collegate alla chiave `"textvalue"` che può essere inclusa nel blocco `view`)

- La chiave `"textvalue"` può essere usata con le informazioni di formato nel blocco della vista (in questo caso il formato sarà statico, qualunque siano il valore o le impostazioni)
- Se vuoi modificare le informazioni di formattazione in base alle impostazioni o ai valori, puoi applicare tutta la funzione dynData. Le chiavi dedicate sono la chiave `"invalidTextValue"` (senza "informazioni di formattazione", perché il valore non è valido) e `"textvalue1"`, `"textvalue2"`... (e tanti valori quanti sono i passi che vuoi gestire tra minData e maxData)
- le chiavi `"dynPref"` aggiuntive servono a definire altri blocchi per variare la posizione e il colore in base alle viste visibili e alle impostazioni dark e matchDivider

Per quanto riguarda la stringa di formato, la sintassi è questa: `%[flags][width][.precision]f`

- `%` è l'inizio di un formato, `f` è la fine e va usato per la conversione di valori Double.
  - Nota che se vuoi usare il carattere `%` nella tua stringa, devi usare `%%` per indicare che non è una stringa di formato ma il carattere della percentuale.
- `[flag]` è facoltativo; di solito può essere `+` se vuoi sempre un segno prima del numero, oppure `(` se vuoi i valori negativi tra parentesi
- `[width]`  è facoltativo e definisce il numero minimo di caratteri da scrivere nell'output
- `[.precision]` serve a definire il numero di cifre dopo la virgola (il separatore decimale).
  - Nota che i valori sono di tipo Double, quindi è saggio impostare sempre una precisione (per evitare un sacco di cifre dopo la virgola dovute alla precisione di kotlin)

Quindi nell'esempio qui sopra `%.0f` mostra il valore Double come numero intero



Guardiamo ora il blocco dynPref di timestamp, per gestire il plurale:

```text
"timestamp": {
    "prefKey": "key_show_loop_status",
    "true": {
        "dynPref": "timestamp_true_uploader",
        "invalidTextvalue": "U: --",
        "textvalue1": "%.0f'"
    },
    "false": {
        "dynPref": "timestamp_false_uploader",
        "minData": 0,
        "maxData": 3,
        "invalidTextvalue": "-- minute ago",
        "textvalue1": "%.0f minute ago",
        "textvalue2": "%.0f minutes ago"
    }
},
```
- qui, se la vista `status` è visibile (quindi la chiave `"key_show_loop_status"` è `true`), si usa un solo formato (`"textvalue1"`), con `'`  come "unità"
- se la vista `status` è nascosta, vengono usati 2 formati diversi: uno per 0 o 1, al singolare, e un altro per i valori da 2 in su, al plurale
  - `"minData"` e `"maxData"` servono a definire l'intervallo e ad assicurarsi che il passaggio da singolare a plurale avvenga tra i valori 1 e 2
  - Nota che `"maxData"` (numero intero) è stato impostato a 3 e non a 2, solo perché il dato Double gestito dal sistema non è un intero: un valore appena sopra o appena sotto 1 può avere il formato singolare o plurale anche se, arrotondato a intero, il valore è 1.

- Per la vista `timestamp` è importante impostare la chiave `"dynValue"` su `false`; altrimenti, a causa della formattazione (singolare/plurale), tutti i valori sopra 3 verrebbero limitati a `3 minutes ago` con la conversione che usa `maxData`...



**Commento aggiuntivo sulla funzione di formattazione**

- tieni presente che gli unici valori dinamici disponibili sono quelli elencati [qui](#cwf-reference-dyndata-key-values)
- Tutti i valori della `BG` sono in unità mgdl; se vuoi usare la funzione di formattazione per mostrare i valori in mmol, devi gestire tu la conversione da mgdl a mmol. In un blocco `dynData` o `dynPref`, la chiave da usare per dare un nome al blocco che contiene `"minValue"` e `"maxValue"` per la conversione dei valori deve chiamarsi `"dynValue": { ...  }`. (vedi [Chiavi DynData](#cwf-reference-dyndata-keys))
- Se in una vista vuoi usare una stringa di formato statica, con la chiave `"textvalue"` per definire il formato e la chiave `"dynValue"` per definire l'uso del valore dinamico, devi usare anche un blocco `"dynData"` o `"dynPref"` (anche vuoto), per poter usare la funzione di formattazione.
- `"textvalue1"`, `"textvalue2"` fino a textvalue*n* si possono usare senza la funzione di formattazione per sostituire un passo del valore double con un'etichetta di testo dedicata (per esempio con il valore di chiave `"day_name"` e sette passi per definire il nome personalizzato dei giorni della settimana, ... )

- Per la documentazione completa puoi vedere [Class Formatter](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html)

(cwf-reference-show-external-datas)=

#### Mostrare i dati esterni per il Follower

Custom Watchface ora può mostrare sullo stesso quadrante fino a 3 serie di dati: AAPS, AAPSCLIENT e AAPSCLIENT2

Per usare questa funzione devi:

- avere installate sul telefono almeno 2 delle 3 app seguenti (AAPS, AAPSCLIENT, AAPSCLIENT2)
- attivare Broadcast data in AAPSCLIENT e/o AAPSCLIENT2, per trasmettere i dati all'app principale usata per la sincronizzazione con CustomWatchface (AAPS o AAPSCLIENT)
- Usa un CustomWatchface che implementa viste con chiavi che includono `_Ext1` o `_Ext2` (vedi [Riferimento a chiavi e valori delle chiavi](#cwf-reference-key-and-keyvalue-reference) più sotto)

Nota che se l'app principale sul telefono è AAPSCLIENT e l'app secondaria che trasmette i dati è AAPSCLIENT2, devi attivare il parametro `Cambia dati esterni in Watchface` nei parametri dedicati di Custom Watchface, se usi un quadrante che usa le viste standard e le viste aggiuntive Ext1 (Ext1 è collegata ad AAPSCLIENT ed Ext2 è collegata ad AAPSCLIENT2)

Inoltre sono state aggiunte tre nuove viste (`"patient_name"`, `"patient_name_Ext1"` e `"patient_name_Ext2"` *) per includere automaticamente nella watchface il nome del paziente (impostato nelle preferenze di AAPS) (vedi l'esempio qui sotto)

![CustomWatchface_7](../images/CustomWatchface_7.png)

(cwf-reference-key-and-keyvalue-reference)=

## Riferimento a chiavi e valori delle chiavi

(cwf-reference-list-of-metadata-keys)=

### Elenco delle chiavi Metadata

(cwf-reference-list-of-standard-metadata-keys)=

#### Elenco delle chiavi Metadata con informazioni standard

| Chiave             | Commento                                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `"name"`           | Nome del quadrante personalizzato                                                                                              |
| `"author"`         | Nome o pseudonimo dell'autore o degli autori                                                                                   |
| `"created_at"`     | Data di creazione (o di aggiornamento): attenzione, `/` è un carattere speciale, quindi se lo usi per la data metti prima `\` |
| `"cwf_version"`    | Plugin Watchface compatibile con il design del tuo quadrante                                                                   |
| `"author_version"` | L'autore può indicare qui la versione del suo quadrante                                                                        |
| `"comment"`        | Testo libero che si può usare per dare informazioni o indicare limiti del quadrante attuale                                    |

(cwf-reference-preference-keys)=

#### Chiavi delle preferenze

| Chiave                        | Valore predefinito e commento                                                                                                                                                                                                                                                                 |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"key_show_detailed_iob"`     | true blocca i dati IOB dettagliati sulla vista `iob2`, e allora `iob1` (se visibile e non sostituita da un'icona) mostrerà l'IOB totale.<br />false blocca l'IOB totale sulla vista `iob2`. si può usare se la larghezza di `iob2` è troppo piccola per mostrare bene l'IOB dettagliato |
| `"key_show_detailed_delta"`   | false (solo se il design non è compatibile con la larghezza del delta dettagliato per le viste `delta` e `avg_delta`)                                                                                                                                                                         |
| `"key_show_bgi"`              | true se il tuo design richiede l'informazione `bgi`                                                                                                                                                                                                                                           |
| `"key_show_iob"`              | true se il tuo design richiede le viste `iob1` o `iob2`                                                                                                                                                                                                                                       |
| `"key_show_cob"`              | true se il tuo design richiede le viste `cob1` o `cob2`                                                                                                                                                                                                                                       |
| `"key_show_delta"`            | true se il tuo design richiede l'informazione `delta`                                                                                                                                                                                                                                         |
| `"key_show_avg_delta"`        | true se il tuo design richiede l'informazione `avg_delta`                                                                                                                                                                                                                                     |
| `"key_show_temp_target"`      | true se il tuo design richiede l'informazione `tempTarget`                                                                                                                                                                                                                                    |
| `"key_show_reservoir_level"`  | true se il tuo design richiede l'informazione `reservoir`                                                                                                                                                                                                                                     |
| `"key_show_uploader_battery"` | true se il tuo design richiede l'informazione `uploader_battery` (batteria del telefono)                                                                                                                                                                                                      |
| `"key_show_rig_battery"`      | true se il tuo design richiede l'informazione `rig_battery`                                                                                                                                                                                                                                   |
| `"key_show_temp_basal"`       | true se il tuo design richiede l'informazione `basalRate`                                                                                                                                                                                                                                     |
| `"key_show_direction"`        | true se il tuo design richiede l'informazione `direction` (frecce di variazione della glicemia)                                                                                                                                                                                               |
| `"key_show_ago"`              | true se il tuo design richiede l'informazione `timestamp` (minuti trascorsi dall'ultima glicemia ricevuta)                                                                                                                                                                                    |
| `"key_show_bg"`               | true se il tuo design richiede l'informazione `sgv` (valore della glicemia)                                                                                                                                                                                                                   |
| `"key_show_loop_status"`      | true se il tuo design richiede l'informazione `loop` (stato del loop e tempo trascorso)                                                                                                                                                                                                       |
| `"key_show_week_number"`      | true se il tuo design richiede l'informazione `week_number`                                                                                                                                                                                                                                   |
| `"key_show_date"`             | true se il tuo design richiede le informazioni `Date`, `Month` o `Day of the week`                                                                                                                                                                                                            |

#### Chiavi interne

| Chiave                | Commento                                                                                                                                                                                                             |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"filename"`          | Questa chiave viene creata (o aggiornata) automaticamente quando il quadrante viene caricato e contiene il nome del file zip locale nella cartella exports                                                           |
| `"cwf_authorization"` | questa chiave viene creata (quando il quadrante viene caricato) e aggiornata ogni volta che cambia la preferenza di autorizzazione nelle impostazioni di Wear; serve a sincronizzare l'autorizzazione con l'orologio |

(cwf-reference-list-of-general-parameters)=

### Elenco dei parametri generali

| Chiave                   | Commento                                                                                                                                                                                                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"highColor"`            | `"#FFFF00"`(predefinito Giallo): colore del valore della glicemia, delle frecce di tendenza e del valore della glicemia nel grafico se la glicemia è sopra il limite superiore (Iperglicemia)                                                                            |
| `"midColor"`             | `"#00FF00"`(predefinito Verde): colore del valore della glicemia, delle frecce di tendenza e del valore della glicemia nel grafico se la glicemia è nell'intervallo                                                                                                      |
| `"lowColor"`             | `"#FF0000"`(predefinito Rosso): colore del valore della glicemia, delle frecce di tendenza e del valore della glicemia nel grafico se la glicemia è sotto il limite inferiore (Ipoglicemia)                                                                              |
| `"lowBatColor"`          | `"#E53935"`(predefinito rosso scuro): colore di `uploader_battery` quando il valore è basso (sotto il 30%)                                                                                                                                                               |
| `"carbColor"`            | `"#FB8C00"`(predefinito Arancione): colore dei punti dei CHO nel grafico                                                                                                                                                                                                 |
| `"basalBackgroundColor"` | `"#0000FF"`(predefinito Blu scuro): colore della curva TBR nel grafico                                                                                                                                                                                                   |
| `"basalCenterColor"`     | `"#64B5F6"`(predefinito Azzurro): colore dei punti di Bolo o SMB nel grafico                                                                                                                                                                                             |
| `"gridColor"`            | `"#FFFFFF"`(predefinito Bianco): colore delle linee e del testo della scala nel grafico                                                                                                                                                                                  |
| `"pointSize"`            | 2 (predefinito): dimensione dei punti nel grafico (1 per punti piccoli, 2 per punti grandi)                                                                                                                                                                              |
| `"enableSecond"`         | false (predefinito): indica se il quadrante gestirà i secondi o no nelle viste `time`, `second` o `second_hand`. è importante che la visibilità delle viste e questa impostazione generale siano coerenti: questa impostazione permette di aggiornare l'ora ogni secondo |
| `"dayNameFormat"`        | "E" (predefinito): da "E" a "EEEE" indica il formato del nome del giorno (numero, nome breve, nome completo)                                                                                                                                                             |
| `"monthFormat"`          | "MMM" (predefinito): da "M" a "MMMM" indica il formato del mese (numero, nome breve, nome completo)                                                                                                                                                                      |

(cwf-reference-list-of-hardcoded-resource-files)=

### Elenco dei file di risorse predefiniti (HardCoded)

Per la maggior parte delle immagini, i suffissi High e Low permettono di regolare l'immagine in base al livello della glicemia (nell'intervallo, Iperglicemia o Ipoglicemia)

| Nomi dei file                                                   | Commento                                                                                                                                                                                                                |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CustomWatchface                                                 | Immagine mostrata per la selezione del quadrante e nel plugin Wear                                                                                                                                                      |
| Background,<br />BackgroundHigh,<br />BackgroundLow | nessuna (predefinito nero): immagine di sfondo. lo sfondo è sempre visibile e il colore predefinito è nero se non viene fornita nessuna immagine. Il colore può essere modificato per adattarlo al design del quadrante |
| CoverChart,<br />CoverChartHigh,<br />CoverChartLow | nessuna (predefinito): immagine davanti al grafico (deve esserci trasparenza per vedere il grafico dietro). Si può usare per limitare i bordi del grafico                                                               |
| CoverPlate,<br />CoverPlateHigh,<br />CoverPlateLow | semplice quadrante (predefinito): immagine davanti a tutti i valori di testo. la trasparenza è obbligatoria per vedere tutti i valori che stanno dietro                                                                 |
| HourHand,<br />HourHandHigh,<br />HourHandLow       | hour_hand (predefinito): immagine della lancetta delle ore. viene fornita un'immagine predefinita, che si può colorare per adattarla al design analogico. Nota che l'asse di rotazione sarà il centro dell'immagine     |
| MinuteHand,<br />MinuteHandHigh,<br />MinuteHandLow | minute_hand (predefinito): immagine della lancetta dei minuti. viene fornita un'immagine predefinita, che si può colorare per adattarla al design analogico. Nota che l'asse di rotazione sarà il centro dell'immagine  |
| SecondHand,<br />SecondHandHigh,<br />SecondHandLow | second_hand (predefinito): immagine della lancetta dei secondi. viene fornita un'immagine predefinita, che si può colorare per adattarla al design analogico. Nota che l'asse di rotazione sarà il centro dell'immagine |
| ArrowNone                                                       | ?? (predefinito): immagine mostrata quando non c'è nessuna freccia valida.                                                                                                                                              |
| ArrowDoubleUp                                                   | ↑↑ (predefinito): immagine della doppia freccia in su                                                                                                                                                                   |
| ArrowSingleUp                                                   | ↑ (predefinito): immagine della freccia singola in su                                                                                                                                                                   |
| Arrow45Up                                                       | ↗ (predefinito): immagine della freccia a quarantacinque gradi in su                                                                                                                                                    |
| ArrowFlat                                                       | → (predefinito): immagine della freccia orizzontale                                                                                                                                                                     |
| Arrow45Down                                                     | ↘ (predefinito): immagine della freccia a quarantacinque gradi in giù                                                                                                                                                   |
| ArrowSingleDown                                                 | ↓ (predefinito): immagine della freccia singola in giù                                                                                                                                                                  |
| ArrowDoubleDown                                                 | ↓↓ (predefinito): immagine della doppia freccia in giù                                                                                                                                                                  |

Per ognuno dei nomi di file qui sopra, l'estensione può essere `.jpg`, `.png` o `.svg`. Ma attenzione: `.jpg` non gestisce la trasparenza (quindi la maggior parte dei file dovrebbe essere .png o .svg, per non nascondere le viste che stanno dietro...)

(cwf-reference-list-of-view-keys)=

### Elenco delle chiavi View

Questo elenco è ordinato dallo sfondo al primo piano. È molto importante conoscere questo ordine quando organizzi il tuo quadrante, perché alcune immagini o testi possono essere nascosti da altre immagini.

Nota: tutte le chiavi che contengono `_Ext1` o `_Ext2` alla fine sono nuove e dedicate ai quadranti multiutente.

| Chiave                                                                                 | Tipo di vista        | Dato collegato                                                                                                                                                           | Chiave DynData                                                                                                                                   |
| -------------------------------------------------------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"background"`                                                                         | Image View           |                                                                                                                                                                          |                                                                                                                                                  |
| `"chart"`                                                                              | Chart View specifica | Curve grafiche                                                                                                                                                           |                                                                                                                                                  |
| `"cover_chart"`                                                                        | Image View           |                                                                                                                                                                          |                                                                                                                                                  |
| `"freetext1"`                                                                          | Text View            |                                                                                                                                                                          |                                                                                                                                                  |
| `"freetext2"`                                                                          | Text View            |                                                                                                                                                                          |                                                                                                                                                  |
| `"freetext3"`                                                                          | Text View            |                                                                                                                                                                          |                                                                                                                                                  |
| `"freetext4"`                                                                          | Text View            |                                                                                                                                                                          |                                                                                                                                                  |
| `"patient_name"` *<br/>`"patient_name_Ext1"` *<br/>`"patient_name_Ext2"` * | Text View            | Nome del Paziente                                                                                                                                                        |                                                                                                                                                  |
| `"iob1"`<br/>`"iob1_Ext1"` *<br/>`"iob1_Ext2"` *                           | Text View            | etichetta IOB o IOB totale                                                                                                                                               |                                                                                                                                                  |
| `"iob2"`<br/>`"iob2_Ext1"` *<br/>`"iob2_Ext2"` *                           | Text View            | IOB totale o IOB dettagliato                                                                                                                                             |                                                                                                                                                  |
| `"cob1"`<br/>`"cob1_Ext1"` *<br/>`"cob1_Ext2"` *                           | Text View            | Etichetta dei CHO                                                                                                                                                        |                                                                                                                                                  |
| `"cob2"`<br/>`"cob2_Ext1"` *<br/>`"cob2_Ext2"` *                           | Text View            | Valore dei CHO attivi (COB)                                                                                                                                              |                                                                                                                                                  |
| `"delta"`<br/>`"delta_Ext1"` *<br/>`"delta_Ext2"` *                        | Text View            | Delta breve (5 min)                                                                                                                                                      | delta<br/>delta_Ext1<br/>delta_Ext2                                                                                                  |
| `"avg_delta"`<br/>`"avg_delta_Ext1"` *<br/>`"avg_delta_Ext2"` *            | Text View            | Delta medio (15 min)                                                                                                                                                     | avg_delta<br/>avg_delta_Ext1<br/>avg_delta_Ext2                                                                                  |
| `"tempTarget"`*<br/>`"tempTarget_Ext1"` *<br/>`"tempTarget_Ext2"` *        | Text View            | Target glicemico (valore singolo o valori target min - max)                                                                                                              | tempTarget<br/>tempTarget_Ext1<br/>tempTarget_Ext2                                                                                   |
| `"reservoir"`*<br/>`"reservoir_Ext1"` *<br/>`"reservoir_Ext2"` *           | Text View            | Livello del serbatoio                                                                                                                                                    | reservoir<br/>reservoirLevel<br/>reservoir_Ext1<br/>reservoirLevel_Ext1<br/>reservoir_Ext2<br/>reservoirLevel_Ext2 |
| `"uploader_battery"`                                                                   | Text View            | livello della batteria del telefono (%)                                                                                                                                  | uploader_battery                                                                                                                                 |
| `"rig_battery"`<br/>`"rig_battery_Ext1"` *<br/>`"rig_battery_Ext2"` *      | Text View            | livello della batteria del rig (%)                                                                                                                                       | rig_battery<br/>rig_battery_Ext1<br/>rig_battery_Ext2                                                                            |
| `"basalRate"`<br/>`"basalRate_Ext1"` *<br/>`"basalRate_Ext2"` *            | Text View            | % o valore assoluto                                                                                                                                                      |                                                                                                                                                  |
| `"bgi"`<br/>`"bgi_Ext1"` *<br/>`"bgi_Ext2"` *                              | Text View            | mg/dl/(5 min) o mmol/(5 min)                                                                                                                                             |                                                                                                                                                  |
| `"status"` *<br/>`"status_Ext1"` *<br/>`"status_Ext2"` *                   | Text View            | Sintesi di IOB (qualunque sia l'impostazione IOB nell'orologio), IOB dettagliato (in base all'impostazione nell'orologio) e BGI (in base all'impostazione nell'orologio) |                                                                                                                                                  |
| `"time"`                                                                               | Text View            | HH:MM o HH:MM:SS                                                                                                                                                         |                                                                                                                                                  |
| `"hour"`                                                                               | Text View            | HH                                                                                                                                                                       |                                                                                                                                                  |
| `"minute"`                                                                             | Text View            | MM                                                                                                                                                                       |                                                                                                                                                  |
| `"second"`                                                                             | Text View            | SS                                                                                                                                                                       |                                                                                                                                                  |
| `"timePeriod"`                                                                         | Text View            | AM o PM                                                                                                                                                                  |                                                                                                                                                  |
| `"day_name"`                                                                           | Text View            | nome del giorno (vedi dayNameFormat)                                                                                                                                     | day_name                                                                                                                                         |
| `"day"`                                                                                | Text View            | data DD                                                                                                                                                                  | day                                                                                                                                              |
| `"week_number"`                                                                        | Text View            | (WW) numero della settimana                                                                                                                                              | week_number                                                                                                                                      |
| `"month"`                                                                              | Text View            | nome del mese (vedi monthFormat)                                                                                                                                         |                                                                                                                                                  |
| `"loop"`<br/>`"loop_Ext1"` *<br/>`"loop_Ext2"` *                           | Text View            | minuti trascorsi dall'ultima esecuzione e stato (frecce colorate sullo sfondo); le frecce colorate si possono regolare con DynData                                       | loop                                                                                                                                             |
| `"direction"`<br/>`"direction_Ext1"` *<br/>`"direction_Ext2"` *            | Image View           | TrendArrows                                                                                                                                                              | direction                                                                                                                                        |
| `"timestamp"`<br/>`"timestamp_Ext1"` *<br/>`"timestamp_Ext2"` *            | Text View            | numero intero (minuti trascorsi)                                                                                                                                         | timestamp                                                                                                                                        |
| `"sgv"`<br/>`"sgv_Ext1"` *<br/>`"sgv_Ext2"` *                              | Text View            | valore sgv (mg/dl o mmol)                                                                                                                                                | sgv<br />sgvLevel<br/>sgv_Ext1<br />sgvLevel_Ext1<br/>sgv_Ext2<br />sgvLevel_Ext2                                  |
| `"cover_plate"`                                                                        | Image View           |                                                                                                                                                                          |                                                                                                                                                  |
| `"hour_hand"`                                                                          | Image View           |                                                                                                                                                                          |                                                                                                                                                  |
| `"minute_hand"`                                                                        | Image View           |                                                                                                                                                                          |                                                                                                                                                  |
| `"second_hand"`                                                                        | Image View           |                                                                                                                                                                          |                                                                                                                                                  |

**Vista aggiunta in Custom Watchface V2.0 o superiore (disponibile con l'apk Wear di AAPS 3.3.0 o superiore)*

(cwf-reference-list-of-json-keys)=

### Elenco delle chiavi Json

(cwf-reference-common-keys)=

#### Chiavi comuni

 che si possono usare su tutti i tipi di vista (Text View, Image View, Chart View)

| Chiave                   | tipo    | commento / valore                                                                                                                                                                                              |
| ------------------------ | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"width"`                | int     | larghezza della vista in pixel                                                                                                                                                                                 |
| `"height"`               | int     | altezza della vista in pixel                                                                                                                                                                                   |
| `"topmargin"`            | int     | margine superiore in pixel                                                                                                                                                                                     |
| `"leftmargin"`           | int     | margine sinistro in pixel                                                                                                                                                                                      |
| `"rotation"`             | int     | angolo di rotazione in gradi                                                                                                                                                                                   |
| `"visibility"`           | string  | vedi la tabella dei valori delle chiavi                                                                                                                                                                        |
| `"dynData"`              | string  | nome del blocco chiave che specifica i dati dinamici da collegare e l'animazione associata (colori, immagine, spostamento, rotazione)<br />`"dynData": "customName",` (vedi sotto )                      |
| `"leftOffset"`           | boolean | inserisci questa chiave con valore true per attivare lo spostamento orizzontale (valore positivo o negativo) in base al valore di dynData                                                                      |
| `"topOffset"`            | boolean | inserisci questa chiave con valore true per attivare lo spostamento verticale (valore positivo o negativo) in base al valore di dynData                                                                        |
| `"rotationOffset"`       | boolean | inserisci questa chiave con valore true per attivare la rotazione (valore positivo o negativo) in base al valore di dynData                                                                                    |
| `"twinView"`             | string  | chiave dell'altra vista (in genere anche l'altra vista contiene il parametro twinView con la chiave di questa vista)                                                                                           |
| `"topOffsetTwinHidden"`  | int     | numero di pixel di cui spostare in verticale la posizione della vista se la twin view è nascosta (valore positivo o negativo)<br />topOffsetTwinHidden = (topOffset twinView - topOffset thisView)/2     |
| `"leftOffsetTwinHidden"` | int     | numero di pixel di cui spostare in orizzontale la posizione della vista se la twin view è nascosta (valore positivo o negativo)<br />leftOffsetTwinHidden= (leftOffset twinView - leftOffset thisView)/2 |
| `"dynPref"`              | string  | nome del blocco chiave che specifica le preferenze dinamiche da collegare e l'animazione associata (colori, immagine, spostamento, rotazione)<br />`"dynPref": "customName",` (vedi sotto )              |

(cwf-reference-textview-keys)=

#### Chiavi di TextView

| Chiave         | tipo    | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"textsize"`   | int     | dimensione del font in pixel (tieni presente che il font può includere margini sopra e sotto, quindi la dimensione reale del testo in genere sarà più piccola del numero di pixel impostato). Nota che la dimensione deve essere più piccola dell'altezza della vista per non essere tagliata                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `"gravity"`    | string  | vedi la tabella dei valori delle chiavi                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `"font"`       | string  | vedi la tabella dei valori delle chiavi per i font disponibili.<br />Può essere anche il nome del file (senza estensione) di un font incluso nel file zip                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `"fontStyle"`  | string  | vedi la tabella dei valori delle chiavi                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `"fontColor"`  | string  | Gestisce il colore del font<br />`"#RRGGBB"`: codice colore in formato RGB, valori esadecimali; #FF0000 è rosso<br />`"#AARRGGBB"`: AA contiene l'informazione alpha (trasparenza), 00 è trasparente, FF è opaco<br />`"bgColor"`: il keyValue bgColor è un modo semplice per usare highColor, midColor o lowColor in base al valore della glicemia                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `"allCaps"`    | boolean | true se vuoi il testo in maiuscolo (soprattutto per il nome del giorno o del mese)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `"background"` | string  | `resource_filename`: puoi inserire un'immagine di risorsa come sfondo della vista di testo (il file viene ridimensionato per adattarsi all'altezza e alla larghezza della vista di testo, mantenendo le proporzioni dell'immagine). il valore di testo sarà davanti all'immagine di sfondo.<br />- Nota che questa chiave si può usare anche per la vista `chart`, per impostare uno sfondo personalizzato del grafico, davanti all'immagine di sfondo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `"color"`      | string  | Gestisce il colore dello sfondo della vista o regola il colore dell'immagine (solo se è una bitmap)<br />`"#RRGGBB"`: codice colore in formato RGB, valori esadecimali; #FF0000 è rosso<br />`"#AARRGGBB"`: AA contiene l'informazione alpha (trasparenza), 00 è trasparente, FF è opaco<br />`"bgColor"`: il keyValue bgColor è un modo semplice per usare highColor, midColor o lowColor in base al valore della glicemia<br />- Per l'immagine predefinita incorporata (lancetta, quadrante) il colore viene applicato direttamente; per le immagini bitmap (jpg o png) viene applicato all'immagine un filtro a gradiente di saturazione<br />- Per gli svg questo parametro non ha effetto (il colore dei file svg non si può modificare)<br />- Nota che questa chiave si può usare anche per la vista `chart`, per impostare uno sfondo personalizzato del grafico, davanti all'immagine di sfondo |
| `"textvalue"`  | string  | Chiave specifica per le 4 viste di testo libero incluse nel layout (da freetext1 a freetext4): ti permette di impostare il testo da mostrare (può essere un'etichetta, o semplicemente `:` se vuoi aggiungere un separatore tra la vista dell'ora e quella dei minuti...)  
Dal plugin Custom Watchface v2 (AAPS 3.3), textvalue può essere usato per inserire una stringa di formato per le altre textView (da usare con la chiave `dynValue` e con `dynData` o `dynPref`). per esempio                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `"dynValue"`*  | boolean | true se vuoi includere il valore grezzo in (double). Utile con la chiave `textvalue` se vuoi un formato dedicato per mostrare il valore                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

**Chiave aggiunta in Custom Watchface V2.0 o superiore (disponibile con l'apk Wear di AAPS 3.3.0 o superiore)*

(cwf-reference-imageview-keys)=

#### Chiavi di ImageView

| Chiave    | tipo   | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| --------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"color"` | string | Gestisce il colore dello sfondo della vista o regola il colore dell'immagine (solo se è una bitmap)<br />`"#RRGGBB"`: codice colore in formato RGB, valori esadecimali; #FF0000 è rosso<br />`"#AARRGGBB"`: AA contiene l'informazione alpha (trasparenza), 00 è trasparente, FF è opaco<br />`"bgColor"`: il keyValue bgColor è un modo semplice per usare highColor, midColor o lowColor in base al valore della glicemia<br />- Per l'immagine predefinita incorporata (lancetta, quadrante) il colore viene applicato direttamente; per le immagini bitmap (jpg o png) viene applicato all'immagine un filtro a gradiente di saturazione<br />- Per gli svg questo parametro non ha effetto (il colore dei file svg non si può modificare)<br />- Nota che questa chiave si può usare anche per la vista `chart`, per impostare uno sfondo personalizzato del grafico, davanti all'immagine di sfondo |

(cwf-reference-chartview-keys)=

#### Chiavi di ChartView

| Chiave         | tipo   | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"color"`      | string | Gestisce il colore dello sfondo della vista o regola il colore dell'immagine (solo se è una bitmap)<br />`"#RRGGBB"`: codice colore in formato RGB, valori esadecimali; #FF0000 è rosso<br />`"#AARRGGBB"`: AA contiene l'informazione alpha (trasparenza), 00 è trasparente, FF è opaco<br />`"bgColor"`: il keyValue bgColor è un modo semplice per usare highColor, midColor o lowColor in base al valore della glicemia<br />- Per l'immagine predefinita incorporata (lancetta, quadrante) il colore viene applicato direttamente; per le immagini bitmap (jpg o png) viene applicato all'immagine un filtro a gradiente di saturazione<br />- Per gli svg questo parametro non ha effetto (il colore dei file svg non si può modificare)<br />- Nota che questa chiave si può usare anche per la vista `chart`, per impostare uno sfondo personalizzato del grafico, davanti all'immagine di sfondo |
| `"background"` | string | `resource_filename`: puoi inserire un'immagine di risorsa come sfondo della vista di testo (il file viene ridimensionato per adattarsi all'altezza e alla larghezza della vista di testo, mantenendo le proporzioni dell'immagine). il valore di testo sarà davanti all'immagine di sfondo.<br />- Nota che questa chiave si può usare anche per la vista `chart`, per impostare uno sfondo personalizzato del grafico, davanti all'immagine di sfondo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

(cwf-reference-key-values)=

### Valori delle chiavi

| Valore della chiave          | chiave     | comment                                                                                         |
| ---------------------------- | ---------- | ----------------------------------------------------------------------------------------------- |
| `"gone"`                     | visibility | vista nascosta                                                                                  |
| `"visible"`                  | visibility | vista visibile nel quadrante (ma la visibilità può essere attivata o disattivata nei parametri) |
| `"center"`                   | gravity    | il testo è centrato in verticale e in orizzontale nella vista                                   |
| `"left"`                     | gravity    | il testo è centrato in verticale ma allineato a sinistra nella vista                            |
| `"right"`                    | gravity    | il testo è centrato in verticale ma allineato a destra nella vista                              |
| `"sans_serif"`               | font       |                                                                                                 |
| `"default"`                  | font       |                                                                                                 |
| `"default_bold"`             | font       |                                                                                                 |
| `"monospace"`                | font       |                                                                                                 |
| `"serif"`                    | font       |                                                                                                 |
| `"roboto_condensed_bold"`    | font       |                                                                                                 |
| `"roboto_condensed_light"`   | font       |                                                                                                 |
| `"roboto_condensed_regular"` | font       |                                                                                                 |
| `"roboto_slab_light"`        | font       |                                                                                                 |
| `"normal"`                   | fontStyle  |                                                                                                 |
| `"bold"`                     | fontStyle  |                                                                                                 |
| `"bold_italic"`              | fontStyle  |                                                                                                 |
| `"italic"`                   | fontStyle  |                                                                                                 |

(cwf-reference-dyndata-keys)=

### Chiavi DynData

| Chiave                    | tipo   | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"dynData"`               | blocco | definisce il blocco di tutti i blocchi di dati dinamici usati dalle viste. in genere dopo l'ultima vista.<br />Tutte le chiavi definite in questo blocco vengono usate come valore di chiave nel blocco della vista:<br />`"dynData": { dynData blocks }`<br />e ogni blocco è definito da un nome personalizzato e da diverse chiavi al suo interno:<br />`"customName": { one dynData block }`                                                                                                        |
| `"valueKey"`              | string | nome del dato dinamico da usare (in genere uguale alla chiave della vista associata).<br />Se non esiste, si useranno per impostazione predefinita i valori usati dalla vista che usa questo blocco. <br />per esempio puoi definire un blocco per personalizzare la percentuale del livello della batteria senza specificare valueKey, e poi usare lo stesso blocco per personalizzare uploader_battery e rig_battery                                                                                            |
| `"minData"`               | int    | specifica il valore minimo da considerare per i dati di AAPS: per esempio, se il valore è sgv (unità interna mgdl) e minData è impostato a 50, tutti i valori di glicemia sotto 50 mgdl saranno impostati a 50.<br />- Nota che minData e maxData servono a calcolare i valori dinamici (in pixel o in gradi).                                                                                                                                                                                                            |
| `"maxData"`               | int    | specifica il valore massimo da considerare per i dati di AAPS: per esempio, se il valore è sgv (unità interna mgdl) e maxData è impostato a 330, tutti i valori di glicemia sopra 330 mgdl saranno impostati a 330.                                                                                                                                                                                                                                                                                                             |
| `"leftOffset"`            | blocco | Indica lo spostamento orizzontale della vista in base ai valori min e max, in pixel.<br />- Contiene la chiave `minValue`, la chiave `maxValue` e la chiave `invalidValue` (facoltativa)<br />- Se i dati sono minori o uguali a minData, la vista viene spostata di minValue pixel; se i dati sono maggiori o uguali a maxData, la vista viene spostata di maxValue pixel<br />Nota: per applicare questo spostamento, `leftOffset` deve essere impostato su true nella vista                                |
| `"topOffset"`             | blocco | Indica lo spostamento verticale della vista in base ai valori min e max, in pixel.<br />- Contiene la chiave `minValue`, la chiave `maxValue` e la chiave `invalidValue` (facoltativa)<br />- Se i dati sono minori o uguali a minData, la vista viene spostata di minValue pixel; se i dati sono maggiori o uguali a maxData, la vista viene spostata di maxValue pixel<br />Nota: per applicare questo spostamento, topOffset deve essere impostato su true nella vista                                     |
| `"rotationOffset"`        | blocco | Indica l'angolo di rotazione in gradi della vista in base ai valori min e max.<br />- Contiene la chiave `minValue`, la chiave `maxValue` e la chiave `invalidValue` (facoltativa)<br />- Se i dati sono minori o uguali a `minData`, la vista ruota di `minValue` gradi; se i dati sono maggiori o uguali a `maxData`, la vista ruota di `maxValue` gradi<br />Nota: per applicare questa rotazione, `rotationOffset` deve essere impostato su true nella vista                                              |
| `"dynValue"`*             | blocco | Indica la conversione dynValue dal range min e max ai valori min e max.<br />- Contiene la chiave `minValue`, la chiave `maxValue` e la chiave `invalidValue` (facoltativa)<br />- Se i dati sono minori o uguali a `minData`, il dynValue inviato sarà minValue (convertito in double); se i dati sono maggiori o uguali a `maxData`, il dynValue calcolato sarà maxValue (convertito in double)<br />Nota: per applicare questa conversione, la chiave `dynValue` deve essere impostata su true nella vista |
| `"minValue"`              | int    | valore risultante da applicare alla vista (chiave applicabile solo in un blocco leftOffset, topOffset o rotationOffset)                                                                                                                                                                                                                                                                                                                                                                                                         |
| `"maxValue"`              | int    | valore risultante da applicare alla vista (chiave applicabile solo in un blocco leftOffset, topOffset o rotationOffset)                                                                                                                                                                                                                                                                                                                                                                                                         |
| `"invalidValue"`          | int    | valore risultante da applicare alla vista se il dato non è valido (chiave applicabile solo in un blocco leftOffset, topOffset o rotationOffset)                                                                                                                                                                                                                                                                                                                                                                                 |
| `"invalidImage"`          | string | `resource_filename` da usare per l'ImageView o per lo sfondo del TextView se il dato non è valido                                                                                                                                                                                                                                                                                                                                                                                                                               |
| image*1_to_n*           | string | immagine `resource_filename` da usare per ogni passo tra minData (o vicino a minData) con `"image1"` e maxData (o vicino a maxData) con image*n*<br />Se per esempio inserisci 5 immagini (da image1 a image5), l'intervallo tra minData e maxData viene diviso in 5 passi e, in base al valore del dato, viene mostrata l'immagine corrispondente                                                                                                                                                                        |
| `"invalidFontColor"`      | string | Gestisce i passi di fontColor se il dato non è valido<br />`"#RRGGBB"` o `"#AARRGGBB"`: colore da usare se si riceve un dato non valido (può essere trasparente se AA=00)                                                                                                                                                                                                                                                                                                                                                 |
| fontColor*1_to_n*       | string | Gestisce i passi di fontColor<br />`"#RRGGBB"` o `"#AARRGGBB"`: colore da usare per ogni passo tra minData (o vicino a minData) con `"fontColor1"` e maxData (o vicino a maxData) con fontColor*n*                                                                                                                                                                                                                                                                                                                        |
| `"invalidColor"`          | string | Gestisce i passi del colore di sfondo o del colore dell'immagine se il dato non è valido<br />`"#RRGGBB"` o `"#AARRGGBB"`: colore da usare se si riceve un dato non valido (può essere trasparente se AA=00)                                                                                                                                                                                                                                                                                                              |
| color*1_to_n*           | string | Gestisce i passi del colore di sfondo o del colore dell'immagine<br />`"#RRGGBB"` o `"#AARRGGBB"`: colore da usare per ogni passo tra minData (o vicino a minData) con `"color1"` e maxData (o vicino a maxData) con color*n*                                                                                                                                                                                                                                                                                             |
| `"invalidTextSize"`       | int    | Gestisce i passi di dimensione del testo se il dato non è valido                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| textsize*1_to_n*        | int    | Gestisce la dimensione del testo da usare per ogni passo tra minData (o vicino a minData) con `"textsize1"` e maxData (o vicino a maxData) con textsize*n*                                                                                                                                                                                                                                                                                                                                                                      |
| `"invalidLeftOffset"`     | int    | Gestisce i passi di leftOffset se il dato non è valido                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| leftOffset*1_to_n*      | int    | Gestisce il leftOffset da usare per ogni passo tra minData (o vicino a minData) con `"leftOffset1"` e maxData (o vicino a maxData) con leftOffset*n*<br />Nota: si può usare con dynPref per spostare una vista quando un'altra è nascosta...                                                                                                                                                                                                                                                                             |
| `"invalidTopOffset"`      | int    | Gestisce i passi di topOffset se il dato non è valido                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| topOffset*1_to_n*       | int    | Gestisce il topOffset da usare per ogni passo tra minData (o vicino a minData) con topOffset1 e maxData (o vicino a maxData) con topOffset*n*<br />Nota: si può usare con dynPref per spostare una vista quando un'altra è nascosta...                                                                                                                                                                                                                                                                                    |
| `"invalidRotationOffset"` | int    | Gestisce i passi di rotationOffset se il dato non è valido                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| rotationOffset*1_to_n*  | int    | Gestisce il rotationOffset da usare per ogni passo tra minData (o vicino a minData) con rotationOffset1 e maxData (o vicino a maxData) con rotationOffset*n*                                                                                                                                                                                                                                                                                                                                                                    |
| `"invalidTextvalue"`*     | string | Gestisce il textvalue se il dato non è valido                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| textvalue*1_to_n* *     | string | Gestisce il textvalue da usare per ogni passo tra minData (o vicino a minData) con textvalue1 e maxData (o vicino a maxData) con textvalue*n*<br />Nota: può includere una stringa di formato se `"dynValue"` è impostato su true nella vista                                                                                                                                                                                                                                                                             |

**Chiave aggiunta in Custom Watchface V2.0 o superiore (disponibile con l'apk Wear di AAPS 3.3.0 o superiore)*

(cwf-reference-dyndata-key-values)=

### Valori delle chiavi DynData

| Valore della chiave                                                                         | chiave   | comment                                                                                                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"sgv"`<br/>`"sgv_Ext1"` *<br>`"sgv_Ext2"` *                                    | valueKey | minData predefinito = 39 mgdl<br />maxData predefinito = 400 mgdl<br />- Nota che il vero maxData dipende dal tuo sensore e che i valori interni sono sempre in mgdl                                                                                                                 |
| `"sgvLevel"`<br/>`"sgvLevel_Ext1"` *<br/>`"sgvLevel_Ext2"` *                    | valueKey | minData predefinito = -1 (Ipoglicemia)<br />maxData predefinito = 1 (Iperglicemia)<br />se la glicemia è nell'intervallo = 0                                                                                                                                                         |
| `"direction"`<br/>`"direction_Ext1"` *<br/>`"direction_Ext2"` *                 | valueKey | minData predefinito = 1 (doppia freccia in giù)<br />maxData predefinito = 7 (doppia freccia in su)<br />freccia piatta = 4<br />Errore o dati mancanti = 0                                                                                                                    |
| `"delta"`<br/>`"delta_Ext1"` *<br/>`"delta_Ext2"` *                             | valueKey | minData predefinito = -25 mgdl<br />maxData predefinito = 25 mgdl<br />- Nota che i veri minData e maxData possono essere più alti, e che i valori interni sono sempre in mgdl                                                                                                       |
| `"avg_delta"`<br/>`"avg_delta_Ext1"` *<br/>`"avg_delta_Ext2"` *                 | valueKey | minData predefinito = -25 mgdl<br />maxData predefinito = 25 mgdl<br />- Nota che i veri minData e maxData possono essere più alti, e che i valori interni sono sempre in mgdl                                                                                                       |
| `"tempTarget"`*<br/>`"tempTarget_Ext1"` *<br/>`"tempTarget_Ext2"` *             | valueKey | minData predefinito = 0 (target del profilo)<br />maxData predefinito = 2 (Target Temporaneo)<br />Target adattato dal loop = 1<br/>Informazione predefinita o mancante = 0                                                                                                    |
| `"reservoir"`*<br/>`"reservoir_Ext1"` *<br/>`"reservoir_Ext2"` *                | valueKey | minData predefinito = 0 U<br />maxData predefinito = 500 U                                                                                                                                                                                                                                 |
| `"reservoirLevel"`*<br/>`"reservoirLevel_Ext1"` *<br/>`"reservoirLevel_Ext2"` * | valueKey | minData predefinito = 0 (colore standard)<br/>maxData predefinito = 2 (colore urgente)<br/>Colore di avviso = 1                                                                                                                                                                      |
| `"uploader_battery"`                                                                        | valueKey | minData predefinito = 0 %<br />maxData predefinito = 100%                                                                                                                                                                                                                                  |
| `"rig_battery"`<br/>`"rig_battery_Ext1"` *<br/>`"rig_battery_Ext2"` *           | valueKey | minData predefinito = 0 %<br />maxData predefinito = 100%                                                                                                                                                                                                                                  |
| `"timestamp"`<br/>`"timestamp_Ext1"` *<br/>`"timestamp_Ext2"` *                 | valueKey | minData predefinito = 0 min<br />maxData predefinito = 60 min                                                                                                                                                                                                                              |
| `"loop"`<br/>`"loop_Ext1"` *<br/>`"loop_Ext2"` *                                | valueKey | minData predefinito = 0 min<br />maxData predefinito = 28 min<br />- Nota che le frecce di stato sono verdi sotto i 14 min e rosse sopra i 14 min: quindi, se inserisci 2 immagini, puoi sostituire lo sfondo dello stato con le tue immagini usando i minData e maxData predefiniti |
| `"day"`                                                                                     | valueKey | minData predefinito = 1<br />maxData predefinito = 31                                                                                                                                                                                                                                      |
| `"day_name"`                                                                                | valueKey | minData predefinito = 1<br />maxData predefinito = 7                                                                                                                                                                                                                                       |
| `"month"`                                                                                   | valueKey | minData predefinito = 1<br />maxData predefinito = 12                                                                                                                                                                                                                                      |
| `"week_number"`                                                                             | valueKey | minData predefinito = 1<br />maxData predefinito = 53                                                                                                                                                                                                                                      |

**Chiave aggiunta in Custom Watchface V2.0 o superiore (disponibile con l'apk Wear di AAPS 3.3.0 o superiore)*

(cwf-reference-dynpref-keys)=

### Chiavi DynPref

| Chiave           | tipo   | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ---------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"dynPref"`      | blocco | definisce il blocco di tutti i blocchi di preferenze dinamiche usati dalle viste. In genere dopo l'ultima vista o dopo il blocco dynData.<br />Tutte le chiavi definite in questo blocco vengono usate come valore di chiave nel blocco della vista:<br />`"dynPref": { dynPref blocks }`<br />e ogni blocco è definito da un nome personalizzato e da diverse chiavi al suo interno:<br />`"customName": { one dynPref block }`                                                                                                                           |
| `"dynPref"`      | string | *In un blocco vista*<br />nome del blocco dynPref dinamico da usare (in genere uguale alla chiave della vista associata o alla preferenza associata).                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `"dynPref"`      | string | *In un blocco dynData parziale incluso in un blocco dynPref*<br />nome del blocco dynPref dinamico da usare per completare il blocco dynData. Questo ti permette di regolare un blocco dynData in base a più preferenze                                                                                                                                                                                                                                                                                                                                                      |
| `"dynPrefColor"` | string | questa chiave è specifica del blocco principale con tutti i colori principali (highColor, midColor, lowColor, colori del grafico...). la userai se vuoi regolare i colori principali in base alle preferenze                                                                                                                                                                                                                                                                                                                                                                       |
| `"prefKey"`      | string | specifica il valore della chiave della preferenza usata per leggere le preferenze dell'utente (vedi [Valori di PrefKey](#cwf-reference-prefkey-values) più sotto). Questa chiave va usata in un blocco `dynPref`.<br />In base alla chiave della preferenza, il blocco `dynPref` deve contenere tante chiavi quanti sono i valori di prefKey.<br />Nota che nella maggior parte dei casi le preferenze sono "Boolean", quindi nel blocco dynPref troverai questi due blocchi dynData: <br />`"true": { dynData Block },`<br />`"false": { dynData Block }` |
| `"true"`         | blocco | la maggior parte delle preferenze imposta un valore booleano `"true"` o `"false"`. Indichi il blocco dynData da usare se la preferenza scelta dall'utente è true.<br />Nota che se il blocco contiene anche una chiave `"dynPref":`, il blocco dynData verrà unito all'altro blocco. Questo ti permette di regolare per esempio il colore in base a una preferenza e la dimensione del testo in base a un'altra preferenza                                                                                                                                                   |
| `"false"`        | blocco | la maggior parte delle preferenze imposta un valore booleano `"true"` o `"false"`. Indichi il blocco dynData da usare se la preferenza scelta dall'utente è false.<br />Nota che se il blocco contiene anche una chiave `"dynPref":`, il blocco dynData verrà unito all'altro blocco. Questo ti permette di regolare per esempio il colore in base a una preferenza e la dimensione del testo in base a un'altra preferenza                                                                                                                                                  |

(cwf-reference-prefkey-values)=

### Valori di PrefKey

Tutte le chiavi incluse nel capitolo [Chiavi delle preferenze](#cwf-reference-preference-keys) qui sopra si possono usare per regolare i parametri della vista

Puoi usare anche queste chiavi aggiuntive, incluse nei parametri specifici di AAPS (Custom):

| Chiave                | tipo    | comment                                                                                                                                                                                                                                                                                                                                                                                      |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"key_units"`         | boolean | *true*: se l'unità scelta in AAPS è mgdl<br />*false*: se l'unità scelta in AAPS è mmol                                                                                                                                                                                                                                                                                                |
| `"key_dark"`          | boolean | *true*: per usare uno sfondo scuro<br />*false*: per usare uno sfondo chiaro<br />Nota: questo parametro è spesso usato nei quadranti AAPS precedenti (AAPS, AAPS V2...)                                                                                                                                                                                                         |
| `"key_match_divider"` | boolean | *true*: il divisore incluso in AAPS; i quadranti AAPS v2 non saranno visibili<br />*false*: il divisore incluso in AAPS; i quadranti AAPS v2 saranno visibili<br />Nota: questa impostazione si combina spesso con la preferenza dark (usando la chiave `dynPref` nel blocco `dynData`) per impostare il colore del testo (e dello sfondo) uguale o opposto al parametro dark... |
