# Open Humans Uploader

## Lahjoita tietosi tieteelle

Voit auttaa yhteisöä lahjoittamalla tietojasi tutkimushankkeisiin! Tämä auttaa tutkijoita antamaan hyvää eteenpäin, kehittämään uusia tieteellisiä ideoita ja tekemään avoimen lähdekoodin closed loop -järjestelmiä tunnetummiksi. AAPS voi synkronoida tietosi [Open Humans](https://www.openhumans.org) -alustan kanssa. Alustalle voit lähettää, yhdistää ja tallentaa henkilökohtaisia tietojasi, kuten geeni-, aktiivisuus- ja terveystietoja.

Sinä päätät täysin, mitä tiedoillesi tapahtuu ja mitä hankkeita haluat tukea antamalla niille pääsyn tietoihisi. Hankkeet arvioivat ja käyttävät tietoja eri tavoin ja eri laajuudessa sen mukaan, mihin hankkeeseen olet liittynyt.

Open Humans -tilillesi lähetetään seuraavat tiedot:

- Glukoosiarvot
- Careportal-tapahtumat (paitsi muistiinpanot)
- Jatketut bolukset
- Profiilin vaihdot
- Päivän kokonaisinsuliiniannokset
- Tilapäiset basaalit
- Tilapäiset tavoitteet
- Asetukset
- Sovelluksen versio
- Laitteen malli
- Näytön mitat

Salaisia tai yksityisiä tietoja, kuten Nightscout-osoitettasi (URL) tai API secretiä, ei lähetetä.

## Käyttöönotto

1. Luo tili [Open Humans](https://www.openhumans.org) -palveluun, jos sinulla ei vielä ole tiliä. Voit halutessasi käyttää olemassa olevaa Google- tai Facebook-tiliäsi.
2. Ota **Open Humans** -lisäosa käyttöön kohdassa [**Kokoonpano** > **Viestintä**](../SettingUpAaps/ConfigBuilder.md).

![Open Humans käytössä kohdassa Kokoonpano > Viestintä](../images/OHUploader1.png)

3. Napauta **Open Humans** -kortin **Asetukset**-painiketta. Voit rajoittaa lataukset aikoihin, jolloin puhelin käyttää Wi-Fi-yhteyttä (**Vain WiFi**) ja/tai on latauksessa (**Vain latauksen aikana**).

![Open Humans -asetukset Vain WiFi ja Vain latauksen aikana](../images/OHUploader_settings.png)

4. Napauta **Open Humans** -kortin **Avaa lisäosa**-painiketta ja sitten **Määritä**-painiketta.

![Open Humans -lisäosan näkymä ja Määritä-painike](../images/OHUploader_setup.png)

5. Napauta **Tervetuloa Open Humansiin** -näytössä **Seuraava**. Lue **Suostumus**-näyttö huolellisesti: siinä näkyvät käyttöehdot ja se, mitkä tiedot ladataan ja mitkä eivät.
6. Ota käyttöön **Ymmärrän ja hyväksyn.** (1) ja napauta **Kirjaudu Open Humansiin** (2).

![Open Humansin Tervetuloa- ja Suostumus-näkymät AAPS:ssä](../images/OHUploader2.png)

7. Open Humans -verkkosivusto avautuu. Kirjaudu sisään tunnuksillasi.
8. Päätä, haluatko piilottaa AAPS Uploader -jäsenyytesi julkisessa Open Humans -profiilissasi (1).
9. Napsauta **Authorize project** (2).

![Kirjautuminen ja hankkeen valtuutus Open Humans -verkkosivustolla](../images/OHUploader_web.png)

```{admonition} Older screenshot
:class: note
Yllä olevat kuvakaappaukset ovat Open Humans -verkkosivuston aiemmasta versiosta, ja niissä näkyy vielä hankkeen vanha nimi **AndroidAPS Uploader**. Vaiheet ovat samat.
```

10. Kun palaat **AAPS**:ään, **Viimeistely** -näyttö kysyy, haluatko jatkaa. Napauta **Jatka**.
11. Odota, kunnes näkyviin tulee **Valmista!**, ja napauta sitten **Sulje**. Tästä lähtien puhelimesi lähettää tietoja taustalla aika ajoin.
12. **Open Humans** -lisäosan näkymässä näkyy nyt **Project Member ID** -tunnuksesi. Napauta **Lähetä nyt**, jos haluat aloittaa latauksen heti.
13. Napauta **Kirjaudu ulos**, jos haluat lopettaa tietojen lähettämisen Open Humansiin.
14. Androidin ilmoitus kertoo, kun lähetys on käynnissä.

![Open Humans -käyttöönoton viimeistely](../images/OHUploader3.png)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä vahvistusnäytöt ovat **Viimeistely** ja **Valmista!**, jonon kokoa ei näytetä, ja painikkeet ovat **Lähetä nyt** ja **Kirjaudu ulos**.
```

15. Voit hallita tietojasi kirjautumalla [Open Humans -verkkosivustolle](https://www.openhumans.org).

![Open Humans -tietojen hallinta](../images/OHWeb.png)

## Jakamismahdollisuudet

### [OPEN-hanke](https://www.open-diabetes.eu/)

OPEN-hanke kokoaa yhteen kansainvälisen ja monialaisen yhteenliittymän, johon kuuluu potilasinnovaattoreita, terveydenhuollon ammattilaisia, yhteiskuntatieteilijöitä, tietojenkäsittelytieteilijöitä ja potilasjärjestöjä. Se tutkii eri näkökulmista itse tehtyjä keinohaimajärjestelmiä (DIY APS), joita yhä useampi diabeetikko käyttää. Lisätietoja saat hankkeen [verkkosivustolta](https://www.open-diabetes.eu/).

Syyskuussa 2020 OPEN-hanke käynnisti [kyselyn](https://survey.open-diabetes.eu/), jossa voi myös lahjoittaa Open Humansiin lähettämiäsi tietoja. Hankkeen sivustolla ja itse kyselyssä on [ohje](https://open-diabetes.eu/en/open-survey/survey-tutorials/) siitä, miten lahjoitat tietosi OPEN-hankkeelle.

### [OpenAPS Data Commons](https://www.openhumans.org/activity/openaps-data-commons/)

OpenAPS Data Commons luotiin, jotta DIYAPS-yhteisön tietoaineistoja voi jakaa helposti tutkimuskäyttöön. Tietoja jaetaan sekä perinteisille tutkijoille, jotka tekevät perinteisiä tutkimuksia, että yhteisön ryhmille tai yksittäisille ihmisille, jotka haluavat tarkastella tietoja osana omia tutkimushankkeitaan. OpenAPS Data Commons käyttää Open Humans -alustaa, jotta ihmiset voivat helposti lähettää ja jakaa DIYAPS-järjestelmiensä tietoja, myös AAPS:n, Loopin ja OpenAPS:n tietoja.

Voit siirtää tietosi Open Humansiin kolmella tavalla:

1. siirrä tietosi Open Humansiin AAPS:n uploader-toiminnolla
2. siirrä tietosi Open Humansiin Nightscout Data Transfer -toiminnolla
3. lähetä tiedostot Open Humansiin käsin.

Kun olet luonut tilin ja tietosi siirtyvät Open Humansiin, liity myös OpenAPS Data Commonsiin, jos haluat lahjoittaa tietosi tutkimukseen.

## Käyttöehdot

Tämä on avoimen lähdekoodin työkalu, joka kopioi tietosi [Open Humansiin](https://www.openhumans.org). Meillä ei ole oikeutta jakaa tietojasi kolmansille osapuolille ilman nimenomaista lupaasi. Hankkeen ja sovelluksen vastaanottamat tiedot tunnistetaan satunnaisen käyttäjätunnuksen (ID) avulla, ja ne siirretään turvallisesti Open Humans -tilille vain, jos olet antanut siihen luvan. Voit lopettaa lähettämisen ja poistaa lähettämäsi tiedot milloin tahansa osoitteessa [www.openhumans.org](https://www.openhumans.org). Huomaa, että kaikki tietoja vastaanottavat hankkeet eivät ehkä tue tätä.

Katso myös [Open Humansin käyttöehdot](https://www.openhumans.org/terms/).

## Tietosuoja

Open Humans suojaa yksityisyyttäsi antamalla sinulle numeerisen tunnuksen (ID) jokaista hanketta varten. Näin hankkeet voivat tunnistaa sinut samaksi henkilöksi, mutta eivät selvittää henkilöllisyyttäsi. AAPS:n lähettämä sovellustunnus (Application ID) toimii samalla tavalla ja auttaa vain tietojen hallinnassa. Lisätietoja löydät täältä:

- [Open Humansin tietojen käyttöperiaatteet (Data Use Policy)](https://www.openhumans.org/data-use/)
- [Open Humans ja tietosuoja-asetus (GDPR)](https://www.openhumans.org/gdpr/)
