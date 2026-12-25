# CareLevo

CareLevo on CareMedin valmistama letkuton patch-pumppu. Kuhunkin patchiin mahtuu enintään 300 U insuliinia, ja sitä käytetään enintään 7 päivää (168 tuntia). Se viestii **AAPS**:n kanssa puhelimen Bluetoothin kautta, ilman erillistä laitetta.

```{admonition} New driver
:class: warning
CareLevo-ajuri on uusi **AAPS**:ssä. Lue koko tämä sivu ennen kuin otat ensimmäisen patchisi käyttöön, ja pidä pumpun oma käyttöohje käden ulottuvilla.
```

Pienin annos, jonka patch voi annostella, on 0,05 U. Aseta **profiilin** basaalitasot vähintään 0,05 U/h:iin 0,05 U/h:n askelin, muuten **profiilin** olettama insuliini ja patchin annostelema insuliini eroavat hieman toisistaan. **AAPS** käyttää niitä basaalitasoja, jotka patch hyväksyi.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pumpun ominaisuudet AAPS:n kanssa

* Viestii **AAPS**:n kanssa puhelimen oman Bluetoothin kautta, ilman erillistä viestintälaitetta.
* Bolus 0,05 U:n askelin.
* Basaalitasot 0,05 U/h – 15 U/h 0,05 U/h:n askelin, 30 minuutin basaalisegmentein.
* Tilapäiset basaalit asetetaan absoluuttisena tasona, enintään 12 tunniksi.
* Jatkettu bolus enintään 8 tuntia.
* Kesäajan ja aikavyöhykkeen muutokset on hoidettava käsin. Patch ilmoittaa, kun aikavyöhyke muuttuu.

## Pumpun asetukset

1. Avaa **AAPS**:n päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Kokoonpano**.
1. Valitse Pumppu-osiossa **Carelevo**.
1. Palaa päänäkymään Takaisin-näppäimellä.

![Carelevo-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/carelevo_enabled.png)

## Asetukset

Avaa pumppunäkymä valitsemalla **Hallinta → Pumppu** (tai **Kokoonpano → Pumppu → Avaa lisäosa**).

Avaa CareLevon asetukset painamalla oikean yläkulman **Asetukset**-kuvaketta (ratas). Käytettävissä on kolme asetusta:

![Carelevo-ajurin asetukset](../images/v4/Pumps/carelevo_settings.png)

### Insuliini vähissä -ilmoituksen asetus

Patch ilmoittaa, kun säiliössä jäljellä oleva insuliini saavuttaa valitun määrän. Sen voi asettaa välille 20–50 U 5 U:n askelin. Oletus on 30 U. Tästä asetuksesta riippumatta patch antaa kriittisen hälytyksen ja lopettaa insuliinin annostelun, kun jäljellä on alle 10 U.

### Patchin käyttöajan ilmoituksen asetus

Patch ilmoittaa, kun sitä on käytetty valittu määrä tunteja, jotta voit suunnitella vaihdon. Sen voi asettaa välille 24–167 tuntia. Oletus on 116 tuntia.

### Patchin infohälytys

Kun tämä on päällä, patch-pumppu piippaa, kun bolus, jatkettu bolus tai tilapäinen basaali alkaa ja kun se päättyy. Oletuksena se on pois päältä.

## Pumppunäkymä

![Carelevon pumppunäkymä ilman aktiivista patchia](../images/v4/Pumps/carelevo_pump_screen.png)

Pumppunäkymässä näkyvät **Bluetoothin tila** (Ei aktiivista patchia, Ei yhteyttä tai Yhdistetty), patchin **Sarjanumero**, sen **Käyttöönottoaika** ja **Vanhenee**, nykyinen **Basaalitaso** ja **Tilapäinen basaali**, **Insuliinia jäljellä** (jäljellä / täytetty), **Patchin aikaa jäljellä** ja **Annosteltu insuliini yhteensä**.

Painikkeet riippuvat patchin tilasta:

* **Ota patch käyttöön**: aloittaa uuden patchin aktivoinnin, katso alla.
* **Insuliiniopas**: näyttää patchin insuliinilla täyttämisen kaksitoista vaihetta.
* **Keskeytä annostelu** / **Jatka annostelua**: keskeyttää insuliinin annostelun ja jatkaa sitä, katso alla.
* **Hävitä patch**: pysäyttää nykyisen patchin, jotta uuden voi aktivoida.

