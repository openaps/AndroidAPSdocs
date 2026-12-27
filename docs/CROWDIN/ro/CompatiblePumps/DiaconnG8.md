# Diaconn G8

```{contents} Table of contents
:depth: 1
:local: true
```

## Capacități pompă cu AAPS

* Comunică cu **AAPS** prin Bluetooth-ul nativ al telefonului dumneavoastră, fără un dispozitiv de comunicare suplimentar.
* Schimbările de oră de vară și de fus orar trebuie gestionate manual.

## Cuplarea pompei de insulină prin Bluetooth

- Apăsați **meniul** (☰) din colțul din stânga sus.

![Meniul cu intrarea Configurație](../images/v4/Configuration/configuration_menu.png)

- Apăsați **Configurație** > **Pompă** și selectați **Diaconn G8**.

![Configurație > Pompă cu modulul Diaconn G8](../images/v4/Configuration/configuration_pump_list_3.png)

După ce este selectat, cardul **Diaconn G8** afișează două butoane, **Setări** și **Deschideți modulul**:

![Modulul Diaconn G8 selectat în Configurație > Pompă](../images/v4/Pumps/diaconn_g8_enabled.png)

**Setări** deschide setările driverului Diaconn G8 (vedeți mai jos [Setările pompei de insulină Diaconn G8](#diaconn-g8-insulin-pump-option-setting)).

**Deschideți modulul** (sau **Gestionați** > **Pompă**) deschide ecranul pompei Diaconn G8. Înainte de asocierea pompei, ecranul arată astfel:

![Ecranul pompei Diaconn G8 înainte de asociere](../images/v4/Pumps/diaconn_g8_pump_screen.png)

![imagine](../images/DiaconnG8/DiaconnG8_04.jpg)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4, asocierea începe de la butonul **Asociați** de pe ecranul pompei; nu există setarea **Pompa selectată**.
```

- Pe ecranul pompei, apăsați **Asociați**. Se deschide ecranul **Asocierea pompei Diaconn** și **AAPS** caută pompe din apropiere.
- Apăsați numărul de model al pompei de insulină după ce apare în listă (de exemplu **DIACONN-65010**).

![Ecranul Asocierea pompei Diaconn în timpul căutării pompelor](../images/DiaconnG8/DiaconnG8_05.png)

- Există două opțiuni pentru a verifica numărul modelului:

1. Ultimele 5 cifre ale numărului SN de pe spatele pompei.
2. Apăsați pe butonul O > Informații > BLE > Ultimele 5 cifre.

![imagine](../images/DiaconnG8/DiaconnG8_06.jpg)

- După ce selectați pompa, apare o fereastră care cere un cod PIN. Introduceți numărul PIN afișat pe pompă pentru a finaliza conexiunea.

 ![imagine](../images/DiaconnG8/DiaconnG8_07.jpg)

- Când este afișat **Asociere reușită!**, apăsați **OK** pentru a reveni la ecranul pompei.

## Verificarea stării pompei și sincronizarea jurnalelor

- După ce pompa este conectată, deschideți ecranul pompei (**Gestionați** > **Pompă**). Afișează starea pompei (baterie, rezervor, ultima conexiune, ultimul bolus, rata bazală și altele).
- Apăsați **Actualizați** pentru a vă conecta la pompă, a actualiza starea și a sincroniza jurnalele.
- Apăsați **Istoric pompă** pentru a vedea istoricul citit din pompă.

![imagine](../images/DiaconnG8/DiaconnG8_08.jpg)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4, starea pompei este afișată pe ecranul pompei (**Gestionați** > **Pompă**) și se sincronizează cu butonul **Actualizați**.
```

(diaconn-g8-bluetooth-troubleshooting)=

## Depanare Bluetooth

**Ce trebuie să faceți în cazul unei conexiuni Bluetooth instabile cu pompa.**

### Metoda 1) Reporniți AAPS, apoi verificați din nou pompa

- Apăsați **meniul** (☰) din colțul din stânga sus.
- Apăsați **Ieșiți** în partea de jos a meniului.

![Meniul cu intrarea Ieșire în partea de jos](../images/v4/Configuration/configuration_menu.png)

- Porniți din nou **AAPS** și verificați conexiunea cu pompa.

### Metoda 2) Dacă prima metodă nu funcționează, deconectați Bluetooth-ul și apoi reconectați-l.

- Apăsați și mențineți apăsat butonul Bluetooth din partea de sus timp de aproximativ 3 secunde.

![imagine](../images/DiaconnG8/DiaconnG8_11.jpg)

- Apăsați pe butonul de setare al pompei de insulină Diaconn G8 asociate.

![imagine](../images/DiaconnG8/DiaconnG8_12.jpg)

- Dezasociați.

![imagine](../images/DiaconnG8/DiaconnG8_13.jpg)

- În **AAPS**, deschideți ecranul pompei (**Gestionați** > **Pompă**), apăsați **Dezasociați** și confirmați **Resetați informațiile de asociere?**.
- Repetați procesul de asociere cu Bluetooth pentru pompă (vedeți mai sus).

## Informații suplimentare

(diaconn-g8-insulin-pump-option-setting)=

### Setări pompă de insulină Diaconn G8

- **Configurație** > **Pompă** > **Diaconn G8** > **Setări**
- Sau, pe ecranul pompei (**Gestionați** > **Pompă**), apăsați pictograma de setări (roată dințată) din colțul din dreapta sus.

![Setările driverului Diaconn G8](../images/v4/Pumps/diaconn_g8_settings.png)

- **Viteză bolus** stabilește cât de repede administrează pompa un bolus.
- Dacă opțiunea **Înregistrați schimbarea rezervorului** este activată, detaliile relevante sunt încărcate automat în careportal atunci când apare un eveniment „Schimbare insulină”.
- Dacă opțiunea **Înregistrați schimbarea canulei** este activată, detaliile relevante sunt încărcate automat în careportal atunci când apare un eveniment „Schimbarea locului de inserție”.
- Dacă opțiunea **Înregistrați schimbarea furtunului** este activată, detaliile relevante sunt adăugate automat ca notă atunci când apare un eveniment „Schimbare furtun”.
- Dacă opțiunea **Înregistrați schimbarea bateriei** este activată, detaliile relevante sunt încărcate automat în careportal atunci când apare un eveniment „Schimbare baterie”. Puteți înregistra singur o schimbare de baterie cu **Gestionați** > **Schimbare baterie pompă**. (Notă: Pentru a schimba bateria, vă rugăm să opriți toate funcțiile în curs ce implică injectar înainte de a continua)
- **Sincronizați în Cloud Diaconn** trimite jurnalele pompei în Diaconn Cloud.

![Meniu acțiuni Diaconn G8](../images/DiaconnG8/DiaconnG8_15.jpg)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4, o schimbare de baterie se înregistrează cu **Gestionați** > **Schimbare baterie pompă**; nu există fila **Acțiuni**.
```

### Funcția de bolus extins

- Dacă utilizați bolusul extins, acesta va dezactiva bucla închisă.
- Vedeți [această pagină](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment) pentru detalii de ce bolusul extins nu funcționează într-un scenariu de buclă închisă.

## Unde să obțineți ajutor

Driverul Diaconn G8 este dezvoltat de comunitate, pe bază de **voluntariat**. Înainte de a cere ajutor, vă rugăm:

1. **Citiți** secțiunea relevantă din această documentație pentru a confirma cum este destinată să funcționeze funcția.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md).
3. **Raportați o eroare** căutând printre [problemele existente](https://github.com/nightscout/AndroidAPS/issues); dacă a dumneavoastră nu este listată, deschideți o [problemă nouă](https://github.com/nightscout/AndroidAPS/issues) și atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).

Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, versiunea **AAPS** și o descriere simplă a problemei (ce s-a schimbat, când a funcționat ultima dată).
