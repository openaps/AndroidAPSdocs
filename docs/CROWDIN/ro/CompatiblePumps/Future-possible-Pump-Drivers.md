# Controlere de pompe (posibile) viitoare

Aceasta este o listă cu unele pompe de pe piață, stadiul suportului lor în alte sisteme de buclă și stadiul lor în AAPS. La final găsiți câteva informații despre ce îi trebuie unei pompe pentru a fi „compatibilă cu bucla”.

    {contents} Cuprins
    :depth: 1
    :local: true

## Pompe în faza de integrare în AAPS

**În curând:** driverele pentru aceste pompe sunt în dezvoltare și funcționează deja în versiunile de test.

Omnipod 5 ([Pagina de pornire](https://www.omnipod.com/))

![Driver Omnipod 5 în dezvoltare](../images/future-pumps/omnipod5-driver.png)

Vedeți [Omnipod 5](../CompatiblePumps/Omnipod5.md) pentru modul în care funcționează driverul aflat în dezvoltare.

Tandem: t:Mobi ([Pagina de pornire](https://www.tandemdiabetes.com/))

![Driver Tandem t:Mobi în dezvoltare](../images/future-pumps/tandem-mobi-driver.png)

## Pompe care pot fi folosite în buclă

### Kaleido ([Pagina de pornire](https://www.hellokaleido.com/))

**Stare buclă:** Pompa este un candidat la buclă, dar protocolul este necunoscut în acest moment. Producătorul nu are niciun interes pentru sursa deschisă.

**Cerință hardware pentru AAPS:** Nici una. Se pare că are Bluetooth.

### Tandem: t:slim X3 ([Pagina de pornire](https://www.tandemdiabetes.com/about-us/pipeline))

**Stare buclă:** posibil viitor candidat pentru buclă. Se speră că t:slim X3 va permite controlul complet de pe un telefon, ceea ce ar face posibil suportul AAPS, dar calendarul și funcțiile sunt încă necunoscute.

**Cerință hardware pentru AAPS:** Nici una. Se așteaptă să aibă Bluetooth.

**Comentarii:** Încă nelansată. t:slim X3 pare să fie amânată în mod repetat în planurile Tandem, în favoarea t:Mobi (inclusiv o versiune fără tub) și Sigi (pompa lor patch).

### Twiist ([Pagina de pornire](https://www.twiist.com/))

**Stare buclă:** candidat pentru buclă.

**Cerință hardware pentru AAPS:** Nici una. Are Bluetooth.

### Pompă de insulină Willcare ([Pagina de pornire](http://shinmyungmedi.com/en/))

**Stare buclă:** Momentan nu este un candidat pentru buclă, dar personalul lor ne-a contactat și sunt interesați să facă pompa compatibilă cu bucla (se pare că lipsesc doar comenzile de citire/setare a profilului).

**Cerință hardware pentru AAPS:** Nici una. Se pare că are Bluetooth.

**Comentarii:** Deoarece firma este interesată de integrarea cu AAPS, ar putea face implementarea chiar ei.

### Ypsopump ([Pagina de pornire](https://www.ypsomed.com/))

**Stare buclă:** candidat pentru buclă. Protocolul Bluetooth al pompei a fost descifrat prin inginerie inversă de comunitate, deci comunicarea cu ea este posibilă în principiu.

**Cerință hardware pentru AAPS:** Nici una. Are Bluetooth.

**Comentarii:** Ypsopump își protejează comunicarea Bluetooth cu o criptare puternică, realizată de o terță parte. Lucrul cu ea este dificil din punct de vedere tehnic, ceea ce face greu de construit și de întreținut un driver fiabil. Nu există încă un driver AAPS gata pentru utilizare.

## Pompe care nu se mai vând (companii care nu mai funcționează)

### Animas Vibe

### Animas Ping

### Cellnovo

### Accu-Chek Insight

**Comentarii:** Sfârșitul suportului martie 2025.

## Pompe cu care nu se poate face buclă

### Bluetooth Medtronic

**Comentarii:** Medtronic [s-a retras](https://www.tidepool.org/blog/tidepool-loop-partner-update-ace-pumps).

### Tandem: t:slim X2 ([Pagina de pornire](https://www.tandemdiabetes.com/))

**Comentarii:** Protocolul Bluetooth Tandem a fost descifrat prin inginerie inversă, dar pe t:slim X2 se pot administra doar bolusuri — administrarea bazalei nu poate fi controlată — deci nu poate fi folosită în siguranță pentru buclă. Este puțin probabil să se schimbe acest lucru, decât dacă Tandem permite controlul complet al X2 de pe un telefon, ceea ce ar veni mai probabil odată cu t:slim X3.

### Accu-Chek Solo

**Comentarii:** Niciun succes al comunității în comunicarea cu pompa Solo.

## Cerințe pentru pompele cu care se poate face Buclă

**Cerințe preliminare**

- Pompa trebuie să accepte un fel de control de la distanță. (BT, radio frecvență etc.)
- Protocolul este descifrat/documentat/șamd

**Cerință minimă**

- Setarea ratei bazale temporare
- Preia Starea
- Anulează Rata Bazală Temporară

**Pentru oref1(SMB) sau Bolus:**

- Setarea bolusului

**Bine de avut**

- Anulează Bolus
- Preia Profilul Bazalei (aproape obligatoriu)
- Setare Profil Bazală (bine de avut)
- Citirea istoricului 

**Altele (nu sunt necesare, dar bune de avut)**

- Setați bolus extins
- Anulează bolusul extins
- Citirea istoricului
- Citirea DZT (doza zilnică totală)

### Suport pentru alte pompe

Dacă aveți și alte pompe a căror starea doriți să o aflați, vă rugăm să ne contactați pe Discord.