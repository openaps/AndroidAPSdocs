# AAPS screens

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## The main screen

![Main screen](../images/main/Home_Homescreen.png)

This is the first screen you will come across when you open **AAPS**, and it contains most of the information that you will need day to day.

### Section A - Top bar

* Vasemmalla oleva **valikko** (☰) avaa sivuvalikon, jossa ovat muun muassa **Hoitohistoria**, **Historiaselain**, **Tilastot**, **Profiiliapuri**, **Ylläpito**, **Ohjattu käyttöönotto** ja **Kokoonpano**.
* **Hakupalkki** löytää asetukset, valintaikkunat ja dokumentaation — ala vain kirjoittaa (katso [Yleinen haku](../DailyLifeWithAaps/GlobalSearch.md)).
* Oikealla oleva **Asetukset**-kuvake (ratas) avaa kaikki [asetukset](../SettingUpAaps/Preferences.md).

(aaps-screens-profile--target)=

### Section B - Status block

#### Current blood glucose

The latest blood glucose reading from your CGM is shown in the big circle on the left, together with the difference to the previous reading (delta) and the age of the reading.

The color of the BG value reflects the status to the defined [range](#Preferences-range-for-visualization).

* green = in range
* red = below range
* yellow = above range

![BG circle in range, green](../images/main/Home_Delta.png) ![BG circle above range, yellow](../images/main/Home_Delta_high.png) ![BG circle below range, red](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### Loop status

![Loop status](../images/main/main_loop_status.png)

Next to the BG circle, an icon shows the running mode of the loop (from top to bottom in the picture):

1. Green circle = [closed loop](#KeyAapsFeatures-ClosedLoop), loop running
2. Purple circle with dotted line = [low glucose suspend (LGS)](#KeyAapsFeatures-LGS)
3. Blue circle with dotted line = [open loop](#KeyAapsFeatures-OpenLoop)
4. Red circle with cross = loop disabled (not working permanently)
5. Red pause icon = loop suspended (temporarily paused but basal insulin will be given) - remaining time is shown next to the icon
6. Grey circle with plug = pump disconnected (temporarily no insulin dosage at all) - remaining time is shown next to the icon

Press the icon to open the Loop dialog. The dialog's content depends on the current state:

* Kun loop on **käynnissä** (closed, open tai LGS), voit vaihtaa käyttötilaa (Closed Loop, Low Glucose Suspend, Open Loop tai Poista loop käytöstä), **keskeyttää** loopin tai **irrottaa** pumpun valitsemaksesi ajaksi.
* While the loop is **disabled**, you can re-enable it by selecting a running mode, or disconnect the pump.
* Kun loop on **keskeytetty**, voit **jatkaa** sitä, irrottaa pumpun tai pidentää keskeytystä valitsemalla uuden keston kohdasta **Keskeytä loop**.
* Kun pumppu on **irrotettu**, voit **yhdistää** pumpun uudelleen tai pidentää irrotusta valitsemalla uuden keston kohdasta **Irrota pumppu**.

When you extend a suspension or a disconnection, the new duration **starts from now**: it replaces the remaining time, it is not added to it. You do not have to resume or reconnect first.

The dialog while the loop is running in closed loop:

![Loop dialog in closed loop](../images/loop/loop_dialog_closed_loop.png)

Valintaikkuna, kun loop on keskeytetty: **Jatka** ja kestot keskeytyksen pidentämiseen:

![Loop dialog while the loop is suspended](../images/loop/loop_dialog_suspended.png)

Valintaikkuna, kun pumppu on irrotettu: **Yhdistä pumppu uudelleen** ja kestot irrotuksen pidentämiseen:

![Loop dialog while the pump is disconnected](../images/loop/loop_dialog_disconnected.png)

The dialog in Low Glucose Suspend, in open loop and while the loop is disabled only differs in the running modes it offers:

![Loop dialog in Low Glucose Suspend](../images/loop/loop_dialog_lgs.png)

![Loop dialog in open loop](../images/loop/loop_dialog_open_loop.png)

![Loop dialog while the loop is disabled](../images/loop/loop_dialog_disabled.png)

This is how the main screen looks in each mode. The color band at the top of the graph changes at the time of the switch.

Low Glucose Suspend:

![Main screen in Low Glucose Suspend](../images/main/main_screen_loop_lgs.png)

Open loop:

![Main screen in open loop](../images/main/main_screen_loop_open.png)

Loop disabled:

![Main screen with the loop disabled](../images/main/main_screen_loop_disabled.png)

Loop suspended — the remaining time is shown next to the icon:

![Main screen with the loop suspended](../images/main/main_screen_loop_suspended.png)

Pump disconnected — the remaining time is shown next to the icon. Hoitopainikkeet pysyvät pikatoimintopalkissa, joten voit edelleen kirjata kynällä annetun insuliinin tai hiilihydraatit:

![Main screen with the pump disconnected](../images/main/main_screen_pump_disconnected.png)

A validation is required after each selection.

```{admonition} Alarm: the pump did not accept the zero temp basal :class: warning While the pump is disconnected, **AAPS** keeps a zero temporary basal on the pump and sets it again if it is missing. Jos tämä ei vieläkään onnistu 10 minuutin kuluttua, **AAPS** antaa kiireellisen hälytyksen: *”Pumppu ei hyväksynyt nollabasaalia. Se saattaa yhä antaa basaali-insuliinia. Tarkista pumppu.”* Hälytys toistuu 15 minuutin välein, kunnes tilapäinen nollabasaali on asetettu tai irrotus päättyy. If you see it, check your pump: it may be delivering basal insulin although **AAPS** shows it as disconnected.

    <br />Huomaa: tarjolla olevat tilat riippuvat siitä, miten pitkälle olet edennyt [tehtävissä](../SettingUpAaps/CompletingTheObjectives.md) — Closed Loop ja LGS tulevat käyttöön vasta, kun suoritat niitä.
    
    (aaps-screens-bg-warning-sign)=
    #### BG warning sign
    
    If **AAPS** detects a problem with the BG readings it receives, a shortcut to your BG source (named after it, for example **xDrip+ BG**) appears in the bottom bar of the main screen, with a red warning badge. Tap it to open the [BG source screen](#aaps-screens-bg-source).
    
    ##### Duplicate BG data
    
    The red warning sign is signaling you to get active immediately: You are receiving **duplicate BG data**, which prevents the loop from doing its work right. **AAPS** cannot calculate your BG trend reliably from duplicated readings, so it stops correcting.
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the loop icon turns purple.
    
      ![Kaksinkertaiset verensokeritiedot: LGS-loop-kuvake ja verensokerilähteen pikakuvake punaisella varoitusmerkillä](../images/bg_warn_red.png)
    
    Paina loop-kuvaketta: yläreunan **Rajoitukset**-kortti kertoo syyn: ”BgQualityCheck: LGS-tila verensokerilähteen kaksoisarvojen vuoksi”.
    
      ![Running mode dialog: LGS due to doubled values](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} Your loop is running in Low Glucose Suspend
    :class: note
    Your loop keeps running, but only to protect you against lows: **AAPS** can still reduce or suspend your basal, and it will not give any correction insulin until you solve this issue !
    

You need to find out why you get duplicate BGs:

* Is Dexcom bridge enabled on your Nightscout site? Disable the bridge by going to the administration panel of your Nightscout instance, edit the "enable" variable and remove the "bridge" part there. (For Heroku [details can be found here](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Do multiple sources upload your BG to Nightscout? If you use the BYODA app, enable the upload in **AAPS** but do not enable it in xDrip, if you use that.
* Do you have any followers that might receive your BG but do also upload it again to your Nightscout site?
* Viimeinen keino: valitse [NSClient-asetuksissa](#Preferences-nsclient) synkronointiasetukset ja poista käytöstä asetus ”Vastaanota CGM-tiedot NS:stä”.

To remove the warning immediately and get your loop correcting again, delete the duplicate entries from the BG source screen: tap the shortcut in the bottom bar. The duplicate reading is highlighted in red. Long press a reading to start selecting, tick the duplicates and tap the trash icon at the top right.

![BG source screen: duplicates selected for deletion](../images/main/bg_source_delete_duplicates.png)

However, when there are a lot of duplicates, it might be easier to

* [backup your settings](../Maintenance/ExportImportSettings.md),
* reset your database in the maintenance menu and
* [import your settings](../Maintenance/ExportImportSettings.md) again

    {admonition} Switch back to Closed Loop yourself
    :class: important
    **AAPS** does not return to **Closed Loop** on its own once the duplicates are gone. Press the loop icon on the main screen and select **Closed Loop** again.

##### Flat BG data

With some BG sources (Libre 1, AiDEX, Glutec, Medtronic and sources that do not report their sensor type), **AAPS** also checks for readings that do not change: if your BG has changed by less than 2 mg/dL (0.1 mmol/L) for 45 minutes, the data is considered wrong. The BG source shortcut then shows a red flat-trend badge, and the loop stops any high temporary basal and gives no correction insulin until the readings change again. Check your sensor and the app that sends the readings.

##### Irregular BG data

When readings arrive at irregular intervals or some are missing, **AAPS** recalculates 5-minute values from the readings it has. This happens for example after a sensor change, or with Libre sensors, whose timing slips a minute or two every few hours. The loop keeps working and you do not have to take any action. **AAPS** 4 no longer shows a yellow warning sign for this.

#### Current Profile

The current profile is displayed next to the star icon.

Tap the profile name to open the [Profile screen](#aaps-screens-profile), where you can view the profile details and [switch between different profiles](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).

To **change the profile percentage** (and its duration), tap the profile name, then tap the round **▶** (Activate) button at the bottom right of the Profile screen. In **AAPS** 3.x this screen opened with a long press on the profile name; in **AAPS** 4 a long press does nothing. Step by step: [Change the Profile Percentage](#ProfileSwitch-change-percentage).

![Profile with an active profile switch](../images/main/main_profile_switch.png)

1. Regular display with a standard profile activation.
2. Profile switch with a specific percentage of 90% and a remaining duration of 9 minutes — the profile name turns yellow while a temporary profile switch is running.
3. Profiilin vaihto, jossa on 1 tunnin ajansiirto ja jäljellä oleva kesto 9 minuuttia.

#### Target

![Temp target remaining duration](../images/main/main_temp_target.png)

The current target blood glucose level is displayed below the profile name.

Short press the target to open the **[Temporary Target](../DailyLifeWithAaps/TempTargets.md)** screen.

1. Regular display: the target range defined in your profile.
2. If a temp target is set, the target turns yellow/orange with the icon of the used preset, and the remaining time in minutes is shown in brackets.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Visualization of Dynamic target adjustment

When using the [SMB algorithm](#Config-Builder-aps) and [Autosens](#Open-APS-features-autosens) functionality, **AAPS** can dynamically adjust your target based on sensitivity.

Enable either one or both of the following options in [OpenAPS SMB settings](#Preferences-openaps-smb-settings):

* ”Herkkyys nostaa tavoitetta” ja/tai
* ”Resistenssi laskee tavoitetta”

If **AAPS** detects resistance or sensitivity, the target will change from what is set from profile, and the displayed target changes color to indicate the adjustment.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, basal and sensitivity

![IOB, COB, basal and sensitivity](../images/main/main_iob_cob_basal_sensitivity.png)

1. **Ruisku**: insulin on board (IOB) - amount of active insulin inside your body  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * IOB may be negative if there have recently been periods of reduced basal.
    * Press the chip to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **Vilja**: [aktiiviset hiilihydraatit (COB)](../DailyLifeWithAaps/CobCalculation.md) – aiemmin syömäsi hiilihydraatit, jotka eivät ole vielä imeytyneet
3. The teal button on the right reflects the **current basal delivery**: a flat line when the profile basal is running, a changed icon while a temporary basal rate is active
4. The **percentage row** shows the current sensitivity ([Autosens](#Open-APS-features-autosens) / [DynamicISF](../DailyLifeWithAaps/DynamicISF.md)). When the loop changes your ISF, the row also shows the profile ISF, an arrow and the ISF the loop uses now, for example "80% 2.0 ↗ 2.5". Press it to see the Autosens value and the effective ISF (second dialog in the picture). If the loop works with a different value than the last Autosens result (for example because a temp target changes your sensitivity), the dialog also shows that value as **Autosens in algorithm**. When Autosens is off, the loop keeps your profile ISF and no effective ISF is shown.

The IOB dialog, opened by pressing the IOB chip:

![IOB dialog with bolus IOB and basal IOB](../images/main/main_chip_iob.png)

Press the teal button to see the temporary basal rate that is running, when it started and how long it has been running:

![Temp basal dialog](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Carbs required

![Carbs required shown in the COB chip](../images/main/main_screen_carbs_required.png)

Carbs suggestions are given when the reference design detects that it requires carbs.

This is when the oref algorithm thinks it can't rescue you by zero-temping, and you will need carbs to fix.

The carb notifications are much more sophisticated than the bolus calculator ones. You might see a carbs suggestion while the bolus calculator does not show missing carbs.

Carb required notifications can be pushed to Nightscout if wished, in which case an announcement will be shown and broadcast.

### Section C - Status row

![Status row](../images/main/main_status_row.png)

The status row gives a visual warning for

* Cannula age
* Insulin age (days reservoir is used) and reservoir level (units)
* Sensor age
* Pump battery age and level (%)

If threshold warning is exceeded, values will be shown in yellow.

If threshold critical is exceeded, values will be shown in red.

The age is always shown in its short form, whatever the screen size: *4h* on the first day, *3d4h* later.

Raja-arvoja voi muuttaa pienestä **Asetukset**-kuvakkeesta, joka näkyy, kun tilarivi on **laajennettu** (oikealla oleva nuoli) — katso [Status lights](#Preferences-status-lights).

Laajennetun tilapaneelin joidenkin rivien lopussa on myös painike vaihdon kirjaamiseen. Se nollaa vastaavan iän: **Sensori**-rivin **Lisää** kirjaa sensorin asettamisen. Jos pumppusi tukee sitä, **Esitäyttö/täyttö** näkyy **Kanyyli**- (tai **Patch-pumppu**-) ja **Insuliini**-riveillä ja **Lisää** **Pumpun paristo** -rivillä.

![Expanded status panel with Prime/Fill on the Cannula and Insulin rows and Add on the Sensor and Pump battery rows](../images/main/main_status_row_expanded.png)

Depending on the pump you use, you may not have all of these icons.

(screens-sensor-level-battery)=

#### Sensor level (battery)

Works for CGM with an additional transmitter such as MiaoMiao 2. (Technically sensor has to send battery level information to xDrip.)

Thresholds can be set in [Status lights](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Section D - Main graph

![Main graph](../images/main/main_graph.png)

The graph shows your blood glucose (BG) as read from your glucose monitor (CGM).

Use scroll and pinch-zoom gestures on the graph to change the visible time frame.

The green area reflects your target range.

This information is also shown on this graph :

* Manual boluses: blue triangle just above the BG curve, pointing down at the reading of that moment, with the insulin amount
* Carbs entries: orange triangle just below the BG curve, pointing up at the reading, with the carb amount. A meal entered with its bolus looks like one marker, split by the reading.
* The triangles come in three sizes (small, medium, large), following the amount compared with the largest of the day. If there is no BG reading at that time (sensor gap), the triangle is drawn at the bottom of the graph.
* BG checks and calibrations: drawn at their own measured value, so you can compare them with the sensor curve
* Target as defined in the profile or modified by temporary target: green line
* Profile switches: star icons at the top of the graph
* Loop status: color band at the top of the graph when the [running mode](#AapsScreens-loop-status) is anything else than closed loop: blue = open loop, purple = LGS, red = loop disabled, yellow = loop suspended, grey = pump disconnected, orange = superbolus (in the screenshot: purple, then yellow). Näiden muutosten historia on luettelossa [Käyttötila](#AapsScreens-running-mode)
* [SMBs](#Open-APS-features-super-micro-bolus-smb) are not drawn on the BG graph (there would be one every few minutes): they are shown on the [IOB graph](#aaps-screens-iob).

Napauta kuvaajassa **Verensokerin mittaus** -merkintää nähdäksesi sen arvon ja muistiinpanon, jos kirjoitit sellaisen.

(aaps-screens-graph-press-and-hold)=

#### See the values at a given time

**Press and hold** the BG graph for a moment to see the values at one reading. A dot marks the nearest reading, a dashed line is drawn at that time in all the graphs, and a pop-up at the top of the graph shows:

* the time and the BG value
* IOB, COB (only when it is above 0 g) and the basal rate at that time — the basal icon shows whether a temporary basal rate was running, as on the main screen
* any bolus, SMB or carbs at that time, with the same triangles as in the graphs

Keep your finger on the screen and move it left or right to go from one reading to the next. You feel a light tick at each reading, and the graph does not scroll while you do this. The pop-up stays for 2 seconds after you lift your finger.

This works the same way on the [additional graphs](#aaps-screens-additional-graphs) below the BG graph (IOB, COB...): press and hold any of them.

![Press and hold the BG graph: the pop-up shows time, BG, IOB and basal](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Clock changes

When the clock of the phone jumped, at a daylight saving change or in a new time zone, a dashed vertical line marks that moment in the BG graph, with a small clock icon at its foot. The same dashed line runs through the [additional graphs](#aaps-screens-additional-graphs) below.

![The clock-change marker: a dashed line with a clock icon, next to the now line](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Activate optional information

Press the **pencil** icon in the top-right corner of the graph to open the graph settings:

![Main graph setting](../images/main/main_graph_settings.png)

* **Graph height** adjusts how tall the graph is drawn.
* **AKT** näyttää kuvaajan päällä insuliinin aktiivisuuskäyrän: yhtenäinen kelta-vihreä viiva <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (älä sekoita sitä keltaiseen pisteviivalla piirrettyyn UAM-ennusteeseen)
* **ENN** näyttää kuvaajan päällä [ennusteviivat](#aaps-screens-prediction-lines) (katso alla)

(aaps-screens-prediction-lines)=

#### Prediction lines

Kun **ENN** on käytössä, AAPS piirtää ennusteensa **pisteviivoina** ”nyt”-viivan oikealle puolelle. Each prediction has its own color. The dark theme uses lighter shades of the same colors, and a line inside the green target range can look slightly greener.

| Line                   | Light theme                                                                                                                       | Dark theme                                                                                                                         | What it predicts            |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| **IOB** (blue)         | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | insulin only                |
| **COB** (orange)       | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | carbs on board              |
| **UAM** (yellow)       | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | unannounced meal            |
| **ZT** (cyan)          | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | zero-temp (insulin stopped) |
| **aCOB** (pale orange) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | older AMA algorithm only    |

When two predictions give the same values, their dots overlap and you only see one of the colors (for example, UAM on top of IOB when BG is flat).

* **COB** line (orange): [carbs on board](CobCalculation.md) (orange is used throughout AAPS for COB and carbs)
    
    Tämä ennusteviiva näyttää, mihin verensokerisi (ei itse COB!) on menossa nykyisten **Profiili**-asetusten perusteella, olettaen että hiilihydraattien imeytymisestä johtuvat poikkeamat pysyvät samoina. This line only appears if there are known COB.

* **IOB** line (blue): insulin on board (blue is used throughout AAPS for IOB and insulin)
    
    This prediction line shows what would happen under the influence of insulin only. For example if you dialed in some insulin and then didn’t eat any carbs.

* **ZT** line (cyan): zero-temp (predicted BG if temporary basal rate at 0% would be set)
    
    This prediction line shows how the BG trajectory line would change if the pump stopped all insulin delivery (0% TBR). The line stops once it rises above your target.
    
    *This line appears only when the [SMB](#Config-Builder-aps) algorithm is used.*

* **UAM** line (yellow): [unannounced meals](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Unannounced meals means that a significant increase in glucose levels due to meals, adrenaline or other influences is detected. Prediction line is similar to the **orange COB line**, but it assumes that the deviations will taper down at a constant rate (by extending the current rate of reduction).
    
    *Tämä viiva näkyy vain, kun käytössä on [SMB](#Config-Builder-aps)-algoritmi, **Ota UAM käyttöön** on päällä OpenAPS SMB -asetuksissa ja verensokeri nousee enemmän kuin pelkkä insuliini selittää.*

* **aCOB** line (pale, see-through orange): accelerated carbohydrate absorption
    
    Similar to COB, but assuming a static 10 mg/dL/5m (0.555 mmol/L/5m) carb absorption rate. Deprecated and of limited usefulness.
    
    *This line appears only when the older [AMA](#Config-Builder-aps) algorithm is used.*

Usually your real glucose curve ends up in the middle of these lines, or close to the one which makes assumptions that closest resemble your situation.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### How AAPS turns predictions into a dosing decision

AAPS doesn't dose insulin based on your current BG alone — every loop cycle (roughly every 5 minutes) it looks at all of the prediction lines above together and works out the safest course of action.

The core rule is **safety first**: if *any* prediction line, in any time frame, dips below your low safety threshold, AAPS issues a zero-temp (0% temporary basal rate) and withholds further insulin, even if your current BG is high. Only once every prediction line stays above that threshold will AAPS consider giving more insulin.

When it is safe to give more insulin, AAPS looks at where BG is ultimately predicted to end up (the **eventual BG**) across the blended predictions, and works out how much correction is needed to bring that eventual BG back to target — delivered either as an increased temporary basal rate, or (if the oref1/[SMB](#Open-APS-features-super-micro-bolus-smb) algorithm is enabled) as a small immediate bolus. If BG is high now but is already trending down enough on its own, AAPS will hold off, or may even reduce the basal rate, rather than add insulin that would only push a later low even lower.

For worked examples of this decision logic with real screenshots, see the [dosing scenarios in the Clinician's guide](#clinicianguide-dosing-scenarios) — they were written for a clinician audience but apply to any AAPS user.

*For the full technical treatment of how these predictions and the resulting dosing decision are calculated, see [OpenAPS's determine-basal documentation](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

#### Basals

A **solid blue** line shows the basal delivery of your pump and reflects the actual delivery over time.

The **dotted blue** line is what the basal rate would be if there were no temporary basal adjustments (TBRs).

When the standard basal rate is given, the area under the curve is shown in dark blue. When the basal rate is temporarily adjusted (increased or decreased), the area under the curve is shown in light blue.

#### Activity

The **thin yellow** line shows the activity of Insulin.

It is based on the expected drop in BG of the insulin in your system if no other factors (like carbs) were present.

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### Section E - Additional graphs

You can activate additional graphs below the main graph. [Yksinkertaisessa tilassa](#preferences-simple-mode) lisäkuvaajat on esiasetettu, eikä niitä voi muuttaa. Poista **Yksinkertainen tila** käytöstä, jos haluat määrittää lisäkuvaajat itse.

The additional graphs follow the main graph: when you scroll or zoom the BG graph, they move with it. A sideways drag on an additional graph also scrolls all the graphs. They have no time labels of their own — read the time on the BG graph.

To configure an additional graph, press the **pencil** icon in its top-right corner:

![Additional graph settings](../images/main/main_additional_graph_settings.png)

Valitse painikkeet (chips), jotka vastaavat tietoja, jotka haluat nähdä tässä kuvaajassa. **Poista**-painike poistaa kuvaajan.

Voit luoda uuden kuvaajan painamalla viimeisen kuvaajan alla olevaa **Lisää kuvaaja** -painiketta ja valitsemalla sen painikkeet samalla tavalla:

![Lisää kuvaaja](../images/main/graph_add.png)

Uusi kuvaaja lisätään muiden alle — tässä toinen lisäkuvaaja, jossa **HERK%** ja **POIK**:

![Main screen with a second additional graph](../images/main/main_screen_additional_graph.png)

Most users find the following configuration of additional graphs to be adequate :

* Graph 1 with IOB, BAS
* Graph 2 with COB, Sensitivity change
* Graph 3 with Deviations and BGI.

#### Absolute insulin (ABS)

Active insulin including boluses **and basal**.

(aaps-screens-iob)=

#### Insulin on board (IOB)

Shows the insulin you have on board (= active insulin in your body). It includes insulin from bolus and temporary basal (**but excludes basal rates set in your profile**).

If there were no [SMBs](#Open-APS-features-super-micro-bolus-smb), no boluses and no TBR during DIA time this would be zero.

SMBs are shown on this graph as blue triangles, in three sizes following the amount compared with the largest SMB of the day.

IOB can be negative if you have no remaining bolus and zero/low temp for a longer time.

Decaying depends on your [DIA and insulin type settings](#Config-Builder-insulin-dia).

#### Carbs On Board (COB)

Shows the carbs you have on board (= active, not yet decayed carbs in your body).

Decaying depends on the [deviations the algorithm detects](../DailyLifeWithAaps/CobCalculation.md).

If it detects a higher carb absorption than expected, insulin would be given and this will increase IOB (more or less, depending on your safety settings).

#### Sensitivity change (SENS%)

Shows the sensitivity that [Autosens](#Open-APS-features-autosens) has detected.

Sensitivity is a calculation of sensitivity to insulin as a result of exercise, hormones etc.

Huomaa, että sinun on oltava [tehtävässä 8](#objectives-objective8), jotta herkkyyden tunnistus/[Autosens](#Open-APS-features-autosens) voi säätää annosteltavan insuliinin määrää automaattisesti. Before reaching that objective, the line in your graph is displayed for information only.

### Variable sensitivity (VSENS)

Shows the sensitivity as calculated by [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Only populated if you use this feature.

(screen-heart-rate-steps)=

#### Heart rate (HR) & Steps

This data may be available when using a [Wear smartwatch](../WearOS/WearOsSmartwatch.md). Enable them on **AAPS** Wear app and give permission for health data.

Steps are drawn as columns, and the heart rate as a curved line that breaks where the watch sent no data.

#### Deviations (DEV)

* **Grey** bars show a deviation due to carbs.
* **Green** bars show that BG is higher than the algorithm expected it to be. Green bars are used to increase resistance in [Autosens](#Open-APS-features-autosens).
* **Red** bars show that BG is lower than the algorithm expected. Red bars are used to increase sensitivity in [Autosens](#Open-APS-features-autosens).
* **Yellow** bars show a deviation due to UAM.
* **Black** bars show small deviations not taken into account for sensitivity

#### Blood Glucose Impact (-BGI)

This line shows the degree to which BG ‘should’ rise or fall based on insulin activity alone.

![Deviations and BGI](../images/main/graph_dev_bgi.png)

It is a good combination to display this line along with the Deviation bars. They share the same scale, but it is a different one than the other optional data, so it is a good idea to display them on a separate graph, as shown above. Comparing the BGI line and the Deviation bars is another way to understand how **BG** fluctuates. Here, at the time marked **1**, the Deviation bars are well above the BGI line: BG rises more than insulin activity alone explains (for example after carbs). At the time marked **2**, the Deviation bars are below zero (red): BG is lower than the algorithm expected.

### Osio F - pikatoimintopalkki

![Pikatoimintopalkki](../images/main/main_quicklaunch_toolbar.png)

Näytön alareunan kelluvassa työkalupalkissa ovat **[Pikatoiminnot](../DailyLifeWithAaps/QuickLaunch.md)**-painikkeesi. Pieni **ratas** avaa pikatoimintojen asetukset, joissa valitset näytettävät painikkeet (hoidot, careportal-merkinnät, CGM-toiminnot, **Hallinta**-paneelin näkymät, [Pikalaskuri](../DailyLifeWithAaps/QuickWizards.md)-painikkeet, [Tilanteet](../DailyLifeWithAaps/Scenes.md) ja muuta).

Yllä näkyy tyypillinen kokoonpano: **Insuliini**, **Hiilihydraatit** ja **Boluslaskuri**.

While the pump is **disconnected**, the treatment buttons stay in the toolbar, for example to record insulin given with a pen (see [Insulin](#aaps-screens-buttons-insulin) below). Samat toiminnot ovat käytettävissä myös alanavigoinnin [Hoidot-paneelissa](#aaps-screens-treatments-sheet).

(aaps-screens-buttons-insulin)=

#### Insulin

![Insulin dialog](../images/v4/Screens/insulin_dialog.png)

To give a certain amount of insulin without using the [bolus calculator](#aaps-screens-bolus-wizard).

Kun otat käyttöön **Aloita Ateria pian -TT** -asetuksen, voit käynnistää automaattisesti [”Ateria pian” -tilapäisen tavoitteen](#TempTargets-eating-soon-temp-target).

Jos et halua antaa bolusta pumpulla vaan kirjata insuliinimäärän (esim. kynällä annetun insuliinin), ota käyttöön ”**Bolus vain kirjataan (pumppu ei annostele sitä)**”. Lisärivi **Aika**, jonka arvo on **Nyt**, antaa sinun kirjata aiemmin pistetyn insuliinin: muuta sitä painikkeilla **-** / **+** tai napauta nuolta kirjoittaaksesi minuutit tai valitaksesi päivämäärän ja kellonajan.

![The Time row, folded](../images/v4/Screens/insulin_dialog_record_only_time.png) ![The Time row, opened with the chevron](../images/v4/Screens/insulin_dialog_time_open.png)

You can use the **+0.5 / +1.0 / +2.0** buttons to quickly increase the insulin quantity. The increment values can be changed in the [Bolus wizard settings](#Preferences-deliver-this-part-of-bolus-wizard-result).

The insulin dialog can be used when the pump is suspended or disconnected as well, e.g. to record insulin injected with a pen. Tällöin ”**Bolus vain kirjataan (pumppu ei annostele sitä)**” on pakotettu päälle (näkyy punaisena), ja näkyviin tulee lisäkenttiä insuliinityypin valintaan sekä **Aika**-siirtymä aiemmin pistetylle insuliinille:

![Insulin dialog with pump disconnected](../images/main/insulin_dialog_pump_disconnected.png)

#### Carbs

![Carbs dialog](../images/v4/Screens/carbs_dialog.png)

To record carbs without bolusing.

Certain [pre-set temporary targets](#TempTargets-hypo-temp-target) (Hypo, Eating soon, Activity) can be started directly with the switches on top.

**Hiilihydraattien aika**: milloin syöt tai olet syönyt hiilihydraatit.

**Kesto**: käytetään [”jatkettuihin hiilihydraatteihin”](ExtendedCarbs.md). This row is folded, so that you do not type the grams into it by mistake: use **-** / **+** to change it, or tap the chevron to open it and type a value.

You can use the **+5 / +10 / +20** buttons to quickly increase the carb amount.

#### Pikalaskuri

Easily enter amount of carbs and set calculation basics with a single pre-configured button.

Tiedot määritetään kohdassa [Pikalaskuri](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Section G - Bottom navigation

The bottom navigation bar gives access to:

* **Hoidot** — pikatoimintopaneeli, jossa ovat hoitotoimintosi:
    
    ![Hoidot-paneeli](../images/v4/Screens/treatments_sheet.png)

* **Tilanteet** — näkyy vain, jos sinulla on vähintään yksi [tilanne](../DailyLifeWithAaps/Scenes.md) tai **Automaatio**-sääntö, joka on merkitty **Käyttäjän toiminto** -toiminnoksi. Se avaa paneelin, josta voit käynnistää ne; kohdat, joita ei voi käynnistää juuri nyt, näkyvät himmennettyinä, ja syy kerrotaan. Paneelin yläreunan **kynä** avaa kohdan **Hallinta → Tilanteet**.

* **Hallinta** — keskus kaikelle, mitä hallinnoit **AAPS**:ssä: Profiili, Insuliiniasetukset, Tilapäinen tavoite, Pikalaskuri, Tilanteet, Automaatio, Ruoka, Pistokohtien kierto, Pumppu ja Valtuutetut clientit. Below them are device and basal actions such as Sensor Insert and Temp Basal. Jotkin kohdat näkyvät vain, kun ne koskevat kokoonpanoasi — esimerkiksi Esitäyttö/täyttö ja pariston vaihto riippuvat pumpustasi, ja Tilapäinen basaali, Jatkettu bolus sekä Careportal-merkinnät on piilotettu [yksinkertaisessa tilassa](#preferences-simple-mode):
    
    ![Hallinta-paneeli](../images/v4/Screens/manage_sheet.png)

* **Tehtävät** — edistymisesi [tehtävissä](../SettingUpAaps/CompletingTheObjectives.md). Merkki näyttää, kuinka monta on suoritettu. This item disappears once all objectives are finished, and is not present on **AAPSClient**.

(aaps-screens-notifications)=

#### Notifications

A **notification bubble** may appear above the bottom bar, on the right. It collects the active notifications of **AAPS**; the small number shows how many there are. Its color follows the most important one: red for an urgent message, green for a simple information.

![Main screen with the notification bubble](../images/main/main_screen_notification_bubble.png)

Napauta kuplaa avataksesi **Ilmoitus**-paneelin. Each message shows the time it was raised. Poista viesti painamalla sen alla olevaa **Hylkää**-painiketta. Joissakin viesteissä on sen sijaan toinen painike, joka vie sinut huomiota vaativaan asetukseen.

![Notification panel with one message and its Dismiss button](../images/main/notification_panel.png)

![Notification panel](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## Bolus Wizard

![Bolus wizard](../images/v4/Screens/bolus_wizard.png)

When you want to make a meal bolus, this is where you will normally make it from.

### Section I

**Laskelma**-otsikko näyttää lasketun boluksen. If the amount of insulin on board already exceeds the calculated bolus then it will just display the amount of carbs still required.

The bolus calculator can be used whatever your current **BG**, including when it is too high or too low. If **BG** is above target, a correction is added to the meal bolus. If **BG** is below target, the bolus is reduced and, if the insulin already on board is more than needed, the calculator tells you how many carbs are still required instead of proposing insulin.

The icon row below the header shows which inputs enter the calculation (BG, trend, IOB, temporary target, COB). Pressing an icon enables / disables this entry from the calculation; the **(i)** icon shows the detailed numbers behind the calculation.

#### Combinations of COB and IOB and what they mean

* For safety reasons, the IOB input cannot be disabled when COB is enabled as you might run the risk of too much insulin as **AAPS** is not accounting for what’s already given.
* If you enable COB and IOB, unabsorbed carbs that are not already covered with insulin + all insulin that has been delivered as TBR or SMB will be taken into account.
* If you enable IOB without COB, **AAPS** takes account of already delivered insulin but won’t cover that off against any carbs still to be absorbed. This leads to a 'missing carbs' notice.
* If you bolus for **additional food** shortly after a meal bolus (e.g. additional dessert) it can be helpful to **disable all inputs**. This way just the new carbs are being added as the main meal won't necessarily be absorbed so IOB won't match COB accurately shortly after a meal bolus.
* For safety reasons, a **temporary target** is only included in the calculation if you enable its input manually.

(AapsScreens-section-j)=

### Section J - Entry fields

Kirjoita **Hiilihydraatit**-kenttään arviosi niiden hiilihydraattien määrästä **grammoina**, joille haluat antaa bolusta. Kentän alla olevilla **+**-painikkeilla voit lisätä hiilihydraatteja nopeasti. **AAPS** toimii vain grammoilla: jos lasket leipäyksikköinä tai vaihtoyksikköinä (*esim.* DAFNE-menetelmän ”CHO”-yksiköt), muunna ne grammoiksi ennen syöttämistä. See the [note about bread units](#your-aaps-profile-insulin-to-carbs-ratio) on the profile page.

#### Carbs type: bread, cake or pizza

**Hiilihydraatit**-kentän alla olevat **Leipä**-, **Kakku**- ja **Pizza**-painikkeet kertovat **AAPS**:lle, kuinka nopeasti ateria imeytyy. **Kakku**- ja **Pizza**-valinnoilla bolus kattaa nyt vain osan hiilihydraateista, ja loput lisätään myöhemmin eCarbs-merkintöinä. See [Carbs type: bread, cake or pizza](#AapsScreens-carbs-type) on the Extended carbs page for the percentages and timing.

**Korjaus**-rivillä voit muuttaa lopullista annosta, jos siihen on jokin syy.

Vain **Hiilihydraatit**-kenttä on aina auki. Muut rivit (**Korjaus**, **Hiilihydraattien aika**, **VS** ja **Käytä prosenttiosuutta**) ovat suljettuina: ne näyttävät arvonsa **-** / **+**-painikkeiden kanssa, joten voit muuttaa arvoa pienin askelin. Tap the chevron to open a row and type a value, and tap it again to close the row. Näin vältät kirjoittamasta grammoja vahingossa **Korjaus**-kenttään.

![Folded rows in the bolus wizard](../images/v4/Screens/bolus_wizard_bottom.png)

Napauta mitä tahansa kohtaa **Profiili**-rivillä avataksesi profiiliesi luettelon, ja napauta sitten nimeä käyttääksesi sitä profiilia tässä laskennassa.

![The list of profiles in the bolus wizard](../images/v4/Screens/bolus_wizard_profile_list.png)

**Hiilihydraattien aika** -kenttä on esiboluksen antamista varten: sillä voit kertoa järjestelmälle, että hiilihydraatteja on odotettavissa vasta jonkin ajan kuluttua. You can put a negative number in this field if you are bolusing for past carbs.

**Aseta hälytys** (syömismuistutus): kun syötät tulevan syöntiajan, näkyviin tulee ”**Aseta hälytys**” -kytkin, jotta saat annettuna aikana muistutuksen syödä **AAPS**:ään syöttämäsi hiilihydraatit:

![Set alarm for future carbs](../images/v4/Screens/bolus_wizard_set_alarm.png)

The reminder starts when the bolus has been delivered. Sen ollessa käynnissä päänäytön **Aika syödä** -palkki laskee aikaa alaspäin, ja siinä ovat painikkeet **Lopeta** ja **+5 min**. **+5 min** moves the end of the wait five minutes later, and the bar shows the total wait. When the time has come, the reminder rings with its own sound, a soft kitchen timer. Hälytysnäytössä on **Hiljennä hälytys** (näyttö pysyy auki) ja **Hiljennä ja sulje** -painikkeiden lisäksi **+5 min**, joka aloittaa uuden viiden minuutin odotuksen. Kun muistutus on soinut, palkissa lukee *Aika on kulunut*, ja siinä ovat **+5 min** ja **Hylkää**. **Hiljennä ja sulje** poistaa myös palkin. Kun muistutus on käynnissä, puhelimen ilmoitus kertoo, milloin muistutus soi, esimerkiksi *Soi klo 19.25*, ja näyttää jäljellä olevan ajan otsikossaan; kello ei näytä tätä ilmoitusta toiseen kertaan. The bar and the alarm are also shown on **AAPSClient**, and on the [watch](#WearOsSmartwatch-wizard-carb-time). Muistutus ei luo ajastinta puhelimesi kellosovellukseen. Jos Android ei anna **AAPS**:n asettaa hälytyksiä, laskuri pyytää sinua sallimaan **AAPS**:lle *Hälytykset ja muistutukset* -oikeuden Androidin asetuksissa. The bell is not offered for a carb time in the past.

![The Time to eat bar on the main screen, with +5 min and Stop](../images/main/main_eat_reminder_bar.png)

![Aika syödä -hälytysnäyttö: +5 min, Hiljennä hälytys, Hiljennä ja sulje](../images/main/eat_reminder_alarm.png)

**VS**-kentässä on tavallisesti valmiina CGM:si viimeisin lukema. If you don't have a working CGM then it will be blank. Kun lukema on tuore, **VS**-rivi pysyy suljettuna. The field follows new readings while the wizard is open, until you change it yourself.

The result button at the bottom shows the proposed bolus; pressing it asks for confirmation before any insulin is delivered. While the confirmation is waiting, the loop gives no SMB, so the bolus you confirm is still right. If an SMB is being delivered at that moment, **OK** waits until it has finished.

Good to know:

* If the calculated bolus is above your **[Maximum bolus](#Preferences-maximum-bolus)**, it is reduced to the max bolus, and the confirmation shows the warning "Bolus constraint applied". [Pikalaskuri](../DailyLifeWithAaps/QuickWizards.md) sen sijaan hylätään.
* Kun bolus vain kirjataan (esimerkiksi pumpun ollessa irrotettuna), varoitus ”**Bolus vain kirjataan (pumppu ei annostele sitä)**” pysyy valintaikkunan yläreunassa myös vierittäessäsi.
* A bolus you give by hand has priority over an [SMB](#Open-APS-features-super-micro-bolus-smb) that is waiting to be delivered: the SMB is dropped and the loop calculates again. Jos SMB:tä annostellaan juuri nyt, bolus hylätään viestillä ”SMB:tä annostellaan juuri nyt. Yritä uudelleen, kun se on valmis.” Insuliinia ei anneta, eikä boluksen kanssa syötettyjä hiilihydraatteja tallenneta: odota hetki ja syötä ne uudelleen.

(AapsScreens-wrong-cob-detection)=

#### Wrong COB detection

![Slow carb absorption](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

If you see the warning above after using bolus wizard, **AAPS** has detected that the calculated COB value may be wrong. So, if you want to bolus again after a previous meal with COB, you should be aware of overdosing!

For details, see the hints on [COB calculation page](#CobCalculation-detection-of-wrong-cob-values).

Etsitkö **AAPS** 3.x:n **Toiminnot**-välilehteä? Sen toiminnot siirtyivät päänäyttöön, **Hallinta**-paneeliin ja pikatoimintopalkkiin: katso [Minne Actions-välilehti katosi?](#screens-action-tab).

(aaps-screens-careportal)=

## Careportal entries

[Tilarivillä](#screens-sensor-level-battery) näkyvät iät ja tasot (sensori, insuliini, kanyyli, pumpun paristo) perustuvat careportal-merkintöihin: **Esitäyttö/täyttö** (kirjaa kanyylin vaihdot ja insuliinisäiliön vaihdot), **Sensorin asetus** ja **Pumpun pariston vaihto**.

Voit kirjata ne päänäytön laajennetusta tilapaneelista, **Hallinta**-paneelista tai [Pikatoiminnot](../DailyLifeWithAaps/QuickLaunch.md)-painikkeilla.

**Esitäyttö/täyttö** kirjaa kanyylin vaihdon ja/tai insuliinisäiliön vaihdon, ja sillä voi annostella täyttömäärän:

![Prime/Fill dialog](../images/dialogs/prime_fill.png)

**Sensorin asetus** ja **Pumpun pariston vaihto** kysyvät vain tapahtuman ajan:

![Sensor Insert dialog](../images/dialogs/sensor_insert.png)

![Pumpun pariston vaihto -valintaikkuna](../images/dialogs/pump_battery_change.png) Exercise, announcement, question and note entries reflect the Nightscout careportal and are special forms of notes.

Vieritä **Hallinta**-paneelissa alas ja paina **Careportal** näyttääksesi nämä merkinnät: **Verensokerin mittaus**, **Muistiinpano**, **Liikunta**, **Kysymys** ja **Tiedote**.

![Hallinta-paneelin Careportal-osio](../images/v4/Screens/manage_sheet_careportal.png)

**Verensokerin mittaus**, **Kysymys** ja **Tiedote** antavat sinun syöttää glukoosiarvon (mittarista, sensorista tai muusta lähteestä), muistiinpanon ja tapahtuman ajan. **Kysymys**- ja **Tiedote**-merkinnöissä glukoosirivi on suljettu, ja sen arvon vieressä näkyy mittaustyyppi: jos muutat arvoa, tyyppi vaihtuu **Sensori**-arvosta **Mittari**-arvoksi.

![Question with the folded glucose row](../images/dialogs/careportal_question.png)

![BG Check dialog](../images/dialogs/careportal_bg_check.png)

**Muistiinpano** ja **Liikunta** antavat sinun syöttää keston (suljettu rivi: käytä painikkeita **-** / **+** tai napauta nuolta kirjoittaaksesi sen), muistiinpanon ja tapahtuman ajan:

![Exercise dialog](../images/dialogs/careportal_exercise.png)

Kaikissa näissä valintaikkunoissa (**Esitäyttö/täyttö**, **Sensorin asetus**, **Pumpun pariston vaihto** ja careportal-merkinnät) tapahtuman aika käyttää samaa **Aika**-riviä kuin [Insuliini-valintaikkuna](#aaps-screens-buttons-insulin) ja boluslaskuri: siirrä aikaa 5 minuutin askelin painikkeilla **-** / **+** (enintään viikon taaksepäin ja 12 tuntia eteenpäin) tai napauta nuolta valitaksesi minkä tahansa päivämäärän ja kellonajan.

## Pistokohtien kierto

**Hallinta → Pistokohtien kierto** kirjaa kehokarttaan, mihin kukin kanyyli ja sensori on asetettu, jotta voit vaihdella asetuskohtia: katso [Pistokohtien kierto](#Aapsscreens-site-rotation) sivulla Pumput ja kanyylit.

**TDD** (total daily dose) and the basal/bolus ratio rule of thumb are explained with the [Statistics Insulin tab](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Insulin

![Insulin screen](../images/manage/insulin_profile.png)

**Hallinta → Insuliiniasetukset** näyttää insuliinikokoonpanosi ja antaa hallita niitä. Jokainen kokoonpano näytetään kortilla, jossa ovat sen **huippuaika** ja **[DIA](#Config-Builder-insulin-dia)**. Käytössä oleva on merkitty **AKTIIVINEN**. Below the card you see the activity curve. You can edit the nickname, peak and DIA of any configuration except the active one: to change the insulin you are using, [add a new configuration and activate it](#Config-Builder-insulin-change-active).

See [Duration of insulin action](#Config-Builder-insulin-dia) to learn more about what it is and how to set it.

## Pump Status

![Virtual Pump status screen](../images/v4/Pumps/virtual_pump_screen.png)

**Hallinta → Pumppu** (tai **Kokoonpano → Pumppu → Avaa lisäosa**) näyttää pumppusi tilan: viimeisimmän yhteyden, perusbasaalitason, pariston, säiliön...

* Displayed information depends on your pump model.
* See [pumps page](../Getting-Started/CompatiblePumps.md) for details.

## Loop, AMA / SMB

**Kokoonpano → Loop → Avaa lisäosa** (ja **Kokoonpano → APS → Avaa lisäosa**) näyttävät tietoja algoritmin laskelmista ja siitä, miksi **AAPS** toimii niin kuin toimii: viimeisin ajo, siitä seurannut pyyntö ja rajoitukset. The **Loop** screen lists only the constraints that actually limited the delivered temp basal rate or SMB (and why closed loop is not allowed, if that is the case); the **APS** screen lists every constraint that went into the calculation.

Calculations are run each time the system gets a fresh reading from the CGM.

For more details see the [APS section of the Configuration page](#Config-Builder-aps).

(aaps-screens-profile)=

## Profile

![Profile](../images/screens/Screenshots_Profile.png)

**Hallinta → Profiili** (tai profiilin nimen napautus päänäytössä) avaa Profiili-näkymän: profiilisi pyyhkäistävinä kortteina sekä painikkeet profiilin lisäämiseen, muokkaamiseen, kopioimiseen, poistamiseen ja **aktivoimiseen**.

Profile contains information on your individual diabetes settings, see the detailed **[Profile](../SettingUpAaps/YourAapsProfile.md)** page for more information.

## Automation

![Automation](../images/v4/Screens/automation_overview.png)

**Hallinta → Automaatio** luettelee automaatiosääntösi. See the dedicated page [here](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Kokoonpano → Viestintä → NSClientV3 → Avaa lisäosa** näyttää yhteyden tilan Nightscout-sivustoosi: URL-osoitteen, websocketin tilan, jonon ja synkronoinnin lokin.

Settings can be changed in [NSClient settings](#Preferences-nsclient).

For troubleshooting see this [page](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## BG Source - xDrip, BYODA...

![BG Source screen](../images/screens/Screenshots_BGSource.png)

**Kokoonpano → Verensokerilähde → Avaa lisäosa** näyttää CGM-lukemien historian ja antaa mahdollisuuden poistaa lukemia virhetilanteissa (esim. compression low eli sensorin puristumisesta johtuva virheellinen matala lukema) tai kaksinkertaisia lukemia.

## Hoitohistoria

Avaa **valikko** (☰) ja valitse **Hoitohistoria** katsoaksesi, tarkistaaksesi ja korjataksesi kaiken, mitä **AAPS** on kirjannut: hiilihydraatit ja bolukset, tilapäiset basaalit, tilapäiset tavoitteet, profiilin vaihdot, careportal-merkinnät, loopin tilan muutokset ja käyttäjän merkinnät. Katso [Hoitohistoria](#aaps-screens-treatments) sivulla Tietojesi tarkastelu.

## Historiaselain

![History browser](../images/v4/Screens/history_browser.png)

Avaa **valikko** (☰) ja valitse **Historiaselain**.

Allows you to ride back in **AAPS** history. See the dedicated page [Reviewing your data > History Browser](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Statistics

![Statistics](../images/v4/Screens/statistics.png)

Avaa **valikko** (☰) ja valitse **Tilastot**.

Näyttää neljällä välilehdellä tilastot päivän kokonaisinsuliiniannoksesta (TDD), ajasta tavoitealueella (TIR), glukoosiprofiilistasi vuorokauden aikana (AGP) ja insuliinikiertojesi mallista. See the dedicated page [Reviewing your data > Statistics](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Profiiliapuri

Avaa **valikko** (☰) ja valitse **Profiiliapuri**.

![Profile helper](../images/screens/profile_helper.png)

The Profile helper lets you compare profiles and generate starting profiles for children. See [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md) — sections [Build a Profile from scratch for a kid](#your-aaps-profile-profile-from-scratch-for-a-kid) and [Compare two Profiles](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Home screen widgets

**AAPS** provides five widgets that you can add to your phone's home screen, to see your data without opening the app. See the dedicated page [Home screen widgets](../DailyLifeWithAaps/Widgets.md).

![AAPS widgets on the home screen](../images/widgets/home_widgets_full_circle_small.png)