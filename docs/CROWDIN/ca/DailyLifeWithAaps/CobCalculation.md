# Càlcul del COB

## Com calcula AAPS el valor del COB?

Quan l'usuari introdueix carbohidrats com a part d'un àpat o d'una correcció de carbohidrats, **AAPS** els suma als carbohidrats a bord actuals (**COB**). Després **AAPS** calcula l'absorció dels carbohidrats de l'usuari a partir de les desviacions observades en els valors de **glucèmia** de l'usuari. La velocitat d'absorció depèn del factor de sensibilitat als carbohidrats (**CSF**). No és un paràmetre del **perfil** de l'usuari, sinó que **AAPS** el calcula a partir de la configuració de l'**ISF/I:C**, i indica quants mg/dl fa pujar 1 g de carbohidrats la **glucèmia** de l'usuari.

## Factor de sensibilitat als carbohidrats

La fórmula que fa servir **AAPS** és:

- absorbed_carbs = deviation * ic / isf.

L'efecte sobre el **perfil** de l'usuari serà:

- _augmentar_ la **ràtio I:C**: augmenta els carbohidrats absorbits cada 5 minuts i així escurça el temps total d'absorció;

- _augmentar_ l'**ISF**: disminueix els carbohidrats absorbits cada 5 minuts i així allarga el temps total d'absorció; i

- _canviar_ el **percentatge del perfil**: augmenta o disminueix tots dos valors, i per tant no afecta el temps d'absorció dels carbohidrats.

Per exemple, si l'**ISF** del **perfil** de l'usuari és 100 i la **ràtio I:C** és 5, el factor de sensibilitat als carbohidrats de l'usuari seria 20. Per cada 20 mg/dl que puja la **glucèmia** de l'usuari, **AAPS** calcula 1 g de carbohidrats absorbit. Un **IOB** positiu també afecta el càlcul del **COB**. Per tant, si **AAPS** preveu que la **glucèmia** de l'usuari baixarà 20 mg/dl a causa de l'**IOB** i en canvi es queda estable, **AAPS** també calcularà 1 g de carbohidrats absorbit.

Els carbohidrats també s'absorbeixen segons els mètodes descrits a continuació, depenent de l'algoritme de sensibilitat que l'usuari hagi triat a **AAPS**.

(cob-calculation-oref1)=
## Sensibilitat als carbohidrats - Oref1

Els carbohidrats no absorbits s'eliminen després d'un temps determinat:

![Oref1](../images/cob_oref0_orange_II.png)

