# Nightscout

(Nightscout-security-considerations)=

## Sikkerhetshensyn

Nightscout er rapporterings- og overvåkingsserveren til **AAPS**: **AAPS** laster opp dataene dine dit, og du eller omsorgspersonene dine ser på dem på Nightscout-nettstedet eller i følger-apper. Det inneholder de medisinske dataene dine, profilene og behandlingene dine, så det er verdt å tenke på hvordan du sikrer Nightscout-nettstedet ditt.

I **AAPS** 4 går ikke fjernstyring gjennom Nightscout-nettstedet. Behandlinger eller mål som skrives rett inn i Nightscout, blir **ikke brukt** av **AAPS** (se [Hva hovedenheten tar imot fra Nightscout](#client-master-control-hardened-mode)). Fjernkommandoer kommer i stedet fra en sammenkoblet **AAPSClient** – se [Hovedenhet ↔ klientstyring](#client-master-control).

Vær svært forsiktig hvis du bruker Nightscout som BS-kilde for AAPS.

### Nightscout-innstillinger

Du kan nekte offentlig tilgang til Nightscout-nettstedet ditt ved å bruke [autentiseringsroller](https://nightscout.github.io/nightscout/security): pass på at du bare deler URL-en din med et `readable`-token, aldri med et `admin`-token.

Nightscout `API_SECRET` er hovedpassordet til nettstedet ditt: ikke del det offentlig.

(Nightscout-aaps-settings)=

### AAPS-innstillinger

Fra **AAPS** 4.0.2 finnes det ingen innstillinger for hva **AAPS** sender til Nightscout eller henter derfra:

* **AAPS** laster opp alle dataene sine til Nightscout, også BS. Hvis Nightscout er BS-kilden din, lastes ikke BS opp på nytt.
* **AAPS** henter bare BS (når Nightscout er BS-kilden din), matlisten og dataene fra en **Full synkronisering** (bare det en **AAPS**-hovedenhet har skrevet) fra Nightscout. Profilendringer, behandlinger og midlertidige mål som legges inn i Nightscout, brukes ikke.

Se [Hva hovedenheten tar imot fra Nightscout](#client-master-control-hardened-mode) for detaljene.

### Flere sikkerhetsinnstillinger

Hold telefonen din oppdatert som beskrevet i [sikkerhet først](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Manuelt oppsett av Nightscout

Vi går ut fra at du allerede har et Nightscout-nettsted. Hvis ikke, gå til [Nightscout](http://nightscout.github.io/nightscout/new_user/)-siden for full veiledning i oppsett. Instruksjonene under er innstillinger du også må legge til på Nightscout-nettstedet ditt. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Rediger variablene dine](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Legg til eller rediger variablene slik:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Du kan sette opp ulike alarmer for [overvåking av pumpen](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring). Spesielt batteriprosent anbefales: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Lagre endringene. Nightscout-nettstedet ditt skal nå kunne vise pillene (statusboksene). Du kan tvinge fram standardvisning ved å legge dem til i `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout-piller](../images/nightscout1.png)

## Nightscout som betalt SaaS (programvare som tjeneste)

Bruk leverandørens nettgrensesnitt til å sette variablene. Kontakt leverandørens kundestøtte om nødvendig.