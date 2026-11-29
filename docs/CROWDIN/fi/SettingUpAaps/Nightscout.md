# Nightscout

(Nightscout-security-considerations)=

## Tietoturvanäkökohdat

Nightscout on **AAPS**:n raportointi- ja seurantapalvelin: **AAPS** lataa tietosi sinne, ja sinä tai omaisesi katsotte niitä Nightscout-verkkosivustolla tai seuraajasovelluksissa. Sivustolla ovat terveystietosi, profiilisi ja hoitotapahtumasi, joten Nightscout-sivustosi suojaamista kannattaa miettiä.

**AAPS** 4:ssä etäohjaus ei kulje Nightscout-verkkosivuston kautta. Kun client-ohjaus on käytössä ([kovennettu tila](#client-master-control-hardened-mode)), **AAPS** **ei käytä** hoitotapahtumia tai tavoitteita, jotka on syötetty suoraan Nightscoutiin. Etäkomennot tulevat sen sijaan pariksi yhdistetystä **AAPSClient**-sovelluksesta — katso [Master ↔ Client -ohjaus](#client-master-control).

Ole erittäin varovainen, jos käytät Nightscoutia AAPS:n verensokerilähteenä.

### Nightscout-asetukset

Voit estää julkisen pääsyn Nightscout-sivustollesi [todennusrooleilla](https://nightscout.github.io/nightscout/security) (authentication roles): jaa URL-osoitteesi vain `readable`-tunnisteen kanssa, älä koskaan `admin`-tunnisteen kanssa.

Nightscoutin `API_SECRET` on sivustosi pääsalasana: älä jaa sitä julkisesti.

(Nightscout-aaps-settings)=

### AAPS-asetukset

Tietojen vastaanottaminen Nightscoutista (profiilimuutokset, hoitotapahtumat, ...) on valinnaista, ja oletuksena se ei ole käytössä. Alla kuvatut kytkimet ovat piilossa, kun client-ohjaus on käytössä (kovennettu tila), sekä [yksinkertaisessa tilassa](#preferences-simple-mode).

* Avaa NSClientV3-lisäosan **Synkronointi**-asetukset jommallakummalla tavalla: 1) **Asetukset** (päänäkymän rataskuvake) -> **NSClientV3** -> **Synkronointi**, tai 2) **Kokoonpano** (☰-valikko) -> **Viestintä** -> NSClientV3:n alla oleva ”**Asetukset**”.
* Ota käyttöön ”Lähetä tiedot NS:ään”.
* ”Lähetä verensokeritiedot NS:ään” löytyy verensokerilähteesi asetuksista (**Kokoonpano → Verensokerilähde → Asetukset**). Ota se käyttöön, paitsi jos AAPS:n verensokerilähde on Nightscout: siinä tapauksessa **älä** ota sitä käyttöön.
* Älä ota käyttöön ”Vastaanota CGM-tiedot NS:stä” -asetusta, ellei Nightscout ole verensokerilähteesi.

#### Älä synkronoi Nightscoutista

Kun kaikki ”Vastaanota … NS:stä” -asetukset pidetään poissa käytöstä, AAPS ei käytä mitään Nightscoutissa tehtyä muutosta:

![Pelkkä lähetys Nightscoutiin](../images/preferences/settings_nsclient_sync.png)

#### Hyväksy muutokset Nightscoutista

Kun otat nämä asetukset käyttöön, voit muuttaa AAPS:n asetuksia Nightscoutin kautta: esimerkiksi muokata ja vaihtaa profiileja, asettaa tilapäisiä tavoitteita ja lisätä hiilihydraatteja, jotka AAPS ottaa huomioon. Ne näkyvät vain, kun client-ohjaus ja yksinkertainen tila ovat pois käytöstä.  
Huomaa, että insuliinihoitoja käytetään vain laskelmissa, kuten ”Do not bolus, record only” -merkinnöissä.

![Nightscoutin vastaanottoasetukset käytössä](../images/NSsafety3.png)

### Muut tietoturva-asetukset

Pidä puhelimesi ajan tasalla, kuten kohdassa [turvallisuus ensin](#preparing-safety-first) kuvataan.

(Nightscout-manual-nightscout-setup)=

## Nightscoutin manuaalinen käyttöönotto

Oletuksena on, että sinulla on jo Nightscout-sivusto. Jos ei ole, katso täydelliset käyttöönotto-ohjeet [Nightscout](http://nightscout.github.io/nightscout/new_user/)-sivulta. Alla olevat ohjeet ovat asetuksia, jotka sinun on myös lisättävä Nightscout-sivustollesi. Nightscout-sivustosi on oltava vähintään versio 15, joten tarkista, että käytössä on [uusin versio](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version). Muuten AAPS-sovellus näyttää virheilmoituksen.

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