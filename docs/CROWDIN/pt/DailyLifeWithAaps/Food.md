(food)= (food-your-food-database)=
# Food database

A base de dados **Alimentos** é a sua lista pessoal de alimentos guardados. Cada registo guarda os **hidratos** de um alimento (e, se quiser, a gordura, a proteína, a energia e uma categoria). Assim, pode ter num só sítio as coisas que come muitas vezes e iniciar um bólus a partir de um alimento guardado, com os hidratos já preenchidos.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Abrir a base de dados de alimentos

Abra o ecrã **Gerir** (navegação inferior) e escolha **Alimentos** (*«Gerir os registos da base de dados de alimentos»*). No **AAPS** v4, Alimentos **já não é um plugin** — não há nada para ativar; é um ecrã próprio, aberto a partir do [painel Gerir](#v4changes-manage).

---

## A lista de alimentos

Os seus alimentos são mostrados numa lista que pode deslizar. Cada linha mostra o **nome** do alimento, a sua **porção / unidade / categoria** e os seus **hidratos**:

![A lista da base de dados de alimentos, com a pesquisa e o botão de adicionar](../images/v4/Food/food_list.png)

- **🔍 Pesquisar** (em cima) — filtra a lista pelo **nome** (sem distinguir maiúsculas e minúsculas).
- **Filtro de categoria** — os chips permitem limitar a lista a uma **categoria**; depois de escolher uma categoria, aparecem os chips das **subcategorias** dessa categoria. (Toque outra vez num chip selecionado para o limpar.)
- **➕** (em baixo, à direita) — adiciona um novo alimento (ver abaixo).
- Toque numa linha para **editar** esse alimento.

Se a lista (ou o filtro atual) não tiver registos, o ecrã mostra **Sem dados**.

---

## Adicionar e editar um alimento

Toque em **➕** para adicionar, ou toque numa linha existente para editar. Abre-se um editor num painel inferior (**Adicionar alimento** / **Editar alimento**):

![O editor de alimentos — nome, categoria, porção, hidratos e macronutrientes](../images/v4/Food/food_editor.png)

Os campos são:

- **Nome** — obrigatório (não é possível guardar sem ele).
- **Categoria** e **Subcategoria** — opcionais, usadas para agrupar/filtrar alimentos.
- **Porção** e **Unidade** — o tamanho habitual da dose; a **Unidade** predefinida é **g**.
- **Hidratos (g)** — a quantidade de hidratos de carbono do alimento.
- **Gordura (g)**, **Proteína (g)**, **Energia (kJ)** — valores nutricionais opcionais.

Toque em **Guardar** para o guardar, ou em **Cancelar** para o descartar. Ao editar um alimento existente, o editor tem também um botão **Eliminar**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Usar um alimento para um bólus

Cada linha de alimento tem um botão de **calculadora**. Ao tocar nele, abre-se o **assistente de bólus** com os **hidratos** desse alimento já preenchidos e o **nome** do alimento adicionado como nota do tratamento — assim, confirma e administra sem voltar a escrever os hidratos.

```{admonition} The carbs value is used as-is
:class: note
O número de **hidratos** guardado no alimento é passado diretamente ao assistente — o **AAPS** não o multiplica pela porção nem pela quantidade que comeu. Se a quantidade for diferente, ajuste os hidratos no assistente antes de confirmar. (Não há escolha de alimentos *dentro* do assistente de bólus nem da janela de hidratos; comece a partir da linha do alimento aqui.)
```

---

## De onde vêm os alimentos (sincronização com o Nightscout)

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

## Não está no relógio

A base de dados de alimentos é uma função do **telefone** — não há navegador de alimentos, mosaico nem menu num **relógio Wear OS**.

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
