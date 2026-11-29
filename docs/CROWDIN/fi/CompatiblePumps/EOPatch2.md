# EOPatch2

The patch needs rapid-acting U-100 insulin, such as NovoRapid or Humalog. Use the rapid-acting insulin your doctor has prescribed for you.

The smallest dose the patch can deliver is 0.05 U. Set every basal rate in your **Profile** to at least 0.05 U/hr, in steps of 0.05 U/hr. Otherwise **AAPS** rounds each rate to the nearest 0.05 U/hr (never down to 0) and uses the rates the patch really gives, so the total insulin per day differs slightly from your **Profile**. In the same way, boluses must be at least 0.05 U.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pump capabilities with AAPS

* Communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
* DST and timezone changes must be handled manually.

## Pump setup

1. Avaa **AAPS**:n päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Kokoonpano**.
1. Valitse **Pumppu**-osiossa **EOPatch2**.
1. Press the Back key to return to the main screen.

![Valikko, jossa on Kokoonpano-kohta](../images/v4/Configuration/configuration_menu.png) ![Kokoonpano > Pumppu ja EOPatch2-lisäosa](../images/v4/Configuration/configuration_pump_list_3.png)

Kun se on valittu, **EOPatch2**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![EOPatch2-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/eopatch2_enabled.png)

## Settings

Open the EOPatch2 settings in one of two ways:

* paina **Kokoonpano**-näkymän **EOPatch2**-kortissa **Asetukset**, tai
* avaa pumppunäkymä (**Hallinta** → **Pumppu**) ja paina oikean yläkulman rataskuvaketta.

There are three settings:

![EOPatch2 settings](../images/v4/Pumps/eopatch_settings.png)

### Säiliö vähissä -hälytykset

A warning appears when the insulin left in the patch drops to this amount or less. You can set it from 10 to 50 U, in steps of 5 U. The default is 10 U.

### Patchin vanhenemisen muistutus

Reminds you how much time is left before the current patch expires. You can set it from 1 to 24 hours, in steps of 1 hour. The default is 4 hours.

### Patchin äänimuistutukset

When this is on, the patch beeps when a bolus, extended bolus or temporary basal starts and when it ends. It has no effect on your normal basal. The default is off.

## Activating a new patch

### Open the activation wizard

Avaa pumppunäkymä valitsemalla **Hallinta** → **Pumppu** (tai paina **Kokoonpano**-näkymän **EOPatch2**-kortissa **Avaa lisäosa**). Kun mikään patch-pumppu ei ole aktiivinen, näytössä lukee **Ei aktivoitu**, ja alareunassa on **Aktivoi patch** -painike.

Käynnistä ohjattu toiminto painamalla **Aktivoi patch**.

![The EOPatch2 pump screen with the Activate Patch button](../images/v4/Pumps/eopatch_pump_screen.png)

The wizard guides you through each step. The row of dots at the top shows how far along you are.

```{note}
Jos et ole koskaan aktivoinut **profiilia** **AAPS**:ssä, ohjattu toiminto näyttää ensin **Profiili vaaditaan** -sivun. Valitse käytettävä profiili ja paina **Aktivoi profiili**.
```

### Insuliinin täyttö

Insert the syringe needle into the insulin fill port on the patch. Slowly push the plunger to fill the patch. Once there is more than 80 U in the patch, it beeps once and starts up (boots).

Kun kuulet piippauksen, paina **Aloita pariksi yhdistäminen**.

![Insuliinin täyttö -vaihe ja Aloita pariksi yhdistäminen -painike](../images/v4/Pumps/eopatch_activate_filling.png)

```{warning}
- Do not turn the needle action lever until the wizard tells you to. Turning it too early can cause serious problems during filling or the safety check.
- The patch holds 80 to 200 U. If you put in less than 80 U, the patch does not work.
- Take the insulin out of the refrigerator 15 to 30 minutes before filling, so it reaches room temperature. The insulin must be at least 10°C.
```

