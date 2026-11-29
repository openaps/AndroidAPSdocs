# Verensokeritietojen tasoitus

Jos **verensokeritiedot** hyppivät tai ovat kohinaisia, **AAPS** voi annostella insuliinia väärin, mikä voi johtaa korkeisiin tai mataliin arvoihin. Jos huomaat virheitä tai CGM-tietosi hyppivät, on tärkeää poistaa loop käytöstä, kunnes ongelma on ratkaistu. CGM-järjestelmästäsi riippuen tällaiset ongelmat voivat johtua **AAPS**:n CGM-asetuksista (kuten alla selitetään) tai CGM-sensorin pistokohdan ongelmasta (jolloin CGM-sensori on ehkä vaihdettava).

## Tietojen tasoitus AAPS:ssä

**AAPS** tarjoaa mahdollisuuden tasoittaa tiedot **AAPS**:ssä CGM-sovelluksen sijaan. Avaa **valikko** (☰), valitse [**Kokoonpano**](../SettingUpAaps/ConfigBuilder.md) ja sitten **Tasoitus**. Vaihtoehtoja on neljä, ja vain yksi voi olla kerrallaan käytössä: **Ei tasoitusta**, **Eksponentiaalinen tasoitus**, **Keskiarvotasoitus** ja **Unscented Kalman Filter**.

![Kokoonpano > Tasoitus](../images/v4/Configuration/configuration_smoothing.png)

### Eksponentiaalinen tasoitus

Yleensä tätä vaihtoehtoa suositellaan aluksi, koska se poistaa kohinaa tehokkaimmin ja kirjoittaa uusimman arvon uudelleen. Katso kuitenkin muut tarkemmat suositukset alla olevasta taulukosta.

### Keskiarvotasoitus

Tämä vaihtoehto toimii samaan tapaan kuin taaksepäin tehtävä tasoitus (back smoothing), jota aiemmin käytettiin joissakin CGM-sovelluksissa. Se reagoi herkemmin viimeaikaisiin verensokerimuutoksiin, ja siksi se reagoi helpommin väärin kohinaiseen CGM-dataan.

### Ei tasoitusta

Käytä tätä vaihtoehtoa vain, jos tiedot keräävä sovellus tasoittaa CGM-tietosi kunnolla ennen kuin ne lähetetään **AAPS**:ään.

### Unscented Kalman Filter (UKF)

Tämä vaihtoehto käyttää tilastollista mallia, joka arvioi jatkuvasti todellista glukoosiarvoasi ja sen muutosnopeutta saapuvista (mahdollisesti kohinaisista) lukemista ja mukautuu automaattisesti siihen, kuinka paljon kohinaa sensorissasi juuri nyt on. Se myös tunnistaa ja hylkää äkilliset poikkeavat lukemat. Se on kehittyneempi vaihtoehto kuin eksponentiaalinen tasoitus ja keskiarvotasoitus, ja siitä on hyötyä, jos haluat tasoituksen mukautuvan sensorisi muuttuvaan kohinatasoon kiinteän menetelmän sijaan.

(smoothing-xdrip-dexcom-g6)=

## Suosituksia tasoituksen käyttöön

Voit myös vaihtaa tasoitusmenetelmää automaattisesti, esimerkiksi sensorin iän mukaan, [automaation toiminnolla](#automations-automation-action) **Vaihda tasoitus**.

|               | Eksponentiaalinen | Keskiarvo | Ei tasoitusta |
| ------------- |:-----------------:|:---------:|:-------------:|
| G5/G6/ONE     |    Jos kohinaa    |           |  Suositeltu   |
| G7/ONE+/Stelo |    Jos kohinaa    | Jos vakaa |               |

Libre-sensoreiden data on kohinaista, ja ne voivat vaatia tasoitusta. Kun käytät xDripin suoraa yhteyttä (direct) tai muokatun sovelluksen (patched app) tietolähdettä (tiedot toisesta sovelluksesta, myös Jugglucosta), [tasoitus tehdään jo sovelluksessa](#libre2-value-smoothing-raw-values).

| Sensori / tietolähde |  Juggluco  | xDrip direct  | xDrip bridge | xDrip patched app |
| -------------------- |:----------:|:-------------:|:------------:|:-----------------:|
| Libre 1/14 days/Pro  | Ei sovellu |  Ei sovellu   |  Keskiarvo   |    Ei sovellu     |
| Libre 2/2+ (EU)      | Keskiarvo  | Ei tasoitusta |  Keskiarvo   |   Ei tasoitusta   |
| Libre 2/2+/3/3+      | Keskiarvo  |  Ei sovellu   |  Ei sovellu  |   Ei tasoitusta   |
