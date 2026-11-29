(browser-build)=

# Selainrakennus

AAPS:n rakentaminen GitHub Actionsilla.

**Vanhin tuettu AAPS-versio on 3.3.2.1.**

## Rakenna itse lataamisen sijaan

**AAPS-sovellusta (apk-tiedostoa) ei voi ladata valmiina lääkinnällisiä laitteita koskevien säädösten vuoksi. Sovelluksen rakentaminen omaan käyttöön on laillista, mutta et saa antaa kopiota muille!**

Lisätietoja on [UKK-sivulla](../UsefulLinks/FAQ.md).

(Building-APK-without-a-computer)=

## Valitse rakennustapa

Valitse tapa, joka sopii laitteeseen, jolla rakennat:

### Android-puhelimella: AAPS Builder (suositeltu)

Asetussivu opastaa sinua luomaan oman yksityisen build-repositorion GitHubiin. Mitään ei tarvitse asentaa, valmistelutiedostoa ei tarvita, ja käynnistät jokaisen build-ajon itse. Lataat sovelluksen suoraan GitHubista. Google Drive on valinnainen.

Tämä toimii myös tietokoneen selaimessa.

**→ [Rakenna AAPS Builderilla](BrowserBuildAapsBuilder.md)**

### Tietokoneella tai iPhonella / iPadilla: fork ja valmistelutiedosto

Teet GitHubissa kopion (forkin) AAPS:n lähdekoodista, luot keystoren valmistelutiedostolla, ja valmis sovellus tallennetaan Google Driveesi. Noudata alla olevia neljää vaihetta.

```{note}
**Rakennatko jo forkilla?** Jatka sen päivittämistä sivun [Päivitys selaimella](../Maintenance/UpdateBrowserBuild.md) ohjeiden mukaan tai siirry AAPS Builderiin. Ennen siirtymistä hae kopio keystorestasi forkistasi: katso [Siirtyminen aiemmasta selainrakennuksesta](#aaps-builder-from-fork).
```

Tarvitset selaimessa useita välilehtiä ja vaihdat niiden välillä. Esimerkki Chromesta:

![fork_aaps](../images/Building-the-App/CI/BrowserBuildTabs.png)

```{note}
Joudut siirtymään välilehdeltä toiselle: aloita niin, että kaikki välilehdet ovat suljettuina, jotta et eksy vaihtaessasi niiden välillä.
```

#### Mitä tarvitset

- **Google-tili**, jotta valmis sovellus voidaan tallentaa Google Driveesi.
- **GitHub-tili** (maksuton) – luot sen vaiheessa 1.
- **Verkkoselain**, jossa voi pitää useita välilehtiä auki yhtä aikaa (alla oletetaan Chrome).
- Pieni **apuohjelma valmistelutiedoston suorittamiseen**. Tarvittava apuohjelma riippuu laitteesta, jolla rakennat – mitään ei tarvitse asentaa nyt, vaihe 2 opastaa sinut laitteesi mukaan:
  - **Tietokone (Windows / Mac / Linux):** Simple Web Server.
  - **iPhone / iPad:** ei lisäsovellusta – käytät sisäänrakennettua Tiedostot-sovellusta ja selainta.

#### Vaiheet

Selainrakennus koostuu sarjasta valintoja. Noudata näitä vaiheita järjestyksessä:

1. **[Luo GitHub-fork](BrowserBuildFork.md)** – tee oma kopiosi AAPS:n lähdekoodista.
2. **[Luo allekirjoitus-keystore](BrowserBuildKeystore.md)** – tärkein valinta: luo uusi keystore (vaihtoehto 1) tai lähetä nykyinen keystoresi (vaihtoehto 2), ja noudata sitten laitteesi sivua.
3. **[Valtuuta Google Drive](BrowserBuildGoogleDrive.md)** – anna GitHubin tallentaa valmis sovellus Google Driveesi.
4. **[Rakenna APK](BrowserBuildAPK.md)** – suorita GitHub Actions -työnkulku ja valitse versio ja variantti.

Jos kohtaat ongelmia, katso **[Selainrakennuksen vianmääritys](../GettingHelp/BrowserBuildTroubleshooting.md)**. Valinnaisia forkiin liittyviä toimintoja varten katso [keystoren vieminen](#ci-keystore-export) tai [commitin cherry-pick](#github-cherry-pick).

----

**Aloita [vaiheesta 1 – Luo GitHub-fork](BrowserBuildFork.md) →**

```{toctree}
:hidden:

AAPS Builder <BrowserBuildAapsBuilder.md>
Vaihe 1: Luo fork <BrowserBuildFork.md>
Vaihe 2: Luo keystore <BrowserBuildKeystore.md>
Vaihe 3: Valtuuta Google Drive <BrowserBuildGoogleDrive.md>
Vaihe 4: Rakenna APK <BrowserBuildAPK.md>
```
