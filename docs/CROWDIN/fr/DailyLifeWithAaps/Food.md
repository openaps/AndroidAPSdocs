(food)= (food-your-food-database)=
# Food database

La base de données **Aliments** est votre liste personnelle d'aliments enregistrés. Chaque entrée enregistre les **glucides** d'un aliment (et, si vous le voulez, ses lipides, protéines, énergie et une catégorie). Vous pouvez ainsi garder au même endroit ce que vous mangez souvent, et démarrer un bolus depuis un aliment enregistré avec ses glucides déjà remplis.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Ouvrir la base de données d'aliments

Ouvrez l'écran **Gestion** (navigation en bas) et choisissez **Aliments** (*« Gérer les entrées de la base de données alimentaire »*). Dans **AAPS** v4, Aliments **n'est plus un plugin** — il n'y a rien à activer ; c'est un écran à part, ouvert depuis le [panneau Gestion](#v4changes-manage).

---

## La liste des aliments

Vos aliments sont affichés dans une liste que vous pouvez faire défiler. Chaque ligne affiche le **nom** de l'aliment, sa **portion / unité / catégorie** et ses **glucides** :

![La liste de la base de données d'aliments, avec la recherche et le bouton d'ajout](../images/v4/Food/food_list.png)

- **🔍 Recherche** (en haut) — filtre la liste par **nom** (sans tenir compte des majuscules/minuscules).
- **Filtre par catégorie** — des puces permettent de réduire la liste à une **catégorie** ; quand une catégorie est choisie, des puces de **sous-catégorie** apparaissent pour elle. (Appuyez à nouveau sur une puce sélectionnée pour l'effacer.)
- **➕** (en bas à droite) — ajoute un nouvel aliment (voir ci-dessous).
- Appuyez sur une ligne pour **modifier** cet aliment.

Si la liste (ou le filtre actuel) n'a aucune entrée, l'écran affiche **Aucune donnée**.

---

## Ajouter et modifier un aliment

Appuyez sur **➕** pour ajouter, ou appuyez sur une ligne existante pour la modifier. Un éditeur s'ouvre dans un panneau en bas de l'écran (**Ajouter un aliment** / **Éditer un aliment**) :

![L'éditeur d'aliment — nom, catégorie, portion, glucides et macronutriments](../images/v4/Food/food_editor.png)

Les champs sont :

- **Nom** — obligatoire (vous ne pouvez pas enregistrer sans lui).
- **Catégorie** et **Sous-catégorie** — facultatifs, servent à grouper/filtrer les aliments.
- **Portion** et **Unité** — la taille habituelle d'une portion ; **Unité** vaut **g** par défaut.
- **Glucides (g)** — la quantité de glucides de l'aliment.
- **Lipides (g)**, **Protéines (g)**, **Énergie (kJ)** — valeurs nutritionnelles facultatives.

Appuyez sur **Enregistrer** pour l'enregistrer, ou sur **Annuler** pour l'abandonner. Quand vous modifiez un aliment existant, l'éditeur a aussi un bouton **Supprimer**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Utiliser un aliment pour un bolus

Chaque ligne d'aliment a un bouton **calculatrice**. Un appui ouvre l'**Assistant Bolus** avec les **glucides** de cet aliment déjà remplis et le **nom** de l'aliment ajouté comme remarque du traitement — vous confirmez et injectez sans saisir à nouveau les glucides.

```{admonition} The carbs value is used as-is
:class: note
Le nombre de **glucides** enregistré pour l'aliment est passé tel quel à l'assistant — **AAPS** ne le multiplie pas par la portion ni par la quantité que vous avez mangée. Si votre quantité est différente, ajustez les glucides dans l'assistant avant de confirmer. (Il n'y a pas de choix d'aliment *dans* l'Assistant Bolus ni dans la boîte de dialogue Glucides ; vous partez de la ligne de l'aliment ici.)
```

---

## D'où viennent les aliments (synchronisation Nightscout)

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

## Pas sur la montre

La base de données d'aliments est une fonction du **téléphone** — il n'y a pas de navigateur d'aliments, de tuile ni de menu sur une **montre Wear OS**.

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