### Patch pairing

**AAPS** now tries to pair with the patch automatically. During pairing, two Android Bluetooth pairing requests appear. Press **OK** on the first one. Press **OK** again on the second one, which shows a passkey.

```{warning}
- Keep the patch and your phone within 30 cm of each other while pairing.
- After the patch has booted, it beeps every 3 minutes until pairing is complete.
- You must finish activating the patch within 60 minutes of it booting. If you cannot, discard the patch.
```

![Patch pairing step](../images/EOPatch/eopatch_pairing.png) ![First Bluetooth pairing request](../images/EOPatch/eopatch_bluetooth_pairing_request.png) ![Second Bluetooth pairing request with the passkey](../images/EOPatch/eopatch_bluetooth_passkey.png)

```{admonition} Older screenshot
:class: note
The two Bluetooth pairing screenshots are from an earlier **AAPS** version: the **AAPS** screen behind the Android pairing request looks different in **AAPS** 4.
```

### Select insulin

Valitse insuliini, jolla täytit patch-pumpun, ja paina **Seuraava**. **AAPS** applies a profile switch with this insulin after activation.

### Valmistele patchin kiinnitys

Poista kiinnitysteippi patch-pumpusta ja paina sitten **Seuraava**.

Jos neula työntyy ulos tai jos patch-pumppu on märkä tai likainen tai sen kiinnitysteippi on taittunut, paina sen sijaan **Hävitä** ja käytä uutta patch-pumppua.

![Valmistele patchin kiinnitys -vaihe](../images/EOPatch/eopatch_prepare_attaching.png)

### Site location

Tämä vaihe näkyy vain, jos **Hallitse pumpun pistokohtien kiertoa** on otettu käyttöön pistokohtien kierron asetuksissa. Napauta kehokaaviosta kohtaa, johon kiinnität patch-pumpun, ja paina **Seuraava**, tai paina **Ohita**.

### Patchin kiinnittäminen

Insulin should go into a spot with fatty tissue under the skin, but few nerves or blood vessels. The abdomen, arm or thigh are good choices. Clean and dry the site, then attach the patch to your skin.

Tarkista pistokohta ja paina sitten **Aloita turvatarkistus**.

```{warning}
- Press down the edges of the patch tape evenly, so the whole patch sticks firmly to your skin.
- If the patch does not stick completely, air can get between the patch and your skin. This weakens the adhesive and the water resistance of the patch.
```

![Patchin kiinnittäminen -vaihe](../images/EOPatch/eopatch_attaching.png)

### Safety check

The safety check takes about 30 seconds. When it is finished, the patch beeps once. Jos se epäonnistuu, paina **Yritä uudelleen**.

```{warning}
For safe use, do not turn the needle action lever until the safety check is complete.
```

![Patchin kiinnittäminen -vaihe ja Aloita turvatarkistus -painike](../images/EOPatch/eopatch_start_safety_check.png) ![Safety check in progress](../images/EOPatch/eopatch_safety_check_in_progress.png)

```{admonition} Older screenshot
:class: note
Kuvakaappaukset vaiheista **Valmistele patchin kiinnitys**–**Turvatarkistus** ovat aiemmasta **AAPS**-versiosta ja voivat näyttää erilaisilta **AAPS** 4:ssä.
```

### Inserting the needle

Hold the patch firmly. Turn the needle action lever upward by more than 100° to insert the needle. The patch beeps once when the needle is inserted correctly. Then keep turning the lever all the way to remove it. Paina **Seuraava**.

```{caution}
Jos siirryt seuraavaan vaiheeseen kuulematta piippausta, näkyviin tulee **Neulan asetusvirhe**. Varmista piippaus ja paina **Yritä uudelleen**. Jos virhe ei poistu, deaktivoi patch-pumppu painamalla **Hävitä**.
```

### Patch activation completed

