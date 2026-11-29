# Omnipod DASH

These instructions are for configuring the **Omnipod DASH** generation pump **(NOT Omnipod Eros)**. The DASH driver is a well-established way to loop with Omnipod.

```{contents} Table of contents
:depth: 1
:local: true
```

## Omnipod DASH specifications

Key characteristics of the **Omnipod DASH** ('DASH'):

- The DASH pods are identified by a **blue needle cap** (the older EROS pod has a clear needle cap). The pods are otherwise identical in terms of physical dimensions.
- DASH does not require a BLE link/bridge device (NO RileyLink, OrangeLink, or EmaLink needed).
- The DASH's Bluetooth connection is used only when sending a command (e.g a Bolus), and disconnects right after issuing the command.
- **AAPS** will wait for pod's accessibility to send commands.
- On pod activation, **AAPS** will find and connect to a new DASH pod.
- Expected range from phone: 5-10 meters (YMMV).

(omnipod-dash-constraints)=

## Omnipod DASH known AAPS constraints/issues
- General advice is to run **AAPS** on Android 14 or 16. Android 15 has many reported [issues](https://github.com/nightscout/AndroidAPS/issues/3471) from the community. Jos kuitenkin käytät Android 15:tä, sinun on todennäköisesti otettava käyttöön **Bluetooth-sidonta** [DASH-asetusten](#omnipod-dash-advanced-settings) osiossa **Lisäasetukset**, jotta podien aktivointi ja käyttö onnistuu. Lisätietoja sidonta-asetuksista on sivulla [Vianmääritys (aloita tästä)](../GettingHelp/GeneralTroubleshooting.md).
- DST and timezone changes are not applied automatically. Kellonajan muutoksen jälkeen sinun on päivitettävä podi käsin: paina DASH-pumppunäkymässä **Päivitä** ja sitten **Aseta aika** (näkyy, kun podin ja puhelimen aikavyöhykkeet eroavat) tai tee **Profiilin vaihto** (katso [Omnipod Dash -aikavyöhykkeen vaihto](#timezone-traveling-with-pumps)).
- Dash only supports basal rate in 0.05 U/h steps. If you try to set Basal with 0.01 steps in your **AAPS profile**, AAPS will not give a warning even though the pod will round up the rate into 0.05 steps. Jos avaat DASH-pumppunäkymässä **Podin historia** -näkymän, siinä näkyy, että basaaliksi asetettiin 0,05. This also means the lowest basal rate allowed by the DASH in **AAPS** is 0.05U/h.
- The settings file contains the active Pod session. Export your settings after each Pod activation, and see [Export and import settings](#omnipod-dash-export-import) before importing settings.
- When setting a new basal profile, DASH will suspend delivery before setting the new basal **Profile**. Jos yhteys katkeaa tai tulee virhe, annostelu voi jäädä keskeytetyksi, kunnes **AAPS** asettaa basaaliprofiilin uudelleen (15 minuutin välein) tai jatkat annostelua käsin. See section [Resuming Insulin Delivery](#omnipod-dash-resuming-insulin-delivery) for details.
- If alerts are configured, and the pod is about to expire, the pod will keep beeping until alerts are silenced, see [Silencing Pod Alerts](#omnipod-dash-silencing-pod-alerts) for details.
- There are a number of known issues with Bluetooth which can cause pod activation problems. See [Bluetooth Troubleshooting](../GettingHelp/BluetoothTroubleshooting.md) for the known issue and solutions to these problems.

(hardware-software-requirements)=

(omnipod-dash-hardware-software-requirements)=
## Hardware and software requirements

- Omnipod DASH is identified by the blue needle cap.

![Omnipod Pod](../images/DASH_images/Omnipod_Pod.png)

- **A Compatible Android phone** with Bluetooth Low Energy (BLE) (see [Phones](../Getting-Started/Phones.md) for more info). In addition, the following information will help guide you on other key considerations around successfully activating and using the DASH on a compatible phone:
    -  The **AAPS** Omnipod Dash driver connects with the DASH Pod using Bluetooth.  
      **AAPS** will automatically establish a new Bluetooth connection to the Pod every time it needs to send a command (e.g a Bolus), after sending the command the Bluetooth connection is immediately disconnected.
       - **NOTE:**
         - The Bluetooth connection can be interrupted/disturbed by other Bluetooth devices linked to the phone that is running **AAPS**, like earbuds etc... Devices like this can cause connection errors or pod activation issues on some models of phones. It's a good idea to review the [tested hardware setups](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true) list for known working configurations when choosing the phone for an Omnipod DASH setup.
         - There are a number of known issues with Bluetooth which can cause pod activation problems (See [Troubleshooting](#omnipod-dash-troubleshooting) for advice on other Bluetooth issues) specifically the [Bluetooth related issues](#omnipod-dash-bluetooth-related-issues) section.
    - The phone must run **Android 12 or newer**, with **AAPS** built and installed using the [**Build APK**](../SettingUpAaps/BuildingAaps.md) instructions. Always run the latest released version.
- A supported [**Continuous Glucose Monitor (CGM)**](../Getting-Started/CompatiblesCgms.md)

The instructions below explain how to activate a new pod session using **AAPS**. You should wait for your current Pod to be close to expiry, as you will need to activate a new Pod with **AAPS**. Once a pod is de-activated it cannot be reused/re-activated, the de-activation is final.

## Before you begin

Ensure you have read and understand this whole guide, have read and understand the **Before You Begin** section, as well as  **[Omnipod and AAPS Constraints and Issues](#omnipod-dash-constraints)** to avoid running into a known problem.

### **SAFETY FIRST** - You **SHOULD NOT** try to connect **AAPS** to a pod for the first time without having access to all of the following:
1. Extra pods (3 or more spare)
2. Spare Insulin and MDI equipment
3. A working Omnipod PDM (In case **AAPS** fails)
4. Supported Phones are a must! (See [Hardware/Software Requirements](#hardware-software-requirements))
5. Correct version of AAPS built and installed

### Your Omnipod Dash PDM will become redundant after the AAPS Dash driver activates your pod.
- Before using **AAPS** you or your care giver would have had to manage the Pod using the Omnipod PDM (or in some regions a Phone app) to send commands to your DASH (e.g a Bolus).
- The DASH can only facilitate a single Bluetooth device (e.g PDM or Phone) connection to manage and send commands.
- The device that successfully activates the pod is the only device allowed to communicate with that Pod from that point forward. This means that once you activate a DASH with your Android phone using **AAPS**, **you will no longer be able to use your PDM with that pod!** For the time that Pod is active the **AAPS** Dash driver running on your Android phone is now the new PDM for your pod.
- **DO NOT Throw away your PDM!** It is recommended to keep it around as a backup and for emergencies, for instance when your phone gets lost or **AAPS** is not working correctly.

### Your pod **WILL NOT** stop delivering insulin when it is not connected to AAPS.
Default basal rates are programmed on the pod on activation as defined in the current active [**Profile**](../SettingUpAaps/YourAapsProfile.md).  
As long as **AAPS** is operational it will send basal rate adjustment commands that run for a maximum of 120 minutes.  
When for some reason the pod does not receive any new commands (for instance because communication was lost due to Pod ➜ phone distance) the pod will automatically fall back to default basal rates as defined in your [**Profile**](../SettingUpAaps/YourAapsProfile.md).

### AAPS Profile(s) do not support 30 minute basal rate time frames
If you are new to **AAPS** and are setting up your basal rate [**Profile**](../SettingUpAaps/YourAapsProfile.md) for the first time, please be aware that basal rates starting on a half-hour basis are not supported. For example, on your Omnipod PDM, if you have a basal rate of 1.1 units which starts at 09:30 and has a duration of 2 hours ending at 11:30, it is not possible replicate this exact Basal **Profile** in **AAPS**.  
You will need to change this 1.1 unit basal rate to a time range of either 9:00-11:00 or 10:00-12:00. Even though the DASH hardware itself supports the 30 minute basal rate **Profile** increments, **AAPS** does NOT support this feature.

### 0U/h Profile basal rates are NOT supported in AAPS
Vaikka DASH tukee nollabasaalia, **AAPS** käyttää automaattisten hoitojen määrittämiseen käyttäjän **profiilin** basaalitason kerrannaisia, joten se ei voi toimia nollabasaalilla.  
Tilapäisen nollabasaalin voi sen sijaan toteuttaa ”Irrota pumppu” -toiminnolla tai yhdistämällä toiminnot Poista loop käytöstä ja Tilapäinen basaali tai Keskeytä loop ja Tilapäinen basaali.  
**HUOM:** Pienin DASHin sallima basaalitaso **AAPS**:ssä on 0,05 U/h.

## Selecting Dash in AAPS

There are **two** ways to select the Omnipod DASH driver in **AAPS**:

### Option 1: New installations

Kun asennat **AAPS**:n ensimmäistä kertaa, **Ohjattu käyttöönotto** opastaa sinut **AAPS**:n tärkeimpien ominaisuuksien ja asennusvaatimusten läpi. Kun pääset **Pumppu**-vaiheeseen, valitse **Omnipod Dash**.

![Ohjatun käyttöönoton Pumppu-vaihe, jossa Omnipod Dash](../images/setup-wizard/Wizard-Pump-Omnipod.png)

Jos et ole vielä varma, voit valita nyt **Virtuaalipumppu** -pumpun ja valita **Omnipod Dash** myöhemmin **AAPS**:n käyttöönoton jälkeen (katso vaihtoehto 2).

(omnipod-dash-option-2-config-builder)=
### Vaihtoehto 2: Kokoonpano-näkymä

Olemassa olevassa asennuksessa voit valita **Omnipod Dash** -pumpun **Kokoonpano**-näkymästä:

1. Avaa päänäkymän vasemmasta yläkulmasta **valikko** (☰) ja valitse **Kokoonpano**.
2. Napauta **Pumppu** ja valitse **Omnipod Dash** -valintanappi (*"Pumppuintegraatio Omnipod Dash -pumpulle (uusi Bluetooth-malli, jossa on sininen neulansuojus)"*).

3. Once it is selected, the **Omnipod Dash** card shows two buttons:
   - **Asetukset** avaa [DASH-asetukset](#omnipod-dash-settings).
   - **Avaa lisäosa** avaa [DASH-pumppunäkymän](#omnipod-dash-tab).

   ![Omnipod Dash -lisäosa käytössä kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/dash_enabled.png)

### Verification of Omnipod Driver Selection

Tarkistaaksesi, että **Omnipod Dash** on valittu, avaa **Hallinta** (päänäkymän alareunan navigointi) ja napauta **Pumppu**. The DASH pump screen opens, as shown in the next section.

(omnipod-dash-tab)=

## The DASH pump screen

The DASH pump screen is where you manage your pods: activate and deactivate them, refresh the pod status, silence alerts and look at the pod history. Avaa se valitsemalla **Hallinta** > **Pumppu** tai painamalla **Avaa lisäosa** **Omnipod Dash** -kortissa kohdassa **Kokoonpano** > **Pumppu**.

This is the screen without an active pod:

![The DASH pump screen without an active pod](../images/v4/Pumps/dash_pump_screen.png)

And this is the screen with an active pod:

![The DASH pump screen with an active pod](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

Oikean yläkulman **Asetukset**-kuvake (ratas) avaa [DASH-asetukset](#omnipod-dash-settings).

***HUOM:** Jos pumppunäkymän kentässä näkyy (epävarma), päivitä podin tila painamalla **Päivitä**.*

### Fields

- **Bluetooth-osoite:** Podin Bluetooth-osoite.

- **Yhteyden laatu:** Kuinka luotettavasti **AAPS** saa yhteyden podiin, muodossa *onnistuneet yhteydet / kaikki yhteysyritykset :: onnistumisprosentti*, esimerkiksi `412/420 :: 98.10 %`. After more than 50 successful connections, the value turns yellow below 90 % and red below 70 %. A low value points to a Bluetooth problem (see [Bluetooth related issues](#omnipod-dash-bluetooth-related-issues)).

- **Annostelun tila:** Podin ilmoittama annostelutila raakamuodossa. This field is shown only in engineering mode builds.

- **Yksilöllinen tunnus:** Yksilöllinen tunnus, jonka **AAPS** antoi podille aktivoinnin aikana.

- **Eränumero (LOT):** Podin valmistuserän numero.

- **Järjestysnumero:** Podin järjestysnumero.

- **Laiteohjelmiston versio:** Podin laiteohjelmiston ja Bluetoothin versiot.

- **Podin aika:** Podin nykyinen kellonaika ja aikavyöhyke. The text turns red when the time zone of the pod is different from the time zone of the phone, and yellow when the pod time is more than 10 minutes off.

- **Podi vanhenee:** Päivämäärä ja kellonaika, jolloin podi vanhenee (72 tuntia aktivoinnin jälkeen). The text turns yellow in the last 4 hours before this time. It never turns red, because the pod keeps delivering insulin after it.

- **Podin ehdoton päättymisaika:** Podin lisäajan loppu (8 tuntia **Podi vanhenee** -hetken jälkeen, jolloin podin enimmäiskäyttöaika on 80 tuntia). Teksti muuttuu keltaiseksi, kun lisäaika alkaa (**Podi vanhenee** -hetkellä), ja punaiseksi viimeisten 4 tunnin aikana ennen lopullista päättymistä. During the grace period it also shows the time left, for example *(17m remaining)*. The pod stops delivering insulin at the hard end and must be changed.

  ![Podi vanhenee näkyy keltaisena ja Podin ehdoton päättymisaika punaisena, kun ehdottomaan päättymiseen on alle tunti](../images/v4/Pumps/dash_pump_screen_grace_period.png)

- **Podin tila:** podin tila on **Ei aktiivista podia**, **Käyttöönotto käynnissä**, **Käynnissä**, **Keskeytetty** tai podin vian jälkeen **ALARM**.

- **Viimeisin yhteys:** Kuinka kauan sitten **AAPS** viimeksi oli yhteydessä podiin.

  - *Hetki sitten* – alle 10 sekuntia sitten.

  - *Alle minuutti sitten* – 10–60 sekuntia sitten.

  - *XX minutes ago* - more than 1 minute ago (and *X hours and XX minutes ago* after an hour).

- **Viimeisin bolus:** Viimeisimmän podille lähetetyn boluksen määrä ja kuinka kauan sitten se annettiin. An unconfirmed bolus is marked (uncertain).

- **Perusbasaalitaso:** Basaali**profiilisi** nykyiselle kellonajalle ohjelmoitu basaalitaso.

- **Tilapäinen basaalitaso:** Parhaillaan käynnissä oleva tilapäinen basaali (TBR), sen alkamisaika ja kesto. This field is only shown while a TBR is running.

- **Säiliö:** Näyttää *Yli 50 U jäljellä*, kun säiliössä on jäljellä yli 50 yksikköä. Below 50 units, the exact amount is shown. The value turns red below 20 units.

- **Annosteltu yhteensä:** Säiliöstä annosteltu insuliinin kokonaismäärä. This includes the insulin used for priming.

- **Podin aktiiviset hälytykset:** Podissa parhaillaan aktiiviset hälytykset, esimerkiksi *Podi vanhenee pian* tai *Säiliö vähissä*.

- **Virheet:** Podin vika, jos podi on vikaantunut, punaisella muodossa *Podin vika:* ja sen perässä vikakoodi ja nimi, esimerkiksi *Podin vika: 020 ALARM_OCCLUDED*. Aiemmat virheet ja tarkemmat tiedot löydät [Podin historia](#omnipod-dash-view-pod-history) -näkymästä ja lokitiedostoista. See [Pod Failures](#omnipod-dash-pod-failures).

- **PDM-ilmoitus:** Näkyy vain podin vian jälkeen. Se näyttää vian samalla tavalla kuin Omnipod PDM -laite olisi sen näyttänyt: otsikon (esimerkiksi *Tukos havaittu*, *Tyhjä säiliö* tai *Podi vanhentunut*), mitä tapahtui (esimerkiksi *Insuliinin annostelu pysähtyi. Vaihda podi nyt.*) ja *Viite:*-koodin.

### Buttons

The buttons at the bottom of the pump screen change with the state of the pod. Only the buttons that make sense at that moment are shown.

- **Päivitä:** Kysyy podilta sen nykyisen tilan.
  - *Use it to update the pod status and to clear fields that show (uncertain).*
  - *See the [Troubleshooting](#omnipod-dash-troubleshooting) section below for more information.*

- **Hiljennä hälytykset:** Lopettaa podin hälytyspiippaukset (esimerkiksi podin vanhenemisesta tai säiliön vähäisestä insuliinista). Shown only while the pod has an active alert. See [Silencing Pod Alerts](#omnipod-dash-silencing-pod-alerts).

- **Jatka annostelua:** Jatkaa insuliinin annostelua keskeytetyssä podissa. Shown only when delivery is suspended. See [Resuming Insulin Delivery](#omnipod-dash-resuming-insulin-delivery).
  - ***Keskeytä**-painiketta ei ole. Jos haluat pysäyttää insuliinin annostelun hetkeksi, valitse **Irrota pumppu** päänäkymän [loop-kuvakkeesta](#AapsScreens-loop-status): katso [Pumpun irrottaminen](#pumps-cannulas-disconnecting).*

- **Aseta aika:** Päivittää podin puhelimesi aikavyöhykkeeseen lähettämällä basaali**profiilisi** uudelleen. Shown only when the time zone of the pod differs from the time zone of your phone.

- [**Aktivoi podi**](#omnipod-dash-activate-pod): Täyttää ja aktivoi uuden podin. Shown when no pod is active.

- [**Deaktivoi podi**](#omnipod-dash-deactivate-pod): Deaktivoi aktiivisen podin. Shown as soon as a pod is paired with **AAPS**, also when an activation stopped part-way (for example because the pod failed during activation). **AAPS** asks you to confirm before it deactivates the pod.

- **Soita testiääni:** Saa podin soittamaan yhden testipiippauksen.

- [**Podin historia**](#omnipod-dash-view-pod-history): Näyttää aktiivisen podin toimintahistorian.

- **Hävitä podi:** Poistaa keskeneräisen podin **AAPS**:stä. Shown only when a pod activation stopped part-way. **AAPS** asks you to confirm. Hävittämisen jälkeen **AAPS** ei voi enää olla yhteydessä kyseiseen podiin: irrota se kehostasi.

(omnipod-dash-activate-pod)=

## Activate Pod

1. Avaa DASH-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Aktivoi podi**. The activation wizard opens.

   ![Activate_Pod_2](../images/DASH_images/Activate_Pod/Activate_Pod_2.png)

   Jos et ole koskaan aiemmin aktivoinut **profiilia** **AAPS**:ssä, ohjattu toiminto näyttää ensin **Profiili vaaditaan** -vaiheen: valitse profiili, joka otetaan käyttöön aktivoinnissa, ja jatka.

2. Näkyviin tulee **Täytä podi** -vaihe. Fill a new pod with enough insulin for 3 days, **at least 80 units**. Listen for two beeps from the pod: they mean the minimum amount of 80 units has been filled. Empty the fill syringe completely, even after hearing the two beeps. Do not remove the pod's needle cap yet.

   ***NOTE:** When you calculate the amount of insulin you need for 3 days, remember that priming the pod uses about 3-10 units.*

   ![Activate_Pod_3](../images/DASH_images/Activate_Pod/Activate_Pod_3.png)

   ![Activate_Pod_4](../images/DASH_images/Activate_Pod/Activate_Pod_4.jpg)

   Varmista, että uusi podi ja **AAPS**:ää käyttävä puhelin ovat lähellä toisiaan, ja paina **Seuraava**.

3. Jos käytät **AAPS**:ssä useampaa kuin yhtä insuliinia, näkyviin tulee **Valitse insuliini** -vaihe. Siinä näkyy **Nyt käytössä** -insuliini (tällä hetkellä aktiivinen). Jos täytit podin eri insuliinilla, paina **Vaihda** ja valitse se. **AAPS** tekee tällä insuliinilla **Profiilin vaihto** -toiminnon, kun aktivointi on valmis. Paina **Seuraava**.

   ![Valitse insuliini -vaihe](../images/v4/Pumps/dash_wizard_select_insulin.png)

4. **Alusta podi** -vaiheessa **AAPS** yhdistää uuden podin pariksi ja täyttää sen. You hear a click followed by a series of ticking sounds as the pod primes itself. Kun tämä on onnistunut, **Seuraava**-painike tulee näkyviin. Paina **Seuraava**.

   ![Activate_Pod_5](../images/DASH_images/Activate_Pod/Activate_Pod_5.jpg)    ![Activate_Pod_6](../images/DASH_images/Activate_Pod/Activate_Pod_6.jpg)

   ***HUOM**: Jos näkyviin tulee virheilmoitus, kuten _Haku epäonnistui_ tai _'Could not find an available pod for activation'_ (näin voi käydä), älä hätäile. Paina **Yritä uudelleen**. In most cases the activation then continues successfully.*

   ![Activate_Pod_3](../images/DASH_images/Activate_pod_error.png)

   Jos podi on vikaantunut (esimerkiksi koska sen aktivointiaika ylittyi), **Yritä uudelleen**-painikkeen sijaan näkyy **Deaktivoi podi**. Use it and start again with a new pod.

   Jos painat **Peruuta** ennen kuin aktivointi on valmis, **AAPS** pyytää sinua vahvistamaan, että haluat poistua. Paina **OK** poistuaksesi ohjatusta toiminnosta tai **Peruuta** jäädäksesi.

   ![The Exit confirmation](../images/v4/Pumps/dash_wizard_exit_confirm.png)

5. Jos hallitset pumpun pistokohtien kiertoa **AAPS**:ssä (**Hallitse pumpun pistokohtien kiertoa** [Site Rotation](#Aapsscreens-site-rotation) -asetuksissa), näkyviin tulee **Pistokohdan sijainti** -vaihe. Valitse kehokaaviosta kohta, johon aiot kiinnittää podin, ja paina **Seuraava** tai paina **Ohita**.

   ![Pistokohdan sijainti -vaihe](../images/v4/Pumps/dash_wizard_site_location.png)

6. Valmistele seuraavaksi pistokohta uutta podia varten. Wash your hands to avoid any risk of infection. Puhdista pistokohta saippualla ja vedellä tai alkoholipyyhkeellä ja anna ihon kuivua kokonaan ilmassa ennen kuin jatkat. If the adhesive irritates your skin, consider using a barrier wipe or barrier spray.

   Poista **Kiinnitä podi** -vaiheessa podin sininen muovinen neulansuojus. Jos kanyyli tai jokin muu osa työntyy ulos podista tai podi näyttää epätavalliselta, **LOPETA**: paina **Peruuta** ja aloita alusta uudella podilla. If everything looks **OK**, take off the white paper backing from the adhesive and stick the pod to the chosen site on your body.

   Kun olet valmis, paina **Seuraava**.

   ![Activate_Pod_8](../images/DASH_images/Activate_Pod/Activate_Pod_8.jpg)

7. Näkyviin tulee vahvistusikkuna: *Kun painat OK, kanyyli asetetaan.* **Paina OK VAIN, jos olet valmis kanyylin asettamiseen!**

   ![Activate_Pod_9](../images/DASH_images/Activate_Pod/Activate_Pod_9.jpg)

8. **Aseta kanyyli** -vaiheessa **AAPS** asettaa basaaliaikataulusi ja podi asettaa kanyylin. This can take some time (1-2 minutes maximum). **Be patient!**

   ***NOTE:** It is good practice to pinch the skin near the cannula insertion point before the cannula is inserted. This helps the needle go in smoothly and lowers your chance of occlusions (blockages).*

   ![Activate_Pod_10](../images/DASH_images/Activate_Pod/Activate_Pod_10.png)    ![Activate_Pod_11](../images/DASH_images/Activate_Pod/Activate_Pod_11.jpg)

9. Kun kanyyli on asetettu onnistuneesti, **Seuraava**-painike tulee näkyviin. Paina **Seuraava**.

   ![Activate_Pod_12](../images/DASH_images/Activate_Pod/Activate_Pod_12.jpg)

10. Näkyviin tulee **Podi aktivoitu** -vaihe. Check that the cannula has been inserted correctly, and change the pod if you think it has not.

    Paina **Valmis**.

    Congratulations! You have now started a new pod session.

    ![Activate_Pod_13](../images/DASH_images/Activate_Pod/Activate_Pod_13.jpg)

11. You are back on the DASH pump screen. It now shows the information of your active pod, including the current basal rate, reservoir level, insulin delivered, pod errors and alerts. **Aktivoi podi** korvautuu painikkeella **Deaktivoi podi**: et voi aktivoida toista podia deaktivoimatta ensin aktiivista podia.

    ***NOTE:** For more details on the information shown, see [The DASH pump screen](#omnipod-dash-tab).*

    ![Activate_Pod_15](../images/DASH_images/Activate_Pod/Activate_Pod_15.jpg)

    ***NOTE:** It is good practice to export your settings AFTER activating the pod. Export your settings after each pod change and once a month. Kopioi viety asetustiedosto pilvitallennukseen (esimerkiksi Google Driveen) tai muualle kuin puhelimeesi siltä varalta, että puhelin katoaa (katso [**Asetusten vienti**](../Maintenance/ExportImportSettings.md)).*

Jos aiempi aktivointi keskeytyi podin täytön jälkeen, **Aktivoi podi** -painike jatkaa **Kiinnitä podi** -vaiheesta.

(omnipod-dash-deactivate-pod)=

## Deactivate Pod

Under normal circumstances, a pod lasts three days (72 hours), plus a grace period of 8 hours after the pod expiry warning: 80 hours in total.

To deactivate a pod (either because it expired or because it failed):

1. Avaa DASH-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Deaktivoi podi**.

   ![Deaktivoi podi -painike DASH-pumppunäkymässä](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

2. Paina **Deaktivoi podi** -vaiheessa **Seuraava**. Ikkunassa kysytään *Deaktivoitua podia ei voi käyttää uudelleen. Deaktivoidaanko tämä podi nyt?* Paina **OK** aloittaaksesi podin deaktivoinnin tai **Peruuta** säilyttääksesi sen. Deactivation suspends all insulin delivery and cannot be undone.

   ![Deactivate_Pod_3](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_3.jpg)

   ![Vahvistus ennen podin deaktivointia](../images/v4/Pumps/dash_deactivate_confirm.png)

3. **Deaktivoidaan podia** -vaihe näkyy, kun **AAPS** deaktivoi podia. The pod beeps to confirm that deactivation was successful.

   ![Deactivate_Pod_4](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_4.jpg)

   ```{admonition} Older screenshot
   :class: note
   The screenshot above is from an earlier **AAPS** version. In **AAPS** 4 the wizard shows its progress as a row of dots at the top instead of a progress bar.
   ```

   Kun deaktivointi on onnistunut, **Seuraava**-painike tulee näkyviin. Paina **Seuraava**.

   ![Deactivate_Pod_5](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_5.jpg)

   Jos deaktivointi epäonnistuu, näkyviin tulee virheilmoitus ja **Hävitä podi** -painike. Lue alla oleva osio [Podin hävittäminen](#omnipod-dash-discard-pod) ennen kuin käytät sitä. Voit myös painaa **Peruuta** ja yrittää **Deaktivoi podi** -toimintoa myöhemmin uudelleen.

4. Näkyviin tulee **Podi deaktivoitu** -vaihe. Irrota podi kehostasi ja paina **Valmis**.

   ![Deactivate_Pod_6](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_6.jpg)

5. You are back on the DASH pump screen. Tarkista, että **Podin tila** -kentässä näkyy **Ei aktiivista podia** ja että **Aktivoi podi** -painike näkyy taas.

   ![DASH-pumppunäkymä, jossa näkyy Ei aktiivista podia](../images/DASH_images/Enable_Dash/Enable_Dash_4.jpg)

(omnipod-dash-discard-pod)=

### Podin hävittäminen

Hävitä podi vain, jos kaikki yhteysyritykset siihen epäonnistuvat jatkuvasti. Jos **AAPS** saa vielä yhteyden podiin, käytä sen sijaan **Deaktivoi podi** -toimintoa.

- **AAPS** pyytää sinua vahvistamaan ennen kuin se hävittää podin.
- After that, **AAPS** can no longer communicate with that pod.
- **Insulin delivery has NOT been suspended**, because the pod was not deactivated properly. **Remove the pod from your body!**
- **Podi hävitetty** -vaihe vahvistaa, että podin tilatiedot on hävitetty. Paina **Valmis**. You can now activate a new pod.

(omnipod-dash-silencing-pod-alerts)=

## Silencing Pod Alerts

This section explains how to stop the pod beeps when the pod approaches the end of its life. Piippausten alkamisaika riippuu **Hälytykset**-asetuksista (katso [DASH-asetukset](#omnipod-dash-settings)):

- **Muistutus tuntia ennen vanhenemista (72 tuntia):** kuinka monta tuntia ennen 72 tunnin vanhenemista podi alkaa piipata.
- **Hälytys tuntia ennen sammumista (80 tuntia):** kuinka monta tuntia ennen 80 tunnin sammumista podi piippaa uudelleen.

The maximum life of a pod is 80 hours (3 days 8 hours). However, the pod manufacturer recommends not going beyond 72 hours (3 days).

***HUOM**: **Hiljennä hälytykset** -painike näkyy DASH-pumppunäkymässä vain, kun podissa on aktiivinen hälytys, esimerkiksi podin vanheneminen tai säiliö lähes tyhjä. Jos **Hiljennä hälytykset** -painike ei näy, mutta kuulet podin piippaavan, paina **Päivitä**.*

1. When the reminder time is reached, the pod beeps to tell you that it will expire soon and that you need to change it. DASH-pumppunäkymän **Podi vanhenee (1)** -kentässä näkyy tarkka aika, jolloin podi vanhenee (72 tuntia aktivoinnin jälkeen). The text turns yellow 4 hours before this time. Sen jälkeen **Podin ehdoton päättymisaika** muuttuu keltaiseksi ja näyttää jäljellä olevan ajan siihen, kun podi lopettaa insuliinin annostelun. **Podin aktiiviset hälytykset (2)** -kentässä näkyy **Podi vanhenee pian**, ja **Hiljennä hälytykset (3)** -painike tulee näkyviin.

   ![ACK_alerts_1](../images/DASH_images/ACK_Alerts/ACK_ALERTS_1.png)

2. Paina **Hiljennä hälytykset**. **AAPS** sends the command to the pod to stop the expiry beeps.

   ![ACK_alerts_2](../images/DASH_images/ACK_Alerts/ACK_ALERTS_2.png)

   ```{admonition} Older screenshot
   :class: note
   The screenshot above is from an earlier **AAPS** version, where this screen was the **DASH** tab. **AAPS** 4:ssä **Hiljennä hälytykset** -painike on DASH-pumppunäkymässä (**Hallinta** > **Pumppu**).
   ```

3. Kun hälytykset on vaiennettu, hälytys ei enää näy **Podin aktiiviset hälytykset** -kentässä, **Hiljennä hälytykset** -painike katoaa ja podi lopettaa vanhenemispiippaukset.

   ![ACK_alerts_3](../images/DASH_images/ACK_Alerts/ACK_ALERTS_3.png)

   ```{admonition} Older screenshot
   :class: note
   The screenshot above is from an earlier **AAPS** version, which showed a confirmation dialog. **AAPS** 4:ssä tarkistat tuloksen DASH-pumppunäkymästä: hälytys on poistunut **Podin aktiiviset hälytykset** -kentästä.
   ```

   Jos komento epäonnistuu, **AAPS** näyttää varoitusikkunan, joka alkaa tekstillä *Hälytysten hiljentäminen epäonnistui*. Paina **Päivitä** ja yritä uudelleen.

The low reservoir alert works the same way. Kun podissa jäljellä oleva insuliini laskee **Hälytykset**-asetuksissa määritettyyn **Yksiköiden määrä** -määrään, podi piippaa. **Säiliö**-kentässä näkyy jäljellä oleva määrä, **Podin aktiiviset hälytykset** -kentässä näkyy **Säiliö vähissä**, ja **Hiljennä hälytykset** -painike tulee näkyviin. Lopeta piippaukset painamalla **Hiljennä hälytykset** ja suunnittele seuraava podin vaihto.

![DASH-pumppunäkymä, jossa on Säiliö vähissä -hälytys](../images/v4/Pumps/dash_low_reservoir_alert.png)

(omnipod-dash-view-pod-history)=

## View Pod History

This section explains how to look at the history of your active pod and filter it by type of action. The pod history shows the commands sent to your active pod and their results during its three-day (72 - 80 hours) life.

It is useful to check the boluses, TBRs and basal commands that were sent to the pod. The other categories help with troubleshooting and show the order of events that led up to a failure.

**NOTE:** **Only the last command can be uncertain**. New commands *are not sent* until the **last 'uncertain' command becomes 'confirmed' or 'denied'**. ”Korjaa” epävarma komento painamalla DASH-pumppunäkymässä **Päivitä**.

1. Avaa DASH-pumppunäkymä ja paina **Podin historia**.

   ![Pod_history_2](../images/DASH_images/Pod_History/Pod_history_2.jpg)

   ```{admonition} Older screenshot
   :class: note
   The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä **Podin historia** on painike suoraan DASH-pumppunäkymässä eikä **Pod Management** -valikossa.
   ```

2. **Podin historia** -näkymä avautuu, ja **Kaikki**-suodatin on valittuna. It lists every command with its time and result, newest first, grouped by day. Näytä vain yksi komentotyyppi yläreunan suodatinpainikkeilla (esimerkiksi **Bolukset** tai **Basaalit**). Press the back arrow to return to the DASH pump screen.

   ![Podin historian suodatinpainikkeet](../images/DASH_images/Pod_History/Pod_history_3.jpg) ![Podin historialuettelo, jossa on TBR:iä, SMB ja basaalikorjaus](../images/v4/Pumps/dash_pod_history_list.png)

   Bolusten kohdalla määrän perässä näkyy bolustyyppi, jos kyseessä ei ole tavallinen bolus, esimerkiksi *0.05 U (SMB)* tai *0.05 U (Basaalikorjaus)*. A basal correction is a very small bolus (one pod pulse, 0.05 U) that the driver sends by itself; you did not request it.

   ```{admonition} Why basal corrections happen
   :class: note
   The pod delivers basal insulin in pulses of 0.05 U, timed by an internal clock. Each time the basal rate changes (for example when the loop sets a new **TBR**), the pod restarts this clock, and the pulse it was counting towards is lost. Because the loop changes the basal rate often, especially overnight, the pod can end up delivering less basal insulin than expected.

   **AAPS** compares the basal insulin the pod reports as delivered with what it should have delivered. When the shortfall reaches half a pulse or more, the driver delivers one extra pulse as a basal correction, so you still get the basal insulin your profile and the loop asked for. No correction is sent while the pod is suspended, or while a zero **TBR** is running.
   ```

(omnipod-dash-settings)=

## Dash Settings

There are two ways to open the Dash driver settings:

- Paina [DASH-pumppunäkymän](#omnipod-dash-tab) oikean yläkulman **Asetukset**-kuvaketta (ratas).
- Avaa päänäkymän vasemmasta yläkulmasta **valikko** (☰) ja valitse **Kokoonpano** > **Pumppu**. Paina **Omnipod Dash** -kortissa **Asetukset**.

Asetukset on ryhmitelty neljään avattavaan osioon: **Vahvistusäänimerkit**, **Hälytykset**, **Ilmoitukset** ja **Lisäasetukset**. Tap a section to open it:

![The Dash settings](../images/v4/Pumps/dash_settings.png)

Most settings are on/off switches.

### Vahvistusäänimerkit

![Dash_settings_4](../images/DASH_images/Dash_settings/Dash_settings_4.jpg)

Confirmation beeps from the pod for bolus, basal, SMB and TBR delivery and changes.

**Bolusäänimerkit käytössä:** Podi piippaa, kun bolus annostellaan. On by default.

**Basaaliäänimerkit käytössä:** Podi piippaa, kun uusi basaalitaso asetetaan tai kun aktiivinen basaalitaso perutaan tai sitä muutetaan. Off by default.

**SMB-äänimerkit käytössä:** Podi piippaa, kun SMB annostellaan. On by default.

**TBR-äänimerkit käytössä:** Podi piippaa, kun TBR asetetaan tai perutaan. Off by default.

### Alerts

![Dash_settings_5](../images/DASH_images/Dash_settings/Dash_settings_5.jpg)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä nämä asetukset ovat avattavassa **Hälytykset**-osiossa.
```

Pod alerts for pod expiry, shutdown and low reservoir. When you change these settings while a pod is active, **AAPS** sends the new alert settings to the pod.

***NOTE:** An **AAPS** notification is ALWAYS shown for any alert once **AAPS** has communicated with the pod after the alert was triggered. Dismissing the notification does NOT stop the pod alert. Lopeta hälytys avaamalla DASH-pumppunäkymä ja painamalla **Hiljennä hälytykset**.*

**Vanhenemismuistutus käytössä:** Kun tämä on päällä, podi piippaa, kun muistutusaika koittaa. On by default.

**Muistutus tuntia ennen vanhenemista (72 tuntia):** Kuinka monta tuntia ennen podin 72 tunnin vanhenemista muistutus alkaa (1–24 tuntia; oletus 4).

**Vanhenemishälytys käytössä:** Kun tämä on päällä, podi piippaa, kun hälytysaika koittaa, ja uudelleen 1 tunti ennen sammumista. On by default.

**Hälytys tuntia ennen sammumista (80 tuntia):** Kuinka monta tuntia ennen podin 80 tunnin sammumista hälytys alkaa (1–8 tuntia; oletus 8).

**Säiliö vähissä -hälytys käytössä:** Podi hälyttää, kun säiliössä jäljellä oleva insuliini laskee **Yksiköiden määrä** -asetuksen arvoon. On by default.

**Yksiköiden määrä:** Yksikkömäärä, jossa säiliö lähes tyhjä -hälytys laukeaa (5–50 yksikköä; oletus 20).

### Notifications

![Dash_settings_6](../images/DASH_images/Dash_settings/Dash_settings_6.jpg)

Choose whether **AAPS** plays a sound with its notifications when it is uncertain whether a TBR, SMB or bolus was delivered, and when delivery is suspended.

***NOTE:** These are phone notifications only; the pod itself does not beep.*

**Ääni epävarmoille TBR-ilmoituksille käytössä:** Soittaa äänen ilmoituksen yhteydessä, kun **AAPS** ei ole varma, asetettiinko TBR.

**Ääni epävarmoille SMB-ilmoituksille käytössä:** Soittaa äänen ilmoituksen yhteydessä, kun **AAPS** ei ole varma, annosteltiinko SMB.

**Ääni epävarmoille bolusilmoituksille käytössä:** Soittaa äänen ilmoituksen yhteydessä, kun **AAPS** ei ole varma, annosteltiinko bolus.

**Ääni annostelun keskeytyksen ilmoituksessa käytössä:** Soittaa äänen ilmoituksen yhteydessä, kun insuliinin annostelu on keskeytetty.

(omnipod-dash-advanced-settings)=

### Lisäasetukset

![Lisäasetukset-osio](../images/v4/Pumps/dash_settings_advanced.png)

**Bluetooth-sidonta:** Sitoo (bonding) podin puhelimeen Bluetoothin kautta. Try it only if the pod cannot keep a stable connection, for example on Android 15 (see [Omnipod DASH known AAPS constraints/issues](#omnipod-dash-constraints)). When it is on, the phone shows pairing requests that you must accept. Leave it off if the pod connects fine. It has no effect below Android 15. Off by default.

## Insulin and cannula age

The [status row](#screens-sensor-level-battery) on the main screen shows the age of your insulin and cannula. Omnipodissa nämä toimivat hieman eri tavalla kuin letkullisissa pumpuissa: kanyylin rivin nimi on **Patch-pumppu**.

**AAPS** records a cannula change and an insulin change automatically each time you activate a pod. Tämä nollaa **Patch-pumppu**- ja **Insuliini**-iät jokaisen podin vaihdon jälkeen. Sinun ei tarvitse kirjata niitä itse **Esitäyttö/täyttö**-toiminnolla. This is because the pod inserts the cannula directly into the skin where it is attached: Omnipod does not use a tube.

**Pumpun paristo** -ikää ei ilmoiteta: paristo ja insuliinisäiliö ovat sisäänrakennettuja jokaiseen podiin, ja paristo kestää aina pidempään kuin itse podi (enintään 80 tuntia).

![Laajennettu tilapaneeli Omnipod DASHin kanssa: Patch-pumppu- ja Insuliini-iät, ei Pumpun paristo -riviä](../images/v4/Pumps/dash_status_panel.png)

### Level

**Insulin Level**

The insulin level shown is the amount reported by the pod. However, the pod only reports the actual reservoir level when it is below 50 units. Siihen asti näytetään *Yli 50 U jäljellä*. The amount reported is not exact: when the pod reports 'empty', in most cases the reservoir still has a few units of insulin left.

The DASH pump screen shows the level as follows:

  * **Over 50 U left** - The pod reports more than 50 units in the reservoir.
  * **Below 50 units** - The exact amount of insulin left in the reservoir, as reported by the pod.

Additional note:
  * **SMS** - Returns the value, or 50+U when over 50 units, in SMS responses.
  * **Nightscout** - Uploads a value of 50 when over 50 units to Nightscout (version 14.07 and older). Newer versions report a value of 50+ when over 50 units.

(omnipod-dash-troubleshooting)=

## Troubleshooting

This section covers common known issues and solutions for Omnipod DASH use with AAPS. There is also [General Troubleshooting](../GettingHelp/GeneralTroubleshooting.md) section in the documentation that should be reviewed as it covers relevant topics for some Pod issues too.

---

(omnipod-dash-bluetooth-related-issues)=

## Bluetooth related issues

For known issues with Bluetooth connections, dropouts of pump/pods, or activation and connection issues [Bluetooth Troubleshooting](../GettingHelp/BluetoothTroubleshooting.md)

---

(omnipod-dash-delivery-suspended)=

### Delivery suspended

  - DASH-pumppunäkymässä ei ole **Keskeytä**-painiketta. Jos haluat pysäyttää insuliinin annostelun hetkeksi, paina päänäkymän [loop-kuvaketta](#AapsScreens-loop-status) ja valitse **Irrota pumppu** ja tarvitsemasi kesto. **AAPS** asettaa podiin nolla-**TBR**:n ja pitää **IOB**:n oikeana. Katso [Pumpun irrottaminen](#pumps-cannulas-disconnecting).
  - **Profiilin vaihto** -toiminnon aikana DASHin täytyy keskeyttää annostelu ennen uuden basaali**profiilin** asettamista. If communication fails between the two commands, then delivery can stay suspended. When this happens:
     - There will be no insulin delivery, that includes Basal, SMB, Manual bolusing etc.
     - There might be notification that one of the commands is unconfirmed: this depends on when the failure happened.
     - **AAPS** will try to set the new basal profile every 15 minutes.
     - **AAPS** will show a notification informing that the delivery is suspended every 15 minutes, if the delivery is still suspended (resume delivery failed).
     - DASH-pumppunäkymässä näkyy [**Jatka annostelua**](#omnipod-dash-resuming-insulin-delivery) -painike, jos haluat jatkaa annostelua käsin.
     - If **AAPS** fails to resume delivery on its own (this happens if the pod is unreachable, sound is muted, etc), the pod will start beeping 4 times every minute for 3 minutes, then repeated every 15 minutes if delivery is still suspended for more than 20 minutes.
  - Jos komentoja ei ole vahvistettu, vahvista tai hylkää ne painamalla DASH-pumppunäkymässä **Päivitä**.

*****NOTE:** When you hear beeps from the pod, do not assume that delivery will continue without checking the phone, delivery might stay suspended, ***so you need to check !******

(omnipod-dash-resuming-insulin-delivery)=

#### Resuming Insulin Delivery

When insulin delivery is suspended, you need to tell the pod to resume insulin delivery. When the command has been processed successfully, the pod delivers insulin again using the basal rate for the current time from your active basal **Profile**. The pod again accepts commands for bolus, **TBR** and **SMB**.

1. Avaa DASH-pumppunäkymä ja tarkista, että **Podin tila** -kentässä näkyy **Keskeytetty**. Paina **Jatka annostelua**, niin podi jatkaa normaalia insuliinin annostelua.

   ![Resume_1](../images/DASH_images/Resume/Resume_1.jpg)

2. Kun komento onnistui, **Podin tila** -kentässä näkyy **Käynnissä** ja **Jatka annostelua** -painike katoaa.

   Jos komento epäonnistuu, **AAPS** näyttää varoitusikkunan, joka alkaa tekstillä *Annostelun jatkaminen epäonnistui*. Paina **Päivitä** ja yritä uudelleen.

   ![Annostelun jatkaminen epäonnistui -varoitus](../images/v4/Pumps/dash_resume_failed.png)

---
(omnipod-dash-pod-failures)=

### Pod Failures

- Pods fail occasionally due to a variety of issues, including hardware issues with the Pod itself.
- It is best practice not to raise support / replacement cases with Insulet, since AAPS is not an approved method of using the Pods.
- A list of fault codes can be [**found here**](https://github.com/openaps/openomni/wiki/Fault-event-codes) to help determine the cause.

When a pod fails, it stops delivering insulin and beeps continuously. **AAPS** näyttää päänäkymässä ilmoituksen, jossa on vikakoodi ja nimi sekä *Viite:*-koodi, esimerkiksi *Podin vika: 020 ALARM_OCCLUDED*. Sulje ilmoitus painamalla **Hylkää**. This does not stop the pod beeping.

![A pod fault notification](../images/v4/Pumps/dash_pod_fault_notification.png)

DASH-pumppunäkymässä **Podin tila** -kentässä näkyy **ALARM**, **Virheet**-kentässä näkyy podin vika, ja **PDM-ilmoitus** -kenttä selittää sen, esimerkiksi *Tukos havaittu. Insuliinin annostelu pysähtyi. Vaihda podi nyt. Tarkista verensokerisi*.

![The DASH pump screen after a pod fault](../images/v4/Pumps/dash_pump_screen_pod_fault.png)

A failed pod cannot be used again. Check your blood glucose, then [deactivate the pod](#omnipod-dash-deactivate-pod) and activate a new one.

---
### Preventing error 49 pod failures

This failure is related to an incorrect pod state for a command or an error during an insulin delivery command. This is when the driver and Pod disagree on the actual state. The Pod (out of a built-in safety measure) then reacts with an unrecoverable error code 49 (0x31) ending up with what is know as a “screamer”: the long irritating beep that can only be stopped by punching a hole at the appropriate location at the back of the Pod. The exact origin of a “49 pod failure” often is hard to trace. It can happen, for example, after application crashes, when running a development version or after a re-installation.

---

### Pumppu ei ole tavoitettavissa -hälytykset

Kun podiin ei saada yhteyttä ennalta määritetyn ajan kuluessa, näytetään ”Pumppu ei ole tavoitettavissa” -hälytys. ”Pumppu ei ole tavoitettavissa” -hälytykset voi määrittää painamalla päänäkymän oikean yläkulman **Asetukset**-kuvaketta (ratas) ja valitsemalla sitten **Paikalliset hälytykset** ➜ **Pumpun yhteyskatkon raja**. Recommended value is alerting after **120** minutes.

---
(omnipod-dash-export-import)=
### Export and import settings

Kun viet **AAPS**:n asetukset, voit palauttaa kaikki asetuksesi ja tehtäväsi esimerkiksi **AAPS**:n uudelleenasennuksen jälkeen tai uudessa puhelimessa. **Export your settings right after each Pod activation** and copy the file to a safe place off your phone (for example Google Drive), so the active Pod can be restored too. See [Creating and restoring back-ups](#ExportImportSettings-Settings-Export).

```{admonition} Importing settings can end your active Pod
:class: warning
Puhelimessa, joka jo ohjaa podia, jätä **Korvaa myös pumpun asetukset** valitsematta: podin käyttöjakso säilyy, ja vain muut asetukset tuodaan. Tick it only on a new phone, with a file exported during the Pod you are wearing now. See [Tubeless pumps](#ExportImportSettings-tubeless-pumps).
```

If the imported settings contain a Pod that is no longer active, see the next section.

---
### Importing settings that contain Pod state from an inactive Pod

When importing settings containing data for a Pod that is no longer active, AAPS will try to connect with it, which will obviously fail. You cannot activate a new Pod in this situation.

To remove the old pod session:
1. Paina DASH-pumppunäkymässä **Deaktivoi podi**. The deactivation will most likely fail.
2. Kun se epäonnistuu, paina **Hävitä podi** ja vahvista (katso [Podin hävittäminen](#omnipod-dash-discard-pod)).
3. Once the old pod is removed, you can activate a new pod.

### Generic error: java.lang.IllegalStateException: Trying to set a Bluetooth Address to ***, but it is already set to ***.

If you receive this error when attempting to Initialize a new pod **AAPS** fails as it still has settings for an old pod stored in configuration.

![omnipod_address_in_use](../images/DASH_images/Errors/omnipod_address_in_use.png)

This can happen if you restore from a backup, or a pod deactivation fails.

Ratkaise tilanne painamalla **Peruuta** ja poistumalla aktivoinnista. Paina DASH-pumppunäkymässä **Hävitä podi**, jos se näkyy. Muussa tapauksessa paina **Deaktivoi podi**, ja kun deaktivointi epäonnistuu, paina **Hävitä podi** (katso [Podin hävittäminen](#omnipod-dash-discard-pod)).

You should now be able to Activate a new pod.

---
### Reinstalling AAPS

Kun poistat **AAPS**:n asennuksen, menetät kaikki asetuksesi, tehtäväsi ja nykyisen podin käyttöjakson. **To restore them make sure you have a recent exported settings file available!**

When on an active Pod, use an export made during the current Pod session (see [Export and import settings](#omnipod-dash-export-import)).

1. Export your settings and store a copy in a safe place (e.g Google Drive).
2. Uninstall **AAPS** and restart your phone.
3. Install the new version of **AAPS**.
4. Import your settings.
5. Verify all preferences (optionally import settings again).
6. Activate a new pod.
7. When done: Export current settings.

---
### Updating AAPS to a newer version

In most cases there is no need to uninstall. You can do an “in-place” install by starting the installation for the new version. This is also possible when on an active Pod session.

1. Export your settings.
2. Install the new **AAPS** version.
3. Verify the installation was successful
4. RESUME the Pod or activate a new pod.
5. When done: Export current settings.

---
### Omnipod driver alerts

Omnipod Dash -ajuri näyttää **päänäkymässä** erilaisia omia hälytyksiään. Useimmat niistä ovat tiedotteita, jotka voi sulkea, mutta osa vaatii käyttäjältä toimenpiteitä hälytyksen syyn ratkaisemiseksi.

A summary of the main alerts that you may encounter is listed below:

- *Podin vika: XXX NAME* ja sen perässä *Viite: ...*: podi on vikaantunut ja lopettanut insuliinin annostelun. Change the pod. See [Pod Failures](#omnipod-dash-pod-failures).
- *Ei aktiivista podia*: podin käyttöjaksoa ei löytynyt. This notification keeps coming back until you activate a new pod. Once a pod is activated, it disappears automatically.
- *Insuliinin annostelu keskeytetty*: podi on keskeyttänyt insuliinin annostelun. See [Resuming Insulin Delivery](#omnipod-dash-resuming-insulin-delivery).
- *Basaaliprofiilin asettaminen on ehkä epäonnistunut. Annostelu voi olla keskeytetty! Päivitä podin tila käsin pumppunäkymässä ja jatka annostelua tarvittaessa.* Basaali**profiilin** asettaminen podiin on ehkä epäonnistunut. Paina DASH-pumppunäkymässä **Päivitä** ja paina **Jatka annostelua**, jos se näkyy.
- *SMB:n (X U) onnistumista ei voitu varmistaa. Päivitä podin tila, jotta komento vahvistetaan tai hylätään.* **AAPS** ei pystynyt vahvistamaan, että **SMB** annosteltiin. Paina DASH-pumppunäkymässä **Päivitä** ja tarkista **Viimeisin bolus** -kenttä.
- *Boluksen annostelun tila on epävarma. Päivitä podin tila, niin näet, onnistuiko bolus.* Sama koskee tavallista bolusta: paina DASH-pumppunäkymässä **Päivitä**.
- *Podin aikavyöhyke poikkeaa puhelimen aikavyöhykkeestä. Basaalitaso on väärä. Korjaa vaihtamalla profiili* Katso kesäaikaa ja aikavyöhykettä koskeva huomautus osiossa [Omnipod DASH -järjestelmän tunnetut AAPS-rajoitukset ja -ongelmat](#omnipod-dash-constraints).

(omnipod-dash-where-to-get-help-for-dash)=

## Where to get help

All of the development work for the DASH is done by the community on a **volunteer** basis; please keep this in mind and use the following guidelines before requesting assistance:

-  **Level 0:** Read the relevant section of this documentation to ensure you understand how the functionality with which you are experiencing difficulty is supposed to work.
-  **Level 1:** If you are still encountering problems that you are not able to resolve by using this document, then please go to the *#AAPS* channel on **Discord** by using [this invite link](https://discord.gg/4fQUWHZ4Mw). There are also numerous Facebook and other groups you can ask in too (see [**Getting Help**](../GettingHelp/WhereCanIGetHelp.md))
-  **Level 2:** Search existing issues to see if your issue has already been reported at [Issues](https://github.com/nightscout/AndroidAPS/issues). If it exists, please confirm/comment/add information on your problem. If not, please create a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach [your log files](../GettingHelp/AccessingLogFiles.md).
-  **Be patient - most of the members of our community consist of good-natured volunteers, and solving issues often requires time and patience from both users and developers.**

When requesting help come prepared with the following information to help those in the community with your specific questions and problems:
- Android phone make and model
- Android OS version (e.g 15 or 16)
  - Did you recently upgrade your Android OS version?
- The version of **AAPS** you are running
- Plain english description of the problem you are facing considering some of the following things
   - Was it working before now?
   - When did it work or not work?
   - Did you make any changes to configuration or profile settings?
   - Did you pair a new Bluetooth device?
   - Did you upgrade or install a new app?
   - How long was it working before it stopped working?
