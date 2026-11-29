# Panoramica dei componenti

**AAPS** non è solo un'applicazione (costruita da te): è uno dei moduli del tuo sistema a ciclo chiuso. Prima di scegliere i componenti, è bene leggere la documentazione di ciascuno.

![Panoramica dei componenti](../images/modules.png)

```{admonition} IMPORTANT SAFETY NOTICE
:class: important

Le funzioni di sicurezza di **AAPS** descritte in questa documentazione si basano sulle funzioni di sicurezza dell'hardware che usi per costruire il tuo sistema. Per chiudere il loop di dosaggio automatico dell'insulina è fondamentale usare solo un micro e un CGM testati, perfettamente funzionanti e approvati dalle autorità ufficiali del tuo Paese. Modifiche hardware o software a questi componenti possono causare dosaggi di insulina imprevisti e quindi un rischio significativo per te. Se trovi o ti vengono offerti micro o ricevitori CGM rotti, modificati o fatti in casa, **non usarli** per creare un sistema **AAPS**.

È altrettanto importante usare solo materiali originali, come inseritori, cannule e contenitori di insulina approvati dal produttore per il tuo micro o CGM. Materiali non testati o modificati possono rendere il CGM impreciso e causare errori nel dosaggio dell'insulina. Un errore di dosaggio dell'insulina è molto pericoloso: non giocare con la tua vita manomettendo i materiali.

Infine, non devi assumere inibitori di SGLT-2 (gliflozine), perché abbassano la glicemia in modo imprevedibile. La combinazione con un sistema che riduce le basali per far salire la glicemia è particolarmente pericolosa: a causa della gliflozina, la glicemia potrebbe non salire e si può arrivare a una pericolosa carenza di insulina. [Maggiori informazioni qui](#PreparingForAaps-no-sglt-2-inhibitors).
```

## Moduli necessari

### Un buon algoritmo di dosaggio personalizzato per la tua terapia del diabete

Non è qualcosa da creare o da comprare, ma è forse il "modulo" più sottovalutato, eppure è essenziale. Quando lasci che un algoritmo ti aiuti a gestire il diabete, deve conoscere le impostazioni giuste, per non commettere errori gravi. Anche se ti mancano ancora altri moduli, puoi già controllare e adattare il tuo **Profilo** insieme al tuo team diabetologico.

Il **Profilo** comprende:

