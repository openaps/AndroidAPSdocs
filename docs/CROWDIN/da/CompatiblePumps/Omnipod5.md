(omnipod5)=
# Omnipod 5

Denne vejledning handler om at bruge **Omnipod 5**-pods med **AAPS**.

```{admonition} In development
:class: warning
Omnipod 5-driveren er under udvikling. Den er endnu ikke en del af en udgivet **AAPS**-version og kører kun i test-builds. Skærme og trin på denne side kan stadig ændre sig før udgivelsen.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Sådan bruger AAPS Omnipod 5

Omnipod 5-driveren virker næsten på samme måde som [Omnipod DASH-driveren](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** forbinder til poden via telefonens Bluetooth. Der skal ikke bruges RileyLink eller en anden bro-enhed.
- **AAPS** forbinder kun for at sende en kommando (f.eks. en bolus eller en **TBR**) eller for at læse pod-status, og afbryder lige bagefter.
- **AAPS** styrer poden som en normal pumpe: den sætter basalrater, **TBR'er**, boluser og **SMB'er**. Podens egen automatiske tilstand bruges aldrig.
- Doser og grænser er de samme som for DASH: boluser i trin på 0,05 IE, basalrater i trin på 0,05 E/t (mindst 0,05 E/t), **TBR'er** op til 30 E/t i op til 12 timer.
- Forlængede boluser understøttes ikke.

Den største forskel fra DASH er det **personlige certifikat**. **AAPS** skal bruge det for at parre med en Omnipod 5-pod. Du får det én gang, før du aktiverer din første pod, ved at logge ind med din GitHub-konto (se [Hent dit Omnipod 5-certifikat](#omnipod5-certificate)).

(omnipod5-requirements)=
## Krav

- Omnipod 5-pods.
- En kompatibel Android-telefon med Bluetooth Low Energy (se [Telefoner](../Getting-Started/Phones.md)).
- Et **AAPS**-build, der indeholder Omnipod 5-driveren.
- En [GitHub-konto](#omnipod5-github-account) med en bekræftet e-mailadresse, som er mindst 7 dage gammel.
- En internetforbindelse på telefonen, første gang du aktiverer en pod.
- En understøttet [kontinuerlig glukosemåler (CGM)](../Getting-Started/CompatiblesCgms.md), som er forbundet til **AAPS** som normalt.

### Sikkerhed først

Forbind ikke **AAPS** til en pod første gang uden:

1. Ekstra pods (3 eller flere).
2. Ekstra insulin og udstyr til injektioner.
3. En Omnipod 5-controller eller -app, der virker, hvis **AAPS** svigter.

### Poden taler kun med AAPS

Den enhed, der aktiverer en pod, er den eneste enhed, der kan styre den. Når **AAPS** har aktiveret en pod, kan du ikke bruge din Omnipod 5-controller eller -app med den pod. Behold alligevel din controller eller app som reserve til den næste pod.

### Poden bliver ved med at levere insulin uden AAPS

Ved aktiveringen programmerer **AAPS** basalraterne fra din aktive [**profil**](../SettingUpAaps/YourAapsProfile.md) på poden. **TBR'er**, som **AAPS** sætter, kører i en begrænset tid. Hvis telefonen mister kontakten til poden, går poden tilbage til disse basalrater, når **TBR** slutter.

### Grænser for profilen

De samme grænser som for DASH gælder:

- **AAPS**-profiler understøtter kun basalrater, der starter på hel time. En rate, der starter kl. 09:30, skal flyttes til 09:00 eller 10:00.
- Basalrater på 0 E/t understøttes ikke i en **profil**. Brug i stedet en nul-**TBR**, **Afbryd pumpe** eller **Suspender loop**.

(omnipod5-select)=
## Vælg Omnipod 5 i AAPS

1. Åbn **menuen** (☰) i øverste venstre hjørne af hovedskærmen, og vælg **Konfiguration**.
2. Tryk på **Pumpe**, og vælg **Omnipod 5** (*»Pumpeintegration til Omnipod 5.«*).
3. Kortet **Omnipod 5** viser nu to knapper:
   - **Indstillinger** åbner [Omnipod 5-indstillinger](#omnipod5-settings).
   - **Åbn plugin** åbner [Omnipod 5-pumpeskærmen](#omnipod5-pump-screen).

![Omnipod 5-pluginet valgt i Konfiguration > Pumpe](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Omnipod 5-pumpeskærmen

Åbn den med **Administrer** > **Pumpe** eller med **Åbn plugin** på kortet **Omnipod 5**. Her aktiverer og deaktiverer du pods, opdaterer pod-status og ser pod-historikken.

Uden en aktiv pod viser feltet **Pod-status** teksten **Ingen aktiv pod**, og knappen **Aktiver Pod** vises:

![Omnipod 5-pumpeskærmen uden en aktiv pod](../images/v4/Pumps/omnipod5_pump_screen.png)

Med en aktiv pod viser skærmen pod-informationen og knappen **Deaktiver Pod**:

![Omnipod 5-pumpeskærmen med en aktiv pod](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Felterne og knapperne er de samme som på DASH-pumpeskærmen: se [Felter](#omnipod-dash-tab) og listen over knapper under den. Et par bemærkninger:

- **Afgivelsesstatus** vises kun i builds med engineering mode.
- **Reservoir** viser *Over 50,00 IE tilbage*, indtil poden har mindre end 50 enheder tilbage. Derefter viser den den nøjagtige mængde.
- Efter en pod-fejl viser feltet **PDM-notifikation** fejlen, sådan som Omnipod 5-appen ville have vist den, f.eks. *Blokering registreret*, *Pod tom for insulin*, *Pod udløbet*, *Pod slukket* eller *Pod-fejl*.
- Der er ingen knap til at sætte poden på pause. For at stoppe insulintilførslen et stykke tid skal du sætte en nul-**TBR**.

Ikonet **Indstillinger** (tandhjul) i øverste højre hjørne åbner [Omnipod 5-indstillinger](#omnipod5-settings).

(omnipod5-certificate)=
## Hent dit Omnipod 5-certifikat

**AAPS** skal bruge et personligt certifikat for at parre med Omnipod 5-pods. Du får det én gang ved at logge ind med GitHub. Derefter kan du aktivere nye pods uden internetforbindelse.

Du behøver ikke selv starte dette trin: når du trykker på **Aktiver Pod**, og der endnu ikke er installeret et certifikat, åbner **AAPS** først skærmen **Importer certifikat**.

(omnipod5-github-account)=
### Din GitHub-konto

Brug den GitHub-konto, du bruger til at bygge **AAPS**. Kontoen skal:

- have en **bekræftet e-mailadresse**: du skal have klikket på bekræftelseslinket, som GitHub sendte dig,
- være mindst **7 dage gammel**.

Hvis du endnu ikke har en GitHub-konto, se [Byg AAPS](../SettingUpAaps/BuildingAaps.md). Opret den mindst en uge før, du vil begynde med Omnipod 5.

### Trin

1. Sørg for, at telefonen har forbindelse til internettet. Åbn Omnipod 5-pumpeskærmen, og tryk på **Aktiver Pod**.

   Hvis der ikke er internetforbindelse, viser **AAPS** *Kan ikke forbinde. Der skal bruges en internetforbindelse for at hente dit Omnipod 5-certifikat.* Forbind telefonen til internettet, og tryk på **Prøv igen**.

   ![Skærmen Importer certifikat uden internetforbindelse](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Skærmen **Importer certifikat** åbner og indlæser siden **Connect O5 to AAPS**. Læs den, og tryk på **Sign in with GitHub** (log ind med GitHub).

   Dit GitHub-login bruges kun til dette trin. Det bliver ikke gemt af **AAPS**.

   ![Siden Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. GitHubs login-side åbner: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager er den tjeneste, der udsteder dit certifikat. Indtast dit GitHub-brugernavn eller din e-mailadresse og din adgangskode, og tryk på **Sign in**.

   ![GitHubs login-side](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Hvis du bruger totrinsgodkendelse på GitHub, skal du bekræfte login, som du plejer. Åbn f.eks. appen GitHub Mobile, og indtast de cifre, der vises på telefonen.

   ![GitHubs side til totrinsgodkendelse](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Et øjeblik vises *You are being redirected to the authorized application*. Vent: du behøver ikke at trykke på linket.

   ![Siden med viderestilling](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** viser *Omnipod 5-certifikat importeret*, og aktiveringsguiden åbner ved trinnet **Fyld Pod**. Fortsæt med [Aktiver Pod](#omnipod5-activate-pod), trin 2.

GitHub sender dig en e-mail om, at en tredjepartsapplikation (*OSAID Keymanager*) med scope *user:email* er blevet godkendt til din konto. Det er forventet: tjenesten læser kun din e-mailadresse for at tjekke din konto.

![E-mailen fra GitHub efter login](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Certifikatet gemmes krypteret på telefonen. Det er ikke en del af de eksporterede indstillinger. Efter en geninstallation af **AAPS** eller på en ny telefon beder **AAPS** dig om at logge ind med GitHub igen, næste gang du trykker på **Aktiver Pod**. Sørg for, at telefonen har internetforbindelse på det tidspunkt.
```

