# DanaR

*These instructions are for configuring the app and your pump if you have a DanaR. Visit [DanaRS Insulin Pump](./DanaRS-Insulin-Pump.md) if you have the DanaRS launched in 2017 instead.*

## Pump capabilities with AAPS

* Communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
* Timezone and DST changes need no special action, as the pump does not use its own history.

## Setup

* In the pump go to Main Menu > Setting > User Option
* Turn on "8. Extended Bolus"

![DanaR pump](../images/danar1.png)

* Go to Main Menu > Setting > Discovery
* In phone settings go to Bluetooth, scan for nearby devices, select your DanaR serial number and input your password (Pairing password is 0000). If DanaR is not showing in scan then restart phone and take DanaR battery out, replace and start these two steps again.

* Avaa **AAPS**:ssä vasemman yläkulman **valikko** (☰), siirry kohtaan **Kokoonpano** > **Pumppu** ja valitse oma DanaR-tyyppisi (**DanaR**, **DanaR Korean** tai **DanaRv2**).
  
  ![Kokoonpano > Pumppu ja DanaR-lisäosat](../images/v4/Configuration/configuration_pump_list_1.png)

* Avaa pumppunäkymä: napauta DanaR-kortin **Avaa lisäosa** (tai siirry kohtaan **Hallinta** > **Pumppu**).

* Napauta **Pariksi yhdistäminen**. On the pairing screen: 
  * Syötä pumpun salasana kohtaan **Pumpun salasana** (oletussalasana on 1234).
  * Napauta kohdassa **Valitse pariksi yhdistetty laite** DanaR-pumppusi sarjanumeroa. Jos luettelo on tyhjä, napauta **Avaa Bluetooth-asetukset** ja yhdistä pumppu ensin puhelimeen pariksi (katso edellinen vaihe). When you come back to **AAPS**, the pump appears in the list. If it does not, tap the refresh icon.
  * Napauta **Pariksi yhdistäminen**. **AAPS** connects to the pump and checks the password.
* Voit muuttaa ajurin asetuksia napauttamalla DanaR-kortin **Asetukset** kohdassa **Kokoonpano** > **Pumppu**: 
  * **Bolusnopeus** (DanaR ja DanaRv2): muuta boluksen oletusnopeutta (12 s/U, 30 s/U tai 60 s/U).
  * **Use extended boluses for >200%** (DanaR and DanaR Korean): enable this if you want **AAPS** to allow a basal rate above 200%. Note this means you cannot loop with high TBRs while using extended boluses for food.
* Set basal step on pump to 0.01 U/h
* Set bolus step on pump to 0.1 U. **AAPS** reads the bolus step from the pump and uses it for every bolus.
* Enable extended boluses on pump

## Timezone traveling with Dana R pump

For information on traveling across time zones see section [Timezone traveling with pumps](#timezone-traveling-danarv2-danars).

## Where to get help

Development of the DanaR driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).