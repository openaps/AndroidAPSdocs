# Aggiornare a una nuova versione o a un altro branch

## Crea l'app tu stesso invece di scaricarla

**AAPS** non è disponibile per il download, a causa delle norme sui dispositivi medici. È legale creare l'app per uso personale, ma non devi dare una copia ad altri! Per i dettagli vedi la [pagina delle Domande frequenti (FAQ)](../UsefulLinks/FAQ.md).

## Note importanti

- Aggiorna alla nuova versione di **AAPS** il prima possibile, appena è disponibile una nuova release.
- Quando è disponibile una nuova release, nell'app **AAPS** stessa ricevi un banner informativo sulla nuova versione.
- La nuova versione viene annunciata anche su Facebook al momento del rilascio.
- Dopo il rilascio, leggi con attenzione le [Note di rilascio](ReleaseNotes.md) e chiarisci ogni dubbio con la community su Facebook o Discord, prima di procedere con l'aggiornamento.
- Aggiorni da **AAPS** 3.x? Leggi prima [Cosa è cambiato in AAPS v4](V4Changes.md): elenca le funzioni che sono state spostate, rinominate o rimosse.
- Non dimenticare di [esportare le tue impostazioni](ExportImportSettings.md). Se devi reimportarle dopo l'aggiornamento (per esempio dopo una reinstallazione con un nuovo keystore), scegli se sostituire anche le impostazioni del micro.

## Aggiornare AAPS con la build da browser

Hai già creato la tua app AAPS con un browser? Segui le istruzioni del metodo che hai usato:

- **AAPS Builder**: crei l'app dalla pagina **Build AAPS** del tuo repository privato (di solito chiamato `my-aaps`) e scarichi l'app da GitHub. Segui [Aggiornare AAPS con AAPS Builder](#aaps-builder-updates). Non c'è nessun fork da sincronizzare.
- **Fork e file di preparazione**: esegui il workflow **AAPS-CI** nella tua copia (fork) di AndroidAPS, un repository chiamato `AndroidAPS` nel tuo account GitHub, e l'app arriva nel tuo Google Drive. Segui [Aggiornare con un browser (fork)](./UpdateBrowserBuild.md).

## Aggiornare AAPS con Android Studio

Segui [queste istruzioni](./UpdateComputerBuild.md).

## Aggiornare AAPS con la riga di comando

Usa le [stesse istruzioni](../SettingUpAaps/CLIBuild.md) della prima creazione di AAPS, ma scarica le nuove modifiche con git (pull).

(Update-to-new-version-check-aaps-version-on-phone)=

## Dopo l'aggiornamento

Questi passaggi sono uguali per ogni metodo di build. Controlla nelle [Note di rilascio](../Maintenance/ReleaseNotes.md) se ci sono istruzioni specifiche dopo l'aggiornamento.

Dopo aver installato il nuovo apk:

- puoi controllare la versione di **AAPS** sul telefono aprendo il **menu** (☰) in alto a sinistra e poi **Informazioni** (come nello screenshot qui sotto). puoi vedere la versione attuale di **AAPS**;
- se hai dovuto prima disinstallare **AAPS**, assicurati di aver importato le tue impostazioni; e
- controlla le impostazioni di **AAPS** in **Impostazioni** e assicurati che siano ancora corrette.

![Finestra Informazioni su con la versione di AAPS installata](../images/update/about_dialog_version.png)