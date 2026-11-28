(Extended-Carbs-extended-carbs-ecarbs)=
# Extended carbs / "eCarbs"

## What are eCarbs and when are they useful?

With a regular pump therapy, extended boluses are a good way to deal with fatty or otherwise slowly-absorbed meals which increase blood glucose longer than the insulin is in effect. In a loop context, however, extended boluses don't make as much sense (and pose technical difficulties), since they're basically a fixed high temporary basal rate, which goes against how the loop works, which is adjusting the basal rate dynamically. For details see [extended bolus](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment) below.

The need to deal with such meals still exists though. Which is why AAPS supports so called extended carbs or eCarbs.

eCarbs are carbs that are split up over several hours. For standard meals with more carbohydrates than fat/protein, entering the carbs up front (and reducing the initial bolus if needed) is usually sufficient to prevent too-early insulin delivery.  But for slower-absorbing meals where full carb entry up front results in too much IOB from SMB, eCarbs can be used to more accurately simulate how the carbs (and any carb equivalents you enter for other macronutrients) are absorbed and influence the blood glucose. With this information, the loop can administer SMBs more gradually to deal with those carbs, which can be seen as a dynamic extended bolus (this should also work without SMBs, but is probably less effective).

**Note:** eCarbs aren't limited to fatty / protein heavy meals: they can also be used to help in any situation where there are influences that increase the blood sugar, e.g. other medication like corticosteroids.

## Mechanics of using eCarbs

Syötä eCarbs avaamalla **Hiilihydraatit**-valintaikkuna (**Hoidot** → **Hiilihydraatit**), syötä hiilihydraattien kokonaismäärä, aseta **Kesto** ja siirrä halutessasi alkua asetuksella **Hiilihydraattien aika** (*alla olevat luvut ovat vain esimerkkejä; sinun on kokeiltava omia arvojasi, jotta saat tilanteisiisi sopivan glukoosivasteen*):

![Enter carbs](../images/eCarbs_Dialog.png)

eCarbs päänäkymässä: **COB**-kentän sulkeissa oleva luku näyttää vielä tulossa olevat hiilihydraatit, ja **COB**-kuvaaja näyttää jokaisen tulevan eCarbs-merkinnän oranssina merkkinä. Jos **COB**-kuvaajaa ei näy, lisää se kuvaajien alla olevalla painikkeella **Lisää kuvaaja** (katso [AAPS:n näkymät](../DailyLifeWithAaps/AapsScreens.md)).

![eCarbs in the COB field and on the COB graph](../images/eCarbs_Graph.png)

(AapsScreens-carbs-type)=
## Hiilihydraattien tyyppi boluslaskurissa: Leipä, Kakku tai Pizza

