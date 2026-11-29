# Prepararsi a iniziare con AAPS

Benvenuto. Questa documentazione vuole guidare chi si prepara a configurare e iniziare a usare l'Android Artificial Pancreas System (**AAPS**).

## Orientarsi nella documentazione

Un **indice** con la spiegazione della struttura della documentazione si trova [qui](../index.md). Puoi arrivarci anche cliccando sul simbolo di **AAPS** in alto a sinistra nella documentazione. Lì trovi una panoramica dello scopo delle varie sezioni della documentazione. Puoi anche usare i titoli a sinistra di questa pagina per muoverti nella documentazione. Infine c'è una comoda funzione di ricerca, subito sotto il simbolo di **AAPS**.

Il nostro obiettivo è rendere facile capire sia le possibilità sia i limiti di **AAPS**. Può essere deludente scoprire, dopo aver speso tempo a leggere la documentazione, che non hai un micro o un CGM compatibile, oppure che **AAPS** offre funzioni diverse da quelle che speravi.

Molti dettagli legati all'esperienza nella documentazione di **AAPS** si capiscono meglio quando usi **AAPS** in tempo reale. Come è difficile imparare uno sport solo leggendo le regole, servono due cose: imparare le basi delle regole per usare **AAPS** in sicurezza e poi imparare come applicarle al meglio quando inizi a usare **AAPS**.

(preparing-safety-first)=

## Prima di tutto la sicurezza
“Da un grande potere derivano grandi responsabilità…”

### Sicurezza tecnica
**AAPS** ha molte funzioni di sicurezza. Impongono dei limiti che vengono tolti gradualmente completando una serie di [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md), in cui provi parametri specifici e rispondi a domande a risposta multipla. Le funzioni di **AAPS** si sbloccano man mano che completi gli Obiettivi. Questo percorso permette all'utente di passare in sicurezza, per gradi, dal Loop aperto al Loop chiuso, imparando intanto le varie funzioni di **AAPS**.

Gli [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md) sono pensati per offrire la migliore introduzione possibile ad **AAPS**, tenendo conto degli errori tipici e delle tendenze generali che gli sviluppatori di **AAPS** hanno osservato nei nuovi utenti. Possono capitare errori perché il principiante è inesperto e ha troppa fretta di iniziare con **AAPS**, oppure ha trascurato punti importanti. Gli [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md) servono a ridurre questi problemi.

### Sicurezza medica
```{admonition} Avoid permanent and painful damage to your eyes and nerves
:class: danger
Attenzione ai miglioramenti rapidi del controllo della glicemia e alla riduzione rapida della HbA1c 
```

Un aspetto importante per la sicurezza è che **una riduzione rapida della HbA1c e un miglior controllo della glicemia, in chi ha avuto glicemie alte per un certo tempo, può causare danni permanenti**. Molte persone con diabete non lo sanno, e non tutti i medici informano i loro pazienti su questo rischio.

Questi danni possono comprendere **perdita della vista e neuropatia permanente (dolore)**. Si può evitare questo danno riducendo più lentamente i livelli medi di glicemia. Se al momento hai la HbA1c alta e passi ad **AAPS** (o a un altro sistema a loop chiuso), _ti prego_: parla di questo possibile rischio con il tuo team clinico prima di iniziare e concorda con loro tempi e target di glicemia sicuri, da abbassare gradualmente. All'inizio puoi impostare in **AAPS** target di glicemia più alti (al momento il target più alto che puoi scegliere è 11,1 mmol/L, ma se serve puoi anche tenere di proposito un profilo debole) e poi abbassare il target con il passare dei mesi.

#### Quanto velocemente posso ridurre la mia HbA1c senza rischiare danni permanenti?

