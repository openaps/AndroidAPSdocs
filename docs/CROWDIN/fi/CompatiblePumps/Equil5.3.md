# Equil

These instructions are for configuring the Equil insulin pump.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pump capabilities with AAPS

* Tubeless patch pump that communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
* **AAPS** treats the Equil as a patch pump with a 200 U reservoir: the main screen shows the patch pump status lights. Säiliön täyttäminen, esitäyttö (priming) ja akun vaihto tehdään pumpun ohjatuissa toiminnoissa, joten **Pumpun pariston vaihto** -toimintoa ei tarjota.
* **Esitäyttö/täyttö** on tarjolla **Hallinta**-paneelissa, pikatoimintopalkissa ja päänäkymän laajennetussa tilapaneelissa. Use it only while the pump is **off its base plate**, so the insulin goes into the air: like every prime, it is not counted in IOB, so a prime while the pump is attached gives insulin the loop does not know about.
* While the pump is suspended or stopped, **AAPS** records a 0 U/h temporary basal, so no basal insulin is counted in IOB.
* DST and timezone changes must be handled manually.

## Hardware and software requirements
* **Compatible Equil hardware**

  Currently Equil 5.3 and 5.4 are supported.

* **AAPS** built and installed using the [Build APK](../SettingUpAaps/BuildingAaps.md) instructions

## Setup

### Select Equil pump