## Patchin käyttöönotto

Varmista ennen aloittamista, että **AAPS**:ssä on aktiivinen **Profiili** ja että Bluetooth on päällä. Patch on aktivoitava rajoitetun ajan kuluessa sen käynnistämisestä; jos aika loppuu, patch antaa **Patchin kiinnityksen aikaraja ylittyi** -hälytyksen, eikä sitä voi käyttää.

Paina pumppunäkymässä **Ota patch käyttöön** ja seuraa vaiheita. Voit peruuttaa milloin tahansa ennen neulan asettamista; syöttämäsi tiedot hylätään.

### Valitse insuliini

Vahvista käyttämäsi insuliini. Patch vaatii nopeavaikutteista U-100-insuliinia.

### Täytä patch insuliinilla

Täytä patchiin 50–300 U sen mukaan, kuinka kauan aiot käyttää sitä. Paina **Insuliiniopas**, jos tarvitset täyttöohjeet. Napauta sitten **Seuraava** ja aseta täyttämäsi insuliinin määrä; **AAPS** näyttää sen avulla jäljellä olevan insuliinin. **Insuliiniopas** käyttää ruiskun valmisteluun noin 1 mL ilmaa ja 1 mL insuliinia, kuten virallinen sovellus.

### Yhdistä patch

1. Ota patch läpipainopakkauksesta ja irrota neulan suojus.
1. Paina patchin virtapainiketta yli sekunnin ajan. Napauta merkkiäänen jälkeen **Etsi patch**.
1. Kun löydetty patch on oikea, napauta **Vahvista**. Jos se ei ole oikea, napauta **Etsi uudelleen**.

### Turvatarkistus

Kun patch on yhdistetty, paina **Turvatarkistus**. Patch testaa itsensä ja tekee esitäytön. Tarkista, että neulan kärkeen on muodostunut insuliinipisara. Jos pisaraa ei näy, paina **Yritä uudelleen**. Kun tarkistus on valmis, paina **Seuraava**.

### Pistokohta ja patchin kiinnitys

1. Valitse pistokohta, jossa aiot käyttää patchia.
1. Puhdista pistokohta huolellisesti alkoholipyyhkeellä.
1. Irrota suojakalvo ja kiinnitä patch ihollesi niin, että merkitty piste osoittaa ylöspäin.
1. Paina **Seuraava**, kun patch on kiinnitetty.

### Aseta neula

1. Käännä suojakorkkia nuolen suuntaan ja irrota se.
1. Paina applicator-osan painike pohjaan asti ja pidä sitä painettuna 10 sekuntia. Kun neula on asettunut, kuuluu merkkiääni.
1. Irrota applicator-osa ja paina **Vahvista asetus**.

Jos asettaminen epäonnistuu, **AAPS** kertoo, montako yritystä on jäljellä. Kun yrityksiä ei ole enää jäljellä, patch antaa **Neulan asetusvirhe** -hälytyksen, ja se on vaihdettava.

Insuliinin annostelu alkaa heti, kun asettaminen on vahvistettu.

## Bolusilmoitukset

Jos patch hylkää boluksen, **AAPS** kertoo syyn. Esimerkiksi *Bolusta ei voi antaa. Käytettävissä oleva bolus: 2,8 U* tarkoittaa, että patch voi annostella nyt vain tämän määrän.

Jos keskeytät boluksen eikä patch vahvista keskeytystä, **AAPS** odottaa boluksen päättymistä ja kirjaa patchin ilmoittaman määrän. Jos bolusta ei kirjattu (esimerkiksi koska se keskeytettiin kesken annostelun), **AAPS** lisää sen patchin kokonaismäärästä ja pyytää sinua tarkistamaan IOB:n ennen kuin yrität uudelleen.

## Insuliinin annostelun keskeyttäminen ja jatkaminen

Paina pumppunäkymässä **Keskeytä annostelu** ja valitse, kuinka pitkäksi ajaksi annostelu keskeytetään: 30 minuutista 4 tuntiin 30 minuutin askelin. Annostelu ei jatku itsestään: kun keskeytys päättyy, patch antaa **Aloita insuliini** -varoituksen. Paina pumppunäkymässä **Jatka annostelua** tai varoituksessa **Aloita insuliini** ja vahvista.

## Patchin hävittäminen

