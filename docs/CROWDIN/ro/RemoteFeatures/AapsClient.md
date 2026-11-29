(aapsclient-app)=
# Aplicația AAPSClient

**AAPSClient** is the accessory app of **AAPS**: a companion app for a second phone — typically a caregiver's — that **follows** the person using **AAPS**. From **AAPS** version 4, the caregiver can also **control** the loop remotely through signed commands. Ambele telefoane comunică prin site-ul dumneavoastră **Nightscout**; nu este nevoie de o conexiune directă între telefoane.

```{admonition} Wording used on this page
:class: note
- **Client** = un telefon pe care rulează **AAPSClient**.
- **Master** = the main **AAPS** phone that owns the pump and runs the loop.
```

```{admonition} Which devices can run AAPSClient?
:class: note
Începând cu **AAPS** versiunea 4, **AAPSClient** rulează pe telefoane și tablete Android, pe ceasuri Wear OS și pe computere (Windows, Mac și Linux). Pe un iPhone nu există o descărcare gata făcută: construiți singur aplicația. Vedeți [tabelul cu descărcările pentru fiecare dispozitiv](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## What AAPSClient is (and is not)

**AAPSClient** arată și se folosește ca **AAPS**, dar **nu are o buclă proprie**:

- It contains **no APS algorithm**, no **Objectives**, and **no pump drivers** — it never doses on its own.
- The plugins used only by the main app (**SMS Communicator**, **Tidepool**, **Open Humans**) are not included either.
- What it *does* contain: **NSClientV3** synchronization, the BG-source plugins, **xDrip+** broadcasting, and the **Wear OS** / **Garmin** connectors — everything needed to follow and to relay commands. A **Garmin** watch connected to a client can show the data, but carbs it sends are not entered and it cannot connect or disconnect the pump: the client shows a message, and you enter them in **AAPS** instead.

Everything you trigger from **AAPSClient** is checked, capped, confirmed and **executed by the master** (the phone with the pump). The dedicated [Master ↔ Client control](ClientMasterControl.md) page explains how this works: how to pair the two phones, how the master writes the confirmation text you see, how a bolus started on the client is delivered, and what happens when the master is offline.

## Versiuni: AAPSClient, AAPSClient2 și AAPSClient3

Up to three client apps can be installed side by side on the same follower phone, each following a **different** person: **AAPSClient** (yellow owl icon), **AAPSClient2** (blue owl) and — new in **AAPS** version 4 — **AAPSClient3** (green owl). They are functionally identical. Diferă doar numele și culoarea (pictograma aplicației, fundalul widgetului și secțiunea de stare de pe ecranul principal), ca să le puteți deosebi. Fiecare aplicație este asociată cu propriul dispozitiv principal. See [About AAPSClient, AAPSClient2 and AAPSClient3](#remotecontrol-aapsclient-versions) for details.

(aapsclient-platforms)=
## Obținerea aplicației

Toate fișierele gata făcute se află în lista *Assets* a celei mai noi versiuni de pe [GitHub](https://github.com/nightscout/AndroidAPS/releases/) (faceți clic pe *Assets* în partea de jos a versiunii pentru a extinde lista). În tabel, *x.y.z* înseamnă numărul versiunii. Alegeți fișierul potrivit pentru dispozitivul dumneavoastră:

| Dispozitiv                  | Fișier de descărcat                 | Note                                                                                                                                                                                                                                          |
| --------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Telefon sau tabletă Android | `app-aapsclient-release_x.y.z.apk`  | Instalați-l ca pe aplicația principală: vedeți [Descărcarea și instalarea AAPSClient](#RemoteControl_aapsclient) și [Transferul și instalarea AAPS pe telefonul dumneavoastră inteligent](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Ceas Wear OS                | `wear-aapsclient-release_x.y.z.apk` | Se folosește împreună cu aplicația AAPSClient de pe telefon. Vedeți [Ceas inteligent Wear OS](../WearOS/WearOsSmartwatch.md).                                                                                                                 |
| Computer cu Windows         | `AAPSClient-x.y.z.msi`              | Deschideți fișierul pentru a-l instala.                                                                                                                                                                                                       |
| Mac                         | `AAPSClient-x.y.z.dmg`              | Vedeți nota despre macOS de sub tabel.                                                                                                                                                                                                        |
| Linux (Debian, Ubuntu)      | `aapsclient_x.y.z_amd64.deb`        | Instalați-l cu managerul de pachete.                                                                                                                                                                                                          |
| iPhone                      | niciunul                            | Nu există o versiune în App Store și nici o descărcare. Construiți singur aplicația, vedeți [AAPSClient pe un iPhone](#aapsclient-iphone).                                                                                                    |

**Urmăriți două persoane?** Fiecare fișier de mai sus există și ca *aapsclient2* / *AAPSClient2*. Este o a doua aplicație client, care se instalează lângă prima, astfel încât un dispozitiv poate urmări două persoane (vedeți [Despre AAPSClient, AAPSClient2 și AAPSClient3](#remotecontrol-aapsclient-versions)). **AAPSClient3** nu se află printre fișierele versiunii: construiți-l singur ([variante de construire](#browserbuild-variant)).

**Fișiere de ignorat:** fișierele *pumpcontrol* (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) nu sunt un client. Nu le folosiți.

**Mac: prima pornire.** Aplicația nu este notarizată de Apple, de aceea macOS o blochează prima dată când o deschideți. Faceți clic pe *Done* (Gata), apoi deschideți *System Settings → Privacy & Security* (Setări sistem → Confidențialitate și securitate), derulați în jos și faceți clic pe *Open Anyway* (Deschide oricum).

**Computer: cum vă conectați.** Un computer nu are cameră, deci codul QR nu poate fi scanat. Configurați **Nightscout** în client, apoi pe dispozitivul principal adăugați clientul cu un **PIN** și introduceți în client PIN-ul din 8 cifre (**Asociați cu dispozitivul principal**). Vedeți [Asocierea cu dispozitivul principal](#aapsclient-pairing-with-the-master).

**Aceeași versiune peste tot.** Dispozitivul principal și toți clienții lui trebuie să ruleze aceeași versiune **AAPS**. Când actualizați dispozitivul principal, actualizați și clienții.

(aapsclient-iphone)=
### AAPSClient pe un iPhone

Nu există **AAPSClient** în App Store și nici un fișier gata făcut de descărcat, de aceea construiți singur aplicația:

- Aveți nevoie de un Mac cu **Xcode** și de un cont de dezvoltator Apple.
- Proiectul este dosarul `ios` din [depozitul AndroidAPS de pe GitHub](https://github.com/nightscout/AndroidAPS/tree/master/ios).
- O versiune construită pentru un iPhone real este semnată cu propria dumneavoastră echipă de dezvoltator Apple. O versiune construită pentru simulatorul de iPhone nu are nevoie de una.
- Încă nu există un ghid pas cu pas. Această pagină va fi actualizată când va exista unul.

Versiunea pentru iPhone se asociază cu dispozitivul principal la fel ca celelalte. Spre deosebire de versiunile pentru computer, iPhone-ul poate scana cu camera codul QR al dispozitivului principal.

## Prima pornire: un Asistent de configurare mai scurt

On first start **AAPSClient** runs the same **Setup Wizard** you know from **AAPS**, but with far fewer steps — there is no profile, insulin, pump, APS or objectives configuration on a follower:

1. **Welcome**, **license agreement**, **permissions** and **master password** — identical to the main app, see the [AAPS Setup Wizard](../SettingUpAaps/SetupWizard.md).
2. The client does **not** ask for **units** or the **low/high marks**: it takes them from the main phone as soon as it is connected to Nightscout. You can see them later in **Settings**, where a small **phone icon** shows that they are [synchronized with the main phone](#client-master-config-prefs). They can only be edited while the master is reachable.
3. **Set up from the master** — on the master, open **Manage → Authorized clients**, add this phone with a **QR code** and tap **Scan the QR code** here. One scan sets up Nightscout with a token of this phone's own and, with a code that pairs, also pairs the phone. The phone also takes the name it was added with on the master as its instance name (letters with accents become plain letters, "Miloš" becomes "Milos"). **După scanare, configurarea este terminată**: asistentul se închide, deoarece pașii următori ar arăta doar ce a făcut codul. Without a QR code, skip this step. (Nu și pe un computer: acesta nu are cameră, vedeți [Obținerea aplicației](#aapsclient-platforms).)

   ![Pasul Configurare de pe dispozitivul principal, cu butonul Scanați codul QR](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **Communication** — the plugin list only offers what a follower needs (NSClientV3, xDrip+, Wear, External Companion Apps, Garmin). If you did not scan a QR code, enable **NSClientV3** and enter the **same Nightscout URL** as on the main phone and an access token, with **websockets** enabled — exactly as described in [Synchronization](#RemoteControl_aapsclient). Websockets sunt **obligatorii** pentru controlul de la distanță din **AAPSClient**, pe ambele telefoane.

   ![Pasul Comunicare pe client](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Asociați cu dispozitivul principal** — acest pas există **doar** pe client. It connects this device to the master over the secure command channel, with the PIN, and takes the name the phone was added with on the master, like the QR code. **After the pairing, the setup is finished.** You can also skip it and pair at any time later from **Manage → Pair with master**.

   ![Pasul Asociați cu dispozitivul principal în asistentul clientului](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Cine folosește acest telefon?** — doar dacă nu ați făcut asocierea în asistent: numele persoanei care folosește acest telefon. It tells this instance apart in reports and synchronization.

(aapsclient-pairing-with-the-master)=

## Asocierea cu dispozitivul principal

Pe **dispozitivul principal**, deschideți **Gestionați → Clienți autorizați** și adăugați un client. Există două moduri de asociere:

- **With a QR code** (the quickest, if the phone has a camera): scan the code in the wizard step "**Set up from the master**" or from **Manage → Pair with master → Scan QR code**, and confirm with "**Use**". It sets up Nightscout too.
- **With the PIN**: on the **client**, open the wizard step above (or **Manage → Pair with master**), type the one-time PIN shown on the master and press "**Pair**". The client then shows who it is about to trust — confirm with "**Pair**":

![Confirmarea pe client înainte de finalizarea asocierii](../images/v4/AapsClient/aapsclient_pair_confirm.png)

Din asistent, o asociere reușită încheie configurarea și deschide ecranul principal. Pe dispozitivul principal, clientul apare ca **Activ** în lista [Clienți autorizați](#client_master_master_setup). După aceea, **Gestionați → Asociați cu dispozitivul principal** afișează „*Deja asociat*”, rolul telefonului și dacă modul securizat este activ:

![Gestionați → Asociați cu dispozitivul principal pe un client asociat: Deja asociat, Rol: Îngrijitor, Mod securizat activ](../images/v4/ClientMaster/pair_with_master_client.png) The full pairing procedure, security details and troubleshooting are on [Master ↔ Client control](#client_master_client_setup).

After pairing, the client gets a Nightscout token of its own from the master (if the master has an admin token), with only the rights a client needs, and stops using the token you may have entered. **AAPSClient** never writes treatments or BG to Nightscout itself: everything it does is sent to the master, which writes it. See [The client's own Nightscout token](#client-master-control-own-token).

The master decides what this phone may do with its **[role](#client-master-control-roles)** (Read-only, Meals, Caregiver or Admin). **Gestionați → Asociați cu dispozitivul principal** afișează rolul telefonului.

## Ecranul principal

Ecranul principal al clientului reflectă bucla urmărită:

![Ecranul principal AAPSClient](../images/v4/AapsClient/aapsclient_home.png)

- **BG, graphs, IOB/COB and profile** come from Nightscout, just as the master uploaded them.
- **Starea buclei** afișată este cea a **dispozitivului principal** (un client nu are o buclă proprie). Until the client has received the master's running mode from Nightscout, the running mode chip shows a **question mark** (unknown).
- The **status card** shows the **followed pump's** reservoir and battery and the uploader battery, taken from the Nightscout device status — a client has no pump, so there is no local pump status and no pump management anywhere in the app.
- Bara de jos oferă **Tratamente**, **Scenarii** și **Gestionați** după ce clientul este asociat (înainte de asociere doar **Gestionați**) — nu există file pentru pompă sau obiective.

## Tratamente și acțiuni

Everything under **Manage** works like on the main app, with one important difference: on a client, actions that would change therapy (bolus, carbs, temp targets, scenes…) are **hidden until the device is paired**, and once paired they are **relayed to the master** for confirmation and execution — see [Using remote control](#client-master-control).

The **Profile** entry is the exception: it is shown even on an **unpaired** client, but opens **view-only** — the client shows the profiles it receives through Nightscout (it needs them for its own calculations), without edit or activate buttons. Once the client is **paired**, the profile list is synchronized with the master and you can edit and activate profiles from the client like any other remote action.

Pe un client **neasociat**, **Gestionați** oferă doar **Profil** și **Asociați cu dispozitivul principal**:

![Ecranul Gestionați pe un client neasociat: doar Profil și Asociați cu dispozitivul principal](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

Bannerul roșu „*Dispozitivul principal nu este accesibil. Editarea este dezactivată până când conexiunea este restabilită.*” apare și pe un client neasociat. This is expected: there is no master to reach yet. Bannerul dispare după ce clientul este asociat și dispozitivul principal este online.

Once the client is paired, the therapy actions appear:

![The Manage screen on a paired client, including the Pair with master entry](../images/v4/AapsClient/aapsclient_manage.png)

There is **no Pump entry** — a client has no pump.

If the master is not reachable, the same banner appears on a paired client: the therapy actions are greyed out, and anything you try is blocked before it is sent. The client notices that the master is offline when you try an action, and re-enables the actions once the master is back online.

![The Manage screen on a paired client while the master is offline: actions greyed out under the banner](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Setări sincronizate cu dispozitivul principal

The active plugin **configuration** and many **preferences** are kept in sync between the master and its paired clients; synced items are marked with a small **phone icon** and are disabled (with a "*Master device unreachable*" banner) while the master cannot be reached. Acest lucru este descris în [Modificarea configurației și a preferințelor](#client-master-config-prefs).

## AAPSClient pe un ceas inteligent

A Wear OS watch can be paired with the **client** phone; its actions are relayed through the client to the master. See [Wear OS](../WearOS/WearOsSmartwatch.md) and the [smartwatch options in Remote control](#RemoteControl_smartwatches).
