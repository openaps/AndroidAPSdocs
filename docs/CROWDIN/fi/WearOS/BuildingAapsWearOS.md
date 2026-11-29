# Wear AAPS -sovelluksen rakentaminen

Wear OS -älykellon **AAPS**-sovellus (**Wear apk**, `aaps-wear-….apk`) on eri asennustiedosto kuin puhelimen **AAPS**-sovellus. Tarvitset molemmat: puhelimen sovellus ajaa loopia, kellon sovellus näyttää sen tiedot ja voi lähettää sille komentoja. Kellon sovellus asennetaan puhelimesta, katso [AAPS:n määrittäminen Wear OS -kelloon](WearOsSmartwatch.md).

Sovellukset toimivat yhdessä vain, kun ne vastaavat toisiaan:

- **Sama AAPS-versio** puhelimessa ja kellossa.
- **Sama keystore** molempien sovellusten allekirjoitukseen.

Helpoin tapa varmistaa tämä on rakentaa molemmat sovellukset **samaan aikaan**, samalla rakennuskerralla. Selainrakennus tekee tämän puolestasi: jokainen rakennuskerta tuottaa puhelimen apk:n ja Wear-apk:n yhdessä. Android Studiolla tai komentorivillä rakennat Wear-apk:n toisena vaiheena heti puhelimen apk:n jälkeen.

```{note}
Käytätkö jo **AAPS**:ää puhelimessasi, mutta sinulla ei ole Wear-apk:ta samalta rakennuskerralta? Rakenna molemmat sovellukset uudelleen samalla keystorella ja asenna myös puhelimen sovellus uudelleen. Kuukausia myöhemmin tai eri Android Studio -versiolla rakennettu Wear-apk ei todennäköisesti ole yhteensopiva puhelimen sovelluksen kanssa.
```

## Tuetut Wear OS -versiot

**AAPS** toimii kelloissa, joissa on **Wear OS 3.0, 3.2 tai 3.5** (Android 11, API-taso 30) **tai uudempi** (Wear OS 4, 5 ja 6). Wear OS 2 -kelloja ei tueta.

```{warning}
AAPS-kellotaulut ovat saatavilla Wear OS -älykelloille, joiden API-taso on 30–33 (Wear OS 3.0, 3.2, 3.5 ja 4).<br>
Uudemmat Wear OS -versiot rikkovat AAPS-kellotauluja vähitellen — katso [Wear OS -kellotaulujen muutokset](#wearos-watchface-changes) ja [Wear OS 5:n rajoitukset](#BuildingAapsWearOs-WearOS5).
```

(building-aaps-wear-os-method)=

## Wear-apk:n hankkiminen rakennustavallasi

Seuraa sen tavan ohjetta, jolla [rakennat AAPS:n](../SettingUpAaps/BuildingAaps.md).

(building-aaps-wear-os-browser)=

### Selainrakennus (suositeltu)

**Mitään ylimääräistä ei tarvitse tehdä.** Jokainen selainrakennus tuottaa kaksi tiedostoa samasta lähdekoodista ja samalla keystorella:

- `aaps-….apk`: puhelimen sovellus.
- `aaps-wear-….apk`: kellon sovellus.

