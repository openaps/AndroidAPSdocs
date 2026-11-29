(aaps-ci-google-drive-auth)=

# Selainrakennus – vaihe 3: Valtuuta Google Drive

```{note}
Tämä on [selainrakennuksen](BrowserBuild.md) **vaihe 3**. Tee ensin [vaihe 2 – Luo allekirjoitus-keystore](BrowserBuildKeystore.md).
```

```{warning}
Riippumatta siitä, kumpaa aiempaa ohjetta noudatit (vaihtoehto 1 tai vaihtoehto 2), sinun ON lisättävä Google Driven valtuutus, jotta selainrakennus onnistuu.
```

Huomaa: jos teit tämän osan jo videon mukana, voit siirtyä suoraan kohtaan [Vaihe 4 – Rakenna APK](BrowserBuildAPK.md).

```{warning}
Jos Googlen valtuutus ei käynnisty tai valmistelusivu ei toimi, sulje valmistelusivu, avaa `aaps-ci-preparation.html` uudelleen samalla tavalla kuin vaiheessa 2 ja aloita tämä vaihe alusta. Katso [vianmääritys](#aaps-ci-preparation-web).
```

Palaa valmistelusivun välilehteen.

Vieritä alas Google Drive Auth -osioon ja napauta Start Auth.

![](../images/Building-the-App/CI/BrowserBuildStep44.png)

Valitse Google-tilisi.

![](../images/Building-the-App/CI/BrowserBuildGAUTH1.png)

Vieritä alas ja hyväksy käyttöoikeus. Verkkosivu tarvitsee sen saadakseen Google Driven todennusavaimen.

Napauta Continue.

![](../images/Building-the-App/CI/BrowserBuildGAUTH2.png)

`GDRIVE_OAUTH2`-kenttä täyttyy. Napauta ylintä Copy-painiketta.

![](../images/Building-the-App/CI/BrowserBuildGAUTH3.png)

Vaihda takaisin GitHub-välilehteen.

Vieritä alas kohtaan Repository secrets ja napauta New repository secret.

Jos noudatit vaihtoehtoa 1, näet tämän:

![](../images/Building-the-App/CI/BrowserBuildGAUTH4.png)

Jos noudatit vaihtoehtoa 2, avaimia on enemmän:

![](../images/Building-the-App/CI/BrowserBuildGAUTH4b.png)

Liitä juuri kopioimasi teksti Name-kenttään. Saat liittämisvalikon näkyviin painamalla tekstikenttää pitkään.

![](../images/Building-the-App/CI/BrowserBuildGAUTH5.png)

Vaihda valmistelusivun välilehteen.

Napauta toista Copy-painiketta.

![](../images/Building-the-App/CI/BrowserBuildGAUTH6.png)

Vaihda takaisin GitHub-välilehteen.

1. Liitä juuri kopioimasi teksti Secret-kenttään. Saat liittämisvalikon näkyviin painamalla tekstikenttää pitkään.

2. Napauta Add secret.

![](../images/Building-the-App/CI/BrowserBuildGAUTH7.png)

Sinulla pitäisi nyt olla joko kaksi (vaihtoehto 1) tai viisi (vaihtoehto 2) secret-merkintää.

![](../images/Building-the-App/CI/BrowserBuildGAUTH8.png)

Kun APK-tiedosto on rakennettu, GitHub voi nyt tallentaa sen Google Driveesi.

----

**Seuraavaksi: [Vaihe 4 – Rakenna APK](BrowserBuildAPK.md) →**