The last page confirms that the patch is active and that it will remind you when it nears its expiration time. Palaa pumppunäkymään painamalla **Valmis**.

## Discarding the patch

Replace the patch when it is low on insulin, when it expires, or if it is faulty. We recommend using each patch for no more than 84 hours after it boots.

1. Avaa pumppunäkymä (**Hallinta** → **Pumppu**). Kun patch-pumppu on aktiivinen, paina **Hävitä patch**.
1. **Hävitä patch** -sivulla näkyvät patch-pumpun jäljellä oleva aika ja jäljellä oleva insuliini. Paina **Hävitä patch**.
1. A dialog asks you to confirm. Paina **Hävitä patch** uudelleen.
1. Kun patch-pumppu on deaktivoitu, ohjattu toiminto näyttää tekstin **Patch on hävitetty.** Irrota patch-pumppu kehostasi ja paina **Vahvista**.

After that, the wizard continues straight on to activating a new patch (see above). Press the back arrow if you want to stop here.

While no patch is active, **AAPS** shows the pump as suspended and records a 0 U/hr temporary basal, so no basal insulin is counted in IOB until the next patch is activated.

![The EOPatch2 pump screen with the DISCARD/CHANGE PATCH button](../images/EOPatch/eopatch_pump_screen_discard.png) ![Hävitä patch -sivu](../images/EOPatch/eopatch_discard_patch.png) ![Hävitä patch -vahvistusikkuna](../images/EOPatch/eopatch_discard_confirm.png) ![Patch on hävitetty](../images/EOPatch/eopatch_discard_completed.png)

```{admonition} Older screenshot
:class: note
The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä pumppunäkymä avataan valitsemalla **Hallinta** → **Pumppu**, ja sen painikkeen nimi on **Hävitä patch**.
```

```{admonition} If the patch does not respond
:class: warning
Jos **AAPS** ei saa yhteyttä patchiin, se voi näyttää sivun patchin hälytyksen sammuttamisesta käsin: irrota patch kehostasi, irrota liimateippi ja paina klipsillä tiukasti insuliinin täyttöaukon vieressä olevaan reikään.

**Hävitä patch** -sivulla on myös **Pakotettu nollaus** -painike. It only clears the patch from **AAPS**, without sending any command to the patch. The patch keeps delivering insulin until its battery runs out or you turn it off by hand. Use it only if a normal discard fails, and remove the patch from your body.
```

## Suspending and resuming insulin delivery

Suspending insulin delivery also cancels any extended bolus and temporary basal. When you resume, these are **not** restarted. While insulin delivery is suspended, the patch beeps every 15 minutes.

### Suspending insulin delivery

1. Avaa pumppunäkymä (**Hallinta** → **Pumppu**) ja paina **Keskeytä pumppu**.
1. A dialog explains what will be suspended. Paina **Vahvista**.
1. Valitse **Basaalin keskeytysaika** -ikkunassa, kuinka pitkäksi aikaa annostelu keskeytetään: 30 min, 1 h, 1 h 30 min tai 2 h. Paina **Vahvista**.

Insulin delivery is suspended for the time you chose.

![The EOPatch2 pump screen with the SUSPEND button](../images/EOPatch/eopatch_pump_screen_suspend.png) ![Suspend confirmation dialog](../images/EOPatch/eopatch_suspend_confirm.png) ![Basaalin keskeytysaika -ikkuna](../images/EOPatch/eopatch_suspend_duration.png)

```{admonition} Older screenshot
:class: note
The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä pumppunäkymä avataan valitsemalla **Hallinta** → **Pumppu**, ja sen painikkeen nimi on **Keskeytä pumppu**.
```

### Resuming insulin delivery

1. Avaa pumppunäkymä (**Hallinta** → **Pumppu**) ja paina **Jatka pumppua**.
1. Paina **Jatka insuliinin annostelua** -ikkunassa **Vahvista**.

