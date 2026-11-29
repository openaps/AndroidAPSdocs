# Operation of AAPS via your Wear OS smartwatch

(Watchfaces-aaps-watchfaces)=

## AAPS Watchfaces

```{warning}
The classic **AAPS** watchfaces run on Wear OS 5 and older only, and Wear OS 5 already limits them. On **Wear OS 6 and newer** the watch app installs one watchface in Google's Watch Face Format instead: your custom watchface as a picture, or the **Complications watchface**. See [Wear OS watch face changes](#wearos-watchface-changes) for what breaks on each Wear OS version, and [the watchface AAPS installs](#wearos-aaps-v4-watchface) for Wear OS 6.
```

On Wear OS 5 and older, several classic watchfaces are built into the **AAPS** watch app. They show the glucose value with delta, IOB, the active basal rate and a graph of the readings. Two taps work on them:

* Double-tap the glucose value to open the **AAPS** main menu
* Double-tap the graph to change its time range

On every Wear OS version, the [complications](#Watchfaces-complications) and the [tiles](#WearOsSmartwatch-wear-os-tiles) described on this page work with any watchface that has room for them.

## Configurazione

Attiva **Smartwatch** in [**Configurazione** > **Comunicazione**](#Config-Builder-wear).

To bolus or take other actions from the watch, turn on **Wear control**. The bolus wizard options for the watch are set in the same place: see [Settings > Wear](#preferences-wear). While **Wear control** is off, the phone refuses every treatment or mode change sent from the watch, and the watch shows *"Wear control is turned off in the Wear settings on the phone."*

With **Open plugin** on the **Wear** card you open the Wear screen:

![Wear plugin screen](../images/screens/wear_plugin.png)

La riga in alto mostra il nome dell'orologio connesso, oppure **(Nessuno smartwatch connesso)**. Da questa schermata puoi

* Resend all data. Might be helpful if watch was not connected for some time, and you want to push the information to the watch.
* Apri le impostazioni dell'orologio direttamente dal telefono.
* Choose which watchface **AAPS** installs on the watch (**Watchface installed on watch**: your custom watchface, or the complications watchface). Questa scheda è mostrata solo mentre è connesso un orologio con **Wear OS 6** o successivo. See [the watchface AAPS installs](#wearos-aaps-v4-watchface).
* Manage the **Custom Watchface** (the card is shown while a watch is connected): **Load Watchface** sends a custom watchface to the watch, **Infos Watchface** lists the details of the loaded watchface and the fields it contains, **More watchfaces** opens the [exchange site](../ExchangeSiteCustomWatchfaces/index.md) in your browser, and **Export template** saves a template you can edit. A preview of the loaded watchface is shown below the buttons. See [Changing to an AAPS Watchface](#WearOS_changing-to-AAPS-watchface).

Ensure notifications from AAPS are not blocked on the watch. Confirmation of an action (e.g. bolus, tempt target) comes via a notification which you will need to swipe and tick.

## Accessing main menu of AAPS

![Menu principale di AAPS sull'orologio](../images/wearos/main_menu.png)

Per aprire il menu principale di **AAPS**, usa uno di questi modi:

* apri **AAPS** dall'elenco delle app dell'orologio
* tocca una complicazione di **AAPS** che apre il menu, vedi [Impostazioni delle complicazioni](#WearOsSmartwatch-complication-settings)
* tocca il tile **Grafico BG** con **Azione al tocco** impostata su **Menu principale**, vedi [Impostazioni dei tile](#WearOsSmartwatch-wear-os-tiles)
* on a classic **AAPS** watchface, double-tap the glucose value

(WearOsSmartwatch-loop-status)=

## Schermata Stato loop

The **Loop Status** screen gives a summary of what the loop is doing, without taking out your phone. Aprila dal menu principale di AAPS (**Stato loop**, oppure **Stato → Loop**), oppure toccando la complicazione **Glicemia**. Il menu **Stato** ha anche una pagina **Micro** e una pagina **TDD** con le dosi totali giornaliere.

![Menu Stato: Micro, Loop e TDD](../images/wearos/status_menu.png)

![Schermata Stato loop](../images/wearos/loop_status.png)

La schermata è un elenco di schede. Scroll down to see them all:

* **Running mode** — the current mode (closed loop, open loop, LGS, suspended, disconnected…) and, for a temporary mode, how long it still runs.
* **Loop result** — when the loop last ran, and the temporary basal or SMB it requested.
* **Scene** — only while a [scene](#scenes-from-watch) is active: its name, the time left (or **Until ended** for a scene without end time) and the **Follow-up** scene that starts when it ends.
* **Targets** — your target, and the temporary target if one is running.
* **Profile** — the name of the active profile, with its **Percentage** and **Timeshift** when they are not the default values. A temporary profile switch is highlighted and shows how long it still runs and the profile it **Returns to** when it ends.
* **Sensitivity** — the same lines as the sensitivity chip on the phone's main screen: the autosens value and the profile, variable and effective ISF.

A small scene icon next to a running mode, a temporary target or a profile switch means it was **set by the active scene**. La stessa icona è mostrata nel selettore della **Modalità esecuzione**.

![Scheda Profilo con un cambio profilo temporaneo impostato da una scena](../images/wearos/loop_status_profile_scene.png)

(WearOsSmartwatch-bolus-calculator)=

## The bolus calculator on the watch

Open **Calculator** from the **AAPS** main menu, from the [Actions tile](#WearOsSmartwatch-wear-os-tiles) or from a complication set to open the wizard. It walks through a few pages, swipe from right to left to go on:

| Carbs                                                           | Richiesta                                                               | Risultato                                                              | Calcolo                                                                            | Conferma                                                               |
| --------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ![Carbs page](../images/wearos/calculator/calculator_carbs.png) | ![Pagina Richiesta](../images/wearos/calculator/calculator_request.png) | ![Pagina Risultato](../images/wearos/calculator/calculator_result.png) | ![Dettagli del calcolo](../images/wearos/calculator/calculator_result_details.png) | ![Pagina Conferma](../images/wearos/calculator/calculator_confirm.png) |

1. **Carbs**: enter the carbs with the **+10**, **+5**, **−** and **+** buttons.
2. **Request**: the last page before the phone takes over. It shows what you entered: the carbs, and the meal type, carb time and percentage when you use them, see [Optional pages](#WearOsSmartwatch-calculator-optional-pages). Tap the check mark to send it to the phone, which runs the calculation.
3. **Result**: the bolus **AAPS** proposes, with the carbs under it: the carbs now and the eCarbs later, the carb time and the bell of the eat reminder. Regola la dose con **−** e **+**, vedi sotto. Scroll down for the **Calculation** card: tap it to see every line of the calculation, the same as on the phone.
4. **Confirm**: swipe to the second page and tap the check mark. Il telefono eroga il bolo e registra i carboidrati.

(WearOsSmartwatch-calculator-optional-pages)=

### Pagine opzionali

Three watch settings each add a page after **Carbs**. They are off by default. Open the **AAPS** main menu, then **Settings** > **Interface**, and turn on the ones you want; when more than one is on, the pages come in the order **Meal type**, **Carb time**, **Percentage**. The dots at the bottom of the calculator show how many pages it has.

| Settings                                                                                           | Tipo di pasto                                                                 | Carb time                                                               | Percentuale                                                                  |
| -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| ![Impostazioni del calcolatore sull'orologio](../images/wearos/calculator/calculator_settings.png) | ![Pagina Tipo di pasto](../images/wearos/calculator/calculator_meal_type.png) | ![Carb time page](../images/wearos/calculator/calculator_carb_time.png) | ![Pagina Percentuale](../images/wearos/calculator/calculator_percentage.png) |

* **Calculator Meal Type**: **Bread**, **Cake** or **Pizza**, which splits the carbs of a slow meal into carbs now and eCarbs later, see [Choosing the meal type](#WearOsSmartwatch-wizard-meal-type).
* **Calculator Carb Time**: the minutes until you eat, with a **Set alarm** bell for the eat reminder, see [Carb time and the eat reminder](#WearOsSmartwatch-wizard-carb-time).
* **Calculator Percentage**: a percentage of the calculated bolus, for example 70 % when you want a smaller dose. It starts at the **Bolus percentage** of the phone's [Bolus wizard settings](#Preferences-deliver-this-part-of-bolus-wizard-result), 100 % unless you changed it. Vedi anche la nota in [Regolare il bolo nella pagina del risultato](#WearOsSmartwatch-wizard-result).

(WearOsSmartwatch-wizard-result)=

### Regolare il bolo nella pagina del risultato

La pagina del risultato mostra il bolo che **AAPS** propone, insieme a un pulsante **−** e a un pulsante **+**. Usali per regolare la dose prima di confermarla, senza tornare al telefono.

| Proposto                                                                        | More                                                                                 | Less                                                                                   |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| ![Il bolo proposto](../images/wearos/calculator/calculator_result_proposed.png) | ![Il bolo aumentato di 0,20 U](../images/wearos/calculator/calculator_result_up.png) | ![Il bolo diminuito di 0,10 U](../images/wearos/calculator/calculator_result_down.png) |

* Each press changes the bolus by **one step of your pump**, so the amounts offered always match what your pump can actually deliver.
* **Tieni premuto** un pulsante per continuare a cambiare il valore. The longer you hold, the faster it goes.
* You cannot go below **0 U**, nor above your **max bolus** setting.

Il totale aggiornato è mostrato nella pagina del risultato, così vedi sempre la quantità che stai per confermare. The change is shown after the carbs, for example *(+0.20 U)*, and the button you used turns green for more or red for less.

If **AAPS** had to limit the dose, for example because the calculated bolus is above your **max bolus** setting, a warning line in amber below the total says so (for example *"Bolus constraint applied"*). Lo stesso vale per una quantità di carboidrati limitata.

```{admonition} This is not the same as Calculator Percentage :class: note The **Calculator Percentage** setting lets you enter a *percentage* of the calculated bolus **before** the result page appears. I pulsanti **−** e **+** regolano la *quantità finale* **nella** pagina del risultato. Puoi usare entrambi.

    <br />(WearOsSmartwatch-wizard-meal-type)=
    
    ### Choosing the meal type
    
    The watch calculator can split the carbs of a slow meal into carbs now and eCarbs later, like the [carbs type](#AapsScreens-carbs-type) of the phone wizard. Turn on **Calculator Meal Type** in the watch's **Settings** > **Interface**. The setting is off by default, and then the **Meal type** page is skipped.
    
    * After you enter the carbs, a **Meal type** page shows three icons: **Bread**, **Cake** and **Pizza**. Tap an icon: its name and the carbs it gives show below the icons, for example *65 g* for bread, or *52+22 g* for pizza (52 g now and 22 g of eCarbs later). **Bread** is the default and keeps all the carbs now.
    * Le pagine di richiesta e di conferma mostrano i carboidrati nello stesso modo (*52+22 g*). La pagina del risultato mostra anche quando iniziano gli eCarbs e quanto durano.
    * The bolus is calculated only for the carbs eaten now. The split uses the same numbers as the phone wizard.
    
    (WearOsSmartwatch-wizard-carb-time)=
    
    ### Carb time and the eat reminder
    
    With **Calculator Carb Time** turned on in the watch's **Settings** > **Interface**, a **Carb time** page follows the carbs: the minutes until you eat, like the [carb time](#aaps-screens-bolus-wizard) of the phone wizard. **Now** is the default. **−** e **+** lo spostano a passi di 5 minuti, fino a un'ora prima o dopo adesso. A time in the past is for carbs you have eaten already.
    
    With a time in the future, a **Set alarm** bell appears under the value. It is on by default, tap it to turn it off. The request and result pages show the carb time, for example *+30 min*, and the bell. The phone records the carbs at that time, moves the eCarbs of the meal type with it, and starts its **time to eat** reminder.
    
    | Result | BG graph | Running | Time to eat |
    | --- | --- | --- | --- |
    | ![Result page with a carb time](../images/wearos/calculator/calculator_result_carb_time.png) | ![The reminder in the BG graph](../images/wearos/eat_reminder/eat_reminder_graph.png) | ![The running reminder](../images/wearos/eat_reminder/eat_reminder_running.png) | ![The reminder rings](../images/wearos/eat_reminder/eat_reminder_ringing.png) |
    
    The reminder also lives on the watch, so it rings when the phone is out of reach too:
    
    * The **BG Graph** screen, the **BG Graph** tile and the graph of the **Complications watchface** draw a dashed orange line where the reminder rings, with the minutes left next to it.
    * While it runs, a silent **Time to eat** notification with **Stop** and **+5 min** sits in the notification stream. It comes back when you swipe it away, until the reminder is over.
    * When the time has come, the watch vibrates, and again every half minute for five minutes until you answer. The notification offers **Silence** and **+5 min**, and swiping it away silences it too.
    
    **Stop**, **Silenzia** e **+5 min** fanno la stessa cosa sull'orologio, sul telefono e su un **AAPSClient**, e tutti mostrano lo stesso promemoria.
    
    (Watchfaces-complications)=
    
    ## Complications
    
    _Complication_ is a term from traditional watchmaking, where it describes addition to the main watchface - as another small window or sub-dial (with date, day of the week, moon phase, etc.). Wear OS 2.0 brings that metaphor to allow custom data providers, like weather, notifications, fitness counters and more - to be added to any watchfaces that support complications.
    
    AAPS Wear OS app supports complications since build `2.6`, and allow any third party watchface that supports complications to be configured to display AAPS related data (BG with the trend, IOB, COB, etc.).
    
    Complications also serve as **shortcut** to AAPS functions. By tapping them you can open AAPS related menus and dialogs (depending on complication type and configuration).
    
    ![The Complications watchface, every slot filled with an AAPS complication](../images/wearos/complications_on_watchface.png)
    
    ### Complication Types
    
    AAPS Wear OS app provides only raw data, according to predefined formats. It is up to third-party watchface to decide where and how to render complications, including its layout, border, color, and font. From many Wear OS complication types available, AAPS uses:
    
    * `SHORT TEXT` - Contains two lines of text, 7 characters each, sometimes referred to as value and label. Usually rendered inside a circle or small pill - one below another, or side by side. È una complicazione con pochissimo spazio. AAPS tries to remove unnecessary characters to fit-in: by rounding values, removing leading and trailing zeroes from values, etc.
    * `LONG TEXT` - Contiene due righe di testo, di circa 20 caratteri ciascuna. Usually rendered inside a rectangle or long pill - one below another. It is used for more details and textual status.
    * `RANGED VALUE` - Usato per valori in un intervallo predefinito, come una percentuale. It contains icon, label and is usually rendered as circle progress dial.
    * `LARGE IMAGE` - Custom background image that can be used (when supported by watchface) as background.
    * `SMALL IMAGE` / `MONOCHROMATIC IMAGE` - Una piccola icona. In a `SMALL IMAGE` slot AAPS draws it in its own colour; in a `MONOCHROMATIC IMAGE` slot the watchface tints it.
    
    ### Complication Setup
    
    To add complication to watchface, configure it by long press and clicking the gear icon below. Depending on how specific watchface configures them - either click on placeholders or enter the watchface setup menu for complications. Le complicazioni di AAPS sono raggruppate sotto la voce di menu AAPS.
    
    When configuring complications on watchface, Wear OS will present and filter the list of complications that can be fit into selected complication place on watchface. If specific complications cannot be found on the list, it is probably due to its type that cannot be used for the given place.
    
    ### Complicazioni fornite da AAPS
    
    AAPS fornisce le complicazioni qui sotto. "Opens" is what a tap does with **Complication Tap Action** left at **Default**, see [Complication related settings](#WearOsSmartwatch-complication-settings).
    
    **Glucose**
    
    * **Blood Glucose** (`SHORT TEXT`, opens _Loop Status_): the glucose value with the trend arrow on the first line, the age of the reading and the delta on the second.
    * **Blood Glucose (large)** (`SHORT TEXT`, opens _BG Graph_): the glucose value alone on the first line, so the watchface can draw it big. L'età e la freccia di tendenza sono nella seconda riga.
    * **BG Graph** (`SMALL IMAGE` / `LARGE IMAGE`, opens _BG Graph_): the BG graph as a picture, for watchfaces with an image slot. This is the graph on the **Complications watchface**.
    * **Full Status** (`LONG TEXT`, opens _Menu_): most of the data in one line: the glucose value with the trend arrow, the delta and the age of the reading, then carbs on board, insulin on board and the basal rate.
    * **Full Status (flipped)** (`LONG TEXT`, opens _Menu_): the same, with the two lines swapped, for watchfaces that show only one of the two lines of a `LONG TEXT` slot.
    
    **Insulin and carbs**
    
    * **IoB Icon** (`SHORT TEXT`, opens _Bolus_): insulin on board with a syringe icon.
    * **IoB Detailed** (`SHORT TEXT`, opens _Bolus_): total insulin on board on the first line, the bolus and basal parts on the second.
    * **CoB Icon** (`SHORT TEXT`, opens _Wizard_): carbs on board with a carbs icon.
    * **CoB Detailed** (`SHORT TEXT`, opens _Wizard_): the carbs on board now on the first line, the carbs still to come (eCarbs) on the second.
    * **CoB & IoB** (`SHORT TEXT`, opens _Wizard_): insulin on board on the first line, carbs on board on the second.
    
    **Basale e target**
    
    * **Velocità basale** (`SHORT TEXT`, apre _Menu_): la velocità basale attuale.
    * **BR & IoB** (`SHORT TEXT`, apre _Menu_): l'insulina attiva nella prima riga, la velocità basale nella seconda.
    * **BR & Target** (`SHORT TEXT`, opens _Temp Target_): the target on the first line, with the time left when a temporary target runs, and the basal rate on the second.
    * **Target** (`SHORT TEXT`, opens _Temp Target_): the target on the first line and, while a temporary target runs, its time left on the second.
    * **BR, CoB & IoB** (`SHORT TEXT`, opens _Menu_): the basal rate on the first line, carbs on board and insulin on board on the second.
    
    **Loop and phone**
    
    * **Running mode** (`SMALL IMAGE` / `ICON`, opens _Running mode picker_): the current loop mode as an icon: closed loop, open loop, low glucose suspend, suspended, disconnected or disabled. A tap opens a picker with the mode changes allowed right now, for example **Suspend loop**, **Disconnect pump**, **Resume loop** or **Reconnect pump**. The same picker is in the **AAPS** main menu under **Running mode**.
    * **Uploader/Phone Battery** (`RANGED VALUE` / `SHORT TEXT` / `ICON`, opens _Status_): the battery of the **AAPS** phone, as a gauge with a battery icon, as a number, or as the icon alone. Si aggiorna insieme agli altri dati di **AAPS**, di solito ogni 5 minuti con una nuova lettura.
    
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
      * _Running mode_: the running mode picker. Needs **Wear control** turned on in the phone's Wear settings, otherwise the main menu opens instead.
      * _None_: a tap does nothing
    * **BG graph time range** (default `3 hours`): how many hours the **BG Graph** complication shows, 1, 3 or 6. The BG Graph tile has its own setting.
    * **Unicode in Complications** (default `On`): the complications use Unicode symbols like `Δ` for the delta, `⁞` as separator and `⎍` for the basal rate. How they look depends on the font of the watchface. Turn this `Off` when a watchface draws them as boxes or blanks.
    
    (WearOsSmartwatch-wear-os-tiles)=
    
    ## Wear OS Tiles
    
    Tiles are the pages you reach by swiping from the watchface. **AAPS** brings seven of them, each a set of up to four buttons. A tap on a button opens the matching dialog on the watch, or asks you to confirm, and the phone then does the work. A tile is a shortcut, not a status display: it does not hold the state of the phone app.
    
    Before using the tiles, turn on **Wear control** in [Settings > Wear](#preferences-wear).
    
    ### Adding a tile
    
    There are two ways, depending on your watch and phone:
    
    1. On the watch: swipe from the watchface past the last tile to **Add tile** and pick an **AAPS** tile. On most watches a long-press on a tile also opens the add and remove view.
    2. On the phone, in the companion app for your watch (**Galaxy Wearable** for Samsung, **Wear OS** for other brands): open **Tiles**, tap **Add** and pick the **AAPS** tiles you want. Puoi cambiare l'ordine dei tile trascinandoli.
    
    ![I sette tile di AAPS nell'app companion](../images/wearos/tiles/tiles_list_companion_app.png)
    
    ### Impostazioni dei tile
    
    I tile **Azioni**, **Target Temporaneo**, **Grafico BG** e **Scena** hanno impostazioni sull'orologio. Apri il menu principale di **AAPS**, poi **Impostazioni** > **Tile**, e scegli il tile. A long-press on the tile also opens its settings, except on Pixel watches. The other three tiles are filled from the phone and have nothing to set on the watch.
    
    | Main menu | Settings | Tiles |
    | --- | --- | --- |
    | ![AAPS main menu, Settings](../images/wearos/tiles/tile_settings_menu.png) | ![Settings, Tiles](../images/wearos/tiles/tile_settings_settings.png) | ![Tiles, pick the tile](../images/wearos/tiles/tile_settings_tiles.png) |
    
    The settings of a tile are a list of its four places. Tap a place to pick what it shows, or **None** to leave it empty.
    
    | Long-press on the tile | Settings of the Temp Target tile |
    | --- | --- |
    | ![Long-press on a tile, tap the pencil](../images/wearos/tiles/tile_settings_long_press.png) | ![Temp Target tile settings, one entry per place](../images/wearos/tiles/tile_settings_temp_target.png) |
    
    Every tile has four places. Un tile con più voci mostra le prime quattro.
    
    ### Actions tile
    
    ![Actions tile](../images/wearos/tiles/tile_actions.png)
    
    Shortcuts to the dialogs of the **AAPS** watch app. Pick up to four of these in the tile settings:
    
    * **Calc**: the bolus calculator, with a carbs input, an optional percentage [1] and an optional meal type [2]
    * **Treat**: insulin and carbs in one go
    * **Insulin**: a bolus, entered in units
    * **Carbs**: carbs, also extended carbs. A **negative** amount is accepted, down to your current COB, to correct carbs you entered earlier. Carb removals are shown on the watch's BG graph.
    * **eCarbs**: extended carbs
    * **TempT**: a temporary target with a custom target and duration
    * **Profile switch**: a profile switch with percentage, time shift and duration
    
    ![Actions tile settings: one entry per place](../images/wearos/tiles/tile_settings_actions.png)
    
    The dialogs the buttons open. Swipe from right to left to reach the next page of a dialog, and tap the check mark on the last page to send the request to the phone:
    
    | Treat | Insulin | Carbs | eCarbs | TempT | Profile switch |
    | --- | --- | --- | --- | --- | --- |
    | ![Treatment dialog, insulin page](../images/wearos/dialogs/dialog_treatment.png) | ![Insulin dialog](../images/wearos/dialogs/dialog_insulin.png) | ![Carbs dialog](../images/wearos/dialogs/dialog_carbs.png) | ![eCarbs dialog](../images/wearos/dialogs/dialog_ecarbs.png) | ![Temp Target dialog, duration page](../images/wearos/dialogs/dialog_temp_target.png) | ![Profile switch dialog](../images/wearos/dialogs/dialog_profile_switch.png) |
    
    [1] In the watch's **Settings** > **Interface**, turn on **Calculator Percentage** to show the percentage input in the bolus calculator. La percentuale predefinita viene da ["Percentuale bolo"](#Preferences-deliver-this-part-of-bolus-wizard-result) del telefono. The other calculator settings are those of the phone under **Settings** > **Bolus wizard settings**.
    
    [2] In the watch's **Settings** > **Interface**, turn on **Calculator Meal Type** to show the **Meal type** page, where you pick **Bread**, **Cake** or **Pizza** to split the carbs of a slow meal into carbs now and eCarbs later. Vedi [Scegliere il tipo di pasto](#WearOsSmartwatch-wizard-meal-type).
    
    ### Temp Target tile
    
    ![Temp Target tile](../images/wearos/tiles/tile_temp_target.png)
    
    Temporary targets from the phone's presets. Set the duration and the target of each preset on the phone under **Settings** > [Default temp targets](#Preferences-default-temp-targets). Pick up to four of these in the tile settings:
    
    * **Activity**: for sport
    * **Eating**: eating soon, a lower target so there is more insulin on board at the meal
    * **Hypo**: a higher target during a hypo treatment
    * **Manual**: a custom target and duration
    * **Cancel**: stops the running temporary target. The button is shown only while a temporary target is running.
    
    ### Quick Wizard tile
    
    ![Quick Wizard tile](../images/wearos/tiles/tile_quick_wizard.png)
    
    The [QuickWizard](#quickwizards) entries of the phone that have **Show on Watch** turned on, within their valid hours. Una voce di carboidrati mostra i suoi carboidrati in g, una voce di insulina la sua dose fissa in U. Un tocco esegue la voce dopo una conferma sull'orologio. There is nothing to set on the watch: edit the entries on the phone, and turn on **Show on Watch** under **Device Selection** for each entry you want on the tile. Outside the valid hours of all your entries, the tile shows **No config available**.
    
    ![Una voce di Assistente Rapido con Mostra sull'orologio attivo, e il tile in cui appare](../images/wearos/quickwizard_watch_phone.png)
    
    ### Tile Scena
    
    ![Tile Scena](../images/wearos/tiles/tile_scene.png)
    
    Le [Scene](#scenes-from-watch) del telefono. Each of the four places is set to **Automatic**, **None** or one scene in the tile settings. An **Automatic** place takes the next scene from the phone's list that no other place has claimed. A place set to a scene that no longer exists on the phone shows **Unavailable**.
    
    ![Scene tile settings, four places set to Automatic](../images/wearos/tiles/tile_settings_scene.png)
    
    ### Running mode tile
    
    ![Running mode tile](../images/wearos/tiles/tile_running_mode.png)
    
    The [running modes](#aaps-screens-running-mode) you can switch to from the current one, with the same icons as on the phone: closed loop, low glucose suspend, open loop, disable loop, suspend loop and disconnect pump, or resume and reconnect while one of those runs. **Sospendi loop** e **Disconnetti micro** chiedono prima una durata. The phone decides which modes are offered, the watch shows the first four and leaves out **Disable loop** when **Suspend loop** is on the list.
    
    ### User Action tile
    
    ![User Action tile](../images/wearos/tiles/tile_user_action.png)
    
    One button for each [automation](#automations-automation-triggers) on the phone whose trigger is **User action**. Un tocco ti chiede di confermare, poi il telefono esegue le azioni dell'automazione. The buttons are named after the automations, so give them short names. There is nothing to set on the watch.
    
    ### BG Graph tile
    
    ![BG Graph tile](../images/wearos/tiles/tile_bg_graph.png)
    
    The glucose value with arrow, delta and age, below it IOB, COB, basal rate and target, and the BG graph with predictions, boluses, carbs and SMBs. Due impostazioni sull'orologio: **Intervallo di tempo** (1, 3 o 6 ore) e **Azione al tocco**, che apre il **Grafico BG** completo, il **Menu principale** o la schermata **Stato loop**.
    
    ![The BG Graph screen](../images/wearos/bg_graph.png)
    
    ![BG Graph tile settings: Time range and Tap action](../images/wearos/tiles/tile_settings_bg_graph.png)
    
    ## Always on
    
    This section and the next apply to the classic **AAPS** watchfaces on Wear OS 5 and older. On Wear OS 6 the **Complications watchface** has an always-on display of its own, see [the watchface AAPS installs](#wearos-aaps-v4-watchface).
    
    Una lunga durata della batteria è una sfida per gli smartwatch Android Wear OS. Some smartwatches get as much as 30 hours before recharging. Per risparmiare al massimo la batteria, il display dovrebbe essere spento quando non lo usi. Most watches support the “Always on” display.
    
    Since AAPS version 3, we can use a “Simplify UI” during always-on-mode. This UI only contains the blood glucose, direction, and time. This UI is power-optimized with less frequent updates, showing less information and lighting up fewer pixels to save power on OLED displays.
    
    The simplified UI mode is available for the Digital Style and Custom watchfaces. The simplified UI is optional and is configured through the watch face settings (long press the watch face and click “edit” or the gear icon). Select the configuration “Simplify UI" and set it to “Always On Mode” or “Always On and Charging”.
    
    ### Night-time mode
    
    While charging, it would be helpful if the display could stay “always-on” and show your blood glucose during the night. However, the standard watch-faces are too bright and have too much information, and the details are hard to read with sleepy eyes. Therefore, we added an option for the watch-face to simplify the UI only during charging when set in the configuration.
    
    The simplified UI mode is available for the Digital Style and Custom watchfaces. The simplified UI is optional and is configured through the watch face settings (long press the watch face and click “edit” or the gear icon). Select the configuration “Simplify UI" and set it to “During Charging” or “Always On and Charging”.
    
    The Android developer options enable your watch to stay awake during charging. Per rendere disponibili le opzioni sviluppatore, vedi la [documentazione ufficiale](https://developer.android.com/training/wearables/get-started/debugging). Imposta “Rimani attivo durante la ricarica” su “on” nelle opzioni sviluppatore.
    
    Note: not all displays can handle always-on very well. It can cause screen burn-in, especially on the older OLED displays. The watches will generally dim the display to prevent burn-in; please check your owner’s manual, the manufacturing, or the internet for advice.
    
    ![Quadrante da comodino](../images/wearos/Watchface_nightstand.jpg)
    
    ![Interfaccia semplificata](../images/wearos/Watchface_simplified_ui.png)
    
    (WearOsSmartwatch-phone-alarms)=
    
    ## Allarmi del telefono sull'orologio
    
    ![Un allarme del telefono sull'orologio](../images/wearos/alarm/phone_alarm_ringing.png)
    
    L'orologio mostra gli allarmi del telefono, così vedi perché il telefono suona e puoi rispondere dal polso. L'orologio vibra, e di nuovo ogni mezzo minuto per cinque minuti finché non rispondi. A notification shows the title and the text of the alarm, with the same answers as the [time to eat](#WearOsSmartwatch-wizard-carb-time) reminder:
    
    * **Silence**, or a swipe: the alarm stops, and the alarm screen on the phone closes.
    * **Mute 5 min**: the alarm stops and rings again after five minutes, on the phone and on the watch.
    
    Two kinds of alarm reach the watch:
    
    * The alarm screen of the phone (pump errors, automation alarms, BG alarms): **Silence** and **Mute 5 min**.
    * Notifiche urgenti con un suono, come *Micro irraggiungibile* o un allarme di Nightscout: solo **Silenzia**. Il telefono ha solo **Ignora** per queste, e tornano da sole finché dura la loro causa.
    
    The *time to eat* reminder is not sent this way: the watch rings that one by itself.
    
    ## Snooze Alert shortcut
    
    The watch [shows the alarm](#WearOsSmartwatch-phone-alarms) itself; the shortcut is a second way to silence it, with one press. Puoi creare una scorciatoia per posticipare gli avvisi/allarmi di AAPS. Muting the sound via your watch is convenient and faster without reaching for your phone. Nota: devi comunque controllare il messaggio di allarme sul telefono e gestirlo di conseguenza, ma puoi farlo più tardi. When your watch has two buttons, you can assign a key to the `AAPS Snooze Alert` program.
    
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
    * Start with simpler watchfaces. Aggiungi una complicazione alla volta e osserva come influisce sulla durata della batteria.
    * Use a dark theme on the watchface. On OLED displays fewer lit pixels mean less power and less burn-in.
    * Check what performs better on your watch: AAPS stock watchfaces or other watchfaces with AAPS Complications.
    * Observe over a few days, with different activity profiles. Most watches activate the display on glancing, movement and other usage-related triggers.
    * Check your global system settings that affect performance: notifications, backlight/active display timeout, when GPS is activated.
    * Check [list of tested phones and watches](#Phones-list-of-tested-phones) and [ask community](../GettingHelp/WhereCanIGetHelp.md) for other users experiences and reported battery lifetime.
    * **We cannot guarantee that data displayed on watchface or complication is up-to-date**. In the end, it is up to Wear OS to decide when to update a watchface or a complication. Even when the AAPS app requests update, the System may decide to postpone or ignore updates to conserve battery. When in doubt and low on battery on watch - always double-check with main AAPS app on phone.
    
    (Watchfaces-troubleshooting-the-wear-app)=
    
    ## Troubleshooting the wear app
    
    If the watch shows no data or old data, first check the connection between the watch and the phone, see [Troubleshooting the AAPS watch - AAPS phone communication](#wear-os-watch-phone-communication). For a watch on Wear OS 5, see also the [general troubleshooting recommendations for Wear OS 5](#wear-os-5-troubleshooting). A complication that does not update has the same causes as a tile or watchface that does not update, so check those first.
    
    ## Additional AAPS custom watchfaces are also available
    
    [Here](../ExchangeSiteCustomWatchfaces/index.md) you can download Zip-Files with custom watchfaces made by other users.
    
    ## Build your own watchface
    
    If you want to build your own watchface, follow the [guide here](../ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md).
    
    Quando hai creato una watchface personalizzata, puoi condividere la tua watchface personalizzata di **AAPS** con gli altri: il file zip si può caricare nella cartella "ExchangeSiteCustomWatchfaces" con una Pull Request su GitHub. During merge of the pull request, the documentation team will extract the CustomWatchface.png file and prefix it with the filename of the Zip-file.
    
    (WearOsSmartwatch-complications-watchface-download)=
    
    ## Make your own version of the Complications watchface
    
    The **Complications watchface** that **AAPS** installs on Wear OS 6 (see [the watchface AAPS installs](#wearos-aaps-v4-watchface)) is made with Samsung's **Watch Face Studio**. Its project file is free to download, so you can change it to your taste, or use it on a watch with Wear OS 5 or older where **AAPS** does not install it:
    
    [Complications watchface (AAPS V4), zip](https://github.com/openaps/AndroidAPSdocs/raw/refs/heads/master/docs/_static/wearos/Complications_watchface_AAPS_V4.zip)
    
    The zip holds four files:
    
    * `AAPS V4_0_2.wfs`: the project. Open it in [Watch Face Studio](https://developer.samsung.com/watch-face-studio/download.html), change what you like, and install it on the watch from there.
    * `com.watchfacestudio.aapsv4.apk`: the watchface as it is, ready to install with [adb](https://developer.android.com/tools/releases/platform-tools): `adb install com.watchfacestudio.aapsv4.apk` with the watch connected over ADB debugging.
    * `README.txt`: the two recommended complication setups, the same as on the [Wear OS page](#wearos-complications-watchface-setup).
    * `AAPS V4.png`: un'anteprima.
    
    ```{admonition} This is not a custom watchface
    :class: note
    The zip is not a custom watchface for **Load Watchface** in the **Wear** plugin, and the phone cannot install it. It must be unzipped and installed on the watch with Watch Face Studio or adb, as above.