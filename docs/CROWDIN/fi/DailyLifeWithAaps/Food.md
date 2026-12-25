(food)= (food-your-food-database)=
# Food database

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

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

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

The food list is shared through **Nightscout**, in **both directions**:

- **From Nightscout:** a food that is added or changed in Nightscout comes to **AAPS** by itself. You do not need a **Full sync**.
- **To Nightscout:** the main phone uploads the foods that you add, change or delete in **AAPS**. It is the only phone that writes food to Nightscout.
- **On a paired AAPSClient:** a client with the role **Caregiver** or higher changes food through the main phone. If the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only and the screen shows the reason. You can still search the list and use the calculator button.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
A food that you delete in Nightscout can stay on the main phone. Delete it in **AAPS**, then it is also removed from Nightscout.
```

This needs Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
The food list comes from Nightscout only with a **Full sync**. Foods that you add or change in **AAPS** stay on that phone. To share one list between your phones, edit it in the Nightscout food editor.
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
