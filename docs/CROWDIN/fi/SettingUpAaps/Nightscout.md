# Nightscout

(Nightscout-security-considerations)=

## Security considerations

Nightscout on **AAPS**:n raportointi- ja seurantapalvelin: **AAPS** lataa tietosi sinne, ja sinä tai omaisesi katsotte niitä Nightscout-verkkosivustolla tai seuraajasovelluksissa. It holds your medical data, profiles and treatments, so it is worth thinking about securing your Nightscout website.

In **AAPS** 4, remote control does not go through the Nightscout website. Kun client-ohjaus on käytössä ([kovennettu tila](#client-master-control-hardened-mode)), **AAPS** **ei käytä** hoitotapahtumia tai tavoitteita, jotka on syötetty suoraan Nightscoutiin. Remote commands come from a paired **AAPSClient** instead — see [Master ↔ Client control](#client-master-control).

Exercise maximum caution if using Nightscout as your AAPS BG data source.

### Nightscout settings

You can deny public access to your Nightscout site by using [authentication roles](https://nightscout.github.io/nightscout/security): make sure you only share your URL with a `readable` token, never with an `admin` token.

Nightscout `API_SECRET` is your site main password: don't share it publicly.

(Nightscout-aaps-settings)=

### AAPS settings

Accepting data from Nightscout (profile changes, treatments, ...) is optional and turned off by default. Alla kuvatut kytkimet ovat piilossa, kun client-ohjaus on käytössä (kovennettu tila), sekä [yksinkertaisessa tilassa](#preferences-simple-mode).

* Avaa NSClientV3-lisäosan **Synkronointi**-asetukset jommallakummalla tavalla: 1) **Asetukset** (päänäkymän rataskuvake) -> **NSClientV3** -> **Synkronointi**, tai 2) **Kokoonpano** (☰-valikko) -> **Viestintä** -> NSClientV3:n alla oleva ”**Asetukset**”.
* Ota käyttöön ”Lähetä tiedot NS:ään”.
* ”Lähetä verensokeritiedot NS:ään” löytyy verensokerilähteesi asetuksista (**Kokoonpano → Verensokerilähde → Asetukset**). Enable it, unless your AAPS BG data source is Nightscout: in that case **do not** enable it.
* Älä ota käyttöön ”Vastaanota CGM-tiedot NS:stä” -asetusta, ellei Nightscout ole verensokerilähteesi.

#### Do not sync from Nightscout

Keeping all the "Receive … from NS" options disabled makes sure no Nightscout change will be used by AAPS:

![Nightscout upload only](../images/preferences/settings_nsclient_sync.png)

#### Accept changes from Nightscout

Enabling these options allows you to change AAPS settings through Nightscout, like profiles modifications and switch, temporary targets and adding carbs that will be taken into account by AAPS. Ne näkyvät vain, kun client-ohjaus ja yksinkertainen tila ovat pois käytöstä.  
Huomaa, että insuliinihoitoja käytetään vain laskelmissa, kuten ”Do not bolus, record only” -merkinnöissä.

![Nightscout receive options enabled](../images/NSsafety3.png)

### Further security settings

Keep your phone up to date as described in [safety first](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Manual Nightscout setup

It is assumed you already have a Nightscout site, if not visit the [Nightscout](http://nightscout.github.io/nightscout/new_user/) page for full instructions on setup. The instructions below are then settings you will also need to add to your Nightscout site. Your Nightscout site needs to be at least version 15, so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Edit your variables](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Add or edit the variables as follows:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Various alarms can be set for [monitoring the pump](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring), battery % in particular is encouraged: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Save the modifications. Nightscout-sivustosi pitäisi nyt näyttää pillerit (pills). You can force default display adding them in `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscoutin pillerit (pills)](../images/nightscout1.png)

## Nightscout as a paid SaaS (Software as a Service)

Use the vendor web interface to set the variables. Contact the vendor support service if necessary.