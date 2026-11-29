(omnipod5)=
# Omnipod 5

De här instruktionerna gäller för att använda **Omnipod 5**-poddar med **AAPS**.

```{admonition} In development
:class: warning
Drivrutinen för Omnipod 5 är under utveckling. Den finns inte ännu i någon släppt version av **AAPS** och fungerar bara i testversioner. Skärmar och steg på den här sidan kan fortfarande ändras före släppet.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Så använder AAPS Omnipod 5

Drivrutinen för Omnipod 5 fungerar nästan på samma sätt som [drivrutinen för Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** ansluter till podden via telefonens Bluetooth. Ingen RileyLink eller annan brygga behövs.
- **AAPS** ansluter bara för att skicka ett kommando (till exempel en bolus eller en **tillfällig basal (TBR)**) eller för att läsa podstatus, och kopplar från direkt efteråt.
- **AAPS** styr podden som en vanlig pump: den ställer in basaldoser, **tillfälliga basaler**, bolusar och **SMB**. Poddens eget automatiska läge används aldrig.
- Doser och gränser är desamma som för DASH: bolusar i steg om 0,05 U, basaldoser i steg om 0,05 U/h (minst 0,05 U/h), **tillfällig basal** upp till 30 U/h i upp till 12 timmar.
- Förlängda bolusar stöds inte.

Den största skillnaden mot DASH är det **personliga certifikatet**. **AAPS** behöver det för att parkoppla med en Omnipod 5-pod. Du får det en gång, innan du aktiverar din första pod, genom att logga in med ditt GitHub-konto (se [Hämta ditt Omnipod 5-certifikat](#omnipod5-certificate)).

(omnipod5-requirements)=
## Krav

- Omnipod 5-poddar.
- En kompatibel Android-telefon med Bluetooth Low Energy (se [Telefoner](../Getting-Started/Phones.md)).
- En version av **AAPS** som innehåller drivrutinen för Omnipod 5.
- Ett [GitHub-konto](#omnipod5-github-account) med en verifierad e-postadress, som är minst 7 dagar gammalt.
- En internetanslutning på telefonen första gången du aktiverar en pod.
- Ett [system för kontinuerlig glukosmätning (CGM)](../Getting-Started/CompatiblesCgms.md) som stöds, anslutet till **AAPS** som vanligt.

### Säkerheten först

Anslut inte **AAPS** till en pod för första gången utan:

1. Reservpoddar (3 eller fler).
2. Reservinsulin och utrustning för injektioner.
3. En fungerande Omnipod 5-kontroll eller -app, ifall **AAPS** slutar fungera.

### Podden pratar bara med AAPS

Enheten som aktiverar en pod är den enda enhet som kan styra den. När **AAPS** har aktiverat en pod kan du inte använda din Omnipod 5-kontroll eller -app med den podden. Behåll ändå kontrollen eller appen, som reserv för nästa pod.

### Podden fortsätter att ge insulin utan AAPS

Vid aktiveringen programmerar **AAPS** basaldoserna från din aktiva [**profil**](../SettingUpAaps/YourAapsProfile.md) i podden. En **tillfällig basal** som **AAPS** ställer in gäller under en begränsad tid. Om telefonen tappar kontakten med podden går podden tillbaka till de här basaldoserna när den **tillfälliga basalen** tar slut.

### Gränser för profilen

Samma gränser som för DASH gäller:

- Profiler i **AAPS** stöder bara basaldoser som börjar på hel timme. En dos som börjar 09:30 måste flyttas till 09:00 eller 10:00.
- Basaldoser på 0 U/h stöds inte i en **profil**. Använd i stället en **tillfällig basal** på noll, **Koppla från pumpen** eller **Pausa loop**.

(omnipod5-select)=
## Välj Omnipod 5 i AAPS

1. Öppna **menyn** (☰) i det övre vänstra hörnet av huvudskärmen och välj **Konfiguration**.
2. Tryck på **Pump** och välj **Omnipod 5** (*"Pumpintegration för Omnipod 5."*).
3. Kortet **Omnipod 5** visar nu två knappar:
   - **Inställningar** öppnar [Omnipod 5-inställningarna](#omnipod5-settings).
   - **Öppna plugin** öppnar [Omnipod 5-pumpskärmen](#omnipod5-pump-screen).

![Pluginen Omnipod 5 vald i Konfiguration > Pump](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Omnipod 5-pumpskärmen

Öppna den med **Hantera** > **Pump**, eller med **Öppna plugin** på kortet **Omnipod 5**. Här aktiverar och inaktiverar du poddar, uppdaterar podstatus och ser podhistoriken.

Utan en aktiv pod visar fältet **Pod-status** **Ingen aktiv pod** och knappen **Aktivera pod** visas:

![Omnipod 5-pumpskärmen utan en aktiv pod](../images/v4/Pumps/omnipod5_pump_screen.png)

Med en aktiv pod visar skärmen information om podden och knappen **Inaktivera pod**:

![Omnipod 5-pumpskärmen med en aktiv pod](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Fälten och knapparna är desamma som på DASH-pumpskärmen: se [Fält](#omnipod-dash-tab) och listan med knappar under den. Några kommentarer:

- **Leveransstatus** visas bara i versioner med Engineering Mode.
- **Reservoar** visar *Mer än 50,00 U kvar* tills podden har mindre än 50 enheter kvar. Sedan visas den exakta mängden.
- Efter ett podfel visar fältet **PDM-avisering** felet så som Omnipod 5-appen skulle ha visat det, till exempel *Blockering upptäckt*, *Podden har slut på insulin*, *Podden har löpt ut*, *Podden har stängts av* eller *Podfel*.
- Det finns ingen knapp för att pausa podden. Om du vill stoppa insulintillförseln en stund, ställ in en **tillfällig basal** på noll.

Ikonen **Inställningar** (kugghjulet) i det övre högra hörnet öppnar [Omnipod 5-inställningarna](#omnipod5-settings).

(omnipod5-certificate)=
## Hämta ditt Omnipod 5-certifikat

**AAPS** behöver ett personligt certifikat för att parkoppla med Omnipod 5-poddar. Du får det en gång, genom att logga in med GitHub. Efter det kan du aktivera nya poddar utan internetanslutning.

Du behöver inte starta det här steget själv: när du trycker på **Aktivera pod** och inget certifikat är installerat ännu, öppnar **AAPS** först skärmen **Importera certifikat**.

(omnipod5-github-account)=
### Ditt GitHub-konto

Använd det GitHub-konto som du använder för att bygga **AAPS**. Kontot måste:

- ha en **verifierad e-postadress**: du måste ha klickat på bekräftelselänken som GitHub skickade till dig,
- vara minst **7 dagar gammalt**.

Om du inte har något GitHub-konto ännu, se [Bygga AAPS](../SettingUpAaps/BuildingAaps.md). Skapa det minst en vecka innan du tänker börja med Omnipod 5.

### Steg

1. Se till att telefonen är ansluten till internet. Öppna Omnipod 5-pumpskärmen och tryck på **Aktivera pod**.

   Om det inte finns någon internetanslutning visar **AAPS** *Det går inte att ansluta. En internetanslutning krävs för att hämta ditt Omnipod 5-certifikat.* Anslut telefonen till internet och tryck på **Försök igen**.

   ![Skärmen Importera certifikat utan internetanslutning](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Skärmen **Importera certifikat** öppnas och laddar sidan **Connect O5 to AAPS**. Läs den och tryck på **Sign in with GitHub** (logga in med GitHub).

   Din GitHub-inloggning används bara för det här steget. Den sparas inte av **AAPS**.

   ![Sidan Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. GitHubs inloggningssida öppnas: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager är tjänsten som utfärdar ditt certifikat. Ange ditt användarnamn eller din e-postadress för GitHub och ditt lösenord, och tryck på **Sign in** (logga in).

   ![GitHubs inloggningssida](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Om du använder tvåfaktorsautentisering på GitHub, bekräfta inloggningen som du brukar. Öppna till exempel appen GitHub Mobile och ange siffrorna som visas på telefonen.

   ![GitHubs sida för tvåfaktorsautentisering](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. En kort stund visas *You are being redirected to the authorized application* (du skickas vidare till den godkända appen). Vänta: du behöver inte trycka på länken.

   ![Sidan för vidarebefordran](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** visar *Omnipod 5-certifikatet har importerats* och aktiveringsguiden öppnas vid steget **Fyll Pod**. Fortsätt med [Aktivera pod](#omnipod5-activate-pod), steg 2.

GitHub skickar ett e-postmeddelande om att en tredjepartsapp (*OSAID Keymanager*) med behörigheten *user:email* har godkänts för ditt konto. Det är väntat: tjänsten läser bara din e-postadress för att kontrollera ditt konto.

![E-postmeddelandet från GitHub efter inloggningen](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Certifikatet sparas krypterat på telefonen. Det ingår inte i de exporterade inställningarna. Efter en ominstallation av **AAPS** eller på en ny telefon ber **AAPS** dig att logga in med GitHub igen nästa gång du trycker på **Aktivera pod**. Se till att telefonen har en internetanslutning just då.
```

