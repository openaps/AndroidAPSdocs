(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Depanare NSClient

NSClient se bazează pe o comunicare stabilă cu Nightscout. O conexiune instabilă duce la erori de sincronizare și la un consum mare de date.

Dacă nimeni nu vă urmărește pe Nightscout, puteți alege să puneți NSClient în pauză pentru a economisi bateria sau puteți configura NSClient să se conecteze doar când sunteți pe Wi-Fi și/sau în timpul încărcării.

* Cum detectați o conexiune instabilă?

Deschideți ecranul NSClient (**Configurație** > **Comunicare** > **NSClientV3** > **Deschideți modulul**) și urmăriți **Starea** și jurnalul. Cât timp se folosește un websocket (întotdeauna în **AAPSClient**; pe telefonul principal cât timp **Permiteți controlul clientului** este activat sau Nightscout este sursa de glicemie), starea trebuie să rămână „conectat”, aproape fără mesaje de reconectare în jurnal. Fără websocket, telefonul principal verifică Nightscout la fiecare 5 minute. Dacă vedeți multe reconectări, există o problemă.

* Repornire

Ca prim pas, reporniți Nightscout și apoi telefonul, pentru a vedea dacă problema este permanentă.

Dacă Nightscout este găzduit pe Heroku, îl puteți reporni astfel: conectați-vă la Heroku, faceți clic pe numele aplicației nightscout, faceți clic pe meniul „More”, apoi pe „Restart all dynos”.

Pentru alte servicii de găzduire, urmați documentația furnizată de serviciul dumneavoastră.

* Probleme cu telefonul

Android poate pune telefonul în modul de repaus. Verificați dacă ați făcut o excepție pentru AAPS în opțiunile de alimentare ale telefonului, pentru a-i permite să ruleze tot timpul în fundal.

Verificați din nou NSClient într-un loc cu semnal de rețea puternic.

Încercați un alt telefon.

* Nightscout

Dacă site-ul dumneavoastră este găzduit pe Azure, mulți utilizatori au constatat că problemele de conexiune s-au îmbunătățit după mutarea pe Heroku.

O soluție provizorie pentru problemele de conexiune pe Azure este să setați în Application settings protocolul HTTP la 2.0 și Websockets la ON

    {admonition} Controlul de la distanță are nevoie de websockets
    :class: important
    Websockets sunt **obligatorii** pentru controlul de la distanță din **AAPSClient**, pe ambele telefoane. Telefonul principal folosește unul numai cât timp **Permiteți controlul clientului** este activat. Dacă conexiunea websocket se întrerupe mereu, controlul de la distanță nu funcționează. Sincronizarea datelor funcționează în continuare, dar mai lent. Serverul (hostul) dumneavoastră Nightscout trebuie să accepte websockets.

* Nu se primește nicio valoare a glicemiei de la Nightscout

Dacă **AAPS** se conectează corect la Nightscout, dar glicemia apare ca N/A: verificați că **Glicemie NSClient** este selectat în **Configurație** → **Sursă glicemie**. **AAPS** preia glicemia din Nightscout numai în acest caz.

(troubleshooting-nsclient-full-sync-nothing)=

* Sincronizarea completă nu încarcă nimic sau încarcă doar mâncarea

**Sincronizare completă** preia numai datele pe care un dispozitiv principal **AAPS** le-a scris în Nightscout (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)). Dacă nu găsește astfel de date, jurnalul NSClient spune „*No records of an AAPS master found, only food is taken*” (nu s-au găsit înregistrări ale unui dispozitiv principal AAPS, se preia doar mâncarea). Acest lucru se întâmplă când datele dumneavoastră au fost scrise de alte aplicații sau prin vechiul Nightscout API v1. Pentru a prelua tot ce este în Nightscout, puneți un fișier gol numit `full_sync_all` (fără extensie) în subdosarul `extra` al dosarului AAPS (de obicei `AAPS/extra`) și porniți din nou **Sincronizare completă**. **AAPS** folosește fișierul pentru această singură sincronizare completă și apoi îl șterge.

* Dacă încă primiți o eroare...

Verificați dimensiunea bazei de date în MongoDB (sau prin modulul de dimensiune a bazei de date din Nightscout). Dacă folosiți nivelul gratuit din MongoDB, 496 MB înseamnă că este plin și trebuie curățat. [Urmați aceste instrucțiuni Nightscout pentru a verifica dimensiunea bazei de date și pentru a șterge date](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Înainte de a șterge date din baza de date, dacă nu ați făcut-o deja, ar trebui să vă gândiți să donați datele dumneavoastră AAPS proiectului Open Humans (pentru cercetare). Instrucțiunile se găsesc pe [pagina de configurare OpenHumans](../SupportingAaps/OpenHumans.md).