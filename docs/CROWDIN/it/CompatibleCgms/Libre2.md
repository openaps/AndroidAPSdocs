# Freestyle Libre 2 e 2+

Il sensore Freestyle Libre 2 ora è un vero CGM anche con l'app ufficiale. Tuttavia LibreLink non può inviare dati ad AAPS. Ci sono diverse soluzioni per usarlo con AAPS.

## 1. Usare un ponte Bluetooth e OOP

I trasmettitori Bluetooth si possono usare con il Libre 2 (EU) o 2+ (EU) e un'app con algoritmo out of process. Puoi ricevere letture di glicemia ogni 5 minuti come con il [Libre 1](./Libre1.md).

Controlla che il ponte e l'app che vuoi usare siano compatibili con il tuo sensore e con xDrip.

Il Libre2 OOP (lo trovi [qui](#Libre2_OOP2)) crea le stesse letture di glicemia del lettore originale. AAPS con Libre 2 applica uno smoothing di 10-25 minuti per evitare certi salti. Vedi sotto [Smoothing dei valori e valori grezzi](#libre2-value-smoothing-raw-values). OOP genera una lettura ogni 5 minuti, con la media degli ultimi 5 minuti. Per questo le letture di glicemia sono meno levigate, ma corrispondono al lettore originale e seguono più in fretta la glicemia "reale". Se provi a fare loop con OOP, attiva tutte le impostazioni di smoothing in xDrip.

Ci sono buoni motivi per usare un trasmettitore Bluetooth:

-   Puoi scegliere varie strategie di calibrazione OOP2 (1): ottenere i valori del lettore con "no calibration", oppure calibrare il sensore come un Libre 1 con "calibrate based on raw", oppure calibrare i valori simili a quelli del lettore con "calibrate based on glucose".  
  Lascia OOP1 disattivato (2).

    → Hamburger Menu → Settings → Less common settings → Other misc. options

![Calibrazione OOP2](../images/Libre2_OOP2Calibration.png)

-   Il sensore Libre 2 si può usare per 14,5 giorni come il Libre 1
-   Il backfilling di 8 ore è completamente supportato

Nota: il trasmettitore si può usare in parallelo all'app LibreLink senza interferire.

### Avviare il sensore

- → Hamburger Menu (1) → Start sensor (2) → Start sensor (3) → rispondi "Not Today" (4).

![xDrip Start Libre Transmitter & Sensor 3](../images/xDrip_Libre_Transmitter03.png)

Questo non avvia fisicamente nessun sensore Libre2 e non interagisce in alcun modo con i sensori. Serve solo a far sapere a xDrip che un nuovo sensore sta fornendo i valori di glicemia. Se disponibili, inserisci due valori misurati nel sangue per la calibrazione iniziale. Ora i valori di glicemia dovrebbero comparire in xDrip ogni 5 minuti. I valori saltati, ad esempio perché eri troppo lontano dal telefono, non vengono recuperati.

Dopo un cambio sensore xDrip rileva automaticamente il nuovo sensore e cancella tutti i dati di calibrazione. Dopo l'attivazione puoi controllare la tua glicemia e fare una nuova calibrazione iniziale.

### Configura AAPS (solo per fare loop)

-   In **AAPS** apri il **menu** (☰) in alto a sinistra, vai su **Configurazione** > **Sorgente Glicemia** e seleziona **xDrip+**

![Configurazione > Sorgente Glicemia con BG xDrip+ selezionato](../images/v4/Configuration/configuration_bg_source.png)

-   Se AAPS non riceve i valori della glicemia quando il telefono è in modalità aereo, usa 'Identify receiver' come descritto nella pagina [Impostazioni di xDrip](#xdrip-identify-receiver).

## 2. Usare la connessione diretta di xDrip

```{admonition} Libre 2 EU only
:class: warning
xDrip non supporta la connessione diretta a Libre 2 US e AUS.
Solo i modelli Libre 2 e 2+ **EU**.
```

- Segui [queste istruzioni](./Libre2MinimalL00per.md) per configurare xDrip, perché la documentazione originale rimanda a una versione obsoleta di OOP2.
- Segui le istruzioni di configurazione nella [pagina delle impostazioni di xDrip](../CompatibleCgms/xDrip.md).

-   Seleziona xDrip+ in [Configurazione > Sorgente Glicemia](#Config-Builder-bg-source).

(libre2-value-smoothing-raw-values)=

### Smoothing dei valori e valori grezzi

Tecnicamente, il valore attuale di glicemia viene trasmesso a xDrip ogni minuto. Per impostazione predefinita, un filtro a media pesata calcola un valore levigato sugli ultimi 25 minuti. Puoi cambiare il periodo nel menu NFC Scan features.

→ Hamburger menu → Settings → NFC Scan features → Smooth libre 3 data when using xxx method

![Impostazioni avanzate di xDrip per Libre 2 e valori grezzi](../images/libre3/xDrip_Libre3_Smooth.png)

Questo è obbligatorio per fare loop. Le curve sono levigate e i risultati del loop sono ottimi. I valori grezzi su cui si basano gli allarmi sono un po' più instabili, ma corrispondono ai valori che mostra anche il lettore. Inoltre i valori grezzi si possono mostrare nel grafico di xDrip, per poter reagire in tempo ai cambiamenti rapidi. Attiva Less Common Settings \> Advanced Settings for Libre2 \> "show Raw values" e "show Sensors Infos". Così i valori grezzi compaiono in più come piccoli punti bianchi e nel menu di sistema ci sono informazioni aggiuntive sul sensore.

I valori grezzi sono molto utili quando la glicemia cambia in fretta. Anche se i punti saltano di più, vedi la tendenza molto meglio che con la linea smussata, e puoi prendere decisioni di terapia corrette.

→ Hamburger menu → Settings → Less common settings → Advanced settings for Libre 2

![Impostazioni avanzate di xDrip per Libre 2 e valori grezzi](../images/Libre2_RawValues.png)



#### Calibrazione

Puoi calibrare il Libre2 **con uno scostamento da -40 mg/dL a +20 mg/dL \[da -2.2 mmol/L a +1.1 mmol/L\]** (intercetta). La pendenza (slope) non si può cambiare. Dopo aver posizionato un nuovo sensore, controlla con la glicemia capillare, tenendo presente che nelle prime 12 ore dopo l'inserimento potrebbe non essere accurato. Poiché possono esserci grandi differenze rispetto alle misure del sangue, verifica ogni 24 ore e calibra se necessario. Se il sensore è completamente fuori dopo qualche giorno, va sostituito.

## 3. Usare Diabox

- Installa [Diabox](https://t.me/s/DiaboxApp). In Settings, Integration, attiva Share data with other apps.

![Diabox](../images/Diabox.png)

- Seleziona xDrip+ in [Configurazione > Sorgente Glicemia](#Config-Builder-bg-source).

## 4. Usare Juggluco

Vedi [qui](./Juggluco.md).
