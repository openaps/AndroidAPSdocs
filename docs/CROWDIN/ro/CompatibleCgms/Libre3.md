# **Freestyle Libre 3** și 3+

Freestyle Libre 3 (FSL3) necesită o configurare specială pentru a putea primi valorile glicemiei în AAPS. Există două modalități posibile de a obține valorile Freestyle Libre 3 (FSL3) în AAPS.

![FL3](../images/libre3/libre3_juggluco_xdrip_data_flow.jpeg)

Metodele de mai jos pentru a realiza acest lucru sunt prin intermediul aplicației separate Juggluco. Folosește Juggluco pentru a primi de la senzor date brute, la interval de 1 minut, care sunt apoi trimise către xDrip sau AAPS. Senzorii noi pot fi porniți fie cu aplicația Libre 3, fie direct în Juggluco. Ghidul de mai jos indică procesul de pornire al unui senzor cu aplicația Juggluco. Dacă senzorul a fost pornit cu un cont Libreview conectat, este de asemenea posibilă comutarea între Juggluco și aplicația Libre 3 ca destinatar.

Juggluco poate, de asemenea, să transmită date către LibreView pentru partajarea cu furnizorii de servicii medicale atunci când senzorul este pornit cu aplicația Libre 3.

În xDrip, senzorul poate fi calibrat în intervalul de la -40 mg/dL la +20 mg/dL (-2,2 mmol/L la +1,1 mmol/L), pentru a compensa diferențele dintre o măsurare manuală cu glucometrul și citirile senzorului.

## Metoda 1: utilizați citiri din minut în minut în mod direct
**AAPS** este conceput pentru citiri la 5 minute. Prin urmare, procesarea valorilor din minut în minut are limitări ocazionale.

