# Creare e ripristinare i backup

Quando installi AAPS sul telefono, questo diventa un "dispositivo medico" su cui conti ogni giorno. È molto consigliato avere un piano di emergenza per quando il telefono si guasta, viene rubato o smarrito. Per questo è essenziale prepararsi, chiedendosi: "E se...?"

Per ripristinare la tua configurazione di AAPS su un telefono esistente o nuovo, è importante conservare i seguenti elementi in un posto sicuro (cioè non sul telefono). La buona pratica è tenere almeno due backup separati: su un disco locale, su una chiavetta USB e (meglio ancora) su un cloud come Google Drive o Microsoft 365 OneDrive. Salvando i backup nel cloud avrai sempre tutto il necessario a portata di telefono, per ripristinare la tua configurazione ovunque e in qualsiasi momento.

Valuta di procurarti un telefono di riserva ed esercitati a ripristinare AAPS, per essere sicuro che il telefono di riserva funzioni come previsto. Questo passaggio ti darà la sicurezza che il tuo piano di emergenza funzioni e che potrai continuare a usare AAPS senza problemi se il telefono principale non è più disponibile.

```{admonition} Android backups and phone-transfer tools do not carry your AAPS settings
:class: warning
Dalla versione 4.0 di **AAPS** le impostazioni sono conservate in un archivio cifrato sul telefono e sono escluse dal backup di Google e dal trasferimento da telefono a telefono di un nuovo telefono. Un'esportazione delle impostazioni, come descritta in questa pagina, è l'unico modo per portarle con te.
```

Per poter ripristinare, è importante avere a portata di mano questi elementi:

- Il tuo **file keystore di Android Studio** e la relativa **password**: servono per (ri)creare il file di installazione .APK di AAPS.
- Una copia recente del **file di installazione .APK di AAPS**
- Un file di **esportazione delle impostazioni** recente: serve per ripristinare le impostazioni importanti (compresi i tuoi Obiettivi!).
- La tua **password master di AAPS**
- Backup di utilità aggiuntive: come BYODA e/o xDrip.
- Appunti personali sulla tua configurazione.

Qui sotto trovi gli elementi che è consigliato conservare nei backup.

## Creare i backup

