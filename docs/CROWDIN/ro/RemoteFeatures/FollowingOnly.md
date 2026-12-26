(following-aaps-no-interaction-with-the-aaps-system)=
# Doar urmărire (fără control de la distanță)

În plus față de gama de posibilități disponibile pentru controlul de la distanță _și_ urmărire a **AAPS** care sunt descrise în [Controlul de la distanță al AAPS](../RemoteFeatures/RemoteControl.md), există mai multe aplicații și dispozitive suplimentare pe care comunitatea le-a dezvoltat, să urmărească pur și simplu numerele (nivelul de glicemie și alte informații), fără a interacționa cu **AAPS**.

O bună imagine de ansamblu a numeroaselor opțiuni disponibile pentru a urmări **AAPS** se află pe pagina web [Nightscout follower](https://nightscout.github.io/nightscout/downloaders/#).

```{contents} Table of contents
:depth: 1
:local: true
```

Cele mai frecvente strategii utilizate în combinație cu **AAPS** sunt explicate mai detaliat în partea de jos.

## Aplicații telefon inteligent

```{contents} These are some of the main “follower” apps used by **AAPS** users. All of these apps are “free”: 
:depth: 1
:local: true
```

### Dexcom Follow ([Android](https://play.google.com/store/apps/details?id=com.dexcom.follow.region2.mgdl) și [iOS](https://apps.apple.com/fr/app/dexcom-follow-mg-dl-dxcm2/id1032203080))

![imagine](../images/remote_control_and_following/following_dexcom_follow.png)

* Dexcom Follow este compatibil cu o gamă largă de dispozitive mobile (atât Android cât și iPhone). Dexcom Follow poate fi utilizat chiar dacă nu utilizați aplicația oficială Dexcom pentru a primi datele de la senzori.

* Mulți îngrijitori sunt familiarizați cu Dexcom Follow, preferând interfața sa clară față de ceva mai complicat.

* Dexcom Follow este foarte bun pentru profesori/bunici și pentru cei care știu foarte puțin despre diabet și nivelul glicemiei. Are alerte personalizabile (nivelul glicemiei, ce sunet să se redea etc.). Alarmele pot fi oprite complet, dacă este necesar, ceea ce este foarte util dacă aveți un senzor care încă se obișnuiește cu corpul și creează multe hipoglicemii false.

#### Configurarea Dexcom Follow: ghid

Dacă folosiți aplicația Dexcom neoficială BYODA pentru a primi datele senzorului, ai putea trimite invitații urmăritorilor din aplicația BYODA.

Nu mai puteți trimite e-mailuri de invitație către urmăritorii Dexcom, din aplicații terțe. În xDrip, cererea de invitație va avea ca rezultat doar mesajul „invite not sent”.

Trebuie să instalați aplicația oficială Dexcom, să trimiteți invitația și apoi să dezinstalați aplicația oficială.

Pașii în acest sens sunt următorii:

1) Instalați aplicația oficială "Dexcom" pe _orice telefon inteligent_ (Android/iPhone), acesta poate fi telefonul de urmărire dacă este mai convenabil. 2) Autentificați-vă cu numele de utilizator și parola Dexcom, acestea sunt aceleași detalii de autentificare pe care le-ați folosi pentru Dexcom Clarity, dacă sunteți deja un client Dexcom/Clarity. Dacă nu ai un cont Dexcom, există opțiunea de a crea o nouă autentificare în acest moment.   
3) Glisați prin meniurile introductive. 4) Adăugați "niciun cod" pentru codul senzorului. 5) Sub Transmitter SN selectați "enter manually" și introduceți orice cod valid pentru transmițători (utilizați unul dintre codurile dumneavoastră pentru transmițătorii expirați. dacă știți unul, astfel încât nu interferează cu rularea transmițătorului curent, să aibă un format specific de anumite numere și litere: "NLNNL" și să utilizeze numai anumite combinații, deci este cel mai ușor să folosiți unul pe care deja îl știți valid). 6) Odată ce aplicația încearcă să găsească transmițătorul și senzorul, veți putea invita urmăritori: selectați cele trei puncte mici din stânga sus a aplicației și adăugați un nou urmăritor. De asemenea, poți folosi acest lucru dacă unul dintre urmăritorii tăi și-a schimbat dispozitivul manual și are nevoie de o invitație nouă, aici le puteți șterge din lista de urmăritori și retrimiteți un nou e-mail de invitație pe care îl puteți utiliza la noul lor dispozitiv mobil. 7) Pe telefonul de urmărire, instalați Dexcom Follow prin descărcarea acesteia din App Store (iPhone) sau Play (Android). Configurați aplicația Dexcom Follow, și vi se va solicita să vă deschideți e-mailul pentru a găsi invitația pentru a fi urmăritor.    
8) Acum puteți șterge aplicația oficială Dexcom G6.

