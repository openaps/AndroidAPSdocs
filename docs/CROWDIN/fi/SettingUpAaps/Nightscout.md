# Nightscout

(Nightscout-security-considerations)=

## Tietoturvanäkökohdat

Nightscout on **AAPS**:n raportointi- ja seurantapalvelin: **AAPS** lataa tietosi sinne, ja sinä tai omaisesi katsotte niitä Nightscout-verkkosivustolla tai seuraajasovelluksissa. Sivustolla ovat terveystietosi, profiilisi ja hoitotapahtumasi, joten Nightscout-sivustosi suojaamista kannattaa miettiä.

**AAPS** 4:ssä etäohjaus ei kulje Nightscout-verkkosivuston kautta. **AAPS** **ei ota käyttöön** hoitoja tai tavoitteita, jotka on kirjoitettu suoraan Nightscoutiin (katso [Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode)). Etäkomennot tulevat sen sijaan pariksi yhdistetystä **AAPSClient**-sovelluksesta — katso [Master ↔ Client -ohjaus](#client-master-control).

Ole erittäin varovainen, jos käytät Nightscoutia AAPS:n verensokerilähteenä.

### Nightscout-asetukset

Voit estää julkisen pääsyn Nightscout-sivustollesi [todennusrooleilla](https://nightscout.github.io/nightscout/security) (authentication roles): jaa URL-osoitteesi vain `readable`-tunnisteen kanssa, älä koskaan `admin`-tunnisteen kanssa.

Nightscoutin `API_SECRET` on sivustosi pääsalasana: älä jaa sitä julkisesti.

(Nightscout-aaps-settings)=

### AAPS-asetukset

**AAPS** 4.0.2:sta alkaen ei ole asetuksia sille, mitä **AAPS** lähettää Nightscoutiin tai ottaa sieltä:

* **AAPS** lähettää kaikki tietonsa Nightscoutiin, myös verensokerin. Jos verensokerilähteesi on Nightscout, verensokeria ei lähetetä uudelleen.
* **AAPS** ottaa Nightscoutista vain verensokerin (kun verensokerilähteesi on Nightscout), ruokaluettelon ja **täyden synkronoinnin** tiedot (vain ne, jotka **AAPS**-master on kirjoittanut). Nightscoutissa syötettyjä profiilimuutoksia, hoitoja ja tilapäisiä tavoitteita ei käytetä.

Lisätietoja on kohdassa [Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode).

### Muut tietoturva-asetukset

Pidä puhelimesi ajan tasalla, kuten kohdassa [turvallisuus ensin](#preparing-safety-first) kuvataan.

(Nightscout-manual-nightscout-setup)=

## Nightscoutin manuaalinen käyttöönotto

Oletuksena on, että sinulla on jo Nightscout-sivusto. Jos ei ole, katso täydelliset käyttöönotto-ohjeet [Nightscout](http://nightscout.github.io/nightscout/new_user/)-sivulta. Alla olevat ohjeet ovat asetuksia, jotka sinun on myös lisättävä Nightscout-sivustollesi. Nightscout-sivustosi on oltava vähintään versio 15.0.9 (**AAPS** 4.0.2 ja uudemmat), joten tarkista, että käytössä on [uusin versio](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version). Muuten AAPS-sovellus näyttää virheilmoituksen.

* [Muokkaa muuttujiasi](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Lisää tai muokkaa muuttujia seuraavasti:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Voit asettaa erilaisia hälytyksiä [pumpun seurantaa](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring) varten. Erityisesti pumpun pariston varaustason (%) hälytyksiä suositellaan: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Tallenna muutokset. Nightscout-sivustosi pitäisi nyt näyttää pillerit (pills). Voit asettaa ne näkymään oletuksena lisäämällä ne muuttujaan `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscoutin pillerit (pills)](../images/nightscout1.png)

## Nightscout maksullisena SaaS-palveluna (Software as a Service)

Aseta muuttujat palveluntarjoajan verkkokäyttöliittymässä. Ota tarvittaessa yhteyttä palveluntarjoajan asiakaspalveluun.