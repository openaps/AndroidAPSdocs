# Come configurare un telefono Huawei

**Quali telefoni copre questa pagina:** telefoni Huawei con **EMUI da 12 a 15**. Sono tutti basati su Android 12, la versione minima per la versione attuale di **AAPS**. Su un telefono con una versione di EMUI più vecchia puoi usare solo una [versione precedente di AAPS](#maintenance-android-version-aaps-version).

```{admonition} Telefoni con HarmonyOS NEXT / HarmonyOS 5 :class: warning

I telefoni Huawei recenti venduti in Cina usano HarmonyOS NEXT (HarmonyOS 5 e successivi). Questo sistema non è più Android e non può far funzionare **AAPS**. ```

I telefoni Huawei chiudono in modo molto aggressivo le app che girano in background. Applica tutte le impostazioni qui sotto ad **AAPS** e all'app del tuo CGM (per esempio xDrip+ o Juggluco). Altrimenti il loop e le letture della glicemia possono fermarsi quando lo schermo è spento.

I nomi dei menu possono cambiare un po' da un modello all'altro. Se non trovi un'impostazione, scrivi il suo nome nella barra di ricerca in alto in **Settings**.

Gli screenshot qui sotto vengono da una versione di EMUI più vecchia. Le impostazioni sono le stesse su EMUI da 12 a 15.

## Ignora l'ottimizzazione della batteria

1. Apri **Settings > Apps > Apps**.
2. Tocca il menu **⋮** in alto a destra e seleziona **Special access > Battery optimization**.
3. Tocca la freccia in cima all'elenco e seleziona **All apps**.
4. Seleziona **AAPS** e scegli **Don't allow**. Huawei non ottimizzerà più le app in questo elenco.
5. Ripeti per l'app del tuo CGM.

![Huawei - ignora l'ottimizzazione della batteria](../images/Huawei_BatteryOptimization.png)

## Avvio app: consenti l'esecuzione in background

1. Apri **Settings > Battery > App launch** (oppure **Settings > Apps > Apps >** seleziona l'app **> Battery > App launch**).
2. Trova **AAPS** e disattiva **Manage automatically**.
3. Nella finestra **Manage manually** attiva tutte e tre le opzioni: 
    - **Auto-launch**
    - **Secondary launch** (può essere avviata da altre app)
    - **Run in background**
4. Ripeti per l'app del tuo CGM.

![Huawei - opzioni della batteria](../images/Huawei_BatteryOptions.png)

## Blocca AAPS tra le app recenti

Le app bloccate non vengono chiuse quando cancelli l'elenco delle app recenti.

1. Apri l'elenco delle app recenti.
2. Scorri verso il basso sulla scheda di **AAPS**. Sulla scheda compare un simbolo di lucchetto.
3. Fai lo stesso per l'app del tuo CGM.

![Huawei - blocca l'app](../images/Huawei_LockApp.png)

## Modalità risparmio energetico

Tieni disattivati **Power saving mode** e **Ultra power saving** (**Settings > Battery**). Chiudono le app in background, qualunque siano le impostazioni sopra.

## Se AAPS si ferma ancora in background

Per altre soluzioni specifiche per Huawei vedi [Don't kill my app](https://dontkillmyapp.com/huawei).

## Telefoni Honor

Honor ora è un marchio separato e i suoi telefoni usano MagicOS al posto di EMUI. Le impostazioni per il background sono molto simili: cerca **App launch** nelle impostazioni della batteria dell'app, disattiva **Manage automatically** e consenti tutte e tre le opzioni, poi togli l'app dall'ottimizzazione della batteria.