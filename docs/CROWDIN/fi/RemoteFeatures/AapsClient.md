(aapsclient-app)=
# The AAPSClient app

**AAPSClient** is the accessory app of **AAPS**: a companion app for a second phone — typically a caregiver's — that **follows** the person using **AAPS**. From **AAPS** version 4, the caregiver can also **control** the loop remotely through signed commands. Both phones communicate through your **Nightscout** site; no direct connection between the phones is needed.

```{admonition} Wording used on this page
:class: note
- **Client** = a phone running **AAPSClient**.
- **Master** = the main **AAPS** phone that owns the pump and runs the loop.
```

```{admonition} Which devices can run AAPSClient?
:class: note
From **AAPS** version 4, **AAPSClient** runs on Android phones and tablets, on Wear OS watches and on computers (Windows, Mac and Linux). On an iPhone there is no ready-made download: you build the app yourself. See the [table of downloads by device](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## What AAPSClient is (and is not)

**AAPSClient** looks and feels like **AAPS**, but it has **no loop of its own**:

- Siinä **ei ole APS-algoritmia**, ei **Tehtävät**-välilehteä eikä **pumppuajureita** – se ei koskaan annostele itse.
- Myöskään lisäosia, joita käyttää vain pääsovellus (**SMS-viestintä**, **Tidepool**, **Open Humans**), ei ole mukana.
- What it *does* contain: **NSClientV3** synchronization, the BG-source plugins, **xDrip+** broadcasting, and the **Wear OS** / **Garmin** connectors — everything needed to follow and to relay commands. A **Garmin** watch connected to a client can show the data, but carbs it sends are not entered and it cannot connect or disconnect the pump: the client shows a message, and you enter them in **AAPS** instead.

Everything you trigger from **AAPSClient** is checked, capped, confirmed and **executed by the master** (the phone with the pump). The dedicated [Master ↔ Client control](ClientMasterControl.md) page explains how this works: how to pair the two phones, how the master writes the confirmation text you see, how a bolus started on the client is delivered, and what happens when the master is offline.

## Versions: AAPSClient, AAPSClient2 and AAPSClient3

Up to three client apps can be installed side by side on the same follower phone, each following a **different** person: **AAPSClient** (yellow owl icon), **AAPSClient2** (blue owl) and — new in **AAPS** version 4 — **AAPSClient3** (green owl). They are functionally identical. Only the name and the color differ (app icon, widget background and the status section on the home screen), so you can tell them apart. Each app is paired with its own master. See [About AAPSClient, AAPSClient2 and AAPSClient3](#remotecontrol-aapsclient-versions) for details.

(aapsclient-platforms)=
## Getting the app

All the ready-made files are in the *Assets* list of the latest release on [GitHub](https://github.com/nightscout/AndroidAPS/releases/) (click *Assets* at the bottom of the release to expand it). In the table, *x.y.z* stands for the version number. Choose the file that matches your device:

| Device                  | File to download                    | Notes                                                                                                                                                                                        |
| ----------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android phone or tablet | `app-aapsclient-release_x.y.z.apk`  | Install it like the main app: see [Download and installation of AAPSClient](#RemoteControl_aapsclient) and [Transferring and installing](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Wear OS watch           | `wear-aapsclient-release_x.y.z.apk` | Goes with the AAPSClient app on the phone. Katso [AAPS:n määrittäminen Wear OS -kelloon](../WearOS/WearOsSmartwatch.md).                                                                     |
| Windows computer        | `AAPSClient-x.y.z.msi`              | Open the file to install.                                                                                                                                                                    |
| Mac                     | `AAPSClient-x.y.z.dmg`              | See the note on macOS below the table.                                                                                                                                                       |
| Linux (Debian, Ubuntu)  | `aapsclient_x.y.z_amd64.deb`        | Install it with your package manager.                                                                                                                                                        |
| iPhone                  | none                                | There is no App Store version and no download. You build the app yourself, see [AAPSClient on an iPhone](#aapsclient-iphone).                                                                |

**Following two people?** Each file above also exists as *aapsclient2* / *AAPSClient2*. It is a second client app that installs next to the first one, so one device can follow two people (see [About AAPSClient, AAPSClient2 and AAPSClient3](#remotecontrol-aapsclient-versions)). **AAPSClient3** is not in the release assets: build it yourself ([build variants](#browserbuild-variant)).

**Files to ignore:** the *pumpcontrol* files (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) are not a client. Leave them out.

**Mac: the first start.** The app is not notarized by Apple, so macOS blocks it the first time you open it. Click *Done*, then open *System Settings → Privacy & Security*, scroll down and click *Open Anyway*.

**Computer: how to connect.** A computer has no camera, so the QR code cannot be scanned. Määritä clientiin **Nightscout**, lisää sitten masterissa client **PIN-koodilla** ja kirjoita 8-numeroinen PIN-koodi clientiin (**Yhdistä pariksi masterin kanssa**). See [Pairing with the master](#aapsclient-pairing-with-the-master).

**Same version everywhere.** The master and all its clients must run the same **AAPS** version. When you update the master, update the clients too.

(aapsclient-iphone)=
### AAPSClient on an iPhone

There is no **AAPSClient** in the App Store and no ready-made file to download, so you build the app yourself:

- You need a Mac with **Xcode** and an Apple developer account.
- The project is the `ios` folder of the [AndroidAPS repository on GitHub](https://github.com/nightscout/AndroidAPS/tree/master/ios).
- A build for a real iPhone is signed with your own Apple developer team. A build for the iPhone simulator does not need one.
- There is no step-by-step guide yet. This page will be updated when there is one.

The iPhone version pairs with the master like the others. Unlike the computer versions, the iPhone can scan the master's QR code with its camera.

## Ensimmäinen käynnistys: lyhyempi ohjattu käyttöönotto

Ensimmäisellä käynnistyskerralla **AAPSClient** suorittaa saman **Ohjattu käyttöönotto** -toiminnon, jonka tunnet **AAPS**:stä, mutta paljon vähemmillä vaiheilla – seuraajassa ei määritetä profiilia, insuliinia, pumppua, APS:ää eikä tehtäviä:

1. **Tervetuloa**, **käyttöoikeussopimus**, **käyttöoikeudet** ja **pääsalasana** – samat kuin pääsovelluksessa, katso [AAPS:n ohjattu käyttöönotto](../SettingUpAaps/SetupWizard.md).
2. The client does **not** ask for **units** or the **low/high marks**: it takes them from the main phone as soon as it is connected to Nightscout. Näet ne myöhemmin kohdassa **Asetukset**, jossa pieni **puhelinkuvake** näyttää, että ne on [synkronoitu pääpuhelimen kanssa](#client-master-config-prefs). They can only be edited while the master is reachable.
3. **Määritä masterista** – avaa masterissa **Hallinta → Valtuutetut clientit**, lisää tämä puhelin **QR-koodilla** ja napauta tässä **Skannaa QR-koodi**. One scan sets up Nightscout with a token of this phone's own and, with a code that pairs, also pairs the phone. The phone also takes the name it was added with on the master as its instance name (letters with accents become plain letters, "Miloš" becomes "Milos"). **After the scan, the setup is finished**: the wizard closes, because the next steps would only show what the code did. Without a QR code, skip this step. (Not on a computer: it has no camera, see [Getting the app](#aapsclient-platforms).)

   ![Määritä masterista -vaihe ja Skannaa QR-koodi -painike](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **Viestintä** – lisäosaluettelossa on vain se, mitä seuraaja tarvitsee (NSClientV3, xDrip+, Wear, External Companion Apps, Garmin). If you did not scan a QR code, enable **NSClientV3** and enter the **same Nightscout URL** as on the main phone and an access token, with **websockets** enabled — exactly as described in [Synchronization](#RemoteControl_aapsclient). Websockets are **mandatory** for remote control from **AAPSClient**, on both phones.

   ![Communication step on the client](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Yhdistä pariksi masterin kanssa** – tämä vaihe on **vain** clientissa. It connects this device to the master over the secure command channel, with the PIN, and takes the name the phone was added with on the master, like the QR code. **Pariksi yhdistämisen jälkeen käyttöönotto on valmis.** Voit myös ohittaa vaiheen ja yhdistää pariksi milloin tahansa myöhemmin kohdasta **Hallinta → Yhdistä pariksi masterin kanssa**.

   ![Yhdistä pariksi masterin kanssa -vaihe clientin ohjatussa toiminnossa](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Kuka käyttää tätä puhelinta?** – vain, jos et yhdistänyt pariksi ohjatussa toiminnossa: tätä puhelinta käyttävän henkilön nimi. It tells this instance apart in reports and synchronization.

(aapsclient-pairing-with-the-master)=

## Pairing with the master

Avaa **masterissa** **Hallinta → Valtuutetut clientit** ja lisää client. There are two ways to pair:

- **QR-koodilla** (nopein, jos puhelimessa on kamera): skannaa koodi ohjatun toiminnon vaiheessa ”**Määritä masterista**” tai kohdasta **Hallinta → Yhdistä pariksi masterin kanssa → Skannaa QR-koodi** ja vahvista valitsemalla ”**Käytä**”. It sets up Nightscout too.
- **PIN-koodilla**: avaa **clientissa** yllä mainittu ohjatun toiminnon vaihe (tai **Hallinta → Yhdistä pariksi masterin kanssa**), kirjoita masterissa näkyvä kertakäyttöinen PIN-koodi ja paina ”**Yhdistä pariksi**”. Client näyttää sitten, keneen se on luottamassa – vahvista valitsemalla ”**Yhdistä pariksi**”:

![Confirmation on the client before completing the pairing](../images/v4/AapsClient/aapsclient_pair_confirm.png)

From the wizard, a successful pairing finishes the setup and opens the home screen. Masterissa client näkyy tilassa **Aktiivinen** [Valtuutetut clientit](#client_master_master_setup) -luettelossa. Sen jälkeen **Hallinta → Yhdistä pariksi masterin kanssa** näyttää tekstin ”*Jo yhdistetty pariksi*”, puhelimen roolin ja sen, onko kovennettu tila päällä:

![Hallinta → Yhdistä pariksi masterin kanssa pariksi yhdistetyssä clientissa: Jo yhdistetty pariksi, Rooli: Omainen, kovennettu tila päällä](../images/v4/ClientMaster/pair_with_master_client.png) The full pairing procedure, security details and troubleshooting are on [Master ↔ Client control](#client_master_client_setup).

After pairing, the client gets a Nightscout token of its own from the master (if the master has an admin token), with only the rights a client needs, and stops using the token you may have entered. **AAPSClient** never writes treatments or BG to Nightscout itself: everything it does is sent to the master, which writes it. See [The client's own Nightscout token](#client-master-control-own-token).

The master decides what this phone may do with its **[role](#client-master-control-roles)** (Read-only, Meals, Caregiver or Admin). **Hallinta → Yhdistä pariksi masterin kanssa** näyttää puhelimen roolin.

## The home screen

The client's home screen mirrors the followed loop:

![AAPSClient home screen](../images/v4/AapsClient/aapsclient_home.png)

- **BG, graphs, IOB/COB and profile** come from Nightscout, just as the master uploaded them.
- The **loop status** shown is the **master's** (a client has no loop of its own). Until the client has received the master's running mode from Nightscout, the running mode chip shows a **question mark** (unknown).
- The **status card** shows the **followed pump's** reservoir and battery and the uploader battery, taken from the Nightscout device status — a client has no pump, so there is no local pump status and no pump management anywhere in the app.
- Alapalkissa on **Hoidot**, **Tilanteet** ja **Hallinta**, kun client on yhdistetty pariksi (ennen pariksi yhdistämistä vain **Hallinta**) – pumppu- tai Tehtävät-välilehtiä ei ole.

## Treatments and actions

Kaikki **Hallinta**-kohdan toiminnot toimivat kuten pääsovelluksessa yhtä tärkeää eroa lukuun ottamatta: clientissa hoitoa muuttavat toiminnot (bolus, hiilihydraatit, tilapäiset tavoitteet, tilanteet…) ovat **piilossa, kunnes laite on yhdistetty pariksi**, ja pariksi yhdistämisen jälkeen ne **välitetään masterille** vahvistettaviksi ja suoritettaviksi – katso [Etäohjauksen käyttö](#client-master-control).

Poikkeus on **Profiili**-kohta: se näkyy myös clientissa, jota **ei ole yhdistetty pariksi**, mutta avautuu **vain katseltavaksi** – client näyttää Nightscoutin kautta saamansa profiilit (se tarvitsee niitä omiin laskelmiinsa) ilman muokkaus- tai aktivointipainikkeita. Once the client is **paired**, the profile list is synchronized with the master and you can edit and activate profiles from the client like any other remote action.

Clientissa, jota **ei ole yhdistetty pariksi**, **Hallinta** tarjoaa vain kohdat **Profiili** ja **Yhdistä pariksi masterin kanssa**:

![Hallinta-näkymä clientissa, jota ei ole yhdistetty pariksi: vain Profiili ja Yhdistä pariksi masterin kanssa](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

The red banner "*Master device unreachable. Editing is disabled until the connection is restored.*" also appears on an unpaired client. This is expected: there is no master to reach yet. The banner disappears once the client is paired and the master is online.

Once the client is paired, the therapy actions appear:

![Hallinta-näkymä pariksi yhdistetyssä clientissa, mukana Yhdistä pariksi masterin kanssa -kohta](../images/v4/AapsClient/aapsclient_manage.png)

There is **no Pump entry** — a client has no pump.

If the master is not reachable, the same banner appears on a paired client: the therapy actions are greyed out, and anything you try is blocked before it is sent. The client notices that the master is offline when you try an action, and re-enables the actions once the master is back online.

![Hallinta-näkymä pariksi yhdistetyssä clientissa, kun master ei ole yhteydessä: toiminnot harmaina ilmoituspalkin alla](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Settings synchronized with the master

The active plugin **configuration** and many **preferences** are kept in sync between the master and its paired clients; synced items are marked with a small **phone icon** and are disabled (with a "*Master device unreachable*" banner) while the master cannot be reached. This is described in [Changing configuration and preferences](#client-master-config-prefs).

## AAPSClient on a smartwatch

A Wear OS watch can be paired with the **client** phone; its actions are relayed through the client to the master. See [Wear OS](../WearOS/WearOsSmartwatch.md) and the [smartwatch options in Remote control](#RemoteControl_smartwatches).
