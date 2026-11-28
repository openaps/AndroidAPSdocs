# Automation

```{contents} In this page
:backlinks: entry
:depth: 2
```

## What is an Automation?

"**Automation**" is a feature which can automate tasks in AAPS.

Automation performs specific actions based on one or more conditions or triggers. Triggers can include irregular events like low or high blood glucose (BG) levels, or a set amount of negative insulin on board (IOB). Automations can also handle recurring events, such as meals or exercise at certain times of day, or when the user is within a specific distance of a GPS location or a Wi-Fi SSID area. Automation can execute AAPS settings backups based on a schedule or on every Pod change.

Automaatiosääntöjä luodaan ja muokataan **Automaatio**-näkymässä (**Hallinta → Automaatio**). Each rule is defined by two properties:

- One or more conditions or 'triggers' that start an action.

    Think of a certain time schedule, an event or properties value in AAPS

- One or more actions to perform.

    Such as an alarm or setting a profile percentage or exporting the AAPS settings on Pod change.


There are a wide range of Automation options, and users are encouraged to study these within the AAPS app, in the Automation section. You can also search the AAPS user groups on [**Facebook**](https://www.facebook.com/groups/AndroidAPSUsers) and [**Discord**](https://discord.gg/4fQUWHZ4Mw) for Automation examples from other users.

## How Automation can help

1. **Automate recurring tasks:** Automatically executing programmed actions without user interaction.

1. **Decreasing decision fatigue:** The primary benefit of **Automations** is to relieve the user from the burden of having to make manual interventions in **AAPS**. [Research](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6286423/#ref4) estimates that an average of 180 additional daily decisions have to be made by those living with Type 1 diabetes. **Automations** can lessen the mental load, freeing up the user’s mental energy for other aspects of life.

1. **Potentially improving glycemic control:** for example, **Automations** can help ensure **Temp Targets** are always set when needed, even during busy schedules or periods of forgetfulness. For example, if a child with diabetes has sports scheduled at school on Tuesdays at 10am and Thursdays at 2pm and requires a high Temp Target ('TT') actioned 30 minutes before the sports activity, the **Temp Target** can be enabled by way of an **Automation**.

1. **Enabling AAPS to be highly customized** to be more or less aggressive in specific situations, according to a user's preference. For example, triggering a temporary reduced **Profile** % for a set period of time if negative **IOB** develops in the middle of the night, indicating that the existing **Profile** may be too strong.

The example below illustrates how an **Automation** can enable steps to be eliminated.

Käyttäjä liikkuu joka aamu klo 6: hänen on muistettava asettaa AAPS:ssä käsin tilapäinen tavoite ”Aktiivisuus” klo 5 ennen liikuntaa.

![Manual actions without automation](../images/Automations/automation_concept_manual.png)

Käyttäjä on asettanut **automaation** käynnistämään klo 5 tilapäisen tavoitteen ”Aktiivisuus”, jotta hänen **verensokerinsa** ja **IOB**:nsa ovat sopivat klo 6 alkavaa liikuntaa varten:

![Actions done by an automation](../images/Automations/automation_concept_automated.png)

## Key considerations before starting with Automations

1. Before setting up certain Automations, you should have reasonable **BG** control with **AAPS**. Automations should not be used to compensate for sub-optimal basal, **ISF** or **CR** settings (discussed further below). Avoid setting an automated **Profile switch** to compensate for **BG** rises due to _e.g._ food, these are better dealt with via other strategies (SMBs etc).

1. As with any technology, **CGMs**, **Pumps** and phones can malfunction: Technical issues or sensor errors can disrupt the **Automation** actions, and manual intervention may be needed.

1. **Requirements for Automations are likely to change as routines change**. When changing between work/school/holiday periods, set a reminder in your calendar to review which **Automations** are currently active (they are easy to activate and de-activate). For example, if you go on holiday, and no longer need an Automation set up for school sports or daily exercise, or need to adjust the timings.

1. **Automations** may conflict with each other, and it is good to review any new **Automation(s)** setting carefully in a safe environment, and understand why an **Automation** may or may not have triggered in the way you expect.

1. If using Autosens, try to use **Temp Targets** instead of **Profile Switches**. **Temp Targets** do not reset Autosens back to 0. **Profile Switches** reset Autosens.

1. Most **Automations** should only be set for a **limited time duration**, after which **AAPS** can re-evaluate and repeat the **Automation**, if necessary, and if the condition is still met. For example, "start temp target of 7.0 mmol/L for 30 min" or "start **Profile** 110% for 10 min" _and_ "start temp target of 5.0 mmol/L for 10 min". Using **Automations** to create permanent changes (e.g. to stronger %profile) risks hypoglycemia.

## When can I start using Automation?

**Automations** can be started in **objective 10**.

## Where are Automations located in AAPS?

Avaa päänäkymän alareunan navigoinnista **Hallinta** ja valitse **Automaatio**.

## How can I set up an Automation?

To set up an **Automation**, press the **+** button on the Automation screen to create a ‘rule’:

![Automation create](../images/Automations/automation_create.png)

* give your ‘rule’ a title (Task name);
* paina **Ehto**-kohdan alla ”**MUOKKAA**”. Valitse **Ehto**-näkymässä, miten laukaisimet yhdistetään (**Ja**, **Tai**, **Poissulkeva tai**), ja paina ”**Lisää laukaisin**”:

![Automation condition](../images/Automations/automation_trigger_editor.png)

* add at least one trigger:

![Automation triggers](../images/Automations/automation_triggers.png)

* paina **Toiminto**-kohdan alla ”**LISÄÄ**” ja valitse yksi toiminto:

![Automation actions](../images/Automations/automation_actions.png)

* tallenna sääntö **Tallenna**-painikkeella ja varmista, että säännön nimen vasemmalla puolella oleva valintaruutu on valittuna, jotta **automaatio** on käytössä:

![Automation activated](../images/Automations/automation_rule_activated.png)

To deactivate an **Automation** rule, untick the box left of the name of the **Automation**. The example below shows an **Automation** as either activated (‘ticked') or deactivated (‘unticked’):

![Automation rules switched on and off](../images/Automations/automation_rule_activated_deactivated.png)


Kun määrität **automaatiota**, voit ensin testata sitä valitsemalla kohdassa ”Toiminnot” vaihtoehdon ”Ilmoitus”. This triggers **AAPS** to first display a notification rather than actually automating an action. Kun olet varma, että ilmoitus tulee oikeaan aikaan ja oikeilla ehdoilla, voit päivittää **automaatiosäännön** niin, että ”Ilmoitus” korvataan varsinaisella toiminnolla.

![Alert actions](../images/Automations/automation_alert_actions.png)

```{admonition} Important note
:class: note

**Automations** are still active when the Loop is disabled!
```


## When rules are checked

**AAPS** checks all **Automation** rules each time a new glucose reading has been processed, so rules are evaluated at the pace of your CGM, also while the phone screen is off. Rules are also checked when the phone starts charging, when the network or location changes, and when a Bluetooth device connects. Only one check runs at a time, so a rule whose actions take a while (for example a pump command) cannot be executed twice.

## Safety limits

There are safety limits set for **Automations**:

* A **Temp Target** set by an **Automation** has to be between 72 and 180 mg/dL (or 4 and 10 mmol/L).
* The **Profile Percentage** has to be between 50% and 130%.
* There is a 5 minute time limit between executions of **Automation** (and first execution).

## Correct use of negative values

```{admonition} Warning
:class: warning

Please be careful when selecting a negative value in **Automation**
```

Ole varovainen, kun valitset **automaatioiden** ehdossa ”negatiivisen arvon”, esimerkiksi ehdolla ”on pienempi kuin”. For example:

![Comparison operators](../images/Automations/automation_comparison_operators.png)

**Esimerkki 1:** Ehto **”on pienempi kuin”** ”-0,1 mmol/L” (tai ”-2 mg/dL”):

Trigger an **Automation** for any number which is **strictly less than** -0.1 (-2). This includes numbers like -0.2, -0.3, -0.4 (-4, -6, -8) and so on. Remember that -0.1 (-2) itself **is not** included in this condition. (Ehto ”on yhtä suuri tai pienempi kuin -0,1 mmol/L (-2 mg/dL)” _sisältäisi_ arvon -0,1 mmol/L tai -2 mg/dL).

**Esimerkki 2:** Ehto ”on suurempi kuin” -0,1 mmol/L (-2 mg/dL):

Trigger an **Automation** for any number which is **greater than** -0.1mmol/L (-2mg/dL). This includes numbers like 0, 0.2, 0.4mmol/L, (0, 4, 8mg/dL) and any other positive number.

It is important to carefully consider the exact intention of your **Automation** when choosing these conditions and values.

(automations-automation-triggers)=
## Automaation laukaisimet

![Automaation laukaisimet](../images/Automations/automation_triggers.png)

Scroll down to see the rest of the list:

![Automation Triggers, continued](../images/Automations/automation_trigger_picker_2.png)

There are various ‘Triggers’ that can be selected by the user. Triggers are the conditions that must be met in order for the automation to execute. The list below is non-exhaustive:

**Trigger:** connect conditions

**Options:**

Several conditions can be linked with
* “Ja”
* “Tai”
* “Poissulkeva tai” (tarkoittaa, että toiminto tai toiminnot suoritetaan, jos yksi – ja vain yksi – ehdoista täyttyy)

**Trigger:** time vs. recurring time

**Options:**

* time = single time event
* recurring time = something that happens regularly (i.e. once a week, every working day etc.)

**Trigger:** location

**Options:**

* in [Settings > Automation](#preferences-maintenance-settings), the user can select their required location service.

**Trigger:** location service

**Options:**

* Käytä passiivista sijaintia: **AAPS** hakee sijainnin vain, kun muut sovellukset pyytävät sitä.
* Käytä verkkosijaintia: Wi-Fi-verkkosi sijainti.
* Käytä GPS-sijaintia (Huomio! This can cause excessive battery drain!)

**Triggers** : pump and sensor data

* Cannula age trigger: Available for all pumps
* Insulin age trigger: Available for supported pumps
* Battery age trigger: Available for supported pumps
* Sensor age trigger: always available
* Pod Activation trigger: Available for patch pumps

Note that for all age related triggers the equal comparison is unlikely to trigger, so in that case two triggers are required to create a range

* Reservoir level trigger: Available for all pumps, comparison "NOT\_AVAILABLE" is not working for this trigger as the value is always filled in **AAPS**
* Pumpun pariston varaus -laukaisin: käytettävissä tuetuissa pumpuissa. Vertailu ”NOT\_AVAILABLE” ei toimi tässä laukaisimessa, koska arvo on **AAPS**:ssä aina täytetty

(automations-automation-action)=
## Action

![Automaation toiminnot](../images/Automations/automation_actions.png)

Scroll down to see the rest of the list:

![Automation Actions, continued](../images/Automations/automation_action_picker_2.png)

**Toiminnot:** aloita **tilapäinen tavoite**

**Options:**

* **BG** must be between 72 mg/dL and 180 mg/dL (4 mmol/L and 10 mmol/L)
* **TT** toimii vain, jos aiempaa tilapäistä tavoitetta ei ole — **AAPS** lisää sääntöön tämän automaattisesti rivinä ”**Esiehdot: Temp target not exists**”

**Toiminnot:** lopeta **tilapäinen tavoite**

**Options:**

none

**Toiminnot:** **Profiilin prosenttiosuus**

**Options:**

* **Profile** must be between 50% and 130%
* works only if the previous Percentage is 100%

**Toiminnot:** **Vaihda tasoitus** (**Loop & insuliini** -ryhmässä)

**Options:**

* select the [smoothing method](../CompatibleCgms/SmoothingBloodGlucoseData.md) to switch to. Luettelo on sama kuin kohdassa **Kokoonpano** > **Tasoitus**, ja toiminto tekee täsmälleen saman kuin muutos siellä: uusi menetelmä tallennetaan, synkronoidaan pariksi yhdistettyihin client-laitteisiin, ja verensokeritiedot tasoitetaan heti uudelleen.
* runs only if that smoothing method is not already active — **AAPS** adds this automatically as a "**Preconditions: Smoothing … is not active**" line to the rule. Once the selected smoothing is active, the rule is skipped silently.
* Example: a new sensor is often noisy during its first day. Kaksi **Sensorin ikä** -laukaisimella varustettua sääntöä antavat voimakkaamman suodatuksen sensorin tasaantuessa ja sen jälkeen viiveettömän tasoituksen:
  * **Sensorin ikä** alle 24 h: **Vaihda tasoitus** → **Unscented Kalman Filter**
  * **Sensorin ikä** yli 24 h: **Vaihda tasoitus** → **Keskiarvotasoitus**

**Toiminnot:** **Muistiinpano** (luettelon **Hälytykset**-ryhmässä)

**Options:**

* valitse kirjattava tapahtuma: **Muistiinpano**, **Liikunta**, **Kysymys**, **Tiedote** tai **Kanyylin vaihto**, sekä halutessasi muistiinpano. The name of the action changes to the event you select.
* **Kesto** (kesto): käytetään tapahtumille **Muistiinpano**, **Liikunta** ja **Kanyylin vaihto**. **Kysymys** ja **Tiedote** eivät sisällä kestoa: ne kirjaavat sen sijaan nykyisen verensokerisi.
* **Kanyylin vaihto** nollaa kanyylin iän, aivan kuin olisit kirjannut kanyylin vaihdon käsin. Example: some pumps (like the Combo) record a reservoir change by themselves, but not the site change. Jos vaihdat aina molemmat samalla kertaa, sääntö, jossa **Insuliinin ikä** on alle 1 tunti ja **Kanyylin ikä** yli 24 tuntia, voi kirjata kanyylin vaihdon puolestasi.

![The events of the Note action](../images/Automations/automation_action_careportal_events.png) ![Muistiinpano-toiminto asetettuna tapahtumaan Kanyylin vaihto](../images/Automations/automation_action_careportal_site_change.png)

**Toiminnot:** **Lähetä SMS kaikkiin numeroihin** (**Hälytykset**-ryhmässä)

**Options:**

* enter the text of the message. It is sent to all the phone numbers allowed in the [SMS Communicator](../RemoteFeatures/SMSCommands.md) settings. The SMS Communicator plugin must be enabled.

**Toiminnot:** **Vaihda profiiliksi** (**Profiili**-ryhmässä)

**Options:**

* select the **Profile** to activate. It is activated at 100%, without timeshift. If this profile is already active, the action does nothing.

**Toiminnot:** **Ota SMB käyttöön / poista käytöstä** (**Loop & insuliini** -ryhmässä)

**Options:**

* valitse **Päällä** tai **Pois**. Tämä muuttaa OpenAPS SMB:n asetusta **Ota SMB käyttöön** täsmälleen niin kuin olisit muuttanut sitä **Asetukset**-kohdassa, ja muutos pysyy, kunnes sinä tai jokin toinen sääntö muuttaa sen takaisin.

**Toiminnot:** **Suorita Autotune** (**Loop & insuliini** -ryhmässä)

**Options:**

* select the profile to tune and the number of days: see [Run Autotune with an automation rule](#autotune-run-autotune-with-an-automation-rule).

**Toiminnot:** **Lopeta käsittely** (**Loop & insuliini** -ryhmässä)

**Options:**

* none. While the conditions of a rule with this action are true, **AAPS** does not check the rules below it in the list. As soon as its conditions are false again, the rules below are checked as usual. Add it to a rule that must take priority over the rules below it (see [the order of the Automations](#Automations-the-order-of-the-automations-in-the-list-matters)).

**Toiminnot:** **Suorita tilanne**, **Ota tilanne käyttöön**, **Poista tilanne käytöstä** (**Tilanteet**-ryhmässä)

**Options:**

* valitse [tilanne](Scenes.md), joka ajetaan, otetaan käyttöön tai poistetaan käytöstä.

Kun toiminto on lisätty, oletusarvot on muutettava halutuiksi napsauttamalla ja säätämällä niitä.

![Temp target action values](../images/Automations/automation_action_temp_target_values.png)

(Automations-the-order-of-the-automations-in-the-list-matters)=
## The order of the **Automations** in the list matters
 **AAPS** will automate the rules created in the order of preference, starting from the top of the **Automation** list. For example, if the ‘Low’ **Automation** is the most important **Automation**, above all other rules, then this **Automation** should appear at the top of the user’s **Automation** list as demonstrated below:


![List of automation rules](../images/Automations/automation_rule_list.png)

To reprioritize the **Automation** rules, touch and hold the **=** handle on the right side of the rule. Reorder the **Automations** by moving the rules up or down.

![Reorder automation rules](../images/Automations/automation_rule_reorder.png)

## How to delete Automation rules

To delete an **Automation** rule click on the trash icon.

![Delete automation rules](../images/Automations/automation_rule_delete.png)

## Examples of Automations

Below are examples of **Automations**. Further discussion on **Automations** and how users have individualised their **Automation** can be found in Facebook discussions groups or on Discord. The examples below should not be replicated without the user having a good understanding of how the **Automation** will work.

(automations-low-glucose-temp-target)=
### Low Glucose Temp Target

This **Automation** triggers an automatic **Temp Target** when **BG** falls below a certain threshold — here, when glucose is less than 70 mg/dL, a target of 110 mg/dL is started for 30 minutes:

![Example: low glucose rule](../images/Automations/automation_example_low_glucose_rule.png)

### Lunch Time Temp Target (with ‘Location’)

![Example: lunch rule](../images/Automations/automation_example_lunch_rule.png)

Tämä **automaatio** on luotu käyttäjälle, joka syö lounaansa töissä suunnilleen samaan aikaan joka arkipäivä. Se käynnistyy vain, jos käyttäjä on määritetyssä sijainnissa (”Sijainti”).  So if the user is not at work one day, this **Automation** will not activate.

This **Automation** will set a low **Temp Target** (Eating Soon) at 13:00 to drive BG to 90 mg/dL (or 5 mmol/L) in preparation for lunch.

Laukaisimella ”Sijainti” on nimi, sijainti (napauta **Valitse kartalta** tai käytä nykyistä sijaintiasi) ja säde metreinä. Se laukeaa, kun olet alueen sisällä (tai ulkopuolella):

![Example: lunch rule with location condition](../images/Automations/automation_example_lunch_location_condition.png)

”Ja”-yhdistelyn vuoksi **automaatio** toteutuu vain ”valittuna aikana” ja jos käyttäjä on valitussa sijainnissa.

The **Automation** will not be triggered on any other time at this location or at this time outside the 50-metre radius around the chosen position.

### Wi-Fi SSID Location Automation

Using a Wi-Fi SSID is a good option to trigger an **Automation** while within range of a specific Wi-Fi network (compared with GPS): it is fairly precise, uses less battery, and works in enclosed spaces where GPS and other location services might not be available.

Here is another example of setting up a **Temp Target** for work days only before breakfast (1).


The **Automation** will trigger at 05:30am only on Monday-Friday (2)  
and while being connected to a home Wi-Fi network (3).


It will then set a **Temp Target** of 75 mg/dL for 30 minutes (4). One of the advantages of including the location is that it will not trigger if the user is traveling on vacation, for instance.

![Wi-Fi rule: task name (1), weekday time condition (2) and Wi-Fi SSID condition (3)](../images/Automations/automation_example_wifi_rule.png)

Scroll down to see the action: a **Temp Target** of 75 mg/dL for 30 minutes (4).

![Wi-Fi rule action: Start temp target of 75 mg/dL for 30 minutes (4)](../images/Automations/automation_example_wifi_action.png)

Here is the screenshot detailing the **Automation** triggers:

1) Under the main “AND” (both conditions need to be met to trigger) 1) Recurring time = M,T,W,T,F At 5:30am  
1) Wi-Fi SSID = My_Home_WiFi_Name

![Example: WiFi condition](../images/Automations/automation_example_wifi_condition.png)

(automating-preference-settings-export)=

## Automating Preference Settings Export

### Unattended Exports: scheduled (daily)

Screenshots detailing the Automation triggers:

1) Ehto: Toistuva aika = M,T,W,T,F At 8:00am 1) Toiminto: Asetusten vienti (kirjoita kohtaan ”Teksti hoitoihin” ”Daily”)

![Scheduled exports](../images/Automations/automation_settings_export_daily.png)

Note: Export execution will be logged on Careportal

### Unattended Exports: Pod Activation (patch pump only)

Screenshots detailing the Automation triggers:

1) Ehto: Podin aktivointi 1) Toiminto: Asetusten vienti (kirjoita kohtaan ”Teksti hoitoihin” ”Pod Activation: settings export”)

