# Comandi SMS

```{contents} Table of contents
:depth: 2
```

La maggior parte delle modifiche da remoto (target temporanei, carboidrati, cambi profilo e, quando il client è accoppiato, boli) si può fare con l'[app **AAPSClient**](../RemoteFeatures/RemoteMonitoring.md) su un telefono Android con connessione internet, vedi [Controllo Master ↔ Client](#client-master-control) (è in sviluppo una versione di **AAPSClient** per iPhone, vedi [AAPSClient](AapsClient.md)). I comandi SMS restano un'alternativa che funziona senza internet, e sono l'unica opzione remota se usi un iPhone come follower e non hai ancora **AAPSClient**.

**I comandi SMS sono molto utili:**
1. Per il controllo remoto di routine

2. Se vuoi erogare un bolo da remoto senza un **AAPSClient** accoppiato

3. In una zona con poca copertura internet, dove gli SMS passano ma la rete dati è limitata. È molto utile quando vai in zone isolate (per esempio in campeggio o a sciare).

4. Se il tuo altro metodo di controllo remoto (**AAPSClient**) non funziona temporaneamente

## Prima di tutto la sicurezza

Se abiliti **Comunicazioni SMS** in **AAPS**, tieni presente che il telefono impostato per dare i comandi remoti potrebbe essere rubato e/o usato da un'altra persona. Blocca sempre il telefono almeno con un PIN. Sono molto consigliati una password robusta e/o il blocco biometrico. Assicurati che sia diversa dalla password master dell'APK (la password richiesta per esportare le impostazioni di **AAPS**).

