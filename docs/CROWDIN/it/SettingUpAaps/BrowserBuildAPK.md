(github-build-apk)=

# Build da browser – Passo 4: Crea l'APK

```{note}
Questo è il **Passo 4** della [Build da browser](BrowserBuild.md). Prima completa il [Passo 3 – Autorizza Google Drive](BrowserBuildGoogleDrive.md).
```

## AAPS-CI: GitHub Actions per creare l'APK di AAPS
 - Adatto a tutti gli utenti.

```{tab-set}

:::{tab-item} Wiki
### Avvia il workflow per creare l'APK firmato

1. Nella tua copia di AndroidAPS su GitHub, seleziona Actions.
2. Espandi All Workflows.
3. Seleziona AAPS-CI

![Actions AAPS-CI](../images/update/CI/GitHubActions1.png)

4. Scorri in basso e tocca Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. Lascia **Use workflow from** sul branch master. In **Select AAPS Version** seleziona la versione di **AAPS** che vuoi creare (di solito la più recente). Seleziona la [variante](#browserbuild-variant) (fullRelease) e tocca Run workflow.



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. Vedrai il messaggio Workflow run was successfully requested. Aggiorna la pagina del browser e potrai seguire l'avanzamento della build. Quando l'azione finisce, AAPS CI mostra un segno di spunta verde. Hai creato con successo la versione aggiornata di AAPS.

![Monitor Workflow](../images/update/CI/GitHubActions4.png)

### Installa l'APK di AAPS

1. Apri il tuo Google Drive
2. Entra nella cartella AAPS, seleziona la cartella della nuova versione e troverai sia la versione per il telefono sia quella per lo smartwatch (Wear).

![Google Drive Location](../images/update/CI/GitHubActions5.png)
:::  

:::{tab-item} Video
<div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
  <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
    <iframe
      src="https://geo.dailymotion.com/player/x9rdwms.html?video=x9rdwms&loop=true&mute=true"
      loading="lazy"
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      frameborder="0"
      allowfullscreen>
    </iframe>
  </div>
</div>
:::  

```

## Scelta della versione da creare

**Con il metodo da browser si possono creare solo le versioni di AAPS dalla 3.3.2.1 in poi.**

Tocca **Select AAPS Version** e scegli la versione da creare. La versione più recente è in cima all'elenco.

![Elenco di Select AAPS Version](../images/Building-the-App/CI/BrowserBuildVariant2.png)

(browserbuild-variant)=

## Scelta della variante

*Nota: le app per Android e per Android Wear (smartwatch) vengono create automaticamente.*

  - Scegli la variante che ti serve:
    - fullRelease: per l'uso normale con un micro, con tutte le funzioni.
    - [aapsclientRelease, aapsclient2Release, aapsclient3Release](#RemoteControl_aapsclient): per chi si prende cura di te (serve [Nightscout](../SettingUpAaps/Nightscout.md)). `aapsclient3Release` crea **AAPSClient3**, disponibile dalla versione 4.0 di **AAPS** (vedi [Informazioni su AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions)).
    - pumpcontrolRelease: per sostituire l'app o il controller del tuo micro

![](../images/Building-the-App/CI/BrowserBuildVariant3.png)

Le varianti che finiscono con “Debug” creano l'APK in modalità debug, utile agli sviluppatori per risolvere problemi.

<!-- If you want to test the items in a pull request has been moved to dev page /AdvancedOptions/DevBranch.md -->

----

Quando la build riesce, l'apk viene salvato nel tuo Google Drive. Continua con [Trasferire e installare AAPS sul telefono](TransferringAndInstallingAaps.md).

```{note}
Da settembre 2026, la [verifica degli sviluppatori Android](#android-developer-verification) di Google può impedire di installare l'APK toccando il file, a seconda del tuo Paese. Le soluzioni gratuite sono spiegate in quella pagina.
```

Se la build non riesce, prima [scopri nel log della build cosa è andato storto](#aaps-ci-read-the-logs), poi vedi [Build da browser: risoluzione problemi](../GettingHelp/BrowserBuildTroubleshooting.md). Per includere un commit specifico nella tua build, vedi [cherry-pick di un commit](#github-cherry-pick).
