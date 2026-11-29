(client-master-control)=
# Master ↔ Client control (signed remote control)

From **AAPS** version 4, a follower phone running **AAPSClient** can do much more than *announce* treatments through Nightscout: once it has been **paired** with the main phone, it can send **signed commands** that the main phone (the **master**) checks, confirms and executes — including delivering an **insulin bolus** on the master's pump.

This page explains how it works, and how to set it up and use it.

```{contents} Table of contents
:depth: 2
:local: true
```

```{admonition} Wording used on this page
:class: note
- **Master** = the main **AAPS** phone that owns the pump and runs the loop (the `full` app).
- **Client** = an **AAPSClient** phone with no pump that follows and now also *controls* the master.
- Both phones must be connected to the **same Nightscout** site. All communication still travels through Nightscout — no direct connection between the phones is needed.
```

---

## How it works

```{admonition} Coming from AAPS v3?
:class: note
In **AAPS** v3, **AAPSClient** could only write unsigned care-portal treatments to Nightscout, and could not deliver a bolus. Remote control now needs a one-time [pairing](#client_master_master_setup). See also [What changed in AAPS v4](#v4changes-remote-control).
```

**AAPS** v4 uses a dedicated **Client-Control** channel. It still rides on your Nightscout site (in the `settings` collection), but every message is **cryptographically signed** with a secret that only the two phones know. The secret is handed over once, during **pairing**, and replaced by a new one right after it, so it never travels in clear text.

The guiding principle is **the master is in charge**:

1. Client lähettää *aikeen* (”bolus 2 U”, ”käynnistä Exercise-tilanne”, ”aseta tämä tilapäinen tavoite”…).
2. The **master** re-computes and **caps** the action against its **own** live data (profile, IOB, COB, current temp target, pump), and **authors the exact confirmation** the user will see.
3. The client (or watch) shows the **master's** confirmation text — it never builds its own.
4. On confirmation the master **executes once** and reports the result back to the client.

What this means for you:

