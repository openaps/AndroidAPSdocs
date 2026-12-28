# Come modificare la documentazione

**Questa descrizione vale solo per la modifica della documentazione in inglese. Tutte le nuove informazioni vanno prima aggiunte in inglese. Se vuoi tradurre in altre lingue (grazie), usa [Crowdin](https://crowdin.com/project/androidapsdocs).**

Per suggerimenti su come formattare il testo (titoli, grassetto...) e inserire link, vedi la sezione ["Sintassi del codice"](#edit-the-docs-code-syntax) di questa pagina.

## Generale

Per domande, commenti o nuove idee puoi contattare il team della documentazione su [Discord](https://discord.gg/4fQUWHZ4Mw).

A un certo punto ti verrà suggerito di creare una pull request (PR): è il modo in cui le tue modifiche alla documentazione finiscono sulle pagine web di AAPS, che sono salvate su GitHub. In realtà fare una PR non è così difficile ed è un ottimo modo per contribuire. Stai leggendo questa documentazione proprio perché persone come te hanno fatto delle PR. Non preoccuparti di fare un errore o di modificare per sbaglio i documenti sbagliati. Le tue modifiche vengono riviste prima di essere unite (merge) al repository "ufficiale" della documentazione di AAPS. Non puoi rovinare gli originali con un incidente durante la procedura. La procedura generale è:

- Modifica il codice o la documentazione esistenti, per apportare correzioni e miglioramenti.
- Ricontrolla che le tue modifiche ti sembrino corrette.
- Annota in breve cosa è cambiato, così gli altri possono capire le modifiche.
- Crea una pull request, che chiede agli amministratori di usare le tue modifiche.
- Gli amministratori faranno una revisione e (1) uniranno (merge) le tue modifiche, (2) ti risponderanno con dei commenti sulle modifiche, oppure (3) creeranno un nuovo documento con le tue modifiche.

(Nota a margine: se impari meglio guardando, qui c'è un [video su YouTube](https://youtu.be/4b6tsL0_kzg) che mostra il flusso di lavoro di una PR.)

Nel nostro esempio modificheremo AndroidAPSdocs. Si può fare da qualsiasi PC Windows, Mac ecc. (qualsiasi computer con accesso a Internet).

1. Vai su <https://github.com/openaps/AndroidAPSdocs> e clicca su Fork in alto a destra per fare la tua copia del repository.

![Fai il fork del repository](../images/docs_pr_fork_repository.png)

2. Vai a una pagina qualsiasi e raggiungi la pagina che vuoi modificare. Puoi cliccare sul link "Edit in GitHub" in alto a destra. Questo è possibile solo per le pagine in inglese. 

![modifica documento](../images/docs_pr_edit_on_github.png)

Oppure clicca sull'icona della matita che compare nella barra in alto del contenuto della pagina da modificare. Devi aver già fatto l'accesso al tuo account GitHub (se non ne hai uno, è facile crearlo).

![RTD io](../images/docs_pr_pencil_icon.png)

3. Una o l'altra delle opzioni del passo 2 creerà un nuovo branch nel TUO repository, dove saranno salvate le tue modifiche. Fai le tue modifiche al file.

Per le pagine della documentazione usiamo markdown. I file hanno il suffisso ".md". La specifica Markdown non è fissa e per i nostri file markdown usiamo al momento myst_parser. Fai attenzione a usare la sintassi corretta, come [descritto sotto](#edit-the-docs-code-syntax).

![Modifica il branch](../images/docs_pr_edit_file.png)

4. Finora hai lavorato nella scheda "<>Edit file". Seleziona la scheda "Preview changes" (anteprima delle modifiche) per guardare il testo con occhi nuovi e controllare che tutto quello che hai cambiato sia come volevi (controlla i refusi). Se noti un altro miglioramento da fare, torna alla scheda di modifica e continua. 

![modalità anteprima](../images/docs_pr_preview_changes.png)

5. Quando hai finito le modifiche, scorri fino in fondo alla pagina. Nel riquadro in fondo scrivi i tuoi commenti nel campo di testo che dice "Add an optional extended description...". Il titolo predefinito contiene il nome del file. Cerca di aggiungere una frase che spieghi il **motivo** della modifica. Indicare il motivo aiuta chi fa la revisione a capire cosa stai cercando di fare con la PR.

![commenti del commit](../images/docs_pr_commit_description.png)

6. Clicca sul pulsante verde "Propose file changes" o "Commit changes". Nella pagina che compare clicca su "Create Pull Request" e, nella pagina successiva, clicca di nuovo su "Create Pull Request".

![crea la pull request](../images/docs_pr_create_pull_request.png)

7. Con questo hai aperto la pull request, la PR. GitHub assegna alla PR un numero, che si trova dopo il titolo e un simbolo cancelletto. Torna a questa pagina per vedere i commenti (oppure, se hai attivato le notifiche GitHub via email, riceverai una email per ogni attività sulla PR). La modifica sarà ora in un elenco di PR che il team esaminerà, dando eventualmente dei commenti, prima di inserirla nella documentazione principale di AAPS! Per controllare lo stato della PR, clicca sull'icona della campanella in alto a destra nel tuo account GitHub e vedi tutte le tue PR.

![Tracciamento della PR](../images/docs_pr_tracking.png)

PS: il tuo fork e il tuo branch restano sul tuo account GitHub personale. Quando ricevi la notifica che la tua PR è stata unita (merge), puoi eliminare il tuo branch se non ti serve più (l'area delle notifiche del passo 7 ti darà un link per eliminare il branch quando sarà chiuso o unito). Per le modifiche future, se segui questa procedura, partirai sempre da una versione aggiornata dei repository AndroidAPSdocs. Se scegli un altro metodo per iniziare una PR (per esempio partendo dal branch master del tuo repository forkato), devi prima assicurarti che il tuo repository sia aggiornato: esegui un "compare" (confronto) e unisci tutti gli aggiornamenti arrivati dall'ultima volta che hai aggiornato il tuo fork. Siccome è facile dimenticare di aggiornare i propri repository, consigliamo di usare la procedura per le PR descritta sopra, finché non ti sei abituato a fare i "compare" (confronti).

(edit-the-docs-code-syntax)=

## Code syntax

Per le pagine della documentazione usiamo markdown. I file hanno il suffisso ".md".

Markdown è un linguaggio di formattazione del testo molto semplice, che separa il contenuto del testo dalla sua formattazione.

Chi scrive segna, per esempio, solo un titolo come titolo di livello 1, e il processore markdown genera il codice HTML necessario per mostrare il titolo in HTML.

L'idea alla base è che

- chi scrive deve pensare prima al testo e non alla formattazione,
- il testo markdown si può scambiare tra diversi strumenti markdown, invece di usare per esempio strumenti proprietari come Microsoft Word e
- da un solo file markdown puoi generare più formati di output.

Markdown non è uno standard fisso al 100% e cerchiamo di restare il più vicino possibile allo standard, per

- restiamo flessibili nel cambiare strumenti markdown, quando serve o quando lo impone l'evoluzione degli strumenti markdown e dei servizi SaaS per markdown, e
- poter usare servizi di traduzione per tradurre l'inglese in una lingua di destinazione, come il francese o il tedesco. Questi servizi lavorano su markdown ma non su codici di formattazione complessi, perché non riescono a separare il contenuto dall'aspetto, e questo può essere fatale.

### Titoli

- Titolo 1: `# headline`
- Titolo 2: `## headline`
- Titolo 3: `### headline`
- Titolo 4: `#### headline`

Cerchiamo di evitare altri livelli di titoli.

### Formato del testo

- **grassetto**: `**text**`
- *corsivo*: `*text*`
- ***grassetto corsivo***: `***text***`

### Elenco numerato

    1. primo
    1. secondo
    1. terzo
    

1. primo
2. secondo
3. terzo

### Elenco puntato

    - un elemento
    - un altro elemento
    - e un altro elemento
    

- un elemento
- un altro elemento
- e un altro elemento

### Elenco a più livelli

Puoi inserire elenchi dentro altri elenchi, spostando il livello successivo di 4 spazi a destra rispetto al precedente.

    1. primo
    1. secondo
    1. terzo
      1. un elemento
      1. un altro elemento
      1. e un altro elemento
    1. quarto
    1. quinto
    1. sesto
    

1. primo
2. secondo
3. terzo 
    1. un elemento
    2. un altro elemento
    3. e un altro elemento
4. quarto
5. quinto
6. sesto

### Immagini

Per inserire immagini usi questa sintassi markdown.

- immagini: `![alt text](../images/file.png)`

Il tipo di immagine deve essere PNG o JPEG.

I nomi delle immagini devono seguire una di queste regole. Nell'esempio uso png come suffisso. Se usi JPEG, usa jpeg come suffisso.

- `filename-image-xx.png` dove xx è un numero di due cifre, unico per le immagini di questo file.
- `filename-image-xx.png` dove xx è un nome significativo scelto dall'autore del file md.

Le immagini sono nella cartella images per la lingua inglese e Crowdin le propaga automaticamente alle altre lingue. Non devi fare nulla!

Al momento non traduciamo le immagini: le immagini devono contenere il **minor testo possibile**, per essere accessibili a chi non legge l'inglese.

(make-a-PR-image-size)=

Usa una dimensione ragionevole per le immagini, che devono essere leggibili su PC, tablet e telefoni.

- Gli screenshot di pagine web devono essere larghi al massimo **1050 pixel**.
- I diagrammi dei flussi di processo devono essere larghi al massimo **1050 pixel**.
- Gli screenshot dell'app devono essere larghi al massimo **500 pixel**. Non metterli affiancati se non è necessario.
- Gli screenshot dell'orologio (**Wear OS**) devono essere larghi al massimo **360 pixel**. Non ingrandire mai uno screenshot più piccolo.

### Link

#### Link esterni

I link esterni sono link a siti web esterni.

- link esterno: `[alt text](www.url.tld)`

#### Link interni all'inizio di un file md

I link interni alle pagine sono link all'inizio di un file md ospitato sul nostro server.

- link interno a una pagina .md: `[alt text](../folder/file.md)`

#### Link interni a riferimenti con nome nel testo

I link interni a riferimenti con nome nel testo sono link a un punto qualsiasi di un file md ospitato sul nostro server, dove è stato impostato un riferimento a cui collegarsi.

Aggiungi un riferimento con nome nel punto del file md di destinazione a cui vuoi saltare.

`(name-of-my-md-file-this-is-my-fancy-named-reference)=`

Il riferimento con nome deve essere unico in tutti i file md di AndroidAPSDocs, e non solo nel file md in cui si trova!

Quindi è buona pratica iniziare con il nome del file e poi aggiungere il nome del riferimento che scegli.

Usa solo lettere minuscole e unisci le parole con il trattino.

Lascia una riga vuota dopo il riferimento con nome. Senza la riga vuota, Crowdin può unire il riferimento alla riga successiva e il link non funziona nelle pagine tradotte. Se ti servono due riferimenti nello stesso punto, metti una riga vuota anche tra i due.

Poi collega questo riferimento nel testo che stai scrivendo con questo tipo di link.

- Link interni a riferimenti con nome nel testo: `[alt text](name-of-my-md-file-this-is-my-fancy-named-reference)`

### Note, avvisi, note comprimibili

Puoi aggiungere alla documentazione riquadri di note e di avvisi.

Inoltre puoi aggiungere note comprimibili per le informazioni di dettaglio, così chi non è interessato ai dettagli non viene scoraggiato dalla lettura del testo. Usali con attenzione, perché la documentazione deve essere il più facile possibile da leggere.

#### Note

Scrivi una nota così:

    ```{note}
    **Titolo della nota**
    
    Questa è una nota.
    ```
    

Il risultato è questo:

```{note}
**Titolo della nota**

Questa è una nota.
```

#### Avvisi

Scrivi un avviso così:

    ```{warning}
    **Titolo dell'avviso**
    
    Questo è un avviso.
    ```
    

Il risultato è questo:

```{warning}
**Titolo dell'avviso**

Questo è un avviso.
```

Puoi usare anche `{tip}`, `{important}` e `{danger}`.

Metti il titolo in grassetto nella prima riga dentro il riquadro, non nella riga con gli apici inversi (backtick). In alcune pagine più vecchie, Crowdin rovina i riquadri che hanno il titolo accanto agli apici inversi, e la pagina tradotta perde la sua impaginazione.

#### Note comprimibili

Scrivi una nota comprimibile così:

    ```{admonition} approfondimenti per i lettori interessati
    :class: dropdown
    
    Questo riquadro è stato compresso,
    quindi puoi aggiungere qui contenuti più lunghi,
    senza che occupino troppo spazio nella pagina.
    ```
    

Non usare una nota comprimibile in una pagina più vecchia senza controllare poi la pagina tradotta.

## Tabelle

Evita le tabelle con testi lunghi: il contenuto è difficile da impostare in Markdown, di solito non entrano nella larghezza dello schermo di un telefono e probabilmente dopo la traduzione non si vedranno allo stesso modo.

## Guida di stile

### Contenuti

1. Consigli per scrivere in inglese

2. Note di scrittura specifiche per AAPS

3. Riferimenti utili

### ![Immagine](../images/styleguide01.png) 1\. Consigli per scrivere in inglese

#### Usa un linguaggio adatto a chi legge

Usa un inglese semplice ovunque sia possibile. Questo aiuta chi non è madrelingua e facilita anche la traduzione dei documenti di AAPS in altre lingue. Scrivi in modo colloquiale, come se fossi seduto di fronte alla persona a cui scrivi. Ricorda: la maggior parte di chi usa AAPS non ha una formazione in programmazione. Anche il diabete ha molto gergo e molte abbreviazioni. Tieni presente che alcune persone possono avere avuto la diagnosi da poco, possono avere meno esperienza di te con il diabete, o possono aver ricevuto una formazione diversa sul diabete. Se usi una sigla o un'abbreviazione, la prima volta scrivila per esteso e metti la sigla subito dopo tra parentesi, come "super micro bolus (SMB)". Inserisci anche un link al glossario. Anche i termini tecnici che il lettore potrebbe non conoscere si possono aggiungere tra parentesi.

Invece di: *“What causes high postprandial BG peaks in closed loop?”* (Cosa causa picchi glicemici postprandiali alti nel loop chiuso?)

Usa: *“What causes a high BG peak **after lunch** (postprandial) in closed loop?”* (Cosa causa un picco glicemico alto dopo pranzo (postprandiale) nel loop chiuso?)

##### Usa parole semplici che tutti capiscono

Qui trovi un elenco A-Z di parole alternative per rendere più comprensibile ciò che scrivi:

<https://www.plainenglish.co.uk/the-a-z-of-alternative-words.html>

#### Privacy e licenze:

Soprattutto se registri video o screenshot, fai attenzione a non mostrare i tuoi dati privati (chiave API, password). Assicurati che i contenuti di YouTube non siano elencati pubblicamente e che servano un link dalla documentazione per essere visti. Evita di attirare l'attenzione su materiali che violano il copyright (BYODA ecc.).

#### Frasi brevi, vai al punto

- Uno scritto chiaro ha frasi lunghe in media da 15 a 20 parole.

- Questo non significa fare tutte le frasi della stessa lunghezza. Sii incisivo. Varia il ritmo alternando frasi brevi (come l'ultima) a frasi più lunghe (come questa).

- In una frase usa un'idea principale, più al massimo un altro punto collegato.

- Ti capiterà comunque di scrivere ogni tanto una frase lunga, soprattutto per spiegare un punto complicato. Ma la maggior parte delle frasi lunghe si può spezzare in qualche modo.

- Elimina le parole deboli: “you can”, “there is/are/were”, “in order to” (“puoi”, “c'è/ci sono/c'erano”, “per”).

- Metti le parole chiave all'inizio di titoli, frasi e paragrafi.

- Sii visivo! Quando è possibile, aggiungi un breve diagramma, uno screenshot o un video.

#### Non aver paura di dare istruzioni

I comandi sono il modo più veloce per dare istruzioni, ma chi scrive a volte teme di dare comandi e scrive “you should do this” (dovresti fare questo) invece di “do this” (fai questo). Forse si teme che i comandi suonino troppo duri. Spesso si risolve aggiungendo la parola "per favore" davanti. Però, se una cosa va fatta per forza, è meglio non dire "per favore", perché dà al lettore la possibilità di rifiutare.

Invece di: *“You should just think of it as a complete statement.”* (Dovresti semplicemente considerarla un'affermazione completa.)

Usa: *“Think of it as a complete statement.”* (Considerala un'affermazione completa.)

#### Usa soprattutto verbi attivi, invece di verbi passivi

Esempio di **verbo attivo**:

- *“The pump (subject) delivers (verb) the insulin (object).” (Il micro (soggetto) eroga (verbo) l'insulina (oggetto).)*

“delivers” è un verbo attivo in questo caso. La frase dice prima chi sta erogando, e poi cosa viene erogato.

Esempio di **verbo passivo**:

- *“The insulin (subject) is delivered (verb) by the pump (object).” (L'insulina (soggetto) è erogata (verbo) dal micro (oggetto).)*

*“delivered”* è un verbo passivo in questo caso. Soggetto e oggetto sono scambiati rispetto alla frase con il verbo attivo. Abbiamo dovuto allungare la frase aggiungendo “is” e “by the”. Considera anche di iniziare con il verbo attivo.

Invece di: *“You can connect your pump with the phone through the AAPS pump menu, and there are a number of pumps available for you to connect with.”* (Puoi collegare il tuo micro al telefono tramite il menu dei micro di AAPS, e ci sono diversi micro disponibili a cui puoi collegarti.)

Usa: *“Connect your desired pump to the phone through the AAPS pump menu.”* (Collega il micro che vuoi al telefono tramite il menu dei micro di AAPS.)

I verbi passivi possono creare problemi:

- Possono creare confusione.

- Spesso rendono lo scritto più prolisso.

- Rendono lo scritto meno vivace.

##### Buoni usi del passivo

A volte può essere giusto usare il passivo.

- Per essere meno ostili: 'this bill has not been paid' (passivo) è più morbido di 'you have not paid this bill' (attivo). (La fattura non è stata pagata / Non hai pagato la fattura.)

- Per evitare di prendersi la colpa: 'a mistake was made' (passivo) invece di 'You made a mistake' (attivo). (È stato fatto un errore / Hai fatto un errore.)

- Quando non sai chi o cosa sia l'autore dell'azione: 'the England team has been picked' (la squadra dell'Inghilterra è stata scelta).

- Se semplicemente suona meglio.

#### Evita le nominalizzazioni

Una nominalizzazione è il nome di qualcosa che non è un oggetto fisico, come un processo, una tecnica o un'emozione. Le nominalizzazioni sono formate dai verbi.

Per esempio:

| Verbo                  | Nominalizzazione            |
| ---------------------- | --------------------------- |
| complete (completare)  | completion (completamento)  |
| introduce (introdurre) | introduction (introduzione) |
| provide (fornire)      | provision (fornitura)       |
| fail (fallire)         | failure (fallimento)        |

Spesso vengono usate **al posto** dei verbi da cui derivano, ma possono dare l'impressione che non succeda davvero nulla. Troppe nominalizzazioni rendono lo scritto molto noioso e pesante.

Invece di: *“The implementation of the method has been done by a team.”* (L'implementazione del metodo è stata fatta da un team.)

Usa: *“A team has implemented the method.”* (Un team ha implementato il metodo.)

#### Usa gli elenchi quando serve

Gli elenchi sono ottimi per suddividere le informazioni. Ci sono due tipi principali di elenco:

- Una frase continua con diversi punti elencati all'inizio, in mezzo o alla fine.

- Elenchi puntati separati con una frase introduttiva.

Nell'elenco puntato qui sopra ogni punto è una frase completa, quindi inizia con la maiuscola e finisce con il punto. Usa i punti elenco invece di numeri o lettere, perché attirano l'attenzione su ogni punto senza dare informazioni in più da ricordare.

#### Miti da sfatare

- In inglese puoi iniziare una frase con **and, but, because, so o however**.

- In inglese puoi separare l'infinito (split infinitive). Quindi puoi dire **“to boldly go”**.

- In inglese puoi finire una frase con una preposizione. Anzi, è qualcosa che **dovremmo difendere**.

- E **tu** puoi usare due volte la stessa **parola** in una frase, se **tu** non trovi una **parola** migliore.

#### Ottimizzare lo stile di scrittura in base allo scopo

Per mantenere la documentazione chiara e breve, scriviamo le diverse sezioni in stili diversi.

Lo stile "spiegazione" si usa per l'introduzione, il contesto e le sezioni per approfondire le conoscenze.

Lo stile "guida pratica" (con spiegazioni minime) si usa per la costruzione e la configurazione di AAPS e per alcune sezioni di risoluzione dei problemi.

Un tutorial aiuta l'allievo ad acquisire le competenze di base. L'utente **impara facendo**.

![Immagine](../images/styleguide02.png)

##### ![Immagine](../images/styleguide03.png) Tutorial (per es. insegnare a un bambino a montare gli albumi a neve)

- chi scrive parla direttamente a chi legge: In questo tutorial **tu** ... (noi) si può usare in rari casi per dare l'idea che "siamo insieme in questo"

- Tempo futuro -> per mostrare l'obiettivo finale

- Imperativo -> per eseguire le attività -> Passi concreti, evita i concetti astratti

- Tempo passato -> per mostrare le attività completate -> Risultati rapidi e subito visibili

- Spiegazioni minime -> solo lo stretto necessario per completare l'attività - **cosa e perché**

- Ignora opzioni/alternative/…. Nessuna ambiguità

- Transizioni tra i passi: concludi un passo con una frase che porta al passo successivo, in una progressione logica. Esempio: *Hai installato il client Let’s Encrypt, ma prima di ottenere i certificati devi assicurarti che tutte le porte necessarie siano aperte. Per farlo, nel passo successivo aggiornerai le impostazioni del firewall.*

- Titolo del **tutorial** (intestazione di livello 1)

- Introduzione (senza intestazione)

- Prerequisiti (intestazione di livello 2)

- Passi:

- Passo 1 — Fare la prima cosa (intestazione di livello 2)

- Passo 2 — Fare la cosa successiva (intestazione di livello 2)

- Passo n — Fare l'ultima cosa (intestazione di livello 2)

- Conclusione (intestazione di livello 2)
    
    - **Il linguaggio dei tutorial**
        
        *In questo tutorial…*
        
        Descrivi cosa riuscirà a fare chi impara (nota: non “imparerai…”).
        
        *Prima fai x. Ora fai y. Ora che hai fatto y, fai z.*
        
        Nessuno spazio per ambiguità o dubbi.
        
        *Dobbiamo sempre fare x prima di y perché… (vedi la Spiegazione per maggiori dettagli).*
        
        Spiega le azioni il meno possibile, con il linguaggio più semplice possibile. Inserisci un link a una spiegazione più dettagliata.
        
        *Il risultato dovrebbe essere simile a questo…*
        
        Dai a chi impara aspettative chiare.
        
        *Nota che… Ricorda che…*
        
        Dai a chi impara molti indizi per confermare che è sulla strada giusta e per orientarsi.
        
        *Hai costruito un motore di stasi ilomorfico sicuro a tre livelli…*
        
        Descrivi (e ammira, in modo discreto) ciò che chi impara ha realizzato (nota: non “hai imparato…”)

##### ![Immagine](../images/styleguide05.png) Guide pratiche (per es. una ricetta)

Lo scopo di una guida pratica è aiutare l'utente già competente a eseguire correttamente un'attività specifica.

- COME fare

- chi scrive parla direttamente a chi legge: In this guide **you** will (in questa guida tu…)

- Tempo futuro -> per mostrare l'obiettivo finale

- Imperativo condizionale -> per ottenere X fai y -> Passi concreti, evita i concetti astratti

- Spiegazioni minime -> solo lo stretto necessario per completare l'attività -> **cosa e perché**

- Ignora opzioni/alternative/…. Nessuna ambiguità, ma puoi aggiungere un link alla voce di riferimento o alla voce di spiegazione

- **Come fare**: Titolo (intestazione di livello 1)

- Paragrafo introduttivo

- Prerequisiti facoltativi (paragrafo, oppure intestazione di livello 2 se più di uno)

- Passi:

- Passo 1 — Fare la prima cosa (intestazione di livello 2)

- Passo 2 — Fare la cosa successiva (intestazione di livello 2)

- Passo n — Fare l'ultima cosa (intestazione di livello 2)

- Paragrafo conclusivo
    
    - **Il linguaggio delle guide pratiche**
        
        *Questa guida ti mostra come…*
        
        Descrivi con chiarezza il problema o l'attività che la guida mostra come risolvere.
        
        *Se vuoi x, fai y. Per ottenere w, fai z.*
        
        Usa gli imperativi condizionali.
        
        *Per l'elenco completo delle opzioni, consulta la guida di riferimento su x.*
        
        Non appesantire la tua guida pratica con ogni possibile cosa che l'utente potrebbe fare riguardo a x.

##### ![Immagine](../images/styleguide07.png) Spiegazione (per es. la scienza che spiega perché gli albumi si montano a neve)

Una spiegazione chiarisce, approfondisce e allarga la comprensione di un argomento da parte del lettore.

- PERCHÉ

- Inizia con **Informazioni su**

- Dai il contesto, inserisci i link a TUTTI i riferimenti utili

- Discuti opzioni/alternative

- Non dare istruzioni e non fornire riferimenti (inserisci i link)

- Indica ciò che è sconosciuto o in evoluzione ecc…

- Titolo **Informazioni su** (intestazione di livello 1)

- Introduzione (senza intestazione)

- Prerequisiti facoltativi (intestazione di livello 2)

- Argomento secondario 1 (intestazione di livello 2)

- Conclusione (intestazione di livello 2)
    
    - **Il linguaggio della spiegazione**
    
    *Il motivo di x è che storicamente, y…*
    
    Spiega.
    
    *W è meglio di z, perché…*
    
    Esprimi giudizi e perfino opinioni, quando serve.
    
    *Una x nel sistema y è analoga a una w nel sistema z. Tuttavia…*
    
    Dai un contesto che aiuti il lettore.
    
    *Alcuni utenti preferiscono w (perché z). Può essere un buon approccio, ma…*
    
    Valuta le alternative.
    
    *Una x interagisce con una y così:…*
    
    Svela i meccanismi interni, per aiutare a capire perché qualcosa fa quello che fa.

### 2\. Note di scrittura/aggiornamento specifiche per AAPS

#### Autore ed editor

Per scrivere/aggiornare la documentazione di AAPS, considera il processo come composto da due fasi. Possono essere svolte dalla stessa persona in momenti diversi, oppure da più persone.

Un **autore (per es. tu!)** scrive/modifica una sezione della documentazione con un tono conciso e colloquiale, poi la passa all'editor.

L'**editor (per es. un altro utente di AAPS, o la persona che riceve la pull request)** controlla che sia rispettata la guida di stile, rivede la sezione per renderla chiara e accessibile, eliminando più parole possibile (soprattutto nelle sezioni tutorial/guida pratica). Può aiutare leggere il testo ad alta voce.

#### Punti generali su AAPS

- Per i valori di glicemia, indica sia mg/dL sia mmol/L ogni volta (valuta di farlo anche negli screenshot, se possibile).

- Per coerenza, usa "AAPS" e non "Android APS".

- Indica chiaramente per quale versione di Android Studio/AAPS stai scrivendo, o da quale versione sono presi gli screenshot.

### 3\. Riferimenti utili

<https://dev.readthedocs.io/en/latest/style-guide.html>

[Diátaxis (diataxis.fr)](https://diataxis.fr/)

[Technical Writer Style Guide Examples | Technical Writer HQ](https://technicalwriterhq.com/writing/technical-writing/technical-writer-style-guide/)

[DigitalOcean's Technical Writing Guidelines | DigitalOcean](https://www.digitalocean.com/community/tutorials/digitalocean-s-technical-writing-guidelines)

[Top 10 tips for Microsoft style and voice - Microsoft Style Guide | Microsoft Learn](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice?source=recommendations)

<https://www.plainenglish.co.uk/how-to-write-in-plain-english.html>

<https://developers.google.com/style>

<https://www.mongodb.com/docs/meta/style-guide/screenshots/screenshot-guidelines/>