- BR (basali): forniscono l'insulina di fondo;
- ISF (fattore di sensibilità all'insulina): di quanto scende la tua glicemia con 1 unità di insulina;
- CR (rapporto carboidrati): quanti grammi di carboidrati copre un'unità di insulina.

La maggior parte dei looper usa BR, ISF e CR che variano nell'arco della giornata, per adattarsi alla sensibilità all'insulina che cambia con gli ormoni.

Oltre al **Profilo**, devi configurare anche la tua **insulina** in **Gestisci → Impostazioni insulina**, compreso il DIA (durata dell'azione dell'insulina). Vedi [Impostazioni insulina](#Config-Builder-insulin-dia).

Trovi maggiori informazioni sul tuo **Profilo** [nella pagina dedicata](../SettingUpAaps/YourAapsProfile.md).

### Telefono

Vedi la pagina dedicata [Telefoni](../Getting-Started/Phones.md).

### Micro

Vedi la pagina dedicata [Micro compatibili](../Getting-Started/CompatiblePumps.md).

**Vantaggi e svantaggi di alcuni modelli di micro**

Il Combo, l'Insight e i vecchi Medtronic sono micro solidi e adatti al loop. Il Combo ha il vantaggio di avere molti più tipi di set di infusione tra cui scegliere, perché ha un attacco Luer-Lock standard. Inoltre la batteria è di tipo comune e si compra in qualsiasi distributore di benzina o negozio aperto 24 ore su 24. Se proprio ti serve, puoi prenderla in prestito dal telecomando della camera d'albergo ;-).

I vantaggi di DanaR/RS e Dana-i rispetto al Combo, come micro da scegliere, sono invece questi:

- L'accoppiamento iniziale è più semplice con Dana-i/RS. Ma di solito lo fai una volta sola, quindi conta solo se vuoi provare una nuova funzione con micro diversi.
- Finora il Combo funziona leggendo lo schermo. In generale funziona benissimo, ma è lento. Per il loop non importa molto, perché tutto avviene in background. Inoltre devi restare connesso più a lungo, quindi la connessione BT ha più occasioni di interrompersi. Non è semplice se ti allontani dal telefono mentre fai un bolo e cucini.
- Il Combo vibra alla fine delle TBR, il DanaR vibra (o emette un segnale acustico) con gli SMB. Di notte probabilmente userai più TBR che SMB.  Il Dana-i/RS si può configurare in modo che non emetta né segnali acustici né vibrazioni.
- Con carboidrati, leggere in pochi secondi lo storico del Dana-i/RS permette di cambiare telefono facilmente, anche offline, e di continuare il loop appena arrivano alcuni valori del CGM.
- Tutti i micro con cui **AAPS** può comunicare sono impermeabili all'erogazione. Solo i micro Dana sono anche "impermeabili per garanzia", grazie al vano batteria sigillato e al sistema di riempimento del serbatoio.

### Sorgente Glicemia

Vedi la pagina dedicata [CGM compatibili](../Getting-Started/CompatiblesCgms.md).

### File .apk di **AAPS**

Il componente principale del sistema. Per installare l'app, devi prima costruire tu il file apk. Le istruzioni sono [qui](../SettingUpAaps/BuildingAaps.md).

### Server di report

Un server di report mostra i tuoi dati di glicemia e dei trattamenti e crea report per analisi dettagliate. Per ora puoi usare con AAPS due server di report: [Nightscout](#SettingUpTheReportingServer-nightscout) e [Tidepool](#SettingUpTheReportingServer-tidepool). Entrambi permettono di vedere i tuoi dati sul diabete nel tempo e offrono statistiche sul **tempo nel range** (TIR) e su altri valori.

Il server di report è indipendente dagli altri moduli. Se non vuoi usare un server di report, sappi che a lungo termine non è obbligatorio per usare **AAPS**. Però devi comunque configurarne uno, perché serve per completare l'[**Obiettivo 1**](#objectives-objective1).

Trovi altre informazioni su come configurare il server di report [qui](../SettingUpAaps/SettingUpTheReportingServer.md).

## Moduli opzionali

### Smartwatch

Puoi scegliere qualsiasi smartwatch con **Wear OS 3** o successivo. Per i dettagli vedi [Smartwatch](../Getting-Started/Watches.md).

Gli utenti stanno creando un [elenco di telefoni e smartwatch testati](#Phones-list-of-tested-phones). Ci sono diversi quadranti per l'uso con **AAPS**, che trovi [qui](../WearOS/WearOsSmartwatch.md).

### xDrip

Anche se non ti serve l'app xDrip come **Sorgente Glicemia**, puoi comunque usarla, per esempio per gli allarmi o per vedere la glicemia in un altro modo. Puoi avere tutti gli allarmi che vuoi, stabilire quando un allarme deve essere attivo, scegliere se può superare la modalità silenziosa, e altro ancora. Alcune informazioni su xDrip sono [qui](../CompatibleCgms/xDrip.md). Tieni presente che la documentazione di questa app non sempre è aggiornata, perché cambia in fretta.

## Cosa fare mentre aspetti i moduli

A volte ci vuole un po' per avere tutti i moduli per chiudere il loop. Ma niente paura: ci sono molte cose che puoi fare mentre aspetti. È **necessario** controllare e (se serve) adattare le velocità basali (BR), il rapporto insulina-carboidrati (IC), i fattori di sensibilità insulinica (ISF) ecc. Forse il loop aperto può essere un buon modo per provare il sistema e familiarizzare con **AAPS**. In questa modalità **AAPS** ti dà dei suggerimenti di trattamento che puoi eseguire a mano.

Puoi continuare a leggere la documentazione qui, metterti in contatto con altri looper online o di persona, [leggere](../UsefulLinks/BackgroundReading.md) altre documentazioni o quello che scrivono altri looper (ma fai attenzione: non tutto è corretto o adatto a te da riprodurre).

**Fatto?** Se hai tutti i componenti di **AAPS** (complimenti!) o almeno abbastanza per iniziare in loop aperto, prima di ogni nuovo Obiettivo leggi la [descrizione dell'Obiettivo](../SettingUpAaps/CompletingTheObjectives.md) e prepara il tuo hardware.
