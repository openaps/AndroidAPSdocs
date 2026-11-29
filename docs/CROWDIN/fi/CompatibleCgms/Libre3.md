# **FreeStyle Libre 3** ja 3+

FreeStyle Libre 3 (FSL3) vaatii erityiset asetukset, jotta AAPS saa verensokeriarvot. FreeStyle Libre 3 (FSL3) -arvot voi saada AAPS:ään kahdella tavalla.

![FL3](../images/libre3/libre3_juggluco_xdrip_data_flow.jpeg)

Alla kuvatut tavat käyttävät erillistä Juggluco-sovellusta. Juggluco vastaanottaa sensorilta raakadataa 1 minuutin välein ja välittää sen xDripille tai AAPS:lle. Uudet sensorit voi käynnistää joko Libre 3 -sovelluksella tai suoraan Jugglucossa. Alla oleva ohje kuvaa sensorin käynnistämisen Juggluco-sovelluksella. Jos sensori on käynnistetty LibreView-tilille kirjautuneena, Jugglucon ja Libre 3 -sovelluksen välillä voi myös vaihtaa vastaanottavana sovelluksena.

Juggluco voi myös välittää tiedot LibreView-palveluun jaettavaksi terveydenhuollon ammattilaisten kanssa, kun sensori on käynnistetty Libre 3 -sovelluksella.

xDripissä sensorin voi kalibroida välillä -40 mg/dL – +20 mg/dL (-2,2 mmol/L – +1,1 mmol/L) mittarilla mitatun arvon ja sensorilukemien välisten erojen korjaamiseksi.

## Tapa 1: 1 minuutin lukemien käyttö suoraan
**AAPS** on suunniteltu 5 minuutin lukemille. Siksi 1 minuutin arvojen käsittelyssä on toisinaan rajoituksia.

