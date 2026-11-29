# AP550-insuliinipumppu

_Insuliinipumppu uAP 550S_

_Nämä ohjeet koskevat AAPS:n ja pumpun määrittämistä, jos käytät uAP 550S -pumppua. Ajuri on yhteydessä pumppuun Bluetooth LE:n kautta._

Pumppu toimii tavallisilla **AAA-paristoilla**.

(AP550-Insulin-Pump-pairing-pump)=
## Pumpun yhdistäminen pariksi

* Paina AAPS:n aloitusnäytön vasemmasta yläkulmasta hampurilaisvalikkoa ja siirry kohtaan **Kokoonpano**.
* Valitse pumppuosiosta **AP550**. ![AAPS:n AP550-kokoonpano](../images/AP550/configureBuilder.jpg)
* AP550-yleisnäkymä avautuu. Napauta yhteyskorttia, jossa lukee **"Insulin pump not bound"** (insuliinipumppua ei ole yhdistetty). Voit myös painaa alareunan painiketta **"Pair"** (yhdistä pariksi).

  ![AAPS:n AP550-yleisnäkymä, pumppua ei ole yhdistetty pariksi](../images/AP550/unbound.jpg)

* Ohjattu pariksi yhdistäminen käynnistyy. Pumpun voi löytää kahdella tavalla:

  1. **Scan** (haku) – ohjattu toiminto hakee lähellä olevia pumppuja 15 sekunnin ajan ja näyttää ne nimen ja sarjanumeron mukaan (pumpun sarjanumero on takana olevassa tarrassa). Napauta pumppuasi luettelossa.
  2. **QR code** (QR-koodi) – napauta "QR code scan" (QR-koodin luku) ja osoita kameralla **pumpun takana** olevaa QR-koodia. QR-koodissa on malli ja sarjanumero. Sen jälkeen AAPS hakee, kunnes se löytää pumpun, jolla on tämä sarjanumero.

  ![AP550:n ohjattu pariksi yhdistäminen, haku](../images/AP550/pair.jpg)

* AAPS muodostaa yhteyden pumppuun ("Bluetooth is connecting...", eli Bluetooth-yhteyttä muodostetaan).
* **Syötä pumpun näytössä näkyvä 6-numeroinen pariksi yhdistämisen koodi.** Sinun on vahvistettava koodi myös pumpussa. Tämä toimii kuten tavallinen Bluetooth-pariksi yhdistäminen, esimerkiksi puhelimen ja auton äänentoiston välillä. ![AP550, pariksi yhdistämisen koodin syöttäminen](../images/AP550/Enter_pairing_code.jpg)
* Jos koodi on väärä, voit yrittää vielä kerran. Toisen väärän koodin jälkeen yhteys katkeaa, ja aloitat uudelleen hakuvaiheesta.
* Kun pariksi yhdistäminen onnistuu, näet viestin "Pump pair successes" (pumppu yhdistetty pariksi). Palaa yleisnäkymään painamalla OK.

## Pumpun käyttö

Pumpun valikon oletussalasana on **211**.


### Pumpun lukituksen avaaminen

1. **Napauta näytön ympyrää kahdesti**, niin näyttö herää.
2. Napauta **lukituksen avauspainiketta**.
3. Avaa lukitus **pyyhkäisemällä ylöspäin**. ![AP550:n lukituksen avaaminen](../images/AP550/unlock_the_pump.jpg)

### Pumpun painikkeet

Alla olevassa taulukossa on AP550-pumpun tavalliset painikkeet ja niiden toiminnot. Yhdessä kuvakaappauksessa voi näkyä useita painikkeita kerralla; silloin kuva ulottuu usealle riville ja jokaisella painikkeella on oma kuvausrivinsä.

