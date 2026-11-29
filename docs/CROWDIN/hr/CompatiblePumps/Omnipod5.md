(omnipod5)=
# Omnipod 5

Ove upute opisuju korištenje Pod-ova **Omnipod 5** s **AAPS-om**.

```{admonition} In development
:class: warning
Upravljački program za Omnipod 5 još je u razvoju. Još nije dio objavljene verzije **AAPS-a** i radi samo u testnim verzijama. Zasloni i koraci na ovoj stranici mogu se još promijeniti prije objave.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Kako AAPS koristi Omnipod 5

Upravljački program za Omnipod 5 radi gotovo jednako kao [upravljački program za Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** se s Pod-om povezuje preko Bluetootha telefona. Nije potreban RileyLink ni drugi uređaj za premošćivanje.
- **AAPS** se povezuje samo kada šalje naredbu (na primjer bolus ili **TBR**) ili čita status Pod-a, a odmah nakon toga prekida vezu.
- **AAPS** upravlja Pod-om kao običnom pumpom: postavlja bazalne stope, **TBR-ove**, boluse i **SMB-ove**. Vlastiti automatski način rada Pod-a nikada se ne koristi.
- Doze i granice iste su kao za DASH: bolusi u koracima od 0,05 J, bazalne stope u koracima od 0,05 J/h (najmanje 0,05 J/h), **TBR-ovi** do 30 J/h u trajanju do 12 sati.
- Produženi bolusi nisu podržani.

Glavna razlika u odnosu na DASH je **osobni certifikat**. **AAPS** ga treba za uparivanje s Pod-om Omnipod 5. Dobivate ga jednom, prije aktivacije prvog Pod-a, prijavom svojim GitHub računom (pogledajte [Nabavite svoj certifikat za Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Preduvjeti

- Pod-ovi Omnipod 5.
- Kompatibilan Android telefon s Bluetooth Low Energy (pogledajte [Telefoni](../Getting-Started/Phones.md)).
- Verzija **AAPS-a** koja sadrži upravljački program za Omnipod 5.
- [GitHub račun](#omnipod5-github-account) s potvrđenom adresom e-pošte, star najmanje 7 dana.
- Internetska veza na telefonu pri prvoj aktivaciji Pod-a.
- Podržani [sustav za kontinuirano praćenje glukoze (CGM)](../Getting-Started/CompatiblesCgms.md), povezan s **AAPS-om** kao i obično.

### Najprije sigurnost

Nemojte prvi put povezati **AAPS** s Pod-om bez sljedećeg:

1. Rezervni Pod-ovi (3 ili više).
2. Rezervni inzulin i pribor za injekcije.
3. Ispravan upravljač ili aplikacija za Omnipod 5, za slučaj da **AAPS** zakaže.

### Pod komunicira samo s AAPS-om

Uređaj koji aktivira Pod jedini može njime upravljati. Kada **AAPS** aktivira Pod, s tim Pod-om ne možete koristiti svoj upravljač ili aplikaciju za Omnipod 5. Ipak sačuvajte upravljač ili aplikaciju, kao rezervu za sljedeći Pod.

### Pod nastavlja isporučivati inzulin bez AAPS-a

Pri aktivaciji **AAPS** na Pod programira bazalne stope vašeg aktivnog [**Profila**](../SettingUpAaps/YourAapsProfile.md). **TBR-ovi** koje postavlja **AAPS** traju ograničeno vrijeme. Ako telefon izgubi vezu s Pod-om, Pod se vraća na te bazalne stope kada **TBR** završi.

### Ograničenja profila

Vrijede ista ograničenja kao za DASH:

- Profili u **AAPS-u** podržavaju samo bazalne stope koje počinju na puni sat. Stopu koja počinje u 09:30 morate pomaknuti na 09:00 ili 10:00.
- Bazalne stope od 0 J/h nisu podržane u **Profilu**. Umjesto toga koristite nulti privremeni bazal (**TBR**), **Odspoji pumpu** ili **Suspendiraj petlju**.

(omnipod5-select)=
## Odaberite Omnipod 5 u AAPS-u

1. Otvorite **izbornik** (☰) u gornjem lijevom kutu glavnog zaslona i odaberite **Konfiguracija**.
2. Dodirnite **Pumpa** i odaberite **Omnipod 5** (*„Integracija pumpe Omnipod 5.“*).
3. Kartica **Omnipod 5** sada prikazuje dva gumba:
   - **Postavke** otvara [postavke za Omnipod 5](#omnipod5-settings).
   - **Otvori dodatak** otvara [zaslon pumpe Omnipod 5](#omnipod5-pump-screen).

![Dodatak Omnipod 5 odabran u Konfiguracija > Pumpa](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Zaslon pumpe Omnipod 5

Otvorite ga putem **Upravljanje** > **Pumpa** ili gumbom **Otvori dodatak** na kartici **Omnipod 5**. Ovdje aktivirate i deaktivirate Pod-ove, osvježavate status Pod-a i pregledavate povijest Pod-a.

Bez aktivnog Pod-a polje **Status Pod-a** prikazuje **Nema aktivnog Pod-a** i prikazan je gumb **Aktiviraj Pod**:

![Zaslon pumpe Omnipod 5 bez aktivnog Pod-a](../images/v4/Pumps/omnipod5_pump_screen.png)

S aktivnim Pod-om zaslon prikazuje podatke o Pod-u i gumb **Deaktiviraj Pod**:

![Zaslon pumpe Omnipod 5 s aktivnim Pod-om](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Polja i gumbi isti su kao na zaslonu pumpe DASH: pogledajte [Polja](#omnipod-dash-tab) i popis gumba ispod toga. Nekoliko napomena:

- **Status isporuke** prikazuje se samo u verzijama s inženjerskim načinom rada (engineering mode).
- **Spremnik** prikazuje *Preostalo više od 50,00 J* dok u Pod-u ne ostane manje od 50 jedinica. Nakon toga prikazuje točnu količinu.
- Nakon kvara Pod-a polje **PDM obavijest** prikazuje kvar onako kako bi ga prikazala aplikacija Omnipod 5, na primjer *Otkriveno začepljenje*, *Pod je ostao bez inzulina*, *Pod je istekao*, *Pod je isključen* ili *Greška Pod-a*.
- Nema gumba za suspendiranje Pod-a. Ako želite na neko vrijeme zaustaviti isporuku inzulina, postavite nulti privremeni bazal (**TBR**).

Ikona **Postavke** (zupčanik) u gornjem desnom kutu otvara [postavke za Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Nabavite svoj certifikat za Omnipod 5

**AAPS** treba osobni certifikat za uparivanje s Pod-ovima Omnipod 5. Dobivate ga jednom, prijavom putem GitHuba. Nakon toga nove Pod-ove možete aktivirati bez internetske veze.

Ovaj korak ne morate pokrenuti sami: kada pritisnete **Aktiviraj Pod**, a certifikat još nije instaliran, **AAPS** najprije otvara zaslon **Uvoz certifikata**.

(omnipod5-github-account)=
### Vaš GitHub račun

Koristite GitHub račun kojim izrađujete **AAPS**. Račun mora:

- imati **potvrđenu adresu e-pošte**: morate kliknuti poveznicu za potvrdu koju vam je GitHub poslao,
- biti star najmanje **7 dana**.

Ako još nemate GitHub račun, pogledajte [Izrada AAPS-a](../SettingUpAaps/BuildingAaps.md). Napravite ga najmanje tjedan dana prije nego što planirate početi s Omnipodom 5.

### Koraci

1. Provjerite je li telefon spojen na internet. Otvorite zaslon pumpe Omnipod 5 i pritisnite **Aktiviraj Pod**.

   Ako nema internetske veze, **AAPS** prikazuje *Nije moguće povezati se. Za dohvaćanje vašeg certifikata za Omnipod 5 potrebna je internetska veza.* Spojite telefon na internet i pritisnite **Pokušaj ponovno**.

   ![Zaslon Uvoz certifikata bez internetske veze](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Otvara se zaslon **Uvoz certifikata** i učitava stranicu **Connect O5 to AAPS**. Pročitajte je i pritisnite **Sign in with GitHub** (prijava putem GitHuba).

   Vaša prijava na GitHub koristi se samo za ovaj korak. **AAPS** je ne sprema.

   ![Stranica Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Otvara se stranica za prijavu na GitHub: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager je usluga koja izdaje vaš certifikat. Unesite svoje korisničko ime ili adresu e-pošte za GitHub i lozinku te pritisnite **Sign in**.

   ![Stranica za prijavu na GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Ako na GitHubu koristite dvofaktorsku autentifikaciju, potvrdite prijavu kao i obično. Na primjer, otvorite aplikaciju GitHub Mobile i unesite znamenke prikazane na telefonu.

   ![Stranica za dvofaktorsku autentifikaciju na GitHubu](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Na trenutak se prikazuje *You are being redirected to the authorized application* (preusmjeravanje na ovlaštenu aplikaciju). Pričekajte: poveznicu ne morate dodirnuti.

   ![Stranica za preusmjeravanje](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** prikazuje *Certifikat za Omnipod 5 je uvezen* i otvara se čarobnjak za aktivaciju na koraku **Napuni Pod**. Nastavite s [Aktiviraj Pod](#omnipod5-activate-pod), korak 2.

GitHub vam šalje e-poruku da je aplikacija treće strane (*OSAID Keymanager*) s opsegom *user:email* ovlaštena za vaš račun. To je očekivano: usluga samo čita vašu adresu e-pošte kako bi provjerila vaš račun.

![E-poruka od GitHuba nakon prijave](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Certifikat je šifriran i spremljen na telefonu. Nije dio izvezenih postavki. Nakon ponovne instalacije **AAPS-a** ili na novom telefonu **AAPS** traži da se ponovno prijavite putem GitHuba kada sljedeći put pritisnete **Aktiviraj Pod**. Pobrinite se da telefon u tom trenutku ima internetsku vezu.
```