![The EOPatch2 pump screen with the RESUME button](../images/EOPatch/eopatch_pump_screen_resume.png) ![Jatka insuliinin annostelua -ikkuna](../images/EOPatch/eopatch_resume_confirm.png)

```{admonition} Older screenshot
:class: note
The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä pumppunäkymä avataan valitsemalla **Hallinta** → **Pumppu**, ja sen painikkeen nimi on **Jatka pumppua**.
```

```{warning}
When the suspend time ends, **AAPS** shows an **End of insulin suspend** warning. Insulin delivery does **not** restart until you confirm it. If you do not, you could develop hyperglycemia.
```

(eopatch2-alarms-and-warnings)=

## Alarms and warnings

### Alarms

Alarms are for urgent, top-priority situations and need your action straight away. **AAPS** sounds an alarm that keeps going until you acknowledge it, and shows the message as a notification on the **Overview** screen. An alarm means there is a problem with the patch in use. In many cases the patch has to be discarded and replaced with a new one.

Kun painat ilmoituksessa **Vahvista**, **AAPS** käsittelee hälytyksen. For most alarms, this deactivates the patch. **Sopimaton lämpötila** -hälytyksessä painike on **Yritä uudelleen**.

![EOPatch2 alarm](../images/EOPatch/eopatch_alarm.png) ![EOPatch2 alarm after the patch was deactivated](../images/EOPatch/eopatch_alarm_patch_deactivated.png)

```{admonition} Older screenshot
:class: note
The alarm screenshots are from an earlier **AAPS** version and may look different in **AAPS** 4.
```

The different alarms are explained below.

| Alarm                                 | Explanation                                                                                                                                                    |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Säiliö tyhjä                          | The patch has run out of insulin.                                                                                                                              |
| Patch vanhentunut                     | The patch's usage time is over, and it cannot deliver any more insulin.                                                                                        |
| Tukos                                 | The patch's insulin path seems to be blocked.                                                                                                                  |
| Käynnistyksen itsetestaus epäonnistui | The patch found an unexpected error during its self-test after booting.                                                                                        |
| Sopimaton lämpötila                   | The patch is outside its normal operating temperature while you activate or use it. Move the patch to a place with a suitable temperature (4.4 to 37°C).       |
| Neulan asetusvirhe                    | The needle was not inserted correctly during activation. Check that the needle insertion edge of the patch and the needle action lever are in a straight line. |
| Patchin paristovirhe                  | The patch's internal battery is about to run out and the patch will power off.                                                                                 |
| Patchin aktivointivirhe               | The patch was not fully activated within 60 minutes of booting.                                                                                                |
| Patch-virhe                           | The patch found an unexpected error while being activated or used.                                                                                             |

### Warnings

Warnings are for medium- or low-priority situations. A warning appears as a notification on the **Overview** screen.

![EOPatch2-varoitus Yleisnäkymässä](../images/EOPatch/eopatch_warning_overview.png)

```{admonition} Older screenshot
:class: note
This screenshot is from an earlier **AAPS** version: in **AAPS** 4 the warning appears on the main screen, which looks different.
```

The different warnings are explained below.

| Warning                      | Explanation                                                                                                                   |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Insuliinin keskeytys päättyi | The suspend time you chose is over. Käynnistä insuliinin annostelu uudelleen painamalla ilmoituksessa **Jatka pumppua**.      |
| Säiliö vähissä               | Patch-pumpussa jäljellä oleva insuliini on vähemmän kuin **Säiliö vähissä -hälytykset** -asetuksessa asetettu määrä.          |
| Patchin käyttöaika päättynyt | The patch's usage period is over.                                                                                             |
| Patch vanhenee pian          | The patch must be discarded in 1 hour.                                                                                        |
| Patchin aktivointi kesken    | Patch activation was interrupted for more than 3 minutes after pairing. Open the pump screen and finish activating the patch. |
| Patchin paristo vähissä      | The patch's battery is low.                                                                                                   |

## Where to get help

Development of the EOPatch2 driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).
