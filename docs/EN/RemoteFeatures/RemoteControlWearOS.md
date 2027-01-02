(operation-of-aaps-via-your-wear-os-smartwatch)=
# Remote control from a Wear OS watch

(Watchfaces-aaps-watchfaces)=

## AAPS Watchfaces

```{warning}
The classic **AAPS** watchfaces run on Wear OS 5 and older only, and Wear OS 5 already limits them. On **Wear OS 6 and newer** the watch app installs one watchface in Google's Watch Face Format instead: the **Overview watchface**, the **Complications watchface** or your custom watchface as a picture. See [Wear OS watch face changes](#wearos-watchface-changes) for what breaks on each Wear OS version, and [the watchface AAPS installs](#wearos-aaps-v4-watchface) for Wear OS 6.
```

On Wear OS 5 and older, several classic watchfaces are built into the **AAPS** watch app. They show the glucose value with delta, IOB, the active basal rate and a graph of the readings. Two taps work on them:

* Double-tap the glucose value to open the **AAPS** main menu
* Double-tap the graph to change its time range

On every Wear OS version, the [complications](#Watchfaces-complications) and the [tiles](#WearOsSmartwatch-wear-os-tiles) described on this page work with any watchface that has room for them.

## Configuration

Enable **Wear** in [**Configuration** > **Communication**](#Config-Builder-wear).

To bolus or take other actions from the watch, turn on **Wear control**. The bolus wizard options for the watch are set in the same place: see [Settings > Wear](#preferences-wear). While **Wear control** is off, the phone refuses every treatment or mode change sent from the watch, and the watch shows *"Wear control is turned off in the Wear settings on the phone."*

With **Open plugin** on the **Wear** card you open the Wear screen:

![Wear plugin screen](../images/screens/wear_plugin.png)

The top line shows the name of the connected watch, or **(No Watch Connected)**. From this screen you can

* Resend all data.
  Might be helpful if watch was not connected for some time, and you want to push the information to the watch.
* Open settings on your watch directly from your phone.
* Choose which watchface **AAPS** installs on the watch (**Watchface installed on watch**: the Overview watchface, the Complications watchface or your custom watchface). This card is only shown while a **Wear OS 6** or newer watch is connected. See [the watchface AAPS installs](#wearos-aaps-v4-watchface).
* Manage the **Custom Watchface** (the card is shown while a watch is connected): **Load Watchface** sends a custom watchface to the watch, **Infos Watchface** lists the details of the loaded watchface and the fields it contains, **More watchfaces** opens the [exchange site](../ExchangeSiteCustomWatchfaces/index.md) in your browser, and **Export template** saves a template you can edit. A preview of the loaded watchface is shown below the buttons. See [Changing to an AAPS Watchface](#WearOS_changing-to-AAPS-watchface).

Make sure that notifications from **AAPS** are not blocked on the watch. The watch uses them for:

* the progress of a bolus, with a **CANCEL BOLUS** button
* the suggestion of the loop in open loop: tap the notification to open the confirm screen. This needs **Wear control** turned on
* the [time to eat](#WearOsSmartwatch-wizard-carb-time) reminder and the [phone alarms](#WearOsSmartwatch-phone-alarms)

The confirmation of an action that you start on the watch, for example a bolus or a temporary target, is not a notification. It opens as a screen, see [Confirming an action on the watch](#WearOsSmartwatch-confirm).

(WearOsSmartwatch-main-menu)=

## Accessing main menu of AAPS

![AAPS main menu on the watch](../images/wearos/main_menu.png)

To open the main menu of **AAPS**, use one of these:

* open **AAPS** from the watch's app list
* tap an **AAPS** complication that opens the menu, see [Complication related settings](#WearOsSmartwatch-complication-settings)
* tap the **BG Graph** tile with its **Tap action** set to **Main Menu**, see [Tile settings](#WearOsSmartwatch-wear-os-tiles)
* on a classic **AAPS** watchface, double-tap the glucose value

{bdg-info}`AAPS 4.0.3+` The main menu has the same three groups as the bottom bar of the phone. What you do comes first, then what you read, and **Settings** is last:

* **Treatments**: a list with **Calculator**, **eCarbs** and **Treatment**.
* **Scenes**: the [Scene picker](#WearOsSmartwatch-scene-picker).
* **Manage**: a list with **Temp Target**, **Profile switch** and **Running mode**. **Profile switch** opens the [Profile picker](#WearOsSmartwatch-profile-picker). **Prime/Fill** is in this list when it is turned on in the watch settings.
* **Loop status**, **BG Graph**, **Status** and **Settings**.

| Treatments | Manage |
| --- | --- |
| ![The Treatments list: Calculator, eCarbs and Treatment](../images/wearos/menu_treatments.png) | ![The Manage list: Temp Target, Profile switch and Running mode](../images/wearos/menu_manage.png) |

The **Treatments** list starts with your [QuickWizard](#quickwizards) entries that have **Show on Watch** turned on and are within their valid hours. They are the entries of the [Quick Wizard tile](#WearOsSmartwatch-wear-os-tiles), but the list shows all of them and not only four. A carbs entry shows its carbs in g, an insulin entry its fixed dose in U. A thin line separates them from **Calculator**, **eCarbs** and **Treatment**. A tap on an entry asks you to confirm on the watch. After the confirmation the watch goes back to the watch face, where you see the result. Outside the valid hours of all your entries, the list has only its three fixed rows.

![The Treatments list with QuickWizard entries at the top](../images/wearos/menu_treatments_quickwizard.png)

**AAPS** 4.0.2 and older have no **Scenes** entry, and show the entries of **Treatments** and **Manage** as rows of the main menu.

{bdg-info}`AAPS 4.0.3+` A picker that you open from the menu (**Scenes**, **Temp Target**, **Profile switch** or **Running mode**) stays open after your choice, and its top shows the new state. A picker that a complication or a tile opened closes after your choice.

(WearOsSmartwatch-confirm)=

## Confirming an action on the watch

An action from the watch has two steps. First the watch sends your request to the phone, and the phone answers with what it will do. Then you confirm this on the watch with the check mark, and the phone does it.

{bdg-info}`AAPS 4.0.2+` After each step the watch waits for the answer of the phone. It shows **Sent** only when the phone has answered. Before 4.0.2, a watch that is paired to the main phone showed a success at once.

| Slow answer | No answer | No connection |
| --- | --- | --- |
| ![Spinner with the text Waiting for phone](../images/wearos/confirm/confirm_waiting_for_phone.png) | ![Error: the phone did not answer, nothing was done](../images/wearos/confirm/confirm_no_answer.png) | ![Error: no connection to the phone, nothing was done](../images/wearos/confirm/confirm_no_connection.png) |

* **A slow answer.** When the answer takes more than 1.5 seconds, the watch shows a spinner with **Waiting for phone…** Over Bluetooth the answer usually comes sooner, and you do not see the spinner. A watch that is paired to an **AAPSClient** phone shows **Contacting master…**, because that phone asks the main phone.
* **No answer to a request.** After 20 seconds the watch shows *"The phone did not answer. Nothing was done. Check the connection to the phone."* Send the request again.
* **No answer after you confirmed.** After 20 seconds the watch shows *"State unknown — check phone"*. The phone may have done the action. Check the phone before you try again.
* **The watch cannot send.** For a request, the watch shows *"No connection to the phone. Nothing was done."* at once. For a confirmation, it shows *"Not sent to the phone. Check the phone before you try again."*

When you send the same request again while the watch waits, only the confirmation for the newest request shows. **Prime/Fill** and the buttons of the [User Action tile](#WearOsSmartwatch-wear-os-tiles) show **Sent** at once after you confirm, as before.

(WearOsSmartwatch-loop-status)=

## Loop Status screen

The **Loop Status** screen gives a summary of what the loop is doing, without taking out your phone. Open it from the AAPS main menu (**Loop status**, or **Status → Loop**), or by tapping the **Blood Glucose** complication. The **Status** menu also has a **Pump** page and a **TDD** page with the total daily doses.

![Status menu: Pump, Loop and TDD](../images/wearos/status_menu.png)

![Loop Status screen](../images/wearos/loop_status.png)

The screen is a list of cards. Scroll down to see them all:

* **Running mode** — the current mode (closed loop, open loop, LGS, suspended, disconnected…) and, for a temporary mode, how long it still runs.
* **Loop result** — when the loop last ran, and the temporary basal or SMB it requested. {bdg-info}`AAPS 4.0.3+` It shows the same temporary basal and SMB as the insulin now line of the [Overview watchface](#wearos-overview-watchface).
* **Scene** — only while a [scene](#scenes-from-watch) is active: its name, the time left (or **Until ended** for a scene without end time) and the **Follow-up** scene that starts when it ends. {bdg-info}`AAPS 4.0.3+` A row **SMB** with **On** or **Off** shows when the scene changes SMB.
* **Targets** — your target, and the temporary target if one is running.
* **Profile** — the name of the active profile, with its **Percentage** and **Timeshift** when they are not the default values. A temporary profile switch is highlighted and shows how long it still runs and the profile it **Returns to** when it ends.
* **Sensitivity** — the same lines as the sensitivity chip on the phone's main screen: the autosens value and the profile, variable and effective ISF.

A small scene icon next to a running mode, a temporary target or a profile switch means it was **set by the active scene**. The same icon is shown in the **Running mode** picker.

![Profile card with a temporary profile switch set by a scene](../images/wearos/loop_status_profile_scene.png)

(WearOsSmartwatch-bolus-calculator)=

## The bolus calculator on the watch

Open **Calculator** from **Treatments** in the **AAPS** main menu, from the [Actions tile](#WearOsSmartwatch-wear-os-tiles) or from a complication set to open the wizard. It walks through a few pages, swipe from right to left to go on:

| Carbs | Request | Result | Calculation | Confirm |
| --- | --- | --- | --- | --- |
| ![Carbs page](../images/wearos/calculator/calculator_carbs.png) | ![Request page](../images/wearos/calculator/calculator_request.png) | ![Result page](../images/wearos/calculator/calculator_result.png) | ![Calculation details](../images/wearos/calculator/calculator_result_details.png) | ![Confirm page](../images/wearos/calculator/calculator_confirm.png) |

1. **Carbs**: enter the carbs with the **+10**, **+5**, **−** and **+** buttons.
2. **Request**: the last page before the phone takes over. It shows what you entered: the carbs, and the meal type, carb time and percentage when you use them, see [Optional pages](#WearOsSmartwatch-calculator-optional-pages). Tap the check mark to send it to the phone, which runs the calculation.
3. **Result**: the bolus **AAPS** proposes, with the carbs under it: the carbs now and the eCarbs later, the carb time and the bell of the eat reminder. Adjust the dose with **−** and **+**, see below. Scroll down for the **Calculation** card: tap it to see every line of the calculation, the same as on the phone.
4. **Confirm**: swipe to the second page and tap the check mark. The phone delivers the bolus and records the carbs.

(WearOsSmartwatch-calculator-optional-pages)=

### Optional pages

Three watch settings each add a page after **Carbs**. They are off by default. Open the **AAPS** main menu, then **Settings** > **Interface**, and turn on the ones you want; when more than one is on, the pages come in the order **Meal type**, **Carb time**, **Percentage**. The dots at the bottom of the calculator show how many pages it has.

| Settings | Meal type | Carb time | Percentage |
| --- | --- | --- | --- |
| ![Calculator settings on the watch](../images/wearos/calculator/calculator_settings.png) | ![Meal type page](../images/wearos/calculator/calculator_meal_type.png) | ![Carb time page](../images/wearos/calculator/calculator_carb_time.png) | ![Percentage page](../images/wearos/calculator/calculator_percentage.png) |

* **Calculator Meal Type**: **Bread**, **Cake** or **Pizza**, which splits the carbs of a slow meal into carbs now and eCarbs later, see [Choosing the meal type](#WearOsSmartwatch-wizard-meal-type).
* **Calculator Carb Time**: the minutes until you eat, with a **Set alarm** bell for the eat reminder, see [Carb time and the eat reminder](#WearOsSmartwatch-wizard-carb-time).
* **Calculator Percentage**: a percentage of the calculated bolus, for example 70 % when you want a smaller dose. It starts at the **Bolus percentage** of the phone's [Bolus wizard settings](#Preferences-deliver-this-part-of-bolus-wizard-result), 100 % unless you changed it. See also the note under [Adjusting the bolus on the result page](#WearOsSmartwatch-wizard-result).

(WearOsSmartwatch-wizard-result)=

### Adjusting the bolus on the result page

The result page shows the bolus **AAPS** proposes, together with a **−** and a **+** button. Use them to adjust the dose before you confirm it, without going back to the phone.

| Proposed | More | Less |
| --- | --- | --- |
| ![The proposed bolus](../images/wearos/calculator/calculator_result_proposed.png) | ![The bolus raised by 0.20 U](../images/wearos/calculator/calculator_result_up.png) | ![The bolus lowered by 0.10 U](../images/wearos/calculator/calculator_result_down.png) |

* Each press changes the bolus by **one step of your pump**, so the amounts offered always match what your pump can actually deliver.
* **Press and hold** a button to keep changing the value. The longer you hold, the faster it goes.
* You cannot go below **0 U**, nor above your **max bolus** setting.

The running total is shown on the result page, so you always see the amount you are about to confirm. The change is shown after the carbs, for example *(+0.20 U)*, and the button you used turns green for more or red for less.

If **AAPS** had to limit the dose, for example because the calculated bolus is above your **max bolus** setting, a warning line in amber below the total says so (for example *"Bolus constraint applied"*). The same applies to a limited carbs amount.

```{note}
**This is not the same as Calculator Percentage**

The **Calculator Percentage** setting lets you enter a *percentage* of the calculated bolus **before** the result page appears. The **−** and **+** buttons adjust the *final amount* **on** the result page. You can use both.
```

(WearOsSmartwatch-wizard-meal-type)=

### Choosing the meal type

The watch calculator can split the carbs of a slow meal into carbs now and eCarbs later, like the [carbs type](#AapsScreens-carbs-type) of the phone wizard. Turn on **Calculator Meal Type** in the watch's **Settings** > **Interface**. The setting is off by default, and then the **Meal type** page is skipped.

* After you enter the carbs, a **Meal type** page shows three icons: **Bread**, **Cake** and **Pizza**. Tap an icon: its name and the carbs it gives show below the icons, for example *65 g* for bread, or *52+22 g* for pizza (52 g now and 22 g of eCarbs later). **Bread** is the default and keeps all the carbs now.
* The request and confirm pages show the carbs in the same way (*52+22 g*). The result page also shows when the eCarbs start and how long they last.
* The bolus is calculated only for the carbs eaten now. The split uses the same numbers as the phone wizard.

(WearOsSmartwatch-wizard-carb-time)=

### Carb time and the eat reminder

With **Calculator Carb Time** turned on in the watch's **Settings** > **Interface**, a **Carb time** page follows the carbs: the minutes until you eat, like the [carb time](#aaps-screens-bolus-wizard) of the phone wizard. **Now** is the default. **−** and **+** move it in steps of 5 minutes, up to an hour before or after now. A time in the past is for carbs you have eaten already.

With a time in the future, a **Set alarm** bell appears under the value. It is on by default, tap it to turn it off. The request and result pages show the carb time, for example *+30 min*, and the bell. The phone records the carbs at that time, moves the eCarbs of the meal type with it, and starts its **time to eat** reminder.

| Result | BG graph | Running | Time to eat |
| --- | --- | --- | --- |
| ![Result page with a carb time](../images/wearos/calculator/calculator_result_carb_time.png) | ![The reminder in the BG graph](../images/wearos/eat_reminder/eat_reminder_graph.png) | ![The running reminder](../images/wearos/eat_reminder/eat_reminder_running.png) | ![The reminder rings](../images/wearos/eat_reminder/eat_reminder_ringing.png) |

The reminder also lives on the watch, so it rings when the phone is out of reach too:

* The **BG Graph** screen, the **BG Graph** tile and the graph of the **Complications watchface** draw a dashed orange line where the reminder rings, with the minutes left next to it.
* While it runs, a silent **Time to eat** notification with **Stop** and **+5 min** sits in the notification stream. It comes back when you swipe it away, until the reminder is over.
* When the time has come, the watch vibrates, and again every half minute for five minutes until you answer. The notification offers **Silence** and **+5 min**, and swiping it away silences it too.

**Stop**, **Silence** and **+5 min** do the same on the watch, on the phone and on an **AAPSClient**, and all of them show the same reminder.

(WearOsSmartwatch-scene-picker)=

## Scene picker

{bdg-info}`AAPS 4.0.3+` The **Scene picker** is the list of what you can do with [scenes](../DailyLifeWithAaps/Scenes.md) from the watch. To open it, use one of these:

* **Scenes** in the **AAPS** main menu
* the **Scenes** button of the [Scene tile](#WearOsSmartwatch-scene-tile)
* a tap on the time of the [Overview watchface](#wearos-overview-watchface)

| No scene runs | A scene runs | The scenes below |
| --- | --- | --- |
| ![Scene picker with Ongoing and the first scene](../images/wearos/scenes/scene_picker_no_scene.png) | ![Scene picker with the running scene, its time left, Change and End](../images/wearos/scenes/scene_picker_scene_runs.png) | ![Scene picker with Skip and the scenes of the phone](../images/wearos/scenes/scene_picker_scene_list.png) |

* **The top** shows the name of the active scene and the time it has left, or **Until ended** for a scene without an end.
* **Change** opens the dialog that changes the running scene, see [below](#WearOsSmartwatch-scene-change). A scene that has ended, and whose **Scene ended** banner is still open on the phone, has no **Change**.
* **End** ends the active scene.
* **Skip** ends the active scene and starts its follow-up scene now. The name of the follow-up scene is under it. The row is there only when the scene has a follow-up that can start.
* **Ongoing** is there while no scene runs. It opens the same dialog as **Change** and starts a scene from the values you set, see [The Ongoing scene](#scenes-ongoing).
* **The scenes of the phone**, in the same order as on the phone. A tap starts the scene. While another scene runs, the phone ends that scene first, and the confirmation says so.

A thin line divides the rows for the active scene, **Ongoing** and the scenes of the phone. A tap on **End**, **Skip** or a scene sends the request to the phone. Confirm it on the watch, see [Confirming an action on the watch](#WearOsSmartwatch-confirm).

The watch also opens the Scene picker when you ask for a temporary target or a profile switch while a scene runs. The running scene owns the temporary target and the profile, so you change them in the scene, as on the phone. A **Hypo** temporary target still works. See [What you cannot change while a scene runs](#scenes-locks).

While **Wear control** is off on the phone, the Scene picker opens the main menu.

(WearOsSmartwatch-scene-change)=

### Changing the running scene and starting the Ongoing scene

**Change** opens a dialog with the values of the running scene. **Ongoing** opens the same dialog with the values that apply now. The name of the scene, or **Ongoing**, is at the top. Swipe from right to left to go to the next page:

| Percentage | Target | SMB | End | Request |
| --- | --- | --- | --- | --- |
| ![Percentage page of the scene dialog](../images/wearos/scenes/scene_change_percentage.png) | ![Target page of the scene dialog](../images/wearos/scenes/scene_change_target.png) | ![SMB page of the scene dialog](../images/wearos/scenes/scene_change_smb.png) | ![End page of the scene dialog, with the time left](../images/wearos/scenes/scene_change_end.png) | ![Request page with the changed values](../images/wearos/scenes/scene_change_request.png) |

1. **Percentage**: the profile percentage. **−** and **+** move it in steps of 5.
2. **Target**: the temporary target, in steps of 10 mg/dL or 0.5 mmol/L. A scene that sets no target shows **None**. The first step then starts at the target of your profile.
3. **SMB**: tap **ON** or **OFF** to change it.
4. **End**: the time at which the scene ends, with the time left under it. **−** and **+** move it in steps of 15 minutes. The end cannot be less than 5 minutes from now. A scene without an end has no such page, because its end cannot be moved. The Ongoing scene always has an end, and the dialog proposes one hour from now.
5. **Request**: the values you changed. Tap the check mark to send them to the phone, then confirm on the watch. While you have changed nothing, the page shows **No change** and the check mark is dimmed. The Ongoing scene needs a change of the percentage, the target or SMB before it can start.

The steps and the limits are the same as on the scene card of the phone, see [Changing the running scene](#scenes-change-running). Only the values you changed are sent. A value that the scene did not set becomes a part of the scene when you change it, and ends with the scene.

The phone must have **AAPS** 4.0.3 or newer. With an older phone the watch shows no **Change** and no **Ongoing**, and a temporary target or a profile switch goes to the phone as before.

(WearOsSmartwatch-profile-picker)=

## Profile picker

{bdg-info}`AAPS 4.0.3+` The **Profile picker** is the list of the profiles of the phone. **Manage** > **Profile switch** in the main menu opens it, and so does **Profile switch** on the [Actions tile](#WearOsSmartwatch-wear-os-tiles). Before 4.0.3 the watch could only change the percentage, the timeshift and the duration of the profile that runs.

| The profile that runs | A temporary profile switch | The dialog |
| --- | --- | --- |
| ![Profile picker with the active profile as the first row](../images/wearos/profile_picker.png) | ![Profile picker with a temporary profile switch: percentage, timeshift, time left and the profile it returns to](../images/wearos/profile_picker_temporary_switch.png) | ![Profile switch dialog, percentage page, with the name of the profile at the top](../images/wearos/profile_picker_dialog.png) |

* **The first row** is the profile that runs, with the text **Active** and its own colour. The other profiles follow in the same order as on the phone.
* **The top** shows more lines only while the profile runs with a change: a percentage, a timeshift or a temporary profile switch. It then shows the name of the profile, its percentage and timeshift, how long the switch still runs, and the profile it **Returns to** when it ends. These are the lines of the **Profile** card of the [Loop Status screen](#WearOsSmartwatch-loop-status).
* **A tap on a row** opens the profile switch dialog for that profile, with its name at the top. Set the timeshift, the percentage and the duration, and tap the check mark on the last page. A tap on the **Active** row changes the profile that runs.

The dialog sends the request to the phone. Confirm it on the watch, see [Confirming an action on the watch](#WearOsSmartwatch-confirm). The picker shows the new profile when the pump has it, which can take some seconds.

While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the Profile picker does not open. The scene owns the profile, so the watch opens the [Scene picker](#WearOsSmartwatch-scene-picker).

With only one profile on the phone, the dialog opens directly. A phone with an **AAPS** older than 4.0.3 sends no list of profiles, and the dialog opens directly too, for the profile that runs.

(Watchfaces-complications)=

## Complications

_Complication_ is a term from traditional watchmaking, where it describes addition to the main watchface - as another small window or sub-dial (with date, day of the week, moon phase, etc.). Wear OS 2.0 brings that metaphor to allow custom data providers, like weather, notifications, fitness counters and more - to be added to any watchfaces that support complications.

AAPS Wear OS app supports complications since build `2.6`, and allow any third party watchface that supports complications to be configured to display AAPS related data (BG with the trend, IOB, COB, etc.).

Complications also serve as **shortcut** to AAPS functions. By tapping them you can open AAPS related menus and dialogs (depending on complication type and configuration).

![The Complications watchface, every slot filled with an AAPS complication](../images/wearos/complications_on_watchface.png)

### Complication Types

AAPS Wear OS app provides only raw data, according to predefined formats. It is up to third-party watchface to decide where and how to render complications, including its layout, border, color, and font. From many Wear OS complication types available, AAPS uses:

* `SHORT TEXT` - Contains two lines of text, 7 characters each, sometimes referred to as value and label. Usually rendered inside a circle or small pill - one below another, or side by side. It is a very space-limited complication. AAPS tries to remove unnecessary characters to fit-in: by rounding values, removing leading and trailing zeroes from values, etc.
* `LONG TEXT` - Contains two lines of text, about 20 characters each. Usually rendered inside a rectangle or long pill - one below another. It is used for more details and textual status.
* `RANGED VALUE` - Used for values from predefined range, like a percentage. It contains icon, label and is usually rendered as circle progress dial.
* `LARGE IMAGE` - Custom background image that can be used (when supported by watchface) as background.
* `SMALL IMAGE` / `MONOCHROMATIC IMAGE` - A small icon. In a `SMALL IMAGE` slot AAPS draws it in its own colour; in a `MONOCHROMATIC IMAGE` slot the watchface tints it.

### Complication Setup

To add complication to watchface, configure it by long press and clicking the gear icon below. Depending on how specific watchface configures them - either click on placeholders or enter the watchface setup menu for complications. AAPS complications are grouped under the AAPS menu entry.

When configuring complications on watchface, Wear OS will present and filter the list of complications that can be fit into selected complication place on watchface. If specific complications cannot be found on the list, it is probably due to its type that cannot be used for the given place.

### Complications provided by AAPS

AAPS provides the complications below. "Opens" is what a tap does with **Complication Tap Action** left at **Default**, see [Complication related settings](#WearOsSmartwatch-complication-settings).

**Glucose**

* **Blood Glucose** (`SHORT TEXT`, opens _Loop Status_): the glucose value with the trend arrow on the first line, the age of the reading and the delta on the second.
* **Blood Glucose (large)** (`SHORT TEXT`, opens _BG Graph_): the glucose value alone on the first line, so the watchface can draw it big. The age and the trend arrow are on the second line.
* **BG Graph** (`SMALL IMAGE` / `LARGE IMAGE`, opens _BG Graph_): the BG graph as a picture, for watchfaces with an image slot. This is the graph on the **Complications watchface**. **Settings** > **Graph** on the watch sets what it shows, see [the BG graph and its settings](#WearOsSmartwatch-bg-graph-settings).
* **Full Status** (`LONG TEXT`, opens _Menu_): most of the data in one line: the glucose value with the trend arrow, the delta and the age of the reading, then carbs on board, insulin on board and the basal rate.
* **Full Status (flipped)** (`LONG TEXT`, opens _Menu_): the same, with the two lines swapped, for watchfaces that show only one of the two lines of a `LONG TEXT` slot.

**Insulin and carbs**

* **IoB Icon** (`SHORT TEXT`, opens _Bolus_): insulin on board with a syringe icon.
* **IoB Detailed** (`SHORT TEXT`, opens _Bolus_): total insulin on board on the first line, the bolus and basal parts on the second.
* **CoB Icon** (`SHORT TEXT`, opens _Wizard_): carbs on board with a carbs icon.
* **CoB Detailed** (`SHORT TEXT`, opens _Wizard_): the carbs on board now on the first line, the carbs still to come (eCarbs) on the second.
* **CoB & IoB** (`SHORT TEXT`, opens _Wizard_): insulin on board on the first line, carbs on board on the second.

**Basal and target**

* **Basal rate** (`SHORT TEXT`, opens _Menu_): the current basal rate.
* **BR & IoB** (`SHORT TEXT`, opens _Menu_): insulin on board on the first line, the basal rate on the second.
* **BR & Target** (`SHORT TEXT`, opens _Temp Target picker_): the target on the first line, with the time left when a temporary target runs, and the basal rate on the second.
* **Target** (`RANGED VALUE` / `SHORT TEXT`, opens _Temp Target picker_): the target on the first line and, while a temporary target runs, its time left on the second. {bdg-info}`AAPS 4.0.2+` As a gauge it also shows how much time of the temporary target is left. The gauge is full at the start and empty at the end. Without a temporary target it is empty. See [Side bars](#wearos-overview-watchface-side-bars) of the Overview watchface.
* **BR, CoB & IoB** (`SHORT TEXT`, opens _Menu_): the basal rate on the first line, carbs on board and insulin on board on the second.

**Loop and phone**

* **Running mode** (`SMALL IMAGE` / `ICON`, opens _Running mode picker_): the current loop mode as an icon: closed loop, open loop, low glucose suspend, suspended, disconnected or disabled. A tap opens a picker with the mode changes allowed right now, for example **Suspend loop**, **Disconnect pump**, **Resume loop** or **Reconnect pump**. The same picker is in the **AAPS** main menu under **Manage** > **Running mode**.
* **Uploader/Phone Battery** (`RANGED VALUE` / `SHORT TEXT` / `ICON`, opens _Menu_): the battery of the **AAPS** phone, as a gauge with a battery icon, as a number, or as the icon alone. It updates together with the other **AAPS** data, usually every 5 minutes with a new reading.
* **Reservoir** {bdg-info}`AAPS 4.0.2+` (`RANGED VALUE` / `SHORT TEXT`, opens _Menu_): the insulin left in the pump, as a gauge with a reservoir icon or as a number. A patch pump measures its reservoir only up to a limit. A pod shows "50+ U" with a full gauge until it has less than 50 U. For other pumps the gauge is full at 200 U or more.

The **Running mode** picker, as opened from the complication, the main menu or the Running mode tile:

![Running mode picker with the modes you can switch to](../images/wearos/running_mode_picker.png)

(WearOsSmartwatch-temp-target-picker)=

### Temp Target picker

{bdg-info}`AAPS 4.0.2+` The **Temp Target** picker is a list of the temporary targets you can start. A tap on the **BR & Target** or the **Target** complication opens it. So do **Manage** > **Temp Target** in the main menu, **TempT** on the Actions tile and **Presets** on the Temp Target tile. Before 4.0.2 these opened the dialog for a custom temporary target.

| A temporary target runs | Presets you made on the phone |
| --- | --- |
| ![Temp Target picker with the running temporary target, Cancel and the first preset](../images/wearos/temp_target_picker.png) | ![Temp Target picker with two presets of the user and Custom temp target](../images/wearos/temp_target_picker_own_presets.png) |

* **The top** shows the target in use now, with its unit. For a temporary target with an end it also shows the time left. A scene icon beside the time means that the active [scene](#scenes-from-watch) set the target.
* **Cancel** stops the running temporary target. It is shown only while a temporary target runs.
* **The presets of the phone**, in the same order as on the phone. **Eating Soon**, **Activity** and **Hypo** come first, then the presets you made yourself, with a purple pencil. Each preset shows its target and its duration. To add or change a preset, see [Setting and managing temporary targets](#TempTargets-manage-v4).
* **Custom temp target** opens the dialog where you set the duration and the target yourself.

A tap on a row sends the request to the phone. Confirm it on the watch, see [Confirming an action on the watch](#WearOsSmartwatch-confirm).

{bdg-info}`AAPS 4.0.3+` While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the scene owns the temporary target. The Temp Target picker still opens, and **Hypo** works as before. A tap on another preset or on **Custom temp target** opens the [Scene picker](#WearOsSmartwatch-scene-picker), where you change the target of the scene. **Cancel** does the same when the scene set the temporary target. **AAPS** 4.0.2 sends the request to the phone, which refuses it, and the watch shows the message of the phone. See [What you cannot change while a scene runs](#scenes-locks).

The watch gets the list of presets from the phone. A phone with an **AAPS** older than 4.0.2 sends no list. The picker then shows the three fixed presets **Eating**, **Activity** and **Hypo**, without target and duration, and none of the presets you made.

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
2. On the phone, in the companion app for your watch (**Galaxy Wearable** for Samsung, **Wear OS** for other brands): open **Tiles**, tap **Add** and pick the **AAPS** tiles you want. The order of the tiles can be changed by dragging.

![The seven AAPS tiles in the companion app](../images/wearos/tiles/tiles_list_companion_app.png)

### Tile settings

The **Actions**, **Temp Target**, **BG Graph** and **Scene** tiles have settings on the watch. Open the **AAPS** main menu, then **Settings** > **Tiles**, and pick the tile. A long-press on the tile also opens its settings, except on Pixel watches. The other three tiles are filled from the phone and have nothing to set on the watch.

| Main menu | Settings | Tiles |
| --- | --- | --- |
| ![AAPS main menu, Settings](../images/wearos/tiles/tile_settings_menu.png) | ![Settings, Tiles](../images/wearos/tiles/tile_settings_settings.png) | ![Tiles, pick the tile](../images/wearos/tiles/tile_settings_tiles.png) |

The settings of a tile are a list of its four places. Tap a place to pick what it shows, or **None** to leave it empty.

| Long-press on the tile | Settings of the Temp Target tile |
| --- | --- |
| ![Long-press on a tile, tap the pencil](../images/wearos/tiles/tile_settings_long_press.png) | ![Temp Target tile settings, one entry per place](../images/wearos/tiles/tile_settings_temp_target.png) |

Every tile has four places. A tile with more entries than that shows the first four.

### Actions tile

![Actions tile](../images/wearos/tiles/tile_actions.png)

Shortcuts to the dialogs of the **AAPS** watch app. Pick up to four of these in the tile settings:

* **Calc**: the bolus calculator, with a carbs input, an optional percentage [1] and an optional meal type [2]
* **Treat**: insulin and carbs in one go
* **Insulin**: a bolus, entered in units
* **Carbs**: carbs, also extended carbs. A **negative** amount is accepted, down to your current COB, to correct carbs you entered earlier. Carb removals are shown on the watch's BG graph.
* **eCarbs**: extended carbs
* **TempT**: the [Temp Target picker](#WearOsSmartwatch-temp-target-picker), with the presets of the phone and a custom temporary target. Before **AAPS** 4.0.2 it opened the dialog for a custom target and duration.
* **Profile switch**: {bdg-info}`AAPS 4.0.3+` the [Profile picker](#WearOsSmartwatch-profile-picker), with the profiles of the phone. Before **AAPS** 4.0.3 it opened the dialog for the percentage, the timeshift and the duration of the profile that runs. While a scene runs, it opens the [Scene picker](#WearOsSmartwatch-scene-picker), because the scene owns the profile.

![Actions tile settings: one entry per place](../images/wearos/tiles/tile_settings_actions.png)

The dialogs the buttons open. Swipe from right to left to reach the next page of a dialog, and tap the check mark on the last page to send the request to the phone:

| Treat | Insulin | Carbs | eCarbs | Custom temp target | Profile switch |
| --- | --- | --- | --- | --- | --- |
| ![Treatment dialog, insulin page](../images/wearos/dialogs/dialog_treatment.png) | ![Insulin dialog](../images/wearos/dialogs/dialog_insulin.png) | ![Carbs dialog](../images/wearos/dialogs/dialog_carbs.png) | ![eCarbs dialog](../images/wearos/dialogs/dialog_ecarbs.png) | ![Temp Target dialog, duration page](../images/wearos/dialogs/dialog_temp_target.png) | ![Profile switch dialog](../images/wearos/dialogs/dialog_profile_switch.png) |

[1] In the watch's **Settings** > **Interface**, turn on **Calculator Percentage** to show the percentage input in the bolus calculator. The default percentage comes from the phone's ["Bolus percentage"](#Preferences-deliver-this-part-of-bolus-wizard-result). The other calculator settings are those of the phone under **Settings** > **Bolus wizard settings**.

[2] In the watch's **Settings** > **Interface**, turn on **Calculator Meal Type** to show the **Meal type** page, where you pick **Bread**, **Cake** or **Pizza** to split the carbs of a slow meal into carbs now and eCarbs later. See [Choosing the meal type](#WearOsSmartwatch-wizard-meal-type).

### Temp Target tile

![Temp Target tile](../images/wearos/tiles/tile_temp_target.png)

Temporary targets from the phone's presets. Set the duration and the target of each preset on the phone under **Settings** > [Default temp targets](#Preferences-default-temp-targets). Pick up to four of these in the tile settings:

* **Activity**: for sport
* **Eating**: eating soon, a lower target so there is more insulin on board at the meal
* **Hypo**: a higher target during a hypo treatment
* **Manual**: a custom target and duration
* **Cancel**: stops the running temporary target
* **Presets** {bdg-info}`AAPS 4.0.2+`: opens the [Temp Target picker](#WearOsSmartwatch-temp-target-picker) with all presets of the phone.
* **The presets you made on the phone** {bdg-info}`AAPS 4.0.2+`: each one can have a place on the tile. It shows the name of the preset and a purple pencil. A preset that you delete on the phone leaves its place on the tile empty, and the tile settings show **Unavailable** for that place.

### Quick Wizard tile

![Quick Wizard tile](../images/wearos/tiles/tile_quick_wizard.png)

The [QuickWizard](#quickwizards) entries of the phone that have **Show on Watch** turned on, within their valid hours. A carbs entry shows its carbs in g, an insulin entry its fixed dose in U. A tap runs the entry after a confirmation on the watch. There is nothing to set on the watch: edit the entries on the phone, and turn on **Show on Watch** under **Device Selection** for each entry you want on the tile. Outside the valid hours of all your entries, the tile shows **No config available**. {bdg-info}`AAPS 4.0.3+` The same entries are at the top of the **Treatments** list of the [main menu](#WearOsSmartwatch-main-menu).

![A QuickWizard entry with Show on Watch turned on, and the tile it appears on](../images/wearos/quickwizard_watch_phone.png)

(WearOsSmartwatch-scene-tile)=

### Scene tile

![Scene tile](../images/wearos/tiles/tile_scene.png)

The [Scenes](#scenes-from-watch) of the phone. Each of the four places is set to **Automatic**, **None** or one scene in the tile settings. An **Automatic** place takes the next scene from the phone's list that no other place has claimed. A place set to a scene that no longer exists on the phone shows **Unavailable**.

![Scene tile settings, four places set to Automatic](../images/wearos/tiles/tile_settings_scene.png)

{bdg-info}`AAPS 4.0.3+` A place can also be one of these two buttons:

* **Ongoing**: opens the dialog that starts the [Ongoing scene](#WearOsSmartwatch-scene-change).
* **Scenes**: opens the [Scene picker](#WearOsSmartwatch-scene-picker) with all scenes of the phone.

While a scene is active, the tile shows **End** with the name of the scene, and **Skip** with the name of the follow-up scene when there is one. {bdg-info}`AAPS 4.0.3+` A scene that still runs also has a **Change** button, which opens the dialog with the values of the scene.

![Scene tile while a scene runs: End, Skip and Change](../images/wearos/tiles/tile_scene_running.png)

### Running mode tile

![Running mode tile](../images/wearos/tiles/tile_running_mode.png)

The [running modes](#aaps-screens-running-mode) you can switch to from the current one, with the same icons as on the phone: closed loop, low glucose suspend, open loop, disable loop, suspend loop and disconnect pump, or resume and reconnect while one of those runs. **Suspend loop** and **Disconnect pump** ask for a duration first. The phone decides which modes are offered, the watch shows the first four and leaves out **Disable loop** when **Suspend loop** is on the list.

### User Action tile

![User Action tile](../images/wearos/tiles/tile_user_action.png)

One button for each [automation](#automations-automation-triggers) on the phone whose trigger is **User action**. A tap asks you to confirm, then the phone runs the automation's actions. The buttons are named after the automations, so give them short names. There is nothing to set on the watch.

### BG Graph tile

![BG Graph tile](../images/wearos/tiles/tile_bg_graph.png)

The glucose value with arrow, delta and age, below it IOB, COB, basal rate and target, and the BG graph with predictions, boluses, carbs and SMBs. Two settings on the watch: **Time range** (1, 3 or 6 hours) and **Tap action**, which opens the full **BG Graph**, the **Main Menu** or the **Loop Status** screen.

![The BG Graph screen](../images/wearos/bg_graph.png)

![BG Graph tile settings: Time range and Tap action](../images/wearos/tiles/tile_settings_bg_graph.png)

(WearOsSmartwatch-bg-graph-settings)=

{bdg-info}`AAPS 4.0.3+` The graph also shows the basal, at the bottom. A faint band is the basal that the pump delivered, with the temporary basals. A dashed line is the basal of your profile. The band goes on after now: a temporary basal to its planned end, then the basal of the profile.

The **BG Graph** screen, the **BG Graph** tile and the **BG Graph** complication draw the same graph. **Settings** > **Graph** in the **AAPS** main menu of the watch turns its parts on and off. All of them are on by default:

* **Show Carbs**: the carbs
* **Show Bolus & SMB**: the boluses and the SMBs
* **Show TBR**: the band of the delivered basal
* **Show Basal Rate**: the dashed line of the profile basal
* **Show predictions**: the predictions
* **Show Grid**: the hour lines and their labels

These settings also apply to the graph of the classic watchfaces and of a custom watchface.

## Always on

This section and the next apply to the classic **AAPS** watchfaces on Wear OS 5 and older. On Wear OS 6 the **Complications watchface** has an always-on display of its own, see [the watchface AAPS installs](#wearos-aaps-v4-watchface).

Long battery life for Android Wear OS smartwatches is a challenge. Some smartwatches get as much as 30 hours before recharging. The display should be switched off for optimal power saving when not in use. Most watches support the “Always on” display.

Since AAPS version 3, we can use a “Simplify UI” during always-on-mode. This UI only contains the blood glucose, direction, and time. This UI is power-optimized with less frequent updates, showing less information and lighting up fewer pixels to save power on OLED displays.

The simplified UI mode is available for the Digital Style and Custom watchfaces. The simplified UI is optional and is configured through the watch face settings (long press the watch face and click “edit” or the gear icon). Select the configuration “Simplify UI" and set it to “Always On Mode” or “Always On and Charging”.

### Night-time mode

While charging, it would be helpful if the display could stay “always-on” and show your blood glucose during the night. However, the standard watch-faces are too bright and have too much information, and the details are hard to read with sleepy eyes. Therefore, we added an option for the watch-face to simplify the UI only during charging when set in the configuration.

The simplified UI mode is available for the Digital Style and Custom watchfaces. The simplified UI is optional and is configured through the watch face settings (long press the watch face and click “edit” or the gear icon). Select the configuration “Simplify UI" and set it to “During Charging” or “Always On and Charging”.

The Android developer options enable your watch to stay awake during charging. To make the developer options available, see the [official documentation](https://developer.android.com/training/wearables/get-started/debugging). Set the “Stay awake when charging” to “on” in the developer options.

Note: not all displays can handle always-on very well. It can cause screen burn-in, especially on the older OLED displays. The watches will generally dim the display to prevent burn-in; please check your owner’s manual, the manufacturing, or the internet for advice.

![Watchface Nightstand](../images/wearos/Watchface_nightstand.jpg)

![Simplified UI](../images/wearos/Watchface_simplified_ui.png)

(WearOsSmartwatch-phone-alarms)=

## Phone alarms on the watch

![A phone alarm on the watch](../images/wearos/alarm/phone_alarm_ringing.png)

The watch shows the alarms of the phone, so you see why the phone makes a sound and can answer from the wrist. The watch vibrates, and again every half minute for five minutes until you answer. A notification shows the title and the text of the alarm, with the same answers as the [time to eat](#WearOsSmartwatch-wizard-carb-time) reminder:

* **Silence**, or a swipe: the alarm stops, and the alarm screen on the phone closes.
* **Mute 5 min**: the alarm stops and rings again after five minutes, on the phone and on the watch.

Two kinds of alarm reach the watch:

* The alarm screen of the phone (pump errors, automation alarms, BG alarms): **Silence** and **Mute 5 min**.
* Urgent notifications with a sound, like *Pump unreachable* or a Nightscout alarm: **Silence** only. The phone has only **Dismiss** for those, and they come back by themselves while their cause lasts.

The *time to eat* reminder is not sent this way: the watch rings that one by itself.

## Snooze Alert shortcut

The watch [shows the alarm](#WearOsSmartwatch-phone-alarms) itself; the shortcut is a second way to silence it, with one press. It is possible to create a shortcut to snooze the alerts/alarm of AAPS. Muting the sound via your watch is convenient and faster without reaching for your phone. Note: you still have to check your alarm message on your phone and handle it accordingly, but you can check that later. When your watch has two buttons, you can assign a key to the `AAPS Snooze Alert` program.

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
* Start with simpler watchfaces. Add one complication at the time and observe how they affect battery life.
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

Once you have built a custom watchface, you can share your own **AAPS** custom watchface with others, the zip-file can be uploaded in the folder "ExchangeSiteCustomWatchfaces" via a Pull Request into GitHub. During merge of the pull request, the documentation team will extract the CustomWatchface.png file and prefix it with the filename of the Zip-file.

(WearOsSmartwatch-complications-watchface-download)=

## Make your own version of the Complications watchface

The **Complications watchface** that **AAPS** installs on Wear OS 6 (see [the watchface AAPS installs](#wearos-aaps-v4-watchface)) is made with Samsung's **Watch Face Studio**. Its project file is free to download, so you can change it to your taste, or use it on a watch with Wear OS 5 or older where **AAPS** does not install it:

[Complications watchface, zip](https://github.com/openaps/AndroidAPSdocs/raw/refs/heads/master/docs/_static/wearos/Complications_watchface_AAPS_V4.zip)

The zip holds four files:

* `AAPS V4_0_2.wfs`: the project. Open it in [Watch Face Studio](https://developer.samsung.com/watch-face-studio/download.html), change what you like, and install it on the watch from there.
* `com.watchfacestudio.aapsv4.apk`: the watchface as it is, ready to install with [adb](https://developer.android.com/tools/releases/platform-tools): `adb install com.watchfacestudio.aapsv4.apk` with the watch connected over ADB debugging.
* `README.txt`: the two recommended complication setups, the same as on the [Wear OS page](#wearos-complications-watchface-setup).
* `AAPS V4.png`: a preview.

```{note}
**This is not a custom watchface**

The zip is not a custom watchface for **Load Watchface** in the **Wear** plugin, and the phone cannot install it. It must be unzipped and installed on the watch with Watch Face Studio or adb, as above.
```

