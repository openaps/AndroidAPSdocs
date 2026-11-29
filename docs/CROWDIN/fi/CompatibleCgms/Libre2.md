# FreeStyle Libre 2 ja 2+

FreeStyle Libre 2 -sensori on nyt oikea CGM myös virallisen sovelluksen kanssa. LibreLink ei kuitenkaan voi lähettää tietoja AAPS:ään. Sen käyttämiseen AAPS:n kanssa on useita ratkaisuja.

## 1. Bluetooth-sillan (bridge) ja OOP:n käyttö

Bluetooth-lähettimiä voi käyttää Libre 2 (EU)- tai 2+ (EU) -sensorin ja OOP-algoritmisovelluksen (out of process algorithm) kanssa. Voit saada verensokerilukemat 5 minuutin välein kuten [Libre 1](./Libre1.md) -sensorilla.

Tarkista, että käyttämäsi silta (bridge) ja sovellus ovat yhteensopivia sensorisi ja xDripin kanssa.

Libre2 OOP (löydät sen [täältä](#Libre2_OOP2)) tuottaa samat verensokerilukemat kuin alkuperäinen lukulaite. Libre 2:n kanssa AAPS tasoittaa arvoja 10–25 minuutin ajalta tiettyjen hyppäysten välttämiseksi. Katso alta [Arvojen tasoitus & raaka-arvot](#libre2-value-smoothing-raw-values). OOP tuottaa lukeman 5 minuutin välein viimeisten 5 minuutin keskiarvona. Siksi verensokerilukemat eivät ole yhtä tasaisia, mutta ne vastaavat alkuperäisen lukulaitteen arvoja ja seuraavat nopeammin ”todellisia” verensokeriarvoja. Jos haluat käyttää looppia OOP:n kanssa, ota käyttöön kaikki xDripin tasoitusasetukset.

Bluetooth-lähettimen käyttöön on muutama hyvä syy:

-   Voit valita erilaisia OOP2-kalibrointitapoja (1): saat lukulaitteen arvot valinnalla ”no calibration”, voit kalibroida sensorin kuten Libre 1:n valinnalla ”calibrate based on raw” tai voit kalibroida lukulaitteen kaltaiset arvot valinnalla ”calibrate based on glucose”.  
  Varmista, että OOP1 pysyy poissa käytöstä (2).

    → Hamburger Menu → Settings → Less common settings → Other misc. options

![OOP2-kalibrointi](../images/Libre2_OOP2Calibration.png)

-   Libre 2 -sensoria voi käyttää 14,5 päivää kuten Libre 1:tä
-   Puuttuvien tietojen täydentäminen 8 tunnin ajalta on täysin tuettu

Huomautus: lähetintä voi käyttää rinnakkain LibreLink-sovelluksen kanssa häiritsemättä sitä.

### Sensorin käynnistys

- → Hamburger Menu (1) → Start sensor (2) → Start sensor (3) → vastaa ”Not Today” (4).

![xDrip Start Libre Transmitter & Sensor 3](../images/xDrip_Libre_Transmitter03.png)

Tämä ei fyysisesti käynnistä Libre2-sensoria eikä ole siihen missään tapauksessa yhteydessä. Sillä vain kerrotaan xDripille, että uusi sensori toimittaa verensokeriarvoja. Jos mahdollista, syötä kaksi verestä mitattua arvoa alkukalibrointia varten. Nyt verensokeriarvojen pitäisi näkyä xDripissä 5 minuutin välein. Väliin jääneitä arvoja, esimerkiksi kun olit liian kaukana puhelimestasi, ei täydennetä jälkikäteen (backfill).

Sensorin vaihdon jälkeen xDrip tunnistaa uuden sensorin automaattisesti ja poistaa kaikki kalibrointitiedot. Voit tarkistaa verensokerisi aktivoinnin jälkeen ja tehdä uuden alkukalibroinnin.

### AAPS:n määritys (vain loopin käyttöä varten)

-   Avaa **AAPS**:ssä vasemman yläkulman **valikko** (☰), siirry kohtaan **Kokoonpano** > **Verensokerilähde** ja valitse **xDrip+**

![Kokoonpano > Verensokerilähde, xDrip+ BG valittuna](../images/v4/Configuration/configuration_bg_source.png)

-   Jos AAPS ei saa verensokeriarvoja, kun puhelin on lentotilassa, käytä asetusta 'Identify receiver' [xDrip-asetukset-sivulla](#xdrip-identify-receiver) kuvatulla tavalla.

## 2. xDripin suoran yhteyden käyttö

```{admonition} Libre 2 EU only
:class: warning
xDrip ei tue suoraa yhteyttä Libre 2:n US- ja AUS-malleihin.
Vain Libre 2- ja 2+ **EU**-mallit.
```

- Ota xDrip käyttöön [näiden ohjeiden](./Libre2MinimalL00per.md) mukaan, koska alkuperäinen dokumentaatio viittaa vanhentuneeseen OOP2-versioon.
- Noudata [xDrip-asetukset-sivun](../CompatibleCgms/xDrip.md) asennusohjeita.

-   Valitse xDrip+ kohdassa [Kokoonpano > Verensokerilähde](#Config-Builder-bg-source).

(libre2-value-smoothing-raw-values)=

### Arvojen tasoitus & raaka-arvot

Teknisesti nykyinen verensokeriarvo lähetetään xDripiin minuutin välein. Painotetun keskiarvon suodatin laskee oletuksena tasoitetun arvon viimeisten 25 minuutin ajalta. Voit muuttaa ajanjaksoa NFC Scan features -valikossa.

→ Hamburger menu → Settings → NFC Scan features → Smooth libre 3 data when using xxx method

![xDripin lisäasetukset Libre 2 & raaka-arvot](../images/libre3/xDrip_Libre3_Smooth.png)

Tämä on pakollista loopin käytössä. Käyrät näyttävät tasaisilta ja loopin tulokset ovat erinomaisia. Raaka-arvot, joihin hälytykset perustuvat, vaihtelevat hieman enemmän, mutta vastaavat arvoja, jotka myös lukulaite näyttää. Lisäksi raaka-arvot voidaan näyttää xDripin kuvaajassa, jotta voit reagoida ajoissa nopeisiin muutoksiin. Ota käyttöön Less Common Settings \> Advanced Settings for Libre2 \> ”show Raw values” ja ”show Sensors Infos”. Tällöin raaka-arvot näytetään lisäksi pieninä valkoisina pisteinä, ja sensorin lisätiedot ovat saatavilla järjestelmävalikossa.

Raaka-arvoista on paljon apua, kun verensokeri muuttuu nopeasti. Vaikka pisteet hyppivät enemmän, näet suunnan paljon paremmin kuin tasoitetusta käyrästä ja voit tehdä oikeita hoitopäätöksiä.

→ Hamburger menu → Settings → Less common settings → Advanced settings for Libre 2

![xDripin lisäasetukset Libre 2 & raaka-arvot](../images/Libre2_RawValues.png)



#### Kalibrointi

Voit kalibroida Libre2:n **siirtymällä (offset) -40 mg/dL – +20 mg/dL \[-2,2 mmol/L – +1,1 mmol/L\]** (intercept). Kulmakerrointa (slope) ei voi muuttaa. Tarkista arvot sormenpäämittauksella uuden sensorin asettamisen jälkeen ja muista, että ne eivät ehkä ole tarkkoja ensimmäisten 12 tunnin aikana asettamisesta. Koska erot verestä mitattuihin arvoihin voivat olla suuria, tarkista arvot 24 tunnin välein ja kalibroi tarvittaessa. Jos sensori näyttää muutaman päivän jälkeen täysin vääriä arvoja, se on silloin vaihdettava.

## 3. Diaboxin käyttö

- Asenna [Diabox](https://t.me/s/DiaboxApp). Ota kohdassa Settings, Integration käyttöön Share data with other apps.

![Diabox](../images/Diabox.png)

- Valitse xDrip+ kohdassa [Kokoonpano > Verensokerilähde](#Config-Builder-bg-source).

## 4. Jugglucon käyttö

Katso [täältä](./Juggluco.md).
