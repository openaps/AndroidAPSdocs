(widgets)=
# Aloitusnäytön widgetit

**AAPS** tarjoaa widgetejä, jotka voit lisätä puhelimesi aloitusnäyttöön. Widget näyttää nykyiset tietosi avaamatta sovellusta. Avaa **AAPS** napauttamalla widgetiä.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Saatavilla olevat widgetit

Saatavilla on viisi widgetiä. Ne löytyvät Androidin widget-valitsimesta **AAPS**:n alta:

![AAPS:n widgetit Androidin widget-valitsimessa](../images/widgets/widget_picker_aaps.png)

| Widget                           | Oletuskoko | Mitä se näyttää                                                                                                                                                                                                                                                 |
| -------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AAPS-widget**                  | 5 × 2      | The [status block](#aaps-screens-profile--target) of the main screen: the profile pill, the BG circle with the running mode drawn around it, IOB and COB as big numbers, and the chips under them. Icons, colours and words are the same as on the main screen. |
| **AAPS-glukoosiympyrä**          | 2 × 2      | The BG circle of the main screen: a ring in the BG colour, the trend, the delta, the BG value and the time since the last reading, with the running mode drawn around the circle.                                                                               |
| **AAPS pieni**                   | 2 × 2      | Profiilin nimi, verensokeri ja trendinuoli, aika viimeisestä lukemasta, delta, IOB ja COB.                                                                                                                                                                      |
| **AAPS VS + IOB + COB (tiivis)** | 4 × 1      | Yksi rivi, jossa on verensokeri ja trendinuoli, IOB ja COB.                                                                                                                                                                                                     |
| **AAPS-VS-kuvaaja**              | 3 × 1      | Verensokeriarvo ja pieni kuvaaja viimeaikaisista lukemista.                                                                                                                                                                                                     |

**AAPS-widget**, **AAPS-glukoosiympyrä** ja **AAPS pieni** -widget aloitusnäytössä:

![AAPS-widget, glukoosiympyrä ja pieni widget aloitusnäytössä](../images/widgets/home_widgets_full_circle_small.png)

**tiivis**-widget ja **AAPS-VS-kuvaaja** -widget:

![Tiivis widget ja VS-kuvaaja-widget aloitusnäytössä](../images/widgets/home_widgets_compact_graph.png)

Verensokeriarvot näytetään samoilla väreillä kuin **AAPS**:ssä: vihreä tavoitealueella, keltainen tavoitealueen yläpuolella, punainen tavoitealueen alapuolella.

---

## Widgetin lisääminen

Tarkat vaiheet riippuvat puhelimestasi ja sen käynnistysohjelmasta (launcher). Useimmissa puhelimissa:

1. Paina pitkään aloitusnäytön tyhjää kohtaa ja valitse **Widgets** (widgetit).

   ![Widget-valitsin](../images/widgets/widget_picker_list.png)

2. Avaa luettelosta **AAPS** ja napauta haluamaasi widgetiä.
3. Paina **Lisää** tai vedä widget haluamaasi kohtaan.

   ![Add-painike valitun widgetin alla](../images/widgets/widget_picker_add_button.png)

Widget sijoitetaan aloitusnäyttöön. Heti lisäämisen jälkeen widgetissä näkyy kahvat: vedä kahvaa **muuttaaksesi widgetin kokoa** tai vedä widgetiä siirtääksesi sitä. Glukoosiympyrä-widgetin voi muuttaa minkä kokoiseksi tahansa.

![Juuri lisätty widget, jossa näkyvät koonmuutoskahvat ja asetuspainike](../images/widgets/widget_glucose_circle_added.png)

Jos aloitusnäytön sivu on täynnä, puhelin sijoittaa widgetin uudelle sivulle.

---

## Widgetin asetukset

Napauta **kynä**-painiketta, joka näkyy widgetissä heti sen lisäämisen jälkeen. Myöhemmin saat kahvat ja kynän takaisin painamalla widgetiä pitkään.

**Widgetin asetukset** -valintaikkunassa on kaksi asetusta:

- **Säädä peittävyys** — kuinka peittävä widgetin tausta on. Pienellä arvolla taustakuva näkyy läpi.
- **Käytä mustaa väriä** — käytä mustaa taustaa oletustaustan sijaan.

![Widgetin asetukset](../images/widgets/widget_configuration.png)

Jokaisella widgetillä on omat asetuksensa.

---

## Hyvä tietää

- Widget vain **näyttää** tietoja. Widgetistä ei voi antaa bolusta eikä muuttaa mitään.
- **AAPS** päivittää widgetin. Jos **AAPS** ei ole käynnissä tai Android rajoittaa sitä taustalla, widget voi näyttää vanhoja tietoja. Tarkista aika viimeisestä lukemasta ja varmista, että **AAPS** on jätetty [akun optimoinnin](#SetupWizard-StoragePermission) ulkopuolelle.
- **AAPSClient**-, **AAPSClient2**- ja **AAPSClient3**-sovelluksissa widgetin tausta on keltainen, sininen tai vihreä, jotta erotat sovellukset toisistaan. Suurenna peittävyyttä widgetin asetuksissa, jos väriä on vaikea nähdä. Katso [Tietoa AAPSClient-, AAPSClient2- ja AAPSClient3-sovelluksista](#remotecontrol-aapsclient-versions).
