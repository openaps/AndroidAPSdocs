(food)= (food-your-food-database)=
# Food database

База **Їжа** — це ваш особистий список збережених продуктів. Кожен запис зберігає **вуглеводи** продукту (і, за бажанням, жири, білки, енергію та категорію). Так ви можете тримати в одному місці те, що часто їсте, і починати болюс зі збереженого продукту з уже заповненими вуглеводами.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Як відкрити базу їжі

Відкрийте екран **Керувати** (нижня навігація) і виберіть **Їжа** (*«Керувати записами бази їжі»*). В **AAPS** v4 Їжа **більше не плагін** — нічого вмикати не потрібно; це окремий екран, який відкривається з [панелі «Керувати»](#v4changes-manage).

---

## Список їжі

Ваші продукти показано у списку, який можна прокручувати. Кожен рядок показує **назву** продукту, його **порцію / одиницю / категорію** та його **вуглеводи**:

![Список бази їжі з пошуком і кнопкою додавання](../images/v4/Food/food_list.png)

- **🔍 Пошук** (угорі) — фільтрує список за **назвою** (без урахування регістру).
- **Фільтр категорій** — кнопки-фільтри дозволяють звузити список до однієї **категорії**; коли категорію вибрано, з'являються кнопки її **підкатегорій**. (Натисніть вибрану кнопку ще раз, щоб скасувати вибір.)
- **➕** (внизу праворуч) — додати новий продукт (див. нижче).
- Натисніть рядок, щоб **редагувати** цей продукт.

Якщо у списку (або в поточному фільтрі) немає записів, екран показує **Немає даних**.

---

## Додавання і редагування продукту

Натисніть **➕**, щоб додати продукт, або натисніть наявний рядок, щоб редагувати його. Редактор відкривається як нижня панель (**Додати їжу** / **Редагувати їжу**):

![Редактор їжі — назва, категорія, порція, вуглеводи і макронутрієнти](../images/v4/Food/food_editor.png)

Поля:

- **Назва** — обов'язкове поле (без нього зберегти не можна).
- **Категорія** і **Підкатегорія** — необов'язкові, для групування/фільтрування продуктів.
- **Порція** і **Одиниця** — типовий розмір порції; **Одиниця** за замовчуванням — **г**.
- **Вуглеводи (г)** — кількість вуглеводів у продукті.
- **Жири (г)**, **Білки (г)**, **Енергія (кДж)** — необов'язкові поживні значення.

Натисніть **Зберегти**, щоб зберегти продукт, або **Скасувати**, щоб відкинути зміни. Під час редагування наявного продукту в редакторі є також кнопка **Видалити**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## Як використати продукт для болюсу

У кожному рядку продукту є кнопка **калькулятора**. Натискання на неї відкриває **Калькулятор болюса** з уже заповненими **вуглеводами** цього продукту, а **назва** продукту додається як примітка до запису терапії — тож ви підтверджуєте і вводите болюс, не вводячи вуглеводи ще раз.

```{admonition} The carbs value is used as-is
:class: note
Збережене число **вуглеводів** передається прямо в калькулятор — **AAPS** не множить його на порцію чи на те, скільки ви з'їли. Якщо у вас інша кількість, змініть вуглеводи в калькуляторі перед підтвердженням. (*Усередині* калькулятора болюса або діалогу вуглеводів немає вибору їжі; ви починаєте з рядка продукту тут.)
```

---

## Звідки береться їжа (синхронізація з Nightscout)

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

## Немає на годиннику

База їжі — це функція **телефону**: на годиннику **Wear OS** немає ні перегляду їжі, ні плитки, ні меню.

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