Vedeți [aici](#juggluco-to-aaps).


## Metoda 2: convertiți citirile de la minut la minut în valori de 5 minute prin xDrip
Această metodă folosește Juggluco pentru a primi de la senzor date brute, la interval de 1 minut, care sunt apoi trimise către xDrip, unde sunt netezite în date la interval de 5 minute, trimise apoi către AAPS.

### Pasul 1: Configurare Juggluco
Descărcați și instalați aplicația Juggluco de [aici](https://www.juggluco.nl/Juggluco/download.html). Urmați instrucțiunile de [aici](https://www.juggluco.nl/Juggluco/libre3/)

Asigurați-vă că trimiteți valorile glicemiei către xDrip: în setările Juggluco puteți configura Juggluco să trimită valoarea glicemiei către alte aplicații. Juggluco poate trimite trei tipuri de astfel de difuzări: **difuzarea aplicației modificate Libre** a fost la origine utilizată de aplicația modificată Librelink și poate fi folosită pentru a trimite valori ale glicemiei către xDrip.

### Pasul 2: Configurare xDrip

Valorile glicemiei sunt primite de aplicația xDrip de pe telefon.

- Dacă nu l-ați configurat deja, descărcați [xDrip](https://github.com/NightscoutFoundation/xDrip) și urmați instrucțiunile din [pagina de setări xDrip](../CompatibleCgms/xDrip.md).
- În xDrip selectați „Libre2 (patched app)” ca sursă de date.
- Dacă este necesar, introduceți "BgReading:d,xdrip libre_receiver:v" în Less Common Settings → Extra Logging Settings → Extra tags for logging. Aceasta va înregistra mesaje de eroare suplimentare pentru depanare.

![Jurnalizarea xDrip LibreLink](../images/Libre2_Tags.png)

- Din punct de vedere tehnic, valoarea curentă a glicemiei este transmisă către xDrip în fiecare minut. Un filtru de medie ponderată calculează o valoare netezită pe baza ultimelor 25 de minute, în mod implicit. Puteți schimba perioada din meniul NFC Scan features.

  → Meniu hamburger → Settings → NFC Scan features → Smooth libre 3 data when using xxx method

  ![Setări avansate xDrip pentru Libre 2 & valori brute](../images/libre3/xDrip_Libre3_Smooth.png)



### Pasul 3: Porniți senzorul în xDrip

În xDrip porniți senzorul cu „Start Sensor” și „not today”. Nu este necesar să țineți telefonul mobil pe senzor. De fapt, "Start Senzor" nu va porni fizic niciun senzor Libre 3 sau nu va interacționa cu aceștia în vreun caz. Aceasta doar anunță xDrip că un senzor nou furnizează valori ale glicemiei. Dacă este posibil, introduceți două valori măsurate din sânge pentru calibrarea inițială. Acum valorile glicemiei ar trebui să fie afișate în xDrip la fiecare 5 minute. Valorile pierdute, spre exemplu pentru că ați fost prea departe de telefon, nu vor fi recuperate înapoi.

Așteptați cel puțin 15-20 minute dacă nu există încă date.

După o schimbare de senzor, xDrip va detecta automat noul senzor și va șterge toate datele de calibrare. Puteți verifica glicemia după activare și puteți face o nouă calibrare inițială.

### Pasul 4: Configurați AAPS

- Vedeți [aici](#juggluco-to-xdrip) și reveniți.

- Dacă **AAPS** nu primește valori ale glicemiei când telefonul este în modul avion, folosiți „Identify receiver”
- Dezactivați netezirea (se face deja în xDrip)

## Schimbări ulterioare ale senzorilor

1. Deschideți Juggluco și notați numărul de serie al senzorului existent

![Număr de serie Libre](../images/libre3/step_13.jpg)

2. Acum pur și simplu scanați noul senzor cu cititorul NFC al telefonului. Juggluco va afișa o notificare în cazul în care procesul a fost inițiat cu succes.
3. Când sunteți gata să dezactivați senzorul vechi, atunci deschideți meniul Juggluco prin apăsare oriunde în spațiul gol din colțul din stânga sus al ecranului.
4. Selectați senzorul expirat și apăsați "Terminare"

![Opriți senzorul](../images/libre3/step_14.jpg)

Notă: Când doi senzori sunt activi, Juggluco va trimite către xDrip cea mai recentă valoare de la oricare dintre senzori. Dacă senzorii nu sunt calibrați să citească glicemia în mod asemănător, acest lucru poate duce la valori ale glicemiei care sar brusc în xDrip. Dacă închideți senzorul greșit, îl puteți reactiva prin simpla scanare a senzorului.

## Comutați senzorul între aplicațiile Libre 3 și Juggluco

Dacă senzorul a fost pornit cu un cont Libreview conectat, este de asemenea posibilă comutarea între Juggluco și aplicația Libre 3 ca destinatar. Acest lucru necesită următorii pași:

1. Instalați aplicația Libre 3 din Google Playstore
2. Configurați aplicația Libre 3 cu contul Libreview cu care a fost activat senzorul.
3. Opriți forțat aplicația Juggluco în setările Android.
4. În meniul Libre 3, apăsați pe "Start Senzor", selectați "Da", "Următorul" și scanați senzorul dumneavoastră.
5. După câteva minute, valorile glicemiei trebuie să fie vizibile în aplicația Libre 3.

Pentru a trece de la aplicația Libre 3 la Juggluco, trebuie să opriți forțat aplicația Libre 3 din setările Android și să treceți la Pasul 1 & 2.

(libre3-experiences-and-troubleshooting)=
## Experiențe și depanări

### Depanarea conexiunii Libre3 -> Juggluco

- Asigurați-vă că folosiți o versiune curentă a aplicației Juggluco
- Verificați setările în conformitate cu acest ghid
- Uneori poate fi necesar să opriți forțat aplicațiile Libre 3 și Juggluco și să le reporniți.
- Dezactivați Bluetooth și activați-l din nou
- Așteptați ceva timp sau încercați să închideți Juggluco
- Versiunile mai vechi de Juggluco (sub 2.9.6) nu trimit date ulterioare de la senzorul Libre3 la dispozitive conectate (spre exemplu Juggluco pe WearOS). Este posibil să fie nevoie să apăsați pe "Retrimiteți datele" în aplicația Libre3 modificată (meniul Juggluco).

### Asistență suplimentară

Instrucțiuni originale: [jkaltes website](https://www.juggluco.nl/Juggluco/libre3/)

Depozit GitHub suplimentar: [Link GitHub](https://github.com/maheini/FreeStyle-Libre-3-patch)