![Export on Pod activation](../images/Automations/automation_settings_export_pod_activation.png)

Note: Export execution will be logged on Careportal. Note : Automation will not trigger **at all** if you have not done a manual settings export before. See [Settings → Maintenance](#preferences-maintenance-settings) for proper activation of unattended settings export.


## Automation Logs

**AAPS** näyttää viimeisimpien **automaatiotapahtumien** lokin **Automaatio**-näkymän alaosassa sääntöjen alapuolella. Use it to verify that your rules triggered when you expected them to.

In the example below, the **Low glucose temp target** rule (1) (see [Low Glucose Temp Target](#automations-low-glucose-temp-target) above) is enabled. The log (2) shows that at 03:09 PM, glucose fell below 70 mg/dL and the rule triggered:
* toiminto oli ”Aloita tilapäinen tavoite: 110mg/dL@30 min”: **tilapäinen tavoite** 110 mg/dL 30 minuutiksi;
* **OK** at the end means that the action was carried out successfully.

![Automation screen: an enabled rule (1) and its log entry (2)](../images/Automations/automation_example_log.png)

(automations-troubleshooting)=

## Troubleshooting

* Problem: __My automations are not being triggered by AAPS?__

Check that the box left of the **Automation** name is ‘ticked’ to ensure the rule is activated:

![Automation rules switched on and off](../images/Automations/automation_rule_activated_deactivated.png)

* Problem: __My automations are being triggered in the wrong order.__

Check your rule prioritization order as discussed above here.

* Problem: __A condition shows "Unknown trigger … - never true".__

The rule contains a trigger that this version of **AAPS** cannot read, for example after you went back to an older version or imported settings from a newer one. Such a trigger is never true, so the rule does not run. It is kept unchanged, so a newer version can still use it. Edit the rule and replace the trigger, or update **AAPS**.

## Alternatives to Automations

For advanced users, there are other possibilities to automate tasks using IFTTT or a third party Android app called Automate. 
