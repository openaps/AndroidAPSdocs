# How to use Autotune plugin

Autotune plugin is an implementation of OpenAPS autotune algorithm within AAPS. It analyzes your recent AAPS history to suggest adjustments to your basal rates, ISF and carb ratio.

Autotune Plugin is available in AAPS releases since [3.4](#version3400) but is hidden by default.

(autotune-how-autotune-calculates-adjustments)=
## How Autotune calculates adjustments

Autotune looks back over your recent AAPS history — CGM readings, boluses, carbs and temporary basal rates — and works out where your **Profile** (basal rates, ISF, carb ratio) doesn't quite match what actually happened to your BG.

For each 5-minute data point, it compares your **actual BG change** to the change your Profile predicted, and sorts the resulting deviation into one of three buckets:

* deviations that happened with no carbs on board and no insulin activity (used to tune **basal rates**, hour by hour),
* deviations that happened after a bolus/correction with no carbs (used to tune **ISF**), or
* deviations that happened while carbs were absorbing (used to tune **carb ratio**).

It then looks at the pattern of deviations in each bucket (using percentiles rather than a simple average, so a few noisy data points don't skew the result) and proposes a new value for that hour/parameter.

To keep any single run from overcorrecting, each Autotune run only ever moves a value a fraction of the way towards what the data suggests: up to 10% for ISF and carb ratio, and up to 20% for each basal segment. Overall drift is further capped by the **Max autosens ratio** / **Min autosens ratio** settings (see [Other settings](#autotune-other-settings) below) — the same bounds that limit Autosens. This is why Autotune is meant to be run repeatedly (day after day, or nightly) rather than trusted after a single run: results should converge gradually, and a big jump on one run is a sign to double check your data (missed carbs, a bad sensor day, _etc._) rather than to trust it blindly.

Autotune can be run three ways: manually as a one-off from within the plugin (as described below), automatically every night via an [automation rule](#autotune-run-autotune-with-an-automation-rule), or — outside of AAPS entirely — as a standalone command-line tool against exported data, which is how some community guides describe using it without a phone actively running AAPS.

*For the underlying oref0 algorithm in full mathematical detail, see [OpenAPS's Autotune documentation](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autotune.html).*

## Show the Autotune plugin

Create an empty file named `enable_autotune` in the `extra` subfolder of your phone [AAPS directory](#preferences-maintenance-settings).

***NOTE: Ensure you check in the AAPS settings where your AAPS Directory is, and that you placed the file in the correct one. Several users have put the file into the wrong folder.***

![Enable Autotune](../images/Autotune/Autotune_0.png)

Restart **AAPS**. Avaa sitten **valikko** (☰), valitse **Kokoonpano**, sitten **Yleiset**-luokka ja valitse **Autotune**. Kortissa näkyvät sen jälkeen **Asetukset** ja **Avaa lisäosa**:

![Autotune ticked in Configuration > General](../images/v4/Configuration/configuration_general_autotune.png)

## Autotune user interface

Avaa Autotune-näkymä napauttamalla **Autotune**-kortin **Avaa lisäosa**:

![Autotune screen with the profile, the number of days of data and a warning about the selected profile](../images/Autotune/Autotune_1b.png)

- You can select in the Profile dropdown menu the input profile you want to tune (by default your current active profile is selected)
  - Huomautus: aina kun valitset uuden profiilin, aiemmat tulokset poistetaan ja **Tietojen päivien määrä** palautetaan oletusarvoonsa
- Kohdassa **Tietojen päivien määrä** (vanhemmissa versioissa **Tune days**) valitaan, montako päivää laskennassa käytetään profiilisi hienosäätöön. The minimum value is 1 day and the maximum value 30 days. This number should not be too small to get correct iterative and smooth results (above 7 days for each calculation)
  - Huomautus: aina kun muutat **Tietojen päivien määrä** -arvoa, aiemmat tulokset poistetaan
- Last Run is a link that recover your latest valid calculation. If you didn't launch Autotune on current day, or if previous results was removed with a modification of calculation parameter above, then you can recover parameters and results of the latest successful run.
- Warning show you for example some information about selected profile (if you have several IC values or several ISF values)
  - Note: Autotune calculation works with only a single IC and a single ISF value. There is currently no existing Autotune algorithm to tune a circadian IC or circadian ISF. If your input profile  has several values, you can see in warning section the average value taken into account to tune your profile.
- Tarkista lähtöprofiili -painike avaa Profile Viewer -näkymän, jossa voit nopeasti tarkistaa profiilisi (yksiköt, IC, ISF, basaali ja tavoite)
  - Note: Autotune will only tune your IC (single value), ISF (single value) and basal (with circadian variation). Units and target will remain unchanged in output profile.

- ”Suorita Autotune” käynnistää Autotune-laskennan valitulla profiililla ja valitulla datapäivien määrällä
  - Note: Autotune calculation can take a long time. Once launched, you can switch to another view (home, ...) and come back later in Autotune plugin to see results

  ![Autotune Run start](../images/Autotune/Autotune_2b.png)

- Then during the run you will see intermediate results below

  - Note: During run, settings are locked, so you cannot change anymore selected input profile or the number of day. You will have to wait the end of current calculation if you want to launch another run with other parameters.

  ![Autotune during run](../images/Autotune/Autotune_3b.png)

- Kun Autotune-laskenta on valmis, näet tuloksen (hienosäädetty profiili ”Säädetty”) ja sen alla neljä painiketta.

  ![Autotune Result](../images/Autotune/Autotune_4b.png)

- On tärkeää verrata aina syöteprofiilia (sarake ”Profiili”), tulosprofiilia (sarake ”Säädetty”) ja kunkin arvon muutosprosenttia (sarake ”%”).

- For basal rates, you also have the number of "missing days". Puuttuvia päiviä syntyy, kun Autotunella ei ole tarpeeksi ”Basaali”-luokiteltua dataa basaalitason hienosäätöön kyseiselle jaksolle (esimerkiksi jokaisen aterian jälkeen, kun hiilihydraatit imeytyvät). This number should be as low as possible especially when basal is important (for example during the night or at the end of the afternoon)

- ”Vertaa profiileja” -painike avaa profiilien vertailunäkymän. Syöteprofiili on sininen ja tulosprofiili (nimeltään ”Säädetty”) punainen.

  - Note: in the example below input profile has circadian variation for IC and ISF, but output calculated profile has a single value. If it's important for you to get a circadian output profile see [Circadian IC or ISF profile](#autotune-circadian-ic-or-isf-profile) below.

  ![Autotune Compare profiles](../images/Autotune/Autotune_5.png)

- Jos luotat tuloksiin (syöte- ja tulosprofiilin välinen muutosprosentti on pieni), voit napsauttaa ”Aktivoi profiili” -painiketta ja vahvistaa napsauttamalla OK.

  - ”Aktivoi profiili” luo automaattisesti profiililistaasi (**Hallinta → Profiili**) uuden profiilin ”Säädetty”.
  - Jos kohdassa **Hallinta → Profiili** on jo profiili nimeltä ”Säädetty”, tämä profiili päivitetään lasketulla Autotune-profiililla ennen aktivointia

  ![Autotune Activate profile](../images/Autotune/Autotune_6.png)

- Jos mielestäsi ”Säädetty”-profiilia on säädettävä (esimerkiksi jos jotkin muutokset ovat mielestäsi liian suuria), voit napsauttaa ”Kopioi paikalliseksi profiiliksi” -painiketta

  - Kohtaan **Hallinta → Profiili** luodaan uusi profiili, jonka nimessä on etuliite ”Säädetty” sekä ajon päivämäärä ja kellonaika

  ![Autotune Copy to local profile](../images/Autotune/Autotune_7.png)

- Voit sen jälkeen muokata ”Säädetty”-profiilia: avaa **Hallinta** > **Profiili**, pyyhkäise korttiin, jonka nimi on ”Säädetty” ja ajon päivämäärä ja kellonaika, ja napauta **Muokkaa**-painiketta (kynä)

  - the values in the profile will be rounded in the user interface to your pump capabilities

  ![Autotune local profile update](../images/Autotune/Autotune_8.png)

- Jos haluat korvata syöteprofiilisi Autotunen tuloksella, napsauta ”Päivitä lähtöprofiili” -painiketta ja vahvista ponnahdusikkuna valitsemalla OK

  - Huomautus: jos napsautat ”Aktivoi profiili” ”Päivitä lähtöprofiili” -toiminnon jälkeen, aktivoit päivitetyn profiilisi etkä oletusarvoista ”Säädetty”-profiilia.

  ![Autotune Update input profile](../images/Autotune/Autotune_9.png)

- Jos olet päivittänyt syöteprofiilisi, ”Päivitä lähtöprofiili” -painikkeen tilalle tulee ”Palauta lähtöprofiili” -painike (katso kuvakaappaus alla). Näin näet heti, sisältääkö nykyinen syöteprofiilisi kohdassa **Hallinta → Profiili** jo viimeisimmän ajon tuloksen vai ei. You also have the possibility to recover your input profile without autotune result with this button

  ![Autotune Update input profile](../images/Autotune/Autotune_10.png)



## Autotune settings

(autotune-plugin-settings)=

### Autotune plugin settings

  ![Autotune settings in AAPS 4](../images/preferences/settings_autotune.png)

```{admonition} Only DEV
:class: note
**Vaihda profiili automaattisesti** -toiminto on käytettävissä vain Dev/Engineering-tilassa.
```

- **Vaihda profiili automaattisesti** (oletuksena pois): katso alempaa kohta [Autotunen ajaminen automaatiosäännöllä](#autotune-run-autotune-with-an-automation-rule). Jos kytket tämän asetuksen päälle, syöteprofiili päivitetään automaattisesti ”Säädetty”-profiililla ja se aktivoidaan.
  - **Ole varovainen: sinun on varmistettava ja tarkistettava useiden seuraavien päivien ajan, että ”Säädetty”-profiilin päivitys ja aktivointi ilman muutoksia parantaa looppiasi**

- **Luokittele UAM basaaliksi** (oletuksena pois): Tämä asetus on tarkoitettu käyttäjille, jotka käyttävät AAPS:ää syöttämättä lainkaan hiilihydraatteja (Full UAM). It will prevent (when Off) to categorize UAM as basal.
  - Note: if you have at least one hour of Carbs absorption detected during one day, then all data categorized as "UAM" will be categorized as basal, whatever this setting (On or Off)
- **Säätöpäivien oletusmäärä** (oletus 5): Tällä asetuksella voit määrittää oletusarvon. Aina kun valitset Autotune-lisäosassa uuden profiilin, **Tietojen päivien määrä** korvataan tällä oletusarvolla
- **Käytä vuorokausirytmin mukaista IC/ISF:ää** (oletus pois): katso alempaa kohta [Vuorokausivaihteleva IC- tai ISF-profiili](#autotune-circadian-ic-or-isf-profile).

(autotune-other-settings)=
### Other settings

- Autotune also uses Max autosens ratio and Min autosens ratio to limit variation. Näet ja voit säätää näitä arvoja kohdassa [**Asetukset** > **Imeytymisasetukset** > **Lisäasetukset**](../SettingUpAaps/Preferences.md) (**Autosens max** ja **Autosens min**).

  ![Autosens max and Autosens min in the advanced absorption settings](../images/preferences/settings_absorption_advanced.png)



## Advanced feature

(autotune-circadian-ic-or-isf-profile)=

### Circadian IC or ISF profile

- Jos profiilisi IC- ja/tai ISF-arvoissa on suurta vaihtelua ja luotat täysin vuorokausirytmisi ajoitukseen ja vaihteluun, voit ottaa käyttöön asetuksen **Käytä vuorokausirytmin mukaista IC/ISF:ää** (vanhemmissa versioissa ”Apply average result in circadian IC/ISF”)

  - Note that Autotune calculation will always be done with a single value, and circadian variation will not be tuned by Autotune. This setting only apply average variation calculated for IC and/or ISF on your circadian values

- Alla olevassa kuvakaappauksessa näkyy ”Säädetty”-profiili, kun Apply average variation on Off (vasemmalla) ja On (oikealla)

  ![Autotune default screen](../images/Autotune/Autotune_13.png)



### Tune specific days of the week

- Jos napautat **Tietojen päivien määrä** -kentän oikealla puolella olevaa **silmä**-kuvaketta, näet päivien valinnan. You can specify which day of the week should be included in Autotune calculation (in screenshot below you can see an example for "working days" with Saturday and Sunday removed from autotune calculation)
  - Jos Autotune-laskentaan otettujen päivien määrä on pienempi kuin **Tietojen päivien määrä**, näet päivävalitsimen oikealla puolella, montako päivää laskentaan otetaan mukaan (alla olevassa esimerkissä 10 päivää)
  - Tämä asetus antaa hyviä tuloksia vain, jos jäljelle jääviä päiviä ei ole liian vähän (esimerkiksi jos hienosäädät viikonloppupäivien profiilia ja valittuina ovat vain sunnuntai ja lauantai, aseta **Tietojen päivien määrä** vähintään arvoon 21 tai 28, jotta Autotune-laskentaan tulee mukaan 6 tai 8 päivää)

  ![Autotune default screen](../images/Autotune/Autotune_14b.png)

- During Autotune calculation, you can see the progress of the calculations ("Partial result day 1 / 4 tuned" in the example below, with Saturday and Sunday excluded)

  ![Autotune default screen](../images/Autotune/Autotune_15b.png)



(autotune-run-autotune-with-an-automation-rule)=

## Run Autotune with an automation rule

```{admonition} Only DEV
:class: note
**Vaihda profiili automaattisesti** -toiminto on käytettävissä vain Dev/Engineering-tilassa.
```

First step is to define correct trigger for an automation rule with Autotune:

Note: for more information on how to set an automation rule, see [here](../DailyLifeWithAaps/Automations.md).

- You should select Recurring time trigger: only run Autotune once per day, and autotune is designed to be run daily (each new run you shift one day later and quickly profile modification should be tiny)

  ![Autotune default screen](../images/Autotune/Autotune_16.png)

- It's better at the beginning to run Autotune during the day to be able to check results. If you want to run Autotune during the night, you have to select in the trigger 4AM or later to include current day in next Autotune Calculation.

  ![Autotune default screen](../images/Autotune/Autotune_17.png)

- Sen jälkeen voit valita **Suorita Autotune** -toiminnon (ryhmässä **Loop & insuliini**)

  ![Autotune default screen](../images/Autotune/Autotune_18.png)

- You can then adjust the parameters of the action for your run. Uudessa toiminnossa **Valitse säädettävä profiili** näyttää paikallisen profiililistasi ensimmäisen profiilin, **Säätöpäivät** -kenttä on tyhjä ja kaikki päivät ovat valittuina. Valitse säädettävä profiili ja syötä päivien määrä kenttään **Säätöpäivät** (1–30).

  ![Autotune default screen](../images/Autotune/Autotune_19b.png)

- Jos muutaman päivän jälkeen luotat täysin Autotunen tuloksiin ja muutosprosentti on pieni, voit ottaa [Autotunen asetuksissa](#autotune-plugin-settings) käyttöön asetuksen ”**Vaihda profiili automaattisesti**”, jolloin hienosäädetty profiili päivitetään ja aktivoidaan automaattisesti laskennan jälkeen.

Note: if you want to automatically tune profiles for specific days of the week (for example a profile for "Weekend days" and another one for "Working days"), then create one rule for each profile, select the same days in Trigger and in Autotune Action, Tune days must be high enough to be sure tuning will be done with at least 6 or 8 days, and don't forget to select time after 4AM in trigger...

- Alla on esimerkki säännöstä, joka ajetaan jokaisena arkipäivänä (maanantaista perjantaihin) klo 04.00 ja joka säätää profiilia ”Normal” arvolla 14 kentässä **Säätöpäivät**, vain arkipäivät (joten Autotune-laskentaan otetaan mukaan vain 10 päivää).

  ![Autotune default screen](../images/Autotune/Autotune_20b.png)



## Tips and trick's

Autotune works with information existing in your database, so if you just installed AAPS on a new phone, you will have to wait several days before being able to launch Autotune with enough days to get relevant results.

Autotune is just an help, it's important to regularly check if you agree with calculated profile. If you have any doubt, change Autotune settings (for example the number of days) or copy results in local profile and adjust profile before using it.

Always use Autotune several days manually to check results before applying them. And it's only when you fully trust Autotune results, and when variation becomes tiny between previous profile and calculated profile then you start to use Automation (Never before)

- Autotune can work very well for some users and not for others, so **If you don't trust Autotune result, don't use it**

It's also important to analyze Autotune results to understand (or try to understand) why Autotune proposes these modifications

- you can have a whole increase or decrease of the strength of your profile (for example increase of total basal associated to decrease of ISF and IC values). it could be associated to several following days with autosens correction above 100% (more aggressivity required) or below 100% (you are more sensitive)
- Sometimes Autotune proposes a different balance between basal rates and IC/ISF (for ex lower basal and more aggressive IC/ISF)

We advise to not use Autotune in the following cases:

- You don't enter all your carbs
  - If you don't enter carbs correction for hypoglycemia, Autotune will see an unexpected increase of your BG value and will increase your basal rates 4 hours earlier, it could be the opposite of what you need to avoid hypo, especially if it's in the middle of the night. That's why it's important to enter all carbs, especially correction for hypo.
- You have a lot of periods with UAM detected during the day.
  - Do you have entered all your carbs and correctly estimated your Carbs?
  - All UAM periods (except if you enter no carbs during a day and categorized UAM as basal is disabled), all your UAM periods will be categorized as basal, this can increase a lot your basal (much more than necessary)

- Your carbs absorption is very slow: if most of your carbs absorption are calculated with min_5m_carbimpact parameter (you can see these periods with a little orange dot in the top of COB curve), the calculation of COB could be wrong and leads to wrong results.
  - When you practice sport, you are generally more sensitive and your BG doesn't rise a lot, so during or after an exercise, it's usual to see some periods with slow carbs. But if you have too often unexpected slow carb absorption, then you may need a profile adjustment (higher value of IC) or a min_5m_carbimpact a bit too high.
- You have "very bad days", for example stuck several hours in hyperglycemia with a huge amount of insulin to be able to go down within the range, or after a sensor change you have long periods of wrong BG values. If during the past weeks you only have one or 2 "bad days", you can disable manually these days in autotune calculation to exclude them from calculation, and again **check carefully if you can trust the results**
- If the percentage of modification is too important
  - You can try to increase the number of days to get smoother results
