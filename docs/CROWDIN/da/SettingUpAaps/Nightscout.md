# Nightscout

(Nightscout-security-considerations)=

## Sikkerhedsovervejelser

Nightscout er rapporterings- og overvågningsserveren for **AAPS**: **AAPS** uploader dine data til den, og du eller dine omsorgspersoner ser dem på Nightscout-hjemmesiden eller i følger-apps. Den indeholder dine medicinske data, profiler og behandlinger, så det er en god idé at tænke over, hvordan du beskytter din Nightscout-hjemmeside.

I **AAPS** 4 går fjernstyring ikke gennem Nightscout-hjemmesiden. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). Fjernkommandoer kommer i stedet fra en parret **AAPSClient** - se [Styring mellem hovedenhed ↔ klient](#client-master-control).

Vær meget forsigtig, hvis du bruger Nightscout som BS-kilde i AAPS.

### Nightscout-indstillinger

Du kan forhindre offentlig adgang til din Nightscout-side ved at bruge [godkendelsesroller](https://nightscout.github.io/nightscout/security): sørg for kun at dele din URL med en `readable`-token, aldrig med en `admin`-token.

Nightscout `API_SECRET` er hovedadgangskoden til din side: del den ikke offentligt.

(Nightscout-aaps-settings)=

### AAPS-indstillinger

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Flere sikkerhedsindstillinger

Hold din telefon opdateret som beskrevet under [sikkerhed først](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Manuel opsætning af Nightscout

Det forudsættes, at du allerede har en Nightscout-side. Hvis ikke, så besøg siden [Nightscout](http://nightscout.github.io/nightscout/new_user/) for en komplet vejledning i opsætningen. Vejledningen nedenfor beskriver de indstillinger, du også skal tilføje på din Nightscout-side. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Rediger dine variabler](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Tilføj eller rediger variablerne sådan:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Der kan indstilles forskellige alarmer til [overvågning af pumpen](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring), især batteri i % anbefales: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Gem ændringerne. Din Nightscout-side burde nu kunne vise »pillerne«. Du kan tvinge dem til at blive vist som standard ved at tilføje dem i `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout-piller](../images/nightscout1.png)

## Nightscout som betalt SaaS (Software as a Service)

Brug udbyderens webbrugerflade til at indstille variablerne. Kontakt udbyderens support, hvis det er nødvendigt.