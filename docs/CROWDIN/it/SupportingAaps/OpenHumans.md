# Open Humans Uploader

## Dona i tuoi dati alla scienza

Puoi aiutare la community donando i tuoi dati a progetti di ricerca! Questo aiuta gli scienziati a restituire il favore, a sviluppare nuove idee scientifiche e a far conoscere meglio i sistemi open source a loop chiuso. AAPS è pronta a sincronizzare i tuoi dati con [Open Humans](https://www.openhumans.org), una piattaforma che permette di caricare, collegare e conservare i tuoi dati personali, come dati genetici, di attività e di salute.

Mantieni il pieno controllo su ciò che succede ai tuoi dati e su quali progetti vuoi sostenere dando loro accesso ai tuoi dati. A seconda del progetto a cui hai aderito, i dati vengono valutati e usati in modi e misure diverse.

I dati seguenti verranno caricati sul tuo account Open Humans:

- Valori glicemia
- Eventi del Careportal (tranne le note)
- Boli estesi
- Cambi profilo
- Dosi giornaliere totali
- Basali temporanee
- Target Temporanei
- Preferenze
- Versione dell'applicazione
- Modello del dispositivo
- Dimensioni dello schermo

Le informazioni segrete o private, come l'URL di Nightscout o l'API secret, non verranno caricate.

## Configurazione

1. Crea il tuo account su [Open Humans](https://www.openhumans.org), se non l'hai già fatto. Se vuoi, puoi riusare i tuoi account Google o Facebook.
2. Attiva il plugin **Open Humans** in [**Configurazione** > **Comunicazione**](../SettingUpAaps/ConfigBuilder.md).

![Open Humans attivato in Configurazione > Comunicazione](../images/OHUploader1.png)

3. Tocca **Impostazioni** sulla scheda **Open Humans**. Puoi limitare i caricamenti ai momenti in cui il telefono usa il Wi-Fi (**Solo WiFi**) e/o è in ricarica (**Solo in ricarica**).

![Impostazioni di Open Humans con Solo WiFi e Solo in ricarica](../images/OHUploader_settings.png)

4. Tocca **Apri plugin** sulla scheda **Open Humans**, poi tocca **Configurazione**.

![Schermata del plugin Open Humans con il pulsante Configurazione](../images/OHUploader_setup.png)

5. Nella schermata **Benvenuto in Open Humans** tocca **Avanti**. Leggi con attenzione la schermata **Consenso**: mostra i termini d'uso e quali dati vengono caricati e quali no.
6. Attiva **Comprendo e accetto.** (1) e tocca **Accedi a Open Humans** (2).

![Schermate di benvenuto e consenso di Open Humans in AAPS](../images/OHUploader2.png)

7. Si aprirà il sito web di Open Humans. Accedi con le tue credenziali.
8. Decidi se vuoi nascondere la tua iscrizione ad AAPS Uploader nel tuo profilo pubblico di Open Humans (1).
9. Clicca **Authorize project** (2).

![Accesso e autorizzazione del progetto sul sito di Open Humans](../images/OHUploader_web.png)

```{admonition} Older screenshot
:class: note
Le schermate qui sopra mostrano una versione precedente del sito di Open Humans e usano ancora il vecchio nome del progetto **AndroidAPS Uploader**. I passi sono gli stessi.
```

10. Tornato in **AAPS**, la schermata **Tocchi finali** ti chiede se vuoi continuare. Tocca **Continua**.
11. Aspetta che compaia **Abbiamo finito!**, poi tocca **Chiudi**. Da ora il tuo telefono carica i dati in background di tanto in tanto.
12. La schermata del plugin **Open Humans** ora mostra il tuo **Project Member ID**. Tocca **Carica adesso** se vuoi avviare subito un caricamento.
13. Tocca **Esci** se vuoi smettere di caricare dati su Open Humans.
14. Una notifica di Android ti informerà che è in corso un caricamento.

![Open Humans: ultimi passaggi della configurazione](../images/OHUploader3.png)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 le schermate di conferma sono **Tocchi finali** e **Abbiamo finito!**, non c'è la dimensione della coda e i pulsanti sono **Carica adesso** e **Esci**.
```

15. Puoi gestire i tuoi dati accedendo al [sito web di Open Humans](https://www.openhumans.org).

![Open Humans: gestione dei dati](../images/OHWeb.png)

## Opportunità di condivisione

### [Il progetto 'OPEN'](https://www.open-diabetes.eu/)

Il progetto 'OPEN' riunisce un consorzio internazionale e intersettoriale di pazienti innovatori, clinici, scienziati sociali, informatici e organizzazioni di tutela dei pazienti, per studiare vari aspetti dei sistemi di pancreas artificiale fai da te (DIY APS), usati da un numero crescente di persone con diabete. Per maggiori dettagli vedi il loro [sito web](https://www.open-diabetes.eu/).

A settembre 2020 il progetto 'OPEN' ha lanciato un [sondaggio](https://survey.open-diabetes.eu/) che include la possibilità di donare i dati che hai caricato su Open Humans. Sul loro sito e nel sondaggio stesso trovi un [tutorial](https://open-diabetes.eu/en/open-survey/survey-tutorials/) su come donare i tuoi dati al progetto 'OPEN'.

### [OpenAPS Data Commons](https://www.openhumans.org/activity/openaps-data-commons/)

L'OpenAPS Data Commons è nato per offrire un modo semplice di condividere con la ricerca i set di dati della community DIYAPS. I dati vengono condivisi sia con i ricercatori tradizionali, che faranno studi di ricerca tradizionali, sia con gruppi o singole persone della community che vogliono esaminare i dati per i loro progetti di ricerca. L'OpenAPS Data Commons usa la piattaforma 'Open Humans' per permettere a chiunque di caricare e condividere facilmente i propri dati dei sistemi DIYAPS, tra cui AAPS, Loop e OpenAPS.

Puoi portare i tuoi dati su Open Humans in tre modi:

1. usa l'opzione di caricamento di AAPS per portare i tuoi dati su Open Humans
2. usa il Nightscout Data Transfer per portare i tuoi dati su Open Humans
3. carica a mano i file di dati su Open Humans.

Dopo aver creato un account e aver fatto arrivare i tuoi dati su Open Humans, iscriviti anche all'OpenAPS Data Commons, se vuoi donare i tuoi dati alla ricerca.

## Termini d'uso

Questo è uno strumento open source che copia i tuoi dati su [Open Humans](https://www.openhumans.org). Non abbiamo alcun diritto di condividere i tuoi dati con terze parti senza la tua autorizzazione esplicita. I dati che il progetto e l'app ricevono sono identificati da un ID utente casuale e vengono trasmessi in modo sicuro a un account Open Humans solo con la tua autorizzazione. Puoi smettere di caricare i dati e cancellare i dati già caricati in qualsiasi momento da [www.openhumans.org](https://www.openhumans.org). Attenzione: alcuni progetti che ricevono dati potrebbero non supportarlo.

Vedi anche i [Termini d'uso di Open Humans](https://www.openhumans.org/terms/).

## Privacy dei dati

Open Humans protegge la tua privacy assegnandoti un ID numerico per ogni progetto. Questo permette ai progetti di riconoscerti ma non di identificarti. L'Application ID caricato da AAPS è simile e serve solo a gestire i dati. Altre informazioni qui:

- [Open Humans Data Use Policy](https://www.openhumans.org/data-use/)
- [Open Humans GDPR](https://www.openhumans.org/gdpr/)
