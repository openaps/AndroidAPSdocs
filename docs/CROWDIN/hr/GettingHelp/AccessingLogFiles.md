(Accessing-logfiles-accessing-logfiles)=

# Pristup datotekama dnevnika

* Povežite telefon s računalom u načinu prijenosa datoteka
* Log datoteke potražite u AAPS-ovoj podatkovnoj mapi, u `Android\data\info.nightscout.androidaps\files`.  
    Naziv korijenske mape za pohranu može se malo razlikovati ovisno o telefonu.
* Za [AAPSClient](#RemoteControl_aapsclient) lokacija je `Android\data\info.nightscout.aapsclient\files`.
* Napomena: lokacija log datoteka promijenjena je u **AAPS-u 3.3**. Po potrebi pogledajte dokumentaciju prethodnih verzija.

![log datoteke](../images/aapslog.png)

* Trenutačni log je .log datoteka koju možete otvoriti na više načina, primjerice u alatu [LogCat](https://developer.android.com/studio/debug/am-logcat.html) unutar Android Studija, u bilo kojoj Android aplikaciji za pregled logova ili jednostavno kao običan tekst. 
* Prethodne log datoteke komprimirane su u zip i pohranjene u mapama prema datumu i vremenu. 
* Ako svoju log datoteku dijelite na [Discordu](https://discord.gg/4fQUWHZ4Mw) kako biste razgovarali o mogućoj pogrešci, raspakirajte i učitajte datoteku s datumom prije nastanka pogreške.