(food)=

(food-your-food-database)=
# Banco de alimentos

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

{bdg-info}`AAPS 4.0.2+` O **AAPS** pede a sua confirmação antes de excluir um alimento. Não é possível desfazer a exclusão. (O **AAPS** 4.0.1 e as versões anteriores excluem o alimento na hora e mostram a ação **Desfazer**.)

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

A lista de alimentos é compartilhada pelo **Nightscout**, em **ambas as direções**:

- **Do Nightscout:** um alimento adicionado ou alterado no Nightscout chega ao **AAPS** automaticamente. Você não precisa de uma **Sincronização completa**.
- **Para o Nightscout:** o telefone principal envia os alimentos que você adiciona, altera ou exclui no **AAPS**. Ele é o único telefone que grava alimentos no Nightscout.
- **Em um AAPSClient pareado:** um cliente com a função **Cuidador** ou superior altera os alimentos pelo telefone principal. Se o cliente não está pareado, não consegue acessar o telefone principal ou tem uma função inferior, a lista de alimentos dele é somente leitura e a tela mostra o motivo. Mesmo assim, você pode pesquisar na lista e usar o botão de calculadora.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Um alimento que você exclui no Nightscout pode continuar no telefone principal. Exclua-o no **AAPS** e ele também será removido do Nightscout.
```

Para isso é preciso o Nightscout **15.0.9** ou mais recente, veja [Os alimentos são compartilhados pelo Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
A lista de alimentos só vem do Nightscout com uma **Sincronização completa**. Os alimentos que você adiciona ou altera no **AAPS** ficam nesse telefone. Para compartilhar uma única lista entre os seus telefones, edite-a no editor de alimentos do Nightscout.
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
