# Raccomandazioni generali sul CGM

## Igiene del CGM

Qualunque sistema CGM tu usi, se calibri con la glicemia capillare ci sono alcune regole molto chiare da seguire, sia con il software CGM fai da te (DIY) sia con le app ufficiali.

-   Assicurati che le mani e il kit siano puliti.
-   Prova a calibrare quando hai una serie di punti con la freccia piatta (di solito bastano 15-30 minuti)
-   Evita di calibrare quando la glicemia sta salendo o scendendo.
-   Fai "abbastanza" calibrazioni: nelle app ufficiali ti viene chiesto un controllo una o due volte al giorno. Nei sistemi DIY potrebbe non succedere: fai attenzione se vai avanti senza calibrazioni.
-   Per i sensori che non richiedono o non permettono la calibrazione, controlla almeno una volta al giorno la glicemia reale. AAPS è sicuro quanto sono affidabili le letture del tuo sensore.
-   Se possibile, calibra con alcune letture in un intervallo più basso (4-5 mmol/l o 72-90 mg/dl) e alcune a un livello un po' più alto (7-9 mmol/l o 126-160 mg/dl), perché questo dà un intervallo migliore per la calibrazione punto/pendenza.

## Posizionare il sensore (G6)

Quando posizioni il sensore, è meglio non premere l'inseritore con troppa forza, per evitare sanguinamenti. I contatti del sensore non devono toccare il sangue.

Dopo aver posizionato il sensore, puoi agganciare il trasmettitore al supporto del sensore. Attenzione! Prima aggancia il lato quadrato, poi premi sul lato rotondo.

(general-cgm-troubleshooting)=
## Risoluzione problemi

### Problemi di connessione

La connessione Bluetooth può essere disturbata da altri dispositivi Bluetooth vicini, come misuratori di glicemia, cuffie, tablet o apparecchi da cucina come forni a microonde o piani cottura in ceramica. In questo caso xDrip non mostra nessun valore di glicemia. Quando la connessione Bluetooth si ristabilisce, i dati mancanti vengono recuperati (backfill).

### Errori del sensore

Se gli errori del sensore si ripetono, prova a scegliere un'altra zona del corpo per posizionare il sensore. I contatti del sensore non devono toccare il sangue.

Spesso un "Sensor Error" si risolve bevendo subito e massaggiando la zona intorno al sensore!

### Valori instabili

Puoi provare a cambiare le impostazioni per il blocco del rumore in xDrip (Settings - Inter-App Settings - Noise Blocking), ad esempio "Block Very High noise and worse". Vedi anche [Smoothing dei dati di glicemia](../CompatibleCgms/SmoothingBloodGlucoseData.md).

### Età del sensore negativa

![Età del sensore nella riga Sensore del pannello di stato espanso](../images/main/main_status_row_expanded.png)

L'età del sensore è mostrata nella riga **Sensore** del pannello di stato nella schermata principale (tocca la freccia per espanderlo). Un'età negativa compare se c'è una doppia [voce del Careportal](#aaps-screens-careportal) "Inserimento sensore" o un inserimento del sensore con una data sbagliata. Apri **Cronologia trattamenti** (menu ☰), seleziona la scheda **Careportal** ed elimina la voce sbagliata.