(omnipod5-activate-pod)=
## Aktivera en pod

1. Öppna Omnipod 5-pumpskärmen (**Hantera** > **Pump**) och tryck på **Aktivera pod**.

   Första gången ber **AAPS** dig först att [hämta ditt certifikat](#omnipod5-certificate).

   Om du aldrig har aktiverat en **profil** i **AAPS** tidigare visar guiden först steget **Profil krävs**: välj den profil som ska användas vid aktiveringen och fortsätt.

2. I steget **Fyll Pod**, fyll en ny pod med insulin för 3 dagar, **minst 80 enheter**. Lyssna efter två pip från podden: de betyder att minimimängden 80 enheter har fyllts på. Töm påfyllningssprutan helt, även efter de två pipen. Ta inte bort poddens nålskydd ännu.

   ***OBS:** Förfyllningen av podden använder cirka 3–10 enheter. Tänk på det när du räknar ut hur mycket insulin du behöver för 3 dagar.*

   Håll den nya podden nära telefonen och tryck på **Nästa**.

   ![Steget Fyll Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Om du använder mer än ett insulin i **AAPS** visas steget **Välj insulin**. **Kommer att aktiveras** visar det insulin som **AAPS** kommer att använda. Om du har fyllt podden med ett annat insulin, tryck på **Ändra** och välj det. **AAPS** gör ett **Profilbyte** med detta insulin när aktiveringen är klar. Tryck på **Nästa**.

   ![Steget Välj insulin](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. I steget **Initiera Pod** parkopplar **AAPS** med den nya podden och förfyller den. Du hör ett klick och sedan en serie tickande ljud när podden förfyller sig själv. När det är klart visas knappen **Nästa**. Tryck på **Nästa**.

   ![Steget Initiera Pod under parkopplingen](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Steget Initiera Pod när det är klart](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Om ett fel som *Skanningen misslyckades* eller *Hittade för många poddar* visas, tryck på **Försök igen**. Vid *Hittade för många poddar*, flytta dig först bort från andra poddar som väntar på att aktiveras.

5. Om du hanterar platsrotation för pumpen i **AAPS** (**Hantera pumpplatsrotation** i inställningarna för [Platsrotation](#Aapsscreens-site-rotation)) visas steget **Plats**. Tryck på kroppsbilden där du ska sätta podden och tryck på **Nästa**, eller tryck på **Hoppa över**.

   ![Steget Plats](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Förbered infusionsplatsen: tvätta händerna, rengör huden med tvål och vatten eller en spritsudd, och låt den torka helt.

   I steget **Fäst Pod**, ta bort poddens nålskydd. Om kanylen eller något annat sticker ut ur podden: **STOPP**. Tryck på **Avbryt** och börja om med en ny pod. Om allt ser normalt ut, ta bort skyddspappret från plåstret och fäst podden på den valda platsen. Tryck på **Nästa**.

   ![Steget Fäst Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. En dialogruta ber dig bekräfta: *När du trycker på OK skjuts kanylen in.* **Tryck på OK bara när podden sitter fast på kroppen.**

   ![Bekräftelsen innan kanylen skjuts in](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. I steget **Skjut in kanylen** ställer **AAPS** in ditt basalprogram och podden skjuter in kanylen. Det kan ta 1–2 minuter. När kanylen har skjutits in visas knappen **Nästa**. Tryck på **Nästa**.

   ***OBS:** Om du nyper ihop huden nära podden innan kanylen skjuts in går kanylen in smidigare.*

   ![Steget Skjut in kanylen pågår](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Steget Skjut in kanylen när det är klart](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Steget **Pod aktiverad** visas. Kontrollera att kanylen har skjutits in korrekt. Byt pod om du tror att den inte har det. Tryck på **Slutför**.

   ![Steget Pod aktiverad](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Pumpskärmen visar nu din aktiva pod, med **Pod-status** *Körs*. **Aktivera pod** ersätts av **Inaktivera pod**: du måste inaktivera den aktiva podden innan du kan aktivera en ny.

    ***OBS:** Exportera dina inställningar efter varje podaktivering och kopiera filen till en säker plats utanför telefonen (se [Exportera inställningar](../Maintenance/ExportImportSettings.md)).*

Om en aktivering avbröts efter att podden förfylldes, fortsätter du från steget **Fäst Pod** när du trycker på **Aktivera pod**.

(omnipod5-daily-use)=
## Inaktivering, varningar och podhistorik

De här fungerar på samma sätt som med DASH:

- [Inaktivera en pod](#omnipod-dash-deactivate-pod), och [Kassera en pod](#omnipod-dash-discard-pod) när podden inte längre svarar.
- [Återuppta insulinleveransen](#omnipod-dash-resuming-insulin-delivery) när leveransen förblev pausad efter ett **Profilbyte**.
- [Kvittera podvarningar](#omnipod-dash-silencing-pod-alerts) för varningarna när podden går ut och vid låg reservoar.
- [Visa podhistorik](#omnipod-dash-view-pod-history), inklusive de små bolusarna för *Basalkorrigering* som drivrutinen skickar själv.

En pod går ut 72 timmar efter aktiveringen (**Pod går ut**). Den fortsätter att ge insulin under en tidsfrist på 8 timmar och stoppar vid **Pod stängs av**, 80 timmar efter aktiveringen.

(omnipod5-settings)=
## Omnipod 5-inställningar

Öppna dem med ikonen **Inställningar** (kugghjulet) på Omnipod 5-pumpskärmen, eller med **Inställningar** på kortet **Omnipod 5** i **Konfiguration** > **Pump**.

Inställningarna är desamma som för DASH, i tre avsnitt:

- [Bekräftelsepip](#omnipod-dash-settings): pip från podden vid bolus, basal, **SMB** och **tillfällig basal**.
- **Varningar**: påminnelsen innan podden går ut, varningen när podden går ut och varningen för låg reservoar. När du ändrar dem medan en pod är aktiv skickar **AAPS** de nya varningsinställningarna till podden.
- **Aviseringar**: om **AAPS** ska spela upp ett ljud när det inte är säkert att en **tillfällig basal**, **SMB** eller bolus har levererats, och när leveransen är pausad.

Det finns inget avsnitt **Avancerade inställningar**: Bluetooth-bindning (bonding) är inte tillgänglig för Omnipod 5.

(omnipod5-troubleshooting)=
## Felsökning

De flesta problem är desamma som med DASH: se [Felsökning](#omnipod-dash-troubleshooting) och [Felsökning av Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Följande gäller bara Omnipod 5.

### Problem med certifikatet

- *Det går inte att ansluta. En internetanslutning krävs för att hämta ditt Omnipod 5-certifikat.*: anslut telefonen till internet och tryck på **Försök igen**.
- Inloggningen på GitHub nekas: kontrollera att e-postadressen för ditt GitHub-konto är verifierad och att kontot är minst 7 dagar gammalt.
- *Fel vid import av certifikat* eller *Det gick inte att importera certifikatet. Vänligen försök igen.*: gå tillbaka till pumpskärmen och tryck på **Aktivera pod** igen.
- *Den här enhetens WebView stöder inte certifikatbryggan.*: uppdatera **Android System WebView** från Google Play Butik och försök igen.

### Osäkra kommandon

Om telefonen tappar kontakten med podden medan ett kommando skickas kan **AAPS** vara osäker på om kommandot utfördes. Då visas en avisering, till exempel *Det går inte att bekräfta att SMB-bolusen (0,55 U) gavs. Uppdatera poddens status för att bekräfta eller avvisa detta kommando.*

Tryck på **Uppdatera** på Omnipod 5-pumpskärmen när podden är inom räckhåll. Tills det osäkra kommandot har bekräftats eller avvisats skickar **AAPS** inga nya bolusar eller **tillfälliga basaler** (*En tidigare dos kunde inte bekräftas med podden, så en ny skickades inte.*).

### Podfel

När en pod går sönder slutar den ge insulin och piper. **AAPS** visar en avisering med felkoden. Fältet **PDM-avisering** på pumpskärmen berättar vad som hände, som Omnipod 5-appen skulle göra, till exempel *Blockering upptäckt. Insulintillförsel stoppad. Byt pod nu. Kontrollera ditt BG.*

Kontrollera ditt blodsocker, och [inaktivera sedan podden](#omnipod-dash-deactivate-pod) och aktivera en ny. En pod som har gått sönder kan inte användas igen.

(omnipod5-help)=
## Var du kan få hjälp

Drivrutinen för Omnipod 5 är gjord av frivilliga. Läs först den här sidan och [sidan om Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Fråga sedan i kanalen *#AAPS* på **Discord** ([inbjudningslänk](https://discord.gg/4fQUWHZ4Mw)) eller se [Var kan jag få hjälp](../GettingHelp/WhereCanIGetHelp.md). Rapportera fel som [ärenden på GitHub](https://github.com/nightscout/AndroidAPS/issues) och bifoga dina [loggfiler](../GettingHelp/AccessingLogFiles.md).
