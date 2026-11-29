# Cambio di fuso orario e ora legale

Quando cambia il fuso orario del telefono, circa 10 secondi dopo **AAPS** ricalcola da zero **IOB**, basale e sensibilità del passato. Mentre il calcolo è in corso, i grafici e i valori nella schermata principale possono impiegare un attimo ad aggiornarsi.

(timezone-traveling-with-pumps)=

## Cambio di fuso orario per Omnipod Dash

* Aggiorna lo stato del micro in **Gestisci → Micro**
* Seleziona temporaneamente un **Profilo** diverso, poi torna al **Profilo** originale o a quello che vuoi usare

## Cambio di fuso orario per DanaR, DanaR coreano

Cambiare fuso orario sul telefono non è un problema, perché il micro non usa lo storico

(timezone-traveling-danarv2-danars)=

## Cambio di fuso orario per DanaRv2, DanaRS, Dana-i

Questi micro richiedono particolare attenzione, perché **AAPS** usa lo storico del micro, ma i record nel micro non hanno l'indicazione del fuso orario. **Questo significa che se cambi il fuso orario sul telefono, i record vengono letti con un fuso orario diverso e risultano doppi.**

Per evitarlo ci sono due possibilità:

### Opzione 1: mantieni l'ora di casa e sfasa il profilo

* Disattiva "Data e ora automatiche" nelle impostazioni del telefono (cambio manuale del fuso orario).

* Per tutto il viaggio il telefono deve mantenere l'ora standard di casa.

* Sfasa il tuo **Profilo** in base alla differenza tra l'ora di casa e quella di destinazione.
   
   * Tocca il nome del **Profilo** nella schermata principale per aprire la [schermata Profilo](#ProfileSwitch-manage-v4)
   * Seleziona il tuo **Profilo** e tocca **▶ Attiva**
   * Imposta lo '**Sfasamento temporale**' in base alla tua destinazione e tocca **Attiva**.
   
   ![Cambio profilo con sfasamento temporale](../images/v4/Profiles/ProfileSwitchTimeShift2.png)
   
   * Per esempio Vienna -> New York: **Cambio profilo** di +6 ore
   * Per esempio Vienna -> Sydney: **Cambio profilo** di -8 ore

### Opzione 2: cancella lo storico del micro

* Disattiva "Data e ora automatiche" nelle impostazioni del telefono (cambio manuale del fuso orario)

Quando scendi dall'aereo:

* spegni il micro
* cambia il fuso orario sul telefono
* spegni il telefono e accendi il micro
* cancella lo storico nel micro
* cambia l'ora nel micro
* accendi il telefono
* lascia che il telefono si connetta al micro e ne regoli l'ora con precisione

(timezone-traveling-insight)=

## Cambio di fuso orario per Insight

Il driver regola automaticamente l'ora del micro su quella del telefono.

L'Insight registra nello storico anche i momenti in cui l'ora è stata cambiata, con l'ora vecchia e quella nuova. Così **AAPS** può stabilire l'ora corretta nonostante il cambio dell'ora.

Può causare imprecisioni nei **TDD**. Ma non dovrebbe essere un problema.

Quindi chi usa l'Insight non deve preoccuparsi dei cambi di fuso orario e di ora. C'è una sola eccezione: l'Insight ha una piccola batteria interna che alimenta l'orologio e altre funzioni mentre cambi la batteria "vera". Se il cambio della batteria dura troppo, questa batteria interna si scarica, l'orologio si azzera e dopo aver inserito la batteria nuova ti viene chiesto di inserire ora e data. In questo caso AAPS ignora nei calcoli tutte le voci precedenti al cambio batteria, perché non può stabilire con certezza l'ora corretta.

## Cambio di fuso orario per Accu-Chek Combo

Il [driver del Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) regola automaticamente l'ora del micro su quella del telefono. Il Combo non può memorizzare i fusi orari, solo l'ora locale, ed è proprio quella che il driver programma nel micro. Inoltre salva il fuso orario nelle preferenze locali di AAPS, per poter convertire l'ora locale del micro in un timestamp completo con lo scarto del fuso orario. Non devi fare nulla: se l'ora del Combo si discosta troppo da quella del telefono, il micro viene regolato in automatico.

Nota però che ci vuole un po' di tempo, perché si può fare solo in modalità terminale remoto, che in genere è lenta. È un limite del Combo che non si può superare.

## Cambio di fuso orario per Medtrum

Il driver regola automaticamente l'ora del micro su quella del telefono.

I cambi di fuso orario non danneggiano lo storico, può essere influenzato solo il TDD. Cambiare a mano l'ora del telefono può causare problemi allo storico e all'**IOB**. Se cambi l'ora a mano, ricontrolla l'**IOB**.

Quando cambia il fuso orario o l'ora, i **TBR** in corso vengono fermati.

(time-adjustment-daylight-savings-time-dst)=

## ORA LEGALE (DST)

Regolazione dell'ora per l'ora legale.

A seconda di come sono configurati il micro e il CGM, i salti di orario possono impedire a **AAPS** di funzionare correttamente. Con alcuni micro è meglio regolare il fuso orario di giorno, prima del passaggio all'ora legale, e non di notte.

### Regolazione automatica dell'ora legale per la maggior parte dei micro

* Però il **Loop** resterà disattivato per 3 ore DOPO il passaggio all'ora legale (di solito dall'una di notte in poi) e **AAPS** userà la basale di base impostata nel tuo **Profilo**. Questo avviene per motivi di sicurezza: l'**IOB** potrebbe essere troppo alto a causa di boli duplicati prima del passaggio all'ora legale.
* Dopo il passaggio all'ora legale, fai un **Cambio profilo** verso il **Profilo** desiderato per riattivare il **Loop**: tocca il nome del profilo nella schermata principale, poi il pulsante rotondo **▶** (vedi [Attivare un profilo](#ProfileSwitch-manage-v4)).
* Prima del passaggio all'ora legale riceverai anche una notifica nella schermata principale di **AAPS**: il **Loop** è stato disattivato temporaneamente. Questo messaggio appare senza bip, vibrazione o altri suoni.