<table>
  <tr>
    <th>Painike</th>
    <th>Kuvaus</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="painikkeet"></td>
    <td>1: Stop pump Injection (annostelun pysäytys)</td>
  </tr>
  <tr><td>2: bolus (bolus)</td></tr>
  <tr><td>3: basal (basaali)</td></tr>
  <tr><td>4: Change the infusion set (infuusiosetin vaihto)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="painikkeet"></td>
    <td>1: Settings (asetukset)</td>
  </tr>
  <tr><td>2: History (historia)</td></tr>
  <tr><td>3: Device Info (laitteen tiedot)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="basaalivalikko"></td>
    <td>1: Normal Basal Rate (normaali basaalitaso)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (tilapäinen basaalitaso)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="painikkeet"></td>
    <td>1: Aseta tilapäinen basaalitaso prosentteina.</td>
  </tr>
  <tr><td>2: Aseta tilapäinen basaalitaso yksikköinä tunnissa (U/h)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="painikkeet"></td>
    <td>1: Manual Bolus (manuaalinen bolus)</td>
  </tr>
  <tr><td>2: Preset Bolus (esiasetettu bolus)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="painikkeet"></td>
    <td>1: Alarm (hälytys)</td>
  </tr>
  <tr><td>2: Time (aika)</td></tr>
  <tr><td>3: Infusion (annostelu)</td></tr>
  <tr><td>4: Wireless (langaton yhteys)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="painikkeet"></td>
    <td>1: Bolus Settings (bolusasetukset)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (säiliö vähissä -raja)</td></tr>
  <tr><td>3: Max basal (maksimibasaalitaso)</td></tr>
  <tr><td>4: Max bolus (maksimibolus)</td></tr>

</table>

### Säiliön ja infuusiosetin vaihtaminen

Päävalikon painiketta **Change the infusion set** (infuusiosetin vaihto) käytetään aina, kun annosteluletku on avattava. Tilanteita on kaksi:

* säiliön insuliini on loppunut, ja säiliö on vaihdettava uuteen:

  ![AP550, säiliön vaihto, vaiheet 1–3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, säiliön vaihto, vaiheet 4–6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, säiliön vaihto, vaiheet 7–9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, säiliön vaihto, vaiheet 10–12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, säiliön vaihto, vaiheet 13 ja 14](../images/AP550/rewind_change_reservoir_5.jpg)

* infuusiosetti (letku ja kanyyli) on vaihdettava:

  ![AP550, pelkkä esitäyttö, vaiheet 1–3](../images/AP550/prime_only_1.jpg)

  ![AP550, pelkkä esitäyttö, vaiheet 4–6](../images/AP550/prime_only_2.jpg)

  ![AP550, pelkkä esitäyttö, vaiheet 7–9](../images/AP550/prime_only_3.jpg)

  ![AP550, pelkkä esitäyttö, vaiheet 10–12](../images/AP550/prime_only_4.jpg)


### Pumpun hälytykset

Pumppu näyttää hälytysnäytön, kun jokin vaatii huomiotasi. Alla olevassa kuvassa näkyvät hälytykset sellaisina kuin ne näkyvät pumpussa, sekä painikkeet, joita voit painaa. Jokainen hälytys selitetään taulukossa.


<table>
  <tr>
    <th>Hälytys</th>
    <th>Merkitys / mitä tehdä</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="pumpun hälytykset"></td>
    <td><strong>H1 Pump battery empty</strong> (pumpun paristo tyhjä) – AAA-paristot ovat tyhjät. Vaihda ne heti.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (pumpun moottorissa vika) – pumppu havaitsi moottorin vian. Lopeta pumpun käyttö ja ota yhteyttä toimittajaasi.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (insuliini loppunut) – insuliini on loppunut. Annostelua ei voida suorittaa loppuun.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (tukos) – letku tai kanyyli on tukossa. Tarkista infuusiosetti ja vaihda se tarvittaessa.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (säiliö tyhjä) –  säiliötä ei havaittu.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (letku irronnut) – letku on irronnut. Yhdistä infuusiosetti uudelleen tai vaihda se.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (paristo vähissä) – paristot ovat lähes tyhjät. Vaihda ne pian.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (insuliinia ei riittävästi) – jäljellä oleva insuliini on alle hälytysrajan.</td></tr>
</table>

### Pumpun kehotteet

Hälytysten lisäksi pumppu näyttää myös **kehotteita**: lyhyitä näyttöjä, jotka pyytävät sinua vahvistamaan toiminnon tai kertovat pumpun tilasta. Alla olevassa taulukossa on jokainen kehotenäyttö ja sen merkitys.


