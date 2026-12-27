(food)=

(food-your-food-database)=
# Base de dades d'aliments

La base de dades d'**Aliments** és la vostra llista personal d'aliments desats. Cada entrada guarda els **carbohidrats** d'un aliment (i, si voleu, els greixos, les proteïnes, l'energia i una categoria). Així podeu tenir en un sol lloc el que mengeu sovint i iniciar un bolus des d'un aliment desat amb els carbohidrats ja omplerts.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Obrir la base de dades d'aliments

Obriu la pantalla **Gestionar** (navegació inferior) i trieu **Aliments** (*«Gestionar les entrades de la base de dades d'aliments»*). A **AAPS** v4, Aliments **ja no és un plugin**: no cal activar res; és una pantalla independent que s'obre des del [full Gestionar](#v4changes-manage).

---

## La llista d'aliments

Els vostres aliments es mostren en una llista que es pot desplaçar. Cada fila mostra el **nom** de l'aliment, la **porció / unitat / categoria** i els **carbohidrats**:

![La llista de la base de dades d'aliments, amb la cerca i el botó d'afegir](../images/v4/Food/food_list.png)

- **🔍 Cercar** (a dalt): filtra la llista pel **nom** (sense distingir majúscules i minúscules).
- **Filtre de categoria**: unes etiquetes (chips) us permeten limitar la llista a una **categoria**; quan trieu una categoria, apareixen les etiquetes de les **subcategories**. (Toqueu una altra vegada una etiqueta seleccionada per treure-la.)
- **➕** (a baix a la dreta): afegir un aliment nou (vegeu més avall).
- Toqueu una fila per **editar** aquest aliment.

Si la llista (o el filtre actual) no té cap entrada, la pantalla mostra **Sense dades**.

---

## Afegir i editar un aliment

Toqueu **➕** per afegir-ne un, o toqueu una fila existent per editar-la. S'obre un editor en un full inferior (**Afegir aliment** / **Editar aliment**):

![L'editor d'aliments: nom, categoria, porció, carbohidrats i macronutrients](../images/v4/Food/food_editor.png)

Els camps són:

- **Nom**: obligatori (no podeu desar sense nom).
- **Categoria** i **Subcategoria**: opcionals, serveixen per agrupar i filtrar els aliments.
- **Porció** i **Unitat**: la mida habitual d'una ració; la **Unitat** per defecte és **g**.
- **Carbs (g)**: la quantitat de carbohidrats de l'aliment.
- **Greixos (g)**, **Proteïnes (g)**, **Energia (kJ)**: valors nutricionals opcionals.

Toqueu **Desar** per guardar-lo, o **Cancel·lar** per descartar-lo. Quan editeu un aliment existent, l'editor també té un botó **Eliminar**.

{bdg-info}`AAPS 4.0.2+` **AAPS** us demana confirmació abans d'eliminar un aliment. No ho podeu desfer. (**AAPS** 4.0.1 i versions anteriors eliminen l'aliment immediatament i mostren l'acció **Desfer**.)

---

## Fer servir un aliment per a un bolus

Cada fila d'aliment té un botó de **calculadora**. Si el toqueu, s'obre la **Calculadora de bolus** amb els **carbohidrats** de l'aliment ja omplerts i el **nom** de l'aliment afegit com a nota del tractament. Així només cal confirmar i lliurar, sense tornar a escriure els carbohidrats.

```{admonition} The carbs value is used as-is
:class: note
El número de **carbohidrats** desat de l'aliment passa directament a la calculadora: **AAPS** no el multiplica per la porció ni per la quantitat que heu menjat. Si la quantitat és diferent, ajusteu els carbohidrats a la calculadora abans de confirmar. (No hi ha cap selector d'aliments *dins* de la Calculadora de bolus ni del diàleg de carbohidrats; comenceu des de la fila de l'aliment, aquí.)
```

---

## D'on vénen els aliments (sincronització amb Nightscout)

{bdg-info}`AAPS 4.0.2+`

La llista d'aliments es comparteix a través de **Nightscout**, en **les dues direccions**:

- **Des de Nightscout:** un aliment que s'afegeix o es canvia a Nightscout arriba a **AAPS** automàticament. No cal una **Sincronització completa**.
- **Cap a Nightscout:** el telèfon principal envia els aliments que afegiu, canvieu o elimineu a **AAPS**. És l'únic telèfon que escriu aliments a Nightscout.
- **En un AAPSClient emparellat:** un client amb el rol **Cuidador** o superior canvia els aliments a través del telèfon principal. Si el client no està emparellat, no pot contactar amb el telèfon principal o té un rol inferior, la seva llista d'aliments és només de lectura i la pantalla en mostra el motiu. Tot i això, podeu cercar a la llista i fer servir el botó de calculadora.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Un aliment que elimineu a Nightscout pot quedar al telèfon principal. Elimineu-lo a **AAPS** i també s'eliminarà de Nightscout.
```

Això requereix Nightscout **15.0.9** o posterior, vegeu [Els aliments es comparteixen a través de Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
La llista d'aliments només arriba de Nightscout amb una **Sincronització completa**. Els aliments que afegiu o canvieu a **AAPS** es queden en aquell telèfon. Per compartir una sola llista entre els vostres telèfons, editeu-la a l'editor d'aliments de Nightscout.
```

---

## No és al rellotge

La base de dades d'aliments és una funció del **telèfon**: no hi ha cap navegador d'aliments, mosaic ni menú en un **rellotge Wear OS**.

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
