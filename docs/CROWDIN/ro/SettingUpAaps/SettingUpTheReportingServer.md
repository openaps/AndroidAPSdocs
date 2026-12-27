# Configurarea serverului de raportare

Momentan există două servere de raportare disponibile pentru a fi utilizate cu **AAPS**:

- [Nightscout](https://nightscout.github.io/)
- [Tidepool](https://www.tidepool.org/)

![Servere de raportare](../images/Building-the-App/ReportingServer.png)

Vă recomandăm să folosiți Nightscout.

(SettingUpTheReportingServer-nightscout)=
## Nightscout

Nightscout este o aplicație web care vă poate înregistra și afișa datele CGM și **AAPS** și creează rapoarte. Este o platformă puternică care este integrată în **AAPS** de mulți ani. Acesta permite utilizatorilor și persoanelor care îi îngrijesc să urmărească datele referitoare la diabet în timp aproape real (numai câteva secunde pot trece între primirea datelor și furnizarea de date în cazul în care există o conexiune suficientă la internet între toate componentele implicate). Acesta transmite și comenzile la distanță pe care îngrijitorii le trimit către **AAPS** din **AAPSClient** (consultați [Controlul dispozitiv principal ↔ client](#client-master-control)).

Nightscout este pus la dispoziție ca software cu sursă liberă. Oricine poate crea și opera un server Nightscout, folosind servicii gratuite sau plătite.

Mai multe informații sunt disponibile pe site-ul [proiectului Nightscout](http://nightscout.github.io/).

### Opțiunea 1 - Configurați chiar dumneavoastră serverul Nightscout

Crearea serverului dumneavoastră de raportare Nightscout poate necesita una sau mai multe aplicații web, care vor necesita întreținere. Pentru a avea un serviciu complet gratuit, poate fi necesar să migrați siteul Nightscout și datele, dacă și când furnizorii elimină nivelul gratuit.

O descriere a modului în care puteți configura Nightscout cu avantajele și dezavantajele diferitelor opțiuni de operare, inclusiv o estimare a costurilor, se poate găsi [aici](https://nightscout.github.io/nightscout/new_user/#free-diy).

### Opțiunea 2 – Plătește pentru un serviciu găzduit de Nightscout

Există, de asemenea, opțiuni de la diferiți furnizori de servicii care găzduiesc Nightscout, cu o taxă lunară. Costurile sunt ușor de gestionat și avantajul unei opțiuni găzduite este că nu este necesar să fiți instruiți în domeniul informatic sau să aveți vreo infrastructură de operare.


Utilizatorii de Nightscout existenți pot reconsidera unde și cum este găzduit serverul lor Nightscout din când în când, și să se treacă la o altă opțiune în cazul în care aceasta devine mai adecvată.

Unele servicii de găzduire de Nightscout sunt prezentate [aici](https://nightscout.github.io/nightscout/new_user/#vendors-comparison-table).

### Configurația ulterioară a Nightscout

După ce instanța dumneavoastră Nightscout funcționează, consultați [pagina de configurare Nightscout](../SettingUpAaps/Nightscout.md) pentru alte aspecte de luat în considerare.

(SettingUpTheReportingServer-tidepool)=
## Tidepool

Tidepool este disponibil în **AAPS** începând cu versiunea 3.2, lansată la sfârșitul anului 2023.

```{admonition} Tidepool with **AAPS** is only for reporting
:class: danger
Deoarece cu **AAPS** există o întârziere de trei ore între primirea datelor și raportarea lor, Tidepool nu este potrivit pentru a partaja informații în timp real cu îngrijitorii.  
Pe de altă parte, Tidepool poate fi o soluție excelentă pentru partajarea rapoartelor cu endocrinologul pacientului, dacă Nightscout nu este o soluție acceptată.  
```

Tidepool este un proiect [cu sursă deschisă](https://github.com/tidepool-org). Oferă un cont gratuit pe serverele Tidepool.

Mai multe informații despre configurarea Tidepool cu AAPS găsiți [aici](../SettingUpAaps/Tidepool.md).

```{admonition} **AAPS** has the uploader for Tidepool integrated
:class: note
**Nu** este necesar să folosiți aplicația de încărcare Tidepool: **AAPS** va încărca pentru dumneavoastră glicemia, tratamentele și bazala. Aveți nevoie doar de un cont personal Tidepool. Nu încărcați datele cu instrumentul separat Tidepool uploader, deoarece acesta va duce la valori duplicate.  
```

## Următorul pas

După ce ați configurat serverul de raportare, puteți configura **AAPS** pe telefonul dumneavoastră cu [Asistentul de configurare AAPS](./SetupWizard.md), care va conecta **AAPS** și la serverul de raportare.