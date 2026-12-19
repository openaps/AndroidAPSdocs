# Nightscout

(Nightscout-security-considerations)=

## Considerazioni sulla sicurezza

Nightscout è il server di report e monitoraggio di **AAPS**: **AAPS** ci carica i tuoi dati e tu o chi si prende cura di te li guardate sul sito di Nightscout o nelle app per chi segue. Contiene i tuoi dati medici, i profili e le terapie, quindi conviene pensare a come proteggere il tuo sito Nightscout.

In **AAPS** 4 il controllo remoto non passa dal sito di Nightscout. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). I comandi remoti arrivano invece da un **AAPSClient** accoppiato: vedi [Controllo Master ↔ Client](#client-master-control).

Usa la massima cautela se usi Nightscout come sorgente di dati glicemia per AAPS.

### Impostazioni di Nightscout

Puoi negare l'accesso pubblico al tuo sito Nightscout usando i [ruoli di autenticazione](https://nightscout.github.io/nightscout/security): condividi il tuo URL solo con un token `readable`, mai con un token `admin`.

`API_SECRET` di Nightscout è la password principale del tuo sito: non condividerla in pubblico.

(Nightscout-aaps-settings)=

### Impostazioni di AAPS

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Altre impostazioni di sicurezza

Tieni il telefono aggiornato come descritto in [prima di tutto la sicurezza](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Configurazione manuale di Nightscout

Si presume che tu abbia già un sito Nightscout; se non è così, visita la pagina di [Nightscout](http://nightscout.github.io/nightscout/new_user/) per le istruzioni complete di configurazione. Le istruzioni qui sotto sono impostazioni da aggiungere anche al tuo sito Nightscout. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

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