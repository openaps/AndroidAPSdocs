# AAPS:n päivittäminen uuteen versioon tai haaraan

## Rakenna itse lataamisen sijaan

**AAPS**:ää ei voi ladata valmiina lääkinnällisiä laitteita koskevien säädösten vuoksi. Sovelluksen rakentaminen omaan käyttöön on laillista, mutta et saa antaa kopiota muille! Lisätietoja on [UKK-sivulla](../UsefulLinks/FAQ.md).

## Tärkeitä huomautuksia

- Päivitä **AAPS**:n uuteen versioon mahdollisimman pian, kun uusi julkaisu on saatavilla.
- Kun uusi julkaisu on saatavilla, saat **AAPS**-sovelluksessa ilmoituspalkin uudesta versiosta.
- Uudesta versiosta ilmoitetaan myös Facebookissa julkaisun yhteydessä.
- Lue julkaisun jälkeen [julkaisutiedot](ReleaseNotes.md) huolellisesti ja selvitä mahdolliset kysymykset yhteisön kanssa Facebookissa tai Discordissa ennen kuin aloitat päivityksen.
- Päivitätkö **AAPS** 3.x:stä? Lue ensin [Mitä AAPS v4:ssä muuttui](V4Changes.md): siinä luetellaan ominaisuudet, jotka on siirretty, nimetty uudelleen tai poistettu.
- Muista [viedä asetuksesi](ExportImportSettings.md). Jos sinun on tuotava ne takaisin päivityksen jälkeen (esimerkiksi kun olet asentanut sovelluksen uudelleen uudella keystorella), valitset, korvataanko myös pumpun asetukset.

## AAPS:n päivittäminen selainrakennuksella

Oletko jo rakentanut AAPS-sovelluksesi selaimessa? Seuraa käyttämäsi tavan ohjeita:

- **AAPS Builder**: rakennat sovelluksen yksityisen repositoriosi (yleensä nimeltään `my-aaps`) **Build AAPS** -sivulta ja lataat sovelluksen GitHubista. Seuraa ohjetta [AAPS:n päivittäminen AAPS Builderilla](#aaps-builder-updates). Synkronoitavaa forkia ei ole.
- **Fork ja valmistelutiedosto**: suoritat **AAPS-CI**-työnkulun omassa AndroidAPS-kopiossasi (forkissa), joka on GitHub-tililläsi oleva repositorio nimeltä `AndroidAPS`, ja sovellus tallentuu Google Driveesi. Seuraa ohjetta [Päivitys selaimessa (fork)](./UpdateBrowserBuild.md).

## AAPS:n päivittäminen Android Studiolla

Seuraa [näitä ohjeita](./UpdateComputerBuild.md).

## AAPS:n päivittäminen komentorivillä

Käytä [samoja ohjeita](../SettingUpAaps/CLIBuild.md) kuin AAPS:n aiemmassa rakentamisessa, mutta hae uudet muutokset gitillä (pull).

(Update-to-new-version-check-aaps-version-on-phone)=

## Päivityksen jälkeen

Nämä vaiheet ovat samat kaikilla rakennustavoilla. Tarkista [julkaisutiedoista](../Maintenance/ReleaseNotes.md), onko päivityksen jälkeen tehtävä jotain erityistä.

Kun olet asentanut uuden APK:n:

- voit tarkistaa puhelimesi **AAPS**-version avaamalla vasemmasta yläkulmasta **valikon** (☰) ja sitten **Tietoja** (kuten alla olevassa kuvakaappauksessa). näet nykyisen **AAPS**-version;
- jos sinun piti ensin poistaa **AAPS**:n asennus, varmista, että olet tuonut asetuksesi; ja
- tarkista **AAPS**-asetuksesi kohdassa **Asetukset** ja varmista, että ne ovat edelleen oikein.

![Tietoja-ikkuna, jossa näkyy asennettu AAPS-versio](../images/update/about_dialog_version.png)