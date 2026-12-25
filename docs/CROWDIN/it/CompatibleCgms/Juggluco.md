# Impostazioni di Juggluco

Juggluco è un'app alternativa a BYODA, xDrip ecc. Può leggere i dati di **glicemia** dal tuo sensore via Bluetooth e inviarli ad **AAPS**.

Juggluco si può usare con i seguenti sensori:

- FreeStyle Libre: 2, 2+, 3 e 3+
- Dexcom: G7 e ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 e GS3
- Linx / Lumiflex / Aidex X

Il Dexcom G6, il Dexcom ONE originale e i sensori Medtronic non sono nell'elenco dei sensori compatibili con Juggluco.

Se non l'hai già fatto, scarica [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Segui le [istruzioni](https://www.juggluco.nl/Jugglucohelp/introhelp.html) per connettere il tuo sensore a Juggluco.

Ci sono 2 modi per connettere Juggluco ad **AAPS**

1. Juggluco > **AAPS**: attiva xDrip broadcast in Juggluco. Nonostante il nome di questa funzione, questa impostazione permette di inviare i dati di **glicemia** ad **AAPS** e non all'app xDrip+
2. Juggluco > xDrip > **AAPS**: attiva "patched libre" (si può usare anche per altri sensori, come il G7). Il vantaggio di questa funzione è che, con i sensori Libre, viene calcolata la media delle letture di ogni minuto e i valori vengono livellati in letture ogni cinque minuti.

## Impostazioni di base per tutti i sistemi CGM

### Disattiva il caricamento su Nightscout

EVITA che un'altra app carichi dati di **glicemia** (glicemia e trattamenti) su Nightscout.

Disattiva in Juggluco ogni caricamento attivo verso Nightscout, per evitare dati doppi.

![Disable Nightscout Upload](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Da Juggluco ad AAPS

Juggluco può inviare i dati di **glicemia** direttamente ad **AAPS**. Questo permette di usare sempre gli **SMB** in **AAPS**, se usi un [sensore affidabile](#GettingStarted-TrustedBGSource) e vuoi chiudere il loop.

Se usi un sensore Libre 2/2+/3/3+, le letture di ogni minuto vengono inviate ad **AAPS**, ma non avviano un calcolo ogni minuto in **AAPS**.

In Juggluco attiva xDrip broadcast (non attivare Patched Libre), conferma e salva le informazioni del pacchetto di **AAPS**. Seleziona xDrip come sorgente dei dati di **glicemia** in "Configurazione" in **AAPS**.

Applica uno [smoothing](./SmoothingBloodGlucoseData.md) sufficiente in **AAPS**, nella "Configurazione" di **AAPS**.

![Da Juggluco ad AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Da Juggluco a xDrip

Juggluco può inviare i dati di **glicemia** a **xDrip**, che poi invia questi dati ad **AAPS**.

In Juggluco attiva Patched Libre (non attivare xDrip broadcast), conferma e salva le informazioni del pacchetto dexdrip. Seleziona xDrip come sorgente dei dati di glicemia in **AAPS**.

Applica uno [smoothing](./SmoothingBloodGlucoseData.md) sufficiente in **AAPS**, se necessario. Se usi un sensore Libre 2/2+/3/3+, xDrip calcola la media dei valori di ogni minuto e li livella in letture ogni 5 minuti: [vedi qui](#libre2-value-smoothing-raw-values).

![Da Juggluco a xDrip](../images/juggluco/Juggluco-xDrip+.png)
