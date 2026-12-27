(reinstall-aaps)=
# Reinstallare AAPS con un nuovo keystore

Ogni apk di **AAPS** è firmato con un **keystore**. Un aggiornamento si installa sopra la tua **AAPS** attuale solo se è firmato con lo **stesso keystore**: in quel caso restano tutte le tue impostazioni e i tuoi dati. Per questo è consigliato conservare il keystore e la sua password in un posto sicuro.

Se provi a installare un apk firmato con un keystore diverso da quello di prima, compare un messaggio di errore che spiega che l'installazione non è riuscita!

(reinstall-aaps-when)=
## Quando serve reinstallare?

Devi disinstallare e reinstallare **AAPS** quando il nuovo apk è firmato con un keystore diverso, per esempio:

- Non trovi il vecchio keystore o la sua password.
- Hai creato un nuovo keystore, per esempio con l'[Opzione 1 della compilazione dal browser](../SettingUpAaps/BrowserBuildKeystore.md) o con **Create a new key** in [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md).
- Compili su un nuovo computer e non hai copiato il keystore su quel computer.

Se hai ancora il tuo keystore, non ti serve questa pagina: riutilizzalo e [aggiorna **AAPS**](../Maintenance/UpdateToNewVersion.md) sopra la versione attuale.

(reinstall-aaps-before)=
## Prima di iniziare

