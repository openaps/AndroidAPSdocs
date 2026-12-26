# Prezentare generală a componentelor

**AAPS** nu este doar o aplicație (construită de dumneavoastră); este unul dintre mai multele module ale sistemului dumneavoastră de buclă închisă. Înainte de a alege componentele, este bine să consultați documentația componentelor.

![Prezentare generală a componentelor](../images/modules.png)

```{admonition} IMPORTANT SAFETY NOTICE
:class: important

Fundamentul caracteristicilor de siguranță **AAPS** discutate în această documentație se bazează pe caracteristicile de siguranță ale hardware-ului utilizat pentru a construi sistemul dumneavoastră. Pentru a închide o buclă automată de dozare a insulinei, este extrem de important să utilizați doar o pompă de insulină și un CGM testate, complet funcționale și aprobate de instanțele oficiale din țara dumneavoastră. Modificările hardware sau software ale acestor componente pot cauza dozări neașteptate de insulină, ce provoacă riscuri semnificative pentru utilizator. Dacă găsiți sau vi se oferă pompe de insulină sau receptoare CGM defecte, modificate sau fabricate de dumneavoastră, **nu le utilizați** pentru a crea un sistem **AAPS**.

În plus, este la fel de important să se utilizeze numai materiale originale, cum ar fi inseratoarele, canule și recipiente de insulină aprobate de fabricant pentru a fi utilizate cu pompa sau CGM. Utilizarea unor materiale netestate sau modificate poate cauza inexactitate CGM și erori de dozare a insulinei. Insulina este foarte periculoasă atunci când este administrată greșit - vă rugăm să nu vă jucați cu viața prin modificarea consumabilelor.

Nu în ultimul rând, nu trebuie să luați inhibitori ai SGLT-2 (gliflozine), deoarece aceștia scad incalculabil nivelul zahărului din sânge. Asocierea cu un sistem care scade ratele bazale pentru a crește glicemia este deosebit de periculoasă, deoarece, din cauza gliflozinelor, această creștere a glicemiei poate să nu apară și se poate ajunge la o stare periculoasă de lipsă de insulină. [Mai multe informații aici](#PreparingForAaps-no-sglt-2-inhibitors).
```

## Module necesare

### Algoritm de dozaj individual bun pentru tratamentul diabetului dumneavoastră

Chiar dacă nu este ceva de creat sau de cumpărat, este probabil „modulul” cel mai subestimat — dar este esențial. Când lăsați un algoritm să vă ajute să gestionați diabetul, acesta trebuie să cunoască setările corecte, ca să nu facă greșeli grave. Chiar dacă încă vă lipsesc alte module, puteți deja să vă verificați și să vă adaptați **Profilul** în colaborare cu echipa dumneavoastră medicală de diabet.

**Profilul** include:

- RB (Rate bazale): furnizează insulină de fond;
- ISF (factorul de sensibilitate la insulină): cât de mult va fi redus nivelul glicemiei cu 1 unitate de insulină;
- CR (raportul carbohidraților): câte grame de carbohidrați sunt acoperite de o unitate de insulină.

Majoritatea utilizatorilor de buclă utilizează setări circadiene, rate bazale, ISF și CR, care adaptează sensibilitatea hormonală a insulinei în timpul zilei.

Pe lângă **Profil**, trebuie să configurați și **insulina** în **Gestionați → Setări insulină**, inclusiv DIA (durata de acțiune a insulinei) — vedeți [Setări insulină](#Config-Builder-insulin-dia).

Mai multe informații despre **Profil** găsiți [pe pagina dedicată](../SettingUpAaps/YourAapsProfile.md).

### Telefon

Vedeți pagina dedicată [Telefoane](../Getting-Started/Phones.md).

### Pompa de insulină

Vedeți pagina dedicată [Pompele compatibile](../Getting-Started/CompatiblePumps.md).

**Avantajele și dezavantajele unor modele de pompă**

Combo, Insight și pompele Medtronic mai vechi sunt pompe solide și pot fi folosite în buclă. Combo are avantajul că oferă mult mai multe tipuri de seturi de perfuzie din care puteți alege, deoarece are un conector Luer-Lock standard. Iar bateria este una obișnuită, pe care o puteți cumpăra de la orice benzinărie sau magazin deschis non-stop. Dacă chiar aveți nevoie de una, o puteți fura/împrumuta din telecomanda din camera de hotel ;-).

Avantajele DanaR/RS și Dana-i față de Combo, ca pompă preferată, sunt însă:

