# COB-laskenta

## Miten AAPS laskee COB-arvon?

Kun käyttäjä syöttää hiilihydraatteja aterian tai hiilihydraattikorjauksen yhteydessä, **AAPS** lisää ne nykyisiin aktiivisiin hiilihydraatteihin (**COB**). Sen jälkeen **AAPS** laskee hiilihydraattien imeytymisen käyttäjän **verensokeriarvoissa** havaittujen poikkeamien perusteella. Imeytymisnopeus riippuu hiilihydraattiherkkyyskertoimesta (**CSF**). Tämä ei ole käyttäjän **profiilin** asetus, vaan **AAPS** laskee sen **ISF/I:C**-asetusten perusteella. Se kertoo, kuinka monta mg/dL 1 g hiilihydraatteja nostaa käyttäjän **verensokeria**.

## Hiilihydraattiherkkyyskerroin

**AAPS** käyttää kaavaa:

- absorbed_carbs = deviation * ic / isf.

Muutokset käyttäjän **profiiliin** vaikuttavat näin:

- _suurentaa_ **IC**-arvoa - imeytyvien hiilihydraattien määrä 5 minuutin välein kasvaa, joten koko imeytymisaika lyhenee;

- _suurentaa_ **ISF**-arvoa - imeytyvien hiilihydraattien määrä 5 minuutin välein pienenee, joten koko imeytymisaika pitenee; ja

- _muuta_ **Profiilin prosenttiosuus** -arvoa - molemmat arvot kasvavat tai pienenevät, joten imeytymisaika ei muutu.

Jos esimerkiksi käyttäjän **profiilin** **ISF** on 100 ja **I:C** on 5, käyttäjän hiilihydraattiherkkyyskerroin on 20. Aina kun käyttäjän **verensokeri** nousee 20 mg/dL, **AAPS** laskee 1 g hiilihydraatteja imeytyneeksi. Positiivinen **IOB** vaikuttaa myös **COB**-laskentaan. Jos siis **AAPS** ennustaa käyttäjän **verensokerin** laskevan 20 mg/dL **IOB**:n vuoksi, mutta se pysyykin tasaisena, **AAPS** laskee myös 1 g hiilihydraatteja imeytyneeksi.

Hiilihydraatit imeytyvät myös alla kuvatuilla tavoilla sen mukaan, mikä herkkyysalgoritmi käyttäjän **AAPS**:ssä on valittu.

(cob-calculation-oref1)=
## Hiilihydraattiherkkyys - Oref1

Imeytymättömät hiilihydraatit poistetaan laskennasta määritetyn ajan jälkeen:

![Oref1](../images/cob_oref0_orange_II.png)

