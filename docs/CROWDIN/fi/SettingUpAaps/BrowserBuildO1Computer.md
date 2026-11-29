(aaps-ci-option1-computer)=

# Vaihtoehto 1 · Tietokone – Luo uusi keystore

```{note}
[Vaihtoehto 1](BrowserBuildO1.md) (uuden keystoren luominen) **tietokoneella** (Windows / Mac / Linux).
```

## 1. Lataa valmistelutiedosto

:::{include} BrowserBuildDownloadPrep.md
:::

## 2. Käynnistä paikallinen palvelin ja luo keystore

Käytä tietokonetta (Windows/Mac/Linux)

Avaa verkkosivu [https://simplewebserver.org/download.html](https://simplewebserver.org/download.html)

Asenna Simple Web Server<br/> Jos käytät Windowsia tai Macia, voit asentaa sen Microsoft Storesta tai Mac App Storesta.<br/> Jos selain kysyy, avataanko sovelluskauppa, salli se.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_store.png)<br/>

Esimerkki Macilla:

- get → install → open<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server.png)<br/><br/>

- Napsauta Get Started<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step1.png)<br/><br/>

- Napsauta New Server<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step2.png)<br/><br/>

- Valitse Folder Path -kohdassa kansio, jossa aaps-ci-preparation.html on, ja napsauta sitten Create Server.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step3.png)<br/><br/>

- Kun näet tämän näkymän, palvelin on käynnistetty.<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step4.png)<br/><br/>

- Älä sulje Simple Web Serveriä. Vaihda selaimeesi ja avaa<br/> [http://127.0.0.1:8080/aaps-ci-preparation.html](http://127.0.0.1:8080/aaps-ci-preparation.html)<br/><br/>

- Katso seuraavat vaiheet alla olevasta videosta kohdasta 1 min 37 s alkaen.

  <!--crowdin: exclude-->
  <div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
    <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
      <iframe
        src="https://geo.dailymotion.com/player/x9rdrpy.html?video=x9rdrpy&startTime=97&loop=true&mute=true"
        loading="lazy"
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
        frameborder="0"
        allowfullscreen>
      </iframe>
    </div>
  </div>

----

**Seuraavaksi: [Vaihe 3 – Valtuuta Google Drive](BrowserBuildGoogleDrive.md) →**