Wear-apk vastaa [varianttia](#browserbuild-variant), jonka valitsit rakentamiseen: `fullRelease` tuottaa **AAPS Wear** -sovelluksen, `aapsclientRelease` **AAPSClient Wear** -sovelluksen ja `pumpcontrolRelease` **PumpControl Wear** -sovelluksen. Kukin Wear-sovellus toimii vain sitä vastaavan puhelinsovelluksen kanssa.

Mistä Wear-apk löytyy:

- **AAPS Builder**: vieritä build-sivulla alas kohtaan **Artifacts** ja lataa `aaps-wear-….apk` puhelimen sovelluksen vierestä, kuten kohdassa [Vaihe 5 – Asenna sovellus puhelimeesi](#aaps-builder-step5) näytetään. Lataa se puhelimeen, jossa **AAPS** toimii, jos asennat kellon sovelluksen puhelimesta (Wear Installer 2 tai Easy Fire Tools), tai tietokoneellesi, jos käytät ADB:tä.

  ![Artifacts, joissa puhelin- ja kellosovellus](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

- **Fork ja Google Drive**: avaa Google Drivesi, kansio `AAPS` ja sitten rakentamasi version kansio. Siinä ovat puhelimen apk ja Wear-apk, katso [Vaihe 4 – Rakenna APK](#github-build-apk).

  ![Sijainti Google Drivessa](../images/update/CI/GitHubActions5.png)

Säilytä Wear-apk varmuuskopioissasi yhdessä puhelimen apk:n kanssa. **AAPS Builderissa** tiedostot säilyvät build-sivulla vain 14 päivää.

Seuraavaksi: asenna Wear-apk kelloon, katso [AAPS:n määrittäminen Wear OS -kelloon](WearOsSmartwatch.md).

(building-aaps-wear-os-android-studio)=

### Android Studio

Wear-apk rakennetaan kuten puhelimen apk, toisena allekirjoitettuna rakennuskertana. Tee se heti puhelimen apk:n jälkeen, samalla Android Studio -versiolla ja samalla keystorella.

- Seuraa ohjetta [Rakentaminen Android Studiolla](../SettingUpAaps/ComputerBuild.md).
- Kun pääset ohjeen ”Rakenna allekirjoitettu AAPS-apk” kohtaan [moduulin valinta](#Building-APK-wearapk), valitse **`AndroidAPS.wear`**.

![Wear-moduuli](../images/Building-the-App/wear_build1.png)

Valitse ”**fullRelease**”, niin saat **AAPS**:n Wear-apk-tiedoston.

![Wear-moduuli](../images/Building-the-App/wear_build2.png)

Voit halutessasi rakentaa avattavasta valikosta sen sijaan version **“pumpcontrolRelease”**. Sillä voit vain ohjata pumppua etänä, ilman loopia.

Seuraavaksi: asenna Wear-apk kelloon, katso [AAPS:n määrittäminen Wear OS -kelloon](WearOsSmartwatch.md).

(building-aaps-wear-os-troubleshooting)=

#### Android Studio -rakennuksen vianmääritys

Kun rakennat koko **AAPS**-sovelluksen (ja itse asiassa minkä tahansa allekirjoitetun sovelluksen), Android Studio luo samaan kansioon .json-tiedoston. Tämä aiheuttaa sitten virheitä [commitoimattomista muutoksista](#troubleshooting_androidstudio-uncommitted-changes), kun yrität rakentaa seuraavan allekirjoitetun sovelluksen, kuten **AAPS**:n Wear-sovelluksen. Nopein ratkaisu on mennä kansioon, johon koko AAPS-sovellus on rakennettu. Kansiosi on luultavasti jotain tällaista:

`C:\Users\Your Name\AndroidStudioProjects\AndroidAPS\app\full\release.`

Poista tarpeeton .json-tiedosto tai siirrä se pois kansiosta. Yritä sitten rakentaa **AAPS**:n Wear-sovellus uudelleen. Jos se ei auta, tarkempi [vianmääritysopas](../GettingHelp/TroubleshootingAndroidStudio.md) auttaa löytämään tiedoston, joka aiheuttaa ongelman. Se voi olla myös keystore-tiedostosi.

(building-aaps-wear-os-cli)=

### Komentorivi

Seuraa ohjetta [Rakentaminen komentorivillä (CLI)](../SettingUpAaps/CLIBuild.md) ja toista käännös- ja allekirjoitusvaiheet `wear`-moduulille samalla keystorella:

```sh
./gradlew :wear:assembleFullRelease
```

Allekirjoittamaton Wear-apk tallentuu kansioon `wear/build/outputs/apk/full/release/`. Allekirjoita se `apksigner`-työkalulla täsmälleen kuten puhelimen apk ja asenna se sitten kelloon, katso [AAPS:n määrittäminen Wear OS -kelloon](WearOsSmartwatch.md).
