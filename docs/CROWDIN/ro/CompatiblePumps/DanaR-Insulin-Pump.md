# DanaR

*Aceste instrucțiuni sunt destinate configurării aplicației și pompei pentru modelul de pompă DanaR. Vizitați [Pompa de insulină DanaRS](./DanaRS-Insulin-Pump.md) dacă aveți în schimb DanaRS lansat în 2017.*

## Capacități pompă cu AAPS

* Comunică cu **AAPS** prin Bluetooth-ul nativ al telefonului dumneavoastră, fără un dispozitiv de comunicare suplimentar.
* Schimbările de fus orar și de oră de vară nu necesită nicio acțiune specială, deoarece pompa nu folosește propriul istoric.

## Instalare

* În pompă mergeți la Main Menu > Setting > User Option
* Porniți "8. Extended Bolus"

![Pompă DanaR](../images/danar1.png)

* Mergeți la Main Menu > Setting > Discovery
* În setările telefonului mergeți la Bluetooth, căutați dispozitivele din apropiere, selectați numărul de serie al pompei DanaR și introduceți parola (parola de asociere este 0000). Dacă DanaR nu apare în lista de dispozitive bluetooth găsite la scanare, restartați telefonul și scoateți bateria din pompa DanaR, înlocuiți-o și apoi porniți pașii de instalare de la început.

* În **AAPS**, deschideți **meniul** (☰) din colțul din stânga sus, mergeți la **Configurație** > **Pompă** și selectați tipul de DanaR pe care îl aveți (**DanaR**, **DanaR din Coreea** sau **DanaRv2**).
  
  ![Configurație > Pompă cu modulele DanaR](../images/v4/Configuration/configuration_pump_list_1.png)

* Deschideți ecranul pompei: apăsați **Deschideți modulul** pe cardul DanaR (sau mergeți la **Gestionați** > **Pompă**).

* Apăsați **Asociere**. Pe ecranul de asociere: 
  * Introduceți parola pompei la **Parola pompei** (parola implicită este 1234).
  * La **Selectați dispozitivul asociat**, apăsați numărul de serie al pompei DanaR. Dacă lista este goală, apăsați **Deschideți setările Bluetooth** și asociați mai întâi pompa cu telefonul (vedeți pasul de mai sus). Când reveniți în **AAPS**, pompa apare în listă. Dacă nu apare, apăsați pictograma de actualizare.
  * Apăsați **Asociere**. **AAPS** se conectează la pompă și verifică parola.
* Pentru a schimba setările driverului, apăsați **Setări** pe cardul DanaR din **Configurație** > **Pompă**: 
  * **Viteză bolus** (DanaR și DanaRv2): schimbați viteza implicită a bolusului (12 s/U, 30 s/U sau 60 s/U).
  * **Utilizați bolusuri extinse pentru >200%** (DanaR și DanaR din Coreea): activați această opțiune dacă doriți ca **AAPS** să permită o rată bazală de peste 200%. Rețineți că aceasta înseamnă că nu puteți folosi bucla cu TBR mari atunci când folosiți bolusuri extinse pentru mâncare.
* Setați pasul ratei bazale din pompă la 0,01 U/h
* Setați pasul bolusului în pompă la 0,1 U. **AAPS** citește pasul bolusului din pompă și îl folosește pentru fiecare bolus.
* Activați bolusurile extinse în pompă

## Traversarea fusurilor orare cu pompa Dana R

Pentru informații despre călătoriile de-a lungul fusurilor orare, consultați secțiunea [Călătorii de-a lungul fusurilor orare cu pompe](#timezone-traveling-danarv2-danars).

## Unde să obțineți ajutor

Driverul DanaR este dezvoltat de comunitate, pe bază de **voluntariat**. Înainte de a cere ajutor, vă rugăm:

1. **Citiți** secțiunea relevantă din această documentație pentru a confirma cum este destinată să funcționeze funcția.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md).
3. **Raportați o eroare** căutând printre [problemele existente](https://github.com/nightscout/AndroidAPS/issues); dacă a dumneavoastră nu este listată, deschideți o [problemă nouă](https://github.com/nightscout/AndroidAPS/issues) și atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).

Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, versiunea **AAPS** și o descriere simplă a problemei (ce s-a schimbat, când a funcționat ultima dată).