(Accessing-logfiles-accessing-logfiles)=

# Accedere ai file di log

* Collega il telefono a un computer in modalità trasferimento file
* Trova i file di log nella cartella dati di AAPS, in `Android\data\info.nightscout.androidaps\files`.  
    Il nome della cartella principale di archiviazione può variare un po' a seconda del telefono.
* Per [AAPSClient](#RemoteControl_aapsclient) la posizione è `Android\data\info.nightscout.aapsclient\files`.
* Nota: la posizione dei log è cambiata in **AAPS 3.3**. Se necessario, consulta la documentazione delle versioni precedenti.

![log](../images/aapslog.png)

* Il log attuale è un file .log che puoi vedere in vari modi, ad esempio con [LogCat](https://developer.android.com/studio/debug/am-logcat.html) in Android Studio, con una qualsiasi app Android per vedere i log, o semplicemente come testo normale. 
* I file di log precedenti sono compressi in file zip e salvati in cartelle ordinate per data e ora. 
* Se condividi il tuo file di log su [Discord](https://discord.gg/4fQUWHZ4Mw) per parlare di un possibile errore, decomprimi e carica il file con la data precedente al momento dell'errore.