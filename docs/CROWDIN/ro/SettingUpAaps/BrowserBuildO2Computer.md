(aaps-ci-option2-computer)=

# Opțiunea 2 · Computer – Încărcați keystore-ul existent

```{note}
[Opțiunea 2](BrowserBuildO2.md) (încărcarea unui keystore existent) pe un **computer** (Windows / Mac / Linux).
```

## 1. Descărcați fișierul de pregătire

:::{include} BrowserBuildDownloadPrep.md
:::

## 2. Porniți un server local și încărcați keystore-ul

Folosiți un computer (Windows/Mac/Linux)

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

Instalați Simple Web Server<br/><br/> Dacă folosiți Windows sau Mac, îl puteți instala din Microsoft Store sau din Mac App Store. Dacă browserul vă întreabă dacă să deschidă aplicația magazinului, permiteți acest lucru.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_store.png)<br/><br/>

Exemplu pe Mac:

- obțineți → instalați → deschideți<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server.png)<br/><br/>

- Apăsați Get Started<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step1.png)<br/><br/>

- Apăsați New Server<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step2.png)<br/><br/>

- În Folder Path, selectați dosarul în care se află aaps-ci-preparation.html, apoi apăsați Create Server.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step3.png)<br/><br/>

- Dacă vedeți acest ecran, serverul a fost pornit.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step4.png)<br/><br/>

- Nu închideți Simple Web Server. Treceți la browser și deschideți<br/><br/> [http://127.0.0.1:8080/aaps-ci-preparation.html](http://127.0.0.1:8080/aaps-ci-preparation.html)<br/><br/>

- Pentru pașii următori, urmăriți videoclipul de mai jos, începând de la minutul 2:18.<br/><br/>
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

**Următorul pas: [Pasul 3 – Autorizați Google Drive](BrowserBuildGoogleDrive.md) →**
