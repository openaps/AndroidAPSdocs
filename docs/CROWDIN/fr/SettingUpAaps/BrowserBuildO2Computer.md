(aaps-ci-option2-computer)=

# Option 2 · Ordinateur – Envoyer votre keystore existant

```{note}
[Option 2](BrowserBuildO2.md) (envoyer un keystore existant) sur un **ordinateur** (Windows / Mac / Linux).
```

## 1. Télécharger le fichier de préparation

:::{include} BrowserBuildDownloadPrep.md
:::

## 2. Démarrer un serveur local et envoyer le keystore

Utiliser un ordinateur (Windows/Mac/Linux)

<!--crowdin: exclude-->
<div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
  <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
    <iframe
      src="https://geo.dailymotion.com/player/x9rdyc6.html?video=x9rdyc6&loop=true&mute=true"
      loading="lazy"
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      frameborder="0"
      allowfullscreen>
    </iframe>
  </div>
</div>

Installez Simple Web Server<br/><br/> Si vous utilisez Windows ou Mac, vous pouvez l'installer depuis le Microsoft Store ou le Mac App Store. Si votre navigateur vous demande s'il faut ouvrir l'application du store, acceptez.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_store.png)<br/><br/>

Exemple sur Mac :

- get → install → open (obtenir → installer → ouvrir)<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server.png)<br/><br/>

- Cliquez sur Get Started<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step1.png)<br/><br/>

- Cliquez sur New Server<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step2.png)<br/><br/>

- Dans Folder Path, sélectionnez le dossier qui contient aaps-ci-preparation.html, puis cliquez sur Create Server.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step3.png)<br/><br/>

- Si vous voyez cet écran, le serveur est démarré.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step4.png)<br/><br/>

- Ne fermez pas Simple Web Server. Passez à votre navigateur et ouvrez<br/><br/> [http://127.0.0.1:8080/aaps-ci-preparation.html](http://127.0.0.1:8080/aaps-ci-preparation.html)<br/><br/>

- For the subsequent steps, please refer to the video below, starting from 2 minutes 18 seconds.<br/><br/>
  <!--crowdin: exclude-->
  <div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
    <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
      <iframe
        src="https://geo.dailymotion.com/player/x9rdvt0.html?video=x9rdvt0&startTime=138&loop=true&mute=true"
        loading="lazy"
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
        frameborder="0"
        allowfullscreen>
      </iframe>
    </div>
  </div>

----

**Suite : [Étape 3 – Autoriser Google Drive](BrowserBuildGoogleDrive.md) →**
