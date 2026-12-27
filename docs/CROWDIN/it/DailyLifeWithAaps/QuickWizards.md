(quickwizards)=
# Assistente Rapido

Un **Assistente Rapido** è un pulsante salvato, da toccare una volta sola, per un pasto o una situazione che si ripete. Contiene una quantità fissa di **carboidrati** (e come dosare l'insulina per quei carboidrati). Così puoi erogare un bolo, o solo registrare i carboidrati, con un solo tocco e una conferma, senza aprire ogni volta il Calcolatore completo.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Aprire l'Assistente Rapido

Apri la schermata **Gestisci** (navigazione in basso) e scegli **Assistente Rapido** (*“Gestisci i preset dell'Assistente Rapido”*).

---

## Gestire gli Assistenti Rapidi

I tuoi Assistenti Rapidi sono mostrati come un **carosello di schede da scorrere** (ogni scheda mostra il testo del pulsante, i carboidrati e l'intervallo di tempo valido). L'editor qui sotto configura quello **selezionato**. La barra delle azioni in basso ha **➕ aggiungi**, **⧉ clona**, **🗑️ cancella** e un pulsante **▶** per eseguire l'Assistente Rapido selezionato.

![L'editor dell'Assistente Rapido: modalità, carboidrati, tempo dei carboidrati e intervallo di tempo valido](../images/v4/QuickWizard/quickwizard_editor.png)

I campi principali dell'editor sono:

- **Testo del pulsante**: l'etichetta mostrata sul pulsante.
- **Carboidrati** e **Tempo Carbo**: la quantità di carboidrati e il suo scostamento di tempo.
- **Intervallo Di Tempo Valido**: vedi [Validità](#quickwizard_validity).
- **Opzioni Calcolatore** e **Selezione dispositivo**: vedi sotto.

---

## Le tre modalità

Il selettore in alto nell'editor, **Calcolatore / Insulina / Carboidrati**, decide **cosa fa il pulsante** quando lo tocchi:

- **Calcolatore**: esegue il **Calcolatore** completo del bolo per i carboidrati impostati, usando la tua **glicemia, IOB, COB e tendenza** attuali (secondo le *Opzioni Calcolatore* qui sotto). Eroga il bolo *calcolato* e registra i carboidrati. È il classico assistente rapido.
- **Insulina**: eroga una **quantità fissa di insulina, già impostata** da te, senza alcun calcolo.
- **Carboidrati**: registra **solo i carboidrati** impostati, **senza bolo**.

---

## Opzioni Calcolatore (modalità Calcolatore)

Per un pulsante in modalità **Calcolatore** scegli quali dati usa il calcolo:

- **Usa Glicemia**, **Usa COB**, **Usa IOB** (con *Solo IOB positivo*), **Usa Tendenza** (*Tutti / Solo positivo / Solo negativo*), **Usa Target Temporaneo**, **Usa Allarme**.
- **Percentuale bolo**: modifica in scala il bolo calcolato.
- **Aggiungi eCarbs**: programma anche carboidrati estesi.

![Opzioni Calcolatore, Percentuale bolo e Selezione dispositivo](../images/v4/QuickWizard/quickwizard_options.png)

---

## Validità: quando compare il pulsante

(quickwizard_validity)=

L'**Intervallo Di Tempo Valido** (*Da / A*) controlla **quando** un Assistente Rapido viene mostrato e può essere usato. Un pulsante impostato, per esempio, dalle **06:00 alle 10:00** compare solo al mattino. Così un Assistente Rapido *Colazione* non ingombra lo schermo (e non viene toccato per errore) a cena. Fuori dal suo intervallo il pulsante è nascosto dal foglio **Trattamenti** e dalla [barra Avvio Rapido](QuickLaunch.md). Un pulsante della barra non viene cancellato: ritorna quando l'intervallo si riapre.

Quando l'intervallo di tempo valido è più corto di 4 ore, il pulsante resta nascosto anche per 30 minuti dopo che lo hai usato, per evitare di inserire due volte lo stesso pasto per errore.

---

## Punti di utilizzo: dove lo usi

Gli interruttori di **Selezione dispositivo** decidono dove compare ogni Assistente Rapido:

- **Mostra sul telefono**: compare nel **foglio [Trattamenti](../Maintenance/V4Changes.md)** (con la dose calcolata mostrata direttamente sul pulsante). Un Assistente Rapido mostrato sul telefono può anche essere **fissato come pulsante di azione rapida nella panoramica**: apri *Configura Avvio Rapido* (l'icona ⚙ sulla barra [Avvio Rapido](QuickLaunch.md)) e aggiungilo dalla categoria **Assistente Rapido**.
- **Mostra sull'orologio**: compare nel **tile Assistente Rapido di Wear OS** (scorri fino a lui nel carosello dei tile dell'orologio, poi tocca un pulsante per eseguirlo, proprio come per il [tile delle Scene](#scenes-from-watch)).

```{admonition} Don't see Device Selection?
:class: note
La sezione **Selezione dispositivo** compare nell'editor solo quando il plugin **Smartwatch** è attivo e la sua preferenza **Controllo dello smartwatch** è attivata. Senza di essa, ogni Assistente Rapido viene semplicemente mostrato sul telefono.
```

Sul telefono gli Assistenti Rapidi compaiono in cima al foglio inferiore **Trattamenti**:

![Gli Assistenti Rapidi (in alto) nel foglio inferiore Trattamenti aperto](../images/v4/QuickWizard/quickwizard_in_treatments.png)

…e come pulsante di azione rapida nella panoramica:

![Un pulsante di azione rapida dell'Assistente Rapido nella panoramica](../images/v4/QuickWizard/quickwizard_overview.png)

![Il tile Assistente Rapido su un orologio Wear OS](../images/v4/QuickWizard/quickwizard_watch_tile.png)

Anche un **client** accoppiato (**AAPSClient**) può attivare un Assistente Rapido: è il **master** che lo calcola e lo eroga (vedi [Controllo Master ↔ Client](../RemoteFeatures/ClientMasterControl.md)).

Ovunque venga attivato, toccare un Assistente Rapido mostra sempre una **conferma** (la conferma creata dal master, quando viene attivato da un client o da un orologio) prima che venga erogato qualcosa.

Un Assistente Rapido viene rifiutato quando la sua dose supera il tuo bolo massimo, oppure quando i suoi carboidrati o eCarbs superano i tuoi carboidrati massimi (per esempio dopo aver abbassato il limite). Quando i carboidrati superano il limite, il pulsante nel foglio **Trattamenti** è disattivato. Modifica l'Assistente Rapido oppure il limite.

---

## Aggiungere e rimuovere

- **➕ Aggiungi**: crea un nuovo Assistente Rapido.
- **⧉ Clona**: duplica un Assistente Rapido, per usarlo come punto di partenza.
- **🗑️ Cancella**: rimuove un Assistente Rapido.

Con due o più Assistenti Rapidi puoi anche cambiare il loro ordine nel carosello: tocca l'icona **Riordina** (⇅) nella barra in alto, sposta la scheda al centro con i **pulsanti di spostamento ◀ / ▶**, poi conferma con **✓**. (I controlli sono gli stessi del [riordino dei profili](ProfileSwitch-ProfilePercentage.md).)

Gli Assistenti Rapidi fanno parte della configurazione sincronizzata, quindi sono condivisi tra il tuo master e i client accoppiati.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - quickwizard_editor.png   (Manage → QuickWizard: carousel, mode, carbs, carb time, valid time range)
       - quickwizard_options.png  (Calculator Options, Bolus percentage, Device Selection)
       - quickwizard_overview.png (the QuickWizard quick-action button on the overview)
       - quickwizard_watch_tile.png (the Wear OS QuickWizard tile)
     No QuickWizard was actually run (no bolus delivered).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
