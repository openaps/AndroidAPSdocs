(food)=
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

```{admonition} Deleting is undoable
:class: note
Kun poistat ruoan, näkyviin tulee **“Ruoka poistettu”** -ilmoitus ja **Kumoa**-toiminto, joten vahingossa tehdyn poiston voi helposti perua.
```

---

## Ruoan käyttäminen bolukseen

Jokaisella ruokarivillä on **laskuri**-painike. Kun napautat sitä, **boluslaskuri** avautuu niin, että ruoan **hiilihydraatit** on jo täytetty ja ruoan **nimi** on lisätty hoidon muistiinpanoksi. Voit siis vahvistaa ja annostella kirjoittamatta hiilihydraatteja uudelleen.

```{admonition} The carbs value is used as-is
:class: note
Ruoalle tallennettu **hiilihydraattimäärä** siirtyy suoraan boluslaskuriin — **AAPS** ei kerro sitä annoksella eikä sillä, kuinka paljon söit. Jos määrä on eri, korjaa hiilihydraatit boluslaskurissa ennen vahvistamista. (Boluslaskurissa tai Hiilihydraatit-valintaikkunassa ei ole ruoan valintaa *sisällä*; aloitat tässä ruokariviltä.)
```

---

## Mistä ruoat tulevat (Nightscout-synkronointi)

Ruokatietokanta jaetaan **Nightscoutin** kautta, mutta **vain yhteen suuntaan**:

- **Lataus:** **AAPS** **lukee** ruoat Nightscout-sivustosi **ruokatietokannasta** ja pitää paikallisen luettelon synkronoituna sen kanssa. Tämä tapahtuu osana NSClient-synkronointia, joten myös yhdistetyllä **client- tai seuraajalaitteella** on lopulta samat ruoat.
- **Lähetys:** **AAPS** **ei** lähetä ruokia **Nightscoutiin** — NSClient ei tue ruokamerkintöjen lähettämistä. Ruoat, jotka luot tai joita muokkaat **AAPS:ssä**, jäävät siksi **siihen laitteeseen**, eivätkä ne siirry Nightscoutiin tai muihin laitteisiisi.

```{admonition} Maintain your shared list in Nightscout
:class: important
Koska ruoat vain **ladataan**, saman ruokaluettelon voi jakaa puhelimen, seuraaja- tai [client](../RemoteFeatures/ClientMasterControl.md)-laitteen ja muun järjestelmäsi kesken ylläpitämällä sitä **Nightscoutissa** (sen sisäänrakennetulla ruokaeditorilla). **AAPS** hakee nämä merkinnät itselleen. Pelkästään **AAPS:ssä** lisätty ruoka on vain siinä laitteessa — ja se myös säilyy: lataus tunnistaa Nightscout-merkinnät niiden Nightscout-tunnisteen perusteella, joten se lisää ja päivittää niitä, mutta ei koskaan korvaa tai poista paikallisesti luomaasi ruokaa (ruoka poistetaan vain, kun sen Nightscout-kopio poistetaan Nightscoutissa).

Huomaa, että ruokatietokanta **ei** myöskään kulje master ↔ client -ohjauksen allekirjoitetun ohjauskanavan kautta — se siirtyy pelkästään Nightscout-tietona.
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
     Sync facts code-verified: download via LoadFoodsWorker.getFoods(); upload disabled
     (DataSyncSelectorV3 processChangedFoods() commented out — "NSCv3 doesn't support food update").
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
