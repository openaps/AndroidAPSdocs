# FSL 2:n ja OOP2:n määritys xDripin suoraa Bluetooth-yhteyttä varten

Siirretty [MinimalL00perilta](https://www.minimallooper.com/post/how-to-setup-freestyle-libre-2-and-oop2-to-use-a-native-Bluetooth-connection-in-xdrip) markdown-muotoon ja **tarkistettu/päivitetty**: 25.8.2025 psonnera

Tämän dokumentin lopussa on luettelo määritelmistä. Jos jokin termi tai lyhenne on sinulle vieras, voit *[siirtyä alas](#minimallooper-definitions)* lukemaan selityksen.

 

## Määritykset

### Laitteisto

- *FSL2 ja 2+* **HUOMAUTUS: US-, CAN-, NZ- ja AUS-malleja EI tueta**

**(VALINNAINEN) Lukulaite** (ei yhteensopiva FSL2+:n kanssa)

- Lukulaite 1 (päivitetyllä laiteohjelmistolla)

- Lukulaite 2

*HUOMAUTUS: Jos aiot käyttää lukulaitetta tässä ratkaisussa, sinun ON KÄYNNISTETTÄVÄ sensori ENSIN LUKULAITTEELLA. Jos et tee näin, et voi käyttää lukulaitetta lukemien hakemiseen aktivoidusta sensorista. Kun sensorin lämpenemisvaihe on ohi, voit ottaa lukemia LL-sovelluksella tai xDripillä.*

### Ohjelmistot

**OOP** - Out of Process Algorithm, ulkoinen Android-APK-sovellus, joka auttaa hakemaan sensorin raakadatan verensokeriarvojen saamiseksi. xDrip lähettää keräämänsä FSL2:n BT-raakadatan OOP:lle, ja verensokeriarvot palautetaan xDripiin.

- **OOP2**

  - **Toimii vain eurooppalaisten FSL2/2+-sensoreiden kanssa**

  - Suljettu lähdekoodi (ei saatavilla GitHubissa)

  - Tarkoituksena on purkaa sensorin salatut raaka-arvot ja palauttaa ne xDripiin. Sen jälkeen xDripiä voi käyttää joko raakadatalla, joka vaatii kalibroinnin, tai se voi antaa glukoosiarvoja, jotka vastaavat lukulaitteen 1 arvoja.

[***xDrip***](https://jamorham.github.io/)

- [*Nightly*](https://github.com/NightscoutFoundation/xDrip/releases): uusin lähdekoodi, rakennettu joka yö. Ei perusteellisesti testattu

- [*Stable*](https://xdrip-plus-updates.appspot.com/stable/xdrip-plus-latest.apk): uusin vakaa, testattu julkaisu.

- **HUOMAUTUS: uudet sensorit vaativat päivitetyn OOP2-sovelluksen; siksi on suositeltavaa käyttää vähintään uusinta xDripin vakaata julkaisua (Stable), joka sopii uusimpaan OOP2:een.**

 

## Toimenpiteet

- *Lataa ja asenna ensin alla olevat sovellukset*
- *Poista mahdollisesti ristiriitaiset sovellukset*
- *FSL2-sensorin käynnistäminen suoraan Bluetooth-tilaan (Bluetooth Native) LL:n ja xDripin avulla
  - [*Vaihe 1: Sovellusten asennus ja määritys*](#minimallooper-step1)
  - [*Vaihe 2: xDripin asetusten määritys*](#minimallooper-step2)
  - [*Vaihe 3: Aseta sensori fyysisesti paikalleen*](#minimallooper-step3)
  - [*Vaihe 4: Käynnistä LL-sovellus ja käynnistä sensori aivan ensimmäisellä NFC-skannauksella*](#minimallooper-step4)
  - [*Vaihe 5: Avaa xDrip ja skannaa FSL2-sensori NFC:llä*](#minimallooper-step5)
  - [*Vaihe 6: Käynnistä uusi sensori xDripissä*](#minimallooper-step6)
  - [*Vaihe 7: Odota 60 sekuntia ja skannaa sensori uudelleen NFC:llä*](#minimallooper-step7)
  - [*Vaihe 8: Tietojen keruu 3–15 minuutin ajan*](#minimallooper-step8)
  - [*Vaihe 9: Varmista, että sensori on yhdistetty ja lähettää tietoja*](#minimallooper-step9)

- *[Huomautukset](#minimallooper-notes)*
- *[Edut](#minimallooper-advantages)*
- *[Haitat](#minimallooper-disadvantages)*
- <u>*\[Vianmääritys\](#minimallooper-troubleshooting)*</u>

## Ennen kuin aloitat

On erittäin suositeltavaa tehdä nämä vaiheet **uudella sensorilla**. Vaikka yhteyden on raportoitu onnistuvan myös jo käynnissä olevaan sensoriin (***katso [alta](#minimallooper-started-sensor)***), on hyvin todennäköistä, että LL-sovellus tai lukulaite luo yhteyden aikana uuden yksityisen jaetun avaimen tiedonsiirtoa varten. Tämä tarkoittaa, että sidonnan (bonding) jälkeen xDrip ei tiedä uudesta avaimesta eikä pysty kommunikoimaan sensorin kanssa. Yritä yhdistää käynnissä olevaan sensoriin omalla vastuullasi, mieluiten sensorin käyttöiän loppupuolella.

### Lataa ja asenna ensin alla olevat sovellukset

(Libre2_OOP2)=

- **OOP2** - OOP2:n versiot löytyvät osoitteesta:

  (*Huomautus: sinun on oltava kirjautuneena Googleen, jotta pääset linkkiin.*)

*[oop2.apk](https://drive.google.com/file/d/1106h2s12b3Ev9gKCTU2G75q8h9ChHjcz/view?usp=sharing)* - OOP2_21_09_25 (05d1989) **2025.09.21** (uusin versio)

- **xDrip** - **<u>uusin versio</u>** (vähintään versio 2025.09.26) löytyy osoitteesta:

[*xDrip.apk*](https://github.com/NightscoutFoundation/xDrip/releases)

(minimallooper-started-sensor)=

### Entä jos sensorini on jo käynnistetty? Saanko silti lukemia xDripiin? KYLLÄ!

Moni on kysynyt, voiko tätä menetelmää käyttää jo aktiivisen sensorin kanssa, ja voin vastata painokkaasti **KYLLÄ**: voit käynnistää jo käynnissä olevan sensorin.

1.  Varmista **ENSIN**, että olet tehnyt xDripin määritysmuutokset ja asetukset sekä asentanut ja määrittänyt OOP2:n alla kuvatulla tavalla.

2.  **SEN JÄLKEEN** siirry kohtaan *Vaihe 5* ja **VARMISTA**, että olet pakottanut LL:n sulkeutumaan ennen kuin aloitat. Noudata sitten vaiheita loppuun asti.

*HUOMAUTUS: Et voi käyttää aktivoitua FSL2-sensoriasi FSLReader-lukulaitteen kanssa, JOS sitä ei käynnistetty ensin FSLReaderilla. Jos se KÄYNNISTETTIIN ensin FSLReaderilla, voit **skannata** sensorin ja hakea lukemia SEKÄ lukulaitteella että sovelluksilla, kuten LL ja xDrip.*

## FSL2-sensorin käynnistäminen suoraan Bluetooth-tilaan (Bluetooth Native) LL:n ja xDripin avulla

*HUOMAUTUS: Jos kuvakaappauksissa on asetuksia, joita ei ole erikseen merkitty LAATIKOLLA ja jotka ovat VALITSEMATTA (eli pois käytöstä), PIDÄ NE POIS KÄYTÖSTÄ. Kuvakaappaukset vastaavat toimivaa kokoonpanoa KAIKKIEN näytettyjen asetusten osalta. Jos haluat kokeilla muiden toimintojen kytkemistä päälle tai pois, kun sensori toimii, voit tehdä niin omalla vastuullasi.*

(minimallooper-step1)=

### Vaihe 1: Sovellusten asennus ja määritys

**Asenna ja määritä OOP2** ja tarkista, että se toimii, avaamalla sovellus.

![OOP2-sovellus](../images/minimal00per/OOP2app.png)

**Asetukset**

- *Use service* **päällä**

- *Use foreground service* **päällä**

- *Timer Duration* **5 minuuttia**

  - Vaihda arvoon **1 s**, jos tuloksia ei tule tarpeeksi nopeasti (alla oleva kuvakaappaus näyttää tämän asetuksen).

**Versio 2: 93e5cac-2020.12.08 (uusin versio)**

![OOP2-asetukset](../images/minimal00per/OOP2settings.png)

**Asenna xDrip**, vähimmäisversio: uusin julkaisu. Lisätietoja xDripin asennuksesta ja määrityksestä löydät [*täältä*](../CompatibleCgms/xDrip.md).

(minimallooper-step2)=

### Vaihe 2: xDripin asetusten määritys

**Hardware Data Source**: Libre Bluetooth

![xDripin NFC-asetukset](../images/minimal00per/xdripDS.png)

**NFC Scan features**: *asetusten, joita ei mainita, oletetaan olevan pois käytöstä.*

- *Use NFC feature*: **päällä**
- *Sensor Age or Expiry*: **päällä**
- *Scan when not in xDrip*: **päällä**
- *Use Any-tag optimized reading method*: **pois**, mutta kokeile **päällä**, jos skannaus ei onnistu

![xDripin NFC-asetukset](../images/minimal00per/xdripNFC.png)

- *Starting Bluetooth connection with FSL2 sensor*: **Always connect to libre2 sensors**

![xDripin L2-yhteysasetukset](../images/minimal00per/xdripNFCBT.png)

- *Smooth libre 3 data when using xxx method*: jätä oletusarvo. Suurenna arvoa kohinaisille sensoreille, pienennä, kun sensori on vakaa.

![xDripin tasoitusasetukset](../images/minimal00per/xdripNFCsmooth.png)

**Less Common Settings -\> Bluetooth Settings** (*nämä ovat tärkeitä ja voivat vaihdella puhelimen/kokoonpanon mukaan*)

- *Turn Bluetooth on*: **päällä**
- *Trust Auto-Connect*: **päällä**
- *Use Background Scans*: **päällä**
- *Always discover services*: **päällä**

Voit määrittää xDripin alla olevalla QR-koodilla. Sinun on skannattava se (tai ladattava kuva) kohdassa xDrip -> Auto Configure.

```{admonition} QR Code
:class: dropdown

![Bluetooth-asetukset](../images/minimal00per/qr_libre2direct-nocalib.png)
```

![xDripin BT-asetukset](../images/minimal00per/xdripBT1.png)

![xDripin NFC-asetukset](../images/minimal00per/xdripBT2.png)

Kun olet skannannut yllä olevan QR-koodin ja sinulla on Samsung-puhelin (tämä on hyödyllinen myös monille kiinalaisille merkeille), skannaa alla oleva toinen QR-koodi, joka muuttaa asetukset luotettavampaa yhteyttä varten:

- *Trust Auto-Connect*: **pois**
- *Use Background Scans*: **pois**

```{admonition} QR Code
:class: dropdown

![Bluetooth-asetukset](../images/minimal00per/qr_libre2direct_samsung.png)
```

![xDripin BT-asetukset](../images/minimal00per/xdripBT3.png)

**Advanced settings for FSL2** (*valinnainen mutta hyödyllinen*)

- *show Raw values in Graph*: **päällä**

- *show Sensor info in Status*: **päällä**

![xDripin BT-asetukset](../images/minimal00per/xdripAS.png)

**Extra Logging Settings** (*tarvitaan vianmääritykseen, jos kaikki ei toimi oikein*)

- *Extra tags for logging*: syötä tämä arvo

`BgReading:d,jamorham librereceiver:v,LibreOOPAlgorithm:v,jamorham nsemulator:v,DexCollectionService:v`

![xDripin vianmääritysasetukset (debug)](../images/minimal00per/xdripDBG.png)

(minimallooper-OOPsettings)=

**Less Common Settings -\> Other misc options**

> **OOP2-määrityksen asetukset**

- *Out of process Libre algorithm*: **POIS**

(*VARMISTA, ETTÄ TÄMÄ ON **POIS** KÄYTÖSTÄ OOP2:LLE, MUUTEN ET SAA LUKEMIA!*)

![xDripin OOP2-asetukset](../images/minimal00per/xdripOOP.png)

(minimallooper-step3)=

### Vaihe 3: Aseta sensori fyysisesti paikalleen

(minimallooper-step4)=

### Vaihe 4: Käynnistä LL-sovellus ja käynnistä sensori aivan ensimmäisellä NFC-skannauksella

Käynnistä LL-sovellus, skannaa juuri asetettu sensori ja sulje sitten LL-sovellus ja poista se käytöstä tai poista sen asennus. **Sinun on silti odotettava koko 60 minuutin lämpenemisvaihe ennen kuin jatkat ja käynnistät sensorin xDripissä**. Älä luota sitä aiempiin lukemiin, sillä sensori kalibroituu vielä sisäisesti ja arvot vaihtelevat rajusti.

#### Vaihe 4a (VALINNAINEN, FSLReaderin käyttö):

**Käynnistä FSL2-sensori (ei 2+) skannaamalla se FSLReader-lukulaitteella aivan ensimmäisellä NFC-skannauksella**

Jos haluat käyttää **FSLReaderia** sekä LL-sovellusta tai xDripiä FSL2-sensorin arvojen lukemiseen, **sinun on skannattava juuri asetettu FSL2-sensori ENSIN FSL-lukulaitteella.** Kun sensorin lämpenemisvaihe on ohi, voit skannata lukemia LL-sovelluksella tai xDripillä.

*HUOMAUTUS: LL-sovellusta tarvitaan vain AIVAN ENSIMMÄISEEN NFC-skannaukseen sensorin asettamisen jälkeen. Se lähettää lämpenemisvaiheen käynnistyssignaalin, minkä jälkeen sovellus ON poistettava käytöstä (sovelluksen asetukset-\>pakota lopetus) tai sen asennus on poistettava. Voit käyttää muokattua (patched) 2.3-sovellusta tai virallisia versioita, sillä ei ole merkitystä. Tärkeintä on estää LL-sovellusta olemasta käynnissä, kun xDrip yrittää aloittaa BT-sidonnan (bonding) sensorin kanssa, sillä LL-sovellus häiritsee Bluetooth-yhteyden uudelleenmuodostusta katkaisemalla tiedonsiirron.*

*On raportoitu, että pelkkä **sijaintiluvan** poistaminen LL-sovellukselta Androidin järjestelmäasetuksista riittää estämään sitä häiritsemästä yhteyttä. Muutama käyttäjä on raportoinut tämän onnistuneen. **Suosittelen edelleen sovelluksen poistamista käytöstä tai sen asennuksen poistamista**, mutta voit kokeilla tätä, jos haluat.*

(minimallooper-step5)=

### Vaihe 5: Avaa xDrip ja skannaa FSL2-sensori NFC:llä

(*Muistutus! Varmista, että LL on poistettu käytöstä (sijainti pois päältä) tai sen asennus on poistettu JA että olet odottanut koko 60 minuuttia sensorin lämpenemisvaihetta ja sisäistä kalibrointia.*)

**Skannaa FSL2-sensori NFC:llä** xDripillä. Tämä lähettää sensorille signaalin, joka ottaa käyttöön Bluetooth-yhdistämisen sidontaprosessin (bonding) aloittamiseksi. xDripin Overview-näytön alareunaan tulee hetkeksi pieni ilmoitus **Scanning** ja sen jälkeen ilmoitus **Scanned OK!**, kun FSL 2 -sensorin NFC-skannaus onnistuu.

![xDrip-skannaus](../images/minimal00per/xdripscan1.png)

(minimallooper-step6)=

### Vaihe 6: Käynnistä uusi sensori xDripissä

Paina **xDripin Overview-näytössä** vasemman yläkulman **hamburger-valikkoa**. Valitse sitten **Start Sensor**.

Paina **Start New Sensor** -näytössä **Start Sensor**. Näkyviin tulee kysymys **Did you insert it today?** Vastaa painamalla **NOT TODAY**.

![xDrip-skannaus](../images/minimal00per/xdripstart.png)

![xDrip-skannaus](../images/minimal00per/xdripstart2.png)

*HUOMAUTUS: Jos napsautit vahingossa ”YES, TODAY”, sinun on valittava xDripin päävalikosta ”stop sensor” ja sen jälkeen ”start sensor” tekemällä vaihe 5 uudelleen.*

(minimallooper-step7)=

### Vaihe 7: Odota 60 sekuntia ja skannaa sensori uudelleen NFC:llä

Toinen NFC-skannaus tarvitaan, jotta sensori **LISÄTÄÄN** Bluetooth-laitteeksi, jolta xDrip hakee lukemat. Kun tämä on valmis, näet ilmoituksen **NEW SENSOR STARTED**.

![xDrip-skannaus](../images/minimal00per/xdripscan2.png)

60 sekunnin odotusaika on pakollinen, koska sensoria ei voi skannata tämän prosessin aikana useammin kuin kerran minuutissa. Jos sensori skannataan liian aikaisin, xDripin Overview-näytössä näkyy varoitus **Not so quickly, wait 60 seconds**.

![xDrip-skannaus](../images/minimal00per/xdripscan3.png)

Avaa xDripin tapahtumalokit (event logs) ja tarkista, että sensori yhdistettiin oikein pariksi xDripin kanssa.

![xDrip-skannaus](../images/minimal00per/xdripstream.png)

(minimallooper-step8)=

### Vaihe 8: Tietojen keruu 3–15 minuutin ajan

3–15 minuutin kuluessa tietoja on kerätty tarpeeksi ensimmäisten arvojen näyttämiseen. *Jos et vieläkään saa lukemia tässä vaiheessa, puhelimen uudelleenkäynnistys auttaa joskus.*

Jos käytät Samsung-puhelinta (tai monia kiinalaisten merkkien puhelimia) ja tietojen vastaanotossa on ongelmia, skannaa alla oleva QR-koodi kohdassa xDrip -> Auto Configure.

```{admonition} QR Code
:class: dropdown

![Bluetooth-asetukset](../images/minimal00per/qr_libre2direct_samsung.png)
```

Se muuttaa xDripin Bluetooth-asetukset seuraaviksi:

- *Trust Auto-Connect*: **pois**
- *Use Background Scans*: **pois**

(minimallooper-step9)=

### Vaihe 9: Varmista, että sensori on yhdistetty ja lähettää tietoja

Paina xDripin Overview-näytön vasemman yläkulman hamburger-valikkoa ja valitse **System Status**. System Status -näytön aktiivisessa **Bluetooth Device:** -kentässä näkyy FSL2:n Bluetooth-nimi muodossa **ABB___XXXXXXXXXXX**, jossa X:t ovat sensorin sarjanumero. **Connection Status** -kentässä näkyy **Connected**, ja **Sensor Start:** -kentässä näkyy sensorin käynnistysaika.

![xDrip-skannaus](../images/minimal00per/xdripSSlog.png)

**BT Device** -näytössä (pyyhkäise vasemmalle) voit tarkistaa sensorin yhteyden lisätiedot ja käyttää näyttöä myös yhteysongelmien selvittämiseen. Alla on luettelo kentistä ja niiden tarkoituksista yhteysongelmien selvittämisen tueksi.

*HUOMAUTUS: **<u>ÄLÄ KOSKE</u> ÄLÄKÄ MUUTA Bluetooth Pairing -asetusta tilasta <u>Disabled</u>** tässä ikkunassa. Se yrittää suoraa pariksi yhdistämistä, joka epäonnistuu (Not bonded), ja joudut aloittamaan koko prosessin uudelleen vaiheesta 5.*

![xDrip-skannaus](../images/minimal00per/xdripSSbond.png)

- **Phone Service State:** Milloin puhelin viimeksi muodosti BT-yhteyden sensoriin (sen pitäisi olla alle 5 minuuttia sitten)
- **Bluetooth Device:** Näyttää yhteyden nykyisen tilan (joko **Connected** tai **Disconnected**)
- **Device Mac Address**: Tämä on sensorin laitteistotunnus
- **Bluetooth Pairing**: Tämän pitäisi olla **<u>Disabled, tap to enable</u>**. Varo napauttamasta tätä. Jos napautat sitä vahingossa, napauta uudelleen, kunnes se palaa tilaan disabled.
- **Slowest wake up**: Voit jättää tämän huomiotta. xDrip ei odota lukemia koko ajan: se alkaa odottaa niitä tietyn ajan kuluttua (perinteisesti 5 minuuttia). Jos tietoja ei tule siihen aikaan, näet tekstin ”Woke up early”, mikä tarkoittaa, että xDrip odotti tietojen olevan valmiina, mutta niitä ei ole. Slowest wake up on suurin viive, joka on esiintynyt ennen kuin tiedot on normaalisti saatu.
- **Next Wake up**: Pitäisi olla 5 minuuttia

![xDrip-skannaus](../images/minimal00per/xdripSStat.png)

(minimallooper-notes)=

### Huomautukset

- **LL:n NFC-skannausten käyttö SEN JÄLKEEN, kun sidonta/pariksi yhdistäminen xDripissä on valmis**: Voit tehdä NFC-skannauksia, mutta sidonta/pariksi yhdistäminen xDripin kanssa on tehtävä ensin valmiiksi. Katso aina xDripistä, onko seuraava 5 minuutin lukema lähellä (eli 4 minuuttia sitten); jos se on lähellä 5 minuuttia, odota uuden BT-lukeman saapumista ja tee NFC-skannaus vasta sitten. Jos osut väärään hetkeen, se häiritsee xDripin BT-prosessia eikä BT-lukemia tule, ja uudelleensidonta ja tiedonsiirron jatkuminen voi kestää jonkin aikaa; joskus LL voi myös ”varastaa” sensorin BT-yhteyden. Näiden BT-lukemien välillä minulla ei kuitenkaan ole ollut ongelmia tehdä NFC-skannausta ja poistaa sovellus heti sen jälkeen käytöstä. En ole varma, täytyykö LL poistaa käytöstä joka kerta, mutta poistan sen varmuuden vuoksi.

- **Mitä tapahtuu?** Kun Bluetooth-yhteys muodostetaan, luodaan yksityinen jaettu avain, jota tarvitaan tiedonsiirtoon sensorin ja sitä kutsuvan sovelluksen/laitteen välillä. On hyvin todennäköistä, että LL-sovellus tai lukulaite luo yhteyden aikana uuden yksityisen jaetun avaimen tiedonsiirtoa varten. Tämä tarkoittaa, että sidonnan (bonding) jälkeen xDrip ei tiedä uudesta avaimesta eikä pysty kommunikoimaan sensorin kanssa.

  - Useat käyttäjät ovat raportoineet, että LL-sovelluksen voi käynnistää uudelleen, kun sensori on onnistuneesti käynnistetty ja xDrip vastaanottaa lukemia. Sinun tarvitsee vain poistaa LL-sovelluksen Android-luvista **Allow Location** -asetus käytöstä. Kun tämä on tehty, sinun pitäisi pystyä käyttämään LL-sovellusta ja xDripiä samanaikaisesti. Suosittelen, ettet valitse oletussovellusta NFC-skannaukselle, vaan valitset joka skannauksella, millä sovelluksella haluat lukea sensorin. ÄLÄ MYÖSKÄÄN UNOHDA pakottaa LL-sovellusta sulkeutumaan seuraavalla sensorin vaihdolla uuden sensorin ensimmäisen, lämpenemisvaiheen käynnistävän NFC-skannauksen jälkeen. Kun sensori on määritetty ja xDrip vastaanottaa lukemia, voit käynnistää LL-sovelluksen uudelleen.

&nbsp;

- **Puhelimen uudelleenkäynnistys**: MUISTA uudelleenkäynnistyksen jälkeen, ja sovelluksen käytöstä poistamisen tai pakotetun lopetuksen jälkeen, tarkistaa, että LL-sovellus EI ole käynnissä. Suosittelen kokeilemaan uudelleenkäynnistystä nähdäksesi, käynnistyykö LL taas automaattisesti. Voit katsoa LL-sovelluksen asetuksia puhelimesi Androidin sovellusasetuksista. Jos se on edelleen käytössä, poista LL-sovellus taas käytöstä; LL-sovelluksen asennuksen poistaminen voi olla ainoa tapa välttää tämä. Näin estetään LL:ää vahingossa ”varastamasta” BT-sidosta (bond). Lisäksi uudelleenkäynnistyksen jälkeen kestää samat 3–15 minuuttia saada BT-lukemia sensorista, joten ole kärsivällinen ja varaudu tähän, jos käynnistät puhelimen uudelleen lähellä aikoja, jolloin tarvitset verensokerilukeman bolusta, ateriaa tms. varten.

&nbsp;

- **Akun optimoinnin asetukset**: Varmista, että JÄTÄT nämä sovellukset puhelimesi akun optimoinnin ULKOPUOLELLE

  - xDrip

  - OOP 2

  - LL

  - AAPS

&nbsp;

- **Lentotilan käyttö:** Joissakin tilanteissa lentotila on syytä kytkeä päälle (kun lennät ;-), tai kun nukut yöllä etkä halua Wi-Fi- tai mobiiliyhteyden signaalien olevan käytössä puhelimessa lähellä päätäsi), ja tämä voi aiheuttaa ongelmia Bluetooth-tiedonsiirrossa lentotilaa otettaessa käyttöön. Kun puhelimessa kytketään lentotila päälle ja sen jälkeen otetaan Bluetooth käyttöön, verensokerilukemat katoavat. Ainoa kiertotie on käynnistää collector uudelleen kohdassa xdrip+ -\> System Status -\> Classic Status Page. Collectorin uudelleenkäynnistyksen jälkeen verensokerilukemat tulivat taas näkyviin.

 

(minimallooper-advantages)=

### Edut

- **Muokattua LL-sovellusta ei enää tarvita** Et enää tarvitse LL-sovelluksen muokattua (patched) versiota arvojen hakemiseen FSL2-sensorista. Vaikka voit käyttää muokattua LL-sovellusta, LL-sovelluksen viralliset versiot voivat tehdä ensimmäisen NFC-käynnistysskannauksen samalla tavalla kuin muokattu sovellus. Sensorin käynnistävän NFC-skannauksen osalta niissä ei ole eroa.

&nbsp;

- **Kolmannen osapuolen NFC-lukulaitetta ei enää tarvita** Kolmannen osapuolen NFC-lukulaitteita (kuten Miaomiao tai Blucon) ei enää tarvita lukemien keräämiseen *(mutta niitä voi edelleen käyttää)*, koska sensori voi nyt lähettää lukemat itse Bluetoothin kautta. Vähemmän laitteita tarkoittaa vähemmän vikaantuvia osia, vähemmän ladattavia laitteita ja minimalistisempaa kokoonpanoa.

&nbsp;

- **Voit edelleen skannata lukemia NFC:llä FSL2-lukulaitteella (versio 1 päivitetyllä laiteohjelmistolla tai versio 2), KUN FSL2-sensori on käynnistetty ENSIN FSL-lukulaitteella.** Erillistä FSL2-lukulaitetta voi edelleen käyttää lukemien skannaamiseen aktiivisesta sensorista, kun se on sidottu Bluetoothin kautta xDripiin.

  - Sinun **ON** käynnistettävä sensori aivan ensimmäisellä, lämpenemisvaiheen aloittavalla NFC-skannauksella **ENSIN FSL-lukulaitteella**. Tämän jälkeen myös muut sovellukset voivat ottaa NFC-lukemia nyt aktivoidusta sensorista.
- Käsittääkseni FSL2-sensori (niin kauan kuin se ei ole muodostanut tai yritä muodostaa yhteyttä) ilmoittaa aina läsnäolostaan (ja saatavuudestaan) BLE:n kautta tasan 2 minuutin välein (näkyy kaikissa Bluetooth-laitteissa, jotka voivat etsiä Bluetooth-laitteita). Laite, joka vastaa tähän ilmoitukseen ensimmäisenä, voittaa kilpailun ja on *ainoa* laite, joka saa yhdistää sensoriin ja lukea sitä, koska NFC-skannauksen yhteysprosessissa luodaan yksityinen jaettu avain, jolla FSL 2:n tiedonsiirto puretaan. Sensori ei sen jälkeen ole muiden laitteiden käytettävissä, joilla ei ole tätä yksityistä jaettua avainta ja jotka ehkä myös yrittävät yhdistää. Vaikuttaa siltä, että FSL 2 -lukulaite voittaa aina tämän kilpailun ”vastustajasta” riippumatta.

&nbsp;

- **Mahdollisimman vähän laitteita** Tavoitteeni on aina ollut pitää kehooni kiinnitettyjen lääkinnällisten laitteiden määrä mahdollisimman pienenä. FSL2 yhdessä Omnipod-järjestelmän kanssa saavutti tämän tavoitteen. Tämä on vielä tärkeämpää matkoilla (sekä lyhyillä että pitkillä), koska tavaroita ja niiden vaihtoja on vähemmän, joten matkatavaroissa on enemmän tilaa muille tavaroille. Toivottavasti tulevaisuudessa on patch-pumppu, jossa on vain vaihdettava säiliö ja jonka siru ja moottori voidaan pakata säilytettäväksi ja uudelleenkäytettäväksi osaksi. Tämä vähentäisi jätettä ja kanyylin vaihtojen pakkausmateriaalia, mikä taas jättää matkalaukkuun enemmän tilaa muille tavaroille.

&nbsp;

- **Ei enää tunnin katkoja sensoria vaihdettaessa** Koska voit käynnistää uuden sensorin LL-sovelluksella ensimmäisellä NFC-skannauksella, nykyinen sensori voi samaan aikaan jatkaa toimintaansa ja lähettää lukemia Bluetoothin kautta. 20 minuutin kuluttua voit saada lukemia uudesta sensorista, mutta on parasta odottaa 1 tunti, jotta sensori ehtii kalibroitua sisäisesti kunnolla. Tämä tarkoittaa, että voit pysäyttää nykyisen sensorin ja käynnistää uuden (kun se on asetettu ja lämmitetty LL:n NFC-skannauksella tuntia aiemmin), ja 3–15 minuutin kuluessa saat ensimmäiset kalibroinnit ja lukemat.

&nbsp;

(minimallooper-disadvantages)=

### Haitat

- **Puhelimen uudelleenkäynnistys:** Koska Bluetooth-prosessi on aloitettava alusta, kun puhelin käynnistyy uudelleen, sinun on ensin varmistettava, että poistat LL-sovelluksen käsin käytöstä (jos et poistanut sen asennusta), ja odotettava kärsivällisesti ensimmäisiä lukemia (3–15 min). Tämä tarkoittaa, että puhelimen uudelleenkäynnistykset on ajoitettava niin, etteivät ne osu kriittisiin hetkiin, kuten korjausboluksiin tai ateria- ja välipala-aikoihin.

&nbsp;

- **LL:ää ja xDripiä ei voi käyttää rinnakkain Bluetooth-lukemiin**. LL yrittää aina ”varastaa” Bluetooth-yhteyden sensoriin ja sidoksen (bond). Jos niin käy, olet jumissa LL:n kanssa sensorin loppuiän ajan. Siksi sovellusten samanaikainen käyttö ei toimi aina. Kuten mainitsen alempana, voit ottaa LL-sovelluksen käyttöön ja tehdä NFC-skannauksen saadaksesi LL-lukeman (jos haluat vertailla tai hakea historiatietoja itsellesi tai endokrinologin raportteja varten), mutta poista se käytöstä heti, kun olet saanut lukeman, äläkä yritä tätä minuutin sisällä siitä, kun xDrip on hakemassa Bluetooth-lukemaansa. En ole varma, miten FSL2-lukulaitteen käyttö toimii tämän aikana, mutta testaan sen myöhemmin.
- Useat käyttäjät ovat raportoineet, että LL-sovelluksen voi käynnistää uudelleen, kun sensori on onnistuneesti käynnistetty ja xDrip vastaanottaa lukemia. Sinun tarvitsee vain poistaa LL-sovelluksen Android-luvista **Allow Location** -asetus käytöstä. Kun tämä on tehty, sinun pitäisi pystyä käyttämään LL-sovellusta ja xDripiä samanaikaisesti. Suosittelen, ettet valitse oletussovellusta NFC-skannaukselle, vaan valitset joka skannauksella, millä sovelluksella haluat lukea sensorin. ÄLÄ MYÖSKÄÄN UNOHDA pakottaa LL-sovellusta sulkeutumaan seuraavalla sensorin vaihdolla uuden sensorin ensimmäisen, lämpenemisvaiheen käynnistävän NFC-skannauksen jälkeen. Kun sensori on määritetty ja xDrip vastaanottaa lukemia, voit käynnistää LL-sovelluksen uudelleen.

&nbsp;

- **Kolmannen osapuolen NFC-lukulaitteita voi edelleen käyttää**. Kyllä, listasin tämän haitaksi, mutta halusin myös huomauttaa, että jos sensorin kanssa menee jotain pieleen ja LL ottaa sen hallintaansa, voit aina turvautua asettamaan NFC-lukulaitteen sensorin päälle saadaksesi lukemia xDripiin. Voit myös käyttää tällaista laitetta suoran Bluetooth-yhteyden sijaan, jos kolmannen osapuolen NFC-lukulaitteella (Miaomiao, Blucon) toimiva kokoonpano tuntuu sinusta mukavammalta. Joskus jotkin puhelimet eivät toimi hyvin sensorin suoran Bluetooth-sidoksen ja tiedonhaun kanssa. Voit käyttää näitä laitteita varalla tai tavallisessa käytössä, joka tapauksessa tämä vaihtoehto on edelleen olemassa.
- Jos aiot käyttää **FSL-lukulaitetta** NFC-lukulaitteena lukemien ottamiseen, sinun ON käynnistettävä FSL2-sensorin lämpenemisvaihe **AIVAN ENSIMMÄISELLÄ NFC-skannauksella** **ENSIN LUKULAITTEELLA**.

&nbsp;

- **LV-tietoja ei lähetetä automaattisesti** Koska LL-sovelluksella ei ole jatkuvaa Bluetooth-yhteyttä (koska LL:n ei pitäisi olla käynnissä samanaikaisesti xDripin kanssa, kun sensori lähettää aktiivisesti Bluetooth-lukemia), se ei saa lukemia automaattisesti sensorista. Tämä tarkoittaa, että verensokeritietoja ei lähetetä automaattisesti LV:hen eikä siten muihin puhelimiin, joissa on LL. Pidän tätä haittana, koska tiedän monien vanhempien luottavan tähän toimintoon, samoin kuin niiden, joiden on pakko käyttää LV-raportteja terveydenhuollon ammattilaisensa kanssa. Voit edelleen avata LL-sovelluksen ja skannata sensorin 8 tunnin välein, jotta sensorin jälkikäteen täydennetyt tiedot siirtyvät LL:ään (3 kertaa päivässä, vähintään 8 tunnin välein, mutta kaikkien 24 tunnin tietojen saamiseksi tarvitaan luultavasti useampia skannauksia), mutta tämäkin on käsin tehtävä toimenpide.

&nbsp;

(minimallooper-definitions)=

### Määritelmät

- **BT** - Bluetooth

- **BLE** - Bluetooth Low Energy

- **FSL** - FreeStyle Libre
  - **Libre 1 (FSL1)** - vain NFC. Sensorin ensimmäinen versio

  - **Libre 2 (FSL2)** - Bluetooth ja NFC. Sensorin toinen versio.

  - **Libre 3 (FSL3)** - Bluetooth ja NFC. Sensorin kolmas, pienempi versio. OOP2 ei tue (katso Juggluco).

- **LL** - LibreLink, **sovellus**, jolla sensori käynnistetään ensimmäisellä NFC-skannauksella

- **LV** - LibreView, pilvipalvelu tietojen jakamiseen diabeteshoitotiimisi kanssa (harkitse Tidepoolin tai Nightscoutin käyttöä)

- **MM** - MiaoMiao, kolmannen osapuolen NFC-lukulaitteen nimi ja valmistaja; laite lähettää lukemat Bluetoothin kautta xDripiin.

- **NFC** - Near Field Communication (lähitunnistus), fyysinen toimenpide, jossa tuot puhelimesi NFC-lukijan lähelle sensoria lukeman aloittamiseksi. Tätä kutsutaan usein ”sensorin skannaamiseksi”, ”sensoriskannaukseksi” tai ”NFC-skannaukseksi”. Tämä toimenpide ei käytä Bluetoothia lainkaan.

- **OOP1** - Out of Process Algorithm version 1, kolmannen osapuolen sovellus, joka vastaanottaa raaka-arvot (sensorista xDripiin Bluetoothin tai NFC-skannauksen kautta toimitetut), käsittelee ne algoritmilla (hyvin samanlainen kuin sensorin sirun laitteistoalgoritmi) ja palauttaa kalibroidun (OOP1-algoritmin, ei xDripin oman kalibroinnin kalibroiman) verensokeriarvon xDripiin näytettäväksi tai tarvittaessa jatkokäsiteltäväksi xDripin kalibroinnilla (sormenpäämittauksella).

- **OOP2** - Out of Process Algorithm version 2, kolmannen osapuolen sovellus, joka vastaanottaa FSL 2 -sensorin (Bluetoothin tai NFC-skannauksen kautta) toimittamat salatut tiedot ja purkaa salauksen. Kun tiedot on purettu, ne lähetetään xDripiin.

 

(minimallooper-troubleshooting)=

### Vianmääritys

#### Sensorin NFC-skannaus epäonnistuu

- Varmista, että puhelimesi NFC-lukija on otettu käyttöön Androidin asetuksissa.
- NFC-lukijan on oltava yhteensopiva **ISO 15693** -tunnisteiden kanssa. Joitakin Cubot-puhelimia on hyvin hankala käyttää.
- Katso puhelimesi ohjeista, missä NFC-antenni sijaitsee. Tuo puhelin sensorin lähelle ja pidä sitä paikallaan 10 sekuntia: xDripin NFC-luku kestää kauemmin kuin valmistajan sovelluksen tai lukulaitteen.
- Kokeile sulkea xDrip ennen sensorin skannaamista.
- Varmista, ettei mikään muu sovellus yritä lukea sensoria (skannatessa voi näkyä valikko eri sovellusvaihtoehdoista: valitse xDrip mutta älä liikuta puhelinta).
- Kokeile kaikkia xDripin NFC-asetusten *Use faster multi-block reading method* ja *Use Any-tag optimized reading method* yhdistelmiä; NFC-skannaukset ovat yleensä luotettavampia, kun molemmat ovat **pois** päältä.

#### Jumissa ensimmäisten lukemien keräämisessä

*Huomautus: FSL 2:ta ei tunnisteta luotetuksi tietolähteeksi, kun se kalibroidaan käsin.*

Aseta [OOP2-kalibroinnin](#minimallooper-OOPsettings) tavaksi ”No calibration”, kunnes kaikki toimii.

Sen jälkeen voit päättää, kalibroitko vai et.

![xDrip-skannaus](../images/minimal00per/xdripinitial.png)

#### Sensori tunnistetaan FSL1:ksi

![xDrip-skannaus](../images/minimal00per/xdripL1.png)

Varmista, että käytät xDripin ja OOP2:n uusimpia versioita.

#### Yhteys sensoriin epäonnistuu

- Varmista, että OOP1 on poistettu käytöstä (katso [täältä](#minimallooper-OOPsettings))

![xDrip-skannaus](../images/minimal00per/xdripstreamfail.png)

- Varmista, etteivät puhelimen virransäästösovellukset ja -asetukset aseta OOP2:ta lepotilaan
- Varmista, että Google Play Protect on poistettu käytöstä, koska se sulkee OOP2:n
- Muutitko Bluetooth Pairing -asetusta System Status -näytössä? Kosketa sitä uudelleen, jotta se palaa tilaan **<u>Disabled</u>**

![xDrip-skannaus](../images/minimal00per/xdripSSbond.png)

#### Puuttuvat lukemat

Varmista, että OOP2 näyttää arvoja, jotka eivät ole 0 tai -1; muuten se voi olla merkki sensorin vikaantumisesta (esimerkki alla mmol/L-yksikössä).

![xDrip-skannaus](../images/minimal00per/OOP2values.png)

Jos sensorin ikä ei ole kasvanut, se voi myös olla merkki sensorin ongelmista. Tämä tarkoittaa, että xDrip vastaanotti arvon mutta hylkäsi sen, koska se ei ollut hyväksyttävä (sensorivirhe).

![xDrip-skannaus](../images/minimal00per/xdripnotadvanced.png)

#### Sensorin pariksi yhdistäminen alusta alkaen uudelleen

1. xDrip menu -> Stop sensor (se ei pysäytä FSL2:ta, vaan vain muuttaa xDripin tilaksi ”ei käynnistetty”)
2. xDrip menu -> System status -> Forget device
3. Skannaa sensori xDripin NFC:llä. Odota vähintään minuutti
4. xDrip menu -> Start sensor. Odota vähintään minuutti
5. Skannaa sensori xDripin NFC:llä muutaman kerran ja odota aina vähintään minuutti kahden skannauksen välillä.