[Boluslaskuri](#aaps-screens-bolus-wizard)-näkymässä **Hiilihydraatit**-kentän alla olevilla kolmella painikkeella valitset, kuinka nopeasti ateriasi imeytyy. Pick one before you confirm. Depending on the type, **AAPS** takes a part of the carbs you typed as normal carbs, and adds [extended carbs ("eCarbs")](#Extended-Carbs-extended-carbs-ecarbs) later for slow, rich meals. Press the **(i)** icon next to the buttons to see the typical foods for the selected type and what it does to your carbs.

| Type               | Typical foods (examples from the app)                                                                | Carbs now, used for the bolus | eCarbs added                                         |
| ------------------ | ---------------------------------------------------------------------------------------------------- | ----------------------------- | ---------------------------------------------------- |
| **Leipä** (oletus) | Bread, savory pastries, yogurt, fruit, potatoes, rice, oatmeal, vegetables                           | 100 %                         | None                                                 |
| **Cake**           | Dumplings, pasta, Asian dishes rich in carbs and fats, sweet and yeast pastries, cereals, honey, jam | 90 %                          | 20 %, starting 60 minutes later, spread over 2 hours |
| **Pizza**          | Lasagna, pizza, hamburgers, fries, baked potatoes, chips                                             | 80 %                          | 35 %, starting 60 minutes later, spread over 3 hours |

**Example**: you type 100 g and choose **Pizza**. The bolus is calculated for 80 g, recorded now. 35 g of eCarbs start 1 hour later and are spread over 3 hours.

Good to know:
* Tämä ei ole pelkkä jako: **Kakku**- ja **Pizza**-tyypeillä kirjattujen hiilihydraattien summa on **enemmän kuin syötit** (110 % ja 115 %). The extra is only in the eCarbs.
* The bolus only covers the carbs taken now. **AAPS** does not bolus up front for the eCarbs: the loop takes them into account once they start, like any other [eCarbs](#Extended-Carbs-extended-carbs-ecarbs).
* Jos asetat **Hiilihydraattien aika** -ajan, eCarbs alkavat 60 minuuttia sen jälkeen.
* The confirmation dialog shows the eCarbs on their own line, _e.g._ "eCarbs 35g / 3h (+60min)".
* Grams are rounded down to whole numbers.
* The percentages, delays and durations are fixed; they can't be changed in the settings.
* Valintaa ei muisteta: boluslaskuri avautuu joka kerta valinnalla **Leipä**.

______________________________________________________________________

A way to handle fat and protein with that feature is described here: [https://adriansloop.blogspot.com/2018/04/page-margin-0.html](https://adriansloop.blogspot.com/2018/04/page-margin-0.html)

______________________________________________________________________

## Recommended setup, example scenario, and important notes

Suositeltu asetus on käyttää OpenAPS SMB -algoritmilisäosaa niin, että SMB:t ovat käytössä ja myös asetus *Ota SMB käyttöön COB:n aikana* on päällä.

Esimerkiksi pizzan kanssa voit antaa (osittaisen) boluksen heti *boluslaskurilla* ja syöttää sitten loput hiilihydraatit *Hiilihydraatit*-valintaikkunassa 4–6 tunnin kestolla niin, että ne alkavat 1 tai 2 tunnin kuluttua.

Nopeampaa aloitusta varten *Boluslaskuri* voi lisätä eCarbs puolestasi: valitse **Hiilihydraatit**-kentän alta [hiilihydraattien tyypiksi](#AapsScreens-carbs-type) **Kakku** tai **Pizza** (katso yllä). Määrät ja ajoitus ovat kiinteitä, joten käytä sen sijaan *Hiilihydraatit*-valintaikkunaa, jos haluat muita arvoja.

**Important notes:** You'll need to try out and see which concrete values work for you of course. Voit myös varovasti säätää asetusta *Basaalin enimmäisminuutit SMB:n rajoittamiseen*, jotta algoritmi toimii aggressiivisemmin tai varovaisemmin. With low carb, high fat/protein meals it may be enough to only use eCarbs without manual boluses (see the blog post above). When eCarbs are generated, a Careportal note is also created to document all inputs, to make it easier to iterate and improve inputs.

(extended-bolus-and-why-they-wont-work-in-closed-loop-environment)=
## Extended boluses and why they don't work in a closed-loop environment

As mentioned above extended or multiwave boluses do not really work in a closed loop environment. [See below](#why-extended-boluses-won-t-work-in-a-closed-loop-environment) for details

(Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)=
### Extended bolus and switch to open loop - Dana and Insight pump only

Some people were asking for an option to use extended bolus in AAPS anyway as they wanted to treat special foods the way they are used to.

Siksi **AAPS** tarjoaa jatketun boluksen Dana- ja Insight-pumppujen käyttäjille: avaa **Hallinta** ja valitse **Jatkettu bolus**.

**AAPS** first warns you that the closed loop will be stopped while the extended bolus runs. Tap **OK** to continue:

![Warning: extended bolus stops closed loop mode](../images/extended_bolus_stops_loop.png)

Syötä **Insuliini**-määrä ja **Kesto**, napauta sitten alareunan vahvistuspainiketta ja **OK**:

![Extended bolus dialog with 2 U over 60 minutes](../images/extended_bolus_dialog.png)

On the Insight pump, the extended bolus is *not available* if [TBR emulation](#Accu-Chek-Insight-Pump-settings-in-aaps) is used.

Jatketun boluksen aikana loop toimii **Open Loop** -tilassa (päänäkymän loop-kuvake muuttuu), ja closed loop kytketään automaattisesti takaisin päälle, kun jatkettu bolus päättyy:

![Open Loop -kuvake päänäkymässä jatketun boluksen aikana](../images/extended_bolus_main_screen.png)

**Hallinta**-valikossa näkyy **Peruuta**-painike, jossa on annosnopeus ja kulunut / kokonaisaika (esimerkiksi **Cancel 2.00 U/h 1/60'**). Tap it to stop the extended bolus early:

![Cancel button of a running extended bolus in the Manage menu](../images/extended_bolus_running_manage.png)

(why-extended-boluses-won-t-work-in-a-closed-loop-environment)=
### Why extended boluses won't work in a closed loop environment

1. The loop determines that now 1.55U/h is to be delivered. Whether this is delivered as an extended bolus or TBR does not matter to the algorithm. In fact, some of the pumps use the extended bolus. What should happen then? Most pump drivers then stop the extended bolus -> You didn't even need to start it.

2. If you had the extended bolus as input, what should happen in the model?

   1. Should it be considered neutral together with the BR and looped on it? Then the loop should also be able to reduce the bolus if, for example, you get too low and all the "neutral" insulin is taken away?
   2. Should the extended bolus simply be added? So the loop should simply be allowed to continue? Even in the worst hypo? I don't think this is so good: A hypo is foreseen but it must not be prevented?

3. The IOB that the extended bolus builds up materializes after 5 minutes at the next run. Accordingly, the loop would give less basal. So not much changes... except that the possibility of hypo avoidance is taken.
