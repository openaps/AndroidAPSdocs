(omnipod5)=
# Omnipod 5

Disse instruksjonene gjelder bruk av **Omnipod 5**-poder med **AAPS**.

```{admonition} In development
:class: warning
Omnipod 5-driveren er under utvikling. Den er ikke en del av en utgitt **AAPS**-versjon ennå, og kjører bare i testbygg. Skjermbilder og steg på denne siden kan fortsatt endres før utgivelsen.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Slik bruker AAPS Omnipod 5

Omnipod 5-driveren virker nesten på samme måte som [Omnipod DASH-driveren](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** kobler seg til poden via Bluetooth på telefonen. Du trenger ingen RileyLink eller annen bro-enhet.
- **AAPS** kobler seg bare til for å sende en kommando (for eksempel en bolus eller en **midlertidig basal**) eller for å lese pod-statusen, og kobler fra rett etterpå.
- **AAPS** styrer poden som en vanlig pumpe: den setter basaldosene, **midlertidige basaler**, boluser og **SMB-er**. Podens egen automatiske modus brukes aldri.
- Dosene og grensene er de samme som for DASH: boluser i steg på 0,05 E, basaldoser i steg på 0,05 E/t (minst 0,05 E/t), **midlertidige basaler** opptil 30 E/t i opptil 12 timer.
- Forlengede boluser støttes ikke.

Den viktigste forskjellen fra DASH er det **personlige sertifikatet**. **AAPS** trenger det for å koble seg sammen med en Omnipod 5-pod. Du henter det én gang, før du aktiverer den første poden din, ved å logge inn med GitHub-kontoen din (se [Hent Omnipod 5-sertifikatet ditt](#omnipod5-certificate)).

(omnipod5-requirements)=
## Krav

- Omnipod 5-poder.
- En kompatibel Android-telefon med Bluetooth Low Energy (se [Telefoner](../Getting-Started/Phones.md)).
- Et **AAPS**-bygg som inneholder Omnipod 5-driveren.
- En [GitHub-konto](#omnipod5-github-account) med en bekreftet e-postadresse, som er minst 7 dager gammel.
- Internettforbindelse på telefonen første gang du aktiverer en pod.
- En støttet [kontinuerlig glukosemåler (CGM)](../Getting-Started/CompatiblesCgms.md), koblet til **AAPS** som vanlig.

### Sikkerhet først

Ikke koble **AAPS** til en pod for første gang uten:

1. Ekstra poder (3 eller flere).
2. Ekstra insulin og utstyr for injeksjoner.
3. En Omnipod 5-kontroller eller -app som virker, i tilfelle **AAPS** svikter.

### Poden snakker bare med AAPS

Enheten som aktiverer en pod, er den eneste enheten som kan styre den. Når **AAPS** har aktivert en pod, kan du ikke bruke Omnipod 5-kontrolleren eller -appen din med den poden. Behold likevel kontrolleren eller appen din, som reserve for neste pod.

### Poden fortsetter å levere insulin uten AAPS

Ved aktiveringen programmerer **AAPS** basaldosene fra den aktive [**profilen**](../SettingUpAaps/YourAapsProfile.md) din inn i poden. **Midlertidige basaler** som **AAPS** setter, varer i en begrenset tid. Hvis telefonen mister kontakten med poden, går poden tilbake til disse basaldosene når den **midlertidige basalen** slutter.

### Grenser for profilen

De samme grensene som for DASH gjelder:

- **AAPS**-profiler støtter bare basaldoser som starter på hel time. En dose som starter kl. 09:30, må flyttes til 09:00 eller 10:00.
- Basaldoser på 0 E/t støttes ikke i en **profil**. Bruk i stedet en **midlertidig basal** på null, **Koble fra pumpen** eller **Pause loop**.

(omnipod5-select)=
## Velg Omnipod 5 i AAPS

1. Åpne **menyen** (☰) øverst til venstre på hovedskjermen, og velg **Konfigurasjon**.
2. Trykk på **Pumpe**, og velg **Omnipod 5** (*«Pumpeintegrasjon for Omnipod 5.»*).
3. Kortet **Omnipod 5** viser nå to knapper:
   - **Innstillinger** åpner [Omnipod 5-innstillingene](#omnipod5-settings).
   - **Åpne plugin** åpner [Omnipod 5-pumpeskjermen](#omnipod5-pump-screen).

![Omnipod 5-pluginen valgt under Konfigurasjon > Pumpe](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Omnipod 5-pumpeskjermen

Åpne den med **Administrer** > **Pumpe**, eller med **Åpne plugin** på kortet **Omnipod 5**. Her aktiverer og deaktiverer du poder, oppdaterer pod-statusen og ser på pod-historikken.

Uten en aktiv pod viser feltet **Pod-status** **Ingen aktiv Pod**, og knappen **Aktiver Pod** vises:

![Omnipod 5-pumpeskjermen uten en aktiv pod](../images/v4/Pumps/omnipod5_pump_screen.png)

Med en aktiv pod viser skjermen informasjon om poden og knappen **Deaktiver Pod**:

![Omnipod 5-pumpeskjermen med en aktiv pod](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Feltene og knappene er de samme som på DASH-pumpeskjermen: se [Felter](#omnipod-dash-tab) og listen over knapper under den. Noen merknader:

- **Leveringsstatus** vises bare i bygg med engineering mode.
- **Reservoar** viser *Over 50,00 E igjen* til poden har mindre enn 50 enheter igjen. Deretter viser det den nøyaktige mengden.
- Etter en pod-feil viser feltet **PDM-varsel** feilen slik Omnipod 5-appen ville ha vist den, for eksempel *Blokkering oppdaget*, *Podden er tom for insulin*, *Podden er utløpt*, *Podden er slått av* eller *Pod-feil*.
- Det finnes ingen knapp for å sette poden på pause. For å stoppe insulinleveringen en stund setter du en **midlertidig basal** på null.

Ikonet **Innstillinger** (tannhjul) øverst til høyre åpner [Omnipod 5-innstillingene](#omnipod5-settings).

(omnipod5-certificate)=
## Hent Omnipod 5-sertifikatet ditt

**AAPS** trenger et personlig sertifikat for å koble seg sammen med Omnipod 5-poder. Du henter det én gang, ved å logge inn med GitHub. Etter det kan du aktivere nye poder uten internettforbindelse.

Du trenger ikke å starte dette steget selv: når du trykker på **Aktiver Pod** og det ikke er installert noe sertifikat ennå, åpner **AAPS** først skjermen **Importer sertifikat**.

(omnipod5-github-account)=
### GitHub-kontoen din

Bruk GitHub-kontoen som du bruker til å bygge **AAPS**. Kontoen må:

- ha en **bekreftet e-postadresse**: du må ha klikket på bekreftelseslenken som GitHub sendte deg,
- være minst **7 dager gammel**.

Hvis du ikke har en GitHub-konto ennå, se [Bygge AAPS](../SettingUpAaps/BuildingAaps.md). Lag den minst en uke før du planlegger å starte med Omnipod 5.

### Steg

1. Sørg for at telefonen er koblet til internett. Åpne Omnipod 5-pumpeskjermen, og trykk på **Aktiver Pod**.

   Hvis det ikke er noen internettforbindelse, viser **AAPS** *Kan ikke koble til. Du trenger en internettforbindelse for å hente Omnipod 5-sertifikatet ditt.* Koble telefonen til internett, og trykk på **Prøv igjen**.

   ![Skjermen Importer sertifikat uten internettforbindelse](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Skjermen **Importer sertifikat** åpnes og laster inn siden **Connect O5 to AAPS**. Les den, og trykk på **Sign in with GitHub** (logg inn med GitHub).

   GitHub-innloggingen din brukes bare til dette steget. Den blir ikke lagret av **AAPS**.

   ![Siden Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. GitHub-innloggingssiden åpnes: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager er tjenesten som utsteder sertifikatet ditt. Skriv inn GitHub-brukernavnet eller e-postadressen din og passordet ditt, og trykk på **Sign in**.

   ![GitHub-innloggingssiden](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Hvis du bruker tofaktorautentisering på GitHub, bekrefter du innloggingen slik du vanligvis gjør. Åpne for eksempel GitHub Mobile-appen, og skriv inn sifrene som vises på telefonen.

   ![GitHub-siden for tofaktorautentisering](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Et øyeblikk vises *You are being redirected to the authorized application* (du blir sendt videre til den autoriserte applikasjonen). Vent: du trenger ikke å trykke på lenken.

   ![Siden for videresending](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** viser *Omnipod 5-sertifikatet er importert*, og aktiveringsveiviseren åpnes på steget **Fyll Pod**. Fortsett med [Aktiver Pod](#omnipod5-activate-pod), steg 2.

GitHub sender deg en e-post om at en tredjepartsapplikasjon (*OSAID Keymanager*) med tilgangen *user:email* er autorisert for kontoen din. Dette er forventet: tjenesten leser bare e-postadressen din for å kontrollere kontoen din.

![E-posten fra GitHub etter innloggingen](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Sertifikatet lagres kryptert på telefonen. Det er ikke en del av de eksporterte innstillingene. Etter en ny installasjon av **AAPS** eller på en ny telefon ber **AAPS** deg om å logge inn med GitHub igjen neste gang du trykker på **Aktiver Pod**. Sørg for at telefonen har internettforbindelse i det øyeblikket.
```

