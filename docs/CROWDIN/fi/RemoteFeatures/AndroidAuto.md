# Android Auto

**AAPS** voi lähettää sinulle tiedot nykyisestä tilastasi viestinä suoraan autosi Android Autoon.

## Vaatimukset

**AAPS** käyttää Android Auton ominaisuutta, jonka avulla puhelimen sovellusten viestit voidaan ohjata auton äänentoistojärjestelmän näytölle.

Tämä tarkoittaa, että:

* Androidin on sallittava **AAPS**:n näyttää ilmoituksia ja
* Koska **AAPS** on epävirallinen sovellus, salli "unknown sources" (tuntemattomat lähteet) -asetuksen käyttö Android Autossa.

![AAPS:n CGM-tiedot Android Autossa](../images/android_auto_01.png)

(androidauto-check-that-aaps-can-show-notifications)=

## Tarkista, että AAPS voi näyttää ilmoituksia

**AAPS** näyttää aina tilailmoituksen, jossa näkyvät nykyinen glukoosiarvosi, IOB ja COB. Tämän ilmoituksen Android Auto näyttää autossa. **AAPS**:ssä ei tarvitse ottaa mitään käyttöön, mutta Androidin on sallittava **AAPS**:n näyttää ilmoituksia.

Avaa puhelimessasi **Asetukset** > **Sovellukset** > **AAPS** > **Ilmoitukset** ja varmista, että **Kaikki AAPS-ilmoitukset** on päällä.

![Kaikki AAPS-ilmoitukset päällä](../images/android_auto_notifications_all.png)

Vieritä alas ja varmista, että **Jatkuva tila** on päällä: tämä on tilailmoituksen kanava.

![Jatkuva tila -ilmoituskanava päällä](../images/android_auto_ongoing_channel.png)

Tarkista nyt, että näet **AAPS**:n tilailmoituksen puhelimessa, ennen kuin menet autollesi!

![AAPS:n ilmoitus puhelimessa](../images/android_auto_04.png)

(androidauto-allow-the-use-of-unknown-sources-with-android-auto)=

## Salli "unknown sources" -asetuksen käyttö Android Autossa.

Koska **AAPS** ei ole virallinen Android Auto -sovellus, ilmoitukset on otettava Android Autossa käyttöön "unknown sources" -lähteille. Tämä tehdään kehittäjätilan avulla, jonka näytämme sinulle tässä.

Mene autollesi ja yhdistä puhelimesi auton äänentoistojärjestelmään.

Sinun pitäisi nyt nähdä tämän kaltainen näyttö.

![Ota kehittäjätila käyttöön](../images/android_auto_05.png)

Aloita määritys painamalla **setting**-kuvaketta (asetukset).

Vieritä sivun loppuun ja valitse **see more in the phone**.

![Ota kehittäjätila käyttöön](../images/android_auto_06.png)

Otetaan nyt puhelimessa käyttöön kehittäjätila.

Ensimmäinen näyttö näyttää tältä. Vieritä sivun loppuun.

![Ota kehittäjätila käyttöön](../images/android_auto_07.png)

Siellä näkyy Android Auton versio. Napauta Android Auton versiota 10 kertaa (kymmenen kertaa). Tällä piilotetulla yhdistelmällä olet nyt ottanut kehittäjätilan käyttöön.

![Ota kehittäjätila käyttöön](../images/android_auto_08.png)

Vahvista ikkunassa "Allow development settings?", että haluat ottaa kehittäjätilan käyttöön.

![Ota kehittäjätila käyttöön](../images/android_auto_09.png)

Ota **developer settings** -kohdassa (kehittäjäasetukset) käyttöön "Unknown sources".

![Ota kehittäjätila käyttöön](../images/android_auto_10.png)

Nyt voit halutessasi poistua kehittäjätilasta. Tee se napauttamalla oikean yläkulman kolmen pisteen valikkoa.

## Ilmoitusten näyttäminen autossa

Napauta autosi Android Autossa oikeassa alakulmassa olevaa **numerokuvaketta**.

![numerokuvake – Android Auto autossa](../images/android_auto_11.png)

CGM-tietosi näytetään näin:

![AAPS:n CGM-tiedot Android Autossa](../images/android_auto_01.png)

(android-auto-troubleshooting)=

## Vianmääritys:

* Jos et näe ilmoitusta, tarkista, oletko [sallinut AAPS:n näyttää ilmoituksia](#androidauto-check-that-aaps-can-show-notifications) Androidissa ja onko [Android Autolla käyttöoikeus ilmoituksiin](#androidauto-allow-the-use-of-unknown-sources-with-android-auto).