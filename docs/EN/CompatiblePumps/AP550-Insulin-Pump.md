# AP550 Insulin Pump

_Insulin Pump uAP 550S_

_These instructions are for configuring AAPS and your pump if you use uAP 550S. The driver talks to the pump over Bluetooth LE._

The pump runs on standard **AAA batteries**.

(AP550-Insulin-Pump-pairing-pump)=
## Pairing pump

* On the AAPS homescreen press the hamburger menu on the top left corner and go to **Config Builder**.
* In the pump section select **AP550**.
  ![AAPS AP550 configure builder](../images/AP550/configureBuilder.jpg)
* The AP550 overview screen opens. Tap the connection card which says
  **"Insulin pump not bound"**. You can also click the bottom botton **"Pair"**

  ![AAPS AP550 overview, not paired](../images/AP550/unbound.jpg)

* The pair wizard starts. You can find the pump in two ways:

  1. **Scan** — the wizard scans for nearby pumps for 15 seconds and lists them by name and serial number(The pump serial number is on the back label.). Tap your pump in the list.
  2. **QR code** — tap "QR code scan" and point the camera at the QR code on the **back of the pump**. The QR code holds the model and serial number. AAPS then scans until it finds the pump with this serial number.

  ![AP550 pair wizard, scan](../images/AP550/pair.jpg)

* AAPS connects to the pump ("Bluetooth is connecting...").
* **Enter the 6-digit pairing code shown on the pump.** You must also confirm the code on the pump. This works like a normal Bluetooth pairing, for example phone and car audio.
  ![AP550 enter the pairing code](../images/AP550/Enter_pairing_code.jpg)
* If the code is wrong you can try once more. After a second wrong code the link drops and you start again at the scan step.
* When pairing succeeds you see "Pump pair successes". Press OK to return to the overview.

## Overview screen

The AP550 overview screen shows the state of the pump:

* Connection card at the top: tap it to **connect** or **disconnect**.
* Info rows: serial number, battery, last connection, daily units,
  reservoir, base basal rate, basal step, bolus step, firmware, max bolus, max basal.
* **Pump History** — boluses, temp basals, alarms, refills and more. This history comes from the pump itself and stays on the phone.
* **Stop pump Injection / Resume pump Injection** — suspend or resume the
  pump. AAPS asks you to confirm first.
* **Connect Status** — a list of past connect and disconnect events.
* **Turn pump sound on/off** — mute or unmute the pump. AAPS asks you to
  confirm first.

## Settings

Open the pump settings through Config Builder (gear wheel next to AP550):

* **Visualize basal as percentage** — the pump uses percent temp basals
  (10 % – 300 %). When this is on, AAPS sends and shows temp basals as a
  percent instead of U/h.
* **Unpair** — forgets the pump.

## Errors and alarms

### Errors during insulin delivery

If the connection is lost while a bolus is running (for example you walk away
from the phone), AAPS shows a message that it lost communication with the pump
and asks you to **check on the pump how much bolus was actually delivered**.
The real amount is read from the pump on the next connection.

### Delivery error codes

When a delivery fails, the pump reports a code. The most important ones:

| Code | Meaning |
|------|---------|
| 01 | Manually paused injection |
| 03 | Abnormal pump motor |
| 04 | Pump battery empty |
| 05 | Daily dose limit reached |
| 06 | Occlusion (pump pipeline blockage) |
| 07 | Reservoir empty |
| 08 | Pipeline detachment |
| 09 | Bolus over the pump maximum |
| 10 | Low battery — or a bolus / temp basal is already running on the pump |
| 12 | Communication error, please reconnect the pump |

### Connection problems

While AAPS tries to reach the pump it reminds you every few minutes:

1. Please confirm that the pump is within searchable range.
2. Please confirm that the pump and phone bluetooth are enabled.

If AAPS receives no blood glucose data for over 10 minutes it shows a
notification ("AAPS blood glucose data lost") so you can check the connection.

### Basal profile mismatch

If the basal profile on the pump does not match the profile in AAPS, the pump
reports its own rate (for example "pump basal rate: 0.80 U/h, please reset
profile"). Re-send your profile from AAPS.

## Unpair and switching phone

* **Unpair** — in the pump settings press "Unpair" and confirm. The driver
  forgets the pump address and serial number. The pump stays paired in the
  Android Bluetooth settings; you can remove it there too if you want.
* **Pair a different pump** — simply start the pair wizard again. Pairing a new
  pump replaces the old registration, and the history of the old pump is not
  merged.
* **Switching phone** — unpair on the old phone (or just pair again), then
  [export settings](../Maintenance/ExportImportSettings.md) on the old phone,
  install AAPS on the new phone, and
  [import settings](../Maintenance/ExportImportSettings.md). If the connection
  does not come back, pair the pump again as described
  [above](#AP550-Insulin-Pump-pairing-pump).

## Timezone traveling with AP550

The AP550 does not support time changes over 24 hours. If you travel across
time zones, AAPS updates the pump time on the next connection after the phone
time has changed. If the difference is over 24 hours, AAPS asks you to check
the time on the phone and the pump first.

Keep in mind that time shifts on the pump can cause wrong basal records in the
pump history. See also [Timezone traveling with pumps](#timezone-traveling-with-pumps).
