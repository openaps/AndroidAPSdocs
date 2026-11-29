# Reviewing your data

## AAPS History Browser

**AAPS** keeps all your history (**BG**, treatments, basal, targets, **Profile Switch**, …) in a local database on the phone. This database is not part of the [settings export](../Maintenance/ExportImportSettings.md). Voit tarkastella sitä itse **AAPS**:ssä alla kuvatuilla **Historiaselain**- ja **Tilastot**-näkymillä. For long-term reviews and reports, upload your data to [Nightscout](../SettingUpAaps/Nightscout.md) or [Tidepool](../SettingUpAaps/Tidepool.md).

**AAPS**:n historiaa voi tarkastella **Historiaselain** -näkymässä: avaa **valikko** (☰) ja valitse **Historiaselain**.

![History browser](../images/v4/Screens/history_browser.png)

- Tap the **date card** to pick the day you want to review.
- The graphs open zoomed out to show the **whole selected day**. Pinch to zoom in on part of it.
- Siirry päivä taaksepäin tai eteenpäin nuolilla **<** ja **>**, ja palaa nykyiseen päivään painikkeella **Nyt**.
- The graphs show the same data as the main screen graphs (BG, treatments, basal, IOB, COB, activity, deviations...).

(reviewing-statistics)=
## AAPS Statistics

**AAPS** provides basic monitoring statistics.

