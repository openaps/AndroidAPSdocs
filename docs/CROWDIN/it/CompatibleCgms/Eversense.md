# Eversense

Ci sono quattro modi diversi per accedere alle letture di Eversense:

- Modalità companion di ESEL
- Modalità patched di ESEL
- App companion xDrip
- Lettore Notifiche (integrato in **AAPS**)

## ESEL

Scarica e installa l'[app ESEL](https://github.com/BernhardRo/Esel/tree/master/apk), seguendo queste [istruzioni](https://github.com/BernhardRo/Esel?tab=readme-ov-file#esel).

- In ESEL apri il menu con i tre puntini (⋮) in alto a destra e seleziona **Settings** (disponibile anche dal menu ☰). Nelle impostazioni:
  - Attiva "Send to AAPS and xDrip"
  - **Disattiva** "Send to Nightscout"
  - I dati di glicemia di Eversense possono essere rumorosi: si consiglia di attivare "Smooth Data" in ESEL.

![ESEL Broadcast](../images/ESEL.png)

### Modalità Companion

Legge i dati dalle notifiche dell'app Eversense (funziona con l'app Eversense standard, disponibile dalla versione 3.0.1 di ESEL).

1. Usa l'app Eversense ufficiale del Google Play Store
   - Facoltativo, ma necessario per il backfilling: accedi al tuo account Eversense
   - In Sync attiva Auto synchronization
2. Configurazione di ESEL:
   - Disattiva l'impostazione "Get data from patched Eversense App"
   - Per il backfilling: attiva "Fill missing data from eversensedms.com"
   - Come indirizzo email e password inserisci i dati di accesso del tuo account Eversense
3. Imposta "MM640g" come origine della glicemia in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).

### App Eversense patched

 Richiede una versione modificata (patched) dell'app Eversense (funziona completamente offline, backfilling incluso).

1. Disinstalla l'app Eversense (Attenzione: i tuoi dati storici locali più vecchi di 1 settimana andranno persi!)

2. Installa l'[app Eversense patched](https://cr4ck3d3v3r53n53.club) e usala come descritto dal fornitore

   - Avvia l'app Eversense, accedi, collegati al tuo trasmettitore e usala come la normale app.

3. Configurazione di ESEL:

   - Attiva l'impostazione "Get data from patched Eversense App"



![ESEL Broadcast](../images/ESELpatch.png)

Se usi ESEL con una nuova installazione di Eversense per la prima volta, i primi valori possono impiegare fino a 15 minuti per comparire in xDrip!

4. Imposta "MM640g" come origine della glicemia in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).

## xDrip

xDrip può leggere le notifiche dell'app del fornitore, come fa ESEL. Il backfilling non è disponibile.

- Scarica e installa xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip)
- In xDrip devi selezionare “Companion App” come origine dati.
- Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).
- Regola le impostazioni di xDrip come spiegato nella pagina [impostazioni di xDrip](../CompatibleCgms/xDrip.md).
- Attiva lo [smoothing esponenziale](../CompatibleCgms/SmoothingBloodGlucoseData.md) in AAPS.

## Lettore Notifiche

**AAPS** può leggere i valori di glicemia direttamente dalle notifiche dell'app Eversense ufficiale, senza nessun'altra app in mezzo. Il backfilling non è disponibile.

Funziona con l'app **Eversense 365**, sia con la versione per gli Stati Uniti sia con quella per gli altri paesi.

- Seleziona **Lettore Notifiche** in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source) e quando richiesto consenti ad **AAPS** di accedere alle notifiche.
- Controlla che l'app Eversense mostri il valore attuale di glicemia nella sua notifica.

```{warning}
La frequenza delle letture di glicemia non è sempre di 5 minuti e possono comparire valori duplicati.
```