Katso [täältä](#juggluco-to-aaps).


## Tapa 2: 1 minuutin lukemien muuntaminen 5 minuutin arvoiksi xDripin avulla
Tässä tavassa Juggluco vastaanottaa sensorilta raakadataa 1 minuutin välein ja välittää sen xDripille, joka tasoittaa sen 5 minuutin välein tuleviksi arvoiksi ja välittää ne AAPS:lle.

### Vaihe 1: Jugglucon käyttöönotto
Lataa ja asenna Juggluco-sovellus [täältä](https://www.juggluco.nl/Juggluco/download.html). Noudata ohjeita [täällä](https://www.juggluco.nl/Juggluco/libre3/)

Varmista, että lähetät glukoosiarvot xDripille: Jugglucon asetuksissa voit määrittää Jugglucon lähettämään glukoosiarvonsa muille sovelluksille. Juggluco voi lähettää kolmenlaisia tällaisia lähetyksiä (broadcast): **Patched Libre broadcast** -lähetystä käytti alun perin muokattu (patched) LibreLink-sovellus, ja sillä voi lähettää glukoosiarvoja xDripille.

### Vaihe 2: xDripin käyttöönotto

Älypuhelimen xDrip-sovellus vastaanottaa verensokeriarvot.

- Jos et ole vielä ottanut sitä käyttöön, lataa [xDrip](https://github.com/NightscoutFoundation/xDrip) ja noudata [xDrip-asetukset-sivun](../CompatibleCgms/xDrip.md) ohjeita.
- Valitse xDripissä tietolähteeksi ”Libre2 (patched app)”.
- Kirjoita tarvittaessa ”BgReading:d,xdrip libre_receiver:v” kohtaan Less Common Settings → Extra Logging Settings → Extra tags for logging. Tämä kirjaa lokiin lisää virheilmoituksia vianmääritystä varten.

![xDrip LibreLink -lokitus](../images/Libre2_Tags.png)

- Teknisesti nykyinen verensokeriarvo lähetetään xDripiin minuutin välein. Painotetun keskiarvon suodatin laskee oletuksena tasoitetun arvon viimeisten 25 minuutin ajalta. Voit muuttaa ajanjaksoa NFC Scan features -valikossa.

  → Hamburger menu → Settings → NFC Scan features → Smooth libre 3 data when using xxx method

  ![xDripin lisäasetukset Libre 2 & raaka-arvot](../images/libre3/xDrip_Libre3_Smooth.png)



### Vaihe 3: Sensorin käynnistys xDripissä

Käynnistä sensori xDripissä valinnoilla ”Start Sensor” ja ”not today”. Puhelinta ei tarvitse pitää sensorin päällä. Itse asiassa ”Start Sensor” ei fyysisesti käynnistä Libre 3 -sensoria eikä ole siihen missään tapauksessa yhteydessä. Sillä vain kerrotaan xDripille, että uusi sensori toimittaa verensokeriarvoja. Jos mahdollista, syötä kaksi verestä mitattua arvoa alkukalibrointia varten. Nyt verensokeriarvojen pitäisi näkyä xDripissä 5 minuutin välein. Väliin jääneitä arvoja, esimerkiksi kun olit liian kaukana puhelimestasi, ei täydennetä jälkikäteen (backfill).

Jos tietoja ei vieläkään tule, odota vähintään 15–20 minuuttia.

Sensorin vaihdon jälkeen xDrip tunnistaa uuden sensorin automaattisesti ja poistaa kaikki kalibrointitiedot. Voit tarkistaa verensokerisi aktivoinnin jälkeen ja tehdä uuden alkukalibroinnin.

### Vaihe 4: AAPS:n määritys

- Katso [täältä](#juggluco-to-xdrip) ja palaa sitten tälle sivulle.

- Jos **AAPS** ei saa verensokeriarvoja, kun puhelin on lentotilassa, käytä asetusta ”Identify receiver”
- Poista tasoitus käytöstä (xDrip tekee sen jo)

## Seuraavat sensorinvaihdot

1. Avaa Juggluco ja kirjoita muistiin nykyisen sensorin sarjanumero

![Libren sarjanumero](../images/libre3/step_13.jpg)

2. Skannaa nyt uusi sensorisi puhelimesi NFC-lukijalla. Juggluco näyttää ilmoituksen, jos käynnistys onnistui.
3. Kun olet valmis poistamaan vanhan sensorin käytöstä, avaa Jugglucon valikko napsauttamalla mitä tahansa tyhjää kohtaa näytön vasemmassa yläkulmassa.
4. Valitse vanhentunut sensori ja napauta ”Terminate”

![Sensorin lopetus (Terminate)](../images/libre3/step_14.jpg)

Huomautus: kun kaksi sensoria on aktiivisena, Juggluco lähettää xDripille uusimman arvon kummasta tahansa sensorista. Jos sensoreita ei ole kalibroitu näyttämään verensokeria samalla tavalla, xDripille voi tulla hyppiviä verensokeriarvoja. Jos lopetat väärän sensorin, voit aktivoida sen uudelleen skannaamalla sensorin.

## Sensorin vaihtaminen Libre 3 -sovelluksen ja Jugglucon välillä

Jos sensori on käynnistetty LibreView-tilille kirjautuneena, Jugglucon ja Libre 3 -sovelluksen välillä voi myös vaihtaa vastaanottavana sovelluksena. Tähän tarvitaan seuraavat vaiheet:

1. Asenna Libre 3 -sovellus Google Play Kaupasta
2. Ota Libre 3 -sovellus käyttöön sillä LibreView-tilillä, jolla sensori aktivoitiin.
3. Lopeta Juggluco-sovellus Androidin asetuksissa painikkeella ”Pakota lopetus”.
4. Napsauta Libre 3 -valikossa ”Start Sensor” (käynnistä sensori), valitse ”Yes” (kyllä), ”Next” (seuraava) ja skannaa sensorisi.
5. Muutaman minuutin kuluttua verensokeriarvojen pitäisi näkyä Libre 3 -sovelluksessa.

Jos haluat vaihtaa Libre 3 -sovelluksesta Jugglucoon, pakota Libre 3 -sovellus pysähtymään (force stop) Androidin asetuksissa ja jatka vaiheista 1 & 2.

(libre3-experiences-and-troubleshooting)=
## Kokemuksia ja vianmääritys

### Libre3 -> Juggluco -yhteyden vianmääritys

- Varmista, että käytät Juggluco-sovelluksen ajantasaista versiota
- Tarkista asetuksesi tämän ohjeen mukaan
- Joskus Libre 3 -sovellus ja Juggluco on ehkä pakotettava pysähtymään (force stop) ja käynnistettävä uudelleen.
- Poista Bluetooth käytöstä ja ota se uudelleen käyttöön
- Odota hetki tai yritä sulkea Juggluco
- Jugglucon vanhemmat versiot (alle 2.9.6) eivät lähetä Libre3-sensorin myöhempiä tietoja yhdistettyihin laitteisiin (esim. Juggluco Wear OS -kellossa). Sinun on ehkä napsautettava ”Resend data” muokatussa (patched) Libre3-sovelluksessa (Jugglucon valikko).

### Lisäapua

Alkuperäiset ohjeet: [jkaltesin verkkosivusto](https://www.juggluco.nl/Juggluco/libre3/)

Lisä-GitHub-repositorio: [GitHub-linkki](https://github.com/maheini/FreeStyle-Libre-3-patch)
