# CareLevo

The CareLevo is a tubeless patch pump made by CareMedi. Each patch holds up to 300 U of insulin and is worn for up to 7 days (168 hours). It communicates with **AAPS** over your phone's Bluetooth, with no additional device.

```{admonition} New driver
:class: warning
The CareLevo driver is new in **AAPS**. Read this whole page before you activate your first patch, and keep the pump's own instructions for use at hand.
```

Pienin annos, jonka patch voi annostella, on 0,05 U. Aseta **profiilin** basaalitasot vähintään 0,05 U/h:iin 0,05 U/h:n askelin, muuten **profiilin** olettama insuliini ja patchin annostelema insuliini eroavat hieman toisistaan. **AAPS** uses the basal rates the patch accepted.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pump capabilities with AAPS

* Communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
* Bolus in steps of 0.05 U.
* Basal rates from 0.05 U/h to 15 U/h in steps of 0.05 U/h, with 30-minute basal segments.
* Temporary basal rates set as an absolute rate, up to 12 hours.
* Extended bolus up to 8 hours.
* DST and timezone changes must be handled manually. The patch notifies you when the time zone changes.

## Pump Setup

1. Avaa **AAPS**:n päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Kokoonpano**.
1. Select **Carelevo** in the Pump section.
1. Press the Back key to return to the main screen.

![Carelevo-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/carelevo_enabled.png)

## Settings

Avaa pumppunäkymä valitsemalla **Hallinta → Pumppu** (tai **Kokoonpano → Pumppu → Avaa lisäosa**).

Avaa CareLevon asetukset painamalla oikean yläkulman **Asetukset**-kuvaketta (ratas). Three settings are available:

![Carelevo driver settings](../images/v4/Pumps/carelevo_settings.png)

### Insuliini vähissä -ilmoituksen asetus

The patch notifies you when the insulin remaining in the reservoir reaches the chosen amount. It can be set from 20 U to 50 U in 5 U steps. The default is 30 U. Independently of this setting, the patch raises a critical alarm and stops delivering insulin when less than 10 U remain.

### Patchin käyttöajan ilmoituksen asetus

The patch notifies you when it has been worn for the chosen number of hours, so you can plan the change. It can be set from 24 to 167 hours. The default is 116 hours.

### Patchin infohälytys

When this is on, the patch beeps when a bolus, extended bolus or temporary basal starts and when it ends. The default is off.

## The pump screen

![Carelevo pump screen without an active patch](../images/v4/Pumps/carelevo_pump_screen.png)

Pumppunäkymässä näkyvät **Bluetoothin tila** (Ei aktiivista patchia, Ei yhteyttä tai Yhdistetty), patchin **Sarjanumero**, sen **Käyttöönottoaika** ja **Vanhenee**, nykyinen **Basaalitaso** ja **Tilapäinen basaali**, **Insuliinia jäljellä** (jäljellä / täytetty), **Patchin aikaa jäljellä** ja **Annosteltu insuliini yhteensä**.

The buttons depend on the state of the patch:

* **Ota patch käyttöön**: aloittaa uuden patchin aktivoinnin, katso alla.
* **Insuliiniopas**: näyttää patchin insuliinilla täyttämisen kaksitoista vaihetta.
* **Keskeytä annostelu** / **Jatka annostelua**: keskeyttää insuliinin annostelun ja jatkaa sitä, katso alla.
* **Hävitä patch**: pysäyttää nykyisen patchin, jotta uuden voi aktivoida.

## Activating a patch

Varmista ennen aloittamista, että **AAPS**:ssä on aktiivinen **Profiili** ja että Bluetooth on päällä. Patch on aktivoitava rajoitetun ajan kuluessa sen käynnistämisestä; jos aika loppuu, patch antaa **Patchin kiinnityksen aikaraja ylittyi** -hälytyksen, eikä sitä voi käyttää.

Paina pumppunäkymässä **Ota patch käyttöön** ja seuraa vaiheita. You can cancel at any time before the needle is inserted; what you have entered is discarded.

### Select the insulin

Confirm the insulin you use. The patch requires rapid-acting U-100 insulin.

### Fill the patch with insulin

Fill the patch with 50 to 300 U, considering how long you will wear it. Paina **Insuliiniopas**, jos tarvitset täyttöohjeet. Then tap the fill amount and select the amount you filled; **AAPS** uses it to show the insulin remaining.

### Connect the patch

1. Take the patch out of its blister and remove the needle cap.
1. Press the power button of the patch for more than one second. Napauta merkkiäänen jälkeen **Etsi patch**.
1. Kun löydetty patch on oikea, napauta **Vahvista**. Jos se ei ole oikea, napauta **Etsi uudelleen**.

### Safety check

Kun patch on yhdistetty, paina **Turvatarkistus**. The patch tests itself and primes. Check that a droplet of insulin has formed at the needle tip. Jos pisaraa ei näy, paina **Yritä uudelleen**. Kun tarkistus on valmis, paina **Seuraava**.

### Site and patch attachment

1. Select the site where you will wear the patch.
1. Clean the site thoroughly with an alcohol swab.
1. Remove the backing tape and attach the patch to your skin with the marked dot facing upward.
1. Paina **Seuraava**, kun patch on kiinnitetty.

