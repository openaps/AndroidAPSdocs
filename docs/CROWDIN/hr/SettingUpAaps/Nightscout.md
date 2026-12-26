# Nightscout

(Nightscout-security-considerations)=

## Sigurnosna razmatranja

Nightscout je poslužitelj za izvješća i nadzor za **AAPS**: **AAPS** u njega prenosi vaše podatke, a vi ili osobe koje se brinu o vama gledate ih na web stranici Nightscouta ili u aplikacijama za praćenje. Na njemu su vaši medicinski podaci, profili i tretmani, zato je dobro razmisliti o zaštiti vaše Nightscout stranice.

U **AAPS**-u 4 daljinsko upravljanje ne ide preko web stranice Nightscouta. Tretmane ili ciljeve upisane izravno u Nightscout **AAPS** **ne primjenjuje** (pogledajte [Što glavni uređaj preuzima iz Nightscouta](#client-master-control-hardened-mode)). Daljinske naredbe umjesto toga dolaze s uparenog **AAPSClienta** – pogledajte [Upravljanje glavni uređaj ↔ klijent](#client-master-control).

Budite iznimno oprezni ako Nightscout koristite kao izvor podataka o GUK-u za AAPS.

### Postavke Nightscouta

Možete zabraniti javni pristup svojoj Nightscout stranici pomoću [uloga za autentifikaciju](https://nightscout.github.io/nightscout/security): svoj URL dijelite samo s tokenom `readable`, nikada s tokenom `admin`.

Nightscout `API_SECRET` je glavna lozinka vaše stranice: nemojte je javno dijeliti.

(Nightscout-aaps-settings)=

### Postavke AAPS-a

Od verzije **AAPS** 4.0.2 nema postavki za ono što **AAPS** šalje u Nightscout ili preuzima iz njega:

* **AAPS** šalje sve svoje podatke u Nightscout, uključujući GUK. Ako je Nightscout vaš izvor GUK-a, GUK se ne šalje ponovno.
* **AAPS** iz Nightscouta preuzima samo GUK (kada je Nightscout vaš izvor GUK-a), popis hrane i podatke **Potpune sinkronizacije** (samo ono što je zapisao glavni uređaj s **AAPS-om**). Promjene profila, tretmani i privremeni ciljevi uneseni u Nightscout ne koriste se.

Pojedinosti potražite u odjeljku [Što glavni uređaj preuzima iz Nightscouta](#client-master-control-hardened-mode).

### Dodatne sigurnosne postavke

Redovito ažurirajte telefon, kako je opisano u odjeljku [Sigurnost na prvom mjestu](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Ručno postavljanje Nightscouta

Pretpostavlja se da već imate Nightscout stranicu. Ako nemate, posjetite stranicu [Nightscout](http://nightscout.github.io/nightscout/new_user/) za potpune upute o postavljanju. Upute u nastavku su postavke koje također morate dodati na svoju Nightscout stranicu. Vaša Nightscout stranica mora biti barem verzije 15.0.9 (za **AAPS** 4.0.2 i noviji), zato provjerite koristite li [najnoviju verziju](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), inače ćete dobiti poruku o pogrešci u aplikaciji AAPS.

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