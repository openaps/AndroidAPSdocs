# **Freestyle Libre 3** e 3+

Freestyle Libre 3 (FSL3) richiede una configurazione particolare per ricevere i valori di glicemia in AAPS. Ci sono due modi per far arrivare i valori di Freestyle Libre 3 (FSL3) ad AAPS.

![FL3](../images/libre3/libre3_juggluco_xdrip_data_flow.jpeg)

I metodi qui sotto usano l'app separata Juggluco. Usa Juggluco per ricevere dal sensore i dati grezzi a intervalli di 1 minuto, che poi vengono passati a xDrip o ad AAPS. Puoi avviare i nuovi sensori con l'app Libre 3 oppure direttamente in Juggluco. La guida qui sotto descrive come avviare un sensore con l'app Juggluco. Se il sensore è stato avviato con un account Libreview connesso, puoi anche passare da Juggluco all'app Libre 3 come ricevitore, e viceversa.

Juggluco può anche passare i dati a LibreView per condividerli con il team di cura, se il sensore è stato avviato con l'app Libre 3.

In xDrip il sensore si può calibrare nell'intervallo da -40 mg/dL a +20 mg/dL (da -2,2 mmol/L a +1,1 mmol/L), per compensare le differenze tra la misura di un glucometro e le letture del sensore.

## Metodo 1: usa direttamente le letture a 1 minuto
**AAPS** è pensato per letture a 5 minuti. Per questo l'elaborazione dei valori a 1 minuto ha a volte dei limiti.