(omnipod5-activate-pod)=
## Aktiviraj Pod

1. Otvorite zaslon pumpe Omnipod 5 (**Upravljanje** > **Pumpa**) i pritisnite **Aktiviraj Pod**.

   Prvi put **AAPS** najprije traži da [nabavite svoj certifikat](#omnipod5-certificate).

   Ako nikada prije niste aktivirali **Profil** u **AAPS-u**, čarobnjak prvo prikazuje korak **Potreban je profil**: odaberite profil koji će se primijeniti pri aktivaciji i nastavite.

2. U koraku **Napuni Pod** napunite novi Pod s dovoljno inzulina za 3 dana, **najmanje 80 jedinica**. Osluškujte dva zvučna signala Pod-a: oni znače da je napunjena najmanja količina od 80 jedinica. Potpuno ispraznite štrcaljku za punjenje, čak i nakon dva zvučna signala. Još nemojte skidati kapicu igle Pod-a.

   ***NAPOMENA:** Punjenje (priming) Pod-a troši oko 3–10 jedinica. Imajte to na umu kada računate koliko vam je inzulina potrebno za 3 dana.*

   Držite novi Pod blizu telefona i pritisnite **Sljedeći**.

   ![Korak Napuni Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Ako u **AAPS-u** koristite više od jednog inzulina, prikazuje se korak **Odaberi inzulin**. **Bit će aktiviran** prikazuje inzulin koji će **AAPS** koristiti. Ako ste Pod napunili drugim inzulinom, pritisnite **Promijeni** i odaberite ga. **AAPS** primjenjuje **zamjenu profila** s ovim inzulinom kada je aktivacija završena. Pritisnite **Sljedeći**.

   ![Korak Odaberi inzulin](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. U koraku **Inicijaliziraj Pod** **AAPS** se uparuje s novim Pod-om i puni ga. Čujete klik, a zatim niz kuckanja dok se Pod sam puni. Kada to završi, pojavljuje se gumb **Sljedeći**. Pritisnite **Sljedeći**.

   ![Korak Inicijaliziraj Pod tijekom uparivanja](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Korak Inicijaliziraj Pod kada je završen](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Ako se prikaže pogreška kao što je *Neuspješno skeniranje* ili *Pronađeno je previše Pod-ova*, pritisnite **Pokušaj ponovno**. Kod *Pronađeno je previše Pod-ova* najprije se udaljite od drugih Pod-ova koji čekaju aktivaciju.

5. Ako u **AAPS-u** upravljate rotacijom mjesta pumpe (**Upravljaj rotacijom mjesta pumpe** u postavkama [Rotacija mjesta primjene](#Aapsscreens-site-rotation)), prikazuje se korak **Mjesto primjene**. Na dijagramu tijela dodirnite mjesto na koje ćete staviti Pod i pritisnite **Sljedeći** ili pritisnite **Preskoči**.

   ![Korak Mjesto primjene](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Pripremite mjesto infuzije: operite ruke, očistite kožu sapunom i vodom ili alkoholnim maramicom i pustite da se potpuno osuši.

   U koraku **Pričvrsti Pod** skinite kapicu igle Pod-a. Ako kanila ili nešto drugo viri iz Pod-a, **STANITE**: pritisnite **Otkaži** i počnite ispočetka s novim Pod-om. Ako sve izgleda normalno, skinite zaštitu s ljepljivog dijela i zalijepite Pod na odabrano mjesto. Pritisnite **Sljedeći**.

   ![Korak Pričvrsti Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Dijalog traži potvrdu: *Kada pritisnete U redu, kanila će biti umetnuta.* **Pritisnite U redu samo kada je Pod pričvršćen na tijelo.**

   ![Potvrda prije umetanja kanile](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. U koraku **Umetni kanilu** **AAPS** postavlja vaš bazalni raspored, a Pod umeće kanilu. To može trajati 1–2 minute. Kada je kanila umetnuta, pojavljuje se gumb **Sljedeći**. Pritisnite **Sljedeći**.

   ***NAPOMENA:** Ako prije umetanja kanile stisnete kožu blizu Pod-a, kanila lakše ulazi.*

   ![Korak Umetni kanilu u tijeku](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Korak Umetni kanilu kada je završen](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Prikazuje se korak **Pod aktiviran**. Provjerite je li kanila ispravno umetnuta. Zamijenite Pod ako mislite da nije. Pritisnite **Završi**.

   ![Korak Pod aktiviran](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Zaslon pumpe sada prikazuje vaš aktivni Pod, sa **Status Pod-a** *U tijeku*. **Aktiviraj Pod** zamijenjen je gumbom **Deaktiviraj Pod**: morate deaktivirati aktivni Pod prije nego što možete aktivirati novi.

    ***NAPOMENA:** Nakon svake aktivacije Pod-a izvezite postavke i kopirajte datoteku na sigurno mjesto izvan telefona (pogledajte [Izvezi postavke](../Maintenance/ExportImportSettings.md)).*

Ako se aktivacija prekinula nakon što je Pod napunjen, pritiskom na **Aktiviraj Pod** nastavljate od koraka **Pričvrsti Pod**.

(omnipod5-daily-use)=
## Deaktivacija, upozorenja i povijest Pod-a

Ovo radi jednako kao kod DASH-a:

- [Deaktiviraj Pod](#omnipod-dash-deactivate-pod) i [Odbacivanje Pod-a](#omnipod-dash-discard-pod) kada Pod više ne odgovara.
- [Nastavak isporuke inzulina](#omnipod-dash-resuming-insulin-delivery) kada je isporuka ostala suspendirana nakon **Zamjene profila**.
- [Utišavanje upozorenja Pod-a](#omnipod-dash-silencing-pod-alerts) za upozorenja o isteku i niskoj razini spremnika.
- [Pregled povijesti Pod-a](#omnipod-dash-view-pod-history), uključujući male boluse *Korekcija bazala* koje upravljački program šalje sam.

Pod istječe 72 sata nakon aktivacije (**Pod istječe**). Nastavlja isporučivati inzulin tijekom dodatnog razdoblja od 8 sati i zaustavlja se u trenutku **Konačni istek Pod-a**, 80 sati nakon aktivacije.

(omnipod5-settings)=
## Postavke za Omnipod 5

Otvorite ih ikonom **Postavke** (zupčanik) na zaslonu pumpe Omnipod 5 ili gumbom **Postavke** na kartici **Omnipod 5** u **Konfiguracija** > **Pumpa**.

Postavke su iste kao postavke za DASH, u tri odjeljka:

- [Potvrdni zvučni signali](#omnipod-dash-settings): zvučni signali Pod-a za bolus, bazal, **SMB** i **TBR**.
- **Upozorenja**: podsjetnik na istek, upozorenje o isteku i upozorenje o niskoj razini spremnika. Ako ih promijenite dok je Pod aktivan, **AAPS** šalje nove postavke upozorenja na Pod.
- **Obavijesti**: hoće li **AAPS** pustiti zvuk kada nije siguran je li **TBR**, **SMB** ili bolus isporučen, te kada je isporuka suspendirana.

Nema odjeljka **Napredne postavke**: trajno Bluetooth uparivanje (bonding) nije dostupno za Omnipod 5.

(omnipod5-troubleshooting)=
## Rješavanje problema

Većina problema ista je kao kod DASH-a: pogledajte [Rješavanje problema](#omnipod-dash-troubleshooting) i [Problemi s Bluetoothom](../GettingHelp/BluetoothTroubleshooting.md). Sljedeće vrijedi samo za Omnipod 5.

### Problemi s certifikatom

- *Nije moguće povezati se. Za dohvaćanje vašeg certifikata za Omnipod 5 potrebna je internetska veza.*: spojite telefon na internet i pritisnite **Pokušaj ponovno**.
- Prijava na GitHub je odbijena: provjerite je li adresa e-pošte vašeg GitHub računa potvrđena i je li račun star najmanje 7 dana.
- *Pogreška pri uvozu certifikata* ili *Nije moguće uvesti certifikat. Pokušajte ponovno.*: vratite se na zaslon pumpe i ponovno pritisnite **Aktiviraj Pod**.
- *WebView na ovom uređaju ne podržava most za certifikat.*: ažurirajte **Android System WebView** iz Trgovine Google Play i pokušajte ponovno.

### Nesigurne naredbe

Ako telefon izgubi vezu s Pod-om dok šalje naredbu, **AAPS** možda neće znati je li naredba izvršena. Tada prikazuje obavijest, na primjer *Nije moguće provjeriti je li SMB bolus (0,55 J) uspio. Osvježite status Pod-a kako biste potvrdili ili odbacili ovu naredbu.*

Pritisnite **Osvježi** na zaslonu pumpe Omnipod 5 kada je Pod u dometu. Dok nesigurna naredba nije potvrđena ili odbačena, **AAPS** ne šalje nove boluse ni **TBR-ove** (*Raniju dozu nije bilo moguće potvrditi s Pod-om, pa nova nije poslana.*).

### Kvarovi Pod-a

Kada Pod otkaže, prestaje isporučivati inzulin i oglašava se zvučnim signalom. **AAPS** prikazuje obavijest s kodom kvara. Polje **PDM obavijest** na zaslonu pumpe govori vam što se dogodilo, kao što bi to učinila aplikacija Omnipod 5, na primjer *Otkriveno začepljenje. Isporuka inzulina je zaustavljena. Odmah promijenite Pod. Provjerite GUK.*

Provjerite glukozu u krvi, zatim [deaktivirajte Pod](#omnipod-dash-deactivate-pod) i aktivirajte novi. Pod koji je zakazao ne može se ponovno koristiti.

(omnipod5-help)=
## Gdje dobiti pomoć

Upravljački program za Omnipod 5 izrađuju volonteri. Najprije pročitajte ovu stranicu i [stranicu Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Zatim pitajte na kanalu *#AAPS* na **Discordu** ([poveznica za pozivnicu](https://discord.gg/4fQUWHZ4Mw)) ili pogledajte [Gdje mogu dobiti pomoć?](../GettingHelp/WhereCanIGetHelp.md). Prijavite greške na [GitHub Issues](https://github.com/nightscout/AndroidAPS/issues) zajedno sa svojim [datotekama dnevnika](../GettingHelp/AccessingLogFiles.md).
