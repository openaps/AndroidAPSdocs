# Tehtävien suorittaminen

**AAPS**:ssä on sarja tehtäviä (**Tehtävät**), jotka on suoritettava. Ne auttavat käyttäjää etenemään yksinkertaisesta open loop -käytöstä hybrid closed loop -käyttöön ja **AAPS**:n kaikkiin toimintoihin. **Tehtävien** suorittamisen tarkoitus on varmistaa, että:

* Configured everything correctly in your **AAPS** setup;
* Learned about the essential features of **AAPS**; and
* A basic understanding of what your system can do, in order to help instill confidence when using **AAPS**.

Kun **AAPS** asennetaan ensimmäistä kertaa, jokainen tehtävä on suoritettava ennen kuin voit siirtyä seuraavaan. New features will gradually be unlocked as progress is made through each **Objective**.

**Objectives 1 to 8** will guide you from configuring **AAPS** on your smartphone to “basic” hybrid closed looping. This will take about 6 weeks to complete. You can proceed up to **Objective 5** using a virtual pump (and using some other method of insulin delivery in the meantime). **Objectives 9 and 10** are designed to test more advanced **AAPS** features with the aim of better control of your diabetes, and will take up to 3 months to complete, possibly longer. Further details on an estimated breakdown of time can be obtained here: [How long will it take?](#preparing-how-long-will-it-take)

**Tehtävissä** etenemisen lisäksi voit tarvittaessa myös poistaa edistymisesi ja [palata aiempaan tehtävään](#CompletingTheObjectives-go-back-in-objectives).

## Backup your settings

```{admonition} Note
:class: note

Exporting your **AAPS** settings is recommended after completing each **Objective**!
```

On erittäin suositeltavaa, että [viet asetuksesi](../Maintenance/ExportImportSettings.md) jokaisen tehtävän suorittamisen jälkeen, jotta et menetä **AAPS**:ssä saavuttamaasi edistymistä. This exporting process creates a **settings file** (.json) which should be backed-up in one or more safe places (e.g. Google Drive, hard disk, email attachment _etc._). This ensures that any progress made in **AAPS** is saved. If your phone is lost or if you accidentally delete your progress, the json file can be re-loaded to **AAPS** by importing a recent settings file. Having a backup **settings file** is also required if a new **AAPS** smartphone is required for any reason (upgrading/lost/broken phone _etc._)

**Asetustiedostoon** tallentuu sekä edistymisesi **tehtävissä** että kaikki **AAPS**-asetuksesi, kuten **maksimibolus** _jne._

**Tehtävät** on aloitettava alusta, jos sinulla ei ole asetuksistasi varmuuskopiota ja **AAPS**-älypuhelimellesi tapahtuu jotain. **Tehtävien** läpikäyminen vie aikaa, ja niiden suorittamista uudelleen esimerkiksi kadonneen älypuhelimen vuoksi kannattaa välttää.

(objectives-objective1)=
## Objective 1: Setting up visualization and monitoring, analyzing basals and ratios

**Objective 1** requires the user to set up their basic technical setup in **AAPS**. No progress can be made until this step has been completed.

- Valitse oikea CGM/FGM kohdassa [Kokoonpano → Verensokerilähde](#Config-Builder-bg-source). See [BG Source](../Getting-Started/CompatiblesCgms.md) for more information.
- Valitse oikea pumppu kohdassa [Kokoonpano → Pumppu](#Config-Builder-pump), jotta pumppusi voi viestiä **AAPS**:n kanssa. Valitse **Virtuaalipumppu**, jos käytät pumppumallia, jolle **AAPS**:ssä ei ole loopin käyttöön sopivaa ajuria, tai jos haluat käydä ensimmäiset **tehtävät** läpi käyttäen insuliinin annosteluun toista järjestelmää. See [insulin pump](../Getting-Started/CompatiblePumps.md) for more information.
- If using Nightscout:
  - Follow instructions in [Nightscout](../SettingUpAaps/Nightscout.md) page to ensure **Nightscout** can receive and display **AAPS** data.
  - Huomaa, että **NSClientV3**:n URL-osoitteen lopussa **_ei saa_ olla ”/api/v1/”** – katso [Asetukset → NSClientV3](#Preferences-nsclient).
- If using Tidepool:
  - Follow instructions in [Tidepool](../SettingUpAaps/Tidepool.md) page to ensure **Tidepool** can receive and display **AAPS** data.

Note: *You may need to wait for the next sensor glucose reading to arrive before **AAPS** will recognize it.*

(objectives-objective2)=
## Tehtävä 2: Opi ohjaamaan AAPS:ää

**Objective 2** requires several ‘tasks’ to be actioned as shown in the screenshot below. Jokainen tehtävä näyttää tilansa (**1**): oranssi ”**Ei vielä suoritettu**” muuttuu muotoon ”**Suoritettu, hienoa!**” heti, kun **AAPS** on rekisteröinyt toiminnon. Napauta tehtävän alla olevaa **Vihje**-painiketta (**2**), niin siihen liittyvä dokumentaatio avautuu, jos jokin toiminto ei ole sinulle vielä tuttu.

![Kuvakaappaus: tehtävä 2](../images/objectives/Objective2_V2_5.png)

Tasks to complete **Objective 2** are:
- Set your **Profile** to 90% for a duration of 10 min.
  - _Vihje_: Napauta päänäkymässä profiilisi nimeä, niin **Profiili**-näkymä avautuu. Käytä sitten **Aktivoi** (▶) -painiketta ja aseta prosenttiosuus ja kesto. More information in [Profile switch & Profile Percentage](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).
  - _Note_: **AAPS** does not accept basal rates below 0.05U/hr. If your **Profile** includes rates 0.05U/hr or lower you will need to create a temporary **Profile** with higher basal rates before completing this task. Switch back to your normal **Profile** after completing this task.
- Simulate "taking a shower" by [disconnecting your pump](#AapsScreens-loop-status) in **AAPS** for a duration of 1h.
  - _Vihje_: paina päänäkymän loop-kuvaketta, niin Loop-valintaikkuna avautuu, ja valitse sitten kesto kohdasta **Irrota pumppu**.
- End "taking a shower" by reconnecting your pump.
  - _Vihje_: paina ”disconnected”-kuvaketta, niin loop-ikkuna avautuu uudelleen, ja valitse **Yhdistä pumppu uudelleen**.
- Set a custom [**Temporary Target**](../DailyLifeWithAaps/TempTargets.md) with a duration of 10 min.
  - _Vihje_: paina päänäkymän tavoitealuetta, niin tilapäisen tavoitteen näkymä avautuu.
- Display the **Loop** plugin's content.
  - _Vihje_: avaa **Kokoonpano → Loop** ja napauta ”**Avaa lisäosa**”.
- Use scroll or zoom on the BG chart to look at larger or smaller time frames.


(objectives-objective3)=
## Tehtävä 3: Osoita tietosi

**Objective 3** requires the user to pass a multiple-choice exam which is designed to test your **AAPS** knowledge.

Some users find **Objective 3** to be the most difficult objective to complete. Please read the **AAPS** documents in conjunction with the questions. If you are genuinely stuck after researching the **AAPS** documents, please search the [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) or [Discord](https://discord.gg/4fQUWHZ4Mw) group for "Objective 3" (because it is likely that your question has been asked before - and answered by the group). These groups can provide friendly hints, or redirect you to the relevant part of the **AAPS** documents.

In the meantime :
- To reduce the number of notifications / decisions you are asked to make (temporary basal rates) while in Open Loop, set a wide target range in your **Profile** _e.g._ 90 - 150 mg/dL or 5.0 - 8.5 mmol/L.
- You might want to set a wider upper limit, or even disable Open Loop, at night.

To proceed with **Objective 3**, tap a question row to open it. Please read each question carefully and select your answer(s).

For each question, there may be more than one answer that is correct! If an incorrect answer is selected, the question will be time-locked for 1 hour before you can go back and answer the question again. Be aware that the order of the answers may have changed when you next try to answer, this is to make sure you read them carefully and really understand the validity (or not) of each response.

```{admonition} __What happens if new question(s) are added to an Objective when I update to a newer version of AAPS?__
:class: note
**AAPS**:ään lisätään aika ajoin uusia ominaisuuksia, joiden vuoksi **tehtäviin**, erityisesti **tehtävään 3**, voidaan joutua lisäämään uusi kysymys. As a result, any new question added to **Objective 3** will be marked as “incomplete” because **AAPS** will require you to action this. Älä huoli: koska jokainen **tehtävä** on itsenäinen, **et menetä AAPS:n nykyisiä toimintoja**, kunhan muut **tehtävät** pysyvät suoritettuina.
```

## Tehtävä 4: Aloitus open loopilla

The purpose of **Objective 4** is to recognize how often **AAPS** will evaluate the user's basal rate against glucose levels, and recommend temporary basal rate adjustments. As part of this **Objective**, you will activate open looping for the first time, and will accept 20 proposed temporary basal rate changes, and if required, apply these manually on your pump. You will also observe the impact of [**Temporary Targets**](../DailyLifeWithAaps/TempTargets.md). Jos tilapäisen basaalin asettaminen **AAPS**:ssä ei ole sinulle vielä tuttua, katso pumpun toiminnot **Hallinta**-paneelista ([Minne Actions-välilehti katosi?](#screens-action-tab)).

The minimal time to complete this objective: **7 days**. This is a mandatory wait time. It is not possible to proceed to the next **Objective**, even if all basal rate changes were enacted already.

- Valitse Open Loop painamalla päänäkymän [Loop-kuvaketta](#AapsScreens-loop-status) ja valitsemalla käyttötilaksi **Open Loop**.
- Manually enact at least 20 of the temporary basal rate suggestions over a period of 7 days; key them into your (physical) pump and confirm in AAPS that you have accepted them. Ensure these basal rate adjustments show up in **AAPS** and **Nightscout**.
- Käytä [**tilapäisiä tavoitteita**](../DailyLifeWithAaps/TempTargets.md) tarvittaessa. After treating a hypo, use the predefined "hypo temp target" to prevent the system from overcorrecting upon the bounce back.
- Jos käytät tässä vaiheessa yhä [yksinkertaista tilaa](#preferences-simple-mode), nyt on luultavasti hyvä hetki poistaa se käytöstä.

To reduce the number of proposed basal rate changes while in Open Loop, you can still use the tips described in [**Objective 3**](#objectives-objective3). Lisäksi voit muuttaa suositeltujen basaalimuutosten vähimmäisprosenttia asetuksella ”**Open Loop -tilan pienin muutos**” kohdassa **Asetukset → Loop**. The higher the value, the fewer change notifications you will receive.

![Open Loop minimal request change](../images/objectives/OpenLoop_MinimalRequestChange2.png)

```{admonition} Note
:class: note

You don't need to action each and every system recommendation!
```
(objectives-objective5)=
## Objective 5: Understanding your open loop, including its temp basal recommendations

As part of **Objective 5** you will start to understand how temporary basal recommendations are derived. Tähän kuuluu [basaalin määrityslogiikka](#aaps-screens-how-predictions-become-a-dosing-decision), vaikutuksen analysointi seuraamalla [ennusteviivoja **AAPS**-päänäkymässä](#aaps-screens-prediction-lines) (tai Nightscoutissa) sekä **OpenAPS SMB** -lisäosan näkymässä (**Kokoonpano → APS → Avaa lisäosa**) näkyvien yksityiskohtaisten laskelmien tarkastelu.

Estimated time to complete this objective: **7 days**.

Tässä **tehtävässä** sinun on määritettävä ja asetettava ”Maksimibasaalitaso” (max-basal) -arvosi sivulla [OpenAPS-ominaisuudet](#Open-APS-features-max-u-h-a-temp-basal-can-be-set-to) kuvatulla tavalla. Tämän arvon voi asettaa kohdassa [Asetukset → OpenAPS SMB](#Preferences-openaps-smb-settings). [Yksinkertaisessa tilassa](#preferences-simple-mode) **AAPS** asettaa tämän arvon automaattisesti, eikä sinun tarvitse muuttaa sitä. If you are still using a virtual pump, make sure this safety setting is set in both **AAPS** and your insulin pump.

You might wish to set your [**Profile** BG target](#profile-glucose-targets) higher than usual until you are comfortable with **AAPS**' calculations and settings. You may wish to experiment with adjusting your **BG target** in your **Profile** being in a tighter range (say, 1 or less mmol/L [20 mg/dL or less] wide) and observe the resulting behavior.

![Stop sign](../images/sign_stop.png)

```{admonition} If you have been using a virtual pump, change to a real insulin pump now!
:class: note

If you are open looping with a virtual pump **stop here**. Napauta tämän **tehtävän** lopussa **Tarkista** vasta, kun olet siirtynyt käyttämään ”oikeaa” pumppua, joka annostelee insuliinia.

```

![blank](../images/blank.png)

(objectives-objective6)=
## Objective 6: Starting to close the loop with Low Glucose Suspend

![Warning sign](../images/sign_warning.png)
```{admonition} Closed loop will not correct high **BG** values in **Objective 6** as it is limited to **Low Glucose Suspend** only!
:class: note
You will still need to correct high BG values by yourself (manually with corrections by pump or pen)!
```

As part of **Objective 6** you will close the loop and activate its **Low Glucose Suspend** (LGS) mode while [max IOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) is set to zero. You have to remain in LGS mode for 5 days to complete this **objective**. You should use this time to check if your **Profile** settings are accurate and LGS events are not triggered too often.

Minimal time to complete this objective: **5 days**. This is a mandatory wait time. You cannot proceed to the next **Objective** before this time is up.

It is crucial that your current **Profile** (basal, ISF, IC) have been well tested before you close your loop in **LGS** mode. Incorrect **Profile** settings might force you into hypo situations which have to be treated manually. An accurate **Profile** will help reduce the need for low glucose treatments during the 5 days period.

**If you still observe frequent or severe low glucose episodes consider refining your [insulin type's DIA](#Config-Builder-insulin-dia), basal, ISF and carb ratios.** Please refer to the [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) or [Discord](https://discord.gg/4fQUWHZ4Mw) group which has much discussion on this.


During **Objective 6**, **AAPS** will override the maxIOB setting to zero. **This override will end when moving to Objective 7.**

This means that when you are on **Objective 6**, if sensor glucose levels are dropping, **AAPS** will reduce your basal insulin delivery for you. But, if sensor glucose levels are rising, **AAPS** will increase the basal rate above your **Profile** value only if **basal IOB** is negative as a result of a previous **LGS**. Otherwise, **AAPS** will not increase basal above your current profile value, even if glucose levels are rising. This caution is to avoid hypos as you are learning to use **AAPS**.

**As a consequence, you have to handle high glucose values with manual insulin bolus corrections.**

- If your IOB is negative (see screenshot below) a temporary basal rate (TBR) > 100% can be triggered in **Objective 6**.

![Example negative IOB](../images/objectives/Objective6_negIOB.png)

- Set your target range slightly higher than you usually would aim at, just to be safe and to add a safety buffer.
- Ota käyttöön ”Low Glucose Suspend” -tila painamalla päänäkymän Loop-kuvaketta ja valitsemalla käyttötilaksi **Low Glucose Suspend**.
- Watch active temporary basals by looking at the turquoise basal text on the OVERVIEW screen or the turquoise basal render as part of the OVERVIEW graph.
- You may temporarily experience spikes following treated hypos without being able to increase basals on the rebound.

(objectives-objective7)=
## Objective 7: Tuning the closed loop, raising maxIOB above 0 and gradually lowering BG targets

To complete **Objective 7** you have to close your loop and raise your [maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over). **maxIOB** was zeroed out automatically in **Objective 6**, due to the Low Glucose Suspend mode. This is no longer the case. **AAPS** will start to use your defined maxIOB value to correct high glucose values. [Yksinkertaisessa tilassa](#preferences-simple-mode) **AAPS** asettaa maxIOB-arvon automaattisesti, eikä sinun tarvitse muuttaa sitä.

Minimal time to complete this objective: **1 day**. This is a mandatory wait time. It is not possible to proceed to the next **Objective** until this period of time has expired.

- Valitse **Closed Loop** painamalla päänäkymän [Loop-kuvaketta](#AapsScreens-loop-status) ja valitsemalla käyttötilaksi **Closed Loop**. Stay in **Closed Loop** over a period of 1 day.

- Nosta ”Max IOB SMB:lle” -arvoa (OpenAPS:ssä nimeltään ”max-iob”) vähitellen yli 0:n, kunnes löydät sinulle parhaiten sopivat asetukset.

The default recommendation for this setting is “**average meal bolus + 3x max daily basal**”, where “max daily basal” is the maximum hourly value in any time segment of the day.

![max daily basal](../images/MaxDailyBasal2.png)

This recommendation should be seen as a starting point. If you use this rule but are experiencing AAPS delivering too much insulin as glucose levels rise, you may need to :
* laskettava ”Max IOB SMB:lle” -arvoa;
* review your **Profile** settings, only making one adjustment at a time.

Alternatively, if you are very insulin resistant, raise the **maxIOB** value very cautiously.

Once confident on how much **maxIOB** suits your looping patterns, lower your **BG targets** to your desired level.

(objectives-objective8)=
## Objective 8: Adjust basals and ratios if needed, and then enable Autosens

As part of this **objective**, you will revisit your **Profile**'s performance and will use [Autosens](#Open-APS-features-autosens) functionality as an indicator for wrong settings.

Minimal time to complete this objective: **7 days**. This is a mandatory wait time. It is not possible to proceed to the next **Objective** until this period of time has expired.

Enable [Autosens](../DailyLifeWithAaps/KeyAapsFeatures.md) over a period of 7 days (in [simple mode](#preferences-simple-mode) it is enabled by default) and watch [**Overview**'s graph white line](#AapsScreens-section-g-additional-graphs) showing your insulin sensitivity rising or falling due to exercise or hormones etc. Seuraa **OpenAPS SMB** -lisäosan näkymää (**Kokoonpano → APS → Avaa lisäosa**), josta näet, miten **AAPS** säätää herkkyyttä, basaaleja ja tavoitteita sen mukaisesti.

This is a good time to review your settings for [Sensitivity Detection](#Config-Builder-sensitivity-detection). Voit tarkastella herkkyyttäsi päänäkymän [lisäkuvaajassa](#AapsScreens-section-g-additional-graphs).

Additionally, you can use [Autotune](#autotune-how-autotune-calculates-adjustments) as a one off to check your basals remain accurate or do a traditional basal test.

(objectives-objective9)=
## Objective 9: Enabling additional oref1 features for daytime use, such as super micro bolus (SMB)

In **Objective 9**, you will tackle and use **"Super Micro Bolus (SMB)"** as one core functionality. After working through the mandatory readings you will have a good understanding of what SMBs are, how these work, and why basal is set to zero temporarily after SMBs are given (zero-temping).

Minimal time to complete this objective: **28 days**. This is a mandatory wait time. Seuraavaan tehtävään ei voi siirtyä ennen kuin tämä aika on kulunut.

- The [SMB section in this documentation](#Open-APS-features-super-micro-bolus-smb) and [oref1 coverage in the openAPS docs](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html) are must-reads to understand **SMB** and the concept of **zero-temping**.
- Once done, you can [raise maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) to get **SMBs** working more effectively. maxIOB now includes all **IOB**, not just accumulated basal. This threshold pauses **SMBs** until IOB drops below this value (_e.g._ **maxIOB** is set to 7U and a bolus of 8U is given to cover a meal: SMBs will be paused and not given unless **IOB** drops below 7U). A good start is setting **maxIOB** = **average meal bolus + 3x max daily basal** where "max daily basal" is the maximum hourly value in any time segment of the day. Katso vertailukohdaksi [tehtävä 7](#objectives-objective7).
- Arvioi hiilihydraattiesi imeytymisnopeutta ja harkitse ”min_5m_carbimpact”-parametrin muuttamista kohdassa [Asetukset → Imeytymisasetukset → min_5m_carbimpact](#Preferences-min_5m_carbimpact), jos imeytyminen on mielestäsi liian hidasta tai liian nopeaa.

(objectives-objective10)=
## Tehtävä 10: Automaatio

**Automations** become available when **Objective 10** is started.

Minimal time to complete this objective: **28 days**. This is a mandatory wait time. Seuraavaan tehtävään ei voi siirtyä ennen kuin tämä aika on kulunut.

Read the documentation page [Automation](../DailyLifeWithAaps/Automations.md) first.

Set up the most basic automation rule; for example trigger an Android notification in a few minutes:
- Avaa **Hallinta → Automaatio** ja napauta **+**-painiketta (**Lisää sääntö**).
- Kirjoita **Säännön nimi**, esimerkiksi ”My first automation notification”.
- Napauta kohdassa **Ehto** ”**MUOKKAA**”.
  - Napauta ”**Lisää laukaisin**” ja valitse ”**Aika**”. **AAPS** creates an entry for today at the current time.
  - Change the time so that it triggers in a few minutes.
  - Palaa sääntöön napauttamalla **Tallenna**-kuvaketta (oikeassa yläkulmassa).
- Napauta kohdassa **Toiminto** ”**LISÄÄ**” ja valitse ”**Ilmoitus**”.
  - Enter a message in the action card, for example "My first automation".
- Napauta **Tallenna**-kuvaketta (oikeassa yläkulmassa) ja varmista, että sääntö on **Käytössä**.
- Wait until the time triggers the notification (note that depending on your phone, it can be a few minutes late)

You can then experiment with setting up a more useful **Automation**. The documentation page gives a few examples, and you can search for "Automation" screenshots on the [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) group. There is also a dedicated channel in the [Discord](https://discord.gg/4fQUWHZ4Mw) community.

For example, if you eat the same thing for breakfast at the same time every morning before school/work, you can create an **Automation** such as "before-breakfast-target" to set a slightly lower **Temporary Target** 30 minutes before having breakfast. Tällöin ehtoosi kuuluu todennäköisesti ”Toistuva aika”, jossa valitaan tietyt viikonpäivät (maanantai, tiistai, keskiviikko, torstai, perjantai) ja tietty kellonaika (6.30). Toimintona on ”Aloita tilapäinen tavoite”, jossa tavoitearvo on tavallista matalampi ja kesto 30 minuuttia.

## Kun kaikki tehtävät on suoritettu

Kun olet suorittanut kaikki **tehtävät**, luettelossa näkyy jokaisen kohdalla valintamerkki ja suorituspäivä. **Tehtävät**-kohta katoaa alanavigoinnista; voit silti avata luettelon kohdasta **Kokoonpano → Rajoitukset → Tehtävät → Avaa lisäosa**.

![Kaikki tehtävät suoritettu](../images/objectives/objectives_completed.png)

Paina tehtävän alla olevaa ”**Näytä lisää**”, niin näet sen tehtävät uudelleen:

![Suoritetun tehtävän tiedot](../images/objectives/objective_1_details.png)

(CompletingTheObjectives-go-back-in-objectives)=
## Paluu aiempiin tehtäviin

Jos haluat jostain syystä palata aiempiin **tehtäviin**, avaa suoritettu **tehtävä** ”**Näytä lisää**”-painikkeella ja napauta ”**Nollaa suoritettu tila**”:

![Paluu aiempiin tehtäviin](../images/objectives/Objective_ClearFinished.png)

Samalla tavalla **tehtävän**, jota parhaillaan suoritat, voi aloittaa alusta valitsemalla ”**Nollaa aloitettu tila**”.