Uno [studio](https://pubmed.ncbi.nlm.nih.gov/1464975/) retrospettivo su 76 pazienti ha riportato che il rischio di progressione della retinopatia aumentava di 1,6, 2,4 e 3,8 volte se la HbA1c scendeva rispettivamente dell'1%, del 2% o del 3% in un periodo di 6 mesi. Hanno suggerito che **"la riduzione del valore di HbA1c in un periodo di 6 mesi dovrebbe essere limitata a meno del 2% per evitare la progressione della retinopatia... Una riduzione troppo rapida all'inizio del controllo glicemico potrebbe causare un peggioramento grave o transitorio della progressione della retinopatia."**

N.B. Se usi altre unità per la HbA1c (mmol/mol invece di %), clicca [qui](https://www.diabetes.co.uk/hba1c-units-converter.html) per uno strumento di conversione della HbA1c.

In un'altra [valutazione](https://academic.oup.com/brain/article/138/1/43/337923) retrospettiva su 954 pazienti, i ricercatori hanno rilevato che:

**"Con una riduzione della HbA1c di 2-3 punti percentuali in 3 mesi, il rischio assoluto di sviluppare una neuropatia diabetica indotta dal trattamento era del 20%; con una riduzione della HbA1c di >4 punti percentuali in 3 mesi, il rischio assoluto di sviluppare una neuropatia diabetica indotta dal trattamento superava l'80%."**

Un [commento](https://academic.oup.com/brain/article/138/1/2/340563) a questo lavoro concorda che, per evitare complicanze, **l'obiettivo dovrebbe essere ridurre la HbA1c di meno del 2% (<2%) in 3 mesi.** Altre revisioni sull'argomento si trovano [qui](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6587545/pdf/DOM-21-454.pdf) e [qui](https://www.mdpi.com/1999-4923/15/7/1791).

In genere si ritiene che chi ha una diagnosi _recente_ di diabete di tipo 1 (che spesso alla diagnosi, prima di iniziare la terapia insulinica, ha una HbA1c molto alta) riesca a ridurre rapidamente la HbA1c subito dopo la diagnosi senza correre questi rischi nella stessa misura, perché non ha avuto glicemie alte per un periodo così lungo. È comunque un aspetto da valutare, e ne devi parlare con il tuo medico.

(PreparingForAaps-no-sglt-2-inhibitors)=
### Niente inibitori di SGLT-2

```{admonition} NO SGLT-2 inhibitors
:class: danger
Gli inibitori di SGLT-2, detti anche gliflozine, inibiscono il riassorbimento del glucosio nel rene. Le gliflozine abbassano la glicemia in modo imprevedibile, quindi NON devi assumerle mentre usi un sistema a loop chiuso come AAPS! Ci sarebbe un rischio importante di chetoacidosi e/o di ipoglicemia! La combinazione di questo farmaco con un sistema che riduce le basali per far salire la glicemia è particolarmente pericolosa. 

In breve:
- **Esempio 1: rischio di ipoglicemia**
>A pranzo usi **AAPS** per fare un bolo per 45 g di carboidrati che mangi. Il problema è che, senza che AAPS lo sappia, gli inibitori fanno eliminare al corpo una parte dei carboidrati. Così il tuo corpo ha troppa insulina rispetto ai carboidrati assorbiti, e ne risulta un'ipoglicemia.

- **Esempio 2: rischio di chetoacidosi**
>Gli inibitori eliminano in sottofondo una parte dei carboidrati, e la tua glicemia scende. **AAPS** dirà automaticamente al micro di ridurre l'insulina, compresa la basale. Col tempo la tua glicemia può restare sotto il target, fino al punto in cui il corpo non ha abbastanza insulina di fondo per assorbire i carboidrati, e ne risulta una chetoacidosi. Di solito la chetoacidosi nei pazienti con diabete di tipo 1 si sviluppa perché il micro si guasta: questo fa scattare avvisi sul telefono e si nota per la glicemia alta. Con le gliflozine, invece, il pericolo è che AAPS non dia nessun avviso, perché il micro continua a funzionare e la glicemia può restare nel target.

Tra i nomi commerciali più comuni degli inibitori di SGLT-2 ci sono: Invokana, Farxiga, Jardiance, Glyxambi, Synjardy, Steglatro e Xigduo XR, e altri.
```


### Principi fondamentali del loop con AAPS

Prima di usare **AAPS** devi capire i principi e i concetti fondamentali del loop. Per farlo devi dedicare del tuo tempo a leggere la documentazione di **AAPS** e a completare gli Obiettivi, che ti danno una base solida per usare **AAPS** in modo sicuro ed efficace. All'inizio la documentazione di **AAPS** può sembrare enorme, ma abbi pazienza e fidati del percorso: con l'approccio giusto ci arriverai!

La velocità dipende da ogni persona, ma tieni presente che per completare tutti gli obiettivi di solito servono da 6 a 9 settimane. Molte persone iniziano a creare, installare e configurare **AAPS** con largo anticipo rispetto a quando lo useranno. Per aiutarti, il sistema ha un "micro virtuale" che puoi usare mentre completi i primi obiettivi. Così impari a conoscere **AAPS** senza usarlo davvero per erogare insulina. Qui sotto trovi una tempistica dettagliata. Tieni presente che con l'obiettivo 7 di **AAPS** sei già in loop chiuso. Gli obiettivi successivi aggiungono funzioni come **SMB** e le **automazioni**, utili ad alcuni utenti ma non essenziali per la funzione principale di **AAPS**.

Per riuscire con **AAPS** serve un approccio attivo, la voglia di riflettere sui dati della glicemia e la flessibilità di fare le modifiche necessarie ad **AAPS** per migliorare i tuoi risultati. Come è quasi impossibile imparare uno sport leggendo solo le regole, lo stesso vale per **AAPS**.

#### Metti in conto ritardi e piccoli problemi per configurare tutto e farlo funzionare

Nelle prime fasi con **AAPS** puoi avere difficoltà a far comunicare bene tra loro tutti i componenti del loop (ed eventuali follower) e a mettere a punto le impostazioni. Alcuni problemi si risolvono solo quando usi **AAPS** nella vita di tutti i giorni, ma nel gruppo Facebook e su Discord trovi molto aiuto. Organizzati di conseguenza e scegli momenti "buoni", come una mattina tranquilla del fine settimana (cioè non a tarda sera, non quando sei stanco, non prima di una riunione importante o di un viaggio) per risolvere i problemi.

#### Compatibilità della tecnologia

**AAPS** è compatibile solo con certi tipi di micro per insulina, CGM e telefoni, e alcune tecnologie potrebbero non essere disponibili in certi paesi. Per evitare delusioni e frustrazioni, leggi le sezioni sui [CGM](../Getting-Started/CompatiblesCgms.md), sui [micro](../Getting-Started/CompatiblePumps.md) e sui [telefoni](../Getting-Started/Phones.md).

#### Tempo per creare l'app e passaggio al loop completo

Il tempo per fare la build dell'app **AAPS** dipende dalla tua esperienza e dalle tue capacità tecniche. Di solito, per un utente senza esperienza servono da mezza giornata a una giornata intera (con l'aiuto della community) per creare **AAPS**. Il processo diventa molto più veloce con le versioni più recenti di **AAPS** e man mano che acquisti esperienza.

Diverse parti di questa documentazione ti aiutano durante la creazione:

- [Creare AAPS](../SettingUpAaps/BuildingAaps.md) ti guida passo per passo nella creazione dell'app e nella sua installazione sul telefono;

- le [Domande frequenti (FAQ)](../UsefulLinks/FAQ.md) rispondono alle domande più comuni e spiegano gli errori più probabili;

- la pagina [Risoluzione problemi](../GettingHelp/GeneralTroubleshooting.md) raccoglie le soluzioni ai problemi più frequenti, organizzate per argomento.

Il tempo per arrivare al loop chiuso dipende da ogni persona. Una tempistica indicativa per arrivare al loop completo con **AAPS** si trova [qui sotto](#preparing-how-long-will-it-take).


#### Keystore e file di esportazione delle impostazioni

Il “keystore” (file .jks) è un file protetto da password, unico per la tua copia di **AAPS**. Il tuo telefono Android lo usa per assicurarsi che nessun altro possa aggiornare la tua copia senza il keystore. In breve, quando crei **AAPS** devi:

1.  Salva il tuo file keystore (il file .jks usato per firmare l'app) in un posto sicuro;

2.  Annotare la password del tuo file keystore.

Come salvare il keystore dipende dal metodo di build:

- **Build con Android Studio (computer)**: il keystore viene creato durante la build. Vedi [Generare l'APK firmato](#Building-APK-generate-signed-apk) per sapere dove salvarlo.
- **AAPS Builder**: conserva il file di backup `aaps-keystore.jks` che la pagina di configurazione ti ha offerto quando hai creato la chiave, insieme alla sua password e al suo alias. Se hai caricato un tuo keystore, conserva quel file.
- **Build dal browser con un fork**: usa il workflow dedicato [Export keystore](#ci-keystore-export) per scaricare una copia nel tuo Google Drive.

Così potrai usare esattamente lo stesso file keystore ogni volta che viene creata una nuova versione di **AAPS**. In media servono 2 aggiornamenti di **AAPS** all'anno.

Inoltre **AAPS** permette di [esportare tutte le impostazioni di configurazione](../Maintenance/ExportImportSettings.md). Così puoi recuperare il sistema in sicurezza quando cambi telefono o aggiorni/reinstalli l'app, con il minimo disagio. 

#### Risoluzione problemi

Se hai dubbi, rivolgiti pure alla community di AAPS: non esistono domande stupide! Tutti gli utenti, con qualsiasi livello di esperienza, sono invitati a fare domande. I tempi di risposta di solito sono rapidi, grazie al numero di utenti di **AAPS**.

##### [chiedi nel gruppo Facebook di AAPS](https://www.facebook.com/groups/AndroidAPSUsers/)

##### [chiedi nel canale Discord di AAPS](https://discord.gg/4fQUWHZ4Mw)





#### [Dove posso trovare aiuto](../GettingHelp/WhereCanIGetHelp.md)?

Questa sezione offre ai nuovi utenti link a risorse per trovare aiuto, compreso il supporto della community, fatta di utenti nuovi ed esperti che possono chiarire i dubbi e risolvere i problemi più comuni di AAPS.

#### [Sezione per i medici](../UsefulLinks/ClinicianGuideToAaps.md)

Questa è una [sezione dedicata ai medici](../UsefulLinks/ClinicianGuideToAaps.md) che vogliono saperne di più su AAPS e sulla tecnologia open source del pancreas artificiale. Nell'Introduzione trovi anche una guida su [come parlarne con il tuo team clinico](#introduction-how-can-i-approach-discussing-aaps-with-my-clinical-team).

## Cosa creeremo e installeremo?

Questo schema offre una panoramica dei componenti principali (hardware e software) del sistema **AAPS**:

![preparing_overview](../images/preparing_images/AAPS_preparing_overview_01.png)


Oltre ai tre componenti hardware di base (telefono, micro, sensore della glicemia), servono anche: 1) L'app **AAPS** 2) Un server per i report e 3) Un'app per il monitoraggio continuo della glicemia (CGM)

### 1) Un'app per telefono Android: **AAPS**

**AAPS** è un'app che funziona su smartphone e dispositivi Android. Creerai da solo l'app **AAPS** (un file apk), seguendo una guida passo per passo: scaricherai il codice sorgente di **AAPS** da GitHub, installerai sul computer i programmi necessari (Android Studio, GitHub Desktop) e creerai la tua copia dell'app **AAPS**. Poi trasferirai l'app **AAPS** sul tuo smartphone (per e-mail, con un cavo USB _ecc._) e la installerai.

### 2) Un server per i report: Nightscout (Tidepool*)

Per sfruttare **AAPS** al massimo devi configurare un server Nightscout. Puoi [farlo da solo](https://nightscout.github.io/nightscout/new_user/#free-diy) oppure pagare una piccola somma per un [servizio Nightscout gestito](https://nightscout.github.io/#nightscout-as-a-service) che lo configura per te. Nightscout serve a raccogliere i dati di **AAPS** nel tempo e può creare report dettagliati che mettono in relazione i dati del CGM e l'andamento dell'insulina. I caregiver possono anche usare Nightscout per comunicare da remoto con l'app **AAPS** e seguire la gestione del diabete del loro bambino. Queste funzioni di comunicazione remota comprendono il monitoraggio in tempo reale di glicemia e insulina, i boli da remoto (con un SMS) e gli annunci dei pasti. Cercare di analizzare l'andamento del tuo diabete guardando i dati del CGM separati da quelli del micro è come guidare un'auto con il conducente cieco e il passeggero che descrive il paesaggio. Tidepool è disponibile come alternativa a Nightscout.

### 3) L'app per il sensore CGM

In base al tuo sensore della glicemia/CGM, ti serve un'app compatibile per ricevere i valori della glicemia e inviarli ad **AAPS**. Le diverse opzioni sono mostrate qui sotto, e altre informazioni si trovano nella [sezione sui CGM compatibili](../Getting-Started/CompatiblesCgms.md):

![dexcom_options](../images/preparing_images/AAPS_connectivity_Dex_02.png) ![libre_options](../images/preparing_images/AAPSconnectivity_libre.png) ![eversense_options](../images/preparing_images/AAPS_connectivity_eversense.png)

### Manutenzione del sistema **AAPS**

Sia **Nightscout** sia **AAPS** vanno aggiornati circa una volta all'anno, quando escono versioni migliorate. In alcuni casi l'aggiornamento si può rimandare, in altri è fortemente consigliato o ritenuto essenziale per la sicurezza. Gli aggiornamenti vengono annunciati nei gruppi Facebook e sui server Discord. Le note di rilascio spiegano chiaramente di quale caso si tratta. Al momento degli aggiornamenti molte persone faranno domande simili alle tue e avrai supporto per eseguirli.

(preparing-how-long-will-it-take)=
## Quanto tempo serve per configurare tutto?

Come detto prima, usare **AAPS** è più un “viaggio” che richiede tempo personale. Non è una configurazione che si fa una volta sola. Le stime attuali per creare **AAPS**, installare e configurare **AAPS** e il software **CGM** e passare dal loop aperto al loop chiuso ibrido con **AAPS** sono di circa 4-6 mesi in tutto. Ti consigliamo quindi di dare la priorità alla creazione dell'app **AAPS** e ai primi obiettivi il prima possibile, anche se usi ancora un altro sistema di erogazione dell'insulina (fino all'obiettivo 5 puoi usare un micro virtuale).

Alcuni obiettivi richiedono che passi un certo numero di giorni, per assicurarsi che tu abbia capito la nuova funzione. Non si può saltare questa attesa: questi tempi minimi sono stati fissati per la tua sicurezza.

Ecco una tempistica indicativa:

| Attività                                                                |         Tempo indicativo          |
| ----------------------------------------------------------------------- |:---------------------------------:|
| Lettura iniziale della documentazione                                   |            1-2 giorni             |
| Configurare GitHub per permettere la build dal browser                  |              1-4 ore              |
| Configurare un server per i report                                      |               1 ora               |
| Installare un'app CGM (xDrip, BYODA, …)                                 |               1 ora               |
| Prima configurazione CGM → xDrip → AAPS                                 |               1 ora               |
| Prima configurazione di AAPS → micro                                    |               1 ora               |
| Configurare AAPS → Nightscout/Tidepool (solo per i report)              |               1 ora               |
| Facoltativo: configurare Nightscout ↔ **AAPS** e i follower NSFollowers |               1 ora               |
| Obiettivo 1: Configurare visualizzazione e monitoraggio                 |               1 ora               |
| Obiettivo 2: Impara a controllare AAPS                                  |               2 ore               |
| Objective 3: Prove your knowledge                                       |         Fino a 14 giorni          |
| Obiettivo 4: Avvio in un loop aperto                                    |          Minimo 7 giorni          |
| Obiettivo 5: Capire il tuo loop aperto                                  |             7 giorni              |
| Obiettivo 6: Iniziare a chiudere il loop (Sospensione a glicemia bassa) |    Minimo 5, fino a 14 giorni     |
| Obiettivo 7: Mettere a punto il loop chiuso                             | Minimo 1 giorno, fino a 7 giorni  |
| Obiettivo 8: Regolare basali e rapporti, attivare Autosens              | Minimo 7 giorni, fino a 14 giorni |
| Obiettivo 9: Attivare Super Micro Bolus (SMB)                           |         Minimo 28 giorni          |
| Obiettivo 10: Automazione                                               |         Minimo 28 giorni          |

Quando usi **AAPS** a pieno regime, dovrai comunque mettere a punto le impostazioni con regolarità per migliorare la gestione complessiva del diabete.

## Requisiti

### Aspetti medici

Oltre alle avvertenze mediche nella [sezione sulla sicurezza](#preparing-safety-first), ci sono anche parametri diversi in base all'insulina che usi nel micro.

#### Scelta dell'insulina

I calcoli di **AAPS** si basano su insulina con concentrazione di 100 U/ml (lo standard dei micro). Configuri la tua insulina in **Gestisci → Impostazioni insulina**: imposta **Picco** e **DIA**, oppure usa **Carica picco da** per inserire il tempo di picco standard di uno dei preset:

- **NovoRapid** (anche per Humalog e NovoLog)
- **Fiasp**
- **Lyumjev**

Gli utenti esperti possono inserire direttamente un tempo di picco qualsiasi (da 35 a 120 minuti), per esempio per una miscela di insuline. Vedi [Impostazioni insulina](#Config-Builder-insulin).


### Aspetti tecnici

Questa documentazione cerca di ridurre al minimo le competenze tecniche necessarie. Per creare l'app **AAPS** hai diverse opzioni. Per una panoramica vedi [Creare AAPS](../SettingUpAaps/BuildingAaps.md):

- **Build dal browser** (consigliata): crei l'app direttamente dal tuo smartphone con GitHub Actions, senza computer né Android Studio. Con [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) ti serve solo un account GitHub: scarichi l'app direttamente da GitHub. Il metodo con il fork richiede anche un account Google, per salvare l'app nel tuo Google Drive.
- **Build con Android Studio**: crei l'app sul tuo computer con Android Studio. La usano soprattutto gli sviluppatori che vogliono modificare il codice.
- **Build da riga di comando**: per chi preferisce creare l'app in locale senza installare Android Studio.

Oltre a creare l'app, devi configurare un server per i report, impostare diverse app del telefono Android e sviluppare competenze nella gestione del diabete. Ci riesci procedendo passo per passo, con pazienza e con l'aiuto della community di **AAPS**. Se sai già navigare in internet e gestire le tue e-mail Gmail, creare **AAPS** è un compito fattibile. Prenditi tutto il tempo che serve.

### Smartphone

#### AAPS e versioni di Android

La versione attuale di **AAPS** (4.0) richiede uno smartphone Android con **Android 12.0 o successivo**. Se stai pensando di comprare un nuovo telefono (a gennaio 2026), è preferibile Android 16.<br/> Per motivi di sicurezza, gli utenti sono invitati con forza a tenere aggiornata la loro versione di **AAPS**. Se però non puoi usare un dispositivo con Android 12.0 o più recente, restano disponibili versioni precedenti di **AAPS** compatibili con le vecchie versioni di Android, vedi: [Note di rilascio](#maintenance-android-version-aaps-version).

#### Scelta del modello di smartphone
Il modello da acquistare dipende dalle funzioni che vuoi. Nella [pagina Telefoni](../Getting-Started/Phones.md) trovi consigli ed esperienze degli utenti su configurazioni che funzionano.

Gli utenti sono invitati a tenere aggiornata la versione di Android del telefono, anche per quanto riguarda la sicurezza. Se però sei nuovo con **AAPS** o non sei un esperto di tecnologia, potresti aspettare ad aggiornare il telefono finché altri non lo hanno fatto e non hanno confermato nei vari forum che è sicuro.

```{admonition} Delaying Samsung phone updates
:class: warning
Samsung ha la brutta abitudine di imporre aggiornamenti ai suoi telefoni, e questo può causare problemi di connessione Bluetooth. Per disattivare questi aggiornamenti forzati devi mettere il telefono in "modalità sviluppatore":

1. Vai in **Impostazioni** > **Informazioni sul telefono** > **Informazioni sul software**, poi tocca **Numero build** finché non ti conferma che hai sbloccato la modalità sviluppatore.
2. Torna al menu principale **Impostazioni**, dove dovresti vedere una nuova voce **Opzioni sviluppatore**.
3. Apri **Opzioni sviluppatore**, scorri fino a **Aggiornamento automatico del sistema** e disattivalo.
```

```{admonition} Google Play Protect potential issue
:class: warning
Sono state segnalate più volte chiusure arbitrarie di **AAPS** da parte di Google Play Protect ogni mattina. In questo caso devi andare nelle opzioni di Google Play e disattivare **Google Play Protect**. Non tutti i modelli di telefono né tutte le versioni di Android sono interessati.
```

```{admonition} Android developer verification
:class: note
Da settembre 2026 Google introduce gradualmente la [verifica degli sviluppatori Android](#android-developer-verification), che cambia il modo di installare sul telefono un'app creata da te. La creazione di **AAPS** non è interessata e restano disponibili metodi di installazione gratuiti. Per i dettagli vedi la pagina collegata.
```

