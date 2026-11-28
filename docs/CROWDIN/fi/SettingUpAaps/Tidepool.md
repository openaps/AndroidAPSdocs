# Tidepool

Tidepool is a third party tool that collects data regarding BG, insulin and carbs (and the notes you add to your treatments) and can be used to analyze and share this data with your clinical team. AAPS:n versiosta 3.2 lähtien sitä voi käyttää Nightscoutin vaihtoehtona osan tehtävän 1 suorittamiseen. It can also be used in combination with Nightscout as an alternative reporting platform that integrates well with clinical settings. This may be the desired option for children using AAPS who want to have the remote monitoring and control capabilities of Nightscout, but want a reporting platform that their clinical team are more comfortable with.

It is important to understand that Tidepool is for reporting only. It is NOT a real-time follow app. If you need to have followers apart from the main AAPS phone, you must set up Nightscout as well.

Note: the Tidepool organization has brought the iOS Loop product to market with FDA approval. This effort has nothing to do with their data reporting platform or AAPS.


## Step 1 - Set up a Tidepool account

- Navigate to [tidepool.org](https://www.tidepool.org/)

- Select “Personal Sign Up” or “Sign Up”

- Create and document an email and password

- Select “Personal Account” and click “Continue”

- Complete the patient information section and accept the terms of use

- Verify your email address via the instructions received to your email


## Step 2 - Connect AAPS to Tidepool

- Avaa päänäkymän vasemmassa yläkulmassa oleva **valikko** (☰) ja valitse ”**Kokoonpano**”

- Avaa ”**Viestintä**”-luokka ja ota ”**Tidepool**” käyttöön:

![Enable Tidepool](../images/v4/Tidepool/tidepool_enable.png)

- Napauta Tidepoolin alla ”**Avaa lisäosa**” ja napauta sitten oikeassa yläkulmassa olevaa **Kirjaudu sisään**-kuvaketta (oveen menevä nuoli)

- A browser window opens on the Tidepool login page. Log in with the email address and password you created in Step 1 above:

![Tidepool login page](../images/v4/Tidepool/tidepool_login.png)

- Onnistuneen kirjautumisen jälkeen selain sulkeutuu ja Tidepool-näkymässä näkyy tila ”**Yhdistetty**”; alla oleva loki kirjaa tietojen lataukset. If the login fails, confirm your credentials are correct and that you have verified your email address with Tidepool.

![Tidepool connected](../images/v4/Tidepool/tidepool_status.png)

- Avaa Tidepool-lisäosan ”**Asetukset**”-näkymästä kohta ”**Yhteysasetukset**”. Oletuksena ”**Käytä Nightscoutin yhteysasetuksia**” on päällä, joten Tidepool lataa tiedot samoilla ehdoilla, jotka olet asettanut Nightscoutille. Turn it off if you want separate conditions for Tidepool, for example to upload to Tidepool only on Wi-Fi and while charging, while Nightscout also uses mobile data.

![Yhteysasetukset, joissa ”Käytä Nightscoutin yhteysasetuksia” on päällä](../images/v4/Tidepool/tidepool_connection_settings.png) ![Separate connection settings for Tidepool](../images/v4/Tidepool/tidepool_connection_settings_separate.png)

For more assistance on how to use your data once it is uploaded to Tidepool please visit: [https://www.tidepool.org/viewing-your-data](https://www.tidepool.org/viewing-your-data)

(tidepool-menu)=
## The Tidepool buttons

In the top-right corner of the Tidepool screen:

- **Kirjaudu sisään**- tai **Kirjaudu ulos**-kuvake — yhdistä Tidepool-tiliisi tai katkaise yhteys siihen. Vain toinen niistä näkyy: **Kirjaudu sisään**, kun olet kirjautunut ulos, ja **Kirjaudu ulos**, kun olet kirjautunut sisään. **AAPS** asks you to confirm before it logs you out.
- The gear icon — the Tidepool settings.

The buttons at the bottom of the Tidepool screen:

- ”**Lähetä nyt**” — lataa uudet tiedot heti sen sijaan, että odottaisit seuraavaa automaattista latausta.
- ”**Täysi synkronointi**” — lataa kaikki **AAPS**:ään tallennetut tiedot uudelleen.
- ”**Poista kaikki tiedot**” — poistaa **kaikki** tiedot, jotka **AAPS** on ladannut Tidepool-tilillesi. This cannot be undone. Käytä sitä vain virheellisten tai päällekkäisten tietojen poistamiseen ja suorita sitten ”**Täysi synkronointi**”, jotta tietosi ladataan uudelleen.
- ”**Tyhjennä loki**” — tyhjentää Tidepool-näkymässä näkyvän lokin.

![The Tidepool screen and its buttons](../images/v4/Tidepool/tidepool_menu.png)

In Tidepool, the data uploaded by **AAPS** 4 is shown under the device name **AAPS**. See [What changed in AAPS v4](#v4changes-tidepool) if you used Tidepool with an older version. 