<table>
  <tr>
    <th>Kehote</th><th>Merkitys</th>
    <th>Kehote</th><th>Merkitys</th>
    <th>Kehote</th><th>Merkitys</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="kehote 1"></td>
    <td>Laite on ollut sammuksissa liian kauan. Aseta aika uudelleen.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="kehote 2"></td>
    <td>Arvo ylittää enimmäisarvon. Syötä arvo uudelleen.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="kehote 3"></td>
    <td>Annosteltu ** U ** minuuttia sitten.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="kehote 4"></td>
    <td>Tälle bolukselle voidaan annostella enintään ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="kehote 5"></td>
    <td>4 tunnin bolusraja on saavutettu: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="kehote 6"></td>
    <td>Päivän bolusraja on saavutettu: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="kehote 7"></td>
    <td>Bolus keskeytetty. Tarkista tallenne.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="kehote 8"></td>
    <td>Annostelua ei voi jatkaa nykyisen hälytystilan aikana.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="kehote 9"></td>
    <td>Bolus käynnissä. Infuusiosetin vaihtaminen ei ole sallittua.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="kehote 10"></td>
    <td>Tilapäinen basaalitaso käynnissä. Infuusiosetin vaihtaminen ei ole sallittua.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="kehote 11"></td>
    <td>Bolus käynnissä. Muokkaaminen ei ole sallittua.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="kehote 12"></td>
    <td>Tilapäinen basaalitaso käynnissä. Muokkaaminen ei ole sallittua.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="kehote 13"></td>
    <td>Annos on 0. Asettaminen ei onnistu.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="kehote 14"></td>
    <td>Annostelu keskeytetty. Siirry aloitusnäyttöön jatkaaksesi annostelua.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="kehote 15"></td>
    <td>Kaikki annostelut on keskeytetty. Muokkaaminen ei ole sallittua.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="kehote 16"></td>
    <td>Paristo ei ole uusi.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="kehote 17"></td>
    <td>Vaihda paristo.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="kehote 18"></td>
    <td>Aseta aika uudelleen.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="kehote 19"></td>
    <td>Aseta insuliinipumpun parametrit uudelleen.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="kehote 20"></td>
    <td>Jokin toiminto on kesken.</td>
  </tr>
</table>

## Yleisnäkymä

AP550-yleisnäkymä näyttää pumpun tilan:

* Yhteyskortti ylhäällä: napauta sitä **muodostaaksesi yhteyden** tai **katkaistaksesi yhteyden**.
* Tietorivit: sarjanumero, paristo, viimeisin yhteys, päivän yksiköt, säiliö, perusbasaalitaso, basaalin askel, boluksen askel, laiteohjelmisto, maksimibolus, maksimibasaalitaso.
* **Pump History** (pumpun historia) – bolukset, tilapäiset basaalit, hälytykset, täytöt ja muuta. Tämä historia tulee pumpusta itsestään ja pysyy puhelimessa.
* **Stop pump Injection / Resume pump Injection** (pysäytä / jatka pumpun annostelua) – keskeytä pumppu tai jatka pumpun toimintaa. AAPS pyytää ensin vahvistuksen.
* **Connect Status** (yhteyden tila) – luettelo aiemmista yhteyden muodostamis- ja katkaisutapahtumista.
* **Turn pump sound on/off** (pumpun ääni päälle/pois) – mykistä pumppu tai poista mykistys. AAPS pyytää ensin vahvistuksen.

## Asetukset

Avaa pumpun asetukset Kokoonpanosta (ratas AP550:n vieressä):

* **Visualize basal as percentage** (näytä basaali prosentteina) – pumppu käyttää prosentteina annettuja tilapäisiä basaaleja (10 % – 300 %). Kun tämä on päällä, AAPS lähettää ja näyttää tilapäiset basaalit prosentteina eikä yksikköinä U/h.
* **Hypoglycemia risk alert** (hypoglykemiariskin hälytys) – pumppu varoittaa, kun matala verensokeri on todennäköinen lähitulevaisuudessa. AAPS tarkistaa riskin kerran päivässä ja jokaisen boluksen jälkeen.
* **Unpair** (pura pariliitos) – unohtaa pumpun.

## Bolusrajat

Pumppu ja ajuri rajoittavat annettavan insuliinin määrää:

* Suurin yksittäinen bolus – asetetaan pumpussa.
* **4-hour total bolus limit** (4 tunnin bolusten kokonaisraja) – 2 × pumpun maksimibolus.
* **Daily total bolus limit** (päivän bolusten kokonaisraja) – 4 × pumpun maksimibolus.