Vedi [qui](#juggluco-to-aaps).


## Metodo 2: converti le letture a 1 minuto in valori a 5 minuti tramite xDrip
Questo metodo usa Juggluco per ricevere dal sensore i dati grezzi a intervalli di 1 minuto, che vengono passati a xDrip e levigati in dati a intervalli di 5 minuti da passare ad AAPS.

### Passo 1: configura Juggluco
Scarica e installa l'app Juggluco da [qui](https://www.juggluco.nl/Juggluco/download.html). Segui le istruzioni [qui](https://www.juggluco.nl/Juggluco/libre3/)

Assicurati di inviare i valori di glicemia a xDrip: nelle impostazioni di Juggluco puoi configurare Juggluco perché invii il suo valore di glicemia ad altre app. Juggluco può inviare tre tipi di broadcast: il **Patched Libre broadcast** era usato in origine dall'app Librelink modificata e si può usare per inviare i valori di glicemia a xDrip.

### Passo 2: configura xDrip

I valori di glicemia vengono ricevuti dall'app xDrip sullo smartphone.

- Se non l'hai già fatto, scarica [xDrip](https://github.com/NightscoutFoundation/xDrip) e segui le istruzioni nella [pagina delle impostazioni di xDrip](../CompatibleCgms/xDrip.md).
- In xDrip seleziona "Libre2 (patched app)" come origine dati.
- Se necessario, inserisci "BgReading:d,xdrip libre_receiver:v" in Less Common Settings → Extra Logging Settings → Extra tags for logging. Così vengono registrati altri messaggi di errore utili per la risoluzione dei problemi.

![Log di xDrip LibreLink](../images/Libre2_Tags.png)

- Tecnicamente, il valore attuale di glicemia viene trasmesso a xDrip ogni minuto. Per impostazione predefinita, un filtro a media pesata calcola un valore levigato sugli ultimi 25 minuti. Puoi cambiare il periodo nel menu NFC Scan features.

  → Hamburger menu → Settings → NFC Scan features → Smooth libre 3 data when using xxx method

  ![Impostazioni avanzate di xDrip per Libre 2 e valori grezzi](../images/libre3/xDrip_Libre3_Smooth.png)



### Passo 3: avvia il sensore in xDrip

In xDrip avvia il sensore con "Start Sensor" e "not today". Non serve tenere il telefono appoggiato al sensore. In realtà "Start Sensor" non avvia fisicamente nessun sensore Libre 3 e non interagisce in alcun modo con i sensori. Serve solo a far sapere a xDrip che un nuovo sensore sta fornendo i valori di glicemia. Se disponibili, inserisci due valori misurati nel sangue per la calibrazione iniziale. Ora i valori di glicemia dovrebbero comparire in xDrip ogni 5 minuti. I valori saltati, ad esempio perché eri troppo lontano dal telefono, non vengono recuperati.

Se ancora non ci sono dati, aspetta almeno 15-20 minuti.

Dopo un cambio sensore xDrip rileva automaticamente il nuovo sensore e cancella tutti i dati di calibrazione. Dopo l'attivazione puoi controllare la tua glicemia e fare una nuova calibrazione iniziale.

### Passo 4: configura AAPS

- Vedi [qui](#juggluco-to-xdrip) e poi torna qui.

- Se **AAPS** non riceve i valori di glicemia quando il telefono è in modalità aereo, usa "Identify receiver"
- Disattiva lo smoothing (lo fa già xDrip)

## Cambi sensore successivi

1. Apri Juggluco e annota il numero di serie del sensore attuale

![Numero di serie del Libre](../images/libre3/step_13.jpg)

2. Ora scansiona il nuovo sensore con il lettore NFC del telefono. Juggluco mostra un avviso se il processo è partito correttamente.
3. Quando sei pronto a disattivare il vecchio sensore, apri il menu di Juggluco toccando un punto qualsiasi dello spazio vuoto in alto a sinistra dello schermo.
4. Seleziona il sensore scaduto e tocca "Terminate"

![Terminate sensor](../images/libre3/step_14.jpg)

Nota: quando due sensori sono attivi, Juggluco invia a xDrip il valore più recente di uno dei due sensori. Se i sensori non sono calibrati per leggere la glicemia in modo simile, a xDrip possono arrivare valori della glicemia che saltano. Se termini il sensore sbagliato, puoi riattivarlo semplicemente scansionandolo di nuovo.

## Passare dall'app Libre 3 a Juggluco e viceversa

Se il sensore è stato avviato con un account Libreview connesso, puoi anche passare da Juggluco all'app Libre 3 come ricevitore, e viceversa. Servono questi passaggi:

1. Installa l'app Libre 3 dal Google Play Store
2. Configura l'app Libre 3 con l'account Libreview con cui è stato attivato il sensore.
3. Forza l'arresto dell'app Juggluco nelle impostazioni di Android.
4. Nel menu di Libre 3 tocca "Start Sensor", seleziona "Yes", "Next" e scansiona il sensore.
5. Dopo qualche minuto i valori di glicemia dovrebbero essere visibili nell'app Libre 3.

Per passare dall'app Libre 3 a Juggluco, devi forzare l'arresto dell'app Libre 3 dalle impostazioni di Android e proseguire con i passi 1 e 2.

(libre3-experiences-and-troubleshooting)=
## Esperienze e risoluzione problemi

### Risoluzione problemi della connessione Libre3 -> Juggluco

- Controlla di usare una versione aggiornata dell'app Juggluco
- Controlla le tue impostazioni seguendo questa guida
- A volte può essere necessario forzare l'arresto dell'app Libre 3 e di Juggluco e poi riavviarle.
- Disattiva il Bluetooth e riattivalo
- Aspetta un po' oppure prova a chiudere Juggluco
- Le versioni più vecchie di Juggluco (prima della 2.9.6) non inviano i dati successivi del sensore Libre3 ai dispositivi collegati (ad esempio Juggluco su WearOS). Potresti dover toccare "Resend data" nell'app Libre3 patched (menu di Juggluco).

### Ulteriore aiuto

Istruzioni originali: [sito di jkaltes](https://www.juggluco.nl/Juggluco/libre3/)

Repository GitHub aggiuntivo: [link GitHub](https://github.com/maheini/FreeStyle-Libre-3-patch)