Most values are referenced by ADA 2023 [recommendations](https://diabetesjournals.org/care/article/46/Supplement_1/S97/148053/6-Glycemic-Targets-Standards-of-Care-in-Diabetes).

Avaa ne avaamalla **valikko** (☰) ja valitsemalla **Tilastot**.

![Valikko, jossa Tilastot](../images/Maintenance/statistics.png)

**Tilastot**-näkymässä on neljä välilehteä: **Insuliini**, **Aika tavoitealueella**, **Glukoosi** ja **Kierto**. Tap a tab, or swipe left or right to move between them.

(reviewing-tdd)=
### Insuliini-välilehti: Päivän kokonaisinsuliiniannos

**Päivän kokonaisinsuliiniannos** -kortti näyttää yhden rivin kultakin edelliseltä päivältä (enintään viikon ajalta), jolta **AAPS**:llä on insuliinitietoja, sitten niiden keskiarvon (**Keskiarvo**) ja sitten tähänastisen päivän (**Tänään**). Heti **AAPS**:n asentamisen jälkeen näkyy vain **Tänään**. The columns are:

- **Basaali**: vain basaali.
- **Bolus**: the sum of bolus treatments and SMBs.
- **TDD yhteensä**: päivän kokonaisinsuliiniannos (**TDD**), eli päivän aikana annosteltujen bolus- ja basaali-insuliinien summa.
- **Hiilihydraatit**: syötetyt hiilihydraatit ja eCarbs-hoidot.

The **TDD** section is calculated when you open the page and takes a few seconds to compute. Laske uudelleen napauttamalla **Laske uudelleen**.

![Tilastot: Insuliini-välilehti ja Päivän kokonaisinsuliiniannos](../images/Maintenance/statistics2.png)

The **TDD** is your bolus plus basal insulin per day. Some doctors use - especially for new pumpers - a basal-bolus ratio of 50:50: the total base basal (**TBB**, the sum of your basal rates over 24 hours) should then be about half of the TDD. Others prefer a TBB of 32 % to 37 % of the TDD.

Like most rules of thumb, this is of limited real validity. Your diabetes may vary!

### Aika tavoitealueella -välilehti

Time In Range (**TIR**): 70-180 mg/dL or 3.9-10 mmol/L.

**TIR** information is available for 7 and 30 days, depending on the amount of data available within the **AAPS** database.

Time In Tight Range (TITR) 70-140 mg/dL or 3.9-7.8 mmol/L statistics are available below (the screen shows this range as 70-141).

**Discuss targets with your endo**

Your diabetes may vary. Any suggested targets should be discussed with your endocrinologist or supporting medical team. If used correctly, AAPS’ statistics can be an effective tool to follow __BG__ trends and monitor progress.

![Statistics](../images/Maintenance/statistics3.png)

Below, the **Dexcom TIR** card shows detailed 14 days **TIR** statistics.

**SD**: keskihajonta, verensokerin vaihtelun [mittari](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3125941/) (suurin = huonoin).

HbA1c: the estimate of the resulting glycated hemoglobin, based on the average of CGM measurements. This is an indicative value that might not match blood HbA1c tests.

![Statistics](../images/Maintenance/statistics4.png)

(reviewing-statistics-agp)=
### Glukoosi-välilehti: Ambulatorinen glukoosiprofiili (AGP)

**Ambulatorinen glukoosiprofiili** (**AGP**) näyttää, miten glukoosiarvosi tavallisesti vaihtelevat päivän aikana. Valitse ajanjakso yläreunan painikkeilla: **Tänään**, **24 h**, **7 pv**, **30 pv** tai **90 pv**.

- **The chart**: one day from midnight to midnight. Viiva on mediaani (**Mediaani**): puolet lukemistasi kyseisellä tunnilla oli pienempiä ja puolet suurempia. Around it, one band holds the middle half of your readings (**25–75%**) and a wider band most of them (**10–90%**). A narrow band means your glucose is similar from day to day at that hour. Katkoviivat merkitsevät arvoja **ALARAJA**, 140 mg/dL (7,8 mmol/L) ja **YLÄRAJA**.
- **Glukoositasapainon yhteenveto**: aika tavoitealueellasi, tiukalla tavoitealueella (70–140 mg/dL tai 3,9–7,8 mmol/L), tavoitealueen yläpuolella ja alapuolella, sitten glukoosisi keskiarvo (**Keskiarvo**) ja mediaani (**Mediaani**). Tavoitealueesi on asetuksissa [Näytettävä alue](#Preferences-range-for-visualization) määritetty **ALARAJA** ja **YLÄRAJA**.
- **eA1c** and **GMI**: two estimates of HbA1c calculated from your CGM readings, shown in % with the same value in mmol/mol below it. Like the HbA1c above, they might not match your blood HbA1c tests.
- **SD** (keskihajonta) ja **CV** (variaatiokerroin): kuinka paljon glukoosisi vaihtelee. A lower value means steadier glucose.
- **Päivät**: kuinka monen päivän CGM-tietoja käytettiin.

![Tilastot: Glukoosi-välilehti ja AGP-kuvaaja](../images/Maintenance/statistics_agp.png) ![Tilastot: Glukoositasapainon yhteenveto ja glukoosimittarit](../images/Maintenance/statistics_agp2.png)

Below the AGP, the **Glucose Pentagon (CGP)** card draws five measures of your last 14 days of glucose as a pentagon. A smaller pentagon means better glucose control.

![Tilastot: Glukoosiviisikulmio](../images/Maintenance/statistics_cgp.png)

### Kierto-välilehti: TDD-jaksokuvio

**TDD-jaksokuvio** näyttää päivittäiset insuliinin kokonaismääräsi päällekkäin 28 päivän jaksoissa, jotta huomaat toistuvat mallit. Jokainen sykli piirretään viivana (**Yksittäiset kierrot**) yhdessä niiden keskiarvon kanssa.

- **Raaka TDD** / **Puhdistettu TDD**: valitse päivän kokonaisinsuliiniannos sellaisenaan kuin se annosteltiin tai TDD, josta on vähennetty hiilihydraateille annettu insuliini.
- **Kierron siirtymä**: siirtää syklin alkua (0–27 päivää).

![Tilastot: Kierto-välilehti ja TDD-jaksokuvio](../images/Maintenance/statistics_cycle.png)

At least 56 days of data (2 cycles) are needed. Jos tietoja on vähemmän, kortti näyttää viestin **Ei tarpeeksi tietoja (2 kiertoon tarvitaan vähintään 56 päivää)**. Kuvio lasketaan vasta, kun avaat **Kierto**-välilehden, koska se lukee 168 päivän tiedot.

(aaps-screens-treatments)=
## Hoitohistoria

Avaa päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Hoitohistoria**. In this view, you can view and alter the history of the following treatments, each on its own tab (swipe the tab row to see all of them):

* Hiilihydraatit ja bolus
* [Extended bolus](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
* Temp basal
* [Temporary target](../DailyLifeWithAaps/TempTargets.md)
* [Profiilin vaihto](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
* Careportal: notes and careportal entries
* Running mode : history of loop status
* User entry: other notes that are not sent to Nightscout

At the end of each line, small icons show where the data comes from or has been sent to:
* **Nightscout** icon (the Nightscout logo): the data comes from or has been recorded to Nightscout
* **Pump** icon: the data comes from the pump history (it has been processed by the pump)
* **Trash can** icon: the entry has been deleted (it is shown only when you display deleted entries with the **eye** icon at the top right)

(screens-bolus-carbs)=
### Hiilihydraatit ja bolus

![Carbs & bolus](../images/Maintenance/TreatmentsView1.png)

On this tab you can view the bolus and carbs log. Each bolus (line **1**) shows the remaining associated IOB next to the insulin amount. The origin of the bolus can be either :
* Meal (manually entered through the Insulin, Quick Wizard or Bolus Wizard buttons)
* SMB, when using the SMB Functionality

The carbs entries (line **2**) are shown with their amount in grams.

Jos olet laskenut insuliiniannoksen [boluslaskurilla](#aaps-screens-bolus-wizard), voit painaa bolusrivin tekstiä ”Laskuri” nähdäksesi, miten bolus laskettiin.

Depending on the pump used, insulin and carbs can be shown in one single line, or will result in multiple lines: one for the calculation detail, one for the carbs, one for the bolus itself.

Hoitohistoria-näkymän avulla voit korjata virheelliset hiilihydraattimerkinnät (_esim._ jos arvioit hiilihydraatit liian suuriksi tai pieniksi). Note that it is not possible to edit an existing entry, you need to follow the following process:

1. Check and remember actual COB and IOB on the main screen.
2. Depending on pump, carbs might be shown together with insulin in one line or as a separate entry (i.e. with Dana RS).
3. Remove the entry with the faulty carb amount: press the trashcan icon, select the lines to remove, and then press the trashcan icon again to finalize.
4. Make sure carbs are removed successfully by checking COB on the main screen again.
5. Do the same for IOB if there is just one line including carbs and insulin.

   → If carbs are not removed as intended, and you add additional carbs as explained here (6.), COB will be too high and that might lead to too high insulin delivery.

6. Syötä oikea hiilihydraattimäärä uudelleen (alanavigoinnin **Hoidot → Hiilihydraatit** tai [pikatoimintopalkin](#quicklaunch) **Hiilihydraatit**-painike) ja varmista, että asetat oikean tapahtuma-ajan.
7. If there is just one line including carbs and insulin you have to add also the amount of insulin. Make sure to set the correct event time and check IOB on the main screen after confirming the new entry.

### Temp basal

![Tilapäinen basaali](../images/Maintenance/TreatmentsView2.png)

The **temp basals** applied by the loop are shown here. When there is still an impact on the IOB for an entry, the information is shown next to the rate (line **1**). It can be:
* Positive IOB if the temp basal was higher than the one set in the Profile
* Negative IOB for a zero-temp (as on line **1**) or if the temp basal was lower than the one set in the Profile

Deleting the entries only affects your reports in Nightscout and will probably distort your real IOB - it is not recommended.

On the left of a line, a red S means “Suspend”: it happens when basal is not currently delivered. This is a normal situation when in the process of changing a pod, for example.

### Temporary target

![Temporary target](../images/Maintenance/TreatmentsView3.png)

The history of temporary targets can be seen here.

### Profiilin vaihto

![Profile Switch](../images/Maintenance/TreatmentsView4.png)

The history of profile switches can be seen here. You may see multiple entries each time you switch profile : line **1**, stored both in NS and Pump History, corresponds to the actual switch. Line **2**, stored in Nightscout but not in Pump History, corresponds to the request of a profile switch made by the user.

Deleting the entries only affects your reports in Nightscout and will never actually change the current profile.

Voit kopioida **profiilin vaihdon** rivillä **2** näkyvällä **Kloonaa**-painikkeella. See [Your AAPS Profile > Manage your profiles](#your-aaps-profile-clone-profile-switch) for more information.

### Careportal

![Care portal](../images/Maintenance/TreatmentsView5.png)

This tab shows all notes and careportal entries recorded in Nightscout.

(AapsScreens-running-mode)= (aaps-screens-running-mode)=
### Käyttötila

![Käyttötila](../images/Maintenance/TreatmentsView6.png)

This tab shows the history of [loop status](#AapsScreens-loop-status) changes: open, closed, LGS, suspend, disconnect.

### User entry

![User entry](../images/screens/treatments_user_entry.png)

This tab lists the actions made in **AAPS** by the user or by an **Automation** (loop mode changes, profile switches, treatments, settings exports...). These entries are not sent to Nightscout.

------

## What is the difference between Nightscout vs Tidepool?

Nightscout can facilitate the user’s storage of **AAPS’** data and offers a wide range of [reporting tools](https://nightscout.github.io/nightscout/reports/).

Whereas, Tidepool allows the user to [review their data](https://www.tidepool.org/viewing-your-data) and provides [simple sharing with your endo team](https://www.tidepool.org/providers/how-it-works#tidepool-data-platform).