### Insert the needle

1. Turn the safety cap in the direction of the arrow and remove it.
1. Press the applicator push button all the way down and hold it for 10 seconds. A beep sounds when the needle is inserted.
1. Irrota applicator-osa ja paina **Vahvista asetus**.

If the insertion fails, **AAPS** tells you how many attempts are left. Kun yrityksiä ei ole enää jäljellä, patch antaa **Neulan asetusvirhe** -hälytyksen, ja se on vaihdettava.

Insulin delivery starts as soon as the insertion is confirmed.

## Bolus messages

If the patch refuses a bolus, **AAPS** tells you why. For example *Bolus can't be delivered. Bolus available: 2.8 U* means the patch can deliver only that amount now.

If you stop a bolus and the patch does not confirm the stop, **AAPS** waits for the bolus to end and records the amount the patch reports. If a bolus was not recorded (for example because it was stopped while it was running), **AAPS** adds it from the patch total and asks you to check IOB before you try again.

## Suspending and resuming insulin delivery

Paina pumppunäkymässä **Keskeytä annostelu** ja valitse, kuinka pitkäksi ajaksi annostelu keskeytetään: 30 minuutista 4 tuntiin 30 minuutin askelin. Annostelu ei jatku itsestään: kun keskeytys päättyy, patch antaa **Aloita insuliini** -varoituksen. Paina pumppunäkymässä **Jatka annostelua** tai varoituksessa **Aloita insuliini** ja vahvista.

## Discarding a patch

Paina pumppunäkymässä **Hävitä patch** ja vahvista. Insulin delivery stops and the patch can no longer be used. Remove the patch from your body and activate a new one.

Kun kriittinen hälytys on pysäyttänyt patchin, hälytyksessä on sen sijaan vaihtoehto **Poista patch käytöstä**. Pressing it discards the patch the same way.

If the patch cannot be reached, you can still discard it. **AAPS** removes it and stops counting its temp basal and extended bolus, but the patch itself was not told to stop. **AAPS** warns you: *The patch could not be reached. It was removed from AAPS but not stopped, and it may still give insulin. Take it off.* Take the patch off your body straight away.

(carelevo-alarms-and-notifications)=

## Alarms and notifications

The patch reports three levels of events. All of them are shown as **AAPS** notifications.

### Critical alarms

Insulin delivery has stopped. Act now:

* **Insuliini vähissä**: jäljellä on alle 10 U. Deactivate the patch and change it.
* **Patch vanhentunut**: patchin käyttöikä on päättynyt. Deactivate the patch and change it.
* **Paristo vähissä**: hävitä patch ja vaihda se.
* **Liian korkea/matala lämpötila**: siirry sopivaan lämpötilaan, välille 40 ℉ – 99 ℉ (4,4 ℃ – 37,2 ℃).
* **Automaattinen sammutus**: patch pysähtyi, koska Auto-Off-varoitus jätettiin huomiotta. Käynnistä basaalin annostelu uudelleen painamalla **Aloita insuliini**.
* **Patchin kiinnityksen aikaraja ylittyi**, **Itsetestaus epäonnistui**, **Patchin virhe**, **Tukos** ja **Neulan asetusvirhe**: deaktivoi patch ja vaihda se.

### Alerts

Insulin delivery continues, but something needs your attention:

* **Insuliini vähissä**: säiliö on saavuttanut **Insuliini vähissä -ilmoituksen asetus** -kohdassa määritetyn määrän. Prepare to change the patch.
* **Patch vanhenee pian** ja **Patchin käyttöaika päättynyt**: vaihda patch.
* **Paristo vähissä**: valmistaudu vaihtamaan patch.
* **Liian korkea/matala lämpötila**: annostelu on keskeytetty, kunnes patch on taas välillä 40 ℉ – 99 ℉ (4,4 ℃ – 37,2 ℃).
* **Automaattinen sammutus**: napauta **OK**. If ignored, the alert escalates to a critical alarm and delivery stops.
* **Patchin käyttöönotto kesken**: viimeistele aktivointi napauttamalla **OK**.
* **Aloita insuliini**: asettamasi keskeytys on päättynyt. Jatka annostelua napauttamalla **Aloita insuliini**.
* **Kytke Bluetooth päälle** ja **BLE ei yhdistetty**: puhelin ei tavoita patchia. Turn Bluetooth on or check the patch connection.

### Notices

Vain tiedoksi: **Insuliini vähissä**, **Patchin käyttöajan ilmoitus** (**Patchin käyttöajan ilmoituksen asetus** -kohdassa määritetty aika on kulunut), **Patchin tarkistusilmoitus**, **Aikavyöhykkeen vaihto** ja **Tarkista verensokeri** (asetetun ajan kuluttua boluksesta).

The patch also reports when its own low glucose suspend (**LGS**) function starts or ends. **AAPS** does not use this function; the loop handles low glucose itself.

## Where to get help

Report problems with the CareLevo driver on the [AAPS GitHub issues page](https://github.com/nightscout/AndroidAPS/issues) or in the AAPS community channels, see [Where can I get help](../GettingHelp/WhereCanIGetHelp.md).
