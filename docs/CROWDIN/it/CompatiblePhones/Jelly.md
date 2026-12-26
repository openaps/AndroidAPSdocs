# Jelly

## Jelly Star Mini

**Funzioni**

* Android 13
* 8 GB di RAM

**Vantaggi**

* È davvero piccolo.
* Anche se lo dici alle persone, potrebbero non considerarlo un normale smartphone e accettarlo più facilmente come eccezione dove i telefoni di solito non sono ammessi.

**Svantaggi**

* Consigliato solo a chi usa il loop da tempo. Alcune impostazioni non sono facili da riconoscere: devi sapere per esperienza, da un normale telefono Android con AAPS, come e dove si trova ogni cosa. Alcuni pulsanti di AAPS sono piccoli e difficili da toccare: serve un tocco preciso, non dita grosse.
* Si può usare solo come telefono per il loop (LooperPhone). Meglio avere in tasca un normale smartphone. 

### Ottimizzazione della durata della batteria

Il Jelly ha funzioni di ottimizzazione molto forti che **devono** essere disattivate per AAPS (e per altre app DIY come BYODA, xDrip, OOP2, Juggluco, ecc.).

![](../images/Jelly_Settings1.png)

Puoi lasciare attivo Intelligent assistance, ma **va disattivato per le app DIY**.

![](../images/Jelly_Settings2.png)

Puoi attivare l'NFC per i sensori Libre.

![](../images/Jelly_Settings3.png)

### Ottimizzazione della durata della batteria

Per evitare interferenze con **AAPS**, l'uso della batteria ('battery usage') del Jelly Star va disattivato scegliendo 'unrestricted' per **AAPS** (e per le altre **app DIY** come BYODA, xDrip, OOP2, Juggluco, ecc.).

![Jelly_BatterY_1ACA756A-2EC4-4623-B8C4-2CEB9D230A93](../images/JellyStarMini1.jpg)

### Google Play Protect e blocco app

Ricorda di disattivare sia "Play Protect" di Google (di solito si trova nel tuo profilo di Google Play) sia il "blocco app" (app blocker), che si trova nelle impostazioni.

Queste funzioni possono interferire con il funzionamento degli apk di **AAPS** e del **CGM**.

### Remote Connection per l'apk Wear

Con alcuni smartwatch, come i Samsung Galaxy, l'opzione 'Remote connection' (Connessione remota) nelle funzioni avanzate dell'app Galaxy Wearable deve essere **attiva** per usare il Jelly, **Wear.apk** e **AAPS** da remoto via Wi-Fi.

![Galaxy Wearable, Funzioni avanzate, Connessione remota attivata](../images/wearos/galaxy_wearable_remote_connection.png)