- Disinstallare **AAPS** cancella tutte le sue impostazioni, i tuoi [obiettivi](../SettingUpAaps/CompletingTheObjectives.md) e la connessione attuale con il micro. Li recuperi importando il tuo **file delle impostazioni**, quindi assicurati di averne uno recente.
- Il file delle impostazioni non contiene la cronologia di trattamenti e glicemia. Se carichi i dati su [Nightscout](../SettingUpAaps/SettingUpTheReportingServer.md), puoi recuperarli dopo la reinstallazione (passo 8).
- Ti serve la tua [**password master**](#Preferences-master-password): il file delle impostazioni è crittografato con quella. Reimpostare una password master dimenticata qui non aiuta: un file delle impostazioni si può importare solo con la password con cui è stato esportato (vedi [Come reimpostare la password master?](#FAQ-reset-master-password)).
- **Se usi Omnipod o Medtrum:** leggi prima [Micro tubeless](#ExportImportSettings-tubeless-pumps). Il file delle impostazioni deve essere stato esportato durante il pod o il patch che porti adesso.
- Se serve, [configura il ricevitore della tua fonte CGM/glicemia](../Getting-Started/CompatiblesCgms.md) prima di iniziare.

(reinstall-aaps-steps)=
## Passi

Le immagini mostrano il passaggio da **AAPS** 3.4 (passi da 1 a 3) ad **AAPS** 4 (passi da 6 a 8). Le altre versioni sono leggermente diverse.

(reinstall-aaps-export)=
### 1. Esporta le tue impostazioni

Esporta le tue impostazioni con la versione di **AAPS** che è installata ora sul telefono. Per i dettagli, vedi [Esportazione Impostazioni](#ExportImportSettings-Settings-Export).

In **AAPS** 3.4: apri **Manutenzione** e tocca **Opzioni di esportazione**. Sotto **Impostazioni utente**, spunta **Archivio locale** e tocca **OK**.

*Nota: puoi usare anche l'[archivio cloud](#preferences-maintenance-cloud) per avere una copia di sicurezza. È una buona idea, ma tieni l'archivio locale per recuperare le impostazioni in fretta.*

![Opzioni di esportazione con Impostazioni utente su Archivio locale](../images/ReinstallAaps/reinstall_export_options_local.png)

Ora il pulsante riporta **Esporta impostazioni (locale)**. Toccalo.

![Manutenzione con il pulsante Esporta impostazioni (locale)](../images/ReinstallAaps/reinstall_export_settings_local.png)

**AAPS** mostra il nome del file che creerà. Tocca **OK**, scrivi la tua password master e tocca **OK**.

![Conferma dell'esportazione delle impostazioni con il nome del file](../images/ReinstallAaps/reinstall_export_confirm.png)

In **AAPS** 4: apri **Manutenzione**, seleziona il chip **Locale** accanto a **Esporta impostazioni** e tocca **Esporta impostazioni**.

(reinstall-aaps-copy)=
### 2. Copia il file delle impostazioni fuori dal telefono

Il file è nella cartella **preferences** della tua [directory **AAPS**](#SetupWizard-StoragePermission), con un nome come `2026-10-13_222735_full.json`. Copialo o caricalo in un altro posto (per esempio il tuo computer o un servizio di archiviazione cloud). Di solito il file resta sul telefono dopo la disinstallazione, ma tieni comunque una copia altrove.

(reinstall-aaps-nightscout-before)=
### 3. Sincronizza con Nightscout

Questo passo non è obbligatorio, ma è consigliato se usi [DynISF](#Open-APS-features-DynamicISF): ti permette di ripartire subito con i dati attuali, senza aspettare 5 giorni per costruire i dati che il plugin richiede. NSClient V3 deve essere [attivato e configurato](../SettingUpAaps/SettingUpTheReportingServer.md).

Assicurati che Nightscout abbia tutti i tuoi dati prima di disinstallare.

Apri **NSClient**, tocca il pulsante **Sincronizzazione completa** in fondo alla schermata, poi **OK**.

![Schermata di NSClient con il pulsante Sincronizzazione completa](../images/ReinstallAaps/reinstall_ns_fullsync_menu_before.png)

*Nota: il tempo necessario dipende dal servizio di hosting di Nightscout.*

![Conferma della sincronizzazione completa](../images/ReinstallAaps/reinstall_ns_fullsync_confirm.png)

Poi **AAPS** ti propone di pulire il suo database. **OK** toglie dal telefono i dati più vecchi di 3 mesi, e la sincronizzazione diventa molto più veloce. **Annulla** sincronizza senza pulire. Il database del telefono viene comunque cancellato quando disinstalli, quindi vanno bene entrambe le scelte.

![Domanda sulla pulizia del database](../images/ReinstallAaps/reinstall_ns_fullsync_cleanup.png)

Lascia **AAPS** in esecuzione finché la sincronizzazione non è finita.

(reinstall-aaps-build)=
### 4. Compila il nuovo apk

[Compila](../SettingUpAaps/BuildingAaps.md) un nuovo apk firmato con il tuo nuovo keystore e trasferiscilo sul telefono.

(reinstall-aaps-uninstall)=
### 5. Disinstalla AAPS

Nelle **Impostazioni** > **App** > **AAPS** del telefono, tocca **Disinstalla** e conferma con **OK**.

![Informazioni sull'app AAPS con il pulsante Disinstalla](../images/ReinstallAaps/reinstall_uninstall_appinfo.png)

(reinstall-aaps-install)=
### 6. Installa e avvia la nuova AAPS

[Installa](../SettingUpAaps/TransferringAndInstallingAaps.md) il nuovo apk e avvia **AAPS**. La [configurazione guidata](../SettingUpAaps/SetupWizard.md) chiede i permessi di cui **AAPS** ha bisogno: tocca **Concedi** per ognuno. Questo disattiva di nuovo anche l'[ottimizzazione della batteria](#setup-wizard-bluetooth-battery-optimisation).

![Elenco Permessi richiesti della configurazione guidata](../images/ReinstallAaps/reinstall_permissions.png)

Per **Directory AAPS**, seleziona la stessa cartella **AAPS** di prima (quella che contiene la cartella **preferences**), tocca **Usa questa cartella** e **Consenti**.

![Selezione della cartella AAPS esistente](../images/ReinstallAaps/reinstall_aaps_directory.png)

Quando **AAPS** trova le impostazioni esportate, la configurazione guidata mostra la schermata [Trovate impostazioni memorizzate](#setup-wizard-import-settings), dove puoi importarle. Puoi anche chiudere la configurazione guidata e importare da **Manutenzione**, come descritto qui sotto.

(reinstall-aaps-import)=
### 7. Importa le tue impostazioni

Se il file delle impostazioni non è più sul telefono, copialo di nuovo nella cartella **preferences** della tua directory **AAPS**.

Apri il menu (☰) > **Manutenzione**, seleziona il chip **Locale** accanto a **Importa impostazioni** e tocca **Importa impostazioni**.

![Manutenzione con Importa impostazioni](../images/ReinstallAaps/reinstall_maintenance_import.png)

L'elenco mostra ogni file con la sua versione di **AAPS** e la sua età. Scegli il file che hai esportato al passo 1.

![Elenco dei file delle impostazioni da importare](../images/ReinstallAaps/reinstall_import_file_list.png)

Non devi prima impostare una password master nella nuova **AAPS**. Scrivi la password master che hai usato per l'esportazione in **Password di decifratura** e tocca **Decripta**. Il messaggio **File was encrypted with a different password** è normale: la nuova **AAPS** non conosce ancora la tua password. L'importazione la ripristina insieme alle altre impostazioni.

![Password di decifratura per il file delle impostazioni](../images/ReinstallAaps/reinstall_import_password.png)

Spunta **Sostituisci anche le impostazioni del micro**: senza questa opzione, il micro e le sue impostazioni non vengono ripristinati. Se usi Omnipod o Medtrum: spunta l'opzione solo se il file è stato esportato durante il pod o il patch che porti adesso (vedi [Micro tubeless](#ExportImportSettings-tubeless-pumps)).

![Sostituisci anche le impostazioni del micro, spuntato](../images/ReinstallAaps/reinstall_import_replace_pump.png)

Tocca **Importa**, poi **OK** per applicare le impostazioni e di nuovo **OK** su **Impostazioni applicate**.

![Conferma dell'applicazione delle impostazioni importate](../images/ReinstallAaps/reinstall_import_apply.png)

(reinstall-aaps-nightscout-after)=
### 8. Recupera la cronologia da Nightscout

Apri il menu (☰) > [**Configurazione**](../SettingUpAaps/ChangeAapsConfiguration.md) > **Comunicazione** e tocca **Apri plugin** sotto **NSClientV3**. Controlla che lo stato sia **Connesso**. Se non lo è, vedi [Risoluzione problemi di NSClient](TroubleshootingNsClient.md).

![Comunicazione con il pulsante Apri plugin di NSClientV3](../images/ReinstallAaps/reinstall_ns_open_plugin.png)

Tocca il pulsante **Sincronizzazione completa** in fondo alla schermata e **OK**. Il database è nuovo, quindi puoi rispondere alla domanda sulla pulizia in uno dei due modi.

![Schermata di NSClientV3 con il pulsante Sincronizzazione completa](../images/ReinstallAaps/reinstall_ns_fullsync_menu_after.png)

**AAPS** carica i tuoi dati da Nightscout. Il log mostra **Full sync finished** quando ha finito.

La Sincronizzazione completa prende solo i dati che un master **AAPS** ha scritto su Nightscout. Se il log dice "*No records of an AAPS master found, only food is taken*" (nessun record di un master AAPS trovato, viene preso solo il cibo), vedi [La Sincronizzazione completa non carica nulla, o solo il cibo](#troubleshooting-nsclient-full-sync-nothing).

![Log di NSClientV3 con Full sync finished](../images/ReinstallAaps/reinstall_ns_fullsync_finished.png)

(reinstall-aaps-check)=
### 9. Controlla e continua con il loop

Controlla che il micro sia connesso e che arrivino i valori del CGM, poi continua con il loop.

(reinstall-aaps-afterwards)=
## Dopo

D'ora in poi usa sempre il tuo nuovo keystore e conservalo, con la sua password, in un posto sicuro fuori dal telefono. Vedi [Creare i backup](../Maintenance/ExportImportSettings.md).
