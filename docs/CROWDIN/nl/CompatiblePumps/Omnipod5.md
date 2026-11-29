(omnipod5)=
# Omnipod 5

Deze instructies gaan over het gebruik van **Omnipod 5**-Pods met **AAPS**.

```{admonition} In development
:class: warning
De Omnipod 5-driver is nog in ontwikkeling. Hij zit nog niet in een uitgebrachte versie van **AAPS** en werkt alleen in testbuilds. Schermen en stappen op deze pagina kunnen nog veranderen voor de release.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Hoe AAPS Omnipod 5 gebruikt

De Omnipod 5-driver werkt bijna op dezelfde manier als de [Omnipod DASH-driver](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** maakt via de Bluetooth van de telefoon verbinding met de Pod. Een RileyLink of een ander brugapparaat is niet nodig.
- **AAPS** maakt alleen verbinding om een opdracht te sturen (bijvoorbeeld een bolus of een **TBR**) of om de Pod-status te lezen, en verbreekt de verbinding meteen daarna.
- **AAPS** bedient de Pod als een gewone pomp: het stelt de basaalstanden, **TBR's**, bolussen en **SMB's** in. De eigen automatische modus van de Pod wordt nooit gebruikt.
- De doses en limieten zijn hetzelfde als bij DASH: bolussen in stappen van 0,05 E, basaalstanden in stappen van 0,05 E/u (minimaal 0,05 E/u), **TBR's** tot 30 E/u en tot 12 uur lang.
- Verlengde bolussen worden niet ondersteund.

Het grootste verschil met DASH is het **persoonlijke certificaat**. **AAPS** heeft het nodig om te koppelen met een Omnipod 5-Pod. Je haalt het één keer op, voordat je je eerste Pod activeert, door in te loggen met je GitHub-account (zie [Je Omnipod 5-certificaat ophalen](#omnipod5-certificate)).

(omnipod5-requirements)=
## Vereisten

- Omnipod 5-Pods.
- Een compatibele Android-telefoon met Bluetooth Low Energy (zie [Telefoons](../Getting-Started/Phones.md)).
- Een build van **AAPS** met de Omnipod 5-driver.
- Een [GitHub-account](#omnipod5-github-account) met een bevestigd e-mailadres, dat minstens 7 dagen oud is.
- Een internetverbinding op de telefoon als je voor de eerste keer een Pod activeert.
- Een ondersteunde [continue glucosemonitor (CGM)](../Getting-Started/CompatiblesCgms.md), zoals gewoonlijk verbonden met **AAPS**.

### Veiligheid eerst

Verbind **AAPS** niet voor de eerste keer met een Pod zonder:

1. Reserve-Pods (3 of meer).
2. Reserve-insuline en materiaal voor injecties.
3. Een werkende Omnipod 5-controller of -app, voor het geval dat **AAPS** niet werkt.

### De Pod praat alleen met AAPS

Het apparaat dat een Pod activeert, is het enige apparaat dat de Pod kan bedienen. Als **AAPS** een Pod heeft geactiveerd, kun je je Omnipod 5-controller of -app niet meer met die Pod gebruiken. Bewaar je controller of app toch, als reserve voor de volgende Pod.

### De Pod blijft insuline toedienen zonder AAPS

Bij het activeren zet **AAPS** de basaalstanden van je actieve [**Profiel**](../SettingUpAaps/YourAapsProfile.md) op de Pod. **TBR's** die **AAPS** instelt, lopen een beperkte tijd. Als de telefoon het contact met de Pod verliest, gaat de Pod terug naar deze basaalstanden als de **TBR** afloopt.

### Profiellimieten

Dezelfde limieten als bij DASH gelden:

- Profielen in **AAPS** ondersteunen alleen basaalstanden die op het hele uur beginnen. Een basaalstand die om 09:30 begint, moet je verplaatsen naar 09:00 of 10:00.
- Basaalstanden van 0 E/u worden niet ondersteund in een **Profiel**. Gebruik in plaats daarvan een **TBR** van 0 E/u, **Verbreek verbinding met de pomp** of **Onderbreek loop**.

(omnipod5-select)=
## Omnipod 5 selecteren in AAPS

1. Open het **menu** (☰) linksboven in het hoofdscherm en selecteer **Configuratie**.
2. Tik op **Pomp** en selecteer **Omnipod 5** (*"Pompintegratie voor Omnipod 5."*).
3. De kaart **Omnipod 5** toont nu twee knoppen:
   - **Instellingen** opent de [Omnipod 5-instellingen](#omnipod5-settings).
   - **Plug-in openen** opent het [Omnipod 5-pompscherm](#omnipod5-pump-screen).

![De Omnipod 5-plug-in geselecteerd in Configuratie > Pomp](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Het Omnipod 5-pompscherm

Open het met **Beheren** > **Pomp**, of met **Plug-in openen** op de kaart **Omnipod 5**. Hier activeer en deactiveer je Pods, vernieuw je de Pod-status en bekijk je de Pod-geschiedenis.

Zonder actieve Pod toont het veld **Pod-status** de tekst **Geen actieve Pod** en wordt de knop **Activeer Pod** getoond:

![Het Omnipod 5-pompscherm zonder actieve Pod](../images/v4/Pumps/omnipod5_pump_screen.png)

Met een actieve Pod toont het scherm de Pod-informatie en de knop **Deactiveer Pod**:

![Het Omnipod 5-pompscherm met een actieve Pod](../images/v4/Pumps/omnipod5_pump_screen_active.png)

De velden en knoppen zijn hetzelfde als op het DASH-pompscherm: zie [Velden](#omnipod-dash-tab) en de lijst met knoppen daaronder. Een paar opmerkingen:

- **Toedieningsstatus** wordt alleen getoond in builds met engineering mode.
- **Reservoir** toont *Meer dan 50,00 E over* totdat de Pod minder dan 50 eenheden over heeft. Daarna toont het de precieze hoeveelheid.
- Na een Pod-fout toont het veld **PDM-melding** de fout zoals de Omnipod 5-app die zou hebben getoond, bijvoorbeeld *Verstopping gevonden*, *Pod heeft geen insuline meer*, *Pod verlopen*, *Pod uitgeschakeld* of *Pod-fout*.
- Er is geen knop om de Pod te onderbreken. Wil je de insulinetoediening een tijdje stoppen, stel dan een **TBR** van 0 E/u in.

Het pictogram **Instellingen** (tandwiel) rechtsboven opent de [Omnipod 5-instellingen](#omnipod5-settings).

(omnipod5-certificate)=
## Je Omnipod 5-certificaat ophalen

**AAPS** heeft een persoonlijk certificaat nodig om te koppelen met Omnipod 5-Pods. Je haalt het één keer op, door in te loggen met GitHub. Daarna kun je nieuwe Pods activeren zonder internetverbinding.

Je hoeft deze stap niet zelf te starten: als je op **Activeer Pod** drukt en er nog geen certificaat is geïnstalleerd, opent **AAPS** eerst het scherm **Certificaat importeren**.

(omnipod5-github-account)=
### Je GitHub-account

Gebruik het GitHub-account waarmee je **AAPS** bouwt. Het account moet:

- een **bevestigd e-mailadres** hebben: je moet op de bevestigingslink hebben geklikt die GitHub je heeft gestuurd,
- minstens **7 dagen oud** zijn.

Heb je nog geen GitHub-account, zie dan [AAPS bouwen](../SettingUpAaps/BuildingAaps.md). Maak het minstens een week voordat je met Omnipod 5 wilt beginnen.

### Stappen

1. Zorg dat de telefoon verbonden is met internet. Open het Omnipod 5-pompscherm en druk op **Activeer Pod**.

   Zonder internetverbinding toont **AAPS** *Kan geen verbinding maken. Er is een internetverbinding nodig om het Omnipod 5-certificaat op te halen.* Verbind de telefoon met internet en druk op **Probeer het opnieuw**.

   ![Het scherm Certificaat importeren zonder internetverbinding](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Het scherm **Certificaat importeren** opent en laadt de pagina **Connect O5 to AAPS**. Lees de pagina en druk op **Sign in with GitHub** (inloggen met GitHub).

   Je GitHub-login wordt alleen voor deze stap gebruikt. **AAPS** slaat hem niet op.

   ![De pagina Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. De inlogpagina van GitHub opent: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager is de dienst die je certificaat uitgeeft. Vul je GitHub-gebruikersnaam of e-mailadres en je wachtwoord in en druk op **Sign in**.

   ![De inlogpagina van GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Gebruik je tweestapsverificatie bij GitHub, bevestig het inloggen dan op de manier die je gewend bent. Open bijvoorbeeld de app GitHub Mobile en voer de cijfers in die op de telefoon worden getoond.

   ![De pagina voor tweestapsverificatie van GitHub](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Even wordt *You are being redirected to the authorized application* getoond. Wacht: je hoeft niet op de link te tikken.

   ![De doorstuurpagina](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** toont *Omnipod 5-certificaat geïmporteerd* en de activeringswizard opent bij de stap **Pod vullen**. Ga verder met [Activeer Pod](#omnipod5-activate-pod), stap 2.

GitHub stuurt je een e-mail dat een applicatie van derden (*OSAID Keymanager*) met de scope *user:email* is geautoriseerd voor je account. Dit is normaal: de dienst leest alleen je e-mailadres om je account te controleren.

![De e-mail van GitHub na het inloggen](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Het certificaat wordt versleuteld op de telefoon bewaard. Het zit niet in de geëxporteerde instellingen. Na een herinstallatie van **AAPS** of op een nieuwe telefoon vraagt **AAPS** je opnieuw in te loggen met GitHub als je de volgende keer op **Activeer Pod** drukt. Zorg dat de telefoon op dat moment een internetverbinding heeft.
```