- Asocierea inițială este mai simplă cu Dana-i/RS. Dar, de obicei, faceți asta o singură dată, așa că are impact doar dacă vreți să testați o nouă funcție cu pompe diferite.
- Până acum, Combo funcționează prin analizarea ecranului. În general, funcționează excelent, dar este lent. Pentru buclă, acest lucru nu contează prea mult, deoarece totul funcționează în fundal. Totuși, trebuie să fiți conectat mult mai mult timp, deci există mai mult timp în care conexiunea BT se poate întrerupe, ceea ce nu este ușor dacă vă îndepărtați de telefon în timp ce faceți bolusul și gătiți.
- Combo vibrează la sfârșitul TBR-urilor, iar DanaR vibrează (sau emite semnale sonore) la SMB. Noaptea, probabil veți folosi TBR-uri mai mult decât SMB.  Dana-i/RS poate fi configurată astfel încât să nu emită semnale sonore și să nu vibreze.
- Citirea istoricului de pe Dana-i/RS în câteva secunde, împreună cu carbohidrații, face posibilă schimbarea ușoară a telefonului în modul offline și continuarea buclei imediat ce sosesc câteva valori CGM.
- Toate pompele cu care poate comunica **AAPS** sunt rezistente la apă la livrare. Doar pompele Dana sunt, de asemenea, „rezistente la apă prin garanție”, datorită compartimentului sigilat al bateriei și sistemului de umplere a rezervorului.

### Sursă valoare glicemie

Vedeți pagina dedicată [CGM-uri compatibile](../Getting-Started/CompatiblesCgms.md).

### Fișierul **AAPS**-.apk

Componenta principală a sistemului. Pentru a instala aplicația, trebuie mai întâi să construiți singur fișierul apk. Instrucțiunile sunt [aici](../SettingUpAaps/BuildingAaps.md).

### Server de raportare

Un server de raportare afișează datele dumneavoastră despre glicemie și tratamente și creează rapoarte pentru analize detaliate. În prezent sunt disponibile două servere de raportare pentru AAPS: [Nightscout](#SettingUpTheReportingServer-nightscout) și [Tidepool](#SettingUpTheReportingServer-tidepool). Ambele oferă modalități de a vizualiza datele dumneavoastră despre diabet în timp și oferă statistici despre **timpul în interval** (TIR) și alte măsurători.

Serverul de raportare este independent de celelalte module. Dacă nu doriți să folosiți un server de raportare, trebuie să știți că nu este obligatoriu pentru funcționarea pe termen lung a **AAPS**. Dar tot trebuie să configurați unul, deoarece este necesar pentru îndeplinirea [**Obiectivului 1**](#objectives-objective1).

Informații suplimentare despre configurarea serverului de raportare găsiți [aici](../SettingUpAaps/SettingUpTheReportingServer.md).

## Module opționale

### Ceas inteligent

Puteți alege orice ceas inteligent cu **Wear OS 3** sau mai nou. Pentru detalii, vedeți [Ceasurile inteligente și AAPS](../Getting-Started/Watches.md).

Utilizatorii creează o [listă de telefoane și ceasuri testate](#Phones-list-of-tested-phones). Există diferite cadrane care se pot folosi cu **AAPS**, pe care le găsiți [aici](../WearOS/WearOsSmartwatch.md).

### xDrip

Chiar dacă nu aveți nevoie de aplicația xDrip ca **sursă glicemie**, o puteți folosi în continuare, de exemplu pentru alarme sau pentru o altă afișare a glicemiei. Puteți avea oricâte alarme doriți, puteți specifica ora la care o alarmă trebuie să fie activă, puteți alege dacă poate suprascrie modul silențios etc. Unele informații despre xDrip găsiți [aici](../CompatibleCgms/xDrip.md). Rețineți că documentația acestei aplicații nu este întotdeauna la zi, deoarece aplicația se schimbă rapid.

## Ce trebuie făcut în timp ce așteptați modulele

Uneori durează ceva timp până când obțineți toate modulele pentru închiderea buclei. Dar nu vă faceți griji, sunt multe lucruri pe care le puteți face în timp ce așteptați. Este **necesar** să verificați și (unde este cazul) să adaptați ratele bazale (BR), raportul insulină-carbohidrați (IC), factorii de sensibilitate la insulină (ISF) etc. Și poate că bucla deschisă este o modalitate bună de a testa sistemul și de a vă familiariza cu **AAPS**. În acest mod, **AAPS** oferă recomandări de tratament pe care le puteți executa manual.

Puteți continua să citiți documentația de aici, puteți intra în legătură cu alți utilizatori de buclă online sau offline, puteți [citi](../UsefulLinks/BackgroundReading.md) documentații sau ce scriu alți utilizatori de buclă (chiar dacă trebuie să fiți atenți: nu tot ce se scrie este corect sau bun pentru a fi reprodus de dumneavoastră).

**Gata?** Dacă aveți toate componentele **AAPS** la un loc (felicitări!) sau cel puțin suficiente pentru a începe în modul buclă deschisă, ar trebui să citiți mai întâi [descrierea obiectivelor](../SettingUpAaps/CompletingTheObjectives.md) înainte de fiecare obiectiv nou și să vă configurați hardware-ul.
