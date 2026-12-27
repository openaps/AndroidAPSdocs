(widgets)=
# Widgeturi pentru ecranul principal al telefonului

**AAPS** oferă widgeturi pe care le puteți adăuga pe ecranul principal al telefonului dumneavoastră. Un widget afișează datele curente fără a deschide aplicația. Apăsați un widget pentru a deschide **AAPS**.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Widgeturi disponibile

Sunt disponibile cinci widgeturi. Acestea sunt listate sub **AAPS** în selectorul de widgeturi Android:

![Widgeturile AAPS în selectorul de widgeturi Android](../images/widgets/widget_picker_aaps.png)

| Widget                                  | Dimensiune implicită | Ce afișează                                                                                                                                                                                                                                                                                            |
| --------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Widget AAPS**                         | 5 × 2                | Blocul de stare de pe ecranul principal: glicemia cu tendința și delta, modul buclei ca pictogramă lângă numele profilului, ținta, sensibilitatea (afișată ca pe ecranul principal), IOB și COB. Textele se micșorează pentru a se potrivi cu mărimea pe care o dați widgetului, în loc să fie tăiate. |
| **Cerc glicemie AAPS**                  | 2 × 2                | Cercul glicemiei de pe ecranul principal: un inel în culoarea glicemiei, arcul tendinței, delta, valoarea glicemiei și timpul scurs de la ultima citire.                                                                                                                                               |
| **AAPS mic**                            | 2 × 2                | Numele profilului, glicemia cu săgeata tendinței, timpul scurs de la ultima citire, delta, IOB și COB.                                                                                                                                                                                                 |
| **AAPS Glicemie + IOB + COB (compact)** | 4 × 1                | Un rând cu glicemia și săgeata tendinței, IOB și COB.                                                                                                                                                                                                                                                  |
| **Grafic glicemie AAPS**                | 3 × 1                | Valoarea glicemiei cu un grafic mic al citirilor recente.                                                                                                                                                                                                                                              |

**Widgetul AAPS**, **cercul glicemiei** și widgetul **mic** pe ecranul principal al telefonului:

![Widgetul AAPS, cercul glicemiei și widgetul mic pe ecranul principal al telefonului](../images/widgets/home_widgets_full_circle_small.png)

Widgetul **compact** și widgetul **grafic glicemie**:

![Widgetul compact și widgetul grafic glicemie pe ecranul principal al telefonului](../images/widgets/home_widgets_compact_graph.png)

Valorile glicemiei folosesc aceleași culori ca în **AAPS**: verde în țintă, galben peste interval, roșu sub interval.

---

## Adăugarea unui widget

Pașii exacți depind de telefonul dumneavoastră și de launcherul acestuia. Pe majoritatea telefoanelor:

1. Apăsați lung o zonă goală a ecranului principal și selectați **Widgets** (Widgeturi).

   ![Selectorul de widgeturi](../images/widgets/widget_picker_list.png)

2. Deschideți **AAPS** în listă și apăsați widgetul dorit.
3. Apăsați **Add** (Adăugare) sau trageți widgetul în locul dorit.

   ![Butonul Add sub widgetul selectat](../images/widgets/widget_picker_add_button.png)

Widgetul este plasat pe ecranul principal. Imediat după adăugare, widgetul este afișat cu mânere: trageți un mâner pentru a-l **redimensiona** sau trageți widgetul pentru a-l muta. Cercul glicemiei poate fi redimensionat la orice dimensiune.

![Un widget abia adăugat, cu mânerele de redimensionare și butonul de setări](../images/widgets/widget_glucose_circle_added.png)

Dacă pagina ecranului principal este plină, telefonul plasează widgetul pe o pagină nouă.

---

## Configurare widget

Apăsați butonul **creion** afișat pe widget imediat după ce l-ați adăugat. Mai târziu, apăsați lung widgetul pentru a readuce mânerele și creionul.

Dialogul **Configurare widget** are două setări:

- **Configurați opacitatea** — cât de opac este fundalul widgetului. O valoare mică lasă fundalul ecranului să se vadă prin widget.
- **Utilizați culoarea neagră** — folosește un fundal negru în loc de cel implicit.

![Configurare widget](../images/widgets/widget_configuration.png)

Fiecare widget are propria configurație.

---

## Bine de știut

- Un widget doar **afișează** date. Nu puteți administra un bolus și nu puteți schimba nimic dintr-un widget.
- Widgetul este actualizat de **AAPS**. Dacă **AAPS** nu rulează sau dacă Android îl restricționează în fundal, widgetul poate afișa date vechi. Verificați timpul scurs de la ultima citire și asigurați-vă că **AAPS** este exclus de la [optimizarea bateriei](#SetupWizard-StoragePermission).
- Cu **AAPSClient**, **AAPSClient2** și **AAPSClient3**, fundalul widgetului este galben, albastru sau verde, astfel încât să puteți distinge aplicațiile. Măriți opacitatea în configurarea widgetului dacă culoarea se vede greu. Vedeți [Despre AAPSClient, AAPSClient2 și AAPSClient3](#remotecontrol-aapsclient-versions).
