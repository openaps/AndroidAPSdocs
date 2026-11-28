# Operation of AAPS via your Wear OS smartwatch

(Watchfaces-aaps-watchfaces)=

## AAPS Watchfaces

```{warning}
The classic **AAPS** watchfaces run on Wear OS 5 and older only, and Wear OS 5 already limits them. **Wear OS 6:ssa ja uudemmissa** kellosovellus asentaa niiden sijaan yhden kellotaulun Googlen Watch Face Format -muodossa: mukautetun kellotaulusi kuvana tai **Komplikaatiokellotaulu** -kellotaulun. See [Wear OS watch face changes](#wearos-watchface-changes) for what breaks on each Wear OS version, and [the watchface AAPS installs](#wearos-aaps-v4-watchface) for Wear OS 6.
```

On Wear OS 5 and older, several classic watchfaces are built into the **AAPS** watch app. They show the glucose value with delta, IOB, the active basal rate and a graph of the readings. Two taps work on them:

* Double-tap the glucose value to open the **AAPS** main menu
* Double-tap the graph to change its time range

On every Wear OS version, the [complications](#Watchfaces-complications) and the [tiles](#WearOsSmartwatch-wear-os-tiles) described on this page work with any watchface that has room for them.

## Configuration

Ota **Wear** käyttöön kohdassa [**Kokoonpano** > **Viestintä**](#Config-Builder-wear).

Jos haluat antaa boluksen tai tehdä muita toimintoja kellosta, ota käyttöön **Wear-ohjaus**. The bolus wizard options for the watch are set in the same place: see [Settings > Wear](#preferences-wear). Kun **Wear-ohjaus** on pois päältä, puhelin hylkää kaikki kellosta lähetetyt hoidot ja tilan muutokset, ja kellossa näkyy *"Wear-ohjaus on poistettu käytöstä puhelimen Wear-asetuksissa."*

Kun valitset **Wear**-kortilta **Avaa lisäosa**, avautuu Wear-näkymä:

![Wear plugin screen](../images/screens/wear_plugin.png)

Ylimmällä rivillä näkyy yhdistetyn kellon nimi tai **(Kelloa ei ole yhdistetty)**. From this screen you can

* Resend all data. Might be helpful if watch was not connected for some time, and you want to push the information to the watch.
* Open settings on your watch directly from your phone.
* Choose which watchface **AAPS** installs on the watch (**Watchface installed on watch**: your custom watchface, or the complications watchface). This card is only shown while a **Wear OS 6** or newer watch is connected. See [the watchface AAPS installs](#wearos-aaps-v4-watchface).
* hallita kohtaa **Mukautettu kellotaulu** (kortti näkyy, kun kello on yhdistetty): **Lataa kellotaulu** lähettää mukautetun kellotaulun kelloon, **Kellotaulun tiedot** näyttää ladatun kellotaulun tiedot ja sen sisältämät kentät, **Lisää kellotauluja** avaa selaimessa [vaihtosivuston](../ExchangeSiteCustomWatchfaces/index.md), ja **Vie pohja** tallentaa mallin, jota voit muokata. A preview of the loaded watchface is shown below the buttons. See [Changing to an AAPS Watchface](#WearOS_changing-to-AAPS-watchface).

Ensure notifications from AAPS are not blocked on the watch. Confirmation of an action (e.g. bolus, tempt target) comes via a notification which you will need to swipe and tick.

## Accessing main menu of AAPS

![AAPS main menu on the watch](../images/wearos/main_menu.png)

To open the main menu of **AAPS**, use one of these:

* open **AAPS** from the watch's app list
* tap an **AAPS** complication that opens the menu, see [Complication related settings](#WearOsSmartwatch-complication-settings)
* napauta **VS-kuvaaja** -ruutua, jonka **Napautustoiminto** -asetuksena on **Päävalikko**, katso [Ruutujen asetukset](#WearOsSmartwatch-wear-os-tiles)
* on a classic **AAPS** watchface, double-tap the glucose value

(WearOsSmartwatch-loop-status)=

## Loop Status screen

**Loopin tila** -näkymä antaa yhteenvedon siitä, mitä loop tekee, ilman että puhelinta tarvitsee ottaa esiin. Open it from the AAPS main menu (**Loop status**, or **Status → Loop**), or by tapping the **Blood Glucose** complication. **Tila**-valikossa on myös **Pumppu**-sivu ja **TDD**-sivu, jossa näkyvät päivän kokonaisinsuliiniannokset.

![Status menu: Pump, Loop and TDD](../images/wearos/status_menu.png)

![Loop Status screen](../images/wearos/loop_status.png)

The screen is a list of cards. Scroll down to see them all:

* **Käyttötila** – nykyinen tila (closed loop, open loop, LGS, keskeytetty, irrotettu…) ja tilapäisen tilan osalta, kuinka kauan se on vielä voimassa.
* **Loop result** — when the loop last ran, and the temporary basal or SMB it requested.
* **Tilanne** – vain kun [tilanne](#scenes-from-watch) on aktiivinen: sen nimi, jäljellä oleva aika (tai **Kunnes lopetetaan**, jos tilanteella ei ole päättymisaikaa) ja **Jatkotilanne**, joka alkaa sen päättyessä.
* **Tavoitteet** – tavoitteesi ja tilapäinen tavoite, jos sellainen on käynnissä.
* **Profiili** – aktiivisen profiilin nimi sekä sen **Prosenttiosuus** ja **Ajansiirto**, jos ne poikkeavat oletusarvoista. Tilapäinen profiilin vaihto on korostettu, ja siinä näkyy, kuinka kauan se on vielä voimassa ja mihin profiiliin se palaa (**Palaa profiiliin**) päättyessään.
* **Herkkyys** – samat rivit kuin puhelimen päänäkymän herkkyyskentässä: autosens-arvo sekä profiilin, muuttuva ja efektiivinen ISF.

Pieni tilanne-kuvake käynnissä olevan tilan, tilapäisen tavoitteen tai profiilin vaihdon vieressä tarkoittaa, että sen on **asettanut aktiivinen tilanne**. Sama kuvake näkyy **Käyttötila** -valitsimessa.

![Profiili-kortti, jossa on tilanteen asettama tilapäinen profiilin vaihto](../images/wearos/loop_status_profile_scene.png)

(WearOsSmartwatch-bolus-calculator)=

## The bolus calculator on the watch

Open **Calculator** from the **AAPS** main menu, from the [Actions tile](#WearOsSmartwatch-wear-os-tiles) or from a complication set to open the wizard. It walks through a few pages, swipe from right to left to go on:

| Carbs                                                           | Request                                                             | Result                                                            | Calculation                                                                       | Confirm                                                             |
| --------------------------------------------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| ![Carbs page](../images/wearos/calculator/calculator_carbs.png) | ![Request page](../images/wearos/calculator/calculator_request.png) | ![Result page](../images/wearos/calculator/calculator_result.png) | ![Calculation details](../images/wearos/calculator/calculator_result_details.png) | ![Confirm page](../images/wearos/calculator/calculator_confirm.png) |

1. **Hiilihydraatit**: syötä hiilihydraatit painikkeilla **+10**, **+5**, **−** ja **+**.
2. **Pyyntö**: viimeinen sivu ennen kuin puhelin ottaa ohjat. It shows what you entered: the carbs, and the meal type, carb time and percentage when you use them, see [Optional pages](#WearOsSmartwatch-calculator-optional-pages). Tap the check mark to send it to the phone, which runs the calculation.
3. **Tulos**: **AAPS**:n ehdottama bolus ja sen alla hiilihydraatit: hiilihydraatit nyt ja eCarbs myöhemmin, syöntiaika ja syömismuistutuksen kellosymboli. Adjust the dose with **−** and **+**, see below. Vieritä alas **Laskelma**-korttiin: napauta sitä nähdäksesi laskelman jokaisen rivin, samoin kuin puhelimessa.
4. **Vahvista**: pyyhkäise toiselle sivulle ja napauta valintamerkkiä. The phone delivers the bolus and records the carbs.

(WearOsSmartwatch-calculator-optional-pages)=

### Optional pages

Kolme kellon asetusta lisäävät kukin yhden sivun **Hiilihydraatit**-sivun jälkeen. They are off by default. Avaa **AAPS**:n päävalikko, sitten **Asetukset** > **Käyttöliittymä**, ja ota käyttöön haluamasi; jos useampi on päällä, sivut tulevat järjestyksessä **Ateriatyyppi**, **Hiilihydraattien aika**, **Prosenttiosuus**. The dots at the bottom of the calculator show how many pages it has.

| Settings                                                                                 | Meal type                                                               | Carb time                                                               | Percentage                                                                |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| ![Calculator settings on the watch](../images/wearos/calculator/calculator_settings.png) | ![Meal type page](../images/wearos/calculator/calculator_meal_type.png) | ![Carb time page](../images/wearos/calculator/calculator_carb_time.png) | ![Percentage page](../images/wearos/calculator/calculator_percentage.png) |

* **Laskurin ateriatyyppi**: **Leipä**, **Kakku** tai **Pizza**, joka jakaa hitaan aterian hiilihydraatit nyt syötäviin hiilihydraatteihin ja myöhempiin eCarbs-hiilihydraatteihin, katso [Ateriatyypin valinta](#WearOsSmartwatch-wizard-meal-type).
* **Laskurin hiilihydraattien aika**: minuutit syömiseen, ja syömismuistutusta varten **Aseta hälytys** -kellosymboli, katso [Syöntiaika ja syömismuistutus](#WearOsSmartwatch-wizard-carb-time).
* **Laskurin prosenttiosuus**: prosenttiosuus lasketusta boluksesta, esimerkiksi 70 %, kun haluat pienemmän annoksen. Se alkaa puhelimen [Bolus wizard settings](#Preferences-deliver-this-part-of-bolus-wizard-result) -asetusten **Boluksen prosenttiosuus** -arvosta, joka on 100 %, ellet ole muuttanut sitä. See also the note under [Adjusting the bolus on the result page](#WearOsSmartwatch-wizard-result).

(WearOsSmartwatch-wizard-result)=

### Adjusting the bolus on the result page

The result page shows the bolus **AAPS** proposes, together with a **−** and a **+** button. Use them to adjust the dose before you confirm it, without going back to the phone.

| Proposed                                                                          | More                                                                                | Less                                                                                   |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| ![The proposed bolus](../images/wearos/calculator/calculator_result_proposed.png) | ![The bolus raised by 0.20 U](../images/wearos/calculator/calculator_result_up.png) | ![The bolus lowered by 0.10 U](../images/wearos/calculator/calculator_result_down.png) |

* Each press changes the bolus by **one step of your pump**, so the amounts offered always match what your pump can actually deliver.
* **Press and hold** a button to keep changing the value. The longer you hold, the faster it goes.
* You cannot go below **0 U**, nor above your **max bolus** setting.

The running total is shown on the result page, so you always see the amount you are about to confirm. The change is shown after the carbs, for example *(+0.20 U)*, and the button you used turns green for more or red for less.

If **AAPS** had to limit the dose, for example because the calculated bolus is above your **max bolus** setting, a warning line in amber below the total says so (for example *"Bolus constraint applied"*). The same applies to a limited carbs amount.

```{admonition} Tämä ei ole sama kuin Calculator Percentage :class: note **Laskurin prosenttiosuus** -asetuksella syötät lasketusta boluksesta *prosenttiosuuden* **ennen** kuin tulossivu tulee näkyviin. The **−** and **+** buttons adjust the *final amount* **on** the result page. You can use both.

    <br />(WearOsSmartwatch-wizard-meal-type)=
    
    ### Choosing the meal type
    
    The watch calculator can split the carbs of a slow meal into carbs now and eCarbs later, like the [carbs type](#AapsScreens-carbs-type) of the phone wizard. Ota **Laskurin ateriatyyppi** käyttöön kellon kohdassa **Asetukset** > **Käyttöliittymä**. Asetus on oletuksena pois päältä, ja silloin **Ateriatyyppi** -sivu ohitetaan.
    
    * Kun olet syöttänyt hiilihydraatit, **Ateriatyyppi** -sivulla näkyy kolme kuvaketta: **Leipä**, **Kakku** ja **Pizza**. Tap an icon: its name and the carbs it gives show below the icons, for example *65 g* for bread, or *52+22 g* for pizza (52 g now and 22 g of eCarbs later). **Leipä** on oletus, ja silloin kaikki hiilihydraatit lasketaan syödyiksi nyt.
    * The request and confirm pages show the carbs in the same way (*52+22 g*). The result page also shows when the eCarbs start and how long they last.
    * The bolus is calculated only for the carbs eaten now. The split uses the same numbers as the phone wizard.
    
    (WearOsSmartwatch-wizard-carb-time)=
    
    ### Syöntiaika ja syömismuistutus
    
    Kun **Laskurin hiilihydraattien aika** on otettu käyttöön kellon kohdassa **Asetukset** > **Käyttöliittymä**, hiilihydraattien jälkeen tulee **Hiilihydraattien aika** -sivu: minuutit syömiseen, samoin kuin puhelimen boluslaskurin [syöntiaika](#aaps-screens-bolus-wizard). **Nyt** on oletus. **−** and **+** move it in steps of 5 minutes, up to an hour before or after now. A time in the past is for carbs you have eaten already.
    
    Kun aika on tulevaisuudessa, arvon alle ilmestyy **Aseta hälytys** -kellosymboli. It is on by default, tap it to turn it off. The request and result pages show the carb time, for example *+30 min*, and the bell. The phone records the carbs at that time, moves the eCarbs of the meal type with it, and starts its **time to eat** reminder.
    
    | Tulos | VS-kuvaaja | Käynnissä | Aika syödä |
    | --- | --- | --- | --- |
    | ![Tulossivu, jossa on syöntiaika](../images/wearos/calculator/calculator_result_carb_time.png) | ![Muistutus VS-kuvaajassa](../images/wearos/eat_reminder/eat_reminder_graph.png) | ![Käynnissä oleva muistutus](../images/wearos/eat_reminder/eat_reminder_running.png) | ![Muistutus soi](../images/wearos/eat_reminder/eat_reminder_ringing.png) |
    
    Muistutus on myös kellossa, joten se soi silloinkin, kun puhelin ei ole lähettyvillä:
    
    * **VS-kuvaaja** -näkymä, **VS-kuvaaja** -ruutu ja **Komplikaatiokellotaulu** -kellotaulun kuvaaja piirtävät oranssin katkoviivan kohtaan, jossa muistutus soi, ja sen viereen jäljellä olevat minuutit.
    * Kun muistutus on käynnissä, ilmoitusvirrassa on äänetön **Aika syödä** -ilmoitus, jossa on painikkeet **Lopeta** ja **+5 min**. It comes back when you swipe it away, until the reminder is over.
    * When the time has come, the watch vibrates, and again every half minute for five minutes until you answer. Ilmoituksessa on vaihtoehdot **Hiljennä** ja **+5 min**, ja myös sen pois pyyhkäiseminen hiljentää sen.
    
    **Lopeta**, **Hiljennä** ja **+5 min** toimivat samoin kellossa, puhelimessa ja **AAPSClient**-sovelluksessa, ja kaikissa näkyy sama muistutus.
    
    (Watchfaces-complications)=
    
    ## Complications
    
    _Complication_ is a term from traditional watchmaking, where it describes addition to the main watchface - as another small window or sub-dial (with date, day of the week, moon phase, etc.). Wear OS 2.0 tuo tämän ajatuksen kelloihin: mukautetut tietolähteet, kuten sää, ilmoitukset, kuntoilulaskurit ja muut, voidaan lisätä mihin tahansa kellotauluun, joka tukee komplikaatioita.
    
    AAPS Wear OS app supports complications since build `2.6`, and allow any third party watchface that supports complications to be configured to display AAPS related data (BG with the trend, IOB, COB, etc.).
    
    Complications also serve as **shortcut** to AAPS functions. Niitä napauttamalla voit avata AAPS:n valikoita ja valintaikkunoita (komplikaation tyypistä ja asetuksista riippuen).
    
    ![The Complications watchface, every slot filled with an AAPS complication](../images/wearos/complications_on_watchface.png)
    
    ### Complication Types
    
    AAPS Wear OS app provides only raw data, according to predefined formats. Kolmannen osapuolen kellotaulu päättää, missä ja miten komplikaatiot näytetään, myös niiden asettelun, reunuksen, värin ja fontin. From many Wear OS complication types available, AAPS uses:
    
    * `SHORT TEXT` - Contains two lines of text, 7 characters each, sometimes referred to as value and label. Näytetään yleensä ympyrän tai pienen kapselin sisällä – allekkain tai vierekkäin. Tämä komplikaatio on hyvin pieni. AAPS tries to remove unnecessary characters to fit-in: by rounding values, removing leading and trailing zeroes from values, etc.
    * `LONG TEXT` - Contains two lines of text, about 20 characters each. Näytetään yleensä suorakulmion tai pitkän kapselin sisällä – allekkain. It is used for more details and textual status.
    * `RANGED VALUE` - Used for values from predefined range, like a percentage. It contains icon, label and is usually rendered as circle progress dial.
    * `LARGE IMAGE` - Custom background image that can be used (when supported by watchface) as background.
    * `SMALL IMAGE` / `MONOCHROMATIC IMAGE` - A small icon. In a `SMALL IMAGE` slot AAPS draws it in its own colour; in a `MONOCHROMATIC IMAGE` slot the watchface tints it.
    
    ### Complication Setup
    
    To add complication to watchface, configure it by long press and clicking the gear icon below. Kellotaulun asetuksista riippuen joko napauta paikkamerkkejä tai avaa kellotaulun komplikaatioiden asetusvalikko. AAPS:n komplikaatiot on ryhmitelty AAPS-valikkokohdan alle.
    
    Kun määrität komplikaatioita kellotauluun, Wear OS näyttää ja suodattaa luettelon komplikaatioista, jotka sopivat kellotaulun valittuun komplikaatiopaikkaan. Jos jotain komplikaatiota ei löydy luettelosta, syy on luultavasti sen tyyppi, jota ei voi käyttää kyseisessä paikassa.
    
    ### Complications provided by AAPS
    
    AAPS provides the complications below. "Opens" is what a tap does with **Complication Tap Action** left at **Default**, see [Complication related settings](#WearOsSmartwatch-complication-settings).
    
    **Glukoosi**
    
    * **Verensokeri** (`SHORT TEXT`, avaa _Loopin tila_): glukoosiarvo ja trendinuoli ensimmäisellä rivillä, lukeman ikä ja muutos (delta) toisella.
    * **Verensokeri (suuri)** (`SHORT TEXT`, avaa _VS-kuvaaja_): pelkkä glukoosiarvo ensimmäisellä rivillä, jotta kellotaulu voi piirtää sen suurena. The age and the trend arrow are on the second line.
    * **VS-kuvaaja** (`SMALL IMAGE` / `LARGE IMAGE`, avaa _VS-kuvaaja_): VS-kuvaaja kuvana kellotauluille, joissa on kuvapaikka. Tämä on **Komplikaatiokellotaulu** -kellotaulun kuvaaja.
    * **Täysi tila** (`LONG TEXT`, avaa _Valikko_): suurin osa tiedoista yhdellä rivillä: glukoosiarvo ja trendinuoli, muutos ja lukeman ikä, sitten aktiiviset hiilihydraatit, aktiivinen insuliini ja basaalitaso.
    * **Täysi tila (käännetty)** (`LONG TEXT`, avaa _Valikko_): sama, mutta rivit vaihdettu keskenään, kellotauluille, jotka näyttävät `LONG TEXT` -paikan kahdesta rivistä vain toisen.
    
    **Insulin and carbs**
    
    * **IoB Icon** (`SHORT TEXT`, opens _Bolus_): insulin on board with a syringe icon.
    * **IOB (yksityiskohtainen)** (`SHORT TEXT`, avaa _Bolus_): aktiivinen insuliini yhteensä ensimmäisellä rivillä, bolus- ja basaaliosuudet toisella.
    * **COB-kuvake** (`SHORT TEXT`, avaa _Laskuri_): aktiiviset hiilihydraatit hiilihydraattikuvakkeen kanssa.
    * **COB (yksityiskohtainen)** (`SHORT TEXT`, avaa _Laskuri_): nyt aktiiviset hiilihydraatit ensimmäisellä rivillä, vielä tulevat hiilihydraatit (eCarbs) toisella.
    * **CoB & IoB** (`SHORT TEXT`, opens _Wizard_): insulin on board on the first line, carbs on board on the second.
    
    **Basaali ja tavoite**
    
    * **Basaalitaso** (`SHORT TEXT`, avaa _Valikko_): nykyinen basaalitaso.
    * **BR & IoB** (`SHORT TEXT`, opens _Menu_): insulin on board on the first line, the basal rate on the second.
    * **Basaalitaso & tavoite** (`SHORT TEXT`, avaa _Tilapäinen tavoite_): tavoite ensimmäisellä rivillä (tilapäisen tavoitteen ollessa käynnissä myös sen jäljellä oleva aika) ja basaalitaso toisella.
    * **Tavoite** (`SHORT TEXT`, avaa _Tilapäinen tavoite_): tavoite ensimmäisellä rivillä ja, kun tilapäinen tavoite on käynnissä, sen jäljellä oleva aika toisella.
    * **BR, CoB & IoB** (`SHORT TEXT`, opens _Menu_): the basal rate on the first line, carbs on board and insulin on board on the second.
    
    **Loop ja puhelin**
    
    * **Käyttötila** (`SMALL IMAGE` / `ICON`, avaa _käyttötilan valitsin_): nykyinen loop-tila kuvakkeena: closed loop, open loop, low glucose suspend, keskeytetty, irrotettu tai poistettu käytöstä. Napautus avaa valitsimen, jossa ovat juuri nyt sallitut tilan muutokset, esimerkiksi **Keskeytä loop**, **Irrota pumppu**, **Jatka loopia** tai **Yhdistä pumppu uudelleen**. Sama valitsin on **AAPS**-päävalikossa kohdassa **Käyttötila**.
    * **Lähettävän laitteen/puhelimen akku** (`RANGED VALUE` / `SHORT TEXT` / `ICON`, avaa _Tila_): **AAPS**-puhelimen akku mittarina akkukuvakkeen kanssa, lukuna tai pelkkänä kuvakkeena. It updates together with the other **AAPS** data, usually every 5 minutes with a new reading.
    
    The **Running mode** picker, as opened from the complication, the main menu or the Running mode tile:
    
    ![Running mode picker with the modes you can switch to](../images/wearos/running_mode_picker.png)
    
    (WearOsSmartwatch-complication-settings)=
    
    ### Complication related settings
    
    In the **AAPS** main menu on the watch, open **Settings** > **Complication**:
    
    ![Settings > Complication on the watch](../images/wearos/settings_complication.png)
    
    * **Complication Tap Action** (default `Default`): what a tap on an **AAPS** complication opens, for all complications at once:
      * _Default_: what the complication itself opens, see the list above
      * _Menu_: the **AAPS** main menu
      * _Calculator_: the bolus calculator
      * _Treatment_: the treatment dialog, insulin and carbs
      * _eCarbs_: the eCarbs dialog
      * _Status_: the status menu
      * _Running mode_: the running mode picker. Vaatii, että **Wear-ohjaus** on otettu käyttöön puhelimen Wear-asetuksissa; muuten avautuu sen sijaan päävalikko.
      * _None_: a tap does nothing
    * **BG graph time range** (default `3 hours`): how many hours the **BG Graph** complication shows, 1, 3 or 6. VS-kuvaaja -ruudulla on oma asetuksensa.
    * **Unicode in Complications** (default `On`): the complications use Unicode symbols like `Δ` for the delta, `⁞` as separator and `⎍` for the basal rate. How they look depends on the font of the watchface. Turn this `Off` when a watchface draws them as boxes or blanks.
    
    (WearOsSmartwatch-wear-os-tiles)=
    
    ## Wear OS -ruudut
    
    Ruudut ovat sivuja, joihin pääset pyyhkäisemällä kellotaulusta. **AAPS** brings seven of them, each a set of up to four buttons. A tap on a button opens the matching dialog on the watch, or asks you to confirm, and the phone then does the work. Ruutu on pikakuvake, ei tilanäyttö: se ei säilytä puhelinsovelluksen tilaa.
    
    Ennen kuin käytät ruutuja, ota käyttöön **Wear-ohjaus** kohdassa [Asetukset > Wear](#preferences-wear).
    
    ### Ruudun lisääminen
    
    Tapoja on kaksi, kellosta ja puhelimesta riippuen:
    
    1. Kellossa: pyyhkäise kellotaulusta viimeisen ruudun ohi kohtaan **Add tile** ja valitse **AAPS**-ruutu. Useimmissa kelloissa myös ruudun pitkä painallus avaa lisäys- ja poistonäkymän.
    2. Puhelimessa kellosi kumppanisovelluksessa (Samsungilla **Galaxy Wearable**, muilla merkeillä **Wear OS**): avaa **Ruudut**, napauta **Lisää** ja valitse haluamasi **AAPS**-ruudut. Ruutujen järjestystä voi muuttaa vetämällä.
    
    ![Seitsemän AAPS-ruutua kumppanisovelluksessa](../images/wearos/tiles/tiles_list_companion_app.png)
    
    ### Ruutujen asetukset
    
    Ruuduilla **Toiminnot**, **Tilapäinen tavoite**, **VS-kuvaaja** ja **Tilanne** on asetuksia kellossa. Avaa **AAPS**-päävalikko, sitten **Asetukset** > **Ruudut**, ja valitse ruutu. Myös ruudun pitkä painallus avaa sen asetukset, paitsi Pixel-kelloissa. Muut kolme ruutua täytetään puhelimesta, eikä niissä ole kellossa mitään asetettavaa.
    
    | Päävalikko | Asetukset | Ruudut |
    | --- | --- | --- |
    | ![AAPS-päävalikko, Asetukset](../images/wearos/tiles/tile_settings_menu.png) | ![Asetukset, Ruudut](../images/wearos/tiles/tile_settings_settings.png) | ![Ruudut, valitse ruutu](../images/wearos/tiles/tile_settings_tiles.png) |
    
    Ruudun asetukset ovat luettelo sen neljästä paikasta. Napauta paikkaa valitaksesi, mitä siinä näkyy, tai valitse **Ei mitään**, jos haluat jättää sen tyhjäksi.
    
    | Pitkä painallus ruudulla | Tilapäinen tavoite -ruudun asetukset |
    | --- | --- |
    | ![Pitkä painallus ruudulla, napauta kynää](../images/wearos/tiles/tile_settings_long_press.png) | ![Tilapäinen tavoite -ruudun asetukset, yksi kohta paikkaa kohden](../images/wearos/tiles/tile_settings_temp_target.png) |
    
    Jokaisessa ruudussa on neljä paikkaa. Jos ruudussa on enemmän kohtia, se näyttää neljä ensimmäistä.
    
    ### Toiminnot-ruutu
    
    ![Toiminnot-ruutu](../images/wearos/tiles/tile_actions.png)
    
    Pikakuvakkeet **AAPS**-kellosovelluksen ikkunoihin. Valitse ruudun asetuksissa enintään neljä näistä:
    
    * **Laskuri**: boluslaskuri, jossa on hiilihydraattisyöte, valinnainen prosenttiosuus [1] ja valinnainen ateriatyyppi [2]
    * **Hoito**: insuliini ja hiilihydraatit kerralla
    * **Insuliini**: bolus yksiköinä
    * **Hiilihydraatit**: hiilihydraatit, myös jatketut hiilihydraatit. A **negative** amount is accepted, down to your current COB, to correct carbs you entered earlier. Carb removals are shown on the watch's BG graph.
    * **eCarbs**: jatketut hiilihydraatit
    * **TT**: tilapäinen tavoite omalla tavoitteella ja kestolla
    * **Profiilin vaihto**: profiilin vaihto prosenttiosuudella, ajansiirrolla ja kestolla
    
    ![Toiminnot-ruudun asetukset: yksi kohta paikkaa kohden](../images/wearos/tiles/tile_settings_actions.png)
    
    Painikkeiden avaamat ikkunat. Pyyhkäise oikealta vasemmalle päästäksesi ikkunan seuraavalle sivulle, ja napauta viimeisellä sivulla valintamerkkiä lähettääksesi pyynnön puhelimeen:
    
    | Hoito | Insuliini | Hiilihydraatit | eCarbs | TT | Profiilin vaihto |
    | --- | --- | --- | --- | --- | --- |
    | ![Hoito-ikkuna, insuliinisivu](../images/wearos/dialogs/dialog_treatment.png) | ![Insuliini-ikkuna](../images/wearos/dialogs/dialog_insulin.png) | ![Hiilihydraatit-ikkuna](../images/wearos/dialogs/dialog_carbs.png) | ![eCarbs-ikkuna](../images/wearos/dialogs/dialog_ecarbs.png) | ![Tilapäinen tavoite -ikkuna, kestosivu](../images/wearos/dialogs/dialog_temp_target.png) | ![Profiilin vaihto -ikkuna](../images/wearos/dialogs/dialog_profile_switch.png) |
    
    [1] Ota kellon kohdassa **Asetukset** > **Käyttöliittymä** käyttöön **Laskurin prosenttiosuus**, niin prosenttisyöte näkyy boluslaskurissa. Oletusprosentti tulee puhelimen [”Boluksen prosenttiosuus”](#Preferences-deliver-this-part-of-bolus-wizard-result) -asetuksesta. Muut laskurin asetukset ovat puhelimen asetuksia kohdassa **Asetukset** > **Bolus wizard settings**.
    
    [2] Ota kellon kohdassa **Asetukset** > **Käyttöliittymä** käyttöön **Laskurin ateriatyyppi**, niin näkyviin tulee **Ateriatyyppi** -sivu, jolla valitset **Leipä**, **Kakku** tai **Pizza** jakaaksesi hitaan aterian hiilihydraatit nyt syötäviin hiilihydraatteihin ja myöhempiin eCarbs-hiilihydraatteihin. See [Choosing the meal type](#WearOsSmartwatch-wizard-meal-type).
    
    ### Tilapäinen tavoite -ruutu
    
    ![Tilapäinen tavoite -ruutu](../images/wearos/tiles/tile_temp_target.png)
    
    Tilapäiset tavoitteet puhelimen esiasetuksista. Aseta kunkin esiasetuksen kesto ja tavoite puhelimessa kohdassa **Asetukset** > [Default temp targets](#Preferences-default-temp-targets). Valitse ruudun asetuksissa enintään neljä näistä:
    
    * **Aktiivisuus**: liikuntaa varten
    * **Ateria pian**: pian syömässä; matalampi tavoite, jotta aterian aikaan aktiivista insuliinia on enemmän
    * **Hypo**: korkeampi tavoite hypoglykemian hoidon aikana
    * **Manuaalinen**: oma tavoite ja kesto
    * **Peruuta**: lopettaa käynnissä olevan tilapäisen tavoitteen. The button is shown only while a temporary target is running.
    
    ### Pikalaskuri-ruutu
    
    ![Pikalaskuri-ruutu](../images/wearos/tiles/tile_quick_wizard.png)
    
    Puhelimen [Pikalaskuri](#quickwizards)-kohdat, joissa **Näytä kellossa** on päällä, niiden voimassaoloaikoina. A carbs entry shows its carbs in g, an insulin entry its fixed dose in U. A tap runs the entry after a confirmation on the watch. Kellossa ei ole mitään asetettavaa: muokkaa kohtia puhelimessa ja ota **Näytä kellossa** käyttöön kohdassa **Laitteen valinta** jokaiselle kohdalle, jonka haluat ruutuun. Kaikkien kohtiesi voimassaoloaikojen ulkopuolella ruudussa näkyy **Asetuksia ei ole saatavilla**.
    
    ![Pikalaskuri-kohta, jossa Näytä kellossa on päällä, ja ruutu, jossa se näkyy](../images/wearos/quickwizard_watch_phone.png)
    
    ### Tilanne-ruutu
    
    ![Tilanne-ruutu](../images/wearos/tiles/tile_scene.png)
    
    Puhelimen [tilanteet](#scenes-from-watch). Jokainen neljästä paikasta asetetaan ruudun asetuksissa arvoon **Automaattinen**, **Ei mitään** tai yhteen tilanteeseen. **Automaattinen**-paikka ottaa puhelimen luettelosta seuraavan tilanteen, jota mikään muu paikka ei ole varannut. Paikka, joka on asetettu tilanteeseen, jota ei enää ole puhelimessa, näyttää **Ei saatavilla**.
    
    ![Tilanne-ruudun asetukset, neljä paikkaa asetettu arvoon Automaattinen](../images/wearos/tiles/tile_settings_scene.png)
    
    ### Käyttötila-ruutu
    
    ![Käyttötila-ruutu](../images/wearos/tiles/tile_running_mode.png)
    
    [Käyttötilat](#aaps-screens-running-mode), joihin voit vaihtaa nykyisestä, samoilla kuvakkeilla kuin puhelimessa: closed loop, low glucose suspend, open loop, loopin poistaminen käytöstä, loopin keskeyttäminen ja pumpun irrottaminen, tai jatkaminen ja uudelleenyhdistäminen, kun jokin niistä on käynnissä. **Keskeytä loop** ja **Irrota pumppu** kysyvät ensin kestoa. Puhelin päättää, mitkä tilat tarjotaan; kello näyttää neljä ensimmäistä ja jättää **Poista loop käytöstä** -kohdan pois, kun luettelossa on **Keskeytä loop**.
    
    ### Käyttäjän toiminto -ruutu
    
    ![Käyttäjän toiminto -ruutu](../images/wearos/tiles/tile_user_action.png)
    
    Yksi painike jokaiselle puhelimen [automaatiolle](#automations-automation-triggers), jonka laukaisin on **Käyttäjän toiminto**. A tap asks you to confirm, then the phone runs the automation's actions. The buttons are named after the automations, so give them short names. There is nothing to set on the watch.
    
    ### VS-kuvaaja -ruutu
    
    ![VS-kuvaaja -ruutu](../images/wearos/tiles/tile_bg_graph.png)
    
    Glukoosiarvo nuolen, muutoksen ja iän kanssa, sen alla IOB, COB, basaalitaso ja tavoite, sekä VS-kuvaaja ennusteineen, boluksineen, hiilihydraatteineen ja SMB:ineen. Kaksi asetusta kellossa: **Aikaväli** (1, 3 tai 6 tuntia) ja **Napautustoiminto**, joka avaa koko **VS-kuvaaja** -näkymän, **Päävalikko** -valikon tai **Loopin tila** -näkymän.
    
    ![VS-kuvaaja -näkymä](../images/wearos/bg_graph.png)
    
    ![VS-kuvaaja -ruudun asetukset: Aikaväli ja Napautustoiminto](../images/wearos/tiles/tile_settings_bg_graph.png)
    
    ## Always on (aina päällä)
    
    Tämä ja seuraava osio koskevat perinteisiä **AAPS**-kellotauluja Wear OS 5:ssä ja sitä vanhemmissa. Wear OS 6:ssa **Komplikaatiokellotaulu** -kellotaululla on oma always-on-näyttönsä, katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface).
    
    Long battery life for Android Wear OS smartwatches is a challenge. Some smartwatches get as much as 30 hours before recharging. The display should be switched off for optimal power saving when not in use. Most watches support the “Always on” display.
    
    AAPS-versiosta 3 alkaen voit käyttää always-on-tilan aikana ”Yksinkertaista käyttöliittymä” -asetusta. This UI only contains the blood glucose, direction, and time. This UI is power-optimized with less frequent updates, showing less information and lighting up fewer pixels to save power on OLED displays.
    
    The simplified UI mode is available for the Digital Style and Custom watchfaces. The simplified UI is optional and is configured through the watch face settings (long press the watch face and click “edit” or the gear icon). Valitse asetus ”Yksinkertaista käyttöliittymä” ja aseta sen arvoksi ”Aina päällä -tila” tai ”Aina päällä ja latauksessa”.
    
    ### Night-time mode
    
    While charging, it would be helpful if the display could stay “always-on” and show your blood glucose during the night. However, the standard watch-faces are too bright and have too much information, and the details are hard to read with sleepy eyes. Therefore, we added an option for the watch-face to simplify the UI only during charging when set in the configuration.
    
    The simplified UI mode is available for the Digital Style and Custom watchfaces. The simplified UI is optional and is configured through the watch face settings (long press the watch face and click “edit” or the gear icon). Valitse asetus ”Yksinkertaista käyttöliittymä” ja aseta sen arvoksi ”Latauksen aikana” tai ”Aina päällä ja latauksessa”.
    
    The Android developer options enable your watch to stay awake during charging. To make the developer options available, see the [official documentation](https://developer.android.com/training/wearables/get-started/debugging). Set the “Stay awake when charging” to “on” in the developer options.
    
    Note: not all displays can handle always-on very well. It can cause screen burn-in, especially on the older OLED displays. The watches will generally dim the display to prevent burn-in; please check your owner’s manual, the manufacturing, or the internet for advice.
    
    ![Watchface Nightstand](../images/wearos/Watchface_nightstand.jpg)
    
    ![Simplified UI](../images/wearos/Watchface_simplified_ui.png)
    
    (WearOsSmartwatch-phone-alarms)=
    
    ## Phone alarms on the watch
    
    ![A phone alarm on the watch](../images/wearos/alarm/phone_alarm_ringing.png)
    
    The watch shows the alarms of the phone, so you see why the phone makes a sound and can answer from the wrist. The watch vibrates, and again every half minute for five minutes until you answer. Ilmoituksessa näkyvät hälytyksen otsikko ja teksti, ja siinä on samat vastausvaihtoehdot kuin [Aika syödä](#WearOsSmartwatch-wizard-carb-time) -muistutuksessa:
    
    * **Hiljennä** tai pyyhkäisy: hälytys loppuu, ja puhelimen hälytysnäkymä sulkeutuu.
    * **Mute 5 min**: the alarm stops and rings again after five minutes, on the phone and on the watch.
    
    Kelloon tulee kahdenlaisia hälytyksiä:
    
    * Puhelimen hälytysnäkymä (pumppuvirheet, automaatiohälytykset, VS-hälytykset): **Hiljennä** ja **Mykistä 5 min**.
    * Kiireelliset ilmoitukset, joissa on ääni, kuten *Pumppu ei ole tavoitettavissa* tai Nightscout-hälytys: vain **Hiljennä**. Puhelimessa niille on vain **Hylkää**, ja ne palaavat itsestään niin kauan kuin niiden syy jatkuu.
    
    The *time to eat* reminder is not sent this way: the watch rings that one by itself.
    
    ## Snooze Alert shortcut
    
    The watch [shows the alarm](#WearOsSmartwatch-phone-alarms) itself; the shortcut is a second way to silence it, with one press. Voit luoda pikakuvakkeen, jolla AAPS:n varoitukset/hälytykset voi torkuttaa. Muting the sound via your watch is convenient and faster without reaching for your phone. Note: you still have to check your alarm message on your phone and handle it accordingly, but you can check that later. When your watch has two buttons, you can assign a key to the `AAPS Snooze Alert` program.
    
    To link the button on the Samsung Watch 4 go to `Settings > Advanced Features > Customize Buttons > Double press > AAPS Snooze Alert`
    
    On a watchface with complications, an **App shortcut** complication set to **AAPS Snooze Alert** does the same with a tap. The [alternative setup of the Complications watchface](#wearos-complications-watchface-setup) uses its top-right slot for it.
    
    ### Snooze xDrip
    
    When you use xDrip and have xDrip installed on the watch, the 'AAPS Snooze Alert' shortcut will also Snooze any xDrip alarm. 
    
    
    ## Performance and battery life tips
    
    Wear OS watches are very power-constrained devices. The size of the watch case limits the capacity of the included battery. Even with recent advancements both on hardware and software side, Wear OS watches still require daily charging.
    
    If an experienced battery span is shorter than a day (from dawn to dusk), here are some tips to troubleshoot the issues.
    
    Main battery-demanding areas are:
    
    * Active display with a backlight on (for LED) or in full intensity mode (for OLED)
    * Rendering on screen
    * Radio communication over Bluetooth
    
    Since we cannot compromise on communication (we need up-to-date data) and want to have the most recent data rendered, most of the optimizations can be done in _display time_ area:
    
    * Stock watchfaces are usually better optimized than custom one, downloaded from the store.
    * It is better to use watchfaces that limit the amount of rendered data in inactive / dimmed mode.
    * Be aware when mixing other Complications, like third party weather widgets, or other - utilizing data from external sources.
    * Start with simpler watchfaces. Lisää yksi komplikaatio kerrallaan ja seuraa, miten ne vaikuttavat akunkestoon.
    * Use a dark theme on the watchface. On OLED displays fewer lit pixels mean less power and less burn-in.
    * Check what performs better on your watch: AAPS stock watchfaces or other watchfaces with AAPS Complications.
    * Observe over a few days, with different activity profiles. Most watches activate the display on glancing, movement and other usage-related triggers.
    * Check your global system settings that affect performance: notifications, backlight/active display timeout, when GPS is activated.
    * Check [list of tested phones and watches](#Phones-list-of-tested-phones) and [ask community](../GettingHelp/WhereCanIGetHelp.md) for other users experiences and reported battery lifetime.
    * **We cannot guarantee that data displayed on watchface or complication is up-to-date**. Viime kädessä Wear OS päättää, milloin kellotaulu tai komplikaatio päivitetään. Even when the AAPS app requests update, the System may decide to postpone or ignore updates to conserve battery. When in doubt and low on battery on watch - always double-check with main AAPS app on phone.
    
    (Watchfaces-troubleshooting-the-wear-app)=
    
    ## Troubleshooting the wear app
    
    If the watch shows no data or old data, first check the connection between the watch and the phone, see [Troubleshooting the AAPS watch - AAPS phone communication](#wear-os-watch-phone-communication). For a watch on Wear OS 5, see also the [general troubleshooting recommendations for Wear OS 5](#wear-os-5-troubleshooting). A complication that does not update has the same causes as a tile or watchface that does not update, so check those first.
    
    ## Additional AAPS custom watchfaces are also available
    
    [Here](../ExchangeSiteCustomWatchfaces/index.md) you can download Zip-Files with custom watchfaces made by other users.
    
    ## Build your own watchface
    
    If you want to build your own watchface, follow the [guide here](../ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md).
    
    Once you have built a custom watchface, you can share your own **AAPS** custom watchface with others, the zip-file can be uploaded in the folder "ExchangeSiteCustomWatchfaces" via a Pull Request into GitHub. During merge of the pull request, the documentation team will extract the CustomWatchface.png file and prefix it with the filename of the Zip-file.
    
    (WearOsSmartwatch-complications-watchface-download)=
    
    ## Tee oma versiosi Complications watchface -kellotaulusta
    
    **Komplikaatiokellotaulu**, jonka **AAPS** asentaa Wear OS 6:een (katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface)), on tehty Samsungin **Watch Face Studio** -työkalulla. Its project file is free to download, so you can change it to your taste, or use it on a watch with Wear OS 5 or older where **AAPS** does not install it:
    
    [Complications watchface (AAPS V4), zip](https://github.com/openaps/AndroidAPSdocs/raw/refs/heads/master/docs/_static/wearos/Complications_watchface_AAPS_V4.zip)
    
    The zip holds four files:
    
    * `AAPS V4_0_2.wfs`: the project. Open it in [Watch Face Studio](https://developer.samsung.com/watch-face-studio/download.html), change what you like, and install it on the watch from there.
    * `com.watchfacestudio.aapsv4.apk`: the watchface as it is, ready to install with [adb](https://developer.android.com/tools/releases/platform-tools): `adb install com.watchfacestudio.aapsv4.apk` with the watch connected over ADB debugging.
    * `README.txt`: the two recommended complication setups, the same as on the [Wear OS page](#wearos-complications-watchface-setup).
    * `AAPS V4.png`: a preview.
    
    ```{admonition} Tämä ei ole mukautettu kellotaulu
    :class: note
    Zip-tiedosto ei ole **Wear**-lisäosan **Lataa kellotaulu** -toiminnolla ladattava mukautettu kellotaulu, eikä puhelin voi asentaa sitä. It must be unzipped and installed on the watch with Watch Face Studio or adb, as above.