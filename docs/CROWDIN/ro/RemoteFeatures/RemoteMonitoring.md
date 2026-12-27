# Monitorizarea la distanță

![Monitorizarea copiilor](../images/remote_control_and_following/KidsMonitoring.png)

__AAPS__ oferă mai multe funcții pentru monitorizarea la distanță a copiilor cu diabet de tip 1 și facilitează, de asemenea, comenzile la distanță, care trimit instrucțiuni către __AAPS__ de la distanță. În mod similar, __AAPSClient__ poate fi folosit și pentru monitorizare la distanță, pentru a urmări __AAPS__-ul partenerului sau al unui prieten.

## Funcții

- Pompa copilului este controlată de telefonul copilului cu __AAPS__.
- Însoțitorii pot urmări de la distanță toate datele relevante, precum nivelurile glicemiei, carbohidrații activi, insulina activă etc., folosind **AAPSClient apk** pe telefonul lor Android (o versiune de **AAPSClient** pentru iPhone este în dezvoltare, consultați [AAPSClient](AapsClient.md)). Setările modificate în __AAPS__ se vor sincroniza cu __AAPSClient__ și invers.
- Îngrijitorii pot primi alarme cu **aplicația xDrip în modul urmăritor** pe telefonul lor Android, dacă este configurat modul companion xDrip.
- Controlul de la distanță al __AAPS__ prin [Comenzi prin mesaje SMS](../RemoteFeatures/SMSCommands.md) este securizat prin autentificare în doi pași.
- Controlul de la distanță prin __AAPSClient__ folosește canalul de comenzi semnate introdus în **AAPS** 4: clientul trebuie mai întâi **asociat** cu dispozitivul principal (cu un cod QR sau un PIN), iar fiecare comandă este confirmată și executată de dispozitivul principal. Telefonul fiecărui însoțitor poate primi propriul [rol](#client-master-control-roles), de la numai citire până la control complet — consultați [Controlul dispozitiv principal ↔ client](#client-master-control).

## Instrumente și aplicații pentru monitorizare la distanță

- [Nightscout](https://nightscout.github.io/) în browserul web (doar afișarea datelor).
- [__AAPSClient__](AapsClient.md) este o versiune simplificată a __AAPS__ capabilă să urmărească __AAPS__-ul de pe dispozitivul principal și, după **asociere**, să trimită comenzi la distanță: carbohidrați, __ținte temporare__, __schimbări de profil__ și chiar bolusuri (consultați [Controlul dispozitiv principal ↔ client](#client-master-control)). Există 3 aplicații: [AAPSClient, AAPSClient2 & AAPSClient3 de descărcat](https://github.com/nightscout/AndroidAPS/releases/), astfel încât un însoțitor poate urmări până la trei persoane diferite de pe același telefon (de exemplu doi copii cu diabet de tip 1, fiecare cu propriul cont Nightscout și propriul __AAPS__ pe dispozitivul principal).
- Dexcom Follow, dacă folosiți aplicația Dexcom originală (numai valorile glicemiei).
- [xDrip](../CompatibleCgms/xDrip.md) în modul urmăritor (în principal valorile glicemiei și **alarmele**).
- [Sugarmate](https://sugarmate.io/) sau [Spike](https://spike-app.com/) pe iOS (în principal valorile glicemiei și **alarmele**).
- Unii utilizatori consideră că un instrument complet de acces la distanță, precum [Teamviewer](https://www.teamviewer.com/), este util pentru depanarea avansată de la distanță.

## Opțiuni pentru ceasuri inteligente

Un ceas inteligent poate fi un instrument foarte util pentru gestionarea __AAPS__ la copiii cu diabet de tip 1. Sunt posibile câteva opțiuni diferite:

- Opțiunea 1 - Dacă __AAPSClient__ este instalat pe telefonul însoțitorului, [aplicația AAPSClient WearOS](https://github.com/nightscout/AndroidAPS/releases/) poate fi instalată pe un ceas inteligent compatibil, conectat la telefonul însoțitorului. Aceasta va afișa __glicemia__ curentă, starea buclei și istoricul bolusurilor. Dacă clientul este **asociat** cu dispozitivul principal, ceasul permite și introducerea carbohidraților, __Ținte temporare__, schimbări de __Profil__ și un **bolus**: comanda este transmisă prin client către dispozitivul principal, care o confirmă și o execută (vedeți [Controlul dispozitiv principal ↔ client](#client-master-control)).
- Opțiunea 2 - [Aplicația AAPS WearOS](../WearOS/WearOsSmartwatch.md) poate fi construită și instalată și pe un ceas inteligent compatibil, conectat la telefonul copilului, dar purtat de însoțitor. Aceasta include toate funcțiile enumerate mai sus, precum și posibilitatea de a administra insulină bolus direct, fără a fi nevoie să luați telefonul de la copil.
- Opțiunea 3 - Numai afișare: un ceas pe care **AAPS** nu îl acceptă direct (Xiaomi, Amazfit sau un ceas Wear OS care afișează o complicație) poate afișa glicemia, IOB, COB și starea buclei printr-o aplicație companion precum WatchDrip+ sau GlucoDataHandler, alimentată de modulul **Aplicații tip companion externe** al telefonului cu **AAPS** sau **AAPSClient** la care este conectat. Consultați [Aplicații tip companion externe](#watches-external-companion-apps).

## Lucrurile de luat în considerare

- Țineți cont de decalajul de timp dintre dispozitivul principal și urmăritor, cauzat de timpul de încărcare și descărcare, precum și de faptul că telefonul cu __AAPS__ principal încarcă datele numai după rularea buclei.
- Care este planul dumneavoastră de urgență pentru situația în care controlul de la distanță nu funcționează (_de exemplu_ probleme de rețea sau conexiune Bluetooth pierdută)? Gândiți-vă întotdeauna ce se va întâmpla cu **AAPS** dacă nu mai puteți trimite brusc o comandă nouă. **AAPS** suprascrie bazala pompei, ISF și ICR cu valorile profilului curent. Folosiți schimbări temporare de profil (_adică_ cu o durată stabilită) numai dacă treceți la un profil de insulină mai puternic, pentru cazul în care conexiunea la distanță este întreruptă. Astfel, pompa va reveni la profilul inițial când expiră timpul.
