# Smoothing dei dati glicemici

Se i dati della **glicemia** sono instabili o disturbati, **AAPS** può calcolare male la dose di insulina e causare iperglicemie o ipoglicemie. Se noti errori o dati instabili con il tuo CGM, è importante disattivare il loop finché il problema non è risolto. A seconda del tuo CGM, questi problemi possono dipendere dalla configurazione del CGM in **AAPS** (come spiegato più sotto) oppure dal punto in cui è applicato il sensore (in questo caso potrebbe servire sostituire il sensore).

## Smoothing dei dati in AAPS

**AAPS** permette di applicare lo smoothing ai dati dentro **AAPS** invece che nell'app del CGM. Apri il **menu** (☰), seleziona [**Configurazione**](../SettingUpAaps/ConfigBuilder.md), poi **Smoothing**. Ci sono quattro opzioni e ne puoi attivare una sola alla volta: **Nessuno smoothing**, **Smoothing esponenziale**, **Smoothing medio** e **Filtro Kalman**.

![Configurazione > Smoothing](../images/v4/Configuration/configuration_smoothing.png)

### Smoothing esponenziale

In generale, è l'opzione consigliata per iniziare, perché è la più decisa nell'eliminare il rumore e riscrive il valore più recente. Guarda però la tabella qui sotto per altri consigli specifici.

### Smoothing medio

Questa opzione funziona in modo simile al back smoothing che in passato era presente su alcune piattaforme CGM. Reagisce di più alle variazioni recenti della glicemia e quindi è più facile che risponda in modo sbagliato a dati CGM disturbati.

### Nessuno smoothing

Usa questa opzione solo se l'app che raccoglie i dati del CGM li regola già bene prima di inviarli a **AAPS**.

### Unscented Kalman Filter (UKF)

Questa opzione usa un modello statistico per stimare di continuo il tuo vero valore di glicemia e la sua velocità di variazione a partire dalle letture ricevute (che possono essere disturbate). Si adatta da sola a quanto è disturbato il sensore in quel momento. Riconosce anche le letture anomale improvvise e le scarta. È un'alternativa più avanzata allo smoothing esponenziale e medio. È utile se vuoi che lo smoothing si adatti al livello di disturbo del sensore, che cambia nel tempo, invece di usare un metodo fisso.

(smoothing-xdrip-dexcom-g6)=

## Suggerimenti per l'uso dello smoothing

Puoi anche cambiare il metodo di smoothing in automatico, per esempio in base all'età del sensore, con l'[azione di Automazione](#automations-automation-action) **Cambia smoothing**.

|               | Esponenziale  |   Medio    | Nessuno smoothing |
| ------------- |:-------------:|:----------:|:-----------------:|
| G5/G6/ONE     | Se disturbato |            |    Consigliato    |
| G7/ONE+/Stelo | Se disturbato | Se stabile |                   |

I sensori Libre sono disturbati e possono richiedere lo smoothing. Se usi la connessione diretta di xDrip o la sorgente dati con app modificata (patched, che riceve i dati da un'altra app, Juggluco compreso), [lo smoothing è già fatto dentro l'app](#libre2-value-smoothing-raw-values).

| Sensore / Origine dati | Juggluco | xDrip direct | xDrip bridge | xDrip patched app |
| ---------------------- |:--------:|:------------:|:------------:|:-----------------:|
| Libre 1/14 giorni/Pro  |   N.D.   |     N.D.     |    Medio     |       N.D.        |
| Libre 2/2+ (UE)        |  Medio   |   Nessuno    |    Medio     |      Nessuno      |
| Libre 2/2+/3/3+        |  Medio   |     N.D.     |     N.D.     |      Nessuno      |