(omnipod5-activate-pod)=
## Activeer Pod

1. Open het Omnipod 5-pompscherm (**Beheren** > **Pomp**) en druk op **Activeer Pod**.

   De eerste keer vraagt **AAPS** je eerst om [je certificaat op te halen](#omnipod5-certificate).

   Als je nog nooit een **Profiel** hebt geactiveerd in **AAPS**, toont de wizard eerst de stap **Profiel vereist**: kies het profiel dat bij het activeren moet worden gebruikt en ga verder.

2. Vul in de stap **Pod vullen** een nieuwe Pod met genoeg insuline voor 3 dagen, **minstens 80 eenheden**. Luister naar twee piepjes van de Pod: die betekenen dat het minimum van 80 eenheden is gevuld. Maak de vulspuit helemaal leeg, ook na de twee piepjes. Haal de naalddop nog niet van de Pod.

   ***LET OP:** Het voorvullen van de Pod kost ongeveer 3–10 eenheden. Houd hier rekening mee als je berekent hoeveel insuline je nodig hebt voor 3 dagen.*

   Houd de nieuwe Pod dicht bij de telefoon en druk op **Volgende**.

   ![De stap Pod vullen](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Als je meer dan één insuline gebruikt in **AAPS**, wordt de stap **Selecteer insuline** getoond. **Wordt geactiveerd** toont de insuline die **AAPS** zal gebruiken. Als je de Pod met een andere insuline hebt gevuld, druk dan op **Wissel** en selecteer die. **AAPS** doet een **Profielwissel** met deze insuline als het activeren klaar is. Druk op **Volgende**.

   ![De stap Selecteer insuline](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. In de stap **Pod initialiseren** koppelt **AAPS** met de nieuwe Pod en vult hem. Je hoort een klik en daarna een reeks tikken terwijl de Pod zichzelf voorvult. Als dit klaar is, verschijnt de knop **Volgende**. Druk op **Volgende**.

   ![De stap Pod initialiseren tijdens het koppelen](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![De stap Pod initialiseren als hij klaar is](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Als er een fout zoals *Scannen mislukt* of *Te veel Pods gevonden* wordt getoond, druk dan op **Opnieuw proberen**. Bij *Te veel Pods gevonden*: ga eerst uit de buurt van andere Pods die wachten om geactiveerd te worden.

5. Als je het afwisselen van plaatsingslocaties van de pomp beheert in **AAPS** (**Beheer de plaatsingslocatie van de pomp** in de instellingen van [Afwisselen van plaatsingslocaties](#Aapsscreens-site-rotation)), wordt de stap **Plaatsingslocatie** getoond. Tik op de afbeelding van het lichaam waar je de Pod gaat plaatsen en druk op **Volgende**, of druk op **Overslaan**.

   ![De stap Plaatsingslocatie](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Bereid de plaatsingslocatie voor: was je handen, maak de huid schoon met water en zeep of een alcoholdoekje, en laat de huid helemaal drogen.

   Haal in de stap **Pod plaatsen** de naalddop van de Pod. Als de canule of iets anders uit de Pod steekt, **STOP** dan: druk op **Annuleren** en begin opnieuw met een nieuwe Pod. Als alles er normaal uitziet, haal je het beschermpapier van de pleister en plak je de Pod op de gekozen plaatsingslocatie. Druk op **Volgende**.

   ![De stap Pod plaatsen](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Een venster vraagt je om te bevestigen: *Na een druk op OK wordt de canule ingebracht.* **Druk alleen op OK als de Pod op je lichaam vastzit.**

   ![De bevestiging voordat de canule wordt ingebracht](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. In de stap **Canule inbrengen** stelt **AAPS** je basaalschema in en brengt de Pod de canule in. Dit kan 1–2 minuten duren. Als de canule is ingebracht, verschijnt de knop **Volgende**. Druk op **Volgende**.

   ***LET OP:** Als je de huid bij de Pod een beetje samenknijpt voordat de canule wordt ingebracht, gaat de canule er makkelijker in.*

   ![De stap Canule inbrengen terwijl hij bezig is](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![De stap Canule inbrengen als hij klaar is](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. De stap **Pod geactiveerd** wordt getoond. Controleer of de canule goed is ingebracht. Wissel de Pod als je denkt dat dit niet zo is. Druk op **Voltooien**.

   ![De stap Pod geactiveerd](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Het pompscherm toont nu je actieve Pod, met **Pod-status** *Actief*. **Activeer Pod** wordt vervangen door **Deactiveer Pod**: je moet de actieve Pod deactiveren voordat je een nieuwe kunt activeren.

    ***LET OP:** Exporteer je instellingen na elke activering van een Pod en kopieer het bestand naar een veilige plek buiten je telefoon (zie [Export van instellingen](../Maintenance/ExportImportSettings.md)).*

Als een activering is gestopt nadat de Pod was voorgevuld, gaat **Activeer Pod** verder vanaf de stap **Pod plaatsen**.

(omnipod5-daily-use)=
## Deactiveren, waarschuwingen en Pod-geschiedenis

Deze werken op dezelfde manier als bij DASH:

- [Deactiveer Pod](#omnipod-dash-deactivate-pod), en [Een Pod verwijderen](#omnipod-dash-discard-pod) als de Pod niet meer reageert.
- [Insulinetoediening hervatten](#omnipod-dash-resuming-insulin-delivery) als de toediening na een **Profielwissel** onderbroken bleef.
- [Pod-alarmen dempen](#omnipod-dash-silencing-pod-alerts) voor de waarschuwingen dat de Pod verloopt en dat het reservoir bijna leeg is.
- [Pod-geschiedenis bekijken](#omnipod-dash-view-pod-history), met daarin ook de kleine *Basaalcorrectie*-bolussen die de driver zelf stuurt.

Een Pod verloopt 72 uur na het activeren (**Pod verloopt**). Hij blijft daarna nog 8 uur extra tijd insuline toedienen en stopt bij **Harde einddatum Pod**, 80 uur na het activeren.

(omnipod5-settings)=
## Omnipod 5-instellingen

Open ze met het pictogram **Instellingen** (tandwiel) op het Omnipod 5-pompscherm, of met **Instellingen** op de kaart **Omnipod 5** in **Configuratie** > **Pomp**.

De instellingen zijn hetzelfde als de DASH-instellingen, in drie delen:

- [Bevestigingspieptonen](#omnipod-dash-settings): pieptonen van de Pod bij bolus, basaal, **SMB** en **TBR**.
- **Waarschuwingen**: de herinnering dat de Pod verloopt, de waarschuwing dat de Pod verloopt en de waarschuwing voor een laag reservoir. Als je ze wijzigt terwijl er een Pod actief is, stuurt **AAPS** de nieuwe instellingen voor waarschuwingen naar de Pod.
- **Meldingen**: of **AAPS** een geluid laat horen als het niet zeker weet of een **TBR**, **SMB** of bolus is toegediend, en als de toediening is onderbroken.

Er is geen deel **Geavanceerde instellingen**: Bluetooth bonding is niet beschikbaar voor Omnipod 5.

(omnipod5-troubleshooting)=
## Probleemoplossing

De meeste problemen zijn hetzelfde als bij DASH: zie [Probleemoplossing](#omnipod-dash-troubleshooting) en [Problemen met Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Het volgende geldt alleen voor Omnipod 5.

### Problemen met het certificaat

- *Kan geen verbinding maken. Er is een internetverbinding nodig om het Omnipod 5-certificaat op te halen.*: verbind de telefoon met internet en druk op **Probeer het opnieuw**.
- Het inloggen bij GitHub wordt geweigerd: controleer of het e-mailadres van je GitHub-account is bevestigd en of het account minstens 7 dagen oud is.
- *Fout bij het importeren van het certificaat* of *Kan het certificaat niet importeren. Probeer het opnieuw.*: ga terug naar het pompscherm en druk opnieuw op **Activeer Pod**.
- *De WebView van dit apparaat ondersteunt de certificaatbrug niet.*: werk **Android System WebView** bij via de Google Play Store en probeer het opnieuw.

### Onzekere opdrachten

Als de telefoon tijdens het sturen van een opdracht het contact met de Pod verliest, weet **AAPS** misschien niet zeker of de opdracht is uitgevoerd. Het toont dan een melding, bijvoorbeeld *Kan niet controleren of de SMB-bolus (0,55 E) is gelukt. Vernieuw de Pod-status om deze opdracht te bevestigen of te weerleggen.*

Druk op **Vernieuwen** op het Omnipod 5-pompscherm zodra de Pod binnen bereik is. Totdat de onzekere opdracht is bevestigd of weerlegd, stuurt **AAPS** geen nieuwe bolussen of **TBR's** (*Een eerdere dosis kon niet worden bevestigd met de Pod, daarom is er geen nieuwe gestuurd.*).

### Pod-fouten

Als een Pod defect raakt, stopt hij met het toedienen van insuline en piept hij. **AAPS** toont een melding met de foutcode. Het veld **PDM-melding** op het pompscherm vertelt je wat er is gebeurd, zoals de Omnipod 5-app dat zou doen, bijvoorbeeld *Verstopping gevonden. Insulinetoediening gestopt. Vervang de Pod nu meteen. Controleer de BG.*

Controleer je bloedglucose, en [deactiveer daarna de Pod](#omnipod-dash-deactivate-pod) en activeer een nieuwe. Een defecte Pod kan niet opnieuw worden gebruikt.

(omnipod5-help)=
## Waar je hulp kunt krijgen

De Omnipod 5-driver wordt gemaakt door vrijwilligers. Lees eerst deze pagina en de [Omnipod DASH-pagina](../CompatiblePumps/OmnipodDASH.md). Stel daarna je vraag in het kanaal *#AAPS* op **Discord** ([uitnodigingslink](https://discord.gg/4fQUWHZ4Mw)) of zie [Waar kan ik hulp krijgen?](../GettingHelp/WhereCanIGetHelp.md). Meld bugs via [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) met je [logbestanden](../GettingHelp/AccessingLogFiles.md).
