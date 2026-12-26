(global-search)=
# Ricerca globale

**AAPS** v4 ha una casella di **ricerca globale** in alto nella schermata principale. Scrivi una parola e la ricerca guarda in tutta l'app in una volta: plugin, finestre di dialogo, schermate delle impostazioni, singole preferenze e, se sei online, anche la **documentazione di AndroidAPS**. È il modo più veloce per arrivare a un'impostazione o a una schermata senza ricordare dove si trova.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Aprire la ricerca

Tocca il campo **🔍 Cerca** in alto nella schermata **Panoramica** (accanto al menu ☰). Inizia a scrivere: i risultati compaiono mentre scrivi (dopo una breve pausa) e sono raggruppati per categoria:

![Risultati della ricerca globale, raggruppati per categoria](../images/v4/Search/search_results.png)

Finché la casella è vuota, **AAPS** mostra le tue **Ricerche recenti**, dalla più recente (fino a dieci). Tocca una ricerca per ripeterla, oppure tocca la **✕** alla fine di una riga per togliere solo quella ricerca dall'elenco. Una ricerca viene aggiunta all'elenco quando apri uno dei suoi risultati, quindi le parole scritte a metà non vengono salvate. L'elenco è salvato solo su questo telefono: non è incluso in un'esportazione delle impostazioni e non viene inviato ad **AAPSClient**.

Svuota la casella con la **✕**, oppure chiudi la ricerca con il pulsante **Indietro** del dispositivo.

---

## Cerca in inglese *o* nella tua lingua

Questa è la parte da conoscere: la ricerca confronta **sia** il testo nella **lingua che hai scelto** **sia** il testo originale in **inglese**.

- Se la tua app è, per esempio, in tedesco o in ceco, puoi scrivere la parola **tradotta** **oppure** la parola **inglese**: in entrambi i casi trovi l'impostazione.
- Una corrispondenza con il titolo **tradotto** ha la priorità più alta, poi viene il titolo **inglese**, poi le **descrizioni** tradotte e inglesi.
- La ricerca ignora **accenti e segni diacritici** (quindi *ů* corrisponde a *u* e *é* corrisponde a *e*) e **non distingue maiuscole e minuscole**.

Così una guida o un post del forum scritti in inglese ti portano comunque all'impostazione giusta, anche se il tuo telefono mostra tutto tradotto.

---

## Cosa copre la ricerca

I risultati sono raggruppati in queste categorie:

- **Plugin**: tutti i plugin presenti nella tua versione (gli stessi elencati in [Configurazione](../SettingUpAaps/ConfigBuilder.md)). Ogni riga di plugin ha il suo **interruttore di attivazione**, quindi puoi attivare o disattivare un plugin direttamente dai risultati. Se tocchi la riga di un plugin disattivato (che si può attivare), lo attivi. Se le tue impostazioni sono [protette](#Preferences-settings-protection), per attivare o disattivare un plugin viene chiesta la password delle impostazioni.
- **Finestre di dialogo**: le schermate dei trattamenti, delle azioni e della gestione (Calcolatore, Insulina, Bolo esteso, Calibrazione, Target Temporaneo, Profilo, …). Le schermate che non valgono per la tua versione non compaiono (per esempio *Accoppia con master* su un master, *Client autorizzati* su un client).
- **Categorie di preferenze**: le **schermate** delle impostazioni e le loro sottoschermate, sia quelle integrate (Generale, Aspetto, Protezione, Avvisi, Manutenzione, …) sia quelle dei plugin. Ci sono anche i piccoli gruppi di impostazioni che si raggiungono dalle finestre di dialogo (pulsanti Riempi, passi dei pulsanti Insulina/Carboidrati, soglie delle spie di stato, impostazioni del calcolatore, …).
- **Preferenze**: ogni **singola impostazione** che ha un titolo. Sono filtrate in base alla tua versione e modalità, quindi vedi solo le impostazioni che valgono davvero (APS / NSClient / controllo del micro).
- **Documentazione**: pagine della **documentazione online di AndroidAPS** (vedi sotto).

```{admonition} Settings that belong to a disabled plugin
:class: note
Una preferenza il cui plugin è **disattivato** compare comunque, **in grigio** e non selezionabile, con la nota *“Plugin … disattivato”*. Così capisci che l'impostazione esiste e quale plugin devi attivare per raggiungerla.

![Un'impostazione in grigio di un plugin disattivato](../images/v4/Search/search_disabled_plugin.png)
```

---

## Risultati della documentazione (online)

Mentre la ricerca locale è in corso, **AAPS** interroga in parallelo anche la **documentazione di AndroidAPS** ufficiale (ospitata su ReadTheDocs). Le pagine trovate compaiono in un gruppo **Documentazione** in fondo, ognuna con un'icona 📖, il titolo della sezione e un breve estratto:

![Risultati della documentazione (wiki) con gli estratti](../images/v4/Search/search_documentation.png)

- Se la documentazione è tradotta nella lingua della tua app, **AAPS** cerca nello stesso momento nelle pagine tradotte e in quelle inglesi. Prima vengono le pagine nella tua lingua, poi quelle inglesi non già trovate.
- Se tocchi un risultato della documentazione, la pagina si apre nel **browser**.
- La ricerca nella documentazione richiede **internet**: se sei offline compare invece la nota *“La ricerca della documentazione richiede connessione internet”*, e i risultati locali (nell'app) funzionano normalmente.

---

## Aprire un risultato

Tocca un risultato per andare subito lì:

- **Plugin** → apre quel plugin.
- **Finestra di dialogo** → apre quella schermata o finestra.
- **Categoria di preferenze** → apre quella schermata delle impostazioni.
- **Preferenza** → apre l'impostazione **direttamente sul posto** (salta a essa dentro la sua schermata).
- **Documentazione** → apre la pagina nel browser.

L'apertura delle impostazioni e delle azioni protette rispetta sempre la tua **[protezione](#Preferences-protection)** (PIN/password), proprio come se ci fossi arrivato a mano. Dopo aver agito su un risultato, puoi premere **Indietro** per tornare ai risultati della ricerca.

---

## Scorciatoie per utenti esperti

Due ricerche speciali elencano un'intera categoria in una volta:

- `%PLUGINS%`: elenca **tutti** i plugin.
- `%DIALOGS%`: elenca **tutte** le finestre di dialogo e le schermate di azione.

---

```{admonition} The index stays current
:class: note
L'indice della ricerca viene creato la prima volta che cerchi e poi resta pronto. Viene ricreato in automatico quando **attivi o disattivi un plugin** o **cambi la lingua dell'app**, così i risultati rispecchiano sempre la tua configurazione attuale.
```

---


<!-- =====================================================================
     Screenshots captured from a real master device (query "bolus"):
       - search_results.png        (categorized local results: Dialogs / Preference categories / Preferences)
       - search_disabled_plugin.png (greyed-out preference from a disabled plugin)
       - search_documentation.png   (online ReadTheDocs results with 📖 icon + snippets)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
