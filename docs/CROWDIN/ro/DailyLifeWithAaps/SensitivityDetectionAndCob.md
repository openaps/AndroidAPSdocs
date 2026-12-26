(Sensitivity-detection-and-COB-sensitivity-detection)=

# Detectare sensibilitate

## Algoritmul de sensibilitate

În prezent, **AAPS** oferă 3 modele de detectare a sensibilității:

* Sensibilitate AAPS
* Sensibilitate estimată prin mediere
* Sensibilitate Oref1

### Sensibilitate AAPS

Sensibilitatea este calculată în același mod ca în Oref1, dar puteți specifica intervalul de timp analizat retrospectiv. Absorbția minimă a carbohidraților este calculată din timpul maxim de absorbție a carbohidraților setat în preferințe.

### Sensibilitate estimată prin mediere

Sensibilitatea este calculată ca o medie ponderată a deviațiilor. Puteți specifica intervalul de timp analizat retrospectiv. Deviațiile mai recente au o pondere mai mare. Absorbția minimă a carbohidraților este calculată din timpul maxim de absorbție a carbohidraților setat în preferințe. Acest algoritm este cel mai rapid în urmărirea modificărilor de sensibilitate.

(SensitivityDetectionAndCob-sensitivity-oref1)=

### Sensibilitate Oref1

Sensibilitatea este calculată din ultimele 8 ore de date sau de la ultima schimbare a locului de infuzare, dacă aceasta a avut loc cu mai puțin de 8 ore în urmă. Carbohidrații (dacă nu au fost absorbiți) sunt tăiați după timpul specificat în preferințe. Doar algoritmul Oref1 acceptă mesele neanunțate (UAM). Aceasta înseamnă că perioadele cu UAM detectat sunt excluse din calculul sensibilității. Așadar, dacă folosiți SMB cu UAM, trebuie să alegeți algoritmul Oref1 pentru ca funcția să lucreze corect. Pentru mai multe informații despre UAM, consultați secțiunea [Super Micro Bolus (SMB)](#Open-APS-features-super-micro-bolus-smb).

Oref1 este opțiunea recomandată: este singura care poate detecta UAM și poate lucra cu [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb), algoritmul mai recent.

## Carbohidrați concomitenți

Există o diferență semnificativă între algoritmii Sensibilitate AAPS și WeightedAverage, pe de o parte, și Oref1, pe de altă parte, când mai multe mese se suprapun.

* Oref1 așteaptă o singură masă care se descompune la un moment dat: a doua masă începe să se descompună după ce prima masă s-a descompus complet.
* Sensibilitate AAPS și WeightedAverage încep să se descompună imediat ce introduceți carbohidrații. Dacă există mai multe mese active, descompunerea minimă a carbohidraților se ajustează în funcție de mărimea mesei și de timpul maxim de absorbție. În consecință, absorbția minimă va fi mai mare în comparație cu Oref1.