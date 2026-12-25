(v4-changes)=
# Cosa è cambiato in AAPS v4

Questa pagina raccoglie i principali **cambiamenti di comportamento** tra **AAPS** v3 e v4: cose che funzionano in modo diverso, che sono state spostate o che sono state rimosse. Così chi usa già AAPS sa cosa aspettarsi dopo l'aggiornamento. Vedi anche le [Note di rilascio](ReleaseNotes.md) e la [guida all'aggiornamento](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 è stato rimosso

**AAPS** v3 includeva **due** plugin di sincronizzazione con Nightscout:

- **NSClient**: il client precedente (la vecchia API REST / socket.io di Nightscout, chiamata anche *“v1”*), e
- **NSClientV3**: il client per la nuova **API v3** di Nightscout.

In **AAPS** v4 il vecchio plugin **NSClient (v1)** è stato **rimosso**. Per sincronizzare con Nightscout resta solo **NSClientV3**.

```{admonition} What you need to do
:class: important
Se tu (o il tuo follower **AAPSClient**) sincronizzavate ancora con il vecchio plugin **NSClient (v1)**, passa a **NSClientV3** prima o dopo l'aggiornamento:

- Apri **[Configurazione](../SettingUpAaps/ConfigBuilder.md) → Comunicazione → NSClientV3**.
- Inserisci il tuo **URL di Nightscout** e un **token di accesso** (NSClientV3 usa un token di accesso, *non* il vecchio API secret: vedi [come creare un token](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Il tuo sito Nightscout deve supportare l'**API v3** (Nightscout 15 o successivo). Da **AAPS** 4.0.2 serve Nightscout **15.0.9** o successivo, vedi [I cibi sono condivisi tramite Nightscout](#v4changes-food-sync).
- I websocket sono **obbligatori** per il controllo remoto da **AAPSClient**, su entrambi i telefoni. From **AAPS** 4.0.2 there is no setting for them, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Data that **NSClient (v1)** wrote to Nightscout is not taken by **Full sync**, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
```

Questo cambia solo il modo in cui l'app parla con Nightscout; i tuoi dati su Nightscout non cambiano.

---

## La navigazione in basso: Trattamenti, Scene e Gestisci

In **AAPS** v3 ti muovevi nell'app con una riga di **schede** (Panoramica, Azioni, Trattamenti, …) e diverse funzioni erano **plugin** da attivare nel Config Builder (**Azioni**, **Automazione**, **Cibo**, …).

In **AAPS** v4 le schede non ci sono più, e non c'è più nemmeno la casella a forma di occhio nel Config Builder che mostrava un plugin come scheda. La schermata principale è la **Panoramica**, e una **navigazione in basso** ti dà tre pannelli. **Azioni, Automazione e Cibo non sono più plugin**: non c'è nulla da attivare in [Configurazione](../SettingUpAaps/ConfigBuilder.md) (il Config Builder rinominato). Le loro funzioni si trovano ora in questi pannelli.

(v4changes-treatments)=
### Trattamenti: inserire ed erogare

Il pannello **Trattamenti** serve per registrare o erogare un trattamento: **Calcolatore**, **Insulina** (bolo manuale), **CHO**, **Trattamento** (insulina e carboidrati insieme), **Calibrazione**, **CGM** (apre l'app del tuo CGM, se ne hai configurata una) e i tuoi **[Assistenti Rapidi](../DailyLifeWithAaps/QuickWizards.md)**.

![Il pannello Trattamenti](../images/v4/BehavioralChanges/treatments_sheet.png)

Su uno **smartwatch Wear OS** gli stessi trattamenti si inseriscono dal **menu AAPS** dell'orologio (Calcolatore, CHO estesi, Trattamento, …):

![Le azioni di trattamento nel menu AAPS dell'orologio](../images/v4/BehavioralChanges/treatments_watch.png)

### Scene

I tuoi preset per le diverse situazioni: vedi [Scene](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Gestisci: gestire e attivare

Il pannello **Gestisci** serve per gestire e attivare tutto il resto: **[Profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Impostazioni insulina** (le tue configurazioni di insulina), **[Target Temporaneo](../DailyLifeWithAaps/TempTargets.md)**, i preset di **[Assistente Rapido](../DailyLifeWithAaps/QuickWizards.md)**, **[Scene](../DailyLifeWithAaps/Scenes.md)**, **Automazione**, **Cibo**, **Rotazione del Sito**, **Micro**, **[Client autorizzati](../RemoteFeatures/ClientMasterControl.md)**. In più ci sono le azioni del micro che prima stavano nella scheda *Azioni* (**Bolo esteso**, **annulla la basale temporanea**, **Carica/Riempi**, **Inserimento sensore**, **Cambio batteria micro**).

![Il pannello Gestisci](../images/v4/BehavioralChanges/manage_sheet.png)

Tutte le tue regole di automazione e i tuoi alimenti restano al loro posto; è cambiato solo il modo di raggiungere queste funzioni.

(screens-action-tab)=
#### Dov'è finita la scheda Azioni?

**AAPS** 3.x aveva una scheda "Azioni". In **AAPS** 4 le sue funzioni sono in altri posti:

* **Cambio profilo** e **Percentuale del profilo**: tocca il [nome del profilo](#aaps-screens-profile--target) nella schermata principale, oppure **Gestisci → Profilo**. Vedi [Cambiare la percentuale del profilo](#ProfileSwitch-change-percentage).
* **Target temporaneo**: premi il [target](#aaps-screens-profile--target) nella schermata principale, oppure **Gestisci → Target Temporaneo**.
* **Carica/Riempi**, **Inserimento sensore**, **controllo della glicemia** e le altre voci del Careportal: nel [pannello di stato](#aaps-screens-careportal) espanso, in **Gestisci**, oppure come pulsanti [QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md).
* **Navigatore della cronologia**, **Statistiche** (TDD): nel **menu** (☰).

```{admonition} Profile switch and profile percentage
:class: note
In **AAPS** v3, premendo a lungo il nome del profilo si apriva la finestra del cambio profilo (percentuale, durata, target temporaneo Attività). In **AAPS** v4 devi **toccare** il nome del profilo (oppure **Gestisci → Profilo**), poi toccare il pulsante rotondo **▶** in basso a destra per aprire le stesse impostazioni. Vedi [Cambiare la percentuale del profilo](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## La protezione delle impostazioni ora blocca anche le schermate di gestione

In **AAPS** v3 la [Protezione impostazioni](#Preferences-settings-protection) chiedeva la password solo quando aprivi le impostazioni. Potevi comunque aggiungere o modificare i profili nella scheda **Profilo locale** senza password.

In **AAPS** v4 la Protezione impostazioni copre anche la modifica nelle schermate di gestione: **Profilo**, **Impostazioni insulina**, **Target Temporaneo** e **Assistente Rapido**. Se le tue impostazioni sono bloccate, queste schermate si aprono in **sola lettura**:

- Puoi sfogliare le voci e **▶ Attivarle** o usarle.
- I pulsanti **Aggiungi / Modifica / Clona / Cancella** sono **nascosti**. Solo la **✏️ matita** nella barra in alto mostra che puoi sbloccare la modifica.

![La schermata Profilo in sola lettura: in basso solo Attiva, la matita nella barra in alto](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
Per aggiungere, modificare, clonare o cancellare una voce, tocca la **✏️ matita** nella barra in alto e inserisci la password delle impostazioni (oppure usa la biometria). I pulsanti compaiono.

Se non ti serve proteggere le impostazioni, puoi disattivare la Protezione impostazioni in **Impostazioni → Protezione**.
```

---

(v4changes-active-insulin)=
## L'insulina in uso non si può modificare

In **AAPS** v3 potevi cambiare in qualsiasi momento il DIA dell'insulina che stavi usando.

In **AAPS** v4 l'insulina contrassegnata come **ATTIVO** in **Gestisci → Impostazioni insulina** è in grigio: non puoi modificarla né cancellarla.

Quando aggiorni, **AAPS** mantiene l'insulina e il DIA che i tuoi cambi profilo della v3 avevano già salvato. Se trova registrazioni più vecchie in cui l'insulina è nota ma il DIA no, usa per loro un DIA predefinito e mostra una volta un messaggio, per esempio *Older records had no insulin duration, so 9.0 hours was used for Lyumjev. Check your insulin settings — already migrated records are not updated afterwards.* Quando lo vedi, controlla le tue impostazioni insulina.

When you [import settings](#ExportImportSettings-import-from-aaps-3) exported from **AAPS** 3.x, the insulin of that backup is not imported. After the import, check the insulin marked **ACTIVE** in **Manage → Insulin settings**.

```{admonition} What you need to do
:class: important
Per cambiare il DIA o il picco, aggiungi una nuova insulina con **+**, regolala, salvala e **▶ Attivala**. Vedi [Cambiare l'insulina in uso](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## Il controllo remoto di AAPSClient richiede l'accoppiamento

In **AAPS** v3, **AAPSClient** controllava **AAPS** scrivendo su Nightscout i trattamenti del Careportal, e non poteva erogare un bolo.

In **AAPS** v4 il client e il telefono principale vengono **accoppiati** una sola volta, e ogni comando è firmato. Il telefono principale controlla e conferma ogni comando, e ora un client può anche erogare un bolo.

- Ogni client ha un **[ruolo](#client-master-control-roles)** che limita ciò che può fare.
- Treatments and changes typed directly into Nightscout (the website, other apps) are no longer applied, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Ogni client riceve un **[token Nightscout tutto suo](#client-master-control-own-token)**, con solo i permessi che gli servono.

```{admonition} What you need to do
:class: important
On the main phone, turn on **Allow client control** (it is off by default). Pair each **AAPSClient** with the main phone: see [Master ↔ Client control](#client-master-control). Se sul telefono principale c'è un token admin, il telefono principale mostra un codice QR che configura e accoppia il client con una sola scansione. Se prima inserivi i trattamenti sul sito di Nightscout, inseriscili invece su un client accoppiato.
```

---

(v4changes-nightscout-upload-only)=
## The main phone only uploads to Nightscout

{bdg-info}`AAPS 4.0.2+`

Up to **AAPS** 4.0.1 you could choose in the NSClient settings what **AAPS** uploads to Nightscout and what it takes from it. While client control was on, the main phone was in *hardened mode* and took no changes from Nightscout.

From **AAPS** 4.0.2 this is the only way the main phone works:

- The main phone **uploads** all its data to Nightscout, BG included. The settings "**Upload data to NS**", "**Upload BG data to NS**" (in the BG source), all "**Receive ... from NS**" settings and "**Use websockets**" are removed.
- It takes from Nightscout only BG (when **NSClient BG** is its BG source), the food list, and the data of a **Full sync**. Treatments, temp targets, profile changes, running mode changes and deletes made on the Nightscout website or in other apps are not applied.
- **Allow client control** is **off** by default, also in Simple Mode. It is in **Manage → Authorized clients** and in the NSClient settings under **Remote control**. A main phone that already has paired clients keeps it on.
- The main phone keeps a websocket open only while **Allow client control** is on or Nightscout is its BG source. Otherwise it checks Nightscout every 5 minutes, and Nightscout alarms and announcements are not shown.
- **Full sync** takes only the data that an **AAPS** master wrote to Nightscout. Data from other apps, and data written through the old Nightscout API v1 (for example by **NSClient (v1)** or the Nightscout profile editor), is not taken. To take everything once, put an empty file named `full_sync_all` in `AAPS/extra` before you start **Full sync**. See [What the master takes from Nightscout](#client-master-control-hardened-mode).
- **AAPSClient** takes everything from Nightscout, as before.

After the update, **AAPS** and **AAPSClient** show a notification once that explains the change. A new install does not show it.

```{admonition} What you need to do
:class: important
If you used to enter treatments, temp targets or profile changes on the Nightscout website or in other apps, use a paired **AAPSClient** instead: turn on **Allow client control** on the main phone and pair the client, see [Master ↔ Client control](#client-master-control).
```

---

(v4changes-food-sync)=
## I cibi sono condivisi tramite Nightscout

{bdg-info}`AAPS 4.0.2+`

Fino ad **AAPS** 4.0.1 l'elenco dei cibi arrivava da Nightscout solo con una **Sincronizzazione completa**, e una modifica ai cibi fatta in **AAPS** non arrivava a Nightscout.

From **AAPS** 4.0.2:

- Un cibo aggiunto o modificato in Nightscout arriva ad **AAPS** senza una **Sincronizzazione completa**.
- Il telefono principale carica su Nightscout le sue modifiche ai cibi. È l'unico telefono che scrive i cibi in Nightscout.
- Un **AAPSClient** associato con il ruolo **Caregiver** o superiore modifica i cibi tramite il telefono principale, come fa per gli altri record. Se il client non è associato, non riesce a raggiungere il telefono principale o ha un ruolo inferiore, il suo elenco dei cibi è in sola lettura.
- Un cibo eliminato in Nightscout (non in **AAPS**) può restare sul telefono principale. Rimuovi i cibi in **AAPS**.
- **AAPS** richiede Nightscout **15.0.9** o successivo. Con un Nightscout più vecchio, una modifica fatta in **AAPS** può fallire se il cibo è stato creato nell'editor dei cibi di Nightscout. Inoltre l'editor dei cibi mostra ancora i cibi che **AAPS** ha rimosso. In questo caso **AAPS** mostra l'avviso *"Nightscout … non è supportato"*. La sincronizzazione continua.

```{admonition} What you need to do
:class: important
Aggiorna il tuo sito Nightscout alla versione 15.0.9 o successiva prima di aggiornare **AAPS**, vedi [come aggiornare il tuo sito](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## I dati glicemici duplicati ora portano il loop in Sospensione a glicemia bassa (LGS)

Quando **AAPS** riceve due volte la stessa glicemia (un badge rosso di avviso sulla scorciatoia della Sorgente Glicemia nella barra in basso), non riesce a calcolare l'andamento in modo affidabile, quindi smette di dare insulina di correzione.

In **AAPS** v3 questo succedeva in silenzio, in background: il tuo loop risultava ancora **Loop chiuso**, anche se non poteva più correggere.

In **AAPS** v4 il cambiamento è visibile. Un loop chiuso passa in modalità **Sospensione a glicemia bassa (LGS)**, e la finestra del loop ti dice perché: *"LGS mode due to doubled values in BG source"*. **AAPS** può comunque ridurre o sospendere la basale per proteggerti dalle ipoglicemie.

```{admonition} What you need to do
:class: important
Trova e rimuovi le letture duplicate: vedi [Segnale di avviso glicemia](#aaps-screens-bg-warning-sign).

Quando non ci sono più, **AAPS** resta in **Sospensione a glicemia bassa (LGS)**. Non torna da solo a **Loop chiuso**: tieni premuta l'icona del loop e seleziona di nuovo **Loop chiuso**.
```

---

(v4changes-tidepool)=
## Tidepool: i dati ora compaiono con il nome del dispositivo AAPS

In **AAPS** v3 i dati caricati su [Tidepool](../SettingUpAaps/Tidepool.md) comparivano in Tidepool con un altro nome di dispositivo.

In **AAPS** v4 i dati compaiono con il nome del dispositivo **AAPS**. Dopo l'aggiornamento, **AAPS** inizia un nuovo set di dati in Tidepool. I tuoi dati più vecchi restano in Tidepool con il vecchio nome del dispositivo.

```{admonition} What you need to do
:class: important
Di solito non devi fare nulla: i nuovi dati compaiono semplicemente sotto **AAPS**.

**Non** eseguire la "**Sincronizzazione completa**" finché i vecchi dati sono ancora in Tidepool: gli stessi dati sarebbero presenti due volte. Se vuoi tutti i tuoi dati con il nuovo nome, usa prima il pulsante "**Elimina tutti i dati**" nella [schermata Tidepool](#tidepool-menu) (elimina anche i vecchi dati caricati da **AAPS**), poi esegui la "**Sincronizzazione completa**". Si possono ricaricare solo i dati ancora salvati in **AAPS** sul tuo telefono.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
