# Netezirea datelor de glicemie

Dacă datele **glicemice** sunt săltărețe/zgomotoase, **AAPS** poate doza incorect insulina ceea ce duce la valori mari sau mici ale glicemiei. Dacă observați erori sau date instabile la CGM, este important să dezactivați bucla până când problema este rezolvată. În funcție de CGM, astfel de probleme se pot datora configurației CGM din **AAPS** (după cum se explică mai jos); sau o problemă a locului de inserare al senzorului CGM (care poate necesita înlocuirea senzorului CGM).

## Omogenizarea datelor în AAPS

**AAPS** oferă opțiunea de a netezi datele în **AAPS**, nu în aplicația CGM. Deschideți **meniul** (☰), selectați [**Configurație**](../SettingUpAaps/ConfigBuilder.md), apoi **Netezire**. Există patru opțiuni și numai una poate fi activă la un moment dat: **Fără netezire**, **Netezire exponențială**, **Netezire medie** și **Filtru Kalman Nescentrat**.

![Configurație > Netezire](../images/v4/Configuration/configuration_smoothing.png)

### Omogenizare exponențială

În general, aceasta este opțiunea recomandată pentru început, deoarece este cea mai agresivă opțiune pentru rezolvarea zgomotului și rescrie cea mai recentă valoare. Cu toate acestea, vedeți tabelul de mai jos pentru alte recomandări specifice.

### Omogenizare medie

Această opțiune funcționează similar cu netezirea care a fost implementată anterior pe anumite platforme CGM. Este mai reactivă la modificările recente ale valorii glicemiei și, prin urmare, mai predispusă la un răspuns incorect la datele zgomotoase de la CGM.

### Fără netezire

Utilizați această opțiune numai dacă datele CGM sunt netezite corespunzător de aplicația colector înainte de a fi transmise la **AAPS**.

### Filtru Kalman Nescentrat (UKF)

Această opțiune folosește un model statistic pentru a estima continuu valoarea reală a glicemiei și viteza ei de variație din citirile primite (care pot fi zgomotoase), adaptându-se automat la cât de zgomotos este senzorul dumneavoastră în acel moment. De asemenea, detectează și respinge citirile izolate care se abat brusc. Este o alternativă mai avansată la netezirea exponențială și la cea medie, utilă dacă doriți ca netezirea să se adapteze singură la nivelul de zgomot variabil al senzorului, nu să folosească o metodă fixă.

(smoothing-xdrip-dexcom-g6)=

## Sugestii de utilizare a omogenizării

Puteți schimba metoda de netezire și automat, de exemplu în funcție de vechimea senzorului, cu [acțiunea de automatizare](#automations-automation-action) **Schimbați netezirea**.

|               |    Exponențial     |       Medie       | Fără netezire |
| ------------- |:------------------:|:-----------------:|:-------------:|
| G5/G6/ONE     | Dacă este zgomotos |                   |  Recomandat   |
| G7/ONE+/Stelo | Dacă este zgomotos | Dacă este stabilă |               |

Senzorii Libre sunt zgomotoși și pot necesita netezire. Dacă folosiți conexiunea directă xDrip sau sursa de date aplicația modificată (primirea de la altă aplicație, inclusiv Juggluco), [netezirea se face deja în aplicație](#libre2-value-smoothing-raw-values).

| Senzor / sursă de date | Juggluco | xDrip direct | xDrip bridge | xDrip patched app |
| ---------------------- |:--------:|:------------:|:------------:|:-----------------:|
| Libre 1/14 zile/Pro    |   N.A.   |     N.A.     |    Medie     |       N.A.        |
| Libre 2/2+ (EU)        |  Medie   |    Nimic     |    Medie     |       Nimic       |
| Libre 2/2+/3/3+        |  Medie   |     N.A.     |     N.A.     |       Nimic       |
