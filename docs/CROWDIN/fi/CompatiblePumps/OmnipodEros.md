# Omnipod Eros

These instructions are for configuring the Omnipod Eros generation pump (**NOT Omnipod Dash**).

```{admonition} Omnipod Eros is being phased out
:class: note

The [Omnipod System](https://www.omnipod.com/current-podders/resources/omnipod-system) (the original Omnipod, comprising both the Personal Diabetes Manager (PDM) and the Pod) is being discontinued, and the end date varies by country. For example, it will no longer be available in Canada after 30 June 2026. If you rely on the Eros pump, plan ahead for a transition to a supported pump.
```

**This software is part of a DIY artificial pancreas solution and is not a product but requires YOU to read, learn, and understand the system, including how to use it. You alone are responsible for what you do with it.**

```{contents} Table of contents
:depth: 1
:local: true
```

## Hardware and software requirements

- **Pod Communication Device**

> Component that bridges communication from your AAPS enabled phone to Eros generation pods.
> 
> > - ![OrangeLink](../images/omnipod/OrangeLink.png)  [OrangeLink Website](https://getrileylink.org/product/orangelink)
> > - ![RileyLink](../images/omnipod/RileyLink.png) [433MHz RileyLink](https://getrileylink.org/product/rileylink433)
> > - ![EmaLink](../images/omnipod/EmaLink.png)  [Emalink Website](https://github.com/sks01/EmaLink) - [Contact Info](mailto:getemalink@gmail.com)
> > - ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [Contact Info](mailto:Boshetyn@ukr.net)
> > - ![LoopLink](../images/omnipod/LoopLink.png)  [LoopLink Website](https://www.getlooplink.org/) - [Contact Info](https://jameswedding.substack.com/) - Untested

- ![Android_phone](../images/omnipod/Android_phone.png)  **Mobile Phone Device**

> Component that will operate AAPS and send control commands to the Pod communication device.
> 
> > - Supported [Android phone](#Phones-list-of-tested-phones) with **AAPS** and related components set up.

- ![Omnipod_Pod](../images/omnipod/Omnipod_Pod.png)  **Insulin Delivery Device**

> Component that will interpret commands received from the Pod communication device originating from your AAPS enabled phone.
> 
> > - A new Omnipod pod (Eros generation - **NOT DASH**)

These instructions assume that you are starting a new pod session. If this is not the case, please be patient and start this process at your next pod change.

In this page, **RileyLink** means any of the pod communication devices listed above.

## Before you begin

**SAFETY FIRST** - do not attempt this process in an environment where you cannot recover from an error (extra pods, insulin, charged RileyLink, and phone devices are must-haves).

**Your Omnipod PDM will no longer work after the AAPS Omnipod driver activates your pod**. Previously you used your Omnipod PDM to send commands to your Omnipod Eros pod. An Omnipod Eros pod only allows a single device to send communication to it. The device that successfully activates the pod is the only device allowed to communicate with it from that point forward. This means that once you activate an Omnipod Eros pod with your RileyLink through the AAPS Omnipod driver, **you will no longer be able to use your PDM with your pod**. The AAPS Omnipod driver with the RileyLink is now your acting PDM. *This does NOT mean you should throw away your PDM, it is recommended to keep it around as a backup, and for emergencies when AAPS is not working correctly.*

**Only one RileyLink at a time can communicate with a pod.** **AAPS** remembers one paired RileyLink. If you pair a different one, it replaces the previous one.

**Your pod will not shut off when the RileyLink is out of range.** When your RileyLink is out of range or the signal is blocked from communicating with the active pod, your pod will continue to deliver basal insulin. Upon activating a pod, the basal profile defined in AAPS will be programmed into the new pod. Should you lose contact with the pod, it will revert to this basal profile. You will not be able to issue new commands until the RileyLink comes back in range and re-establishes the connection.

**30 min Basal Rate Profiles are NOT supported in AAPS.** If you are new to AAPS and are setting up your basal rate profile for the first time please be aware that basal rates starting on a half hour are not supported and you will need to adjust your basal rate profile to start on the hour. For example, if you have a basal rate of say 1.1 units which starts at 09:30 and has a duration of 2 hours ending at 11:30, this will not work.  You will need to update this 1.1 unit basal rate to a time range of either 9:00-11:00 or 10:00-12:00.  Even though the 30 min basal rate profile increments are supported by the Omnipod hardware itself, AAPS is not able to take them into account with its algorithms currently.

## Enabling the Omnipod Driver in AAPS

You can enable the Omnipod driver in AAPS in **two ways**:

### Vaihtoehto 1: Ohjattu käyttöönotto

Kun olet asentanut AAPS:n uuden version, **Ohjattu käyttöönotto** käynnistyy automaattisesti. If you have already exported your settings from a previous installation, you can import them in the wizard. For new installations, continue below.

Etene [ohjatussa käyttöönotossa](../SettingUpAaps/SetupWizard.md), kunnes pääset **Pumppu**-vaiheeseen, ja valitse sitten **Omnipod Eros** (kuvauksessa lukee ”Pumppuintegraatio Omnipod Eros -pumpulle”).

![Ohjatun käyttöönoton Pumppu-vaihe, jossa Omnipod Eros](../images/setup-wizard/Wizard-Pump-Omnipod.png)

Ohjattu käyttöönotto ei yhdistä RileyLinkiäsi. After finishing the wizard, open the Omnipod pump screen and pair it as described in the [RileyLink Setup section](#OmnipodEros-rileylink-setup).

**OR**

### Vaihtoehto 2: Kokoonpano-näkymä

Avaa vasemman yläkulman **valikko** (☰) > **Kokoonpano** > **Pumppu** ja valitse **Omnipod Eros** -kohdan **valintanappi**.

Kun se on valittu, **Omnipod Eros** -kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![Omnipod Eros -lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/omnipod_enabled.png)

**Asetukset** avaa Omnipod-ajurin asetukset (katso [Omnipodin asetukset](#OmnipodEros-omnipod-settings)):

![Omnipod driver settings](../images/v4/Pumps/omnipod_settings.png)

**Avaa lisäosa** avaa Omnipod-pumppunäkymän. Voit avata sen myös milloin tahansa päänäkymästä valitsemalla **Hallinta** > **Pumppu**. This page calls it the **Omnipod pump screen**. Before a RileyLink is paired and a pod is activated, it looks like this:

![Omnipod pump screen before pairing](../images/v4/Pumps/omnipod_pump_screen.png)

### Verification of Omnipod Driver Selection

Voit varmistaa, että Omnipod-ajuri on käytössä, avaamalla päänäkymästä **Hallinta** > **Pumppu**. You should see the **Omnipod Eros** pump screen shown above. Jos et ole vielä yhdistänyt RileyLinkiä, **RileyLinkin tila** -kentässä lukee **Ei käynnistetty** ja **Podin tila** -kentässä **Ei aktiivista podia**.

## Omnipod Configuration

Kaikki podin ja RileyLinkin toiminnot ovat painikkeita [Omnipod-pumppunäkymässä](#OmnipodEros-omnipod-pod-tab) (**Hallinta** > **Pumppu**). Some buttons only appear in certain situations, for example when a pod is active.

> ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png) Refresh Pod connectivity and status
> 
> ![pod_management](../images/omnipod/ICONS/omnipod_overview_pod_management.png) Pod Management (podin hallinta: Aktivoi podi, Deaktivoi podi, Soita testiääni, RileyLink-tilastot ja Podin historia)

```{admonition} Older screenshot
:class: note
The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä ei ole **POD MGMT** -painiketta eikä Pod Management -valikkoa: **Päivitä** ja kaikki podin hallintatoiminnot ovat painikkeita Omnipod-pumppunäkymässä.
```

(OmnipodEros-rileylink-setup)=

### RileyLink Setup

If you have already paired your RileyLink, continue to the [Activating a Pod section](#OmnipodEros-activating-a-pod) below.

*Huomautus: Hyvä visuaalinen merkki siitä, että RileyLink ei ole yhdistettynä, on se, että päänäkymän hoitopainikkeet (pikatoimintopalkki) puuttuvat. This will also occur for about the first 30 seconds after AAPS starts, as it is actively connecting to the RileyLink.*

1. Make sure that your RileyLink is fully charged and powered on.

2. Place the RileyLink [close to your phone](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) (~30 cm away or less).

3. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Yhdistä RileyLink pariksi**.

4. **Yhdistä RileyLink pariksi** -näyttö alkaa heti etsiä Bluetooth-laitteita. Tap your RileyLink in the list of found devices.

   ![Yhdistä RileyLink pariksi -näyttö etsimässä laitteita](../images/omnipod/eros_pair_rileylink_scanning.png)

5. Kun näkyviin tulee **RileyLink yhdistetty pariksi** ja laitteesi nimi ja osoite, paina **OK**.

6. Tarkista Omnipod-pumppunäkymässä, että **RileyLinkin tila** muuttuu tilaan **Yhdistetty**. **Podin tila** -kentässä pitäisi lukea **Ei aktiivista podia**. Jos RileyLink ei yhdisty, paina **Nollaa RileyLink** tai käynnistä **AAPS** uudelleen.

![RileyLink_Setup_1](../images/omnipod/RileyLink_Setup_1.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_3](../images/omnipod/RileyLink_Setup_3.png) ![RileyLink_Setup_4](../images/omnipod/RileyLink_Setup_4.png)

![RileyLink_Setup_5](../images/omnipod/RileyLink_Setup_5.png)

![RileyLink_Setup_6](../images/omnipod/RileyLink_Setup_6.png)

```{admonition} Older screenshot
:class: note
The six screenshots above (after step 6) are from an earlier **AAPS** version. **AAPS** 4:ssä RileyLink yhdistetään Omnipod-pumppunäkymän **Yhdistä RileyLink pariksi** -painikkeella eikä Omnipodin asetusten kohdassa **RileyLink Configuration**, ja laitteiden etsintä alkaa automaattisesti.
```

```{note}
Jos haluat vaihtaa toiseen RileyLinkiin (esimerkiksi varalaitteeseen), paina uudelleen **Yhdistä RileyLink pariksi** ja valitse uusi laite. It replaces the one paired before. You do not need to remove the old device first.
```

(OmnipodEros-activating-a-pod)=

### Activating a Pod

Ennen kuin voit aktivoida podin, varmista, että RileyLink on yhdistetty ja **RileyLinkin tila** -kentässä lukee **Yhdistetty**. **Aktivoi podi** -painike pysyy pois käytöstä, kunnes RileyLink on valmis.

*REMINDER: Pod communication occurs at limited ranges for pod activation pairing due to security safety measures. Before pairing the Pod's radio signal is weaker, however after it has been paired it will operate at full signal power. During these procedures, make sure that your pod is* [within close proximity](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) *(~30 cm away or less) but not on top of or right next to the RileyLink.*

01. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Aktivoi podi**.

    Jos et ole koskaan aktivoinut profiilia, ensin tulee näkyviin **Profiili vaaditaan** -vaihe. Select the profile to apply on activation.

    > ![Activate_Pod_1](../images/omnipod/Activate_Pod_1.png) ![Activate_Pod_2](../images/omnipod/Activate_Pod_2.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä **Aktivoi podi** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
    > ```

02. Näkyviin tulee **Täytä podi** -näyttö. Fill a new pod with enough insulin for 3 days and listen for two beeps. They mean that the minimum amount of 80 units has been filled. Empty the fill syringe completely, even after hearing the two beeps. When calculating the total amount of insulin you need for 3 days, please take into account that priming the pod will use 12 to 15 units. Do not remove the pod's needle cap yet.

    > ![Activate_Pod_3](../images/omnipod/Activate_Pod_3.png)
    > 
    > Varmista, että uusi podi ja RileyLink ovat lähellä toisiaan (noin 30 cm tai lähempänä), ja paina **Seuraava**.

03. **Valitse insuliini** (näkyy vain, jos olet määrittänyt useamman kuin yhden insuliinin): valitse insuliini, jolla täytät podin, ja paina **Seuraava**. A profile switch with this insulin is applied after activation.

04. **Alusta podi** -näytössä podi aloittaa täytön (kuulet napsahduksen ja sen jälkeen sarjan tikittäviä ääniä, kun podi täyttää itsensä). Jos RileyLink on aktivoitavan podin kantaman ulkopuolella, saat virheilmoituksen **Ei vastausta podilta**. Jos näin käy, [siirrä RileyLink lähemmäs](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) podia (noin 30 cm tai lähemmäs), mutta ei podin päälle tai aivan sen viereen, ja paina **Yritä uudelleen**.

    > ![Activate_Pod_4](../images/omnipod/Activate_Pod_4.png) ![Activate_Pod_5](../images/omnipod/Activate_Pod_5.png)

05. Kun täyttö onnistuu, näkyviin tulee vihreä valintamerkki ja **Seuraava**-painike tulee käyttöön. Paina **Seuraava**.

    > ![Activate_Pod_6](../images/omnipod/Activate_Pod_6.png)

06. **Pistokohdan sijainti** (näkyy vain, jos **Hallitse pumpun pistokohtien kiertoa** on käytössä kohdassa [Site Rotation](#Aapsscreens-site-rotation)): valitse, mihin kohtaan kehoa kiinnität podin, ja paina **Seuraava**.

07. Näkyviin tulee **Kiinnitä podi** -näyttö. Valmistele uuden podin pistokohta. Remove the pod's plastic needle cap and white paper backing from the adhesive and apply the pod to your chosen site on your body. Jos kanyyli työntyy ulos, paina **Peruuta** ja hävitä podi. Kun olet valmis, paina **Seuraava**.

    > ![Activate_Pod_7](../images/omnipod/Activate_Pod_7.png)

08. Näkyviin tulee vahvistusikkuna: ”Kun painat OK, kanyyli asetetaan”. **Paina OK VAIN, jos olet valmis asettamaan kanyylin**.

    > ![Activate_Pod_8](../images/omnipod/Activate_Pod_8.png)

09. **Aseta kanyyli** -näytössä voi kestää jonkin aikaa, ennen kuin Omnipod vastaa ja asettaa kanyylin (enintään 1–2 minuuttia), joten ole kärsivällinen.

    > Jos RileyLink on aktivoitavan podin kantaman ulkopuolella, saat virheilmoituksen **Ei vastausta podilta**. Jos näin käy, siirrä RileyLink lähemmäs podia (noin 30 cm tai lähemmäs), mutta ei podin päälle tai aivan sen viereen, ja paina **Yritä uudelleen**.
    > 
    > Jos RileyLink on Bluetooth-kantaman ulkopuolella tai sillä ei ole aktiivista yhteyttä puhelimeen, saat virheilmoituksen **Ei vastausta RileyLinkiltä**. Jos näin käy, siirrä RileyLink lähemmäs puhelinta ja paina **Yritä uudelleen**.
    > 
    > *HUOM.: Ennen kanyylin asettamista on hyvä nipistää ihoa kanyylin asetuskohdan vierestä. Näin neula menee sisään helpommin, ja tukosten riski pienenee.*
    > 
    > ![Activate_Pod_9](../images/omnipod/Activate_Pod_9.png)
    > 
    > ![Activate_Pod_10](../images/omnipod/Activate_Pod_10.png) ![Activate_Pod_11](../images/omnipod/Activate_Pod_11.png)

10. Kun kanyyli on asetettu onnistuneesti, näkyviin tulee vihreä valintamerkki, ja **Seuraava**-painike tulee käyttöön. Paina **Seuraava**.

    > ![Activate_Pod_12](../images/omnipod/Activate_Pod_12.png)

11. Näkyviin tulee **Podi aktivoitu** -näyttö. Tarkista, että kanyyli on asettunut oikein, ja vaihda podi, jos epäilet, ettei se ole. Paina **Valmis**. Congratulations! You have now started a new active pod session.

    > ![Activate_Pod_13](../images/omnipod/Activate_Pod_13.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     The screenshots in steps 2 to 11 are from an earlier **AAPS** version and may look different in **AAPS** 4. Vaiheet **Valitse insuliini** ja **Pistokohdan sijainti** eivät näy kuvissa.
    > ```

12. You are returned to the Omnipod pump screen. **Aktivoi podi** -painikkeen tilalle tulee **Deaktivoi podi**, koska et voi aktivoida toista podia deaktivoimatta ensin aktiivista podia.

    The pump screen now shows information about your active pod, including the current basal rate, reservoir level, insulin delivered, pod errors and alerts. For more details, see the [Omnipod pump screen](#OmnipodEros-omnipod-pod-tab) section.

    ![Activate_Pod_14](../images/omnipod/Activate_Pod_14.png) ![Activate_Pod_15](../images/omnipod/Activate_Pod_15.png)

    ```{admonition} Older screenshot
    :class: note
    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä ei ole Pod Management -valikkoa: palaat suoraan Omnipod-pumppunäkymään, jossa **Deaktivoi podi** korvaa **Aktivoi podi** -painikkeen.
    ```

```{note}
Jos aktivointi keskeytyi täytön jälkeen (esimerkiksi sovellus suljettiin), paina uudelleen **Aktivoi podi**. Ohjattu toiminto jatkuu kanyylin asettamisen vaiheista.
```

### Deactivating a Pod

Under normal circumstances, the life of a pod should run for three days (72 hours) and an additional 8 hours after the pod expiration warning for a total of 80 hours of pod usage.

To deactivate a pod (either from expiration or from a pod failure):

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Deaktivoi podi**.

   > ![Deactivate_Pod_1](../images/omnipod/Deactivate_Pod_1.png) ![Deactivate_Pod_2](../images/omnipod/Deactivate_Pod_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä **Deaktivoi podi** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
   > ```

2. Varmista **Deaktivoi podi** -näytössä ensin, että RileyLink on lähellä podia mutta ei podin päällä tai aivan sen vieressä. Paina sitten **Seuraava**. Ikkunassa kysytään *Deaktivoitua podia ei voi käyttää uudelleen. Deaktivoidaanko tämä podi nyt?* Paina **OK** aloittaaksesi podin deaktivoinnin tai **Peruuta** säilyttääksesi sen. Deactivation suspends all insulin delivery and cannot be undone.

   > ![Deactivate_Pod_3](../images/omnipod/Deactivate_Pod_3.png)

3. Näkyviin tulee **Deaktivoidaan podia** -näyttö, ja podi antaa vahvistuspiippauksen deaktivoinnin onnistumisesta.

   > ![Deactivate_Pod_4](../images/omnipod/Deactivate_Pod_4.png)
   > 
   > **JOS deaktivointi epäonnistuu** etkä kuule vahvistuspiippausta, saatat saada viestin **Ei vastausta RileyLinkiltä** tai **Ei vastausta podilta**. Yritä deaktivointia uudelleen painamalla **Yritä uudelleen**. Jos deaktivointi epäonnistuu toistuvasti, paina **Hävitä podi** ja vahvista. **AAPS** then forgets the pod. Insulin delivery has **not** been suspended, so remove the pod from your body. Jos podisi hälyttää jatkuvasti (”screaming”), saatat joutua vaientamaan sen käsin (neulalla tai paperiliittimellä), koska **Hävitä podi** ei vaienna sitä.
   > 
   > > ![Deactivate_Pod_5](../images/omnipod/Deactivate_Pod_5.png)  ![Deactivate_Pod_6](../images/omnipod/Deactivate_Pod_6.png)

4. A green checkmark appears when deactivation is successful. Paina **Seuraava**, niin näkyviin tulee **Podi deaktivoitu** -näyttö. You may now remove your pod as the active session has been deactivated.

   > ![Deactivate_Pod_7](../images/omnipod/Deactivate_Pod_7.png)

5. Palaa Omnipod-pumppunäkymään painamalla **Valmis**.

   > ![Deactivate_Pod_8](../images/omnipod/Deactivate_Pod_8.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots in steps 2 to 5 are from an earlier **AAPS** version and may look different in **AAPS** 4.
   > ```

6. Tarkista Omnipod-pumppunäkymässä, että **RileyLinkin tila** -kentässä lukee **Yhdistetty** ja **Podin tila** -kentässä **Ei aktiivista podia**.

   > ![Deactivate_Pod_9](../images/omnipod/Deactivate_Pod_9.png)  ![Deactivate_Pod_10](../images/omnipod/Deactivate_Pod_10.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä **Valmis** palauttaa sinut suoraan Omnipod-pumppunäkymään; Pod Management -valikkoa tai **Omnipod (POD)** -välilehteä ei ole.
   > ```

### Suspending and Resuming Insulin Delivery

The process below shows you how to suspend and resume insulin delivery.

*HUOMAUTUS – jos et näe **Keskeytä**-painiketta*, se on oletuksena piilotettu. Ota käyttöön **Näytä Keskeytä annostelu -painike pumppunäkymässä** [Omnipodin asetusten](#OmnipodEros-omnipod-settings) kohdassa **Muut**.

#### Suspending Insulin Delivery

Use this command to put the active pod into a suspended state. In this suspended state, the pod will no longer deliver any insulin. This command mimics the suspend function that the original Omnipod PDM issues to an active pod.

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Keskeytä**. The suspend command is sent through the RileyLink to the active pod.

2. Kun podi on keskeyttänyt kaiken insuliinin annostelun, **Podin tila** -kentässä lukee **Keskeytetty** ja **Keskeytä**-painikkeen tilalle tulee **Jatka annostelua**.

   > ![Suspend_Insulin_Delivery_1](../images/omnipod/Suspend_Insulin_Delivery_1.png) ![Suspend_Insulin_Delivery_2](../images/omnipod/Suspend_Insulin_Delivery_2.png)
   > 
   > ![Suspend_Insulin_Delivery_3](../images/omnipod/Suspend_Insulin_Delivery_3.png)
   > 
   > ![Suspend_Insulin_Delivery_4](../images/omnipod/Suspend_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä nämä vaiheet tehdään Omnipod-pumppunäkymässä eikä **Omnipod (POD)** -välilehdellä, ja tulos näkyy **Podin tila** -kentässä.
   > ```

Jos komento epäonnistuu, **Varoitus**-ikkunassa näkyy ”Annostelun keskeyttäminen epäonnistui” ja syy. Check the RileyLink connection and try again.

#### Resuming Insulin Delivery

Use this command to instruct the active, currently suspended pod to resume insulin delivery. After the command is successfully processed, insulin will resume normal delivery using the current basal rate based on the current time from the active basal profile. The pod will again accept commands for bolus, TBR, and SMB.

1. Avaa Omnipod-pumppunäkymä ja tarkista, että **Podin tila** -kentässä lukee **Keskeytetty**. Paina **Jatka annostelua**.

2. Kun komento onnistuu, **Podin tila** -kentässä lukee taas **Käynnissä** ja **Jatka annostelua** -painike katoaa (**Keskeytä**-painike näkyy taas, jos olet ottanut sen käyttöön).

   > ![Resume_Insulin_Delivery_1](../images/omnipod/Resume_Insulin_Delivery_1.png) ![Resume_Insulin_Delivery_2](../images/omnipod/Resume_Insulin_Delivery_2.png)
   > 
   > ![Resume_Insulin_Delivery_3](../images/omnipod/Resume_Insulin_Delivery_3.png)
   > 
   > ![Resume_Insulin_Delivery_4](../images/omnipod/Resume_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä nämä vaiheet tehdään Omnipod-pumppunäkymässä eikä **Omnipod (POD)** -välilehdellä, ja tulos näkyy **Podin tila** -kentässä.
   > ```

Jos komento epäonnistuu, **Varoitus**-ikkunassa näkyy ”Annostelun jatkaminen epäonnistui” ja syy. Check the RileyLink connection and try again.

### Silencing Pod Alerts

*HUOMAUTUS – **Hiljennä hälytykset** -painike näkyy Omnipod-pumppunäkymässä vain, kun podilla on aktiivinen hälytys (esimerkiksi podin vanheneminen tai säiliö lähes tyhjä), ja vain jos **Hiljennä podin hälytykset automaattisesti** ei ole käytössä.*

The process below shows you how to silence pod beeps that start when the pod reaches the warning time before it expires. Tämä varoitusaika asetetaan Omnipodin **Hälytykset**-asetusten kohdassa **Hälytys tuntia ennen sammumista (80 tuntia)**. The maximum life of a pod is 80 hours (3 days 8 hours), however Insulet recommends not exceeding the 72 hour (3 days) limit.

*HUOMAUTUS – Jos olet ottanut käyttöön Omnipodin **Hälytykset**-asetusten kohdan **Hiljennä podin hälytykset automaattisesti**, **AAPS** vaientaa hälytyksen automaattisesti seuraavan podin kanssa tapahtuvan viestinnän yhteydessä, eikä sinun tarvitse tehdä sitä käsin.*

1. When the warning time is reached, the pod beeps to tell you that it will soon expire and needs to be changed. Omnipod-pumppunäkymän **Podi vanhenee** -kenttä näyttää podin tarkan vanhenemisajan (72 tuntia aktivoinnin jälkeen); se muuttuu **keltaiseksi** 4 tuntia ennen sitä. **Podin ehdoton päättymisaika** näyttää, milloin podi lopettaa insuliinin annostelun. **Podin aktiiviset hälytykset** -kentässä lukee **Podi vanhenee pian**, ja **Hiljennä hälytykset** -painike tulee näkyviin. **AAPS** also shows a notification about the upcoming pod expiration.

   > ![Acknowledge_Alerts_1](../images/omnipod/Acknowledge_Alerts_1.png) ![Acknowledge_Alerts_2](../images/omnipod/Acknowledge_Alerts_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä **ACK ALERTS** -painikkeen nimi on **Hiljennä hälytykset**, ja se on Omnipod-pumppunäkymässä.
   > ```

2. Paina **Hiljennä hälytykset**. The RileyLink sends the command to the pod to stop the expiration warning beeps.

   > ![Acknowledge_Alerts_3](../images/omnipod/Acknowledge_Alerts_3.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä painikkeen nimi on **Hiljennä hälytykset**.
   > ```

3. When the alerts are silenced, the pod beeps twice. **Podin aktiiviset hälytykset** -kentässä ei enää näy varoitusta, **Hiljennä hälytykset** -painike katoaa ja podi lopettaa vanhenemisvaroituksen piippaukset.

   > ![Acknowledge_Alerts_4](../images/omnipod/Acknowledge_Alerts_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä tulos näkyy Omnipod-pumppunäkymässä: varoitus katoaa **Podin aktiiviset hälytykset** -kentästä.
   > ```

Jos komento epäonnistuu (esimerkiksi RileyLink on podin kantaman ulkopuolella), **Varoitus**-ikkunassa näkyy ”Hälytysten hiljentäminen epäonnistui” ja syy. Move the RileyLink closer to the pod and try again.

![Acknowledge_Alerts_5](../images/omnipod/Acknowledge_Alerts_5.png)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä **Varoitus**-ikkunassa näkyy ”Hälytysten hiljentäminen epäonnistui” ja syy.
```

(OmnipodEros-view-pod-history)=

### View Pod History

This section shows you how to review your active pod history and filter by different action categories. The pod history tool allows you to view the actions and results committed to your currently active pod during its three day (72 - 80 hours) life.

This feature is useful for verifying boluses, TBRs, basal changes that were given but you may be unsure if they completed. The remaining categories are useful in general for troubleshooting issues and determining the order of events that occurred leading up to a failure.

*NOTE:* **Uncertain** commands will appear in the pod history, however due to their nature you cannot ensure their accuracy.

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Podin historia**.

   > ![Pod_History_1](../images/omnipod/Pod_History_1.png) ![Pod_History_2](../images/omnipod/Pod_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä **Podin historia** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
   > ```

2. **Podin historia** -näytössä luetellaan kaikki podin toiminnot ja niiden tulokset uusimmasta alkaen päivittäin ryhmiteltyinä. Oletuksena on valittuna **Kaikki**. Tap one of the filter buttons at the top to show only one category. Use the back arrow at the top left to return to the Omnipod pump screen.

   > ![Podin historia -näyttö ja suodatinpainikkeet](../images/omnipod/Pod_History_3.png)

   > ![Pod_History_4](../images/omnipod/Pod_History_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The second screenshot is from an earlier **AAPS** version and may look different in **AAPS** 4.
   > ```

### View RileyLink Settings and History

**RileyLink-tilastot** -näyttö näyttää RileyLinkisi ja aktiivisen podin asetukset sekä molempien viestintähistorian. Siinä on kaksi välilehteä: **Asetukset** ja **Historia**.

**RileyLink-tilastot** -painike on oletuksena piilotettu. Jos haluat sen näkyviin Omnipod-pumppunäkymään, ota käyttöön **Näytä RileyLink-tilastot-painike Podin hallinta -valikossa** [Omnipodin asetusten](#OmnipodEros-omnipod-settings) kohdassa **Muut**.

#### Manually Re-establish Pod Communication Device Bluetooth Communication

Jos podin viestintälaitteesi on ollut jonkin aikaa puhelimesi Bluetooth-kantaman ulkopuolella, Omnipod-pumppunäkymän **RileyLinkin tila** -kentässä voi lukea **RileyLinkiin ei saada yhteyttä**. **AAPS** normally reconnects by itself when the device is back in range. If it does not:

1. Make sure the RileyLink is powered on, charged and close to your phone.

2. Paina Omnipod-pumppunäkymässä **Nollaa RileyLink**. Viesti **RileyLinkin asetukset nollattu** vahvistaa toiminnon. Katso alempana [Nollaa RileyLink -huomautukset](#OmnipodEros-reset-rileylink-config-notes).

3. If the **Bluetooth connection** does not re-establish, try manually turning **off** and then back **on** the Bluetooth function on your phone.

4. Jos yhteys ei vieläkään palaa, paina **Yhdistä RileyLink pariksi** ja valitse RileyLinkisi uudelleen.

5. Kun yhteys on palautunut, **RileyLinkin tila** -kentässä lukee **Yhdistetty**. Voit tarkistaa myös **Yhteyden tila** -kentän **RileyLink-tilastot** -näytön **Asetukset**-välilehdeltä. Congratulations, you have now reconnected your configured pod communication device to AAPS!

![RileyLink_Bluetooth_Reset_1](../images/omnipod/RileyLink_Bluetooth_Reset_1.png) ![RileyLink_Bluetooth_Reset_2](../images/omnipod/RileyLink_Bluetooth_Reset_2.png)

![RileyLink_Bluetooth_Reset_3](../images/omnipod/RileyLink_Bluetooth_Reset_3.png)

![RileyLink_Bluetooth_Reset_4](../images/omnipod/RileyLink_Bluetooth_Reset_4.png)

![RileyLink_Bluetooth_Reset_5](../images/omnipod/RileyLink_Bluetooth_Reset_5.png)

```{admonition} Older screenshot
:class: note
The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä yhteys palautetaan Omnipod-pumppunäkymän painikkeilla **Nollaa RileyLink** tai **Yhdistä RileyLink pariksi** eikä RileyLink Settings -näytön päivityspainikkeella.
```

#### Pod Communication Device and Active Pod Settings

This screen shows information and status for both the currently paired pod communication device and the currently active Omnipod Eros pod. The information refreshes automatically.

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **RileyLink-tilastot**. **Asetukset**-välilehdellä näkyvät tällä hetkellä yhdistetty **RileyLink** ja aktiivinen podi (**Laite**).

   > ![RileyLink_Statistics_Settings_1](../images/omnipod/RileyLink_Statistics_Settings_1.png) ![RileyLink_Statistics_Settings_2](../images/omnipod/RileyLink_Statistics_Settings_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä **RileyLink-tilastot** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
   > ```

   > ![RileyLink_Statistics_Settings_3](../images/omnipod/RileyLink_Statistics_Settings_3.png)

##### RileyLink fields

> - **Osoite:** Yhdistetyn podin viestintälaitteen MAC-osoite.
> - **Nimi:** Yhdistetyn podin viestintälaitteen Bluetooth-nimi.
> - **Akun varaus:** Yhdistetyn podin viestintälaitteen akun nykyinen varaustaso. Näkyy vain, kun **Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus** on käytössä.
> - **Yhteyden tila**: Podin viestintälaitteen ja AAPS-puhelimen välisen Bluetooth-yhteyden nykyinen tila.
> - **Yhteysvirhe:** Jos podin viestintälaitteen Bluetooth-yhteydessä on virhe, sen tiedot näkyvät tässä.
> - **Laiteohjelmiston versio:** Tällä hetkellä yhdistetyn podin viestintälaitteen laiteohjelmistoversio.

##### Device fields - With an Active Pod

> - **Laitteen tyyppi:** Podin viestintälaitteen kanssa viestivän laitteen tyyppi (Omnipod (Eros)).
> - **Asetettu laitemalli:** Sen laitteen malli, joka on määritetty viestimään podin viestintälaitteen kanssa.
> - **Yhdistetty laitemalli:** Sen laitteen malli, joka viestii tällä hetkellä podin viestintälaitteen kanssa.
> - **Pumpun sarjanumero:** Tällä hetkellä aktivoidun podin sarjanumero.
> - **Pumpun taajuus:** Radiotaajuus, jolla podin kanssa viestitään.
> - **Viimeksi käytetty taajuus:** Viimeisin tunnettu radiotaajuus, jolla podi viesti podin viestintälaitteen kanssa.
> - **Viimeisin yhteys laitteeseen:** Päivämäärä ja kellonaika, jolloin podi oli viimeksi yhteydessä podin viestintälaitteeseen.

(omnipod-eros-rileylink-and-active-pod-history)=
#### RileyLink and Active Pod History

This tab lists, newest first, each state or action of the RileyLink or the currently connected pod. The history is only available for the currently active pod. After a pod change, this history is erased and only events from the newly activated pod are recorded and shown.

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**), paina **RileyLink-tilastot** ja napauta sitten **Historia**-välilehteä.

   > ![RileyLink_Statistics_History_1](../images/omnipod/RileyLink_Statistics_History_1.png) ![RileyLink_Statistics_History_2](../images/omnipod/RileyLink_Statistics_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä **RileyLink-tilastot** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
   > ```

   > ![RileyLink_Statistics_History_3](../images/omnipod/RileyLink_Statistics_History_3.png)

##### Fields

Each entry shows:

> - **Laite:** Laite, jota toiminto tai tila koskee.
> - **Aika:** Tapahtuman kellonaika.
> - **State or Action:** The state of the device or the action it performed.

(OmnipodEros-omnipod-pod-tab)=

## Omnipod pump screen

Alla selitetään **Omnipod-pumppunäkymän** tilakentät ja painikkeet (**Hallinta** > **Pumppu** tai **Kokoonpano** > **Pumppu** > **Avaa lisäosa**).

The gear icon at the top right opens the [Omnipod settings](#OmnipodEros-omnipod-settings).

*HUOMAUTUS: Jos jossakin tilakentässä lukee (epävarma), päivitä podin tila ja poista merkintä painamalla **Päivitä**.*

![Omnipod pump screen](../images/v4/Pumps/omnipod_pump_screen.png)

![Omnipod_Tab](../images/omnipod/Omnipod_Tab.png)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version, where this screen was the **Omnipod (POD)** tab. In **AAPS** 4 it is the Omnipod pump screen, and some field names and buttons differ.
```

### Fields

- **RileyLinkin tila:** Näyttää RileyLinkin nykyisen yhteystilan. Errors are shown in red.

- *Ei käynnistetty* – RileyLinkiä ei ole vielä yhdistetty tai yhteys ei ole alkanut.
- *RileyLinkiin ei saada yhteyttä* – podin viestintälaite ei ole puhelimen Bluetooth-kantaman sisällä, se on sammutettu tai siinä on vika, joka estää Bluetooth-viestinnän.
- *RileyLink valmis* – podin viestintälaite on päällä ja muodostaa parhaillaan Bluetooth-yhteyttä.
- *Yhdistetty* – podin viestintälaite on päällä, yhdistetty ja pystyy viestimään Bluetoothin kautta.

- **Yksilöllinen tunnus:** Näyttää aktiivisen podin osoitteen.

- **Eränumero (LOT):** Näyttää aktiivisen podin eränumeron (LOT).

- **Järjestysnumero:** Näyttää podin sarjanumeron (TID).

- **Laiteohjelmiston versio:** Näyttää aktiivisen podin laiteohjelmistoversion.

- **Podin aika:** Näyttää aktiivisen podin nykyisen kellonajan. It is highlighted when it differs from the phone time by more than 5 minutes.

- **Podi vanhenee:** Näyttää päivämäärän ja kellonajan, jolloin aktiivinen podi vanhenee. The text turns yellow in the last 4 hours before this time. It never turns red, because the pod keeps delivering insulin after it.

- **Podin ehdoton päättymisaika:** Näyttää podin lisäajan päättymisen (8 tuntia **Podi vanhenee** -ajan jälkeen, jolloin podin enimmäiskäyttöikä on 80 tuntia). Teksti muuttuu keltaiseksi, kun lisäaika alkaa (**Podi vanhenee** -hetkellä), ja punaiseksi viimeisten 4 tunnin aikana ennen lopullista päättymistä. During the grace period it also shows the time left, for example *(17m remaining)*. The pod stops delivering insulin at the hard end and must be changed.

- **Podin tila:** Näyttää aktiivisen podin tilan (esimerkiksi **Ei aktiivista podia**, **Käynnissä** tai **Keskeytetty**).

- **Viimeisin yhteys:** Näyttää, milloin aktiiviseen podiin saatiin viimeksi yhteys. Teksti muuttuu punaiseksi, kun [pumpun yhteyskatkon raja](#OmnipodEros-troubleshooting) ylittyy.

- *Hetki sitten* – alle 20 sekuntia sitten.
- *Alle minuutti sitten* – yli 20 mutta alle 60 sekuntia sitten.
- *1 minute ago* - more than 60 seconds but less than 120 seconds (2 min)
- *XX minutes ago* - more than 2 minutes ago as defined by the value of XX

- **Viimeisin bolus:** Näyttää aktiiviselle podille lähetetyn viimeisimmän boluksen annoksen ja suluissa, kuinka kauan sitten se annettiin.

- **Perusbasaalitaso:** Näyttää basaalitasoprofiilin nykyiselle kellonajalle ohjelmoidun basaalitason.

- **Tilapäinen basaalitaso:** Näkyy vain, kun tilapäinen basaali on käynnissä. Displays it in the following format:

- Units / hour @ time TBR was issued (minutes run / total minutes TBR will be run)
- *Example:* 0.00U/h @18:25 ( 90/120 minutes)

- **Säiliö:** Näyttää **Yli 50 U jäljellä**, kun säiliössä on yli 50 yksikköä jäljellä. Below this value the approximate number of units is displayed. Teksti muuttuu punaiseksi, kun määrä laskee alle [Hälytykset-asetuksissa](#OmnipodEros-omnipod-settings) määritetyn säiliön alarajan.

- **Annosteltu yhteensä:** Näyttää säiliöstä annostellun insuliinin kokonaismäärän yksikköinä. *Note this is an approximation as priming and filling the pod is not an exact process.*

- **Podin aktiiviset hälytykset:** Varattu aktiivisen podin parhaillaan käynnissä oleville hälytyksille. Normally used when pod expiration is past 72 hours and native pod beep alerts are running.

- **Virheet:** Näyttää viimeisimmän virheen (punaisella). Review the [Pod history](#OmnipodEros-view-pod-history), [RileyLink history](#omnipod-eros-rileylink-and-active-pod-history) and log files for past errors and more detailed information.

### Buttons

The buttons at the bottom of the pump screen change depending on the situation. Buttons that cannot be used right now are greyed out, for example while the RileyLink is not connected.

**Pod status buttons** (shown when a pod is active):

- **Päivitä:** Lähettää aktiiviselle podille päivityskomennon, joka päivittää podin tilan. Use it to refresh the pod status and clear status fields that contain the text (uncertain). See the [Troubleshooting section](#OmnipodEros-troubleshooting) below for additional information.

  ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä tämä on Omnipod-pumppunäkymän tekstipainike **Päivitä**.
  ```

- **Hiljennä hälytykset:** Vaientaa podin vanhenemisen ja säiliön lähes tyhjän tilan piippaukset ja ilmoitukset. Näkyy vain, kun podilla on aktiivinen hälytys ja **Hiljennä podin hälytykset automaattisesti** ei ole käytössä. After the alerts are silenced, the button disappears.

  ![ack_alerts](../images/omnipod/ICONS/omnipod_overview_ack_alerts.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä tämän painikkeen nimi on **Hiljennä hälytykset**.
  ```

- **Aseta aika:** Päivittää podin kellonajan puhelimesi nykyiseen kellonaikaan. Only shown when the time on the pod differs from the phone time by more than 5 minutes.

  ![set_time](../images/omnipod/ICONS/omnipod_overview_set_time.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä tämä on Omnipod-pumppunäkymän tekstipainike **Aseta aika**.
  ```

- **Keskeytä:** Keskeyttää insuliinin annostelun aktiivisessa podissa. Näkyy vain, jos se on otettu käyttöön asetuksissa (**Näytä Keskeytä annostelu -painike pumppunäkymässä**).

  ![suspend](../images/omnipod/ICONS/omnipod_overview_suspend.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä tämä on Omnipod-pumppunäkymän tekstipainike **Keskeytä**.
  ```

- **Jatka annostelua:** Jatkaa insuliinin annostelua tällä hetkellä keskeytetyssä aktiivisessa podissa. Only shown while the pod is suspended.

  ![resume](../images/omnipod/ICONS/omnipod_overview_resume.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä tämä on Omnipod-pumppunäkymän tekstipainike **Jatka annostelua**.
  ```

**Pod and RileyLink management buttons:**

![Omnipod_Tab_Pod_Management](../images/omnipod/Omnipod_Tab_Pod_Management.png)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version. In **AAPS** 4 there is no Pod Management menu: these actions are buttons directly on the Omnipod pump screen.
```

- **Aktivoi podi:** Täyttää ja aktivoi uuden podin. Shown when no pod is active. It is enabled only when the RileyLink is connected.

  ![activate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_activate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä **Aktivoi podi** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Deaktivoi podi:** Deaktivoi tällä hetkellä aktiivisen podin. Shown as soon as a pod is paired, also when an activation stopped part-way (for example because the pod failed during activation). It is enabled only when the RileyLink is connected. **AAPS** asks you to confirm before it deactivates the pod.

- Use this command to deactivate a screaming pod (error 49).
- Jos deaktivointi epäonnistuu, ohjattu deaktivointi tarjoaa **Hävitä podi** -vaihtoehdon.

  ![deactivate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_deactivate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä **Deaktivoi podi** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Soita testiääni:** Soittaa painettaessa podista yhden testipiippauksen. Shown when a pod is paired.

  ![play_test_beep](../images/omnipod/ICONS/omnipod_overview_pod_management_play_test_beep.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä **Soita testiääni** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Podin historia:** Näyttää aktiivisen podin toimintahistorian. See [View Pod History](#OmnipodEros-view-pod-history).

  ![pod_history](../images/omnipod/ICONS/omnipod_overview_pod_management_pod_history.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä **Podin historia** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Yhdistä RileyLink pariksi:** Etsii podin viestintälaitteesi ja yhdistää sen. See [RileyLink Setup](#OmnipodEros-rileylink-setup).

- **RileyLink-tilastot:** Avaa RileyLink-tilastot -näytön, jossa on kaksi välilehteä. Näkyy vain, jos se on otettu käyttöön asetuksissa (**Näytä RileyLink-tilastot-painike Podin hallinta -valikossa**).

- **Asetukset** – näyttää RileyLinkin ja aktiivisen podin asetustiedot
- **Historia** – näyttää RileyLinkin ja podin viestintähistorian

  ![rileylink_stats](../images/omnipod/ICONS/omnipod_overview_pod_management_rileylink_stats.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä **RileyLink-tilastot** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Nollaa RileyLink:** Nollaa tällä hetkellä yhdistetyn podin viestintälaitteen määritykset. When communication is started, specific data is sent to and set in the RileyLink:

- Memory Registers are set
- Communication Protocols are set
- Tuned Radio Frequency is set
  > 
  > See [additional notes](#OmnipodEros-reset-rileylink-config-notes) below.

  ![reset_rileylink_config](../images/omnipod/ICONS/omnipod_overview_pod_management_reset_rileylink_config.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä tämän painikkeen nimi on **Nollaa RileyLink**, ja se on Omnipod-pumppunäkymässä.
  ```

- **Hävitä podi:** Hävittää vahvistuksen jälkeen vastaamattoman podin tilatiedot. Only shown when a pod has been started but not fully paired, as proper deactivation is no longer possible:

- A **pod is not fully paired** and thus ignores deactivate commands.
- A **pod is stuck** during the pairing process between steps.
- A **pod simply does not pair at all.**
  > 
  > After you discard a pod, **AAPS** can no longer communicate with it. Remove the pod from your body.

  ![discard_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_discard_pod.png)

  ```{admonition} Older screenshot
  :class: note
  The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä **Hävitä podi** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

(OmnipodEros-reset-rileylink-config-notes)=

#### *Nollaa RileyLink -huomautukset*

- The primary usage of this feature is when the currently active pod communication device is not responding and communication is in a stuck state.
- Jos podin viestintälaite sammutetaan ja käynnistetään uudelleen, paina **Nollaa RileyLink**, jotta nämä viestintäparametrit asetetaan uudelleen podin viestintälaitteeseen.
- If this is NOT done then AAPS will need to be restarted after the pod communication device is power cycled.
- This button **DOES NOT** need to be pressed when switching between different pod communication devices.

(OmnipodEros-omnipod-settings)=

## Omnipod Settings

To open the Omnipod driver settings, either:

- paina Omnipod-pumppunäkymän (**Hallinta** > **Pumppu**) oikean yläkulman rataskuvaketta, tai
- avaa vasemman yläkulman **valikko** (☰) > **Kokoonpano** > **Pumppu** ja paina **Omnipod Eros** -kortin **Asetukset**-painiketta.

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä asetukset avataan **Omnipod Eros** -kortin **Asetukset**-painikkeella tai Omnipod-pumppunäkymän rataskuvakkeella eikä **Kokoonpano**-näkymän asetusrattaalla tai kolmen pisteen valikosta.
```

The settings are grouped as listed below. Tap a group to expand it. Most entries are switches you can enable or disable:

![Omnipod driver settings](../images/v4/Pumps/omnipod_settings.png)

*NOTE: An asterisk (\*) denotes the default for a setting is enabled.*

### RileyLink

Settings for the pod communication device. Itse laite yhdistetään pumppunäkymän **Yhdistä RileyLink pariksi** -painikkeella (katso [RileyLinkin käyttöönotto](#OmnipodEros-rileylink-setup)).

- **Käytä hakua:** Etsii laitteita ennen yhdistämistä OrangeLinkiin. This can improve connections. It can also be used with other RileyLink clones if needed.

- **Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus:** Ilmoittaa OrangeLinkin/EmaLinkin/DiaLinkin todellisen akun varaustason. It is **strongly recommended** that all OrangeLink/EmaLink/DiaLink users enable this setting.

- DOES NOT work with the original RileyLink.
- May not work with RileyLink alternatives.
- Enabled - Reports the current battery level for supported pod communication devices.
- Disabled - Reports a value of n/a.

- **Ota pariston vaihdon kirjaus käyttöön Toiminnoissa:** Käytettävissä vain, kun yllä oleva akun varaustason ilmoitusasetus on käytössä. Some pod communication devices can use regular batteries that you can change. Kun tämä asetus on käytössä, voit tallentaa [Careportal-merkinnän](#aaps-screens-careportal) **Pumpun pariston vaihto**, joka kirjaa vaihdon ja nollaa pariston iän.

### Vahvistusäänimerkit

Provides confirmation beeps from the pod for bolus, basal, SMB, and TBR delivery and changes.

- **\*Bolusäänimerkit käytössä:** Ota käyttöön tai poista käytöstä vahvistuspiippaukset, kun bolus annostellaan.
- **Basaaliäänimerkit käytössä:** Ota käyttöön tai poista käytöstä vahvistuspiippaukset, kun uusi basaalitaso asetetaan, aktiivinen basaalitaso perutaan tai nykyistä basaalitasoa muutetaan.
- **\*SMB-äänimerkit käytössä:** Ota käyttöön tai poista käytöstä vahvistuspiippaukset, kun SMB annostellaan.
- **TBR-äänimerkit käytössä:** Ota käyttöön tai poista käytöstä vahvistuspiippaukset, kun TBR asetetaan tai perutaan.

### Alerts

Provides AAPS alerts and Nightscout announcements for pod expiration, shutdown, low reservoir based on the defined threshold units.

*Note an AAPS notification will ALWAYS be issued for any alert after the initial communication with the pod since the alert was triggered. Ilmoituksen ohittaminen EI vaienna hälytystä, PAITSI jos **Hiljennä podin hälytykset automaattisesti** on käytössä. Jos haluat vaientaa hälytyksen KÄSIN, avaa Omnipod-pumppunäkymä ja paina **Hiljennä hälytykset**.*

- **\*Vanhenemismuistutus käytössä:** Kun tämä on käytössä, podi piippaa, kun alla asetettu aika saavutetaan.
- **Hälytys tuntia ennen sammumista (80 tuntia):** Kuinka monta tuntia ennen podin sammumista (80 tuntia aktivoinnin jälkeen) vanhenemismuistutus laukeaa (1–8 tuntia, oletus 8).
- **\*Säiliö vähissä -hälytys käytössä:** Ota käyttöön tai poista käytöstä hälytys, kun podin jäljellä olevien yksiköiden määrä laskee Yksiköiden määrä -kentässä määritettyyn säiliön alarajaan.
- **Yksiköiden määrä:** Yksikkömäärä, jolla podin säiliö lähes tyhjä -hälytys laukeaa (5–50, oletus 20).
- **Hiljennä podin hälytykset automaattisesti:** Kun tämä on käytössä, ilmoitus annetaan edelleen, mutta hälytys vaiennetaan automaattisesti, kun podiin saadaan seuraavan kerran yhteys hälytyksen alkamisen jälkeen.

### Notifications

Provides AAPS notifications and audible phone alerts when it is uncertain if TBR, SMB, or bolus events were successful.

*NOTE: These are notifications only, no audible beep alerts are made.*

- **\*Ääni epävarmoille TBR-ilmoituksille käytössä:** Ota tämä asetus käyttöön tai poista se käytöstä. Se antaa äänihälytyksen ja näkyvän ilmoituksen, kun AAPS ei ole varma, asetettiinko TBR onnistuneesti.
- **\*Ääni epävarmoille SMB-ilmoituksille käytössä:** Ota tämä asetus käyttöön tai poista se käytöstä. Se antaa äänihälytyksen ja näkyvän ilmoituksen, kun AAPS ei ole varma, annosteltiinko SMB onnistuneesti.
- **\*Ääni epävarmoille bolusilmoituksille käytössä:** Ota tämä asetus käyttöön tai poista se käytöstä. Se antaa äänihälytyksen ja näkyvän ilmoituksen, kun AAPS ei ole varma, annosteltiinko bolus onnistuneesti.

### Other

Provides advanced settings to assist debugging.

- **Näytä Keskeytä annostelu -painike pumppunäkymässä:** Piilottaa tai näyttää **Keskeytä**-painikkeen Omnipod-pumppunäkymässä.
- **Näytä Pulssiloki-painike Podin hallinta -valikossa:** Tämä asetus on yhä luettelossa, mutta pumppunäkymän nykyisessä versiossa ei ole **Pulssiloki** -painiketta.

- **Näytä RileyLink-tilastot-painike Podin hallinta -valikossa:** Piilottaa tai näyttää **RileyLink-tilastot** -painikkeen Omnipod-pumppunäkymässä.
- **\*Kesäajan/aikavyöhykkeen tunnistus käytössä:** Mahdollistaa aikavyöhykkeen muutosten automaattisen tunnistamisen, jos puhelinta käytetään alueella, jossa on käytössä kesäaika (DST).

### Switching or Removing an Active Pod Communication Device (RileyLink)

With many alternative models to the original RileyLink available (such as OrangeLink or EmaLink), or the need to have multiple or backup versions of the same pod communication device, you may need to switch to another device.

Vaihda laite avaamalla Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**), painamalla **Yhdistä RileyLink pariksi** ja valitsemalla uusi laite osion [RileyLinkin käyttöönotto](#OmnipodEros-rileylink-setup) ohjeiden mukaisesti. The new device replaces the previously paired one.

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_Add_1](../images/omnipod/RileyLink_Setup_Add_1.png)

![RileyLink_Setup_Add_2](../images/omnipod/RileyLink_Setup_Add_2.png)

![RileyLink_Setup_Add_3](../images/omnipod/RileyLink_Setup_Add_3.png) ![RileyLink_Setup_Add_4](../images/omnipod/RileyLink_Setup_Add_4.png)

```{admonition} Older screenshot
:class: note
The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä laite lisätään Omnipod-pumppunäkymän **Yhdistä RileyLink pariksi** -painikkeella eikä Omnipodin asetusten kohdassa **RileyLink Configuration**, ja laitteiden etsintä alkaa automaattisesti.
```

There is no separate button to remove a paired device. If you stop using a RileyLink, simply pair the new one when you need it.

![RileyLink_Setup_Remove_1](../images/omnipod/RileyLink_Setup_Remove_1.png)

![RileyLink_Setup_Remove_2](../images/omnipod/RileyLink_Setup_Remove_2.png)

![RileyLink_Setup_Remove_3](../images/omnipod/RileyLink_Setup_Remove_3.png)

![RileyLink_Setup_Remove_4](../images/omnipod/RileyLink_Setup_Remove_4.png)

```{admonition} Older screenshot
:class: note
The screenshots above are from an earlier **AAPS** version. **AAPS** 4:ssä ei ole **Poista**-painiketta: uuden RileyLinkin yhdistäminen korvaa aiemman.
```

## Status row and careportal

There are a few items that are specific to how the Omnipod pod differs from tube based pumps, especially after applying a new pod.

The **insulin** and **cannula** ages in the [status row](#screens-sensor-level-battery) of the main screen are **reset** to 0 days and 0 hours **after each pod change**. This is done because of how the Omnipod pump is built and operates. The **pump battery** and **insulin reservoir** are self contained inside of each pod. Koska podi asettaa kanyylin suoraan ihoon podin kiinnityskohdassa, Omnipod-pumpuissa ei käytetä perinteistä letkua. *Therefore after a pod change the age of each of these values will automatically reset to zero.* **Pump battery age** is not reported as the battery in the pod will always be more than the life of the pod (maximum 80 hours).

![Expanded status panel of a patch pump: cannula and insulin ages at 0h after a pod change, no pump battery row](../images/omnipod/Actions_Tab.png)

### Levels

**Insulin Level**

Reporting of the amount of insulin in the Omnipod Eros Pod is not exact. This is because it is not known exactly how much insulin was put in the pod, only that when the 2 beeps are triggered while filling the pod at least 80 units have been filled. A Pod can hold a maximum of 200 units. Priming can also introduce variance as it is not an exact process. With both of these factors, the Omnipod driver has been written to give the best approximation of insulin remaining in the reservoir.

> - **Above 50 Units** - Reports a value of 50+U when more than 50 units are currently in the reservoir.
> - **Below 50 Units** - Reports an approximate calculated value of insulin remaining in the reservoir.
> - **SMS** - Returns value or 50+U for SMS responses
> - **Nightscout** - Uploads value of 50 when over 50 units to Nightscout (version 14.07 and older).  Newer versions will report a value of 50+ when over 50 units.

**Battery Level**

Battery level reporting is a setting that can be enabled to return the current battery level of pod communication devices, such as the OrangeLink, EmaLink or DiaLink.  The RileyLink hardware is not capable of reporting its battery level.  The battery level is reported after each communication with the pod, so when charging a linear increase may not be observed.  A manual refresh will update the current battery level.  When a supported Pod communication device is disconnected a value of 0% will be reported.

> - **RileyLink hardware is NOT capable of reporting battery level**
> - **Omnipodin asetuksissa on OLTAVA käytössä asetus ”Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus”, jotta akun varaustason arvot ilmoitetaan**
> - **Battery level reporting ONLY works for OrangeLink, EmaLink and DiaLink Devices**
> - **Battery Level reporting MAY work for other devices (excluding RileyLink)**
> - **SMS** - Returns current battery level as a response when an actual level exists, a value of n/a will not be returned
> - **Nightscout** - Battery level is reported when an actual level exists, a value of n/a will not be reported

(OmnipodEros-troubleshooting)=

## Troubleshooting

### Pod Failures

Pods fail occasionally due to a variety of issues, including hardware issues with the Pod itself. It is best practice not to call these into Insulet, since AAPS is not an approved use case. A list of fault codes can be found [here](https://github.com/openaps/openomni/wiki/Fault-event-codes) to help determine the cause.

### Preventing error 49 pod failures

This failure is related to an incorrect pod state for a command or an error during an insulin delivery command. We recommend that you set Nightscout synchronization to *upload only*: keep all the "Receive ... from NS" options disabled in the synchronization settings of the Nightscout client (see [Nightscout](../SettingUpAaps/Nightscout.md)) to prevent possible failures.

### Pumppu ei ole tavoitettavissa -hälytykset

We recommend setting pump unreachable alerts to **120 minutes**. Paina päänäkymän oikean yläkulman **Asetukset**-kuvaketta (ratas), valitse **Paikalliset hälytykset** > **Pumpun yhteyskatkon raja** ja aseta arvoksi **120**.

(OmnipodEros-import-settings-from-previous-aaps)=
### Import Settings from previous AAPS

```{admonition} Importing settings can end your active Pod
:class: warning
Puhelimessa, joka jo ohjaa podia, jätä **Korvaa myös pumpun asetukset** valitsematta: podin käyttöjakso säilyy, ja vain muut asetukset tuodaan. Tick it only with a file exported during the Pod you are wearing now. See [Tubeless pumps](#ExportImportSettings-tubeless-pumps).
```

The safest way to reinstall **AAPS** is between two Pods:

1. Deactivate your pod session. Verify that you do not have an active pod session.
2. Export your settings and store a copy in a safe place.
3. Uninstall the previous version of AAPS and restart your phone.
4. Install the new version of AAPS and verify that you do not have an active pod session.
5. Import your settings and activate your new pod.

### Omnipod driver alerts

Please note that the Omnipod driver presents a variety of unique alerts on the **main screen**, most of them are informational and can be dismissed while some provide the user with an action to take to resolve the cause of the triggered alert. A summary of the main alerts that you may encounter is listed below:

#### Ei aktiivista podia

No active Pod session detected. (aktiivista podin käyttöjaksoa ei havaittu) Voit ohittaa tämän hälytyksen tilapäisesti painamalla **Torkuta** (SNOOZE), mutta se laukeaa uudelleen niin kauan kuin uutta podia ei ole aktivoitu. Once activated this alert is automatically silenced.

#### Podi keskeytetty

Informational alert that Pod has been suspended.

#### Basaaliprofiilin asettaminen epäonnistui. Annostelu voi olla keskeytetty! Päivitä podin tila käsin pumppunäkymässä ja jatka annostelua tarvittaessa.

Informational alert that the Pod basal profile setting has failed. Avaa Omnipod-pumppunäkymä ja paina **Päivitä** ja tarvittaessa sitten **Jatka annostelua**.

#### SMB-boluksen onnistumista ei voitu varmistaa. Jos olet varma, että bolus ei onnistunut, poista SMB-merkintä itse Hoidoista.

Alert that the SMB bolus success could not be verified. Tarkista Omnipod-pumppunäkymän **Viimeisin bolus** -kentästä, onnistuiko SMB. If it did not, remove the entry from the treatments.

#### Uncertain if "task bolus/TBR/SMB" completed, please manually verify if it was successful. (on epävarmaa, onnistuiko bolus/TBR/SMB; tarkista käsin, onnistuiko se)

Due to the way that the RileyLink and Omnipod communicate, situations can occur where it is *uncertain* if a command was successfully processed. The need to inform the user of this uncertainty was necessary.

Below are a few examples of when an uncertain notification can occur.

- **Boluses** - Uncertain boluses cannot be automatically verified. The notification will remain until the next bolus but a manual pod refresh will clear the message. *By default alerts beeps are enabled for this notification type as the user will manually need to verify them.*
- **TBRs, Pod Statuses, Profile Switches, Time Changes** - a manual pod refresh will clear the message.
- **Pod Time Deviation -** When the time on the pod and the time on your phone differ too much, it is difficult for the AAPS loop to function and make accurate predictions and dosage recommendations. Jos podin ja puhelimen välinen aikaero on yli 5 minuuttia, Omnipod-pumppunäkymään tulee **Aseta aika** -painike. Synkronoi podin kellonaika puhelimen kellonaikaan painamalla **Aseta aika**. Jos **Podin tila** -kentässä lukee sen jälkeen **Keskeytetty**, jatka podin normaalia toimintaa painamalla **Jatka annostelua**.

## Best Practices

(OmnipodEros-optimal-omnipod-and-rileylink-positioning)=

### Optimal Omnipod and RileyLink Positioning

The antenna used on the RileyLink to communicate with an Omnipod pod is a 433 MHz helical spiral antenna. Due to its construction properties it radiates an omni directional signal like a three dimensional doughnut with the z-axis representing the vertical standing antenna. This means that there are optimal positions for the RileyLink to be placed, especially during pod activation and deactivation routines.

![Toroid_w_CS](../images/omnipod/Toroid_w_CS.png)

> *(Fig 1. Graphical plot of helical spiral antenna in an omnidirectional pattern*)

Because of both safety and security concerns, pod *activation* has to be done at a range *closer (~30 cm away or less)* than other operations such as giving a bolus, setting a TBR or simply refreshing the pod status. Due to the nature of the signal transmission from the RileyLink antenna it is NOT recommended to place the pod directly on top of or right next to the RileyLink.

The image below shows the optimal way to position the RileyLink during pod activation and deactivation procedures. The pod may activate in other positions but you will have the most success using the position in the image below.

*Huom.: Jos yhteys RileyLinkiin ei toimi, vaikka podi on parhaassa mahdollisessa asennossa, syynä voi olla heikko akku, joka lyhentää RileyLinkin antennin kantamaa. To avoid this issue make sure the RileyLink is properly charged or connected directly to a charging cable during this process.*

![Omnipod_pod_and_RileyLink_Position](../images/omnipod/Omnipod_pod_and_RileyLink_Position.png)

## Where to get help

All of the development work for the Omnipod driver is done by the community on a volunteer basis; we ask that you please be considerate and use the following guidelines when requesting assistance:

- **Level 0:** Read the relevant section of this documentation to ensure you understand how the functionality with which you are experiencing difficulty is supposed to work.
- **Level 1:** If you are still encountering problems that you are not able to resolve by using this document, then please go to the *#androidaps* channel on **Discord** by using [this invite link](https://discord.gg/4fQUWHZ4Mw).
- **Level 2:** Search existing issues to see if your issue has already been reported; if not, please create a new [issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).
- **Be patient - most of the members of our community consist of good-natured volunteers, and solving issues often requires time and patience from both users and developers.**
