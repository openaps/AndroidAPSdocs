# AAPS:n rakentaminen

## Rakenna itse lataamisen sijaan

**AAPS-sovellusta (apk-tiedostoa) ei voi ladata valmiina lääkinnällisiä laitteita koskevien säädösten vuoksi. Sovelluksen rakentaminen omaan käyttöön on laillista, mutta et saa antaa kopiota muille!**

Lisätietoja on [UKK-sivulla](../UsefulLinks/FAQ.md).

---

AAPS-sovelluksen voi rakentaa (build) kolmella tavalla:

### Rakenna selaimella (suositeltu)

Voit rakentaa sovelluksen verkkoselaimessa GitHub Actionsin avulla. Android-puhelimella [AAPS Builder](#aaps-builder) -asetussivu opastaa sinut vaihe vaiheelta, ja käynnistät jokaisen build-ajon itse. Tietokoneella tai iPhonella voit myös rakentaa sovelluksen forkin avulla ja tallentaa sen Google Driveen.

**[Noudata näitä ohjeita.](./BrowserBuild.md)**

----

### Rakenna Android Studiolla

Voit rakentaa sovelluksen tietokoneellasi Android Studiolla. Tämä oli aiemmin ainoa rakennustapa, nykyään Android Studiota käyttävät lähinnä kehittäjät, jotka aikovat muuttaa koodia.

**[Noudata näitä ohjeita.](./ComputerBuild.md)**

----

### Rakenna komentorivillä

Tämä vaihtoehto on tarkoitettu niille, jotka haluavat rakentaa AAPS:n paikallisesti komentorivillä asentamatta Android Studiota.

**[Noudata näitä ohjeita.](./CLIBuild.md)**

----

(building-aaps-troubleshooting)=
## Jos build-ajo epäonnistuu

Jokaisella rakennustavalla on oma vianmääritysosionsa:

* **AAPS Builder**: [AAPS Builderin vianmääritys](#aaps-builder-troubleshooting)
* **Selainrakennus** tietokoneelta tai iPhonelta: [Selainrakennuksen vianmääritys](#aaps-ci-troubleshooting)
* **Android Studio**: [Android Studion vianmääritys](../GettingHelp/TroubleshootingAndroidStudio.md)

Kadotitko keystoren tai sen salasanan? Katso [AAPS:n uudelleenasennus (uusi keystore)](#reinstall-aaps).

Jos sovellus on rakennettu, mutta se ei asennu puhelimeesi, katso [AAPS:n siirtäminen ja asentaminen](TransferringAndInstallingAaps.md).

Jos ongelmaasi ei ole lueteltu, katso [Mistä saan apua](../GettingHelp/WhereCanIGetHelp.md).
