# Nightscout

(Nightscout-security-considerations)=

## Considerazioni sulla sicurezza

Nightscout è il server di report e monitoraggio di **AAPS**: **AAPS** ci carica i tuoi dati e tu o chi si prende cura di te li guardate sul sito di Nightscout o nelle app per chi segue. Contiene i tuoi dati medici, i profili e le terapie, quindi conviene pensare a come proteggere il tuo sito Nightscout.

In **AAPS** 4 il controllo remoto non passa dal sito di Nightscout. Quando il controllo client è attivo ([modalità rinforzata](#client-master-control-hardened-mode)), le terapie o i target scritti direttamente in Nightscout **non vengono applicati** da **AAPS**. I comandi remoti arrivano invece da un **AAPSClient** accoppiato: vedi [Controllo Master ↔ Client](#client-master-control).

Usa la massima cautela se usi Nightscout come sorgente di dati glicemia per AAPS.

### Impostazioni di Nightscout

Puoi negare l'accesso pubblico al tuo sito Nightscout usando i [ruoli di autenticazione](https://nightscout.github.io/nightscout/security): condividi il tuo URL solo con un token `readable`, mai con un token `admin`.

`API_SECRET` di Nightscout è la password principale del tuo sito: non condividerla in pubblico.

(Nightscout-aaps-settings)=

### Impostazioni di AAPS

Accettare dati da Nightscout (cambi di profilo, terapie, ...) è facoltativo ed è disattivato per impostazione predefinita. Gli interruttori descritti qui sotto sono nascosti quando il controllo client è attivo (modalità rinforzata) e nella [modalità semplice](#preferences-simple-mode).

* Apri le impostazioni **Sincronizzazione** del plugin NSClientV3 in uno di questi modi: 1) **Impostazioni** (icona dell'ingranaggio nella schermata principale) -> **NSClientV3** -> **Sincronizzazione**, oppure 2) **Configurazione** (menu ☰) -> **Comunicazione** -> "**Impostazioni**" sotto NSClientV3.
* Attiva "Carica dati su NS".
* "Carica dati BG su NS" si trova nelle impostazioni della tua sorgente glicemia (**Configurazione → Sorgente Glicemia → Impostazioni**). Attivala, a meno che la sorgente di dati glicemia di AAPS sia Nightscout: in quel caso **non** attivarla.
* Non attivare "Ricevi dati CGM da NS" a meno che Nightscout sia la tua sorgente di dati glicemia.

#### Non sincronizzare da Nightscout

Se tieni disattivate tutte le opzioni "Ricevi … da NS", nessuna modifica fatta in Nightscout sarà usata da AAPS:

![Solo caricamento su Nightscout](../images/preferences/settings_nsclient_sync.png)

#### Accetta le modifiche da Nightscout

Attivando queste opzioni puoi cambiare le impostazioni di AAPS tramite Nightscout, per esempio modificare e cambiare i profili, impostare Target Temporanei e aggiungere carboidrati, che AAPS terrà in considerazione. Si vedono solo quando il controllo client e la modalità semplice sono disattivati.  
Tieni presente che le terapie con insulina saranno usate solo per calcoli come "Non fare il bolo, solo registrare".

![Opzioni di ricezione di Nightscout attive](../images/NSsafety3.png)

### Altre impostazioni di sicurezza

Tieni il telefono aggiornato come descritto in [prima di tutto la sicurezza](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Configurazione manuale di Nightscout

Si presume che tu abbia già un sito Nightscout; se non è così, visita la pagina di [Nightscout](http://nightscout.github.io/nightscout/new_user/) per le istruzioni complete di configurazione. Le istruzioni qui sotto sono impostazioni da aggiungere anche al tuo sito Nightscout. Il tuo sito Nightscout deve essere almeno alla versione 15: controlla di usare l'[ultima versione](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), altrimenti nell'app AAPS riceverai un messaggio di errore.

* [Modifica le tue variabili](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Aggiungi o modifica le variabili così:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Si possono impostare vari allarmi per [monitorare il micro](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring); si consiglia in particolare quello per la % della batteria: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Salva le modifiche. Ora il tuo sito Nightscout dovrebbe mostrare le pills. Puoi forzarne la visualizzazione predefinita aggiungendole in `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Pills di Nightscout](../images/nightscout1.png)

## Nightscout come SaaS a pagamento (Software as a Service)

Usa l'interfaccia web del fornitore per impostare le variabili. Se serve, contatta il supporto del fornitore.