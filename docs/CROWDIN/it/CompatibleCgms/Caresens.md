# CareSens

Ci sono diversi modi per usare i dati di CareSens con **AAPS**:

- xDrip
- Juggluco

**Nota:** non ti serve l'app per follower Sens365 per collegarti ad AAPS.

## 1. xDrip

1. Installa e configura l'app ufficiale CareSens.
2. Nell'app CareSens vai su impostazioni -> Gestione dati e connessioni -> attiva l'interruttore xDrip. Se vuoi, disattiva le connessioni dati verso CareLevo, DIA:CONN, CloudLoop e simili in "altro".

![Connessioni dati dell'app CareSens](../images/eversenseapp-dataconnections.png)


2. Installa xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip).
3. In xDrip vai su impostazioni -> origine dati hardware e seleziona `Companion App` come origine dati.
4. In **AAPS** seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).


## 2. Juggluco

1. Installa l'app Juggluco.
2. In Juggluco apri il menu a sinistra e seleziona `Photo`
3. Scansiona il codice QR sulla confezione del sensore.
4. Nel menu a sinistra -> impostazioni -> scambio dati assicurati che xDrip broadcast sia attivo.
5. In **AAPS** seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).
