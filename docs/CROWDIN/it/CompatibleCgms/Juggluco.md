# Impostazioni di Juggluco

Se non l'hai già fatto, scarica [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Segui le [istruzioni](https://www.juggluco.nl/Jugglucohelp/introhelp.html) per collegare il tuo sensore.

## Impostazioni di base per tutti i sistemi CGM

### Disattiva il caricamento su Nightscout

Non devi permettere a nessun'altra app di caricare dati (glicemia e trattamenti) su Nightscout.

In Juggluco disattiva ogni caricamento attivo verso Nightscout.

![Disable Nightscout Upload](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Da Juggluco ad AAPS

Juggluco può inviare la glicemia direttamente ad AAPS, permettendo gli SMB sempre se usi un [sensore affidabile](#GettingStarted-TrustedBGSource).

Con un sensore Libre 2/2+/3/3+, AAPS riceve le letture minuto per minuto, ma non esegue i calcoli ogni minuto.

In Juggluco attiva xDrip broadcast (non attivare Patched Libre), conferma e salva le informazioni del pacchetto di AAPS. In AAPS seleziona la sorgente glicemia xDrip.

Applica in AAPS uno [smoothing](./SmoothingBloodGlucoseData.md) sufficiente.

![Da Juggluco ad AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Da Juggluco a xDrip

Juggluco può inviare la glicemia a xDrip, che poi la invia ad AAPS.

In Juggluco attiva Patched Libre (non attivare xDrip broadcast), conferma e salva le informazioni del pacchetto dexdrip. In AAPS seleziona la sorgente glicemia xDrip.

Se serve, applica uno [smoothing](./SmoothingBloodGlucoseData.md) sufficiente in AAPS. Con un sensore Libre 2/2+/3/3+, xDrip fa la media delle letture di ogni minuto per ottenere letture ogni 5 minuti e [applica anche uno smoothing](#libre2-value-smoothing-raw-values).

![Da Juggluco a xDrip](../images/juggluco/Juggluco-xDrip+.png)
