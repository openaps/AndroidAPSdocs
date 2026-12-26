# Android Auto

**AAPS** este capabil să vă trimită informații despre starea dumneavoastră curentă ca mesaj, direct în Android Auto în mașina dumneavoastră.

## Cerințe

**AAPS** utilizează o funcție a Android Auto care permite ca mesajele de la aplicațiile de pe telefon să fie afișate pe ecranul sistemului audio al mașinii.

Aceasta înseamnă că:

* Android trebuie să permită **AAPS** să afișeze notificări și
* Cum **AAPS** este o aplicație neoficială, permiteți utilizarea de "surse necunoscute" cu Android Auto.

![Date CGM AAPS pe Android Auto](../images/android_auto_01.png)

(androidauto-check-that-aaps-can-show-notifications)=

## Verificați că AAPS poate afișa notificări

**AAPS** afișează întotdeauna o notificare de stare cu glicemia, IOB și COB curente. Aceasta este notificarea pe care Android Auto o afișează în mașină. Nu trebuie activat nimic în **AAPS**, dar Android trebuie să permită **AAPS** să afișeze notificări.

Pe telefon, deschideți **Setări** > **Aplicații** > **AAPS** > **Notificări** și asigurați-vă că **Toate notificările AAPS** este activat.

![Toate notificările AAPS activate](../images/android_auto_notifications_all.png)

Derulați în jos și asigurați-vă că **Stare permanentă** este activat: acesta este canalul notificării de stare.

![Canalul de notificări Stare permanentă activat](../images/android_auto_ongoing_channel.png)

Verificați acum că vedeți notificarea de stare **AAPS** pe telefon, înainte de a merge la mașină!

![Notificarea AAPS pe telefon](../images/android_auto_04.png)

(androidauto-allow-the-use-of-unknown-sources-with-android-auto)=

## Permiteți utilizarea de "surse necunoscute" cu Android Auto.

Deoarece **AAPS** nu este o aplicație Android oficială, notificările trebuie să fie activate pentru "surse necunoscute" în Android Auto. Acest lucru se face prin utilizarea modului de dezvoltator pe care vi-l vom arăta aici.

Mergeți la mașină și conectați telefonul la sistemul audio al mașinii.

Ar trebui să vedeți acum un ecran similar cu acest ecran.

![Activați modul dezvoltator](../images/android_auto_05.png)

Apăsați pe pictograma **setare** pentru a începe configurarea.

Derulați în jos până la sfârșitul paginii și selectați **vedeți mai multe în telefon**.

![Activați modul dezvoltator](../images/android_auto_06.png)

Acum, pe mobil vom activa modul de dezvoltator.

Primul ecran arată așa. Derulați în jos până la sfârșitul paginii.

![Activați modul dezvoltator](../images/android_auto_07.png)

Aici vedeți versiunea de Android Auto prezentată. Atingeți de 10 ori (în cuvinte zece) pe versiunea Android Auto. Cu această combinație ascunsă ați activat acum modul de dezvoltator.

![Activați modul dezvoltator](../images/android_auto_08.png)

Confirmați că doriți să activați modul dezvoltator în dialogul modal "Permiteți setările de dezvoltare?".

![Activați modul dezvoltator](../images/android_auto_09.png)

În setările **pentru dezvoltator** activați "Surse necunoscute".

![Activați modul dezvoltator](../images/android_auto_10.png)

Acum puteți ieși din modul de dezvoltator dacă doriți. Atingeți meniul cu trei puncte din dreapta sus pentru a face asta.

## Afișați notificările în mașină

Apăsați pe **pictograma număr** din partea dreaptă jos a Android Auto din mașina dumneavoastră.

![pictogramă număr - Android Auto în mașină](../images/android_auto_11.png)

Datele dumneavoastră CGM vor fi afișate după cum urmează:

![Date CGM AAPS pe Android Auto](../images/android_auto_01.png)

(android-auto-troubleshooting)=

## Depanare:

* Dacă nu vedeți notificarea, verificați dacă [ați permis AAPS să afișeze notificările](#androidauto-check-that-aaps-can-show-notifications) în Android și dacă [Android Auto are drepturi de acces la notificări](#androidauto-allow-the-use-of-unknown-sources-with-android-auto).