AAPS estää boluksen, joka ylittäisi jonkin näistä rajoista.

## Virheet ja hälytykset

### Virheet insuliinin annostelun aikana

Jos yhteys katkeaa boluksen aikana (esimerkiksi kun kävelet pois puhelimen luota), AAPS näyttää viestin, että yhteys pumppuun katkesi, ja pyytää sinua **tarkistamaan pumpusta, kuinka paljon bolusta todella annosteltiin**. Todellinen määrä luetaan pumpusta seuraavan yhteyden aikana.

### Annostelun virhekoodit

Kun annostelu epäonnistuu, pumppu ilmoittaa koodin. Tärkeimmät koodit:

| Koodi | Merkitys                                                                  |
| ----- | ------------------------------------------------------------------------- |
| 01    | Annostelu keskeytetty käsin                                               |
| 03    | Pumpun moottorissa vika                                                   |
| 04    | Pumpun paristo tyhjä                                                      |
| 05    | Päivän annosraja saavutettu                                               |
| 06    | Tukos (pumpun letku tukossa)                                              |
| 07    | Säiliö tyhjä                                                              |
| 08    | Letku irronnut                                                            |
| 09    | Bolus ylittää pumpun enimmäismäärän                                       |
| 10    | Paristo vähissä – tai bolus / tilapäinen basaali on jo käynnissä pumpussa |
| 12    | Yhteysvirhe, yhdistä pumppu uudelleen                                     |

### Yhteysongelmat

Kun AAPS yrittää saada yhteyden pumppuun, se muistuttaa sinua muutaman minuutin välein:

1. Please confirm that the pump is within searchable range. (varmista, että pumppu on kantaman sisällä)
2. Please confirm that the pump and phone bluetooth are enabled. (varmista, että pumpun ja puhelimen Bluetooth on päällä)

Jos AAPS ei saa verensokeritietoja yli 10 minuuttiin, se näyttää ilmoituksen ("AAPS blood glucose data lost", eli verensokeritiedot puuttuvat), jotta voit tarkistaa yhteyden.

### Basaaliprofiili ei täsmää

Jos pumpun basaaliprofiili ei vastaa AAPS:n profiilia, pumppu ilmoittaa oman tasonsa (esimerkiksi "pump basal rate: 0.80 U/h, please reset profile", eli pumpun basaalitaso 0,80 U/h, aseta profiili uudelleen). Lähetä profiilisi uudelleen AAPS:stä.

## Pariliitoksen purkaminen ja puhelimen vaihtaminen

* **Unpair** (pura pariliitos) – paina pumpun asetuksissa "Unpair" ja vahvista. Ajuri unohtaa pumpun osoitteen ja sarjanumeron. Pumppu pysyy pariksi yhdistettynä Androidin Bluetooth-asetuksissa; voit halutessasi poistaa sen myös sieltä.
* **Toisen pumpun yhdistäminen pariksi** – käynnistä ohjattu pariksi yhdistäminen uudelleen. Uuden pumpun yhdistäminen pariksi korvaa vanhan rekisteröinnin, eikä vanhan pumpun historiaa yhdistetä.
* **Puhelimen vaihtaminen** – pura pariliitos vanhassa puhelimessa (tai yhdistä vain pariksi uudelleen), sitten [vie asetukset](../Maintenance/ExportImportSettings.md) vanhasta puhelimesta, asenna AAPS uuteen puhelimeen ja [tuo asetukset](../Maintenance/ExportImportSettings.md). Jos yhteys ei palaa, yhdistä pumppu uudelleen pariksi [yllä](#AP550-Insulin-Pump-pairing-pump) kuvatulla tavalla.

## Aikavyöhykkeiden ylittäminen AP550:n kanssa

AP550 ei tue yli 24 tunnin ajanmuutoksia. Jos matkustat aikavyöhykkeiden yli, AAPS päivittää pumpun ajan seuraavan yhteyden aikana sen jälkeen, kun puhelimen aika on muuttunut. Jos ero on yli 24 tuntia, AAPS pyytää sinua ensin tarkistamaan puhelimen ja pumpun ajan.

Muista, että pumpun ajansiirrot voivat aiheuttaa vääriä basaalimerkintöjä pumpun historiaan. Katso myös [Aikavyöhykkeet matkoilla pumppujen kanssa](#timezone-traveling-with-pumps).