# Diaconn G8

```{contents} Table of contents
:depth: 1
:local: true
```

## Pump capabilities with AAPS

* Communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
* DST and timezone changes must be handled manually.

## Insulin Pump Bluetooth Pairing

- Tap the **menu** (☰) in the top-left corner.

![Valikko, jossa on Kokoonpano-kohta](../images/v4/Configuration/configuration_menu.png)

- Napauta **Kokoonpano** > **Pumppu** ja valitse **Diaconn G8**.

![Kokoonpano > Pumppu ja Diaconn G8 -lisäosa](../images/v4/Configuration/configuration_pump_list_3.png)

Kun se on valittu, **Diaconn G8** -kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![Diaconn G8 -lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/diaconn_g8_enabled.png)

**Asetukset** avaa Diaconn G8 -ajurin asetukset (katso alla [Diaconn G8 -insuliinipumpun asetukset](#diaconn-g8-insulin-pump-option-setting)).

**Avaa lisäosa** (tai **Hallinta** > **Pumppu**) avaa Diaconn G8:n pumppunäkymän. Before a pump is paired it looks like this:

![Diaconn G8 pump screen before pairing](../images/v4/Pumps/diaconn_g8_pump_screen.png)

![image](../images/DiaconnG8/DiaconnG8_04.jpg)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä yhdistäminen aloitetaan pumppunäkymän **Yhdistä pariksi** -painikkeesta; **Valittu pumppu** -asetusta ei ole.
```

- Napauta pumppunäkymässä **Yhdistä pariksi**. **Diaconn-pumpun pariksi yhdistäminen** -näkymä avautuu, ja **AAPS** hakee lähellä olevia pumppuja.
- Tap your insulin pump's model number once it appears in the list (for example **DIACONN-65010**).

![Diaconn-pumpun pariksi yhdistäminen -näkymä hakee pumppuja](../images/DiaconnG8/DiaconnG8_05.png)

- There are two options to check your model number:

1. The last 5 digits of the SN number on the back of the pump.
2. Click on O button > Information > BLE > Last 5 digits.

![image](../images/DiaconnG8/DiaconnG8_06.jpg)

- Once you select your pump, a window appears asking for a PIN code. Enter the PIN number displayed on your pump to complete the connection.

 ![image](../images/DiaconnG8/DiaconnG8_07.jpg)

- Kun näkyviin tulee **Pariksi yhdistäminen onnistui!**, palaa pumppunäkymään napauttamalla **OK**.

## Pump status check and log synchronization

- Kun pumppu on yhdistetty, avaa pumppunäkymä (**Hallinta** > **Pumppu**). It shows the pump status (battery, reservoir, last connection, last bolus, basal rate and more).
- Napauttamalla **Päivitä** muodostat yhteyden pumppuun, päivität tilan ja synkronoit lokit.
- Napauttamalla **Pumpun historia** näet pumpulta luetut historiatiedot.

![image](../images/DiaconnG8/DiaconnG8_08.jpg)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä pumpun tila näkyy pumppunäkymässä (**Hallinta** > **Pumppu**), ja se synkronoidaan **Päivitä**-painikkeella.
```

(diaconn-g8-bluetooth-troubleshooting)=

## Bluetooth Troubleshooting

**What to do in the case of an unstable Bluetooth connection with the pump.**

### Method 1) Restart AAPS, then check the pump again

- Tap the **menu** (☰) in the top-left corner.
- Napauta valikon alaosassa **Poistu**.

![The menu with the Exit entry at the bottom](../images/v4/Configuration/configuration_menu.png)

- Start **AAPS** again and check the connection to the pump.

### Method 2) If the first method doesn't work, disconnect Bluetooth and then reconnect.

- Press and hold the Bluetooth button at the top for about 3 seconds.

![image](../images/DiaconnG8/DiaconnG8_11.jpg)

- Click on the Setting button on the paired Diaconn G8 Insulin pump.

![image](../images/DiaconnG8/DiaconnG8_12.jpg)

- Pura pariliitos.

![image](../images/DiaconnG8/DiaconnG8_13.jpg)

- Avaa **AAPS**:ssä pumppunäkymä (**Hallinta** > **Pumppu**), napauta **Pura pariliitos** ja vahvista **Nollataanko pariliitoksen tiedot?**.
- Repeat the Bluetooth pairing process for the pump (see above).

## Further Information

(diaconn-g8-insulin-pump-option-setting)=

### Diaconn G8 Insulin pump option setting

- **Kokoonpano** > **Pumppu** > **Diaconn G8** > **Asetukset**
- Tai napauta pumppunäkymässä (**Hallinta** > **Pumppu**) oikean yläkulman asetuskuvaketta (ratas).

![Diaconn G8 driver settings](../images/v4/Pumps/diaconn_g8_settings.png)

- **Bolusnopeus** määrittää, kuinka nopeasti pumppu antaa boluksen.
- Jos **Kirjaa säiliön vaihto** -asetus on käytössä, tiedot lähetetään automaattisesti careportaliin, kun pumpussa tapahtuu ”Insulin Change” -tapahtuma.
- Jos **Kirjaa neulan vaihto** -asetus on käytössä, tiedot lähetetään automaattisesti careportaliin, kun pumpussa tapahtuu ”Site Change” -tapahtuma.
- Jos **Kirjaa letkun vaihto** -asetus on käytössä, tiedot lisätään automaattisesti muistiinpanoksi, kun pumpussa tapahtuu ”Tube Change” -tapahtuma.
- Jos **Kirjaa pariston vaihto** -asetus on käytössä, tiedot lähetetään automaattisesti careportaliin, kun pumpussa tapahtuu ”Battery Change” -tapahtuma. Voit myös kirjata pariston vaihdon itse valitsemalla **Hallinta** > **Pumpun pariston vaihto**. (Note: To change the battery, please stop all in-progress injection functions before proceeding.)
- **Diaconn-pilvisynkronointi** lähettää pumpun lokit Diaconn Cloudiin.

![Diaconn G8 actions menu](../images/DiaconnG8/DiaconnG8_15.jpg)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä pariston vaihto kirjataan valitsemalla **Hallinta** > **Pumpun pariston vaihto**; **Toiminnot**-välilehteä ei ole.
```

### Extended Bolus function

- If you use extended bolus it will disable closed loop.
- See [this page](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment) for details why extended bolus does not work in a closed loop environment.

## Where to get help

Development of the Diaconn G8 driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).
