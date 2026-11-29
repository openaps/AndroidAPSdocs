(browser-build)=

# Build da browser

Creare AAPS con GitHub Actions.

**La versione minima di AAPS supportata è la 3.3.2.1.**

## Crea l'app tu stesso invece di scaricarla

**L'app AAPS (un file apk) non è disponibile per il download, a causa delle norme sui dispositivi medici. È legale creare l'app per uso personale, ma non devi dare una copia ad altri!**

Per i dettagli vedi la [pagina delle Domande frequenti (FAQ)](../UsefulLinks/FAQ.md).

(Building-APK-without-a-computer)=

## Scegli come fare la build

Scegli il metodo adatto al dispositivo da cui fai la build:

### Su un telefono Android: AAPS Builder (consigliato)

Una pagina di configurazione ti guida nella creazione del tuo repository privato per le build su GitHub. Non devi installare nulla, non serve il file di preparazione e avvii tu ogni build. Scarichi l'app direttamente da GitHub. Google Drive è facoltativo.

Funziona anche dal browser di un computer.

**→ [Build da browser con AAPS Builder](BrowserBuildAapsBuilder.md)**

### Da un computer o da un iPhone / iPad: fork e file di preparazione

Fai una copia (fork) del codice sorgente di AAPS su GitHub, crei il tuo keystore con un file di preparazione e l'app creata viene salvata nel tuo Google Drive. Segui i quattro passi qui sotto.

```{note}
**Hai già una build con un fork?** Continua ad aggiornarlo come descritto in [Aggiornare con un browser](../Maintenance/UpdateBrowserBuild.md), oppure passa ad AAPS Builder. Per passare, prima prendi una copia del tuo keystore dal tuo fork: vedi [Se vieni dalla build da browser precedente](#aaps-builder-from-fork).
```

Dovrai usare più schede nel browser e passare dall'una all'altra. Esempio con Chrome:

![fork_aaps](../images/Building-the-App/CI/BrowserBuildTabs.png)

```{note}
Dovrai passare da una scheda all'altra: inizia con tutte le schede chiuse, per non perderti quando ti sposti dall'una all'altra.
```

#### Cosa ti serve

- Un **account Google**, così l'app creata può essere salvata nel tuo Google Drive.
- Un **account GitHub** (gratuito): lo crei nel Passo 1.
- Un **browser web** che possa tenere aperte più schede insieme (qui sotto si usa Chrome).
- Un piccolo **programma di supporto per aprire il file di preparazione**. Quale ti serve dipende dal dispositivo da cui fai la build. Non devi installare nulla adesso: il Passo 2 ti guida per il tuo dispositivo:
  - **Computer (Windows / Mac / Linux):** Simple Web Server.
  - **iPhone / iPad:** nessuna app aggiuntiva, usi l'app File e il browser già presenti.

#### I passi

La build da browser è una serie di scelte. Segui questi passi in ordine:

1. **[Crea il tuo fork GitHub](BrowserBuildFork.md)**: fai la tua copia personale del codice sorgente di AAPS.
2. **[Crea il tuo keystore di firma](BrowserBuildKeystore.md)**: è la scelta chiave. Genera un nuovo keystore (Opzione 1) o carica quello che hai già (Opzione 2), poi segui la pagina per il tuo dispositivo.
3. **[Autorizza Google Drive](BrowserBuildGoogleDrive.md)**: permetti a GitHub di salvare l'app creata nel tuo Google Drive.
4. **[Crea l'APK](BrowserBuildAPK.md)**: avvia il workflow di GitHub Actions e scegli la versione e la variante.

Se hai dei problemi, vedi **[Build da browser: risoluzione problemi](../GettingHelp/BrowserBuildTroubleshooting.md)**. Per le operazioni facoltative con un fork, vedi [esportare il keystore](#ci-keystore-export) o [fare il cherry-pick di un commit](#github-cherry-pick).

----

**Inizia dal [Passo 1 – Crea il tuo fork GitHub](BrowserBuildFork.md) →**

```{toctree}
:hidden:

AAPS Builder <BrowserBuildAapsBuilder.md>
Passo 1: Crea il fork <BrowserBuildFork.md>
Passo 2: Crea il keystore <BrowserBuildKeystore.md>
Passo 3: Autorizza Google Drive <BrowserBuildGoogleDrive.md>
Passo 4: Crea l'APK <BrowserBuildAPK.md>
```