Paina pumppunäkymässä **Hävitä patch** ja vahvista. Insuliinin annostelu loppuu, eikä patchia voi enää käyttää. Irrota patch kehostasi ja ota uusi käyttöön.

Kun kriittinen hälytys on pysäyttänyt patchin, hälytyksessä on sen sijaan vaihtoehto **Poista patch käytöstä**. Sen painaminen hävittää patchin samalla tavalla.

Jos patchia ei tavoiteta, voit silti hävittää sen. **AAPS** poistaa sen ja lakkaa laskemasta sen tilapäistä basaalia ja jatkettua bolusta, mutta itse patchia ei käsketty pysähtymään. **AAPS** varoittaa sinua: *Patchiin ei saatu yhteyttä. Se poistettiin AAPS:stä, mutta sitä ei pysäytetty, ja se voi yhä antaa insuliinia. Irrota se.* Irrota patch kehostasi heti.

(carelevo-alarms-and-notifications)=

## Hälytykset ja ilmoitukset

Patch ilmoittaa kolmen tason tapahtumista. Kaikki ne näytetään **AAPS**:n ilmoituksina.

### Kriittiset hälytykset

Insuliinin annostelu on loppunut. Toimi heti:

* **Insuliini vähissä**: jäljellä on alle 10 U. Poista patch käytöstä ja vaihda se.
* **Patch vanhentunut**: patchin käyttöikä on päättynyt. Poista patch käytöstä ja vaihda se.
* **Paristo vähissä**: hävitä patch ja vaihda se.
* **Liian korkea/matala lämpötila**: siirry sopivaan lämpötilaan, välille 40 ℉ – 99 ℉ (4,4 ℃ – 37,2 ℃).
* **Automaattinen sammutus**: patch pysähtyi, koska Auto-Off-varoitus jätettiin huomiotta. Käynnistä basaalin annostelu uudelleen painamalla **Aloita insuliini**.
* **Patchin kiinnityksen aikaraja ylittyi**, **Itsetestaus epäonnistui**, **Patchin virhe**, **Tukos** ja **Neulan asetusvirhe**: deaktivoi patch ja vaihda se.

### Hälytykset

Insuliinin annostelu jatkuu, mutta jokin vaatii huomiotasi:

* **Insuliini vähissä**: säiliö on saavuttanut **Insuliini vähissä -ilmoituksen asetus** -kohdassa määritetyn määrän. Valmistaudu vaihtamaan patch.
* **Patch vanhenee pian** ja **Patchin käyttöaika päättynyt**: vaihda patch.
* **Paristo vähissä**: valmistaudu vaihtamaan patch.
* **Liian korkea/matala lämpötila**: annostelu on keskeytetty, kunnes patch on taas välillä 40 ℉ – 99 ℉ (4,4 ℃ – 37,2 ℃).
* **Automaattinen sammutus**: napauta **OK**. Jos varoitus jätetään huomiotta, siitä tulee kriittinen hälytys ja annostelu loppuu.
* **Patchin käyttöönotto kesken**: viimeistele aktivointi napauttamalla **OK**.
* **Aloita insuliini**: asettamasi keskeytys on päättynyt. Jatka annostelua napauttamalla **Aloita insuliini**.
* **Kytke Bluetooth päälle** ja **BLE ei yhdistetty**: puhelin ei tavoita patchia. Kytke Bluetooth päälle tai tarkista yhteys patchiin.

### Tiedotteet

Vain tiedoksi: **Insuliini vähissä**, **Patchin käyttöajan ilmoitus** (**Patchin käyttöajan ilmoituksen asetus** -kohdassa määritetty aika on kulunut), **Patchin tarkistusilmoitus**, **Aikavyöhykkeen vaihto** ja **Tarkista verensokeri** (asetetun ajan kuluttua boluksesta).

Patch ilmoittaa myös, kun sen oma low glucose suspend -toiminto (**LGS**) alkaa tai päättyy. **AAPS** ei käytä tätä toimintoa; loop hoitaa matalan verensokerin itse.

## Mistä saat apua

Ilmoita CareLevo-ajurin ongelmista [AAPS:n GitHub issues -sivulla](https://github.com/nightscout/AndroidAPS/issues) tai AAPS-yhteisön kanavilla, katso [Mistä saan apua AAPS:n kanssa](../GettingHelp/WhereCanIGetHelp.md).
