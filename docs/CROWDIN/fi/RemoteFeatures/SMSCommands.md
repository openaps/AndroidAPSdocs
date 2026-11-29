# SMS Commands

```{contents} Table of contents
:depth: 2
```

Most remote adjustments (temp targets, carbs, profile switches and, once the client is paired, boluses) can be made with the [**AAPSClient** app](../RemoteFeatures/RemoteMonitoring.md) on an Android phone with an internet connection, see [Master ↔ Client control](#client-master-control) (an iPhone version of **AAPSClient** is in development, see [AAPSClient](AapsClient.md)). SMS commands remain an alternative that works without internet, and the only remote option if you use an iPhone as a follower and do not have **AAPSClient** yet.

**SMS commands are really useful:**
1. For routine remote control

2. If you want to remotely bolus insulin without a paired **AAPSClient**

3. In a region of poor internet reception, where text messages are able to get through, but data/internet phone reception is limited. This is very useful when going to remote areas (e.g. camping, skiing).

4. If your other method of remote control (**AAPSClient**) is temporarily not working

## Safety First

Jos otat **SMS-viestintä** -lisäosan käyttöön **AAPS**:ssä, muista, että puhelin, josta etäkomentoja annetaan, voidaan varastaa ja/tai joku muu voi käyttää sitä. Always lock your phone handset with at least a PIN. A strong password and/ or biometric lock are highly recommended, and ensure this is different from your APK Master password (the password which is required to export **AAPS** settings).

Additionally, it is recommended to allow a [second phone number](#SMSCommands-authorized-phone-numbers) for SMS commands. This way, you can use the second number to [disable](#SMSCommands-other) SMS communicator in case your main remote phone gets compromised.

The default minimum time delay between bolus commands is 15 minutes, counted from the moment the pump accepts a bolus. For safety reasons, you have to add at least two authorised phone numbers to change this to a shorter time delay. If you try to remotely bolus again within 15 minutes of the previous bolus, you will receive the response “Remote bolus not available. Try again later”

AAPS will also inform you by text message if your remote commands, such as a bolus or a profile change, have been carried out. It is advisable to set this up so that confirmation texts are sent to at least two different phone numbers in case one of the receiving phones is stolen.

**If you bolus through SMS Commands, you must enter carbs separately (second SMS, AAPSClient...)!** If you fail to do so, the IOB would be correct with too low COB, potentially leading to not performed correction bolus as **AAPS** assumes that you have too much active insulin.

For the sensitive commands, an authenticator app with a time-based one-time password must be used to increase safety.

If you want to remove the ability of a caregiver phone to send SMS commands, use the emergency button “[Reset Authenticators](#sms-commands-authenticator-setup)” in **AAPS** or send the SMS command “[SMS stop](#SMSCommands-other)”. By resetting authenticators you make ALL the caregivers' phones invalid. You will need to set them up again.

## Setup SMS commands

```{contents} The overall process is as follows
:depth: 1
:local: true
```

(sms-commands-authenticator-setup)=
### Authenticator setup

Two-factor authentication is used to improve safety.

On the caregiver phone, download (from the App store or Google play) and install an Authenticator app. Popular free apps are:
  - [Authy](https://authy.com/download/)
  - Google Authenticator - [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) / [iOS](https://apps.apple.com/de/app/google-authenticator/id388497605)
  - [LastPass Authenticator](https://lastpass.com/auth/)
  - [FreeOTP Authenticator](https://freeotp.github.io/)

These Authenticator apps produce a time-limited, one-time 6-digit password, similar to mobile banking or shopping. You can use an alternative Authenticator app, as long as it supports RFC 6238 TOTP tokens. The Microsoft Authenticator does not work.

### Check phone settings

On your phone, go to **Apps > AAPS > Permissions**. Make sure **SMS** and **Phone** are allowed.

![image](../images/remote_control_and_following/remote-control-08.png)

```{admonition} "App was denied access to SMS"
:class: tip
Android can block the **SMS** permission for apps that were not installed from an app store, like **AAPS**. Jos näet tämän viestin antaessasi **SMS**-luvan, avaa puhelimen **Asetukset > Sovellukset > AAPS**, napauta oikean yläkulman **⋮**-valikkoa ja valitse **Salli rajoitetut asetukset**. Then grant the **SMS** permission again.
```

![App was denied access to SMS](../images/remote_control_and_following/sms_permission_restricted.png)

### Date and time syncing

The time on both phones must be synchronized. Best practice is set automatically from network. Time differences might lead to authentication problems.

On both the **AAPS** phone and the caregiver phone, check the date and time are synched. Exactly how you do this depends on your specific device, you may need to try out different settings.

Example (for Samsung S23): **Settings > General management > Date and time**: make sure that **Automatic date and time** is checked.

Some options may be greyed out, due to needing admin via a family account if the phone has been set up as a child account. This date and time setting is called “set automatically” on a caregiver/parent iPhone. If you are not sure if you have synched the handsets, don’t worry, you can set up the SMS commands and troubleshoot afterward if it seems to be causing problems (ask for help if needed).

### AAPS settings

Kun puhelimen asetukset on tarkistettu, siirry itse **AAPS**-sovelluksessa kohtaan [**Kokoonpano** → **Viestintä**](../SettingUpAaps/ConfigBuilder.md) ja ota **SMS-viestintä** -lisäosa käyttöön.

Avaa **SMS-viestintä** -asetukset.

Ota käyttöön **Salli etäkomennot SMS-viesteillä**. Asetukset **Pakollinen lisä-PIN kertakäyttökoodin lopussa** ja **Todennussovelluksen määritys** tulevat näkyviin vasta, kun tämä on otettu käyttöön:

![SMS Communicator settings](../images/remote_control_and_following/sms_communicator_settings.png)

(SMSCommands-authorized-phone-numbers)=
#### Allowed phone numbers

Enter the caregiver phone number(s). Include the country code and exclude the first “0” of the phone number, as shown in these examples:
* UK phone number: +447976304596
* US phone number: +11234567890
* FR phone number:  +33612344567
* _etc._

Note that the “+” in front of the number may or may not be required based on your location. Selvitä tämä lähettämällä testiviesti: vastaanotettu muoto näkyy **SMS-viestintä** -lisäosan näkymässä (**Kokoonpano** → **Viestintä** → **SMS-viestintä** → **Avaa lisäosa**).

If you have more than one phone number to add, separate them by semicolons, with **NO space between numbers** (this is critical!). Select **OK**:

![Allowed phone numbers](../images/remote_control_and_following/sms_allowed_numbers.png)

#### Etäboluksen vähimmäisväli

- You can define the minimum delay (in minutes) between two boluses issued via SMS.
- For safety reasons you have to add at least two authorized phone numbers to edit this value.

#### Pakollinen lisä-PIN kertakäyttökoodin lopussa

For safety reasons, the reply code must be followed by a PIN. Choose a PIN which you (and any other caregivers) are going to use at the end of the authenticator code when the SMS command is sent.

PIN requirements are:

* at least 6 digits
* digits only

For a safer PIN, do not use the same digit many times (_e.g._ 111111) or a sequence (_e.g._ 123456).

![Pakollinen lisä-PIN kertakäyttökoodin lopussa](../images/remote_control_and_following/sms_pin.png)

#### Authenticator setup

* Napauta **Todennussovelluksen määritys** ja noudata näytön vaiheittaisia ohjeita.
* Open your installed authenticator app on the _caregiver’s phone_, set up a new connection and
* Use the caregiver phone to scan the QR code shown under **Scan code to setup AAPS OTP codes**.

![Authenticator setup with QR code](../images/remote_control_and_following/sms_authenticator_setup.png)

* Kirjoita kohdan **Testaa kertakäyttöistä salasanaa** alla kenttään **Tarkistettava koodi** omaisen puhelimen todennussovelluksen kertakäyttökoodi ja sen perään PIN-koodisi:

Example:
* The token from the authenticator app is 457051
* Your mandatory PIN is 2401
* Code to check: 4570512401

Jos syöte on oikein, punainen teksti ”VÄÄRÄ PIN” muuttuu automaattisesti vihreäksi ”OK”-tekstiksi. **There is no button you can press!** The process is now complete, there is no “OK” button you need to press after entering the code:

![Test One-Time-Password and Reset Authenticators](../images/remote_control_and_following/sms_authenticator_test.png)

You should now be set up with SMS commands.

Käytä **Todennussovelluksen määritys** -näkymän alareunan **Nollaa todennussovellukset** -painiketta, jos haluat poistaa määritetyt todennussovellukset. (By resetting authenticator you make ALL already provisioned authenticators invalid. You will need to set them up again.)

## SMS commands usage

### First steps using SMS commands

1)  To check you have set everything up correctly, test the connection by typing “bg” as an SMS message from the caregiver phone to the **AAPS** phone. You should get a response similar to that shown here:

![image](../images/remote_control_and_following/remote-control-06.png)

If you don't receive any response, check the [Troubleshooting](#SMSCommands-troubleshooting) section below.

2)  Now try an SMS command that requires the authenticator, _e.g._ “target hypo”. The caregiver’s phone will receive a text back, prompting you to enter the **six-digit authenticator password** from the authenticator app, followed by the additional secret **PIN** known only by caregivers/followers (a string of twelve digits in total, assuming your PIN has 6 digits).

When you try sending an SMS command for the first time, try it in the presence of the **AAPS** phone, to see how it works:

![image](../images/remote_control_and_following/remote-control-16.png)

The caregiver’s phone will receive an SMS in reply from **AAPS** to confirm if the remote SMS command has been carried out successfully.

If your command is successful, you will receive a reply to confirm this. If there is a problem you will receive an error message. See [Troubleshooting](#SMSCommands-troubleshooting) below for common errors.

**Hint**: It can be useful to have unlimited SMS on your phone plan (for each phone used) if a lot of SMS will be sent.

### Delivering mealtime boluses through SMS commands

Remote bolusing of insulin can be done via **SMS Commands** or through a paired **AAPSClient** (see [Master ↔ Client control](#client-master-control)); it cannot be done through the Nightscout website. Carbs can be announced through SMS or **AAPSClient** as well. With SMS, it is not possible to send both carbs and insulin commands in one single SMS message. These commands must be sent separately as follows:

1)  Lähetä insuliinibolus (_esim._”bolus 2” antaa 2 yksikön boluksen) SMS-komennolla; tämä vastaa **AAPS**:n kohtaa **Hoidot** → **Insuliini**. 2)  Send the carbs (_e.g._ “carbs 20” will announce 20g of carbs). Tämä vastaa **AAPS**:n kohtaa **Hoidot** → **Hiilihydraatit**.

To avoid hypos, it is a good idea to start conservatively, by bolusing **less insulin** than would be needed according to your carb ratio, because you are not taking into account the current glucose level or glucose trend.

**The order in which you send these commands is important**. If you announce a large amount of carbs by any route, and have SMBs enabled, **AAPS** may immediately respond by giving a partial bolus of insulin. So, if you then try to send an insulin bolus _after_ announcing the carbs, you may have a frustrating delay and a “bolus in progress” message, and you then need to check what has been given as an SMB. Or, if you do not realise an SMB is being delivered, and your own subsequent bolus is also successful, too much insulin may be delivered for the meal overall. Therefore, if bolusing for meals remotely, always send the insulin bolus _before_ the carb announcement. If you prefer, you can combine **AAPSClient** with SMS commands: carbs entered on a paired **AAPSClient** need no authentication code and are therefore quicker than SMS commands. Nightscout-verkkosivulla kirjattuja hiilihydraatteja tai muita hoitoja **ei** oteta käyttöön, kun client-ohjaus on päällä; **AAPS** on silloin [kovennetussa tilassa](#client-master-control-hardened-mode).

(SMSCommands-commands)=
## Commands

```{contents} List of command groups
:depth: 1
:local: true
```

Commands must be sent in English, the response will be in your local language if the response string is already [translated](#translations-translate-strings-for-AAPS-app). The commands are not case-sensitive, you can use lower or upper case.

![SMS Commands Example](../images/remote_control_and_following/SMSCommands.png)

The **SMS Commands Tables** below show all the possible SMS commands. _Example values_ are given, to aid understanding. The commands have the same range of possible values (targets, percent profile etc.) which are allowable in the **AAPS** app itself.

(authentication-or-not)=
### Authentication or not?

Some SMS commands give an immediate response, and some SMS commands require strong **authentication** through the Authenticator app. Yksinkertainen kysely, kuten ”**VS**” (joka pyytää nykyisen glukoosiarvon), on nopea kirjoittaa, ei vaadi tunnistautumista ja palauttaa alla näkyvät **AAPS**:n tilatiedot:

![image](../images/remote_control_and_following/remote-control-06.png)

Commands which need more security require a code to be entered, for example:

![SMS authenticated](../images/remote_control_and_following/remote-control-07.png)

The *Auth* column in the tables below, indicates whether such a strong authentication is required for each command.

### CGM data

| Command    | Auth | Function & *Response*                                                                                                                                                                                                             |
| ---------- | ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BG         | No   | Returns: last BG, delta, IOB (bolus and basal), COB<br/>*Last BG: 5.6 4min ago, Delta: -0,2 mmol, IOB: 0.20U (Bolus: 0.10U Basal: 0.10U)*                                                                                   |
| CAL 5.6/90 | Yes  | Will calibrate the CGM with a value of 5.6/90<br/>(use the value appropriate to your glucose units)<br/>Works only if properly set-up in **AAPS**.<br/>*Calibration sent. Receiving must be enabled in xDrip+.* |

### Pump

| Command              | Auth | Function & *Response*                                                                                |
| -------------------- | ---- | ---------------------------------------------------------------------------------------------------- |
| PUMP                 | No   | LastConn: 1 min ago<br/>Temp: 0.00U/h @11:38 5/30min<br/>IOB: 0.5U Reserv: 34U Batt: 100 |
| PUMP DISCONNECT *30* | Yes  | To disconnect pump for *30* minutes                                                                  |
| PUMP CONNECT         | Yes  | Pumppu yhdistetty uudelleen                                                                          |

### Basal

| Command           | Auth | Function & *Response*            |
| ----------------- | ---- | -------------------------------- |
| BASAL 0.3         | Yes  | To start basal 0.3U/h for 30 min |
| BASAL 0.3 20      | Yes  | To start basal 0.3U/h for 20 min |
| BASAL 30%         | Yes  | To start basal 30% for 30 min    |
| BASAL 30% 50      | Yes  | To start basal 30% for 50 min    |
| BASAL STOP/CANCEL | Yes  | To stop temp basal               |

Some pumps take a temp basal only in percent, others only in U/h. Jos käytät toista muotoa, **AAPS** vastaa *”Tämä pumppu hyväksyy tilapäisen basaalin vain prosentteina, ei U/h-arvona.”* (tai päinvastoin) eikä aseta mitään. The duration must be a multiple of your pump's temp basal duration step.


### Loop

| Command           | Auth | Function & *Response*                                                                                                                                                                                                                                                                        |
| ----------------- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LOOP STATUS       | No   | Vastaus riippuu todellisesta tilasta:<br/> - *Loop ei ole käytössä*, jos loop on pois käytöstä<br/> - *Loop on käytössä*, jos loop on closed, open tai LGS<br/> - *Pumppu irrotettu*, jos pumppu on irrotettu<br/> - *Keskeytetty (10 min)*, jos loop on keskeytetty |
| LOOP STOP/DISABLE | Yes  | Pumppu palaa ohjelmoituun basaalitasoon.<br/>*Loop on poistettu käytöstä*                                                                                                                                                                                                              |
| LOOP SUSPEND 20   | Yes  | *Loop keskeytetty*                                                                                                                                                                                                                                                                           |
| LOOP RESUME       | Yes  | *Loopia jatkettu*                                                                                                                                                                                                                                                                            |
| LOOP CLOSED       | Yes  | *Current running mode: Closed Loop*                                                                                                                                                                                                                                                          |
| LOOP LGS          | Yes  | *Nykyinen käyttötila: Low Glucose Suspend*                                                                                                                                                                                                                                                   |

### Bolus

Remote bolus is not allowed within 15 min (this value is editable only if 2 phone numbers added) after last bolus command or remote commands! In this case, the response would be *Remote bolus not available. Try again later.* This response is also sent when the pump is currently delivering a bolus.

| Command              | Auth | Function & *Response*                                                                                                                                             |
| -------------------- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BOLUS 1.2            | Yes  |                                                                                                                                                                   |
| BOLUS 0.60 MEAL      | Yes  | Delivers the specified 0.60U bolus<br/>**and** sets the [Eating Soon TempTarget](#TempTargets-eating-soon-temp-target)                                      |
| CARBS 5              | Yes  | To enter 5g, without a bolus                                                                                                                                      |
| CARBS 5 17:35/5:35PM | Yes  | To enter 5g at 17:35.<br/>The acceptable time format depends<br/> on the time setting (12h/24h) on the phone.                                         |
| EXTENDED 2 120       | Yes  | To start extended bolus 2U for 120 min.<br/>Only for [compatible pumps](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only). |
| EXTENDED STOP/CANCEL | Yes  | To stop extended bolus                                                                                                                                            |

### Profile

| Command        | Auth | Function & *Response*                                                                                                                                        |
| -------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| PROFILE STATUS | No   | Current profile and percentage                                                                                                                               |
| PROFILE LIST   | No   | The current list of profiles in **AAPS**, e.g.:<br/>1. Profile1<br/> 2. Profile2                                                                 |
| PROFILE 1      | Yes  | To switch profile to profile 1 in the list.<br/>Use the numbers as returned by the **PROFILE LIST**,<br/>not the profile names as you saved them |
| PROFILE 2 30   | Yes  | To switch profile to Profile2 30%                                                                                                                            |

The percentage must be between 30 and 250 %, as in the app. A value outside this range is refused before you are asked for the authentication code.

### Temporary Targets

| Command                   | Auth | Function & *Response*                     |
| ------------------------- | ---- | ----------------------------------------- |
| TARGET MEAL/ACTIVITY/HYPO | Yes  | To set the Temp Target MEAL/ACTIVITY/HYPO |
| TARGET STOP/CANCEL        | Yes  | To cancel Temp Target                     |


(SMSCommands-other)=
### Other

| Command          | Auth | Function & *Response*                                                                                                                                                                                                                                                  |
| ---------------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RESTART          | Yes  | Restarts AAPS. Useful if you got issues that normally is resolved with a restart.                                                                                                                                                                                      |
| SMS DISABLE/STOP | Yes  | To disable the SMS Remote Service, reply with the code.<br/>Keep in mind that you'll be able to reactivate it directly<br/>from the **AAPS** master smartphone only.                                                                                       |
| HELP             | No   | Returns all functions available for interrogation:<br/>BG, LOOP, PUMP, BASAL, BOLUS, EXTENDED, CAL, PROFILE, TARGET, SMS, CARBS, HELP, RESTART<br/>Send further ***HELP ***FUNCTION****** command to list<br/>all options available in this section. |
| HELP BOLUS       |      | *BOLUS 1.2<br/>BOLUS 1.2 MEAL*                                                                                                                                                                                                                                   |

(SMSCommands-troubleshooting)=
## Troubleshooting and FAQ

```{contents} List of questions and issues
:depth: 1
:local: true
```

### What _can’t_ we do with SMS commands?

1)  **You cannot set a _temporary_ profile switch** (so for example, setting "profile exercise" for 60 minutes), although you can permanently switch to “profile exercise”. Temporary profile switches can instead be set through **AAPSClient**.

2)  **You cannot cancel automations** or **set user-defined targets** but there are approximate solutions: As an example, imagine the normal profile target is 5.5. You have set an automation in AAPS, to always set a high target of 7.0 between 2.30pm and 3.30pm because of a sports class in school, and a condition of the automation is that “no temp target exists”. This week, you have been told at short notice that the sports class is cancelled, and is being replaced by a pizza-eating session, but your kid is already at school with the **AAPS** phone. If the high temporary target of 7.0 is started by the automation, and you cancel it (on the **AAPS** phone, or remotely) the conditions for the automation are still met and **AAPS** will simply set the high target again, a minute later.

**Jos pääsisit käsiksi AAPS-puhelimeen**, voisit poistaa automaation käytöstä tai muokata sitä, tai jos et halua tehdä niin, voisit yksinkertaisesti asettaa uuden tilapäisen tavoitteen 5,6 60 minuutiksi painamalla päänäkymän tavoitetta tai valitsemalla **Hallinta** → **Tilapäinen tavoite**. This would prevent the automation from setting the high target of 7.0.

**If you don’t have access to the AAPS phone** SMS commands can be used for an approximate fix: for example, by using the command “target meal” to set a target of 5.0 for 45 mins (other default targets are 8.0 for activity or hypo, see Table). However, with SMS commands you cannot specify a _specific_ value target value (of 5.6 for 60 minutes, for example), you would need to use **AAPSClient** to do this.

### What happens if I change my mind about a command I have just sent?

**AAPS** will only deliver on the most recent command. So, if you type “bolus 1.5”, and then, without authenticating, you send a new command “bolus 1”, it will ignore the earlier 1.5 command. **AAPS** will always send the caregiver's phone a response to confirm what the SMS command is before you are prompted to enter the authentication code, as well as a response following the action.

### Why didn't I get a response to an SMS command?

It could be for one of these reasons:

1)  The message has not got through to the phone (network issues). 2)  **AAPS** is still in the process of processing the request (_e.g._ a bolus, which can take some time to deliver depending on your bolus rate). 3)  The **AAPS** phone does not have a good Bluetooth connection to the pump when the command is received, and the command has failed (this usually creates an alarm on the **AAPS** phone).

### No response whatsoever for SMS commands

On the caregiver phone and/or **AAPS** phone, try disabling the following options :
* **Send as chat message** ![Disable SMS as chat message](../images/remote_control_and_following/SMSdisableChat.png)
* If using Android Messages App or Google Messages App, disable RCS messaging:
  - open the specific SMS conversation in Messages
  - Select the options ellipsis in the top right corner
  - select "Details"
  - Activate "Only send SMS and MMS messages" ![Disable RCS as chat message](../images/remote_control_and_following/SMSdisableRCS.png)

### Errors carrying out commands

There are several possible reasons the command may not be successful:

* SMS commands setup isn’t complete/correct
* You sent a command which had an incorrect format (like “disconnect pump 45” instead of “pump disconnect 45”)
* You used an incorrect, or expired authenticator code (it is usually good to wait a few seconds for a fresh code, if the current one is about to expire)
* The code+PIN was OK, but there was a delay in the SMS leaving/arriving, which led **AAPS** to calculate that the authenticator code had expired
* The **AAPS** phone is out of range/contact with the pump
* The system is already busy delivering a bolus

Common errors are shown in the examples below:

![image](../images/remote_control_and_following/remote-control-17.png)

### How can I stop a command once it has been authenticated?

You can't. However, you can cancel a bolus sent by SMS on the **AAPS** phone itself, by simply cancelling it on the bolusing popup, if you are quick. Many SMS commands (apart from bolusing and carb announcements) can be easily reversed, or actions taken to mitigate unintended effects if a mistake is made.

For errors in bolusing and carb announcements, you can still take action. For example, if you have announced 20g carbs but your child only eats 10g and you (or an onhand caregiver) is unable to delete the treatment in the **AAPS** phone directly, you could set a high temporary target, or set a reduced profile, to encourage **AAPS** to be less aggressive.

### Multiple SMS

If you receive the same message repeatedly (_e.g._ a profile switch) you may have accidentally set up a looping condition with other apps. This could be xDrip, for example. If so, please ensure that xDrip (or any other app) does not upload treatments to NightScout.

If the other app is installed on multiple phones make sure to deactivate upload on all of them.

(sms-commands-too-many-messages)=
### I am getting far too many text messages from SMS Commands. Can I reduce the frequency, or make them stop?

Using SMS commands may generate a lot of automated messages from the **AAPS** phone to the caregiver’s phone. Saat myös viestejä, esimerkiksi ”Pumpun basaaliprofiili päivitetty”, jos **AAPS**:ssä on automaatioita. It can be useful to have unlimited SMS allowance on your **AAPS** phone plan (and for each caregiver phone used) if a lot of SMS will be sent, and to deactivate SMS notifications, alarms or vibrations on all phones. It is not possible to use SMS commands and not receive these updates. Because of this, you may want an alternative way to communicate directly with your child (if they are old enough), instead of SMS. Common alternative communication apps used by **AAPS** caregivers include WhatsApp, LINE, Telegram, and Facebook Messenger.

”Pumpun basaaliprofiili päivitetty” -tekstiviestin voi poistaa käytöstä, kun profiilin muutos on tullut Nightscoutista. To do this, create a file named **exactly** `do_not_send_sms_on_profile_change` in the `extra` dir of your AAPS directory.