Avaa vasemman yläkulman **valikko** (☰), valitse **[Kokoonpano](#Config-Builder-pump)** ja valitse kohdasta **Pumppu** vaihtoehto **Equil**.

Kun se on valittu, **Equil**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![Equil-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/equil_enabled.png)

**Avaa lisäosa** (tai **Hallinta** → **Pumppu**) avaa Equil-pumppunäkymän. Before a pump is paired it looks like this:

![Equil pump screen before pairing](../images/v4/Pumps/equil_pump_screen.png)

### Settings

Avaa Equil-asetukset **Equil**-kortin **Asetukset**-painikkeella tai pumppunäkymän oikean yläkulman rataskuvakkeella.

![Equil driver settings](../images/v4/Pumps/equil_settings.png)

* **Paristo vähissä -hälytys**: varoittaa, kun pumpun akun varaus on vähissä.
* **Säiliö vähissä -hälytys**: varoittaa, kun säiliössä on vähän insuliinia.
* **Hälytysääni**: miten pumppu hälyttää: **Äänetön**, **Vain värinä**, **Vain ääni** tai **Värinä ja ääni**.
* **Bolusnopeus**: kuinka nopeasti bolus annetaan: **1,5 U/min (vakio)**, **3 U/min**, **6 U/min** tai **12 U/min**. A faster bolus may give more occlusion alarms.

![The Bolus speed choices in the Equil settings](../images/v4/Pumps/equil_bolus_speed.png)

```{admonition} Max basal and max bolus on the patch
:class: note
The patch itself refuses any basal rate above a maximum that **AAPS** programs into it. **AAPS** takes the higher of your **max basal** [setting](../SettingUpAaps/Preferences.md) and the highest hourly basal rate in your **Profile**, so the patch always accepts your profile and the temp basals the loop asks for. **AAPS** also sends your maximum allowed bolus to the patch.

When you change your **max basal** or **max bolus**, **AAPS** sends the new values to the patch automatically. They are also sent with every profile switch. There is nothing to set on the patch itself.
```

### Pair the pump

Paina pumppunäkymässä **Yhdistä pariksi**. A wizard guides you through each step. The row of dots at the top shows how far along you are.

If Android asks whether **AAPS** may find and connect to nearby devices, press **Allow**. **AAPS** needs this to find the pump.

![Android asking for permission to find nearby devices](../images/Equil/activate1.png)

The wizard has these steps. Paina **Seuraava** siirtyäksesi eteenpäin tai **Peruuta** poistuaksesi ohjatusta toiminnosta.

1. **Profiili vaaditaan**: näytetään vain, jos et ole koskaan aktivoinut **profiilia** **AAPS**:ssä. Valitse käytettävä profiili ja paina **Aktivoi profiili**.
1. **Kokoa pumppu**: kokoa pumppu, täytetty säiliö ja ladattu akku yhteen.

   ![Assemble pump step](../images/Equil/activate2.png)

1. **Etsi pumppu**: **AAPS** etsii lähellä olevia Equil-pumppuja. Select your pump from the list.

   ![Find Pump step with an Equil pump in the list](../images/Equil/find_pump.png)
1. **Yhdistä laite pariksi**: voit syöttää yhdistämisen salasanan kohtaan **Aseta pariksi yhdistämisen salasana**. It must be 4 characters long, chosen from `ABCDEF0123456789`. Paina **Yhdistä pariksi**.

   ![Pair device step with the pairing password](../images/Equil/activate3.png)

1. **Valitse insuliini**: näytetään vain, jos olet määrittänyt useamman kuin yhden insuliinin. Select the insulin in the reservoir.
1. **Esitäyttö/täyttö**: pumppu **ei** saa olla pohjalevyllään. Paina **Esitäyttö/täyttö** ja täytä säiliötä, kunnes neulan kärjessä on insuliinipisara. Paina **Seuraava**.

   ![Esitäyttö / täyttö -vaihe](../images/Equil/prime_fill.png)
1. **Pistokohtien kierto**: näytetään vain, jos **Hallitse pumpun pistokohtien kiertoa** on otettu käyttöön pistokohtien kierron asetuksissa. Napauta kohtaa, johon kiinnität pumpun, tai paina **Ohita**.
1. **Kiinnitä pumppu**: kiinnitä pumppu pohjalevyynsä.

   ![Attach pump step](../images/Equil/attach_pump.png)
1. **Kanyylin esitäyttö**: kun pumppu on pohjalevyllä, paina **Poista ilma** poistaaksesi ilman kanyylista. Paina **Seuraava**.

   ![Prime cannula step with the Purge air button](../images/Equil/prime_cannula.png)

1. **Vahvista**: kiinnitä pumppu kehoosi ja paina **Valmis**.

   ![Confirm step with the Finish button](../images/Equil/confirm.png)

```{warning}
If you set your own pairing password (recommended for your safety), store it somewhere safe. The password is saved in the pump. The pump asks for it at every new pairing until you unpair it properly in **AAPS**. Until then, the pump also cannot be used with the original handheld controller (PDA).
```

### Pump screen after pairing

Once the pump is paired, the pump screen shows these buttons:

* **Päivitä**: lukee pumpun tilan ja historiatiedot heti.
* **Keskeytä** / **Jatka annostelua**: keskeyttää tai käynnistää uudelleen insuliinin annostelun.
* **Vaihda säiliö**: opastaa sinut irrottamaan pumpun, asentamaan uuden säiliön (ja tarvittaessa uuden akun), täyttämään ja kiinnittämään sen uudelleen. Ensimmäisessä vaiheessa kysytään *Asetatko myös uuden infuusiosetin (pohjalevy ja kanyyli)?*
  * **Kyllä, uusi infuusiosetti**: valitset pistokohdan, kanyyli täytetään ja **AAPS** kirjaa insuliinin vaihdon ja kanyylin vaihdon.
  * **Ei, vain säiliö tai paristo**: kanyylia ei täytetä, ja **AAPS** kirjaa vain insuliinin vaihdon.

  After a reservoir change the battery level shows **-** until **AAPS** reads it again from the pump.

  ![The first step of Change reservoir asks about a new infusion set](../images/Equil/change_reservoir_question.png)

* **Historia**: näyttää pumpun kirjaamat tapahtumat.
* **Pura laitteen pariliitos**: opastaa sinut irrottamaan pumpun ja purkamaan sen yhdistämisen **AAPS**:stä. This stops insulin delivery, moves the pump plunger back to the bottom, and deletes the pairing.

### Alarms

* The low insulin alarm sounds once at each level (10 U, 5 U and 2 U) and when the reservoir is empty. Paristo vähissä -hälytys kuuluu kerran 10 %:n ja kerran 5 %:n kohdalla. Each level alarms only once until the next reservoir change.
* Pump alarms and stops are also recorded as announcements in the treatments, at the time the pump logged them, so you can see later when and why the pump stopped.
* If the reservoir runs empty during a bolus, **AAPS** records only the insulin given until then and tells you both amounts.

## Where to get help

Development of the Equil driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).
