# Medtronic Pumps

The driver does not work with any newer models, including all models ending in G (530G, 600-series [630G, 640G, 670G], 700-series [770G, 780G], etc.).

The following model and firmware combinations are compatible:

- 512/712 (any firmware version)
- 515/715 (any firmware version)
- 522/722 (any firmware version)
- 523/723 (firmware 2.4A or lower)
- 554/754 EU release (firmware 2.6A or lower)
- 554/754 Canada release (firmware 2.7A or lower)

You can find out how to check the firmware on the pumps at [OpenAPS docs](https://openaps.readthedocs.io/en/latest/docs/Gear%20Up/pump.html#how-to-check-pump-firmware-check-for-absence-of-pc-connect) or [LoopDocs](https://loopkit.github.io/loopdocs/build/step3/#medtronic-pump-firmware).

    {contents} Table of contents
    :depth: 1
    :local: true

## Pump capabilities with AAPS

* Requires a RileyLink-compatible device to communicate with **AAPS**.
* Automatic DST and timezone handling.

## Hardware and software requirements

- **Phone:** The Medtronic driver should work with any android phone that supports Bluetooth connections. **IMPORTANT: Phone manufacturers Bluetooth implementations can vary so how each phone model behaves can vary. For example, some phones will handle enabling/disabling Bluetooth differently. This can impact the user experience when AAPS needs to reconnect to your Rileylink type device.**
- **RileyLink Compatible Device:** Android phones cannot communicate to Medtronic pumps without a separate device to handle communications. This device will link with your phone via Bluetooth and with your pump via a compatible radio connection. The first such device was called a Rileylink but a number of other options are now available which can offer additional functionality.
    
    - Rileylink available at [getrileylink.org](https://getrileylink.org/product/rileylink916)
    - Orangelink available at [getrileylink.org](https://getrileylink.org/product/orangelink)
    - Emalink (multiple model options) available at [github.com](https://github.com/sks01/EmaLink)
    - Gnarl (some additional DIY required) details available at [github.com](https://github.com/ecc1/gnarl)

A comparison chart for the various Rileylink compatible devices can be found at [getrileylink.org](https://getrileylink.org/rileylink-compatible-hardware-comparison-chart)

(MedtronicPump-configuration-of-the-pump)=

## Configuration of the pump

The following settings should be configured on the pump in order for AAPS to remotely send commands. The steps necessary to make each change on a Medtronic 715 are shown in brackets for each setting. The exact steps may vary based on pump type and/or firmware version.

- **Enable remote mode on Pump** (On the pump press Act and go to Utilities -> Remote Options, Select On, and on next screen do Add ID and add any random id such as 111111). At least one ID must be on the Remote ID list in order for the pump to expect remote communication.
- **Set Max Basal** (On the pump press Act and go to Basal and then select Max Basal Rate) As an example setting this value to four times your maximum standard basal rate would allow a 400% Temporary Basal Rate. The maximum value permitted by the pump is 34.9 units per hour.
- **Set Max Bolus** (On the pump press Act and go to Bolus and then select Max Bolus) This is the largest bolus that the pump will accept. The maximum value permitted by the pump is 25.
- **Set profile to Standard**. (On the pump press Act and go to Basal and then Select Patterns) The pump will only need one profile as AAPS will manage different profiles on your phone. No other patterns are required.
- **Set Temporary Basal Rate type** (On the pump press Act and go to Basal and then Temp Basal Type). Select Absolute (not Percent).

## Medtronic Configuration of Phone/AAPS

- **Do not pair RileyLink compatible device with the Bluetooth menu on your phone.** Pairing via the Bluetooth menu on your phone will stop AAPS from seeing your Rileylink Compatible device when you follow the instructions below.
- Disable automatic screen rotation on your phone. On certain devices automatic screen rotation causes Bluetooth sessions to restart which would cause issues for your Medtronic pump. 
- There are two ways to configure your Medtronic pump in AAPS:

1. Ohjatun käyttöönoton käyttäminen uuden asennuksen yhteydessä
2. Kohdassa **Kokoonpano** > **Pumppu** valitsemalla **Medtronic**
    
    ![Kokoonpano > Pumppu ja Medtronic-lisäosa](../images/v4/Configuration/configuration_pump_list_3.png)
    
    Kun se on valittu, **Medtronic**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:
    
    ![Medtronic-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/medtronic_enabled.png)
    
    **Asetukset** avaa Medtronic-ajurin asetukset:
    
    ![Medtronic driver settings](../images/v4/Pumps/medtronic_settings.png)
    
    **Avaa lisäosa** (tai **Hallinta** > **Pumppu**) avaa Medtronic-pumppunäkymän. Before a pump is paired it looks like this:
    
    ![Medtronic pump screen before pairing](../images/v4/Pumps/medtronic_pump_screen.png)

Kun määrität Medtronic-pumppua ohjatulla käyttöönotolla, voi käydä niin, ettet pysty viemään määritystä loppuun Bluetooth-ongelmien vuoksi (esim. et saa yhteyttä pumppuun). Should this happen you should select the virtual pump option in order to complete the configuration and allow for further troubleshooting by using option 2.

Kun määrität AAPS:ää toimimaan Medtronic-pumppusi kanssa, sinun on asetettava seuraavat kohdat **Asetukset**-näkymässä (katso yllä oleva asetuskuva):

- **Pumpun sarjanumero**: näkyy pumpun takapuolella ja alkaa kirjaimilla SN. You should only enter the 6 numbers shown without any alphabetic characters (e.g. 123456).
- **Pumpun tyyppi**: käyttämäsi pumpun malli (esim. 522). 
- **Pumpun taajuus**: vaihtoehtoja on kaksi sen mukaan, missä pumppusi alun perin myytiin. Please check the [FAQ](#MedtronicPump-faq) if you are unsure which option to select: 
    - for US & Canada, frequency used is 916 MHz
    - for Worldwide, frequency used is 868 MHz
- **Pumpun maksimibasaalitaso (U/h)**: tämän on vastattava pumppuusi tehtyä asetusta (katso yllä kohta Pumpun määrittäminen). Again this setting must be carefully selected as it will determine how much AAPS can deliver via your basal rate. This will effectively set the maximum temporary basal rate. As an example, setting this value to four times your maximum standard basal rate would allow a 400% Temporary Basal Rate. The maximum value permitted by the pump is 34.9 units per hour.
- **Pumpun maksimibolus (U)** (tunnissa): tämän on vastattava pumppuusi tehtyä asetusta (katso yllä kohta Pumpun määrittäminen). This setting should be carefully considered as it determines how large a bolus AAPS can ever set.
- **Viive ennen boluksen aloitusta (s)**: kuinka monta sekuntia boluksen antamisen jälkeen kuluu, ennen kuin komento todella lähetetään pumppuun. This period of time allows the user to cancel the bolus in the event a bolus command is sent in error. It is not possible to cancel a bolus that has started via AAPS. The only way to cancel a bolus that has already started is to suspend the pump manually followed by resuming it.
- **Medtronic-koodaus**: määrää, missä Medtronic-koodaus tehdään (laitteistossa vai ohjelmistossa). Selecting Hardware encoding (i.e. carried out by the Rileylink compatible device) is preferred as this results in less data being sent. Selecting Software encoding (i.e. carried out by AAPS) can help in the event frequent disconnects are seen. This setting will be ignored if you have firmware version 0.x on Rileylink devices.
- **Paristotyyppi (Power View)**: jotta jäljellä oleva paristovaraus voidaan määrittää oikein, valitse käytössä olevan AAA-pariston tyyppi. When a value other than simple view is selected AAPS will display the remaining calculated battery percentage level and volts. The following options are available:
    
    - Ei valittu (yksinkertainen näkymä)
    - Alkaliini (laajennettu näkymä)
    - Litium (laajennettu näkymä)
    - NiZn (laajennettu näkymä)
    - NiMH (laajennettu näkymä)
- **Käytä hakua**: ottaa käyttöön Bluetooth-haun ennen yhteyden muodostamista Rileylink-yhteensopiviin laitteisiisi. This should improve the reliability of your connection to the device.

- **Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus**: tätä ominaisuutta tukevat vain uudemmat link-laitteet, kuten EmaLink tai OrangeLink. Arvo näkyy Medtronic-pumppunäkymässä kohdassa **RileyLinkin akku**.
- **Aseta neutraalit tilapäiset basaalit**: oletuksena Medtronic-pumput piippaavat tasatunnein, kun tilapäinen basaalitaso on käytössä. Enabling this option can help reduce the number of beeps heard by interrupting a temporary basal at the hour change in order to suppress the beep.

(pairing-your-rileylink-compatible-device)=

### Pairing your RileyLink compatible device

Your RileyLink compatible device is paired from the Medtronic pump screen, not from the Bluetooth menu of your phone:

- Avaa pumppunäkymä (**Hallinta** > **Pumppu** tai **Avaa lisäosa** Medtronic-kortissa kohdassa **Kokoonpano** > **Pumppu**).
- Napauta **Yhdistä RileyLink pariksi**. **AAPS** scans for nearby RileyLink compatible devices.
- Tap your device in the list. Kun näkyviin tulee **RileyLink yhdistetty pariksi**, napauta **OK**.

## Medtronic pump screen

Avaa Medtronic-pumppunäkymä valitsemalla **Hallinta** > **Pumppu**. The pump screen displays the current pump status information along with some Medtronic specific actions (see the pump screen picture above).

- **RileyLinkin tila**: puhelimesi ja Rileylink-yhteensopivan laitteen välisen yhteyden nykyinen tila. This should show as Connected at all times. Any other status may require user intervention. 
- **RileyLinkin akku**: EmaLink- tai OrangeLink-laitteesi nykyinen akun varaustaso. Näkyy vain, jos **Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus** on otettu käyttöön Medtronic-asetuksissa.
- **Pumpun tila**: pumppuyhteyden nykyinen tila. As the pump will not be constantly connected this will primarily show the sleep icon. Muita mahdollisia tiloja on useita, esimerkiksi ”Herätetään”, kun AAPS yrittää antaa komentoa, tai muut mahdolliset pumppukomennot, kuten ”Hae aika”, ”Aseta TBR” jne.
- **Paristo**: näyttää pariston tilan Medtronic-asetusten **Paristotyyppi (Power View)** -kohdassa valitun arvon perusteella.
- **Viimeisin yhteys**: kuinka kauan sitten viimeisin onnistunut pumppuyhteys muodostettiin.
- **Viimeisin bolus**: kuinka kauan sitten viimeisin onnistunut bolus annettiin.
- **Perusbasaalitaso**: aktiivisen profiilisi basaalitaso, joka on pumpussa käynnissä tällä tunnilla.
- **Tilapäinen basaali**: parhaillaan annettava tilapäinen basaali, joka voi olla 0 yksikköä tunnissa.
- **Säiliö**: kuinka paljon insuliinia säiliössä on (päivitetään vähintään kerran tunnissa).
- **Virheet**: virheteksti, jos on ongelma (näkyy useimmiten, jos asetuksissa on virhe).

At the bottom of the screen there are these buttons:

- **Päivitä** päivittää pumpun nykyisen tilan. This should only be used if the connection was lost for a sustained period as this will require a full data refresh (retrieve history, get/set time, get profile, get battery status, etc).
- **Yhdistä RileyLink pariksi**: etsii RileyLink-yhteensopivan laitteesi ja yhdistää sen (katso [yllä](#pairing-your-rileylink-compatible-device)).
- **Pumpun historia**: näyttää pumpun historian (katso [alla](#MedtronicPump-pump-history)).
- **RL-tilastot**: näyttää RL Stats -tiedot (katso [alla](#MedtronicPump-rl-status-rileylink-status)).
- **Herätä ja viritä** ja **Nollaa RileyLink**: katso alla [Actions](#medtronic-actions).
- **Poista bolusesto**: näkyy vain hetken boluksen jälkeen, kun **AAPS** odottaa pumpun saavan boluksen annettua. Tapping it ends this wait.

(MedtronicPump-pump-history)=

## Pump History

![Pump history screen with its filter buttons](../images/Medtronic03.png)

Pump history is retrieved every 5 minutes and stored locally. Only the previous 24 hours worth of history is stored. This allows for a convenient way to see pump behavior should that be required. The only items stored are those relevant to AAPS and will not include a configuration function that has no relevance.

Avaa se napauttamalla pumppunäkymässä **Pumpun historia**. Oletuksena valittuna on **Kaikki**. Napauta jotakin yläreunan suodatinpainikkeista (esimerkiksi **Bolukset**, **Basaalit** tai **Hälytykset**), jos haluat näyttää vain yhden merkintätyypin.

(MedtronicPump-rl-status-rileylink-status)=

## RL Status (RileyLink Status)

![RileyLinkin tila – Asetukset](../images/Medtronic04.png) ![RileyLink Status - History](../images/Medtronic05.png)

The RL Status dialog has two tabs:

- **Asetukset**: näyttää RileyLink-yhteensopivan laitteen asetukset: Configured Address, Connected Device, Connection Status, Connection Error ja RileyLink Firmware -versiot. Device Type is always Medtronic Pump, Model would be your model, Serial number is configured serial number, Pump Frequency shows which frequency you use, Last Frequency is last frequency used.
- **Historia**: näyttää viestintähistorian; RileyLink-merkinnät näyttävät RileyLinkin tilamuutokset ja Medtronic-merkinnät näyttävät, mitä komentoja pumppuun lähetettiin.

(medtronic-actions)=

## Actions

Kun Medtronic-ajuri on käytössä, pumppunäkymässä (**Hallinta** > **Pumppu**) on käytettävissä kaksi lisätoimintoa:

- **Herätä ja viritä** – Jos AAPS ei ole saanut yhteyttä pumppuusi pitkään aikaan (yhteys pitäisi muodostua 5 minuutin välein), voit pakottaa virityksen (Tune Up). This will try to contact your pump, by searching all of the possible radio frequencies used by your pump. In the event a successful connection is made the successful frequency will be set as the default. While the tune-up runs, the RileyLink status on the pump screen shows it. If a tune-up fails (for example because the pump was out of range), **AAPS** tries again by itself about every 10 minutes.
- **Nollaa RileyLink** – Jos nollaat RileyLink-yhteensopivan laitteesi, sinun on ehkä käytettävä tätä toimintoa, jotta laite voidaan määrittää uudelleen (taajuus, taajuustyyppi ja koodaus asetetaan).

## Important notes

### Special attention in NS configuration needed

AAPS is using serial number for synchronization and serial number is exposed to NS. Because knowledge of serial number of old Medtronic pump can be used to control the pump remotely take special care to hardening NS site preventing leakage of SN of your pump. See https://nightscout.github.io/nightscout/security/

### OpenAPS users

OpenAPS users should note that AAPS with Medtronic uses a completely different approach than OpenAPS. Using AAPS the primary method of interacting with the pump is via your phone. In normal use cases it is likely that the only time it is required to use the pump menu is when changing reservoirs. This is very different when using OpenAPS where at least some of a bolus is usually delivered via the quick bolus buttons. In the event the pump is used to manually deliver a bolus there can be issues if AAPS attempts to deliver one at the same time. There are checks to try and prevent issues in such cases but this should still be avoided where possible.

### Logging

Jos sinun on tehtävä Medtronic-pumpun toiminnan vianmääritystä, valitse näytön vasemmasta yläkulmasta valikkokuvake ja valitse Ylläpito ja Lokiasetukset. For troubleshooting any Medtronic issues Pump, PumpComm, PumpBTComm should be checked.

### Medtronic CGM

Medtronic CGM is currently NOT supported.

### Manual use of pump

You should avoid manually bolusing or setting TBRs on your pump. All such commands should be sent via AAPS. In the event manual commands are used there must be a delay of at least 3 minutes between them in order to reduce the risk of any issues.

### Timezone changes and DST (Daylight Saving Time) or Traveling with Medtronic Pump and AAPS

AAPS will automatically detect Timezone changes and will update the Pump's time when your phone switches to the new time.

Traveling east means you are going to be adding hours to the current time (ex. from GMT+0 to GMT+2), which will not result in any issues as there will be no overlap (e.g. it won't be possible to have the same hour twice). Traveling west, however, can result in issues as you are effectively going back in time, which can result in incorrect IOB data.

The issues seen when traveling west are known to the developers and work on a possible solution is ongoing. See https://github.com/andyrozman/RileyLinkAAPS/issues/145 for more detail. For now, please be aware that this issue may occur and carefully monitor when changing time zones.

### Is a GNARL a fully compatible Rileylink compatible device?

The GNARL code fully supports all of the functions used by the Medtronic driver in AAPS which means it is fully compatible. It is important to note that this will require additional work as you will have to source compatible hardware and then load the GNARL code on to the device.

**Note from author:** Please note that the GNARL software is still experimental and lightly tested, and should not be considered as safe to use as a RileyLink.

(MedtronicPump-faq)=

## FAQ

(MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)=

### What to do if I lose connection to RileyLink and/or pump?

There are a number of options to try and resolve connectivity issues.

- Napauta pumppunäkymässä (**Hallinta** > **Pumppu**) **Herätä ja viritä**, kuten yllä on kuvattu.
- Disable Bluetooth on your phone, wait 10 seconds and then enable it again. This will force the Rileylink device to reconnect to the phone.
- Reset the Rileylink device. Sen jälkeen sinun on napautettava pumppunäkymässä (**Hallinta** > **Pumppu**) **Nollaa RileyLink**.
- Other users have found the following steps to be effective in restoring connectivity when other methods have not: 
    1. Restart the phone
    2. *While* the phone is restarting restart the Rileylink device
    3. Open AAPS and allow the connection to restore

### How to determine what Frequency my pump uses

![Pump Model](../images/Medtronic06.png)

On the back of the pump you will find a line detailing your model number along with a special 3 letter code. The first two letters determine the frequency type and the last one determines color. Here are possible values for Frequency:

- NA – Pohjois-Amerikka (taajuuden valinnassa sinun on valittava ”Yhdysvallat ja Kanada (916 MHz)”)
- CA – Kanada (taajuuden valinnassa sinun on valittava ”Yhdysvallat ja Kanada (916 MHz)”)
- WW – muu maailma (taajuuden valinnassa sinun on valittava ”Maailmanlaajuinen (868 MHz)”)

(MedtronicPump-pump-unreachable)=

### Näin korjaat ”Pumppu ei ole tavoitettavissa” -virheen

Jotkin Medtronic-pumput ilmoittavat ”Pumppu ei ole tavoitettavissa” -virheestä **AAPS**-päivityksen jälkeen. To fix it, change the encoding type:

1. Siirry kohtaan **Kokoonpano** > **Pumppu** ja napauta **Medtronic**-kortissa **Asetukset**.
2. Aseta **Medtronic-koodaus** -asetukseksi **Laitteistopohjainen 4b6b-koodaus**.

## Where to get help

Development of the Medtronic driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).