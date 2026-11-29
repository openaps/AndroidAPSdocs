(aaps-ci-option2-computer)=

# Vaihtoehto 2 · Tietokone – Lataa nykyinen keystoresi

```{note}
[Vaihtoehto 2](BrowserBuildO2.md) (nykyisen keystoren lataaminen) **tietokoneella** (Windows / Mac / Linux).
```

## 1. Lataa valmistelutiedosto

:::{include} BrowserBuildDownloadPrep.md
:::

## 2. Käynnistä paikallinen palvelin ja lataa keystore

Käytä tietokonetta (Windows/Mac/Linux)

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

Asenna Simple Web Server<br/><br/> Jos käytät Windowsia tai Macia, voit asentaa sen Microsoft Storesta tai Mac App Storesta. Jos selain kysyy, avataanko sovelluskauppa, salli se.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_store.png)<br/><br/>

Esimerkki Macilla:

- get → install → open<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server.png)<br/><br/>

- Napsauta Get Started<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step1.png)<br/><br/>

- Napsauta New Server<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step2.png)<br/><br/>

- Valitse Folder Path -kohdassa kansio, jossa aaps-ci-preparation.html on, ja napsauta sitten Create Server.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step3.png)<br/><br/>

- Kun näet tämän näkymän, palvelin on käynnistetty.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step4.png)<br/><br/>

- Älä sulje Simple Web Serveriä. Vaihda selaimeesi ja avaa<br/><br/> [http://127.0.0.1:8080/aaps-ci-preparation.html](http://127.0.0.1:8080/aaps-ci-preparation.html)<br/><br/>

- Katso seuraavat vaiheet alla olevasta videosta kohdasta 2 min 18 s alkaen.<br/><br/>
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

**Seuraavaksi: [Vaihe 3 – Valtuuta Google Drive](BrowserBuildGoogleDrive.md) →**
