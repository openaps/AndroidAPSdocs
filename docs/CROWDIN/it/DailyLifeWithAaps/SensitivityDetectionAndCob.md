(Sensitivity-detection-and-COB-sensitivity-detection)=

# Rilevamento sensibilità

## Algoritmo di sensibilità

**AAPS** offre al momento 3 modelli di rilevamento della sensibilità:

* Sensibilità AAPS
* Sensibilità WeightedAverage
* Sensibilità Oref1

### Sensibilità AAPS

La sensibilità è calcolata come in Oref1, ma puoi indicare per quanto tempo guardare indietro. L'assorbimento minimo dei carboidrati è calcolato dal tempo massimo di assorbimento dei carboidrati impostato nelle preferenze.

### Sensibilità WeightedAverage

La sensibilità è calcolata come media pesata delle deviazioni. Puoi indicare per quanto tempo guardare indietro. Le deviazioni più recenti hanno un peso maggiore. L'assorbimento minimo dei carboidrati è calcolato dal tempo massimo di assorbimento dei carboidrati impostato nelle preferenze. Questo algoritmo è il più veloce a seguire i cambi di sensibilità.

(SensitivityDetectionAndCob-sensitivity-oref1)=

### Sensibilità Oref1

La sensibilità è calcolata sui dati delle ultime 8 ore, oppure dall'ultimo cambio di sito se è avvenuto meno di 8 ore fa. I carboidrati (se non assorbiti) vengono tagliati dopo il tempo indicato nelle preferenze. Solo l'algoritmo Oref1 supporta i pasti non dichiarati (UAM). Significa che i periodi in cui viene rilevato UAM sono esclusi dal calcolo della sensibilità. Quindi, se usi SMB con UAM, devi scegliere l'algoritmo Oref1 perché funzioni bene. Per saperne di più su UAM, vedi la sezione [Super Micro Bolo (SMB)](#Open-APS-features-super-micro-bolus-smb).

Oref1 è l'opzione consigliata: è l'unica che può rilevare UAM e lavorare con [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb), l'algoritmo più recente.

## Carboidrati simultanei

C'è una differenza importante tra gli algoritmi Sensibilità AAPS e WeightedAverage da un lato, e Oref1 dall'altro, quando più pasti si sovrappongono.

* Oref1 si aspetta un solo pasto alla volta in assorbimento: il secondo pasto inizia a decadere solo dopo che il primo è completamente decaduto.
* Sensibilità AAPS e WeightedAverage iniziano a far decadere i carboidrati subito, appena li inserisci. Se ci sono più pasti attivi, il decadimento minimo dei carboidrati si adatta alla dimensione del pasto e al tempo massimo di assorbimento. L'assorbimento minimo sarà quindi più alto rispetto a Oref1.