(omnipod5-activate-pod)=
## Aktiver Pod

1. Åbn Omnipod 5-pumpeskærmen (**Administrer** > **Pumpe**), og tryk på **Aktiver Pod**.

   Første gang beder **AAPS** dig først om at [hente dit certifikat](#omnipod5-certificate).

   Hvis du aldrig før har aktiveret en **profil** i **AAPS**, viser guiden først trinnet **Profil påkrævet**: vælg den profil, der skal bruges ved aktiveringen, og fortsæt.

2. På trinnet **Fyld Pod** skal du fylde en ny pod med insulin nok til 3 dage, **mindst 80 enheder**. Lyt efter to bip fra poden: de betyder, at minimum på 80 enheder er fyldt i. Tøm fyldesprøjten helt, også efter de to bip. Fjern ikke podens nålehætte endnu.

   ***BEMÆRK:** Klargøring af poden bruger ca. 3-10 enheder. Husk det, når du beregner, hvor meget insulin du skal bruge til 3 dage.*

   Hold den nye pod tæt på telefonen, og tryk på **Næste**.

   ![Trinnet Fyld Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Hvis du bruger mere end én insulin i **AAPS**, vises trinnet **Vælg insulin**. **Bliver aktiveret** viser den insulin, som **AAPS** vil bruge. Hvis du har fyldt poden med en anden insulin, så tryk på **Skift**, og vælg den. **AAPS** laver et **profilskift** med denne insulin, når aktiveringen er færdig. Tryk på **Næste**.

   ![Trinnet Vælg insulin](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. I trinnet **Initialiser Pod** parrer **AAPS** med den nye pod og klargør den. Du hører et klik og derefter en række tik, mens poden klargør sig selv. Når det er færdigt, vises knappen **Næste**. Tryk på **Næste**.

   ![Trinnet Initialiser Pod under parring](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Trinnet Initialiser Pod, når det er færdigt](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Hvis der vises en fejl som *Scanning mislykkedes* eller *Fandt for mange Pods*, skal du trykke på **Prøv igen**. Ved *Fandt for mange Pods* skal du først gå væk fra andre pods, der venter på at blive aktiveret.

5. Hvis du styrer rotation af indstikssted for pumpen i **AAPS** (**Administrer rotation af indstikssted for pumpe** i indstillingerne for [Rotation af indstikssteder](#Aapsscreens-site-rotation)), vises trinnet **Indstikssted**. Tryk på kropsdiagrammet, hvor du vil sætte poden, og tryk på **Næste**, eller tryk på **Spring over**.

   ![Trinnet Indstikssted](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Forbered indstiksstedet: vask hænderne, rens huden med sæbe og vand eller en spritserviet, og lad den tørre helt.

   På trinnet **Påsæt Pod** skal du fjerne podens nålehætte. Hvis kanylen eller noget andet stikker ud af poden, så **STOP**: tryk på **Annuller**, og start forfra med en ny pod. Hvis alt ser normalt ud, skal du fjerne beskyttelsespapiret fra klæbefladen og sætte poden på det valgte sted. Tryk på **Næste**.

   ![Trinnet Påsæt Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. En dialog beder dig bekræfte: *Når du trykker på OK, bliver kanylen indført.* **Tryk kun på OK, når poden sidder fast på din krop.**

   ![Bekræftelsen, før kanylen bliver indført](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. I trinnet **Indfør kanyle** sætter **AAPS** dit basalprogram, og poden indsætter kanylen. Det kan tage 1-2 minutter. Når kanylen er indført, vises knappen **Næste**. Tryk på **Næste**.

   ***BEMÆRK:** Hvis du klemmer huden nær poden, før kanylen bliver indført, hjælper det kanylen med at glide let ind.*

   ![Trinnet Indfør kanyle i gang](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Trinnet Indfør kanyle, når det er færdigt](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Trinnet **Pod aktiveret** vises. Tjek, at kanylen er indført korrekt. Skift poden, hvis du tror, at den ikke er det. Tryk på **Færdig**.

   ![Trinnet Pod aktiveret](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Pumpeskærmen viser nu din aktive pod med **Pod-status** *Kører*. **Aktiver Pod** er erstattet af **Deaktiver Pod**: du skal deaktivere den aktive pod, før du kan aktivere en ny.

    ***BEMÆRK:** Eksporter dine indstillinger efter hver aktivering af en pod, og kopier filen til et sikkert sted uden for telefonen (se [Eksporter indstillinger](../Maintenance/ExportImportSettings.md)).*

Hvis en aktivering stoppede, efter at poden var klargjort, fortsætter **Aktiver Pod** fra trinnet **Påsæt Pod**.

(omnipod5-daily-use)=
## Deaktivering, alarmer og pod-historik

De virker på samme måde som med DASH:

- [Deaktiver Pod](#omnipod-dash-deactivate-pod), og [Kassering af en pod](#omnipod-dash-discard-pod), når poden ikke længere svarer.
- [Genoptagelse af insulintilførsel](#omnipod-dash-resuming-insulin-delivery), når tilførslen forblev suspenderet efter et **profilskift**.
- [Gør pod-alarmer lydløse](#omnipod-dash-silencing-pod-alerts) for alarmerne om udløb og lavt reservoir.
- [Se pod-historik](#omnipod-dash-view-pod-history), også de små *Basalkorrektion*-boluser, som driveren selv sender.

En pod udløber 72 timer efter aktiveringen (**Pod udløber**). Den bliver ved med at levere insulin i en ekstra periode på 8 timer og stopper ved **Pod stopper endeligt**, 80 timer efter aktiveringen.

(omnipod5-settings)=
## Omnipod 5-indstillinger

Åbn dem med ikonet **Indstillinger** (tandhjul) på Omnipod 5-pumpeskærmen eller med **Indstillinger** på kortet **Omnipod 5** i **Konfiguration** > **Pumpe**.

Indstillingerne er de samme som DASH-indstillingerne, i tre afsnit:

- [Bekræftelsesbip](#omnipod-dash-settings): bip fra poden ved bolus, basal, **SMB** og **TBR**.
- **Alarmer**: påmindelsen om udløb, alarmen om udløb og alarmen om lavt reservoir. Når du ændrer dem, mens en pod er aktiv, sender **AAPS** de nye alarmindstillinger til poden.
- **Notifikationer**: om **AAPS** afspiller en lyd, når den ikke er sikker på, at en **TBR**, **SMB** eller bolus blev leveret, og når tilførslen er suspenderet.

Der er intet afsnit **Avancerede indstillinger**: Bluetooth-binding (bonding) findes ikke for Omnipod 5.

(omnipod5-troubleshooting)=
## Fejlfinding

De fleste problemer er de samme som med DASH: se [Fejlfinding](#omnipod-dash-troubleshooting) og [Bluetooth-relaterede problemer](../GettingHelp/BluetoothTroubleshooting.md). Følgende gælder kun for Omnipod 5.

### Problemer med certifikatet

- *Kan ikke forbinde. Der skal bruges en internetforbindelse for at hente dit Omnipod 5-certifikat.*: forbind telefonen til internettet, og tryk på **Prøv igen**.
- GitHub-login bliver afvist: tjek, at e-mailadressen på din GitHub-konto er bekræftet, og at kontoen er mindst 7 dage gammel.
- *Fejl ved import af certifikat* eller *Certifikatet kunne ikke importeres. Prøv igen.*: gå tilbage til pumpeskærmen, og tryk på **Aktiver Pod** igen.
- *Denne enheds WebView understøtter ikke certifikatbroen.*: opdater **Android System WebView** fra Google Play Butik, og prøv igen.

### Usikre kommandoer

Hvis telefonen mister kontakten til poden, mens den sender en kommando, kan **AAPS** være usikker på, om kommandoen blev udført. Den viser så en notifikation, f.eks. *Kunne ikke bekræfte, om SMB (0,55 IE) lykkedes. Opdater pod-status for at bekræfte eller afvise denne kommando.*

Tryk på **Opdater** på Omnipod 5-pumpeskærmen, når poden er inden for rækkevidde. Indtil den usikre kommando er bekræftet eller afvist, sender **AAPS** ikke nye boluser eller **TBR'er** (*En tidligere dosis kunne ikke bekræftes med poden, så en ny blev ikke sendt.*).

### Pod-fejl

Når en pod svigter, stopper den med at levere insulin og bipper. **AAPS** viser en notifikation med fejlkoden. Feltet **PDM-notifikation** på pumpeskærmen fortæller dig, hvad der skete, ligesom Omnipod 5-appen ville gøre, f.eks. *Blokering registreret. Insulintilførsel stoppet. Skift Pod nu. Tjek dit BS.*

Tjek dit blodsukker, og [deaktiver derefter poden](#omnipod-dash-deactivate-pod), og aktiver en ny. En pod, der har svigtet, kan ikke bruges igen.

(omnipod5-help)=
## Hvor kan du få hjælp

Omnipod 5-driveren er lavet af frivillige. Læs først denne side og [Omnipod DASH-siden](../CompatiblePumps/OmnipodDASH.md). Spørg derefter i kanalen *#AAPS* på **Discord** ([invitationslink](https://discord.gg/4fQUWHZ4Mw)), eller se [Hvor kan jeg få hjælp?](../GettingHelp/WhereCanIGetHelp.md). Rapporter fejl på [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) med dine [logfiler](../GettingHelp/AccessingLogFiles.md).
