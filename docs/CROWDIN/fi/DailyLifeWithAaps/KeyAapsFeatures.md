# Key AAPS features

## Loopin käyttötila

Loopin tila näkyy päänäkymässä yhtenä alla olevista kuvakkeista.

**AAPS** offers several loop modes, such as Closed Loop (1), Low Glucose Suspend (LGS - 2) and Open Loop (3).

Katso kohdasta [AAPS:n näkymät > Päänäkymä > Loopin tila](#AapsScreens-loop-status), miten loop-tila valitaan ja mitä kuvan muut kuvakkeet (4–6) tarkoittavat.

![Loop status](../images/main/main_loop_status.png)

(KeyAapsFeatures-OpenLoop)=

### Open Loop

**AAPS** continuously evaluates all available data (IOB, COB, BG...) and makes treatment suggestions (temporary basal rates) on how to adjust your therapy if necessary.

The suggestions will not be executed automatically (as in closed loop). The suggestions have to be enacted by the user manually into the pump (if using virtual pump) or by using a button if **AAPS** is connected to a real pump.

Kun **AAPS**:llä on ehdotus, päänäkymän alareunan navigointiin ilmestyy **Loop**-kohta, jossa on vihreä piste. Paina sitä, niin näet ehdotuksen (”Hyväksy uusi tilapäinen basaali”) tason, keston ja perustelun. Toteuta ehdotus painamalla **Suorita**:

![Open loop suggestion with the Perform button](../images/screens/loop_tab.png)

A suggestion is only valid for a few minutes. Jos se on yli noin 9 minuuttia vanha tai jos loop on sillä välin keskeytetty tai pumppu irrotettu, **AAPS** hylkää sen eikä pumppuun lähetetä mitään (*”Tämä ehdotus on liian vanha. Pumppuun ei lähetetty mitään. Odota seuraavaa.”*). Wait for the next suggestion.

This option is for getting to know how **AAPS** works or if you are using an unsupported pump. Olet Open Loop -tilassa riippumatta siitä, mitä tässä valitset, kunnes **[tehtävä 5](#objectives-objective5)** on suoritettu.

(KeyAapsFeatures-LGS)=

### Low Glucose Suspend (LGS)

In this mode, [maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) is set to zero.

This means that if blood glucose is dropping, **AAPS** can reduce the basal for you. But if blood glucose is rising, no automatic correction will be made. Your basal rates will remain the same as defined in your current **Profile**. Only if IOB is negative (from a previous Low Glucose Suspend) additional insulin will be given to lower **BG**.

Tämä tila on käytettävissä tehtävästä **[6](#objectives-objective6)** alkaen.

Sen lisäksi, että voit valita tämän tilan itse, **AAPS** voi myös vaihtaa siihen itse: kun suoritat tehtävää **[6](#objectives-objective6)** ja aina kun se havaitsee päällekkäisiä verensokerilukemia (katso [verensokerin varoitusmerkki](#aaps-screens-bg-warning-sign)).

(KeyAapsFeatures-ClosedLoop)=

### Closed Loop

**AAPS** continuously evaluates all available data (IOB, COB, BG...) and automatically adjusts the treatment if necessary (*i.e.* without further intervention by you) to reach the set [target range or value](#profile-glucose-targets) (bolus delivery, temporary basal rate, insulin switch-off to avoid hypo etc.).

The Closed Loop works within numerous safety limits, which can be set individually.

Closed Loop on mahdollinen vain, jos olet tehtävässä **[7](#objectives-objective7)** tai pidemmällä ja käytät tuettua pumppua.

(autosens)= (Open-APS-features-autosens)=

## Autosens

- Autosens is an algorithm which looks at blood glucose deviations (positive/negative/neutral).
- It will try and figure out how sensitive/resistant you are based on these deviations.
- The oref implementation in **OpenAPS** runs off a combination of 24 and 8 hours worth of data. It uses either one which is more sensitive.
- If users have come from oref1 they will probably notice the system may be less dynamic to changes, due to the varying of either 24 or 8 hours of sensitivity.
- Changing a cannula or changing a profile will reset Autosens ratio back to 100% (a percentual profile switch with duration won't reset autosens).
- Autosens adjusts your basal and ISF (i.e.: mimicking what a Profile shift does).
- If continuously eating carbs over an extended period, Autosens will be less effective during that period as carbs are excluded from **BG** delta calculations.
- The deviations are converted into a **sensitivity ratio** (a percentage): a ratio below 100% means AAPS thinks you're more sensitive to insulin than your **Profile** assumes (so it lowers effective basal and raises the ISF value), while a ratio above 100% means you're more resistant (so it raises basal and lowers the ISF value).
- By default this ratio is kept between 0.7 (70%, more sensitive) and 1.2 (120%, more resistant), so a run of unusual data can't push your dosing too far from your **Profile**. These bounds can be adjusted in Sensitivity Detection's advanced settings.
- Autosens and [Autotune](../AdvancedOptions/Autotune.md) address the same underlying problem on different timescales: Autosens nudges your *live* dosing minute-to-minute based on the last 8-24h, while Autotune slowly rewrites your *Profile* itself based on weeks of history. Running both is normal and expected — they complement rather than duplicate each other.

*For the full technical treatment of the autosens algorithm, see [OpenAPS's Autosens documentation](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autosens.html).*

(Open-APS-features-super-micro-bolus-smb)=

## Super Micro Bolus (SMB)

**SMB**, the shortform of **Super micro bolus**, is an OpenAPS feature introduced from 2018 onwards, within the Oref1 algorithm. In contrast to **AMA**, **SMB** does not use temporary basal rates to control glucose levels, but mainly **small super micro boluses**. In situations where **AMA** would add 1.0 IU insulin using a temporary basal rate, **SMB** delivers several super micro boluses in small steps at **5 minute intervals**, e.g. 0.4 IU, 0.3 IU, 0.2 IU and 0.1 IU. At the same time (for safety reasons) the actual basal rate is set to 0 IU/h for a certain period to prevent overdose (**'zero-temping'**). This allows the system to adjust the blood glucose faster than with the temporary basal rate increase in **AMA**.

Thanks to SMB, it may be sufficient for meals containing only "slow" carbs to inform the system of the planned amount of carbohydrate and leave the rest to **AAPS**. However, this may lead to higher postprandial (post-meal) peaks because pre-bolusing isn’t possible. Or you can give, if necessary with pre-bolusing, a **start bolus**, which **only partly** covers the carbohydrates (e.g. 2/3 of the estimated amount) and let **SMB** deliver the rest of the insulin.

![SMBs on the IOB graph](../images/SMBs.png)

SMBs are shown on the [IOB graph](#aaps-screens-iob) with blue triangles. [Press and hold](#aaps-screens-graph-press-and-hold) the graph at a triangle to see how much insulin was delivered, or use the [Treatments history](#aaps-screens-treatments).

**SMB's** features contain some safety mechanisms:

1. **Largest single SMB dose**  
  The largest single SMB dose can only be the smallest value of:
  
        * arvo, joka vastaa nykyistä basaalitasoa (autosensin säätämänä) asetuksessa ”Basaalin enimmäisminuutit SMB:n rajoittamiseen” määritetyn ajan, esim. seuraavan 30 minuutin basaalimäärä, tai
        * puolet tällä hetkellä tarvittavasta insuliinimäärästä, tai
        * asetuksissa määritetyn maxIOB-arvosi jäljellä oleva osuus.
      

2. **Low temp basal rates**  
  Low temporary basal rates (called 'low temps') or temporary basal rates at 0 U/h (called 'zero-temps') are activated more in **SMB**. This is by design for safety reasons and has no negative effects if the **Profile** is set correctly. On the main graph, the IOB curve (yellow thin line) is more meaningful than the course of the temporary basal rates.

3. **Un-Announced Meals**  
  Additional calculations to predict the course of glucose, e.g. by **UAM** (un-announced meals). Even without manual carbohydrate input from the user, **UAM** can automatically detect a significant increase in glucose levels due to meals, adrenaline or other influences and try to adjust this with **SMB**. To be on the safe side this also works the other way round and can stop the SMB earlier if an unexpectedly rapid drop in glucose occurs. That's why UAM should always be active at SMB.

SMB doesn't decide on its own that insulin is needed — it draws on the same blended BG predictions (eventual BG, zero-temp, COB, UAM) described in [how AAPS turns predictions into a dosing decision](#aaps-screens-how-predictions-become-a-dosing-decision). SMB and zero-temping are simply the two tools AAPS uses to act on that decision.

**Sinun on täytynyt aloittaa [tehtävä 9](#objectives-objective9), jotta voit käyttää SMB:tä.**

See also [OpenAPS's oref1/SMB documentation](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html#understanding-super-micro-bolus-smb) for the full technical treatment, or [Tim's info on SMB](https://www.diabettech.com/artificial-pancreas/understanding-smb-and-oref1/) for a community write-up.

The settings for OpenAPS SMB are described below.

(Open-APS-features-max-u-h-a-temp-basal-can-be-set-to)=

### Maksimibasaalitaso

This safety setting determines the maximum temporary basal rate the insulin pump may deliver. It is also known as **max-basal**.

The value is measured in units per hour (U/h). It is advised to set this to something sensible. A good recommendation for setting this parameter is:

**MAX-BASAL = HIGHEST BASAL RATE x 4**

For example, if the highest basal rate in your profile was 0.5 U/h you could multiply that by 4 to get a value of 2 U/h.

**AAPS** limits this value as a 'hard limit' according to [Settings > Safety > Patient age](#preferences-patient-type). The hard limits are as follows:

- Lapsi: 2
- Nuori: 5
- Aikuinen: 10
- Insuliiniresistentti aikuinen: 12
- Pregnant: 25

*See also [overview of hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits).*

(Open-APS-features-maximum-total-iob-openaps-cant-go-over)=

### Max IOB SMB:lle

This value determines the maximum **Insulin on Board** (basal and bolus IOB) that **AAPS** will remain under while running in closed loop mode. It is also known as **maxIOB**.

If the current IOB (e.g. after a meal bolus) is above the defined value, the loop stops dosing insulin until the IOB limit is below the given value.

A good start for setting this parameter is:

      maxIOB = average mealbolus + 3x max daily basal
    

Be careful and patient when adjusting your **max-IOB**. It is different for everyone and can also depend on the average total daily dose (TDD).

**AAPS** limits this value as a 'hard limit' according to [Settings > Safety > Patient age](#preferences-patient-type). The hard limits are as follows:

- Lapsi: 7
- Nuori: 13
- Aikuinen: 22
- Insuliiniresistentti aikuinen: 30
- Pregnant: 70

*See also [overview of hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits).*

Note : When using **SMB**, the **max-IOB** is calculated differently than in AMA. In **AMA**, maxIOB is a safety-parameter for basal **IOB**, while in SMB-mode, it also includes bolus IOB.

### Käytä dynaamista herkkyyttä

This is the [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) feature. When enabled, new settings become available. Settings are explained on the [DynamicISF](#dyn-isf-preferences) page.

### Käytä Autosensia

This is the [Autosens](#Open-APS-features-autosens) feature. When using DynamicISF, Autosens cannot be used, since they are two different algorithms altering the same variable (sensitivity).

Autosens looks at blood glucose deviations (positive/negative/neutral). It will try and figure out how sensitive/resistant you are based on these deviations and adjust basal rate and ISF based on these deviations.

When enabled, new settings become available.

#### Herkkyys nostaa tavoitetta

If this option is enabled, the sensitivity detection (autosens) can raise the target when sensitivity is detected (below 100%). In this case your target will be raised by the percentage of the detected sensitivity.

Jos tavoitetta muutetaan herkkyyden tunnistuksen vuoksi, se näkyy päänäkymässäsi vihreällä taustalla.

![Target modified by autosens](../images/main/main_target_modified_by_autosens.png)

Tämä asetus on käytettävissä, kun joko ”Käytä dynaamista herkkyyttä” tai ”Käytä Autosensia” on käytössä.

#### Resistenssi laskee tavoitetta

If this option is enabled, the sensitivity detection (autosens) can lower the target when resistance is detected (above 100%). In this case your target will be lowered by the percentage of the detected resistance.

Tämä asetus on käytettävissä, kun joko ”Käytä dynaamista herkkyyttä” tai ”Käytä Autosensia” on käytössä.

### Ota SMB käyttöön

Enable this to use SMB functionality. If disabled, no **SMBs** will be given.

When enabled, new settings become available.

(Open-APS-features-enable-smb-with-high-temp-targets)=

#### Ota SMB käyttöön korkealla tilapäisellä tavoitteella

Jos tämä asetus on käytössä, **SMB**-boluksia annetaan edelleen, vaikka käyttäjä olisi valinnut korkean **tilapäisen tavoitteen** (korkea tarkoittaa 100 mg/dL tai 5,6 mmol/L ja yli, riippumatta **profiilin** tavoitteesta). Use caution when enabling it: **SMBs** can become overly aggressive if your settings are not well tuned or if your **Profile** is subject to frequent variation (for example, with children).

Kun tämä asetus ei ole käytössä, korkea **tilapäinen tavoite** poistaa **SMB**:t käytöstä. Jos tämä asetus ei esimerkiksi ole käytössä, **SMB**:t voi poistaa käytöstä asettamalla **tilapäisen tavoitteen**, joka on 100 mg/dL tai 5,6 mmol/L tai yli. Tämä asetus poistaa **SMB**:t käytöstä myös riippumatta siitä, mikä muu ehto yrittää ottaa SMB:n käyttöön – lukuun ottamatta matalaa **tilapäistä tavoitetta**, kuten **Ateria pian** (tai mitä tahansa **tilapäistä tavoitetta**, joka on 98 mg/dL tai 5,4 mmol/L tai alle), jolloin **SMB**-boluksia voidaan edelleen antaa **verensokerin** ohjaamiseksi kohti tavoitetta.

This setting does not turn **SMB** on by itself. Korkealla tilapäisellä tavoitteella **SMB**:tä annetaan vain, jos jokin muista alla olevista asetuksista (esimerkiksi **Ota SMB aina käyttöön** tai **Ota SMB käyttöön COB:n aikana**) myös sallii sen.

(Open-APS-features-enable-smb-always)=

#### Ota SMB aina käyttöön

If this setting is enabled, SMB is always enabled (independent of COB, temp targets or boluses). If this setting is enabled, the rest of the enable settings below will have no effect. Jos **Ota SMB käyttöön korkealla tilapäisellä tavoitteella** ei kuitenkaan ole käytössä ja korkea tilapäinen tavoite on asetettu, SMB:t eivät ole käytössä.

This setting is only available if **AAPS** detects that you are using a [reliable BG source](#GettingStarted-TrustedBGSource), with advanced filtering. FreeStyle Libre 1 is not considered a reliable source due to the risk of infinitely repeating old BG data in case of sensor failure.

Noisy data could cause **AAPS** to believe BG is rising really fast, resulting in the administration of unnecessary SMBs. For more information about noise and data smoothing, see [here](../CompatibleCgms/SmoothingBloodGlucoseData.md).

#### Ota SMB käyttöön COB:n aikana

If this setting is enabled, SMB is enabled when the COB is greater than 0.

Tämä asetus ei näy, jos ”Ota SMB aina käyttöön” on päällä.

#### Ota SMB käyttöön matalalla tilapäisellä tavoitteella

If this setting is enabled, SMB is enabled when a temp target is set (eating soon, activity, hypo, custom). Jos tämä asetus on käytössä, mutta **Ota SMB käyttöön korkealla tilapäisellä tavoitteella** ei ole käytössä, SMB on käytössä matalalla tilapäisellä tavoitteella (98 mg/dL tai 5,4 mmol/L tai alle), mutta ei korkealla tilapäisellä tavoitteella.

Tämä asetus ei näy, jos ”Ota SMB aina käyttöön” on päällä.

#### Ota SMB käyttöön hiilihydraattien jälkeen

If enabled, SMB is enabled for 6h after carbohydrates are announced, even if COB has reached 0.

For safety reasons, this setting is only available if **AAPS** detects that you are using a reliable BG source. Se ei näy, jos ”Ota SMB aina käyttöön” on päällä.

This setting is only available if **AAPS** detects that you are using a [reliable BG source,](#GettingStarted-TrustedBGSource) with advanced filtering. FreeStyle Libre 1 is not considered a reliable source due to the risk of infinitely repeating old BG data in case of sensor failure.

Noisy data could cause **AAPS** to believe BG is rising really fast, resulting in the administration of unnecessary SMBs. Lisätietoa kohinasta ja tietojen tasoituksesta on [täällä](../CompatibleCgms/SmoothingBloodGlucoseData.md).  
Tämä asetus ei näy, jos ”Ota SMB aina käyttöön” on päällä.

#### SMB-väli

This feature limits the frequency of SMBs. This value determines the minimum time between SMBs. Note that the loop runs every time a glucose value comes in (generally 5 minutes). Subtract 2 minutes to give loop additional time to complete. E.g. if you want SMB to be given every loop run, set this to 3 minutes.

Default value: 3 min.

(Open-APS-features-max-minutes-of-basal-to-limit-smb-to)=

#### Basaalin enimmäisminuutit SMB:n rajoittamiseen

This is an important safety setting. This value determines how much SMB can be given based on the amount of basal insulin in a given time, when it is covered by COBs.

Making this value larger allows the SMB to be more aggressive. You should start with the default value of 30 minutes. After some experience, increase the value in 15 minutes increments and observe the effects over multiple meals.

It is recommended not to set the value higher than 90 minutes, as this would lead to a point where the algorithm might not be able to accommodate a decreasing BG with 0 U/h basal ('zero-temp'). You should also set alarms, especially if you are still testing new settings, which will warn you well before a hypo.

Default value: 30 min.

#### UAM: basaalin enimmäisminuutit SMB:n rajoittamiseen

This setting allows you to adjust the strength of SMB during UAM, when there are no more carbs.

Oletusarvo: sama kuin **Basaalin enimmäisminuutit SMB:n rajoittamiseen**.

Tämä asetus näkyy vain, jos ”Ota SMB käyttöön” ja ”Ota UAM käyttöön” ovat päällä.

(enable-uam)=

### Ota UAM käyttöön

With this option enabled, the SMB algorithm can recognize unannounced meals. This is helpful if you forget to tell **AAPS** about your carbs or estimate your carbs wrong and the amount of entered carbs is wrong or if a meal with lots of fat and protein has a longer duration than expected. Without any carb entry, UAM can recognize fast glucose increase caused by carbs, adrenaline, etc., and tries to adjust it with SMBs. This also works the opposite way: if there is a fast glucose decrease, it can stop SMBs earlier.

**Therefore, UAM should always be activated when using SMB.**

(key-aaps-features-minimal-carbs-required-for-suggestion)=

### Hiilihydraattitarpeen raja

Minimum grams of carbs to display a carbs suggestion alert. Eating of additional carbs will be suggested when the reference design detects that it requires carbs. In this case you will receive a notification which can be snoozed for 5, 15 or 30 minutes.

Carb required notifications can be pushed to Nightscout if wished, in which case an announcement will be shown and broadcast.

Joka tapauksessa tarvittavat hiilihydraatit näytetään päänäkymän COB-osiossa.

![Tarvittavat hiilihydraatit päänäkymässä](../images/main/main_screen_carbs_required.png)

### Lisäasetukset

For the full parameter reference (including settings not covered here), see [OpenAPS's preferences and safety settings documentation](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html).

**Käytä aina lyhyttä keskimääräistä deltaa** Jos otat tämän käyttöön, **AAPS** käyttää verensokerin lyhyen ajan keskimääräistä muutosta (delta) viimeisten 15 minuutin ajalta, mikä on yleensä kolmen viimeisen arvon keskiarvo. This helps **AAPS** to be steadier with noisy data sources like xDrip and Libre.

**Päivän maksimibasaalin turvakerroin** Tämä on tärkeä turvaraja. The default setting (which is unlikely to need adjusting) is 3. This means that **AAPS** will never be allowed to set a temporary basal rate that is more than 3x the highest hourly basal rate programmed in a user’s pump and/or profile. Esimerkki: jos suurin basaalitasosi on 1,0 U/h ja ”Päivän maksimibasaalin turvakerroin” on 3, **AAPS** voi asettaa enintään 3,0 U/h:n tilapäisen basaalitason (= 3 x 1,0 U/h).

Default value: 3 (shouldn’t be changed unless you really need to and know what you are doing)

**Nykyisen basaalin turvakerroin** Tämä on toinen tärkeä turvaraja. The default setting (which is also unlikely to need adjusting) is 4. This means that **AAPS** will never be allowed to set a temporary basal rate that is more than 4x the current hourly basal rate programmed in a user’s pump and/or profile.

Default value: 4 (shouldn’t be changed unless you really need to and know what you are doing)

* * *

(Open-APS-features-auto-isf)=

## Auto ISF

**Auto ISF** is an **experimental** algorithm for advanced users. It is built on OpenAPS SMB and adds rules that make the insulin sensitivity factor (ISF) stronger or weaker depending on how your glucose behaves.

It is a development feature: it can only be switched on in a [dev build](../AdvancedOptions/DevBranch.md) with **Engineering Mode** enabled. Tavallisessa julkaisuversiossa se on pakotetusti pois käytöstä, eikä sitä siksi näytetä kohdassa **Kokoonpano → APS**. [Tehtävien](../SettingUpAaps/CompletingTheObjectives.md) suorittaminen ei avaa sitä käyttöön.

Kun olet valinnut sen, sen **Asetukset**-kohdassa ovat OpenAPS SMB:n asetukset sekä **AutoISF-asetukset** -ryhmä:

- **Ota AutoISF käyttöön**: ottaa ISF:n säädöt käyttöön. Without it, the algorithm behaves like OpenAPS SMB.
- **AutoISF min** and **AutoISF max**: how weak and how strong the ISF is allowed to become, in the same way as the Autosens limits. With the default value 1.0 the effect is switched off.
- **Weights**: each one drives one rule, and the default value 0.0 switches the rule off. 
  - while glucose **accelerates**, ISF is strengthened (more insulin);
  - while glucose **decelerates**, ISF is weakened (less insulin);
  - while glucose is **below target**, ISF is weakened;
  - while glucose is **above target**, ISF is strengthened;
  - a **post-prandial** weight and a **duration** weight act after meals and when glucose stays high for a long time.
- **SMB-annostelusuhde** (minimi, maksimi ja verensokerialue): kuinka suuri osa tarvittavasta insuliinista voidaan annostella SMB:nä.
- **SMB:n enimmäisalueen laajennus**: millä kertoimella SMB:n tavallisen kokorajan ([max minutes of basal](#Open-APS-features-max-minutes-of-basal-to-limit-smb-to), oletuksena 30 minuuttia) saa ylittää. The default value 1 changes nothing; up to 5 is possible. Increase this experimental value slowly and with caution.
- **IOB-rajan prosenttiosuus**: max IOB:n prosenttiosuus, jonka ylittyessä SMB:t poistetaan käytöstä.

    {admonition} Only for experienced users
    :class: danger
    With its default values Auto ISF changes nothing. Every value you raise makes **AAPS** more aggressive. Change one value at a time, in small steps, and watch the result for several days. Be extremely careful with an **AutoISF max** above 2.5.

(Open-APS-features-advanced-meal-assist-ama)=

## Advanced Meal Assist (AMA)

AMA, the short form of "advanced meal assist" is an OpenAPS feature from 2017 (oref0). OpenAPS Advanced Meal Assist (AMA) allows the system to high-temp more quickly after a meal bolus if you enter carbs reliably.

You can find more information in the [OpenAPS documentation](https://newer-docs.readthedocs.io/en/latest/docs/walkthrough/phase-4/advanced-features.html#advanced-meal-assist-or-ama).

### Maksimibasaalitaso (OpenAPS:n ”max-basal”)

This safety setting helps **AAPS** from ever being capable of giving a dangerously high basal rate and limits the temp basal rate to x U/h. It is advised to set this to something sensible. A good recommendation is to take the highest basal rate in your profile and multiply it by 4 and at least 3. For example, if the highest basal rate in your profile is 1.0 U/h you could multiply that by 4 to get a value of 4 U/h and set the 4 as your safety parameter.

You cannot choose any value: For safety reason, there is a 'hard limit', which depends on the patient age. The 'hard limit' for maxIOB is lower in AMA than in SMB. For children, the value is the lowest while for insulin resistant adults, it is the biggest.

The hardcoded parameters in **AAPS** are:

- Lapsi: 2
- Nuori: 5
- Aikuinen: 10
- Insuliiniresistentti aikuinen: 12
- Pregnant: 25

*See also [overview of hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits).*

### Max IOB AMA:lle

This parameter limits the maximum of basal IOB where **AAPS** still works. If the IOB is higher, it stops giving additional basal insulin until the basal IOB is under the limit.

The default value is 2, but you should raise this parameter slowly to see how much it affects you and which value fits best. It is different for everyone and also depends on the average total daily dose (TDD). For safety reason, there is a limit, which depends on the patient age. The 'hard limit' for maxIOB is lower in AMA than in SMB.

- Lapsi: 3
- Nuori: 5
- Aikuinen: 7
- Insuliiniresistentti aikuinen: 12
- Pregnant: 25

*See also [overview of hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits).*

### Käytä Autosensia (AMA)

Here, you can choose, if you want to use the [sensitivity detection](../DailyLifeWithAaps/SensitivityDetectionAndCob.md) autosens or not.

### Autosens säätää tavoitteita

If you have this option enabled, autosens can adjust targets (next to basal and ISF), too. This lets **AAPS** work more 'aggressive' or not. The actual target might be reached faster with this.

### Lisäasetukset

- Normally you do not have to change the settings in this dialog!
- If you want to change them anyway, make sure you understand what you are doing — see the full parameter reference in [OpenAPS's preferences and safety settings documentation](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html).

**Käytä aina lyhyttä keskimääräistä deltaa** Jos otat tämän käyttöön, **AAPS** käyttää verensokerin lyhyen ajan keskimääräistä muutosta (delta) viimeisten 15 minuutin ajalta, mikä on yleensä kolmen viimeisen arvon keskiarvo. This helps **AAPS** to work more steady with noisy data sources like xDrip and Libre.

**Päivän maksimibasaalin turvakerroin** Tämä on tärkeä turvaraja. The default setting (which is unlikely to need adjusting) is 3. This means that **AAPS** will never be allowed to set a temporary basal rate that is more than 3x the highest hourly basal rate programmed in a user’s pump. Esimerkki: jos suurin basaalitasosi on 1,0 U/h ja ”Päivän maksimibasaalin turvakerroin” on 3, **AAPS** voi asettaa enintään 3,0 U/h:n tilapäisen basaalitason (= 3 x 1,0 U/h).

Default value: 3 (shouldn’t be changed unless you really need to and know what you are doing)

**Nykyisen basaalin turvakerroin** Tämä on toinen tärkeä turvaraja. The default setting (which is also unlikely to need adjusting) is 4. This means that **AAPS** will never be allowed to set a temporary basal rate that is more than 4x the current hourly basal rate programmed in a user’s pump.

Default value: 4 (shouldn’t be changed unless you really need to and know what you are doing)

**Boluksen torkun DIA-jakaja** ”Bolus snooze” -toiminto vaikuttaa ateriaboluksen jälkeen. **AAPS** doesn’t set low temporary basal rates after a meal in the period of the DIA divided by the “bolus snooze”-parameter. The default value is 2. That means with a DIA of 5h, the “bolus snooze” would be 5h : 2 = 2.5h long.

Default value: 2

* * *

(Open-APS-features-overview-of-hard-coded-limits)=

## Overview of hard-coded limits

|            | Lapsi | Nuori | Aikuinen | Insuliiniresistentti aikuinen | Pregnant |
| ---------- | ----- | ----- | -------- | ----------------------------- | -------- |
| MAXBOLUS   | 5     | 10    | 17       | 25                            | 60       |
| MINDIA     | 5     | 5     | 5        | 5                             | 5        |
| MAXDIA     | 9     | 9     | 9        | 9                             | 10       |
| MINIC      | 2     | 2     | 2        | 2                             | 0.3      |
| MAXIC      | 100   | 100   | 100      | 100                           | 100      |
| MAXIOB_AMA | 3     | 5     | 7        | 12                            | 25       |
| MAXIOB_SMB | 7     | 13    | 22       | 30                            | 70       |
| MAXBASAL   | 2     | 5     | 10       | 12                            | 25       |