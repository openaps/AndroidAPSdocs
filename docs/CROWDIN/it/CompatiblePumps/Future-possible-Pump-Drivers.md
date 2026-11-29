# Futuri (possibili) driver per micro

Questa è una lista di alcuni micro in commercio, con lo stato del loro supporto in altri sistemi di loop e il loro stato in AAPS. Alla fine ci sono alcune informazioni su cosa serve perché un micro sia "utilizzabile con il loop".

    {contents} Indice
    :depth: 1
    :local: true

## Micro in fase di integrazione in AAPS

**In arrivo:** i driver per questi micro sono in sviluppo e già funzionano nelle build di test.

Omnipod 5 ([sito web](https://www.omnipod.com/))

![Driver per Omnipod 5 in sviluppo](../images/future-pumps/omnipod5-driver.png)

Vedi [Omnipod 5](../CompatiblePumps/Omnipod5.md) per sapere come funziona il driver in sviluppo.

Tandem: t:Mobi ([sito web](https://www.tandemdiabetes.com/))

![Driver per Tandem t:Mobi in sviluppo](../images/future-pumps/tandem-mobi-driver.png)

## Micro compatibili con il loop

### Kaleido ([sito web](https://www.hellokaleido.com/))

**Stato per il loop:** il micro è un candidato al loop, ma al momento il protocollo non è noto. Il produttore non è interessato all'open source.

**Requisito hardware per AAPS:** nessuno. Sembra che abbia il Bluetooth.

### Tandem: t:slim X3 ([sito web](https://www.tandemdiabetes.com/about-us/pipeline))

**Stato per il loop:** possibile futuro candidato al loop. La speranza è che il t:slim X3 permetta il controllo completo da un telefono, rendendo possibile il supporto in AAPS, ma tempi e funzioni non sono ancora noti.

**Requisito hardware per AAPS:** nessuno. Dovrebbe avere il Bluetooth.

**Commenti:** non ancora in commercio. Il t:slim X3 sembra essere più volte messo in secondo piano nella roadmap di Tandem a favore del t:Mobi (anche in versione senza tubo) e di Sigi (il loro micro patch).

### Twiist ([sito web](https://www.twiist.com/))

**Stato per il loop:** candidato al loop.

**Requisito hardware per AAPS:** nessuno. Ha il Bluetooth.

### Micro Willcare ([sito web](http://shinmyungmedi.com/en/))

**Stato per il loop:** al momento non è un candidato per il loop, ma il loro personale ci ha contattato ed è interessato a rendere il micro utilizzabile con il loop (sembra che manchino solo i comandi per leggere/impostare il profilo).

**Requisito hardware per AAPS:** nessuno. Sembra che abbia il Bluetooth.

**Commenti:** poiché l'azienda è interessata all'integrazione con AAPS, potrebbe realizzarla da sola.

### Ypsopump ([sito web](https://www.ypsomed.com/))

**Stato per il loop:** candidato al loop. Il protocollo Bluetooth del micro è stato decodificato dalla community, quindi comunicare con il micro è possibile in linea di principio.

**Requisito hardware per AAPS:** nessuno. Ha il Bluetooth.

**Commenti:** l'Ypsopump protegge la sua comunicazione Bluetooth con una pesante crittografia di terze parti. Lavorarci è tecnicamente impegnativo, e questo rende difficile creare e mantenere un driver affidabile. Per ora non esiste un driver AAPS pronto per l'uso.

## Micro non più in vendita (le aziende non sono più attive)

### Animas Vibe

### Animas Ping

### Cellnovo

### Accu-Chek Insight

**Commenti:** fine del supporto a marzo 2025.

## Micro non compatibili con il loop

### Medtronic Bluetooth

**Commenti:** Medtronic si è [ritirata](https://www.tidepool.org/blog/tidepool-loop-partner-update-ace-pumps).

### Tandem: t:slim X2 ([sito web](https://www.tandemdiabetes.com/))

**Commenti:** il protocollo Bluetooth di Tandem è stato decodificato, ma sul t:slim X2 si possono erogare solo boli: l'erogazione basale non si può controllare. Per questo non si può usare in sicurezza per il loop. È improbabile che cambi, a meno che Tandem permetta il controllo completo dell'X2 da un telefono, cosa che più probabilmente arriverà con il t:slim X3.

### Accu-Chek Solo

**Commenti:** la community non è riuscita a comunicare con il micro Solo.

## Requisiti perché un micro sia compatibile con il loop

**Prerequisito**

- Il micro deve supportare una qualche forma di controllo remoto. (Bluetooth, radiofrequenza, ecc.)
- Il protocollo è stato decodificato o è documentato, ecc.

**Requisito minimo**

- Imposta basale temporanea
- Ottieni stato
- Annulla basale temporanea

**Per oref1 (SMB) o per l'erogazione di boli:**

- Imposta bolo

**Utile da avere**

- Annulla bolo
- Ottieni profilo basale (quasi un requisito)
- Imposta profilo basale (utile ma non indispensabile)
- Leggi storico 

**Altro (non necessario ma utile)**

- Imposta bolo esteso
- Annulla bolo esteso
- Leggi storico
- Leggi TDD

### Supporto per altri micro

Se hai altri micro di cui vorresti conoscere lo stato, contattaci su Discord.