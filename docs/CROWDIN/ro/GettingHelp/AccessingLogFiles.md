(Accessing-logfiles-accessing-logfiles)=

# Accesarea fișierelor de jurnal

* Conectați telefonul la un computer în modul de transfer de fișiere
* Localizați fișierele de jurnal în directorul de date AAPS, în `Android\data\info.nightscout.androidaps\files`.  
    Denumirea dosarului rădăcină de stocare poate varia puțin în funcție de telefon.
* Pentru [AAPSClient](#RemoteControl_aapsclient), locația este `Android\data\info.nightscout.aapsclient\files`.
* Notă: locația jurnalelor s-a schimbat în **AAPS 3.3**. Dacă este nevoie, consultați documentația versiunilor anterioare.

![jurnale](../images/aapslog.png)

* Jurnalul curent este un fișier .log, pe care îl puteți vizualiza în mai multe moduri: cu [LogCat](https://developer.android.com/studio/debug/am-logcat.html) în Android Studio, cu orice aplicație Android de vizualizare a jurnalelor sau simplu, ca text. 
* Fișierele de jurnal anterioare sunt arhivate (zip) și păstrate în dosare, în ordinea datei și a orei. 
* Dacă partajați fișierul de jurnal pe [Discord](https://discord.gg/4fQUWHZ4Mw) pentru a discuta despre o posibilă eroare, dezarhivați și încărcați fișierul cu data dinaintea apariției erorii.