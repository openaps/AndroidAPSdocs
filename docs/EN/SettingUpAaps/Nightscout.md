# Nightscout

(Nightscout-security-considerations)=
## Security considerations

Nightscout is the reporting and monitoring server of **AAPS**: **AAPS** uploads your data to it, and you or your caregivers look at it on the Nightscout website or in follower apps. It holds your medical data, profiles and treatments, so it is worth thinking about securing your Nightscout website.

In **AAPS** 4, remote control does not go through the Nightscout website. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the main phone takes from Nightscout](#client-master-control-hardened-mode)). Remote commands come from a paired **AAPSClient** instead — see [Master ↔ Client control](#client-master-control).

Exercise maximum caution if using Nightscout as your AAPS BG data source.

### Nightscout settings

You can deny public access to your Nightscout site by using [authentication roles](https://nightscout.github.io/nightscout/security): make sure you only share your URL with a `readable` token, never with an `admin` token.

Nightscout `API_SECRET` is your site main password: don't share it publicly.

(Nightscout-aaps-settings)=
### AAPS settings

There is nothing to choose here any more. The main **AAPS** phone uploads all its data to Nightscout and takes no changes from it:

* Profile changes, treatments, temporary targets or carbs entered in Nightscout (on the website or with another app) are not used by **AAPS**. The settings "Upload data to NS" and "Receive … from NS" no longer exist.
* **AAPS** uploads BG too. Do not let your CGM app upload BG to the same Nightscout site, or you get duplicate readings.
* **AAPS** only takes BG from Nightscout when **NSClient BG** is your BG source (**Configuration → BG Source**).

Set your Nightscout address and access token in the [NSClientV3 settings](#Preferences-nsclient). To make changes from another phone, pair an **AAPSClient**: see [Master ↔ Client control](#client-master-control).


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

* Save the modifications. Your Nightscout site should now allow you to display the pills. You can force default display adding them in `SHOW_PLUGINS`.

  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`

  ![Nightscout Pills](../images/nightscout1.png)


## Nightscout as a paid SaaS (Software as a Service)

Use the vendor web interface to set the variables. Contact the vendor support service if necessary.
