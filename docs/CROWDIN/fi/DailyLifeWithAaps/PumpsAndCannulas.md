# Pumps and cannulas

## Changing infusion sets: insulin reservoirs and cannulas

The procedure described below is for tubed pumps only and does not apply to patch pumps like Omnipod, Medtrum Nano, Accu-Chek Solo etc. This procedure is sometimes referred to as a "set change", with a "full" set change including the insulin reservoir and cannula, and a "partial" set change referring to a change of cannula only.

Patch pumps fill and prime themselves in their own activation wizard, and their cannula is already in the body. **AAPS** ei tarjoa niille täyttötoimintoa: **Esitäyttö/täyttö** ei näy **Hallinta**-paneelissa eikä pikatoimintopalkissa. The exception is the [Equil](../CompatiblePumps/Equil5.3.md), which can be taken off its base plate and primed into the air. See the page of your pump in [Compatible pumps](../Getting-Started/CompatiblePumps.md).

Physical cartridge/reservoir changes cannot be done via **AAPS** and have to be carried out via the pump directly. These need to be logged in **AAPS** manually, once completed.

(pumps-cannulas-changing-reservoir-and-cannula)=
### Guide for changing both the pump reservoir and cannula

1. Irrota pumppu **AAPS**:ssä: paina päänäkymän [loop-kuvaketta](#AapsScreens-loop-status) ja valitse **Irrota pumppu** 1 tunniksi. The icon changes to a grey plug icon, indicating that the pump is disconnected.

2. Physically change the insulin reservoir: physically disconnect your pump from the body, and change the reservoir/cartridge and cannula as per manufacturer's instructions.

3. Prime/fill the tubing and cannula: this can be done directly on the pump. Be sure to eliminate any bubbles in the tubing.

4. Attach the new cannula to the body. Once the cannula is inserted and the needle is removed, the attached cannula now has a small air gap which also needs to be primed. Näin kirjaat tämän **AAPS**:ään ja täytät kanyylin: avaa **Esitäyttö/täyttö** (päänäkymän laajennetusta tilapaneelista, **Hallinta**-paneelista tai [pikatoimintopalkin](QuickLaunch.md) painikkeena) ja valitse tilanteen mukaan **Kirjaa kanyylin vaihto** ja/tai **Kirjaa insuliinisäiliön vaihto**, jotta vaihto kirjataan. Now press the default insulin cannula prime amount (it is usually around 0.3 U, but check this value is correct for your cannula) and select **OK**. Read the summary message, and confirm to execute the priming by tapping **OK**.

   ![Esitäyttö/täyttö Hallinta-paneelissa letkullisella pumpulla](../images/v4/Screens/manage_sheet_tube_pump.png)


5. Yhdistä pumppu takaisin **AAPS**:ssä: paina harmaata pistokekuvaketta ja valitse **Yhdistä pumppu uudelleen**, jotta looppaus jatkuu.

### Useful information concerning insulin/cannula changes

* Logging a pump site change resets Autosens to 100%. It also resets the corresponding cannula/insulin status lights and ages on the **AAPS** main screen.

* Voit asettaa tai säätää oletustäyttömääriä **Esitäyttö/täyttö**-asetuksissa – kirjoita ”prime” päänäkymän hakupalkkiin avataksesi ne (katso [Asetukset](../SettingUpAaps/Preferences.md)). See your instruction booklet in your cannula box for how many units (depending on needle length and tubing length) should be primed for your cannula.

* **AAPS** ei ota täyttötoiminnolla annosteltua insuliinia huomioon laskiessaan aktiivista insuliinia (IOB), ja se merkitään [Hoitohistoria](#aaps-screens-treatments)-näkymään nimellä ”Esitäyttö”.
* **Esitäyttö/täyttö** toimii myös, kun pumppu on [irrotettu](#pumps-cannulas-disconnecting) **AAPS**:ssä, joten pumppua ei tarvitse yhdistää takaisin ennen uuden setin täyttöä. It is refused only while the pump itself reports that it is suspended.

* Any insulin bolused from the pump during a pump disconnection will also not be taken into account by **AAPS**. Jos annat boluksen suoraan pumpulta, kun **AAPS** on irrotettu, voit pumpun takaisin yhdistämisen jälkeen kirjata tämän insuliinin (antamatta sitä boluksena) **Insuliini**-ikkunassa (katso alta [Annetun insuliinin kirjaaminen ilman bolusta](#pumps-cannulas-announce-insulin)).

### Kanyyliin, pistokohtaan, letkuun ja/tai pumppuun liittyvät ongelmat

If you are confident that you haven't received any insulin for a period of time, despite **AAPS** recording that you have, and you know exactly when the issue started (_e.g._ you remove the cannula and see that the cannula was kinked during the insertion process) you can correct this in **AAPS**, while being aware that the insulin may in fact have been delivered but may be slow to act for some reason.

```{admonition} Caution - Risk of Hypoglycemia
:class: danger
Only delete insulin delivery from **AAPS** with EXTREME caution, in case insulin _has_ actually been delivered, and monitor BG closely for the next 24 h.
```

Jos haluat poistaa boluksia ja SMB:itä, joiden tiedät jääneen annostelematta, avaa **valikko** (☰), valitse [Hoitohistoria](#aaps-screens-treatments) ja poista **Hiilihydraatit ja bolus** -välilehdellä kirjatut boluksesi varovaisesti alkaen hetkestä, jolloin ongelma tapahtui. This will correct the "insulin on board" (IOB) value which is key for **AAPS**' calculations; if you now return to the main screen you will see that the IOB has reduced. Be aware that you cannot delete basal insulin which **AAPS** calculates to have been delivered, so that will still be taken into account by **AAPS**.

Jos insuliinin annostelun ongelma on vähemmän ilmeinen, _esim._ vuoto, tukos tai insuliinin valuminen kanyylia pitkin (tunneling), etkä tiedä, milloin ongelma alkoi, tai uskot, että osa insuliinista annosteltiin, sinun on oltava varovainen. You may detect these issues either by "smelling" the insulin, seeing a wet adhesive, encountering high glucose values or by getting an alarm. As you will never know how much insulin you got into your skin (which might be starting to work after a while) it will be hard to determine the correct amount of insulin which needs to be deducted from the current "insulin on board" (IOB) value. One strategy is to pause looping for 5 hours (or your specific duration of insulin action) after you resolved the insulin delivery problem, and resume looping afterwards. This will ensure that IOB is correct once you restart looping.

(pumps-cannulas-disconnecting)=
## Disconnecting the pump for showering or activity

If you take your pump off for showering, bathing, swimming, contact sports or other activities you must let **AAPS** know that no insulin is being delivered, to keep the IOB correct. Pumpun voi irrottaa päänäkymän [loop-kuvakkeella](#AapsScreens-loop-status): paina sitä ja valitse **Irrota pumppu** ja tarvitsemasi kesto. Jos toiminta kestää suunniteltua kauemmin, avaa sama ikkuna uudelleen ja valitse uusi kesto kohdasta **Irrota pumppu**: irrotus pitenee, ja uusi kesto alkaa tästä hetkestä. You do not need to reconnect first.

As you are not getting any insulin while the pump is disconnected, you should reconnect every two hours to catch up for the missing basal. You can do this by connecting, bolusing the missing basal amounts (_e.g._ of the last two hours) before disconnecting again. This should help to avoid a severe lack of insulin which could result in diabetic ketoacidosis (DKA). If it is inconvenient to reconnect the pump during activity (cannula site is covered by wearing a wetsuit _etc._), consider a pen injection instead. This manual injection can be logged in **AAPS**, and doesn't have to be logged at the time of injection (just make a note of the time of injection) since you can announce the insulin and backdate the time the insulin was actually given when you reconnect the pump.

(pumps-cannulas-announce-insulin)=
## To announce delivered insulin without actually bolusing

Näin kirjaat insuliinin, joka annettiin pumpulta **AAPS**:n ollessa irrotettuna, tai kynäpistokset: avaa [Insuliini-ikkuna](#aaps-screens-buttons-insulin) (alanavigoinnin **Hoidot** tai QuickLaunch-painike), syötä määrä yksikköinä ja ota käyttöön **Bolus vain kirjataan (pumppu ei annostele sitä)**. Sen jälkeen **Aika**-rivillä (asetettu arvoon **Nyt**) voit kirjata pistoksen todellisen ajan: voit jättää sen huomiotta, jos pistos annettiin äskettäin. If the bolus was given some time ago, use **-** to move the time back (_e.g._ -30 min), or open the row with the chevron to pick the exact date and time. **AAPS** will then take into account the duration of insulin action and calculate the remaining insulin still in the system accordingly.

If you are using **AAPS** as a caregiver, you can remotely disconnect (and reconnect) the pump very easily by [SMS command](../RemoteFeatures/SMSCommands.md) using commands such as "pump disconnect 120" and "pump connect 120". The range of duration for remote disconnect is from 1 - 120 min, (in this example it is 120 minutes). This is very useful if the **AAPS** handset is inconvenient for you to access, buried in a pump belt on a kid who is running off towards the swimming complex, or being closely guarded (or in use) by a teenager.

## Reconnecting the pump after activity

After a long disconnection (1 - 2 hours) it is fairly common for **AAPS** to calculate that you now have negative IOB. When you reconnect the pump, depending on preference/current glucose level/planned food or subsequent activity, you can either:

a) Just reconnect the pump in **AAPS** (grey-to-green, for closed loop) and leave it up to **AAPS** to start to deliver insulin again

_or_

b) If you want to be more aggressive (for example, you are heading for hyperglycemia), you can open the [Bolus wizard](#aaps-screens-bolus-wizard) and bolus for zero carbs, to immediately deliver the calculated missing insulin as a bolus.

Which strategy you prefer is highly personal, and is best determined by trial and error.


(Aapsscreens-site-rotation)=
## Pistokohtien kierto

**Hallinta → Pistokohtien kierto** avaa Pistokohtien kierto -ikkunan View mode -tilassa (katselutila):

- With the two buttons at the top (cannula icon and sensor icon), you can show Cannula sites only, Sensor sites only, or both
- All Cannula change and Sensor change events from the past 45 days are available.
- Click on a Site area, or in one entry in the list below to filter the list with only entries in selected area. The selected area will be highlighted in light green color.
- Tap the **pencil** icon next to an entry to open the Edit view and update its Site location, Arrow or Note

![View Mode](../images/SiteRotation/ViewMode.png)

- **Ratas**kuvake (oikealla ylhäällä) avaa asetukset: **Käyttäjäprofiili pistokohtien kiertoon** avaa ikkunan, jossa valitset **Mies**, **Nainen** tai **Lapsi**, ja kytkimillä **Hallitse pumpun pistokohtien kiertoa** ja **Hallitse CGM:n pistokohtien kiertoa** valitset, mitä pistokohtia hallitset.

![Settings](../images/SiteRotation/Settings.png)

![Käyttäjäprofiili pistokohtien kiertoon -ikkuna](../images/SiteRotation/Type.png)

*Huomautus: tämä asetus määrää, avautuuko Pistokohtien kierto -ikkuna (Edit mode) automaattisesti, kun uusi merkintä tehdään ”Esitäyttö/täyttö”- tai ”Sensorin asetus” -painikkeella.*

- For Site change done directly from Pump, you have to open the View Mode and Edit the new entry to select Location and Arrow

Edit Mode allows you to select Location, Arrow, and Note associated to selected Entry:

- The entry being edited is shown below the body images, with its type icon (cannula or sensor)
- Front and back views are shown side by side: tap the area where you placed it
- Once a site is selected (highlighted in green), the list below shows all entries made in this site in the past 45 days.

![Edit Mode](../images/SiteRotation/EditMode.png)

- Voit lisätä valinnaisen nuolen napauttamalla merkinnän oikealla puolella olevaa nuolikuvaketta: **Valitse nuoli** -ikkunassa voit määrittää tarkemman kohdan tai podin asennon

![Position](../images/SiteRotation/EditModeSub.png)

- Voit myös lisätä valitusta pistokohdasta muistiinpanon (**Muistiinpano**)
- Tap the **save** icon (upper right) to record the site

Filtering can be done graphically on the image, or clicking a therapy event in the list To remove filtering, just click on the image outside any sites

![Filtering](../images/SiteRotation/Filtering.png)
