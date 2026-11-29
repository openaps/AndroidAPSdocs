# Temp-Targets

## What are Temp-Targets and where can I set and configure them?

A **Temp-Target** (or short **TT**) is an **AAPS** feature that allows the user to alter their [**BG** target range](#profile-glucose-targets) for planned activities. This is achieved by **AAPS** manipulating the user’s insulin usage.

A glucose target, particularly if it is only short-term (less than 4 hours in duration), does not need to be the *actual value* you expect or want your glucose level to get to, rather, it is a good way to tell **AAPS** to be more or less aggressive, while still keeping your glucose levels in range.

Temporary targets can be defined within those boundaries :

|         | Temporary target       |
| ------- | ---------------------- |
| Minimum | 4 mmol/L or 72 mg/dL   |
| Maximum | 10 mmol/L or 180 mg/dL |

**AAPS**:ssä on kolme sisäänrakennettua **tilapäisen tavoitteen** esiasetusta: liikuntaan (**Aktiivisuus**), aterioihin (**Ateria pian**) ja ennakoituun hypoglykemiaan (**Hypo**). Ne löytyvät **Tilapäinen tavoite** -näkymästä (**Hallinta** → **Tilapäinen tavoite**), jonka voit avata myös napauttamalla päänäkymän **target chip** -painiketta.

Users should have realistic expectations on the results that can be achieved when selecting a **Temp-Target** in **AAPS**. The success of attaining a desired **BG** target will vary depending on a multiple factors ranging from: the reliability of the user’s **AAPS** settings, overall **BG** control, **IOB**, insulin sensitivity, insulin resistance, level of exertion undertaken during the exercise and so forth.

A **Temp-Target** can take approximately 30 minutes or longer in order to attain a desired **BG** target. It is impossible for **AAPS** to achieve a **BG** target with immediate effect and users should be mindful of this when selecting a **Temp-Target**.

The sections below summarize the features of **Temp-Target Activity**, **Temp-Target Eating soon** and **Temp-Target Hypo**. The values shown are the shipped defaults — you can [adjust each preset](#TempTargets-change-preset-defaults) to your own needs.

### TT - Activity

![TT Aktiivisuus](../images/v4/TempTarget/TempTarget2.png)

**BG Target (default preset, adjustable)**

AAPS will aim to reach 140 mg/dL or 7.8 mmol/L for 1 h 30 min

**Other considerations users may wish to factor in when selecting**:

Depending on **BG** level, **AAPS** will "decrease" insulin usage in order to reach **BG** target. If **BG** target is not within range (i.e. above the users **Profile's** selected **BG** target), then **AAPS** may keep the basal on.

In closed loop mode, **SMB**:

- *may be* deactivated (discussed further below); and/or
- basal may be activated if **AAPS** is in negative **IOB** or < 0.

Users may also wish to consider:

- *selecting* this **TT** 1-2 hours before the planned exercise to ensure reduced IOB (the correct timing for this TT will vary person to person); and
- *selecting* a temporary Profile (decrease) for the duration of the planned activity to ensure reduced **IOB**;
- *ensuring* **TT** is timed to be *deactivated* shortly before the exercise, because **IOB** is already reduced and some users experience a rapid rise in **BG** post exercise.

### TT - Eating soon

![TT Ateria pian](../images/v4/TempTarget/TempTarget1.png)

**BG Target (default preset, adjustable)**

AAPS will aim to reach 90 mg/dL or 5.0 mmol/L for 45 minutes

**Other considerations users may wish to factor in when selecting**:

In closed loop mode, **SMB**:

- will remain activated; and/or
- basal may be also activated depending on the user's **Profile's** settings.

Depending on **BG** level, **AAPS** will "increase" insulin usage within the user's **AAPS** setting parameters in order to achieve the desired **BG** target.

### TT - Hypo

![TT Hypo](../images/v4/TempTarget/TempTarget3.png)

**BG Target (default preset, adjustable)**

AAPS will aim to reach 160 mg/dL or 8.9 mmol/L for 1 hour

**Other considerations users may wish to factor in when selecting**:

In closed loop mode, **SMB**:

- *may be* deactivated (discussed further below); and/or
- basal may be activated if **AAPS** is in negative **IOB** or < 0.

(TempTargets-manage-v4)=

## Tilapäisten tavoitteiden asettaminen ja hallinta (Hallinta → Tilapäinen tavoite)

**AAPS** v4:ssä hallitset TT-**esiasetuksiasi** ja aloitat tilapäisen tavoitteen **Hallinta**-näkymästä (alanavigointi) → **Tilapäinen tavoite** (*“Hallitse ja aseta tilapäisiä tavoitteita”*).

![Tilapäinen tavoite -näkymä – esiasetusten karuselli, editori ja toimintopalkki](../images/v4/TempTarget/tt_management.png)

The screen has three parts:

1. **Preset carousel** (top) — swipe through your TT presets. Each card shows the preset's **name**, **target** and **duration**; the currently running TT is highlighted.
2. **Editori** (keskellä) – **Tilapäinen tavoite** ja **Kesto**, joita todella käytetään, sekä **Aktivointi**-päivämäärä ja -aika (aloitus).
3. **Toimintopalkki** (alhaalla) – **➕ Lisää**, **Poista** ja **▶ Aktivoi** -painike.

Selecting a preset card loads its **target** and **duration** into the editor.

```{admonition} Sisäänrakennetut ja mukautetut esiasetukset :class: note Sisäänrakennetut esiasetukset – **Ateria pian**, **Aktiivisuus** ja **Hypo** – ovat aina olemassa, eikä niitä **voi poistaa** (voit kuitenkin muuttaa niiden arvoja ja tallentaa). Any presets you create yourself are **custom** and can be edited or deleted freely.

    <br />### Tilapäisen tavoitteen aktivointi
    
    Pyyhkäise haluamaasi esiasetukseen (sen arvot latautuvat editoriin), säädä halutessasi **tavoitetta**/**kestoa** editorissa ja napauta sitten **▶ Aktivoi**. Vahvistusikkunassa näkyy tarkka tavoite, kesto ja syy ennen kuin mitään käynnistyy:
    
    ![Aktivoinnin vahvistus](../images/v4/TempTarget/TempTarget8.png)
    
    Kun vahvistat, tilapäinen tavoite alkaa heti (tai valittuna **Aktivointi**-aikana) ja kestää asetetun **keston** ajan.
    
    ```{admonition} Lukujen muokkaus koskee vain tätä kertaa – se ei muuta esiasetusta
    :class: important
    Editorin **tavoite** ja **kesto** ovat arvot, joita **Aktivoi** käyttää *juuri nyt*. If you change them, that change is **temporary**: it applies only to this activation and **does not modify the saved preset**. Näin voit ”säätää ja aktivoida” kertaluonteisen TT:n (esimerkiksi aktivoida *Aktiivisuus*-esiasetuksen tänään hieman eri tavoitteella) muuttamatta esiasetusta pysyvästi.
    

### Saving changes to a preset

Jos *haluat* säilyttää muokatun arvon, tallenna se **Tallenna**-kuvakkeella: kun editorin arvot eroavat valitusta esiasetuksesta, yläpalkkiin tulee **Tallenna**-kuvake. Tapping it stores the current **target** and **duration** (and name, for custom presets) back into the selected preset. Sisäänrakennetuissa esiasetuksissa toimintopalkkiin tulee myös **Palauta oletukset** -painike (↺): se palauttaa esiasetuksen oletusarvot.

![Tilapäinen tavoite -näkymä, jossa Tallenna-kuvake ja Palauta oletukset -painike](../images/v4/TempTarget/tt_preset_save_revert.png)

So the rule of thumb is:

- **Aktivoi** → käytä lukuja **kerran** (esiasetus ei muutu).
- **Tallenna** → tee luvuista esiasetuksen **uudet oletusarvot**.

To put a built-in preset back the way it shipped, select it and tap the **↺ Revert** button — it appears in the action bar only for a **built-in** preset whose values currently differ from its factory defaults, and it restores that preset's original **target** and **duration**.

### Adding and removing presets

- **➕ Add** — create a **new custom preset** from the current editor values. The new card appears in the carousel.
- **Poista** – poistaa valitun **mukautetun** esiasetuksen. Sisäänrakennettuja esiasetuksia (*Ateria pian*, *Aktiivisuus*, *Hypo*) ei voi poistaa.

Kun sinulla on vähintään kaksi **mukautettua** esiasetusta, voit myös muuttaa niiden järjestystä karusellissa: napauta yläpalkin **Järjestä uudelleen**-kuvaketta (⇅), siirrä keskellä olevaa korttia **◀ / ▶ -siirtopainikkeilla** ja vahvista lopuksi **✓**-painikkeella. The built-in presets keep their places — only custom presets can be moved. (The controls look the same as [reordering profiles](ProfileSwitch-ProfilePercentage.md).)

Esiasetuksesi kuuluvat synkronoituihin asetuksiin, joten ne jaetaan master-laitteesi ja yhdistettyjen client-laitteiden kesken.

### Other ways to set a temporary target

A temporary target can also be set without opening this screen:

- **Hiilihydraatit-valintaikkunan TT-kytkimillä** – katso [alla](#TempTargets-carbs-dialog),
- **esiasetuspainikkeella [pikatoimintopalkissa](QuickLaunch.md)** – *Määritä pikatoiminnot* -kohdan *Tilapäisten tavoitteiden esiasetukset* -luokka tarjoaa yhden napautuksen painikkeen jokaiselle esiasetuksellesi,
- **Wear OS -kellosta** (**Tilapäinen tavoite** -valikkokohta / -ruutu),
- yhdistetystä **client-laitteesta** – katso [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md),
- osana **[tilannetta](Scenes.md)** (*Tilapäinen tavoite* -toiminto), tai
- **Automaatio**-säännöllä (*Aloita tilapäinen tavoite* / *Lopeta tilapäinen tavoite*).

* * *

(TempTargets-where-can-i-select-a-temp-target)=

## Where can I select a Temp-Target?

The quickest way is to tap the **target chip** on the main screen (it shows your current target range):

![Target chip on the main screen](../images/v4/TempTarget/TempTarget6.png)

Se avaa yllä kuvatun **Tilapäinen tavoite** -näkymän – pyyhkäise esiasetukseen ja napauta **▶ Aktivoi**. Samaan näkymään pääsee myös kohdasta **Hallinta** → **Tilapäinen tavoite**.

(TempTargets-carbs-dialog)= Kun syötät hiilihydraatteja, sinun ei tarvitse avata **Tilapäinen tavoite** -näkymää lainkaan: **Hiilihydraatit-valintaikkunan** (**Hoidot** → **Hiilihydraatit**) yläosassa on kytkimet **Aloita Hypo-TT**, **Aloita Ateria pian -TT** ja **Aloita Aktiivisuus-TT**. Switch one on and the corresponding preset is activated together with the carb entry:

![TT-kytkimet Hiilihydraatit-valintaikkunassa](../images/v4/TempTarget/TempTarget5.png)

    {admonition} Automaattinen Hypo-TT
    :class: note
    Jos avaat **Hiilihydraatit-valintaikkunan**, kun glukoosiarvosi on alle 72 mg/dL (4 mmol/L), **AAPS** valitsee **Aloita Hypo-TT** -kytkimen valmiiksi puolestasi (paitsi jos käynnissä on jo korkeampi tilapäinen tavoite, jonka jäljellä oleva kesto on pidempi).

(TempTargets-change-preset-defaults)=

## Where can I change the default Temp-Target and override with my own preferences?

Jokaisen esiasetuksen **tavoitetta** ja **kestoa** muokataan suoraan **Tilapäinen tavoite** -näkymässä – tälle ei ole enää erillistä kohtaa asetuksissa:

1. Avaa **Tilapäinen tavoite** -näkymä (napauta target chip -painiketta tai valitse **Hallinta** → **Tilapäinen tavoite**).
2. Swipe to the preset you want to change.
3. Säädä editorissa **Tilapäinen tavoite**- ja/tai **Kesto**-arvoa.
4. Napauta yläpalkkiin ilmestyvää **Tallenna**-kuvaketta.

![Esiasetuksen muokkaus – Tallenna-kuvake yläpalkissa, Revert toimintopalkissa](../images/v4/TempTarget/TempTarget7.png)

While the editor differs from a built-in preset's factory values, a **↺ Revert** button also appears in the action bar — tap it to restore the preset's original target and duration.

## How do I cancel a Temp-Target?

While a temporary target is running, the target chip on the main screen shows the target and its remaining time. Napauta sitä – **Tilapäinen tavoite** -näkymässä käynnissä oleva esiasetus on korostettu merkinnällä **AKTIIVINEN**, ja alareunan työkalupalkin loppuun, heti **▶ Aktivoi** -painikkeen vasemmalle puolelle, tulee punainen **✗ Peruuta** -painike. Tap it and confirm:

![Cancelling a running temp target](../images/v4/TempTarget/TempTarget9.png)

Käynnissä olevan tilapäisen tavoitteen voi pysäyttää myös **Wear OS -kellosta**, yhdistetystä **client-laitteesta** tai **Automaatio**-säännöllä (*Lopeta tilapäinen tavoite*).

(TempTargets-hypo-temp-target)=

## Hypo Temp-Target

**Temp-Target Hypo** enables **AAPS** to prevent the user from experiencing low blood sugar by reducing insulin intake. If the user predicts their **BG** will go low: usually, **AAPS** should handle it, but much will depend on the stability of the user’s **AAPS'** settings. A **Temp-Target Hypo** enables the user to get ahead of the predicted low and update **AAPS** to reduce insulin.

Sometimes when hypo-treated carbs are eaten, the user's **BG** can rapidly rise, and **AAPS** will correct against the fast rising **BG** by enabling **SMBs**.

Some users wish to avoid **SMBs** being given during **Temp-Target Hypo**. Tämä tehdään poistamalla asetus *'Ota SMB käyttöön korkealla tilapäisellä tavoitteella'* käytöstä kohdassa **Asetukset** → **OpenAPS SMB** (katso tarkemmin alla):

- Edistynyt, tehtävä 9: käyttäjä voi ottaa OpenAPS SMB:ssä käyttöön asetuksen *“Korkea tilapäinen tavoite nostaa herkkyyttä”* **tilapäisille tavoitteille**, jotka ovat 100 mg/dL (5,6 mmol/L) tai korkeampia, jolloin **AAPS** on herkempi.

- Edistynyt, tehtävä 9: käyttäjä voi poistaa käytöstä asetuksen *“Ota SMB käyttöön korkealla tilapäisellä tavoitteella”*, jolloin **AAPS** ei anna SMB:itä korkeiden tilapäisten tavoitteiden aikana, vaikka **AAPS**:ssä olisi COB > 0, “Ota SMB käyttöön matalalla tilapäisellä tavoitteella” tai “Ota SMB aina käyttöön” olisi käytössä ja OpenAPS SMB aktiivinen.

Huomautus: jos avaat **Hiilihydraatit-valintaikkunan**, kun verensokerisi on alle 72 mg/dL tai 4 mmol/L, **AAPS** valitsee **Aloita Hypo-TT** -kytkimen automaattisesti valmiiksi.

(TempTargets-activity-temp-target)=

## Activity Temp-Target

Before and during exercise, the user may require a higher target to prevent hypoglycemia during the activity.

To simplify **Temp-Target Activity**, the user can configure a default **Temp-Target - Activity** to raise **BG** levels by reducing insulin usage in order to slow down **BG** fall and avoid hypoglycemia.

New users to **AAPS** may need to experiment and personalize their **Temp-Target Activity** default settings in order to optimize this feature to work best for them. Everyone is different when it comes to attaining stable BG control during exercise. See also the [sports section in FAQ](#FAQ-sports).

Some users also prefer to activate a **Profile switch** (being a Profile decrease < 100% to reduce insulin delivery by **AAPS**) before and while **Temp-Target Activity** is on. Voit aloittaa molemmat yhdellä kertaa: napauta profiilin nimeä päänäkymässä, napauta pyöreää **▶**-painiketta, aseta **Prosenttiosuus** alle 100 % ja **Kesto** ja kytke sitten päälle **Tilapäinen tavoite / Aktiivisuus**. See [Change the Profile Percentage](#ProfileSwitch-change-percentage).

Edistynyt, tehtävä 9: käyttäjät voivat ottaa OpenAPS **SMB**:ssä käyttöön asetuksen *'Korkea tilapäinen tavoite nostaa herkkyyttä'* **tilapäisille tavoitteille**, jotka ovat 100 mg/dL (5,6 mmol/L) tai korkeampia. A target of 99 mg/dL (5.5 mmol/L) is a normal target, neither high nor low. Then **AAPS** is more sensitive.

Lisäksi, jos *'Ota SMB käyttöön korkealla tilapäisellä tavoitteella'* on pois käytöstä, **AAPS** ei anna **SMB**:itä, vaikka COB > 0, *'Ota SMB käyttöön matalalla tilapäisellä tavoitteella'* tai *'Ota SMB aina käyttöön'* olisi käytössä ja OpenAPS **SMB** aktiivinen.

(TempTargets-eating-soon-temp-target)=

## Eating soon Temp-Target

**Temp-Target Eating soon** can help accomplish a gentle drive down of **BG** and ensure there is ample **IOB** before eating.

This can be an important tool for those users who do not pre bolus, however the efficacy of **Temp-Target Eating soon** will depend on a number of factors including: the user’s settings, if they eat a low carb diet and whether they are using a fast acting insulin (like Fiasp or Lyumjev) in order to eliminate the need to pre bolus. Ordinarily, until users are experienced in **AAPS** they should expect to pre bolus when using **Temp-Target Eating soon** and this is particularly so, if eating a high carb diet.

You can read more about the “Eating soon mode” in the article ['How to do “eating soon” mode'](https://diyps.org/2015/03/26/how-to-do-eating-soon-mode-diyps-lessons-learned/) or [here](https://diyps.org/tag/eating-soon-mode/).

Edistynyt, [tehtävä 9](#objectives-objective9): Jos käytät OpenAPS SMB:tä ja asetus *'Matala tilapäinen tavoite laskee herkkyyttä'* on käytössä, **AAPS** toimii hieman aggressiivisemmin. For this option there is a requirement for **Temp-Target** to be 98 mg/dL (5.4 mmol/L) or lower.

## How do I turn off SMB during Temp-Targets?

Tee tämä avaamalla **Asetukset** → **OpenAPS SMB** ja poistamalla *'Ota SMB käyttöön korkealla tilapäisellä tavoitteella'* käytöstä.

![Ota SMB käyttöön korkealla tilapäisellä tavoitteella -asetus](../images/v4/TempTarget/TempTargetSMB.png)

Näin **AAPS** ei anna **SMB**:itä, vaikka COB > 0, *'Ota SMB käyttöön matalalla tilapäisellä tavoitteella'* tai *'Ota SMB aina käyttöön'* olisi käytössä ja OpenAPS SMB aktiivinen.