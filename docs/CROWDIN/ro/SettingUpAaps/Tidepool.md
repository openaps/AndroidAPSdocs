# Tidepool

Tidepool este un instrument terț care colectează date despre glicemie, insulină și carbohidrați (precum și notele pe care le adăugați la tratamente). Acesta poate fi folosit pentru a analiza aceste date și pentru a le partaja cu echipa dumneavoastră medicală. Începând cu AAPS versiunea 3.2, poate fi folosit ca alternativă la Nightscout pentru a îndeplini o parte din Obiectivul 1. Poate fi utilizat, de asemenea, în asociere cu Nightscout, ca o platformă alternativă de raportare care se integrează bine în contexte clinice. Aceasta poate fi opțiunea dorită pentru copiii care utilizează AAPS care doresc să aibă capacitățile de monitorizare și control la distanță ale Nightscout, dar care doresc o platformă de raportare cu care echipa lor clinică se simte mai confortabil.

Este important să înțelegeți că Tidepool este destinat doar raportării. NU este o aplicație de urmărire în timp real. Dacă aveți nevoie de urmăritori în afară de telefonul principal AAPS, trebuie să configurați și Nightscout.

Notă: organizația Tidepool a lansat pe piață produsul iOS Loop, cu aprobare FDA. Acest efort nu are nimic de-a face cu platforma lor de raportare a datelor sau cu AAPS.


## Pasul 1 - Creați un cont Tidepool

- Navigați la [tidepool.org](https://www.tidepool.org/)

- Selectați „Personal Sign Up” sau „Sign Up”

- Creați o adresă de e-mail și o parolă pentru cont și notați-le

- Selectați „Personal Account” și apăsați „Continue”

- Completați secțiunea de informații a pacientului și acceptați termenii de utilizare

- Verificați-vă adresa de e-mail prin intermediul instrucțiunilor primite pe adresa dumneavoastră de e-mail


## Pasul 2 - Conectați AAPS la Tidepool

- Deschideți **meniul** (☰) din colțul din stânga sus al ecranului principal și selectați „**Configurație**”

- Deschideți categoria „**Comunicare**” și activați „**Tidepool**”:

![Activarea Tidepool](../images/v4/Tidepool/tidepool_enable.png)

- Apăsați „**Deschideți modulul**” sub Tidepool, apoi apăsați pictograma **Autentificați-vă** (o săgeată care intră într-o ușă) din colțul din dreapta sus

- Se deschide o fereastră de browser cu pagina de autentificare Tidepool. Autentificați-vă cu adresa de e-mail și parola create la Pasul 1 de mai sus:

![Pagina de autentificare Tidepool](../images/v4/Tidepool/tidepool_login.png)

- După o autentificare reușită, browserul se închide, iar ecranul Tidepool afișează starea „**Conectat**”; jurnalul de dedesubt documentează încărcările de date. Dacă autentificarea eșuează, verificați dacă datele de autentificare sunt corecte și dacă v-ați verificat adresa de e-mail la Tidepool.

![Tidepool conectat](../images/v4/Tidepool/tidepool_status.png)

- În „**Setări**” ale modulului Tidepool, deschideți „**Setări conexiune**”. Implicit, „**Folosiți setările de conexiune Nightscout**” este activat, deci Tidepool încarcă în aceleași condiții pe care le-ați stabilit pentru Nightscout. Dezactivați opțiunea dacă doriți condiții separate pentru Tidepool, de exemplu pentru a încărca în Tidepool doar prin Wi-Fi și în timpul încărcării, în timp ce Nightscout folosește și datele mobile.

![Setări conexiune cu Folosiți setările de conexiune Nightscout activat](../images/v4/Tidepool/tidepool_connection_settings.png) ![Setări de conexiune separate pentru Tidepool](../images/v4/Tidepool/tidepool_connection_settings_separate.png)

Pentru mai multă asistență despre cum să folosiți datele dumneavoastră odată ce sunt încărcate în Tidepool vă rugăm să vizitați: [https://www.tidepool.org/viewing-your-data](https://www.tidepool.org/viewing-your-data)

(tidepool-menu)=
## Butoanele Tidepool

În colțul din dreapta sus al ecranului Tidepool:

- Pictograma **Autentificați-vă** sau **Deconectați-vă** — conectează sau deconectează contul dumneavoastră Tidepool. Se afișează doar una dintre ele: **Autentificați-vă** cât timp sunteți deconectat, **Deconectați-vă** cât timp sunteți autentificat. **AAPS** vă cere confirmarea înainte de a vă deconecta.
- Pictograma roată dințată — setările Tidepool.

Butoanele din partea de jos a ecranului Tidepool:

- „**Încărcați acum**” — încarcă imediat datele noi, fără a aștepta următoarea încărcare automată.
- „**Sincronizare completă**” — încarcă din nou toate datele stocate în **AAPS**.
- „**Ștergeți toate datele**” — șterge **toate** datele pe care **AAPS** le-a încărcat în contul dumneavoastră Tidepool. Această acțiune nu poate fi anulată. Folosiți-o doar pentru a elimina date greșite sau duplicate, apoi rulați „**Sincronizare completă**” pentru a încărca din nou datele.
- „**Ștergeți jurnalul**” — golește jurnalul afișat pe ecranul Tidepool.

![Ecranul Tidepool și butoanele sale](../images/v4/Tidepool/tidepool_menu.png)

În Tidepool, datele încărcate de **AAPS** 4 sunt afișate sub numele dispozitivului **AAPS**. Consultați [Ce s-a schimbat în AAPS v4](#v4changes-tidepool) dacă ați folosit Tidepool cu o versiune mai veche. 