Inoltre, è consigliato consentire un [secondo numero di telefono](#SMSCommands-authorized-phone-numbers) per i comandi SMS. In questo modo puoi usare il secondo numero per [disattivare](#SMSCommands-other) Comunicazioni SMS nel caso il tuo telefono remoto principale venga compromesso.

Il tempo minimo predefinito tra due comandi di bolo è di 15 minuti, contati dal momento in cui il micro accetta un bolo. Per motivi di sicurezza devi aggiungere almeno due numeri di telefono autorizzati per ridurre questo tempo di attesa. Se provi a erogare di nuovo un bolo da remoto entro 15 minuti dal bolo precedente, ricevi la risposta “Bolo remoto non disponibile. Riprova più tardi”

AAPS ti avvisa con un SMS anche quando i tuoi comandi remoti, come un bolo o un cambio profilo, sono stati eseguiti. È consigliabile configurare l'invio dei messaggi di conferma ad almeno due numeri di telefono diversi, nel caso uno dei telefoni riceventi venga rubato.

**Se eroghi un bolo con i comandi SMS, devi inserire i carboidrati separatamente (secondo SMS, AAPSClient...)!** Se non lo fai, l'insulina attiva (IOB) sarà corretta ma i CHO attivi (COB) troppo bassi, e questo può impedire un bolo di correzione, perché **AAPS** pensa che tu abbia troppa insulina attiva.

Per i comandi sensibili devi usare un'app di autenticazione con password monouso a tempo, per aumentare la sicurezza.

Se vuoi togliere a un telefono di un caregiver la possibilità di inviare comandi SMS, usa il pulsante di emergenza “[Resetta autenticatori](#sms-commands-authenticator-setup)” in **AAPS** oppure invia il comando SMS “[SMS stop](#SMSCommands-other)”. Se resetti gli autenticatori, TUTTI i telefoni dei caregiver diventano non validi. Dovrai configurarli di nuovo.

## Configura i comandi SMS

```{contents} The overall process is as follows
:depth: 1
:local: true
```

(sms-commands-authenticator-setup)=
### Configurazione autenticatore

L'autenticazione a due fattori serve a migliorare la sicurezza.

Sul telefono del caregiver scarica (dall'App Store o da Google Play) e installa un'app di autenticazione. Alcune app gratuite molto usate sono:
  - [Authy](https://authy.com/download/)
  - Google Authenticator - [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) / [iOS](https://apps.apple.com/de/app/google-authenticator/id388497605)
  - [LastPass Authenticator](https://lastpass.com/auth/)
  - [FreeOTP Authenticator](https://freeotp.github.io/)

Queste app producono una password monouso di 6 cifre, valida per poco tempo, come quelle di home banking o degli acquisti online. Puoi usare un'altra app di autenticazione, purché supporti i token TOTP RFC 6238. Microsoft Authenticator non funziona.

### Controlla le impostazioni del telefono

Sul telefono vai in **App > AAPS > Permessi**. Assicurati che **SMS** e **Telefono** siano consentiti.

![immagine](../images/remote_control_and_following/remote-control-08.png)

```{admonition} "App was denied access to SMS"
:class: tip
Android può bloccare l'autorizzazione **SMS** per le app che non sono state installate da uno store, come **AAPS**. Se vedi questo messaggio quando concedi l'autorizzazione **SMS**, apri **Impostazioni > App > AAPS** sul telefono, tocca il menu **⋮** (in alto a destra) e seleziona **Consenti impostazioni con restrizioni**. Poi concedi di nuovo l'autorizzazione **SMS**.
```

![All'app è stato negato l'accesso agli SMS](../images/remote_control_and_following/sms_permission_restricted.png)

### Sincronizzazione di data e ora

L'ora dei due telefoni deve essere sincronizzata. La soluzione migliore è impostarla automaticamente dalla rete. Differenze di orario possono causare problemi di autenticazione.

Sia sul telefono con **AAPS** sia su quello del caregiver, controlla che data e ora siano sincronizzate. Come farlo dipende dal tuo dispositivo: potresti dover provare impostazioni diverse.

Esempio (per Samsung S23): **Impostazioni > Gestione generale > Data e ora**: assicurati che **Data e ora automatiche** sia attivo.

Alcune opzioni potrebbero essere disattivate (in grigio), perché serve l'amministratore di un account famiglia se il telefono è configurato come account di un minore. Su un iPhone del caregiver o del genitore, questa impostazione si chiama “Imposta automaticamente”. Se non sei sicuro che i telefoni siano sincronizzati, non preoccuparti: puoi configurare i comandi SMS e risolvere i problemi dopo, se ne compaiono (chiedi aiuto se serve).

### Impostazioni di AAPS

Ora che hai controllato le impostazioni del telefono, nell'app **AAPS** vai in [**Configurazione** → **Comunicazione**](../SettingUpAaps/ConfigBuilder.md) e abilita il plugin **Comunicazioni SMS**.

Apri le impostazioni di **Comunicazioni SMS**.

Abilita **Consenti comandi remoti tramite SMS**. Le opzioni **PIN obbligatorio aggiuntivo a fine token** e **Configurazione autenticatore** compaiono solo dopo averlo abilitato:

![Impostazioni di Comunicazioni SMS](../images/remote_control_and_following/sms_communicator_settings.png)

(SMSCommands-authorized-phone-numbers)=
#### Numeri di telefono consentiti

Inserisci il numero di telefono dei caregiver. Includi il prefisso internazionale ed escludi lo “0” iniziale del numero, come in questi esempi:
* Numero del Regno Unito: +447976304596
* Numero degli Stati Uniti: +11234567890
* Numero della Francia: +33612344567
* _ecc._

Nota che il “+” davanti al numero può essere richiesto o no, a seconda del tuo paese. Per scoprirlo, invia un SMS di prova: il formato ricevuto compare nella schermata del plugin **Comunicazioni SMS** (**Configurazione** → **Comunicazione** → **Comunicazioni SMS** → **Apri plugin**).

Se devi aggiungere più di un numero, separali con un punto e virgola, **SENZA spazi tra i numeri** (è fondamentale!). Seleziona **OK**:

![Numeri di telefono consentiti](../images/remote_control_and_following/sms_allowed_numbers.png)

#### Distanza min bolo remoto

- Puoi definire il ritardo minimo (in minuti) tra due boli inviati tramite SMS.
- Per motivi di sicurezza devi aggiungere almeno due numeri di telefono autorizzati per modificare questo valore.

#### PIN obbligatorio aggiuntivo a fine token

Per motivi di sicurezza, dopo il codice di risposta deve esserci un PIN. Scegli un PIN che tu (e gli altri caregiver) userete alla fine del codice dell'autenticatore quando invii un comando SMS.

Requisiti del PIN:

* almeno 6 cifre
* solo cifre

Per un PIN più sicuro, non ripetere troppe volte la stessa cifra (_ad es._ 111111) e non usare una sequenza (_ad es._ 123456).

![PIN obbligatorio aggiuntivo a fine token](../images/remote_control_and_following/sms_pin.png)

#### Configurazione autenticatore

* Tocca **Configurazione autenticatore** e segui le istruzioni passo passo sullo schermo.
* Apri l'app di autenticazione installata sul _telefono del caregiver_, configura una nuova connessione e
* Con il telefono del caregiver scansiona il codice QR mostrato sotto **2. Scansiona il codice per configurare i codici OTP di AAPS**.

![Configurazione dell'autenticatore con il codice QR](../images/remote_control_and_following/sms_authenticator_setup.png)

* Sotto **3. Prova One-Time-Password** inserisci la password monouso dell'app di autenticazione sul telefono del caregiver, seguita dal tuo PIN, in **Codice controllo**:

Esempio:
* Il token dell'app di autenticazione è 457051
* Il tuo PIN obbligatorio è 2401
* Codice controllo: 4570512401

Se l'inserimento è corretto, il testo rosso “WRONG PIN” (PIN ERRATO) diventa automaticamente un “OK” verde. **Non c'è nessun pulsante da premere!** La procedura è ormai completa: dopo aver inserito il codice non devi premere nessun pulsante “OK”:

![Prova One-Time-Password e Resetta autenticatori](../images/remote_control_and_following/sms_authenticator_test.png)

Ora i comandi SMS dovrebbero essere configurati.

Usa il pulsante **Resetta autenticatori** in fondo alla schermata **Configurazione autenticatore** se vuoi rimuovere gli autenticatori configurati. (Se resetti gli autenticatori, tutti quelli già configurati diventano non validi. Dovrai configurarli di nuovo.)

## Uso dei comandi SMS

### Primi passi con i comandi SMS

1)  Per controllare di aver configurato tutto correttamente, prova la connessione scrivendo “bg” in un SMS dal telefono del caregiver al telefono con **AAPS**. Dovresti ricevere una risposta simile a questa:

![immagine](../images/remote_control_and_following/remote-control-06.png)

Se non ricevi nessuna risposta, controlla la sezione [Risoluzione problemi](#SMSCommands-troubleshooting) qui sotto.

2)  Ora prova un comando SMS che richiede l'autenticatore, _ad es._ “target hypo”. Il telefono del caregiver riceverà un messaggio che ti chiede di inserire la **password di sei cifre dell'autenticatore** dall'app di autenticazione, seguita dal **PIN** segreto aggiuntivo che conoscono solo i caregiver/follower (in totale una stringa di dodici cifre, se il tuo PIN ha 6 cifre).

La prima volta che invii un comando SMS, provalo con il telefono con **AAPS** a portata di mano, per vedere come funziona:

![immagine](../images/remote_control_and_following/remote-control-16.png)

Il telefono del caregiver riceverà da **AAPS** un SMS di risposta che conferma se il comando SMS remoto è stato eseguito con successo.

Se il comando riesce, ricevi una risposta che lo conferma. Se c'è un problema, ricevi un messaggio di errore. Vedi [Risoluzione problemi](#SMSCommands-troubleshooting) qui sotto per gli errori più comuni.

**Suggerimento**: se invii molti SMS, può essere utile avere SMS illimitati nel piano telefonico (per ogni telefono usato).

### Erogare i boli del pasto con i comandi SMS

Puoi erogare un bolo da remoto con i **comandi SMS** o con un **AAPSClient** accoppiato (vedi [Controllo Master ↔ Client](#client-master-control)); non si può fare dal sito Nightscout. Anche i carboidrati si possono dichiarare con gli SMS o con **AAPSClient**. Con gli SMS non puoi inviare insieme i comandi dei carboidrati e dell'insulina in un unico messaggio. Devi inviarli separatamente, così:

1)  Invia il bolo di insulina (_ad es._ “bolus 2” comanda un bolo di 2 unità) con i comandi SMS: equivale a **Trattamenti** → **Insulina** in **AAPS**. 2)  Invia i carboidrati (_ad es._ “carbs 20” dichiara 20 g di carboidrati). Equivale a **Trattamenti** → **Carboidrati** in **AAPS**.

Per evitare le ipoglicemie conviene partire con prudenza, erogando **meno insulina** di quella necessaria secondo il tuo rapporto insulina/carboidrati, perché non tieni conto della glicemia attuale né del suo andamento.

**L'ordine in cui invii questi comandi è importante**. Se dichiari una grande quantità di carboidrati in qualsiasi modo e gli SMB sono abilitati, **AAPS** può rispondere subito erogando un bolo parziale di insulina. Quindi, se provi a inviare un bolo di insulina _dopo_ aver dichiarato i carboidrati, puoi avere un ritardo fastidioso e il messaggio “bolo in corso”, e poi devi controllare cosa è stato erogato come SMB. Oppure, se non ti accorgi che un SMB è in erogazione e anche il tuo bolo va a buon fine, per quel pasto può essere erogata troppa insulina. Perciò, se eroghi i boli del pasto da remoto, invia sempre il bolo di insulina _prima_ di dichiarare i carboidrati. Se preferisci, puoi combinare **AAPSClient** con i comandi SMS: i carboidrati inseriti su un **AAPSClient** accoppiato non richiedono un codice di autenticazione e quindi sono più rapidi dei comandi SMS. I carboidrati o gli altri trattamenti inseriti sul sito Nightscout **non** vengono applicati mentre il controllo client è attivo; **AAPS** è allora in [modalità protetta](#client-master-control-hardened-mode).

(SMSCommands-commands)=
## Comandi

```{contents} List of command groups
:depth: 1
:local: true
```

I comandi vanno inviati in inglese; la risposta sarà nella tua lingua se la stringa di risposta è già [tradotta](#translations-translate-strings-for-AAPS-app). I comandi non fanno differenza tra maiuscole e minuscole: puoi usare il minuscolo o il maiuscolo.

![Esempio di comandi SMS](../images/remote_control_and_following/SMSCommands.png)

Le **tabelle dei comandi SMS** qui sotto mostrano tutti i comandi SMS possibili. Per capire meglio, sono dati dei _valori di esempio_. I comandi accettano gli stessi intervalli di valori (target, percentuale del profilo ecc.) consentiti nell'app **AAPS**.

(authentication-or-not)=
### Autenticazione o no?

Alcuni comandi SMS danno una risposta immediata, altri richiedono una **autenticazione** forte con l'app di autenticazione. Una semplice richiesta come “**BG**” (che chiede l'aggiornamento della glicemia attuale) è veloce da scrivere, non richiede autenticazione e restituisce le informazioni di stato di **AAPS** mostrate qui sotto:

![immagine](../images/remote_control_and_following/remote-control-06.png)

I comandi che richiedono più sicurezza chiedono di inserire un codice, per esempio:

![SMS autenticato](../images/remote_control_and_following/remote-control-07.png)

La colonna *Auth* nelle tabelle qui sotto indica se per ogni comando serve questa autenticazione forte.

### Dati CGM

| Comando    | Auth | Funzione e *risposta*                                                                                                                                                                                                                                |
| ---------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BG         | No   | Restituisce: ultimo BG, delta, insulina attiva (IOB, bolo e basale), CHO attivi (COB)<br/>*Ultimo BG: 5.6 4min fa, Delta: -0,2 mmol, IOB: 0.20U (Bolo: 0.10U Basale: 0.10U)*                                                                   |
| CAL 5.6/90 | Sì   | Calibra il CGM con un valore di 5,6/90<br/>(usa il valore adatto alle tue unità di glicemia)<br/>Funziona solo se configurato correttamente in **AAPS**.<br/>*Calibrazione inviata. La ricezione deve essere abilitata in xDrip+.* |

### Micro

| Comando              | Auth | Funzione e *risposta*                                                                                  |
| -------------------- | ---- | ------------------------------------------------------------------------------------------------------ |
| PUMP                 | No   | Ultima conn: 1 min fa<br/>Temp: 0.00U/h @11:38 5/30min<br/>IOB: 0.5U Reserv: 34U Batt: 100 |
| PUMP DISCONNECT *30* | Sì   | Per disconnettere il micro per *30* minuti                                                             |
| PUMP CONNECT         | Sì   | Micro riconnesso                                                                                       |

### Basale

| Comando           | Auth | Funzione e *risposta*                        |
| ----------------- | ---- | -------------------------------------------- |
| BASAL 0.3         | Sì   | Per avviare una basale di 0,3 U/h per 30 min |
| BASAL 0.3 20      | Sì   | Per avviare una basale di 0,3 U/h per 20 min |
| BASAL 30%         | Sì   | Per avviare una basale al 30% per 30 min     |
| BASAL 30% 50      | Sì   | Per avviare una basale al 30% per 50 min     |
| BASAL STOP/CANCEL | Sì   | Per fermare la basale temporanea             |

Alcuni micro accettano una basale temporanea solo in percentuale, altri solo in U/h. Se usi l'altra forma, **AAPS** risponde *"This pump takes a temp basal only in percent, not in U/h."* (o il contrario) e non imposta nulla. La durata deve essere un multiplo del passo di durata della basale temporanea del tuo micro.


### Loop

| Comando           | Auth | Funzione e *risposta*                                                                                                                                                                                                                                                                          |
| ----------------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LOOP STATUS       | No   | La risposta dipende dallo stato attuale:<br/> - *Il loop è disabilitato* se il loop è disabilitato<br/> - *Il loop è abilitato* se il loop è chiuso, aperto o in LGS<br/> - *Micro disconnesso* se il micro è disconnesso<br/> - *Sospeso (10 m)* se il loop è sospeso |
| LOOP STOP/DISABLE | Sì   | Il micro tornerà alla basale preprogrammata.<br/>*Il loop è stato disabilitato*                                                                                                                                                                                                          |
| LOOP SUSPEND 20   | Sì   | *Loop sospeso*                                                                                                                                                                                                                                                                                 |
| LOOP RESUME       | Sì   | *Loop ripreso*                                                                                                                                                                                                                                                                                 |
| LOOP CLOSED       | Sì   | *Modalità di esecuzione corrente: Loop chiuso*                                                                                                                                                                                                                                                 |
| LOOP LGS          | Sì   | *Modalità di esecuzione corrente: Sospensione a glicemia bassa (LGS)*                                                                                                                                                                                                                          |

### Bolo

Il bolo remoto non è consentito entro 15 min (questo valore si può modificare solo se hai aggiunto 2 numeri di telefono) dopo l'ultimo comando di bolo o altri comandi remoti! In questo caso la risposta sarà *Bolo remoto non disponibile. Riprova più tardi.* Questa risposta arriva anche quando il micro sta erogando un bolo.

| Comando              | Auth | Funzione e *risposta*                                                                                                                                                     |
| -------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BOLUS 1.2            | Sì   |                                                                                                                                                                           |
| BOLUS 0.60 MEAL      | Sì   | Eroga il bolo specificato di 0,60 U<br/>**e** imposta il [Target Temporaneo Pasto a breve](#TempTargets-eating-soon-temp-target)                                    |
| CARBS 5              | Sì   | Per inserire 5 g, senza bolo                                                                                                                                              |
| CARBS 5 17:35/5:35PM | Sì   | Per inserire 5 g alle 17:35.<br/>Il formato dell'ora accettato dipende<br/> dall'impostazione dell'ora (12h/24h) del telefono.                                |
| EXTENDED 2 120       | Sì   | Per avviare un bolo esteso di 2 U per 120 min.<br/>Solo per [micro compatibili](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only). |
| EXTENDED STOP/CANCEL | Sì   | Per fermare il bolo esteso                                                                                                                                                |

### Profilo

| Comando        | Auth | Funzione e *risposta*                                                                                                                             |
| -------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| PROFILE STATUS | No   | Profilo corrente e percentuale                                                                                                                    |
| PROFILE LIST   | No   | L'elenco attuale dei profili in **AAPS**, ad es.:<br/>1. Profile1<br/> 2. Profile2                                                    |
| PROFILE 1      | Sì   | Per passare al profilo 1 dell'elenco.<br/>Usa i numeri restituiti da **PROFILE LIST**,<br/>non i nomi dei profili come li hai salvati |
| PROFILE 2 30   | Sì   | Per passare a Profile2 al 30%                                                                                                                     |

La percentuale deve essere tra 30 e 250 %, come nell'app. Un valore fuori da questo intervallo viene rifiutato prima che ti venga chiesto il codice di autenticazione.

### Target Temporanei

| Comando                   | Auth | Funzione e *risposta*                                 |
| ------------------------- | ---- | ----------------------------------------------------- |
| TARGET MEAL/ACTIVITY/HYPO | Sì   | Per impostare il Target Temporaneo MEAL/ACTIVITY/HYPO |
| TARGET STOP/CANCEL        | Sì   | Per annullare il Target Temporaneo                    |


(SMSCommands-other)=
### Altro

| Comando          | Auth | Funzione e *risposta*                                                                                                                                                                                                                                                                         |
| ---------------- | ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RESTART          | Sì   | Riavvia AAPS. Utile se hai problemi che di solito si risolvono con un riavvio.                                                                                                                                                                                                                |
| SMS DISABLE/STOP | Sì   | Per disattivare il servizio SMS remoto, rispondi con il codice.<br/>Ricorda che potrai riattivarlo<br/>solo direttamente dallo smartphone master con **AAPS**.                                                                                                                    |
| HELP             | No   | Restituisce tutte le funzioni disponibili per le richieste:<br/>BG, LOOP, PUMP, BASAL, BOLUS, EXTENDED, CAL, PROFILE, TARGET, SMS, CARBS, HELP, RESTART<br/>Invia poi il comando ***HELP ***FUNCTION****** per elencare<br/>tutte le opzioni disponibili in questa sezione. |
| HELP BOLUS       |      | *BOLUS 1.2<br/>BOLUS 1.2 MEAL*                                                                                                                                                                                                                                                          |

(SMSCommands-troubleshooting)=
## Risoluzione problemi e domande frequenti

```{contents} List of questions and issues
:depth: 1
:local: true
```

### Cosa _non_ si può fare con i comandi SMS?

1)  **Non puoi impostare un cambio profilo _temporaneo_** (per esempio “profile exercise” per 60 minuti), anche se puoi passare in modo permanente a “profile exercise”. I cambi profilo temporanei si possono invece impostare con **AAPSClient**.

2)  **Non puoi annullare le automazioni** né **impostare target personalizzati**, ma ci sono soluzioni approssimative: Per esempio, immagina che il target normale del profilo sia 5,5. Hai impostato in AAPS un'automazione che imposta sempre un target alto di 7,0 tra le 14:30 e le 15:30, per via di un'ora di sport a scuola, e una condizione dell'automazione è che “non esista un target temporaneo”. Questa settimana ti dicono all'ultimo momento che l'ora di sport è annullata e sostituita da una pizzata, ma tuo figlio è già a scuola con il telefono con **AAPS**. Se il target temporaneo alto di 7,0 è avviato dall'automazione e tu lo annulli (sul telefono con **AAPS** o da remoto), le condizioni dell'automazione sono ancora valide e **AAPS** reimposterà semplicemente il target alto un minuto dopo.

**Se hai accesso al telefono con AAPS**, puoi disattivare/modificare l'automazione oppure, se non vuoi farlo, impostare un nuovo target temporaneo di 5,6 per 60 min toccando il target nella schermata principale, o da **Gestisci** → **Target Temporaneo**. Così l'automazione non potrà impostare il target alto di 7,0.

**Se non hai accesso al telefono con AAPS**, puoi usare i comandi SMS per una soluzione approssimativa: per esempio il comando “target meal” imposta un target di 5,0 per 45 min (gli altri target predefiniti sono 8,0 per activity o hypo, vedi la tabella). Però con i comandi SMS non puoi indicare un valore di target _specifico_ (per esempio 5,6 per 60 minuti): per farlo devi usare **AAPSClient**.

### Cosa succede se cambio idea su un comando che ho appena inviato?

**AAPS** eroga solo l'ultimo comando ricevuto. Quindi, se scrivi “bolus 1.5” e poi, senza autenticarti, invii un nuovo comando “bolus 1”, il comando precedente da 1,5 viene ignorato. **AAPS** invia sempre al telefono del caregiver una risposta che conferma il comando SMS prima di chiederti il codice di autenticazione, e un'altra risposta dopo l'azione.

### Perché non ho ricevuto risposta a un comando SMS?

Può dipendere da uno di questi motivi:

1)  Il messaggio non è arrivato al telefono (problemi di rete). 2)  **AAPS** sta ancora elaborando la richiesta (_ad es._ un bolo, che può richiedere un po' di tempo a seconda della velocità di erogazione). 3)  Il telefono con **AAPS** non ha una buona connessione Bluetooth con il micro quando riceve il comando, e il comando non è riuscito (di solito questo fa suonare un allarme sul telefono con **AAPS**).

### Nessuna risposta ai comandi SMS

Sul telefono del caregiver e/o su quello con **AAPS**, prova a disattivare queste opzioni:
* **Invia come messaggio chat** ![Disattiva SMS come messaggio chat](../images/remote_control_and_following/SMSdisableChat.png)
* Se usi l'app Messaggi di Android o di Google, disattiva gli RCS:
  - apri la conversazione SMS specifica in Messaggi
  - Tocca i tre puntini in alto a destra
  - seleziona "Dettagli"
  - Attiva "Invia solo SMS e MMS" ![Disattiva RCS come messaggio chat](../images/remote_control_and_following/SMSdisableRCS.png)

### Errori durante l'esecuzione dei comandi

Ci sono diversi motivi per cui il comando può non riuscire:

* La configurazione dei comandi SMS non è completa o non è corretta
* Hai inviato un comando con un formato sbagliato (per esempio “disconnect pump 45” invece di “pump disconnect 45”)
* Hai usato un codice dell'autenticatore sbagliato o scaduto (di solito conviene aspettare qualche secondo un codice nuovo, se quello attuale sta per scadere)
* Il codice+PIN era corretto, ma l'SMS è partito o arrivato in ritardo, e per questo **AAPS** ha calcolato che il codice dell'autenticatore era scaduto
* Il telefono con **AAPS** è fuori portata o senza contatto con il micro
* Il sistema sta già erogando un bolo

Gli errori più comuni sono mostrati negli esempi qui sotto:

![immagine](../images/remote_control_and_following/remote-control-17.png)

### Come posso fermare un comando già autenticato?

Non puoi. Però puoi annullare un bolo inviato con un SMS direttamente sul telefono con **AAPS**, annullandolo nel popup di erogazione, se sei abbastanza veloce. Molti comandi SMS (a parte i boli e la dichiarazione dei carboidrati) si possono annullare facilmente, oppure si può intervenire per ridurne gli effetti non voluti se si sbaglia.

Anche per gli errori nei boli e nei carboidrati puoi comunque intervenire. Per esempio, se hai dichiarato 20 g di carboidrati ma tuo figlio ne mangia solo 10, e tu (o un caregiver presente) non puoi eliminare il trattamento direttamente sul telefono con **AAPS**, puoi impostare un target temporaneo alto o un profilo ridotto, per spingere **AAPS** a essere meno aggressivo.

### SMS multipli

Se ricevi più volte lo stesso messaggio (_ad es._ un cambio profilo), forse hai creato per sbaglio un ciclo con altre app. Per esempio potrebbe essere xDrip. In tal caso assicurati che xDrip (o qualsiasi altra app) non carichi i trattamenti su NightScout.

Se l'altra app è installata su più telefoni, disattiva il caricamento su tutti.

(sms-commands-too-many-messages)=
### Ricevo troppi messaggi dai comandi SMS. Posso ridurne la frequenza o farli smettere?

Usare i comandi SMS può generare molti messaggi automatici dal telefono con **AAPS** al telefono del caregiver. Riceverai anche messaggi come “Profilo basale aggiornato nel micro” se in **AAPS** hai delle automazioni. Se invii molti SMS, può essere utile avere SMS illimitati nel piano telefonico del telefono con **AAPS** (e di ogni telefono dei caregiver), e disattivare notifiche, allarmi o vibrazioni degli SMS su tutti i telefoni. Non è possibile usare i comandi SMS senza ricevere questi aggiornamenti. Per questo, se tuo figlio è abbastanza grande, potresti preferire un altro modo per comunicare direttamente con lui, al posto degli SMS. Le app di comunicazione alternative più usate dai caregiver di **AAPS** sono WhatsApp, LINE, Telegram e Facebook Messenger.

È possibile disattivare l'SMS "Profilo basale aggiornato nel micro", quando il cambio profilo arriva da Nightscout. Per farlo, crea un file che si chiama **esattamente** `do_not_send_sms_on_profile_change` nella cartella `extra` della tua cartella AAPS.
