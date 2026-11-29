# Aggiornare con un browser (fork)

```{tip}
Hai creato AAPS con **AAPS Builder**? Non ti serve questa pagina: vedi [Aggiornare AAPS con AAPS Builder](#aaps-builder-updates).
```

## Crea l'app tu stesso invece di scaricarla

**AAPS** non è disponibile per il download, a causa delle norme sui dispositivi medici. È legale creare l'app per uso personale, ma non devi dare una copia ad altri! Per i dettagli vedi la [pagina delle Domande frequenti (FAQ)](../UsefulLinks/FAQ.md).

```{note}
Se vuoi aggiornare **AAPS** con il browser per la prima volta: copia il file di backup del tuo keystore sul tuo Google Drive. Poi segui la [procedura della build da browser di **AAPS**](../SettingUpAaps/BrowserBuild.md) invece di questa guida. Invece di creare un nuovo keystore, devi selezionare quello che hai copiato dal tuo computer.
Questa operazione è obbligatoria solo la prima volta. Per gli aggiornamenti successivi potrai seguire questa guida.
```

```{tip}
**Passi ad AAPS Builder?** [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) è la build da browser più semplice: non c'è nessun fork da sincronizzare e scarichi l'app direttamente da GitHub. Non sei obbligato a passare: questa guida continua a funzionare. Se passi, prima procurati una copia del tuo keystore dal tuo fork, come spiegato in [Se vieni dalla build da browser precedente](#aaps-builder-from-fork). Altrimenti la nuova build non potrà aggiornare l'AAPS sul tuo telefono.
```

## Panoramica dell'aggiornamento a una nuova versione di AAPS con il browser

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

Se hai problemi, vedi la pagina separata sulla [risoluzione problemi della build da browser](../GettingHelp/BrowserBuildTroubleshooting.md).

### Esporta le tue impostazioni

Esporta le impostazioni dalla versione di **AAPS** che hai sul telefono. Forse non ti servirà, ma meglio essere prudenti.

Se non ricordi come fare, vedi la pagina [Creare e ripristinare i backup](ExportImportSettings.md).

(Update-to-new-version-update-your-repo)=
### Aggiorna il tuo repository GitHub

[Accedi a GitHub](https://github.com/login).

1. Seleziona Repositories.
2. Scorri in basso e seleziona il tuo repository AndroidAPS.

![Seleziona il repository AndroidAPS](../images/update/CI/GitHubUpdate1.png)

3. Controlla di usare la tua copia di AndroidAPS (Forked from nightscout/AndroidAPS)
4. Tocca Sync Fork per aggiornarla (il numero di commit di ritardo può essere diverso da quello dell'immagine)



![Sincronizza il repository AndroidAPS](../images/update/CI/GitHubUpdate2.png)

5. Tocca Update Branch

![Aggiorna il repository AndroidAPS](../images/update/CI/GitHubUpdate3.png)

Nota: se per errore hai modificato la tua copia di AndroidAPS, vedrai questa schermata. Scarta (Discard) tutte le modifiche (commit) per tornare alla versione rilasciata.

![Scarta le modifiche indesiderate](../images/update/CI/GitHubUpdate4.png)

Ora hai sincronizzato (aggiornato) la tua copia con l'ultima release di **AAPS**. Ottimo lavoro.

![Repository sincronizzato](../images/update/CI/GitHubUpdate5.png)

### Avvia il workflow per creare l'APK firmato

1. Nella tua copia di AndroidAPS su GitHub, seleziona Actions.
2. Espandi All Workflows.
3. Seleziona AAPS-CI

![Actions AAPS-CI](../images/update/CI/GitHubActions1.png)

4. Scorri in basso e tocca Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. Lascia il branch impostato su master. In **Select AAPS Version** controlla che sia selezionata la **4.0.0**, la versione più recente in cima all'elenco. Se il tuo fork non è aggiornato, la versione preselezionata è più vecchia: se avvii il workflow con il modulo così com'è, ricrei quella versione più vecchia e la tua app non viene aggiornata. Scegli la [variante](#browserbuild-variant) (fullRelease), poi tocca Run workflow.

   ```{note}
   L'elenco delle versioni fa parte del workflow nel tuo fork. Se manca la **4.0.0**, il tuo fork non è ancora sincronizzato: torna a [Aggiorna il tuo repository GitHub](#Update-to-new-version-update-your-repo).
   ```



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. Vedrai il messaggio Workflow run was successfully requested. Aggiorna la pagina del browser e potrai seguire l'avanzamento della build. Quando l'azione finisce, AAPS CI mostra un segno di spunta verde. Hai fatto con successo la build della versione aggiornata di **AAPS**. Questo significa che gli apk di Master e Wear vengono ora salvati direttamente sul tuo Google Drive (come qui sotto). L'apk di AAPSClient si può scaricare da Github > nightscout > AndroidAPS [qui](https://github.com/nightscout/AndroidAPS/releases)


![Controlla il workflow](../images/update/CI/GitHubActions4.png)


### Installa l'APK di AAPS

1. Apri il tuo Google Drive
2. Entra nella cartella AAPS, seleziona la cartella della nuova versione e troverai sia la versione per il telefono sia quella per lo smartwatch (Wear).

![Posizione su Google Drive](../images/update/CI/GitHubActions5.png)

```{note}
Da settembre 2026, la [verifica degli sviluppatori Android](#android-developer-verification) di Google può impedire di installare l'APK toccando il file, a seconda del tuo Paese. Le soluzioni gratuite sono spiegate in quella pagina.
```

Continua [qui](#Update-to-new-version-check-aaps-version-on-phone)

(update-browser-build-troubleshooting)=

## Risoluzione problemi

Se qualcosa va storto, niente panico.

Respira!

Poi controlla se il tuo problema è già documentato: vedi la [risoluzione problemi di AAPS Builder](#aaps-builder-troubleshooting) se usi **AAPS Builder**, oppure la [risoluzione problemi della build da browser](#aaps-ci-troubleshooting) negli altri casi.

Se hai bisogno di altro aiuto, chiedi agli altri utenti di **AAPS** su [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) o su [Discord](https://discord.gg/4fQUWHZ4Mw).
