(food)=

(food-your-food-database)=
# Base de datos de alimentos

La base de datos **Comida** es tu lista personal de alimentos guardados. Cada entrada guarda los **carbohidratos** de un alimento (y, si quieres, sus grasas, proteínas, energía y una categoría). Así puedes tener en un solo lugar lo que comes a menudo y empezar un bolo desde un alimento guardado con sus carbohidratos ya rellenados.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Abrir la base de datos de alimentos

Abre la pantalla **Administrar** (navegación inferior) y elige **Comida** (*«Gestionar entradas de la base de datos de alimentos»*). En **AAPS** v4, Comida **ya no es un complemento**: no hay nada que activar; es una pantalla independiente a la que se llega desde el [panel Administrar](#v4changes-manage).

---

## La lista de alimentos

Tus alimentos se muestran en una lista que se puede desplazar. Cada fila muestra el **nombre** del alimento, su **porción / unidad / categoría** y sus **carbohidratos**:

![La lista de la base de datos de alimentos, con la búsqueda y el botón de añadir](../images/v4/Food/food_list.png)

- **🔍 Buscar** (arriba): filtra la lista por **nombre** (sin distinguir mayúsculas y minúsculas).
- **Filtro de categoría**: unas fichas (chips) te permiten limitar la lista a una **categoría**; cuando eliges una categoría, aparecen las fichas de **subcategoría** de esa categoría. (Toca otra vez una ficha seleccionada para quitarla).
- **➕** (abajo a la derecha): añade un alimento nuevo (ver más abajo).
- Toca una fila para **editar** ese alimento.

Si la lista (o el filtro actual) no tiene entradas, la pantalla muestra **Sin datos**.

---

## Añadir y editar un alimento

Toca **➕** para añadir, o toca una fila existente para editarla. Se abre un editor como panel inferior (**Añadir comida** / **Editar comida**):

![El editor de alimentos: nombre, categoría, porción, carbohidratos y macronutrientes](../images/v4/Food/food_editor.png)

Los campos son:

- **Nombre**: obligatorio (no puedes guardar sin él).
- **Categoría** y **Subcategoría**: opcionales, sirven para agrupar o filtrar alimentos.
- **Porción** y **Unidad**: el tamaño típico de una ración; **Unidad** es **g** por defecto.
- **Carbohidratos (g)**: la cantidad de carbohidratos del alimento.
- **Grasas (g)**, **Proteínas (g)**, **Energía (kJ)**: valores nutricionales opcionales.

Toca **Guardar** para guardarlo, o **Cancelar** para descartarlo. Al editar un alimento existente, el editor también tiene un botón **Borrar**.

{bdg-info}`AAPS 4.0.2+` **AAPS** te pide confirmación antes de eliminar un alimento. No puedes deshacerlo. (**AAPS** 4.0.1 y anteriores eliminan el alimento enseguida y muestran la acción **Deshacer**.)

---

## Usar un alimento para un bolo

Cada fila de alimento tiene un botón de **calculadora**. Al tocarlo se abre el **Asistente de bolo** con los **carbohidratos** de ese alimento ya rellenados y el **nombre** del alimento añadido como nota del tratamiento; así confirmas y administras sin volver a escribir los carbohidratos.

```{admonition} The carbs value is used as-is
:class: note
El número de **carbohidratos** guardado del alimento pasa directamente al asistente: **AAPS** no lo multiplica por la porción ni por la cantidad que has comido. Si la cantidad es otra, ajusta los carbohidratos en el asistente antes de confirmar. (No hay selector de alimentos *dentro* del Asistente de bolo ni del diálogo de carbohidratos; empiezas desde la fila del alimento aquí).
```

---

## De dónde vienen los alimentos (sincronización con Nightscout)

{bdg-info}`AAPS 4.0.2+`

La lista de alimentos se comparte a través de **Nightscout**, en **ambas direcciones**:

- **Desde Nightscout:** un alimento que se añade o se cambia en Nightscout llega a **AAPS** automáticamente. No necesitas una **Sincronización completa**.
- **Hacia Nightscout:** el teléfono principal sube los alimentos que añades, cambias o eliminas en **AAPS**. Es el único teléfono que escribe alimentos en Nightscout.
- **En un AAPSClient emparejado:** un cliente con el rol **Cuidador** o superior cambia los alimentos a través del teléfono principal. Si el cliente no está emparejado, no puede conectar con el teléfono principal o tiene un rol inferior, su lista de alimentos es de solo lectura y la pantalla muestra el motivo. Aun así puedes buscar en la lista y usar el botón de calculadora.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Un alimento que eliminas en Nightscout puede seguir en el teléfono principal. Elimínalo en **AAPS** y así también se elimina de Nightscout.
```

Para esto hace falta Nightscout **15.0.9** o posterior, consulta [Los alimentos se comparten a través de Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
La lista de alimentos solo llega de Nightscout con una **Sincronización completa**. Los alimentos que añades o cambias en **AAPS** se quedan en ese teléfono. Para compartir una misma lista entre tus teléfonos, edítala en el editor de alimentos de Nightscout.
```

---

## No está en el reloj

La base de datos de alimentos es una función del **teléfono**: no hay navegador de alimentos, tile ni menú en un **reloj Wear OS**.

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
