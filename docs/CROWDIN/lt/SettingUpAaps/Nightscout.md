# Nightscout

(Nightscout-security-considerations)=

## Saugumo svarba

Nightscout yra **AAPS** ataskaitų ir stebėjimo serveris: **AAPS** į jį įkelia jūsų duomenis, o jūs arba jus prižiūrintys asmenys juos peržiūrite Nightscout svetainėje arba sekėjo programėlėse. Jame saugomi jūsų medicininiai duomenys, profiliai ir terapijos įrašai, todėl verta pagalvoti, kaip apsaugoti savo Nightscout svetainę.

**AAPS** 4 versijoje nuotolinis valdymas nevyksta per Nightscout svetainę. Terapijos įrašų ar tikslų, įvestų tiesiogiai Nightscout, **AAPS** **netaiko** (žr. [Ką pagrindinis įrenginys ima iš Nightscout](#client-master-control-hardened-mode)). Vietoj to nuotolinės komandos ateina iš susietos **AAPSClient** programėlės – žr. [Pagrindinio įrenginio ↔ kliento valdymas](#client-master-control).

Būkite itin atsargūs, jei Nightscout naudojate kaip AAPS glikemijos duomenų šaltinį.

### Nightscout nustatymai

Viešą prieigą prie savo Nightscout svetainės galite uždrausti naudodami [autentifikavimo vaidmenis](https://nightscout.github.io/nightscout/security): savo URL dalinkitės tik su `readable` prieigos raktu, niekada su `admin` prieigos raktu.

Nightscout `API_SECRET` yra pagrindinis jūsų svetainės slaptažodis: niekam jo viešai neatskleiskite.

(Nightscout-aaps-settings)=

### AAPS nustatymai

Nuo **AAPS** 4.0.2 nėra nustatymų, ką **AAPS** siunčia į Nightscout ar ką iš jo ima:

* **AAPS** įkelia visus savo duomenis į Nightscout, įskaitant KG. Jei Nightscout yra jūsų glikemijos šaltinis, KG dar kartą neįkeliama.
* Iš Nightscout **AAPS** ima tik KG (kai Nightscout yra jūsų glikemijos šaltinis), maisto sąrašą ir **Pilnos sinchronizacijos** duomenis (tik tai, ką įrašė pagrindinis **AAPS** įrenginys). Nightscout įvesti profilio pakeitimai, terapijos įrašai ir laikini tikslai nenaudojami.

Daugiau informacijos žr. [Ką pagrindinis įrenginys ima iš Nightscout](#client-master-control-hardened-mode).

### Tolimesni saugumo nustatymai

Nuolat atnaujinkite savo telefoną, kaip aprašyta skyriuje [Saugumas svarbiausia](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Rankinis Nightscout diegimas

Daroma prielaida, kad jau turite Nightscout svetainę. Jei ne, visas diegimo instrukcijas rasite [Nightscout](http://nightscout.github.io/nightscout/new_user/) puslapyje. Toliau pateikti nustatymai, kuriuos taip pat reikės įrašyti į savo Nightscout svetainę. Jūsų Nightscout svetainė turi būti bent 15.0.9 versijos (**AAPS** 4.0.2 ir naujesnėms versijoms), todėl patikrinkite, ar naudojate [naujausią versiją](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), kitaip AAPS programėlėje matysite klaidos pranešimą.

* [Kintamųjų redagavimas](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Pridėti arba redaguoti kintamuosius taip:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Galima nustatyti įvairius aliarmus [pompos stebėsenai](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring). Ypač rekomenduojamas baterijos % aliarmas: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Išsaugokite pakeitimus. Dabar jūsų Nightscout svetainėje turėtų būti galima rodyti informacines žymas (pills). Kad jos būtų rodomos pagal numatymą, įrašykite jas į `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout informacinės žymos (pills)](../images/nightscout1.png)

## Nightscout kaip mokama SaaS paslauga (Software as a Service)

Kintamuosius nustatykite paslaugos teikėjo žiniatinklio sąsajoje. Jei reikia, kreipkitės į paslaugos teikėjo pagalbos tarnybą.