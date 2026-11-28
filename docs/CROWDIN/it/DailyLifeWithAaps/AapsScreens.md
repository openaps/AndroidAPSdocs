# AAPS screens

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## La schermata principale

![Schermata principale](../images/main/Home_Homescreen.png)

This is the first screen you will come across when you open **AAPS**, and it contains most of the information that you will need day to day.

### Sezione A - Barra superiore

* Il **menu** (☰) a sinistra apre il menu di navigazione con **Cronologia trattamenti**, **Navigatore della cronologia**, **Statistiche**, **Assistente profilo**, **Manutenzione**, **Configurazione guidata**, **Configurazione** e altro.
* The **search bar** finds settings, dialogs and documentation — just start typing (see [Global search](../DailyLifeWithAaps/GlobalSearch.md)).
* L'icona **Impostazioni** (ingranaggio) a destra apre tutte le [impostazioni](../SettingUpAaps/Preferences.md).

(aaps-screens-profile--target)=

### Sezione B - Blocco di stato

#### Glicemia attuale

The latest blood glucose reading from your CGM is shown in the big circle on the left, together with the difference to the previous reading (delta) and the age of the reading.

The color of the BG value reflects the status to the defined [range](#Preferences-range-for-visualization).

* verde = nell'intervallo
* rosso = sotto l'intervallo
* giallo = sopra l'intervallo

![Cerchio della glicemia nell'intervallo, verde](../images/main/Home_Delta.png) ![Cerchio della glicemia sopra l'intervallo, giallo](../images/main/Home_Delta_high.png) ![Cerchio della glicemia sotto l'intervallo, rosso](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### Stato loop

![Stato loop](../images/main/main_loop_status.png)

Next to the BG circle, an icon shows the running mode of the loop (from top to bottom in the picture):

1. Cerchio verde = [loop chiuso](#KeyAapsFeatures-ClosedLoop), loop in funzione
2. Cerchio viola con linea tratteggiata = [sospensione a glicemia bassa (LGS)](#KeyAapsFeatures-LGS)
3. Cerchio blu con linea tratteggiata = [loop aperto](#KeyAapsFeatures-OpenLoop)
4. Cerchio rosso con croce = loop disabilitato (non funziona in modo permanente)
5. Red pause icon = loop suspended (temporarily paused but basal insulin will be given) - remaining time is shown next to the icon
6. Grey circle with plug = pump disconnected (temporarily no insulin dosage at all) - remaining time is shown next to the icon

Press the icon to open the Loop dialog. Il contenuto della finestra dipende dallo stato attuale:

* While the loop is **running** (closed, open or LGS), you can switch the running mode (Closed Loop, Low Glucose Suspend, Open Loop or Disable loop), **suspend** the loop or **disconnect** the pump for a chosen duration.
* While the loop is **disabled**, you can re-enable it by selecting a running mode, or disconnect the pump.
* While the loop is **suspended**, you can **resume** it, disconnect the pump, or pick a new duration under **Suspend loop** to extend the suspension.
* While the pump is **disconnected**, you can **reconnect** the pump, or pick a new duration under **Disconnect pump** to extend the disconnection.

When you extend a suspension or a disconnection, the new duration **starts from now**: it replaces the remaining time, it is not added to it. You do not have to resume or reconnect first.

The dialog while the loop is running in closed loop:

![Loop dialog in closed loop](../images/loop/loop_dialog_closed_loop.png)

The dialog while the loop is suspended, with **Resume** and the durations to extend the suspension:

![Loop dialog while the loop is suspended](../images/loop/loop_dialog_suspended.png)

The dialog while the pump is disconnected, with **Reconnect Pump** and the durations to extend the disconnection:

![Loop dialog while the pump is disconnected](../images/loop/loop_dialog_disconnected.png)

The dialog in Low Glucose Suspend, in open loop and while the loop is disabled only differs in the running modes it offers:

![Loop dialog in Low Glucose Suspend](../images/loop/loop_dialog_lgs.png)

![Loop dialog in open loop](../images/loop/loop_dialog_open_loop.png)

![Loop dialog while the loop is disabled](../images/loop/loop_dialog_disabled.png)

Ecco come appare la schermata principale in ogni modalità. The color band at the top of the graph changes at the time of the switch.

Sospensione a glicemia bassa:

![Schermata principale in Sospensione a glicemia bassa](../images/main/main_screen_loop_lgs.png)

Loop aperto:

![Schermata principale in loop aperto](../images/main/main_screen_loop_open.png)

Loop disabilitato:

![Schermata principale con il loop disabilitato](../images/main/main_screen_loop_disabled.png)

Loop sospeso: il tempo residuo è mostrato accanto all'icona:

![Schermata principale con il loop sospeso](../images/main/main_screen_loop_suspended.png)

Micro disconnesso: il tempo residuo è mostrato accanto all'icona. The treatment buttons stay in the QuickLaunch toolbar, so you can still record insulin given with a pen or carbs:

![Schermata principale con il micro disconnesso](../images/main/main_screen_pump_disconnected.png)

A validation is required after each selection.

```{admonition} Alarm: the pump did not accept the zero temp basal :class: warning While the pump is disconnected, **AAPS** keeps a zero temporary basal on the pump and sets it again if it is missing. If this still fails after 10 minutes, **AAPS** raises an urgent alarm: *"The pump did not accept the zero temp basal. It may still be giving basal insulin. Check the pump."* The alarm repeats every 15 minutes until the zero temporary basal is set or the disconnection ends. If you see it, check your pump: it may be delivering basal insulin although **AAPS** shows it as disconnected.

    <br />Nota: le modalità offerte dipendono dai tuoi progressi negli [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md): Loop chiuso e LGS diventano disponibili solo man mano che li completi.
    
    (aaps-screens-bg-warning-sign)=
    #### BG warning sign
    
    If **AAPS** detects a problem with the BG readings it receives, a shortcut to your BG source (named after it, for example **xDrip+ BG**) appears in the bottom bar of the main screen, with a red warning badge. Tap it to open the [BG source screen](#aaps-screens-bg-source).
    
    ##### Duplicate BG data
    
    The red warning sign is signaling you to get active immediately: You are receiving **duplicate BG data**, which prevents the loop from doing its work right. **AAPS** cannot calculate your BG trend reliably from duplicated readings, so it stops correcting.
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the loop icon turns purple.
    
      ![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)
    
    Press the loop icon: the **Constraints** card at the top tells you why: "BgQualityCheck: LGS mode due to doubled values in BG source".
    
      ![Running mode dialog: LGS due to doubled values](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} Your loop is running in Low Glucose Suspend
    :class: note
    Your loop keeps running, but only to protect you against lows: **AAPS** can still reduce or suspend your basal, and it will not give any correction insulin until you solve this issue !
    

You need to find out why you get duplicate BGs:

* Il bridge Dexcom è attivo sul tuo sito Nightscout? Disable the bridge by going to the administration panel of your Nightscout instance, edit the "enable" variable and remove the "bridge" part there. (Per Heroku [trovi i dettagli qui](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Più sorgenti caricano la tua glicemia su Nightscout? Se usi l'app BYODA, attiva il caricamento in **AAPS** ma non attivarlo in xDrip, se lo usi.
* Do you have any followers that might receive your BG but do also upload it again to your Nightscout site?
* Last resort: In [NSClient settings](#Preferences-nsclient), select the Synchronization settings and disable the "Receive CGM data from NS" option.

To remove the warning immediately and get your loop correcting again, delete the duplicate entries from the BG source screen: tap the shortcut in the bottom bar. La lettura duplicata è evidenziata in rosso. Long press a reading to start selecting, tick the duplicates and tap the trash icon at the top right.

![BG source screen: duplicates selected for deletion](../images/main/bg_source_delete_duplicates.png)

However, when there are a lot of duplicates, it might be easier to

* [backup your settings](../Maintenance/ExportImportSettings.md),
* reset your database in the maintenance menu and
* [import your settings](../Maintenance/ExportImportSettings.md) again

    {admonition} Switch back to Closed Loop yourself
    :class: important
    **AAPS** does not return to **Closed Loop** on its own once the duplicates are gone. Premi l'icona del loop nella schermata principale e seleziona di nuovo **Loop chiuso**.

##### Dati glicemici piatti

With some BG sources (Libre 1, AiDEX, Glutec, Medtronic and sources that do not report their sensor type), **AAPS** also checks for readings that do not change: if your BG has changed by less than 2 mg/dL (0.1 mmol/L) for 45 minutes, the data is considered wrong. The BG source shortcut then shows a red flat-trend badge, and the loop stops any high temporary basal and gives no correction insulin until the readings change again. Check your sensor and the app that sends the readings.

##### Dati glicemici irregolari

When readings arrive at irregular intervals or some are missing, **AAPS** recalculates 5-minute values from the readings it has. This happens for example after a sensor change, or with Libre sensors, whose timing slips a minute or two every few hours. Il loop continua a funzionare e non devi fare nulla. **AAPS** 4 no longer shows a yellow warning sign for this.

#### Profilo attuale

The current profile is displayed next to the star icon.

Tap the profile name to open the [Profile screen](#aaps-screens-profile), where you can view the profile details and [switch between different profiles](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).

To **change the profile percentage** (and its duration), tap the profile name, then tap the round **▶** (Activate) button at the bottom right of the Profile screen. In **AAPS** 3.x this screen opened with a long press on the profile name; in **AAPS** 4 a long press does nothing. Passo per passo: [Cambiare la percentuale del profilo](#ProfileSwitch-change-percentage).

![Profilo con un cambio profilo attivo](../images/main/main_profile_switch.png)

1. Regular display with a standard profile activation.
2. Cambio profilo con una percentuale specifica del 90% e una durata residua di 9 minuti: il nome del profilo diventa giallo mentre è in corso un cambio profilo temporaneo.
3. Profile switch with a time shift of 1 hour and a remaining duration of 9 minutes.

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

* "La sensibilità aumenta il target" e/o
* "La resistenza abbassa il target"

Se **AAPS** rileva resistenza o sensibilità, il target cambia rispetto a quello impostato nel profilo, e il target mostrato cambia colore per indicare la modifica.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, basale e sensibilità

![IOB, COB, basale e sensibilità](../images/main/main_iob_cob_basal_sensitivity.png)

1. **Siringa**: insulin on board (IOB) - amount of active insulin inside your body  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * IOB may be negative if there have recently been periods of reduced basal.
    * Press the chip to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **Grain**: [carbs on board (COB)](../DailyLifeWithAaps/CobCalculation.md) - yet unabsorbed carbs you have eaten before
3. The teal button on the right reflects the **current basal delivery**: a flat line when the profile basal is running, a changed icon while a temporary basal rate is active
4. La **riga della percentuale** mostra la sensibilità attuale ([Autosens](#Open-APS-features-autosens) / [DynamicISF](../DailyLifeWithAaps/DynamicISF.md)). When the loop changes your ISF, the row also shows the profile ISF, an arrow and the ISF the loop uses now, for example "80% 2.0 ↗ 2.5". Press it to see the Autosens value and the effective ISF (second dialog in the picture). If the loop works with a different value than the last Autosens result (for example because a temp target changes your sensitivity), the dialog also shows that value as **Autosens in algorithm**. When Autosens is off, the loop keeps your profile ISF and no effective ISF is shown.

The IOB dialog, opened by pressing the IOB chip:

![IOB dialog with bolus IOB and basal IOB](../images/main/main_chip_iob.png)

Press the teal button to see the temporary basal rate that is running, when it started and how long it has been running:

![Finestra della basale temporanea](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Carbs required

![Carbs required shown in the COB chip](../images/main/main_screen_carbs_required.png)

Carbs suggestions are given when the reference design detects that it requires carbs.

This is when the oref algorithm thinks it can't rescue you by zero-temping, and you will need carbs to fix.

The carb notifications are much more sophisticated than the bolus calculator ones. You might see a carbs suggestion while the bolus calculator does not show missing carbs.

Carb required notifications can be pushed to Nightscout if wished, in which case an announcement will be shown and broadcast.

### Sezione C - Riga di stato

![Riga di stato](../images/main/main_status_row.png)

La riga di stato dà un avviso visivo per

* Età della cannula
* Insulin age (days reservoir is used) and reservoir level (units)
* Età del sensore
* Pump battery age and level (%)

If threshold warning is exceeded, values will be shown in yellow.

If threshold critical is exceeded, values will be shown in red.

The age is always shown in its short form, whatever the screen size: *4h* on the first day, *3d4h* later.

Thresholds can be changed via the small **Settings** icon shown when the status row is **expanded** (chevron on the right) — see [Status lights](#Preferences-status-lights).

The expanded status panel also has a button at the end of some rows to record a change, which resets the corresponding age: **Add** on the **Sensor** row records a sensor insertion. If your pump supports it, **Prime/Fill** appears on the **Cannula** (or **Patch pump**) and **Insulin** rows, and **Add** on the **Pump battery** row.

![Pannello di stato espanso con Carica/Riempi nelle righe Cannula e Insulina e Aggiungi nelle righe Sensore e Batteria micro](../images/main/main_status_row_expanded.png)

A seconda del micro che usi, potresti non avere tutte queste icone.

(screens-sensor-level-battery)=

#### Livello del sensore (batteria)

Works for CGM with an additional transmitter such as MiaoMiao 2. (Tecnicamente il sensore deve inviare a xDrip le informazioni sul livello della batteria.)

Thresholds can be set in [Status lights](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Sezione D - Grafico principale

![Grafico principale](../images/main/main_graph.png)

The graph shows your blood glucose (BG) as read from your glucose monitor (CGM).

Use scroll and pinch-zoom gestures on the graph to change the visible time frame.

The green area reflects your target range.

This information is also shown on this graph :

* Manual boluses: blue triangle just above the BG curve, pointing down at the reading of that moment, with the insulin amount
* Carbs entries: orange triangle just below the BG curve, pointing up at the reading, with the carb amount. A meal entered with its bolus looks like one marker, split by the reading.
* I triangoli hanno tre dimensioni (piccola, media, grande), secondo la quantità rispetto alla più grande della giornata. If there is no BG reading at that time (sensor gap), the triangle is drawn at the bottom of the graph.
* Controlli della glicemia e calibrazioni: disegnati al loro valore misurato, così puoi confrontarli con la curva del sensore
* Target as defined in the profile or modified by temporary target: green line
* Cambi profilo: icone a stella in alto nel grafico
* Loop status: color band at the top of the graph when the [running mode](#AapsScreens-loop-status) is anything else than closed loop: blue = open loop, purple = LGS, red = loop disabled, yellow = loop suspended, grey = pump disconnected, orange = superbolus (in the screenshot: purple, then yellow). The history of these changes is listed in [Running mode](#AapsScreens-running-mode)
* [SMBs](#Open-APS-features-super-micro-bolus-smb) are not drawn on the BG graph (there would be one every few minutes): they are shown on the [IOB graph](#aaps-screens-iob).

Tocca un **Controllo BG** nel grafico per vedere il suo valore e la sua nota, se ne hai scritta una.

(aaps-screens-graph-press-and-hold)=

#### See the values at a given time

**Press and hold** the BG graph for a moment to see the values at one reading. A dot marks the nearest reading, a dashed line is drawn at that time in all the graphs, and a pop-up at the top of the graph shows:

* l'ora e il valore della glicemia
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

Premi l'icona a **matita** nell'angolo in alto a destra del grafico per aprire le impostazioni del grafico:

![Impostazioni del grafico principale](../images/main/main_graph_settings.png)

* **Graph height** adjusts how tall the graph is drawn.
* **ACT** sovrappone la curva dell'attività dell'insulina: una linea continua giallo-verde <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (da non confondere con la previsione UAM gialla tratteggiata)
* **PRED** sovrappone le [linee di previsione](#aaps-screens-prediction-lines) (vedi sotto)

(aaps-screens-prediction-lines)=

#### Linee di previsione

When **PRED** is on, AAPS draws its predictions as **dotted lines** to the right of the "now" line. Each prediction has its own color. The dark theme uses lighter shades of the same colors, and a line inside the green target range can look slightly greener.

| Linea                  | Tema chiaro                                                                                                                       | Tema scuro                                                                                                                         | Cosa prevede                |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| **IOB** (blu)          | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | solo insulina               |
| **COB** (arancione)    | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | carbs on board              |
| **UAM** (giallo)       | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | unannounced meal            |
| **ZT** (cyan)          | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | zero-temp (insulin stopped) |
| **aCOB** (pale orange) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | older AMA algorithm only    |

When two predictions give the same values, their dots overlap and you only see one of the colors (for example, UAM on top of IOB when BG is flat).

* Linea **COB** (arancione): [CHO attivi](CobCalculation.md) (in tutto AAPS l'arancione indica i COB e i carboidrati)
    
    This prediction line shows where your BG (not where COB itself!) will go based on the current **Profile** settings, assuming that the deviations due to carb absorption remain constant. This line only appears if there are known COB.

* **IOB** line (blue): insulin on board (blue is used throughout AAPS for IOB and insulin)
    
    This prediction line shows what would happen under the influence of insulin only. For example if you dialed in some insulin and then didn’t eat any carbs.

* **ZT** line (cyan): zero-temp (predicted BG if temporary basal rate at 0% would be set)
    
    This prediction line shows how the BG trajectory line would change if the pump stopped all insulin delivery (0% TBR). La linea si ferma quando sale sopra il tuo target.
    
    *This line appears only when the [SMB](#Config-Builder-aps) algorithm is used.*

* **UAM** line (yellow): [unannounced meals](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Unannounced meals means that a significant increase in glucose levels due to meals, adrenaline or other influences is detected. Prediction line is similar to the **orange COB line**, but it assumes that the deviations will taper down at a constant rate (by extending the current rate of reduction).
    
    *This line appears only when the [SMB](#Config-Builder-aps) algorithm is used, **Enable UAM** is on in the OpenAPS SMB settings, and BG is rising more than insulin alone explains.*

* **aCOB** line (pale, see-through orange): accelerated carbohydrate absorption
    
    Simile ai COB, ma suppone una velocità fissa di assorbimento dei carboidrati di 10 mg/dL/5m (0,555 mmol/L/5m). Obsoleto e di utilità limitata.
    
    *This line appears only when the older [AMA](#Config-Builder-aps) algorithm is used.*

Usually your real glucose curve ends up in the middle of these lines, or close to the one which makes assumptions that closest resemble your situation.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Come AAPS trasforma le previsioni in una decisione di dosaggio

AAPS doesn't dose insulin based on your current BG alone — every loop cycle (roughly every 5 minutes) it looks at all of the prediction lines above together and works out the safest course of action.

The core rule is **safety first**: if *any* prediction line, in any time frame, dips below your low safety threshold, AAPS issues a zero-temp (0% temporary basal rate) and withholds further insulin, even if your current BG is high. Only once every prediction line stays above that threshold will AAPS consider giving more insulin.

When it is safe to give more insulin, AAPS looks at where BG is ultimately predicted to end up (the **eventual BG**) across the blended predictions, and works out how much correction is needed to bring that eventual BG back to target — delivered either as an increased temporary basal rate, or (if the oref1/[SMB](#Open-APS-features-super-micro-bolus-smb) algorithm is enabled) as a small immediate bolus. If BG is high now but is already trending down enough on its own, AAPS will hold off, or may even reduce the basal rate, rather than add insulin that would only push a later low even lower.

For worked examples of this decision logic with real screenshots, see the [dosing scenarios in the Clinician's guide](#clinicianguide-dosing-scenarios) — they were written for a clinician audience but apply to any AAPS user.

*For the full technical treatment of how these predictions and the resulting dosing decision are calculated, see [OpenAPS's determine-basal documentation](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

#### Basali

A **solid blue** line shows the basal delivery of your pump and reflects the actual delivery over time.

The **dotted blue** line is what the basal rate would be if there were no temporary basal adjustments (TBRs).

When the standard basal rate is given, the area under the curve is shown in dark blue. When the basal rate is temporarily adjusted (increased or decreased), the area under the curve is shown in light blue.

#### Attività

La linea **gialla sottile** mostra l'attività dell'insulina.

It is based on the expected drop in BG of the insulin in your system if no other factors (like carbs) were present.

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### Sezione E - Grafici aggiuntivi

You can activate additional graphs below the main graph. When in [Simple Mode](#preferences-simple-mode), additional graphs are preset and cannot be changed. Switch off **Simple Mode** if you wish to set your own configuration of additional graphs.

The additional graphs follow the main graph: when you scroll or zoom the BG graph, they move with it. A sideways drag on an additional graph also scrolls all the graphs. They have no time labels of their own — read the time on the BG graph.

Per configurare un grafico aggiuntivo, premi l'icona a **matita** nel suo angolo in alto a destra:

![Additional graph settings](../images/main/main_additional_graph_settings.png)

Select the chips corresponding to the data you want to see on this graph; the **Remove** button deletes the graph.

Per creare un altro grafico, premi **Aggiungi grafico** sotto l'ultimo grafico e seleziona i suoi chip nello stesso modo:

![Aggiungi grafico](../images/main/graph_add.png)

The new graph is added below the others — here a second additional graph with **SENS%** and **DEV**:

![Schermata principale con un secondo grafico aggiuntivo](../images/main/main_screen_additional_graph.png)

Most users find the following configuration of additional graphs to be adequate :

* Grafico 1 con IOB, BAS
* Grafico 2 con COB, Variazione di sensibilità
* Grafico 3 con Deviazioni e BGI.

#### Insulina assoluta (ABS)

Active insulin including boluses **and basal**.

(aaps-screens-iob)=

#### Insulina attiva (IOB)

Shows the insulin you have on board (= active insulin in your body). It includes insulin from bolus and temporary basal (**but excludes basal rates set in your profile**).

If there were no [SMBs](#Open-APS-features-super-micro-bolus-smb), no boluses and no TBR during DIA time this would be zero.

SMBs are shown on this graph as blue triangles, in three sizes following the amount compared with the largest SMB of the day.

IOB can be negative if you have no remaining bolus and zero/low temp for a longer time.

Decaying depends on your [DIA and insulin type settings](#Config-Builder-insulin-dia).

#### CHO attivi (COB)

Shows the carbs you have on board (= active, not yet decayed carbs in your body).

Decaying depends on the [deviations the algorithm detects](../DailyLifeWithAaps/CobCalculation.md).

If it detects a higher carb absorption than expected, insulin would be given and this will increase IOB (more or less, depending on your safety settings).

#### Variazione di sensibilità (SENS%)

Mostra la sensibilità rilevata da [Autosens](#Open-APS-features-autosens).

Sensitivity is a calculation of sensitivity to insulin as a result of exercise, hormones etc.

Note, you need to be in [Objective 8](#objectives-objective8) in order to let Sensitivity Detection/[Autosens](#Open-APS-features-autosens) automatically adjust the amount of insulin delivered. Before reaching that objective, the line in your graph is displayed for information only.

### Sensibilità variabile (VSENS)

Mostra la sensibilità calcolata da [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Only populated if you use this feature.

(screen-heart-rate-steps)=

#### Heart rate (HR) & Steps

Questi dati possono essere disponibili se usi uno [smartwatch Wear](../WearOS/WearOsSmartwatch.md). Enable them on **AAPS** Wear app and give permission for health data.

Steps are drawn as columns, and the heart rate as a curved line that breaks where the watch sent no data.

#### Deviazioni (DEV)

* Le barre **grigie** mostrano una deviazione dovuta ai carboidrati.
* **Green** bars show that BG is higher than the algorithm expected it to be. Green bars are used to increase resistance in [Autosens](#Open-APS-features-autosens).
* **Red** bars show that BG is lower than the algorithm expected. Red bars are used to increase sensitivity in [Autosens](#Open-APS-features-autosens).
* Le barre **gialle** mostrano una deviazione dovuta a UAM.
* **Black** bars show small deviations not taken into account for sensitivity

#### Impatto sulla glicemia (-BGI)

This line shows the degree to which BG ‘should’ rise or fall based on insulin activity alone.

![Deviazioni e BGI](../images/main/graph_dev_bgi.png)

It is a good combination to display this line along with the Deviation bars. Usano la stessa scala, ma diversa da quella degli altri dati opzionali, quindi è meglio mostrarle in un grafico separato, come sopra. Comparing the BGI line and the Deviation bars is another way to understand how **BG** fluctuates. Here, at the time marked **1**, the Deviation bars are well above the BGI line: BG rises more than insulin activity alone explains (for example after carbs). At the time marked **2**, the Deviation bars are below zero (red): BG is lower than the algorithm expected.

### Section F - QuickLaunch toolbar

![QuickLaunch toolbar](../images/main/main_quicklaunch_toolbar.png)

The floating toolbar at the bottom of the screen holds your **[QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md)** actions. The small **gear** opens the QuickLaunch configuration where you choose which buttons are shown (treatments, careportal entries, CGM actions, the screens of the **Manage** sheet, [Quick Wizard](../DailyLifeWithAaps/QuickWizards.md) buttons, [Scenes](../DailyLifeWithAaps/Scenes.md) and more).

A typical configuration is shown above: **Insulin**, **Carbs** and the **Bolus wizard**.

While the pump is **disconnected**, the treatment buttons stay in the toolbar, for example to record insulin given with a pen (see [Insulin](#aaps-screens-buttons-insulin) below). The same actions are also available in the [Treatments sheet](#aaps-screens-treatments-sheet) of the bottom navigation.

(aaps-screens-buttons-insulin)=

#### Insulin

![Insulin dialog](../images/v4/Screens/insulin_dialog.png)

To give a certain amount of insulin without using the [bolus calculator](#aaps-screens-bolus-wizard).

By enabling **Start Eating soon TT**, you can automatically start your [eating soon temp target](#TempTargets-eating-soon-temp-target).

Se non vuoi fare il bolo con il micro ma vuoi registrare una quantità di insulina (ad esempio insulina fatta con la penna), attiva "**Il bolo sarà solo registrato (non erogato dal micro)**". An additional **Time** row, set to **Now**, lets you record an insulin injection made in the past: use **-** / **+** to change it, or tap the chevron to type the minutes or pick a date and time.

![La riga Ora, chiusa](../images/v4/Screens/insulin_dialog_record_only_time.png) ![La riga Ora, aperta con la freccia](../images/v4/Screens/insulin_dialog_time_open.png)

You can use the **+0.5 / +1.0 / +2.0** buttons to quickly increase the insulin quantity. The increment values can be changed in the [Bolus wizard settings](#Preferences-deliver-this-part-of-bolus-wizard-result).

The insulin dialog can be used when the pump is suspended or disconnected as well, e.g. to record insulin injected with a pen. In questo caso "**Il bolo sarà solo registrato (non erogato dal micro)**" è forzato su attivo (mostrato in rosso) e compaiono altri campi per scegliere il tipo di insulina e uno scostamento di **Ora** per un'iniezione fatta in passato:

![Insulin dialog with pump disconnected](../images/main/insulin_dialog_pump_disconnected.png)

#### Carbs

![Carbs dialog](../images/v4/Screens/carbs_dialog.png)

To record carbs without bolusing.

Certain [pre-set temporary targets](#TempTargets-hypo-temp-target) (Hypo, Eating soon, Activity) can be started directly with the switches on top.

**Carb time**: When will you / have you been eating carbs.

**Durata**: da usare per i ["carboidrati estesi"](ExtendedCarbs.md). This row is folded, so that you do not type the grams into it by mistake: use **-** / **+** to change it, or tap the chevron to open it and type a value.

You can use the **+5 / +10 / +20** buttons to quickly increase the carb amount.

#### Assistente Rapido

Easily enter amount of carbs and set calculation basics with a single pre-configured button.

I dettagli si impostano in [Assistente Rapido](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Section G - Bottom navigation

La barra di navigazione in basso dà accesso a:

* **Treatments** — a quick-actions sheet with your treatment actions:
    
    ![Treatments sheet](../images/v4/Screens/treatments_sheet.png)

* **Scenes** — shown only when you have at least one [scene](../DailyLifeWithAaps/Scenes.md) or an **Automation** rule marked as **User action**. It opens a sheet from which you can start them; items that cannot start right now are dimmed, with the reason. The **pencil** at the top of the sheet opens **Manage → Scenes**.

* **Manage** — the hub for everything you manage in **AAPS**: Profile, Insulin settings, Temp Target, QuickWizard, Scenes, Automation, Food, Site Rotation, Pump and Authorized clients. Below them are device and basal actions such as Sensor Insert and Temp Basal. Some items only appear when they apply to your setup — for example Prime/Fill and battery change depend on your pump, and Temp Basal, Extended Bolus and the Careportal entries are hidden in [Simple Mode](#preferences-simple-mode):
    
    ![Manage sheet](../images/v4/Screens/manage_sheet.png)

* **Objectives** — your progress through the [Objectives](../SettingUpAaps/CompletingTheObjectives.md); a badge shows how many are completed. This item disappears once all objectives are finished, and is not present on **AAPSClient**.

(aaps-screens-notifications)=

#### Notifiche

A **notification bubble** may appear above the bottom bar, on the right. It collects the active notifications of **AAPS**; the small number shows how many there are. Its color follows the most important one: red for an urgent message, green for a simple information.

![Schermata principale con la bolla delle notifiche](../images/main/main_screen_notification_bubble.png)

Tap the bubble to open the **Notification** panel. Ogni messaggio mostra l'ora in cui è stato generato. Press **Dismiss** below a message to remove it; some messages have another button instead, to take you to the setting that needs your attention.

![Pannello delle notifiche con un messaggio e il suo pulsante Ignora](../images/main/notification_panel.png)

![Pannello delle notifiche](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## Calcolatore

![Calcolatore](../images/v4/Screens/bolus_wizard.png)

Quando vuoi fare un bolo per un pasto, di solito lo fai da qui.

### Sezione I

L'intestazione **Calcolo** mostra il bolo calcolato. If the amount of insulin on board already exceeds the calculated bolus then it will just display the amount of carbs still required.

The bolus calculator can be used whatever your current **BG**, including when it is too high or too low. If **BG** is above target, a correction is added to the meal bolus. If **BG** is below target, the bolus is reduced and, if the insulin already on board is more than needed, the calculator tells you how many carbs are still required instead of proposing insulin.

La riga di icone sotto l'intestazione mostra quali dati entrano nel calcolo (glicemia, andamento, IOB, target temporaneo, COB). Pressing an icon enables / disables this entry from the calculation; the **(i)** icon shows the detailed numbers behind the calculation.

#### Combinations of COB and IOB and what they mean

* For safety reasons, the IOB input cannot be disabled when COB is enabled as you might run the risk of too much insulin as **AAPS** is not accounting for what’s already given.
* If you enable COB and IOB, unabsorbed carbs that are not already covered with insulin + all insulin that has been delivered as TBR or SMB will be taken into account.
* If you enable IOB without COB, **AAPS** takes account of already delivered insulin but won’t cover that off against any carbs still to be absorbed. This leads to a 'missing carbs' notice.
* If you bolus for **additional food** shortly after a meal bolus (e.g. additional dessert) it can be helpful to **disable all inputs**. This way just the new carbs are being added as the main meal won't necessarily be absorbed so IOB won't match COB accurately shortly after a meal bolus.
* For safety reasons, a **temporary target** is only included in the calculation if you enable its input manually.

(AapsScreens-section-j)=

### Sezione J - Campi di inserimento

In the **Carbs** field, you add your estimate of the amount of carbs, **in grams**, that you want to bolus for; the **+** buttons below it add carbs quickly. **AAPS** only works with grams: if you count in bread units or exchanges (*e.g.* DAFNE "CHO" exchanges), convert them to grams before entering them. See the [note about bread units](#your-aaps-profile-insulin-to-carbs-ratio) on the profile page.

#### Tipo di carboidrati: pane, dolce o pizza

Below the **Carbs** field, the **Bread**, **Cake** and **Pizza** buttons tell **AAPS** how fast the meal is absorbed. With **Cake** and **Pizza**, the bolus covers only a part of the carbs now and the rest is added later as eCarbs. See [Carbs type: bread, cake or pizza](#AapsScreens-carbs-type) on the Extended carbs page for the percentages and timing.

La riga **Correzione** serve se vuoi modificare la dose finale per qualche motivo.

Only the **Carbs** field is always open. The other rows (**Correction**, **Carb time**, **BG** and **Use percentage**) are folded: they show their value with **-** / **+** buttons, so you can change it in small steps. Tap the chevron to open a row and type a value, and tap it again to close the row. This avoids typing grams into the **Correction** field by mistake.

![Folded rows in the bolus wizard](../images/v4/Screens/bolus_wizard_bottom.png)

Tap anywhere on the **Profile** row to open the list of your profiles, then tap a name to use that profile for this calculation.

![The list of profiles in the bolus wizard](../images/v4/Screens/bolus_wizard_profile_list.png)

The **Carb time** field is for pre-bolusing so you can tell the system that there will be a delay before the carbs are to be expected. You can put a negative number in this field if you are bolusing for past carbs.

**Set alarm** (eating reminder): when a carb time in the future is entered, a "**Set alarm**" switch appears so that you are reminded at the given time, when to eat the carbs you have input into **AAPS**:

![Set alarm for future carbs](../images/v4/Screens/bolus_wizard_set_alarm.png)

The reminder starts when the bolus has been delivered. While it runs, a **Time to eat** bar on the main screen counts down, with **Stop** and **+5 min**. **+5 min** moves the end of the wait five minutes later, and the bar shows the total wait. When the time has come, the reminder rings with its own sound, a soft kitchen timer. Besides **Silence alarm** (the screen stays open) and **Silence and close**, the alarm screen offers **+5 min**, which starts a new five-minute wait. Once it has rung, the bar reads *The time is up* with **+5 min** and **Dismiss**; **Silence and close** removes the bar too. While it runs, a notification on the phone says when the reminder rings, for example *Rings at 19:25*, and shows the time left in its header; the watch does not show this notification a second time. The bar and the alarm are also shown on **AAPSClient**, and on the [watch](#WearOsSmartwatch-wizard-carb-time). The reminder does not create a timer in your phone's clock app. If Android does not let **AAPS** set alarms, the wizard asks you to allow *Alarms and reminders* for **AAPS** in the Android settings. The bell is not offered for a carb time in the past.

![The Time to eat bar on the main screen, with +5 min and Stop](../images/main/main_eat_reminder_bar.png)

![The Time to eat alarm screen: +5 min, Silence alarm, Silence and close](../images/main/eat_reminder_alarm.png)

Il campo **BG** di solito è già compilato con l'ultima lettura del tuo CGM. If you don't have a working CGM then it will be blank. Quando la lettura è recente, la riga **BG** resta chiusa. The field follows new readings while the wizard is open, until you change it yourself.

The result button at the bottom shows the proposed bolus; pressing it asks for confirmation before any insulin is delivered. While the confirmation is waiting, the loop gives no SMB, so the bolus you confirm is still right. If an SMB is being delivered at that moment, **OK** waits until it has finished.

Good to know:

* If the calculated bolus is above your **[Maximum bolus](#Preferences-maximum-bolus)**, it is reduced to the max bolus, and the confirmation shows the warning "Bolus constraint applied". Un [Assistente Rapido](../DailyLifeWithAaps/QuickWizards.md) invece viene rifiutato.
* Quando il bolo viene solo registrato (ad esempio mentre il micro è disconnesso), l'avviso "**Il bolo sarà solo registrato (non erogato dal micro)**" resta in alto nella finestra, anche quando scorri.
* A bolus you give by hand has priority over an [SMB](#Open-APS-features-super-micro-bolus-smb) that is waiting to be delivered: the SMB is dropped and the loop calculates again. If an SMB is being delivered right now, your bolus is refused with the message "An SMB is being delivered right now. Try again when it has finished." No insulin is given, and carbs entered with that bolus are not saved: wait a moment and enter them again.

(AapsScreens-wrong-cob-detection)=

#### Rilevamento errato dei COB

![Assorbimento lento dei carboidrati](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

If you see the warning above after using bolus wizard, **AAPS** has detected that the calculated COB value may be wrong. So, if you want to bolus again after a previous meal with COB, you should be aware of overdosing!

For details, see the hints on [COB calculation page](#CobCalculation-detection-of-wrong-cob-values).

Cerchi la scheda **Azioni** di **AAPS** 3.x? Its functions moved to the main screen, the **Manage** sheet and the QuickLaunch toolbar: see [Where did the Actions tab go?](#screens-action-tab).

(aaps-screens-careportal)=

## Careportal entries

The ages and levels shown in the [status row](#screens-sensor-level-battery) (sensor, insulin, cannula, pump battery) are based on careportal entries: **Prime/Fill** (records pump site and insulin cartridge changes), **Sensor Insert** and **Pump Battery Change**.

You can record them from the expanded status panel on the main screen, from the **Manage** sheet, or with [QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md) buttons.

**Prime/Fill** records a pump site change and/or an insulin cartridge change, and can deliver a prime amount:

![Finestra Carica/Riempi](../images/dialogs/prime_fill.png)

**Inserimento sensore** e **Cambio batteria micro** chiedono solo l'ora dell'evento:

![Finestra Inserimento sensore](../images/dialogs/sensor_insert.png)

![Finestra Cambio batteria micro](../images/dialogs/pump_battery_change.png) Exercise, announcement, question and note entries reflect the Nightscout careportal and are special forms of notes.

In the **Manage** sheet, scroll down and press **Careportal** to show these entries: **BG Check**, **Note**, **Exercise**, **Question** and **Announcement**.

![Careportal section of the Manage sheet](../images/v4/Screens/manage_sheet_careportal.png)

**BG Check**, **Question** and **Announcement** let you enter a glucose value (from a meter, the sensor or another source), a note and the time of the event. In **Question** and **Announcement**, the glucose row is folded and shows the meter type next to the value: if you change the value, the type changes from **Sensor** to **Meter**.

![Question with the folded glucose row](../images/dialogs/careportal_question.png)

![Finestra Controllo BG](../images/dialogs/careportal_bg_check.png)

**Nota** ed **Esercizio fisico** ti permettono di inserire una durata (una riga chiusa: usa **-** / **+**, oppure tocca la freccia per scriverla), una nota e l'ora dell'evento:

![Finestra Esercizio fisico](../images/dialogs/careportal_exercise.png)

In all these dialogs (**Prime/Fill**, **Sensor Insert**, **Pump Battery Change** and the careportal entries), the time of the event uses the same **Time** row as the [insulin dialog](#aaps-screens-buttons-insulin) and the bolus wizard: use **-** / **+** to move the time in 5-minute steps (up to one week back and 12 hours ahead), or tap the chevron to pick any date and time.

## Rotazione del Sito

**Manage → Site Rotation** records where each cannula and sensor was placed on a body map, so you can rotate your sites: see [Site Rotation](#Aapsscreens-site-rotation) on the Pumps and cannulas page.

**TDD** (total daily dose) and the basal/bolus ratio rule of thumb are explained with the [Statistics Insulin tab](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Insulin

![Insulin screen](../images/manage/insulin_profile.png)

**Gestisci → Impostazioni insulina** mostra e gestisce le tue configurazioni di insulina. Each configuration is shown on a card with its **peak time** and **[DIA](#Config-Builder-insulin-dia)**; the one in use is marked **ACTIVE**. Sotto la scheda vedi la curva di attività. Puoi modificare il nome, il picco e la DIA di qualsiasi configurazione tranne quella attiva: per cambiare l'insulina che usi, [aggiungi una nuova configurazione e attivala](#Config-Builder-insulin-change-active).

See [Duration of insulin action](#Config-Builder-insulin-dia) to learn more about what it is and how to set it.

## Stato micro

![Virtual Pump status screen](../images/v4/Pumps/virtual_pump_screen.png)

**Manage → Pump** (or **Configuration → Pump → Open plugin**) shows the status of your pump: last connection, base basal rate, battery, reservoir...

* Le informazioni mostrate dipendono dal modello del tuo micro.
* See [pumps page](../Getting-Started/CompatiblePumps.md) for details.

## Loop, AMA / SMB

**Configuration → Loop → Open plugin** (and **Configuration → APS → Open plugin**) show details about the algorithm's calculations and why **AAPS** acts the way it does: last run, the resulting request, and the constraints. The **Loop** screen lists only the constraints that actually limited the delivered temp basal rate or SMB (and why closed loop is not allowed, if that is the case); the **APS** screen lists every constraint that went into the calculation.

I calcoli vengono eseguiti ogni volta che il sistema riceve una nuova lettura dal CGM.

Per maggiori dettagli vedi la [sezione APS della pagina Configurazione](#Config-Builder-aps).

(aaps-screens-profile)=

## Profilo

![Profilo](../images/screens/Screenshots_Profile.png)

**Manage → Profile** (or a tap on the profile name on the main screen) opens the Profile screen: your profiles as a swipeable card carousel, with buttons to add, edit, clone, delete and **activate** a profile.

Profile contains information on your individual diabetes settings, see the detailed **[Profile](../SettingUpAaps/YourAapsProfile.md)** page for more information.

## Automation

![Automation](../images/v4/Screens/automation_overview.png)

**Gestisci → Automazione** elenca le tue regole di automazione. Vedi la pagina dedicata [qui](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Configuration → Communication → NSClientV3 → Open plugin** displays the status of the connection with your Nightscout site: URL, websocket status, queue and a log of the synchronization activity.

Le impostazioni si possono cambiare nelle [impostazioni di NSClient](#Preferences-nsclient).

Per la risoluzione dei problemi vedi questa [pagina](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## BG Source - xDrip, BYODA...

![BG Source screen](../images/screens/Screenshots_BGSource.png)

**Configuration → BG Source → Open plugin** shows the history of CGM readings and offers the option to remove readings in case of failure (i.e. compression low) or duplicate readings.

## Cronologia trattamenti

Open the **menu** (☰) and select **Treatments history** to view, check and correct everything **AAPS** has recorded: carbs and boluses, temp basals, temporary targets, profile switches, careportal entries, loop mode changes and user entries. Vedi [Cronologia trattamenti](#aaps-screens-treatments) nella pagina Rivedere i tuoi dati.

## Navigatore della cronologia

![Navigatore della cronologia](../images/v4/Screens/history_browser.png)

Apri il **menu** (☰) e seleziona **Navigatore della cronologia**.

Ti permette di tornare indietro nella cronologia di **AAPS**. Vedi la pagina dedicata [Rivedere i tuoi dati > Navigatore della cronologia](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Statistiche

![Statistiche](../images/v4/Screens/statistics.png)

Apri il **menu** (☰) e seleziona **Statistiche**.

Gives you statistics about your Total Daily Dose, Time In Range, your glucose profile over the day (AGP) and your insulin cycle pattern, on four tabs. Vedi la pagina dedicata [Rivedere i tuoi dati > Statistiche](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Assistente profilo

Apri il **menu** (☰) e seleziona **Assistente profilo**.

![Assistente profilo](../images/screens/profile_helper.png)

The Profile helper lets you compare profiles and generate starting profiles for children. See [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md) — sections [Build a Profile from scratch for a kid](#your-aaps-profile-profile-from-scratch-for-a-kid) and [Compare two Profiles](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Home screen widgets

**AAPS** provides five widgets that you can add to your phone's home screen, to see your data without opening the app. See the dedicated page [Home screen widgets](../DailyLifeWithAaps/Widgets.md).

![Widget di AAPS nella schermata Home](../images/widgets/home_widgets_full_circle_small.png)