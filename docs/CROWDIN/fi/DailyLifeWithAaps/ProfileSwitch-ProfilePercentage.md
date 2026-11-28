# Profile switch & Profile Percentage

This section will explain what is a **Profile Switch** and **Profile Percentage**. You can learn how to create a **Profile** in [Your AAPS Profile](#your-aaps-profile-create-and-edit-profiles).

When first embarking on your **AAPS** journey, you will need to create a **Profile**, understand how to action a **Profile Switch** and learn the impact of a **Profile Percentage** within **AAPS**. The features of a **Profile Switch** or **Profile Percentage** can be particularly beneficial for:

- the Menstrual Cycle - a percentage adjustment within a **Profile** can be set up in **Automations** in order to allow **AAPS** to accommodate for different stages of the hormone cycle and with predicted insulin resistance.

- Exercise - a percentage adjustment within a **Profile** can be set up in **Automations** for exercise in order to reduce basal intake.

- Night or pattern shift workers - a time shift in **Profile** can be set up for pattern shift workers by altering the number of hours in the **Profile** to how much later/earlier the user will go to bed or wake up.

Why use a **Profile Percentage** rather than a temporary basal adjustment? To be more effective in its application a **Profile Percentage** applies a proportionate reduction or increase across: basal, ISF and I:C. This ensures a balanced approach is calculated by **AAPS** when administering the user’s insulin intake. Little benefit can be gained in a user’s **Profile** in **AAPS** by a basal reduction if the algorithm continues to deliver the same ratios for ISF and I:C.

(ProfileSwitch-change-percentage)=

## Profiilin prosenttiosuuden muuttaminen päänäkymästä

You need at least one saved **Profile**. A **Profile Percentage** is always applied through a **Profile Switch**: you activate a **Profile** again, this time with a percentage.

```{admonition} Coming from AAPS 3? :class: note A long press on the profile name no longer opens the profile switch dialog. **Tap** the profile name, then tap the round **▶** button at the bottom right: it opens the same settings (percentage, duration, Activity temp target).

    <br />1. **Napauta profiilin nimeä** päänäkymässä (tähtikuvakkeen vieressä). [Profiili-näkymä](#ProfileSwitch-manage-v4) avautuu käytössä olevan **profiilin** kortin kohdalta, ja kortissa on merkintä **AKTIIVINEN**.
    
       ![Napauta profiilin nimeä päänäkymässä avataksesi Profile-näkymän](../images/v4/Profiles/ProfileSwitch2.png)
    
    2. Jos haluat pitää saman **profiilin**, jätä **AKTIIVINEN**-kortti valituksi. To change **Profile** at the same time, swipe to another card.
    3. Napauta oikeassa alakulmassa olevaa pyöreää **▶**-painiketta (**Aktivoi**). **Aktivoi**-näkymä avautuu.
    4. Aseta **Prosenttiosuus** painikkeilla **−** / **+** (5 %:n askelin) tai kirjoita se (30–250 %). The field always starts at **100 %**: it does not show the percentage that is running now. For example, enter **80** for 20 % less insulin, or **120** for 20 % more.
    5. Aseta **Kesto** minuutteina:
       * **0** pitää uuden prosenttiosuuden voimassa, kunnes teet seuraavan **profiilin vaihdon**;
       * mikä tahansa muu arvo päättää vaihdon tämän ajan kuluttua, ja **AAPS** palaa **profiiliin**, joka oli käytössä ennen vaihtoa.
    
       ![The Activate screen set to 80 % for 60 minutes](../images/v4/Profiles/profile_activate_percentage.png)
    
    6. Napauta näkymän alareunassa **▶ Aktivoi**. Tarkista yhteenveto **Profiilin vaihto** -valintaikkunassa ja napauta **OK**.
    
       ![The confirmation dialog — profile, percentage and duration](../images/v4/Profiles/profile_activate_confirm.png)
    
    Back on the main screen, the profile name shows the percentage and the remaining time, for example *Normal (80%) (59')*, and turns yellow while a switch with a duration is running. A star marks the switch on the glucose graph. Katso [päänäkymä](#aaps-screens-profile--target).
    
    ![Päänäkymä, kun 80 %:n profiilin vaihto on käynnissä](../images/v4/Profiles/profile_switch_running.png)
    
    Jos haluat **palata 100 %:iin** ennen kuin kesto päättyy, toista vaiheet ja pidä **Prosenttiosuus**-arvona 100 ja **Kesto**-arvona 0.
    
    ```{admonition} Prosenttiosuudet yhdellä napautuksella
    :class: tip
    Jos käytät usein samaa prosenttiosuutta (urheilu, sairaus), lisää [profiilin pikakuvake](#profile-shortcuts) pikatoimintopalkkiin tai luo [tilanne](Scenes.md). Both apply a profile with a preset percentage and duration in one tap.
    

(ProfileSwitch-manage-v4)=

## Managing and activating profiles (Manage → Profile)

**AAPS** v4:ssä profiileja hallitaan ja aktivoidaan **Hallinta**-näkymästä (alanavigointi) → **Profiili** (*“Hallitse ja aktivoi profiileja”*).

The Profile screen shows your profiles as a **swipeable card carousel**. Käytössä olevan profiilin kortissa on merkintä **AKTIIVINEN**, ja siinä näkyy profiilin päivän kokonaisbasaali (esim. *∑ 30.15 U*). Valitun kortin alla näet profiilin tiedot – **Insuliini**-tyypin sekä **IC**-, **ISF**-, **basaali**- ja **tavoite**-aikataulut kuvaajineen.

Kun tilapäinen vaihto on käynnissä, **AKTIIVINEN**-kortissa näkyy sen prosenttiosuus ja ajansiirto sekä jäljellä oleva aika, esimerkiksi *110% +2 h · 2 h 40 min*, edistymispalkin yläpuolella. Both are refreshed every 30 seconds. The details below then have two columns: the values of the profile in blue, and the values in use with the percentage in red.

![The Profile screen — profile carousel, details and action bar](../images/v4/Profiles/profile_manage.png)

Alareunan painikkeet koskevat **valittua** profiilia: **➕ Lisää**, **✏️ Muokkaa**, **⧉ Kloonaa** ja **Poista**, sekä oikealla oleva pyöreä **▶ Aktivoi** -painike. For how to fill in the four schedules in the editor (IC / ISF / BAS / TARG), see [Create and edit Profiles](#your-aaps-profile-create-and-edit-profiles).

**⧉ Clone** uses the two-squares icon often used for *copy*, but there is nothing to paste: it makes the duplicate in one step. Confirm *Clone profile "Normal"?* and a new profile named *Normal copy* is added at the end of the carousel and selected, ready for **✏️ Edit** (where you can also rename it). This is not the same as cloning a past **Profile Switch** from the Treatments history, which creates a new profile *with the percentage and time shift applied*. See [Keep a profile switch for later use](#ProfileSwitch-keep-for-later).

(ProfileSwitch-read-only-mode)= **Näkyykö vain ▶ Aktivoi -painike?** Asetuksesi on suojattu, joten näkymä avautuu vain luku -tilassa. Tap the **✏️ pencil** in the top bar and enter your settings password. Katso [Asetusten suojaus lukitsee nyt myös hallintanäkymät](#v4changes-read-only-management).

### Reordering profiles

Jos sinulla on useampi kuin yksi profiili, voit valita niiden järjestyksen karusellissa: napauta yläpalkin **Järjestä uudelleen**-kuvaketta (⇅, kaksi nuolta ylös ja alas). The page indicator is replaced by **◀ / ▶ move buttons** with a *position / total* readout — step the centred card earlier or later, then confirm with **✓** (or discard with **✕**). The new order is saved once, when you confirm.

![Reorder mode — move buttons and position readout](../images/v4/Profiles/profile_reorder.png)

### Activating a profile

Valitse profiili ja napauta **▶ Aktivoi**. **Aktivoi**-näkymässä voit räätälöidä, miten **profiilin vaihto** tehdään:

![The Activate screen — percentage, duration, time shift, time](../images/v4/Profiles/profile_activate.png)

- **Prosenttiosuus** (30–250 %, alkaa joka kerta arvosta 100 %) – skaalaa koko profiilin. 100 % uses it as-is; for example 70 % reduces basal and the calculated insulin dose (both meal boluses and corrections) by 30 %. It does not change your glucose targets or carb absorption. See [Profile Percentage](#ProfileSwitch-profile-percentage) for the full effect.
- **Kesto** (0–10080 minuuttia eli enintään 7 vuorokautta) – kuinka kauan vaihto kestää. **0 = indefinite** (until you switch again); a non-zero value reverts to the previous profile when it ends.
- **Tilapäinen tavoite / Aktiivisuus** – näkyy vain, kun asetat **Kesto**-arvon ja alle 100 %:n **Prosenttiosuus**-arvon. Switch it on to also start an [Activity temp target](#TempTargets-activity-temp-target) for the same duration, as you would before exercise.
- **Ajansiirto** – näyttää *0h*; napauta **Muuta**, jos haluat siirtää aikataulua eteen- tai taaksepäin enintään 23 tuntia (hyödyllistä vuorotyössä tai matkoilla). See [Time shift](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile).
- **Reuse** — appears when the running switch has a percentage other than 100 % or a time shift, for example **Reuse 80% 0h**. Tap it to fill in the same percentage and time shift, for instance to prolong a switch that is about to end.
    
    ![The Reuse button while an 80 % switch is running](../images/v4/Profiles/profile_activate_reuse.png)

- **Aika** – oletuksena *Nyt*. You can pick another time, up to 24 hours before or after now. A switch set in the future starts at that time; an Activity temp target set with it then also starts at that time.
    
    ![Choosing the time of a profile switch](../images/v4/Profiles/profile_activate_time_picker.png)

- **Muistiinpanot** – näkyy vain, jos [Näytä muistiinpanot valintaikkunoissa](#Preferences-show-notes-field-in-treatments-dialogs) on päällä.

Jos valitun prosenttiosuuden basaalitasot eivät sovi pumpullesi, yläreunaan tulee varoitus ja **▶ Aktivoi** pysyy pois käytöstä: valitse toinen prosenttiosuus.

Napauta **▶ Aktivoi** ja sitten vahvistusikkunassa **OK**. Käytössä olevan profiilin kortissa on tämän jälkeen **AKTIIVINEN**-merkintä.

```{admonition} Your pump may round the basal rates :class: note Each pump can only give basal rates in its own steps (for example 0.05 U/h), so it rounds the rates of your **Profile**. **AAPS** then uses the basal the pump really gives, so IOB and TDD stay correct. Jos pumppu antaa vuorokaudessa hieman enemmän tai vähemmän insuliinia kuin **profiilisi**, ilmoitus *"Pumpun basaaliprofiili päivitetty"* kertoo, kuinka paljon, esimerkiksi *"se antaa 10,00 U päivässä eikä 10,12 U"*.

If the pump reports a basal that is far from your **Profile**, **AAPS** keeps the **Profile** basal and asks you to check the basal rates in the pump.

    <br />```{admonition} Percentage and time shift make one profile go a long way
    :class: note
    Rather than building many similar profiles, keep one base profile and apply it at a different **percentage** or **time shift** for recurring situations (illness, exercise, travel). Juuri tämän [tilanteet](Scenes.md) automatisoivat.
    

A profile switch is not limited to this screen. Saman vaihdon voi käynnistää myös **Wear OS -kellosta**, pariksi yhdistetystä **client**-laitteesta (katso [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md)), **[tilanteella](Scenes.md)** tai **Automaatio**-säännöllä.

(ProfileSwitch-profile-percentage)=

## Profile Percentage

It is important that a user understands the essential features of a **Profile Percentage**. By applying a percentage increase or decrease to a **Profile Switch** this will apply in the same percentage to either raise or lower the user’s settings parameters as set within the **Profile**.

For example: a **Profile Switch** to 130% (means the user is 30% more insulin resistant) will instruct **AAPS** to

- **increase** the basal rate by 30%; 
- **lower** the **ISF**: by dividing by 1.3;
- **lower** the **I:C** by dividing by 1.3.

Remember lowering the **ISF** or **I:C** means a stronger ratio and more insulin being administered. This fact can be easily overlooked by new users to **AAPS**.

Once selected, **AAPS** readjusts the default basal rate, and **AAPS** (open or closed) will continue to work on top of the selected percentage **Profile**.

The effect of a **Profile** Percentage is summarized in the table below:

| Profile Switch  
Percentage |    Effect    |     I:C  
g/U     | Example  
15 g |          ISF  
mmol/L/U  
mg/dL/U          | U to lower  
2mmol/L  
40mg/dL |
|:---------------------------:|:------------:|:-----------------:|:--------------:|:------------------------------------------:|:------------------------------:|
|             90%             |    Weaker    | 5/0.9  
=**5.55** |     2.7 U      | 2.2/0.9  
=**2.4**  
  
40/0.9  
=**44.4** |             0.8 U              |
|          **100%**           | **Standard** |       **5**       |    **3 U**     |                **2.2  
40**                |           **0.9** U            |
|            130%             |   Stronger   | 5/1.3  
=**3.85** |     3.9 U      | 2.2/1.3  
=**1.7**  
  
40/1.3  
=**30.8** |             1.2 U              |

(ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile)=

## Time shift of the Circadian Percentage Profile

A ‘time shift’ within a user’s **Profile** feature will move the user’s **Profile’s** settings around the day-to-day clock (‘circadian’) to the desired number of hours entered. This can be helpful for:

- **night shift or pattern workers**: work night shifts by altering the number of hours to how much later/earlier in the **Profile** the user will go to bed or wake up; 
- **users changing time zones during travelling**; or
- **users who are type 1 children**: and have a set bedtime routine and insulin resistance catered for within their **Profile**. If for whatever reason, there is a predicted later bedtime for the child, the caregiver can apply a ‘time shift’ to the child’s **Profile** to allow **AAPS** to react to insulin resistance at a desired time period as set by the user.

It is always a question of which hour’s **Profile’s** settings should replace the settings of the current time. This time must be shifted by x hours. So please be mindful of the directions as described in the following example:

- Current time: 12:00
- **Positive** time shift 
    - 2:00 **+10 h** -> 12:00
    - Settings from 2:00 will be used instead of the settings normally used at 12:00 because of the positive time shift.
- **Negative** time shift 
    - 22:00 **-10 h** -> 12:00
    - Settings from 22:00 (10 pm) will be used instead of the settings normally used at 12:00 because of the negative time shift.

![Profile switch timeshift directions](../images/v4/Profiles/ProfileSwitch_PlusMinus2.png)

This mechanism of taking snapshots of the **Profile** allows a much more precise calculation of the past and the possibility to track **Profile** changes.

(ProfileSwitch-keep-for-later)=

## Keep a profile switch for later use

Once you have performed a profile switch with percentage and/or timeshift, you can make a copy of this temporary profile into a new profile.

Avaa tätä varten valikko (☰) → **Hoidot** ja siirry **Profiilin vaihto** -välilehdelle, katso [Profiilin vaihdon kloonaaminen uudeksi profiiliksi](#your-aaps-profile-clone-profile-switch).