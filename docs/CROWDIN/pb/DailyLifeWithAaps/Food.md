(food)= (food-your-food-database)=
# Food database

O banco de dados **Alimentos** é a sua lista pessoal de alimentos salvos. Cada entrada guarda os **carboidratos** de um alimento (e, se quiser, a gordura, a proteína, a energia e uma categoria). Assim, você pode manter as coisas que come com frequência em um só lugar e iniciar um bólus a partir de um alimento salvo, com os carboidratos já preenchidos.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Abrir o banco de alimentos

Abra a tela **Gerenciar** (navegação inferior) e escolha **Alimentos** (*“Gerenciar entradas do banco de alimentos”*). No **AAPS** v4, Alimentos **não é mais um plugin** — não há nada para ativar; é uma tela própria, aberta a partir do [painel Gerenciar](#v4changes-manage).

---

## A lista de alimentos

Seus alimentos aparecem em uma lista que pode ser rolada. Cada linha mostra o **nome** do alimento, a **porção / unidade / categoria** e os **carboidratos**:

![A lista do banco de alimentos, com a pesquisa e o botão de adicionar](../images/v4/Food/food_list.png)

- **🔍 Pesquisar** (no topo) — filtra a lista pelo **nome** (sem diferenciar maiúsculas e minúsculas).
- **Filtro de categoria** — os chips permitem limitar a lista a uma **categoria**; depois de escolher uma categoria, aparecem os chips de **subcategoria** dela. (Toque de novo em um chip selecionado para limpar a seleção.)
- **➕** (canto inferior direito) — adiciona um novo alimento (veja abaixo).
- Toque em uma linha para **editar** esse alimento.

Se a lista (ou o filtro atual) não tiver entradas, a tela mostra **Nenhum dado**.

---

## Adicionar e editar um alimento

Toque em **➕** para adicionar ou toque em uma linha existente para editar. Um editor abre como painel inferior (**Adicionar alimento** / **Editar alimento**):

![O editor de alimentos — nome, categoria, porção, carboidratos e macronutrientes](../images/v4/Food/food_editor.png)

Os campos são:

- **Nome** — obrigatório (não é possível salvar sem ele).
- **Categoria** e **Subcategoria** — opcionais, usados para agrupar/filtrar alimentos.
- **Porção** e **Unidade** — o tamanho típico da porção; o padrão de **Unidade** é **g**.
- **Carboidratos (g)** — a quantidade de carboidratos do alimento.
- **Gordura (g)**, **Proteína (g)**, **Energia (kJ)** — valores nutricionais opcionais.

Toque em **Salvar** para guardar ou em **Cancelar** para descartar. Ao editar um alimento existente, o editor também tem um botão **Excluir**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Usar um alimento para um bólus

Cada linha de alimento tem um botão de **calculadora**. Ao tocar nele, abre o **Assistente de Bólus** com os **carboidratos** desse alimento já preenchidos e o **nome** do alimento adicionado como anotação do tratamento — assim, você confirma e aplica sem digitar os carboidratos de novo.

```{admonition} The carbs value is used as-is
:class: note
O número de **carboidratos** salvo do alimento é passado direto para o assistente — o **AAPS** não multiplica esse número pela porção nem pela quantidade que você comeu. Se a sua quantidade for diferente, ajuste os carboidratos no assistente antes de confirmar. (Não existe seleção de alimentos *dentro* do Assistente de Bólus nem da caixa de diálogo de carboidratos; você começa pela linha do alimento aqui.)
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

## Não disponível no relógio

O banco de alimentos é um recurso do **telefone** — não existe navegador de alimentos, bloco nem menu em um **relógio Wear OS**.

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
