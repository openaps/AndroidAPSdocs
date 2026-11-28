# Accu-Chek Insight

**This software is part of a DIY artificial pancreas solution and is not a product, but requires YOU to read, learn and understand the system including how to use it. It is not something that does all your diabetes management for you but allows you to improve your diabetes and your quality of life, if you're willing to put in the time required. Don't rush into it, but allow yourself time to learn. You alone are responsible for what you do with it.**

```{admonition} Accu-Chek Insight is being phased out :class: note

Roche is withdrawing from the insulin pump market to refocus its diabetes portfolio on the Accu-Chek SmartGuide CGM. It has communicated the end of sales of both the Accu-Chek Combo and Accu-Chek Insight pumps; its remaining Accu-Chek Solo micropump is also being wound down (last deliveries in Germany at the end of 2025). The change is being rolled out by region, starting in Germany, with other European markets expected to follow. Support for the Insight is already listed as ended (see [Pumps no longer sold](./Future-possible-Pump-Drivers.md)). If you rely on this pump, plan ahead for a transition to a supported pump.

    <br />```{note}
    Before **AAPS** had a native Insight driver, the Insight was controlled through the separate [SightRemote](https://github.com/TebbeUbben/SightRemote) app. SightRemote is no longer needed or maintained: if you still have it installed from those days, uninstall it and use a current version of **AAPS** instead.
    

```{contents} Table of contents :depth: 1 :local: true

    <br />## Pump capabilities with AAPS
    
    * Communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
    * Automatic DST and timezone handling.
    
    ## Hardware and software requirements
    
    * A Roche Accu-Chek Insight pump (any firmware, they all work)
    
    Note: AAPS will write data always in **first basal rate profile in the pump**.
    
    * An Android phone running Android 12 or newer (see [Phones](../Getting-Started/Phones.md))
    * The AAPS app installed on your phone
    
    ## Setup
    
    * The Insight pump should only be connected to one device at a time. If you have previously used the Insight remote control (meter), you must remove the meter from the paired devices list of your pump: **Menu** > **Settings** > **Communication** > **Remove device**.
    
       ![Kuvakaappaus: Insight, mittarin poistaminen](../images/Insight_RemoveMeter.png)
    
    * Valitse kohdassa [Kokoonpano > Pumppu](#Config-Builder-pump) **Accu-Chek Insight** -kortti. Only one pump can be active at a time.
    
       ![Kokoonpano > Pumppu ja Accu-Chek Insight -lisäosa](../images/v4/Configuration/configuration_pump_list_1.png)
    
       Kun se on valittu, **Accu-Chek Insight** -kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:
    
       ![Accu-Chek Insight -lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/accu_chek_insight_enabled.png)
    
       **Asetukset** avaa Accu-Chek Insight -ajurin asetukset (katso [Asetukset AAPS:ssä](#Accu-Chek-Insight-Pump-settings-in-aaps)).
    
       **Avaa lisäosa** (tai **Hallinta → Pumppu**) avaa Accu-Chek Insightin pumppunäkymän. Ennen kuin pumppu on yhdistetty, näkymä näyttää tältä:
    
       ![Accu-Chek Insightin pumppunäkymä ennen yhdistämistä](../images/v4/Pumps/accu_chek_insight_pump_screen.png)
    
    (accu-chek-insight-pairing)=
    ### Yhdistäminen
    
    * Napauta pumppunäkymässä **Insightin pariksi yhdistäminen**. The pairing wizard opens and searches for nearby Bluetooth devices (top of the picture below).
    * On the Insight pump, go to **Menu** > **Settings** > **Communication** > **Add Device**. The pump shows the following screen (bottom of the picture below) with the serial number of the pump.
    
       ![Screenshot of Insight Pairing 1](../images/Insight_Pairing1.png)
    
    * Back on your phone, tap the pump serial number in the list of Bluetooth devices. Jos Android pyytää vahvistamaan yhdistämisen, napauta **Muodosta laitepari** (Pair).
    
       ![Screenshot of Insight Pairing 2](../images/Insight_Pairing2.png)
    
    * The pump and the phone both show a code. Check that the codes are the same on both devices. Vahvista pumpulla ja napauta puhelimessa **Kyllä**. (Napauta **Ei**, jos koodit eivät täsmää.)
    
       ![Kuvakaappaus: Insight-yhdistäminen 3](../images/Insight_Pairing3.png)
    
    * Puhelin näyttää ilmoituksen **Pariksi yhdistäminen valmis**. Palaa pumppunäkymään napauttamalla **Poistu**.
    
       ![Kuvakaappaus: Insight-yhdistäminen 4](../images/Insight_Pairing4.png)
    
    * Tarkista, että kaikki on kunnossa, katsomalla pumppunäkymää (**Hallinta → Pumppu**). Kun pumppu on yhdistetty, näkymässä on tietoja pumpusta, kuten **Sarjanumero**, **Valmistuspäivä**, **Julkaisuohjelmiston versio** ja **Bluetooth-osoite**.
    
       ![Screenshot of Insight Pairing Information](../images/Insight_PairingInformation.png)
    
       ```{admonition} Older screenshot
       :class: note
       Apart from the top of the first picture, the pairing screenshots above are from an earlier **AAPS** version and may look different in **AAPS** 4.
       ```
    
    * Voit poistaa yhdistämisen napauttamalla pumppunäkymässä **Pura pariliitos** ja vahvistamalla **Nollataanko pariliitoksen tiedot?**. Tämän jälkeen **Insightin pariksi yhdistäminen** -painike näkyy taas.
    
    Note: There is no permanent connection between the pump and the phone. **AAPS** only connects when needed (for example to set a temporary basal rate, give a bolus or read the pump history). Otherwise the batteries of the phone and the pump would drain far too fast.
    
    (Accu-Chek-Insight-Pump-settings-in-aaps)=
    ## Asetukset AAPS:ssä
    
    Avaa asetukset **Accu-Chek Insight** -kortin **Asetukset**-painikkeella kohdassa **Kokoonpano** > **Pumppu** tai pumppunäkymän oikean yläkulman ratas-kuvakkeella.
    
    ![Accu-Chek Insight -ajurin asetukset](../images/v4/Pumps/accu_chek_insight_settings.png)
    
    **AAPS**:n Insight-asetuksissa voit ottaa käyttöön seuraavat asetukset:
    
    * **Kirjaa säiliön vaihdot**: kirjaa automaattisesti insuliiniampullin vaihdon, kun vaihdat ampullin pumppuun.
    
    * **Kirjaa letkun vaihdot**: lisää **AAPS**:n tietokantaan muistiinpanon, kun ajat pumpulla ”tube filling” -ohjelman (letkun täyttö).
    
    * **Kirjaa kanyylin vaihdot**: lisää **AAPS**:n tietokantaan muistiinpanon, kun ajat pumpulla ”cannula filling” -ohjelman (kanyylin täyttö). **Huomautus: Kanyylin vaihto nollaa myös Autosensin.**
    
    * **Kirjaa pariston vaihdot**: kirjaa pariston vaihdon, kun asetat pumppuun uuden pariston.
    
    * **Kirjaa käyttötilan muutokset**: lisää **AAPS**:n tietokantaan muistiinpanon aina, kun käynnistät, pysäytät tai keskeytät pumpun.
    
    * **Kirjaa hälytykset**: lisää **AAPS**:n tietokantaan muistiinpanon aina, kun pumppu antaa varoituksen (paitsi muistutuksia sekä boluksen ja TBR:n peruutuksia, joita ei kirjata).
    
    * **Ota TBR-emulointi käyttöön**: Insight-pumppu voi asettaa tilapäisiä basaaleja (TBR) vain 250 %:iin asti. To get around this limit, TBR emulation tells the pump to deliver an extended bolus for the extra insulin if a TBR of more than 250% is requested.
    
      **Note: Only use one extended bolus at a time. Useat samanaikaiset jatketut bolukset voivat aiheuttaa virheitä.**
    
    * **Poista värinä käytöstä manuaalisen boluksen annostelussa**: estää Insight-pumppua värisemästä, kun se antaa käsin annetun boluksen (tai jatketun boluksen). Käytettävissä vain Insightin laiteohjelmistossa 3.x.
    
    * **Poista värinä käytöstä automaattisen boluksen annostelussa**: estää Insight-pumppua värisemästä, kun se antaa automaattisen boluksen (SMB tai tilapäinen basaali TBR-emuloinnilla). Only available with Insight firmware 3.x.
    
    * **Min. recovery duration [s]** and **Max. recovery duration [s]**: how long **AAPS** waits before trying again after a failed connection attempt. You can choose from 0 to 20 seconds. If you have connection problems, choose a longer wait time.
        <br><br>Example for min. recovery duration = 5 and max. recovery duration = 20
        <br><br>no connection -> wait <b>5</b> sec.
          <br>  retry -> no connection -> wait <b>6</b> sec.
          <br>  retry -> no connection -> wait <b>7</b> sec.
          <br>  retry -> no connection -> wait <b>8</b> sec.
          <br>...
          <br>retry -> no connection -> wait <b>20</b> sec.
          <br>retry -> no connection -> wait <b>20</b> sec.
          <br>...
    
    * **Yhteyden katkaisun viive [s]**: kuinka kauan (sekunteina) **AAPS** odottaa ennen kuin se katkaisee yhteyden pumppuun toiminnon päätyttyä. You can choose from 0 to 15 seconds. The default value is 5 seconds.
    
    For periods when the pump was stopped, **AAPS** logs a temporary basal rate of 0%.
    
    ### Pumppunäkymä
    
    Accu-Chek Insightin pumppunäkymä (**Hallinta → Pumppu**) näyttää pumpun nykyisen tilan, esimerkiksi **Tila**, **Viimeksi yhdistetty**, **Käyttötila**, **Paristo**, **Säiliön taso**, tämän päivän kokonaisannokset (**TDD-bolus**, **TDD-basaali**), basaalitasot ja viimeisimmän boluksen. Kun pumppu on yhdistetty, näkymässä on nämä painikkeet:
    
    * **Päivitä**: päivittää pumpun tilan.
    * **Enable notification of TBR end (pump setting)** / **Disable notification of TBR end (pump setting)**: a standard Insight pump sounds an alarm when a TBR finishes. This button turns that alarm on or off without the need for configuration software.
    * **Pura pariliitos**: poistaa yhdistämisen pumppuun (katso [Yhdistäminen](#accu-chek-insight-pairing)).
    
    ![Screenshot of Insight Status](../images/Insight_Status2.png)
    
    ```{admonition} Older screenshot
    :class: note
    The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä pumppunäkymä näyttää erilaiselta, ja siinä on myös **Pura pariliitos** -painike.
    

## Settings in the pump

Configure alarms in the pump as follows:

* Menu > Settings > Device settings > Mode settings > Quiet > Signal > Sound
* Menu > Settings > Device settings > Mode settings > Quiet > Volume > 0 (remove all bars)
* Menu > Modes > Signal mode > Quiet

This will silence all alarms from the pump, allowing AAPS to decide if an alarm is relevant to you. If AAPS does not acknowledge an alarm, its volume will increase (first beep, then vibration).

(Accu-Chek-Insight-Pump-vibration)=

### Vibration

Depending on the firmware version of your pump, the Insight will vibrate briefly every time a bolus is delivered (for example, when AAPS issues an SMB or TBR emulation delivers an extended bolus).

* Firmware 1.x: No vibration by design.
* Firmware 2.x: Vibration cannot be disabled.
* Firmware 3.x: AAPS delivers bolus silently.

Firmware version can be found in the menu.

## Battery replacement

Battery life for Insight when looping ranges from 10 to 14 days, maximum 20 days. The user reporting this is using Energizer lithium batteries.

The Insight pump has a small internal battery to keep essential functions like the clock running while you are changing the removable battery. If changing the battery takes too long, this internal battery may run out of power, the clock will reset, and you will be asked to enter a new time and date after inserting a new battery. If this happens, all entries in AAPS prior to the battery change will no longer be included in calculations as the correct time cannot be identified properly.

(Accu-Chek-Insight-Pump-insight-specific-errors)=

## Insight specific errors

### Extended bolus

Just use one extended bolus at a time as multiple extended boluses at the same time might cause errors.

### Time out

Sometimes the Insight pump does not answer while **AAPS** sets up the connection. **AAPS** näyttää silloin ilmoituksen ”Aikakatkaisu kättelyn aikana - nollaa Bluetooth”.

![Insight Reset Bluetooth](../images/Insight_ResetBT.png)

If this happens, turn off Bluetooth on the pump AND on the phone for about 10 seconds, then turn it back on.

## Crossing time zones with Insight pump

For information on traveling across time zones see section [Timezone traveling with pumps](#timezone-traveling-insight).

## Where to get help

Development of the Insight driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).