(food)=

(food-your-food-database)=
# Ruokatietokanta

**Ruoka**-tietokanta on henkilökohtainen luettelosi tallennetuista ruoista. Jokaiseen merkintään tallennetaan ruoan **hiilihydraatit** (ja halutessasi sen rasva, proteiini, energia ja luokka). Näin voit pitää usein syömäsi ruoat yhdessä paikassa ja aloittaa boluksen tallennetusta ruoasta niin, että sen hiilihydraatit on jo täytetty valmiiksi.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Ruokatietokannan avaaminen

Avaa **Hallinta**-näkymä (alareunan navigointi) ja valitse **Ruoka** (*“Hallitse ruokatietokannan merkintöjä”*). **AAPS** v4:ssä Ruoka **ei ole enää lisäosa** — mitään ei tarvitse ottaa käyttöön. Se on erillinen näkymä, johon pääset [Hallinta-paneelista](#v4changes-manage).

---

## Ruokaluettelo

Ruokasi näytetään vieritettävänä luettelona. Jokaisella rivillä näkyy ruoan **nimi**, sen **annos / yksikkö / luokka** ja sen **hiilihydraatit**:

![Ruokatietokannan luettelo, haku ja lisäyspainike](../images/v4/Food/food_list.png)

- **🔍 Hae** (ylhäällä) — suodata luetteloa **nimen** mukaan (isot ja pienet kirjaimet eivät vaikuta).
- **Luokkasuodatin** — valintanappien (chips) avulla voit rajata luettelon yhteen **luokkaan**. Kun luokka on valittu, sille tulee näkyviin **alaluokkien** valintanapit. (Poista valinta napauttamalla valittua valintanappia uudelleen.)
- **➕** (oikeassa alakulmassa) — lisää uusi ruoka (katso alla).
- Napauta riviä **muokataksesi** ruokaa.

Jos luettelossa (tai nykyisessä suodatuksessa) ei ole merkintöjä, näkymässä lukee **Ei tietoja**.

---

## Ruoan lisääminen ja muokkaaminen

Lisää ruoka napauttamalla **➕**, tai muokkaa ruokaa napauttamalla olemassa olevaa riviä. Editori avautuu alhaalta nousevana paneelina (**Lisää ruoka** / **Muokkaa ruokaa**):

![Ruokaeditori — nimi, luokka, annos, hiilihydraatit ja ravintoarvot](../images/v4/Food/food_editor.png)

Kentät ovat:

- **Nimi** — pakollinen (et voi tallentaa ilman sitä).
- **Luokka** ja **Alaluokka** — valinnaisia, käytetään ruokien ryhmittelyyn ja suodattamiseen.
- **Annos** ja **Yksikkö** — tavallinen annoskoko. **Yksikkö** on oletuksena **g**.
- **Hiilihydraatit (g)** — ruoan hiilihydraattimäärä.
- **Rasva (g)**, **Proteiini (g)**, **Energia (kJ)** — valinnaisia ravintoarvoja.

Tallenna napauttamalla **Tallenna** tai hylkää napauttamalla **Peruuta**. Kun muokkaat olemassa olevaa ruokaa, editorissa on myös **Poista**-painike.

{bdg-info}`AAPS 4.0.2+` **AAPS** pyytää vahvistuksen ennen kuin se poistaa ruoan. Poistoa ei voi perua. (**AAPS** 4.0.1 ja vanhemmat poistavat ruoan heti ja näyttävät **Kumoa**-toiminnon.)

---

## Ruoan käyttäminen bolukseen

Jokaisella ruokarivillä on **laskuri**-painike. Kun napautat sitä, **boluslaskuri** avautuu niin, että ruoan **hiilihydraatit** on jo täytetty ja ruoan **nimi** on lisätty hoidon muistiinpanoksi. Voit siis vahvistaa ja annostella kirjoittamatta hiilihydraatteja uudelleen.

```{admonition} The carbs value is used as-is
:class: note
Ruoalle tallennettu **hiilihydraattimäärä** siirtyy suoraan boluslaskuriin — **AAPS** ei kerro sitä annoksella eikä sillä, kuinka paljon söit. Jos määrä on eri, korjaa hiilihydraatit boluslaskurissa ennen vahvistamista. (Boluslaskurissa tai Hiilihydraatit-valintaikkunassa ei ole ruoan valintaa *sisällä*; aloitat tässä ruokariviltä.)
```

---

## Mistä ruoat tulevat (Nightscout-synkronointi)

{bdg-info}`AAPS 4.0.2+`

Ruokaluettelo jaetaan **Nightscoutin** kautta **molempiin suuntiin**:

- **Nightscoutista:** Nightscoutissa lisätty tai muutettu ruoka tulee **AAPS**:ään itsestään. **Täyttä synkronointia** ei tarvita.
- **Nightscoutiin:** pääpuhelin lähettää ruoat, jotka lisäät, muutat tai poistat **AAPS**:ssä. Se on ainoa puhelin, joka kirjoittaa ruokia Nightscoutiin.
- **Pariksi yhdistetyssä AAPSClientissa:** client, jonka rooli on **Omainen** tai korkeampi, muuttaa ruokia pääpuhelimen kautta. Jos clientia ei ole yhdistetty pariksi, se ei saa yhteyttä pääpuhelimeen tai sillä on alempi rooli, sen ruokaluettelo on vain luku -tilassa ja näyttö kertoo syyn. Voit silti hakea luettelosta ja käyttää laskuri-painiketta.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Ruoka, jonka poistat Nightscoutissa, voi jäädä pääpuhelimeen. Poista se **AAPS**:ssä, niin se poistuu myös Nightscoutista.
```

Tähän tarvitaan Nightscout **15.0.9** tai uudempi, katso [Ruoka jaetaan Nightscoutin kautta](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Ruokaluettelo tulee Nightscoutista vain toiminnolla **Täysi synkronointi**. Ruoat, jotka lisäät tai muutat **AAPS**:ssä, jäävät siihen puhelimeen. Jos haluat saman luettelon kaikkiin puhelimiisi, muokkaa sitä Nightscoutin ruokaeditorissa.
```

---

## Ei kellossa

Ruokatietokanta on **puhelimen** ominaisuus — **Wear OS -kellossa** ei ole ruokaselainta, ruutua eikä valikkoa.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - food_list.png    (Manage → Food: list row, search, add button)
       - food_editor.png  ("Add Food" editor: name/category/subcategory/portion/unit/carbs/fat/protein/energy)
     No food was created or deleted (the editor was cancelled).
     Sync facts checked in the code of AAPS 4.0.2: LoadFoodsRunner (download), DataSyncSelectorV3 (upload),
     FoodManagementViewModel (when a client can change food, delete with confirmation).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
