# Come tradurre le stringhe dell'app AAPS o della documentazione

* Per le stringhe usate nell'app vai su <https://crowdin.com/project/androidaps> e accedi con il tuo account GitHub
* Per la documentazione vai su <https://crowdin.com/project/androidapsdocs> e accedi con il tuo account GitHub

* Invia una richiesta di adesione al team della documentazione. Per farlo, fai clic sulla bandiera della lingua che vuoi e poi sul pulsante "Join" in alto a destra nella pagina successiva. Indica la lingua, dai alcune informazioni su di te e sulla tua esperienza con AAPS e dì se vuoi essere traduttore o revisore (solo persone esperte di traduzione e utenti avanzati di AAPS).

```{admonition} Tempo per l'approvazione :class: note

L'approvazione è un passaggio manuale. Essendo un'organizzazione senza scopo di lucro, non offriamo SLA, ma in genere l'approvazione arriva in meno di 1 giorno. Se non arriva, contatta il team della documentazione su Facebook o Discord.

    <br />* Quando ti approviamo, fai clic sulla bandiera
       ![Quando ti approviamo, fai clic sulla bandiera](../images/translation_flags.png)
    
    ## Traduzione dell'app
    
    (translations-translate-strings-for-AAPS-app)=
    ### Tradurre le stringhe dell'app AAPS
    
    * Se non hai preferenze sulle stringhe da tradurre, seleziona il pulsante "Translate All" per iniziare. Ti mostrerà le stringhe che devono essere tradotte.
    
       ![Fai clic su Translate All](../images/translations-click-translate-all.png)
    
    * Se vuoi tradurre un singolo file, cerca il file con la finestra di ricerca o con la struttura ad albero e fai clic sul nome del file per iniziare a tradurre le stringhe di quel file.
    
       ![Fai clic su strings.xml](../images/translations-click-strings.png)
    
    * Traduci le frasi sul lato sinistro aggiungendo un nuovo testo tradotto oppure usa e modifica un suggerimento
    
       ![Traduzione dell'app](../images/translations-translate.png)
    
    
    ### Rivedere le stringhe dell'app AAPS
    
    * I revisori iniziano selezionando "Proofread" quando partono dalla schermata iniziale della lingua.
    
       ![Modalità Revisione dell'app](../images/translations-proofreading-mode.png)
    
    
      e approvano i testi tradotti
    
       ![approva il testo](../images/translations-proofreading.png)
    
    Quando un revisore approva una traduzione, questa viene aggiunta alla prossima versione di AAPS.
    
    (translations-translation-of-the-documentation)=
    ## Traduzione della documentazione
    
    * Fai clic sul nome della pagina della documentazione che vuoi tradurre
    
    ![Fai clic sulla pagina della documentazione](../images/translation_WikiPage.png)
    
    
    * Traduci frase per frase
    
        1. Il testo giallo è quello su cui stai lavorando in questo momento.
    
        1. Il testo verde è già tradotto. Non devi rifarlo.
    
        1. Il testo rosso è il testo rimanente da tradurre.
    
        1. Questo è il testo originale su cui stai lavorando in questo momento
    
        1. Questa è la traduzione che stai preparando. Puoi copiare il testo da sopra oppure scegliere uno dei suggerimenti qui sotto.
    
        1. Questi sono i suggerimenti per una traduzione. In particolare puoi vedere quanto Crowdin li ritiene adatti, oppure se il testo era già stato tradotto in passato e torna solo perché è stato spostato, non modificato.
        1. Premi il pulsante "save" per salvare una proposta di traduzione. Verrà poi passata a un revisore per il controllo finale.
    
    ![Traduzione della documentazione](../images/translation_WikiTranslate.png)
    
    * Una pagina tradotta non verrà pubblicata nella documentazione prima che
    
        1. la traduzione viene revisionata
    
        1. la sincronizzazione tra Crowdin e GitHub è terminata (una volta all'ora) e ha creato una PR su GitHub.
    
        1. la PR su GitHub è stata approvata.
    
    In genere servono da 1 a 3 giorni, ma durante le vacanze può volerci un po' di più.
    
    ### Tradurre i link
    
    ```{admonition} I link non si traducono più
    :class: note
    
    I link non si traducono più. In passato qui c'era una sezione su questo, ma non serve più: con il passaggio a Markdown e a myst_parser creiamo in modo esplicito delle etichette nel testo inglese, e queste etichette passano automaticamente alle altre lingue.
    
    

Devi tradurre il testo che rappresenta il link. Fai attenzione a **non** rimuovere il link, che è rappresentato da una coppia di tag `<0></0>` (o con altri numeri, se in un paragrafo ci sono più link).

Spetta ai revisori controllare con particolare attenzione questo punto!

### Revisione

* I revisori devono passare alla modalità Revisione (Proofreading)
    
    ![Modalità Revisione della documentazione](../images/translation_WikiProofreadingmode.png)
    
    e approvare i testi tradotti
    
    ![approva il testo](../images/translations-proofreading.png)

* Quando un revisore approva una traduzione, questa viene aggiunta alla prossima build della documentazione, che non ha una cadenza fissa ma avviene su richiesta, circa una volta a settimana tranne durante le vacanze. Per velocizzare il processo puoi informare il team della documentazione sulle nuove traduzioni.