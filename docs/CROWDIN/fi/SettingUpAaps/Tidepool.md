# Tidepool

Tidepool on kolmannen osapuolen työkalu, joka kerää tietoja verensokerista, insuliinista ja hiilihydraateista (sekä hoitoihin lisäämistäsi muistiinpanoista). Sen avulla voit analysoida näitä tietoja ja jakaa ne hoitotiimisi kanssa. AAPS:n versiosta 3.2 lähtien sitä voi käyttää Nightscoutin vaihtoehtona osan tehtävän 1 suorittamiseen. Sitä voi käyttää myös yhdessä Nightscoutin kanssa vaihtoehtoisena raportointialustana, joka sopii hyvin yhteen hoitoympäristön kanssa. Tämä voi olla toivottu vaihtoehto AAPS:ää käyttäville lapsille, jotka haluavat Nightscoutin etäseuranta- ja etäohjausominaisuudet, mutta myös raportointialustan, joka on heidän hoitotiimilleen tutumpi.

On tärkeää ymmärtää, että Tidepool on tarkoitettu vain raportointiin. Se EI ole reaaliaikainen seurantasovellus. Jos tarvitset seuraajia AAPS-pääpuhelimen lisäksi, sinun on otettava käyttöön myös Nightscout.

Huomautus: Tidepool-organisaatio on tuonut iOS Loop -tuotteen markkinoille FDA:n hyväksynnällä. Tällä työllä ei ole mitään tekemistä heidän raportointialustansa tai AAPS:n kanssa.


## Vaihe 1 – Luo Tidepool-tili

- Siirry osoitteeseen [tidepool.org](https://www.tidepool.org/)

- Valitse ”Personal Sign Up” tai ”Sign Up”

- Luo sähköpostiosoite ja salasana ja kirjaa ne muistiin

- Valitse ”Personal Account” ja napsauta ”Continue”

- Täytä potilastiedot-osio ja hyväksy käyttöehdot

- Vahvista sähköpostiosoitteesi sähköpostiisi saamiesi ohjeiden mukaan


## Vaihe 2 – Yhdistä AAPS Tidepooliin

- Avaa päänäkymän vasemmassa yläkulmassa oleva **valikko** (☰) ja valitse ”**Kokoonpano**”

- Avaa ”**Viestintä**”-luokka ja ota ”**Tidepool**” käyttöön:

![Ota Tidepool käyttöön](../images/v4/Tidepool/tidepool_enable.png)

- Napauta Tidepoolin alla ”**Avaa lisäosa**” ja napauta sitten oikeassa yläkulmassa olevaa **Kirjaudu sisään**-kuvaketta (oveen menevä nuoli)

- Selainikkuna avautuu Tidepoolin kirjautumissivulle. Kirjaudu sisään sähköpostiosoitteella ja salasanalla, jotka loit yllä vaiheessa 1:

![Tidepoolin kirjautumissivu](../images/v4/Tidepool/tidepool_login.png)

- Onnistuneen kirjautumisen jälkeen selain sulkeutuu ja Tidepool-näkymässä näkyy tila ”**Yhdistetty**”; alla oleva loki kirjaa tietojen lataukset. Jos kirjautuminen epäonnistuu, varmista, että kirjautumistietosi ovat oikein ja että olet vahvistanut sähköpostiosoitteesi Tidepoolissa.

![Tidepool yhdistetty](../images/v4/Tidepool/tidepool_status.png)

- Avaa Tidepool-lisäosan ”**Asetukset**”-näkymästä kohta ”**Yhteysasetukset**”. Oletuksena ”**Käytä Nightscoutin yhteysasetuksia**” on päällä, joten Tidepool lataa tiedot samoilla ehdoilla, jotka olet asettanut Nightscoutille. Kytke se pois, jos haluat Tidepoolille erilliset ehdot, esimerkiksi jotta tiedot lähetetään Tidepooliin vain Wi-Fi-yhteydellä ja latauksen aikana, kun taas Nightscout käyttää myös mobiilidataa.

![Yhteysasetukset, joissa ”Käytä Nightscoutin yhteysasetuksia” on päällä](../images/v4/Tidepool/tidepool_connection_settings.png) ![Tidepoolin erilliset yhteysasetukset](../images/v4/Tidepool/tidepool_connection_settings_separate.png)

Lisäapua Tidepooliin lähetettyjen tietojesi käyttöön saat osoitteesta: [https://www.tidepool.org/viewing-your-data](https://www.tidepool.org/viewing-your-data)

(tidepool-menu)=
## Tidepoolin painikkeet

Tidepool-näkymän oikeassa yläkulmassa:

- **Kirjaudu sisään**- tai **Kirjaudu ulos**-kuvake — yhdistä Tidepool-tiliisi tai katkaise yhteys siihen. Vain toinen niistä näkyy: **Kirjaudu sisään**, kun olet kirjautunut ulos, ja **Kirjaudu ulos**, kun olet kirjautunut sisään. **AAPS** pyytää sinua vahvistamaan ennen kuin se kirjaa sinut ulos.
- Ratas-kuvake — Tidepoolin asetukset.

Tidepool-näkymän alareunan painikkeet:

- ”**Lähetä nyt**” — lataa uudet tiedot heti sen sijaan, että odottaisit seuraavaa automaattista latausta.
- ”**Täysi synkronointi**” — lataa kaikki **AAPS**:ään tallennetut tiedot uudelleen.
- ”**Poista kaikki tiedot**” — poistaa **kaikki** tiedot, jotka **AAPS** on ladannut Tidepool-tilillesi. Tätä ei voi perua. Käytä sitä vain virheellisten tai päällekkäisten tietojen poistamiseen ja suorita sitten ”**Täysi synkronointi**”, jotta tietosi ladataan uudelleen.
- ”**Tyhjennä loki**” — tyhjentää Tidepool-näkymässä näkyvän lokin.

![Tidepool-näkymä ja sen painikkeet](../images/v4/Tidepool/tidepool_menu.png)

Tidepoolissa **AAPS** 4:n lähettämät tiedot näkyvät laitenimellä **AAPS**. Katso [Mitä AAPS v4:ssä muuttui](#v4changes-tidepool), jos käytit Tidepoolia vanhemman version kanssa. 