Se fai un bolo con il calcolatore di **AAPS**, non usare i dati di **COB** e **IOB** se non sei sicuro che siano assolutamente corretti. Fai attenzione e non usare questa funzione per un paio d'ore dopo il passaggio all'ora legale.

### Ora legale per Accu-Chek Insight

* Il passaggio all'ora legale (DST) avviene in automatico. Non serve fare nulla.

### Ora legale per Accu-Chek Combo

* Il passaggio all'ora legale (DST) avviene in automatico. Non serve fare nulla.

### Ora legale per Medtrum

* Il passaggio all'ora legale (DST) avviene in automatico. Non serve fare nulla.

### Ora legale per Omnipod Dash

* Puoi lasciare che **AAPS** usi temporaneamente la basale di fondo dopo il cambio dell'ora legale, come spiegato sopra.
* Altrimenti, se non vuoi che **AAPS** usi temporaneamente la basale di fondo durante la notte, puoi cambiare il fuso orario il giorno prima del cambio dell'ora legale, per evitare disturbi notturni. ATTENZIONE: QUESTA OPZIONE PUÒ FAR SCADERE IL POD PRIMA DEL TEMPO. PORTA CON TE I MATERIALI DI SCORTA SE SCEGLI LA FUNZIONE QUI SOTTO.

#### Cosa fare prima del cambio dell'ora

1. Disattiva tutte le impostazioni del telefono che regolano in automatico il fuso orario, così potrai scegliere un fuso orario che non usa l'ora legale. Come attivarla dipende dal tuo telefono e dalla versione di Android.
   
   * Alcuni telefoni hanno due impostazioni: una per l'ora automatica (che idealmente deve restare attiva) e una per il fuso orario automatico (che devi DISATTIVARE: **Imposta automaticamente** sotto **Fuso orario** nella schermata qui sotto).
   * Purtroppo alcune versioni di Android hanno un solo interruttore per attivare l'impostazione automatica sia dell'ora sia del fuso orario. Per ora dovrai disattivarla.

![Screenshot_20260329-110315 (1)](../images/android_date_time_automatic.png)

2. Scegli un fuso orario che abbia la stessa ora del posto in cui ti trovi, ma che non usi l'ora legale.
   
   * Trovi l'elenco di questi paesi qui: [https://greenwichmeantime.com/countries](https://greenwichmeantime.com/countries/)
   * Per l'ora dell'Europa centrale (CET) potrebbe essere "Brazzaville" (Congo). Cambia il fuso orario del telefono su Congo.

![Screenshot_20260329-111830](../images/android_date_time_manual.png)

3. In **AAPS** aggiorna il micro e passa al **Profilo** che vuoi usare.

4. Controlla l'**IOB** e i **COB** di **AAPS**: se non sono corretti, disattiva il **Loop** almeno per la durata del DIA o del tempo massimo di assorbimento dei carboidrati (**Tempo massimo di assorbimento**), il più lungo dei due.

5. Cosa fare dopo il cambio dell'ora. Un buon momento per tornare al fuso orario locale è quando hai poca **insulina attiva (IOB)**. Per esempio un'ora prima di un pasto, come la colazione. L'ideale è avere sia i **CHO attivi (COB)** sia l'**IOB** vicini a zero.