![COB-kuvaaja ja Oref1-katkaisu](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta - **AAPS** 4:ssä kuvaajat näyttävät hieman erilaisilta, mutta **COB**-kuvaaja näyttää samat tiedot.
```

Kun käytössä on Oref1, **AAPS** vähentää COB:stä 5 minuutin välein vähintään [min_5m_carbimpact](#Preferences-min_5m_carbimpact)-arvon verran. Aterian COB on siis nollassa viimeistään tämän ajan kuluttua: hiilihydraatit × hiilihydraattiherkkyyskerroin ÷ min_5m_carbimpact × 5 minuuttia.

Jos esimerkiksi hiilihydraatteja on 15 g, hiilihydraattiherkkyyskerroin on 6,4 mg/dL grammaa kohden ja min_5m_carbimpact on 8, COB on nollassa viimeistään 15 × 6,4 ÷ 8 × 5 = 60 minuutin kuluttua. Jos ateria imeytyy tätä hitaammin, COB näyttää arvoa 0 ennen kuin kaikki hiilihydraatit ovat imeytyneet.

## Hiilihydraattiherkkyys - WeightedAverage

Imeytyminen lasketaan niin, että COB = 0 määritetyn ajan jälkeen:

![AAPS, WeightedAverage](../images/cob_aaps2_orange_II.png)

Kun käytössä on Sensitivity AAPS tai Sensitivity WeightedAverage, hiilihydraattien vähimmäisimeytyminen ei ole kiinteä arvo. **AAPS** jakaa kunkin aterian hiilihydraatit asetuksella **Imeytymisen enimmäisaika**. Jos esimerkiksi hiilihydraatteja on 15 g ja **Imeytymisen enimmäisaika** on 6 tuntia, hiilihydraatit vähenevät vähintään 2,5 g tunnissa.

Jos **verensokerin** poikkeamista lasketun arvon sijaan käytetään hiilihydraattien vähimmäisimeytymistä (min_5m_carbimpact), **COB**-kuvaajaan ilmestyy oranssi piste.

(CobCalculation-detection-of-wrong-cob-values)=
## Väärien COB-arvojen tunnistaminen

**AAPS** varoittaa käyttäjää, jos hän on antamassa bolusta edellisen aterian **COB**-arvon ollessa voimassa ja algoritmi tunnistaa nykyisen **COB**-laskelman virheelliseksi. Tällöin käyttäjä saa boluslaskurin käytön jälkeen vahvistusnäytölle lisävihjeen.

### Miten AAPS tunnistaa väärät COB-arvot?

Tavallisesti __AAPS__ tunnistaa hiilihydraattien imeytymisen **verensokerin** poikkeamista. Jos käyttäjä on syöttänyt hiilihydraatteja, mutta **AAPS** ei pysty tunnistamaan niiden arvioitua imeytymistä **verensokerin** poikkeamista, se laskee imeytymisen sen sijaan [min_5m_carbimpact](#Preferences-min_5m_carbimpact)-menetelmällä (ns. ”fallback”, varamenetelmä). Koska tämä menetelmä laskee vain hiilihydraattien vähimmäisimeytymisen ottamatta huomioon **verensokerin** poikkeamia, se voi johtaa vääriin COB-arvoihin.

![Vihje väärästä COB-arvosta](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Yllä olevassa kuvakaappauksessa hiilihydraattien imeytyminen laskettiin 66 %:ssa ajasta min_5m_carbimpact-arvolla eikä poikkeamista tunnistetulla arvolla. Tämä tarkoittaa, että käyttäjällä on ehkä ollut vähemmän aktiivisia hiilihydraatteja (**COB**) kuin algoritmi laski.

### Miten toimia tämän varoituksen kanssa?

- Harkitse hoidon perumista - paina ”Peruuta” äläkä OK.
- Laske tuleva ateriasi uudelleen boluslaskurilla niin, että **COB** ei ole valittuna.
- Jos tarvitset korjausboluksen, syötä se käsin.
- Varo yliannostusta ja insuliinin kasautumista!


(cob-calculation-why-not-detected)=
### Miksi algoritmi ei tunnista COB-arvoa oikein?

Syitä voivat olla:
- Käyttäjä on ehkä arvioinut hiilihydraatit liian suuriksi syöttäessään ne.
- Aktiivisuus tai liikunta edellisen aterian jälkeen.
- I:C-suhdetta on säädettävä.
- Ateria imeytyy hitaammin kuin hiilihydraattien vähimmäisimeytyminen (katso [Hiilihydraattiherkkyys - Oref1](#cob-calculation-oref1)).
- Asetuksen [min_5m_carbimpact](#Preferences-min_5m_carbimpact) arvo on väärä (oletus on 8, käytössä vain, kun lisäosa on **Sensitivity Oref1**).


## Syötettyjen hiilihydraattien korjaaminen käsin

Jos hiilihydraatit on arvioitu liian suuriksi tai liian pieniksi, tämän voi korjata **Hoitohistoria** -näkymässä [tässä](#screens-bolus-carbs) kuvatulla tavalla.


## Hiilihydraattien korjaus - hiilihydraattimerkinnän poistaminen Hoidot-näkymästä


**Hoitohistoria** -näkymässä virheellisen hiilihydraattimerkinnän voi korjata poistamalla sen. Syynä voi olla, että käyttäjä arvioi syötetyt hiilihydraatit liian suuriksi tai liian pieniksi:

![Hiilihydraattimerkinnän poistaminen Hoitohistoria-näkymässä](../images/treatments_history_delete_carbs.png)

1. Tarkista ja muista nykyiset **COB**- ja **IOB**-arvot **AAPS**:n päänäkymässä.
2. Avaa **Hoitohistoria** (sivuvalikko → *Hoitohistoria*), välilehti **Hiilihydraatit ja bolus**. Pumpusta riippuen hiilihydraatit voivat näkyä samalla rivillä insuliinin kanssa tai erillisenä merkintänä (esim. Dana RS:llä).
3. **Paina pitkään** virheellistä hiilihydraattimerkintää - luettelo siirtyy **valintatilaan**, jossa jokaisella rivillä on valintaruutu, ja merkintä on valittuna (merkitty yllä numerolla **1**). Valitse myös muut merkinnät, jotka haluat poistaa.
4. Napauta yläpalkin **🗑 Poista** -kuvaketta (merkitty numerolla **2**) ja vahvista - vahvistusikkunassa näkyy tarkalleen, mitä poistetaan.
5. Varmista, että hiilihydraatit on poistettu, tarkistamalla **COB** uudelleen **AAPS**:n päänäkymästä.
6. Tee sama **IOB**:lle, jos samalla rivillä on sekä hiilihydraatit että insuliini.
7. Jos hiilihydraatteja ei poisteta tarkoitetulla tavalla ja niitä lisätään tässä osiossa kuvatulla tavalla, **COB**-arvo on liian suuri, ja **AAPS** voi annostella liikaa insuliinia.
8. Syötä oikea hiilihydraattimäärä **Hiilihydraatit**-valintaikkunassa (**Hoidot** → **Hiilihydraatit**) ja aseta oikea tapahtuma-aika.
9. Jos samalla rivillä oli sekä hiilihydraatit että insuliini, syötä myös insuliinimäärä uudelleen. Muista asettaa oikea tapahtuma-aika ja tarkistaa **IOB** päänäkymästä, kun olet vahvistanut uuden merkinnän.

