# Nightscout

(Nightscout-security-considerations)=

## Sigurnosna razmatranja

Nightscout je poslužitelj za izvješća i nadzor za **AAPS**: **AAPS** u njega prenosi vaše podatke, a vi ili osobe koje se brinu o vama gledate ih na web stranici Nightscouta ili u aplikacijama za praćenje. Na njemu su vaši medicinski podaci, profili i tretmani, zato je dobro razmisliti o zaštiti vaše Nightscout stranice.

U **AAPS**-u 4 daljinsko upravljanje ne ide preko web stranice Nightscouta. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). Daljinske naredbe umjesto toga dolaze s uparenog **AAPSClienta** – pogledajte [Upravljanje glavni uređaj ↔ klijent](#client-master-control).

Budite iznimno oprezni ako Nightscout koristite kao izvor podataka o GUK-u za AAPS.

### Postavke Nightscouta

Možete zabraniti javni pristup svojoj Nightscout stranici pomoću [uloga za autentifikaciju](https://nightscout.github.io/nightscout/security): svoj URL dijelite samo s tokenom `readable`, nikada s tokenom `admin`.

Nightscout `API_SECRET` je glavna lozinka vaše stranice: nemojte je javno dijeliti.

(Nightscout-aaps-settings)=

### Postavke AAPS-a

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Dodatne sigurnosne postavke

Redovito ažurirajte telefon, kako je opisano u odjeljku [Sigurnost na prvom mjestu](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Ručno postavljanje Nightscouta

Pretpostavlja se da već imate Nightscout stranicu. Ako nemate, posjetite stranicu [Nightscout](http://nightscout.github.io/nightscout/new_user/) za potpune upute o postavljanju. Upute u nastavku su postavke koje također morate dodati na svoju Nightscout stranicu. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Uredite svoje varijable](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Dodajte ili uredite varijable ovako:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Možete postaviti razne alarme za [nadzor pumpe](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring), a posebno se preporučuje alarm za postotak baterije: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Spremite promjene. Vaša Nightscout stranica sada bi trebala moći prikazati oznake (pills). Prikaz možete zadano uključiti tako da ih dodate u `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Oznake (pills) u Nightscoutu](../images/nightscout1.png)

## Nightscout kao plaćena usluga SaaS (Software as a Service, softver kao usluga)

Varijable postavite u web sučelju pružatelja usluge. Ako je potrebno, obratite se službi za podršku pružatelja usluge.