- **Signed commands**: only the clients you paired can send commands (per-client pairing secret and signature). Old or replayed commands are rejected.
- **Jokaiselle clientille rooli**: päätät, mitä kukin client saa tehdä, *Vain luku* -roolista *Ylläpitäjä*-rooliin – katso [Clientien roolit](#client-master-control-roles).
- **Insulin bolus from a client**: the master delivers it on its pump, and the client shows the delivery progress.
- **The master decides**: it caps every action against its own constraints and writes the confirmation shown on the client.
- **Vain pariksi yhdistetyt clientit muuttavat hoitoa**: kun client-ohjaus on käytössä, master ei enää ota vastaan hoitoja tai muutoksia, jotka on kirjoitettu suoraan Nightscoutiin – katso [Hardened mode](#client-master-control-hardened-mode).
- **Each client gets its own Nightscout token** with only the rights a client needs — see [The client's own Nightscout token](#client-master-control-own-token).
- **Master offline**: actions are blocked with a clear message.
- **Revoking a client** takes one tap (per client), or use the master's switch to stop all clients.

Clientistä voi käynnistää nämä toiminnot: **bolus**, **hiilihydraatit / eCarbs**, **tilapäinen tavoite** (asetus ja peruminen), **profiilin vaihto**, **loopin / käyttötilan** muutos, **tilapäinen basaali** (asetus ja peruminen), **jatkettu bolus** (asetus ja peruminen), **insuliinin valinta** ja **[tilanteet](../DailyLifeWithAaps/Scenes.md)**. A subset of bidirectional **preferences** is also kept in sync between master and clients.

---

## Roles and prerequisites

```{admonition} Before you start
:class: important
- The **master** runs the normal `full` **AAPS** build and is connected to your pump.
- The **master** uses **NSClientV3** with your Nightscout and is showing *connected*. Give it an **admin token** of your Nightscout: with it the master can make a token of its own for each client and show it to the client as a QR code.
- The **client** runs **[AAPSClient](AapsClient.md)** (or **AAPSClient2** / **AAPSClient3** for further patients — see [About AAPSClient, AAPSClient2 and AAPSClient3](#remotecontrol-aapsclient-versions)). It must use the **same** Nightscout. If you set it up with the master's QR code, the client gets its Nightscout address and token from the master; otherwise set up **NSClientV3** on it yourself first.
- Websockets are **mandatory** for remote control from **AAPSClient**, on both phones. A command is only valid for a few seconds: without websockets it fails instead of arriving late. Kun client-ohjaus on käytössä, **AAPS** pitää websocketit päällä masterissa ja pariksi yhdistetyissä clienteissa. Your Nightscout host must support websockets.
```

Pairing and synchronization are two different things:

- **Synchronization** (data: BG, treatments, profile) is set up as before — see [Synchronization](#RemoteControl_aapsclient). The master's QR code can do it for you on the client.
- **Pairing** (control: the signed command channel described here) is the new step below.

---

## Setting it up

(client_master_master_setup)=
### 1. On the master — enable control and add a client

Avaa masterissa **Hallinta**-näkymä ja valitse **Valtuutetut clientit**.

Kytke **Salli client-ohjaus** päälle (se on oletuksena **pois**). This is the master kill-switch: with it off, no client can send commands, but your paired clients are kept so you can turn it back on later. Kun kytket sen päälle, myös [Kovennettu tila](#client-master-control-hardened-mode) kytkeytyy päälle. Se näkyy tekstinä ”*Kovennettu tila päällä*”, ja sen vieressä on **(i)**, joka selittää sen. [Yksinkertaisessa tilassa](#preferences-simple-mode) client-ohjaus on aina päällä, joten kytkintä ei näytetä.

![Valtuutetut clientit -näkymä masterissa](../images/v4/ClientMaster/authorized_clients_master.png)

Tap the **+** button (bottom right) to add a client. **Uusi client** -valintaikkunassa:

1. Enter a **device name**, so you can recognize it in the list.
2. Choose **how the phone is set up** (see the table below).
3. Choose its **[role](#client-master-control-roles)**. Nothing is selected for you: the right role depends on who uses the phone.

![New client dialog on the master: device name, how the phone is set up, and its role](../images/v4/ClientMaster/new_client_master.png)

| Way                                              | What the new phone gets                                                       | Use it when                                                                                            |
| ------------------------------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **QR-koodi: Nightscout ja pariksi yhdistäminen** | the Nightscout address, its own Nightscout token and the pairing, in one scan | the new phone has a camera: the quickest way, nothing to type                                          |
| **QR-koodi: vain Nightscout**                    | the Nightscout address and its own Nightscout token, no pairing               | the phone should only **show** data and never send commands                                            |
| **PIN**                                          | the pairing only; it keeps the Nightscout settings it has                     | the phone has no camera (or the master cannot make tokens); it must be connected to Nightscout already |

The two QR code ways need an **admin token** in the master's **NSClientV3** settings, because the master makes the client's token in Nightscout. Without one, the QR code options are shown but cannot be chosen, and the dialog says why; the **PIN** always works.

#### With a QR code

Tap **OK**: the master makes the client's Nightscout token and shows a **QR code**. A code that also pairs works for about **two minutes**; the screen counts down and closes by itself when the client has paired. Scan it on the new phone as described in [On the client](#client_master_client_setup).

```{admonition} The QR code is a secret
:class: warning
Anyone who sees the QR code can read your Nightscout, and a code that pairs also carries the pairing. Show it only to the new phone. **AAPS** blocks screenshots while the code is on screen.
```

![The master's QR code screen with its countdown (code blurred)](../images/v4/ClientMaster/qr_code_master.png)

#### With a PIN

Tap **OK**: the master displays an 8-digit **pairing PIN**, shown in two groups of four (for example `1234 5678`). This PIN is **one-time** and **expires after about two minutes**. As with the QR code, the master refuses a client name that is already in its list: each client gets its own Nightscout token under its name.

![Master pairing screen showing the one-time PIN (the PIN shown here is expired)](../images/v4/ClientMaster/pairing_pin_master.png)

```{admonition} The pairing PIN is a secret
:class: warning
The PIN protects the pairing secret that is exchanged through Nightscout. Share it only with the device you are pairing, do not post it publicly, and let it expire if you do not use it. A fresh PIN can always be generated by tapping **+** again.
```

(client_master_client_setup)=
### 2. On the client — pair with the master

#### Scanning the QR code

You can scan the master's QR code in two places:

- clientin **Ohjattu käyttöönotto** -toiminnossa vaiheessa ”**Määritä masterista**”, joka tulee ennen Nightscout-vaihetta. One scan then sets up Nightscout and, with a code that pairs, also the pairing, so the setup is finished: the wizard closes and the home screen opens;
- milloin tahansa myöhemmin kohdasta **Hallinta → Yhdistä pariksi masterin kanssa → Skannaa QR-koodi**.

The first time, **AAPSClient** asks for the **camera** permission. Jos kieltäydyt, näyttö kertoo, että kamera tarvitaan. Voit sallia sen painamalla **Yritä uudelleen** tai yhdistää pariksi PIN-koodilla.

Point the camera at the code. Client näyttää, mitä koodi tekee – Nightscout-osoitteen ja pariksi yhdistävän koodin kohdalla myös masterin, johon se yhdistää – ja kysyy ”**Käytetäänkö tätä koodia?**”. Napauta **Käytä**: client ottaa käyttöön **NSClientV3**:n, korvaa Nightscout-osoitteensa ja käyttötunnisteensa koodin tiedoilla ja kytkee websocketit päälle. A code that pairs also pairs the phone; it says hello to the master as soon as it has connected to Nightscout.

![Clientin ohjatun toiminnon vaihe Määritä masterista](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

```{admonition} Scanning is available on Android
:class: note
A computer without camera: use the PIN there.
```

#### Entering the PIN

Avaa clientissä **Hallinta → Yhdistä pariksi masterin kanssa** (tai ohjatun toiminnon vaihe **Yhdistä pariksi masterin kanssa** Nightscout-vaiheen jälkeen), **syötä masterissa näkyvä 8-numeroinen PIN-koodi** ja napauta **Yhdistä pariksi**. Client hakee PIN-koodin avulla turvallisesti yhdistämistarjouksen Nightscoutin kautta, kysyy sitten ”**Yhdistetäänkö pariksi tämän masterin kanssa?**” ja näyttää masterin tunnisteen. Vahvista napauttamalla **Yhdistä pariksi** (kuvakaappaus kohdassa [Yhdistäminen pariksi masterin kanssa](#aapsclient-pairing-with-the-master)).

![Clientin Yhdistä pariksi masterin kanssa -näkymä ennen pariksi yhdistämistä – syötä PIN-koodi tähän](../images/v4/ClientMaster/pair_with_master_unpaired.png)

#### After pairing

Kun client on yhdistetty pariksi, se lähettää masterille **Hello**-viestin ja näkyy masterin **Valtuutetut clientit** -luettelossa tilassa **Aktiivinen** sekä *”Nähty viimeksi”* -ajan kanssa. The client knows its [role](#client-master-control-roles) from the pairing, so it shows the right buttons at once. Ohjattu käyttöönotto -toiminnossa tehty pariksi yhdistäminen päättää ohjatun toiminnon. In the same step the two phones replace the pairing secret with a new one that never travelled (see [Security notes](#client-master-control-security)), and a client that was set up with the PIN gets its own Nightscout token (see [The client's own Nightscout token](#client-master-control-own-token)). Client voi olla yhdistettynä pariksi vain **yhden** masterin kanssa kerrallaan; jos haluat yhdistää sen toiseen masteriin, valitse ensin **Pura pariliitos**.

![Clientin Yhdistä pariksi masterin kanssa -näkymä (jo pariksi yhdistetty)](../images/v4/ClientMaster/pair_with_master_client.png)

### 3. Managing clients

Masterin **Valtuutetut clientit** -näkymässä voit milloin tahansa:

- **Change the role** of a client with the row of four buttons under its name. The new role takes effect at once, without pairing again.
- **Nähdä, millä Nightscout-käyttötunnisteella** client kirjoittaa: ”*Oma Nightscout-käyttötunniste*” on se, mitä haluat. A red line "*Uses the Nightscout token …, which has more rights than a client needs*" means the client still uses a token with more rights, usually your admin token — see [The client's own Nightscout token](#client-master-control-own-token).
- **Revoke** a single client — tap the **trash** icon next to it. The client can no longer send commands until it is paired again. Its own Nightscout token is deleted too, so it can no longer read your Nightscout either.
- **Pysäyttää kaiken ohjauksen** menettämättä pariksi yhdistämisiä – kytke **Salli client-ohjaus** pois.

Puhelimet, jotka on otettu käyttöön vaihtoehdolla **QR-koodi: vain Nightscout**, näkyvät clientien alla otsikon ”**Vain Nightscoutin luku**” alla. For each of them you can show the QR code again (to set up the same phone again) or delete its token, which ends its access to your Nightscout.

![Valtuutetut clientit, jossa on pariksi yhdistetty client (roolipainikkeet, oma Nightscout-käyttötunniste) ja puhelin kohdassa Vain Nightscoutin luku](../images/v4/ClientMaster/authorized_clients_roles.png)

---

(client-master-control-roles)=
## Client roles

Each paired client has a **role**. The master checks it for every command, and the client shows only what its role allows. A new role takes effect at once, without pairing again. The roles build on each other: each one can do everything the one before it can.

| Role           | The client may                                                                                                                                                                                                                                                          |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Vain luku**  | only show data. It stays paired, so it is ready when you give it a higher role.                                                                                                                                                                                         |
| **Ateriat**    | antaa boluksen, käyttää boluslaskuria ja pikalaskuria, syöttää hiilihydraatteja ja pysäyttää käynnissä olevan boluksen. Carbs entered here can make the loop give more insulin.                                                                                         |
| **Omainen**    | tehdä kaiken, mitä käyttäjä tekee **AAPS**:ssä: tilapäiset tavoitteet, profiilin ja insuliinin vaihdot, loop-tila, tilapäinen basaali, jatkettu bolus, tilanteet, careportal-tapahtumat, kalibroinnit ja merkintöjen poistaminen. It cannot change settings or presets. |
| **Ylläpitäjä** | tehdä kaiken, myös asetukset ja esiasetukset (pikalaskuri, tilapäisten tavoitteiden esiasetukset, tilanteet, profiilit, automaatio, insuliini).                                                                                                                         |

**Valtuutetut clientit** -näkymän yläosan **(i)** näyttää saman selityksen. Clientissä **Hallinta → Yhdistä pariksi masterin kanssa** näyttää puhelimen oman roolin.

---

(client-master-control-hardened-mode)=
## Kovennettu tila

Kun **Salli client-ohjaus** on päällä, master on **kovennetussa tilassa**: se ottaa muutoksia vastaan vain pariksi yhdistetyiltä clienteilta. It does **not** take treatments, temp targets, profile changes, running mode changes or deletes that are made directly in Nightscout, for example on the Nightscout website or in other apps.

- Nightscoutista tulevien tietojen vastaanottamisen asetukset (**NSClientV3 → Synkronointi**) ovat piilossa, kun kovennettu tila on päällä; **AAPS** käyttää niitä kuin ne olisivat pois päältä.
- The master still **uploads** all its data to Nightscout, BG included, and keeps **websockets** on.
- If the master gets its **BG from Nightscout**, it still takes BG from there.
- To load the history on a **new** master, use **Full sync** in **NSClientV3**: it takes everything that is in Nightscout, profiles included.
- [SMS commands](SMSCommands.md) are not affected.

Pariksi yhdistetty client noudattaa masterin kovennettua tilaa: se pitää websocketit päällä, ja samat Nightscout-asetukset ovat piilossa myös siinä. An unpaired client keeps its own settings.

[Yksinkertainen tila](#preferences-simple-mode) kytkee kovennetun tilan aina päälle. Jos haluat kytkeä sen pois, poistu yksinkertaisesta tilasta ja kytke masterissa **Salli client-ohjaus** pois.

```{admonition} Why hardened mode
:class: note
Everything a paired client sends is signed, checked and confirmed by the master. A treatment typed into the Nightscout website is not: anybody with write access to your Nightscout could add it. In hardened mode only signed commands can change what the master does.
```

---

(client-master-control-own-token)=
## The client's own Nightscout token

A client does not need an admin token. It only reads your Nightscout and sends its commands to the master through it; it uploads nothing itself. So the master gives each client a Nightscout token of its own, with just these rights:

- read everything,
- write to the `settings` collection, the channel to the master,
- snooze Nightscout alarms.

The token belongs to a Nightscout role named **`aaps-client`**, which the master creates the first time it needs it. Näet roolin ja käyttötunnisteet (nimeltään `aaps-` ja clientin nimi) Nightscout-sivustosi kohdassa **Admin tools**. Jos roolia muutetaan siellä, master palauttaa sen, kun se seuraavan kerran luo käyttötunnisteen tai kun avaat **Valtuutetut clientit** -näkymän.

How a client gets its token:

- **Set up with a QR code**: the token is in the code.
- **Paired with the PIN** (or paired before this existed): after pairing, the master sends the client its own token through the paired channel, encrypted. The client first checks that a login with it works, then uses it instead of the token it had. This needs an admin token on the master; without one, the client keeps its token, and its card on the master shows the red line.

**A client keeps its own token.** Once the master has seen a client write with its own token, it takes that client's commands only with that token. Toisella käyttötunnisteella kirjoitettu komento (esimerkiksi myöhemmin clientiin syötetty admin-käyttötunniste tai toisen clientin käyttötunniste) hylätään, vaikka client on yhdistetty pariksi, ja client näyttää viestin ”*Master hylkäsi sen: tämä puhelin kirjoittaa Nightscoutiin muulla kuin omalla käyttötunnisteellaan*”. Its card on the master says so in red. The client still shows as online, so you can see what is wrong. To fix it, remove the client on the master and add it again.

The master never deletes or changes a Nightscout token it did not make (one with other roles than `aaps-client`): those are yours. It deletes a client's own token when you remove the client.

---

## Using remote control

### Triggering an action from the client

Käytä clientiä täsmälleen kuten itse puhelinta: avaa **Hiilihydraatit**, **Insuliini**, **Tilapäinen tavoite**, **Profiili**, **Tilanteet**, **Hallinta**-paneeli jne. ja täytä arvot.

Kun vahvistat, client näyttää hetken tekstiä **”Yhdistetään masteriin…”**, **master** laskee ja rajoittaa toiminnon, ja client näyttää sitten **masterin oman vahvistuksen** – täsmälleen ne rivit, arvot ja värit, jotka master näyttäisi omalla näytöllään. Review them and tap **OK** to go ahead.

![Masterin laatima tilanteen vahvistus clientissä näytettynä](../images/v4/ClientMaster/confirmation_master_authored.png)

The same applies to a simple carbs entry — the amount shown for confirmation is the one the master computed:

![Carbs confirmation authored by the master](../images/v4/ClientMaster/carbs_confirmation_client.png)

After you confirm, the master executes the action once and the result is reflected back on the client.

### Insulin bolus from a client

This is the main new capability in v4. A bolus started on a client is **delivered by the master on its pump**; the master caps it against its own constraints, and the client shows **live delivery progress** while it runs (and an alarm if the pump reports a failure).

```{admonition} Boluses are always confirmed and capped on the master
:class: note
A client never decides the delivered amount on its own. The master recomputes and caps it, you confirm the master-authored amount, and only then is it delivered.
```

(clientmastercontrol-when-the-master-is-offline)=
### When the master is offline

If the master is not reachable (its phone is off/asleep, not connected to Nightscout, or websockets are down), control actions on the client are **blocked before anything is sent**, and you get a clear message. Nothing is half-applied.

![Client message when the master is offline](../images/v4/ClientMaster/master_offline_error.png)

The client re-checks reachability automatically and re-enables control once the master is back online.

(clientmastercontrol-wear-os-on-a-client)=

### Wear OS (watch) on a client

A watch paired to a **client** phone relays its actions through the client to the master (watch → client → master). The watch shows the **master's** confirmation lines and the real result, just like the phone. Setting up the watch is unchanged — see [Wear OS](../WearOS/WearOsSmartwatch.md).


<!-- 📷 SCREENSHOT NEEDED (optional): watch confirmation screen relayed from the master,
     and/or the "Contacting master" state on the watch. Requires a paired Wear OS device. -->

---

(client-master-config-prefs)=
## Changing configuration and preferences

Pairing does more than relay one-off actions — it also keeps the **configuration** and many **preferences** aligned between the master and its clients.

### Configuration (which plugins are active)

The active **plugins** (APS algorithm, sensitivity, smoothing, …) are chosen on the **master** and **mirrored** to every paired client. Clientissä nämä valinnat on merkitty pienellä **puhelinkuvakkeella** [Kokoonpano](#configuration_sync_icon)-näkymässä – muuta niitä masterissa, niin clientit seuraavat automaattisesti, ja päinvastoin.

Clientissä puhelinkuvake näkyy kohdissa *Tasoitus*, *Kalibrointi*, *Herkkyyden tunnistus* ja *APS* (synkronoidaan masterista), mutta ei kohdassa *Viestintä*:

![Clientin Kokoonpano-luettelo – puhelinkuvake merkitsee masterin kanssa synkronoidut luokat](../images/v4/ClientMaster/configuration_client.png)

Connection details that are unique to each device — most importantly the **NSClient Nightscout URL / access token** — are *not* synced. Each phone has its own; on a client they come from the master's QR code, or you set them yourself.

### Profiles

Your **profile list** is also kept in sync between the master and its paired clients. Pariksi yhdistetyssä clientissä **Hallinta → Profiili** näyttää samat profiilit kuin master; voit **muokata** profiilia tai **aktivoida** profiilin, ja – kuten kaikki muutkin komennot – muutos lähetetään **masterille**, toteutetaan siellä ja synkronoidaan takaisin.

The first time you activate a profile on a newly installed client, the client may show "*No insulin is in use yet*" and ask you to **select the insulin**. Valitse insuliini, joka on käytössä masterissa (masterin **Hallinta → Insuliiniasetukset** näyttää sen).

On a client that is **not paired**, the Profile screen is still available but **view-only**: the client shows the profiles it receives through Nightscout (it needs them for its own calculations), but there is no edit or activate button — there is no master to send the change to.

### Preferences

A subset of **preferences** is **bidirectional**: you can change them on the **master or on a paired client**, and the change is synchronized to the other side. When you change such a preference on a client, it is sent to the master over the signed channel, applied there, and the authoritative value is sent back — so what you see on the client is always what the master stored. If the same preference is changed on two devices at almost the same time, the **most recent edit wins**. For a setting with a slider, the new value is sent when you lift your finger.

Inside the settings, the same small **mobile icon** marks the individual preferences that are synced. Alla olevassa esimerkissä *Imeytymisen katkaisu* synkronoidaan (puhelinkuvake), kun taas asetukset ilman kuvaketta ovat laitekohtaisia:

![A plugin's settings — the mobile icon marks the synced preferences](../images/v4/ClientMaster/preferences_synced_icon.png)

```{admonition} The master must be online to change synced settings from a client
:class: note
Because the master is the authority for the stored value, editing a master-controlled configuration item or a bidirectional preference from a client requires the master to be **reachable**. When the master is offline those controls are disabled on the client (see [When the master is offline](#clientmastercontrol-when-the-master-is-offline)).
```

---

(client-master-control-security)=
## Security notes

```{admonition} How the channel is protected
:class: tip
- **Pairing secret**: the master hands it to the client once — protected by the PIN in a Nightscout document, or inside the QR code — and both store it encrypted.
- **A new secret right after pairing**: the client's first message after pairing starts a key exchange, and from then on both phones use a secret that never travelled. A secret that someone may have seen (a photographed QR code, a PIN offer read from Nightscout) is of no use afterwards. Phones paired before this existed do the same once after the update.
- **Every command is signed** (HMAC). The master rejects anything whose signature does not match a paired client.
- **Replay is prevented** by a per-client monotonic counter, and every command **expires** after a short time-to-live.
- **Least rights in Nightscout**: each client has its [own Nightscout token](#client-master-control-own-token), which can only read and write to the client-control channel. Once it has used it, the master takes its commands only with that token. Removing the client deletes it.
- **Vain allekirjoitetut muutokset**: [kovennetussa tilassa](#client-master-control-hardened-mode) master ei huomioi suoraan Nightscoutiin kirjoitettuja hoitomuutoksia.
- **The master signs what it shares**: the settings, the client list and the "master is alive" sign that the master puts in Nightscout for its clients carry the master's signature. A client takes them only when the signature is the master's, so another client's token cannot change them. The client learns the master's key when it pairs, or from the QR code for a phone that only reads Nightscout. A refused document shows in the NSClient log as "*✕ SETTINGS … refused*".
- **Sinä pysyt ohjaksissa**: anna kullekin clientille sen tarvitsema [rooli](#client-master-control-roles), peru clientin oikeudet yhdellä napautuksella tai poista kaikki käytöstä kytkimellä **Salli client-ohjaus**.
```

```{admonition} After restoring a backup
:class: warning
If a client is restored from a backup that rolls its command counter backwards, the master will reject its next commands as replays. Simply **unpair and pair again** to recover.
```

---

(client-master-control-troubleshooting)=

## Troubleshooting

For Nightscout / synchronization problems first see [Troubleshooting NSClient](../GettingHelp/TroubleshootingNsClient.md).

### Pairing

**The QR code options cannot be chosen in the New client dialog**

The dialog says why:

- *Not an admin token*: give the master an admin token of your Nightscout, or add the client with the **PIN**.
- *Ei yhdistetty*: odota, kunnes master näyttää **NSClientV3**:ssa tilan *connected*.

**"Nightscout has a token with this name and other rights"**

One of your own Nightscout tokens is called `aaps-` and this name. Choose another name for the client.

**"A client with this name is in the list already"**

Choose another name, or remove that client first.

**The client says "This code is from another AAPS version"**

Master and client must run the **same** version of **AAPS**. Update the older one.

**The client says "This code has expired"**

A code that pairs works for about two minutes. Add the client again on the master to get a new code.

**The client says "This phone is paired already"**

Pura ensin yhdistäminen (**Hallinta → Yhdistä pariksi masterin kanssa → Pura pariliitos**) ja skannaa sitten uudelleen. A **Nightscout only** code works on a paired phone too.

**Pairing is cancelled with "The pairing secret could not be stored"**

Nothing was changed. Start the pairing again. If it keeps failing, restart **AAPSClient** and try once more.

**The client says it is not paired**

Yhdistä uudelleen pariksi kohdasta **Hallinta → Yhdistä pariksi masterin kanssa**. Tarkista, että client on tilassa **Aktiivinen** masterin **Valtuutetut clientit** -luettelossa.

**Nothing happens after pairing**

Varmista, että **Salli client-ohjaus** on masterissa päällä (ON) ja että master on yhteydessä Nightscoutiin.

### Commands

**The client says the master is offline, or commands fail**

Check that:

- the master phone is awake and **AAPS** is running,
- both phones are connected in **NSClientV3**, to the same Nightscout site,
- **websockets** are enabled on both phones.

Websockets are **mandatory** for remote control from **AAPSClient**. If the websocket connection keeps dropping, remote control does not work. See [Troubleshooting NSClient](../GettingHelp/TroubleshootingNsClient.md).

**A command is rejected by the master**

The master checks every command again against its current state: for example, the chosen profile no longer exists, or the pump type does not match. Check on the master.

**Treatments entered on the Nightscout website are not applied**

Tämä on odotettua [kovennetussa tilassa](#client-master-control-hardened-mode). Enter them on a paired client instead.

### Nightscout tokens and settings

**The client says "The master refused it: this phone writes to Nightscout with another token than its own"**

The client used its own Nightscout token before and now writes with another one, for example after a token was typed into its Nightscout settings. Remove the client on the master and add it again (see [The client's own Nightscout token](#client-master-control-own-token)).

**The client's card shows "Uses the Nightscout token …" in red**

The client still writes with a token that has more rights than it needs. The master sends the client its own token after pairing, but only if the master has an admin token. Check the master's token, or set the client up again with a QR code.

**The NSClient log on the client shows "✕ SETTINGS … refused" and its settings no longer follow the master**

Somebody else wrote the master's settings document, or the master has a new key (for example after its data was cleared). A paired client takes the new key by itself the next time it connects to Nightscout. Puhelin, joka vain lukee Nightscoutia, tarvitsee masterin QR-koodin uudelleen (**Vain Nightscoutin luku → Näytä QR-koodi**).

**A client can no longer read Nightscout**

Its token was deleted, for example because the client was removed on the master. Add it again.

---


<!-- =====================================================================
     SCREENSHOTS STILL TO ADD:
       1. (optional) Wear OS confirmation relayed from the master
     Already included:
       - authorized_clients_master.png       (master: Allow client control, hardened mode, client card, + button)
       - authorized_clients_roles.png        (master: client card with roles, Read Nightscout only section)
       - new_client_master.png               (master: New client dialog, three ways and role row)
       - qr_code_master.png                  (master: pairing QR code with countdown, code blurred; console screenshot)
       - aapsclient_wizard_from_master.png   (client: Set up from the master wizard step)
       - pair_with_master_unpaired.png       (client: pairing screen, unpaired PIN entry)
       - pairing_pin_master.png              (master: one-time pairing PIN — expired demo PIN)
       - pair_with_master_client.png         (client: pairing screen, paired state)
       - confirmation_master_authored.png    (client: master-authored scene confirmation)
       - carbs_confirmation_client.png       (client: master-authored carbs confirmation)
       - master_offline_error.png            (client: master-offline message)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
