# Nightscout

(Nightscout-security-considerations)=

## Aspecte de securitate

Nightscout este serverul de raportare și monitorizare al **AAPS**: **AAPS** încarcă datele dumneavoastră în el, iar dumneavoastră sau îngrijitorii dumneavoastră le vedeți pe site-ul Nightscout sau în aplicații de urmărire. Conține datele dumneavoastră medicale, profilurile și tratamentele, deci merită să vă gândiți la securizarea site-ului dumneavoastră Nightscout.

În **AAPS** 4, controlul de la distanță nu trece prin site-ul Nightscout. Tratamentele sau țintele introduse direct în Nightscout **nu sunt aplicate** de **AAPS** (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)). Comenzile de la distanță vin în schimb de la un **AAPSClient** asociat — consultați [Controlul dispozitiv principal ↔ client](#client-master-control).

Fiți extrem de precauți dacă folosiți Nightscout ca sursă de date de glicemie pentru AAPS.

### Setări Nightscout

Puteți refuza accesul public la site-ul dumneavoastră Nightscout folosind [roluri de autentificare](https://nightscout.github.io/nightscout/security): aveți grijă să distribuiți adresa URL doar cu un token `readable`, niciodată cu un token `admin`.

`API_SECRET` din Nightscout este parola principală a site-ului dumneavoastră: nu o partajați public.

(Nightscout-aaps-settings)=

### Setări AAPS

De la **AAPS** 4.0.2 nu există setări pentru ce trimite **AAPS** către Nightscout sau ce preia din el:

* **AAPS** încarcă toate datele sale în Nightscout, inclusiv glicemia. Dacă Nightscout este sursa dumneavoastră de glicemie, glicemia nu este încărcată din nou.
* **AAPS** preia din Nightscout numai glicemia (când Nightscout este sursa dumneavoastră de glicemie), lista de mâncare și datele unei **Sincronizări complete** (numai ce a scris un dispozitiv principal **AAPS**). Schimbările de profil, tratamentele și țintele temporare introduse în Nightscout nu sunt folosite.

Vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode) pentru detalii.

### Alte setări de securitate

Mențineți telefonul actualizat, așa cum este descris în [siguranța înainte de toate](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Configurarea manuală a Nightscout

Se presupune că aveți deja un site Nightscout; dacă nu, vizitați pagina [Nightscout](http://nightscout.github.io/nightscout/new_user/) pentru instrucțiuni complete de configurare. Instrucțiunile de mai jos sunt setări pe care trebuie să le adăugați și la site-ul dumneavoastră Nightscout. Site-ul Nightscout trebuie să aibă cel puțin versiunea 15.0.9 (pentru **AAPS** 4.0.2 și mai nou), deci verificați că folosiți [cea mai recentă versiune](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), altfel veți primi un mesaj de eroare în aplicația AAPS.

* [Editați variabilele](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Adăugați sau modificați variabilele astfel:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Pot fi setate diferite alarme pentru [monitorizarea pompei](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring), bateriei % în special este încurajată: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Salvați modificările. Site-ul dumneavoastră Nightscout ar trebui să permită acum afișarea indicatorilor. Puteți forța afișarea implicită adăugându-i în `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Indicatori Nightscout](../images/nightscout1.png)

## Nightscout ca SaaS plătit (Software as a Service, software ca serviciu)

Folosiți interfața web a furnizorului pentru a seta variabilele. Dacă este necesar, contactați serviciul de asistență al furnizorului.