### File keystore del computer che hai usato per creare l'APK
Quando crei il file di installazione .APK da Android Studio, viene usato il **file keystore con la sua password per firmare il file di installazione .APK**. Per aggiornare la tua installazione di AAPS, il file .APK di aggiornamento deve essere firmato con lo stesso keystore usato per la prima installazione. Durante l'aggiornamento, tutte le impostazioni e il database di AAPS vengono mantenuti. Nota: senza questo dovrai prima disinstallare l'app attuale, poi [reinstallare](#reinstall-aaps) e riconfigurare AAPS.

Conservare il keystore e la relativa password semplifica molto gli aggiornamenti futuri dell'APK, soprattutto se devi creare l'app da un nuovo computer. Per i dettagli sull'uso del keystore quando crei un nuovo APK, vedi la sezione [Aggiornare a una nuova versione o a un altro branch](../Maintenance/UpdateToNewVersion.md).

**Quando fare il backup:** il keystore va salvato dopo aver creato per la prima volta il file di installazione .APK di **AAPS**.

**Come fare il backup:** trova il percorso del tuo keystore. Se non te lo ricordi, puoi trovarlo in Android Studio selezionando **Build > APK > Next**. Il percorso sarà indicato in “Key store path”. Con il file explorer, vai a questo percorso e fai una copia del tuo file keystore (con estensione `.jks`). Salvalo in un posto sicuro nel cloud, nel caso il tuo computer non fosse più disponibile. Assicurati di annotare anche la password del key store, l'alias della chiave e la password della chiave.

### Copie dell'APK più recente
Se il telefono principale con **AAPS** viene smarrito o danneggiato, avere una copia dell'APK ti permette di riprendere subito a usare **AAPS** con un nuovo telefono. Nota: ti serviranno anche le tue preferenze salvate, come indicato più sotto.

**Quando fare il backup:** conserva sempre un backup dell'APK più recente che hai installato sul telefono principale con **AAPS**. Puoi anche conservare una versione precedente, nel caso ti serva tornare indietro per qualsiasi motivo.

**Come fare il backup:** tieni una copia sul computer che usi per creare l'APK con Android Studio. Inoltre, è consigliato usare una piattaforma cloud per conservare una copia dell'APK di installazione. Assicurati di sapere dove trovare entrambi i backup quando servono. Valuta di creare cartelle dedicate per conservare questi backup.

### File delle impostazioni di AAPS (chiamato anche 'Preferenze')

```{admonition} Where are preferences stored on my phone?
:class: tip
Troverai le tue impostazioni nella **Directory AAPS** che hai selezionato durante la [configurazione di AAPS](#SetupWizard-StoragePermission).</br>
Puoi anche cambiare la **Directory AAPS** nella schermata **Manutenzione** (**menu** (☰) > **Manutenzione**), vedi [Impostare la directory locale di AAPS](#preferences-maintenance-logdirectory).
```

Con una copia del file di installazione APK (vedi sopra) e il tuo file delle **Impostazioni**, puoi essere subito operativo su un telefono esistente o nuovo.

Il file delle **Impostazioni** serve a personalizzare l'app AAPS secondo la tua configurazione. Comprendono dettagli come le impostazioni di **Configurazione**, lo stato degli Obiettivi, le impostazioni di comunicazione con servizi esterni (per es. Nightscout, Tidepool), le automazioni e i profili.

Esportare le impostazioni di AAPS in un file ti permette di ripristinare la configurazione a un momento preciso. Come detto, oltre a tutte le impostazioni di configurazione, il file di esportazione contiene anche lo stato dei tuoi Obiettivi, che devi ripristinare quando **(re)installi** AAPS. Senza di esso dovrai rifare tutti gli Obiettivi dall'inizio per attivare il loop chiuso. I file delle impostazioni ti permettono anche di ripristinare le ultime impostazioni "funzionanti", per annullare qualsiasi modifica alla configurazione.

**Quando fare il backup delle impostazioni di AAPS:**
* Ogni volta che completi un Obiettivo, per non perdere i tuoi progressi. _Senza una copia delle tue **Impostazioni** dovrai completare di nuovo tutti gli Obiettivi se devi reinstallare AAPS o sostituire il telefono._

* Ogni volta che prevedi di fare modifiche importanti alla configurazione (cambiare le impostazioni SMB, cambiare tipo di insulina, cambiare micro, modificare le automazioni), fai il backup delle **Impostazioni** prima e dopo le modifiche. In questo modo hai le impostazioni più recenti e anche una copia di come erano prima delle modifiche, se devi tornare indietro.

* Solo per chi usa micro senza catetere (come Omnipod e Medtrum): il file delle **Impostazioni** contiene i dati di connessione del pod attuale e si può usare per ripristinare la connessione a quel pod con un nuovo telefono. Se non hai una copia delle preferenze esportata dopo l'avvio del pod in uso, dovrai avviare un nuovo pod se devi sostituire il telefono.

**Come fare il backup manualmente:**

1. Se è la prima volta che importi o esporti le **Impostazioni**, devi impostare una password master in [Impostazioni > Protezione](#Preferences-master-password). Imposta una password e annotala in un posto sicuro. _Senza questa password non potrai accedere ai backup delle **Impostazioni**._

2. Dalla schermata principale di **AAPS** apri il **menu** (☰) > **Manutenzione**. Scegli dove salvare il file con i chip **Locale** e **Cloud** accanto a **Esporta impostazioni** (vedi **Esportare o importare le impostazioni** più sotto), poi tocca **Esporta impostazioni**. **AAPS** mostra dove andrà il file: il nome del file per **Locale**, **Google Drive** per **Cloud**. Tocca **OK**.

   ![Esportare le impostazioni in un file locale](../images/Maintenance/export_settings_confirm_local.png)

   ![Esportare le impostazioni su Google Drive](../images/Maintenance/export_settings_confirm_cloud.png)

   Scrivi la password master impostata sopra e tocca **OK**.

   ![Password master per l'esportazione](../images/Maintenance/export_settings_password.png)

   Il messaggio **Impostazioni esportate** (locale) o **Esportazione cloud riuscita** (cloud) conferma l'esportazione.

   ![Messaggio Impostazioni esportate](../images/Maintenance/export_settings_done_local.png)

   ![Messaggio Esportazione cloud riuscita](../images/Maintenance/export_settings_done_cloud.png)

3. Con il file explorer del telefono (di solito chiamato “File” o “I miei file”) vai a Memoria interna > AAPS > preferences. Qui vedrai una copia di tutti i file delle preferenze esportati. Il nome del file dovrebbe essere `YYYY-MM-DD_Time_appname.json`. Carica questo file sulla piattaforma cloud che preferisci. Poi, dalla piattaforma cloud, scarica anche una copia sul tuo computer.

(ExportImportSettings-Settings-Export)=

## Esportazione Impostazioni

```{admonition} Where are preferences stored on my phone?
:class: tip
Troverai le tue impostazioni nella **Directory AAPS** che hai selezionato durante la [configurazione di AAPS](#SetupWizard-StoragePermission).</br>
Puoi anche cambiare la **Directory AAPS** nella schermata **Manutenzione** (**menu** (☰) > **Manutenzione**), vedi [Impostare la directory locale di AAPS](#preferences-maintenance-logdirectory).
```

È consigliato esportare le impostazioni con regolarità, soprattutto prima e dopo aver cambiato la configurazione. Puoi fare le esportazioni **manualmente o (meglio) con un'automazione**. Annota la tua password master di AAPS e fai il backup dei file delle impostazioni, copiandoli fuori dal telefono, per esempio in un cloud.

**Nota**: _le impostazioni esportate saranno cifrate con la tua password master di AAPS: senza la password master usata per l'esportazione non potrai importare il file delle impostazioni!_

Se hai dimenticato la password master, puoi [reimpostarla](#FAQ-reset-master-password), ma i file delle impostazioni esportati con la vecchia password richiedono ancora quella vecchia.

### Esportare o importare le impostazioni
Per esportare o importare le impostazioni, apri il **menu** (☰) e seleziona **Manutenzione**. Sotto **Gestione dei file**, i chip **Locale** e **Cloud** accanto a **Esporta impostazioni** e **Importa impostazioni** scelgono dove viene salvato o letto il file delle impostazioni: **Locale** è la directory AAPS sul telefono, **Cloud** è disponibile quando è impostata una [Directory Cloud](#preferences-maintenance-cloud). Toccando un chip lo attivi o lo disattivi; ne resta sempre selezionato almeno uno, ed entrambe le righe hanno la stessa scelta. Poi tocca **Esporta impostazioni** o **Importa impostazioni** per avviare l'operazione.

![Menu Manutenzione con le righe Esporta impostazioni e Importa impostazioni](../images/Maintenance/maintenance_export_import.png)

(ExportImportSettings-Automating-Settings-Export)=
### Automatizzare l'esportazione delle impostazioni

Per automatizzare le esportazioni delle impostazioni [(**vedi Automazione**)](#automating-preference-settings-export) apri [**Impostazioni** > **Manutenzione**](#preferences-maintenance-settings), espandi **Esportazione automatica delle impostazioni** e attiva **Abilita l'esportazione automatica delle impostazioni**.

Ora puoi configurare un'[Automazione](#automating-preference-settings-export) per esportare le impostazioni, a intervalli regolari (_per es._ ogni settimana) oppure dopo un cambio pod.

_**Nota:** quando importi le impostazioni, devi sempre inserire la password master di AAPS!_

![Impostazioni > Manutenzione > Esportazione automatica delle impostazioni con l'interruttore Abilita l'esportazione automatica delle impostazioni](../images/Maintenance/settings_unattended_export.png)

(ExportImportSettings-restoring-from-your-backups-on-a-new-phone-or-fresh-installation-of-aaps)=
## Ripristinare dai backup su un nuovo telefono o dopo una nuova installazione di AAPS

```{admonition} Where are preferences stored on my phone?
:class: tip
Troverai le tue impostazioni nella **Directory AAPS** che hai selezionato durante la [configurazione di AAPS](#SetupWizard-StoragePermission).</br>
Puoi anche cambiare la **Directory AAPS** nella schermata **Manutenzione** (**menu** (☰) > **Manutenzione**), vedi [Impostare la directory locale di AAPS](#preferences-maintenance-logdirectory).</br>
Se **AAPS** perde l'accesso a quella directory (può succedere dopo una reinstallazione o dopo aver cancellato i dati dell'app), mostra una notifica **L'accesso alla directory AAPS è stato perso** e smette di salvare le impostazioni sul telefono finché non [selezioni di nuovo la directory](#preferences-maintenance-logdirectory).
```

Usa queste istruzioni se hai un backup del tuo APK e delle **Impostazioni** da caricare su un nuovo telefono, o se hai dovuto eliminare e reinstallare l'APK sul telefono attuale per qualsiasi motivo.

_Se aggiorni **AAPS** con un APK creato con lo stesso keystore, non dovresti aver bisogno di seguire questa procedura. Resta comunque consigliato creare un backup prima di applicare l'aggiornamento._

Se aggiorni **AAPS** dopo aver perso o sostituito il keystore originale (per esempio perché usi un nuovo computer per la build senza aver trasferito il keystore), assicurati di fare il backup di tutte le impostazioni come descritto sopra e poi disinstalla la versione di **AAPS** presente sul telefono. Vedi [Reinstallare AAPS con un nuovo keystore](#reinstall-aaps) per la procedura completa.

Se serve, [configura il ricevitore della tua sorgente CGM/glicemia](../Getting-Started/CompatiblesCgms.md) prima dei passaggi indicati qui sotto

(ExportImportSettings-tubeless-pumps)=
```{admonition} Tubeless pumps (Omnipod and Medtrum) users
:class: warning
Il file delle **Preferenze** contiene la sessione del pod o del patch che era attivo quando l'hai esportato.
- **Esporta subito dopo ogni attivazione di un pod o di un patch** e copia il file fuori dal telefono.
- **Stesso telefono, pod ancora in funzione:** lascia **Sostituisci anche le impostazioni del micro** senza spunta. Il pod in uso viene mantenuto e vengono importate solo le altre impostazioni.
- **Nuovo telefono che prende in carico il pod:** metti la spunta a **Sostituisci anche le impostazioni del micro** e usa solo un file esportato durante il pod che stai indossando adesso. Un file di un pod precedente sostituisce la sessione del pod in uso e dovrai avviare un nuovo pod.
- **È stata importata per errore la sessione di un vecchio pod:** **AAPS** continua a cercare di raggiungere quel pod e non puoi attivarne uno nuovo. Disattivalo; se non ci riesci, scartalo (vedi per esempio [Scartare un pod](#omnipod-dash-discard-pod) per Omnipod DASH).
```

```{admonition} Pump settings are kept unless you say otherwise
:class: note
Per impostazione predefinita, l'importazione non tocca le impostazioni del micro: il micro selezionato in **Configurazione**, il suo accoppiamento e tutte le altre sue impostazioni restano come sono su questo telefono. Metti la spunta a **Sostituisci anche le impostazioni del micro** nella schermata di importazione solo quando ripristini su un nuovo telefono che deve prendere in carico lo stesso micro. Le impostazioni che non sono nel file non vengono mai eliminate da un'importazione.
```

1. Usando la copia di backup del tuo APK di cui sopra, segui le istruzioni per una [nuova installazione](../SettingUpAaps/TransferringAndInstallingAaps.md)

2. Avvia **AAPS** e consenti tutti i permessi richiesti

3. Esci dalla Configurazione guidata. Importeremo tutte le impostazioni necessarie dalla copia di backup delle **Impostazioni**

4. Dalla schermata principale di **AAPS** tocca **Concedi** e consenti tutti i permessi elencati nel pannello **Permessi richiesti** in alto

5. Dalla schermata principale di **AAPS**, imposta la password master in [Impostazioni > Protezione](#Preferences-master-password) con la stessa password usata per i tuoi backup.

6. Se non l'hai ancora fatto, [imposta la **Directory AAPS**](#preferences-maintenance-logdirectory): dalla schermata principale di **AAPS** apri il **menu** (☰) > **Manutenzione** > **Directory AAPS**.

7. Dalla schermata principale di **AAPS** apri il **menu** (☰) > **Manutenzione** > **Esporta impostazioni** > scrivi la password master impostata sopra > **OK**. Questo creerà la cartella delle preferenze, se non esiste già sul telefono.

8. Scarica dalla tua piattaforma cloud il backup del file delle **Preferenze**.

9. Con il file explorer (di solito chiamato “File” o “I miei file”) sposta il file dai download a `/internal storage/AAPS/preferences`, se la tua **Directory AAPS** è impostata su `/internal storage/AAPS`

10. Dalla schermata principale di **AAPS** apri il **menu** (☰) > **Manutenzione** e tocca **Importa impostazioni**. Seleziona il file delle preferenze da cui vuoi ripristinare (il più recente è in alto). Assicurati di selezionare il file delle preferenze giusto: vengono mostrati tutti i file .json della cartella delle preferenze (o della directory cloud, con **Cloud**).

    ![Elenco dei file delle impostazioni da importare](../images/Maintenance/import_settings_files.png)

    **AAPS** mostra i dettagli del file. Scrivi la password master impostata sopra e tocca **Decifra e verifica**.

11. Dopo la decifratura del file, decidi cosa fare con le impostazioni del micro. Su un nuovo telefono che prende in carico lo stesso micro, metti la spunta a **Sostituisci anche le impostazioni del micro**, così l'accoppiamento e le impostazioni del micro arrivano dal file. Lascia la casella senza spunta per mantenere il micro con cui questo telefono è già accoppiato. Poi tocca **Importa**.

    ![File delle impostazioni decifrato con la casella Sostituisci anche le impostazioni del micro e il pulsante Importa](../images/Maintenance/import_settings_review.png)

12. **AAPS** chiede **Applicare le impostazioni importate?** e ti dice quante impostazioni cambieranno e, se hai lasciato la casella senza spunta, quante impostazioni del micro vengono mantenute. Non è ancora stato scritto nulla, quindi **Annulla** lascia il telefono esattamente com'era. Tocca **OK** per applicare.

    ![Finestra di dialogo per applicare le impostazioni importate](../images/Maintenance/import_settings_apply.png)

13. **AAPS** applica subito le impostazioni importate, senza riavviarsi. Vengono riavviati solo i plugin le cui impostazioni sono cambiate. Durante l'operazione **AAPS** mostra **Applicazione delle impostazioni…**; se il micro è occupato, mostra **In attesa del micro…** e applica le impostazioni quando il micro è libero. Se il micro è ancora occupato dopo un minuto, **AAPS** propone di riprovare. Il messaggio **Impostazioni applicate** conferma che le impostazioni importate sono in uso. Qualsiasi trattamento che avevi messo in coda durante l'importazione viene scartato e **AAPS** ti avvisa che è stato annullato, così non viene inviato nulla due volte al micro.

    ![Messaggio Impostazioni applicate](../images/Maintenance/import_settings_applied.png)

Se il file aveva selezionato un micro che questa versione di **AAPS** non ha, **AAPS** passa al **Micro virtuale** e te lo comunica. Seleziona di nuovo il tuo micro in **Configurazione** e controlla le sue impostazioni.

14. Solo per chi usa micro tubeless (Omnipod e Medtrum): se hai messo la spunta a **Sostituisci anche le impostazioni del micro** e le tue **Preferenze** non sono state salvate dallo stesso pod che stai usando ora, dovrai avviare un nuovo pod per iniziare l'erogazione di insulina.

**Risoluzione problemi:** se non riesci a impostare un profilo attivo dalla schermata principale di **AAPS**, apri il **menu** (☰) in alto a sinistra > **Configurazione** > **Micro** > passa al **Micro virtuale** > poi torna al tuo tipo di micro

(ExportImportSettings-import-from-aaps-3)=

### Importare un file delle impostazioni da AAPS 3.x

Puoi importare un file delle impostazioni esportato da **AAPS** 3.3 o 3.4 con gli stessi passaggi. Il file deve essere un'esportazione cifrata (protetta con la tua password master).

- Nell'elenco dei file, **AAPS** avvisa che il file proviene da una versione principale diversa. È normale: controlla le tue impostazioni dopo l'importazione.
- Le impostazioni che sono state rinominate in **AAPS** v4 vengono convertite quando tocchi **OK**. Prima di quel momento non viene modificato nulla.
- Il numero di impostazioni mostrato in **Applicare le impostazioni importate?** può essere inferiore al numero di impostazioni che vengono davvero modificate.
- Vengono importati i tuoi profili, i plugin selezionati in **Configurazione**, i tuoi obiettivi e la modalità del loop. Se usavi il plugin **ISF Dinamico**, **AAPS** seleziona **SMB** e attiva **ISF Dinamico**.
- La tua insulina non viene importata. Dopo l'importazione, controlla l'insulina contrassegnata come **ATTIVO** in **Gestisci → Impostazioni insulina**, vedi [L'insulina in uso non si può modificare](#v4changes-active-insulin).
- Un file di **AAPS** 3.3 contiene ancora il vecchio accesso a Tidepool. Viene rimosso e devi di nuovo [accedere a Tidepool](../SettingUpAaps/Tidepool.md).
- Le impostazioni che appartengono a questo telefono, per esempio fin dove è arrivata la sincronizzazione con Nightscout, xDrip+ o Tidepool, non vengono mai importate. Le impostazioni che questa versione di **AAPS** non conosce vengono ignorate.

### Nota per gli utenti di Dana RS

- Se hai messo la spunta a **Sostituisci anche le impostazioni del micro**, vengono importate anche le impostazioni di connessione al micro: **AAPS** sul nuovo telefono "conosce" già il micro e quindi non avvia nessuna scansione Bluetooth.
- Accoppia manualmente il nuovo telefono e il micro.