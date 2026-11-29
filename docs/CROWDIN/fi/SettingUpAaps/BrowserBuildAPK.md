(github-build-apk)=

# Selainrakennus – vaihe 4: Rakenna APK

```{note}
Tämä on [selainrakennuksen](BrowserBuild.md) **vaihe 4**. Tee ensin [vaihe 3 – Valtuuta Google Drive](BrowserBuildGoogleDrive.md).
```

## AAPS-CI GitHub Actions -työnkulku AAPS:n APK:n rakentamiseen
 - Sopii tavallisille käyttäjille.

```{tab-set}

:::{tab-item} Ohje
### Suorita työnkulku allekirjoitetun APK:n rakentamiseksi

1. Valitse AndroidAPS:n GitHub-kopiossasi Actions.
2. Laajenna All Workflows.
3. Valitse AAPS-CI

![Actions AAPS-CI](../images/update/CI/GitHubActions1.png)

4. Vieritä alas ja napauta Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. Jätä **Use workflow from** -kohtaan master-haara. Valitse **Select AAPS Version** -kohdasta **AAPS**-versio, jonka haluat rakentaa (yleensä uusin). Valitse [variantti](#browserbuild-variant) (fullRelease) ja napauta Run workflow.



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. Näet viestin Workflow run was successfully requested. Päivitä selainsivu, niin voit seurata build-ajon etenemistä. Kun ajo on valmis, AAPS CI -toiminnon kohdalla näkyy vihreä valintamerkki. Olet rakentanut Android APS:n päivitetyn version onnistuneesti.

![Monitor Workflow](../images/update/CI/GitHubActions4.png)

### Asenna AAPS:n APK

1. Avaa Google Drivesi
2. Avaa kansio AAPS ja valitse uuden version kansio: sieltä löydät sekä puhelinversion että Android Wear -version.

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

## Version valinta

**Selainmenetelmällä voi rakentaa vain AAPS-versioita 3.3.2.1 ja uudempia.**

Napauta **Select AAPS Version** ja valitse rakennettava versio. Uusin versio on luettelon ylimpänä.

![Select AAPS Version -luettelo](../images/Building-the-App/CI/BrowserBuildVariant2.png)

(browserbuild-variant)=

## Variantin valinta

*Huomaa: sekä Android- että Android Wear -sovellukset rakennetaan automaattisesti.*

  - Valitse tarvitsemasi variantti:
    - fullRelease: tavalliseen pumpun käyttöön, kaikki toiminnot käytössä.
    - [aapsclientRelease, aapsclient2Release, aapsclient3Release](#RemoteControl_aapsclient): omaisille (vaatii [Nightscoutin](../SettingUpAaps/Nightscout.md)). `aapsclient3Release` rakentaa **AAPSClient3**-sovelluksen, joka on saatavilla **AAPS**-versiosta 4.0 alkaen (katso [Tietoa AAPSClient-, AAPSClient2- ja AAPSClient3-sovelluksista](#remotecontrol-aapsclient-versions)).
    - pumpcontrolRelease: korvaa pumpun sovelluksen tai ohjaimen

![](../images/Building-the-App/CI/BrowserBuildVariant3.png)

”Debug”-päätteiset variantit tarkoittavat, että APK rakennetaan debug-tilassa, mikä auttaa kehittäjiä vianmäärityksessä.

<!-- If you want to test the items in a pull request has been moved to dev page /AdvancedOptions/DevBranch.md -->

----

Kun build-ajo onnistuu, APK tallennetaan Google Driveesi. Jatka sivulle [AAPS:n siirtäminen ja asentaminen älypuhelimeen](TransferringAndInstallingAaps.md).

```{note}
Syyskuusta 2026 alkaen Googlen [Android-kehittäjien vahvistus](#android-developer-verification) voi maastasi riippuen estää APK:n asentamisen tiedostoa napauttamalla. Maksuttomat kiertotavat selitetään sillä sivulla.
```

Jos build-ajo epäonnistuu, [selvitä ensin build-lokista, mikä meni vikaan](#aaps-ci-read-the-logs), ja katso sitten [Selainrakennuksen vianmääritys](../GettingHelp/BrowserBuildTroubleshooting.md). Jos haluat sisällyttää tietyn commitin build-ajoon, katso [commitin poiminta (cherry-pick)](#github-cherry-pick).