Pentru Dexcom Follow, datele senzorului sunt apoi exportate de pe telefonul **AAPS** fie direct din BYODA, fie din xDrip, în funcție de aplicația pe care o folosiți.


### [Nightguard](https://apps.apple.com/fr/app/nightguard/id1116430352) (iOS)

![imagine](../images/remote_control_and_following/following_nightguard.png)

Avantaje (așa cum au fost raportate de utilizatori):

* Disponibil în [magazinul de aplicații](https://apps.apple.com/us/app/nightguard/id1116430352), simplă, ușor de utilizat.

* Glisați butonul sau scuturați telefonul pentru a amâna alarmele la diferite intervale între 5 minute și 24 de ore

* Personalizați alarmele (alerte mari, mici, citiri ratate atunci când nu există date de 15-45 de minute).

* Creștere/cădere rapidă timp de 2-5 citiri consecutive (alegerea dumneavoastră). De asemenea, puteți alege delta dintre două citiri distincte

* Amânare inteligentă așa că nu alertează dacă nivelurile se îndreaptă în direcția corectă

* Există o filă Îngrijire care pare să vă permită setarea unei noi ținte temporare pentru o anumită durată, să ștergeți ținta temporară sau să introduceți carbohidrați. **AAPS** nu preia aceste modificări din Nightscout, deci ele nu schimbă ce face **AAPS**.

Dezavantaje (așa cum au fost raportate de utilizatori)

* Disponibil doar pentru iOS

* Ținta temporară se prezintă ca 5 mmol indiferent de nivelul țintei temporare stabilite

* Nu arată niciodată rata bazalei temporare, chiar dacă arată bazală temporară

### [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) (Android)

![imagine](../images/remote_control_and_following/following_nightwatch.png)


* Nightwatch se comercializează în calitate de client Nightscout și monitorizează nivelurile de glicemie ale utilizatorului Nightscout fie pe telefonul Android, fie pe tabletă.

* Aplicația poate fi descărcată de pe [Google play](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) și afișează date glicemice în timp real.

* Utilizatorul poate fi avertizat prin alarme sonore puternice personalizate, pentru glicemie mică și mare.

* Datele de glicemie pot fi vizualizate fie în mmol/L, fie în mg/dL.

* Necesită Android 5.0 și mai mare.

* Are o interfață întunecată, valori și butoane mari, concepute pentru folosirea pe timp de noapte.

### xDrip (Android)

Puteți folosi xDrip ca urmăritor.

#### Cu Nightscout

Setați xDrip ca urmăritor Nightscout. Veți primi glicemia și tratamentele, dar nu bazala.

![imagine](../images/remote_control_and_following/xDrip+_Nightscout_Follower.png)

#### Fără Nightscout: xDrip ca sursă a datelor de glicemie

Dacă sursa de date a **AAPS** este xDrip (sau dacă xDrip poate primi glicemia și de la o altă aplicație, precum BYODA, Juggluco, ...), o puteți folosi de pe telefonul principal pentru a partaja datele cu urmăritorii xDrip, care afișează glicemia, tratamentele și ratele bazale.

![imagine](../images/remote_control_and_following/xDrip+_Master_Sync.png)

#### Fără Nightscout: xDrip ca aplicație companion pentru glicemie

Dacă sursa de date a **AAPS** nu este xDrip, dar puteți afișa datele de glicemie din sursa de date Companion App, o puteți folosi de pe telefonul principal pentru a partaja datele cu urmăritorii xDrip, care afișează glicemia, tratamentele și ratele bazale.

![imagine](../images/remote_control_and_following/xDrip+_Companion_Sync.png)

### xDrip4iOS (iOS)

![imagine](../images/remote_control_and_following/xdrip4ios.jpg)

xDripSwift a fost creat prin portarea aplicației originale xDrip pe iOS și a evoluat în „xDrip for iOS”, scris ca **xDrip4iOS**.

```{admonition} Further detail about how to attempt to obtain the original **xDrip4iOS** app
:class: dropdown
[Grupul de Facebook xDrip4iOS](https://www.facebook.com/groups/853994615056838/announcements) este principala comunitate de sprijin pentru xDrip4iOS și Shuggah. **xDrip4iOS** se poate conecta la multe sisteme CGM și transmițătoare diferite și poate afișa valorile glicemiei, grafice și statistici, precum și alarme. Poate de asemenea încărca date în Nightscout sau poate funcționa ca [aplicație de urmărire pentru Nightscout](https://xdrip4ios.readthedocs.io/en/latest/connect/follower/). 

„Cum pot obține **xDrip4iOS** pe iPhone-ul meu?”
Există două opțiuni:

1. Dacă aveți un Mac și un cont Apple Developer (99 EUR/USD pe an), vă puteți construi propriul xDrip4iOS [urmând instrucțiunile](https://xdrip4ios.readthedocs.io/en/latest/install/build/).

Dacă doriți, puteți deveni apoi „releaser” și puteți [partaja un xDrip4iOS prin Testflight personal](https://xdrip4ios.readthedocs.io/en/latest/install/personal_testflight/) cu până la 100 de alte persoane, ca să le ajutați.

2. Vă alăturați [grupului de Facebook xDrip4iOS](https://www.facebook.com/groups/853994615056838/announcements) și citiți postările fixate pentru metodele actuale de a obține aplicația. **Nu trebuie să cereți o invitație pentru aplicație** (citiți regulile grupului).
```



![imagine](../images/remote_control_and_following/following_xdrip4ios.png)

"Ce este **Shuggah**?" Un grup de dezvoltatori ucraineni au copiat codul proiectului pentru xDrip4iOS (care este partajat public pe GitHub) și l-a lansat pe App Store sub un cont de afaceri. Versiunea de Shuggah nu este gestionată în niciun fel de dezvoltatorii xDrip4iOS.

Grupul de Facebook [xDrip4iOS](https://www.facebook.com/groups/853994615056838/announcements) sprijină xDrip4iOS și aplicațiile Apple Watch compatibile.

### [Sugarmate](https://apps.apple.com/fr/app/sugarmate/id1111093108) (iOS)

![imagine](../images/remote_control_and_following/following_sugarmate.png)

![imagine](../images/remote_control_and_following/following_sugarmate_graph.png)


[Sugarmate](https://sugarmate.io/) poate fi descărcat pe iPhone din magazinul de aplicații. Sugarmate este compatibil cu:
* Apple iPhone (Necesită software versiunea 13.0 sau mai târziu)
* Apple iPad (Necesită software versiunea 13.0 sau mai târziu)
* Google Android (salvați aplicația web pe ecranul de pornire)

S-a raportat de către utilizatorii Sugarmate că poate fi folosit cu Apple CarPlay în SUA pentru a afișa citirile de glucoză în timpul conducerii. Încă nu s-a stabilit dacă acest lucru este posibil în țările din afara SUA. Dacă știți mai multe despre acest lucru, vă rugăm să adăugați detalii aici, în documentație, printr-o [propunere de modificare (pull request)](../SupportingAaps/HowToEditTheDocs.md), care se face rapid și ușor.


### [Spike](https://spike-app.com/) (iOS)

![imagine](../images/remote_control_and_following/following_spike.png)

Spike poate fi folosit ca receptor primar sau ca aplicație de urmărire, furnizând glicemii, alarme și IOB și multe altele.

Website-ul și aplicația nu mai sunt dezvoltate. Sprijin poate fi găsit pe [Facebook](https://www.facebook.com/groups/1973791946274873) și [Gitter](https://gitter.im/SpikeiOS/Lobby).

## Ceas inteligent pentru **Monitorizarea AAPS** (date complete de profil sau numai glicemie) unde **AAPS** rulează pe un telefon.

Vedeți [aici](../Getting-Started/Watches.md).


## Dispozitive pentru urmărirea AAPS

```{contents} Devices include:
:depth: 1
:local: true
```

### M5Stack

![imagine](../images/remote_control_and_following/following_m5stack.png)

M5Stack este o cutie mică care poate fi programată pentru multe aplicații. Proiectul lui Martin [M5Stack NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon/wiki) afișează valori și tendințe ale glicemiei senzorilor, IOB și COB. Este într-o cutie de plastic, dotată cu un ecran de culoare, slotul cardului microSD, 3 butoane, difuzor și baterie internă. Este un foarte bun monitor pentru glicemia și este relativ ușor de stabilit dacă ai un cont Nightscout. Utilizatorii îl rulează de obicei pe Wi-Fi-ul lor, dar unii utilizatori raportează că îl utilizează ca afișaj la motocicletă, printr-un hotspot Wi-Fi al telefonului.

### SugarPixel

SugarPixel este un dispozitiv pentru un sistem secundar de alertă pentru afișarea glicemiei pentru monitorizarea continuă a glucozei, care se conectează cu aplicația Dexcom sau cu aplicația Nightscout pe telefonul inteligent al utilizatorului. Dispozitivul afișează valorile glicemiei în timp real. Acest monitor hardware pentru CGM oferă alerte audio cu generare aleatorie de tonuri (extrem de puternice), alerte prin vibrație pentru persoanele cu deficiențe de auz, opțiuni de afișare personalizabile și urmărire nativă pentru mai mulți utilizatori.

![imagine](../images/remote_control_and_following/following_sugarpixel.png)

![imagine](../images/remote_control_and_following/following_sugarpixel_led_display.png)

* SugarPixel are mai multe opțiuni de afișare în mg/dl și mmol/l, pentru a se potrivi nevoilor utilizatorului, cu valori ale glicemiei codificate prin culori.
* Ecranul standard afișează glicemia, săgeata de tendință și delta. Delta este schimbarea cu + sau - de la ultima citire.
* SugarPixel poate fi personalizat pentru luminozitate scăzută, cu fața Glicemie și Timp, ca să vedeți valoarea glicemiei utilizatorului și ora curentă pe noptiera acestuia.
* Fața color a SugarPixel folosește tot ecranul pentru a afișa o singură culoare care reprezintă valoarea glicemiei. Acest lucru permite utilizatorului să vadă citirile glicemiei la distanță prin fereastră în timp ce se joacă în curtea din spate, terasă sau piscină.
* Ecranul Big BG (glicemie mare) este util pentru cei care țin dispozitivul pe noptieră și poartă ochelari sau lentile de contact.

### Ceas Nightscout pe Ulanzi TC001

**Nightscout Clock** este un software open source care rulează pe dispozitivul **Ulanzi TC001**. Se conectează cu serverele Dexcom sau Nightscout și afișează valorile glicemiei în timp real.

![Urmărirea ceasului Nightscout](../images/remote_control_and_following/FollowingNightscoutClock.png)

* Ceasul acceptă atât unități mmol/L, cât și mg/dL și include alarme sonore.
* Sunt disponibile mai multe afișaje; pentru o prezentare generală, vedeți [Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file#more-information-for-people-who-needs-it).
* Setarea și configurarea dispozitivului implică doar câțiva pași simpli. Odată configurat, are nevoie doar de alimentare electrică și de Wi-Fi pentru a funcționa.
* Dispozitivul Ulanzi TC001 este semnificativ mai ieftin decât SugarPixel.
* Programul și instrucțiunile de instalare pot fi găsite pe [Github Nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file).
* Acesta este dezvoltat și întreținut de Artiom Kenibasov, oferind suport pe grupul [Facebook AAPS Users group](https://www.facebook.com/groups/cgminthecloud/posts/8776932509094594/).

### PC (TeamViewer)
Unii utilizatori consideră că un instrument complet de acces la distanță, precum [Teamviewer](https://www.teamviewer.com/), este util pentru depanarea avansată de la distanță.