![Gràfic del COB amb el tall d'Oref1](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
La captura de pantalla de dalt és d'una versió anterior d'**AAPS**: a **AAPS** 4 els gràfics es veuen una mica diferents, però el gràfic del **COB** mostra la mateixa informació.
```

Amb Oref1, **AAPS** treu del COB com a mínim el [min_5m_carbimpact](#Preferences-min_5m_carbimpact) cada 5 minuts. Per tant, el COB d'un àpat arriba a zero, com a molt tard, després de: carbohidrats × factor de sensibilitat als carbohidrats ÷ min_5m_carbimpact × 5 minuts.

Per exemple, amb 15 g de carbohidrats, un factor de sensibilitat als carbohidrats de 6,4 mg/dl per gram i un min_5m_carbimpact de 8, el COB arriba a zero després de 15 × 6,4 ÷ 8 × 5 = 60 minuts com a molt tard. Si l'àpat s'absorbeix més lentament que això, el COB mostra 0 abans que s'hagin absorbit tots els carbohidrats.

## Sensibilitat als carbohidrats - WeightedAverage (mitjana ponderada)

L'absorció es calcula de manera que el COB sigui 0 després d'un temps determinat:

![AAPS, WeightedAverage](../images/cob_aaps2_orange_II.png)

Amb «Sensibilitat AAPS» i «Sensibilitat: mitjana ponderada», l'absorció mínima de carbohidrats no és un valor fix. **AAPS** divideix els carbohidrats de cada àpat pel **Temps màxim d'absorció**. Per exemple, 15 g de carbohidrats amb un **Temps màxim d'absorció** de 6 hores disminueixen com a mínim 2,5 g per hora.

Si es fa servir l'absorció mínima de carbohidrats (min_5m_carbimpact) en lloc del valor calculat a partir de les desviacions de la **glucèmia**, apareix un punt taronja al gràfic del **COB**.

(CobCalculation-detection-of-wrong-cob-values)=
## Detecció de valors de COB incorrectes

**AAPS** avisarà l'usuari si està a punt de fer un bolus amb **COB** d'un àpat anterior quan l'algoritme detecti que el càlcul actual del **COB** és incorrecte. En aquest cas, l'usuari veurà un avís addicional a la pantalla de confirmació després de fer servir la calculadora de bolus.

### Com detecta AAPS els valors de COB incorrectes?

Normalment __AAPS__ detecta l'absorció de carbohidrats a partir de les desviacions de la **glucèmia**. Si l'usuari ha introduït carbohidrats però **AAPS** no pot detectar-ne l'absorció estimada a partir de les desviacions de la **glucèmia**, farà servir el mètode [min_5m_carbimpact](#Preferences-min_5m_carbimpact) per calcular l'absorció (l'anomenat «fallback», mètode de reserva). Com que aquest mètode només calcula l'absorció mínima de carbohidrats sense tenir en compte les desviacions de la **glucèmia**, pot donar valors de COB incorrectes.

![Avís de valor de COB incorrecte](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

A la captura de pantalla de dalt, el 66% del temps l'absorció de carbohidrats es va calcular amb min_5m_carbimpact en lloc del valor detectat a partir de les desviacions. Això indica que potser l'usuari tenia menys **COB** del que ha calculat l'algoritme.

### Què cal fer amb aquest avís?

- Penseu a cancel·lar el tractament: premeu «Cancel·lar» en lloc d'OK.
- Torneu a calcular el proper àpat amb la calculadora de bolus sense marcar el **COB**.
- Si necessiteu un bolus de correcció, introduïu-lo manualment.
- Aneu amb compte de no fer una sobredosi ni acumular insulina!


(cob-calculation-why-not-detected)=
### Per què l'algoritme no detecta bé el COB?

Això pot ser perquè:
- Potser l'usuari va sobreestimar els carbohidrats quan els va introduir.
- Activitat o esport després de l'àpat anterior.
- Cal ajustar la ràtio I:C.
- L'àpat s'absorbeix més lentament que l'absorció mínima de carbohidrats (vegeu [Sensibilitat als carbohidrats - Oref1](#cob-calculation-oref1)).
- El valor de [min_5m_carbimpact](#Preferences-min_5m_carbimpact) és incorrecte (per defecte és 8, i només s'utilitza amb **Sensibilitat Oref1**).


## Correcció manual dels carbohidrats introduïts

Si els carbohidrats s'han sobreestimat o subestimat, es pot corregir a la pantalla **Historial de tractaments**, com s'explica [aquí](#screens-bolus-carbs).


## Correcció de carbohidrats: com eliminar una entrada de carbohidrats dels tractaments


La pantalla **Historial de tractaments** permet corregir una entrada de carbohidrats errònia eliminant-la. Això pot ser perquè l'usuari va sobreestimar o subestimar els carbohidrats introduïts:

![Eliminar una entrada de carbohidrats de l'historial de tractaments](../images/treatments_history_delete_carbs.png)

1. Comproveu i recordeu el **COB** i l'**IOB** actuals a la pantalla principal d'**AAPS**.
2. Obriu **Historial de tractaments** (menú lateral → *Historial de tractaments*), pestanya **Carbohidrats i bolus**. Segons la bomba, els carbohidrats poden aparèixer junt amb la insulina en una sola línia o com a entrada separada (p. ex. amb la Dana RS).
3. **Mantingueu premuda** l'entrada de carbohidrats errònia: la llista passa al **mode de selecció** amb una casella a cada línia, i l'entrada queda marcada (marca **1** de dalt). Marqueu també qualsevol altra entrada que vulgueu eliminar.
4. Premeu la icona **🗑 Eliminar** a la barra superior (marca **2**) i confirmeu: el diàleg de confirmació mostra exactament què s'eliminarà.
5. Comproveu que els carbohidrats s'han eliminat bé mirant de nou el **COB** a la pantalla principal d'**AAPS**.
6. Feu el mateix amb l'**IOB** si hi ha una sola línia amb carbohidrats i insulina.
7. Si no s'eliminen els carbohidrats com cal i s'afegeixen carbohidrats nous com s'explica en aquesta secció, el valor del **COB** serà massa alt i això podria fer que **AAPS** lliuri massa insulina.
8. Introduïu la quantitat correcta de carbohidrats amb el diàleg **Carbs** (**Tractaments** → **Carbs**) i poseu l'hora correcta de l'esdeveniment.
9. Si hi havia una sola línia amb carbohidrats i insulina, l'usuari també ha de tornar a afegir la quantitat d'insulina. Assegureu-vos de posar l'hora correcta de l'esdeveniment i comproveu l'**IOB** a la pantalla principal després de confirmar la nova entrada.

