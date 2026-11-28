(aapsclient-app)=
# L'app AAPSClient

**AAPSClient** is the accessory app of **AAPS**: a companion app for a second phone — typically a caregiver's — that **follows** the person using **AAPS**. From **AAPS** version 4, the caregiver can also **control** the loop remotely through signed commands. Both phones communicate through your **Nightscout** site; no direct connection between the phones is needed.

```{admonition} Wording used on this page
:class: note
- **Client** = un telefono con **AAPSClient**.
- **Master** = the main **AAPS** phone that owns the pump and runs the loop.
```

```{admonition} Which devices can run AAPSClient?
:class: note
Da **AAPS** versione 4, **AAPSClient** funziona su telefoni e tablet Android, su orologi Wear OS e su computer (Windows, Mac e Linux). Per iPhone non c'è un file pronto da scaricare: l'app la crei tu. Vedi la [tabella dei download per dispositivo](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## Cos'è AAPSClient (e cosa non è)

**AAPSClient** looks and feels like **AAPS**, but it has **no loop of its own**:

- It contains **no APS algorithm**, no **Objectives**, and **no pump drivers** — it never doses on its own.
- The plugins used only by the main app (**SMS Communicator**, **Tidepool**, **Open Humans**) are not included either.
- What it *does* contain: **NSClientV3** synchronization, the BG-source plugins, **xDrip+** broadcasting, and the **Wear OS** / **Garmin** connectors — everything needed to follow and to relay commands. A **Garmin** watch connected to a client can show the data, but carbs it sends are not entered and it cannot connect or disconnect the pump: the client shows a message, and you enter them in **AAPS** instead.

Everything you trigger from **AAPSClient** is checked, capped, confirmed and **executed by the master** (the phone with the pump). The dedicated [Master ↔ Client control](ClientMasterControl.md) page explains how this works: how to pair the two phones, how the master writes the confirmation text you see, how a bolus started on the client is delivered, and what happens when the master is offline.

## Versioni: AAPSClient, AAPSClient2 e AAPSClient3

Up to three client apps can be installed side by side on the same follower phone, each following a **different** person: **AAPSClient** (yellow owl icon), **AAPSClient2** (blue owl) and — new in **AAPS** version 4 — **AAPSClient3** (green owl). They are functionally identical. Only the name and the color differ (app icon, widget background and the status section on the home screen), so you can tell them apart. Each app is paired with its own master. See [About AAPSClient, AAPSClient2 and AAPSClient3](#remotecontrol-aapsclient-versions) for details.

(aapsclient-platforms)=
## Getting the app

Tutti i file pronti sono nell'elenco *Assets* dell'ultima release su [GitHub](https://github.com/nightscout/AndroidAPS/releases/) (clicca su *Assets* in fondo alla release per aprire l'elenco). Nella tabella, *x.y.z* indica il numero di versione. Scegli il file adatto al tuo dispositivo:

| Dispositivo               | File da scaricare                   | Note                                                                                                                                                                                            |
| ------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Telefono o tablet Android | `app-aapsclient-release_x.y.z.apk`  | Installalo come l'app principale: vedi [Download e installazione di AAPSClient](#RemoteControl_aapsclient) e [Trasferire e installare AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Orologio Wear OS          | `wear-aapsclient-release_x.y.z.apk` | Si usa insieme all'app AAPSClient sul telefono. Vedi [Smartwatch Wear OS](../WearOS/WearOsSmartwatch.md).                                                                                       |
| Computer Windows          | `AAPSClient-x.y.z.msi`              | Apri il file per installarlo.                                                                                                                                                                   |
| Mac                       | `AAPSClient-x.y.z.dmg`              | Vedi la nota su macOS sotto la tabella.                                                                                                                                                         |
| Linux (Debian, Ubuntu)    | `aapsclient_x.y.z_amd64.deb`        | Installalo con il tuo gestore di pacchetti.                                                                                                                                                     |
| iPhone                    | nessuno                             | Non c'è una versione nell'App Store e non c'è un download. L'app la crei tu, vedi [AAPSClient su iPhone](#aapsclient-iphone).                                                                   |

**Segui due persone?** Ogni file qui sopra esiste anche come *aapsclient2* / *AAPSClient2*. È una seconda app client che si installa accanto alla prima, così un dispositivo può seguire due persone (vedi [Informazioni su AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions)). **AAPSClient3** non è tra gli assets della release: devi crearlo tu ([varianti di build](#browserbuild-variant)).

**File da ignorare:** i file *pumpcontrol* (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) non sono un client. Non usarli.

**Mac: il primo avvio.** L'app non è autenticata (notarized) da Apple, quindi macOS la blocca la prima volta che la apri. Clicca su *Done* (Fine), poi apri *System Settings → Privacy & Security* (Impostazioni di Sistema → Privacy e sicurezza), scorri verso il basso e clicca su *Open Anyway* (Apri comunque).

**Computer: come collegarsi.** Un computer non ha una fotocamera, quindi non può scansionare il codice QR. Configura **Nightscout** nel client, poi sul master aggiungi il client con un **PIN** e scrivi il PIN a 8 cifre nel client (**Accoppia con master**). Vedi [Accoppiamento con il master](#aapsclient-pairing-with-the-master).

**Stessa versione ovunque.** Il master e tutti i suoi client devono usare la stessa versione di **AAPS**. Quando aggiorni il master, aggiorna anche i client.

(aapsclient-iphone)=
### AAPSClient su iPhone

Non c'è **AAPSClient** nell'App Store e non c'è un file pronto da scaricare, quindi l'app la crei tu:

- Ti servono un Mac con **Xcode** e un account sviluppatore Apple.
- Il progetto è la cartella `ios` del [repository AndroidAPS su GitHub](https://github.com/nightscout/AndroidAPS/tree/master/ios).
- Una build per un iPhone vero è firmata con il tuo team di sviluppatori Apple. Una build per il simulatore di iPhone non ne ha bisogno.
- Non c'è ancora una guida passo passo. Questa pagina verrà aggiornata quando ci sarà.

La versione per iPhone si accoppia con il master come le altre. A differenza delle versioni per computer, l'iPhone può scansionare con la fotocamera il codice QR del master.

## First start: a shorter Setup Wizard

On first start **AAPSClient** runs the same **Setup Wizard** you know from **AAPS**, but with far fewer steps — there is no profile, insulin, pump, APS or objectives configuration on a follower:

1. **Welcome**, **license agreement**, **permissions** and **master password** — identical to the main app, see the [AAPS Setup Wizard](../SettingUpAaps/SetupWizard.md).
2. The client does **not** ask for **units** or the **low/high marks**: it takes them from the main phone as soon as it is connected to Nightscout. You can see them later in **Settings**, where a small **phone icon** shows that they are [synchronized with the main phone](#client-master-config-prefs). They can only be edited while the master is reachable.
3. **Set up from the master** — on the master, open **Manage → Authorized clients**, add this phone with a **QR code** and tap **Scan the QR code** here. One scan sets up Nightscout with a token of this phone's own and, with a code that pairs, also pairs the phone. The phone also takes the name it was added with on the master as its instance name (letters with accents become plain letters, "Miloš" becomes "Milos"). **After the scan, the setup is finished**: the wizard closes, because the next steps would only show what the code did. Without a QR code, skip this step. (Non su un computer: non ha una fotocamera, vedi [Come ottenere l'app](#aapsclient-platforms).)

   ![The Set up from the master step with the Scan the QR code button](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **Communication** — the plugin list only offers what a follower needs (NSClientV3, xDrip+, Wear, External Companion Apps, Garmin). If you did not scan a QR code, enable **NSClientV3** and enter the **same Nightscout URL** as on the main phone and an access token, with **websockets** enabled — exactly as described in [Synchronization](#RemoteControl_aapsclient). I websocket sono **obbligatori** per il controllo remoto da **AAPSClient**, su entrambi i telefoni.

   ![Communication step on the client](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Pair with master** — this step exists **only** on the client. Collega questo dispositivo al master tramite il canale sicuro dei comandi, con il PIN, e prende il nome con cui il telefono è stato aggiunto sul master, come con il codice QR. **After the pairing, the setup is finished.** You can also skip it and pair at any time later from **Manage → Pair with master**.

   ![Pair with master step in the client wizard](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Who is using this phone?** — only when you did not pair in the wizard: the name of the person using this phone. Serve a distinguere questa istanza nei report e nella sincronizzazione.

(aapsclient-pairing-with-the-master)=

## Pairing with the master

On the **master**, open **Manage → Authorized clients** and add a client. There are two ways to pair:

- **With a QR code** (the quickest, if the phone has a camera): scan the code in the wizard step "**Set up from the master**" or from **Manage → Pair with master → Scan QR code**, and confirm with "**Use**". Configura anche Nightscout.
- **With the PIN**: on the **client**, open the wizard step above (or **Manage → Pair with master**), type the one-time PIN shown on the master and press "**Pair**". The client then shows who it is about to trust — confirm with "**Pair**":

![Confirmation on the client before completing the pairing](../images/v4/AapsClient/aapsclient_pair_confirm.png)

From the wizard, a successful pairing finishes the setup and opens the home screen. On the master the client appears as **Active** in the [Authorized clients](#client_master_master_setup) list. Afterwards, **Manage → Pair with master** shows "*Already paired*", the phone's role and whether hardened mode is on:

![Manage → Pair with master on a paired client: Already paired, Role: Caregiver, Hardened mode on](../images/v4/ClientMaster/pair_with_master_client.png) The full pairing procedure, security details and troubleshooting are on [Master ↔ Client control](#client_master_client_setup).

After pairing, the client gets a Nightscout token of its own from the master (if the master has an admin token), with only the rights a client needs, and stops using the token you may have entered. **AAPSClient** never writes treatments or BG to Nightscout itself: everything it does is sent to the master, which writes it. See [The client's own Nightscout token](#client-master-control-own-token).

The master decides what this phone may do with its **[role](#client-master-control-roles)** (Read-only, Meals, Caregiver or Admin). **Manage → Pair with master** shows the phone's role.

## La schermata principale

The client's home screen mirrors the followed loop:

![Schermata principale di AAPSClient](../images/v4/AapsClient/aapsclient_home.png)

- **BG, graphs, IOB/COB and profile** come from Nightscout, just as the master uploaded them.
- Lo **stato del loop** mostrato è quello del **master** (un client non ha un loop proprio). Until the client has received the master's running mode from Nightscout, the running mode chip shows a **question mark** (unknown).
- The **status card** shows the **followed pump's** reservoir and battery and the uploader battery, taken from the Nightscout device status — a client has no pump, so there is no local pump status and no pump management anywhere in the app.
- The bottom bar offers **Treatments**, **Scenes** and **Manage** once the client is paired (only **Manage** before pairing) — there are no pump or objectives tabs.

## Trattamenti e azioni

Everything under **Manage** works like on the main app, with one important difference: on a client, actions that would change therapy (bolus, carbs, temp targets, scenes…) are **hidden until the device is paired**, and once paired they are **relayed to the master** for confirmation and execution — see [Using remote control](#client-master-control).

The **Profile** entry is the exception: it is shown even on an **unpaired** client, but opens **view-only** — the client shows the profiles it receives through Nightscout (it needs them for its own calculations), without edit or activate buttons. Once the client is **paired**, the profile list is synchronized with the master and you can edit and activate profiles from the client like any other remote action.

On an **unpaired** client, **Manage** only offers **Profile** and **Pair with master**:

![The Manage screen on an unpaired client: only Profile and Pair with master](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

The red banner "*Master device unreachable. Editing is disabled until the connection is restored.*" also appears on an unpaired client. È normale: non c'è ancora nessun master da raggiungere. The banner disappears once the client is paired and the master is online.

Once the client is paired, the therapy actions appear:

![The Manage screen on a paired client, including the Pair with master entry](../images/v4/AapsClient/aapsclient_manage.png)

There is **no Pump entry** — a client has no pump.

If the master is not reachable, the same banner appears on a paired client: the therapy actions are greyed out, and anything you try is blocked before it is sent. The client notices that the master is offline when you try an action, and re-enables the actions once the master is back online.

![The Manage screen on a paired client while the master is offline: actions greyed out under the banner](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Impostazioni sincronizzate con il master

The active plugin **configuration** and many **preferences** are kept in sync between the master and its paired clients; synced items are marked with a small **phone icon** and are disabled (with a "*Master device unreachable*" banner) while the master cannot be reached. This is described in [Changing configuration and preferences](#client-master-config-prefs).

## AAPSClient su uno smartwatch

A Wear OS watch can be paired with the **client** phone; its actions are relayed through the client to the master. See [Wear OS](../WearOS/WearOsSmartwatch.md) and the [smartwatch options in Remote control](#RemoteControl_smartwatches).
