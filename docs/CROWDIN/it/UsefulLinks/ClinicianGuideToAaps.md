(for-clinicians-a-general-introduction-and-guide-to-aaps)=

# Per i clinici: introduzione e guida ad AAPS

```{note}
Questa pagina è un'introduzione di alto livello per i clinici. È stata rivista l'ultima volta a giugno 2026. AAPS si sviluppa di continuo: per i dettagli più precisi e aggiornati consulta sempre la [documentazione principale di AAPS](../index.md).
```

Questa pagina è pensata per i clinici interessati alla tecnologia open source di pancreas artificiale come AAPS, o per i pazienti che vogliono condividere queste informazioni con i loro clinici.

Questa guida contiene informazioni di alto livello sui loop chiusi fai da te e in particolare su come funziona AAPS. Per maggiori dettagli su tutti questi argomenti, consulta la [documentazione completa di AAPS online](../index.md). Se hai domande, chiedi più dettagli al tuo paziente, oppure contatta pure la community con le tue domande. (Se non usi i social media (per esempio [Twitter](https://twitter.com/kozakmilos) o Facebook), puoi scrivere a developers@aaps.app). [Qui puoi trovare anche alcuni degli studi e dei dati sui risultati più recenti](https://openaps.org/outcomes/).

## I passi per costruire un loop chiuso fai da te (DIY):

Per iniziare a usare AAPS vanno fatti questi passi:

* Trova un [micro compatibile](../Getting-Started/CompatiblePumps.md), un [dispositivo Android compatibile](../Getting-Started/Phones.md) e una [sorgente CGM compatibile](../Getting-Started/CompatiblesCgms.md).
* [Scarica il codice sorgente di AAPS e crea il software](../SettingUpAaps/BuildingAaps.md).
* [Configura il software perché comunichi con i dispositivi per il diabete e imposta le impostazioni e le preferenze di sicurezza](../SettingUpAaps/SetupWizard.md).

## Come funziona un loop chiuso fai da te (DIY)

Senza un sistema a loop chiuso, una persona con diabete raccoglie i dati dal micro e dal CGM, decide cosa fare e agisce.

Con l'erogazione automatizzata di insulina, il sistema fa la stessa cosa: raccoglie i dati dal micro, dal CGM e da quello che l'utente inserisce, usa queste informazioni per fare i calcoli e decidere quanta insulina in più o in meno serve (sopra o sotto la velocità basale di base), e usa velocità basali temporanee per fare le regolazioni necessarie a mantenere la glicemia nell'intervallo target o a riportarcela col tempo.

Se il dispositivo su cui gira AAPS si rompe o va fuori dalla portata del micro, quando finisce l'ultima basale temporanea il micro torna a funzionare come un micro normale, con le velocità basali preprogrammate.

## Come vengono raccolti i dati:

Con AAPS un dispositivo Android esegue un'app speciale che fa i calcoli e comunica via Bluetooth con un micro compatibile. AAPS può comunicare con altri dispositivi e con il cloud, via Wi-Fi o dati mobili, per raccogliere informazioni aggiuntive e per riferire al paziente, a chi lo assiste e ai suoi cari cosa sta facendo e perché.

Il dispositivo Android deve:

* comunicare con il micro e leggerne lo storico: quanta insulina è stata erogata
* comunicare con il CGM (direttamente o tramite il cloud): per vedere come si sta muovendo e come si è mossa la glicemia

Quando il dispositivo ha raccolto questi dati, l'algoritmo viene eseguito e prende le decisioni in base alle impostazioni (ISF, rapporto CHO, DIA, target, ecc.). Se serve, invia poi comandi al micro per cambiare la velocità di erogazione dell'insulina.

Raccoglie anche tutte le informazioni su boli, consumo di carboidrati e regolazioni dei target temporanei dal micro e da quello che l'utente inserisce (in AAPS, o su un telefono che segue accoppiato) per usarle nel calcolo delle velocità di erogazione dell'insulina.

## Come fa a sapere cosa fare?

Il software open source è progettato per permettere al dispositivo di fare facilmente il lavoro che prima le persone facevano a mano (in modalità manuale) per calcolare come regolare l'erogazione dell'insulina. Prima raccoglie i dati da tutti i dispositivi di supporto e dal cloud, prepara i dati ed esegue i calcoli, fa previsioni sull'andamento atteso della glicemia nelle ore successive in diversi scenari, e calcola le correzioni necessarie per mantenere la glicemia nell'intervallo target o per riportarla lì. Poi invia al micro le correzioni necessarie. Quindi rilegge i dati, e ripete tutto continuamente.

Dato che il parametro di ingresso più importante è il valore della glicemia che arriva dal CGM, è importante avere dati CGM di alta qualità.

AAPS è progettata per tenere traccia in modo trasparente di tutti i dati che raccoglie, della raccomandazione che ne risulta e di ogni azione eseguita. Per questo in ogni momento è facile rispondere alla domanda “perché sta facendo X?” guardando i log.

## Esempi di decisioni dell'algoritmo di AAPS:

AAPS usa lo stesso algoritmo di base e lo stesso insieme di funzioni di OpenAPS. L'algoritmo fa più previsioni (in base alle impostazioni e alla situazione), che rappresentano diversi scenari di quello che potrebbe succedere in futuro. In Nightscout queste sono mostrate come “linee viola”. AAPS usa colori diversi per distinguere queste [linee di previsione](#aaps-screens-prediction-lines). Nei log è indicato quale di queste previsioni e quale intervallo di tempo determinano le azioni necessarie.

### Ecco alcuni esempi di linee di previsione viola e di come possono differire:

![Esempi di linee di previsione viola](../images/Prediction_lines.jpg)

(clinicianguide-dosing-scenarios)=

### Ecco alcuni esempi di intervalli di tempo diversi che influenzano le correzioni necessarie all'erogazione di insulina:

### Scenario 1 - Zero temp per sicurezza

In questo esempio la glicemia sta salendo a breve termine; però si prevede che sarà bassa su un intervallo di tempo più lungo. Infatti si prevede che scenda sotto il target *e* sotto la soglia di sicurezza. Per sicurezza, per prevenire l'ipoglicemia, AAPS imposta una zero temp (basale temporanea allo 0%) finché la eventualBG (in qualsiasi intervallo di tempo) non è sopra la soglia.

![Scenario di dosaggio 1](../images/Dosing_scenario_1.jpg)

### Scenario 2 - Zero temp per sicurezza

In questo esempio si prevede che la glicemia scenda a breve termine, ma che alla fine sia sopra il target. Però, siccome la glicemia bassa a breve termine è in realtà sotto la soglia di sicurezza, AAPS imposta una zero temp finché nessun punto della linea di previsione è sotto la soglia.

![Scenario di dosaggio 2](../images/Dosing_scenario_2.jpg)

### Scenario 3 - Serve più insulina

In questo esempio una previsione a breve termine mostra un calo sotto il target. Però non si prevede che scenda sotto la soglia di sicurezza. La glicemia finale prevista (eventual BG) è sopra il target. Per questo AAPS eviterà di aggiungere insulina che contribuirebbe a un'ipoglicemia a breve termine (cioè insulina che farebbe scendere la previsione sotto la soglia). Valuterà poi se aggiungere insulina per portare al target il valore più basso della glicemia finale prevista, quando sarà sicuro farlo. *(A seconda delle impostazioni e della quantità e dei tempi dell'insulina necessaria, questa insulina può essere erogata con basali temporanee o con SMB (super micro boli)).*

![Scenario di dosaggio 3](../images/Dosing_scenario_3.jpg)

### Scenario 4 - Basale temporanea bassa per sicurezza

In questo esempio AAPS vede che la glicemia sale molto sopra il target. Però, a causa dei tempi d'azione dell'insulina, nel corpo c'è già abbastanza insulina per riportare alla fine la glicemia nell'intervallo target. Infatti si prevede che alla fine la glicemia sia sotto il target. Quindi AAPS non eroga insulina extra, per non contribuire a una glicemia bassa su un intervallo di tempo più lungo. Anche se la glicemia è alta o in salita, qui è probabile una basale temporanea bassa.

![Scenario di dosaggio 4](../images/Dosing_scenario_4.jpg)

## Ottimizzare le impostazioni e fare modifiche

Se sei un clinico senza esperienza con AAPS o con i loop chiusi fai da te, potrebbe essere difficile aiutare il tuo paziente a ottimizzare le impostazioni o a fare modifiche per migliorare i suoi risultati. Nella community abbiamo vari strumenti e [guide](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/optimize-your-settings.html) che aiutano i pazienti a fare piccole modifiche, verificate, per migliorare le loro impostazioni.

La cosa più importante per i pazienti è fare una sola modifica alla volta e osservarne l'effetto per 2-3 giorni prima di decidere di cambiare un'altra impostazione (a meno che non sia chiaramente una modifica sbagliata che peggiora le cose: in quel caso devono tornare subito all'impostazione precedente). La tendenza umana è girare tutte le manopole e cambiare tutto insieme; ma chi lo fa rischia di arrivare a impostazioni ancora meno adatte in futuro, e di avere difficoltà a tornare a uno stato noto e buono.

Uno degli strumenti più utili per modificare le impostazioni è uno strumento di calcolo automatico per velocità basali, ISF e rapporto CHO. Si chiama “[Autotune](#autotune-how-autotune-calculates-adjustments)”. È progettato per lasciare che siano i dati a guidare te o il tuo paziente nel fare piccole modifiche graduali alle impostazioni. Nella community è buona pratica eseguire (o rivedere) prima i report di Autotune, prima di provare a modificare le impostazioni a mano. Autotune è integrato in AAPS come plugin (**Configurazione** → **Generale** → **Autotune**); vedi [Autotune](../AdvancedOptions/Autotune.md). Può essere eseguito su richiesta o in automatico. Poiché questi parametri sono un prerequisito sia per l'erogazione standard di insulina del micro sia per quella a loop chiuso, discutere i risultati di Autotune e la regolazione di questi parametri sarebbe il collegamento naturale con il clinico.

Inoltre il comportamento umano (imparato con la gestione manuale del diabete) spesso influenza i risultati, anche con un loop chiuso fai da te. Per esempio, se si prevede che la glicemia scenda e AAPS riduce l'insulina durante la discesa, può bastare una piccola quantità di carboidrati (per esempio 3-4 g) per far risalire la glicemia da 70 mg/dL (3,9 mmol/L). Però in molti casi una persona può scegliere di trattare l'ipoglicemia con molti più carboidrati (per esempio seguendo la regola del 15), e questo causa un picco più rapido, sia per il glucosio in più sia perché l'insulina era stata ridotta nel periodo prima dell'ipoglicemia.

## OpenAPS

**Questa guida è stata adattata da [The clinician's guide to OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Resources/clinician-guide-to-OpenAPS.html).** OpenAPS è un sistema sviluppato per funzionare su un piccolo computer portatile (di solito chiamato "rig"). AAPS usa molte delle tecniche implementate in OpenAPS e ne condivide gran parte della logica e degli algoritmi: per questo questa guida è molto simile alla guida originale. Gran parte delle informazioni su OpenAPS si possono adattare facilmente ad AAPS: la differenza principale è la piattaforma hardware su cui gira ciascun software.

## Riepilogo

Vuole essere una panoramica di alto livello di come funziona AAPS. Per maggiori dettagli, chiedi al tuo paziente, contatta la community oppure leggi la documentazione completa di AAPS disponibile online.

Altre letture consigliate:

* La [documentazione completa di AAPS](../index.md)
* L'[OpenAPS Reference Design](https://OpenAPS.org/reference-design/), che spiega come OpenAPS è progettato per la sicurezza: https://openaps.org/reference-design/
* La [documentazione completa di OpenAPS](https://openaps.readthedocs.io/en/latest/index.html) 
  * Vedi [come AAPS trasforma le previsioni in una decisione di dosaggio](#aaps-screens-how-predictions-become-a-dosing-decision) in questa documentazione, oppure la [documentazione determine-basal di OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html#understanding-the-determine-basal-logic) per l'algoritmo sottostante in tutti i dettagli tecnici