(omnipod5-activate-pod)=
## Aktiver Pod

1. Åpne Omnipod 5-pumpeskjermen (**Administrer** > **Pumpe**), og trykk på **Aktiver Pod**.

   Første gang ber **AAPS** deg først om å [hente sertifikatet ditt](#omnipod5-certificate).

   Hvis du aldri har aktivert en **profil** i **AAPS** før, viser veiviseren først steget **Profil kreves**: velg profilen som skal brukes ved aktivering, og fortsett.

2. På steget **Fyll Pod** fyller du en ny pod med nok insulin til 3 dager, **minst 80 enheter**. Lytt etter to pip fra poden: de betyr at minstemengden på 80 enheter er fylt. Tøm fyllesprøyten helt, også etter de to pipene. Ikke fjern kanylehetten på poden ennå.

   ***MERK:** Priming av poden bruker omtrent 3–10 enheter. Husk dette når du beregner hvor mye insulin du trenger til 3 dager.*

   Hold den nye poden nær telefonen, og trykk på **Neste**.

   ![Steget Fyll Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Hvis du bruker mer enn ett insulin i **AAPS**, vises steget **Velg insulin**. **Vil bli aktivert** viser insulinet som **AAPS** vil bruke. Hvis du fylte poden med et annet insulin, trykk på **Endre** og velg det. **AAPS** utfører et **Profilbytte** med dette insulinet når aktiveringen er ferdig. Trykk på **Neste**.

   ![Steget Velg insulin](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. På steget **Initialiser Pod** parer **AAPS** seg med den nye poden og primer den. Du hører et klikk, deretter en rekke tikkelyder mens poden primer seg selv. Når dette er ferdig, vises knappen **Neste**. Trykk på **Neste**.

   ![Steget Initialiser Pod under sammenkoblingen](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Steget Initialiser Pod når det er ferdig](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Hvis en feil som *Skanningen mislyktes* eller *Fant for mange pods* vises, trykk på **Prøv på nytt**. Ved *Fant for mange pods* går du først bort fra andre poder som venter på å bli aktivert.

5. Hvis du administrerer rotasjon av pumpested i **AAPS** (**Administrer pumpe-stedsrotasjon** i innstillingene for [Rotasjon av sted](#Aapsscreens-site-rotation)), vises steget **Stedplassering**. Trykk på stedet der du skal plassere poden på kroppsdiagrammet, og trykk på **Neste**, eller trykk på **Hopp over**.

   ![Steget Stedplassering](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Gjør klar infusjonsstedet: vask hendene, rengjør huden med såpe og vann eller en spritserviett, og la den tørke helt.

   På steget **Fest Pod** fjerner du kanylehetten fra poden. Hvis kanylen eller noe annet stikker ut av poden, **STOPP**: trykk på **Avbryt**, og start på nytt med en ny pod. Hvis alt ser normalt ut, fjerner du beskyttelsespapiret fra klebeflaten og fester poden på det valgte stedet. Trykk på **Neste**.

   ![Steget Fest Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. En dialog ber deg bekrefte: *Når du trykker OK, vil kanylen settes inn.* **Trykk OK bare når poden er festet på kroppen din.**

   ![Bekreftelsen før kanylen settes inn](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. På steget **Sett inn kanyle** setter **AAPS** basalplanen din, og poden setter inn kanylen. Dette kan ta 1–2 minutter. Når kanylen er satt inn, vises knappen **Neste**. Trykk på **Neste**.

   ***MERK:** Hvis du klyper sammen huden nær poden før kanylen settes inn, går kanylen lettere inn.*

   ![Steget Sett inn kanyle pågår](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Steget Sett inn kanyle når det er ferdig](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Steget **Pod aktivert** vises. Kontroller at kanylen er satt riktig inn. Bytt pod hvis du tror at den ikke er det. Trykk på **Fullfør**.

   ![Steget Pod aktivert](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Pumpeskjermen viser nå den aktive poden din, med **Pod-status** *Kjører*. **Aktiver Pod** er erstattet av **Deaktiver Pod**: du må deaktivere den aktive poden før du kan aktivere en ny.

    ***MERK:** Eksporter innstillingene dine etter hver pod-aktivering, og kopier filen til et trygt sted utenfor telefonen (se [Eksporter innstillinger](../Maintenance/ExportImportSettings.md)).*

Hvis en aktivering stoppet etter at poden var primet, fortsetter **Aktiver Pod** fra steget **Fest Pod**.

(omnipod5-daily-use)=
## Deaktivering, varsler og pod-historikk

Dette virker på samme måte som med DASH:

- [Deaktiver Pod](#omnipod-dash-deactivate-pod), og [Forkaste en pod](#omnipod-dash-discard-pod) når poden ikke lenger svarer.
- [Gjenoppta insulinleveringen](#omnipod-dash-resuming-insulin-delivery) når leveringen ble stående på pause etter et **profilbytte**.
- [Dempe pod-varsler](#omnipod-dash-silencing-pod-alerts) for varslene om utløp og lavt reservoar.
- [Vise pod-historikken](#omnipod-dash-view-pod-history), også de små *Basalkorreksjon*-bolusene som driveren sender av seg selv.

En pod utløper 72 timer etter aktiveringen (**Pod utløper**). Den fortsetter å levere insulin i en ekstraperiode på 8 timer, og stopper ved **Pod stopper helt**, 80 timer etter aktiveringen.

(omnipod5-settings)=
## Omnipod 5-innstillinger

Åpne dem med ikonet **Innstillinger** (tannhjul) på Omnipod 5-pumpeskjermen, eller med **Innstillinger** på kortet **Omnipod 5** under **Konfigurasjon** > **Pumpe**.

Innstillingene er de samme som for DASH, i tre seksjoner:

- [Bekreftelseslyd](#omnipod-dash-settings): pip fra poden ved bolus, basal, **SMB** og **midlertidig basal**.
- **Varsler**: påminnelsen om utløp, varselet om utløp og varselet om lavt reservoar. Hvis du endrer dem mens en pod er aktiv, sender **AAPS** de nye varselinnstillingene til poden.
- **Varslinger**: om **AAPS** spiller av en lyd når den ikke er sikker på om en **midlertidig basal**, en **SMB** eller en bolus ble levert, og når leveringen er satt på pause.

Det finnes ingen seksjon **Avanserte innstillinger**: Bluetooth-binding (bonding) er ikke tilgjengelig for Omnipod 5.

(omnipod5-troubleshooting)=
## Feilsøking

De fleste problemene er de samme som med DASH: se [Feilsøking](#omnipod-dash-troubleshooting) og [Feilsøking av Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Det som følger, gjelder bare Omnipod 5.

### Problemer med sertifikatet

- *Kan ikke koble til. Du trenger en internettforbindelse for å hente Omnipod 5-sertifikatet ditt.*: koble telefonen til internett, og trykk på **Prøv igjen**.
- GitHub-innloggingen blir avvist: kontroller at e-postadressen til GitHub-kontoen din er bekreftet, og at kontoen er minst 7 dager gammel.
- *Feil ved import av sertifikatet* eller *Kunne ikke importere sertifikatet. Vennligst prøv igjen.*: gå tilbake til pumpeskjermen, og trykk på **Aktiver Pod** igjen.
- *WebView på denne enheten støtter ikke sertifikatbroen.*: oppdater **Android System WebView** fra Google Play-butikken, og prøv igjen.

### Usikre kommandoer

Hvis telefonen mister kontakten med poden mens den sender en kommando, kan **AAPS** være usikker på om kommandoen ble utført. Den viser da et varsel, for eksempel *Kunne ikke bekrefte om SMB-bolusen (0,55 E) ble utført. Oppdater pod-statusen for å bekrefte eller avkrefte denne kommandoen.*

Trykk på **Oppdater** på Omnipod 5-pumpeskjermen når poden er innen rekkevidde. Til den usikre kommandoen er bekreftet eller avkreftet, sender **AAPS** ingen nye boluser eller **midlertidige basaler** (*En tidligere dose kunne ikke bekreftes med poden, så en ny dose ble ikke sendt.*).

### Pod-feil

Når en pod svikter, slutter den å levere insulin og piper. **AAPS** viser et varsel med feilkoden. Feltet **PDM-varsel** på pumpeskjermen forteller deg hva som skjedde, slik Omnipod 5-appen ville gjort, for eksempel *Blokkering oppdaget. Insulintilførselen er stoppet. Bytt pod nå. Kontroller blodsukkeret.*

Kontroller blodsukkeret ditt, og [deaktiver poden](#omnipod-dash-deactivate-pod) og aktiver en ny. En pod som har sviktet, kan ikke brukes igjen.

(omnipod5-help)=
## Hvor du kan få hjelp

Omnipod 5-driveren er laget av frivillige. Les først denne siden og [Omnipod DASH-siden](../CompatiblePumps/OmnipodDASH.md). Spør deretter i kanalen *#AAPS* på **Discord** ([invitasjonslenke](https://discord.gg/4fQUWHZ4Mw)), eller se [Hvor kan jeg få hjelp](../GettingHelp/WhereCanIGetHelp.md). Rapporter feil i [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) sammen med [loggfilene dine](../GettingHelp/AccessingLogFiles.md).
